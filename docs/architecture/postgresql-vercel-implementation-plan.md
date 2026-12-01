# PostgreSQL and Vercel implementation plan

## Current verified state

- The server's database contract in `server/src/db/types.ts` is synchronous and SQLite-shaped: `prepare().get/all/run`, synchronous transactions, and `pragma()`.
- The default startup in `server/src/index.ts` initializes SQLite, performs synchronous migrations, creates a long-lived HTTP listener, and starts in-process schedulers and recovery loops.
- The migration runner in `server/src/db/migrate/runner.ts` creates SQLite migration metadata with `INTEGER PRIMARY KEY AUTOINCREMENT` and `datetime('now')`; migration modules accept the synchronous SQLite `Db` type.
- The legacy baseline is an irreversible SQLite migration and subsequent migration modules are written against that same contract. A PostgreSQL driver cannot safely implement this interface synchronously.
- The Dockerfile is designed for a persistent container: it starts `node server/dist/index.js`, expects a writable data directory, and exposes port 3001.
- The current Vercel runtime logs show the process trying to bind `:::80` and exiting with `EACCES`. The current project is configured as a container deployment, not a verified request-handler application.
- The linked Supabase project is healthy but has no application tables in `public`. No application schema has been installed.

## Non-negotiable migration rules

1. Keep the SQLite implementation working until PostgreSQL parity is demonstrated.
2. Do not translate the SQLite migration files in-place. Preserve them as the SQLite migration history and introduce a separate, ordered PostgreSQL migration set.
3. Do not make a synchronous facade over an asynchronous PostgreSQL driver. Convert database consumers to explicit async APIs and await every query and transaction.
4. Use parameterized queries everywhere. Avoid SQL string interpolation for values.
5. Preserve integer identifiers and foreign-key semantics deliberately; audit SQLite booleans, timestamps, JSON text, conflict clauses, and implicit rowid assumptions.
6. Keep encrypted provider secrets encrypted. The existing AES-256-GCM key must remain identical when encrypted rows are copied; never generate a replacement key during migration.
7. Never put the Supabase service-role/secret key or PostgreSQL password in browser-visible variables.
8. Enable RLS on every table in an exposed schema. Prefer a private application schema and a server-only database role if the app does not need Supabase Data API access.
9. Treat migrations and data transfer as separate phases. Take a recoverable backup, verify row counts and checksums, then perform a controlled write freeze and final delta sync.
10. Do not change production domains or database routing until preview tests pass.

## Target architecture

- Vercel: static React/Vite dashboard and stateless HTTP API handlers.
- Supabase: PostgreSQL as the authoritative persistent database.
- API database access: a reviewed Node PostgreSQL client using Supavisor transaction pooling for short-lived serverless requests. The chosen driver must be configured for transaction pooling (no session-level state and no named prepared statements).
- Scheduled work: move health checks, catalog sync, model probes, backups, cooldown cleanup, and other timers out of per-request serverless startup. Use scheduled invocations or a separately operated worker with explicit singleton/lease semantics.
- Secrets: server-only Vercel environment variables; preserve the existing encryption key as a protected secret. Do not log setup codes, API keys, or database URLs.
- Rollback: retain the prior deployment and an untouched SQLite backup until the new production path is verified.

## Implementation workstreams

### A. Database abstraction and PostgreSQL driver
- Inventory every SQL callsite and classify it as read, write, transaction, schema, or SQLite-specific.
- Replace the synchronous `Db` interface with explicit asynchronous repository/query interfaces.
- Add a PostgreSQL pool lifecycle with bounded pool size, connection timeouts, statement timeouts, SSL verification, and safe shutdown.
- Keep SQLite behind an adapter for desktop/local installs.
- Replace SQLite-only SQL (`PRAGMA`, `sqlite_master`, `INSERT OR IGNORE`, `datetime('now')`, `AUTOINCREMENT`, and SQLite conflict/JSON behavior) with portable repository operations or PostgreSQL-specific SQL.
- Convert all callers, routes, services, scripts, tests, and transaction boundaries to async.
- Add concurrency tests for request counters, quota updates, idempotency claims, key cooldowns, and cache writes.

### B. PostgreSQL schema and migration history
- Derive a canonical schema from the full legacy baseline plus every later migration.
- Create PostgreSQL migrations with explicit types, constraints, indexes, foreign keys, and deterministic seeds.
- Separate immutable catalog seed data from user-owned data.
- Define ownership and RLS policy per table; do not apply a generic policy to all tables.
- Test a fresh PostgreSQL database from zero and compare its schema and behavior to the SQLite fixture.

### C. Vercel runtime
- Export a request handler; never call `app.listen()` inside a Vercel Function.
- Initialize database access lazily and safely per warm instance.
- Remove daemon-style schedulers and long-running background pumps from request startup.
- Make static asset delivery a Vercel static build output, or route it to the Vite build artifact.
- Add request-size, streaming, timeout, and cold-start tests for the LLM proxy endpoints.
- Verify every API route, auth flow, streaming response, and admin workflow on a protected preview deployment.

### D. Data migration and cutover
- Inventory the live SQLite database and determine whether it contains user accounts, API keys, settings, usage, logs, or backup records.
- Create an encrypted backup and validate restore before copying any data.
- Transfer tables in dependency order, preserving primary keys and ciphertext; verify counts and deterministic checksums.
- Run read-only shadow comparisons before enabling PostgreSQL writes.
- Freeze writes, perform a final delta sync, switch the server-only database connection, and run smoke tests.
- Keep the previous deployment and source database available for rollback. Do not delete or rotate the encryption key during the rollback window.

## Release gates

Production cutover is blocked until all are true:

- PostgreSQL schema can be built from migrations on a clean database.
- All application tests pass against SQLite and PostgreSQL where applicable.
- No unawaited database operations remain.
- No SQLite-only SQL remains in the PostgreSQL execution path.
- API-key encrypt/decrypt round trips pass with the production encryption key.
- RLS/security review and Supabase advisors have no unresolved critical findings.
- Preview deployment has no runtime errors and all critical endpoints pass.
- Data migration row counts and checksums match.
- A tested rollback procedure exists.

## Current execution boundary

This branch records the implementation contract and release gates. It does not claim the database refactor, schema installation, data transfer, or production cutover has been performed. Those operations must follow the gates above; switching traffic before them would risk losing user data or making encrypted provider keys unreadable.
