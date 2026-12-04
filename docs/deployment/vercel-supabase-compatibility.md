# Vercel + Supabase compatibility assessment

**Repository:** `sawroop1242/freellmapi`  
**Assessment date:** 2026-12-01  
**Target Supabase project:** `veajxzykcadzqlefnbem` (`us-east-1`, PostgreSQL 17.12)  
**Scope:** Source inspection and deployment architecture assessment. No application schema or production data was changed.

## Executive decision

FreeLLMAPI cannot be made production-safe on Vercel by adding Supabase environment variables alone. The current server is a persistent Node.js/Express process backed by a synchronous SQLite contract. It runs startup migrations and initializes multiple in-process schedulers and background workers. Vercel Functions are request-scoped/serverless and do not provide a durable local SQLite filesystem or a continuously running process.

A proper conversion is a multi-stage port, not a connection-string swap. Until the port is complete, keep the existing SQLite deployment as the source of truth and do not point production traffic at an empty Supabase database.

## Verified repository facts

- Default branch inspected: `main`.
- Database implementation: `server/src/db/index.ts`, `server/src/db/types.ts`, `server/src/db/node-sqlite.ts`.
- The `Db` contract is synchronous: `prepare().get/all/run`, `exec`, synchronous `transaction`, and SQLite `pragma`.
- The default runtime driver is `better-sqlite3`; Android/Termux uses Node's `node:sqlite` adapter.
- The migration runner in `server/src/db/migrate/runner.ts` uses SQLite DDL and SQLite migration metadata (`sqlite_master`, `AUTOINCREMENT`, `datetime('now')`, `INSERT OR IGNORE`, `PRAGMA`, etc.).
- There are 59 migration files, including a 133 KB legacy baseline. Later migrations also use SQLite-specific SQL and migration assumptions.
- `server/src/index.ts` calls `app.listen()`, starts health/catalog/cooldown/model probes, backup jobs, cleanup, and other scheduled background work in-process.
- The application stores encrypted provider credentials and dashboard authentication/session state in its own database. Moving data requires preserving the encryption key and validating decryption; changing the key would make existing encrypted provider keys unreadable.
- The Supabase project was confirmed active and reachable. Its `public` schema currently contains zero application tables and there are zero Supabase CLI migration records. Supabase platform-managed schemas/extensions are present. No public RLS policies exist because there are no public application tables yet.

## Main blockers

### 1. Synchronous database API

A PostgreSQL driver is asynchronous. Replacing the SQLite factory with a Postgres client while retaining the current synchronous `Db` interface is not a valid adapter strategy. The application has synchronous database calls throughout routes, services, schedulers, and tests.

**Required change:** introduce an asynchronous repository/database interface and migrate every call site. Do not use blocking subprocesses, synchronous HTTP bridges, or unsafe event-loop blocking to imitate SQLite.

### 2. SQL dialect and migration conversion

The migration history contains SQLite-only syntax and assumptions. Examples include `PRAGMA`, `sqlite_master`, `INSERT OR IGNORE`, `AUTOINCREMENT`, SQLite date functions, and SQLite-specific conflict/update behavior.

**Required change:** create a separate PostgreSQL migration history. Translate and test each schema change against PostgreSQL 17; do not mechanically replay SQLite migrations. Keep the SQLite migration path working for existing installs until the PostgreSQL backend is fully supported.

### 3. Vercel runtime mismatch

The current entry point binds an HTTP listener and starts long-lived timers/workers. A Vercel Function is not a persistent daemon and cannot reliably host those schedulers or background loops.

**Live deployment evidence:** deployment `dpl_m8voMdmnSKEvqY5BEvTiMviQsYcG` reached Vercel's `READY` build state, but runtime requests failed. Runtime logs show the app initializes its SQLite database under `/app/server/data/freeapi.db`, starts background schedulers, then exits with `listen EACCES: permission denied :::80`. This is consistent with running the persistent `app.listen()` bootstrap inside a request-scoped function. The build's `READY` state therefore does not mean the application is healthy.

The same runtime logs contain first-run setup codes. Treat these as sensitive operational data: restrict log access, do not copy codes into tickets or chat, and change setup-code logging before exposing a working public deployment. The current failed listener means these log lines do not prove that account setup was successfully completed.

**Required change:** split the HTTP request handler from process bootstrap. Implement a Vercel-compatible handler only for request/response work. Move scheduled probes, catalog synchronization, backups, retention, and cleanup into a durable worker or external scheduled jobs with distributed locking and idempotency. Ensure no job is started per serverless invocation. Do not try to solve this by changing the port: a request handler must export/return a response rather than bind a listening socket.

### 4. Durable state and encryption

Vercel function filesystems are not a replacement for the existing SQLite data directory. The application stores sensitive provider keys encrypted at rest and relies on a stable `ENCRYPTION_KEY`/key file.

**Required change:** store durable state in PostgreSQL; keep the existing encryption key in Vercel encrypted environment variables or a secrets manager; preserve the exact key for any imported encrypted rows. Never log or commit the key. Add a startup check that refuses to use an incompatible key.

### 5. Authentication and data ownership

The current dashboard account/session model is application-owned. Supabase Auth is not a drop-in replacement without a deliberate identity/session migration. If the service remains single-user, it needs an explicit owner/admin model. If it becomes multi-user, user-owned records need foreign keys and RLS.

