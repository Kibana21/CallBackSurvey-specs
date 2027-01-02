# CP-04 Milestone 2 evidence — contexts, delivery modes and the staff API (CP-04D, CP-04E)

| | |
|---|---|
| Date | 2 Jan 2027 |
| Scope | Targeted Milestone 1 closure, then batches CP-04D and CP-04E only. Backend only; no Playground frontend |
| Authority | Owner instruction of 2 Jan 2027 ([decisions record §10](../../reviews/CP-04-owner-decisions.md)) |
| Status | **Milestone 2 implemented; awaiting the owner's review. CP-04 is not accepted. Milestones 3 and 4 and SPIKE-01 are not started.** |
| CP00-001 | Open and unremediated. The second temporary exception (Milestone 1 closure and Milestone 2; local, offline, synthetic only) **expired with the delivery of this package. No exception is in force.** |
| Repositories | Backend on commit `7b8ee5a`, specs on `1a4a997`, frontend on `aed83f0`, all with uncommitted working-tree changes. Nothing was staged, committed or pushed |

Every result below was produced by a run on 2 Jan 2027. **No real model was called or tested. Token figures are estimates (characters ÷ 4); no tokenizer of any model was used.** Where something was not done, it says so.

## 1. Milestone 1 closure record
[M1-closure.md](M1-closure.md). In short:
- **F-1 corrected.** The CP-03 preview reports a section that depends on an unresolved calculated field as "could not be determined", not "does not apply". The engine was not changed.
- **"Not a good time" was wrongly recorded as a refusal** when it came from the opening question's route. Corrected in the compiler, the engine and the preview; no authored configuration was changed.
- **Failed verification** ends with a clearly marked placeholder wording and still discloses nothing.
- **Data-model deviations reviewed**: no material incompatibility.
- **Gates**: backend 781 passed, frontend 184 passed, browser 64 passed.
- **Milestone 1 is recorded as accepted for local synthetic functional use only.**

## 2. Implementation summary
| Deliverable | Where | Notes |
|---|---|---|
| Provider-independent context builder | `modules/conversation/context.py` | One projection of the compiled snapshot. No provider SDK, no network |
| `STEP_BY_STEP`, `FULL_WORKFLOW`, `HYBRID` | `build_context`; `service._delivery` | The mode is read in one place, after the engine has produced its outcome. **One engine, one snapshot, one validation, one persistence** |
| Structured JSON | `conversation-context.v1` | Every generated context validates against the schema |
| Human-readable prompt | `render_prompt` | Exactly the content of the JSON context; customer content set apart as data |
| Business-readable workflow outline | `render_outline`, `render_outline_text` | Titles, sentences and counts. No identifier, JSON or prompt |
| Context size estimation | `measure` | Characters, and estimated tokens labelled as estimates everywhere |
| Explicit context-budget handling | `ContextBudgetExceededError`; start gate in the run service | Never shortened. Refused, or an explicit recorded fallback to step by step |
| Authorised read APIs and staff test APIs | `api/routers/conversation.py` | The eleven approved operations |
| Internal Python integration interface | `modules/conversation/interface.py` | Documented in its docstring; §7 below |
| Existing permission enforcement | `call.test`, `survey.read`, `config.admin` | No new permission, role, administration screen or database role |
| OpenAPI contract amendments | `04-contracts/openapi.yaml` 0.5.0-proposed | Inserted; no earlier operation changed |
| Mode-equivalence tests | `tests/integration/conversation/test_modes.py` | §11 |
| Draft testing (D4-11) | Run service and start operation | Done in this milestone, not deferred |
| Developer command | `callbacksurvey workflow list / show / sizes` | Read-only; local and test environments only |

**Database:** no migration. `0013` is unchanged and is the head. **Dependencies:** none added. **Platform default:** `STEP_BY_STEP`. **Delivery mode:** a technical run setting of the `advanced` member of a start request; no survey, module, style or program schema has such a member (tested).

## 3. Backend and frontend test results
| Gate | Command | Result |
|---|---|---|
| Backend (ruff, format, mypy strict on 251 files, pip-audit, detect-secrets, all tests, migration round trip, `alembic check`) | `make check` | **exit 0; 839 passed, 0 failed** (139 s; the final run, after all documents were written). Log: `CallBackSurvey-backend/.local/cp04-m2-make-check-final.log` |
| Frontend (generated API types, lint, format, typecheck, unit and component tests, dependency allow-list, audit, secret scan) | `pnpm check` | **exit 0; 184 tests in 22 files passed**. Log: `CallBackSurvey-frontend/.local/cp04-m2-pnpm-check.log` |

