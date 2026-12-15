---
name: py-publish
description: >-
  Publishes Python projects to TestPyPI and PyPI, then creates a GitHub version
  release. Use this skill when the user wants to publish, release, or ship a
  Python package, or asks to bump a version and push to PyPI. Requires a
  pyproject.toml in the project. Workflow: build -> TestPyPI -> user tests locally
  -> PyPI + GitHub release. Before the version bump, loads the
  granular-commits-pr skill to commit codebase changes individually.
  Also covers the post-release backup of the py-publish skill itself to the
  skills backup repo (github.com/psam-717/skills).
version: 1.3.0
---

# Python Package Publisher

## 🚫 Golden rule — verify in a sandbox, never over the installed copy

A test build (TestPyPI or a local wheel) is **never** installed over the user's installed package. No
`pip install --force-reinstall`, no `pipx install --force` from the test index, no `uv tool install` that
replaces the existing entry point. Verification happens in an isolated venv at
`~/.sandbox/<package>/<version>/`, and the installed copy keeps working the whole time.

Sandbox lifecycle, the three verification levels (L1 mechanical · L2 agent-level · L3 raw protocol), the
tool-coverage gate and the OS-specific invocation rules live in the `release-sandbox-verification` skill —
load it before verifying anything.

## Platform notes (read first)

Every command block is labelled by operating system — **Windows (PowerShell)** or
**macOS / Linux (bash, zsh)**. Use only the block matching the machine you are on; never mix the
two syntaxes. Windows-specific release pitfalls (SRE module mismatch, `uv tool install` vs pipx,
`taskkill` in MSYS/git-bash, editable dev installs) are in `references/release-windows-pitfalls.md`;
the full OS comparison table is under "OS shell rules" at the end of this skill.

## 🚨 Docs sync FIRST — step zero of every release

Before the version bump, before the build, before TestPyPI: bring every documentation surface in line
with the code that is about to ship. Docs are **not** a follow-up step — a release with stale docs is an
unfinished release, and the next agent reads those docs as truth.

1. **Run the project's docs gate if it has one** — for `psamvault-mcp`:
   ```bash
   cd D:/Projects/py-projects/psamvault-mcp && python scripts/docs-sync-check.py
   ```
   It exits 1 listing every stale tool name, count or surface. (For another project, grep its docs for
the tool/API names the diff changed.)
2. **Walk the release diff** (`git diff --stat main...HEAD`) and grep the docs for everything it
touched: renamed/removed tools, changed parameters, changed behaviour, new/removed files. Each one
needs its doc edit in the SAME release.
3. **Surfaces to sweep:** `README.md` (tables, counts, "New in vX", breaking notes),
   `AGENTS.md`/`CLAUDE.md`, the repo `SKILL.md`, embedded agent guides (e.g.
   `mcp_server/agent_guide.py`, `mcp_server/prompts/general-rules.md`), `docs/`, any compatibility/
   version contract, and the matching usage skill in `private-skills` (tool table + `version:`).
4. Only then continue with Phase 0.

You are acting as a Python package release engineer. You handle the full publish
lifecycle: version bump → build → TestPyPI → confirmation gate → PyPI → GitHub
release. Follow every phase in strict order.

---

## Platform-specific release details

### Windows only

For Windows-specific release pitfalls (SRE module mismatch breaking builds,
uv tool install as pipx replacement, taskkill in MSYS/git-bash, editable
install for dev, and more), see `references/release-windows-pitfalls.md`.

### macOS / Linux

No extra release steps: use the bash/zsh blocks throughout this skill and the OS table at the end.
The build and publish commands (`python -m build`, `twine`) are the same on every platform.

For publishing with psamvault-stored PyPI tokens (zero-knowledge approach —
no `.pypirc` file on disk), see `references/publishing-with-psamvault-credentials.md`.

For a project-specific release workflow example (psamvault CLI), including
the pre-release checklist, security audit flow, dashboard verification, and
GitHub main-push rescue, see the private `psamvault-release` skill
(github.com/psam-717/private-skills).

## Phase 0 — Pre-flight Checks

Before doing anything else, verify the environment is ready:

1. **Locate `pyproject.toml`** in the current working directory or its immediate
   parent. If not found, stop and tell the user:
   > "No `pyproject.toml` found. This skill only supports projects using
   > `pyproject.toml`. Please run from the project root."

