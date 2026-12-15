---
name: granular-commits-pr
description: Commit each changed file individually with conventional commit messages, create a new feature branch, push, and open a PR. Used when the user wants fine-grained, file-level commits rather than squashing everything into one.
version: 1.1.0
metadata:
  hermes:
    tags: [git, github, conventional-commits, pr-workflow]
---

# Granular File-Level Commits → PR

Commits every modified/new/deleted file with its own conventional commit message,
then creates a fresh feature branch, pushes, and opens a PR.

## When to use

- User asks for individual file commits ("commit each file separately", "I want at least N commit messages")
- User wants a clean, auditable commit history with one file per commit
- User wants a new feature branch created for the PR (not reusing an existing branch)

## Workflow

### Step 1: Audit the working tree

```bash
git status --short
```

Identify:
- `M` — modified files
- `??` — new (untracked) files
- `D` — deleted files

**Ignore generated and vendor noise** unless the user asks for it: `node_modules/`, `__pycache__/`,
`.git/`, `build/`, `dist/`, `.dart_tool/`, `.packages/`, `.flutter-plugins*`, `*.g.dart`,
`*.freezed.dart`, `pubspec.lock`, `venv/`, `cli_venv/`, `mcp_venv/`, `.pytest_cache/`,
`*.egg-info/`, `*.pyc`, `*.min.js`. Honour the user's explicit exclusions exactly.

Note any files that are already **staged**: entries whose first column in `git status --short`
is a letter (`M`/`A`/`D`/`R`/`C`/`T`/`U`) — not a space, and not `?` or `!`. Untracked files show
`??` and are **not** staged; do not treat them as pre-staged work.
Do **not** run `git reset` yet: it clears the user's index — including partial staging — even if
they later cancel, and in unattended mode it would let pre-staged work be committed without
review. Clearing the index is decided with the user in Step 1.5 (or blocks an unattended run).

### Step 1.5: Confirm the plan (interactive mode only)

Present a table of every file with its proposed commit message and ask the user to confirm (or
name files to skip) before staging anything. Wait for the explicit go-ahead; never commit first
and ask later. If any files were already staged in Step 1, call that out in the table and ask
whether to clear the index (`git reset`, working tree untouched) or stop — the per-file flow
cannot safely run with a pre-staged index. Only run `git reset` after they say yes.

```
Found N uncommitted file(s):

  # | TYPE      | FILE                 | PROPOSED COMMIT MESSAGE
  --+-----------+----------------------+-----------------------------------------
  1 | Modified  | lib/auth.dart        | fix: validate token expiry in login handler
  2 | Untracked | test/auth_test.dart  | test: add edge-case tests for token refresh
  3 | Modified  | README.md            | docs: update installation instructions
```

After explicit approval, run any agreed `git reset` (working tree untouched) before continuing.

In an unattended/scheduled run (see "Unattended mode" below), skip this step — but if the index
is not empty (anything already staged), stop and report instead of resetting or committing it.

### Step 2: Create the fresh feature branch FIRST (from the REMOTE tip)

Do this **before** making the per-file commits, so every commit lands on the new branch. Never
reuse an existing branch. Name format: `feat/<descriptive-kebab-case>`

```bash
git fetch origin
git switch -c feat/v0.4.0-browser-refactor origin/main
```

Branch from `origin/main`, never from the local `main` ref: a stale local main is common (it can
be dozens of commits behind) and starting there silently drops released work from the PR. Confirm
the base before writing code — `git log -1 --format='%h %ci %s' origin/main` and
`git rev-list --count origin/main..HEAD` must be 0. Merge commits are fine: a branch cut from
`origin/main` needs no rebase even after main moves, and `git log HEAD..origin/main` tells you
whether anything landed meanwhile.

Uncommitted changes stay in the working tree when you switch, so they carry onto the new branch.
If `git switch` refuses because files differ between your old HEAD and `origin/main`, run
`git stash push -u`, switch, then `git stash pop` on the new branch.

**Already committed on `main` (or another branch)?** `HEAD` is no longer a safe reference — if
you already ran the bad `git switch -c <branch> origin/main`, `HEAD` is the empty branch and the
commits are still on the old branch. Move only your per-file commits onto the remote tip:

```bash
git fetch origin
git switch <old-branch>                    # the branch that actually holds your commits
git branch -D feat/<name>                  # drop the wrongly created empty branch (if it exists)
git switch -c feat/<name>
git rebase --onto origin/main <base>       # <base> = commit just before your per-file commits
git branch -f main origin/main             # only if the commits were made on main and main has no other local work
```

