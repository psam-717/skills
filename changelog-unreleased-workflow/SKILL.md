---
name: changelog-unreleased-workflow
description: >-
  Maintain CHANGELOG.unreleased.md in psamvault-cli and psamvault-mcp. When the
  user opens a PR with code changes, read the PR diff, write entries to the
  unreleased file, and open a separate PR on docs/changelog-pr-<N> targeting
  main. The changelog PR is not stacked on the code branch.
version: 1.3.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [psamvault-cli, psamvault-mcp, changelog, git, github, pr-workflow]
    related_skills: [psamvault-release, granular-commits-pr, github-pr-workflow]
---

# Changelog Unreleased Workflow

Keep `CHANGELOG.unreleased.md` up to date with changes merged to `main` but
not yet published to PyPI. The key rule: **changelog updates go through a
separate PR**, never pushed directly to main.

## When to use

- User opens a PR with code changes → you read it and add changelog entries
- User merges code changes and asks you to update the unreleased file
- User asks "what's pending for the next release?"

## Repository

- `psamvault-cli` at `D:\Projects\py-projects\psamvault-cli`
  - Unreleased file: `CHANGELOG.unreleased.md`
  - Released changelog: `changelog.py` (versioned dict format, rendered by the CLI)
- `psamvault-mcp` at `D:\Projects\py-projects\psamvault-mcp`
  - Unreleased file: `CHANGELOG.unreleased.md`
  - Released changelog: `CHANGELOG.md` (markdown, newest first)
  - Gated: `scripts/docs-sync-check.py` fails when the newest `CHANGELOG.md` section is not the release
    `mcp_server/compatibility.json` calls newest, so the roll-over cannot be forgotten at release time

## The problem this solves

Don't push changelog updates directly to main. The correct flow isolates the
changelog update in its own PR so main always gets code + changelog as clean
merge commits.

**Memory aid:** Never `git push origin main` with only a changelog update.
Always push a separate branch and open a PR.

## Workflow

### Flow A — User opens a PR with code changes (recommended)

Steps:

1. **User opens PR** with code changes and sends you the PR number
2. **Read the PR** — use `gh pr view <N>` and `gh pr diff <N>` to understand
   what changed
3. **Sync local main:**
   ```bash
   git checkout main && git pull --ff-only origin main
   ```
4. **Create a changelog branch** from `main`, named after the code PR. It is
   not stacked on the code branch:
   ```bash
   git checkout -b docs/changelog-pr-<N>
   ```
5. **Update `CHANGELOG.unreleased.md`** — categorize entries under the
   appropriate section headers (Added / Fixed / Changed / Tests / Docs).
   Follow the existing format: `type(scope): description`
6. **Commit and push the changelog branch:**
   ```bash
   git add CHANGELOG.unreleased.md
   git commit -m "docs: add PR #<N> entries to CHANGELOG.unreleased.md"
   git push origin docs/changelog-pr-<N>
   ```