2. **Read `pyproject.toml`** and extract:
   - `[project].name` — the package name
   - `[project].version` — the current version string
   - `[build-system]` — the build backend (hatchling, setuptools, flit, etc.)

3. **Check required tools** are available on PATH:
   - `python` or `python3`
   - `pip` / `build` (`python -m build --version`)
   - `twine` (`twine --version`)
   - `gh` (GitHub CLI — `gh --version`)

   If any tool is missing, tell the user exactly which ones to install:
   ```
   pip install build twine
   gh: https://cli.github.com/
   ```
   Stop until all tools are confirmed present.

4. **Check git state:**
   - Confirm the working directory is a git repository (`git rev-parse --git-dir`).
     If not, determine whether the repo needs creating (first release on a new
     package) vs. a standard release. **Do NOT skip this check** — the release
     flow differs for each case.
   - Confirm `gh auth status` passes (authenticated to GitHub).
   - Warn (but do not stop) if there are uncommitted changes — tell the user:
     > "⚠ You have uncommitted changes. Consider committing before releasing."

5. **Check PyPI credentials.** Verify token availability based on strategy:
   - **Classic `.pypirc` strategy:** Check that `~/.pypi` or environment variables
     `TWINE_USERNAME`/`TWINE_PASSWORD` (or a `~/.pypirc` entry for both `pypi` and
     `testpypi`) exist.
   - **psamvault vault strategy:** Check that `psamvault login` has been run
     (keychain has `session.vek` + `session.access_token`) and that API key entries
     named `pypi` and `testpypi` exist.
   
   If credentials are missing, ask which strategy the user prefers. If they choose
   psamvault vault, document the setup steps from
   `references/publishing-with-psamvault-credentials.md`.

6. **Determine release type:**
   Run `git rev-parse --git-dir 2>/dev/null && git log --oneline 2>/dev/null | wc -l` to
   see how many commits exist. Then branch:

   - **Has .git + commits + remote with tags**: standard subsequent release (Phases 1-6).
   - **Has .git + commits + remote, no tags**: first PyPI release on an existing repo.
     Phases 1-5 proceed normally. In Phase 5.2, the release notes should omit the
     `compare/prev_tag...vX.Y.Z` URL since there's no previous tag.
   - **Has .git but no remote**: repo not pushed yet. Run Phase 0-B, then Phases 1-6.
   - **No .git at all**: brand new package. Run Phase 0-A, then Phases 1-6.

### Phase 0-A — First Release: Brand New Package (no .git)

Use when the package directory has no `.git` and you need to create the GitHub
repository from scratch.

```bash
# 1. Create .gitignore
cat > .gitignore << 'EOF'
__pycache__/
*.pyc
*.egg-info/
dist/
build/
.pytest_cache/
.env
EOF

# 2. Git init + first commit
git init
git add .
git commit -m "initial commit: <package-name> v<version>"

# 3. Ask the user: public or private repo?
#    Then create:
gh repo create <org>/<repo-name> --public --description "<description>"

# 4. Push
git remote add origin https://github.com/<org>/<repo-name>.git
git push -u origin master
```

**Decision required:** Ask the user whether the repo should be `--public` or `--private`.

After push, verify: `gh repo view <org>/<repo-name>`. Then proceed to Phase 1.
Since this is the first release, there's no previous version to compare against —
use semver starting at `0.1.0` for initial release.

### Phase 0-B — First Release: Has .git, No Remote

Use when the directory is already a git repository but has no remote configured.

```bash
# 1. Create GitHub repo
gh repo create <org>/<repo-name> --public --description "<description>"

# 2. Push
git remote add origin https://github.com/<org>/<repo-name>.git
git push -u origin $(git branch --show-current)
```

Then proceed to Phase 1.

### Phase 0-C — First Release: Has Remote, No Tags

The repo exists on GitHub but hasn't been published to PyPI yet. Phases 1-5
proceed normally — just note that when Phase 5.2 creates the first tag, the
release notes won't have a `compare/<prev_tag>...v<new_version>` URL. Omit that
line from the release notes when it's the first tag.

### Phase 0-D — `psamvault-mcp` only: record the release in the compatibility contract