Tests by module (collected counts; all passed in the final backend run):

| Module | Tests | New in |
|---|---|---|
| `tests/unit/conversation/test_context.py` | 32 | M2 |
| `tests/integration/conversation/test_modes.py` | 18 | M2 |
| `tests/integration/conversation/test_api.py` | 8 | M2 |
| `tests/unit/conversation/test_engine_golden.py` | 19 | M1 (17) and closure (2) |
| `tests/unit/surveys/test_preview_unresolved_calculated.py` | 1 | Closure |
| `tests/unit/conversation/test_preview_parity.py` | 17 | M1, revised at closure |
| Other CP-04 modules (snapshot 34, answers 30, adversarial 13, behaviour 7, runs 7, concurrency 3, stored snapshots 2) | 96 | M1 |
| CP-01, CP-02 and CP-03 tests | 648 | Earlier checkpoints |
| **Total** | **839** | |

**Failures seen during the work, reported as they happened.** Five full backend runs reached the tests in Milestone 2. Three passed (838, 839 and the final 839). One failed a static test on my own new code: a fixture name in the help text of the new command, which the rule against program-specific names in source forbids; fixed. One failed a single existing CP-03 test (`tests/integration/db/test_cp03_schema.py::test_frozen_versions_and_governance_rows_are_immutable`) with a database statement timeout on `TRUNCATE program_versions CASCADE`. That test passed alone immediately afterwards (3 of 3 in its file) and in both later full runs. I did not find the cause. See finding M2-F6.

## 4. Browser regression results
`pnpm e2e` (Playwright, Chromium, the CP-01 to CP-03 journeys), run after the Milestone 2 code and contract were complete: **exit 0; 64 passed, 0 failed (4.3 min); leak scan ok** (6 secret values checked against the portal log, the API log and the browser responses). Log: `CallBackSurvey-frontend/.local/cp04-m2-e2e.log`.

Milestone 2 adds no screen, so there is no new browser journey. The suite is a regression check of the existing portal against the changed backend and contract.

The three local review services on ports 3000, 8001 and 8090 were stopped for the suite and started again afterwards; the API now serves the Milestone 2 code against your development schema. No other process was stopped. Port 8000 was not used. The same suite also passed at the Milestone 1 closure (64 of 64).

## 5. Acceptance-criteria coverage
The full table is in [CP-04-traceability.md §8](../../plans/CP-04-traceability.md). Summary for Milestone 2:

| Criteria (AC-F006-) | Status |
|---|---|
| 002, 027, 028, 029, 030, 044, 063 | Passed |
| 054 | Passed (backend: the standard start request holds only the survey version and the customer) |
| 031, 032 | In part: 14 of the 15 golden scenarios and two further scripts through the service in three modes. S-14 not (its survey exists only in memory) |
| 033 | In part: modes recorded; cannot be set without the advanced permission; no authoring schema has a mode member. The screen part is Milestone 3 |
| 045, 047, 048, 049, 064 | In part: the operations. Their screens are Milestone 3 |
| 051 | In part: no provider SDK or network client. The adapter capability refusal is Milestone 4 |
| 050, 053, 055, 056, 057, 067 | Not started (Milestone 3) |

Nothing here is proposed as accepted; acceptance is yours.

## 6. API contract and example requests and responses
- Contract: [`04-contracts/openapi.yaml`](../../../04-contracts/openapi.yaml), revision 0.5.0-proposed. Eleven operations marked `x-checkpoint: CP-04`. Inventory and problem codes: [`04-contracts/README.md`](../../../04-contracts/README.md). Differences from the planned API: [cp04-api-and-tool-contracts.md §7](../../../04-contracts/cp04-api-and-tool-contracts.md).
- The implemented routes equal the contract's operations, and every response in the API tests (success and error) is validated against the contract's schema for that operation and status.
- **Real example requests and responses**, produced by the API tests against the test schema: [M2-api-examples.md](M2-api-examples.md) (13 exchanges: start, replies, summary, flow, canonical workflow, provider-safe contexts and prompt, trace, a refused tool call, and a 403 without the advanced permission).

The standard start request, in full:
```json
POST /api/v1/conversation-tests
{ "survey_version_id": "…", "customer": { "variables": { … synthetic customer … } } }
```

