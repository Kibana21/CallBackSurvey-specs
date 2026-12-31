# F004 — Survey Studio and version governance

Status: Proposed | Checkpoint: CP-03 | Business requirement(s): BR-003, BR-012 | Dependencies: F001,F003

## Objective

Author reusable blocks, typed variables, question flows, program/agent/execution/evaluation profiles and approved definitions.
## Scope and exclusions
Initial structured/hybrid authoring. Raw prompt advanced editor only with lint and backend gate enforcement; no general arbitrary agent builder. Staging approval requires agreed test evidence; CP-03 may use static/text validation until CP-04 runtime.
## Interfaces / UI
Survey Studio library, builder, variable schema, profile settings, version history, stage/approve/publish. Program and profile config reusable.
## Functional requirements
| ID | Statement |
|---|---|
| FR-SUR-001 | Authors create draft program, survey (with metadata: title, product, channel, tags, focus), reusable block/question, persona, model and execution/evaluation profiles with typed required variables, output schema and sensitivity/access rules. |
| FR-SUR-002 | Support yes/no, single/multi-choice, multi-select, numeric and free-text; mandatory/optional, conditional applicability, default next and per-answer routing, strict/paraphrase mode, examples and remedial text. |
| FR-SUR-003 | Freeze staging snapshot with resolved versions/hashes; validate graph/tool/variable references, terminal paths, bounded cycles and release diffs. |
| FR-SUR-004 | Implement maker-checker: draft -> staging -> pending approval -> approved -> active; no self approval; immutable frozen versions; preserve superseded releases. |
| FR-SUR-005 | Schema-driven test form and redacted preview; approval checks required test evidence and blocking decisions; actual runtime/test calls phase-specific. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
