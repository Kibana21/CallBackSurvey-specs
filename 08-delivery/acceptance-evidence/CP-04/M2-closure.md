# CP-04 Milestone 2 closure record

| | |
|---|---|
| Date | 2 Jan 2027 |
| Authority | Owner instruction of 2 Jan 2027: "I approve Milestone 2 for local synthetic functional use only, subject to the targeted closure items below" ([decisions record §11](../../reviews/CP-04-owner-decisions.md)) |
| Result | **The targeted closure items are complete, the regression gates passed and no material blocker remains. Milestone 2 (CP-04D, CP-04E) is recorded as ACCEPTED FOR LOCAL SYNTHETIC FUNCTIONAL USE ONLY**, as that instruction directs. This is not production, compliance or security approval. **CP-04 is not accepted.** |
| Evidence | [M2-evidence.md](M2-evidence.md) (as delivered), this record, [M3-evidence.md](M3-evidence.md) §9 to §11 for the gates |

## 1. Findings M2-F1 to M2-F8
| # | Decision | What was done | Tests |
|---|---|---|---|
| M2-F1 | Keep the permission separation | No role or grant changed. Advanced testing is done by a new synthetic persona, "Synthetic Technical Tester", holding two existing roles (Platform Admin; Operations Officer, market SG): your choice when asked. A Platform Admin alone still cannot start a test or read a survey | `test_api.py` (tiers); browser journey 6 (the Platform Admin persona is sent to the "no access" page) and 7 |
| M2-F2 | A scoped read-only list of saved synthetic customers | `GET /api/v1/survey-versions/{version_id}/test-customers` (`listSurveyTestCustomers`, `call.test`). The existing test examples of the live survey selection; only those that fit the program version; name, whether survey selection gives this survey, at most six labelled values. Never a personal field, a field a verification question is compared with, a field kept to the backend, or another program's data. No new store, no table | `test_playground_api.py` (two tests: content and what is never exposed; tiers, scope, draft, held and untestable versions) |
| M2-F3 | Accept the derived opening-route rule for local synthetic testing; do not extend it; record the requirement for operational use | Not extended. Requirement recorded in the F006 criteria (under AC-F006-074): explicit authored unavailability and refusal outcomes are required before operational use | — |
| M2-F4 | Correct the display of the derived unavailability branch | The Survey Studio routing picture says "the call ends politely (not a good time)" for that route, lists "Ended: not a good time" apart from "Ended: customer declined to continue", and says "human assistance is requested (no transfer takes place)". The rule is stated once in the backend (`graph.is_unavailability_route`) and used by the compiler and the picture | `test_playground_api.py::test_the_routing_picture_marks_not_a_good_time_apart_from_a_refusal`; the CP-03 browser journey J4 (one expectation updated, §4) |
| M2-F5 | Align the `call.test` description | Migration `0014` (data only, approved when asked): one catalogue row. Specification table, recorded amendment, migration and database are compared by test. `seed_v1` was not edited | `test_matrix_conformance.py` (two tests), `test_access_api.py`, the migration round trip, `test_cp03_static_boundaries.py` (0014 creates, alters and drops nothing) |
| M2-F6 | Investigate the statement timeout if it recurs | **It did not recur** in any of the full backend runs of this work (three complete runs). One run looked stalled and was inspected: it was inside the long three-mode scenarios and finished normally. The cause of the single Milestone 2 occurrence remains unknown. No test was weakened, no check disabled, no timeout raised | — |
| M2-F7 | Acknowledged | — | — |
| M2-F8 | Replace or reconcile the hand-written examples | `make examples-cp04` now writes the eleven files of `04-contracts/examples/cp04/` from the real compiler, context builder and engine. The one-off validation of the planning package is now a test: every example against its schema, every tool-call example against the tool's input schema, the result envelope and the directive definition, and every file against freshly generated output | `tests/unit/conversation/test_contract_examples.py` |

## 2. S-14 mode equivalence
**A finding first.** The exact S-14 survey (a mandatory section that compares an optional customer field without allowing for a missing value) **cannot be run through authored configuration at all**: the platform refuses it as not fit for the program (`SURVEY_NOT_TESTABLE`) before anything is stored. The engine's protection for that case is therefore a second line of defence. The test records the refusal.

It was covered in two ways, both with a draft created through the authoring API in the test schema only (no development fixture or authored configuration read, changed or replaced):

| Test | What runs | Result in the three modes |
|---|---|---|
| `test_s14_unresolved_mandatory_section_is_the_same_in_the_three_modes` | The exact S-14 survey, with the fitness rule set aside **inside this one test** so the engine can be reached through the run service | Identical: transitions, events, revisions, applicability, answers, state, summary, run record and every directive. Ends `INCOMPLETE`, `MANDATORY_UNRESOLVED`; the section is unresolved for missing information |
| `test_s14_as_it_can_be_authored_a_mandatory_section_on_a_calculated_field` | The same situation as an author can create it: a mandatory section that depends on a calculated field the customer's record leaves unresolved. No rule set aside | Identical in the three modes; never completed |

## 3. Context budget through a conversation (recorded, not changed)
`tests/integration/conversation/test_budget_runtime.py`, five tests. Estimated tokens (characters ÷ 4), largest fixture:

| Mode | Figure the start is decided on | At the start | A session start at the end | Largest delivery during the run |
|---|---|---|---|---|
| Step by step | 1,897 | 1,897 | 1,963 | 2,046 |
| Full workflow | 8,893 | 5,678 | 8,936 | 5,678 |
| Hybrid | 9,131 | 5,916 | 9,197 | 6,065 |

What this shows, and the limitations for Milestone 4 and SPIKE-01 ([architecture §17](../../../02-architecture/conversation-execution.md)):
- The budget is decided once, at the start, and does not include the answers accepted later or the customer fields released after verification. **A context can therefore exceed the figure it was admitted on** (step by step did, during the run).
- No delivery of a run is checked against a budget, and no budget is stored on a run.
- **Nothing is ever shortened to fit**: asked for with too small a budget, a context is refused with its size, at any point. Protected instructions, privacy rules and the mandatory workflow structure are complete in every context.
- Customer content is data and is limited to 500 characters per value (rule V-7); a cut value carries no marker. Not reached by the fixtures.
- A corrected answer replaces the earlier value. The verification release is the largest update and lay inside the start figure. Failed verification releases nothing.

## 4. Changes to accepted functionality made by the closure
| Change | Authority |
|---|---|
| Survey Studio routing picture wording (unavailability; human assistance) | M2-F4; your correction 14 recorded at Milestone 1 |
| `e2e/survey-studio.spec.ts`: one expectation, "hand over to a person" became "human assistance is requested" | Follows from the line above |
| `tests/unit/test_cp03_static_boundaries.py`: the migration chain is 0001 to 0014, and 0014 is checked to be data only | Migration 0014 approved |
| `tests/integration/access/test_access_api.py`, `tests/unit/access/test_matrix_conformance.py`: the catalogue is compared as v1 with its recorded amendment | M2-F5 |
| Conversation flow wording from the backend: "Ended: customer declined to continue"; short codes shown as written ("ILP", not "Ilp") | M2-F4; found by eye in the Milestone 3 screen review |

Nothing else of CP-01, CP-02 or CP-03 was changed.

## 5. Statement
No material blocker remained, so work proceeded to Milestone 3. **Milestone 2 is accepted for local synthetic functional use only. CP-04 is not accepted.**
