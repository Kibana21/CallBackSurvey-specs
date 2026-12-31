# ADR-005 — Python conversation engine

Status: Proposed — owner acceptance pending. Needed by CP-04.

## Context
Prototype showed skipped identity and noisy answers. Prompt alone not enough.

## Decision
Deterministic backend state transitions, validated tools and mandatory gates; model handles speech and semantic candidates.

## Alternatives considered
Large prompt only; fully autonomous agent.

## Consequences
Typed graph/predicate DSL and test harness; speech still requires evaluation and provider controls.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
