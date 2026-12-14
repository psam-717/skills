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

1. **Read the PR** — use `gh pr view <N>` and `gh pr diff <N>` to understand the change. Do not
   guess from the title alone.
2. **Sync local main:**
   ```bash
   git checkout main && git pull --ff-only origin main
   ```
3. **Create a changelog branch** named after the PR:
   ```bash
   git checkout -b feat/changelog-pr-<N>
   ```
4. **Update `CHANGELOG.unreleased.md`** — add entries under the right section headers, following
   the file's existing style and deduplicating anything already recorded.
5. **Commit and push:**
   ```bash
   git add CHANGELOG.unreleased.md
   git commit -m "docs: add PR #<N> entries to CHANGELOG.unreleased.md"
   git push origin feat/changelog-pr-<N>
   ```
6. **Open the changelog PR.** Two options:
   - **Target the user's code branch** (`--base <code-branch>`), so the entries ride into main
     with the code PR. The changelog PR must be merged FIRST; merging the code PR first strands
     the changelog on the closed feature branch.
   - **Target `main` directly** when the two files are disjoint — merge order then stops mattering
     and there is no stranding risk, at the cost of the changelog not riding in with the code
     commit. Offer the choice and use whichever the user prefers.
   ```bash
   gh pr create --base <base> --head feat/changelog-pr-<N> \
     --title "docs: add PR #<N> entries to CHANGELOG.unreleased.md" \
     --body-file <body-file>
   ```
7. **Tell the user** both PRs are ready and which merge order applies.

### Flow B — the code already merged; catch up

1. `git checkout main && git pull --ff-only origin main`
2. `git checkout -b feat/changelog-pr-<N>-catchup`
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
3. **Retargeting a stack-bound changelog PR needs its branch rebuilt first.** The changelog branch
   was cut from the code branch, so it contains the code commits; flipping `--base main` alone
   shows the whole code diff. Rebuild from `origin/main` and cherry-pick the changelog commit,
   force-push with lease, then change the base; prove with `gh pr view <n> --json files` = one file.
4. **Pull before branching** (`--ff-only`) so you notice divergence early.
5. **Read the full diff** — file names changed, removed or renamed must be reflected in the entries.
6. **Verify after merge** with a grep for the section heading on main, not the PR badge.
