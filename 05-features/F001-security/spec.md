# F001 — Platform foundation and security

Status: Proposed | Checkpoint: CP-01 | Business requirement(s): BR-009, BR-010 | Dependencies: None

## Objective

Establish a runnable, secured Python and frontend foundation; do not implement actual calls.
## Scope and exclusions
Staff role matrix, source identity bootstrap, health/readiness, audit service. No live OIDC tenant credentials required for local synthetic test setup; choose actual enterprise integration before production.
## Interfaces / UI
Backend app setup, DB migrations, config validation, authentication/authorisation dependency, audit writer, shared error model. Frontend login shell and protected Admin role views.
## Functional requirements
| ID | Statement |
|---|---|
| FR-SEC-001 | All staff operations require authenticated subject, role permission and applicable scope; integration clients authenticate separately and map to one registered source. |
| FR-SEC-002 | Support staff role/permission inspection and authorised user/group/role mapping with audit; maker/checker distinct; privileged admins do not automatically receive evidence access. |
| FR-SEC-003 | Use PostgreSQL migrations, isolated test DB/credentials, validated environment config and secret-free source; production rejects development authentication. |
| FR-SEC-004 | Expose liveness/readiness; readiness checks dependencies required for served capability; generic telemetry with correlation ID. |
| FR-SEC-005 | Maintain append-only audit records for changes and access; authorise audit reads, do not expose PII in general logs. |
| FR-SEC-006 | Implement standard API problem errors, rate limit boundaries, pagination contract, request correlation; UI login/forbidden/error/loading states. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
