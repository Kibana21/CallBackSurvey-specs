# CP-04 API and tool contracts (proposed)

| Item | Value |
|---|---|
| Revision | 0.4.0, 2 Jan 2027: §7 added (the API as built in Milestone 2; contract `openapi.yaml` 0.5.0-proposed). Revision 0.3.0, 2 Jan 2027: §6 added (as built in Milestone 1). Revision 0.2.0, 2 Jan 2027: owner decisions of 2 Jan 2027 recorded (D4-05 with the conversation-flow refinement, D4-10, Q4-8, R4-2, R4-4, R4-5). Revision 0.1.0-proposed, 1 Jan 2027 |
| Status | **Approved as the CP-04 baseline on 2 Jan 2027; not implemented. `openapi.yaml` (0.4.0) is not changed yet**: the operations are merged into it, with `x-checkpoint: CP-04`, in the batch that implements them (CP-04E). **The eight tools are approved provisionally and stay subject to SPIKE-01 findings until Milestone 4** |
| Schemas | [conversation-schemas/](conversation-schemas/) · examples in [examples/cp04/](examples/cp04/) |
| Conventions | Those of contracts 0.3.0/0.4.0: snake_case, closed objects, staff operations called by the BFF with the staff token, `application/problem+json` with a stable `code`, `errors[]` with pointers and codes and never values, scope level S (outside scope → 404), `X-Correlation-ID`, 429 with `Retry-After` |

## 1. Three surfaces

| Surface | Who calls it | Purpose |
|---|---|---|
| **Internal Python interface** (primary) | Code inside the backend: the Playground service, tests, future adapters | Compile a workflow, start and drive a run, build a context, dispatch a tool call |
| **Staff HTTP API** (read and test) | The Next.js BFF for signed-in staff | The Conversation Playground |
| **Tool interface** | An agent: the text simulator in CP-04, a model adapter later | The only way an agent can act on a conversation |

There is no public endpoint, no integration-client access and no new service. An agent never receives a database handle, an HTTP credential or a staff token; it is handed tool definitions and nothing else.

## 2. Staff HTTP API (Playground)

Path prefix `conversation-tests` makes the isolation explicit: these operations can never touch a case, an attempt or the outbox. Operational runs arrive with attempts in CP-05 under the case resource.

| # | Operation | Method and path | Access tier |
|---|---|---|---|
| 1 | `listConversationTests` | `GET /api/v1/conversation-tests` (own tests; cursor paging) | Test |
| 2 | `startConversationTest` | `POST /api/v1/conversation-tests` | Test |
| 3 | `getConversationTest` | `GET /api/v1/conversation-tests/{test_id}` | Test, own test |
| 4 | `sendCustomerTurn` | `POST /api/v1/conversation-tests/{test_id}/turns` | Test, own test |
| 5 | `endConversationTest` | `POST /api/v1/conversation-tests/{test_id}/end` | Test, own test |
| 6 | `getConversationTestSummary` | `GET /api/v1/conversation-tests/{test_id}/summary` | Test, own test |
| 7 | `getSurveyConversationFlow` | `GET /api/v1/survey-versions/{version_id}/conversation-flow?program_version_id=…` | **Flow** |
| 8 | `getSurveyWorkflowSnapshot` | `GET /api/v1/survey-versions/{version_id}/workflow-snapshot?program_version_id=…&format=json\|prompt` | Advanced |
| 9 | `getConversationTestTrace` | `GET /api/v1/conversation-tests/{test_id}/trace` | Advanced |
| 10 | `getConversationTestContext` | `GET /api/v1/conversation-tests/{test_id}/context?mode=…&format=json\|prompt` | Advanced |
| 11 | `sendTestToolCall` | `POST /api/v1/conversation-tests/{test_id}/tool-calls` | Advanced |

**Three access tiers, no new role or permission code (owner decision 2 Jan 2027, D4-05 as refined):**

| Tier | Existing permission | Who holds it today | What it gives |
|---|---|---|---|
| **Test** | `call.test` (description extended to "synthetic test conversations: text from CP-04, browser voice from CP-05"; synthetic and test configurations only) | Operations Officer, Survey Maker, Survey Checker | Run a test; see the conversation and the plain summary |
| **Flow** | `survey.read` | Every role that can read surveys, including makers and checkers | The **business-readable conversation flow** of a survey version: outline and diagram, by titles and sentences. No identifiers, JSON, prompt or customer value. It is the routing picture Survey Studio already shows, with the standard handlers and endings added |
| **Advanced** | `config.admin` | Platform Admin | Raw workflow JSON; generated prompts; contexts in the three delivery modes; choosing a delivery mode for a test; raw tool calls; the technical trace; technical responses with revisions |

A maker or checker therefore needs no administrator access to understand the flow of questions, and nothing technical is shown to them. Every protected read is `Cache-Control: no-store` and audited. A test belongs to the person who started it; another user's test id is `NOT_FOUND` unless the reader holds the advanced permission within scope. Granting these permissions uses the existing role assignments; no administration screen is added.

