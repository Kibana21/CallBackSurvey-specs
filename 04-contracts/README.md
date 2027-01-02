# Contracts
Revision 0.4.0-proposed (CP-03A, 1 Jan 2027; **for owner approval, CP-03 part not implemented**). Revision 0.3.0-proposed (CP-02A, 31 Dec 2026) is the accepted CP-02 contract and is unchanged apart from the additive edits listed under "CP-03 (0.4.0-proposed)" below.

- **openapi.yaml** is the target external intake/case API plus the CP-01 foundation operations. `x-checkpoint` gates implementation and `x-permissions` declares the required permission ([access-control-model.md](../02-architecture/access-control-model.md)). Every operation must declare `x-permissions` (an empty list means "any authenticated principal of the declared security scheme", or public for health).
  - Staff operations are called by the Next.js BFF using the staff OIDC access token as bearer (ADR-012). The browser does not call FastAPI directly.
  - Machine credentials are scoped to one source. There are no external cross-source reads. Auth URLs are deliberately `.invalid` placeholders.
- **CP-01 operations:**
  - `GET /health/live` and `GET /health/ready` (unauthenticated; no hostnames, versions or connection details)
  - `GET /api/v1/me`
  - `GET /api/v1/access/permissions` and `GET /api/v1/access/roles`
  - `GET|POST /api/v1/access/role-assignments`, `GET /api/v1/access/role-assignments/{id}` and `POST …/{id}/revoke`
  - `GET /api/v1/audit-events`
  - `POST /api/v1/audit-integrity/verifications`
  - Sign-in, callback, sign-out and session endpoints are **Next.js BFF routes** (`/auth/*`), not part of this backend contract. Their behaviour is specified in frontend-architecture.md and tested by AC-F001-019..021.
- **Headers:** `X-Correlation-ID` is accepted on requests (1–128 chars, `[A-Za-z0-9._-]`; otherwise the server generates a UUID) and always returned. `429` carries `Retry-After`.
- **Naming:** API fields use snake_case. No CRM master IDs are required. `phone_number` is optional for synthetic/browser intake; an approved program/telephony policy must require an eligible E.164 number before actual scheduling. The source is derived from the caller's identity. Dedupe uses source + external_reference_id + canonical validated payload. The canonicalisation and keyed-hash definition is due before CP-02 (CP00-024).
- **Initial POST semantics:** 201 created, 200 idempotent same payload, 409 conflict, 422 invalid schema, 401/403 denied. A successful request means accepted, not called.
- **Case access:** the case list is staff-only. Get/detail/attempt/result allow scoped source reads. Cancel and reschedule are staff-only initially; future external mutation needs a separate scope.
- **Cancellation:** cancelling a case **with a live attempt returns 202** with `cancel_requested_at` set; the cancellation completes after the attempt ends (state-machines.md C11/C14). Approved by the owner on 31 Dec 2026 (CP00-038, D-04). Repeats return 409 `ALREADY_CANCELLED` / `CANCEL_ALREADY_REQUESTED` without side effects; reasons are structured codes.
- **Outcomes:** `effective_outcome` / `Result.outcome` / webhook `outcome` use PASS, REVIEW, ESCALATE, UNVERIFIABLE or null. INCOMPLETE is a survey run status (`Result.survey_run_status`), not an outcome (state-machines.md §3–5).
- **Problem codes** (`application/problem+json`, `code` field): AUTH_REQUIRED, PERMISSION_DENIED, CREDENTIAL_TYPE_NOT_PERMITTED, SELF_ASSIGNMENT_FORBIDDEN, NOT_FOUND, METHOD_NOT_ALLOWED (405 with `Allow` header, RFC 9110; added 31 Dec 2026), MALFORMED_REQUEST, UNSUPPORTED_MEDIA_TYPE, VALIDATION_FAILED (with `errors[]` pointers, never echoed values), CONFLICT, VERSION_CONFLICT, SOD_CONFLICT, DUPLICATE_ASSIGNMENT, ALREADY_REVOKED, RESULT_NOT_READY, RATE_LIMITED, DEPENDENCY_UNAVAILABLE, INTERNAL_ERROR. Problem bodies never contain stack traces, SQL, hostnames or PII.
- **CP-02 operations (0.3.0-proposed):** `submitCallback`, `submitManualCallback`, `listManualIntakePrograms`, `listCases`, `getCase` (staff `CaseDetail` / source `SourceCaseView`), `getCaseTimeline`, `getCaseContext`, `cancelCase`, `listSources`, `registerSource`, `getSource`, `replaceSourceProgramGrants`, `setSourceStatus`. All use the shared tailored response components. The CP-00 debt items CP00-036, CP00-039, CP00-041 and CP00-042 are resolved by this revision. Examples covering every CP-02 scenario are in [examples/cp02/](examples/cp02/), each mapped in `manifest.json` to the schema it validates against.
- **Generic envelope (ADR-017):** `CallbackRequest` control fields are program-independent. `variables` is the program-specific JSON document, validated against the ACTIVE program version's input schema ([program-schemas/](program-schemas/)). `external_reference_id` must be opaque, with no personal data. There is no client-supplied test flag: synthetic traffic is identified by source and program configuration (D-09). Contact preferences are deferred to CP-08.
- **Replay semantics:** see F002 spec "Intake processing and replay". Authorisation runs first. An identical replay returns 200 with the original receipt and is never re-validated against a newer program version; a different payload gets 409 `IDEMPOTENCY_CONFLICT`.
- **New problem codes (CP-02):** IDEMPOTENCY_CONFLICT, SOURCE_INACTIVE, PROGRAM_NOT_PERMITTED, PAYLOAD_TOO_LARGE (413), INVALID_STATE_TRANSITION, ALREADY_CANCELLED, CANCEL_ALREADY_REQUESTED, DUPLICATE_SOURCE, IDENTITY_BINDING_CONFLICT. 422 `errors[].code` values used in CP-02: required, type, enum, pattern, format, min_length, max_length, minimum, maximum, min_items, max_items, unique_items, unknown_field, unsupported_program, survey_not_permitted, real_traffic_not_authorised.
- **Remaining contract debt:** none for CP-02. The result API (CP-06), attempts (CP-05), reschedule (CP-08) and webhooks (CP-09) are elaborated at their checkpoints.
- **program input schemas:** [program-schemas/](program-schemas/) holds the supported-subset meta-schema and the synthetic CP-02 program schemas (POST_SALE_VERIFICATION v1/v2, SERVICE_FOLLOW_UP v1), plus the assignment-rule document schema. `survey-schemas/program-input.schema.json` is superseded (kept for history). The CP-02 field set (CP00-006) is decided (D-02). program-output schemas remain illustrative until CP-06. Use the schemas to generate forms. Backend-only variable classification is carried by the survey definition/access policy. Store the full registered schema hash per version, and reject missing/unknown fields as specified.
- **survey-definition schema (v1, superseded):** `survey-schemas/survey-definition.schema.json` and `examples/survey-definition.json` are **superseded by `survey-definition.v2`** (CP-03A; see below) and kept for history only; no executable instance of v1 ever existed. The rest of this bullet describes v1. Structural validation only, now including `metadata` (title, product, channel, tags, focus). The compiler additionally enforces graph reachability, type compatibility, transition priorities, allowed facts and tools, gates, cycle bounds, exact wording and disclosure policy. Predicates are a bounded declarative DSL, never `eval()`.
  - The schema does not yet express blocks, rubric, gates, compound predicates or translations; redesign before CP-03 (CP00-028).
  - The example flow is a conceptual synthetic fixture with **known semantic defects** (unreachable `greeting_done`, missing default transitions; CP00-029, fix before CP-03). It is not approved identity/disclosure wording.
