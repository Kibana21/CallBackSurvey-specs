# ADR-002 — Modular monolith / workers

Status: Proposed — owner acceptance pending. Needed by CP-01.

## Context
Clear bounded domain without early distributed service overhead; audio must not contend with batch jobs.

## Decision
One Python domain codebase, independently scaled API, voice and background worker processes.

## Alternatives considered
Single process; separate microservices.

## Consequences
Shared DB with explicit module interfaces, independent worker concurrency and health.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
