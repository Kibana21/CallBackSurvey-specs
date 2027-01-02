# CP-04 data model (proposed)

| Item | Value |
|---|---|
| Revision | 0.4.0, 2 Jan 2027: §13 added (Milestone 2: no schema change; what is now written). Revision 0.3.0, 2 Jan 2027: §12 added, the model as built in Milestone 1 (migration `0013`). Revision 0.2.0, 2 Jan 2027: owner decisions of 2 Jan 2027 recorded (D4-04, D4-08 approved; Q4-2..Q4-4, Q4-12; R4-1, R4-3, R4-4, R4-5). Revision 0.1.0-proposed, 1 Jan 2027 |
| Status | **Migration `0013` was written and applied in Milestone 1 (2 Jan 2027) under the owner's authorisation: to `callbacksurvey_test` (round trip tested) and, forward only, to the development schema `callbacksurvey`, where it added four empty tables and changed no existing row.** §12 lists where the built model differs from §3 |
| Follows | [logical-data-model.md](logical-data-model.md) (target names `survey_runs`, `response_revisions`), [cp03-data-model.md](cp03-data-model.md), ADR-003, ADR-016, ADR-017, ADR-018, [data-classification.md](data-classification.md) |
| Design | [conversation-execution.md](../02-architecture/conversation-execution.md), [conversation-snapshot-compiler.md](../02-architecture/conversation-snapshot-compiler.md) |

## 1. Principles carried forward
- Database `Call360_db`, schemas `callbacksurvey` (development) and `callbacksurvey_test` (tests), the one existing credential, Alembic, forward-only in development. **No new database, schema, role, credential, extension, queue or infrastructure.**
- Hybrid storage (ADR-017): relational columns for identifiers, relationships, lifecycle and what must be filtered or joined; JSON for structured content that varies by survey. **A new business question never needs a migration.**
- Sensitive content is stored once, encrypted with the existing envelope pattern (ADR-018). Nothing sensitive is duplicated in plaintext columns, JSONB, events or logs.
- Append-only where history matters, enforced by triggers as for audit rows and frozen versions.
- Every scoped table carries `organisation_id` (ADR-013).

## 2. The nine things that must not be confused

| Concept | What it is | Where it lives | Checkpoint |
|---|---|---|---|
| Callback case | The obligation to contact a customer | `callback_cases` | CP-02 (unchanged) |
| Assigned survey | The one survey version a case is pinned to | `case_assignments` (current = not superseded) | CP-02/03 (unchanged) |
| Call attempt | One technical try to reach the customer | `call_attempts` | CP-05, CP-08 (table exists; unchanged in CP-04) |
| **Conversation run** | One execution of a survey version from opening to an ending | **`survey_runs`** | **CP-04** |
| **Conversation event** | One thing that happened in a run, accepted or rejected | **`survey_run_events`** | **CP-04** |
| **Question response** | The current accepted answer to one question in one run | Latest row per question in **`response_revisions`** | **CP-04** |
| **Response revision** | Every version of that answer, including corrections | **`response_revisions`** | **CP-04** |
| Conversation disposition | What happened in the conversation | `survey_runs.conversation_disposition` (and, from CP-05, copied to the attempt) | CP-04 |
| Business outcome | PASS, REVIEW, ESCALATE, UNVERIFIABLE | `evaluation_runs` | CP-06. **No column for it exists in CP-04** |

A case can have many attempts; an attempt has at most one run; a run has many events and many response revisions. In CP-04 a run has no attempt and no case: it is a Playground test.

## 3. New tables (four)

### 3.1 `conversation_workflow_snapshots` — immutable
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| organisation_id | uuid FK | |
| survey_version_id | uuid FK `survey_versions` | |
| program_version_id | uuid FK `program_versions` | |
| snapshot_schema_version | integer | 1 |
| compiler_version | text | `cp04-snapshot-1` |
| snapshot_hash | char(64) | SHA-256 of the canonical document |
| definition_hash | char(64) | The survey content it was compiled from. For a draft, the hash of the draft content at that moment |
| source_state | text | `FROZEN` or `DRAFT` (a draft tested in the Playground; approved D4-11) |
| test_only | boolean | True for everything today |
| state_count | integer | For lists and size display |
| document | jsonb | `workflow-snapshot.v1`. Configuration only: no customer value (classification INTERNAL) |
| created_at | timestamptz | |

