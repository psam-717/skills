# Notify-on-event features ("tell X when Y happens")

A recurring request class: someone should learn that something happened in the app
(a student enrolled, a payment landed, a booking was cancelled). The expensive
mistakes are duplicated infrastructure, double sends, and notification spam. Sweep
these six before the first decision round; each one changes what the options are.

## 1. Find the single funnel — the event may not be a table

The event is usually **derived**, not stored under the request's own name: "enrolled"
may mean a paid order plus active tickets, not an `enrollments` row. Trace backwards
from the visible state (the roster, the count, the dashboard card) to the writes that
create it.

Expect **more than one producer**. A paid checkout, a comp/gift/trial path, an admin
import. A hook on only the paid path silently misses every comp. List the producers as
`file:line` evidence in PLAN.md before offering any design.

## 2. Check whether the funnel is already idempotent — that guard is your hook

Look for an early return keyed on the row's final status ("already paid", "already
exists"). That guard is the exactly-once hook: put the notification write **inside the
same transaction as the state change, after the guard**. Webhooks retry and background
verify jobs re-run the same transition, so a write placed outside the guard double-fires.

If no guard exists, make the transition itself idempotent (compare-and-set on status)
rather than adding a notification-only dedupe column — one source of truth for "did this
happen", not two.

## 3. Inventory the channel from the installed SDK, not the dependency names

Read what the packages you already depend on expose, then check the **recipient record**
for the address that channel needs.

- A multi-channel provider SDK usually carries the "missing" channel as a sibling
  resource: an `emails.send` next to the `messages.send` you already call. Grepping for
  competitor names (resend, nodemailer, sendgrid, postmark) proves only that those names
  are absent — it says nothing about a provider you already ship.
- Check the credential's reach before pricing the option: a key already deployed for one
  channel often serves the others, so the cost collapses from "provider plus key plus
  billing" to "one template". A deployed-secrets listing that shows names without values
  is enough to establish this.
- The provider's own prerequisites are the remaining gate: a verified sending domain, an
  approved sender ID, a plan allowance. These are dashboard facts only the user can
  settle — put that single checkable item in the option text and re-price the moment it
  lands. Also check whether the API even has a reply-to field; without one, the `from`
  address is where a recipient's reply lands, so it must be a mailbox someone reads.
- Then check the schema for the recipient: a `notNull().unique()` contact column beats
  adding a field plus capture UI plus consent. A channel missing that leg is not one
  choice among three — it is a second project, and the options table must price it so.

## 4. Check sibling tickets before pricing shared infrastructure

An open ticket may already plan to send email or push. That is **not automatically a blocker or a
duplicate**: the two tickets usually need the same transport, not the same message. Decide who owns it —
whichever lands first creates the shared send layer (transport, sender identity, retry state), and the
other imports it and adds only its template. State in the option text that this ticket is the one
creating the layer, so the cost reads as one send module rather than a second account, and write that
boundary on the sibling's thread so a later implementer does not build a parallel transport.

## 5. Reuse the existing async pattern for external sends

Most codebases already have a background sweep with a DB flag plus an attempts column.
Reuse it: set the flag in-transaction, let the sweep send and clear it, retry to a cap.
Never put a provider call inside a payment webhook's critical path — a slow or failing
provider must not make the payment confirmation fail or time out. A record written in
the same transaction as the state change needs no queue at all.

Delivery is not a boolean. A queued send reports success before it arrives, so a notice
can be "sent" and reach nobody. Store the provider's message id and let the sweep resolve
it: delivered is done, while a bounce or complaint is a **permanent** failure — providers
suppress that address and later attempts return a 4xx that must not burn the retry
budget. Route exhausted attempts into whatever failure surface already exists (the
counter or banner a human sees) instead of inventing a second one.

**Prove the credential can read before designing the read-back.** A provider key can be scoped to
sending alone: the send returns an id while the message-status endpoint answers `401 Invalid API
key`. Probe both endpoints with the real key before the plan promises delivery tracking — otherwise
the id is a number nothing can resolve and the bounce branch is undesignable. With a send-scoped key,
name the narrowed promise: "accepted by the provider" is the strongest claim available, the id is kept
for support rather than resolution, and the read-back step leaves the build order.

## 6. Name the narrowing honestly

An in-app notification is a **badge, not an alert**: it reaches nobody who is not in the
app. Say that in the question instead of letting the ticket's word "notify" imply a push.
Recommend the in-app record when it is the only option that ships complete today, and
state plainly that email/SMS are additive later if the record carries a channel column.

## 7. When the send dies, deliver the event in the app

A foreign channel can fail for good — a wrong address, a suppression, an exhausted retry budget.
The durable record is what lets you fail **forward**: the notice the email could not carry can still
reach the recipient inside the app, so the channel stops being a single point of failure.

- **Surface the event, not the failure.** Between "3 notifications failed" and "Kwame Mensah joined
  Beginner Guitar — we couldn't email you about it", the second is the notification. The recipient
  needs the event; why it arrived here is one clause of context. Say the apology once in a header and
  let each row carry name + object + time — repeating the apology per row reads badly.
- **Only when it is genuinely dead.** While attempts remain the send is in progress, and calling it
  failed is a lie about the present. Dead means the retry cap is spent or the provider returned a
  permanent rejection — and that one state should both stop the retries and raise the row.
- **Give it a shelf life and a cap.** The recipient often cannot fix their own address in-app (no
  settings surface exists), so an unbounded strip becomes permanent furniture: recent failures only
  (about a week), a handful at most, plus a remainder count.
- **Bound the query, not the markup.** Group by the transaction (one row per purchase), count the
  objects it touched for a "+N", and put the age limit in SQL so the page does not grow with history.
- **A missing credential is a misconfiguration, not a delivery failure.** An absent or empty key
  cannot be fixed by retrying: fail it on the first attempt and say so loudly, rather than burning
  the retry budget and reporting the provider as down.

## Questions that actually change the build

- **Trigger semantics / granularity.** Every transaction (one notice listing the items)
  | first purchase per person per object | every line item. Per-line-item is the spam
  choice (a three-item order fires three times); first-purchase-only hides returning
  business. Recommend per-transaction and bundle the items into one notice.
- **Which producers count.** Paid only, or comps/gifts/trials too. If the actor and the
  recipient are the same person (a tutor granting a seat), notifying them about their own
  action is noise — exclude it and say why.
- **Scope boundary.** Only the creating event, or later state changes (refund, cancel,
  reschedule). Naming the later events as an out-of-scope follow-up keeps the PR
  reviewable; silently including them doubles the surface.
- **Read state and retention** (only if in-app): unread count, mark-read interaction,
  and how long rows live before pruning.

## Common mistakes

- Hooking the webhook handler instead of the shared state-change function that every
  confirmation path funnels through.
- One notification per ticket when one purchase created several tickets.
- Adding an email/push dependency for a repo that has no provider at all, without
  naming it as a dependency on another ticket.
- Declaring a channel absent because no competitor package appears in the dependency
  list, while the provider SDK already installed exposes it as a sibling resource.
- Treating a queued send as delivered, and treating a suppression response as retryable.
- Reporting "notified" when the row was written but nothing left the server.
