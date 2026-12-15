# Custom AI Coding Skills

A collection of reusable, agent-agnostic skills that level up coding work — from test-driven
development and planning to releases and security audits. Works with any AI coding agent
(Claude Code, Codex, Cursor, Gemini CLI, Hermes, and 70+ others).

[![skills.sh](https://skills.sh/b/psam-717/skills)](https://skills.sh/psam-717/skills)

## Install

This repo is published on the [skills.sh](https://skills.sh) registry. Install any skill using the
`npx skills` CLI.

### Install a single skill

```bash
npx skills add psam-717/skills --skill <skill-name>
```

For example:

```bash
npx skills add psam-717/skills --skill master-reviewer
```

### Install multiple skills

```bash
npx skills add psam-717/skills --skill master-reviewer --skill tdd-enforcer
```

### Install all skills

```bash
npx skills add psam-717/skills --skill '*'
```

### Install for a specific agent

```bash
npx skills add psam-717/skills --skill '*' -a claude-code
```

### Install globally (available across all projects)

```bash
npx skills add psam-717/skills --global --skill master-reviewer
```

### Non-interactive (CI/CD friendly)

```bash
npx skills add psam-717/skills --skill master-reviewer -g -a claude-code -y
```

### List all available skills without installing

```bash
npx skills add psam-717/skills --list
```

---

## Skills

All skills in this public repo live under `skills/workflow/` — general engineering workflows that
apply to any project, written to be portable across agents.

| Skill | What it does |
|---|---|
| **changelog-unreleased-workflow** | Maintain `CHANGELOG.unreleased.md` on any project: read a PR, add entries, open a separate changelog PR. |
| **code-breakdown** | Beginner-friendly walkthrough of an entire codebase — structure, data flow, key code. |
| **code-review-debugger** | Full codebase review and debugging session; reports bugs first and fixes only approved ones. |
| **db-schema** | Designs, extends and reviews database schemas and migrations, adapting to the project stack. |
| **docs-generator** | Keeps README and inline comments in sync with the code. |
| **feature-intake-and-plan** | Turns a feature idea into a build-ready PLAN.md through structured decision rounds (includes optional autonomous loop mode). |
| **granular-commits-pr** | One conventional commit per changed file → fresh branch → structured PR (interactive or unattended). |
| **less-technical** | Rewrites a technical answer in plain language without changing the facts. |
| **master-reviewer** | Three-round PR review loop with auto-submitted reviews and a merge gate. |
| **post-pr-merge** | Generic post-merge verification: merge proof, tests, deploy/live check, hygiene and report. |
| **py-publish** | Python package release pipeline: version bump → build → TestPyPI → user gate → PyPI → GitHub release. |
| **qa-feedback-cycle** | Hand-reported QA findings: verify first, batch, then fix with reviewable PRs. |
| **security-auditor** | Focused codebase security audit with a prioritised report and approved surgical fixes. |
| **tdd-enforcer** | Strict red-green-refactor test-driven development cycle. |
| **web-vulnerability-analysis** | Full web pentest: recon, auth, injection, access control, exploitation and severity-rated report. |

---

## Usage

Each skill is a self-contained directory (`SKILL.md` plus any `references/`, `scripts/`,
`templates/`). Load it and say what you need:

> "Run `security-auditor` on this project"
> "`tdd-enforcer` — write tests for the auth module"
> "`py-publish` — bump to v1.2.0 and release"
> "`/master-reviewer` on PR #8"
> "Analyze this URL for vulnerabilities: https://example.com"

## Structure

```
skills/
├── README.md
├── package.json
├── .claude-plugin/plugin.json
└── workflow/
    ├── changelog-unreleased-workflow/SKILL.md
    ├── code-breakdown/SKILL.md
    ├── code-review-debugger/SKILL.md
    ├── db-schema/SKILL.md
    ├── docs-generator/SKILL.md
    ├── feature-intake-and-plan/SKILL.md
    ├── granular-commits-pr/SKILL.md
    ├── less-technical/SKILL.md
    ├── master-reviewer/SKILL.md
    ├── post-pr-merge/SKILL.md
    ├── py-publish/SKILL.md
    ├── qa-feedback-cycle/SKILL.md
    ├── security-auditor/SKILL.md
    ├── tdd-enforcer/SKILL.md
    └── web-vulnerability-analysis/SKILL.md
```

## Updating

```bash
npx skills update
npx skills update tdd-enforcer
```

## Removing

```bash
npx skills remove tdd-enforcer
```

## License

MIT — personal collection.