- **domain-event schema:** versioned envelope with `aggregate_type`, `aggregate_id` and `aggregate_version` for ordering and dedupe. Individual event payloads are expanded at their owning checkpoint.
- **webhook schema:** external, minimised event with no PII or media URLs by default.
  - Sent only to a pre-registered HTTPS endpoint, with HMAC over timestamp + raw body using a managed secret, and the headers X-Callback-Event-Id, X-Callback-Timestamp and X-Callback-Signature.
  - The receiver validates timestamp/replay, dedupes by event_id, and acknowledges with 2xx after durable receipt.
  - Delivery is at-least-once with retry/backoff and a delivery ledger. Exact retry windows and rotation are agreed at CP-09. Signing secrets are never exposed in UI or logs.
- Internal authoring, streaming audio, review and telephony contracts are elaborated before checkpoints CP-03 onward, with provider capabilities and rate limits verified. Do not invent endpoints during coding.

## CP-03 (0.4.0-proposed, CP-03A baseline)
Design source: [configuration-authoring.md](../02-architecture/configuration-authoring.md) rev 0.2.0. The CP-03 operations are merged into `openapi.yaml` with `x-checkpoint: CP-03`; none is implemented. They are staff operations called by the BFF (`StaffOIDC`), scope level S (outside scope → 404), with the 0.3.0 conventions: snake_case, closed objects, cursor paging, `expected_row_version` in command bodies, `application/problem+json` with a stable `code`.

**Additive edits to pre-existing components (the only changes to anything a CP-01/CP-02 operation can reach):**
- `AssignmentReason` (response enum): adds `NO_RULE_MATCHED`, `RULE_INPUT_UNKNOWN`, `NO_ACTIVE_RULE_SET`, `SURVEY_VERSION_ON_HOLD`, `SURVEY_INCOMPATIBLE_WITH_CASE_PROGRAM`, `EVALUATION_ERROR`.
- `CaseAssignment.basis` (response enum): adds `RULE_MATCH`, `MANUAL_SELECTION`.
- `responses.Conflict`: description lists the new codes (text only).
- `info.version` and `info.description`.

No CP-01/CP-02 path, parameter, request body or required field changed. Clients that validate responses strictly must accept the new enum values once CP-03 is implemented; until then the backend never emits them.

