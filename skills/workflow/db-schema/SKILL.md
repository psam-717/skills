---
name: db-schema
description: "Design tables, indexes, models, and DB migrations."
---

# DB Schema Skill

Designs and extends database models for Python backend projects.
Adapts to each project's existing stack, style, and conventions.

---

## Step 1 — Discover the Project's Stack

Before designing anything, read the project's existing model files.
Look for them at common locations:

```
app/models/          # per-domain files or a single models.py
app/db/models/
src/models/
models.py
```

From the existing models, identify:

| Question | What to look for |
|---|---|
| ORM | SQLAlchemy? Tortoise? raw SQL? Which style — `Column()` or `Mapped[]`? |
| Database | PostgreSQL? SQLite? MySQL? |
| Primary keys | UUID? Integer auto-increment? Something else? |
| Migration tool | Alembic? Aerich? Manual? |
| Auth pattern | JWT tokens table? Session table? API keys? |
| Timestamp style | `server_default=func.now()`? Python-side `datetime.utcnow`? |
| Encryption | Any `LargeBinary` + IV pairs? Any hashed secrets? |
| Soft deletes | `deleted_at` / `is_deleted` columns? Or hard deletes? |
| Naming conventions | Table names plural/singular? Index naming pattern? |

**Match the project's existing style exactly.** If the project uses `Column()` style, don't introduce `Mapped[]`. If it uses integer PKs, don't switch to UUIDs. Consistency beats perfection.

---

## Step 2 — Map the Existing Schema

Before adding anything new, summarise what already exists:

- List all tables and their purpose (one line each)
- Note the primary key strategy
- Note all FK relationships and cascade rules
- Note any patterns used consistently (e.g. soft deletes, encryption, audit fields)

If the user has already shared their models, extract this from what they provided.
If not, ask them to share the relevant model file(s) or describe what's already there.

---

## Step 3 — Design the New Schema

### Clarifying questions (ask only what's genuinely unclear)

- What is this table/column for? What problem does it solve?
- Is this record owned by a user or another entity? (→ FK + cascade)
- Can records be updated after creation, or are they immutable? (→ timestamps)
- Will this table grow large? What's the primary lookup pattern? (→ index design)
- Does it store sensitive data? (→ encryption or hashing strategy)
- Should deletions be hard or soft?
- Is there a uniqueness constraint — globally, or scoped to a parent record?

### Design output

Produce the full model class(es) matching the project's existing style, then:

1. **Show the model code** — complete, copy-pasteable
2. **Explain key decisions** — why each column type, index, or constraint was chosen
3. **List what else needs updating** — reciprocal relationships, `__init__.py`, registration
4. **Show the migration** — or the command to generate it

---

## Universal Design Principles

These apply across all projects regardless of stack. Apply them unless the
existing codebase has an established pattern that contradicts them.

### Primary Keys
- UUIDs preferred for distributed systems, external-facing APIs, or security-sensitive data (no enumerable IDs)
- Integer auto-increment fine for internal/admin tables or simple projects
- Be consistent — don't mix strategies within a project

