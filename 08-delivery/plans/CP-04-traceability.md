# CP-04 traceability

Revision 0.4.0, 2 Jan 2027: §11 added, the owner's Milestone 3 acceptance instruction traced section by section (a specification exercise: no criterion was executed or re-executed for it; §9 and §10, added at the Milestone 2 and 3 closures, are unchanged). Revision 0.3.0, 2 Jan 2027: §8 added, the executed status after Milestones 1 and 2. In §1 to §7 the Status column still reads "Planned" as generated at planning; **§8 is the record of what has been run.** Revision 0.2.0, 2 Jan 2027 (owner decisions of 2 Jan 2027; criteria 058..069 added). Generated from the F006 files and checked by script (69 criteria, 69 scenarios). Merged into [traceability-matrix.md](../traceability-matrix.md) as criteria are executed.

## 1. Functional requirements → criteria → scenarios

| Business requirement | Requirement | Summary | Acceptance criteria (AC-F006-) | Test scenarios (TC-F006-) | Status |
|---|---|---|---|---|---|
| BR-005, BR-010 | FR-CON-001 | Backend owns state, gates and completion | 001 | 001 | Planned |
| BR-005, BR-010 | FR-CON-002 | Compiled, safe, hashed instructions | 002 | 002 | Planned |
| BR-005, BR-010 | FR-CON-003 | Validated tool requests; revisions; atomicity | 003, 060 | 003, 060 | Planned |
| BR-005, BR-010 | FR-CON-004 | Bounded handling of refusals, unclear answers and early endings | 004 | 004 | Planned |
| BR-005, BR-010 | FR-CON-005 | Completion gate | 005, 059, 065, 066 | 005, 059, 065, 066 | Planned |
| BR-005 | FR-CON-006 | Behaviour requirements BEH-001..013 | 006 | 006 | Planned |
| BR-005, BR-010 | FR-CON-007 | Pinned execution and start gate | 007, 008, 009, 068 | 007, 008, 009, 068 | Planned |
| BR-005, BR-010 | FR-CON-008 | One coherent conversation and standard endings (resolves CP00-008 in part) | 010, 011, 012, 013, 014, 015 | 010, 011, 012, 013, 014, 015 | Planned |
| BR-005, BR-010 | FR-CON-009 | Answers and unknowns | 016, 017, 018, 019, 058, 059 | 016, 017, 018, 019, 058, 059 | Planned |
| BR-005, BR-010 | FR-CON-010 | Workflow snapshot | 020, 021, 022, 023, 024, 025, 062 | 020, 021, 022, 023, 024, 025, 062 | Planned |
| BR-005, BR-010 | FR-CON-011 | Provider-safe context | 026, 027, 028, 029, 063, 069 | 026, 027, 028, 029, 063, 069 | Planned |
| BR-005, BR-010 | FR-CON-012 | Three delivery modes, one engine | 030, 031, 032, 033 | 030, 031, 032, 033 | Planned |
| BR-005, BR-010 | FR-CON-013 | Run record | 034, 035, 036, 037, 038, 039, 060, 065, 066, 069 | 034, 035, 036, 037, 038, 039, 060, 065, 066, 069 | Planned |
| BR-005, BR-010 | FR-CON-014 | Tool interface (resolves CP00-030) | 040, 041, 042, 043, 044, 061 | 040, 041, 042, 043, 044, 061 | Planned |
| BR-005, BR-010 | FR-CON-015 | Conversation Playground | 044, 045, 046, 047, 048, 049, 050, 064, 068 | 044, 045, 046, 047, 048, 049, 050, 064, 068 | Planned |
| BR-005, BR-010 | FR-CON-016 | No provider dependency | 051, 052 | 051, 052 | Planned |
| BR-005, BR-010 | FR-CON-017 | Business-user simplicity (owner requirement, 1 Jan 2027, mandatory) | 053, 054, 055, 056, 057, 067 | 053, 054, 055, 056, 057, 067 | Planned |

## 2. CP-04 acceptance gate ([CP-04.md](../checkpoints/CP-04.md))

