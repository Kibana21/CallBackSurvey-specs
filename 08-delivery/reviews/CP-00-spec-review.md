# CP-00 specification review

| Item | Value |
|---|---|
| Checkpoint | CP-00 — Specification validation |
| Review date | 31 December 2026 |
| Reviewer | Claude Code (implementation agent), pending owner review |
| Specs revision reviewed | 0.1.0-proposed, git `7e539f3` (plus untracked `CLAUDE.md`) |
| Prototype baseline | `99-references/prototype/google-live-requirements.md` (identical copy at repo root) |
| Status | **Proposed.** Not an acceptance record. No specification was modified. |
| Companion | [prototype-delta.md](prototype-delta.md): prototype → baseline mapping (CP00-055) |

## Scope and method
Every file in the specs repository was read. That covers product, requirements, architecture, data, contracts, features F001–F014, UI/UX, ADRs, delivery, testing and references. The specs were checked against the original prototype requirements. The `GoogleLive/` prototype tree was inspected only to confirm facts; its code was not reviewed.

Contract checks executed (scratch virtualenv: `jsonschema`, `pyyaml`, `openapi-spec-validator`):
- `04-contracts/openapi.yaml`: valid OpenAPI 3.1.
- The 5 JSON Schemas under `04-contracts/*-schemas/` are well-formed (Draft 2020-12).
- `examples/survey-definition.json` validates against `survey-definition.schema.json`. It is structurally valid, but CP00-029 lists semantic defects.
- `examples/callback-request.json` validates against `CallbackRequest` and `program-input.schema.json`.

## Summary
The baseline is well-principled: backend-owned gates, immutable versions, separate statuses, and no false PASS. It is **not yet ready for CP-01**. There is no API contract for CP-01 scope. There is no role–permission matrix. The ADRs that CP-01 depends on are unapproved. The feature acceptance criteria and tests are one-line restatements. Many prototype behaviours have been dropped or changed without a recorded delta.

**Totals:** 57 findings (CP00-001 to CP00-057): 3 Critical, 21 High, 26 Medium, 7 Low.

Severity: **Critical** blocks CP-01 or presents immediate security risk. **High** blocks the next dependent checkpoint or creates compliance or rework risk. **Medium** must be resolved before the stated checkpoint. **Low** is a quality improvement.

---

## 1. Critical

| ID | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|
| CP00-001 | `GoogleLive/api_key.json`; NFR-SEC-002, FR-SEC-003, prototype gap §9.7 | A real GCP service-account private key is in the workspace, in a sibling folder of the specs repo. Prototype gap §9.7 already flagged it. Any agent or tool working from the parent folder can read it. | Revoke and rotate the key in GCP. Delete the file. Use ADC or workload identity. Add secret scanning as a CP-01 gate. | Yes. Owner action. |
| CP00-002 | `openapi.yaml`, `04-contracts/README.md`, AGENTS.md §5; FR-SEC-002/004/005/006 | The contract has no CP-01 endpoints: no liveness/readiness, current user/permissions, role mapping admin, audit query, or session endpoints. The contracts README forbids inventing endpoints during coding, and AGENTS.md makes a contract mismatch block acceptance. CP-01 therefore can't be built and accepted as written. | Add a CP-01 contract section (`/health/live`, `/health/ready`, `/api/v1/me`, role/group mapping CRUD, audit search), each with `x-checkpoint: CP-01`. | Yes |
| CP00-003 | ADR-001/002/003/011/012; `07-decisions/index.md`; CP-01.md | Every ADR needed by CP-01 is Proposed. CP-01.md puts approving them *inside* CP-01's scope, while the README requires blocking decisions to be resolved *before* implementation checkpoints. This is circular. | Approve, amend or reject them at CP-00 sign-off. Move "approve ADRs" from CP-01 scope into the CP-00 exit criteria. | Yes |