### Foreign Keys
- Always define `ondelete` behaviour explicitly: `CASCADE`, `SET NULL`, or `RESTRICT`
- `CASCADE` — child records are meaningless without the parent (e.g. user's posts)
- `SET NULL` — child records can exist orphaned (e.g. posts by a deleted author, if you want to keep them)
- `RESTRICT` — prevent deletion if children exist (e.g. a category with active products)

### Evolving an Existing Schema

- **Run every test suite, not just typecheck, after a schema change.** New child tables and changed
  nullability break suites that reset fixtures by deleting the parent (`delete(users)`,
  `TRUNCATE ... CASCADE`). A default `NO ACTION` FK turns an unrelated suite red; decide `CASCADE` vs
  `RESTRICT` from what a child row means without its parent — a derived relationship cascades, financial
  history does not.
- **Grep the fixture teardown before choosing delete behaviour:** `grep -rn "delete(<parent>)\|TRUNCATE" tests/`.
  That is where the constraint is exercised first, before any production path.
- **Making a `NOT NULL` column nullable is a compile-time change in TypeScript.** `tsc` lists every
  consumer that assumed a string (message senders, notification emails, dashboards). Fix by
  reachability: guard where null is genuinely possible, and keep the type narrow where the write path
  already guarantees a value.
- **Append data backfills to the generated migration**, never a second migration:
  `INSERT ... SELECT ... ON CONFLICT DO NOTHING` to build derived rows, then
  `UPDATE ... WHERE new_col IS NULL` to link existing rows. Idempotent SQL means a re-run is a no-op.
- **Editing a generated migration desyncs its snapshot.** While the migration is unreleased, delete the
  generated `.sql` plus its snapshot, restore the journal (`git checkout <journal path>`), regenerate,
  and re-append the backfill. A hand-edited file whose snapshot no longer matches produces an empty or
  wrong next migration.
- **Drizzle hides the database's own error.** A failed read reports only `Failed query: select …`; the
  SQLSTATE and the real message sit on `error.cause` (`42703 column "x" does not exist`). Unwrap the
  cause before diagnosing. A select-all read (`db.select().from(table)`) fails as a whole when one
  declared column is absent, so a single missing column takes down every route that touches the table —
  checkout included — while the table itself looks healthy in the UI.
- **Never reuse a migration number across branches.** Two branches that each generate `0008` merge into
  a journal where only one of them exists, and Drizzle applies a migration only when its journal `when`
  is newer than the newest applied row: the earlier-timestamped file is skipped on every boot, silently,
  and its columns never appear. Once a migration is on main, further changes go in a new `NNNN` with a
  fresh timestamp. A slot the target already applied under different content needs a *repair* migration,
  never a renumber. Forensics and repair: `references/migration-state-verification.md` §5.

### Timestamps
- Use timezone-aware datetimes — never naive
- Prefer server-side defaults (`server_default=func.now()`) over Python-side (`datetime.utcnow`) — avoids clock skew
- Mutable rows: include both `created_at` and `updated_at`
- Immutable rows (tokens, audit logs, events): only `created_at` — no `updated_at`

### Sensitive Data
Two safe patterns — choose based on whether the raw value ever needs to be recovered:

| Need | Pattern |
|---|---|
| Never need raw value (passwords, tokens) | Hash with bcrypt/argon2/SHA-256; store only the hash |
| Need to recover raw value (encrypted secrets) | Encrypt with AES-256-GCM; store `encrypted_{thing}` + `iv` (12 bytes) |

Never store raw secrets, passwords, or tokens. Never store IVs without their ciphertext.

### Indexes
- Index every FK column (speeds up joins and cascade lookups)
- Index every column used in `WHERE` filters in frequent queries
- Composite indexes: column order matters — put the highest-cardinality or most-filtered column first
- Unique constraints: scope them correctly — `UNIQUE(user_id, name)` not just `UNIQUE(name)` if uniqueness is per-user
- Partial indexes: use `WHERE` conditions for flag-based tables (e.g. `WHERE revoked = false`) — keeps the index small and fast

### Boolean State Flags
- For single-use or revocable records (tokens, codes, invitations): use a `used`/`revoked` Boolean flag
- Mark as used/revoked on consumption — never delete the row; keep the audit trail
- Always pair with a partial index on the `false` case for fast active-record lookups

### Idempotency Keys for Create Endpoints
- Give each create attempt a per-attempt id (client-generated UUID in a hidden field or
  header) and store it in a nullable `request_id`-style column with a **unique index**.
- Insert with `ON CONFLICT (request_id) DO NOTHING` (Drizzle:
  `.onConflictDoNothing({ target: t.requestId })`), then select the row back by that id —
  a retried submit returns the original row instead of an error or a duplicate.
- The unique index IS the mechanism, not an optimisation: `ON CONFLICT (col)` fails with
  *"there is no unique or exclusion constraint matching the ON CONFLICT specification"*
  without it, so the index migration is a hard prerequisite of the deploying code.
- Keep the column nullable. Rows written before the feature stay `NULL`, Postgres exempts
  `NULL`s from uniqueness, and no backfill or table rewrite is needed — which also makes
  the migration safe to apply *before* the code deploys.
- The id is per **attempt**, not per session: regenerate it after a successful submit, or
  the next genuine create collides with the previous row and silently returns it.

### Naming
Apply the project's existing conventions. If starting fresh, use these defaults:

| Thing | Convention |
|---|---|
| Table names | `snake_case`, plural (`user_sessions`, `audit_logs`) |
| Column names | `snake_case` |
| FK columns | `{parent_singular}_id` (`user_id`, `org_id`) |
| Index names | `ix_{table}_{columns}` (`ix_sessions_user_id`) |
| Encrypted columns | `encrypted_{thing}` paired with `{thing}_iv` or just `iv` |
| Hash columns | `{thing}_hash` (`token_hash`, `code_hash`) |
| Soft delete | `deleted_at` (nullable DateTime) preferred over `is_deleted` Boolean |

### String Lengths (PostgreSQL / SQLAlchemy)

| Use | Type |
|---|---|
| Names, labels, slugs | `String(255)` |
| Short codes, usernames | `String(64)` |
| Hex hashes (SHA-256) | `String(64)` |
| Emails, URLs | `String(255)` |
| Unbounded text | `Text` |
| Binary data | `LargeBinary` (or sized: `LargeBinary(12)` for IVs) |

---

## SQLAlchemy Reference Patterns

### Classic `Column()` style (SQLAlchemy < 2.0 or legacy projects)

```python
import uuid
from sqlalchemy import Boolean, Column, DateTime, ForeignKey, Index, String, Text
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func

class Example(Base):
    __tablename__ = "examples"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    owner_id = Column(UUID(as_uuid=True), ForeignKey("owners.id", ondelete="CASCADE"), nullable=False)
    name = Column(String(255), nullable=False)
    notes = Column(Text, nullable=True)
    is_active = Column(Boolean, nullable=False, default=True)

    created_at = Column(DateTime(timezone=True), server_default=func.now(), nullable=False)
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now(), nullable=False)

    owner = relationship("Owner", back_populates="examples")

    __table_args__ = (
        Index("ix_examples_owner_name", "owner_id", "name", unique=True),
    )

    def __repr__(self) -> str:
        return f"<Example id={self.id} name={self.name!r}>"
```

### Modern `Mapped[]` style (SQLAlchemy 2.0+)

```python
import uuid
from datetime import datetime
from sqlalchemy import ForeignKey, Index, String, Text, func
from sqlalchemy.orm import Mapped, mapped_column, relationship

class Example(Base):
    __tablename__ = "examples"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    owner_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("owners.id", ondelete="CASCADE"))
    name: Mapped[str] = mapped_column(String(255))
    notes: Mapped[str | None] = mapped_column(Text)
    is_active: Mapped[bool] = mapped_column(default=True)

    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())

    owner: Mapped["Owner"] = relationship(back_populates="examples")

    __table_args__ = (
        Index("ix_examples_owner_name", "owner_id", "name", unique=True),
    )

    def __repr__(self) -> str:
        return f"<Example id={self.id} name={self.name!r}>"
```

---

## Alembic Migration Checklist

When using Alembic:

```bash
# Generate
alembic revision --autogenerate -m "add {description}"

# Review the generated file — always check:
# - Correct table/column names
# - Partial indexes (WHERE conditions) — autogenerate often misses these, add manually
# - ondelete cascade rules are present

# Apply and verify
alembic upgrade head
alembic check   # should report "No new upgrade operations detected"
```

Manually add partial indexes missed by autogenerate:
```python
# In upgrade():
op.create_index("ix_examples_active", "examples", ["owner_id"],
    postgresql_where=sa.text("is_active = true"))

# In downgrade():
op.drop_index("ix_examples_active", table_name="examples")
```

---

## Migration State Verification

Two separate questions, and both get answered by a command, never from memory:

1. **Is the migration set complete** for the current schema? Run the tool's own
   generate/check command on the branch under audit — `alembic check`,
   `npx drizzle-kit generate`, `prisma migrate diff` — and expect it to report *no*
   changes. Anything else means the working tree and the committed migrations disagree.
2. **Is it applied** in every environment the code runs in? Read the migration table and
   `information_schema.columns` on each target, through a credential-injected probe rather
   than the repo's `.env`.

A row *count* is not proof of application — a renumbered migration leaves the count correct and the
column missing. Merged code that references a column the deployed database lacks is a release blocker —
name the writes that break, don't file it as a status note.

Comparing two environments with each other is not verification: a defect both share — a column no
migration ever created — reads as agreement, and the check goes green on both sides. Compare the
intended schema (the checked-in schema file or its latest snapshot) against each database, by column
list, never by row count.

Recipes, probe scripts and per-tool commands: `references/migration-state-verification.md`.

## Output Checklist

Before delivering schema output, verify:

- [ ] Matches the project's existing ORM style (Column vs Mapped, PK type, timestamp style)
- [ ] FK `ondelete` behaviour is explicitly set
- [ ] Every FK column has an index
- [ ] Timestamps are timezone-aware and server-side
- [ ] Sensitive data uses hash-or-encrypt pattern — no raw secrets
- [ ] Composite unique indexes are scoped correctly (e.g. per-user, not globally)
- [ ] Partial indexes added for any boolean flag columns
- [ ] `__repr__` includes the most useful identifying fields
- [ ] Reciprocal `relationship()` shown on the parent model
- [ ] Migration command or file included
- [ ] Migration set proven complete with the tool's own generate/check command (reports no changes)
- [ ] Applied state verified on every environment the code deploys to, not just locally
- [ ] Idempotency/uniqueness migrations flagged as pre-deploy prerequisites when the code depends on them
- [ ] Any partial indexes that autogenerate would miss are called out explicitly