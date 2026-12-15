---
name: qa-feedback-cycle
description: "Use when user hand-reports app bugs: verify, then batch."
version: 2.5.0
author: Atlas
license: MIT
metadata:
  hermes:
    tags: [qa, feedback, verification, diagnosis, browser]
    related_skills: [test-account-provisioning, dogfood, diagnosing-bugs]
---

# QA Feedback Cycle

## When to Use

The user is manually testing an app and reporting issues, suggestions, or observations verbally, one
report at a time: "when I do X, Y happens", "make X better", "there's a problem with...". The loop is
verify → report back → batch → fix, and the user owns the ordering.

## Workflow

### Step 1 — User reports a finding
The user says something like:
- "I noticed that when I do X, Y happens"
- "Can we make X better?"
- "There's a problem with..."

### Step 2 — Verify before you reply, code first
Never take the report at face value and never answer from intuition. Prove it, cheapest evidence first:

1. **Read the code and name the mechanism.** Search the source tree and read the files for the component, the
   action, the state API. A claim like "there is no loading state" is settled by one grep for the
   pending API (`useFormStatus`, `useActionState`, `isPending`, `aria-busy`) across the source — the
   absence of a hit in that file, plus the count of hits elsewhere, *is* the proof.
2. **For "there is no <button> / no <option>" reports, separate the affordance from the capability.**
   Grep for the mutation (the server action or route handler) and for where it is rendered, then say
   which of the two answers you got: the capability does not exist (that is a feature request), or it
   exists one screen deeper and the report is really discoverability (that is an affordance fix). The
   issue label, the body and the fix all differ between the two, so do not blur them.
3. **When the capability does exist, check whether every layer agrees about the rule.** A guard in the
   UI but not on the server — or the reverse — is a defect in its own right and usually the most
   valuable thing you find while verifying. Read the check inside the action *and* the condition
   wrapped around the control: a page that hides an edit form once a record is finished, while the
   update path accepts edits to its text fields and only the delete path refuses, has a rule enforced
   in one layer and not the other. Name the disagreement and file it separately from the missing
   button.
4. **Escalate to the running app only when the code cannot settle it**: the claim is about timing,
   feel, visual feedback, layout, pointer/drag behaviour, a third-party script, or what the framework
   does with a rejected request. Reproduce it the way the user did and measure — a browser run is slow
   and heavy, so it is the last resort, not the default, and the user's go-ahead comes before you start
   the app at all. Recipe and pitfalls:
   `references/live-behaviour-verification.md`.
5. **A navigation pending state is not a form pending state.** For "no feedback when I switch tabs /
sections", the greps that settle it are different ones: does any `loading.tsx` exist anywhere under the
route tree, is `useLinkStatus` used (Next exports it from `next/link`, but it must sit inside a `Link`
descendant and a prefetched route skips it), and does the nav highlight come from `usePathname()` —
which cannot mark the clicked tab until the destination has already rendered. Also check what the only
`Suspense` boundary wraps: in a layout it is usually a toast that needs `searchParams`, not the page
tree, so it provides no route fallback. Quantify the dead window with `curl -w 'ttfb=%{time_starttransfer}
total=%{time_total}'` per route against the real host and skip the browser entirely.
6. **"It should refresh to show my new item" is three questions, not one.** Check each separately:
   (a) does the page actually re-render after the save — watch the row appear and time it; (b) where does
   it land — server actions usually redirect to a hidden `back`/origin field, so from a list page you
   stay on the list and never reach the entity's own page; (c) is the new item inside the rendered slice
   at all — a hard cap (`slice(0, 5)`), pagination or ordering can make a successful create invisible,
   which reads exactly like a failure. Often only one of the three is broken, and the answer is "the
   refresh already works, the destination is wrong".
7. **If you had to write data to prove it, remove it and re-confirm the counts.** Prove a duplicate
   submit by submitting twice, then delete the rows you created (check nothing references them first)
   and say so in the reply.