| Gate item | Criteria |
|---|---|
| State skipping, late/repeated tool calls and identity/disclosure bypass denied | AC-F006-001, 003, 011, 041, 042, 043, 061 |
| Response correction revision, validated conditional routing and trace | AC-F006-003, 017, 022, 023, 034, 035, 060 |
| Synthetic refusal/noise/unverifiable/clarification path not PASS | AC-F006-004, 005, 019, 038, 066 |
| Unknown applicability never represented as covered | AC-F006-017, 058, 059 |
| Nothing protected, including metadata, reaches a model before verification | AC-F006-027, 028, 063, 069 |
| Business-user simplicity | AC-F006-053..057, 064, 067 |
| SPIKE-01 report approved and applied | Milestone 4 (no criterion number; gate) |

## 3. Owner decisions of 2 Jan 2027 → criteria

| Decision or refinement | Criteria | Scenarios |
|---|---|---|
| P4-1 option A (sequence) | — (roadmap and checkpoint files) | — |
| D4-05 as refined, R4-7 (three access tiers; conversation flow for makers and checkers; reply controls in reach) | AC-F006-044, 048, 057, 064, 067 | — |
| D4-06, R4-2 (withheld content; metadata; opaque aliases; masking in advanced views) | AC-F006-028, 063, 069 | S-01, S-04 |
| D4-07 (step by step default; mode is runtime) | AC-F006-033, 054 | — |
| D4-09, R4-3 (corrections) | AC-F006-003, 060 | S-08, S-15 |
| D4-11 (testable drafts) | AC-F006-045 | — |
| Q4-2 (opt-out) | AC-F006-013 | S-06 |
| Q4-3 (handover, time limit) | AC-F006-014 | S-11 |
| Q4-4 (verification independent; completed versus declined versus outcome) | AC-F006-005, 019, 066 | S-09, S-10 |
| Q4-5 (testing held or withdrawn versions) | AC-F006-008, 068 | — |
| Q4-6 (customer unavailable) | AC-F006-015 | S-11 |
| Q4-7 (hold during a conversation; synthetic behaviour only) | AC-F006-009 | — |
| Q4-8, R4-4 (eight provisional tools; idempotency) | AC-F006-040..043, 061 | adversarial set |
| Q4-9 (BEH-001..013, English only) | AC-F006-006 | — |
| Q4-10 (no carry-over), Q4-11 (no mandatory approval step), Q4-12 (retention) | AC-F006-056; data model §8 | — |
| Q4-13 (verification answers private) | AC-F006-069 | S-01, S-04 |
| R4-1 (unknown applicability and completion) | AC-F006-017, 058, 059 | S-12, S-13, S-14 |
| R4-5 (simulation evidence) | AC-F006-065 | S-01 |
| R4-6 (real snapshots for every fixture) | AC-F006-062 | — |

## 4. Pre-start findings

| Finding | Status | Still needs |
|---|---|---|
| CP00-001 prototype credential | Open and unremediated. Not addressed by design | Owner: remediation confirmed or a new explicit exception. **Blocks M1** |
| CP00-008 handoff and opt-out | Decided for CP-04 (Q4-2, Q4-3); FR-CON-008; AC-F006-013, 014 | Opt-out mechanism before operational outbound calling (CP-08); handover wording (OD-002) |
| CP00-011 SPIKE-01 | Sequence decided (P4-1 option A); [proposal](../reviews/SPIKE-01-focused-proposal.md) approved in principle | Spike execution and approved report before M4 |
| CP00-030 tool schemas, error codes, idempotency | Approved provisionally (Q4-8); FR-CON-014; AC-F006-040..043, 061 | Final after the spike (M4) |
| CP00-035 BEH confirmations | Decided (Q4-9); FR-CON-006; AC-F006-006 | BEH-020..026 with SPIKE-01 and CP-05 |

## 5. Behaviour requirements