**Key behaviours fixed by the contract:**
- **Submit for approval is one operation and one transaction** (`submit<Type>Version`, L3+L4). There is no freeze operation. A blocked submit returns 409 `VALIDATION_BLOCKED` or `WARNINGS_NOT_ACKNOWLEDGED` with the validation report in the problem body (`ValidationBlockedProblem`).
- Program submit, approve, reject and publish act atomically on the bundle (program version + initial rule set).
- Approval carries `expected_content_hash`; an author can never approve (409 `SOD_CONFLICT`).
- `test_only` is `readOnly` in every response and is accepted by no request body.
- `assignCase` returns **200** for every successful command, including a re-evaluation that still selects no survey (`decision.outcome.kind = PENDING` with the reason code). Re-evaluation uses the case's pinned program version.
- Stored decisions are split: `listCaseAssignmentDecisions` (`case.read`) returns summaries with rule results and the names of missing fields; `getCaseAssignmentDecisionDetail` (`case.read_context`, audited) returns condition-level results. Neither has any input value. `simulateAssignment` is the only place `actual_value` appears (synthetic input, never stored).
- Hold and withdrawal of a published survey version: `placeSurveyVersionHold`, `releaseSurveyVersionHold`, `withdrawSurveyVersion` (`survey.activate`), `listSurveyVersionAffectedCases` (`case.read`). `SurveyVersionDetail.availability` and `AssignmentDecisionPage.pinned_survey_version_status` expose AVAILABLE / ON_HOLD / WITHDRAWN. The call-start refusal `SURVEY_VERSION_UNAVAILABLE` is reserved for CP-05/CP-08.

**Corrections at the close of Milestone 1 (owner direction, 1 Jan 2027; additive):**
- `ReleaseEvidence.test_only` (boolean, `readOnly`, required, always true in CP-03) is returned with every review and bundle evidence record.
- `program-document.v1` gains the optional `field_order` (group → ordered field names). Served `input_schema` documents list `properties` in that order; documents without it are served as stored.
- `IN_USE` (retire refused) carries the reason in `detail`: `ACTIVE_SOURCE_GRANT`, `UNRESOLVED_CASES`, `LIVE_PROGRAM_VERSION` (space-separated when more than one applies).
- No path, parameter or request body changed.

**New problem codes (409):** `DRAFT_EXISTS`, `CANDIDATE_EXISTS`, `VALIDATION_BLOCKED`, `WARNINGS_NOT_ACKNOWLEDGED`, `EVIDENCE_MISSING`, `CONTENT_HASH_MISMATCH`, `PUBLISH_BLOCKED`, `IN_USE`, `HOLD_EXISTS`, `NO_ACTIVE_HOLD`. Reused: `VERSION_CONFLICT`, `INVALID_STATE_TRANSITION`, `SOD_CONFLICT`, `CONFLICT`; 422 `survey_not_permitted`. Validation finding codes (`PRG-`, `SUR-`, `ASN-nnn`) are catalogued in configuration-authoring.md §8.

**Controlled code sets** (assignment basis, decision trigger, pending reasons, assignment change, retire, hold and withdrawal reasons, rule and condition results) are exactly those of configuration-authoring.md §13. No set has an "other" value.

**Content documents** (`input_schema`, `program_document`, `definition_document`, `rule_document`) are typed as objects in OpenAPI and validated against JSON Schemas:

| Schema | Content of |
|---|---|
| `survey-schemas/condition.v1.schema.json` | Conditions in every document below |
| `survey-schemas/module-definition.v1.schema.json` | `question_module_versions.definition_document`; inline and resolved sections of a survey |
| `survey-schemas/conversation-profile.v1.schema.json` | `conversation_profile_versions.definition_document` |
| `survey-schemas/survey-definition.v2.schema.json` | `survey_versions.definition_document` (authoring and frozen forms) |
| `program-schemas/program-document.v1.schema.json` | `program_versions.program_document` (metadata, context, calculated fields with `x-classification`) |
| `program-schemas/assignment-rule-document.v2.schema.json` | `assignment_rule_versions.rule_document` when `rule_schema_version = 2` (v1 stays valid) |
| `program-schemas/program-input.meta.schema.json` rev 1.1 | Adds optional `x-value-type: decimal` on string leaves; all existing program schemas still validate |
| `event-schemas/cp03-case-events.schema.json` | Case events from CP-03: compatible extension of the CP-02 schema, no new event type; `schema_version` 2 payloads may carry `trigger`, `reason_code`, `supersedes_assignment_id`, `decision_id` |

Examples for both synthetic programs (insurance post-sale verification and non-insurance service follow-up) are in [examples/cp03/](examples/cp03/), mapped in its `manifest.json`.

**Shared implementation expectation.** The per-type routes exist so that every operation declares its exact permission and returns a typed body. They are thin: one lifecycle service (transition table, authorship, reviews, evidence, hashing, publish checks) behind a route factory parameterised by artefact type; one validation pipeline (JSON Schema, then the semantic rules) used by `validate` and, authoritatively, inside Submit; one history service and one diff service behind the per-type read routes; one condition evaluator used by calculated fields, survey conditions, rules, scenarios and the simulator. No lifecycle or validation logic may be duplicated per type.