8. **"These two can overlap" is a data-model question, not a form question.** For any claim that two
   records can occupy the same slot — times, dates, seats, ranges — prove it by writing the
   conflicting pair, check every pair you wrote, then delete the rows. Then do two more reads before
   proposing anything: (a) whether any check exists at all
   (`grep -rniE 'overlap|EXCLUDE|tstzrange|clash' src drizzle` — the common answer is only
   "end after start"); (b) whether **production already violates the rule**, via an interval self-join
   over live rows. Existing violations decide whether a database constraint can be added at all, and a
   degenerate range usually exposes a second defect in the *input* path (a 25-hour "lesson" is a
   mistyped end date, not a lesson). Scope, enforcement options and edge cases:
   `references/conflict-and-overlap-rules.md`.

9. **"It logged me out" is usually the shell, not the session.** Before touching cookies, guards or
   the auth config, check two things with the same cookie jar: does the page's chrome render a
   signed-in label at all, and does any redirect sit on `/sign-in`? A header that hardcodes "Sign in"
   plus a blanket "already signed in" redirect produce exactly the reported logout while every
   protected route still answers `200` for that jar. Prove it by fetching the protected page *and* the
   public one with the same cookie and quoting the header link each returns. The fix belongs in the
   chrome and the redirect, not in the session plumbing.

The user's rule: verify every reported problem before responding, and answer with evidence, not
agreement.

### Step 3 — Categorise
Each entry gets a category:
- 🐛 **Bug** — Something broken or not working as expected
- 💡 **Suggestion** — Idea for improvement
- 🎨 **UI/UX** — Visual or usability feedback
- ⚡ **Performance** — Speed or reliability
- 🔒 **Security** — Security concern

### Step 4 — Record each finding where the project tracks work
**The project's issue tracker is the default home.** If the repo has GitHub Issues enabled, every
verified finding becomes an issue on the project repo (not the fork) — the user reads, prioritises and
merges from there, and will ask "are you raising these on the repo?" if the findings only exist in
chat.

```bash
gh repo view <owner>/<repo> --json hasIssuesEnabled        # check before filing
gh label list -R <owner>/<repo>                            # use the repo's own labels
gh issue create -R <owner>/<repo> --title '...' --label bug --body-file "$D/issue.md"
gh issue view <n> -R <owner>/<repo> --json number,state,labels,body   # verify after creating
```

Label from the repo's own set, by nature of the defect: behaviour that is wrong is `bug`; a control
that is simply absent is `enhancement`. Mixing the two makes the tracker useless for prioritising,
which is the only reason it exists.

Write each body to a file and pass `--body-file`: backticks inside a quoted shell string are
command-substituted and silently mangle the markdown. Body order that reads well: what happens /
reproduction / cause with `path:line` / the measured evidence / expected behaviour / related issues.
Issue numbers share a sequence with PRs, so the first issue of a repo that already has two PRs is #3 —
do not assume numbering starts at 1, and check `gh issue view` returned the body you wrote.

If the project keeps a `FEEDBACK.md` and the user asked for it, add an entry there. If the user is
running the loop in conversation — "verify first, then raise the issues, we tackle them after" — skip
the file entirely and report inline in the shape described in Step 5. Inventing a file they did not ask
for is noise, not diligence.
In file form, the entry carries:
- Entry number (sequential)
- Category
- Date filed
- Problem description in user-friendly terms
- Evidence (file paths + line numbers + relevant code snippets)
- Scope of fix (what needs to change)

### Step 5 — Continue collecting, and raise what you found
Don't fix anything yet. Just log. The reply carries two things, in this order:

1. **Verdict on their finding** plus the evidence lines that prove it (status codes, rendered text,
   measured milliseconds, `path:line`). Numbers, not adjectives.
2. **The issues you found while verifying** — the same root cause reaching sibling forms, the typed
   data lost on the error path, the duplicate write. Raise them; do not fix them.

**Split by fix boundary, not by symptom.** One root cause plus everything it makes possible is one
issue: a missing pending state, the duplicate rows it lets through, and the table of sibling forms
sharing it belong together because one pattern fixes them. A different mechanism gets its own issue —
the form being torn down with the typed input lost, notices that live in the URL. Name the dependency
in each body so whoever starts with the smaller one is not surprised.