### 2.1 Start a test
Only two things are required. Everything technical has a default.

```http
POST /api/v1/conversation-tests
```
```json
{
  "survey_version_id": "5f0c1a52-7d1e-4c55-9a70-2b1f0c04a001",
  "customer": {
    "variables": {
      "customer": { "display_name": "Tan Mei Ling" },
      "service_request": { "ticket_reference": "SR-204518", "category": "BILLING", "channel": "APP", "closed_at": "2026-12-18T09:30:00+08:00" },
      "follow_up": { "topics": ["RESOLUTION_CONFIRMATION", "NEXT_STEPS"] },
      "campaign_code": "SG_Q4_FOLLOWUP"
    }
  }
}
```
Optional members: `client_request_id` (UUID; §2.7), `program_version_id` (default: the live version of the survey's program that fits it; required only when more than one fits), `customer.saved_example_id` instead of `variables` (a synthetic customer saved as a survey-selection test example), and, with the advanced permission only, `advanced: { "delivery_mode": "HYBRID", "context_budget_tokens": 8000, "fallback_to_step_by_step": false }`.

`201`:
```json
{
  "test_id": "0b6f2d0e-3a41-4f0a-8c1d-5c2e7a9d0001",
  "survey": { "title": "Service follow-up — standard (synthetic)", "version_no": 1, "status_label": "Live", "test_only": true,
              "operational_use": "AVAILABLE" },
  "simulation": { "kind": "TEXT_SIMULATION", "notice": "Test conversation. No recording or transcript evidence exists in a simulation." },
  "progress": { "status": "IN_PROGRESS", "phase": "OPENING", "awaiting": "CUSTOMER_RESPONSE" },
  "assistant_turns": [
    { "text": "Hello, this is the Callback Assistant from the organisation." },
    { "text": "[Approved wording pending OD-002] This is a short follow-up call. Before I say what it is about, I need to confirm who I am speaking to." },
    { "text": "[Approved AI disclosure wording — pending OD-002]", "exact": true },
    { "text": "[Approved recording disclosure wording — pending OD-002]", "exact": true },
    { "text": "Are you happy to continue? Is now a good time for a few minutes?" }
  ],
  "reply_options": {
    "kind": "CHOICE",
    "choices": [
      { "value": "AGREED", "label": "Yes, happy to continue" },
      { "value": "REFUSED", "label": "No, does not want to continue" },
      { "value": "NOT_AVAILABLE", "label": "Not a good time" }
    ],
    "other_replies": ["UNCLEAR", "WRONG_NUMBER", "CALLBACK_REQUEST", "OPT_OUT", "HUMAN_HANDOFF", "REFUSAL"]
  },
  "turn_token": "t-0001"
}
```
The response carries labels, not state ids or codes for display. The `turn_token` is opaque to the page and is returned with the next request so that a double click or a second browser tab cannot answer twice.

Validation and refusals: the customer document is validated against the pinned program version's schema exactly as intake does (422 `VALIDATION_FAILED`, pointers and codes, no values); a survey version that has validation errors, or that the chosen program version does not fit, is 409 `SURVEY_NOT_TESTABLE`; a version on hold or withdrawn **can be tested** (decided Q4-5): the response carries `operational_use: ON_HOLD` or `WITHDRAWN` and the page shows a prominent notice that the version cannot be used for operational calls; an advanced member without the advanced permission is 403; a context over budget with no permitted fallback is 409 `CONTEXT_BUDGET_EXCEEDED` with the measured size and the budget.

### 2.2 Send the customer's reply
```json
{ "turn_token": "t-0008", "reply": { "kind": "ANSWER", "value": false } }
```
`reply.kind` is one of: `ANSWER` (a value of the question's type), `TEXT` (typed words; the deterministic interpreter matches yes/no words, option labels and aliases, and numbers, and otherwise treats it as unclear), `DECLINE`, `UNCLEAR`, `EVENT` (`WRONG_NUMBER`, `NOT_AVAILABLE`, `CALLBACK_REQUEST` with optional `preferred_time_text`, `OPT_OUT`, `HUMAN_HANDOFF`, `REFUSAL`, `UNSUPPORTED_LANGUAGE`, and the test-only channel events `SILENCE`, `TIME_LIMIT`, `DISCONNECT`), or `CONFIRM` (`true`/`false`, when a confirmation is pending).

The service turns the reply into exactly the tool call an agent would make (§3) and returns the same shape as §2.1: what happened (`accepted`, or `not_accepted` with a plain reason), the assistant's next turns, the next reply options and a new `turn_token`. A stale token returns 409 `STALE_TURN` with the current turn, and changes nothing.

### 2.3 Test summary (business-readable)
```json
{
  "survey": { "title": "Service follow-up — standard (synthetic)", "version_no": 1 },
  "simulation": true,
  "ended": true,
  "how_it_ended": { "label": "Completed", "completed": true, "detail_label": "Test conversation completed" },
  "verification": { "label": "Verified", "attempts_used": 1, "attempts_allowed": 2 },
  "questions_asked": [
    { "section": "Service satisfaction", "question": "Issue resolved", "mandatory": true, "answer_label": "No", "status_label": "Answered" },
    { "section": "Service satisfaction", "question": "Satisfaction score", "mandatory": false, "answer_label": "4", "status_label": "Answered", "changed_label": "Changed from 7 by the customer" },
    { "section": "Customer verification", "question": "Name on the request", "mandatory": true, "answer_label": "Checked privately", "status_label": "Answered · matched" }
  ],
  "not_needed": [
    { "section": "Next steps", "question": null, "reason_label": "The customer asked for no further contact" }
  ],
  "could_not_be_decided": [],
  "mandatory_outstanding": [],
  "mandatory_declined": [],
  "evidence": { "label": "Not available in a test conversation", "questions_requiring_evidence": 1 },
  "requests": []
}
```
Labels come from the survey's own titles and the platform's status vocabulary. No identifier, hash, state id, alias or code is in this response.

- **Skipped is split in two** (R4-1): `not_needed` (definitively does not apply, with the reason as a sentence) and `could_not_be_decided` (applicability unresolved, with what is missing, and whether the question is mandatory). They are never merged.
- `mandatory_outstanding` lists mandatory questions that were not answered **or** could not be decided; while it is not empty the conversation cannot be shown as completed.
- `mandatory_declined` lists mandatory questions the customer declined where the configuration let the conversation continue. A completed conversation with an entry here is labelled "Completed · 1 mandatory question declined" (Q4-4).
- `evidence` says plainly that recording or transcript evidence does not exist in a test (R4-5). It is never shown as satisfied.
- **Verification (Q4-13).** The answer to a verification question, the value on file and the field it is compared with are returned by no operation in any tier: not the summary, the trace, the generated prompt or an export. Only the safe result is shown ("matched", "did not match", attempts used).
- The summary states no business or compliance outcome.

### 2.4 Conversation flow (Flow tier)
`getSurveyConversationFlow` returns what is needed to draw and list the flow in business terms:

```json
{
  "survey": { "title": "Service follow-up — standard (synthetic)", "version_no": 1 },
  "steps": [
    { "kind": "SAID", "title": "Greeting, purpose and disclosures", "note": "Said once" },
    { "kind": "CHECK", "title": "Agrees to continue?", "otherwise": "Ends: customer declined" },
    { "kind": "QUESTION", "section": "Opening check", "title": "Good time to talk", "mandatory": false, "answer": "Yes / No",
      "branches": [ { "when": "No", "goes_to": "Ends: customer declined" } ] },
    { "kind": "QUESTION", "section": "Customer verification", "title": "Name on the request", "mandatory": true, "checked_privately": true },
    { "kind": "CHECK", "title": "Customer verified?", "note": "Up to 2 tries", "otherwise": "Ends: could not be verified" },
    { "kind": "SECTION", "title": "Service satisfaction", "questions": 4, "mandatory_questions": 1, "when": "Always" },
    { "kind": "SECTION", "title": "Next steps", "questions": 1, "mandatory_questions": 0, "when": "Only when Topics includes Next steps" }
  ],
  "can_happen_at_any_point": ["Wrong number", "Asks to be called back", "Refuses to continue", "Asks not to be called again", "Asks for a person", "Language not supported", "No response", "Time limit"]
}
```
(abridged). Titles, sentences and counts only: the same vocabulary as Survey Studio. It carries no state id, alias, hash, expression, JSON of the snapshot, prompt text or customer value, and it is the same for every customer. For a test, `getConversationTest` adds which steps this test has passed, so the flow can mark the path taken.

### 2.5 Advanced reads (Advanced tier)
- **Workflow snapshot** (`getSurveyWorkflowSnapshot`): `json` returns `{snapshot_hash, snapshot}` (configuration only); `prompt` returns the readable full-workflow text for a **sample, unverified** context (no customer values; post-verification states withheld).
- **Trace** (`getConversationTestTrace`): the ordered events of the run with canonical state ids and their aliases, transition kinds, tool names, call ids, result and error codes, context hash and size per delivery. Protected detail of an event (a proposed answer value, rendered wording with customer fields) is included because the read is authorised and audited; verification answers and match detail are not (Q4-13).
- **Context** (`getConversationTestContext`): the context the backend would build *now* for the given mode, as `conversation-context.v1` JSON or as the readable prompt, with its size. It is exactly what a model would receive, so it contains aliases, not canonical ids. Read-only: asking for a HYBRID context of a STEP_BY_STEP test changes nothing about the test.
- **Raw tool call** (`sendTestToolCall`): submits one tool call exactly as an agent would, including deliberately wrong ones (stale token, wrong state, duplicate id, reused id with other arguments). It goes through the same dispatcher; there is no bypass.

Exports (snapshot JSON, context, technical responses) are built by the same projections as the views, so they follow the same classification and masking.

### 2.6 New problem codes
`SURVEY_NOT_TESTABLE`, `STALE_TURN`, `TEST_ENDED`, `CONTEXT_BUDGET_EXCEEDED`, `DELIVERY_MODE_NOT_SUPPORTED`. Reused: `SURVEY_VERSION_UNAVAILABLE` (reserved for the operational start gate; never returned for a test), `IDEMPOTENCY_CONFLICT`, `VALIDATION_FAILED`, `NOT_FOUND`, `PERMISSION_DENIED`, `RATE_LIMITED`, `VERSION_CONFLICT`.

### 2.7 Idempotency and concurrency (owner refinement R4-4)
- `startConversationTest` accepts `client_request_id` (UUID). The same id from the same user with the same body returns the test already created (200), never a second one; with a different body it is 409 `IDEMPOTENCY_CONFLICT`. The Playground always sends one, so a double click cannot create two tests.
- `sendCustomerTurn` is idempotent by `turn_token`: the same token with the same reply returns what that reply did together with the **current** turn; with a different reply, 409 `STALE_TURN` and the current turn. Nothing is ever answered twice.
- Every command locks the run row and compares `state_version`. Two simultaneous replies cannot both be accepted.
- A response never restores an earlier position: whatever is returned describes the conversation as it is now.

## 3. Tool interface

Eight tools. Definitions: [conversation-tools.v1.json](conversation-schemas/conversation-tools.v1.json). Examples: [tool-calls.example.json](examples/cp04/tool-calls.example.json).

### 3.1 Rules common to every tool
| Aspect | Rule |
|---|---|
| **Authorisation** | A tool call is accepted only from the agent session the backend created for that run. The run id is bound by the backend to the session; a model never supplies or changes it (`RUN_MISMATCH`). The agent has no other capability: no database, no staff API, no other run, no configuration |
| **Preconditions** | The run is `IN_PROGRESS` (`RUN_ENDED` otherwise). The tool is in the current state's `permitted_tools` (`TOOL_NOT_PERMITTED`). For mutating tools the `turn_token` is the current one (`STALE_STATE`) |
| **Validation** | Arguments are validated against the tool's JSON Schema, with unknown members rejected (`VALIDATION_FAILED`). Then against the run: state, question type, options, limits. Text is length-limited and stripped of control characters. Nothing in an argument is ever executed or interpreted as an instruction |
| **Output** | One envelope for every tool: `result` (`ACCEPTED`, `REJECTED`, `REPLAYED`), `outcome` or `error_code`, `errors[]` (codes only), `state_version`, `turn_token`, and the authoritative **directive** for the next turn. The directive is always the **current** one, also for a rejection and a replay, so the agent can always recover and can never be sent backwards |
| **Naming** | States are named by opaque alias (`s013`) in every argument and result. A canonical state id is not accepted from an agent and never returned to one |
| **Idempotency** | Key = SHA-256 of (run id, tool name, `call_id`), derived by the server, stored with a keyed hash of the arguments and the outcome code. **Same `call_id`, same arguments:** `REPLAYED`, reporting the first outcome with the current directive; nothing changes. **Same `call_id`, different arguments:** rejected `CALL_ID_CONFLICT`; the first execution stands. **A rejected call repeated unchanged:** the same rejection, not counted again. A different `call_id` carrying the same content against a `turn_token` that was already consumed is `STALE_STATE`: the answer cannot be recorded twice either way |
| **Timeout and retry** | The agent retries with the **same** `call_id`. If the first execution committed, its outcome comes back with the current directive; if it rolled back, nothing of it remains and the call executes once. A result that arrives after the agent gave up is harmless: the agent's next call carries the turn token it knows, and is answered with the current directive. The backend never asks the agent to guess |
| **Out of order, late, duplicate** | Every mutating call names the state and the turn it believes is current. Anything that does not match is rejected without effect. Calls for one run are processed one at a time (row lock) |
| **Audit and trace** | Every call, accepted or rejected, is one `survey_run_events` row (`TOOL_EXECUTED` or `TOOL_REJECTED`) with tool, call id, key, result and code, and the arguments in the encrypted detail. Run start and end are in the audit chain |
| **Rejected-call bound** | More than the configured number of rejected calls in one state (default 5) ends the run as a technical failure |
| **What no tool can do** | There is no tool to change the assigned survey, publish or edit configuration, change a rule, mark identity verified, skip a question, set a status, a disposition or an outcome, read a field, or touch a database row. These are impossible by absence, not by instruction |

### 3.2 The tools
| Tool | Purpose | Input (besides `call_id`, `turn_token`) | Preconditions | Validation | Effect on state | Outcomes and errors |
|---|---|---|---|---|---|---|
| `get_conversation_state` | Read the current directive | — (no `turn_token`) | Run exists | — | None | `STATE`. Works after the run has ended (returns the ending) |
| `submit_answer` | Propose the customer's answer, or that they declined the question | `state_id` (alias), `status` (`ANSWERED`, `DECLINED`), `value`, `confidence`, `customer_confirmed`, `correction`, `evidence_refs` | `state_id` is the current question or consent gate; or, with `correction: true`, a question already answered in this run that is not a verification question | Value fits the type: boolean; a listed option; a set of listed options within min and max; integer or decimal within bounds; text within length. `DECLINED` carries no value | **Accepted:** a response revision is appended; the answer on file (if any) is compared in the server; routes and applicability are evaluated; the run moves. **Low confidence** on a question that asks for confirmation: nothing is recorded, a confirmation is pending. **Correction:** a new revision supersedes the old one, conditions and routes are evaluated again, and the directive names the next question that now applies and is unanswered (architecture §4.4) | `ANSWER_RECORDED`, `ANSWER_REVISED`, `CONFIRMATION_REQUIRED`, `VERIFICATION_RETRY` (another attempt is allowed), `ENDED`. Errors: `INVALID_ANSWER`, `WRONG_STATE`, `STALE_STATE`, `CORRECTION_NOT_PERMITTED` |
| `request_clarification` | Report that no usable answer was obtained | `state_id`, `reason` (`UNCLEAR`, `FILLER`, `OFF_TOPIC`, `NO_RESPONSE`) | Current question | `FILLER` does not consume a clarification (BEH-009); the others do | Counter incremented. While clarifications remain: same state, with the clarification wording. At the limit: the question is recorded `UNCLEAR` and the run moves on by the default transition | `CLARIFY`, `CLARIFICATION_LIMIT_REACHED`. Errors: `WRONG_STATE`, `STALE_STATE` |
| `request_callback` | The customer asks to be called another time | `preferred_time_text` (optional, ≤ 200 characters) | Any state where it is permitted (every speaking state) | Text only. It is stored protected and is never parsed into a date or a booking | The callback handler's message is delivered; follow-up `callback` recorded; the run ends `INCOMPLETE` / `CALLBACK_REQUESTED` | `ENDED` |
| `record_opt_out` | The customer asks not to be called again | — | As above | — | The opt-out handler's message is delivered; follow-up `opt_out` recorded; the run ends `INCOMPLETE` / `REFUSED`. **No further question can be asked** | `ENDED` |
| `request_human_handoff` | The customer asks for a person, or the agent cannot continue within its rules | `reason` (`CUSTOMER_REQUEST`, `CANNOT_ASSIST`, `DISTRESS_OR_COMPLAINT`) | As above | — | The handover handler's approved message is delivered; follow-up `handoff` recorded; the run ends `INCOMPLETE`. No transfer happens and no promise is made beyond the approved wording | `ENDED` |
| `report_conversation_event` | The conversation cannot continue for a standard reason | `event` (`WRONG_NUMBER`, `NOT_AVAILABLE`, `CUSTOMER_REFUSED`, `UNSUPPORTED_LANGUAGE`) | `NOT_AVAILABLE` only in the opening; the others in any speaking state | — | The matching handler's message is delivered and the run ends with its fixed disposition | `ENDED`. Error: `TOOL_NOT_PERMITTED` |
| `request_completion` | Ask to finish as completed | — | Current state is the closing and the completion gate has passed | — | The run ends `COMPLETE` / `COMPLETED` | `COMPLETED`. Error: `COMPLETION_REQUIREMENTS_OUTSTANDING` (the directive lists the outstanding mandatory questions) |

Identity verification has no tool of its own. Verification questions are answered with `submit_answer`; the comparison and the gate are evaluated in the server; the result reaches the agent only as what to do next (continue, ask again, or end). An agent cannot assert that a customer is verified.

Silence, time limit, delivery confirmation and disconnection are **channel events**, raised by the transport (CP-05) or, in the Playground, by the tester. They are not tools, so a model cannot claim the customer was silent.

### 3.3 Result example
In the example snapshot `s011` is the alias of `step:service.satisfaction_score`.
```json
{
  "call_id": "c-0104",
  "result": "REJECTED",
  "error_code": "INVALID_ANSWER",
  "errors": [ { "pointer": "/value", "code": "maximum" } ],
  "state_version": 9,
  "turn_token": "t-0009",
  "directive": {
    "state_id": "s011",
    "state_type": "question",
    "phase": "BODY",
    "awaiting": "CUSTOMER_RESPONSE",
    "say": [ { "state_id": "s011", "purpose": "prompt", "mode": "PARAPHRASE",
               "text": "On a scale from zero to ten, how satisfied are you with how we handled it?" } ],
    "question": { "title": "Satisfaction score", "mandatory": false, "clarifications_left": 1,
                  "expected_response": { "type": "NUMBER", "statuses": ["ANSWERED", "DECLINED", "UNCLEAR"],
                                         "number_kind": "INTEGER", "minimum": "0", "maximum": "10" } },
    "permitted_tools": ["get_conversation_state", "submit_answer", "request_clarification", "request_callback",
                        "record_opt_out", "request_human_handoff", "report_conversation_event"],
    "outstanding_mandatory": []
  }
}
```

## 4. Internal Python interface (proposed signatures)
```python
# modules/conversation/service.py
async def start_test_run(ctx, survey_version_id, customer, *, program_version_id=None, advanced=None) -> RunView
async def start_case_run(ctx, case_id, attempt_id, *, delivery_mode) -> RunView        # built and tested in CP-04; wired to attempts in CP-05
async def apply_customer_reply(ctx, run_id, turn_token, reply) -> RunView              # Playground: interpreter -> tool call
async def dispatch_tool_call(session_binding, call: ToolCall) -> ToolResult            # the only entry for an agent
async def raise_channel_event(ctx, run_id, event) -> RunView
async def run_summary(ctx, run_id) -> TestSummary
async def run_trace(ctx, run_id) -> list[RunEvent]

# modules/conversation/snapshot.py, context.py  (pure)
def compile_workflow(survey_version, program_version) -> WorkflowSnapshot
def build_conversation_context(snapshot, run_state, facts, delivery_mode, kind, budget=None) -> ConversationContext
def render_prompt(context, language="en") -> str
def render_outline(snapshot) -> WorkflowOutline
```
Other modules call these; nothing outside `modules/conversation` writes its tables.

## 5. Pre-start findings: status after the owner's decisions of 2 Jan 2027

| Finding | What it asks | Decided | Still needed |
|---|---|---|---|
| **CP00-030** Tool schemas, error codes, idempotency keys | Specify them before CP-04 | §3 and `conversation-tools.v1.json`: eight tools, one result envelope, thirteen error codes, server-derived key from (run, tool, call id). **Approved provisionally (Q4-8); the engine remains authoritative** | SPIKE-01 findings (tool-call reliability, stability of a provider's call ids across its retries; if unstable the adapter generates the `call_id`). Final at Milestone 4 |
| **CP00-008** Human handoff and opt-out requirement | Add the requirement | F006 FR-CON-008. **Opt-out (Q4-2):** recorded, ends the conversation at once, distinguishable from a refusal; no suppression service in CP-04. **Handover (Q4-3):** disposition `INCOMPLETE`, end reason `HUMAN_HANDOFF`, recorded without promising a transfer or callback | Compliance and owner approval of opt-out scope, duration, notification and suppression rules, and an approved mechanism for honouring opt-outs, **before operational outbound calling** (CP-08 gate). What a handover may promise: OD-002 |
| **CP00-035** Behaviour requirements | Confirm the BEH set; decide BEH-026 | F006 AC-F006-006 maps BEH-001..013 to engine rules, agent rules and text-simulator checks. BEH-012 (record before speaking) is structural here: the next wording only exists in the tool result | **Decided (Q4-9):** BEH-001..013 are the CP-04 set, English-only simulation. BEH-020..026 and the other real-time voice behaviour decisions move to their later milestones (SPIKE-01, CP-05) |

## 6. As built in Milestone 1 (2 Jan 2027)
Milestone 1 built the internal interface and the tool surface only. **No HTTP operation of §2 exists yet** (Milestone 2), and `openapi.yaml` is unchanged.

| Interface | Built as |
|---|---|
| Compile | `snapshot.compile_workflow(document, sections, profile, program, survey, program_source, profile_source)`; `service.get_or_create_snapshot(session, organisation_id, survey_version, program_version, now)` |
| Start | `service.start_test_run(ctx, survey_version_id, program_version_id, variables, delivery_mode="STEP_BY_STEP", client_request_id=None)` returns the run and whether it was created; `service.start_case_run(ctx, case_id)` with the hold and withdrawal gate |
| Act | `service.dispatch(ctx, run_id, call)` for a tool call; `service.channel_event(ctx, run_id, event)` for silence, time limit, disconnection, a technical failure or the tester ending the run |
| Read | `service.read`, `service.summary`, `service.events`, `service.revisions`, `service.replay` |
| Engine | `Engine(snapshot, facts).start()`, `.apply(state, values, action)`, `.directive(state, values)`, `.summary(state, values)`; `facts_for(input_schema, program_document, variables)` |

Differences from §3, none changing an approved rule:
- **`request_completion`** is refused with `COMPLETION_REQUIREMENTS_OUTSTANDING` whenever it is sent before the ending, and the directive lists what is outstanding; it never returns `TOOL_NOT_PERMITTED`. In a text conversation the engine finishes by itself once the closing is delivered (architecture §15).
- **The start directive** (greeting, purpose, disclosures and the consent question) is returned by the start operation, so nothing is lost between starting and the first reply.
- **Rejected calls** are recorded with their call id and a keyed hash of their arguments; a repeat of the same rejected call returns the same rejection and is not counted again. A call whose shape is invalid has no usable call id and is recorded without one.
- **Problem codes** added to the backend catalogue for the service: `SURVEY_VERSION_UNAVAILABLE`, `SURVEY_NOT_TESTABLE`. They reach the contract with the API in Milestone 2.
- **Delivery mode** is accepted and recorded on a run, and nothing else uses it yet: contexts are Milestone 2.
- **Drafts** cannot be run yet (`SURVEY_NOT_TESTABLE`): testing a draft is part of the Playground (Milestone 3, D4-11).

## 7. As built in Milestone 2 (2 Jan 2027)
The eleven operations of §2 are implemented and are in `openapi.yaml` 0.5.0-proposed with `x-checkpoint: CP-04`. The contract is the authority for members; this section lists where the built API differs from or adds to §2. Nothing changes an approved rule.

| Topic | §2 said | Built |
|---|---|---|
| Reply kinds | ANSWER, TEXT, DECLINE, UNCLEAR, EVENT, CONFIRM | Plus **CORRECTION** (`ref`, `value`): the customer changes an earlier answer. Each turn lists the answers that can be corrected (`answered[]` with an opaque `ref`, the question title and the answer as a label). Verification answers are never listed. CONFIRM is accepted by the schema and answers "nothing is waiting to be confirmed": a text simulation never produces a low-confidence answer |
| A reply that cannot be an answer | Not specified | Not sent to the engine: `200` with `last_reply: {accepted: false, reason}` and the same turn. It does not count as a rejected tool call |
| Repeated and stale turns | Idempotent by `turn_token` | The same reply to a passed turn returns `last_reply.repeated: true` with the current turn. A different reply to a passed turn is `409 STALE_TURN`, and the problem body carries `current` |
| Ending a test | `POST …/end` | Takes an empty JSON object (the platform requires a JSON body on every POST). Ending an ended test changes nothing |
| The turn response | §2.1 | Adds `current_question` (title, mandatory, clarifications left, verification attempt), `answered`, `flow_path` (question titles asked, not asked and current, for marking the path in the flow), `last_reply`, `how_it_ended`, `version_unavailable_during_run`, and `advanced` (requested and used mode, whether it fell back) only when the request carried `advanced`. `survey.operational_use` is `AVAILABLE`, `ON_HOLD`, `WITHDRAWN` or `NOT_PUBLISHED` (a draft) |
| `getSurveyWorkflowSnapshot` | `format=json\|prompt` | Query `view=CANONICAL\|PROVIDER` (default canonical), `format=json\|prompt`, `mode` (default `FULL_WORKFLOW`), `release=BEFORE_VERIFICATION\|VERIFIED`. Canonical: `{view, snapshot_hash, size, snapshot}`. Provider: the provider-safe context of that mode for no customer, as JSON or as the prompt. `format=prompt` always gives the provider-safe form |
| `getConversationTestContext` | `mode`, `format` | Plus `kind=SESSION_START\|UPDATE` and `budget_tokens`. Over budget: `409 CONTEXT_BUDGET_EXCEEDED`; nothing shortened is returned instead |
| `getConversationTestTrace` | Events | Events and `responses` (every revision of every response; a verification answer is never included) |
| Conflict responses | Problem | `ConversationTestProblem`: the problem members plus `current` (for `STALE_TURN`) or the delivery mode, characters, estimated tokens and budget (for `CONTEXT_BUDGET_EXCEEDED`) |
| Program version | Default: the live version that fits | For a draft, the live version of the program it is written against. For a published survey, the one live program version of its market that satisfies the survey's needs; `422` with `/program_version_id: required` when several fit |
| `customer.saved_example_id` | A saved survey-selection example | The `scenario_id` of a test example of the program's live survey-selection rule set. **No operation lists them for the Test tier**: a matter for Milestone 3 planning |
| `DELIVERY_MODE_NOT_SUPPORTED` | A problem code | Declared and never returned: no adapter with capabilities exists before Milestone 4 |
| Token counts | Approximate | Every size carries `approx_tokens` and `token_count_is_estimate: true`. Characters ÷ 4; no tokenizer |
| Draft testing (D4-11) | Allowed | Built in Milestone 2 (§6 said Milestone 3; corrected). A draft with a validation error is `409 SURVEY_NOT_TESTABLE` |

**Access, as enforced by the server and tested.** Test tier operations need `call.test` within the survey's market and the caller's own test. Flow needs `survey.read` within the market. Advanced needs `config.admin`; a holder may open any test of the organisation. The `advanced` member of a start request needs both `call.test` and `config.admin`. Refusals are audited; another person's test, an unknown test and a survey outside scope are all `404`. Every successful response is `Cache-Control: no-store`.

**A matter of role design, for the owner.** The seeded Platform Admin role holds `config.admin` and neither `call.test` nor `survey.read`. A Platform Admin can therefore read the canonical workflow, provider-safe contexts and traces, and cannot start a test or read the business flow; choosing a delivery mode for a test needs a person who also holds a role with `call.test`. No role or permission was changed.

## 8. As built in Milestone 3 (2 Jan 2027; contract `openapi.yaml` 0.6.0-proposed)
The Conversation Playground uses the Milestone 2 operations. What was added is listed here; each addition is read-only or additive, needs no table or schema change, and was approved by the owner on 2 Jan 2027 (the saved-customer list as decision M2-F2; the additive members on request) or is recorded as found during the work.

| Addition | What it is | Why |
|---|---|---|
| `listSurveyTestCustomers` (Test tier) | The saved synthetic customers a tester can choose for a survey version: the test examples of the live survey selection of the program version the survey runs with, filtered to those that fit its customer fields; name, whether survey selection gives it this survey, at most six labelled values. Also the survey's status and the program version, so the page needs no other read to set a test up | Owner decision M2-F2. The one existing store of saved examples; nothing new is stored |
| Preview rule | A value is previewed only when its field is classified `INTERNAL` or `CONFIDENTIAL`, is not compared by a verification question of this survey and is not kept to the backend. Personal fields never | "Do not expose verification reference values or unauthorised customer fields" |
| `transcript` on a test | The conversation so far: each entry says who spoke, the words, the part of the conversation, and for the customer what kind of reply it was. Rebuilt by the engine from the recorded actions of the run (the same replay that proves recovery). A verification answer is only "Checked privately" | A reloaded page must show the conversation without having kept it |
| `progress.steps` on a test | The parts of the conversation in order with a status: done, current, upcoming, not needed, could not be determined, not reached; and a short detail ("Verified", "2 of 4 answered") | Progress in business words, with no identifier |
| `customer` on a test and a summary | The name of the saved example, or "Entered for this test". Never a value | The summary names the synthetic customer scenario |
| `flow_path.could_not_be_decided` | Question titles whose applicability is unresolved, apart from `not_asked` | R4-1 in the flow picture |
| `answered[].control` | The control that fits each earlier answer | A changed answer is picked, not typed |
| `survey.survey_id`, `survey.survey_version_id` | Identifiers for links only (the survey in Survey Studio, its conversation flow). Never displayed | "Return to Survey Studio"; the flow tab |
| `customer.same_as_test_id` on a start | The customer of the caller's own earlier test; read on the server, never returned | Repeat a test without entering anything again |
| Reply kind `ON_FILE` | At a question checked privately: the answer on file (`true`) or a different one (`false`), supplied by the service | Found in the persona review: with a saved example a tester cannot know the verification answer, because it is never shown (Q4-13) |
| `ends_as: NOT_AVAILABLE` on a `GraphEdge` | Marks a route the engine ends as "not a good time" | M2-F4. One rule, `graph.is_unavailability_route`, now used by the compiler and the picture |

Not built in Milestone 3: a screen for `sendTestToolCall` ("send a raw action" of the mockup). The operation exists and is tested; the Playground's advanced area shows recorded actions and does not send raw ones.

**Problem codes:** none added. A survey that cannot be tested is `409 SURVEY_NOT_TESTABLE` from the new operation as from the others.

## 9. As built at the Milestone 3 closure (2 Jan 2027; contract `openapi.yaml` 0.7.0-proposed)
Owner approval: the closure instruction of 2 Jan 2027 confirms the four members added beyond advance approval in §8 (the `ON_FILE` reply, `answered[].control`, the two link identifiers, `ends_as`) and approves, as additive changes: the simulated verification reply, per-answer control metadata, survey link identifiers, routing-picture ending metadata, conversation history, section progress, customer labels and repeating with the same synthetic customer. The members added at the closure are listed in [README.md](README.md) ("CP-04 Milestone 3 closure"). None needs a table, a migration, a permission or an operation.

**Idempotency of a tester's reply, as verified at the closure** (`tests/integration/conversation/test_closure_api.py`; AC-F006-078):

| Situation | What the service does |
|---|---|
| The request never reached the service | Nothing is recorded. The reply sent again is the reply |
| The request was recorded and its response was lost | The same reply with the same turn token returns 200 with `last_reply.repeated: true` and the current conversation. No second event or revision is written |
| The same reply sent several times | As above, every time |
| A different reply to a turn that has passed (another tab) | 409 `STALE_TURN` with `current`; nothing is recorded |
| A channel event ("the conversation is cut off") sent again after it ended the test | 409 (`STALE_TURN` with the ended conversation, or `TEST_ENDED`); nothing is recorded |
| Ending a test twice | 200 both times; the second changes nothing |
| The same start request (same `client_request_id`) | The same test is returned; a second is never created |

The call identifier of a reply is derived from the turn token and the reply itself, so no request identifier is kept by the page and no state machine exists in the browser.

**The flow references.** `ref` of a question is its state alias in the compiled workflow (`s` and three digits); `ref` of a section is the section's alias in the survey. Both are scoped to the survey version, appear in the Flow tier (`survey.read`) and the Test tier (`call.test`) only as opaque members for marking, and are never displayed. The Milestone 2 statement that the business-readable flow carries no alias is amended accordingly: no alias appears in any member a person reads, nor in the text form of the outline.

