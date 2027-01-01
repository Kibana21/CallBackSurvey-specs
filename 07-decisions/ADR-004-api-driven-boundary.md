# ADR-004 — API-driven boundary

Status: **Accepted** — owner, 31 Dec 2026 (CP-02 decision D-01), with the consequence below added.

## Context
User explicitly wants external application to submit customer record.

## Decision
Receive upstream context; source-scoped dedupe. No customer/policy/agent master or CRM; immutable case snapshot.

## Alternatives considered
CRM sync; shared master tables.

## Consequences
Cannot assume upstream facts beyond the supplied validated snapshot. CallBackSurvey is not a CRM, policy administration system, or customer/policy/agent master; several independent cases may relate to one customer, each with its own immutable snapshot. Correction policy (CP-02, OD-011 interim): cancel and resubmit with a new external reference; snapshots are never edited. Program-specific context follows ADR-017.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