**Required change:** choose and document the single-user vs multi-tenant security model before enabling any Data API access. Use least-privilege server-side database access; never put a service-role/secret key in the browser. If tables are exposed through Supabase APIs, enable RLS and write owner-scoped policies.

## Recommended target architecture

- **Frontend:** static client build deployed to Vercel or another static host.
- **HTTP API:** either a persistent Node host (lowest-risk first migration) or a deliberately refactored Vercel Function adapter. The current `app.listen()` process is not itself a Vercel function handler.
- **Database:** Supabase PostgreSQL 17. For Vercel/serverless PostgreSQL clients, use the Supabase shared transaction pooler (port 6543) with the driver's prepared statements disabled where required, a small per-instance connection pool, and TLS. Use a direct connection for one-off migrations/backup tooling where network support permits.
- **Background work:** separate persistent worker or scheduled jobs; use PostgreSQL-backed leases/advisory locks or a job table to prevent duplicate execution.
- **Secrets:** server-only environment variables. Browser receives only the publishable/anon key when using Supabase client APIs with RLS.
- **Object/file backups:** retain a separate durable backup target; database backups do not replace the application's provider-key encryption key.

## Proposed PostgreSQL schema domains

The exact schema must be generated from the complete SQLite baseline plus all 58 follow-up migrations and validated against every query. At minimum, the current application schema covers these domains:

- Model catalog and model metadata/pricing
- Provider API keys and encrypted credential material
- Requests, request attempts, attribution, and analytics aggregates
- Rate-limit usage, cooldowns, idempotency claims, and quota observations/state
- Fallback chains, profiles, profile-model associations, and routing strategy
- Application settings and unified API key configuration
- Dashboard users and sessions (or a separately designed Supabase Auth mapping)
- Response cache and request retention
- Custom model/endpoint/media registrations and tombstones
- OIDC identities and provider-specific configuration
- Backups, logs, and operational state

This is a domain inventory, not an approved SQL schema. Do not create these tables until column types, indexes, foreign keys, uniqueness rules, cascades, retention, and ownership have been reconciled against the full source.

## Safe implementation sequence

1. **Freeze production state:** take a verified SQLite backup and separately escrow the matching encryption key. Record row counts and checksums. Never overwrite the only backup.
2. **Build a PostgreSQL dialect:** define async repositories and typed transaction boundaries; do not expose raw SQL to every feature.
3. **Port schema and migrations:** translate the baseline and all subsequent schema changes into versioned PostgreSQL migrations; keep catalog-owned model data out of schema migrations.
4. **Port services:** migrate all synchronous reads/writes and SQLite-specific SQL; preserve transactional semantics, uniqueness, ordering, time calculations, and retry behavior.
5. **Port auth/security:** explicitly decide single-user vs multi-tenant, map identities, add RLS only where Data API exposure is intended, and test denial paths.
6. **Separate workers:** move all schedulers/probes/backup/retention loops out of the HTTP process; make them idempotent and safe under multiple replicas.
7. **Data migration:** import into a staging Supabase project first, preserve encrypted values and their original encryption key, compare row counts, foreign-key integrity, and representative query results.
8. **Test:** run unit/integration tests against PostgreSQL 17; test concurrency, transaction rollback, quotas, routing, encrypted-key decryptability, auth boundaries, cold starts, and pool exhaustion.
9. **Deploy staging:** configure Vercel server-only environment variables and pooler connection, deploy the request handler, exercise health and all critical APIs.
10. **Cut over:** use a maintenance/read-only window, final backup and delta import, then switch traffic. Keep a rollback path to the original SQLite deployment.
11. **Remove SQLite only after verification:** do not delete old data or migration support until the rollback window has closed.

## Acceptance criteria

- No production request depends on local writable filesystem state.
- No serverless invocation starts duplicate schedulers or long-running background jobs.
- All DB calls are asynchronous and PostgreSQL-compatible.
- All 59 source migrations are represented by reviewed PostgreSQL migrations or documented as intentionally obsolete with evidence.
- Provider keys decrypt using the preserved encryption key; no secrets are exposed in logs or browser bundles.
- PostgreSQL integration tests pass and data parity checks match.
- Auth/RLS tests prove unauthorized users cannot read or mutate another owner's data.
- Connection pool settings are appropriate for transaction mode and cold-start concurrency.
- Rollback to the original SQLite deployment is rehearsed.

## Supabase connection guidance

For Vercel/serverless PostgreSQL access, prefer the shared transaction pooler. Supabase documents transaction mode on port 6543 and notes that prepared statements are not supported in that mode; configure the chosen driver accordingly. A direct database connection is better suited to migration/backup tools and persistent services. Copy the actual pooler host and username from the Supabase Dashboard's Connect dialog; do not construct the host from the project reference.

References:
- https://supabase.com/docs/guides/database/connecting-to-postgres
- https://supabase.com/docs/guides/database/connecting-to-postgres/pooling-and-limits
- https://supabase.com/docs/guides/database/connecting-to-postgres/serverless-drivers

## Changes made by this assessment

- Documentation only.
- No Supabase DDL, DML, RLS, auth, storage, or environment-variable changes.
- No Vercel deployment settings or production traffic changes.
- The latest Vercel build was inspected: build state is READY, but runtime requests exit with a port-binding error; see the live deployment evidence above.
- No SQLite data or encryption keys were read or copied.
