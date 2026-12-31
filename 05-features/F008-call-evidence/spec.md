# F008 — Evidence and call history

Status: Proposed | Checkpoint: CP-05 | Business requirement(s): BR-002,BR-006,BR-009 | Dependencies: F006,F007

## Objective

Provide complete call evidence, including failed/incomplete attempts; recording protected and independently stored.
## Scope and exclusions
Retain separate tracks where media and approved recording permit; otherwise mixed track explicitly identified. Legal retention approval pending.
## Interfaces / UI
Call History list and Call Detail with replay, transcript, question cards, event trace and missing evidence state.
## Functional requirements
| ID | Statement |
|---|---|
| FR-EVD-001 | Persist every attempt and associated session, lifecycle disposition, start/end, effective versions and technical errors. |
| FR-EVD-002 | Capture authorised audio at media boundary, finalise protected object with checksum/offsets/partial state; do not rely on browser upload. |
| FR-EVD-003 | Persist timestamped transcript turns, speaker/language, answer revisions, evidence spans, raw model output only if authorised; store original and validated values separately. |
| FR-EVD-004 | Search/filter by case, attempt, dates and dispositions; playback authorization, expiry and audited access. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
