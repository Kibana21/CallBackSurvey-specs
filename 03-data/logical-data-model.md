# Logical data model

> **CP-04 (2 Jan 2027).** The run tables are realised by migration `0013` as specified in [cp04-data-model.md](cp04-data-model.md): `conversation_workflow_snapshots` (new), `survey_runs` (with `run_kind`, a nullable `attempt_id` and encrypted customer content), `survey_run_events` (new; the conversation trace, distinct from the attempt-level `call_events` of CP-05) and `response_revisions`. Where the target rows for `survey_runs` and `response_revisions` below differ, cp04-data-model.md governs.

Use PostgreSQL with UUIDs, timestamptz UTC, relational columns for stable operational data and JSON documents for variable program-specific content (hybrid model, [ADR-017](../07-decisions/ADR-017-hybrid-relational-json-storage.md)): JSONB for non-sensitive schemas, configuration documents and masked projections; an encrypted JSON document for sensitive case context (ADR-018); relational keys for case, attempt, response and lifecycle. No program-specific business attribute becomes a core-table column, and no EAV tables are used. Migrations in backend via Alembic. This is logical target, not complete SQL DDL. All tables live in the `callbacksurvey` schema (ADR-016). CP-01 tables: organisations, principals, permissions/roles/role_permissions/sod_rules, role_assignments, audit_events, audit_chain_heads, audit_checkpoints, bff_sessions. CP-02 adds source registry, minimal configuration (program_versions, survey_versions, assignment pin/hash — CP00-048), requests, cases, snapshots, assignments, outbox_events (written; relayed once TaskIQ is deployed). Subsequent checkpoints extend the schema compatibly. Revision 0.4.0 (CP-03A, 1 Jan 2027): the CP-03 physical model (lifecycle columns, question modules, conversation profiles, reviews, lifecycle events, holds, assignment decisions; migrations 0010–0012) is in [cp03-data-model.md](cp03-data-model.md), for owner approval. In the target table below, `question_blocks`/`block_versions`/`survey_block_refs` are realised as `question_modules`/`question_module_versions`/`survey_module_refs`, and `profiles`/`profile_versions` as `conversation_profiles`/`conversation_profile_versions` for the one profile type CP-03 needs.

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

## CP-02 physical model (final draft, CP-02A — owner approval pending)
All tables live in schema `callbacksurvey` (tests: `callbacksurvey_test`); every scoped table carries `organisation_id` (ADR-013). Where this section and the target table above differ for a CP-02 table, this section governs.

