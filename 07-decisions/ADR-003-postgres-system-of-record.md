# ADR-003 — Postgres authoritative state

Status: Proposed — owner acceptance pending. Needed by CP-01.

## Context
Traceability, recovery and idempotency.

## Decision
PostgreSQL transactional case/event/outbox persistence; encrypted object storage for audio; Redis transient broker/coordination.

## Alternatives considered
Local files/Redis-only; all audio DB blobs.

## Consequences
Migrations, DB/object retention and backups, ledger reconciliation.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