## 7. Internal Python integration
`callbacksurvey.modules.conversation.interface`. Its module docstring is the guide.

```python
from callbacksurvey.modules.conversation import interface as conversation

# 1. The canonical workflow (internal; never for a model). Compiled once and stored immutably.
stored = await conversation.workflow_snapshot(session, organisation_id, survey_version_id, now=now)
canonical, snapshot_hash = stored.document, stored.snapshot_hash

# 2. Every representation for no particular customer.
docs = conversation.workflow_documents(canonical, input_schema, program_document)
docs["outline"]                                                       # business-readable flow
docs["provider"]["FULL_WORKFLOW"]["before_verification"]["json"]      # provider-safe context
docs["provider"]["HYBRID"]["verified"]["prompt"]                      # readable prompt
docs["provider"]["STEP_BY_STEP"]["verified"]["size"]                  # sizes (estimates)

# 3. A running synthetic conversation. The same calls in every mode.
ctx = conversation.RunContext(session, organisation_id, "STAFF", actor_ref, writer, now, keyring)
run, created = await conversation.start_test_run(
    ctx, survey_version_id, program_version_id, variables, delivery_mode="HYBRID")
run.context                       # the context delivered at the start, in the run's mode
result = await conversation.dispatch(ctx, run.run.id, {
    "tool": "submit_answer", "call_id": "c-0001", "turn_token": "t-0000",
    "args": {"state_id": "s003", "status": "ANSWERED", "value": "AGREED"}})
result["directive"]               # the authoritative next turn: identical in every mode
now_ctx = await conversation.context(ctx, run.run.id, mode="FULL_WORKFLOW")   # read only
text = conversation.render_prompt(now_ctx)
```

**Commands to retrieve the complete workflow of a survey** (from `CallBackSurvey-backend`; read-only, they store nothing and call nothing):

```bash
env -u VIRTUAL_ENV uv run callbacksurvey workflow list            # which surveys exist
make workflow SURVEY=SFU_STANDARD                                  # canonical workflow JSON
make workflow SURVEY=SFU_STANDARD ARGS="--view outline --format prompt"      # business-readable flow
make workflow SURVEY=PSV_ILP_NFTF ARGS="--view provider --mode FULL_WORKFLOW --release before"
make workflow SURVEY=PSV_ILP_NFTF ARGS="--view provider --mode HYBRID --release verified --format prompt"
make workflow SURVEY=PSV_ILP_NFTF ARGS="--view provider --mode STEP_BY_STEP"  # current-state context
make workflow SURVEY=PSV_ILP_NFTF ARGS="--out /tmp/workflow.json"              # to a file
env -u VIRTUAL_ENV uv run callbacksurvey workflow sizes           # size comparison, live surveys
```
These read your development database (schema `callbacksurvey`). I ran `list` and `sizes` against it: the sizes equal those of the generated examples, and the four conversation tables still hold zero rows afterwards. Over HTTP the same documents come from `GET /api/v1/survey-versions/{version_id}/workflow-snapshot` with the advanced permission ([examples 7 to 9](M2-api-examples.md)).

## 8. Generated JSON and readable prompts for the three delivery modes
All under [`M2-examples/`](M2-examples/) (164 files, regenerated by `make examples-cp04`), for **all six synthetic survey fixtures**: `PSV_ILP_NFTF` (the largest), `PSV_DETAILED`, `PSV_GENERAL`, `PSV_ENHANCED`, `SFU_STANDARD`, `SFU_PRIORITY`. Per survey:

| File | What it is |
|---|---|
| `canonical/workflow-snapshot.json` | **Internal canonical workflow.** Never given to a model |
| `outline.json`, `outline.txt` | Business-readable conversation flow |
| `provider/STEP_BY_STEP.<release>.json` and `.prompt.md` | Provider-safe current-state context |
| `provider/FULL_WORKFLOW.<release>.json` and `.prompt.md` | Provider-safe full-workflow context |
| `provider/HYBRID.<release>.json` and `.prompt.md` | Provider-safe hybrid context |

`<release>` is `before_verification` or `verified`. The fixtures are read from the specs exactly as the fixture loader publishes them, so version identifiers in these files are placeholders; content, structure and sizes are those of the published fixtures (the sizes equal what the development database gives).

**Canonical and provider-safe are different documents.** The same question in each (`SFU_STANDARD`):

