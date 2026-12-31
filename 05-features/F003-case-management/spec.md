# F003 — Callback case management

Status: Proposed | Checkpoint: CP-02 | Business requirement(s): BR-002, BR-010 | Dependencies: F001,F002

## Objective

Provide durable case history, authorised filters and transitions without any customer master.
## Scope and exclusions
CP-02 case list/detail, intake history, valid cancellation and trace skeleton; schedule and attempts executed in later phases.
## Interfaces / UI
Case list, detail tabs Summary, Attempts, Timeline, Responses, Review (later tabs disabled/absent until implemented). GET list/detail and cancellation command.
## Functional requirements
| ID | Statement |
|---|---|
| FR-CASE-001 | List and retrieve scoped cases with pagination, status, program, external reference and assignment reason; sensitive context masked unless permitted. |
| FR-CASE-002 | Distinguish case, attempt, survey run, session, disposition and business outcome; show timeline of all events and future attempts. |
| FR-CASE-003 | Apply canonical state machine and optimistic revision; cancellation permitted only when no active attempt; active request flags and reconciles. |
| FR-CASE-004 | Snapshot input and assignment immutably, preserving prior versions and explicit reassignment/audit; assignment absent blocks execution. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