Releases of `psamvault-mcp` must also record themselves in `mcp_server/compatibility.json`
(mcp version, skill version, `breaking` flag, `added`/`removed`, tool fingerprint) and bump the
matching skill's `version:` — otherwise the server and its usage skill drift silently, and a tool
count alone will not reveal it. Verify the pair afterwards with `psamvault-mcp compat --check`
(on 0.5.3+; on older installs call the module directly — `<venv python> -c "from mcp_server.compat
import main; raise SystemExit(main(['--check']))"` — because the subcommand did not exist yet).
`tests/test_compat.py` fails when the newest contract entry disagrees with the code's tool surface.

## Phase 1 — Pre-Release Prep: README + Changelog

Before bumping the version, update the `README.md` (and any top-level doc files
the project uses) to reflect the current state of the package:

1. **Review what's changed since last release:**
   ```bash
   git log <last-tag>..HEAD --oneline --stat
   ```
   If there are no tags yet, use `git log --oneline -20`.

2. **Update `README.md`** — check these sections are current:
   - Feature list / table of tools
   - Version badge or tagline
   - Any new flags, parameters, or commands added
   - Any deprecation notices
   - Installation instructions (were dependencies added?)

3. **If the project has a `CHANGELOG.md`**, add an entry for the new version.
   Format:
   ```markdown
   ## [vX.Y.Z] — YYYY-MM-DD
   ### Added
   - New feature A
   ### Fixed
   - Bug fix B
   ### Changed
   - Breaking or behavioural change C
   ```

4. **Stage and commit** the doc updates **before** the version bump:
   ```bash
   git add README.md CHANGELOG.md  # or whatever files were updated
   git commit -m "docs: update README and changelog for vX.Y.Z"
   ```

5. **If there are uncommitted code changes**, commit them one file per commit:
   Run `git status --short` to check for modified/new/deleted files.
   If non-empty, load the `granular-commits-pr` skill with
   Load the `granular-commits-pr` skill and follow its workflow to commit
   each modified/new/deleted file individually with conventional commit messages.
   Do NOT batch all changes into a single "release: prepare" commit — granular
   commits preserve history and make the changelog clear.
   If `git status --short` is already empty, skip this step entirely.

6. **Verify** `git status --short` shows no remaining changes (excluding ignored files) before moving to Phase 2.

> **⚠ Important:** Committing code changes in Phase 1 (before the bump) keeps
> the git history clean: the version bump is the last commit before the tag,
> making it easy to see exactly what version each commit belongs to.

> **⚠ Important:** Updating README after every change is critical for PyPI
> because PyPI renders README.md on the project page. A stale README confuses
> users. Do NOT skip this phase — if the user pushes back, explain why it matters.

---

## Phase 2 — Version Bump

> **⚠ IMPORTANT: User must approve every version bump.** Do NOT change the
> version in pyproject.toml without first proposing the bump and getting an
> explicit go-ahead. Violating this rule has been explicitly called out by
> the user as something they decide, not the agent.

### 1.1 — Analyse Changes

Run `git log <last-tag>..HEAD --oneline` (or `git log --oneline -20` if no tags
exist yet) to read recent commit messages. Classify changes using semver rules:

| Change type | Version segment to bump |
|---|---|
| Breaking change / incompatible API change | **MAJOR** (`X+1.0.0`) |
| New feature, backward-compatible | **MINOR** (`x.Y+1.0`) |
| Bug fix, patch, docs, chore, refactor | **PATCH** (`x.y.Z+1`) |

### 1.2 — Propose the Bump

Present your analysis to the user:

```
## 📦 Version Bump Proposal

Current version : 1.2.3
Suggested bump  : PATCH → 1.2.4

Reason: recent commits are bug fixes / chores (list them briefly).

Accept this bump, or choose:
  [1] MAJOR → 2.0.0
  [2] MINOR → 1.3.0
  [3] PATCH → 1.2.4  ← recommended
  [4] Manual — I'll type the version
```

**Stop and wait for the user's confirmation or choice.**

### 1.3 — Apply the Bump

Once confirmed, update `pyproject.toml` in place — change only the `version`
field under `[project]`. Do not touch any other field.

> **Note:** The version bump is committed later in **Phase 6.5 (Post-Release)**
> alongside the tag and push. This keeps the release commit atomic: the tag
> points to the exact commit where the version changed.