| BEH | Where enforced in CP-04 | Criterion |
|---|---|---|
| 001 tone, 002 opening, 003 language | Agent instructions and opening states of the snapshot (content); English only | AC-F006-006, 010 |
| 004 one question at a time, in order | One question per directive; backend order | AC-F006-001, 006 |
| 005 never reveal expected value | V-3; `checked_privately` | AC-F006-002, 027, 069 |
| 006 acknowledgement and bounded follow-up; 013 confirm low confidence | Clarification counter; confirmation | AC-F006-019 |
| 007 remedial explanation; 010 closing | Authored wording only (gap GAP-7 for remedial timing) | AC-F006-006 |
| 008 declined recorded distinctly | Answer status `DECLINED`, no forced flag | AC-F006-018, 066 |
| 009 no repetition; filler is not an answer | Directive content; `FILLER` consumes no clarification; corrections repeat nothing | AC-F006-006, 019, 060 |
| 011 never mention tools or scoring | Platform rule; no tool name in directive text | AC-F006-006 |
| 012 record before speaking | The next wording exists only in the tool result | AC-F006-006 |
| 020..026 voice runtime | Not CP-04 | SPIKE-01, CP-05 |

## 6. Owner's CP-04 direction → where it is answered

| Section of the direction | Document |
|---|---|
| 3 Primary objective; 5 Deterministic engine | [conversation-execution.md](../../02-architecture/conversation-execution.md) §1, §3, §4 |
| 4 Preserve the survey model | conversation-execution.md §2, §11; AC-F006-007, 010, 056 |
| 6, 7 Snapshot compiler and structure | [conversation-snapshot-compiler.md](../../02-architecture/conversation-snapshot-compiler.md) §3, §4, §9; [schema](../../04-contracts/conversation-schemas/workflow-snapshot.v1.schema.json); [example](../../04-contracts/examples/cp04/workflow-snapshot.SFU_STANDARD.example.json) |
| 8 Three delivery modes | compiler §5; AC-F006-031..033 |
| 9 Workflow access channel | compiler §8; contracts §2.4, §2.5, §4 |
| 10 Snapshot security and versioning | compiler §2, §3, §6, §7; AC-F006-020, 025..030, 063 |
| 11 Run and persistence | [cp04-data-model.md](../../03-data/cp04-data-model.md) |
| 12 Lifecycle and guardrails | conversation-execution.md §5, §8; data §5; AC-F006-008, 009, 038, 068 |
| 13 Tool interface | [contracts](../../04-contracts/cp04-api-and-tool-contracts.md) §3, §5 |
| 14, 15 Playground and UI/UX | plan §6; [mockups](../../06-ui-ux/mockups/cp-04/index.html); AC-F006-045..050, 064, 067 |
| 16 Testing without a model | [test-scenarios.md](../../05-features/F006-conversation-engine/test-scenarios.md); [scenarios](../../09-testing/golden-datasets/cp04-conversation-scenarios.md) |
| 17 Future real-time integration | conversation-execution.md §9; [SPIKE-01 proposal](../reviews/SPIKE-01-focused-proposal.md) |
| 18 Delivery sequence | plan §4; [decisions record](../reviews/CP-04-owner-decisions.md) §2 |
| 20 Pragmatism | conversation-execution.md §3, §13; plan §8 |
| Additional requirement: business-user simplicity | FR-CON-017; AC-F006-053..057, 064, 067; conversation-execution.md §14; [journeys.md](../../06-ui-ux/mockups/cp-04/journeys.md) |

## 7. Testing strategy groups → scenarios

| Group | Test scenarios (TC-F006-) |
|---|---|
| A Unit | 002, 016, 017, 020..024, 026, 028, 030, 037, 040, 058, 062, 063 |
| B Deterministic simulation | 003, 006, 018, 019, 041, 060, 061 |
| C Golden scenarios S-01..S-15 | 001, 004, 010..015, 017, 027, 058, 059, 060, 065, 066 |
| D Adversarial | 001, 005, 011, 013, 029, 042, 043, 061, 063 |
| E Snapshot compiler | 020..026, 028, 030, 062, 063 |
| F Mode equivalence | 031, 032, 033, 059 |
| G API and persistence | 007..009, 025, 034..039, 044, 046, 061, 064, 065, 068, 069 |
| H Browser | 045, 047..050, 053..057, 064, 067, 068, 069 |

## 8. Golden scenarios and existing system tests