Constraints: `UNIQUE (survey_version_id, program_version_id, snapshot_schema_version, compiler_version, definition_hash)`; check on `source_state`; **no update, no delete** (trigger, as for frozen versions). Index on `snapshot_hash`.

A stored row is what makes "the same snapshot the run executed" a database fact rather than a recomputation that a later compiler version could change.

### 3.2 `survey_runs`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | Run identifier |
| organisation_id | uuid FK | |
| run_kind | text | `PLAYGROUND` in CP-04. `ATTEMPT` is reserved for CP-05 |
| case_id | uuid FK `callback_cases`, null | Null for a Playground run |
| assignment_id | uuid FK `case_assignments`, null | The pinned assignment, for a case run |
| attempt_id | uuid FK `call_attempts`, null | From CP-05. Unique when not null |
| survey_version_id | uuid FK | **The pinned version.** Never re-resolved |
| program_version_id | uuid FK | |
| snapshot_id | uuid FK `conversation_workflow_snapshots` | |
| snapshot_hash | char(64) | Copied, so a run row is self-describing |
| configuration_hash | char(64), null | From the assignment, for a case run |
| channel | text | `TEXT_SIMULATION` in CP-04 |
| requested_delivery_mode | text | `STEP_BY_STEP`, `FULL_WORKFLOW`, `HYBRID` |
| delivery_mode | text | The mode actually used (differs only after an explicit fallback) |
| status | text | `NOT_STARTED`, `IN_PROGRESS`, `COMPLETE`, `INCOMPLETE`, `UNVERIFIABLE` (state-machines §3) |
| conversation_disposition | text | state-machines §2 values; `NOT_STARTED` until the run ends |
| end_reason | text, null | §5 |
| failure_code | text, null | Controlled code for a technical failure |
| verification_status | text | `NOT_REQUIRED`, `NOT_EVALUATED`, `PASSED`, `FAILED`. **Independent of status, disposition and end reason**: once `PASSED` it is never changed by how the conversation ends (Q4-4) |
| evidence_status | text | `NOT_REQUIRED`, `NOT_AVAILABLE_IN_SIMULATION` in CP-04. `COMPLETE` and `INCOMPLETE` are reserved for operational runs (CP-05). A simulation never records evidence as satisfied (R4-5) |
| mandatory_declined_count | integer | Mandatory questions the customer declined where the configuration let the conversation continue. Kept apart from completion (Q4-4) |
| unresolved_count | integer | Questions and sections whose applicability could not be decided (R4-1) |
| current_state_id | text | A snapshot state id |
| state_version | integer | Compare-and-set; increments on every accepted change |
| event_seq | integer | Last event sequence number |
| version_unavailable_during_run | boolean | Set when the pinned version was put on hold or withdrawn while the run was active |
| is_synthetic, test_only | boolean | Both true in CP-04 |
| state_document | jsonb | Engine state that is **not** customer content: answer status per question; **applicability per question and section (`APPLIES`, `DOES_NOT_APPLY`, `UNRESOLVED`) with its cause code**; gate results; counters; skipped items with reason codes; outstanding mandatory question ids split into not answered and unresolved; mandatory questions declined; evidence status per question that requires evidence; delivered-message markers; follow-up request codes; phase and awaiting |
| protected_document | bytea, null | Encrypted (ADR-018): the synthetic customer context of a Playground run, the current accepted answer values, text captured by handlers (preferred callback time) |
| kek_id, wrapped_dek, nonce, aad_version | | Envelope columns, as `case_context_snapshots` |
| started_at, ended_at, expires_at | timestamptz | `expires_at`: after it an unfinished run is finalised as interrupted when next read |
| created_by | uuid FK `principals` | The tester (Playground) |
| created_at, updated_at | timestamptz | |

Constraints and indexes: checks on every enumerated column; `run_kind = 'PLAYGROUND'` ⇒ `evidence_status` is `NOT_REQUIRED` or `NOT_AVAILABLE_IN_SIMULATION`; `status` terminal ⇒ `ended_at` and `end_reason` not null; `run_kind = 'PLAYGROUND'` ⇒ `case_id`, `assignment_id`, `attempt_id` all null; partial unique on `attempt_id`; indexes `(organisation_id, created_at desc, id desc)`, `(created_by, created_at desc)`, `(survey_version_id)`, `(case_id)` where not null, `(status)` where `IN_PROGRESS`.

A case run (CP-05) reads the customer context from `case_context_snapshots`; it is not copied into the run.

