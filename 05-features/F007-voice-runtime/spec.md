# F007 — Browser voice runtime and provider abstraction

Status: Proposed | Checkpoint: CP-05 | Business requirement(s): BR-005,BR-010 | Dependencies: F001,F006

## Objective

Integrate Gemini prototype as adapter with controlled browser sessions; no real outbound telephony.
## Scope and exclusions
Design informed by SPIKE-01; implements BEH-020..BEH-026. Gemini Live initially; OpenAI Realtime/GPT-Live/chained alternatives deferred. No model region or actual support claims without integration validation.
## Interfaces / UI
Browser test call view with timer, transcript, checklist, connected/interrupt/ended states; protected test session start/stop.
## Functional requirements
| ID | Statement |
|---|---|
| FR-VOC-001 | Define VoiceProvider and transport contracts with capabilities; fake and Gemini browser only initially; credentials remain server-side. |
| FR-VOC-002 | Negotiate formats, stream bidirectional audio asynchronously with bounded buffers, handle VAD, interruptions and playback cancellation; track actual delivery. |
| FR-VOC-003 | Create attempt/session before media, correlate lifecycle events; close/reconcile on timeout, disconnect or provider failure. Server-side recording only when permitted. |
| FR-VOC-004 | Configurable voice/language/style, call duration, inactivity messages and provider model version; cap concurrent sessions. |
| FR-VOC-005 | Voice runtime implements behaviour requirements BEH-020..BEH-026 with configurable defaults; mic audio neither forwarded nor recorded before attempt start. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
