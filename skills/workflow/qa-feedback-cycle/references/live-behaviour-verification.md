# Verifying runtime behaviour in a running app

For reports the source code cannot settle: "no loading state", "it feels laggy", "the layout jumps",
"nothing happens when I click". Code first — escalate here only when the claim is about what the
running app does over time.

## 1. Settle what you can from source, and count the siblings

A missing-UI-state claim is a grep, not an experiment:

```bash
grep -rn "useFormStatus\|useActionState\|isPending\|isSubmitting\|aria-busy\|useTransition" src
```

The proof is two numbers: hits in the offending component (usually zero) and total hits in the repo
(which shows the pattern the codebase already uses elsewhere, so the fix has a house style). The same
grep lists the sibling forms sharing the defect — that becomes part of the reply.

Route transitions have their own grep set and they do not overlap with this one — see §7.

## 2. Get into the app without typing a password

Never type a password into a page for this. Mint a session through the auth API and hand the cookie
to the browser:

```bash
curl -sS -c "$D/jar" -o "$D/signin.json" -X POST 'https://<host>/api/auth/sign-in/email' \
  -H 'Content-Type: application/json' --data '{"email":"...","password":"..."}'
# Netscape jars mark HttpOnly cookies with a '#HttpOnly_' prefix — keep those lines
node -e '...split(/\t/)[6]...' "$D/jar" > "$D/token.txt"
```

Then in the browser: `Network.enable`, `Network.setCookie` with `name`, the token, `domain`,
`path="/"`, `secure=True`, `httpOnly=True`, `sameSite="Lax"`, navigate, and confirm the page renders the
account's identity text (not `/sign-in`). Run the no-cookie control too: the protected page must
redirect — otherwise you are measuring an unauthenticated render.

If a `Page.navigate` times out or the page lands on `/sign-in`, recover instead of redoing the flow:
`ensure_real_tab()` once, then `page_info()`. A restarted browser loses the injected cookie even though
the jar still holds it — re-set the cookie from the existing token and continue. Re-mint only when the
session itself is gone.

On a dev server a navigate that times out at ~5 s is usually the route compiling on demand: fetch it
once with the cookie via `curl -o file`, or set `location.href` from `js()` and poll `document.readyState`,
then continue. Anything decided by server-rendered markup — an input's `readOnly`, a conditional card, a
disabled control, a heading — is cheaper and more reliable to check in that fetched HTML than in the
browser, and it leaves no session state behind.

Scratch paths: native binaries cannot write to MSYS `/tmp`. Build them with `cygpath -m "$TMPDIR"`,
and never `-o /dev/null` with a native `curl` (it fails `(23) client returned ERROR on write` while the
status still looks plausible).

## 3. Fill a form that only exists after a click

Dialog content is mounted on open, so the SSR HTML contains no `<form>` and no `$ACTION_ID_*` to
scrape. Open the dialog, wait for it to mount, then work from `[role=dialog] form`. Set values through
the native setter so React sees them, and assert validity before clicking:

```js
const f = document.querySelector('[role=dialog] form');
const set = (n, v) => { const el = f.elements[n];
  Object.getOwnPropertyDescriptor(Object.getPrototypeOf(el), 'value').set.call(el, v);
  el.dispatchEvent(new Event('input', { bubbles: true }));
  el.dispatchEvent(new Event('change', { bubbles: true })); };
set('startsAt', '2020-01-01T10:00');
return f.checkValidity();
```

## 4. Time the click → feedback window

Click, then poll the DOM every ~40 ms and record only transitions: button label, `disabled`,
`aria-busy`, any spinner, dialog presence, alert presence, URL. Run 3–4 samples and report the range —
prod latency swings (cold request ~2–3x the warm one), and one number invites an argument you cannot
win.

```js
const b = [...document.querySelectorAll('[role=dialog] button')].find(x => x.type === 'submit');
return { btn: b ? b.innerText.trim() : 'gone', disabled: b ? b.disabled : null,
         busy: b ? b.getAttribute('aria-busy') : null,
         alert: !!document.querySelector('[role=alert]') };
```

A "no pending state" verdict looks like: the same label, `disabled=false`, `busy=null` for the whole
window, then everything flips at once when the response lands.

## 5. Pitfalls that produce wrong numbers

- **Dismiss any leftover toast before starting the clock.** Error feedback carried in the URL
  (`?notice=past`) survives the previous run, so a stale `[role=alert]` ends the next measurement at
  ~30 ms and "proves" the bug is instant. Assert no alert exists, then start.