### 3.3 `survey_run_events` — append-only
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| run_id | uuid FK | |
| seq | integer | Per-run, gapless. `UNIQUE (run_id, seq)` |
| event_type | text | §4 |
| occurred_at | timestamptz | |
| actor_kind | text | `SYSTEM`, `AGENT`, `OPERATOR`, `CHANNEL` |
| state_from, state_to | text, null | Snapshot state ids |
| state_version_after | integer | |
| tool_name | text, null | |
| call_id | text, null | The caller's id for the call |
| idempotency_key | char(64), null | Server-derived from (run, tool, call id). `UNIQUE (run_id, idempotency_key)` where not null |
| arguments_hash | char(64), null | Keyed hash (HMAC, as data-classification rule 7 requires for protected values) of the call's canonical arguments. The same call id with a different hash is `CALL_ID_CONFLICT` |
| result | text, null | `ACCEPTED`, `REJECTED` |
| result_code | text, null | Outcome or error code |
| details | jsonb | Ids and controlled codes only: question id, answer status, skip reason, transition kind, context hash, context size, delivery mode, counters |
| protected_details | bytea, null | Encrypted with the run's key: proposed value, tool arguments, rendered wording that contains customer fields. **No tool result is stored for replay**: a replay reports the recorded outcome code with the current directive (R4-4) |

No update, no delete (trigger). The state transition history, the tool-call history, the rejected actions, the technical failures and the record of what context was delivered are all this one table. A replayed call writes no second row; its count is kept in the run's `state_document`. Rejected calls are rows too, with their call id and arguments hash, so a retried rejection is recognised and not counted twice.

### 3.4 `response_revisions` — append-only
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| run_id | uuid FK | |
| question_key | text | `<section alias>.<question key>`: stable across survey versions |
| state_id | text | `step:<question_key>` |
| revision_no | integer | From 1. `UNIQUE (run_id, question_key, revision_no)` |
| answer_status | text | `ANSWERED`, `DECLINED`, `UNCLEAR`, `NOT_APPLICABLE` (`NOT_ASKED` is the absence of any row) |
| applicability | text | `APPLIES`, `DOES_NOT_APPLY`, `UNRESOLVED` at the time of this revision. Lets "definitively not applicable" be told from "could not be decided" without reading the run state (R4-1) |
| applicability_cause | text, null | For `UNRESOLVED`: `INFORMATION_MISSING`, `DEPENDS_ON_ANSWERS`, `MISSING_VALUE_NO_FALLBACK` |
| evidence_status | text | `NOT_REQUIRED`, `NOT_AVAILABLE_IN_SIMULATION` (CP-04); later `LINKED`, `MISSING` |
| answer_type | text | `YES_NO`, `SINGLE_CHOICE`, `MULTI_SELECT`, `NUMBER`, `FREE_TEXT`, `CONSENT` |
| revision_reason | text | `INITIAL`, `CUSTOMER_CORRECTION`, `CONFIRMED_AFTER_LOW_CONFIDENCE`, `NO_LONGER_APPLICABLE` (after a correction; the earlier answer stays in the history and is not used), `APPLICABILITY_RECORDED` (a question not asked because it does not apply or could not be decided) |
| supersedes_revision_id | uuid FK self, null | The revision this one replaces. Unique when not null (a revision is replaced at most once) |
| source_event_id | uuid FK `survey_run_events` | The accepted tool call that produced it |
| answer_document | bytea, null | Encrypted with the run's key: `{value, confidence, customer_confirmed, match_result, candidate_flag, evidence_refs}`. Null for `NOT_APPLICABLE` |
| created_at | timestamptz | |

No update, no delete. **A correction is a new row that points at the row it replaces; the earlier answer stays.** The current answer of a question is its highest `revision_no`. Every answer type fits the one encrypted JSON document, so a new question, option or type needs no migration.