`git log --oneline` on `<old-branch>` shows `<base>`: it is the commit your per-file commits sit
on top of. Never use plain `git rebase origin/main` on a branch carrying unrelated work — that
replays every commit unique to the branch; `--onto origin/main <base>` replays **only** your
per-file commits. Never create the branch with `git switch -c <branch> origin/main` **after**
committing — that starts the branch at the remote tip and leaves your commits behind on the old
branch, producing an empty PR.

**Branch vs commit-only (interactive):** always create the branch before committing in an
interactive session so work never lands directly on `main`. Open the PR (Steps 4.5–5) only when
the user asked for one or the change is major (new feature, fix, API/breaking change,
cross-cutting refactor). For minor docs/typo/single-file chores, stop after Step 4, report the
branch and commits, and offer a PR — do not push or open it unprompted.

In unattended mode (see "Unattended mode") skip this step unless a branch was explicitly requested.

### Step 3: Commit each file individually

For **modified/untracked files**:
```bash
git add <path/to/file>
git commit -m "type(scope): description

Detailed body explaining the change."
```

For **deleted files**:
```bash
git rm <path/to/file>
git commit -m "type: description"
```

**Conventional commit format:**
- `feat:` — new feature or module
- `fix:` — bug fix
- `refactor:` — code change that isn't a fix or feature
- `test:` — test changes
- `docs:` — documentation
- `chore:` — maintenance (deps, version bumps, lockfiles)

**Scope** (optional, in parentheses): the module/area affected, e.g. `refactor(tools):`, `test(conftest):`

**Body:** 1-3 lines explaining WHY the change was made, not just what changed.

### Step 4: Verify commit log

```bash
git log --oneline origin/main..HEAD   # the new per-file commits
```

Confirm every file is committed and the branch is ahead of the base:
```bash
git status --short                          # should be empty
git rev-list --count origin/main..HEAD      # > 0 if the branch has your commits
```
If the count is 0, the commits were made on another branch — fix Step 2 before continuing.

### Step 4.5: Check open PRs before creating (when a PR is due — critical)

**Before creating a new PR, always check which PRs are already open on this repo**
to determine the correct `--base` target. Do NOT assume a branch you worked on
before is still open — older PRs may have been merged already.

```bash
gh pr list --json number,headRefName,baseRefName,state,title --limit 10
```

Handle each scenario:

| Scenario | What base to use |
|---|---|
| No open PRs | `--base main` (everything goes to main) |
| Open PRs exist | Target `main` unless your feature explicitly builds on another open PR. If so, explain why to the user first. |
| Your old PR was merged | The old feature branch is already in `main`. Base your new branch on `main` and target `main`. |

### Step 5: Open the PR (only when the rules in Step 2 call for one)

Write the body to a native path for your OS, then pass it with `--body-file` — a quoted body
containing backticks gets command-substituted and silently mutilated:

- **macOS / Linux:** `BODY=$(mktemp)` (e.g. `/tmp/pr-body.md`)
- **Windows (PowerShell):** `$BODY = Join-Path $env:TEMP 'pr-body.md'` (e.g. `C:\Users\...\AppData\Local\Temp\pr-body.md`)
- **Windows (Git Bash):** `BODY="$(cygpath -m "$TEMP")/pr-body.md"` — do **not** use `mktemp` in Git Bash: it returns an MSYS `/tmp/...` path that native `gh` cannot read

```bash
gh pr create --base main --head feat/<name> \
  --title "type: short summary of the change" \
  --body-file "$BODY" \
  --assignee <the user's login> --add-reviewer <maintainer login>
```

Never pass an MSYS `/tmp/...` path (from Git Bash `mktemp`, `/tmp/...`) to native `gh` on
Windows — it cannot see that file and PR creation fails or reads the wrong path.

Body shape the user expects:

- **Plain language, problem → solution.** Lead with what was broken or missing, then what the PR
does about it. Group by user-visible area, not by file.
- **No Verification section.** Do not paste typecheck/build/test results, test counts or a
manual-test log into the body — he treats that as noise and deletes it. Keep only genuine review
notes (role behaviour, security properties, deliberate omissions).
- **No file table** on a large PR; it only repeats the diff.
- **Reference the issue** in the body (`Closes #N` when the PR completes it).
- **Assignee is the user, reviewer is the maintainer.** Never make the reviewer the assignee — he
has corrected this. Fix a mis-addressed PR with `gh pr edit <n> --add-assignee <user>
--remove-assignee <other> --add-reviewer <reviewer>`.

After creating it, read it back (`gh pr view <n> --json assignees,reviewRequests,body`) rather than
trusting the create call: flags for reviewers are silently dropped when the login is wrong.


## Unattended (cron / automated) mode

