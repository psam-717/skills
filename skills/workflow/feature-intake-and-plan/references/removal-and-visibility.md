# Removal & visibility features

Applies when the ask is to delete, hide, archive, unpublish, cancel or otherwise take something off a
public surface. Read with the intake process: this file supplies the design shape, SKILL.md supplies the
round mechanics.

## Three axes, decided separately

| Axis | Question | Rule |
|------|----------|------|
| Who sees it | storefront / public URL / owner's dashboard | Storefront removal must not remove it from the owner's view |
| Does it still exist | row kept with a flag, or row destroyed | Destroying a row other rows point at is a data decision, not a cleanup |
| Sold seats | what happens to people who already paid | A visibility change never touches tickets, links or confirmation messages |

Ask which axis the user means before offering mechanisms. "Delete" from a user usually means "get it off
the site", and "hide" from a user sometimes means "destroy my test data".

## Visibility beats deletion

- Add a **nullable timestamp** (`hidden_at`), not a boolean and not a third value in an existing status enum:
it is auditable, and "hidden" never collides with the meaning an existing `deleted`/`archived` already has.
- Filter in **one** read function used by every public surface — `public<Thing>(id)` — and leave the
internal/owner query untouched. The same internal query is often reused for pickers, move targets and
reports; widening it hides rows the owner still needs.
- Enforce on the **write** path as well: a stale tab or bookmarked form must be rejected by the
create/checkout server action, not merely absent from the page.
- Hiding must be allowed at any lifecycle stage, including past/ended rows. That is the only thing that
clears data created by earlier testing.

## Hard-delete eligibility

- Only when no dependent row has ever existed. Check **every** status (`pending`, `active`, `void`, `failed`),
because an abandoned attempt leaves rows behind even though nothing was sold.
- State the consequence for the user's existing data in the same message as the plan: "the rows you created
while testing have paid orders, so they will be archive-only, never deletable." Otherwise it surfaces
mid-build as a surprise.
- The confirmation copy names what else goes (child rows), and says it is the only action without an undo.

## Surfaces to sweep before calling it done

Public list · public detail page (direct URL must 404) · selection/checkout form · the write action ·
owner's list · owner's detail page · the "past / previous / history" block · search, export and reports ·
any email or SMS that references the row.

The buyer's own access page must deliberately **not** filter: already-paid access survives hiding. Write
that down in the plan so a later cleanup does not "fix" it into a bug.

## Traps

- **Past rows.** A guard written as "only future ones" leaves history visible forever — which is exactly
what untended test data looks like. Check the history block explicitly, in both directions (create and hide).
- **Mirror vocabulary.** The database says `archived`, the course action says Unpublish, the per-lesson
action says Hidden. Pick one word per level and keep every string in a single notice/copy map.
- **Counts and money.** Reports read paid rows, not visibility, so hiding never changes earnings. Decide
whether that is intended and say so in the plan rather than leaving it to be discovered.
- **A payment landing after the hide.** If the payment handler honours confirmed money (it should), a
hide that races an in-flight checkout still ends in a valid seat. Accept it, and say why in the risks.
