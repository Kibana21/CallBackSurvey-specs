# F005 — Configurable survey assignment

Status: Proposed | Checkpoint: CP-03 | Business requirement(s): BR-004 | Dependencies: F003,F004

## Objective

Select one approved, active survey version from typed case facts and pin it with resolved block/profile/rule hashes; provide explainability. Reusable blocks are composed at authoring time (F004), never per case at assignment (ADR-008).
## Scope and exclusions
Risk profile can be supplied or configured in rule inputs; no inferred sensitive risk scoring by model. Conditional applicability (e.g. selected-client, replacement) executes inside the selected approved survey; every reachable variant is therefore staged and tested as part of that survey.
## Interfaces / UI
Rule editor and simulator with sample typed case, applied rules and selected version.
## Functional requirements
| ID | Statement |
|---|---|
| FR-ASN-001 | Define ordered, typed deterministic predicates over approved input variables that **select one approved, active survey version** (no runtime block composition); explicit precedence and default allowed only if approved; check overlap/unknown inputs. Conditional applicability executes inside the selected survey. |
| FR-ASN-002 | Support explicit approved survey_code where program allows it; otherwise rule selection; no silently substituted unknown code. |
| FR-ASN-003 | At assignment pin resolved program/survey/block/profile/rule IDs and hash; subsequent publishes do not change queued cases. Reassign only pre-attempt by authorised action, audit old/new. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
