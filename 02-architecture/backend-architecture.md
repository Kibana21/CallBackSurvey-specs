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
  workers/              # outbox relay (CP-02); later job consumers/scheduler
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
- Config environment validated at boot (`APP_ENV` in local/test/staging/production); non-local/test environments refuse synthetic auth, a trusted synthetic issuer, fake dial, missing secrets or unsupported transport. No private keys in repo; secret scanning in CI.
- Two database roles: migration owner and application role; application role has no UPDATE/DELETE/TRUNCATE on audit tables (see audit-integrity.md). Test suites refuse to run unless the database name ends in `_test`.
- Background work uses PostgreSQL outbox/job tables with `FOR UPDATE SKIP LOCKED`; no broker dependency until ADR-011 adoption triggers are met.
- CI proposal: ruff check/format, mypy --strict (or pyright strict), pytest, `alembic upgrade head` and `alembic check` on ephemeral Postgres, secret scan, dependency scan; frontend lint/typecheck/component tests + Playwright. Test DB/credentials isolated, destructive tests forbidden against prod.
