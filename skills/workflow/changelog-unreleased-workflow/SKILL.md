---
name: changelog-unreleased-workflow
description: >-
  Maintain an unreleased changelog file (CHANGELOG.unreleased.md) in any project. When the user
  opens a PR with code changes, read the PR diff, write entries to the unreleased file, and open a
  separate changelog PR so it merges cleanly alongside the code changes. Works with any agent.
version: 1.0.0
author: psam-717
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [changelog, git, github, pr-workflow, release]
---

# Changelog Unreleased Workflow

Keep `CHANGELOG.unreleased.md` up to date with changes that are merged or about to merge but not
yet released. The key rule: **changelog updates go through their own PR**, never pushed directly
to `main`.

## When to use

- The user opens a PR with code changes and wants the unreleased changelog updated.
- The user merges code changes and asks you to update the unreleased file.
- The user asks "what's pending for the next release?" (use Flow C).

Adapt file names if the project uses a different convention (e.g. `CHANGELOG.md` with an
`Unreleased` section) — read the repository first and follow what is already there.

## Convention

- Unreleased file: `CHANGELOG.unreleased.md` at the repo root (create it if the project has none).
- Released changelog: the project's normal changelog (e.g. `CHANGELOG.md` or a generated
  changelog module) — the unreleased file is rolled into it at release time.
- Entries are grouped under `Added`, `Fixed`, `Changed`, `Tests`, `Docs`.

## Workflow

### Flow A — the user opens a PR with code changes (recommended)

1. **Read the PR and check for changelog overlap** — use `gh pr view <N> --json headRefName,baseRefName,isCrossRepository,files`
   and `gh pr diff <N>` to understand the change, learn the code branch's name and whether it
   lives in this repo or in a fork, and run `gh pr diff <N> --name-only | grep -x CHANGELOG.unreleased.md`.
   **If the code PR already edits `CHANGELOG.unreleased.md`, do not open a competing changelog
   PR** — review its entries, report gaps as a comment on the code PR, or wait for the merge and
   use Flow B for anything missing. (Otherwise the two PRs conflict when either merges.) To see
   what the code PR wrote, use `gh api --paginate repos/<owner>/<repo>/pulls/<N>/files --jq '.[] | select(.filename=="CHANGELOG.unreleased.md") | .patch'`
   (keep `--paginate`: the files endpoint returns 30 files per page) — `gh pr diff` has no path filter.
2. **Decide the changelog PR's base first** — the branch you create must start from the same
   commit as that base:
   - **Target the code branch** (`--base <code-branch>`) only when `isCrossRepository` is
     `false` — GitHub cannot target a fork's branch as a PR base. Fetch the PR head directly so
     this works even in a single-branch clone or without `origin/<code-branch>`:
     ```bash
     git fetch origin pull/<N>/head:refs/heads/feat/changelog-pr-<N>
     git switch feat/changelog-pr-<N>
     ```
     The changelog PR must be merged FIRST; merging the code PR first strands the changelog on
     the closed feature branch (see Pitfalls 2–3).
   - **Target `main` directly** when `isCrossRepository` is `true` (fork PR — `--base
     <code-branch>` is rejected — **only after the overlap check in step 1 passes**), or when
     the two files are disjoint and the user prefers main. Merge order then stops mattering and
     there is no stranding risk, at the cost of the changelog not riding in with the code commit.
     Fetch remote main and branch from it:
     ```bash
     git fetch origin main
     git switch -c feat/changelog-pr-<N> FETCH_HEAD
     ```
   Offer the choice for same-repo PRs and use whichever the user prefers; for fork PRs use the
   `main` target. Never cut a main-based branch and then target the code branch, or a code-based
   branch and then target `main` without rebuilding it (Pitfall 3).
3. **Update `CHANGELOG.unreleased.md`** — add entries under the right section headers, following
   the file's existing style. Deduplicate against the checked-out file. Do not try to merge
   around entries the code PR already added: if the code PR touches `CHANGELOG.unreleased.md`,
   step 1 stopped here instead (no competing changelog PR is opened).
4. **Commit and push:**
   ```bash
   git add CHANGELOG.unreleased.md
   git commit -m "docs: add PR #<N> entries to CHANGELOG.unreleased.md"
   git push origin feat/changelog-pr-<N>
   ```
5. **Open the changelog PR** with the base chosen in step 2:
   ```bash
   gh pr create --base <code-branch|main> --head feat/changelog-pr-<N> \
     --title "docs: add PR #<N> entries to CHANGELOG.unreleased.md" \
     --body-file <body-file>
   ```
6. **Tell the user** both PRs are ready and which merge order applies.

### Flow B — the code already merged; catch up

1. `git fetch origin main`
2. `git switch -c feat/changelog-pr-<N>-catchup FETCH_HEAD`
3. Update `CHANGELOG.unreleased.md` with the merged PR's changes, commit, and push.
4. Open a PR targeting `main`.

### Flow C — read-only check ("what's pending?")

```bash
cat CHANGELOG.unreleased.md
# optional: what has landed since the last release tag
LAST_TAG=$(git tag --list 'v*' --sort=-version:refname | head -1)
git log --oneline "$LAST_TAG..HEAD" | head -20
```

## Changelog format

```markdown
## Added

- feat: login url detection for improved login flow
- feat(scope): description

## Fixed

- fix(scope): description

## Changed

- refactor(scope): description

## Tests

- test(scope): description

## Docs

- docs: description
```

### Mapping commit messages to sections

| Commit prefix | Section |
|---|---|
| `feat:` | Added |
| `fix:` | Fixed |
| `refactor:` | Changed |
| `test:` | Tests |
| `docs:` | Docs |
| `chore:` / `ci:` | Skip (or Added if user-facing) |

Deduplicate: read the file first; never add an entry that is already present.

## Pitfalls

1. **Never push changelog commits directly to main** — always use a branch and a PR.
2. **Stacked PRs strand their merge.** A PR merges into its **base** branch. If a changelog PR
   targets the code branch and the code PR merges first, the changelog never reaches `main` while
   both PRs read `MERGED`. The moment the first PR of a stack merges, delete its branch so GitHub
   retargets children to `main`, and prove content is on main with `git cat-file -e origin/main:<path>`
   or a grep — never by PR state alone.
3. **Retargeting a stack-bound changelog PR needs its branch rebuilt first.** This applies only
   when the changelog branch was cut from the code branch (Flow A, code-branch target): it then
   contains the code commits, and flipping `--base main` alone shows the whole code diff. Rebuild
   from `origin/main` and cherry-pick the changelog commit, force-push with `--force-with-lease`,
   then change the base; prove with `gh pr view <n> --json files` = one file. A main-based
   changelog branch (Flow A main target, Flow B) never contains the code commits and needs no
   rebuild — only `--base` stays `main`.
4. **Pull before branching** (`--ff-only`) so you notice divergence early.
5. **Read the full diff** — file names changed, removed or renamed must be reflected in the entries.
6. **Verify after merge** with a grep for the section heading on main, not the PR badge.