## 4. Event types (controlled)
`RUN_STARTED`, `POSITION_RECOMPUTED` (after a correction: from, to, questions newly applicable, questions no longer applicable), `APPLICABILITY_UNRESOLVED` (question or section, cause), `CONTEXT_DELIVERED` (mode, kind, hash, size), `CONTEXT_MODE_FALLBACK`, `MESSAGE_DELIVERED`, `STATE_TRANSITIONED` (from, to, transition kind, reason), `STEP_SKIPPED` (reason), `TOOL_EXECUTED`, `TOOL_REJECTED` (error code), `ANSWER_RECORDED`, `ANSWER_REVISED`, `CONFIRMATION_REQUESTED`, `CLARIFICATION_REQUESTED`, `CLARIFICATION_LIMIT_REACHED`, `GATE_EVALUATED` (gate, result, attempt), `FIELDS_RELEASED` (field names, never values), `CUSTOMER_EVENT_REPORTED`, `FOLLOW_UP_REQUESTED` (callback, opt-out, handover), `VERSION_UNAVAILABLE_DETECTED`, `TECHNICAL_FAILURE`, `RUN_RESUMED`, `RUN_ENDED`.

`TOOL_EXECUTED`, `TOOL_REJECTED`, `ANSWER_RECORDED`, `ANSWER_REVISED` and `STATE_TRANSITIONED` are the names already in [event-catalogue.md](event-catalogue.md). In CP-04 they are **run events only**: a Playground run writes nothing to `case_events` or `outbox_events`. Which run events become case or domain events for an operational run is decided with CP-05.

## 5. How a run ends (mapping approved by the owner on 2 Jan 2027: Q4-2, Q4-3, Q4-4, Q4-6)

`end_reason` says why. It determines the run status and the conversation disposition. No new status or disposition value is introduced. `verification_status` is recorded separately and is not changed by any row of this table.

| `end_reason` | Run status | Conversation disposition | Follow-up recorded |
|---|---|---|---|
| `COMPLETED` | `COMPLETE` | `COMPLETED` | — |
| `CONSENT_REFUSED` | `UNVERIFIABLE` | `REFUSED` | — |
| `NOT_AVAILABLE` | `INCOMPLETE` | `INCOMPLETE` | — . A callback is recorded only if the customer asks for one; then the row below applies |
| `WRONG_NUMBER` | `INCOMPLETE` | `WRONG_PERSON` | — |
| `CALLBACK_REQUESTED` | `INCOMPLETE` | `CALLBACK_REQUESTED` | `callback`, with the preferred time as protected text |
| `CUSTOMER_REFUSED` | `INCOMPLETE` | `REFUSED` | — |
| `OPT_OUT` | `INCOMPLETE` | `REFUSED` | `opt_out`. Distinguishable from an ordinary refusal by the end reason and the recorded request |
| `HUMAN_HANDOFF` | `INCOMPLETE` | `INCOMPLETE` | `handoff`, with reason code. Never `IDENTITY_UNVERIFIED` |
| `IDENTITY_FAILED` | `UNVERIFIABLE` | `IDENTITY_UNVERIFIED` | — |
| `ESSENTIAL_QUESTION_DECLINED` (`on_decline: END_UNVERIFIABLE`) | `UNVERIFIABLE` | `IDENTITY_UNVERIFIED` when the declined question is a verification question; otherwise `INCOMPLETE`, and the customer stays recorded as verified | — |
| `QUESTION_DECLINED_HANDOFF` (`on_decline: HANDOFF`) | `INCOMPLETE` | `INCOMPLETE` | `handoff` |
| `ROUTED_TO_ENDING` (an authored route to an ending) | by the ending: `END_UNVERIFIABLE` → `UNVERIFIABLE`; otherwise `INCOMPLETE` | by the ending: `END_REFUSED` → `REFUSED`; otherwise `INCOMPLETE` | `handoff` when the ending is `HANDOFF` |
| `MANDATORY_OUTSTANDING` (completion check failed: a mandatory question is unclear) | `INCOMPLETE` | `INCOMPLETE` | — |
| `MANDATORY_UNRESOLVED` (completion check failed: it could not be decided whether a mandatory question applies; R4-1) | `INCOMPLETE` | `INCOMPLETE` | — |
| `UNSUPPORTED_LANGUAGE` | `INCOMPLETE` | `UNSUPPORTED_LANGUAGE` | `handoff` |
| `INACTIVITY` | `INCOMPLETE` | `UNRESPONSIVE` | — |
| `MAX_DURATION` | `INCOMPLETE` | `INCOMPLETE` | — |
| `INTERRUPTED` | `INCOMPLETE` | `INCOMPLETE` | — |
| `TECHNICAL_FAILURE` | `INCOMPLETE` | `INCOMPLETE` | — |
| `TEST_ENDED` (the tester stopped a Playground run) | `INCOMPLETE` | `INCOMPLETE` | — |