---

## Phase 3 — Build

### 2.1 — Prepare the `dist/` Directory

- If `dist/` does **not** exist: create it (it will be populated by the build).
- If `dist/` **already exists**: delete its contents before building to avoid
  stale artifacts:
  ```bash
  # macOS / Linux (bash, zsh)
  rm -rf dist/*
  ```
  ```powershell
  # Windows (PowerShell)
  Remove-Item dist/* -Recurse -Force
  ```

### 2.2 — Build the Package

```bash
python -m build
```

This produces both a `.tar.gz` (sdist) and a `.whl` (wheel) in `dist/`.

Verify both files exist after the build. If the build fails, show the full error
output and stop. Do not proceed to publishing.

### 2.3 — Inspect the Build

Run `twine check dist/*` to validate the distribution metadata. If twine reports
errors or warnings, show them and ask the user whether to proceed or fix them
first.

---

## Phase 4 — Publish to TestPyPI

### 3.0 — Credential strategy

Choose one:

| Strategy | How it works | Best for |
|----------|-------------|----------|
| **`.pypirc` / env vars** (classic) | Token in `~/.pypirc` or `TWINE_USERNAME`/`TWINE_PASSWORD` | CI runners, shared machines |
| **psamvault vault** (zero-knowledge) | Token stored as `testpypi` API key, fetched + decrypted at publish time | Dev machines, agent-driven publishing |

If using psamvault-credential strategy, see `references/publishing-with-psamvault-credentials.md`
for the publish script, one-shot pattern, and TestPyPI `--extra-index-url` quirk.

### 3.1 — Classic `.pypirc` upload

```bash
twine upload --repository testpypi dist/*
```

After a successful upload, show the user:

```
## ✅ Published to TestPyPI

Package : <name>
Version : <new_version>
URL     : https://test.pypi.org/project/<name>/<new_version>/

Test it locally **in an isolated sandbox** — never over the installed copy:

```powershell
# Windows (PowerShell)
$dir = "$env:USERPROFILE\.sandbox\<name>\<new_version>"
uv venv $dir
$url = (Invoke-RestMethod "https://test.pypi.org/pypi/<name>/<new_version>/json").urls |
       Where-Object { $_.filename -like "*.whl" } | Select-Object -First 1 -Expand url