| Existing id | CP-04 scenario | Test |
|---|---|---|
| G001 all answers positive | S-01, S-02 (run status only; the outcome is CP-06) | TC-F006-005, 010 |
| G004 incorrect identity or refusal | S-04, S-11 | TC-F006-011, 015 |
| G005 refuses all questions | S-10 | TC-F006-005, 066 |
| G006 unclear, filler, noise | S-09 | TC-F006-019 |
| G007 corrects a previous answer | S-08, S-15 | TC-F006-003, 060 |
| G008 switches language | S-11 (unsupported language) | TC-F006-015 |
| G012, G013, G014 | As mapped in traceability-matrix.md to TC-F006-001..005 | unchanged identifiers |
| ST-004 state guard / prompt injection | Adversarial set | TC-F006-001, 002, 029 |

## 8. Executed status after Milestones 1 and 2 (2 Jan 2027)
From the test modules actually run in the final backend gate of Milestone 2 (`make check`, exit 0, 839 tests) and the frontend and browser gates. "In part" names the part that exists; the rest belongs to the milestone shown. No criterion is proposed as accepted here: acceptance is the owner's.

Test modules: **U** = `tests/unit/conversation/`, **I** = `tests/integration/conversation/`.

| Criteria (AC-F006-) | Executed by | Status |
|---|---|---|
| 001, 004, 005, 010–015, 017–019, 058–060, 065, 066 | U `test_engine_golden.py` (S-01..S-15), U `test_engine_adversarial.py` | Passed |
| 002 | U `test_context.py`, I `test_modes.py` (context hash recorded per delivery) | Passed |
| 003, 007–009, 034, 035, 037–039, 041, 046, 068 | I `test_runs.py`, I `test_concurrency.py`, I `test_api.py` (046) | Passed |
| 006 | U `test_behaviour.py`, U `test_context.py` | In part: what the engine and the context enforce. How a model phrases anything is not testable before a model exists |
| 016 | U `test_answers.py` | Passed |
| 020–026, 062 | U `test_snapshot.py`, I `test_snapshots_db.py` | Passed |
| 027, 028, 063, 069 | U `test_context.py`, U `test_engine_adversarial.py`, I `test_api.py`, I `test_runs.py` | Passed |
| 029 | U `test_engine_adversarial.py`, U `test_context.py` | Passed |
| 030 | U `test_context.py`, I `test_modes.py`, I `test_api.py` | Passed |
| 031, 032 | I `test_modes.py` | In part: S-01..S-13 and S-15 and two further scripts run in the three modes through the run service with identical results. S-14 uses a survey that exists only in memory and was not run through the service in three modes |
| 033 | I `test_modes.py`, I `test_api.py` | In part: requested and used mode recorded; the mode cannot be set without the advanced permission; no authoring schema has a mode member. "No authoring screen shows one" is Milestone 3 |
| 036, 061 | I `test_concurrency.py`, I `test_runs.py`, I `test_api.py` | Passed |
| 040, 042, 043 | U `test_engine_adversarial.py` | Passed |
| 044 | I `test_api.py` (tiers, ownership, scope, integration clients, audited refusals) | Passed |
| 045 | I `test_api.py` | In part: every kind of reply goes through the dispatcher by the API. The tester's journey in a browser and the static check of the frontend are Milestone 3 |
| 047 | I `test_api.py` | In part: the summary operation. Its screen is Milestone 3 |
| 048, 049 | I `test_api.py` | In part: the advanced reads (canonical JSON, provider-safe contexts in three modes, prompts, sizes, trace, technical responses, raw tool calls). Their views, copy and export are Milestone 3 |
| 051 | U `test_behaviour.py` (no provider SDK, no network client in the package); the dependency allow-list check of `make check` | In part: the adapter capability refusal (`DELIVERY_MODE_NOT_SUPPORTED`) is Milestone 4 |
| 052 | `make check`, `pnpm check`, `pnpm e2e` all green; U `test_preview_parity.py` | Passed |
| 054 | I `test_api.py` (the standard start request holds only the survey version and the customer) | Passed (backend) |
| 064 | U `test_context.py`, I `test_api.py` (the flow operation for `survey.read`, titles and sentences only) | In part: the screen is Milestone 3 |
| 050, 053, 055, 056, 057, 067 | — | Not started: Playground screens (Milestone 3) |

