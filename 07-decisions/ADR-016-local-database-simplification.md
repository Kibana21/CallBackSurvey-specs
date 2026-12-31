# ADR-016 — Local development database: one database, one credential, public schema

Status: **Accepted** — owner-directed simplification of the local development architecture, 31 Dec 2026. Applies from CP-01 to the production-hardening checkpoint (CP-09). Amends ADR-003 and ADR-014 for local development only.

## Context
The CP-01 plan proposed separate migration, application and BFF roles, group roles, separate schemas, template and cloned test databases. For local development this was disproportionate. The owner provides an existing PostgreSQL database and a single credential.

## Decision
- **Connectivity:** `APP_DATABASE_URL` (for example `postgresql+psycopg://Call360_db_user:<password>@localhost:5432/callbacksurvey`) is the single source of truth. One credential is used for application queries, migrations, audit storage and BFF session storage. The BFF derives its driver-specific URL from the same value, server-side only. Credentials come from the owner's local environment and are never hard-coded, committed, generated or overwritten. `.env.example` uses placeholders.
- **Database and schema:** database `callbacksurvey`, user `Call360_db_user`, schema `public` for **all** tables (application, BFF sessions, audit and future business domains). The application never provisions databases, users, roles or schemas, and has no superuser dependency.
- **Test database:** a single manually provisioned database `callbacksurvey_test` with the same user and `public` schema. Its URL is derived from `APP_DATABASE_URL` with a URL parser, replacing only the database name. Test guards:
  - tests run only when the connected `current_database()` is exactly `callbacksurvey_test` on a local host (`localhost`, `127.0.0.1`, `::1`);
  - they refuse if `APP_DATABASE_URL` itself points at `callbacksurvey_test`, if the test database is unavailable (a hard failure, not a skip), or on any mismatch;
  - they never create or drop databases;
  - they use transaction rollback, with controlled cleanup inside the validated test database where committed data is needed;
  - database tests are serialised with a session-level PostgreSQL advisory lock.
- **Audit protection in this architecture:** triggers reject ordinary `UPDATE`, `DELETE` and `TRUNCATE` on audit events, together with the SHA-256 hash chain, verification and transactional writes (ADR-014). **Limitation, stated explicitly:** the shared credential owns the database objects. It (or any privileged database owner) can disable triggers, alter or drop tables and rewrite audit rows. This architecture therefore provides **tamper evidence only up to the verifier's ability to detect inconsistency**. It provides **no tamper-proof audit storage and no database-level privilege isolation** between migrations, the API and the BFF.
- **Deferred to production hardening (CP-09; production requirements unchanged):** database least-privilege separation (distinct migration-owner, application and BFF roles; the application role without UPDATE/DELETE/TRUNCATE on audit tables; the BFF role limited to session storage) and independent audit anchoring (OD-013). Production deployment is blocked until both are implemented and verified.

## Alternatives considered
The separate roles, schemas and cloned test databases proposed in the CP-01 plan draft (rejected for local development as unnecessary complexity); SQLite for tests (rejected: PostgreSQL behaviour is required).

## Consequences
Simple local setup and one configuration value. Audit integrity in development relies on triggers plus hash-chain verification, with the bypass explicitly acknowledged. Tests share one test database, so they are serialised and must clean up deterministically.

## Verification
AC-F001-009, AC-F001-010, AC-F001-015, AC-F001-016 (revised); CP-09 gate items for least privilege and anchoring.
