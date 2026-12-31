# Functional requirements catalogue
Canonical IDs consumed by feature specs, acceptance mapping and checkpoints. Later-phase wording is initial baseline, not approved detailed implementation. Revision 0.2.0-proposed. Conversation and voice behaviour requirements are in conversation-behaviour-requirements.md (BEH-*).
| ID | Requirement | Feature | Checkpoint |
|---|---|---|---|
| FR-SEC-001 | All staff operations require an authenticated subject (enterprise OIDC via Next.js BFF session; synthetic issuer only in local/test), a granted permission and matching scope (organisation, market, program, source, object) per access-control-model.md; integration clients authenticate separately, map to exactly one registered source and are refused on staff routes. | F001 | CP-01 |
| FR-SEC-002 | Seed the permission catalogue, roles and separation-of-duty rules of access-control-model.md; support current-principal inspection and audited creation/revocation of user/group role assignments with scope; enforce SOD-001..003 (maker/checker distinct, no self-assignment, platform admin without evidence/review/audit-read access). | F001 | CP-01 |
| FR-SEC-003 | Use PostgreSQL migrations, a single validated database connection (`APP_DATABASE_URL`), an isolated and guarded test database (`callbacksurvey_test`), validated environment config and secret-free source; production rejects development authentication. Database least-privilege roles are required before production (CP-09). | F001 | CP-01 |
| FR-SEC-004 | Expose liveness/readiness; readiness checks dependencies required for served capability; generic telemetry with correlation ID. | F001 | CP-01 |
| FR-SEC-005 | Maintain append-only, hash-chained audit records for changes and access per audit-integrity.md (trigger-enforced append-only, with role-based grants in production; same-transaction writes, serialised chain sequence, verification endpoint, local checkpoints; independent anchoring before production); authorise and audit audit reads; no PII in audit details or general logs. | F001 | CP-01 |
| FR-SEC-006 | Implement standard API problem errors, rate limit boundaries, pagination contract, request correlation; UI login/forbidden/error/loading states. | F001 | CP-01 |
| FR-INT-001 | Register source identity, allowed programs and market scope; derive source from authenticated principal, never caller override. | F002 | CP-02 |
| FR-INT-002 | POST callback-requests validates control fields and active program input schema, including size, required variables, types and unknown field policy. | F002 | CP-02 |
| FR-INT-003 | Use unique (source_id, external_reference_id) and canonical validated payload hash; repeated identical request returns original receipt; conflict if different. | F002 | CP-02 |
| FR-INT-004 | In one transaction persist request, case, immutable context snapshot, approved assignment or PENDING_ASSIGNMENT, audit and outbox; rollback all on failure. | F002 | CP-02 |
| FR-INT-005 | Return stable case id, source reference and case status; no telephony initiated on intake; authorised source can read permitted case and later result (CP-06). | F002 | CP-02 |
| FR-CASE-001 | List and retrieve scoped cases with pagination, status, program, external reference and assignment reason; sensitive context masked unless permitted. | F003 | CP-02 |
| FR-CASE-002 | Distinguish case, attempt, survey run, session, disposition and business outcome; show timeline of all events and future attempts. | F003 | CP-02 |
| FR-CASE-003 | Apply canonical state machine and optimistic revision; cancellation permitted only when no active attempt; active request flags and reconciles. | F003 | CP-02 |
| FR-CASE-004 | Snapshot input and assignment immutably, preserving prior versions and explicit reassignment/audit; assignment absent blocks execution. | F003 | CP-02 |
| FR-SUR-001 | Authors create draft program, survey (with metadata: title, product, channel, tags, focus), reusable block/question, persona, model and execution/evaluation profiles with typed required variables, output schema and sensitivity/access rules. | F004 | CP-03 |
| FR-SUR-002 | Support yes/no, single/multi-choice, multi-select, numeric and free-text; mandatory/optional, conditional applicability, default next and per-answer routing, strict/paraphrase mode, examples and remedial text. | F004 | CP-03 |
| FR-SUR-003 | Freeze staging snapshot with resolved versions/hashes; validate graph/tool/variable references, terminal paths, bounded cycles and release diffs. | F004 | CP-03 |
| FR-SUR-004 | Implement maker-checker: draft -> staging -> pending approval -> approved -> active; no self approval; immutable frozen versions; preserve superseded releases. | F004 | CP-03 |
| FR-SUR-005 | Schema-driven test form and redacted preview; approval checks required test evidence and blocking decisions; actual runtime/test calls phase-specific. | F004 | CP-03 |
| FR-ASN-001 | Define ordered, typed deterministic predicates over approved input variables that **select one approved, active survey version** (no runtime block composition); explicit precedence and default allowed only if approved; check overlap/unknown inputs. Conditional applicability executes inside the selected survey. | F005 | CP-03 |
| FR-ASN-002 | Support explicit approved survey_code where program allows it; otherwise rule selection; no silently substituted unknown code. | F005 | CP-03 |
| FR-ASN-003 | At assignment pin resolved program/survey/block/profile/rule IDs and hash; subsequent publishes do not change queued cases. Reassign only pre-attempt by authorised action, audit old/new. | F005 | CP-03 |
| FR-CON-001 | Backend owns current state/gates, transition and mandatory completion; no direct model state/outcome writes. | F006 | CP-04 |
| FR-CON-002 | Compile role/objective, safe context, current state, question instructions, sample phrasing, permitted tools, safety/exception rules; version/hash each instruction set. | F006 | CP-04 |
| FR-CON-003 | Validate each tool request against state, schema, scoped case, idempotency and evidence; persist answer revisions, candidate flags and event atomically. In-call flags are candidates only, never authoritative outcomes. | F006 | CP-04 |
| FR-CON-004 | Handle refusal/noise/unclear/unsupported language, callbacks, inactivity and early termination via bounded policies; no false PASS. | F006 | CP-04 |
| FR-CON-005 | Backend completion gate checks applicable required answers, identity/disclosure and evidence; unresolved mandatory items routed review/unverifiable/incomplete. | F006 | CP-04 |
| FR-CON-006 | Behaviour profile and prompt compiler implement conversation behaviour requirements BEH-001..BEH-013 unless replaced by an approved decision. | F006 | CP-04 |
| FR-VOC-001 | Define VoiceProvider and transport contracts with capabilities; fake and Gemini browser only initially; credentials remain server-side. | F007 | CP-05 |
| FR-VOC-002 | Negotiate formats, stream bidirectional audio asynchronously with bounded buffers, handle VAD, interruptions and playback cancellation; track actual delivery. | F007 | CP-05 |
| FR-VOC-003 | Create attempt/session before media, correlate lifecycle events; close/reconcile on timeout, disconnect or provider failure. Server-side recording only when permitted. | F007 | CP-05 |
| FR-VOC-004 | Configurable voice/language/style, call duration, inactivity messages and provider model version; cap concurrent sessions. | F007 | CP-05 |
| FR-VOC-005 | Voice runtime implements behaviour requirements BEH-020..BEH-026 with configurable defaults; mic audio neither forwarded nor recorded before attempt start. | F007 | CP-05 |
| FR-EVD-001 | Persist every attempt and associated session, lifecycle disposition, start/end, effective versions and technical errors. | F008 | CP-05 |
| FR-EVD-002 | Capture authorised audio at media boundary, finalise protected object with checksum/offsets/partial state; do not rely on browser upload. | F008 | CP-05 |
| FR-EVD-003 | Persist timestamped transcript turns, speaker/language, answer revisions, evidence spans, raw model output only if authorised; store original and validated values separately. | F008 | CP-05 |
| FR-EVD-004 | Search/filter by case, attempt, dates and dispositions; playback authorization, expiry and audited access. | F008 | CP-05 |
| FR-EVAL-001 | Separate case lifecycle, attempt lifecycle and dispositions, survey run status, automated business outcome, case effective outcome and human review decision (state-machines.md); outcome nullable (not determined) prior to evaluation; later incomplete attempts never erase earlier unresolved validated findings. | F009 | CP-06 |
| FR-EVAL-002 | Post-call evaluation is the authoritative automated classification: uses pinned evaluation profile and evidence, validates candidate and newly extracted findings with evidence references, applies deterministic overall rules. Hard checks in Python; uncertainty routes review; candidate/authoritative disagreement recorded. | F009 | CP-06 |
| FR-EVAL-003 | Idempotent by attempt and input/config hash; new evaluation revision with reason preserves original. Failure has retry policy without another call. | F009 | CP-06 |
| FR-EVAL-004 | Persist result, evidence references, non-sensitive summaries, model usage and rule trace; surface to review and approved external result API. | F009 | CP-06 |
| FR-REV-001 | Create idempotent review task on configured outcome/evidence and pilot PASS sign-off; assign/claim/release with scoped role and SLA. | F010 | CP-06 |
| FR-REV-002 | Reviewer sees evidence and AI classification, records confirm/disagree/uncertain with reason and optional independent finding; preserves original. | F010 | CP-06 |
| FR-REV-003 | Support authorised follow-up, escalation or closure with decision/reason; no silent auto-confirmed mis-selling or adverse action. | F010 | CP-06 |
| FR-SCH-001 | Persist due time UTC plus market zone and approved windows, consent/contact constraints, retry limits and SLA; policy rechecked before dial. | F011 | CP-08 |
| FR-SCH-002 | Atomic claim, lease/fence, live attempt unique constraint and provider dial intent/idempotency; no re-dial on stale/unknown status without reconciliation. | F011 | CP-08 |
| FR-SCH-003 | Apply approved disposition action matrix (retry, reschedule, suppress, human review, finish) with customer-confirmed callback time; cancellation safe. | F011 | CP-08 |
| FR-QA-001 | Schema-driven test input, isolated synthetic cases/credentials/results; immutable staging run even after edits/publish; scenario metadata includes role-play tips and expected outcomes (never production fields). | F012 | CP-07 |
| FR-QA-002 | Versioned golden cases with expected tool calls, state transitions, answers, flags and end statuses; separate invalid test run from failure. | F012 | CP-07 |
| FR-QA-003 | Compare recognition, task correctness, mandatory coverage, false flags, recall, latency p50/p95, interruptions, silence, model reliability; human listening sample. | F012 | CP-07 |
| FR-QA-004 | Publish gate requires owner-approved thresholds/required test evidence; test iterations explicit versions; no test dial to unapproved numbers. | F012 | CP-07 |
| FR-RPT-001 | Aggregate cases vs attempts vs evaluable runs with time/market/program and test exclusions; completion, contact, retries, open SLA and outcome counts. | F013 | CP-09 |
| FR-RPT-002 | Provide product/channel/source and approved selling-agent views only with scope, sufficient aggregation and permitted inputs; suspected vs confirmed separated. | F013 | CP-09 |
| FR-RPT-003 | Capture model/telephony usage with timestamp, units, currency and estimate/billed source; missing unknown not zero. | F013 | CP-09 |
| FR-RPT-004 | Signed webhook events to registered endpoint, at-least-once delivery with dedupe ID, backoff/dead-letter and replay controls; minimal approved result fields. | F013 | CP-09 |
| FR-TEL-001 | Implement approved provider interface for outbound attempt, call status, actual audio media, hangup, provider ID and capability/config; verify caller ID and allowed market. | F014 | CP-08 |
| FR-TEL-002 | Negotiate supported codecs/rates and duplex audio; validate playback/interrupt, server-side recording and time offsets; reconcile provider events. | F014 | CP-08 |
| FR-TEL-003 | Enforce permissions, contact restrictions, scheduling windows/caps and stop/reconcile controls; production release requires compliance, privacy, security and operations approvals. | F014 | CP-08 |