## 2. Business requirements and product scope

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-004 | High | Prototype FR-A1/A2, Q4; security-architecture; example survey | The prototype agent is a named human persona ("Mei Ling", an AIA CVU officer) with a deliberate accent. The specs quietly reverse this ("do not imply human officer identity"; "automated assistant") without recording a decision. The real brand "AIA" is still in `compliance-policy-baseline.md`. | Record an explicit decision: AI self-disclosure, persona name, voice/accent, brand authorisation. Add it to OD-002. Remove the real brand from synthetic fixtures until authorised. | Yes |
| CP00-005 | High | Prototype Q1; `scope.md`; `logical-data-model.md` | Single insurer or several is undecided. The scope model (market/program/source) has no insurer or tenant dimension, and retrofitting one after CP-01 authorisation is expensive. | Decide: single insurer, or an `organisation_id` scope dimension from CP-01 (even if only one value is used). | Yes |
| CP00-006 | High | Prototype P2/P4/P5/P6; `program-input.schema.json`; FR-RPT-002; compliance baseline | The illustrative input schema lacks data the stated controls need: DOB (P4 identity), policy/application number, selling agent ID (P5/FR-RPT-002), purchase date (free-look), term, insurer, replacement flag. It models REPLACEMENT as a *sales channel*, while the compliance baseline treats replacement as a separate input. | Agree the minimum CP-02 seeded data set with a classification per field. Make `is_replacement` a boolean independent of channel. Decide whether agent attribution is in scope. | Yes. Privacy. |
| CP00-007 | High | Prototype FR-O2/O3; compliance baseline rules 1–6; glossary; data dictionary; G005 | The outcome semantics conflict. The prototype maps declined/unanswered to REVIEW; the specs map refusal to UNVERIFIABLE. Rule 3 ("INCOMPLETE *or* UNVERIFIABLE according to gate") is undefined. INCOMPLETE is at once an outcome, a run status and a conversation disposition. The enums are already frozen in CP-02 contracts (`CaseDetail.latest_outcome`, webhook). | Publish one decision table: inputs (gate results, response statuses, flags, evidence state) → outcome. Give INCOMPLETE a single meaning. Recommendation: a run status with a null outcome. | Yes. Compliance. |
| CP00-008 | Medium | `personas.md`; conversation-engine step 6; scope open questions | The "right to decline / seek a human" has no FR. Opt-out handling (stop contacting vs route to a human) is open. | Add an FR covering handoff and opt-out, with the disposition and suppression effect. Interim: end politely, record CALLBACK_REQUESTED/REFUSED, route to the human queue. | Yes |
| CP00-009 | Medium | Prototype §3 "Demo presenter", FR-S4 `roleplay_tips` | The demo persona and role-play tips were dropped with no destination. | Map them to F012 as test-scenario metadata, never a production field. | No |
| CP00-010 | Low | OD-004; F010 | Human closure for every outcome, including PASS, has an unsized reviewer-capacity cost. | Confirm the pilot default. Estimate reviewer load per 100 cases. | Yes (confirm) |

## 3. Architecture and technology decisions

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-011 | High | ADR-005, ADR-007; conversation-engine step 3; voice-runtime | The core design is per-state scoped instructions and tools pushed into a *live native-audio* session. Gemini Live's support for mid-session instruction/tool updates, and its session-duration and resumption limits, have not been verified. The fallback ("validated alternative") is unspecified. Feasibility is first tested at CP-05, after CP-03/CP-04 lock the design. | Run a time-boxed feasibility spike (CP-00b, or in parallel with CP-01): update semantics, tool-call reliability, latency with backend round-trips, session limits. Feed the results into ADR-005 and ADR-007. | Yes (sequencing) |
| CP00-012 | Medium | ADR-011; deployment-architecture | TaskIQ + Redis + outbox relay + three processes is heavy for CP-01/02, which only need outbox publishing. Postgres is already authoritative. | Decide before CP-01: (a) TaskIQ+Redis as proposed; (b) a Postgres-native queue/outbox poller first, adding a broker when voice/evaluation load needs one. (b) is recommended. | Yes |
| CP00-013 | Medium | frontend-architecture; security-architecture | The frontend auth pattern (Next.js BFF with server-side session vs browser-held OIDC tokens) is undecided. It determines CSRF handling, token lifetime, stream grants and CP-01 frontend acceptance. | Recommend a BFF with httpOnly session cookies and server-side token exchange. Record it in ADR-012. | Yes |
| CP00-014 | Medium | OD-003, OD-012; ADR-003 | Cloud and object storage are open. Data residency may force a model region. | For CP-01: an S3-compatible storage abstraction and a local emulator, with no vendor SDK in domain code. | No (for CP-01) |
| CP00-015 | Medium | voice-runtime; deployment-architecture | Where the browser media WebSocket terminates (API or voice worker), plus routing, stickiness and stream-grant validation, is unspecified. | Specify it in the CP-05 elaboration. Note it as a known gap. | No |
| CP00-016 | Low | ADR-001; prototype `__pycache__` (CPython 3.14) | "Python 3.12+" is unpinned, and the prototype runs on 3.14. | Pin one version in `pyproject` and CI. Check ADK/google-genai compatibility. | No |
| CP00-017 | Low | solution-architecture | Live UI transport ("SSE/WebSocket") is undecided. | SSE for staff live views; WebSocket only for media. | No |

