# F002 — Callback intake and source registration

Status: Proposed | Checkpoint: CP-02 | Business requirement(s): BR-001, BR-014 | Dependencies: F001

## Objective

Receive authenticated upstream requests, validate context, create exactly one case; no direct dial.
## Scope and exclusions
Intake uses a seeded synthetic active program version and schema at CP-02; manual synthetic intake can use same validation. Optional requested survey must be allowed by program. Program config not yet editable until CP-03. No production SSO/telephony activation implied.
## Interfaces / UI
POST /api/v1/callback-requests and GET case (result API planned CP-06), source registry administration as permissioned UI or bootstrap; validation previews only synthetic. 201 initial, 200 idempotent repeat, 409 conflict, 422 validation.
## Functional requirements
| ID | Statement |
|---|---|
| FR-INT-001 | Register source identity, allowed programs and market scope; derive source from authenticated principal, never caller override. |
| FR-INT-002 | POST callback-requests validates control fields and active program input schema, including size, required variables, types and unknown field policy. |
| FR-INT-003 | Use unique (source_id, external_reference_id) and canonical validated payload hash; repeated identical request returns original receipt; conflict if different. |
| FR-INT-004 | In one transaction persist request, case, immutable context snapshot, approved assignment or PENDING_ASSIGNMENT, audit and outbox; rollback all on failure. |
| FR-INT-005 | Return stable case id, source reference and case status; no telephony initiated on intake; authorised source can read permitted case and later result (CP-06). |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
