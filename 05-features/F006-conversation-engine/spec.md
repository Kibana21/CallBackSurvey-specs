# F006 — Conversation execution and prompt compiler

Status: Proposed | Checkpoint: CP-04 | Business requirement(s): BR-005,BR-010 | Dependencies: F004,F005

## Objective

Execute validated state graph in Python, compile state-scoped prompts and persist events/response revisions; use text simulator first.
## Scope and exclusions
Design finalised after SPIKE-01 (Gemini Live feasibility). Implements behaviour requirements BEH-001..BEH-013. In-call flags are candidates only (ADR-009). Structured prompt representations inspired by OpenAI guide. Native audio cannot guarantee exact phrases: test playback/approved fallback. No provider-specific API in domain state.
## Interfaces / UI
Text simulator with rendered current state, allowed actions, transition log and responses; pure Python unit and scenario tests.
## Functional requirements
| ID | Statement |
|---|---|
| FR-CON-001 | Backend owns current state/gates, transition and mandatory completion; no direct model state/outcome writes. |
| FR-CON-002 | Compile role/objective, safe context, current state, question instructions, sample phrasing, permitted tools, safety/exception rules; version/hash each instruction set. |
| FR-CON-003 | Validate each tool request against state, schema, scoped case, idempotency and evidence; persist answer revisions, candidate flags and event atomically. In-call flags are candidates only, never authoritative outcomes. |
| FR-CON-004 | Handle refusal/noise/unclear/unsupported language, callbacks, inactivity and early termination via bounded policies; no false PASS. |
| FR-CON-005 | Backend completion gate checks applicable required answers, identity/disclosure and evidence; unresolved mandatory items routed review/unverifiable/incomplete. |
| FR-CON-006 | Behaviour profile and prompt compiler implement conversation behaviour requirements BEH-001..BEH-013 unless replaced by an approved decision. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
