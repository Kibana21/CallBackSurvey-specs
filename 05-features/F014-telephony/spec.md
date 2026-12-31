# F014 — Enterprise telephony integration

Status: Proposed | Checkpoint: CP-08 | Business requirement(s): BR-011,BR-010 | Dependencies: F007,F011

## Objective

Add approved Genesys/PSTN transport without redesigning case or survey engine; fail closed for unresolved provider limits.
## Scope and exclusions
Genesys APIs/media path, quote, caller identity and approvals not verified; implementation detail deferred to checkpoint. No live dial requested or performed.
## Interfaces / UI
Provider operations and call queue; sandbox integration and controlled pilot evidence.
## Functional requirements
| ID | Statement |
|---|---|
| FR-TEL-001 | Implement approved provider interface for outbound attempt, call status, actual audio media, hangup, provider ID and capability/config; verify caller ID and allowed market. |
| FR-TEL-002 | Negotiate supported codecs/rates and duplex audio; validate playback/interrupt, server-side recording and time offsets; reconcile provider events. |
| FR-TEL-003 | Enforce permissions, contact restrictions, scheduling windows/caps and stop/reconcile controls; production release requires compliance, privacy, security and operations approvals. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
