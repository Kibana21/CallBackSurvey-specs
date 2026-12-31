# F011 — Call queue, scheduling and retry policy

Status: Proposed | Checkpoint: CP-08 | Business requirement(s): BR-011,BR-010 | Dependencies: F003,F007,F008,F009,F010

## Objective

Schedule authorised callback work and prevent duplicates; durable reconciliation across worker failure.
## Scope and exclusions
Manual browser start remains constrained; real scheduling available only after approved telephony. Later policy decisions set windows/counts, not hardcoded.
## Interfaces / UI
Call Queue list, schedule/reschedule/cancel, retry reasoning and reconciliation operator view.
## Functional requirements
| ID | Statement |
|---|---|
| FR-SCH-001 | Persist due time UTC plus market zone and approved windows, consent/contact constraints, retry limits and SLA; policy rechecked before dial. |
| FR-SCH-002 | Atomic claim, lease/fence, live attempt unique constraint and provider dial intent/idempotency; no re-dial on stale/unknown status without reconciliation. |
| FR-SCH-003 | Apply approved disposition action matrix (retry, reschedule, suppress, human review, finish) with customer-confirmed callback time; cancellation safe. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