When the task runs without a user watching (a scheduled job, cron, or an explicit "auto-commit"
request), skip the confirmation table and commit directly after the audit and analysis:

- Generate each message from the diff/contents alone, using the guidelines below.
- Commit each file individually as in Step 3, verify the log, then post a short report
  (files committed with their messages, and "no uncommitted changes" when the tree was clean).
- Do not create a branch, push, or open a PR unless the task explicitly asks for one (skip Steps
  2, 4.5 and 5). If the prompt itself is ambiguous about whether the run is unattended, default
  to interactive mode.

## When someone ELSE opens the PR (delegating to a coding agent)

OpenCode / Codex / Claude Code / Grok can do the whole branch-and-PR cycle, but only if you hand them
the **repo contract as a numbered rules block** — they default to `git push` and a bare `gh pr create`.
Template to copy and fill: `templates/agent-pr-rules-prompt.md`.

What the block must contain, in this order:

1. **The gate, first.** "Nothing gets pushed or opened as a PR until I have run the change locally and
   said go." State it in line one; an external agent reads the rest as permission to proceed.
2. **Branch constant** — protected main, branch prefix set, `git switch -c <type>/<slug> origin/main`.
3. **The verification commands by name** (`npm run typecheck && npm run build` for a Next.js repo), which
   ones are GATES and which are advisory. Say explicitly what is advisory (prettier on a repo with
   pre-existing violations), or the agent will reformat the tree to make its gate pass.
4. **PR body shape** — problem → solution, plus the assignment polarity (assignee = the user,
   reviewer = the maintainer, never swapped).
5. **"Do not merge."** and what happens to the branch after a merge.

Name the constraint the delegated agent may be unable to satisfy: a token scoped to a fork cannot
`--add-reviewer` or assign on the upstream repo. Tell it to **report that failure** rather than skip
the step silently — a PR with no reviewer looks finished and stalls.

Keep the prompt short enough to be pasted verbatim; a 100-line contract gets skimmed. Numbered rules
with no paragraph over three lines survive skimming best.


## Commit message guidelines

Use conventional commit format: `type(scope): description`

| Type | When to use |
|------|-------------|
| `feat` | New feature or addition |
| `fix` | Bug fix |
| `refactor` | Code reorganization, no behaviour change |
| `docs` | Documentation only |
| `test` | Adding or updating tests |
| `chore` | Maintenance, config, dependencies, tooling |
| `style` | Formatting, linting, whitespace |

- **Scope** is the module/area affected (e.g. `auth`, `api_client`, `README`).
- **Description:** concise, imperative, lowercase, under 72 characters.
- For files spanning several concerns, use the primary/dominant change type.
- Bad: "update files" / "make changes". Good: "refactor: extract password validation into helper function".

## Common pitfalls

1. **Create the branch BEFORE the commits, from `origin/main`** — `git switch -c feat/<name> origin/main` while the changes are uncommitted, then commit each file on that branch. If you already committed elsewhere, branch from the branch holding your commits and replay only them: `git rebase --onto origin/main <base>` where `<base>` is the commit before your per-file commits. Never point a new branch at `origin/main` after committing (the commits stay behind and the PR is empty), and never plain-rebase a branch that carries unrelated work.
2. **Close stale PRs** — if a PR was accidentally opened from the wrong branch, close it with `gh pr close <N>` before opening the new one.
3. **Don't push to main** — all release commits go through a feature branch → PR → merge flow.
4. **One file per commit** — resist the urge to group related files. The user wants granularity.
5. **Conventional commit types** — use the right prefix. `fix:` for bugs, `feat:` for new code, `refactor:` for rewrites, `chore:` for boring stuff.
6. **A pre-staged change rides into the first commit.** `git commit` takes the whole index, so a
   `git mv` or partial `git add` left over from earlier lands inside whichever file you commit
   first. Surface staged entries in Step 1.5 and get explicit approval before clearing them —
   never run `git reset` before the user consents (it discards partial staging even if they
   cancel; unattended runs must stop and report instead). After the agreed `git reset`, check the
   first commit with `git show --stat` — it must name exactly one file. If it does not, `git
   reset --soft <base>` and redo the loop instead of living with a polluted commit.
7. **A rename is one commit with BOTH paths.** Stage the deleted old path and the new path
   together (`git add -A -- <old> <new>`); staging only the new file strands the deletion for the
   next commit.
8. **Shell/OS differences** — `git`, `gh`, and `python` are native binaries: pass native paths on
   Windows (e.g. `C:/...`, not an MSYS `/c/...` path). On macOS/Linux the usual POSIX paths work.
   Write long commit/PR messages to a file (`git commit -F`, `gh pr create --body-file`) rather
   than inlining them in a shell string, where backticks can be command-substituted.