- **The element disappearing is not a disabled state.** At the end of the wait the button is replaced
  wholesale (`gone`), which looks like a transition. Only `disabled` / `aria-busy` / label changes
  count as pending UI; report them separately from the unmount.
- **Prove a duplicate-submit defect, then clean up.** Two clicks ~100 ms apart on a future-dated form
  is the realistic impatient user; count the rows it created, check nothing references them (no child
  rows / tickets / orders), delete them, and state the before/after counts in the reply.
- **The user's own data is a fixture.** They usually create the first entity (a course, a project, a
  record) while testing; read its id from the page or the database instead of seeding your own, so
  their environment keeps matching what they expect.
- **Attribute names in SSR HTML keep React's casing.** `readOnly` renders as `readOnly=""`, so a
  case-sensitive `grep -c readonly` returns 0 and "proves" an attribute is missing. Match
  case-insensitively or print the whole `<input …>` tag before concluding; a false "the field is still
  editable" finding is worse than no finding.
- **A toast from the previous action is still on screen.** After a redirect they persist until
dismissed, so a loop that breaks on "any toast present" ends on the old one and reports the wrong
  message. Dismiss first, and identify the message by text rather than by selector.

## 6. Simulate the connection dying at submit

For "what happens when the network drops mid-save", and for any claim about the app's error handling:

1. Load the page and fill the form normally.
2. Only then `Network.setBlockedURLs` with the origin's pattern — set it before navigating and the page
   load itself fails and you have measured nothing. Clear it (`urls=[]`) when the sample ends.
3. Click and record what the screen becomes, not just that something changed: a whole-page error
   screen means the rejected action reached the **route error boundary** (`error.tsx`) — a page-level
   fallback doing a form-level job. Check what its retry control actually does: `reset()` re-renders
   the segment, it does not re-submit.
4. Confirm the probe wrote nothing. A request blocked at the client never reaches the server, so the
   row counts should be identical after the run; say so, because it is what makes the finding fair.

Report the limit of the simulation honestly: it covers the client half (`the write never happened, and
here is what the tutor sees`). The dangerous other half — insert committed, response lost — cannot be
staged this way, so reason about it from the code (insert → return value → redirect) instead of claiming
you observed it.

## 7. Route transitions: measure, don't drive

"No pending state when I switch tabs" is settled without a browser, three greps and one timed loop.

```bash
find src -name 'loading.tsx'                       # none = no route-level fallback anywhere
grep -rn 'useLinkStatus\|prefetch' src             # per-link pending, if the framework exports it
grep -rn 'usePathname' src                         # active highlight source
```

- A highlight derived from `usePathname()` cannot mark the clicked tab while the destination is still
  rendering — the tab you pressed is the one tab that shows nothing. That is the defect, stated
  precisely: not "no spinner", but "the pressed control never acknowledges".
- Check what the only `Suspense` in the tree wraps. A layout usually wraps a toast that needs
  `searchParams`; that provides no page-level fallback and is not evidence of one.
- Confirm the framework exports the pending hook before recommending it (`grep` the package's `.d.ts`
  rather than trusting memory), and read its doc page under `node_modules/<fw>/dist/docs` — it states
  the constraints (must be inside a `Link` descendant, prefetched routes skip the state).

Cost the wait per route with the session cookie already in a jar:

```bash
for r in dashboard dashboard/courses dashboard/students; do printf '%-24s' "/$r";
  for i in 1 2 3; do curl -sS -b "$D/jar" -o "$D/out.html" \
    -w ' ttfb=%{time_starttransfer}s total=%{time_total}s' "https://<host>/$r"; done; echo; done
```

Three samples per route and report the range. Dynamic routes that read cookies are exactly the case
needing a route-level fallback, so a sub-second TTFB here is already a long frozen screen on mobile.

## 8. Did the save actually show up?

For "after saving it should reload and show my item", separate the three questions — answering "it does
re-render" is not answering the report:

1. **Re-render:** after the click, poll the URL and the row list until the redirect lands; timestamp it.
   This is what disproves a caching complaint.
2. **Destination:** find the redirect target in the action. A hidden `back`/origin field means the page
   you came from wins, so a create started from a list page never reaches the entity. That is a
   navigation/confirmation defect, not a refresh defect.
3. **Slice:** grep the query behind the list for `.slice(`, `limit(`, `LIMIT`, or pagination. A hard cap
   makes a successful create invisible, and "confirmed, but not on screen" is indistinguishable from
   failure for the person who just pressed the button.

Say which of the three you proved by running and which you read from source. Do not build a six-item
fixture on the user's account to demonstrate a cap you can quote from the code — state it as derived and
let them decide.
