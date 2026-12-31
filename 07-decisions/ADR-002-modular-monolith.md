# ADR-002 — Modular monolith with workers introduced when required

Status: Proposed — owner direction received 31 Dec 2026; formal acceptance pending at CP-00 sign-off. Needed by CP-01.

## Context
Clear bounded domain without early distributed service overhead; audio must not contend with batch jobs.

## Decision
One Python domain codebase with explicit module interfaces. Separately deployable processes share the codebase and are introduced only when a checkpoint requires them: API (CP-01); worker for PostgreSQL outbox relay (CP-02) and later evaluation/retry/scheduling jobs (CP-06/CP-08); voice workers scaled by active sessions (CP-05).

## Alternatives considered
Single process for everything; separate microservices.

## Consequences
Shared DB with explicit module interfaces; independent worker concurrency and health once introduced; no speculative processes in CP-01.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
