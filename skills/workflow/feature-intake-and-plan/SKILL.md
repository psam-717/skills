---
name: feature-intake-and-plan
description: "Plan a new feature: decision rounds, then build-ready; includes an optional autonomous Sense -> Plan -> Act -> Evaluate loop mode."
version: 1.1.0
author: psam-717
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [planning, feature, intake, workflow, design, brainstorm]
    related_skills: [plan, subagent-driven-development, test-driven-development, writing-plans]
---

# Feature Intake & Plan

## Overview

This skill encodes the process used for the psamvault-mCP hackathon features: a structured, question-driven approach to turning a feature idea into a build-ready PLAN.md.

It covers two phases before any code is written:

1. **Intake** — Summarize the feature proposal, provide key decision points with multiple-choice answers
2. **Collaborative Planning** — Continuously update PLAN.md as we brainstorm, let the user ask clarifying questions

Then hands off to `plan` and `subagent-driven-development` for execution.

## When to Use

- User says "I have an idea for a feature" or "Let's add X"
- A feature request is vague and needs structured exploration
- You need to document trade-offs and get the user's input on design decisions
- Before any implementation that affects multiple files or has design choices

**Do not use for:**
- Simple bug fixes (use `systematic-debugging`)
- One-file changes with no design decisions (just implement)
- Tasks already fully specified (skip straight to `writing-plans`)

**Not exempt, whatever the diff size:** user-facing copy, a label, a heading, an
empty state, or which door a screen opens. A two-line wording change is still a
round — it decides who the screen is for and what it promises — so the exemption
above never covers it.

## The Process

### Phase 1: Intake

When the user proposes a feature idea:

#### Step 0: Map the design tree, then compute the frontier

Before writing anything down, model the work as a **design tree**: every decision
branches into the decisions that hang off it. The **frontier** is every decision
whose prerequisites are already settled — the questions that can be asked *now*
without guessing at an answer you have not heard yet.

- Ask the whole frontier. Never ask a question whose answer depends on one that is
  still open; that question belongs to a **later round**.
- Recompute the frontier after every round: settled answers push it outward.
- **Facts are your job, decisions are the user's.** Anything discoverable from the
  repo, the docs, an installed skill, or the web gets looked up (delegate it if it
  is big); never spend a round asking the user something you can find. A lookup
  still running is an unsettled prerequisite, so only the questions downstream of
  it wait — ask the rest of the frontier now.
- Track the tree in PLAN.md (open / settled / queued) so the frontier is visible
  rather than remembered.

Step 1 writes that tree into PLAN.md: the summary, the decisions currently on the
frontier, and the questions queued behind them.

#### Step 1: Write a structured summary

Create a PLAN.md at the project root (or `hackathon/PLAN.md` if the project has one).

Before writing it, check whether PLAN.md is already the live plan for a different problem in this
checkout — another session may be working in the same clone. Read its title; if it is not yours,
never overwrite it. Write `PLAN.<topic>.md` beside it, add that name to the repo's
exclude file, and leave the other session's file untouched. Resolve the path with
`git rev-parse --git-path info/exclude`, never `.git/info/exclude`: in a linked worktree
`.git` is a file (a gitdir pointer), so the literal path fails with "Not a directory"
while the real, shared exclude list lives in the primary worktree.

```markdown
# [Feature Name]

**Status:** 🟡 EXPLORING

**Proposed by:** User
**Date:** YYYY-MM-DD

---

## Summary

[A 3-5 sentence description. What it does, why it's needed, who it's for.]

## Key Points

1. **Point A:** [One sentence]
2. **Point B:** [One sentence]
3. **Point C:** [One sentence]

## Key Decisions Needed

### Decision 1: [Title]

**Context:** [2-3 sentences explaining the trade-off]

| # | Option | Pros | Cons |
|---|--------|------|------|
| 1 | **[Option A]** | [Key pro] | [Key con] |
| 2 | **[Option B]** | [Key pro] | [Key con] |
| 3 | **[Option C]** | [Key pro] | [Key con] |

## Open Questions

- [ ] Question 1?
- [ ] Question 2?
```

#### Step 2: Ask one round — the frontier, numbered, each with a recommendation

A round is the current frontier presented together and numbered — then **a stop**.
Do not open the next round, and do not start building, until the user has answered.

- Every question carries **3+ options**, each with what it is, when it makes sense,
  and the trade-off (the psam convention).
- Every question carries **your recommendation**, marked inline. Word the question
  so a bare "yes" accepts it.
