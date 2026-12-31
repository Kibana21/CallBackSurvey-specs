# ADR-003 — PostgreSQL authoritative state and transactional outbox

Status: Proposed — owner direction received 31 Dec 2026; formal acceptance pending at CP-00 sign-off. Needed by CP-01.

## Context
Traceability, recovery and idempotency.

## Decision
PostgreSQL holds authoritative case/event/audit state, the transactional outbox, job/lease records and BFF sessions. Encrypted object storage holds audio (from CP-05). No Redis in CP-01/CP-02; any later broker or cache is non-authoritative and reconciled from PostgreSQL (ADR-011).

## Alternatives considered
Local files/Redis-only; all audio as DB blobs; Redis as session store.

## Consequences
Migrations, DB/object retention and backups, ledger reconciliation; PostgreSQL load from outbox polling and sessions monitored.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
