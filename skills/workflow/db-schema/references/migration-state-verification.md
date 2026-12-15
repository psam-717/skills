---
version: 1.0.0
author: Psam
license: MIT
metadata:
  hermes:
    tags: [migrations, drizzle, alembic, postgres, verification]
    related_skills: [post-pr-merge]
---

# Migration State Verification

Two independent questions. Answer both with commands, on the branch and the database the
question is about — local state proves nothing about production, and the other way round.

## When to Use

- The user asks what a migration is for, or whether it has been applied
- Code that reads or writes new columns is merged or about to deploy
- A deploy must be signed off and the schema on the target is unknown

## 1. Is the migration set complete?

Let the project's own tool prove there is nothing left to generate:

| Tool | Command | In-sync output |
|---|---|---|
| Alembic | `alembic check` | "No new upgrade operations detected" |
| Drizzle | `npx drizzle-kit generate` | "No schema changes, nothing to migrate" |
| Prisma | `prisma migrate diff --from-schema-datasource … --to-schema-datamodel …` | "No difference detected" |

Run it from the repo root against the branch under audit (check it out, or use a
`git worktree` — do not audit `main` while sitting on a feature branch).

Drizzle inventory = `drizzle/NNNN_name.sql` files paired with `drizzle/meta/_journal.json`
entries (`idx`, `tag`, `when`). A migration file with no journal entry, or a journal entry
with no file, means the set was hand-edited and will apply unpredictably. `drizzle-kit
generate` reads only the schema files and the journal; it does not dial the database, so it
is safe to run on a machine whose environment points at production.

If the tool wants to generate a new migration while you are only auditing, discard the
generated files and confirm `git status` is unchanged — the finding is the output text, not
a new migration.

## 2. Is it applied in each environment?

Never read the connection string out of the repo's `.env`/`.env.local` to do this. Inject the
credential into a throwaway probe instead (psamvault `run_with_credential` pattern below),
so the secret never enters the transcript.

Probe script (`scripts/_mig-probe.mjs`), leaning on the `postgres` client, which Next/Drizzle
repos normally already have in `node_modules` (plain `pg` often is not installed):

```js
import postgres from "postgres";
const sql = postgres(process.env.DATABASE_URL, { max: 1, ssl: "require" });
try {
  const cols = await sql`
    select table_name, column_name from information_schema.columns
    where table_schema = 'public' order by table_name, ordinal_position`;
  const idx = await sql`select indexname, tablename from pg_indexes
    where indexname = any(${[/* index names declared in the schema */]})`;
  const mig = await sql`select id, hash, created_at from drizzle.__drizzle_migrations order by id`;
  const who = await sql`select current_database() as db, version() as v`;
  console.log(JSON.stringify({ who, mig, cols, idx }, null, 1));
} catch (e) { console.log("ERROR: " + e.message); }
finally { await sql.end({ timeout: 5 }); }
```

Run it with the credential injected:

```
mcp__psamvault__run_with_credential
  command: "node scripts/_mig-probe.mjs"
  env_var_name: "DATABASE_URL", inject_as: "env"
  site_name: "<vault site name>"
  workdir: "<repo>"
```

Migration table per stack: `drizzle.__drizzle_migrations` (one row per applied migration,
carrying the SHA-256 of the file *as it was when applied* plus that entry's journal `when` in
`created_at`), `alembic_version` (single current revision), `schema_migrations` (Rails/raw SQL).

**A row count is not proof.** Drizzle never compares hashes: it reads only the newest row and
applies journal entries whose `when` is greater than that row's `created_at`. So the question is
not "how many rows" but "is every journal entry's `when` present in the table" — a file that was
renumbered or re-edited after release can be missing while the count still looks right. §5 covers
how to prove that and what it looks like in production.

Delete the probe file afterwards and confirm `git status` shows only the known untracked
dirs.

## 3. Code-vs-environment drift (the deploy trap)

Prove that the merged code actually needs the migration:

```bash
git grep -n '<columnName>\|<camelCase>' origin/main -- src
```

If `origin/main` contains inserts/selections on columns the deployed database lacks, the
deploy is not shippable as-is — every write touching those columns fails at the database.
Report it as a release blocker and name the user-visible actions that break (creating a
lesson, issuing a gift seat, …), not just the table name.

**The direction a two-environment diff cannot see: both sides missing the same column.** Staging and
production compare green while the code needs a field neither has. Compare the *intended* schema with
each database instead. Drizzle's latest snapshot lists every table and column the code believes
exists, so it is the reference, not the other database:

```js
const latest = fs.readdirSync("drizzle/meta").filter((f) => f.endsWith("_snapshot.json")).sort().at(-1);
const snap = JSON.parse(fs.readFileSync(`drizzle/meta/${latest}`, "utf8"));
const expected = Object.entries(snap.tables).flatMap(([table, def]) =>
  Object.keys(def.columns).map((col) => `${table.split(".").pop()}.${col}`));
// diff against: select table_name || '.' || column_name from information_schema.columns
//                where table_schema = 'public'
```

Every name in `expected` that the database lacks is a column the code selects, so the first read of
that table fails — checkout included, since a select-all read needs all of them. Objects in the
database but not in the snapshot are the opposite drift (orphans left by a feature whose migration
never landed); report them, do not delete them on the strength of a diff.

## 4. Applying