## 9. Executed status after the Milestone 2 closure and Milestone 3 (2 Jan 2027)
From the final gates of Milestone 3 (figures in [M3-evidence.md](../acceptance-evidence/CP-04/M3-evidence.md) §9 to §11). This section replaces the "In part" rows of §8 where the missing part was the screen or S-14. **B** = the browser suite `e2e/m3/u-playground.spec.ts` against the real backend and engine; **F** = frontend unit tests. No criterion is proposed as accepted: acceptance is the owner's.

| Criteria (AC-F006-) | Executed by | Status |
|---|---|---|
| 031, 032 | I `test_modes.py`: S-01..S-13, S-15, and now S-14 twice (the exact survey, which the platform refuses as not fit for the program, with that rule set aside inside the test; and the authorable form on a calculated field) | Passed in the three modes. Recorded finding: the exact S-14 survey cannot be run through authored configuration |
| 030 | As §8, plus I `test_budget_runtime.py` (behaviour through a whole conversation) | Passed as specified. Limitations recorded in architecture §17 |
| 033 | As §8, plus B (no delivery-mode word on a standard screen; the choice exists only in the closed advanced options of an authorised tester) | Passed |
| 045 | B (start, replies with the control that fits, a conditional section, a route, callback, opt-out, a fresh test), F static check (no rule in the browser) | Passed |
| 047 | B (summary after completion, failed verification, outstanding mandatory, declined, callback, human assistance, not needed, could not be determined) | Passed |
| 048 | B (generated prompt and JSON in three modes, canonical JSON, copy, save as file, size with an estimate label, delivery mode chosen for a test; absent for a maker) | Passed. Not built: a screen to send a raw tool call |
| 049 | B (technical responses; execution trace with the rejected-actions filter) | Passed |
| 050 | `pnpm check` (design-system tests), B (axe serious/critical 0, zero CSP violations, captures at 1280, 1440, 1920, 1024 and 390 px) | Passed. Captures inspected by eye: the set named in the evidence §16 |
| 053 | B, measured: 3 primary actions from the Playground; 2 from a survey in Survey Studio | Passed |
| 054, 055 | I `test_api.py`; B (no JSON or prompt is typed anywhere; the advanced views are read-only) | Passed |
| 056 | The CP-03 browser journeys and their action counts unchanged in the full suite; the schemas unchanged; B (the one optional button) | Passed |
| 057 | B (denied-terms scan on every standard screen, including the flow; the advanced row closed by default and absent without the permission; one navigation entry), F | Passed |
| 064 | B (a supervisor with `survey.read` and no test permission reads the flow as a picture and a list) | Passed |
| 067 | B (the largest fixture, 42 turns at 1280×800: reply controls in view, page not scrolled, newest turn in view, focus on the reply control after every turn, earlier parts folded) | Passed |
| 068 | I `test_api.py`, I `test_playground_api.py`, B (notice on setup, conversation and summary) | Passed |
| 070–074 | I `test_playground_api.py`, B | Passed |
| 006 | As §8 | In part, unchanged: how a model phrases anything needs a model |
| 051 | As §8 | In part, unchanged: the adapter capability refusal is Milestone 4 |

## 10. Executed status after the Milestone 3 closure (2 Jan 2027)
From the final gates of the closure (figures in [M3-closure.md](../acceptance-evidence/CP-04/M3-closure.md) §13). **U** = backend unit `tests/unit/conversation/test_closure_views.py`; **I** = backend API `tests/integration/conversation/test_closure_api.py`; **F** = frontend `tests/component/cp04-closure.test.tsx` and the design-system tests; **B** = the browser suites `e2e/m3/u-playground.spec.ts` and `e2e/m3/zz-closure.spec.ts` against the real backend and engine. Nothing is proposed as accepted; acceptance is the owner's.