## 4. Domain model, database design and state machines

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-018 | High | `state-machines.md`; FR-CASE-003; AC-F011-001 | The case lifecycle is prose, not a transition table. It has no path for retries exhausted or SLA expiry, or for permanent evaluation failure. Reassignment has no state. "Cancellation requested during an active call" has no field or state. "Retry eligible" has no decision owner before CP-08. | Replace it with a transition table (from, command, guard, to, permission, event). Add `cancel_requested_at` and the missing terminal paths. Freeze it before CP-02. | Yes |
| CP00-019 | High | domain-model; OpenAPI `Result.attempt_id`, `CaseDetail.latest_outcome` | There is no rule for aggregating several attempts into a case outcome. Using "latest" could let an INCOMPLETE retry hide an earlier evidence-backed ESCALATE. | Define aggregation. Recommended: the most severe validated outcome wins unless superseded by a human decision. Rename the field accordingly. | Yes. Compliance. |
| CP00-020 | High | NFR-AUD-001; AC-F001-005; security-architecture | Tamper evidence is required but not designed: chain scope, sequence allocation under concurrency, checkpoint anchoring, verification. The CP-01 AC only tests mutation denial. | Specify it: append-only table, INSERT-only DB grants, per-partition hash chain with periodic signed checkpoints, verification job. Add an AC. | No (security review) |
| CP00-021 | Medium | Review lifecycle; case PENDING_REVIEW/IN_REVIEW; OpenAPI `review_status` | There are three review vocabularies with no mapping. Whether a case can have several open review tasks is undefined. | Define one review-task state machine plus projections to case and API states. | No |
| CP00-022 | Medium | Attempt lifecycle | The transitions are garbled ("CREATED → DIALING / CONNECTED, then RINGING (optional), CONNECTED…"). Exits from FAILED/UNKNOWN are undefined. | Write a table with separate browser and telephony variants. | No |
| CP00-023 | Medium | ADR-004; OD-011; FR-INT-003 | Upstream can't correct a wrong snapshot. A changed payload returns 409 and there is no supersede command. | Decide: cancel and resubmit with a new reference, or an authorised `supersede` linking cases. Interim: the former. | Yes |
| CP00-024 | Medium | data-dictionary `payload_hash`; FR-INT-003 | "Not dedupe on PII" contradicts a payload that contains PII. A plain hash of low-entropy PII can be brute-forced. | HMAC-SHA-256 with a managed key over a JCS (RFC 8785) canonical form. Define the included fields (`phone_number`? `survey_code`?). | No |
| CP00-025 | Medium | `domain-event.schema.json`; event-catalogue | There is no `aggregate_type`/`aggregate_id`, so per-aggregate ordering and dedupe can't be enforced. `case_id` is optional. | Add `aggregate_type`, `aggregate_id` and `aggregate_version`. Define the CP-02 event payload schemas. | No |
| CP00-026 | Medium | Version lifecycle | Lifecycles for program, survey, block and profile are mixed together. The scope of "one active release per program/market" is unclear when a program has several surveys. Whether blocks get their own maker-checker is unclear. | Specify the lifecycle and activation scope per artefact type. | No |
| CP00-027 | Medium | `case_context_snapshots`; NFR-DATA-001 | The encryption approach and key hierarchy are undefined. Append-only/immutable evidence conflicts with PDPA-style deletion. | Decide before CP-02. Recommended: a per-case data key (envelope encryption) so deletion can be done by crypto-shredding. | Yes. Security/privacy. |

