# Backend architecture

Organise by domain modules and service boundaries. Use dependency inversion for database, media, model and telephony interfaces. Never import provider SDK in domain logic.

```text
src/callbacksurvey/
  api/                  # routers, auth, problem responses
  core/                 # config, db, IDs, clock, observability
  modules/
    access/ audit/ programs/ surveys/ assignments/ cases/
    calls/ responses/ evaluation/ reviews/ reports/
  conversation/         # state machine, compiler, context, tool registry
  voice/                # async runtime, codecs, adapters, transport
  scheduling/           # durable eligibility + leases
  integrations/         # webhooks, source registry
  infrastructure/       # repo implementations, object storage, outbox
  workers/              # outbox relay + TaskIQ tasks/scheduler (from first async checkpoint, ADR-011)
migrations/
tests/{unit,integration,contract,scenario,load}/
pyproject.toml
```

## Engineering conventions
- API DTOs and domain models distinct; Pydantic strict types + JSON Schema; use decimal money, UTC timestamps; market/zone explicit; UUID/opaque IDs, external references stable per source.
- Unit of work per use case, transactionally commit case changes, history/audit and outbox. Use optimistic row versions or locks and unique constraints; consumers use processed-event key. No network calls inside long DB transaction.
- API errors application/problem+json with stable error code and correlation ID, no PII. Pagination cursor stable by (created_at,id). Authorisation on every lookup; typed source scopes/permissions; return not-found for inaccessible references where appropriate.
- Async audio loops never block on DB/LLM/evidence IO; bounded buffers, cancellation, monitoring, server capture separate from UI. Persist events/checkpoints promptly and reconcile if interrupted.
- Use Python async functions for IO; test deterministic rules using fake clock, fake provider, fake telephony and approved synthetic fixtures. No "test with real customer" default.
- Config environment validated at boot (`APP_ENV` in local/test/staging/production); non-local/test environments refuse synthetic auth, a trusted synthetic issuer, fake dial, missing secrets or unsupported transport. No private keys in repo; secret scanning in the local quality gate (ADR-015).
- Database (ADR-016): `APP_DATABASE_URL` is the single connection source (SQLAlchemy driver `postgresql+psycopg`, psycopg 3) for queries, migrations, audit and BFF sessions, all in the `callbacksurvey` schema. The application never provisions databases, users, roles or schemas. Tests use the manually provisioned `callbacksurvey_test`, derived from `APP_DATABASE_URL` by replacing the database name. They run only after verifying `current_database() = 'callbacksurvey_test'` on a local host, fail if it is unavailable, never create or drop databases, and are serialised by an advisory lock. Audit append-only protection is trigger-based locally; role separation is a CP-09 production requirement.
- Background work: state changes write PostgreSQL outbox records transactionally; the outbox relay publishes them to TaskIQ (Redis broker) at least once; TaskIQ tasks are idempotent via `processed_events`. No custom job-processing framework (ADR-011).
- Local quality gate (ADR-015; CI/CD automation deferred): ruff check/format, mypy --strict, pytest, `alembic upgrade head` and `alembic check` on an isolated test database, secret scan, dependency audit; frontend lint/typecheck/component tests + Playwright. All executed locally with documented commands; results are checkpoint evidence. Test DB/credentials isolated; tests never modify development data; destructive tests forbidden against any non-test database.