| | Canonical (internal) | Provider-safe |
|---|---|---|
| Name of the state | `step:service.what_could_improve` | `s012` |
| Condition | `{"any": [{"fact": "answer:service.issue_resolved", …}, {"fact": "answer:service.satisfaction_score", …}]}` | `{"any": [{"fact": "answer:s010", "op": "is_false"}, {"fact": "answer:s011", "op": "lte", "value": 6}]}` |
| Verification comparison, the field it reads, candidate flags, evaluation context | Present | Absent. A verification question carries only `"checked_privately": true` |
| Customer values, reference answers | None (configuration only) | None in the workflow; permitted values only in `released_fields` and the current directive |

The full output represents every structurally possible question, answer type, instruction and conditional transition: tested for every fixture (each question appears with its expected response and all its transitions once released).

## 9. Before-verification and after-verification examples
The same state in the full-workflow context of `SFU_STANDARD`, from the generated files:

Before verification (structure only):
```json
{"id": "s012", "type": "question", "stage": "BODY", "released": false, "mandatory": false,
 "transitions": [{"kind": "DEFAULT", "to": "s013"}, {"kind": "APPLICABILITY_SKIP", "to": "s013"},
                 {"kind": "DECLINE", "to": "s013"}, {"kind": "CLARIFICATION_LIMIT", "to": "s013"}],
 "terminal": false}
```
After verification:
```json
{"id": "s012", "type": "question", "stage": "BODY", "released": true,
 "title": "What could be better", "section_title": "Service satisfaction (synthetic)",
 "mandatory": false,
 "expected_response": {"type": "FREE_TEXT", "statuses": ["ANSWERED", "DECLINED", "UNCLEAR"], "max_length": 500},
 "applicable_if": {"any": [{"fact": "answer:s010", "op": "is_false"}, {"fact": "answer:s011", "op": "lte", "value": 6}]},
 "wording": [{"purpose": "prompt", "mode": "PARAPHRASE", "text": {"en": "What could we have done better?"}}],
 "transitions": [ … ], "terminal": false}
```

Contexts of two running synthetic conversations (`SFU_STANDARD` with customer CU-C, `PSV_ILP_NFTF` with CU-A) are under [`M2-examples/running/`](M2-examples/running/), in the three modes, as JSON and prompt:

| File prefix | Moment |
|---|---|
| `1-session-start-before-verification` | Nothing of the customer; body states withheld |
| `2-at-the-verification-question` | The verification question; still nothing released |
| `3-update-when-verification-passes` | The one release: the 12 withheld states of `SFU_STANDARD` and the permitted fields (Topics, Closed at, Ticket reference) |
| `4-session-start-after-verification` | What a model joining now would be given |
| `5-ordinary-update-after-verification` | A normal turn: 1,678 characters in step by step |
| `6-after-verification-failed` | Release still `BEFORE_VERIFICATION`, no field released, 12 states still withheld, the run ended `IDENTITY_FAILED` |

**Protection verified by tests** (`test_context.py`, `test_api.py`), for every fixture and mode:
- Before verification: no title, wording, option, instruction, example, condition or route label of a state after the gate; no customer value at all.
- After verification passes: only fields at their sharing level; the verification answer, the value on file and the compared field never.
- After verification fails: nothing is released, in any mode or kind of context.
- No canonical state id, section alias, module code, question key, survey or program code, or technical field name in any context, prompt or outline.

## 10. Context size comparison
Generated by the real builder ([sizes.md](M2-examples/sizes.md), [sizes.json](M2-examples/sizes.json)). Characters are exact; **tokens are estimates (characters ÷ 4)**.

| Survey | States | Questions | Canonical (internal) | STEP_BY_STEP | FULL_WORKFLOW before | FULL_WORKFLOW verified | HYBRID before | HYBRID verified | HYBRID prompt verified |
|---|---|---|---|---|---|---|---|---|---|
| PSV_ILP_NFTF | 53 | 19 | 46,551 | 7,578 / ~1,895 | 22,711 / ~5,678 | 35,571 / ~8,893 | 23,654 / ~5,914 | 36,514 / ~9,129 | 19,472 / ~4,868 |
| PSV_DETAILED | 50 | 17 | 43,728 | 7,578 / ~1,895 | 22,096 / ~5,524 | 33,602 / ~8,401 | 23,039 / ~5,760 | 34,545 / ~8,637 | 18,555 / ~4,639 |
| PSV_GENERAL | 47 | 15 | 41,064 | 7,578 / ~1,895 | 21,440 / ~5,360 | 31,654 / ~7,914 | 22,383 / ~5,596 | 32,597 / ~8,150 | 17,537 / ~4,385 |
| PSV_ENHANCED | 47 | 15 | 40,995 | 7,578 / ~1,895 | 21,440 / ~5,360 | 31,654 / ~7,914 | 22,383 / ~5,596 | 32,597 / ~8,150 | 17,537 / ~4,385 |
| SFU_STANDARD | 39 | 8 | 30,692 | 7,502 / ~1,876 | 19,302 / ~4,826 | 24,037 / ~6,010 | 20,224 / ~5,056 | 24,959 / ~6,240 | 13,329 / ~3,333 |
| SFU_PRIORITY | 38 | 8 | 29,915 | 7,502 / ~1,876 | 19,287 / ~4,822 | 23,780 / ~5,945 | 20,209 / ~5,053 | 24,702 / ~6,176 | 13,351 / ~3,338 |