Only `COMPLETED` gives `COMPLETE`, and on a text simulation that means "the simulated conversation completed", with `evidence_status` saying what could not exist. A completed run may still carry declined mandatory questions (`mandatory_declined_count`); neither fact is a business outcome. A follow-up is a **record of what was asked**. In CP-04 it triggers nothing: no call is booked or promised, no suppression is applied, nobody is notified. Honouring opt-outs needs an approved mechanism before operational outbound calling is enabled (recorded as a gate in CP-08).

## 6. Data classification

| Data | Class | Storage |
|---|---|---|
| Run, snapshot, event and revision identifiers; version ids; hashes; state ids; question keys | INTERNAL | Clear |
| Status, disposition, end reason, answer **status**, skip reason, event type, result and error codes, counters | INTERNAL | Clear (controlled codes, no free text) |
| Workflow snapshot document | INTERNAL | JSONB (configuration; same class as a survey definition) |
| Answer **values**, confidence, match result, candidate flag | CONFIDENTIAL (PII for identity answers) | Encrypted |
| Synthetic customer context of a Playground run | As its program schema classifies it | Encrypted |
| Rendered wording containing customer fields; tool arguments; stored tool results | CONFIDENTIAL | Encrypted |
| Preferred callback time text | CONFIDENTIAL | Encrypted |
| Context delivered to an agent | CONFIDENTIAL | **Not stored.** Hash and size only; it can be rebuilt from the snapshot and the event log |

Conservative by rule 1 of the register: anything linked to what a customer said is at least CONFIDENTIAL, including a Yes/No. The **match result** of a verification question and the **candidate flag** are stored encrypted (approved D4-08); revisit with OD-008. The run-level `verification_status` is the safe, clear result.

Keys: a run has its own data key wrapped by the existing `CONTEXT_KEK`, with the run id and snapshot hash as authenticated data, exactly as ADR-018 does per case. No new key, variable or `.env.local` change. Whether a case run (CP-05) reuses the case's key or has its own is left to CP-05.

Logs, audit details and problem responses carry ids and codes only. The existing leak scans are extended to the new tables and endpoints.

