# F009 — Post-call evaluation and deterministic scoring

Status: Proposed | Checkpoint: CP-06 | Business requirement(s): BR-007,BR-014 | Dependencies: F008

## Objective

Validate structured model outputs/evidence and classify according to approved rules; allow reprocessing independent of dialing.
## Scope and exclusions
Prototype score proposal any red -> ESCALATE, concern/missing -> REVIEW; unverifiable/incomplete gates override PASS. Suspected mis-selling prototype threshold requires checker approval; preserve finding, no confirmed accusation.
## Interfaces / UI
Evaluation panel, rule trace, retry status and read-only original AI assessment; contract result schema.
## Functional requirements
| ID | Statement |
|---|---|
| FR-EVAL-001 | Separate technical disposition, conversation disposition, business outcome and human decision; nullable/unresolved prior to evidence. |
| FR-EVAL-002 | Post-call worker uses pinned evaluation profile and evidence, validates semantic findings with references, deterministic overall rules. Hard checks in Python; uncertainty routes review. |
| FR-EVAL-003 | Idempotent by attempt and input/config hash; new evaluation revision with reason preserves original. Failure has retry policy without another call. |
| FR-EVAL-004 | Persist result, evidence references, non-sensitive summaries, model usage and rule trace; surface to review and approved external result API. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
