# F012 — Test Lab and release regression

Status: Proposed | Checkpoint: CP-07 | Business requirement(s): BR-012,BR-005 | Dependencies: F004,F006,F007,F009

## Objective

Pin staging configs, run synthetic text/audio/human tests and measure task and voice quality.
## Scope and exclusions
Text simulator CP-04; browser test CP-05; automated voice replay/simulated callers and reporting CP-07. Keep actual scoring thresholds provisional. Scenario metadata carries the prototype role-play tips (persona hints for testers/simulated callers) and expected outcomes; role-play tips are never survey or production fields.
## Interfaces / UI
Test Lab run form, suite history and config comparison, release approval evidence view.
## Functional requirements
| ID | Statement |
|---|---|
| FR-QA-001 | Schema-driven test input, isolated synthetic cases/credentials/results; immutable staging run even after edits/publish; scenario metadata includes role-play tips and expected outcomes (never production fields). |
| FR-QA-002 | Versioned golden cases with expected tool calls, state transitions, answers, flags and end statuses; separate invalid test run from failure. |
| FR-QA-003 | Compare recognition, task correctness, mandatory coverage, false flags, recall, latency p50/p95, interruptions, silence, model reliability; human listening sample. |
| FR-QA-004 | Publish gate requires owner-approved thresholds/required test evidence; test iterations explicit versions; no test dial to unapproved numbers. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