- Cap a round at about five questions, grouped by decision area, shallowest first.
  If the frontier is larger, say which questions are queued behind these: that is a
  density limit on presentation, never permission to ask a dependent question early.
- Answer with a compact table per question, not a paragraph per option. **Match the medium:** on a CLI
  or any plain-text channel markdown does not render, so write numbered options with indented `+`/`-`
  lines and one blank line between decisions — that reads as a table without pipes or asterisks.
- **No coined shorthand inside a question.** If a phrase is your own invention ("alive", "dead", "the tail"),
  define it in the same sentence in words the user already uses — "alive" means the provider has not given a
  final answer yet — or just say the plain phrase. A question the user has to decode is not a question; they
  will stop the round to ask what the words mean, which costs more than the shorthand saved.
- **And define it again, plainly, when asked.** Once a phrase is in play, a request for what it
  meant is a request for a different register, not for more detail: give a concrete timeline (who
  writes what, when it fires) and one everyday analogy, then stop. Restating the mechanism with
  more file references reads as evasion, and the next message will be a demand for plain words —
  write that message's answer first.
- **One quantity per question, and never a bare label.** Do not let one number stand for two durations (a
  deadline plus a grace on top of it), and never ask about "D2" without restating it — restate the question
  inside the options. When two durations are in play, show them as dated milestones on one worked example
  (day 0 checkout → day 3 deadline → day 6 flagged). Users map dates to behaviour; they cannot map a number
  that has just been reused for a second meaning.
- **Be ready with the one-sentence version.** If you cannot say what the plan will do in a single plain
  sentence, the design is not understood well enough to put a question to the user. Have the sentence first:
  "gone from the pending list at day 3, not gone from the database." That sentence is also the fastest way to
  settle an "are you on the same page?" check — answer the definition, then the design consequence, in that
  order.
- **A "where should this live" question is answered with rows, not prose.** When the options are data
  placements — a field on the receipt, the same field on every line item, or a new table both point at —
  open with one concrete purchase and the rows each option would create (table names, row counts), then
  name the choice. "Where does the tier live?" cannot be settled in prose; the user will stop the round
  to ask how the options differ, which costs more than the diagram would have.

Structure each choice with what it is, when it makes sense, and the trade-off:

```
**Decision: Storage approach**

Where should the data live?

1. **In-memory** — Simplest, never persists. ✓ Fast to build ✗ Lost on restart
2. **SQLite** — Persistent, zero setup. ✓ Simple ✗ Won't scale horizontally
3. **PostgreSQL** — Production-grade. ✓ Scalable ✗ Requires a database server

Which approach fits best?
```

#### Step 3: Close every fact gap, then let the user answer

Before a round goes out, close the fact gaps it exposes: read the file, check the
installed skill, search the docs, or delegate the lookup. Present decisions only.

For a design that touches access, gates, hosts, or another agent, sweep these seven
before the round — each one has killed a recommendation that looked obvious:

1. **Access, from each party's own credential.** Which repos can the other party
   actually see (`gh repo view`, the bot platform's own repo endpoint, existing
   branches it pushed)? Not what the docs or the user assume.
2. **The gate.** What CI runs, on which events, and whether it needs secrets or
   network. A gate that needs a machine awake is not a gate for unattended work.
3. **What the action triggers.** Merge → deploy / release / preview. Read the
   handler that fires, not just the workflow file: an unconditional deploy-on-push
   makes every merge a production release, which changes what "low risk" means.
4. **The hosts.** Which are always-on, which sleep, and what a sleeping host does to
   each promise in the design (initiation, polling, notification).
5. **Existing artifacts.** Labels, contract files, changelog and plan conventions
   already in the repo — reuse that vocabulary instead of inventing a parallel one.
6. **The code that will ship.** Read the branch the work will land on (`git show
   origin/main:<path>`), not only the checked-out tree: a local feature branch can sit
   several merges behind, and a plan built from its files argues about code nobody runs.
7. **The dependencies you already ship.** Before pricing a provider for a capability the
   repo "lacks", read the installed package's own type surface and README, not the
   dependency names. A multi-channel messaging SDK often carries the missing channel as
   a sibling resource (`emails.send` beside the `messages.send` you already call), so
   grepping for competitor names proves only that those names are absent. Then check
   whether its credential is already deployed: one key serving the existing channel
   usually serves the new one, which collapses the option from "new provider plus key
   plus billing" to "one template". Confirm the option names against the installed
   version rather than memory: when the package's type declarations are split or missing,
   grep its runtime (`grep -rn "sendResetPassword" node_modules/<pkg>/dist`) — the string
   sits where the feature reads it, which settles both the spelling and whether this
   version supports it at all.

