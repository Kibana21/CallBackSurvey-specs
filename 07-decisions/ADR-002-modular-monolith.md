# ADR-002 — Modular monolith with workers introduced when required

Status: **Accepted** — CP-00, 31 Dec 2026, with conditions ([acceptance record](../08-delivery/acceptance-evidence/CP-00-acceptance.md)).

## Context
Clear bounded domain without early distributed service overhead; audio must not contend with batch jobs.

## Decision
One Python domain codebase with explicit module interfaces. Separately deployable processes share the codebase and are introduced only when a checkpoint requires them: API (CP-01); voice workers scaled by active sessions (CP-05); outbox relay and TaskIQ workers, deployed together when a checkpoint first requires asynchronous tasks (planned CP-06; ADR-011), later also scheduling/dial jobs (CP-08).

## Alternatives considered
Single process for everything; separate microservices.

## Consequences
Shared DB with explicit module interfaces; independent worker concurrency and health once introduced; no speculative processes in CP-01.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
