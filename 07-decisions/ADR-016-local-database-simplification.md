# ADR-016 — Local development database: one database, one credential, dedicated schemas

Status: **Accepted** — owner-directed simplification of the local development architecture, 31 Dec 2026. **Amended 31 Dec 2026 (owner):** the database is `Call360_db` and the application schema is `callbacksurvey`; tests use schema `callbacksurvey_test` in the same database (replacing the earlier `public` schema / `callbacksurvey_test` database wording). **Confirmed 31 Dec 2026 (owner):** the single shared credential is `callbacksurvey_user` (it replaced the example user `Call360_db_user`), with `USAGE` and `CREATE` on schema `callbacksurvey` and ownership of schema `callbacksurvey_test`; both provisioned by the owner. Applies from CP-01 to the production-hardening checkpoint (CP-09). Amends ADR-003 and ADR-014 for local development only.

## Context
The CP-01 plan proposed separate migration, application and BFF roles, group roles, multiple schemas per component, and template or cloned test databases. For local development this was disproportionate. The owner provides an existing PostgreSQL database (`Call360_db`) with a single credential and the application schema `callbacksurvey`.

## Decision
- **Connectivity:** `APP_DATABASE_URL` (for example `postgresql+psycopg://callbacksurvey_user:<password>@localhost:5432/Call360_db`) is the single source of truth. The database name is taken from it. One credential is used for application queries, migrations, audit storage and BFF session storage. The BFF uses the same value, adapted server-side to its driver format. Credentials come from the owner's local environment and are never hard-coded, committed, generated or overwritten. `.env.example` uses placeholders.
- **Schemas (fixed in code; never configurable, never created by the application):**
  - Development: schema `callbacksurvey` holds **all** application tables (application, BFF sessions, audit, Alembic version table and future business domains).
  - Tests: schema `callbacksurvey_test` in the same database, with the same user.
  - Every connection pins `search_path` to exactly one of these schemas, so nothing is created in `public` or elsewhere.
  - The owner provisions both schemas manually. The application never creates databases, users, roles or schemas, and has no superuser dependency.
- **Test guards:** tests (and the API, Alembic and BFF when `APP_ENV=test`) target only `callbacksurvey_test`. Before any test migration, downgrade, cleanup or trigger change, the live connection must report `current_database()` equal to the `APP_DATABASE_URL` database, `current_schema()` equal to `callbacksurvey_test` (and the schema must exist), and a loopback server address. The host must be local. Connection parameters that could override the destination or the pinned schema are rejected: URL query parameters `host`, `hostaddr`, `port`, `dbname`, `service`, `servicefile`, `target_session_attrs` and `options`, and the environment variables `PGHOSTADDR`, `PGSERVICE` and `PGSERVICEFILE`. If the test database or schema is unavailable, tests fail; they never skip. Nothing creates or drops databases or schemas. Tests use transaction rollback, with guarded controlled cleanup inside `callbacksurvey_test` where committed data is needed, and are serialised with a session-level advisory lock. Tests never touch schema `callbacksurvey`.
- **Audit protection in this architecture:** triggers reject ordinary `UPDATE`, `DELETE` and `TRUNCATE` on audit events, together with the SHA-256 hash chain, verification and transactional writes (ADR-014). **Limitation, stated explicitly:** the shared credential owns the database objects and can disable triggers, alter or drop tables and rewrite audit rows. So can any privileged database owner. This architecture therefore provides **tamper evidence only up to the verifier's ability to detect inconsistency**. It provides **no tamper-proof audit storage and no database-level privilege isolation** between migrations, the API and the BFF, or between the development and test schemas.
- **Deferred to production hardening (CP-09; production requirements unchanged):** database least-privilege separation (distinct migration-owner, application and BFF roles; an application role without UPDATE/DELETE/TRUNCATE on audit tables; a BFF role limited to session storage) and independent audit anchoring (OD-013). Production deployment is blocked until both are implemented and verified.

## Alternatives considered
- Separate roles, schemas per component and cloned test databases (rejected as unnecessary complexity for local development).
- A separate test database (offered; the owner chose a test schema in the same database).
- SQLite for tests (rejected: PostgreSQL behaviour is required).

## Consequences
Simple local setup with one connection value. Test isolation relies on schema pinning plus live-connection guards. A shared credential can reach both schemas, which is an acknowledged development limitation. Tests are serialised and clean up deterministically.

## Verification
AC-F001-009, AC-F001-010, AC-F001-015, AC-F001-016 (revised); CP-09 gate items for least privilege and anchoring.
