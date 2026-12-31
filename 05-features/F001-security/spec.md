# F001 — Platform foundation and security

Status: Proposed (rev 0.2.0) | Checkpoint: CP-01 | Business requirement(s): BR-009, BR-010 | Dependencies: None | ADRs: 001, 002, 003, 011, 012, 013, 014, 015, 016

## Objective
Establish a runnable, secured Python backend and Next.js BFF foundation, including access control, audit integrity, configuration safety, health and the shared error model. No actual calls, model access or case intake.

## Scope
- Backend (FastAPI) on pinned Python 3.12, with SQLAlchemy 2 + Alembic and PostgreSQL only. **No Redis, TaskIQ or worker process in CP-01** (ADR-011).
- One database credential (`APP_DATABASE_URL`) for API, migrations, audit and BFF sessions; all tables in schema `callbacksurvey`; guarded test schema `callbacksurvey_test`; no database or role provisioning (ADR-016). Database least privilege is deferred to CP-09.
- Validated environment configuration (`APP_ENV`) with fail-closed boot.
- Authentication:
  - Staff OIDC bearer validation, including a synthetic issuer for local/test only.
  - Machine-credential recognition and rejection on staff routes. Source mapping concept only; the source registry is CP-02.
- Authorisation: the policy engine implementing [access-control-model.md](../../02-architecture/access-control-model.md), with the seeded catalogue, roles, scope levels and SoD rules. Single organisation (ADR-013).
- Role-assignment administration API; `/api/v1/me`.
- Audit: append-only, hash-chained audit writer, search, verification and local checkpoints ([audit-integrity.md](../../02-architecture/audit-integrity.md)). Anchoring is not in CP-01.
- Health: liveness/readiness.
- Cross-cutting API behaviour: correlation IDs, problem errors, cursor pagination, rate limiting.
- Next.js BFF: OIDC code + PKCE (synthetic selector in local/test), server-side session table, CSRF protection, sign-in/forbidden/error/loading/sign-out states, access admin and audit views.

## Exclusions
- Live enterprise IdP tenant configuration (OD-001).
- Production deployment and audit anchoring (OD-013).
- Source registry and case APIs (CP-02).
- Any model, telephony or customer data. CP-01 has no dependency on Gemini or any AI provider, the GoogleLive prototype, real customer information or real telephony (see 08-delivery/checkpoints/CP-01.md, independence constraints).
- The prototype credential remediation (CP00-001) is an owner action outside implementation scope. Implementation agents must not read or use the prototype credential file.

## Interfaces / UI
- **API:** the CP-01 operations in `04-contracts/openapi.yaml` (`x-checkpoint: CP-01`).
- **BFF routes:** `/auth/*`.
- **Screens:** sign-in / access denied; access admin (roles, permissions, assignments); audit search and verification (06-ui-ux/screen-inventory.md).

## Functional requirements
| ID | Statement |
|---|---|
| FR-SEC-001 | All staff operations require an authenticated subject (enterprise OIDC via Next.js BFF session; synthetic issuer only in local/test), a granted permission and matching scope (organisation, market, program, source, object) per access-control-model.md; integration clients authenticate separately, map to exactly one registered source and are refused on staff routes. |
| FR-SEC-002 | Seed the permission catalogue, roles and separation-of-duty rules of access-control-model.md; support current-principal inspection and audited creation/revocation of user/group role assignments with scope; enforce SOD-001..003 (maker/checker distinct, no self-assignment, platform admin without evidence/review/audit-read access). |
| FR-SEC-003 | Use PostgreSQL migrations, a single validated database connection (`APP_DATABASE_URL`), an isolated and guarded test schema (`callbacksurvey_test`), validated environment config and secret-free source; production rejects development authentication. Database least-privilege roles are required before production (CP-09). |
| FR-SEC-004 | Expose liveness/readiness; readiness checks dependencies required for served capability; generic telemetry with correlation ID. |
| FR-SEC-005 | Maintain append-only, hash-chained audit records for changes and access per audit-integrity.md (trigger-enforced append-only, with role-based grants in production; same-transaction writes, serialised chain sequence, verification endpoint, local checkpoints; independent anchoring before production); authorise and audit audit reads; no PII in audit details or general logs. |
| FR-SEC-006 | Implement standard API problem errors, rate limit boundaries, pagination contract, request correlation; UI login/forbidden/error/loading states. |

NFRs verified in CP-01: NFR-SEC-001, NFR-SEC-002, NFR-SEC-003, NFR-AUD-001 (excluding anchoring and role-based DB denial, both CP-09), NFR-OBS-001 (correlation only), NFR-ACC-001 (CP-01 screens). The mapping is in acceptance-criteria.md and 08-delivery/traceability-matrix.md.

## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, access-control-model.md, audit-integrity.md, frontend-architecture.md and the CP-01 contracts. Any conflict is an explicit design decision. Later-phase endpoints are not enabled early.

## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. A failed audit write rolls back the accompanying change, and an audited read fails closed (503). Unexpected failures record a safe correlation and return `INTERNAL_ERROR` with no fabricated success. The UI shows pending, error, empty and forbidden states.

## Completion gate
See acceptance-criteria.md (AC-F001-001..024) and test-scenarios.md (TC-F001-001..024). The ADRs listed above must be approved at CP-00 sign-off before implementation. Record evidence and remaining limitations, and never mark acceptance automatically.
