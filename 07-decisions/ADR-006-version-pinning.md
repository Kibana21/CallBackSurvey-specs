# ADR-006 — Immutable configurations

Status: Proposed — owner acceptance pending. Needed by CP-03.

## Context
Reproduce every call and avoid queued-call drift.

## Decision
Frozen staging/test snapshots, maker-checker publish, resolved immutable assignment/profile/rule versions pinned pre-attempt.

## Alternatives considered
Mutable JSON/active version at dial.

## Consequences
Additional version storage; explicit reassignment audited, previous history intact.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
