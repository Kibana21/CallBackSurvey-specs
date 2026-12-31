# Logical data model

Use PostgreSQL with UUIDs, timestamptz UTC, JSONB only for variable schema/context/version definitions or approved flexible metadata; relational keys for case, attempt, response and lifecycle. Migrations in backend via Alembic. This is logical target, not complete SQL DDL. CP-01/02 minimal tables first; subsequent checkpoint extends schema compatibly.

| Table | Key fields and relationships | Constraints / indexes |
|---|---|---|
| users, groups, roles, permissions, user/group_role, role_permission | external_subject, source/market/program scope | unique identity/role mapping; production SSO |
| source_systems | id, source_code, allowed_programs, identity_binding, active | unique source code; no raw secrets |
| programs, program_versions | code, market, version, input/output contracts, profile refs, state, hash | unique code/market/version; one active release |
| profiles, profile_versions | type VOICE/AGENT/EXECUTION/EVALUATION, config, provider capabilities, status | typed, version pinned |
| surveys, survey_versions | id, version, graph, hash, state, release audit refs | unique versions; immutable frozen |
| question_blocks, block_versions | version, question definitions | immutable frozen |
| survey_block_refs | survey_version_id, block_version_id, order | unique position; no dangling refs |
| assignment_rule_versions | program_version, conditions/priority, survey version refs | explicit default/none; conflict validation |
| callback_requests | id, source_id, external_reference_id, payload_hash, received_at, safe payload reference | UNIQUE(source_id,external_reference_id) |
| callback_cases | id, request_id, market, program, lifecycle, row_version, created_at, updated_at, SLA/due | unique request; status/due/source via request indexes |
| case_context_snapshots | id, case_id, schema hash, encrypted protected payload/reference, received_at | unique case initial snapshot; append-only revisions if authorised |
| case_assignments | case_id, effective_at, version_refs/hash, reason, actor, supersedes_id | immutable version snapshot; active selection, old kept |
| scheduled_jobs | case_id, action, due_at, state, lease_owner, fence, lease_expires, attempts | index due/state; dedupe key; transactional |
| call_attempts | case_id, assignment_id, attempt_no, lifecycle, channel, provider refs, dispositions, start/end | UNIQUE(case_id,attempt_no); one live claim per case; unique provider identity when present |
| voice_sessions | attempt_id, provider/model/settings hash, provider_session_id, start/end | unique provider/session; multiple per attempt |
| call_events | attempt_id, session_id, event_id, seq, time, offset_ms, payload/ref | unique event_id; index attempt/time |
| survey_runs | attempt_id, survey_version_id, current_state, status, state_version | unique attempt initially; CAS |
| response_revisions | run_id, question_id, revision_no, candidate/validated value, answer status, evidence refs, timestamp, idempotency key | unique(run,question,revision); unique tool result key; latest projection |
| recordings | attempt_id, media role, object_key, content hash, format, state, start_offset,duration | immutable object reference, partial/missing explicit |
| transcript_segments | attempt_id, role, offset_start/end, final_text, language, source, revision | time index, offsets validated, protected |
| evaluation_runs | attempt_id, profile/version, input_hash, outcome, status, result_ref | idempotency tuple; old runs preserved |
| findings | evaluation_id, question_id, rule_id, severity, evidence refs, status suspected | no confirmed mis-selling set by model |
| review_tasks | case_id, evaluation_id, queue, owner, status, due | index status/due/owner |
| review_decisions | task_id, actor_id, decision, reason, supersedes, time | append-only |
| model_usage | attempt/session, provider, units, rate_version, currency, estimated/billed, timestamps | numeric nonnegative when available |
| audit_events | id, actor_type/id, action, entity/ref, time, sequence, correlation, minimal details, hash/checkpoint | append-only; protected reads |
| outbox_events, processed_events | event_id, aggregate, payload, created, published, retry etc | unique event ID; consumer unique(event,consumer) |
| webhook_endpoints, webhook_deliveries | source_id, allowed destination/secret ref, event_id, signed attempt state/next_due | approved registered endpoint; unique endpoint/event |

No FK to external customer, agent or policy master. Protect PII columns or encrypted object references, let case search use permissioned minimal fields. Foreign-key deletion restrictions and retention workflow guard history. Do not use JSONB to bypass version validation.