`npm run db:migrate` (Drizzle) / `alembic upgrade head`, with the same injected URL. Drizzle
skips an entry when its journal `when` is not newer than the newest applied row, so a partially
migrated database receives only the pending entries *newer than that row*. An older pending entry
is ignored without an error — §5 is how that failure looks and how to repair it.

When the pending change is *additive and nullable* (a nullable column plus a unique index),
say explicitly that it is safe to apply before the code deploys: no backfill, no rewrite,
and the old code ignores the new columns. That is usually the right sequencing, because it
removes the window where the deploy lands ahead of its schema.

## 5. A merged migration that never applied (drift)

**Symptom.** Right after a deploy, a periodic job fails on every cycle with `column <table>.<col>
does not exist` (SQLSTATE 42703), while tables added by *later* migrations are present and fine. The
job's error is caught and logged, so the service looks healthy and nothing pages.

**Mechanism.** Drizzle reads the single newest row in `__drizzle_migrations` and applies a journal
entry only when `entry.when > newest.created_at`. Two branches that both generated the same number
produce one journal slot; whichever migration the target applied first (the later timestamp) wins,
and the other can never run — not on redeploy, not on a fresh boot, never. The row count still
matches the file count if the loser was renumbered out of the journal, which is why counting proves
nothing. A single file *regenerated* after release is the same collision seen from one branch: same
tag, new `when`, and a `when` that is not newer than the applied row marks the slot done while the
new statements never ran.

**Proof (read-only, in this order).**

1. Columns actually present: `select column_name from information_schema.columns where
table_name='<table>' and column_name like '<prefix>%'`. When the application surfaces
`Failed query: …`, the real error is on `error.cause` — `cause.code` 42703 names the missing
column, and the wrapper message quotes only the SQL.
2. Rows: `select id, hash, created_at from drizzle.__drizzle_migrations order by id` — `created_at`
is the journal `when`, not the wall-clock apply time.
3. Journal: `drizzle/meta/_journal.json` — list `tag` and `when` per entry.
4. Name the file behind a suspicious row's hash by hashing every historical blob:
`git rev-list --all -- drizzle` → `git ls-tree -r <commit> drizzle` → `git cat-file -p <blob>` and
SHA-256 each. A row whose hash matches a *different* file (usually one that no longer exists on main)
identifies exactly what the target ran; compare its `when` with the journal entry you expected.

**Repair.** Add the next number (`0010_…`) with the current timestamp and restate the change
idempotently — `ADD COLUMN IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS` — then let the normal boot or
migrate run apply it. Do not renumber the skipped file, and do not hand-insert a row into
`__drizzle_migrations` unless drift is being accepted deliberately: that table is what every future
migration is compared against.

**Prove the repair with the statement the app runs**, not by eyeing `information_schema`: call
`db.select().from(<table>).limit(1)` through the repo's own client. The column existing and the route
working are different claims, and the read is the one that failed.

**Then sweep the other open branches.** Any branch carrying a migration whose slot the target
already filled with a newer timestamp will be skipped the same way when it merges. Say so before
that branch goes in.

## 6. Probing a deployed app whose database is external

When the platform holds the URL as a secret and the database lives elsewhere (Fly + Neon is the
usual shape), never print the connection string into command output or the transcript. Prefer
running the probe on the machine that already has the env var. Write the script to a temp `.mjs`
file on the remote (in `/app` so `node_modules` resolves) and import it as a module — plain
`node -e "eval(...)"` cannot execute `import` or top-level `await`:

```bash
B64=$(base64 -w0 scripts/_mig-probe.mjs)   # macOS: base64 -i scripts/_mig-probe.mjs
fly ssh console -a <app> -C "node --input-type=module -e \"import fs from 'node:fs'; const p='/app/_mig-probe.mjs'; fs.writeFileSync(p, Buffer.from('$B64','base64')); try { await import('file://' + p) } finally { fs.rmSync(p, { force: true }) }\""
```

The probe script reads `DATABASE_URL` from its own process environment and prints only schema
metadata — never the URL. If you must run the probe locally instead, capture the URL silently
inside a command substitution; **never** run
`node -e "process.stdout.write(process.env.DATABASE_URL)"` as a standalone command, because it
prints the full connection string with credentials into the output:

```bash
# bash: captured into the child env only, not printed
DATABASE_URL=$(fly ssh console -a <app> -C "node -e \"process.stdout.write(process.env.DATABASE_URL)\"") \
  node scripts/_mig-probe.mjs
```

```powershell
# Windows PowerShell: same rule — command substitution captures without printing
$env:DATABASE_URL = (fly ssh console -a <app> -C "node -e ""process.stdout.write(process.env.DATABASE_URL)""")
node scripts/_mig-probe.mjs
Remove-Item Env:DATABASE_URL   # after probing; never echo the value
```

Never echo `$DATABASE_URL`, log it, or leave it exported in a shared shell. Neon and Fly Postgres
accept public TLS connections. Run the probe from the repo so `require('postgres')` resolves, or
set `NODE_PATH=<repo>/node_modules` when the script lives in a scratch directory.

`fly ssh console -C` executes the command directly with no shell, so `cd /app && …` fails with
`executable file not found`: pass a single `node` command (or use the `--input-type=module -e`
plus base64 file technique above — plain `node -e "eval(...)"` cannot run `import`/top-level
`await`). `fly logs` has no `--limit`; use `--no-tail` and filter.
