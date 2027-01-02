# CP-04 Milestone 1 evidence — Conversation Execution Engine and Snapshot Compiler (CP-04B, CP-04C)

| | |
|---|---|
| Date | 2 Jan 2027 |
| Scope | Batches CP-04B and CP-04C only, including migration `0013`. Backend only |
| Authority | Owner instruction of 2 Jan 2027, "Proceed with implementation of CP-04 Milestone 1" ([decisions record §9](../../reviews/CP-04-owner-decisions.md)) |
| Status | **Closed on 2 Jan 2027: accepted for local synthetic functional use only, under the owner's instruction of that day, after the closure activities recorded in [M1-closure.md](M1-closure.md).** The text below is the package as delivered; finding F-1 was corrected and the browser suite was run during closure. CP-04 is not accepted. |
| CP00-001 | Open and unremediated. The temporary exception for Milestone 1 (local, offline, synthetic only) **expired with the delivery of this package. No exception is in force.** |
| Repositories | Backend on commit `7b8ee5a`, specs on `1a4a997`, frontend on `aed83f0`, all with uncommitted working-tree changes. Nothing was staged, committed or pushed |

Everything below that is stated as a result was produced by a run on 2 Jan 2027. Where something was not run, it says so.

## 1. Executive summary
The backend now contains a deterministic, provider-independent conversation engine and a snapshot compiler, with run persistence. A published survey version is compiled into an immutable, hashed workflow snapshot; a run walks that snapshot one question at a time, validates every proposed answer, evaluates conditions with the existing CP-03 condition engine, enforces mandatory questions and the completion check, and records everything append-only with customer content encrypted. No model, provider, network call, telephony or real data is involved; there is no API and no screen yet.

- Backend quality gate `make check`: **exit 0; 778 tests passed, 0 failed** (baseline before the milestone: 648). 130 of them are new.
- Frontend quality gate `pnpm check`: **exit 0; 184 tests passed in 22 files** (no frontend change was made).
- Real snapshots were compiled and stored for **all six** published synthetic surveys, including the largest insurance survey, and compared with the frozen definitions.
- **Browser (Playwright) regression tests were not run** (§5.4).
- One finding needs your decision (F-1, §9): the accepted CP-03 preview and the engine differ on an unresolved calculated field.

## 2. Implementation completed
New package `src/callbacksurvey/modules/conversation/` (backend):

| File | Lines | Content |
|---|---|---|
| `snapshot.py` | 896 | Snapshot compiler: states, opaque aliases, transitions, qualified conditions, wording slots, permitted tools per state, endings, canonical hash (SHA-256 over the RFC 8785 form) |
| `engine.py` | 1,159 | State machine as pure functions: lifecycle, consent gate, verification gate with attempts, applicability (applies / does not apply / could not be decided), routes, mandatory and completion enforcement, clarification limits, corrections with position recomputation, early endings, directive, summary |
| `answers.py` | 81 | Answer validation by expected type, options and limits |
| `tools.py` | 110 | Shape checks for the eight provisional tools |
| `service.py` | 823 | Snapshot storage, test and case start (hold and withdrawal gate), tool dispatch with idempotency and row locking, channel events, encryption, idle expiry, summary, replay |
| `models.py` | 251 | Four tables |

Also new: `modules/surveys/shared.py` (100 lines; rules moved out of the preview so that both use one implementation), `migrations/versions/0013_conversation_runs.py`, `scripts/demo_cp04_m1.py` with `make demo-cp04`, test support `tests/support/cp04.py`, and nine test modules.

Deliverables of the instruction, each with the test that shows it:

| Deliverable | Shown by |
|---|---|
| Snapshot compiler; immutable hashed snapshots | `test_snapshot.py`, `test_snapshots_db.py` |
| Deterministic engine, lifecycle, conditions with the CP-03 engine | `test_engine_golden.py` (S-01..S-15) |
| Answer validation | `test_answers.py` |
| Mandatory and completion enforcement; unknown applicability | `test_engine_golden.py` (S-09, S-12, S-13), `test_runs.py` |
| Provisional tool dispatcher; misbehaving agents | `test_engine_adversarial.py` |
| Persistence, encryption, append-only revisions, corrections | `test_runs.py` |
| Idempotency and concurrency | `test_runs.py`, `test_concurrency.py` |
| Version pinning; hold and withdrawal start gate | `test_runs.py`, `test_concurrency.py`, `test_snapshots_db.py` |
| Event replay and recovery | `test_runs.py` |
| CP-03 preview parity | `test_preview_parity.py` |

