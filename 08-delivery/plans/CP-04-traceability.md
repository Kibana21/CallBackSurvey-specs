# CP-04 traceability

Revision 0.3.0, 2 Jan 2027: §8 added, the executed status after Milestones 1 and 2. In §1 to §7 the Status column still reads "Planned" as generated at planning; **§8 is the record of what has been run.** Revision 0.2.0, 2 Jan 2027 (owner decisions of 2 Jan 2027; criteria 058..069 added). Generated from the F006 files and checked by script (69 criteria, 69 scenarios). Merged into [traceability-matrix.md](../traceability-matrix.md) as criteria are executed.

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
