---
name: less-technical
description: "Use when psam asks for a less technical explanation."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [explanation, plain-language, communication, layman]
    related_skills: [code-breakdown, docs-generator, wait-what]
---

# Less-technical explanations

Rewrite a technical answer so a smart person from outside this field can follow it,
without changing what is true. The reader is not uninformed - he is outside this
domain. Assume he can read code and use git; do not assume he knows this system's
vocabulary or mechanics. Explain the domain, not programming basics.

## When to use

- psam writes `/less-technical ...` - treat everything after it as the subject
- "explain it like I'm not an engineer", "in plain English", "too technical",
  "what does this actually mean?"
- he says an explanation did not land, or asks what something means "for me"
- the subject is a PR comment, a bug, an error, a log, an architecture choice or a
  release note that has to be understood before a decision

Do not use it to teach a codebase from scratch (`code-breakdown`), to write user
documentation (`docs-generator`), or to re-pitch a message that missed for reasons
other than jargon (`wait-what`).

## The one rule

Simplify the language, never the facts.

Every sentence in the plain version must still be true, and the risk must point the
same way as in the technical version. If a fact cannot survive simplification, keep
the necessary detail and simplify around it. Never trade accuracy for smoothness.

## How to work

1. **Find the one sentence that matters.** Answer "what does this mean for me?"
   first. If you cannot state it in one sentence, you do not understand the thing
   well enough to explain it - go back to the source.
2. **Re-read the source before rewriting.** For a PR comment, an error or a log,
   verify the specifics (who, when, what failed, what was tested). Do not explain
   from memory, and do not soften or harden a claim in translation.
3. **Drop the machinery, keep the meaning.** Keep the outcome, the cause, the
   consequence and the next action. File names, function names, flags and tool names
   are usually machinery. Move them to one short `For reference` line when the reader
   needs them to act; otherwise omit them.
4. **Use one concrete picture, not many.** A good analogy maps onto the mechanics and
   you say where it stops mapping. A decorative analogy invites wrong conclusions.
5. **Say who is affected and how bad it is.** Lost work, broken build, silently wrong
   output, or cosmetic - name it plainly, do not leave the reader to infer it.
6. **End with one next action and who owns it.** Not a menu, not a status list.

## Default shape

    Bottom line: <one sentence: what this means for you>

    What happened: <3-6 short sentences or bullets, in time order>

    Why it matters: <1-3 bullets on the user or product consequence>

    What it does not mean: <optional, only to kill the likely misreading>

    Next step: <one action, one owner>

Only when the detail is needed to act, add a clearly separated block:

    For reference: <paths, numbers, identifiers, or the technical summary>

## When the subject is a review comment

A comment on a PR mixes three things that must stay separate in the plain
version, in this order:

1. **What the person observed** — a run, a measurement, a reproduction. Report it
   as fact only if they did it.
2. **What they explicitly did not test** — "still applies" is not "works". Say so
   in the same sentence as the result, never in a later caveat.
3. **Their objection or ask** — a question, a blocker, or a request to change a
   policy. Name which; the next action depends on it.

If their wording uses a term that sounds broader than it is (a status word in a
log or receipt), decode it before explaining the objection. A reader who takes
"partial" to mean "some files came back" will misread the whole thread.

## Word rules

- One idea per sentence; aim for under 20 words.
- Active voice: "the updater threw the edits away", not "the edits were discarded".
- No "simply", "just", "basically", "obviously" or "of course".
- Expand every acronym on first use; if it is not needed to act, delete it.
- A technical term is allowed only when it names the thing being discussed, and it
  gets a 5-10 word gloss in plain words on first use.
- No nested parentheses and no multi-clause conditions; split them into sentences.
- Prefer "about 12" to false precision, but keep the exact number when a decision
  depends on it.
- "I do not know" and "we have not tested that" are allowed; do not dress them up.

## Never do this

- Do not make a real blocker sound like a minor note. If work cannot proceed, the
  first line says so.
- Do not explain the proposed fix before the reader understands the problem.
- Do not replace jargon with different jargon.
- Do not stretch an analogy past the point where it lies.
- Do not add claims the technical version did not make.
- Do not be condescending ("imagine you have never seen a computer").
- Do not flatten "what the code does", "what we believe it does" and "what we
  verified" into one confident statement.

## If he asks for simpler again

Drop a layer; do not reword the same text. Remove file names, mechanisms and tool
names, and keep only what happened, what it costs and what to do. If it is still
unclear, replace the analogy instead of adding explanation.

## Check before sending

- [ ] Observed, inferred and untested are visibly separate (review comments)
- [ ] First line answers "what does this mean for me?"
- [ ] Every remaining technical term is glossed once, or moved to the reference line
- [ ] Numbers, names and risk direction match the source
- [ ] No sentence becomes false when read literally
- [ ] Exactly one next action
- [ ] Read-aloud test: a smart non-engineer follows it once, without re-reading

## Worked example

Technical: "The autostash restore is a three-way merge; a conflicting path aborts the
whole tree, so `_reset_hard` discards the paths that already merged."

Less technical:

    Bottom line: an update can throw away all of your local edits when only one file
    clashes.

    What happened: before updating, Hermes packs your edits away so the new code can
    land cleanly. Afterwards it unpacks them. If a single file no longer fits, the
    old behaviour threw the whole unpacked pile away instead of keeping the files
    that did fit.

    Why it matters: one awkward file could silently remove fixes you had already
    made, and the app would then run without them.

    Next step: keep the files that unpacked cleanly, and set aside only the one that
    clashed.