Not built, as instructed: context builder and delivery modes, HTTP API, Playground, adapter interface, typed-text interpretation, any provider integration.

## 3. Database changes
One migration, `0013_conversation_runs` (down revision `0012`), additive only:

| Table | Purpose | Protection |
|---|---|---|
| `conversation_workflow_snapshots` | One compiled snapshot per survey version and program version, with its hash | Append-only triggers: UPDATE, DELETE and TRUNCATE refused |
| `survey_runs` | One run: pinned versions, snapshot, status, disposition, end reason, verification status, encrypted customer content | Row-locked on every call |
| `survey_run_events` | Gapless ordered trace of a run | Append-only triggers |
| `response_revisions` | Every answer and every change of an answer | Append-only triggers |

- Test schema `callbacksurvey_test`: applied with `make migrate-test`; the existing migration round-trip test (downgrade to base, upgrade to head, `alembic check`) passes inside `make check`.
- Development schema `callbacksurvey`: applied forward-only with `make migrate`. `alembic current` = `0013 (head)`; `alembic check` = "No new upgrade operations detected". Row counts of all 36 existing tables were recorded before and compared after: **none changed**. The four new tables have zero rows. The development API on port 8001 answered `/health/ready` with 200 afterwards.
- No new database, role, schema or credential. Differences between the built tables and the approved design are listed in [cp04-data-model.md §12](../../../03-data/cp04-data-model.md).

## 4. Components reused
- Condition engine `modules/conditions/engine.py` (three-valued) for every condition: no second condition engine.
- Graph compiler `modules/surveys/graphs.py`: the snapshot's states are the CP-03 graph nodes; the compiler refuses a survey whose stored graph differs.
- Linter helpers for qualified conditions and field exposure; program derived-field evaluation.
- Survey lifecycle availability and `assignment.may_start_call` for the start gate.
- Envelope encryption of ADR-018 (existing key-encryption key; two helpers added to `core/crypto.py`).
- Audit writer, problem-code catalogue, guarded test-database cleanup, Alembic conventions.
- No new runtime dependency, framework, service or infrastructure.

## 5. Actual test results
### 5.1 Baseline, before any change
`make check` → 647 passed, 1 failed. The failure (`tests/unit/access/test_matrix_conformance.py::test_catalogue_and_sod_match_specs`) was caused by my own planning edit to `access-control-model.md` (the checkpoint column of `call.test`). I restored that column; `tests/unit/access` then passed 39 of 39. The true baseline is the 648 of CP-03.

### 5.2 Final backend gate
`make check` (ruff, ruff format, mypy strict, pip-audit, detect-secrets, all tests) → **exit 0; 778 passed in 94 s**; mypy "no issues found in 240 source files"; leak scan ok. Log: `CallBackSurvey-backend/.local/cp04-m1-make-check-final.log`.

| New test module | Tests | Result |
|---|---|---|
| `tests/unit/conversation/test_snapshot.py` | 34 | passed |
| `tests/unit/conversation/test_answers.py` | 30 | passed |
| `tests/unit/conversation/test_engine_golden.py` | 17 | passed |
| `tests/unit/conversation/test_engine_adversarial.py` | 13 | passed |
| `tests/unit/conversation/test_preview_parity.py` | 17 | passed |
| `tests/unit/conversation/test_behaviour.py` | 7 | passed |
| `tests/integration/conversation/test_runs.py` | 7 | passed |
| `tests/integration/conversation/test_concurrency.py` | 3 | passed |
| `tests/integration/conversation/test_snapshots_db.py` | 2 | passed |
| **New** | **130** | |
| Existing CP-01, CP-02, CP-03 tests (two of them edited, §11) | 648 | passed |

### 5.3 Frontend gate
`pnpm check` (API types, lint, format, typecheck, unit and component tests, dependency allow-list, audit, secret scan) → **exit 0; 184 tests in 22 files passed**. Log: `CallBackSurvey-frontend/.local/cp04-m1-pnpm-check.log`.

### 5.4 Not run
- **Browser regression tests (`pnpm e2e`) were not run.** They start their own servers on ports 3000, 8001 and 8090 and refuse to reuse running ones; those ports are held by the services started earlier for your review, which I did not stop. Milestone 1 changes no frontend file and no existing API operation.
- Contract tests ran as part of `make check`; they cover no CP-04 operation because none exists.
- Performance was not measured.