**Close every round with the mapping.** One line per issue: their report → `#n`, each finding of yours
→ `#n`, and which of your findings you deliberately folded into a sibling issue because they share one
fix. The user asks "have you raised the ones you found too?" until that mapping exists — a chat-only
summary does not count as having raised anything, and a finding described only inside another issue's
body reads as lost to anyone reading the tracker.

Then invite the next report. The user drives the ordering and decides when the list is complete; you
do not batch-fix mid-list, and you do not "just fix this small one".

### Step 6 — When user says "I'm done"
The user signals testing is complete. At that point:
1. Push FEEDBACK.md to GitHub (when that is the convention) so the user can review everything, or, if
   the findings live as issues, confirm each one exists with its labels and that the cross-links resolve
2. Present the full list of entries with their categories
3. Ask if they want to start tackling them

### Step 7 — The fix phase: reviewable PRs, verified at every site
Once the list is closed and the user says to start, the deliverable is mergeable PRs, not one branch
with everything on it.

**He tests the running branch before the PR is opened.** Build on a branch, hand over the local
instance with a numbered retest list keyed to the findings, and wait for his confirmation; then push
and open. When a defect he reports in that pass needs a fix, commit it, restart or leave the instance
running, and tell him what to re-check — the PR link comes after his next "it's better now". The gate
lives in the `pr` skill as well, because feature work opens PRs without ever loading this one.

1. **Take the repo's rules before writing code.** Branch naming prefixes, protected `main`, approval
   count, who reviews, squash-and-delete, "reference the issue in the PR". Write those rules into
   memory the moment they are given — they outlive this task and apply to every future change in
   that repo.
2. Pull `main` first, branch with the prefix, never commit to `main`.
3. **Group fixes by mechanism, not by issue count.** One shared pattern (missing pending state plus
   the duplicate writes it allows, across every form sharing it) is one PR. A different mechanism
   (the form being torn down with its input, notices living in the URL) is another. Each PR body then
   describes one idea, and the reviewer can hold it in their head.
4. **Stack when the groups touch the same files.** Base the child branch on the parent branch and open
   its PR against the parent, stating the merge order in the body; GitHub retargets the child to
   `main` when the parent branch is deleted on merge. Prefer rebasing onto `main` when the overlap is
   only a hunk or two — a stack costs the user a merge-order instruction they have to remember.
5. **Every PR body carries:** one `Closes #n` line per issue (separate lines, or GitHub only links the
   first), what was verified locally *with the numbers*, the behaviour change the reviewer should
   object to if they disagree ("these forms now need JS"), what is deliberately out of scope, and any
   deploy step — a migration that must run before the new code serves traffic.
6. **Verify every site you touched, not just the reported one.** A fix in a shared component lands in
   N forms; exercise each one's success path and its validation-error path, plus any row-level
   control. For anything that writes, create the record, prove the new behaviour, then delete it and
   re-confirm the counts. Typecheck and build prove compilation, not behaviour — say which of the two
   you actually ran.
7. **When asked where things stand, answer with position, not narrative.** A table of
   issue → defect → severity → state → PR, then a short "still open on purpose" list. Severity is
   about what happens to a real user in production, not how much code it took. State it without the
   implementation detail; the user is asking to locate themselves, and a mechanism walk-through buries
   the answer. On GitHub a doc-only draft PR titled `milestone: …` works as that tracker, with the
   same table in its body so the answer exists off-thread too.

   Gather the review state rather than inferring it: `gh pr list --json number,state,isDraft,
   reviewDecision,reviews` and, for the detail, `gh api repos/<owner>/<repo>/pulls/<n>/comments` —
   approving reviews are frequently submitted with an empty body, so an inline comment (or its
   absence) is the only signal that a human actually read the diff. Then keep two counts apart, because
   conflating them understates the work: with every PR still unmerged, **all** the issues remain open,
   which reads as an unfixed backlog when it is a merge queue. Report "implemented + approved, awaiting
   merge" separately from "raised, no code written yet", and list the merge order.

