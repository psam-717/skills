# PR rules to hand a delegated coding agent

Fill the <PLACEHOLDERS> and paste verbatim. Keep it numbered and short — the agent skims.

```text
PR RULES — <REPO_OWNER>/<REPO_NAME>. Follow exactly.

0. Never commit to <BASE_BRANCH> (protected). Nothing gets pushed or opened as a PR
   until I have run the change locally and said go.

1. Branch from fresh <BASE_BRANCH>:
   git fetch origin && git switch -c <type>/<slug> origin/<BASE_BRANCH>
   type = <BRANCH_PREFIXES>. Keep it short-lived.

2. Commits: conventional commits (<COMMIT_TYPES>), one logical change per commit.
   Never commit .env files, secrets, or tooling scratch files.

3. Before pushing:
   <TYPECHECK_CMD> && <BUILD_CMD>      # both MUST pass
   (<ADVISORY_CMD> is advisory — <WHY_IT_CANNOT_GATE>, it is not a gate)
   Then show me: the branch name, `git diff --stat origin/<BASE_BRANCH>`, and how to
   run it locally with a numbered manual-test checklist. Stop and wait for my go-ahead.

4. Open the PR against <BASE_BRANCH>:
   gh pr create --base <BASE_BRANCH> --title "<type>: <summary>" --body-file <file>
   Use --body-file (never inline backticks in a quoted shell string).
   Body, plain language — lead with the problem, then the solution:
     ## Problem  — what's wrong/needed, in one or two sentences
     ## Solution — what this PR does
     ## Changed  — short bullet list of areas
     ## Testing  — what I should do to verify it by hand
     Closes #<issue-number>

5. After creating: assign the PR to <ME> and request <REVIEWER> as REVIEWER.
   Never make <REVIEWER> the assignee.

6. Do NOT merge. Wait for my approval. Once merged, the branch is
   squash-merged and deleted — if you squash-merge yourself, delete the branch.
```

After pasting, add one line naming what the agent's credentials may not allow (fork-only token →
`--add-reviewer` fails upstream) and require it to report the failure instead of skipping.

## Worked example (Aristotle)

`<REPO>` = `dwonline-academy/codebase`, `<BASE_BRANCH>` = `main`, prefixes = `feat | fix | chore |
hotfix`, gates = `npm run typecheck && npm run build`, advisory = `npm run format:check` (main already
carries violations, so it cannot gate), `<ME>` = the assigning user, `<REVIEWER>` = the maintainer.
