# ADR-011 — Durable jobs

Status: Proposed — owner acceptance pending. Needed by CP-01.

## Context
Background evaluation, retries and concurrency; broker loss cannot erase business state.

## Decision
TaskIQ + Redis proposed, Postgres outbox/scheduler leases/fencing, idempotent consumers and provider reconciliation.

## Alternatives considered
Celery/Hatchet/external workflow; in-memory tasks.

## Consequences
Validate worker stack at CP-01; do not claim exactly-once external dial.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
