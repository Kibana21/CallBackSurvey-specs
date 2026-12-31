# ADR-013 — Single enterprise organisation with organisation scope dimension

Status: **Accepted** — CP-00, 31 Dec 2026, with conditions ([acceptance record](../08-delivery/acceptance-evidence/CP-00-acceptance.md)).

## Context
Prototype open question Q1 (one insurer or several). Retrofitting a scope dimension after authorisation is built is costly; building SaaS multitenancy now is speculative.

## Decision
Design for one enterprise organisation. Every scoped record (role assignments, sources, programs, cases, audit events) carries `organisation_id`; one organisation row is seeded from configuration. Authorisation always checks organisation. Not built: tenant onboarding, per-tenant databases/schemas/keys, tenant-specific branding, cross-organisation administration or reporting.

## Alternatives considered
No organisation dimension; full SaaS multitenancy.

## Consequences
Low cost now; a future multi-organisation capability requires a new ADR covering isolation, keys, administration and data residency.

## Verification
AC-F001-003 (organisation-scoped checks) and data-model review at CP-02.
