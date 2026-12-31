# Logical data model

Use PostgreSQL with UUIDs, timestamptz UTC, JSONB only for variable schema/context/version definitions or approved flexible metadata; relational keys for case, attempt, response and lifecycle. Migrations in backend via Alembic. This is logical target, not complete SQL DDL. All tables live in the `callbacksurvey` schema (ADR-016). CP-01 tables: organisations, principals, permissions/roles/role_permissions/sod_rules, role_assignments, audit_events, audit_chain_heads, audit_checkpoints, bff_sessions. CP-02 adds source registry, minimal configuration (program_versions, survey_versions, assignment pin/hash — CP00-048), requests, cases, snapshots, assignments, outbox_events (written; relayed once TaskIQ is deployed). Subsequent checkpoints extend the schema compatibly. Revision 0.2.0-proposed.

| Table | Key fields and relationships | Constraints / indexes |
|---|---|---|
| organisations | id, organisation_code, name, active | exactly one row seeded from configuration (ADR-013) |
| principals | id, organisation_id, principal_type USER/GROUP, external_ref (IdP subject or group id), first_seen_at | unique (organisation_id, principal_type, external_ref); no names/emails stored beyond minimal display reference |
| permissions, roles, role_permissions, sod_rules | seeded from access-control-model.md; role_permissions carry scope_level O/S/T | changed only by migration; matrix-conformance test |
| role_assignments | id, organisation_id, principal_id, role_code, scope (market/program/source arrays or null), reason, granted_by, granted_at, expires_at, revoked_at, revoked_by, revoke_reason, row_version | append-style: revoke sets fields, never deletes; SoD checked on insert; index principal/active |
| source_systems | id, source_code, allowed_programs, identity_binding, active | unique source code; no raw secrets |
| programs, program_versions | code, market, version, input/output contracts, profile refs, state, hash | unique code/market/version; one active release |
| profiles, profile_versions | type VOICE/AGENT/EXECUTION/EVALUATION, config, provider capabilities, status | typed, version pinned |
| surveys, survey_versions | id, version, graph, hash, state, release audit refs | unique versions; immutable frozen |
| question_blocks, block_versions | version, question definitions | immutable frozen |
| survey_block_refs | survey_version_id, block_version_id, order | unique position; no dangling refs |
| assignment_rule_versions | program_version, conditions/priority, survey version refs | explicit default/none; conflict validation |
| callback_requests | id, source_id, external_reference_id, payload_hash, received_at, safe payload reference | UNIQUE(source_id,external_reference_id) |
| callback_cases | id, organisation_id, request_id, market, program, lifecycle status, cancel_requested_at/by/reason, attention_reason, evaluation_error, sla_due_at, effective_outcome (projection), row_version, created_at, updated_at | unique request; status/due/source via request indexes |
| case_context_snapshots | id, case_id, schema hash, encrypted protected payload/reference, received_at | unique case initial snapshot; append-only revisions if authorised |
| case_assignments | case_id, effective_at, version_refs/hash, reason, actor, supersedes_id | immutable version snapshot; active selection, old kept |
| scheduled_jobs | case_id, action, due_at, state, lease_owner, fence, lease_expires, attempts | index due/state; dedupe key; transactional |
| call_attempts | case_id, assignment_id, attempt_no, lifecycle, channel, provider refs, dispositions, start/end | UNIQUE(case_id,attempt_no); one live claim per case; unique provider identity when present |
| voice_sessions | attempt_id, provider/model/settings hash, provider_session_id, start/end | unique provider/session; multiple per attempt |
| call_events | attempt_id, session_id, event_id, seq, time, offset_ms, payload/ref | unique event_id; index attempt/time |
| survey_runs | attempt_id, survey_version_id, current_state, status NOT_STARTED/IN_PROGRESS/COMPLETE/INCOMPLETE/UNVERIFIABLE, state_version | unique attempt initially; CAS |
| response_revisions | run_id, question_id, revision_no, candidate/validated value, answer status, candidate flag + reason, evidence refs, timestamp, idempotency key | unique(run,question,revision); unique tool result key; latest projection |
| recordings | attempt_id, media role, object_key, content hash, format, state, start_offset,duration | immutable object reference, partial/missing explicit |
| transcript_segments | attempt_id, role, offset_start/end, final_text, language, source, revision | time index, offsets validated, protected |
| evaluation_runs | attempt_id, profile/version, input_hash, status QUEUED/RUNNING/SUCCEEDED/FAILED, outcome (nullable; no INCOMPLETE), result_ref | idempotency tuple; old runs preserved |
| findings | evaluation_id (nullable for in-call candidates), attempt_id, question_id, rule_id, severity, evidence refs, validation_status CANDIDATE/VALIDATED/NOT_VALIDATED, resolution UNRESOLVED/CONFIRMED/DISMISSED/INCONCLUSIVE (projection of review decisions) | no confirmed mis-selling set by model; resolution changed only by review decision |
| review_tasks | case_id, evaluation_id, queue, owner, status, due | index status/due/owner |
| review_decisions | task_id, actor_id, decision, reason, supersedes, time | append-only |
| model_usage | attempt/session, provider, units, rate_version, currency, estimated/billed, timestamps | numeric nonnegative when available |
| audit_events | see audit-integrity.md §2 (organisation_id, chain_id, sequence, actor, action, entity, outcome, correlation, details, hash_version, prev_hash, hash) | UNIQUE(chain_id, sequence); update/delete/truncate triggers; role-based INSERT/SELECT-only grants in production (CP-09; ADR-016); protected reads |
| audit_chain_heads, audit_checkpoints | chain tip (last_sequence, last_hash); periodic checkpoints with anchor_state/anchor_ref | head row locked last in transaction |
| bff_sessions | session id hash, principal ref, encrypted token set, csrf hash, created/last_seen/idle and absolute expiry | `callbacksurvey` schema (ADR-016); written only by the BFF; expired rows purged; dedicated BFF role in production (CP-09) |
| outbox_events, processed_events | event_id, aggregate_type, aggregate_id, aggregate_version, event_type, payload, created, available_at, published_at, attempts, last_error | unique event ID; written from CP-02; outbox relay (deployed with TaskIQ, ADR-011) publishes to TaskIQ; consumer unique(event,consumer) (CP-02) |
| webhook_endpoints, webhook_deliveries | source_id, allowed destination/secret ref, event_id, signed attempt state/next_due | approved registered endpoint; unique endpoint/event |

No FK to external customer, agent or policy master. Protect PII columns or encrypted object references, let case search use permissioned minimal fields. Foreign-key deletion restrictions and retention workflow guard history. Do not use JSONB to bypass version validation.
