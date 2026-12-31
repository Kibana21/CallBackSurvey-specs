# F013 — Reporting, costs and result notifications

Status: Proposed | Checkpoint: CP-09 | Business requirement(s): BR-013,BR-014 | Dependencies: F002,F009,F010,F011

## Objective

Operational dashboards and approved upstream results; no misleading denominators.
## Scope and exclusions
Basic operation list metrics may arise earlier; full analytics, usage reconciliation and external webhook reliability elaborated nearer CP-09.
## Interfaces / UI
Dashboard, reporting filters/definitions, authorised exports, webhook delivery view.
## Functional requirements
| ID | Statement |
|---|---|
| FR-RPT-001 | Aggregate cases vs attempts vs evaluable runs with time/market/program and test exclusions; completion, contact, retries, open SLA and outcome counts. |
| FR-RPT-002 | Provide product/channel/source and approved selling-agent views only with scope, sufficient aggregation and permitted inputs; suspected vs confirmed separated. |
| FR-RPT-003 | Capture model/telephony usage with timestamp, units, currency and estimate/billed source; missing unknown not zero. |
| FR-RPT-004 | Signed webhook events to registered endpoint, at-least-once delivery with dedupe ID, backoff/dead-letter and replay controls; minimal approved result fields. |
## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md and relevant contracts. Any conflict is an explicit design decision; later phase endpoints not enabled early.
## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Duplicate command/event uses stable idempotency key. Unexpected failures record safe correlation, preserve original evidence and route retry/reconciliation; no fabricated success. UI indicates pending/error/empty/missing state.
## Completion gate
See acceptance-criteria.md and test-scenarios.md; approve dependencies and relevant open ADRs before implementation. Record evidence and remaining limitations; never mark acceptance automatically.
