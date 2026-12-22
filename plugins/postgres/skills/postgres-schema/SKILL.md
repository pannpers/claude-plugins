---
name: postgres-schema
description: >-
  PostgreSQL schema design choices that are hard to change once a table holds data. Use it when you create or change a table, column, type, constraint or index in DDL, choose an ID type, or review a schema design.
---

# PostgreSQL schema design

The repository's own rules (`AGENTS.md`, `schema.sql`, a schema lint script) win over this skill and may be stricter, for example on ID types or audit columns.

Read the docs of the server's major version, not the newest one: `uuidv7()` and virtual generated columns exist only from 18.

```bash
curl -sL https://www.postgresql.org/docs/<major>/datatype.html
curl -sL -A 'Mozilla/5.0' "https://wiki.postgresql.org/wiki/Don%27t_Do_This"   # the community's list of common mistakes
```

- **Time**: `timestamptz` for an instant; plain `timestamp` only for a wall-clock time with no zone.
- **Text**: `text` with a `CHECK` for a real business limit, not `varchar(n)`.
- **Money**: `numeric`, or an integer of minor units with the currency beside it.
- **Keys**: `bigint GENERATED ALWAYS AS IDENTITY`, or a UUID when IDs are created outside the database or must not be guessable. Prefer UUIDv7 for the index; it reveals its creation time.
- **Constraints belong in the database**: application checks alone race under concurrency. PostgreSQL does not index foreign keys for you.
- **A closed set of states**: do not use an enum type for a set that will shrink; a value cannot be removed without recreating the type.
- **Deletes and history**: a `deleted_at` flag must be in every query and every unique constraint. Choose it, a history table or an event table on purpose, not by habit.

Apply the DDL to a real PostgreSQL of the same major version, and run `EXPLAIN (ANALYZE, BUFFERS)` on realistic data for a new index. If no database was available, say that the DDL was not executed.