7. **Open a PR targeting `main`**, not the code branch:
   ```bash
   gh pr create \
     --title "docs: add PR #<N> entries to CHANGELOG.unreleased.md" \
     --body "## Summary
   Changelog entries for PR #<N>.

   This branch is independent of the code branch and targets main.
   It only edits CHANGELOG.unreleased.md." \
     --base main \
     --head docs/changelog-pr-<N>
   ```
   This is the shape on psamvault-cli (`docs/changelog-pr-109` merged as #110)
   and on psamvault-mcp (`docs/changelog-pr-<N>` into `main`, including #72).
8. **Tell the user:** the code PR and the changelog PR both target `main`.
   Do not retarget the changelog PR onto the code branch. When several
   changelog PRs are open at once, prefer stacked changelog branches: each
   contains the previous changelog commit and still targets `main`, so they
   merge in sequence with no conflicts. psamvault-cli #112, #114, #117, #118,
   and #121 (Dec 2026) are stacked that way; Psam merges them in the order
   given in the overview PR (psamvault-cli#119). Changelog PRs opened
   independently from the same `main` conflict once the first lands, because
   they insert at the same lines: state a merge sequence, merge in that order,
   and rebase the next onto `main` after each merge if GitHub reports a
   conflict. If the code PR is already merged and the unreleased file was
   never updated, use Flow B.

### Flow B — Code already merged, catch up

If the user merged the code PR but the unreleased file wasn't updated:

1. **Sync local main:**
   ```bash
   git checkout main && git pull --ff-only origin main
   ```
2. **Create a changelog branch** (same name as Flow A; there is no `-catchup` suffix):
   ```bash
   git checkout -b docs/changelog-pr-<N>
   ```
3. **Update `CHANGELOG.unreleased.md`** with the PR's changes
4. **Commit and push:**
   ```bash
   git add CHANGELOG.unreleased.md
   git commit -m "docs: add PR #<N> entries to CHANGELOG.unreleased.md"
   git push origin docs/changelog-pr-<N>
   ```
5. **Open a PR** targeting main:
   ```bash
   gh pr create \
     --title "docs: add PR #<N> entries to CHANGELOG.unreleased.md" \
     --body "## Summary
   Catch-up changelog entries for already-merged PR #<N>." \
     --base main
   ```
6. **Tell the user** to merge the changelog PR

### Flow C — Unreleased file check (read-only)

When the user asks "what's pending?":

```bash
cd /root/psamvault-cli && cat CHANGELOG.unreleased.md
```

Also optionally check git log to see what's on main since the last tag:
```bash
cd /root/psamvault-cli && \
  LAST_TAG=$(git tag --list 'v*' --sort=-version:refname | head -1) && \
  git log --oneline "$LAST_TAG..HEAD" | head -20
```

## Changelog format

Follow this structure:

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

### Mapping rules

When a commit message says:
- `feat:` → **Added**
- `fix:` → **Fixed** (unless it's clearly a refactor)
- `refactor:` → **Changed**
- `test:` → **Tests**
- `docs:` → **Docs**
- `chore:` → skip (or Added if user-facing)
- `ci:` → skip

Deduplicate: if an entry already exists in the unreleased file, don't add it
again. Read the file first.

## Pitfalls

1. **Never push changelog commits directly to main** — always use a branch + PR
2. **Target `main`** on `docs/changelog-pr-<N>`. A changelog PR stacked on the code branch merges into that branch, and the entries miss `main` if the code branch has already merged
3. **Don't forget to pull first** — stale local = merge conflicts
4. **Use `--ff-only`** when pulling to catch divergence early
5. **Read the full diff** — don't guess what changed from the PR title alone
6. **Deduplicate** — check existing entries in `CHANGELOG.unreleased.md` before adding
7. **A stacked changelog PR strands the entries** (2026-09-06, twice): a changelog
   PR whose base is the code branch merges INTO that branch — if the code branch
   already merged to main, the entries never reach main. Current PRs avoid that
   by targeting `main` on `docs/changelog-pr-<N>`. Verify with `grep` for the
   section heading in the file on main after merges, not by PR state. Catch up
   via Flow B. When several changelog PRs are open at once, prefer stacking
   those changelog branches on each other — each contains the previous
   changelog commit, all still targeting `main` — so they merge in sequence
   with no conflicts. Independently branched ones from the same `main` still
   conflict; use the merge sequence in "Several bugs" and rebase after each
   merge when GitHub reports a conflict.
8. **The mirror case: a CODE PR stacked on a changelog/docs branch strands the CODE**
   (2026-09-11). A feature PR was based on the docs branch that introduced
   `CHANGELOG.unreleased.md`; the docs PR merged to main first, then the feature PR
   merged into its base branch instead — main never got the feature, while BOTH PRs
   read as `MERGED` and every local check was green. Two habits prevent it:
   - **The moment the first PR of a stack merges, delete its branch** (local + remote).
     GitHub then retargets the still-open PRs to main; leaving it alive is what makes
     the second merge land on the dead branch.
   - **Before saying "merge these", check every PR's base** —
     `gh pr view <N> --json number,baseRefName` — and after each merge prove the content
     is on main with `git cat-file -e origin/main:<path>` (or `git log origin/main..origin/<branch>`),
     never with the PR's state alone.
   Recovery: open a catch-up PR from the stale base branch to main; its diff is only the
   stranded commits.

## Several bugs — one PR each, then a draft overview

When the work is several bugs, do not bundle the fixes into one PR.

1. Each fix is its own PR into `main`, with its own `docs/changelog-pr-<N>`
   changelog PR, also into `main` and not stacked on the fix branch. When
   several of those changelog PRs are open at once, stack the changelog
   branches on each other (preferred): each contains the previous changelog
   commit and still targets `main`.
2. Open one extra **draft** overview PR with a descriptive name. The body links
   each fix PR and its changelog PR, states the problem that PR solves, and
   states how it was fixed. psamvault-cli#119 (`docs: overview of pre-release
   fixes for 0.8.0`, branch `docs/pre-release-fixes-overview`) is that shape:
   a docs page, no code. Psam merges in the order that overview gives.
3. The overview states an explicit merge sequence for every fix PR and every
   changelog PR. Stacked changelog branches merge in that order with no
   conflicts. psamvault-cli #112, #114, #117, #118, and #121 (Dec 2026) are
   stacked that way; a local merge simulation verified the sequence, and Psam
   merges them in the order given in psamvault-cli#119. If the changelog PRs
   were opened independently from the same `main`, they conflict once the
   first one merges. Merge in the stated order, and rebase the next changelog
   branch onto `main` after each merge when GitHub reports a conflict.