| Criteria (AC-F006-) | Executed by | Status |
|---|---|---|
| 075 | U (one title on three questions, across an inline section and two modules; a correction moves the marks and keeps both revisions), I (the path and the flow of one version agree by reference), B (a survey with a duplicated title, saved and tested from Survey Studio: "Asked in this test" and "Still to come", then "Current question", each on its own) | Passed |
| 076 | U (the partition of every question; an unresolved section counted once; an early ending; failed verification), I (counts, the four results, earlier answers of a changed answer, never for a question checked privately), B (screens 421, 432, 506) | Passed |
| 077 | U, I (`progress.steps` counts, `ENDED_HERE`, the verification result), B (progress panel and its fold on small screens) | Passed |
| 078 | I (a reply whose response was lost, sent again three times: one event, one revision; a stale reply; a channel event sent again; ending twice; reload), B (the response dropped after the service recorded it, resolved by "Try again" and by "Check where the conversation is"; 429; 503; three clicks, one request; reload), F (no message claims that nothing was recorded) | Passed |
| 079 | B (1920×1080, 1440×900, 1280×800: reply area inside the window, not cut off inside its panel, page not scrolled, with a connection notice and on a held and a withdrawn version; 1024×768 and 390×844: controls reachable, progress folded; focus and Escape) | Passed |
| 080 | I (the persona's roles are exactly two existing ones; tests and flow allowed; five advanced operations 403; no draft; another person's test 404), B (three actions; no Advanced testing tab; its address shows the conversation) | Passed. The role combination awaits the owner's confirmation |
| 081 | B (unsaved change: the link is replaced by "Save and test conversation" with its reason; the draft is saved and is what is tested) | Passed |
| 082 | I (`kind` on preview values; a listed test's customer, `ended_at`, `completed`; only the caller's own), F (dates, date-times, numbers, lists, missing values; status words), B (setup, recent tests with local time and UTC title, "Published" and never "Live", hold and withdrawal beside the status) | Passed |
| 083 | B (legend; sections closed by default; conditional sections; alternative endings; an answer followed to its destination with focus moved; the list view), U (references and branch targets in the outline) | Passed |
| 084 | I (the value on file in no response, error or log, before and after verification, in three modes and both forms; the shortcut refused elsewhere and never deciding), B and F (wording; Copy and Save as file hold the same text) | Passed |
| 085 | I (`SURVEY_NOT_TESTABLE` in the three modes and with no mode, nothing stored, no rule set aside); the engine's second line as in §9 (`test_modes.py`, two tests, one of which deliberately sets the authoring rule aside) | Passed |
| 045, 047 to 050, 053 to 057, 064, 067, 068, 070 to 074 | As §9, re-run in the final gates with the refined screens | Passed |
| 006, 051 | As §8 | In part, unchanged |

### The owner's closure instruction, section by section
| § | Subject | Where it is answered |
|---|---|---|
| 1 | Baseline; no other writer; uncommitted work preserved | Closure record header; the Milestone 3 work is underneath every change |
| 2 | Scope and the temporary CP00-001 exception | Decisions record §12; closure record header |
| 3 | The business experience; action counts | Closure §5, §14, §23 |
| 4 | Design system retained; extensions central and documented | Design system §4.4; closure §16 |
| 5 | Landing and setup | Closure §5.1; AC-F006-082 |
| 6 | Conversation experience | Closure §5.2, §5.6; design system §4.4 |
| 7 | Layout and control visibility | Closure §5.2; AC-F006-079 |
| 8 | Progress | AC-F006-077 |
| 9 | Flow visualisation | Closure §5.5; AC-F006-083 |
| 10 | Path highlighting by stable identifiers | AC-F006-075 |
| 11, 12 | Summary and its semantics | Closure §5.4; AC-F006-076 |
| 13 | Held and withdrawn versions | Closure §5.7; AC-F006-068, 082 |
| 14 | Unsaved drafts | AC-F006-081 |
| 15 | Verification controls | AC-F006-084 |
| 16 | Connection loss, retries, recovery | Closure §5.3; contracts document §9; AC-F006-078 |
| 17 | Additive API changes | Contracts README; decisions record M3-C1 |
| 18 | Standards and Compliance access | AC-F006-080; decisions record M3-C5 and §12.1 item 1 |
| 19 | Advanced testing retained; no raw-action screen | Closure §5.9, §8; decisions record M3-C3 |
| 20 | Opening and spoken wording | [CP-04-opening-and-wording-readiness.md](../reviews/CP-04-opening-and-wording-readiness.md) |
| 21 | S-14 | AC-F006-085 |
| 22 | Context budget and provider readiness | Architecture §17.1 (design only) |
| 23 | Regression and visual evidence | Closure §6, §13 |
| 24 | Business usability evidence | Closure §23 |
| 25 | Database and infrastructure restrictions | Decisions record M3-C9; closure §9, §12 |
| 26 | Closure evidence | [M3-closure.md](../acceptance-evidence/CP-04/M3-closure.md) |
| 27 | SPIKE-01 for approval | [SPIKE-01-focused-proposal.md](../reviews/SPIKE-01-focused-proposal.md) 0.3.0; closure §22 |
| 28 | Handover and stop | Closure §21 to §23; local services restored |