8. **Never switch branches in the tree you handed over for manual testing.** `next dev` compiles from
   disk, so a checkout to another branch (even just to commit a status file) turns the user's session
   into different code mid-test — and they will notice before you do. Use a second `git worktree` for
   the commit, and when they ask whether the running app has the latest code, prove it from the served
   HTML (a marker that exists only in the new build) rather than from `git branch`.

9. **When the reviewer turns the milestone into a gate, satisfy the order literally.** A reviewer may
   require: everything outstanding documented, one issue per outstanding problem, every issue closed
   once fixed and verified, and only then a single PR covering the whole scope. "Solve and move all to
   close before a joint PR" means the issues are closed **first** — opening the joint PR with anything
   still open fails the gate even when the code is finished.
   - **File the items that only exist in chat or inside another issue's body.** A problem described in
     a paragraph of a sibling issue reads as never raised; those are exactly the ones the reviewer
     counts as missing.
   - **Close each with a one-line evidence comment** — what you observed (a measured window, a returned
     id, a rendered string), not how you built it. The closed issue has to explain itself after the
     branches are gone.
   - **The joint PR supersedes the component PRs, and its body says so** ("merge this one; close those
     unmerged"). Do not merge the components first — the same commits would land twice — and do not
     close an approved PR yourself; that is the owner's call to record.
   - **Keep the tracker a doc-only draft PR** and update it a final time with the joint PR link and the
     closed count, so "where are we" never depends on reading a branch.
   - A defect that surfaces during the user's manual pass on that open PR is fixed on the same branch,
     but say first that it reloads the server under them, and afterwards post the evidence as a PR
     comment — the reviewer's record must not depend on your chat reply.

## Entry Format

Each entry follows this structure in FEEDBACK.md:

```
## Entry N — Short descriptive title

- **Category:** 🐛 Bug / 💡 Suggestion / 🎨 UI/UX / ⚡ Performance / 🔒 Security
- **Filed:** YYYY-MM-DD
- **Problem:** Description of the issue in plain language.

**Evidence:**
- `path/to/file.ext` line N: relevant code/snippet

**Scope of fix:**
1. Step one
2. Step two
...
```

## Important Rules
- Do NOT fix anything during the feedback collection phase. Log and report only, even when the fix is
  obvious and small — the user decides when the list is complete.
- **Before the first report, make sure the user can actually reach the feature.** If sign-up is disabled
  and no account of the right role exists, nothing they report is trustworthy — provision one with the
  `test-account-provisioning` skill (and prove the login works) first.
- **Code before browser.** Read the source to establish the mechanism; drive a real browser only for
  claims the code cannot settle (timing, feel, rendering). A browser run per report is slow, and the
  user will push back on it.
- **A live run is opt-in, not a habit.** Boot the app or drive the browser only when the user asks for
  it ("verify it live") or after they accept an offer to; typecheck, build and unit tests need no
  permission. "Start it so I can test" scopes the run to **them** — handing over a server is not
  permission to drive it yourself, and doing so spends their attention on a test they did not request.
  Running it unasked also leaves a server and a database behind; the correction is blunt and it is
  theirs to give.
- Verify every claim before replying — don't take the user's word at face value, and don't argue from
  memory against real output.
- Be specific with file paths and line numbers in the evidence section.
- If the user reports something that's already logged, say so and avoid duplicates.
- **For an "it submits twice" report, check server-side idempotency, not just the button.** A pending
  state only covers a click that lands before the UI updates; if the insert committed and the response
  was lost, the retry is a second row however the button looks. Before crediting the UI fix, grep for an
  idempotency key, look for a `unique` constraint on the natural key, and check whether the
  insert-then-redirect path can fail silently — then list the sibling writes that would double up
  (issuing seats, queueing messages, creating parent records).
- Leave the tree and the database as you found them: no probe scripts left in the repo, no live session
  cookie lying around, no rows created by the verification itself. `git status` plus a row count is the
  proof you cleaned up.
