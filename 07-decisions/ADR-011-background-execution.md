# ADR-011 — Background execution: TaskIQ + Redis target, PostgreSQL outbox for reliable publication

Status: **Accepted** — CP-00, 31 Dec 2026, with conditions ([acceptance record](../08-delivery/acceptance-evidence/CP-00-acceptance.md)). Deployment deferred until a checkpoint requires asynchronous tasks.

## Context
Background evaluation, retries, scheduling and webhook delivery need durable, concurrent execution. Loss of a broker must never erase business state. CP-01 has no background work. CP-02 creates state changes whose events must not be lost, but has no asynchronous consumer yet.

## Decision
- **Target execution architecture:** **TaskIQ** workers with **Redis** as broker (and as result backend where needed) execute all background tasks: evaluation, retries, evidence post-processing, scheduling and dial jobs, reconciliation, webhook delivery, scheduled audit verification. No competing custom job-processing framework is built.
- **Authority:** PostgreSQL remains the authoritative business state store (ADR-003). That includes business scheduling records such as due times, leases, fencing tokens, attempt claims and dial intents, which are business state that TaskIQ tasks read and update transactionally. Redis is non-authoritative. If Redis is lost, tasks are republished from PostgreSQL.
- **Reliable publication:** every state change that requires background work writes an **outbox** record in the same PostgreSQL transaction. An **outbox relay** publishes outbox records to TaskIQ at least once and marks them published. The relay is responsible only for publication. It does not execute business work and is not a job framework. Consumers (TaskIQ tasks) are idempotent and use `processed_events(event_id, consumer)` dedupe.
- **Deployment timing:**
  - CP-01: no outbox, relay, TaskIQ or Redis.
  - CP-02: outbox records are written transactionally with case changes (atomicity and no orphan records are verified). No relay or broker is deployed, because no consumer exists yet.
  - The **outbox relay, TaskIQ workers and Redis are deployed together at the first checkpoint whose scope requires asynchronous task execution.** That is currently planned for **CP-06** (post-call evaluation and retry). CP-05 elaboration brings it forward if evidence finalisation requires asynchronous tasks. Deployment, health and capacity are verified at that checkpoint.

## Alternatives considered
- TaskIQ + Redis deployed from CP-01 (rejected: no workload yet).
- A PostgreSQL-only custom job framework (rejected: duplicates TaskIQ).
- Celery, Hatchet or an external workflow engine.
- In-memory tasks.

## Consequences
CP-01 and CP-02 stay simple. One execution framework. The outbox must be drained once the relay is deployed: records written since CP-02 are published at first relay start, or marked as not requiring delivery under an explicit, audited migration decision. Exactly-once external dial is not claimed.

## Verification
- CP-02: transaction-fault test, so that there are no partial rows or orphan outbox records (AC-F002-004).
- Checkpoint introducing the relay: kill relay/worker between commit and publish → no lost or duplicated business effect (NFR-REL-001). Redis loss → tasks republished from PostgreSQL.