## 7. Audit
Through `modules/audit/writer.py`, in the business transaction: `conversation.run.started`, `conversation.run.ended`, `conversation.run.viewed_protected` (reading answers or the trace's protected detail), `conversation.snapshot.exported`, `conversation.context.viewed`. Individual turns are recorded in `survey_run_events`, not in the audit chain (a conversation can have hundreds). Denials are audited as in CP-01.

## 8. Indexing and retention
- Indexes as listed per table. The event and revision tables are read by `run_id` only; their unique indexes serve that.
- Volume in CP-04 is small: Playground runs only.
- **Retention (decided Q4-12 for development; OD-008 still open).** For CP-04: keep synthetic test runs; no purge job and no delete path (the tables are append-only and there is no worker). A tester can hide their old runs from their list; nothing is deleted. Before real data, retention, legal hold and erasure of run content must be decided, together with how erasure works with append-only rows (destroying the run's wrapped key is the available mechanism, with the limits ADR-018 already states).
- No response value is copied into a column for reporting. If a response ever needs to be filterable, that is a new decision under ADR-017 rule 7.

## 9. Migration (approved in design; not created; gated)
One migration, `0013_conversation_runs`: the four tables, their checks and indexes, three immutability triggers. Additive only. It alters no CP-01, CP-02 or CP-03 table, including `call_attempts`. Round trip on `callbacksurvey_test`; forward-only in development; applied only after the owner approves implementation.

## 10. What needs no migration afterwards
A new survey, module, question, answer option, condition, route, handler wording, conversation style, delivery mode value used in tests, event detail or tool argument: all rows and JSON. A new answer **type**, a new run status or a new disposition would be a contract change and a check-constraint migration, by design.

## 11. Differences from the target logical model
| Target (logical-data-model.md) | CP-04 proposal | Reason |
|---|---|---|
| `survey_runs.attempt_id`, "unique attempt initially" | Nullable, unique when present; `run_kind` added | Text test runs have no attempt (C-9) |
| `response_revisions`: "candidate/validated value", "candidate flag + reason", "idempotency key" | Value and flag inside the encrypted `answer_document`; idempotency on the event that produced the revision | Classification; one place for idempotency |
| `call_events` | Not used in CP-04. `survey_run_events` is the conversation trace; `call_events` remains the attempt-level transport and media log of CP-05 | Different aggregate, different volume |
| — | `conversation_workflow_snapshots` | New: the owner's snapshot requirement |

## 12. As built in Milestone 1 (migration `0013_conversation_runs`)
The four tables, their checks, indexes and the three append-only triggers (update, delete and truncate refused) are as §3 describes, with these differences, all additive and none changing an approved rule:

| Topic | §3 said | Built |
|---|---|---|
| Envelope columns on `survey_runs` | `kek_id`, `wrapped_dek`, `nonce`, `aad_version` | `kek_id`, `wrapped_dek`, `aad_version`. There is no separate nonce column: every encrypted value (the run's `protected_document`, an event's `protected_details`, a revision's `answer_document`) is `nonce || ciphertext` under the run's one data key, with authenticated data naming the run and the row it belongs to. Same primitives as ADR-018 (AES-256-GCM, AES key wrap); two small helpers were added to `core/crypto.py` |
| Duplicate start requests | Contract level (`client_request_id`) | Columns `client_request_id` and `request_hash` (keyed hash of the request) on `survey_runs`, with a unique index per creator |
| `survey_runs.current_state_id` | Not null | Nullable: a run that ends with no message possible (disconnection, technical failure, test ended) rests at no state |
| `run_kind = 'ATTEMPT'` | Reserved for CP-05 | Used by `start_case_run`, which Milestone 1 builds and tests through the service with synthetic cases; `attempt_id` stays null until CP-05 wires real attempts. A case run stores no copy of the case's context |
| Evidence status values | `NOT_REQUIRED`, `NOT_AVAILABLE_IN_SIMULATION`; operational values reserved | The check constraints allow only the two simulation values on both tables. The operational values are added by the migration that introduces operational evidence (CP-05) |
| `arguments_hash` | Keyed hash of the arguments | Keyed hash of the arguments and the turn token the call carried |
| Event types | §4 list | Plus `CHANNEL_EVENT_RECEIVED` (the head event of a channel or tester event, needed to replay a run) |
| Replayed calls | Counted in `state_document` | `state_document.replayed_calls`, maintained by the service and excluded when a replayed state is compared |
| Response revisions for questions not asked | One `APPLICABILITY_RECORDED` revision | Written when a question is found not to apply or could not be decided, and again only when that finding changes. A question passed over by an answer-specific route gets an event, not a revision |
| Context delivery events | `CONTEXT_DELIVERED`, `CONTEXT_MODE_FALLBACK` | Not written: the context builder is Milestone 2 |

Audit actions added to the catalogue: `conversation.run.started`, `conversation.run.ended`. The others of §7 arrive with the API (Milestone 2).

Development schema after the migration (2 Jan 2027): `alembic current` = `0013 (head)`; four new tables with zero rows; the row count of each of the 36 existing tables unchanged.

## 13. Milestone 2 (2 Jan 2027): no schema change
Milestone 2 needed no migration. Migration `0013` is unchanged and remains the head. The §12 deviations were reviewed at the Milestone 1 closure against the approved security, encryption, integrity and versioning guarantees and none is a material incompatibility ([closure record](../08-delivery/acceptance-evidence/CP-04/M1-closure.md) §4).

What Milestone 2 writes into the existing tables:

| Topic | Now |
|---|---|
| `survey_run_events` | `CONTEXT_DELIVERED` after the start and after each accepted action as the run's mode defines (details: delivery mode, kind, whether it is the release, context hash, characters, estimated tokens). `CONTEXT_MODE_FALLBACK` when a start falls back to step by step (requested and used mode, estimated size, budget). Both are marked as service events and are not part of a replay |
| `survey_runs.requested_delivery_mode`, `delivery_mode` | Set from the start request. They differ only after an explicit, recorded fallback |
| `conversation_workflow_snapshots.source_state` | `DRAFT` for a tested draft. One row per distinct draft content, under the existing unique constraint (it includes the definition hash). The row of a published version is unchanged |
| Compiler version | `cp04-snapshot-2` (the Q4-6 route and the failed-verification wording). A snapshot compiled by version 1 stays valid for the runs that pin it |
| Audit | `conversation.run.viewed_protected` (summary, trace), `conversation.snapshot.exported` (canonical or provider-safe workflow read), `conversation.context.viewed`; `conversation.run.started` also records the requested mode |

No context is stored: a context can be rebuilt at any time from the run and is identified by its recorded hash.