**Simplification review of the operation set (CP-03A):** removed the five `freeze*` operations (Submit is atomic; STAGING is not a resting state in CP-03) and the 409 `ASSIGNMENT_UNRESOLVED` code; renamed the L7 command to `cancel<Type>Submission` so that "withdraw" has one meaning (L11). Kept per type, deliberately: lifecycle commands, history and diff (permissions differ by type: `survey.read` vs `program.read`, `survey.edit` / `profile.edit` / `program.edit` / `assignment.edit`; a generic route could not declare one `x-permissions`), `validate`, and both where-used reads (module and profile usage are each needed to find the surveys to hold, §12). Added five operations required by the owner amendments (decision detail, three hold/withdraw commands, affected cases). Net: 97 → 97.

**Known limits:** no OpenAPI 3.1 meta-validator is installed (structure checked by an in-house script: parse, reference resolution, operation metadata, closed objects, semantic diff against the previous revision); content documents are not cross-validated by OpenAPI, only by their JSON Schemas; the stored `graph` of a frozen survey and the API read model `SurveyGraph` share node and edge kinds, and finer engine detail is fixed at CP-04; `run:` facts are a placeholder namespace until CP-04; the frontend's generated API types will change (additively) the next time `pnpm gen:api` runs against this revision.

### CP-03 operation inventory
<!-- BEGIN:cp03-operations (generated) -->
97 CP-03 operations (Programs 8; Lifecycle commands 35; Governance 12; Modules 9; ConversationProfiles 9; Surveys 10; Hold and withdrawal 4; RuleSets 5; Assignment 1; Cases 4).