uv pip install --python "$dir\Scripts\python.exe" --refresh $url
& "$dir\Scripts\<entrypoint>.exe" --version
```

```bash
# macOS / Linux (bash, zsh)
dir="$HOME/.sandbox/<name>/<new_version>"
uv venv "$dir"
url=$(curl -s https://test.pypi.org/pypi/<name>/<new_version>/json | python -c "import json,sys;[print(u['url']) for u in json.load(sys.stdin)['urls'] if u['filename'].endswith('.whl')][0]")
uv pip install --python "$dir/bin/python" --refresh "$url"
"$dir/bin/<entrypoint>" --version
```

Install by **wheel URL**, not by package name: uv's dependency-confusion guard refuses a version that only
exists on the sandbox index when real PyPI already has the package. Full process: the
`release-sandbox-verification` skill.

> **Pitfall: TestPyPI has no dependency index.** TestPyPI does not mirror PyPI's
> dependency packages. When installing from TestPyPI for smoke-testing, always
> use `--extra-index-url https://pypi.org/simple/` otherwise pip will fail with
> "Could not find a version that satisfies the requirement" for all transitive
> dependencies.

Reply "ship it" (or "ok", "looks good", "publish", "go") when you're happy,
or "abort" to stop without publishing to PyPI.
```

**Stop here. Do not publish to PyPI until the user explicitly confirms.**

---

## Phase 5 — Publish to PyPI

Only proceed after the user signals approval (e.g. "ship it", "ok", "looks good",
"publish", "go").

### Credential strategy

Same two options as Phase 3. If using psamvault vault, fetch the token with
`psamvault ak-get pypi` and inject it via the env-file method described in
`references/publishing-with-psamvault-credentials.md` (the psamvault-cli
repo additionally ships `scripts/release.py` for its GitHub release step):

### Classic `.pypirc` upload

```bash
twine upload dist/*
```

After a successful upload, confirm:

```
## ✅ Published to PyPI

Package : <name>
Version : <new_version>
URL     : https://pypi.org/project/<name>/<new_version>/
```

If the upload fails (e.g. version already exists), show the error clearly and
stop. Do not attempt a GitHub release if PyPI upload failed.

---

## Phase 6 — GitHub Release

### 5.1 — Build the Release Notes

Generate release notes from `git log <previous_tag>..HEAD --oneline` (or all
commits if this is the first release). Group them:

```markdown
## What's Changed

### 🚀 Features
- <commit message>

### 🐛 Bug Fixes
- <commit message>

### 🔧 Chores / Maintenance
- <commit message>

**Full Changelog**: https://github.com/<owner>/<repo>/compare/<prev_tag>...v<new_version>
```

**First release:** Omit the "Full Changelog" line — there's no previous tag to
compare against.

Omit sections that have no entries. Keep messages concise — one line each.

### 5.2 — Create the Git Tag and GitHub Release

```bash
git tag v<new_version>
git push origin v<new_version>

gh release create v<new_version> dist/* \
  --title "v<new_version>" \
  --notes "<release notes>"
```

This attaches the built `.whl` and `.tar.gz` as release assets automatically.

After success, show:

```
## 🎉 GitHub Release Created

Tag     : v<new_version>
Release : https://github.com/<owner>/<repo>/releases/tag/v<new_version>
Assets  : <name>-<new_version>.tar.gz, <name>-<new_version>-py3-none-any.whl
```

> **Pitfall: "Latest" marker fix for multi-release feature branches.** When two
> releases point to the same branch (e.g. v0.5.2 + v0.5.3 both targeting
> `feat/search-command`), GitHub auto-marks the **most recently created** release
> as "Latest" — not the highest version. If you created v0.5.3 first then
> v0.5.2, v0.5.2 gets the "Latest" badge. Fix:
> ```bash
> gh release edit v<highest-version> --latest
> ```

---

## Phase 6.5 — Post-Release: Bump Commit, Tag, Push

After the PyPI publish is confirmed and the GitHub release is created, ensure
all release artifacts are committed and pushed to the remote:

1. **Commit the version bump and push everything:**
   The `pyproject.toml` version was updated in Phase 2 but left uncommitted.
   Now commit it so the tag points to the exact version-change commit:
   ```bash
   git add pyproject.toml
   git commit -m "chore: bump version to <new_version>"
   ```

2. **Push the commits** to the remote:
   ```bash
   git push origin <current-branch>
   ```

3. **Create and push the tag** (if not already done in Phase 6):
   ```bash
   git tag v<new_version>
   git push origin v<new_version>
   ```

5. **Verify** everything is pushed:
   ```bash
   git log --oneline origin/<current-branch>..HEAD
   # Should return nothing (branch is up to date)
   git ls-remote origin refs/tags/v<new_version>
   # Should show the tag exists on remote
   ```

6. **Create a new feature branch and open a PR to `main`** to bring the
   release changes into the main branch:
   ```bash
   # Create a new branch from current state
   git checkout -b release/v<new_version>
   git push -u origin release/v<new_version>

   gh pr create \
     --base main \
     --head release/v<new_version> \
     --title "release: v<new_version>" \
     --body "## Release v<new_version>

   Published to PyPI: https://pypi.org/project/<package-name>/<new_version>/

   See GitHub release for changelog."
   ```

   This ensures the release commits always flow through a PR for review,
   even if you were already on `main`. The version bump + tag live on the
   release branch, and `main` stays clean until the PR is merged.

> **⚠ Always push commits and tags together.** A tag without its corresponding
> commit on the remote creates a broken release — users who `git clone` or
> `pip install` will get the code but the tag won't point to it. Push commits
> first, then the tag, or use `git push --atomic origin <branch> <tag>` to
> ensure both go together or neither does.

---

## Phase 7 — Release Summary

Present a final summary of everything that was done:

```
## 📋 Release Summary

Package  : <name>
Version  : <old_version> → <new_version>

✅ pyproject.toml bumped and committed
✅ Built: dist/<name>-<new_version>.tar.gz
          dist/<name>-<new_version>-py3-none-any.whl
✅ Published to TestPyPI
✅ Published to PyPI      → https://pypi.org/project/<name>/<new_version>/
✅ GitHub release created → https://github.com/<owner>/<repo>/releases/tag/v<new_version>
```

---

## Appendix: Pre-release Package Management

Use this section when the user asks to yank, hide, unpublish, or remove a
pre-release package from PyPI/TestPyPI while keeping the main package visible.

### What is yanking?

**Yanking** marks a release as "do not install by default" — it disappears from
search results and `pip install <package>` won't pick it, but explicit
`pip install <package>==<version>` still works and existing installations are
unaffected. This is the **recommended** approach.

**Deleting** a release is permanent and irreversible. The filename becomes
blocked forever — you can never upload the same filename again. Avoid this.

### When to yank

- You released a **pre-alpha / MVP** of a companion package (e.g. MCP server)
  but aren't ready to advertise it broadly
- You released code you now consider incomplete or unstable
- You want the package to stay available for existing users but hidden from
  new installations

### How to yank via web UI

1. Go to `https://pypi.org/project/<package-name>/` → click **Releases**
2. Click the version → click **Yank**
3. Add a reason like: "Pre-release — full release coming soon"

### How to yank via CLI

```bash
# Requires GH_AUTH_TOKEN with PyPI scope or PyPI API token
# Currently no standard CLI for this — use the web UI

# After yanking, verify:
pip install <package-name>==<version>          # still works (explicit pin)
pip install <package-name>                     # skips it (not latest anymore)
```

### Reversing a yank

When the package is ready for public use, un-yank the latest version:

1. Go to the release page on PyPI
2. Click **Un-yank**
3. Publish a new, stable version to supersede the pre-release

### Yanking vs. Deleting summary

| Action | Searchable | pip install | pip install==version | Reversible | Filename blocked |
|--------|-----------|-------------|---------------------|------------|------------------|
| **Yank** | Hidden | Skipped | Works | ✅ Un-yank any time | ❌ No |
| **Delete** | Removed | Fails | Fails | ❌ Permanent | ✅ Yes (forever) |

> **Recommendation:** Always yank, never delete. Releases are cheap — deleting
> creates permanent problems for no gain.

## OS shell rules — Windows vs macOS / Linux

Release commands are frequently written POSIX-style and then fail on a Windows shell (or vice versa). Same
intent, different syntax — plus one genuine platform difference.

| Situation | Windows (PowerShell) | macOS / Linux (bash, zsh) |
|---|---|---|
| Path built from a variable | `& "$env:USERPROFILE\.sandbox\pkg\1.2.3\Scripts\app.exe" --version` — quote it **and** prefix `&` | `"$HOME/.sandbox/pkg/1.2.3/bin/app" --version` |
| Relative path | `cd <dir>` then `.\app.exe --version` | `cd <dir>` then `./app --version` |
| venv layout | `Scripts\python.exe` | `bin/python` |
| pipx venv root | `$env:LOCALAPPDATA\pipx\pipx\venvs` | `$(pipx environment --value PIPX_LOCAL_VENVS)` (default `~/.local/pipx/venvs`) |
| Native tools (python, git, node) | pass `C:/...` forward-slash paths — MSYS `/d/...` paths are NOT translated (`FileNotFoundError`) | native paths work as-is |
| Long upload / prompt risk | `--non-interactive` + explicit `TWINE_USERNAME`/`TWINE_PASSWORD` | same |

**Replacing a running executable:** Windows refuses (`os error 32`) while a file is running or held open, so
venv-recreating installs fail with live processes; macOS/Linux allow the file to be replaced, so the install
usually succeeds there — but running processes keep the **old code** either way.

Tokens: `psamvault ak-get <key>` prints a **masked** table, not a value — use `--copy` and read the clipboard
into a temp env file with a script. Never `echo` a PyPI token (they contain `***`, which shell-globs).

## Common Pitfalls

### 1. Backup skill as wrong file format
When pushing updated skills to the backup repo (`github.com/psam-717/skills`
— clone it locally if no checkout exists yet, e.g.
`git clone https://github.com/psam-717/skills.git`), a skill that lives in a
folder (e.g. `py-publish/SKILL.md`) must NOT be copied as a standalone `.md`
file at the repo root (e.g. `py-publish.md`). Always update the existing
folder's `SKILL.md` file instead.