Record each fact in PLAN.md as a numbered row with an **Evidence** column (the command
or file it came from). A fact with its evidence does not get re-litigated in a later
round, and the user can audit the premise instead of the conclusion.

Then close the round with an invitation that covers all three:

> These are the key design decisions I see. You can pick an option for any of them,
> ask about the trade-offs, or suggest an approach I had not considered. What would
> you like to start with?

### Phase 2: Collaborative Planning

#### Step 1: Update PLAN.md immediately

Every time a decision is made or the scope changes, update PLAN.md:

```markdown
## Decisions Made

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Storage | SQLite | No need for server, data must persist |

## Open Questions

- [x] ~~Storage approach?~~ → SQLite
- [ ] Auth method?
```

Use `patch` for targeted edits rather than rewriting the whole file each time.

When the user shelves a round before the frontier is empty ("leave that for now"), set the status line to
`⏸ PARKED <date>` and leave the open decisions, the evidence rows and the rejected alternatives in place.
A parked plan is resumable in one read; a deleted or blanked one makes the next session redo the round.

#### Step 2: When all decisions are made, transition to build-ready

```markdown
## Build Order

| Step | Feature | Depends On | Est. Time | Status |
|------|---------|-----------|-----------|--------|
| 1 | [Smallest unit] | Nothing | X hours | 🔴 |
| 2 | [Next step] | Step 1 | X hours | 🔴 |
| ... | ... | ... | ... | ... |

## Files Likely to Change

- `src/path/to/new_file.py` — [What it does]
- `src/path/to/existing.py` — [What changes]
- `tests/path/to/test.py` — [New tests]

## Acceptance Criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Risks & Mitigations

- [Risk 1] — [Mitigation]
- [Risk 2] — [Mitigation]
```

#### Step 3: Offer execution

```
"The plan is ready. Want me to:
1. **Build it now** — Follow the plan step by step
2. **Save it** — You review first, we build later
3. **Refine** — Anything to change in the plan?
"
```

### Phase 3: Handoff to Build

When confirmed, load and follow:
1. `plan` — For detailed task-level implementation plans
2. `subagent-driven-development` — For executing tasks with TDD + 2-stage review
3. `test-driven-development` — For the TDD cycle within each task

## Principles

- **Always present multiple choices** — 3+ options help the user see trade-offs they hadn't considered
- **Update PLAN.md immediately** — Every decision goes in right away, not batch-updated later
- **Let the user drive** — Present options and trade-offs, recommend when asked, but the user decides
- **Facts are yours, decisions are the user's** — look up anything the environment
  can answer rather than making the user your search engine. The complement binds just as
  hard: a fact only the user can settle — a dashboard toggle, a DNS record, a plan
  allowance, whether a feature is switched on in production — goes in the same round as
  the options, named as one checkable item, with the options it could reorder. Rank first
  and the premise arrives after the recommendation, costing both a round and the
  recommendation.
- **One round at a time** — the frontier goes out numbered, with a recommendation per
  question, and then you wait; questions downstream of an open answer belong to the
  next round
- **Done is mechanical** — intake ends when the frontier is empty: every branch of the
  design tree visited, nothing silently assumed, and the user confirms the shared
  understanding. "All decisions resolved" is not a test; an empty frontier is
- **Document rejected alternatives** — Note what was rejected and why, prevents re-litigation
- **An answer can narrow the goal — restate it, never silently redefine it.** When a choice
  undercuts a word the user used for the goal ("full-duplex" answered with a host that
  sleeps), say the reduced version plainly at the top of the next round, in their terms and
  with its cost ("duplex with a poll interval"), and let them accept or retract it. Quietly
  carrying the original word forward makes the plan promise something the design cannot.
- **A tier or ceiling is only as safe as what the action triggers** — never price a risk tier
  off the size of the diff before reading the deploy/release path it fires (see the sweep in
  Step 3).
- **Respect existing architecture** — Prefer solutions aligned with project patterns over new frameworks
- **Ship the asked-for scope; extras stay visibly optional** — when an agreed sentence carries an
  optional add-on ("and optionally a <second destination>"), implement the core as the deliverable and
  either leave the add-on switchable or name it as extra when you report. Silently folding it in makes
  the user audit something they never asked for.
