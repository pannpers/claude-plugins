---
name: go-postgres
description: >-
  Go code that talks to PostgreSQL through pgx v5: transactions, error mapping, NULL, enum types, pool size. Use it when you write or edit a repository or store file with SQL, or code that uses pgx, pgxpool or pgconn.
---

# PostgreSQL with pgx

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, the linter configuration) and the code next to yours win over this skill. Read one existing repository file for how it scans rows, represents NULL, places transactions and maps errors.

Run `go doc github.com/jackc/pgx/v5` (and `.../pgxpool.Config`, `.../pgtype`) inside the module, so that the docs match the version in use.

- **Transactions**: use `pgx.BeginFunc` or `BeginTxFunc`. A hand-written `Begin`/`Commit` must check the error `Commit` returns, because that is where a serialization failure appears. The layer that holds the business rule owns the boundary.
- **Rows**: check `rows.Err()`, or use `pgx.CollectRows`, which does; iteration errors surface only there.
- **Errors**: `pgx.ErrNoRows` becomes the caller's own not-found error. Map constraint violations by `pgconn.PgError.Code` (`23505` unique, `23503` foreign key), not by message, and keep the original as the cause.
- **Enums and domain types** must be registered on each connection before they can be scanned: `conn.LoadType` or `LoadTypes` in `pgxpool.Config.AfterConnect`.
- **`CopyFrom`** is fastest for many rows but bypasses `ON CONFLICT`.
- **Pool**: size `MaxConns` from what the database allows across all replicas of the service, not from one replica's CPU count.

Run the tests against a real PostgreSQL; mocks catch no SQL error, wrong type or constraint. If no database was available, say that the SQL was not executed.
