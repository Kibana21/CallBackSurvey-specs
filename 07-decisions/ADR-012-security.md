# ADR-012 — Authentication and authorisation

Status: Proposed — owner acceptance pending. Needed by CP-01.

## Context
Enterprise compliance and recording privacy.

## Decision
Enterprise OIDC staff, source-scoped workload OAuth2 mapping; least privilege and maker/checker; local fake auth only synthetic and fails in prod.

## Alternatives considered
Custom password store; shared API key.

## Consequences
SSO app registration/claims, secret management and scopes require owner/security approval.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.
