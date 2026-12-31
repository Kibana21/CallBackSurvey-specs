# Events
Envelope: event_id UUID, event_type, schema_version, occurred_at UTC, correlation_id, case_id when applicable, attempt_id/session_id nullable, sequence per aggregate, payload minimised. Event ids unique; consumers dedupe and tolerate out-of-order events by aggregate version. Durable business events/outbox in same transaction. Operational media events may be high-volume and separate telemetry; don't put raw audio in DB/outbox.

| Event | Source / effect |
|---|---|
| CALLBACK_REQUEST_ACCEPTED | API -> case/audit |
| CASE_ASSIGNED / CASE_ASSIGNMENT_REQUIRED | assignment engine |
| CASE_STATUS_CHANGED | domain transitions/outbox |
| CONFIG_VERSION_PUBLISHED | maker/checker |
| CALL_ATTEMPT_CREATED / DIAL_INTENT_RECORDED | scheduler/runtime |
| CALL_CONNECTED / CALL_ENDED / CALL_RECONCILIATION_REQUIRED | transport, normalised |
| VOICE_SESSION_STARTED / ENDED | adapter |
| TRANSCRIPT_SEGMENT_FINALIZED | media pipeline, offsets |
| TOOL_EXECUTED / TOOL_REJECTED | engine, safe args references |
| ANSWER_RECORDED / ANSWER_REVISED | engine durable revisions |
| STATE_TRANSITIONED | engine, reason/from/to |
| EVIDENCE_FINALIZED / EVIDENCE_INCOMPLETE | media storage |
| EVALUATION_COMPLETED / FAILED | worker, reference and outcome |
| REVIEW_TASK_CREATED / REVIEW_DECIDED | reviewer |
| CASE_CLOSED | domain, source delivery |
| WEBHOOK_DELIVERY_ATTEMPTED | integration worker |
| AUDIT_EVENT_RECORDED | protected audit (not external) |

External webhooks limited to approved case status, evaluation completion and closure; no conversation/audio/PII payload by default. Event schema in 04-contracts/event-schemas/domain-event.schema.json; explicit external contract separately.