What the figures show:
- The step-by-step session start is about 7,500 characters for every survey: it does not grow with the survey. An ordinary update is about 1,700.
- The largest survey's whole workflow, released, is about 36,500 characters as JSON (an estimated 9,100 tokens) and about 19,500 as the readable prompt.
- The readable prompt is a little over half the size of the JSON for the same content.

## 11. Mode-equivalence evidence
`tests/integration/conversation/test_modes.py`, through the run service and the test schema. Saved output of the run: [M2-mode-equivalence-output.txt](M2-mode-equivalence-output.txt).

Sixteen scripts, each run three times with identical scripted tool calls (once per mode):

| Script | Survey |
|---|---|
| S-01 insurance, several modules, completed | PSV_ILP_NFTF |
| S-02 service follow-up, completed | SFU_STANDARD |
| S-03 conditional modules do not apply | PSV_GENERAL |
| S-04 verification fails | PSV_GENERAL |
| S-05 callback requested; S-06 opt-out; S-07 not a good time at the opening | SFU_STANDARD |
| S-08 a corrected answer | SFU_STANDARD |
| S-09 a mandatory question stays unclear | SFU_STANDARD |
| S-10 an essential question is declined | PSV_GENERAL |
| S-11 stale, replayed and misdirected tool calls, and an early completion request | SFU_STANDARD |
| S-12 applicability cannot be decided (calculated field) | SFU_PRIORITY |
| S-13 completion refused: mandatory unresolved | PSV_GENERAL |
| S-15 a correction makes a mandatory question apply | PSV_GENERAL |
| Silence reported by the channel; a person is asked for | SFU_STANDARD, PSV_GENERAL |

Compared and found **identical in the three modes**, for every script: the sequence of state transitions (from, to, kind); every engine event with its result and code; every response revision (question, number, status, value, applicability, cause, reason); the applicability decisions; the accepted answers; the whole stored run state; the summary (including mandatory outstanding, unresolved and declined); the run status, disposition, end reason, verification status and counters; and **every tool result, including the directive**.

What differs, and is checked against each mode's rule: the contexts delivered. Step by step and hybrid deliver after every accepted action; full workflow delivers the start and exactly one release when verification passes, and nothing when it does not; the requested and used modes are recorded on the run.

Also tested: the initial context; current-state updates; full-workflow and hybrid generation; verification-gated release; failed verification; unknown applicability; corrections; budget exceeded (refused with size and budget; no run created); the explicit fallback (run starts step by step, both modes recorded, `CONTEXT_MODE_FALLBACK` event, the conversation completes); a budget smaller than even the step-by-step context (refused with or without the fallback permission); and that reading a context in any mode changes nothing about the run.

Not claimed: anything about how a real model behaves in any mode.

## 12. Security and authorisation evidence
`tests/integration/conversation/test_api.py::test_tiers_ownership_and_scope_are_enforced_on_the_server` and its neighbours. All passed.

| Attempt | By | Result |
|---|---|---|
| Raw workflow JSON; generated prompt; technical trace; context of a test; raw tool call | Maker, Checker, Operations Officer, Supervisor (no `config.admin`) | `403`, each refusal audited (24 of 24) |
| Choosing a delivery mode, or sending an empty `advanced` member | Maker, Checker, Operations Officer | `403`; no run created |
| Starting or listing tests, reading a test or its summary | Supervisor (`survey.read` only) | `403`. The business flow: `200` |
| Starting a test; reading the business flow; reading a summary | Platform Admin (`config.admin` only) | `403`. Canonical workflow and trace: `200` |
| Another person's test: read, summary, end, reply | A second maker, Checker, Operations Officer | `404` on all twelve attempts, audited; the test is unchanged and is not in their lists |
| A survey outside the caller's market: start, flow, a test of it | A maker of another market | `404` |
| Any operation | An integration client token; no token | `401` or `403` |
| An unknown member in a start request (for example a top-level `delivery_mode`) | Maker | `422`; no run |
| Customer fields | Everyone | The verification answer and the value on file appear in no response of any tier: turn, summary, trace, context, prompt. A field is in a provider-safe context only at its sharing level |