| Group | operationId | Method and path | Permission | Lifecycle |
|---|---|---|---|---|
| Programs | `listPrograms` | `GET /api/v1/programs` | `program.read` | — |
| Programs | `createProgram` | `POST /api/v1/programs` | `program.edit` | — |
| Programs | `getProgram` | `GET /api/v1/programs/{program_id}` | `program.read` | — |
| Programs | `listProgramVersions` | `GET /api/v1/programs/{program_id}/versions` | `program.read` | — |
| Programs | `createProgramVersionDraft` | `POST /api/v1/programs/{program_id}/versions` | `program.edit` | L1 |
| Programs | `getProgramVersion` | `GET /api/v1/program-versions/{version_id}` | `program.read` | — |
| Programs | `updateProgramVersionDraft` | `PUT /api/v1/program-versions/{version_id}` | `program.edit` | L2 |
| Programs | `validateProgramVersion` | `POST /api/v1/program-versions/{version_id}/validate` | `program.read` | — |
| Programs lifecycle | `submitProgramVersion` | `POST /api/v1/program-versions/{version_id}/submit` | `program.edit` | L3+L4 |
| Programs lifecycle | `cancelProgramSubmission` | `POST /api/v1/program-versions/{version_id}/cancel-submission` | `program.edit` | L7 |
| Programs lifecycle | `discardProgramVersion` | `POST /api/v1/program-versions/{version_id}/discard` | `program.edit` | L9 |
| Programs lifecycle | `approveProgramVersion` | `POST /api/v1/program-versions/{version_id}/approve` | `survey.approve` | L5 |
| Programs lifecycle | `rejectProgramVersion` | `POST /api/v1/program-versions/{version_id}/reject` | `survey.approve` | L6 |
| Programs lifecycle | `publishProgramVersion` | `POST /api/v1/program-versions/{version_id}/publish` | `survey.activate` | L8 |
| Programs lifecycle | `retireProgramVersion` | `POST /api/v1/program-versions/{version_id}/retire` | `survey.activate` | L10 |
| Governance | `listProgramVersionLifecycleEvents` | `GET /api/v1/program-versions/{version_id}/lifecycle-events` | `program.read` | — |
| Governance | `getProgramVersionDiff` | `GET /api/v1/program-versions/{version_id}/diff` | `program.read` | — |
| Modules | `listModules` | `GET /api/v1/question-modules` | `survey.read` | — |
| Modules | `createModule` | `POST /api/v1/question-modules` | `survey.edit` | — |
| Modules | `getModule` | `GET /api/v1/question-modules/{module_id}` | `survey.read` | — |
| Modules | `listModuleVersions` | `GET /api/v1/question-modules/{module_id}/versions` | `survey.read` | — |
| Modules | `createModuleVersionDraft` | `POST /api/v1/question-modules/{module_id}/versions` | `survey.edit` | L1 |
| Modules | `getModuleVersion` | `GET /api/v1/question-module-versions/{version_id}` | `survey.read` | — |
| Modules | `updateModuleVersionDraft` | `PUT /api/v1/question-module-versions/{version_id}` | `survey.edit` | L2 |
| Modules | `validateModuleVersion` | `POST /api/v1/question-module-versions/{version_id}/validate` | `survey.read` | — |
| Modules | `listModuleUsage` | `GET /api/v1/question-module-versions/{version_id}/usage` | `survey.read` | — |
| Modules lifecycle | `submitModuleVersion` | `POST /api/v1/question-module-versions/{version_id}/submit` | `survey.edit` | L3+L4 |
| Modules lifecycle | `cancelModuleSubmission` | `POST /api/v1/question-module-versions/{version_id}/cancel-submission` | `survey.edit` | L7 |
| Modules lifecycle | `discardModuleVersion` | `POST /api/v1/question-module-versions/{version_id}/discard` | `survey.edit` | L9 |
| Modules lifecycle | `approveModuleVersion` | `POST /api/v1/question-module-versions/{version_id}/approve` | `survey.approve` | L5 |
| Modules lifecycle | `rejectModuleVersion` | `POST /api/v1/question-module-versions/{version_id}/reject` | `survey.approve` | L6 |
| Modules lifecycle | `publishModuleVersion` | `POST /api/v1/question-module-versions/{version_id}/publish` | `survey.activate` | L8 |
| Modules lifecycle | `retireModuleVersion` | `POST /api/v1/question-module-versions/{version_id}/retire` | `survey.activate` | L10 |
| Governance | `listModuleVersionLifecycleEvents` | `GET /api/v1/question-module-versions/{version_id}/lifecycle-events` | `survey.read` | — |
| Governance | `getModuleVersionDiff` | `GET /api/v1/question-module-versions/{version_id}/diff` | `survey.read` | — |
| ConversationProfiles | `listConversationProfiles` | `GET /api/v1/conversation-profiles` | `survey.read` | — |
| ConversationProfiles | `createConversationProfile` | `POST /api/v1/conversation-profiles` | `profile.edit` | — |
| ConversationProfiles | `getConversationProfile` | `GET /api/v1/conversation-profiles/{profile_id}` | `survey.read` | — |
| ConversationProfiles | `listConversationProfileVersions` | `GET /api/v1/conversation-profiles/{profile_id}/versions` | `survey.read` | — |
| ConversationProfiles | `createConversationProfileVersionDraft` | `POST /api/v1/conversation-profiles/{profile_id}/versions` | `profile.edit` | L1 |
| ConversationProfiles | `getConversationProfileVersion` | `GET /api/v1/conversation-profile-versions/{version_id}` | `survey.read` | — |
| ConversationProfiles | `updateConversationProfileVersionDraft` | `PUT /api/v1/conversation-profile-versions/{version_id}` | `profile.edit` | L2 |
| ConversationProfiles | `validateConversationProfileVersion` | `POST /api/v1/conversation-profile-versions/{version_id}/validate` | `survey.read` | — |
| ConversationProfiles | `listConversationProfileUsage` | `GET /api/v1/conversation-profile-versions/{version_id}/usage` | `survey.read` | — |
| ConversationProfiles lifecycle | `submitConversationProfileVersion` | `POST /api/v1/conversation-profile-versions/{version_id}/submit` | `profile.edit` | L3+L4 |
| ConversationProfiles lifecycle | `cancelConversationProfileSubmission` | `POST /api/v1/conversation-profile-versions/{version_id}/cancel-submission` | `profile.edit` | L7 |
| ConversationProfiles lifecycle | `discardConversationProfileVersion` | `POST /api/v1/conversation-profile-versions/{version_id}/discard` | `profile.edit` | L9 |
| ConversationProfiles lifecycle | `approveConversationProfileVersion` | `POST /api/v1/conversation-profile-versions/{version_id}/approve` | `survey.approve` | L5 |
| ConversationProfiles lifecycle | `rejectConversationProfileVersion` | `POST /api/v1/conversation-profile-versions/{version_id}/reject` | `survey.approve` | L6 |
| ConversationProfiles lifecycle | `publishConversationProfileVersion` | `POST /api/v1/conversation-profile-versions/{version_id}/publish` | `survey.activate` | L8 |
| ConversationProfiles lifecycle | `retireConversationProfileVersion` | `POST /api/v1/conversation-profile-versions/{version_id}/retire` | `survey.activate` | L10 |
| Governance | `listConversationProfileVersionLifecycleEvents` | `GET /api/v1/conversation-profile-versions/{version_id}/lifecycle-events` | `survey.read` | — |
| Governance | `getConversationProfileVersionDiff` | `GET /api/v1/conversation-profile-versions/{version_id}/diff` | `survey.read` | — |
| Surveys | `listSurveys` | `GET /api/v1/surveys` | `survey.read` | — |
| Surveys | `createSurvey` | `POST /api/v1/surveys` | `survey.edit` | — |
| Surveys | `getSurvey` | `GET /api/v1/surveys/{survey_id}` | `survey.read` | — |
| Surveys | `listSurveyVersions` | `GET /api/v1/surveys/{survey_id}/versions` | `survey.read` | — |
| Surveys | `createSurveyVersionDraft` | `POST /api/v1/surveys/{survey_id}/versions` | `survey.edit` | L1 |
| Surveys | `getSurveyVersion` | `GET /api/v1/survey-versions/{version_id}` | `survey.read` | — |
| Surveys | `updateSurveyVersionDraft` | `PUT /api/v1/survey-versions/{version_id}` | `survey.edit` | L2 |
| Surveys | `validateSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/validate` | `survey.read` | — |
| Surveys | `getSurveyGraph` | `GET /api/v1/survey-versions/{version_id}/graph` | `survey.read` | — |
| Surveys | `previewSurvey` | `POST /api/v1/survey-versions/{version_id}/preview` | `survey.read` | — |
| Surveys lifecycle | `submitSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/submit` | `survey.edit` | L3+L4 |
| Surveys lifecycle | `cancelSurveySubmission` | `POST /api/v1/survey-versions/{version_id}/cancel-submission` | `survey.edit` | L7 |
| Surveys lifecycle | `discardSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/discard` | `survey.edit` | L9 |
| Surveys lifecycle | `approveSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/approve` | `survey.approve` | L5 |
| Surveys lifecycle | `rejectSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/reject` | `survey.approve` | L6 |
| Surveys lifecycle | `publishSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/publish` | `survey.activate` | L8 |
| Surveys lifecycle | `retireSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/retire` | `survey.activate` | L10 |
| Hold and withdrawal | `placeSurveyVersionHold` | `POST /api/v1/survey-versions/{version_id}/hold` | `survey.activate` | — |
| Hold and withdrawal | `releaseSurveyVersionHold` | `POST /api/v1/survey-versions/{version_id}/hold/release` | `survey.activate` | — |
| Hold and withdrawal | `withdrawSurveyVersion` | `POST /api/v1/survey-versions/{version_id}/withdraw` | `survey.activate` | L11 |
| Hold and withdrawal | `listSurveyVersionAffectedCases` | `GET /api/v1/survey-versions/{version_id}/affected-cases` | `case.read` | — |
| Governance | `listSurveyVersionLifecycleEvents` | `GET /api/v1/survey-versions/{version_id}/lifecycle-events` | `survey.read` | — |
| Governance | `getSurveyVersionDiff` | `GET /api/v1/survey-versions/{version_id}/diff` | `survey.read` | — |
| RuleSets | `listRuleSetVersions` | `GET /api/v1/program-versions/{version_id}/rule-sets` | `program.read` | — |
| RuleSets | `createRuleSetVersionDraft` | `POST /api/v1/program-versions/{version_id}/rule-sets` | `assignment.edit` | L1 |
| RuleSets | `getRuleSetVersion` | `GET /api/v1/rule-set-versions/{version_id}` | `program.read` | — |
| RuleSets | `updateRuleSetVersionDraft` | `PUT /api/v1/rule-set-versions/{version_id}` | `assignment.edit` | L2 |
| RuleSets | `validateRuleSetVersion` | `POST /api/v1/rule-set-versions/{version_id}/validate` | `program.read` | — |
| RuleSets lifecycle | `submitRuleSetVersion` | `POST /api/v1/rule-set-versions/{version_id}/submit` | `assignment.edit` | L3+L4 |
| RuleSets lifecycle | `cancelRuleSetSubmission` | `POST /api/v1/rule-set-versions/{version_id}/cancel-submission` | `assignment.edit` | L7 |
| RuleSets lifecycle | `discardRuleSetVersion` | `POST /api/v1/rule-set-versions/{version_id}/discard` | `assignment.edit` | L9 |
| RuleSets lifecycle | `approveRuleSetVersion` | `POST /api/v1/rule-set-versions/{version_id}/approve` | `survey.approve` | L5 |
| RuleSets lifecycle | `rejectRuleSetVersion` | `POST /api/v1/rule-set-versions/{version_id}/reject` | `survey.approve` | L6 |
| RuleSets lifecycle | `publishRuleSetVersion` | `POST /api/v1/rule-set-versions/{version_id}/publish` | `survey.activate` | L8 |
| RuleSets lifecycle | `retireRuleSetVersion` | `POST /api/v1/rule-set-versions/{version_id}/retire` | `survey.activate` | L10 |
| Governance | `listRuleSetVersionLifecycleEvents` | `GET /api/v1/rule-set-versions/{version_id}/lifecycle-events` | `program.read` | — |
| Governance | `getRuleSetVersionDiff` | `GET /api/v1/rule-set-versions/{version_id}/diff` | `program.read` | — |
| Governance | `listConfigurationReviews` | `GET /api/v1/configuration-reviews` | `survey.read` | — |
| Governance | `getConfigurationReview` | `GET /api/v1/configuration-reviews/{review_id}` | `survey.read` | — |
| Assignment | `simulateAssignment` | `POST /api/v1/assignment-simulations` | `assignment.simulate` | — |
| Cases | `assignCase` | `POST /api/v1/callback-cases/{case_id}/assignment` | `case.reassign` | — |
| Cases | `listCaseAssignmentDecisions` | `GET /api/v1/callback-cases/{case_id}/assignment-decisions` | `case.read` | — |
| Cases | `getCaseAssignmentDecisionDetail` | `GET /api/v1/callback-cases/{case_id}/assignment-decisions/{decision_id}` | `case.read_context` | — |
| Cases | `reevaluatePendingCases` | `POST /api/v1/programs/{program_id}/pending-case-reevaluations` | `case.reassign` | — |
<!-- END:cp03-operations -->

