# ADR-004 — API-driven boundary

Status: Proposed — owner acceptance pending. Needed by CP-02.

## Context
User explicitly wants external application to submit customer record.

## Decision
Receive upstream context; source-scoped dedupe. No customer/policy/agent master or CRM; immutable case snapshot.

## Alternatives considered
CRM sync; shared master tables.

## Consequences
Cannot assume upstream facts beyond supplied validated snapshot; clarify data correction policy.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