- **A question is not a change request** — "why is X included?" asks for the reason, nothing more.
  Reply with the reason and stop; never flip behaviour, disable a feature, or open a patch on the
  strength of a question. Wait for an instruction.
- **When the user questions a new column, answer with the two jobs it separates.** A primary key
  identifies the record; a nullable foreign key says which login owns it. Name the sister table that
  already uses the same pattern before defending the design — they are checking the new model against
  the schema they already know, and a precedent answers faster than an argument.
- **Name a request that contradicts itself.** When the ask cannot be true as written — "a state that
  exists during setup" plus "it flips the moment creation succeeds" leaves the state never persisted —
  say so in one sentence and give the two readings it collapses into. A user cannot choose between
  options that quietly drop half of their own sentence; they can choose between two named readings.
- **Define the ticket's load-bearing word before designing around it.** "Pending", "delete", "sync" — the
  whole plan hangs off what that one word covers. State what it means in the code, list the real-world
  situations it lumps together (one dead, several money-bearing), and get the user to confirm the definition.
  When the plan's verb differs from the ticket's — "delete" becoming close-out-and-keep-the-record — say so in
  one line before planning and once more before building. Left implicit, it resurfaces as "are we on the same
  page?" after the plan is already written, and the plan gets re-litigated from the title.
- **Enumerate causes by layer before designing a policy.** For "why can this bad state happen", group
  the causes by who owns the failure: the caller never reached the counterparty / the counterparty is
  mid-flight / our own handling dropped it. Each layer needs a different remedy, and the grouping is
  what stops a one-cause fix. Present it as three short lists, not a narrative.
- **A duplicate-prevention design has three layers; price every option against all three.**
  Identity (can the surface even know who is acting?), the application check (does it count
  in-flight rows, or only completed ones?), and a database constraint (does it survive two tabs
  racing?). A UI-only option leaves the charge risk; a guard that looks only at completed rows is
  bypassed by the in-flight window; a check without a constraint is a race. Keep the symptom the
  user reported separate from the money risk — a generic "register" CTA misdirects, but the double
  charge lives in the guard's scope, so fixing only the copy prevents nothing.
- **Before designing a missing capability, check whether it already ships under another name.** "There is
  no way to X" is usually "I could not find X": half the feature is often already there as a status flag
  or a field buried in an edit dialog. Grep the schema and the public read paths for the state (`status`,
  `archived`, `hidden`, `deleted_at`) before the first round, then open the round with what exists, where it
  lives in the UI, and the exact gap left. A second mechanism for a capability that already exists becomes a
  parallel source of truth the code has to reconcile forever. Check the sibling tickets too — but read them
  as **consumers, not owners**. An open ticket that plans the same transport is rarely a prerequisite:
  whichever issue lands first defines the shared module and the other imports it, so a sibling's existence
  neither blocks the option nor makes it a duplicate build. A title with no body is not a spec and not a
  dependency — confirm with a grep for the code before pricing anything as "blocked on" it. For delete / hide / archive / cancel features,
  see `references/removal-and-visibility.md`; for "notify X when Y happens",
  see `references/notification-features.md`.
- **A ticket that names a table or system is making a checkable claim — verify the artifact exists.**
  "Read from the existing refunds", "enrollments.tier", "the coupon system" can describe code that was
  never built or lives in another repo. Grep the schema and the routes for the exact name before pricing
  the work; when it is absent, say so in the plan and make the new home an explicit decision, especially
  when a sibling ticket's data model already depends on that name. Silently mapping it onto your nearest
  table (`enrollments` → `orders`) invents a contract the other owner will discover at merge.
- **Adding accounts to a product that works without them is a gate decision at every CTA.** Once a
  "Sign in" exists, each previously-open action (browse, register, book, checkout) either keeps
  working for a guest or gains an explicit escape back to it; a gate whose auth screen offers no
  "continue as guest" quietly retires the no-account promise the product is sold on. Settle the whole
  map in the same round as "do guests keep buying?": which CTAs gate, what a signed-in visitor gets
  instead, and the exact URL each escape returns to — the action they left, never the homepage. When
  one form serves two audiences, the door carries the audience: the link that sent them and the redirect
  behind it say who is signing in, so the page needs no role toggle — a choice that changes nothing
  about the credentials only adds a way to pick wrong.
