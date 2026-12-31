# F010 — Human compliance review and case closure

Status: Proposed | Checkpoint: CP-06 | Business requirement(s): BR-008,BR-009 | Dependencies: F009

## Objective

Create and manage scoped review work, show question evidence, record human decisions separately from AI.
## Scope and exclusions
Review decisions are append-only and set finding resolution without modifying evaluation results; task/case/API status projections per state-machines.md §6. Pilot defaults all outcomes require human closure. Production PASS sampling/auto closure requires approval. Reviewer cannot make arbitrary upstream policy changes.
## Interfaces / UI
Work queue, case review, evidence seek, notes, resolution and timeline.
## Functional requirements
| ID | Statement |
|---|---|
| FR-REV-001 | Create idempotent review task on configured outcome/evidence and pilot PASS sign-off; assign/claim/release with scoped role and SLA. |
| FR-REV-002 | Reviewer sees evidence and AI classification, records confirm/disagree/uncertain with reason and optional independent finding; preserves original. |
| FR-REV-003 | Support authorised follow-up, escalation or closure with decision/reason; no silent auto-confirmed mis-selling or adverse action. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