## 5. Survey Studio and conversation engine

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-028 | High | `survey-definition.schema.json`; FR-SUR-002; prototype FR-S1/S2, FR-O3, FR-A5/A7 | The schema can't express: blocks/block refs (despite `survey_block_refs`), the flag rubric (`check`/`red_flag_if`), the mis-selling indicator, remedial text, per-answer routing, gate definitions (`GATE_PASSED` references undefined gates), AND/OR/NOT/IN/GT/LT predicates, localisation, backend-only expected values, evidence requirements. It also has duplicate `MULTI_CHOICE`/`MULTI_SELECT` and an untyped `validation`. | Redesign before CP-03, with a minimal version before CP-02. Add `blocks`, `gates`, `rubric`, `misselling_indicator`, `remedial_content_ref`, a typed predicate tree, `expected_value_ref` and `translations`. | No (structure); Yes (rubric semantics) |
| CP00-029 | High | `examples/survey-definition.json`; conversation-engine rules | The example breaks the engine's own lint rules. `greeting_done` can't be set (greeting only allows `wait_for_customer`), so the graph deadlocks. `complete_survey` in `premium` skips closing. `disclosure` allows `record_answer` with no questions. No state has the required default/unresolved transition. `fact: "premium"` overloads a state ID as a fact. | Define a fact registry (fact, type, setter tool/event, read access). Fix the example. Add a set of valid and invalid lint fixtures. | No |
| CP00-030 | High | conversation-engine tools; FR-CON-003; prototype FR-T1–T5 | The nine tools have no argument, return or error schemas. The prototype had concrete contracts. Idempotency-key generation for model tool calls is undefined. | Publish tool JSON Schemas and error codes. Derive idempotency server-side from (session, provider call ID) or (run, question, normalised args). Before CP-04. | No |
| CP00-031 | High | F005; FR-ASN-001; prototype FR-S5 | If assignment *composes* modules per case, the graph that runs was never staged, tested or approved as a whole, giving combinatorial variants. That conflicts with maker-checker and ADR-006. | Recommended: assignment *selects* a pre-composed approved survey version, and conditional applicability lives inside it. Alternatively, every reachable composition must pass staging. | Yes. Governance. |
| CP00-032 | Medium | Prototype FR-T1; F009; CP-05 live checklist | Where grading is authoritative (in-call vs post-call) is undecided. Two classifiers can disagree, and live red-flag policy needs in-call detection. | In-call flags are candidates that drive conversation only. Post-call evaluation is authoritative. Record any disagreement. | Yes |
| CP00-033 | Medium | Prototype FR-A3; OD-005; `preferred_language`; demo `ilp_selected_client` | The interim "unsupported language → human" default blocks the key vulnerable-client scenario. EXACT wording in several languages needs approved translations that the schema can't hold. | Decide pilot languages, the translation approval process, and storage (English + original). | Yes |
| CP00-034 | Medium | `wording_mode: EXACT`; prompt compiler | Native speech-to-speech can't guarantee exact wording. "Controlled playback" is an undesigned subsystem. | Decide whether EXACT is in pilot scope. If so, add a CP-05 design item. | Yes |
| CP00-035 | Medium | Prototype FR-A4–A11, FR-L1/L5/L6/L7 | Behavioural requirements have no target home: one question at a time, no repetition, acknowledgements, single follow-up, remedial, closing, never mentioning tools, warm line, VAD, echo gate, 900 s cap. | Create a Behaviour/Persona Profile spec with testable criteria mapped to F006/F007/F012. Mark intentional drops. | Yes (drops) |

