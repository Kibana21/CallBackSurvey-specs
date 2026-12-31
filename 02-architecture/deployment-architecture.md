# Deployment architecture

## Environments
Local synthetic dev: compose or enterprise equivalent for Postgres, Redis, object storage emulator; fake model/telephony; real provider optional only with approved test credentials. Separate test database/schema and least privilege role, never destructive tests on main database. Staging: isolated queues, storage prefixes, database, credentials and model quotas; authorised test recipients only. Production: enterprise network/gateway, private DB/cache, approved object storage and telemetry; separate workload identities, approved provider endpoints/region.

## Services
FastAPI API/UI behind HTTPS gateway; async voice processes scaled separately by active sessions; TaskIQ/scheduler process pool for normal jobs/evaluation/retries; Postgres authoritative; outbox relay and reconciliation. Observability dashboards and health/readiness endpoints without sensitive info. Circuit breakers and bounded concurrency; configure caps, reject/defer tasks rather than overloading. Rolling deployment drains calls; do not terminate live sessions without reconciled handling. Apply backwards-compatible migrations ahead of application traffic; backup and tested recovery. Worker shutdown persists terminal state or hands reconciliation, no double dial.

## Release gates
Secret scans, dependency scans, migrations, unit/integration and E2E, model/voice tests separately credentialled, restore/recovery exercise, evidence permissions and replay, capacity test >=10 concurrent synthetic calls proposed; legal/privacy/security/operations signoff before actual telephony. Exact cloud platform, network, RPO/RTO, SLO and residency remain open.
