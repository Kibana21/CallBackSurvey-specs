# Events
Envelope: event_id UUID, event_type, schema_version, occurred_at UTC, correlation_id, aggregate_type, aggregate_id, aggregate_version (per-aggregate monotonic), case_id when applicable, attempt_id/session_id nullable, sequence, payload minimised. CP-02 event payloads are defined in [cp02-case-events.schema.json](../04-contracts/event-schemas/cp02-case-events.schema.json) (CP-02A): `CALLBACK_REQUEST_ACCEPTED`, `CASE_ASSIGNED`, `CASE_ASSIGNMENT_REQUIRED`, `CASE_STATUS_CHANGED`, `CASE_CANCEL_REQUESTED`. Each is written once to `case_events` (business timeline) and once to `outbox_events` (publication; same `event_id`) in the business transaction. Payloads carry ids and controlled codes only. `aggregate_version` is the case `row_version` after the transaction, and `sequence` is the per-case event counter. Replays and rejected commands emit no events. Event ids unique; consumers dedupe and tolerate out-of-order events by aggregate version. Durable business events/outbox in same transaction. Operational media events may be high-volume and separate telemetry; don't put raw audio in DB/outbox.

| Event | Source / effect |
|---|---|
| CALLBACK_REQUEST_ACCEPTED | API -> case/audit |
| CASE_ASSIGNED / CASE_ASSIGNMENT_REQUIRED | assignment engine. From CP-03 also emitted for manual assignment, reassignment and re-evaluation ([cp03-case-events.schema.json](../04-contracts/event-schemas/cp03-case-events.schema.json), a compatible extension: new basis and reason values, optional `supersedes_assignment_id`). No new case event type. |
| CASE_STATUS_CHANGED | domain transitions/outbox |
| CONFIG_VERSION_PUBLISHED | maker/checker. **Not emitted in CP-03:** configuration changes are recorded in `configuration_lifecycle_events` and audit; a domain event is added when an asynchronous consumer exists (CP-06 or later). |
| CALL_ATTEMPT_CREATED / DIAL_INTENT_RECORDED | scheduler/runtime |
| CALL_CONNECTED / CALL_ENDED / CALL_RECONCILIATION_REQUIRED | transport, normalised |
| VOICE_SESSION_STARTED / ENDED | adapter |
| TRANSCRIPT_SEGMENT_FINALIZED | media pipeline, offsets |
| TOOL_EXECUTED / TOOL_REJECTED | engine, safe args references |
| ANSWER_RECORDED / ANSWER_REVISED | engine durable revisions |
| STATE_TRANSITIONED | engine, reason/from/to |
| EVIDENCE_FINALIZED / EVIDENCE_INCOMPLETE | media storage |
| EVALUATION_COMPLETED / FAILED | worker, reference and outcome (nullable) |
| FINDING_VALIDATED / FINDING_RESOLVED | evaluation / review decision |
| CASE_EFFECTIVE_OUTCOME_CHANGED | projection recomputed |
| REVIEW_TASK_CREATED / REVIEW_DECIDED | reviewer |
| CASE_CANCEL_REQUESTED | cancel during live attempt |
| CASE_CLOSED | domain, source delivery |
| WEBHOOK_DELIVERY_ATTEMPTED | integration worker |
| AUDIT_EVENT_RECORDED | not used: audit records are written directly in the business transaction (audit-integrity.md), not via outbox |

External webhooks limited to approved case status, evaluation completion and closure; no conversation/audio/PII payload by default. Event schema in 04-contracts/event-schemas/domain-event.schema.json; explicit external contract separately.

## CP-04 run events (2 Jan 2027)
`TOOL_EXECUTED`, `TOOL_REJECTED`, `ANSWER_RECORDED`, `ANSWER_REVISED` and `STATE_TRANSITIONED` are written from CP-04 Milestone 1 as **run events** in `survey_run_events`, together with the other controlled run event types of [cp04-data-model.md](cp04-data-model.md) §4 and §12. They are not case events and not outbox events: a CP-04 run writes nothing to `case_events` or `outbox_events`. Which run events become domain events for an operational run is decided with CP-05. Details carry identifiers and controlled codes; proposed values and tool arguments are encrypted.
