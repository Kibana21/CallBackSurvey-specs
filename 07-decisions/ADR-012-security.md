# ADR-012 — Authentication and authorisation

Status: Proposed — owner direction received 31 Dec 2026 (BFF + enterprise OIDC + protected session cookies); formal acceptance pending at CP-00 sign-off. Real IdP details remain OD-001. Needed by CP-01.

## Context
Enterprise compliance and recording privacy.

## Decision
- Staff: Next.js BFF as confidential OIDC client (Authorization Code + PKCE); server-side sessions in PostgreSQL; browser holds only `__Host-` HttpOnly Secure SameSite=Lax session cookie; CSRF via Origin check + anti-CSRF token; BFF calls FastAPI with bearer access token; FastAPI validates tokens itself (frontend-architecture.md).
- Machines: OAuth2 client credentials or approved workload identity/mTLS mapped to exactly one source; `callbacks.*` scopes only.
- Authorisation: permission catalogue, role × permission × scope matrix and SoD rules in access-control-model.md; deny by default; maker ≠ checker; privileged admin has no evidence/review/audit-read access.
- Synthetic local authentication: synthetic issuer with identical claim contract, enabled only when `APP_ENV` ∈ {local, test}; API and BFF refuse to start otherwise if enabled or trusted.

## Alternatives considered
Custom password store; shared API key; SPA holding tokens in browser storage.

## Consequences
SSO app registration/claims, session lifetimes, secret management and scopes require owner/security approval (OD-001, OD-014).

## Verification
AC-F001-001..AC-F001-007 and AC-F001-019..AC-F001-021.