- **Removal has three independent axes: visibility, existence, and sold seats.** Decide them one at a time —
  who can see it (storefront vs the owner's dashboard), whether the row still exists, and what happens to
  anyone who already paid. Storefront removal is reversible and never touches money; destruction is a
  separate, narrow action for rows that were never sold. A guard that covers only upcoming rows leaves the
  historical ones permanently visible, so check the "past" surface explicitly.
- **Say what a protective rule does to the user's own rows.** When a rule exists to protect history ("delete
  only if it was never booked"), compute what it means for the data they are actually looking at and state it
  in the same message. Otherwise they discover mid-build that the rows they wanted gone are the ineligible ones.
- **Close a behavioural round with a per-branch table.** One row per input the system can receive,
  columns `Condition | Action | Writes`. An empty cell is an undecided branch, and a table is approved
  in one reading where three paragraphs are re-read.
- **An interpreted answer is an assumption you write down, not a question you re-ask.** Adopt the
  reading that fits the conversation, record it in PLAN.md as "assumption to confirm — one word flips
  it, the value lives in one constant", and keep moving. Blocking a round on a likely interpretation
  costs more than the correction does.
- **"No code yet" makes the deliverable documents.** Causes, decisions and PLAN.md are the output;
  do not open the editor and do not present a draft as progress. Build on an explicit instruction only.
  A ticket whose body is a bare title has no spec to implement: "let's start on it" means run the fact
  sweep and open the first round, and the code waits for the answers.
- **A prompt that goes unanswered is not an answer.** When the round is put to the user and no reply
  arrives — a question form that times out, a channel they stepped away from — the recommended option
  was not thereby accepted. Leave the plan presented and the open question named, start no file, and
  re-ask in one line when they return. Silence after a recommendation is the one signal that must never
  be read as consent; a green light has to be words.
- **"It's only copy" is still a design round.** A label, a heading or an empty state decides who a
  screen is for and what it promises — a design decision with trade-offs, not a bug fix exempt from the
  round. Show the exact words for each screen and wait. The "one-file change with no design decisions"
  exemption does not cover wording.
- **The plan is a chat deliverable, not only a file.** An instruction to start building given before the
  build-ready plan has been presented is not that instruction: write the plan into the conversation —
  decisions, schema/data changes, routes, build order, acceptance, risks — and wait for a go. A PLAN.md
  on disk is not a presentation, and "let's plan and get to work" is a request for the plan, not a waiver
  of it. Expect the user to stop you mid-edit if the first source file lands before the plan was shown.
- **A track check gets three blocks, never a recap.** When the user asks where the discussion stands
  ("what are we deliberating on?", "are we on track?"), answer in exactly this shape: SETTLED (one line
  per decision, no re-argument), OPEN (the single item plus what changing it would alter), AFTER YOU
  ANSWER (what you will do next). Anything longer invites them to re-litigate items that are already
  closed; a flat retelling of the conversation hides which one item is actually waiting on them.


## Autonomous loop mode (optional)

When the user wants the agent to drive the intake process autonomously instead of walking the
checklist above once, run the same process as repeated cycles:

```
SENSE -> PLAN -> ACT -> EVALUATE -> loop or exit
```

### Stage 1 — SENSE

1. Read the project structure — manifests, README, and the key source files in the relevant area.
2. Read the user's intent — what feature, what problem does it solve.
3. Read an existing comparable feature in full — the existing type IS the spec. Note the exact
   fields, response shapes, naming conventions, and error-handling patterns; do not design from
   scratch and do not import another project's conventions.
4. Check any notes/memory the user has recorded that affect this.
5. Produce a context snapshot: stack, patterns, feature goal, constraints.

Self-check before moving on: can you summarise the goal in 3 sentences, name the project's
language/framework/key patterns, and point at a comparable feature you have actually read? If
not, ask a clarifying question instead of guessing.

### Stage 2 — PLAN

1. Identify the frontier — every decision whose prerequisites are settled. A decision that depends
   on an open one is queued for a later cycle, not asked now.
2. Name the knowledge gaps that remain.
3. Choose the single next action for this cycle: **research**, **present** a decision round,
   **update PLAN.md**, or **hand off** if everything is resolved.

### Stage 3 — ACT

| Action | What to do |
|---|---|
| **Research** | Search the web, read the repo, or delegate research to fill a real gap. Prefer the repo and docs before asking the user. |
| **Present** | Offer 3+ options with pros/cons and a recommendation, using this skill's templates. Ask the user to pick (one round, frontier only). |
| **Update PLAN.md** | Record the decision, mark completed items, update status. |
| **Hand off** | Move to the build/plan skill when every decision is settled. |

If the action fails or returns nothing useful, mark it failed and loop back to PLAN with a
different approach.

### Stage 4 — EVALUATE

Convergence check: all design decisions resolved? PLAN.md has build order, file paths and
acceptance criteria? Open-questions list empty? User has seen and agreed to the plan?

| State | Next action |
|---|---|
| All resolved, user confirmed | Exit the loop → build phase |
| Some decisions still open | Loop back → SENSE what is left, PLAN a presentation |
| User asked a question mid-cycle | Loop back → answer, then re-EVALUATE |
| Stuck on the same decision for 3+ cycles | Escalate — tell the user and ask them to pick or ask for a recommendation |
| Research returned nothing | Loop back → different source, or ask the user for one |
| User says "I don't know, you decide" | Use the recommendation, record it in PLAN.md, continue |
| 8+ cycles | Pause, summarise what is done, ask whether to continue or wrap up |

**Exit conditions:** all decisions resolved; the user says "go ahead / build it" (continues into
the build phase); the user says stop; or the remaining decisions are purely user preference and
the recommendation has been presented. On exit without building, set PLAN.md status to READY or
PAUSED.

### Build phase (after the plan is agreed)

Do not stop at the plan when the user confirms "build it":

1. Read PLAN.md's build order, files likely to change, and acceptance criteria.
2. Read an existing comparable feature in full — mirror its naming, error handling, pagination,
   response shapes and API conventions.
3. Build layer by layer — backend first (model → schema → CRUD → routes → migration → wiring),
   then client (crypto/helpers → API client → commands/UI → wiring → list/search/export).
4. Verify each layer (syntax/import/parse) after each batch of edits.
5. Commit each layer to a feature branch with a conventional commit; push and open the PR as
   part of the deliverable rather than waiting to be asked.
6. Update PLAN.md checkboxes as steps complete and report what was built, the PR link, and next steps.

## Common Pitfalls

1. **Yes/no questions** — Always provide 3+ options with pros/cons
2. **Asking the whole tree at once** — Ask the *frontier* only: a question whose
   answer depends on an open one belongs to the next round. Dependency sets the
   order; density is only a presentation cap (~5 per round, grouped)
3. **Being the user's search engine** — a question you could have answered by reading
   the repo, a skill, or a doc is a wasted round
4. **Ignoring implementation cost** — Include estimated effort for each option
5. **Skipping the PLAN.md update** — The file is the source of truth
6. **Moving to build too early** — The frontier must be empty first, not "most decisions done"
7. **Vague PLAN.md** — Must have exact file paths, test targets, acceptance criteria
8. **Designing a capability that already exists** — "there is no way to X" usually means the affordance is
   buried; grep the state flags and the public read paths before the first round, or you plan a second
   mechanism and a second source of truth


9. **Researching forever** — cap research at 2 cycles per open decision; if you cannot find it, ask the user.
10. **Not tracking cycles** — keep an internal cycle count; at 8 cycles, pause and check with the user.
11. **Re-asking resolved decisions** — read PLAN.md's "Decisions Made" section before presenting anything.
12. **Dense presentations** — when many decisions remain, present 1–2 per cycle in a compact table per question, not paragraphs per option.
13. **Forgetting to update PLAN.md** — every decision must be written to the file before the next cycle.
14. **Designing patterns from scratch** — read the existing comparable implementation in full before adding a mirror of it.
15. **Building backend and client out of order** — backend first so its endpoints define the contract the client must match.
16. **Forgetting to create the PR** — after committing the feature branch, push and open the PR immediately; the PR link is part of the deliverable.
17. **Alembic migration parented to the wrong revision** (when the project uses Alembic) — `down_revision` must be the CURRENT head (the revision no other migration references as `down_revision`); two children of one parent create multiple heads and `upgrade head` refuses to run.
18. **Tool-specific editing hazards** — whichever editor tool you use, verify a full-file write is intended (a full-file write replaces the entire file), keep multi-line string edits small and syntax-check immediately after patching escaped backslashes, then restore from git if a patch garbles indentation.

## Verification Checklist

- [ ] Frontier is empty: every branch of the design tree visited, nothing silently assumed
- [ ] PLAN.md created with summary and key decisions
- [ ] Each decision has 3+ options with pros/cons
- [ ] User invited to ask questions or pick options
- [ ] PLAN.md updated after every decision/conversation
- [ ] All decisions resolved before build phase
- [ ] Build order, file paths, and acceptance criteria documented
- [ ] Rejected alternatives noted with rationale
- [ ] Handoff offered (build, save, or refine)
- [ ] If loop mode was used: cycle count < 8, PLAN.md status set, and user confirmed before build