## 6. API contracts and integration boundaries

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-036 | High | CP-02 scope; OpenAPI | Endpoints CP-02 needs are missing: staff manual synthetic intake (POST is SourceOAuth only), source registry admin, case timeline, authorised context view. `CaseDetail` lacks SLA/due, cancellation reason and timeline (FR-CASE-001/002). | Add them before CP-02. | Yes |
| CP00-037 | High | security-architecture permissions; OpenAPI `x-permissions` | `case.cancel` is used but not listed. These are missing: `case.create`, `role.admin`, `evidence.download`, `review.assign`, `survey.publish`, `assignment.edit`, `profile.edit`, `report.read`, `webhook.admin`. | Publish a complete permission catalogue. | Yes |
| CP00-038 | Medium | `04-contracts/README.md` vs FR-CASE-003 | Cancelling with an active attempt is specified as both 409 and accept-and-flag. | Choose one. Recommended: 202 with `cancel_requested`, completed after reconciliation. | Yes |
| CP00-039 | Medium | `CallbackRequest` | No synthetic/test marker (scope excludes tests from reporting). No contact constraints, deadline or SLA. `survey_code` lacks the code pattern. `external_reference_id` has no charset. | Identify test traffic by a dedicated test source/program. Add an optional contact-preferences object. Tighten the patterns. | Yes (test marker) |
| CP00-040 | Medium | `Result.suspected_mis_selling`; program-output; webhook | Exposing *suspected* mis-selling to a possibly agent- or sales-facing upstream is a fairness and privacy decision that OD-010 doesn't call out. | Get an explicit compliance decision on the external result fields. | Yes |
| CP00-041 | Low | OpenAPI responses | One generic error set for all operations. 400/415 are missing. No `Retry-After`. No versioning or deprecation policy. | Tailor responses per operation. Add headers. State the policy. | No |
| CP00-042 | Low | `CaseDetail` for sources | Internal `configuration_hash`, assignment `reason` and `row_version` are exposed externally. | Separate source and staff projections. | No |

## 7. Security, compliance and audit

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-043 | High | FR-SEC-001/002; personas; security-architecture | There is no role × permission × scope matrix. Attachment of market/program/source scopes and object-level reviewer scope are undefined. CP-01 ACs ("admin cannot read evidence", "wrong scope denied") are therefore untestable. | Publish the matrix for all 9 personas plus the object-level rules. | Yes |
| CP00-044 | Medium | NFR-SEC-003; FR-CASE-001 | There is no data-classification register (PII/sensitive fields, masking by role, model-eligible fields). | Add a register in `03-data` for CP-02 masking ACs to reference. | Yes. Privacy. |
| CP00-045 | Medium | OD-003; NFR-DATA-002; prototype gap §9.9 | "Synthetic" browser tests still send testers' real voices (personal data) to `us-central1`. | Record tester consent. Approve test-data processing for CP-05. | Yes |
| CP00-046 | Medium | compliance-policy-baseline; prototype §1 | There is no obligations register (MAS FAA/Fair Dealing, MAS TRM/outsourcing, PDPA, recording notice) to trace controls against. | Add a Compliance-owned obligations register and link controls to it. | Yes |
| CP00-047 | Medium | OD-002; disclosure state | When recording starts relative to disclosure, and what happens to pre-disclosure audio on objection, are undefined. | Decide within OD-002. Specify the effect on evidence state. | Yes |

## 8. Feature dependencies and implementation sequencing

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-048 | High | CP-02 vs CP-03 | CP-02 persists program/survey versions and assignments before CP-03 designs them, so rework is likely. | Freeze a minimal configuration model (program_version, survey_version, assignment pin/hash) in the CP-02 elaboration. CP-03 extends it compatibly. | No |
| CP00-049 | Medium | FR-SUR-004/005, FR-QA-004 vs CP-07 | Publish needs "test evidence", but the Test Lab arrives at CP-07. | Define interim release evidence per checkpoint (CP-03 lint, CP-04 text simulator, CP-05 browser run). | Yes |
| CP00-050 | Medium | Feature dependency fields | Missing dependencies: F011 → F009/F010; F013 webhooks → F002; F007 → F001 (stream grant). | Correct the dependency fields. | No |
| CP00-051 | Low | roadmap | There is no controlled real-customer pilot checkpoint after CP-09. | Add CP-10 pilot with its own go/no-go. | Yes |

## 9. Acceptance criteria and requirements traceability

