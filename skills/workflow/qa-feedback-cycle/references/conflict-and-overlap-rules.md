# Slots, conflicts and overlaps

For reports of the shape "I can book two things at the same time", "these dates clash", "two seats in
one slot". The claim is almost always true at the data layer and false at the UI layer — the work is
deciding what the rule should be and where it has to live.

## 1. Prove it, then remove the proof

Write the conflicting records through the real code path, not by hand-inserting rows, then read them
back and evaluate every pair:

```ts
const overlap = a.start < b.end && b.start < a.end;   // half-open: touching is NOT an overlap
```

Cover three shapes before you conclude anything:

| shape | why it matters |
| --- | --- |
| same parent, same slot | the obvious case |
| same owner, **different** parent | the one a per-parent rule misses and the real-world rule forbids |
| one record ending exactly when another starts | must stay legal; an inclusive comparison rejects it |

Then delete the rows and say so. A conflict claim proven with leftover fixtures is not proof, it is
new data the user has to find later.

## 2. Two reads that change the plan

```bash
grep -rniE "overlap|EXCLUDE|tstzrange|clash" src drizzle      # does any check exist?
```

Typical existing validation is only "end after start" and "not in the past" — say that explicitly
rather than "no validation", because it explains why the form still feels guarded.

Then audit the **live** database, read-only, with an interval self-join on the owner key and a filter
for soft-deleted rows:

```sql
select a.topic, a.starts_at, a.ends_at, b.topic, b.starts_at, b.ends_at
from sessions a join sessions b on a.id < b.id
join parents pa on pa.id = a.parent_id
join parents pb on pb.id = b.parent_id
where a.deleted_at is null and b.deleted_at is null
  and pa.owner_id = pb.owner_id
  and a.starts_at < b.ends_at and b.starts_at < a.ends_at;
```

Print full timestamps, not `HH:mm`: a pair that looks impossible in one day is usually one record
spanning days. Two outcomes matter — existing violations mean a database constraint **cannot be added
until those rows are fixed**, and a degenerate range (a 25-hour lesson, an end before the start)
means the input path has its own defect.

## 3. Decide the rule before writing code

| question | default answer | why it changes the fix |
| --- | --- | --- |
| Whose conflict is it? | per **owner** (the tutor/doctor/room), across all their parents | a per-course rule lets the worst case through: the same person in two places at once |
| Is touching allowed? | yes — end == start of the next | boundaries are the most common false positive |
| Do deleted rows block? | no | soft-deleted records must be excluded from the constraint, not just the query |
| What about updates? | same rule when the slot changes | a create-only check is bypassed by editing a record into the occupied slot |
| Maximum length? | ask | a sane cap catches mistyped end dates that no overlap rule sees |

## 4. Enforcement options

| option | covers | cost | weakness |
| --- | --- | --- | --- |
| Application check before insert | the normal path | ~30 lines, no schema change | two simultaneous submits can both pass |
| Database exclusion constraint | every path, forever | needs the owner key denormalised onto the child row (backfill + partial index `WHERE deleted_at IS NULL`) | fails to create while bad rows exist |
| Form-level prevention (mark busy slots, suggest the next free one) | the experience | needs that day's schedule in the dialog | not enforcement — pair it with one of the above |

Recommend **application check + form prevention** for the milestone and the constraint as hardening,
because a constraint alone still shows the clash only after the click and a check alone still races.

Postgres shape, once the owner key is on the row:

```sql
ALTER TABLE sessions ADD CONSTRAINT no_overlapping_slots
  EXCLUDE USING gist (owner_id WITH =, tstzrange(starts_at, ends_at) WITH &&)
  WHERE (deleted_at IS NULL);
```

## 4a. When you ship the form-level prevention

Prevention is only prevention if it stops the submit. A dialog that shows "this overlaps X" while the
Create button still works gets reported as a defect — "it created it anyway, grey out the button" — so
gate the control on the same condition that renders the message (`disabled={Boolean(warning)}`), state
in the panel that the action stays disabled until the input changes, and prove it: click the disabled
button, confirm the dialog stays put and a row count taken before and after is identical, then choose
the suggested slot and confirm the button re-enables without a reload.

Keep three layers distinct in the report, because the user will ask which ones are covered:

| layer | what it stops | what it does not |
| --- | --- | --- |
| Disabled submit + inline warning | the tutor making the mistake in front of them | a stale page, a second device, or a direct call |
| Application check in the action | any request, whatever the UI believed | two simultaneous submits (without a lock or constraint) |
| Exclusion constraint | everything, forever | nothing — but it fails to create while bad rows exist |

A disabled button computed from a schedule fetched at page load goes stale; say so rather than
letting the user discover it. Failing safe (disabled until reload) is the right default for a guard
the user just asked for.

## 5. What the user gets to decide

Bring these as questions, not assumptions: rule scope (owner-wide vs per parent), whether the
maximum-length cap is wanted and at what value, whether the constraint ships now or later, and what to
do with the rows that already violate the rule. Do not silently "fix" production data that the
overlap audit surfaced — those records may be real lessons with students attached.
