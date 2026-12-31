# ADR-011 — Durable background execution on PostgreSQL first

Status: Proposed — owner direction received 31 Dec 2026 (defer TaskIQ/Redis); formal acceptance pending at CP-00 sign-off. Needed by CP-01 (decision), implemented from CP-02.

## Context
Background evaluation, retries and concurrency; broker loss cannot erase business state. CP-01/CP-02 need only outbox publishing.

## Decision
- CP-01: no background workers or broker.
- CP-02: transactional outbox table written with each state change; a worker process relays it using `SELECT … FOR UPDATE SKIP LOCKED` polling (optional `LISTEN/NOTIFY` wake-up), at-least-once, with `processed_events` dedupe per consumer.
- Later jobs (evaluation, retries, scheduling, leases/fencing, provider reconciliation) use PostgreSQL job tables with the same claim pattern.
- **Adoption triggers** for TaskIQ + Redis (or another broker), evaluated with measurements no later than CP-05 and CP-06 elaboration: outbox/job lag above the agreed target at expected load; job fan-out or throughput that PostgreSQL polling cannot meet within NFR budgets; scheduling or rate-limit features not reasonably met by PostgreSQL. Adoption requires an ADR amendment; the broker remains non-authoritative.

## Alternatives considered
TaskIQ + Redis from CP-01 (original proposal); Celery/Hatchet/external workflow engine; in-memory tasks.

## Consequences
Fewer moving parts early; PostgreSQL polling load must be measured; do not claim exactly-once external dial.

## Verification
CP-02 kill-worker-between-commit-and-publish test (NFR-REL-001); lag measurement recorded at CP-05/CP-06.