Also verified: every successful response is `Cache-Control: no-store`; the protected reads write audit events (`conversation.run.viewed_protected`, `conversation.snapshot.exported`, `conversation.context.viewed`); request bodies are not logged (the platform's leak scan over logs, responses and audit rows passed in every run); a customer record that fails validation is reported by pointer and code with no value; the operational tables (requests, cases, assignments, case events, outbox, attempts) are unchanged by tests.

## 13. Known limitations, deviations and open findings
**Limitations**
- No real model. Behaviour of a model in any mode is unmeasured; that is SPIKE-01.
- Token counts are estimates.
- Text simulation only, English only, synthetic data only.
- In the two full-workflow modes, a model can see the shape of the survey before verification (counts, types, mandatory flags, connections) and, after verification, the wording of questions that may turn out not to apply. You accepted this for local synthetic experimentation only; it is to be reassessed in SPIKE-01.
- The budget is decided once at the start, against the fully released context. A mode that would fit before verification and not after is refused at the start.
- Each distinct draft content that is tested leaves one immutable snapshot row.
- S-14 was not run through the service in three modes (§5).

**Deviations from the planned API** (all additive; listed in the contracts document §7): a `CORRECTION` reply and the `answered` list; `POST …/end` takes an empty JSON object; the workflow read has `view`, `mode` and `release`; the context read has `kind` and `budget_tokens`; the trace carries the technical responses; `CONFIRM` and `DELIVERY_MODE_NOT_SUPPORTED` are declared and have no use before a voice channel or an adapter exists.

**Open findings**

| # | Finding | Needs |
|---|---|---|
| M2-F1 | **Role design.** The seeded Platform Admin role holds `config.admin` and neither `call.test` nor `survey.read`. A Platform Admin can read workflows, contexts and traces and cannot start a test; using the advanced settings of a test needs a person holding two roles. Nothing was changed | **Your decision before Milestone 3**: leave as is, or grant the role the two permissions |
| M2-F2 | **Listing saved synthetic customers.** A start request accepts a saved example by id, and no approved operation lists them for the Test tier. The Playground's customer picker will need it | **Your decision in Milestone 3 planning** |
| M2-F3 | **The "not a good time" rule is derived** (closure record §2): any route from an opening-section question to the "customer declined" ending is treated as unavailability. An author cannot mark an opening answer as a refusal | Your awareness; an authored ending would be a Survey Studio change |
| M2-F4 | The Survey Studio routing picture still labels that branch "Ended: customer declined" | Milestone 3 (already among its notes) |
| M2-F5 | The seeded description and checkpoint of `call.test` still say browser test attempts, CP-05 | A catalogue update when you decide |
| M2-F6 | One intermittent statement timeout in an existing CP-03 database test (§3). Not reproduced; cause not found. `TRUNCATE … CASCADE` on `program_versions` now reaches the four conversation tables as well, which may make it slower, but I have not shown that this is the cause | Watch; investigate if it recurs |
| M2-F7 | `pnpm check` regenerated `CallBackSurvey-frontend/src/lib/api/schema.d.ts` from the new contract. It is the only frontend file changed, and no screen uses the new types | Your awareness |
| M2-F8 | The hand-written examples in `04-contracts/examples/cp04/` predate the compiler and the builder and differ from real output in details | Replace or remove when convenient |

## 14. Recommended next steps
1. Review this package and the closure record; decide M2-F1 and M2-F2.
2. Decide CP00-001 for further work: no exception is in force.
3. If you authorise Milestone 3 (the Conversation Playground), it builds on these operations and carries the recorded UI notes: "Human assistance requested"; unavailability distinct from refusal; reply controls in reach in long conversations; the standard Conversation flow tab; Harbour; advanced functionality optional.
4. SPIKE-01 remains the gate for provider-dependent decisions, Milestone 4 and CP-04 acceptance. The context sizes and the three modes above are its inputs.
