# ADR-003 — PostgreSQL authoritative state and transactional outbox

Status: **Accepted** — CP-00, 31 Dec 2026, with conditions ([acceptance record](../08-delivery/acceptance-evidence/CP-00-acceptance.md)).

## Context
Traceability, recovery and idempotency.

## Decision
PostgreSQL holds authoritative case/event/audit state, the transactional outbox, business scheduling/lease/fencing records and BFF sessions. Encrypted object storage holds audio (from CP-05). Redis is the TaskIQ broker in the target architecture (ADR-011): non-authoritative, not deployed in CP-01/CP-02, and recoverable by republishing from PostgreSQL.

## Alternatives considered
Local files/Redis-only; all audio as DB blobs; Redis as session store.

## Consequences
Local development (ADR-016): a single database `Call360_db` (schema `callbacksurvey`), a single credential (`APP_DATABASE_URL`) and the `callbacksurvey` schema for all tables, including BFF sessions; tests use `callbacksurvey_test`. Database least-privilege role separation is a production-hardening requirement (CP-09). Migrations, DB/object retention and backups, ledger reconciliation; PostgreSQL load from outbox polling and sessions monitored.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