## Milestone 2 implementation notes (1 Jan 2027)
- Creating a module, conversation profile or survey also creates its first draft (version 1), so an author has one action, not two. The separate "create draft" operations remain for later versions.
- Version comparisons (`diff`) leave out `definition_schema_version`: it is a storage format marker, not content.
- `AC-F004-058 (b)` (422 at `/profile`) is not reachable through the interface, which requires a style; see M2-evidence §9.
- Fixture set: `examples/cp03/module.SERVICE_IDENTITY.v1.json` added (verification for a program without the insurance customer fields).


## Milestone 3 implementation notes (1 Jan 2027)

All nine remaining CP-03 operations are implemented: `placeSurveyVersionHold`, `releaseSurveyVersionHold`, `withdrawSurveyVersion`, `listSurveyVersionAffectedCases`, `simulateAssignment`, `assignCase`, `listCaseAssignmentDecisions`, `getCaseAssignmentDecisionDetail`, `reevaluatePendingCases`. The route inventory test now requires the implemented routes to equal every CP-01, CP-02 and CP-03 operation.

Additive changes made to `openapi.yaml` in Milestone 3 and at the close of Milestone 2 (no operation removed or renamed; no existing field changed type):

| Where | Addition | Why |
|---|---|---|
| `SurveyPreviewRequest` | `customer_event`, `customer_event_at` | Preview of consent refusal, not available, wrong number, callback request, refusal, opt-out and handover (owner correction) |
| `SurveyPreview` | `completion`, `conversation_disposition`, `mandatory_not_asked`; four more `ended_at` values | An early ending is never shown as a completed survey |
| `listModules`, `listConversationProfiles`, `listSurveys` | query `include_unused` | Unused shells leave everyday lists; nothing is deleted |
| `createProgram`, `createModule`, `createConversationProfile`, `createSurvey` | summary and description | Creating an item also creates its first draft (owner decision) |
| `DecisionOutcome` | `survey_title` (optional) | The case panel names the survey without needing another permission |
| `DerivedFactValue` | `title` (optional) | Calculated fields are shown by their label |
| `AssignmentSimulationResult`, `AssignmentDecisionDetail` | `expected_sections` and schema `ExpectedSection` | Which modules of the selected survey are expected to apply, from intake information only |
| `AssignmentDecisionPage` | `has_attempt`, `selectable_surveys` and schema `SelectableSurvey` | The assign and reassign dialog |