| ID | Sev | Affects | Issue | Recommended resolution | Approval |
|---|---|---|---|---|---|
| CP00-052 | High | All `acceptance-criteria.md` / `test-scenarios.md`; README; roadmap | The ACs are one-line phrases under a Given/When/Then header. The TCs copy the AC text with a suffix. Nothing is measurable. The README's claim of "detailed CP-01/CP-02 acceptance criteria" is not met. | Rewrite F001 (before CP-01) and F002/F003 (before CP-02) as Given/When/Then with explicit pass conditions and real test procedures. | No (approve result) |
| CP00-053 | High | traceability-matrix; FR catalogue | Multi-clause FRs map 1:1 to a single AC, leaving clauses untested: FR-SEC-006 rate limits/pagination, FR-SEC-004 correlation telemetry, FR-SEC-002 maker≠checker in CP-01. | Split FRs atomically or map several ACs per FR. Add a coverage check. | No |
| CP00-054 | High | traceability-matrix; NFRs; `system-tests.md`; golden dataset | No NFR is traced, although CP-01 depends on NFR-SEC-001–003, NFR-AUD-001 and NFR-OBS-001. System tests have no IDs. G001–G018 are not mapped to TCs. | Add NFR rows, system-test IDs, and a golden ↔ TC mapping. | No |
| CP00-055 | High | CP-00 gate item 1; prototype FR-S/A/T/O/L/R/U, P1–P9, §9, Q1–Q6 | There is no prototype → baseline delta register, so about 60 prototype requirements are silently kept, changed or dropped. | See [prototype-delta.md](prototype-delta.md) (draft). The owner confirms each changed or dropped item. | Yes |
| CP00-056 | High | Root `google-live-requirements.md`, `screenshots/` | The root copy calls itself "the baseline spec for the production build" and sits outside `99-references`, giving agents two competing sources of truth. `99-references/prototype/README.md` is a stub. | Delete the root duplicates, or add a "superseded, reference only" banner. | Yes |
| CP00-057 | Low | specs repo git | Commit messages are "commit", there are no tags, `CLAUDE.md` is untracked, and `08-delivery/reviews/` was missing (now created for this report). | Tag `v0.1.0-proposed`, commit `CLAUDE.md`, use meaningful commit messages. | No |

---

## Decisions required before CP-01 starts

| # | Decision | Findings | Owner |
|---|---|---|---|
| D1 | Revoke/rotate the prototype service-account key and remove it from the workspace | CP00-001 | Owner / GCP admin |
| D2 | Approve/amend/reject ADR-001 (incl. pinned Python), 002, 003, 011, 012 | CP00-003, 016 | Owner |
| D3 | Job/outbox stack: TaskIQ+Redis now vs Postgres-native first | CP00-012 | Owner / platform |
| D4 | Role × permission × scope matrix and full permission catalogue | CP00-037, 043 | Owner / security / compliance |
| D5 | Single insurer vs organisation/tenant scope dimension | CP00-005 | Owner |
| D6 | Frontend auth pattern; dev-only fake identity rules | CP00-013 | Security |
| D7 | Audit tamper-evidence design and acceptance | CP00-020 | Security |
| D8 | Approve CP-01 API contract additions | CP00-002 | Owner |
| D9 | Approve rewritten F001 ACs/TCs and NFR traceability | CP00-052–054 | Owner |
| D10 | Authority of the root prototype copy; approve the prototype-delta register | CP00-055, 056 | Owner |
| D11 | Insert a Gemini Live feasibility spike in parallel with CP-01 | CP00-011 | Owner |

## Decisions required before later checkpoints
- **Before CP-02** (can run alongside CP-01): CP00-006, 007, 018, 019, 023, 024, 025, 027, 036, 038, 039, 044, 048.
- **Before CP-03:** CP00-004, 028, 029, 031, 033.
- **Before CP-04:** CP00-030, 032, 035.
- **Before CP-05:** CP00-034, 045, 047.
- **Before CP-06:** CP00-040.

## Gate
CP-00 remains **Proposed**. The owner must record approval or requested changes (CP-00 gate item 4). This report does not accept any checkpoint.