## 11. The owner's Milestone 3 acceptance instruction of 2 Jan 2027, section by section
An acceptance and specification exercise. **No test was run and no criterion changed status because of it**; the executed status of every criterion is as §8 to §10 record. "Kind" says whether the answer is an acceptance, an approved design (not built), existing implementation, a proposal, or unresolved.

| § | Subject | Where it is answered | Kind |
|---|---|---|---|
| 1 | Baseline; no other active writer; uncommitted work preserved | Handover; specification documents only were changed | Observed |
| 2 | Milestone 3 acceptance; limitations acknowledged; CP-04 not accepted | [M3-acceptance.md](../acceptance-evidence/CP-04/M3-acceptance.md); decisions record M3-A1, M3-A2 | Acceptance |
| 3 | Standards and Compliance persona | Decisions record M3-A3; plan §4a F-1; AC-F006-080 (status unchanged: passed; the role combination is now confirmed for synthetic demonstration only) | Existing; future |
| 4 | Business vocabulary | Decisions record M3-A4; plan §4a F-2; AC-F006-082 | Existing; future |
| 5 | Program field value labels | Decisions record M3-A5; plan §4a F-3 | Future |
| 6 | Opening conversation decisions | [Readiness review §7](../reviews/CP-04-opening-and-wording-readiness.md); decisions record M3-A6; plan §4a F-4, F-5; AC-F006-074 | Approved design; proposal; unresolved (order, wording) |
| 7 | Context-budget architecture | [Architecture §17.2](../../02-architecture/conversation-execution.md); decisions record M3-A7; plan §4a F-6 | Approved design; not implemented |
| 8 | SPIKE-01 scope | [Proposal 0.4.0](../reviews/SPIKE-01-focused-proposal.md); decisions record M3-A8 | Approved in principle |
| 9 | Three-mode comparison | [Scenario matrix](../reviews/SPIKE-01-scenario-matrix.md) §1, §6 | Proposal |
| 10 | Experiment size and timebox | Scenario matrix §3, §7; proposal §6 | Proposal |
| 11 | Experimental harness design | [Harness design](../reviews/SPIKE-01-harness-design.md) | Proposal; nothing built |
| 12 | Pricing and spending cap | [Cost worksheet](../reviews/SPIKE-01-cost-worksheet.md) | Estimate; cap recommended, not approved |
| 13 | Credential and security restrictions; fifth temporary CP00-001 exception | Decisions record §13; observed throughout (no provider call, no credential access, `GoogleLive/` not opened, no `.env.local` modified) | Observed |
| 14 | Approval checklist | [Approval checklist](../reviews/SPIKE-01-owner-approval-checklist.md) | For the owner |
| 15 | Preserve the existing application | No code, test, migration, dependency or configuration changed | Observed |
| 16 | Deliverables | The ten documents named in the handover | |
| 17 | Stop | SPIKE-01 not executed; Milestone 4 and CP-05 not started; CP-04 not accepted | Observed |

New future acceptance criteria will be needed when F-4 to F-6 are authorised (the opening outcomes, the new end reason, the budget behaviour, the shortening marker). **None is added now**: criteria are written with the plan of the batch that implements them, so that no criterion exists without an authorised scope.