Examples added for the demonstrations (all synthetic, Singapore): `module.ILP_UNDERSTANDING.v1.json`, `module.ENHANCED_VERIFICATION.v1.json`, `module.SERVICE_ESCALATION.v1.json`, `survey.PSV_ENHANCED.draft.json`, `survey.PSV_DETAILED.draft.json`, `survey.SFU_PRIORITY.draft.json`. Examples revised: both program documents (calculated fields), both `rules.*.v2.json` and both `scenarios.*.json`; the opening wording of both conversation profiles and of `survey.SFU_STANDARD.draft.json` and `module.SERVICE_IDENTITY.v1.json` (nothing about the customer's matter before verification).

## Milestone 3 closure and Milestone 4 notes (1 Jan 2027)

Additive changes to `openapi.yaml` (no operation added, removed or renamed; no field changed type; CP-01 and CP-02 operations untouched):

| Where | Change | Why |
|---|---|---|
| `ExpectedAssignment` | `rule_id` is no longer required (still nullable); description restated | An author states the survey or outcome expected without having to name the deciding rule. Absent = not compared; null = "no rule decides". Every document that was valid before is still valid. Results always carry all four properties |
| `ScenarioResult` | `logical`, `survey_status` (both optional) | What the rules select is reported apart from whether that survey can be used now (owner decision 3.5) |
| new `SurveyAvailability` | `AVAILABLE`, `NOT_LIVE`, `PLACEHOLDER`, `ON_HOLD`, `INCOMPATIBLE` | Status vocabulary for the two rows above and below |
| new `SurveyOption`; `ValidationReport.survey_options` (optional, null for other types) | Each survey of the market as a rule set of the program version may use it | Pick-lists restricted to surveys that fit (owner decision 3.7). It shapes lists only; the service validates every selection |
| `SurveyPreviewRequest` | `identity_failed_attempts` (0–3, default 0) | Verification retries shown inside the one verification stage (owner instruction §4.2) |

Behaviour that changed without a contract change: a test example that expects a survey is judged on the survey the rules select, whatever its operational state (previously a survey that was not live made such an example fail); publishing a rule set is refused when a selectable survey stopped being live after the review (`PUBLISH_BLOCKED`, `ASN-015`).

Examples added (synthetic, Singapore): `module.PRODUCT_UNDERSTANDING.v2.json`, `survey.PSV_GENERAL.selection.json`, `survey.PSV_ILP_NFTF.selection.json`. No existing example file was changed.

## CP-04 Milestone 3 closure (0.7.0-proposed, 2 Jan 2027)
Additive members only, approved by the owner in the closure instruction; no operation, table, migration or problem code. The twelve CP-04 operations and their permissions are unchanged.

| Where | Added | Why |
|---|---|---|
| `ConversationTurn.flow_path` | `asked_refs`, `not_asked_refs`, `could_not_be_decided_refs`, `current_ref`, `sections[]` (`ref`, `status`) | The path of a test by opaque, version-scoped reference, so questions that share a title are never confused (AC-F006-075). The title lists stay for earlier readers |
| `ConversationPartProgress` (new shared schema for `progress.steps[]` and `summary.sections[]`) | `ref`, `verification`, `questions` (`total`, `answered`, `declined`, `unclear`, `not_applicable`, `unresolved`, `to_ask`, `mandatory_to_answer`); status `ENDED_HERE` | Section progress in counts, a part the conversation ended in, and the verification result apart from the part being finished (AC-F006-077) |
| `ConversationTestSummary` | `result`, `counts`, `sections`, `not_reached`, `verification.status`, `questions_asked[].status`, `questions_asked[].earlier_answer_labels`, `could_not_be_decided[].within_unresolved_section` and `.questions_inside` | Each question counted once; four separate results; a changed answer with what it was before (AC-F006-076) |
| `SurveyTestCustomers.items[].preview[]` | `kind` (`TEXT`, `YES_NO`, `NUMBER`, `DATE`, `DATE_TIME`, `LIST`) | How a stored value may be presented; the value is unchanged (AC-F006-082) |
| `ConversationTestPage.items[]` | `customer`, `ended_at`, `completed` | A person's recent tests: whose customer, when, and whether it completed (AC-F006-082) |
| `ConversationFlow.steps[]` (open members) | `ref` on a section and on a question; on an answer branch `ends`, `goes_to_ref`, `goes_to_section_ref` | Marking the path, and following an answer to where it leads (AC-F006-075, 083) |

Changed wording in Playground responses only: `survey.status_label` says "Published" and "Awaiting approval" (was "Live", "Waiting for approval"). `questions_asked[].changed_label` is now present only when the customer corrected the answer (it was present for any second revision, including one the platform recorded when a question became applicable).

## CP-04 Milestone 3 (0.6.0-proposed, 2 Jan 2027)
One operation added, `listSurveyTestCustomers` (`GET /api/v1/survey-versions/{version_id}/test-customers`, `call.test`; owner decision M2-F2), making twelve CP-04 operations. Additive members, all optional to older readers and none changing an approved rule: on a test (`ConversationTurn`) `progress.steps`, `customer`, `transcript`, `flow_path.could_not_be_decided`, `answered[].control` and the link identifiers `survey.survey_id` and `survey.survey_version_id`; on a summary `customer`; on a start request `customer.same_as_test_id`; the reply kind `ON_FILE`; and `ends_as` on a `GraphEdge` of the CP-03 routing picture (read model only; the stored graph is unchanged). Details: [cp04-api-and-tool-contracts.md](cp04-api-and-tool-contracts.md) §8. The examples in `examples/cp04/` are now generated from the real compiler, context builder and engine by `make examples-cp04`, and a backend test validates each against its schema and against freshly generated output (M2-F8).

## CP-04 (0.5.0-proposed, Milestone 2, 2 Jan 2027)
Eleven operations with `x-checkpoint: CP-04`, all staff (`StaffOIDC`), described in [cp04-api-and-tool-contracts.md](cp04-api-and-tool-contracts.md) §2 and §7. No earlier operation is changed.

| Operation | Method and path | Permission |
|---|---|---|
| `listConversationTests` | `GET /api/v1/conversation-tests` | `call.test` |
| `startConversationTest` | `POST /api/v1/conversation-tests` | `call.test` (`advanced` member: also `config.admin`) |
| `getConversationTest` | `GET /api/v1/conversation-tests/{test_id}` | `call.test`, own test |
| `sendCustomerTurn` | `POST /api/v1/conversation-tests/{test_id}/turns` | `call.test`, own test |
| `endConversationTest` | `POST /api/v1/conversation-tests/{test_id}/end` | `call.test`, own test |
| `getConversationTestSummary` | `GET /api/v1/conversation-tests/{test_id}/summary` | `call.test`, own test |
| `getSurveyConversationFlow` | `GET /api/v1/survey-versions/{version_id}/conversation-flow` | `survey.read` |
| `getSurveyWorkflowSnapshot` | `GET /api/v1/survey-versions/{version_id}/workflow-snapshot` | `config.admin` |
| `getConversationTestTrace` | `GET /api/v1/conversation-tests/{test_id}/trace` | `config.admin` |
| `getConversationTestContext` | `GET /api/v1/conversation-tests/{test_id}/context` | `config.admin` |
| `sendTestToolCall` | `POST /api/v1/conversation-tests/{test_id}/tool-calls` | `config.admin` |

Problem codes added to the catalogue: `SURVEY_NOT_TESTABLE`, `STALE_TURN`, `TEST_ENDED`, `CONTEXT_BUDGET_EXCEEDED`, `DELIVERY_MODE_NOT_SUPPORTED` (declared, not yet returned), and `SURVEY_VERSION_UNAVAILABLE` (the operational start gate; never returned for a test). Conflicts of these operations use `ConversationTestProblem`, which adds `current` and the budget figures to the problem members.

Schemas beside the contract: `conversation-schemas/workflow-snapshot.v1.schema.json` (canonical, internal), `conversation-schemas/conversation-context.v1.schema.json` (provider-safe; terminal states now carry `ending`), `conversation-schemas/conversation-tools.v1.json`. Generated examples of real output are in `08-delivery/acceptance-evidence/CP-04/M2-examples/` and example requests and responses in `M2-api-examples.md` beside it; the examples in `examples/cp04/` were hand-written at planning and are generated since Milestone 3 (see above).

Token figures anywhere in these documents and responses are estimates (characters ÷ 4).