### Tables and columns
| Table | Relational columns (operational) | JSON document columns | Constraints, indexes, triggers |
|---|---|---|---|
| source_systems | id, organisation_id, source_code, source_type (API/MANUAL), is_synthetic, active, identity_issuer, identity_client_id, row_version, created_at/by, updated_at/by | — | unique (organisation_id, source_code); unique (identity_issuer, identity_client_id) where not null; check API ⇔ binding present |
| source_program_grants | source_id, program_code, market_code, granted_at, granted_by | — | PK (source_id, program_code, market_code); changes audited (`source.program_grants_changed`) |
| programs | id, organisation_id, program_code, market_code, created_at | — | unique (organisation_id, program_code, market_code) |
| program_versions | id, program_id, version_no, state (§7 enum), test_only, manual_intake_allowed, input_schema_hash, content_hash, created_at, activated_at, superseded_at | **input_schema** (JSONB; validated against the program-input meta-schema; carries `x-classification`), **classification_map** (JSONB; pointer → class, derived deterministically from the schema) | unique (program_id, version_no); partial unique one ACTIVE per program; trigger: content columns immutable once not DRAFT, only §7 state transitions allowed, no DELETE |
| surveys | id, organisation_id, survey_code, market_code | — | unique (organisation_id, survey_code, market_code) |
| survey_versions | id, survey_id, version_no, state, title, content_hash, definition_hash (null in CP-02) | **definition_document** (JSONB, null in CP-02; CP-03 defines and validates its schema) | one ACTIVE per survey; check (definition_document IS NULL) = (definition_hash IS NULL); immutability trigger. A version with a null definition is **not executable**. |
| assignment_rule_versions | id, program_version_id, version_no, state, rule_schema_version, content_hash | **rule_document** (JSONB; validated against `assignment-rule-document.v<rule_schema_version>`) | one ACTIVE per program version; immutability trigger |
| callback_requests | id, organisation_id, source_id, external_reference_id, payload_hash, hash_key_id, received_at, correlation_id | — | **UNIQUE (source_id, external_reference_id)**; no context values |
| callback_cases | id, organisation_id, request_id, source_id, source_code, program_code, market_code, program_version_id, status, is_synthetic, assignment_reason, attention_reason, evaluation_error, sla_due_at, effective_outcome, cancel_requested_at, cancel_requested_by, cancel_reason_code, cancelled_at, cancelled_by, row_version, last_event_sequence, created_at, updated_at | — | unique request_id; indexes (organisation_id, created_at desc, id desc), status, (program_code, market_code), source_id, external_reference_id. **No business-context columns.** |
| case_context_snapshots | id, case_id, program_version_id, input_schema_hash, kek_id, wrapped_dek (bytea), nonce (bytea), ciphertext (bytea), aad_version, received_at | **masked_projection** (JSONB; structure-preserving; INTERNAL leaves only, all others `{"masked": true}`) | unique case_id; append-only trigger (no UPDATE/DELETE) |
| case_assignments | id, case_id, program_version_id, survey_version_id, assignment_rule_version_id, configuration_hash, basis, actor_type, actor_ref, effective_at, supersedes_id | — | immutable trigger; at most one non-superseded per case |
| case_events | event_id, organisation_id, case_id, sequence, event_type, schema_version, occurred_at, actor_type, actor_ref, correlation_id | **payload** (JSONB; `cp02-case-events.schema.json`; ids and codes only) | PK event_id; unique (case_id, sequence); append-only trigger. Business timeline. |
| outbox_events | event_id, aggregate_type, aggregate_id, aggregate_version, event_type, schema_version, created_at, available_at, published_at (null), publish_attempts (0), last_error_code | **envelope** (JSONB; full `domain-event` envelope as it will be published) | PK event_id (= case_events.event_id); index (published_at null, available_at). Publication queue only; not history. No relay in CP-02. |
| call_attempts | id, case_id, attempt_no, status, channel, technical_disposition, conversation_disposition, started_at, ended_at, created_at | — | unique (case_id, attempt_no); partial unique (case_id) where status is live; written only by the test factory in CP-02 |

### Responsibilities
- `case_events` is the business lifecycle history and timeline. `audit_events` is security and accountability audit (CP-01 chain, unchanged). `outbox_events` is reliable future publication. All three are written in the business transaction; there is no event sourcing and no relay, TaskIQ or Redis (ADR-011).
- A new program or schema change inserts `programs` / `program_versions` / `assignment_rule_versions` rows only. No DDL, no model change, no migration (AC-F002-021).
- `processed_events` is deferred to the checkpoint that introduces asynchronous consumers (D-17).

### Migration plan (Alembic, forward-only in development; round-trip only on `callbacksurvey_test`)
| Migration | Content |
|---|---|
| 0006_source_registry | source_systems, source_program_grants |
| 0007_configuration_minimal | programs, program_versions, surveys, survey_versions, assignment_rule_versions; immutability triggers |
| 0008_intake_cases | callback_requests, callback_cases, case_context_snapshots, case_assignments, case_events, outbox_events; append-only triggers |
| 0009_call_attempts | call_attempts with live-attempt partial unique index |

No migration creates databases, roles or schemas, alters CP-01 tables, or touches audit triggers. Note: as in the accepted CP-01 migrations, hand-named check constraints receive the metadata naming-convention prefix twice (e.g. `ck_program_versions_ck_program_versions_state`); this is cosmetic and kept for consistency. Synthetic configuration and sources are loaded by `callbacksurvey seed synthetic` (local/test only), not by migrations.