## 6. Demonstration instructions
From `CallBackSurvey-backend`:

1. `make demo-cp04` — four synthetic conversations through the real compiler and engine, in memory (no database). Saved output: [M1-demonstration-output.txt](M1-demonstration-output.txt).
2. `env -u VIRTUAL_ENV uv run pytest tests/integration/conversation/test_runs.py -s -k insurance` — the insurance conversation and the refused completion through the run service and the test schema.
3. `env -u VIRTUAL_ENV uv run pytest tests/integration/conversation/test_snapshots_db.py -s` — snapshots of all six published fixtures.

What the demonstration shows:

| # | Conversation | Result |
|---|---|---|
| 1 | Insurance, `PSV_ILP_NFTF`, customer CU-A | 16 questions asked; verification passed on the first attempt; 2 questions not needed, 1 could not be decided (optional); ended `COMPLETE` / `COMPLETED` |
| 2 | Non-insurance, `SFU_STANDARD`, customer CU-C | Satisfaction score corrected from 7 to 4; the follow-up question that now applies is asked; both revisions kept; ended `COMPLETE` / `COMPLETED` |
| 3 | Negative, `PSV_GENERAL` | The customer declines the question that decides whether a mandatory question applies. An early completion request is refused with `COMPLETION_REQUIREMENTS_OUTSTANDING`; the run ends `INCOMPLETE` / `MANDATORY_UNRESOLVED` with verification still `PASSED` |
| 4 | Negative, `PSV_GENERAL`, customer CU-B | Wrong name given; verification fails; nothing about the purchase is said |

Each shows the questions asked, accepted answers, conditional transitions, skipped questions, unresolved applicability, revisions, verification result, completion decision and disposition.

## 7. Representative generated workflow JSON
Two complete compiled documents, produced by the real compiler:
- [snapshots/workflow-snapshot.PSV_ILP_NFTF.compiled.json](snapshots/workflow-snapshot.PSV_ILP_NFTF.compiled.json) (53 states, 97 transitions)
- [snapshots/workflow-snapshot.SFU_STANDARD.compiled.json](snapshots/workflow-snapshot.SFU_STANDARD.compiled.json) (39 states, 52 transitions)

These two files were compiled from the fixture files in the specs, so their version identifiers are test placeholders. The snapshots stored in the test schema from the published fixtures were measured by `test_snapshots_db.py`:

| Survey (version) | States | Questions | Mandatory | Transitions | Bytes |
|---|---|---|---|---|---|
| PSV_ILP_NFTF (2), the largest | 53 | 19 | 6 | 97 | 46,344 |
| PSV_DETAILED (1) | 50 | 17 | 6 | 89 | 43,540 |
| PSV_GENERAL (2) | 47 | 15 | 5 | 80 | 40,876 |
| PSV_ENHANCED (1) | 47 | 15 | 5 | 80 | 40,807 |
| SFU_STANDARD (1) | 39 | 8 | 2 | 52 | 30,504 |
| SFU_PRIORITY (1) | 38 | 8 | 2 | 51 | 29,727 |

For each, the test checks that the snapshot names the pinned survey version and definition hash, every pinned module version and content hash, that its questions and routes are those of the frozen definition, and that it is unchanged after a newer survey version is published.

One state, abridged (a mandatory question that applies only if an earlier answer is yes):

```json
{
  "id": "step:replacement.downsides_explained",
  "alias": "s022",
  "type": "question",
  "visibility": "AFTER_VERIFICATION",
  "section": "replacement",
  "mandatory": true,
  "applicable_if": {"fact": "answer:replacement.replaced_existing", "op": "is_true"},
  "expected_response": {"type": "SINGLE_CHOICE", "statuses": ["ANSWERED", "DECLINED", "UNCLEAR"],
    "options": [{"value": "IN_WRITING"}, {"value": "VERBALLY"}, {"value": "NOT_EXPLAINED"}]},
  "clarification": {"max": 1},
  "on_decline": "HANDOFF",
  "transitions": [
    {"kind": "DEFAULT", "to": "step:replacement.documents_received"},
    {"kind": "APPLICABILITY_SKIP", "to": "step:replacement.documents_received"},
    {"kind": "DECLINE", "to": "end:HANDOFF"},
    {"kind": "CLARIFICATION_LIMIT", "to": "step:replacement.documents_received"}
  ]
}
```

## 8. Known limitations
- No API, no Playground, no context for a model, no delivery modes (recorded on a run, used by nothing), no adapter. Tests drive the engine with the actions an agent would send.
- A draft cannot be run yet; only published, testable versions.
- Case runs (`ATTEMPT`) are built and tested through the service with synthetic cases; nothing in the application starts one.
- English only. How a model would phrase anything is untested, because no model exists here.
- Evidence status on a run is limited to the two simulation values.
- The engine and compiler are larger than the plan estimated (§2).
- The S-14 fixture is built in memory by its test and written to no database, which is narrower than the permission you gave.

## 9. Open findings
| # | Finding | Needs |
|---|---|---|
| F-1 | **Preview and unresolved calculated field.** The accepted CP-03 preview treats an unresolved calculated field as if it had a value and reports a dependent section as "does not apply". The engine records "could not be decided", as the approved rule requires. The engine was not weakened and the preview was not changed; the parity test asserts the difference (case s12). This is a second difference, beyond the one you approved | **Your decision:** correct the preview (my recommendation; a small named change to accepted CP-03 functionality) or accept the difference |
| F-2 | `request_completion` before the ending is always refused with `COMPLETION_REQUIREMENTS_OUTSTANDING`, never `TOOL_NOT_PERMITTED`, because in a text conversation the engine finishes by itself at the closing | Your awareness; documented in the contracts §6 |
| F-3 | A question interrupted by a correction is asked again afterwards, so its wording is delivered twice | Your awareness |
| F-4 | Failed verification ends without any spoken explanation: the fixtures have no "could not verify" wording (known gap GAP-5) | Wording in a later milestone |
| F-5 | Problem codes `SURVEY_VERSION_UNAVAILABLE` and `SURVEY_NOT_TESTABLE` exist in the backend and not yet in `openapi.yaml` | Milestone 2 |
| F-6 | The built tables differ from the approved data model in the additive ways listed in cp04-data-model.md §12 (no nonce column, extra columns, one extra event type) | Your review |
| F-7 | Browser regression tests were not run (§5.4) | Run them when the review services are stopped |

## 10. Acceptance criteria covered
Criteria named by the executed Milestone 1 test modules, all passing. Several are covered only for the engine or storage part; the API, context and screen parts belong to later milestones.

AC-F006-001, 003, 004, 005, 006 (engine-enforced part), 007, 008, 009, 010–019, 020–026, 029, 034–043, 046, 051 (static part), 052 (parity part), 058–062, 063 (canonical side and directive part), 065, 066, 068, 069 (engine and stored data).

**Not claimed:** every other F006 criterion, including those for the context builder and delivery modes, the API, authorisation tiers, the Playground and its usability measures, accessibility, and anything depending on a model. No criterion is proposed as accepted by this package.

## 11. Changes affecting previously accepted checkpoints
| Change | Why |
|---|---|
| `modules/surveys/model.py`: `HANDLER_DISPOSITIONS` human handover and time limit now `INCOMPLETE` | Your approved correction (Q4-3; decisions §9 M1-2). End reasons stay separate |
| `tests/unit/surveys/test_linter.py` | Asserts the two corrected values |
| `tests/unit/test_cp03_static_boundaries.py` | Migration chain is now 0001 to 0013 |
| `modules/surveys/preview.py` | Five helper functions moved to `shared.py` and imported under their old names. Behaviour unchanged; all CP-03 survey tests pass |
| `core/crypto.py`, `core/errors.py`, `modules/audit/actions.py`, `core/testdb_ops.py`, `models.py`, `Makefile` | Additions only: data-key helpers, two problem titles, two audit actions, the new tables in the guarded test cleanup, model registration, `demo-cp04` |
| Specs `access-control-model.md` | My planning edit to the `call.test` checkpoint column was reverted (§5.1) |
| Specs `workflow-snapshot.v1.schema.json` | Optional `fallback` text on a wording slot |

No Survey Studio authoring functionality was changed other than the disposition correction. No user-authored configuration or development fixture was touched.

## 12. Recommended next steps
1. Review this package and decide F-1.
2. Decide CP00-001 for any further work: the Milestone 1 exception has expired.
3. If you authorise Milestone 2: context builder with the three delivery modes, the API with the three access tiers, and the contract additions (F-5).
4. Run the browser regression suite once the review services on ports 3000, 8001 and 8090 can be stopped.

UI notes for Milestone 3 are recorded in the plan and in `journeys.md` ("Human assistance requested"; unavailability distinct from refusal; reply controls in reach; standard Conversation flow tab; Harbour; advanced functionality optional).
