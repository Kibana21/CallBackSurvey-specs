# CP-03 traceability

Revision 0.3.0 (1 Jan 2027, CP-03A baseline). **For owner approval; planned, not executed.** The rows in §1 are merged into [traceability-matrix.md](../traceability-matrix.md) (revision 0.4.0), replacing its eight one-to-one F004/F005 rows. Sources: [F004 spec](../../05-features/F004-survey-studio/spec.md), [F004 acceptance criteria](../../05-features/F004-survey-studio/acceptance-criteria.md), [F004 test scenarios](../../05-features/F004-survey-studio/test-scenarios.md), [F005 spec](../../05-features/F005-assignment-rules/spec.md), [F005 acceptance criteria](../../05-features/F005-assignment-rules/acceptance-criteria.md), [F005 test scenarios](../../05-features/F005-assignment-rules/test-scenarios.md), [configuration-authoring.md](../../02-architecture/configuration-authoring.md) revision 0.2.0.

Counts (generated from the files by script on 1 Jan 2027): 43 functional requirements (FR-PRG 5, FR-SUR 13, FR-CNV 4, FR-UX 4, FR-GOV 5, FR-ASN 12); 80 F004 criteria and 80 F004 tests; 41 F005 criteria and 41 F005 tests. Each test scenario covers exactly one criterion. No criterion identifier was withdrawn or renumbered in revision 0.3.0 (validation code `ASN-011` was withdrawn in the design and replaced by `ASN-014`).

## 1. Functional requirements
| BR | FR | Feature / CP | Acceptance | Planned test | Status |
|---|---|---|---|---|---|
| BR-003, BR-012 | FR-PRG-001 | F004 / CP-03 | AC-F004-001, AC-F004-033, AC-F004-055 | TC-F004-001, TC-F004-033, TC-F004-055 | Planned |
| BR-003, BR-012 | FR-PRG-002 | F004 / CP-03 | AC-F004-002, AC-F004-003, AC-F004-048 | TC-F004-002, TC-F004-003, TC-F004-048 | Planned |
| BR-003, BR-012 | FR-PRG-003 | F004 / CP-03 | AC-F004-004, AC-F004-005, AC-F004-071 | TC-F004-004, TC-F004-005, TC-F004-071 | Planned |
| BR-003, BR-012 | FR-PRG-004 | F004 / CP-03 | AC-F004-006, AC-F004-068, AC-F005-009 | TC-F004-006, TC-F004-068, TC-F005-009 | Planned |
| BR-003, BR-012 | FR-PRG-005 | F004 / CP-03 | AC-F004-007, AC-F004-008, AC-F004-064 | TC-F004-007, TC-F004-008, TC-F004-064 | Planned |
| BR-003, BR-012 | FR-SUR-001 | F004 / CP-03 | AC-F004-009, AC-F004-010, AC-F004-053 | TC-F004-009, TC-F004-010, TC-F004-053 | Planned |
| BR-003, BR-012 | FR-SUR-002 | F004 / CP-03 | AC-F004-011, AC-F004-012, AC-F004-069 | TC-F004-011, TC-F004-012, TC-F004-069 | Planned |
| BR-003, BR-012 | FR-SUR-003 | F004 / CP-03 | AC-F004-016, AC-F004-020, AC-F004-026 | TC-F004-016, TC-F004-020, TC-F004-026 | Planned |
| BR-003, BR-012 | FR-SUR-004 | F004 / CP-03 | AC-F004-034, AC-F004-039, AC-F004-047, AC-F004-067, AC-F004-080 | TC-F004-034, TC-F004-039, TC-F004-047, TC-F004-067, TC-F004-080 | Planned |
| BR-003, BR-012 | FR-SUR-005 | F004 / CP-03 | AC-F004-024, AC-F004-056 | TC-F004-024, TC-F004-056 | Planned |
| BR-003, BR-012 | FR-SUR-006 | F004 / CP-03 | AC-F004-013, AC-F004-014 | TC-F004-013, TC-F004-014 | Planned |
| BR-003, BR-012 | FR-SUR-007 | F004 / CP-03 | AC-F004-015, AC-F004-016, AC-F004-017 | TC-F004-015, TC-F004-016, TC-F004-017 | Planned |
| BR-003, BR-012 | FR-SUR-008 | F004 / CP-03 | AC-F004-018, AC-F004-019, AC-F004-021, AC-F004-061 | TC-F004-018, TC-F004-019, TC-F004-021, TC-F004-061 | Planned |
| BR-003, BR-012 | FR-SUR-009 | F004 / CP-03 | AC-F004-010, AC-F004-022, AC-F004-023, AC-F004-024, AC-F004-069 | TC-F004-010, TC-F004-022, TC-F004-023, TC-F004-024, TC-F004-069 | Planned |
| BR-003, BR-012 | FR-SUR-010 | F004 / CP-03 | AC-F004-025, AC-F004-057 | TC-F004-025, TC-F004-057 | Planned |
| BR-003, BR-012 | FR-SUR-011 | F004 / CP-03 | AC-F004-027, AC-F004-028 | TC-F004-027, TC-F004-028 | Planned |
| BR-003, BR-012 | FR-SUR-012 | F004 / CP-03 | AC-F004-047, AC-F004-048, AC-F004-049, AC-F004-050, AC-F004-079, AC-F005-026 | TC-F004-047, TC-F004-048, TC-F004-049, TC-F004-050, TC-F004-079, TC-F005-026 | Planned |
| BR-003, BR-012 | FR-SUR-013 | F004 / CP-03 | AC-F004-061, AC-F004-062, AC-F004-071, AC-F004-074 | TC-F004-061, TC-F004-062, TC-F004-071, TC-F004-074 | Planned |
| BR-003, BR-005 | FR-CNV-001 | F004 / CP-03 | AC-F004-029, AC-F004-058 | TC-F004-029, TC-F004-058 | Planned |
| BR-003, BR-005 | FR-CNV-002 | F004 / CP-03 | AC-F004-030, AC-F004-059 | TC-F004-030, TC-F004-059 | Planned |
| BR-003, BR-005 | FR-CNV-003 | F004 / CP-03 | AC-F004-031, AC-F004-060 | TC-F004-031, TC-F004-060 | Planned |
| BR-003, BR-005 | FR-CNV-004 | F004 / CP-03 | AC-F004-032, AC-F004-033, AC-F004-070, AC-F005-012 | TC-F004-032, TC-F004-033, TC-F004-070, TC-F005-012 | Planned |
| BR-003, BR-012 | FR-UX-001 | F004 / CP-03 | AC-F004-058, AC-F004-072, AC-F004-073, AC-F004-074 | TC-F004-058, TC-F004-072, TC-F004-073, TC-F004-074 | Planned |
| BR-003, BR-012 | FR-UX-002 | F004 / CP-03 | AC-F004-073, AC-F004-075 | TC-F004-073, TC-F004-075 | Planned |
| BR-003, BR-012 | FR-UX-003 | F004 / CP-03 | AC-F004-076, AC-F004-077 | TC-F004-076, TC-F004-077 | Planned |
| BR-003, BR-012 | FR-UX-004 | F004 / CP-03 | AC-F004-057, AC-F004-062, AC-F004-078, AC-F004-079, AC-F004-080, AC-F005-041 | TC-F004-057, TC-F004-062, TC-F004-078, TC-F004-079, TC-F004-080, TC-F005-041 | Planned |
| BR-003, BR-012 | FR-GOV-001 | F004 / CP-03 | AC-F004-026, AC-F004-034, AC-F004-035, AC-F004-036, AC-F004-039, AC-F004-063, AC-F004-064, AC-F005-034 | TC-F004-026, TC-F004-034, TC-F004-035, TC-F004-036, TC-F004-039, TC-F004-063, TC-F004-064, TC-F005-034 | Planned |
| BR-003, BR-012 | FR-GOV-002 | F004 / CP-03 | AC-F004-037, AC-F004-038, AC-F004-065 | TC-F004-037, TC-F004-038, TC-F004-065 | Planned |
| BR-003, BR-012 | FR-GOV-003 | F004 / CP-03 | AC-F004-040, AC-F004-070, AC-F005-014 | TC-F004-040, TC-F004-070, TC-F005-014 | Planned |
| BR-003, BR-012 | FR-GOV-004 | F004 / CP-03 | AC-F004-041, AC-F004-042, AC-F004-043, AC-F004-067, AC-F005-015 | TC-F004-041, TC-F004-042, TC-F004-043, TC-F004-067, TC-F005-015 | Planned |
| BR-003, BR-012 | FR-GOV-005 | F004 / CP-03 | AC-F004-044, AC-F004-045, AC-F004-046, AC-F004-053, AC-F004-066 | TC-F004-044, TC-F004-045, TC-F004-046, TC-F004-053, TC-F004-066 | Planned |
| BR-004 | FR-ASN-001 | F005 / CP-03 | AC-F004-071, AC-F005-001, AC-F005-002, AC-F005-026, AC-F005-030 | TC-F004-071, TC-F005-001, TC-F005-002, TC-F005-026, TC-F005-030 | Planned |
| BR-004 | FR-ASN-002 | F005 / CP-03 | AC-F005-003, AC-F005-031, AC-F005-040 | TC-F005-003, TC-F005-031, TC-F005-040 | Planned |
| BR-004 | FR-ASN-003 | F005 / CP-03 | AC-F005-002, AC-F005-025 | TC-F005-002, TC-F005-025 | Planned |
| BR-004 | FR-ASN-004 | F005 / CP-03 | AC-F005-004, AC-F005-005, AC-F005-026 | TC-F005-004, TC-F005-005, TC-F005-026 | Planned |
| BR-004 | FR-ASN-005 | F005 / CP-03 | AC-F005-006, AC-F005-007, AC-F005-008, AC-F005-009, AC-F005-039, AC-F005-040 | TC-F005-006, TC-F005-007, TC-F005-008, TC-F005-009, TC-F005-039, TC-F005-040 | Planned |
| BR-004 | FR-ASN-006 | F005 / CP-03 | AC-F005-011, AC-F005-012, AC-F005-013, AC-F005-014, AC-F005-015, AC-F005-038 | TC-F005-011, TC-F005-012, TC-F005-013, TC-F005-014, TC-F005-015, TC-F005-038 | Planned |
| BR-004 | FR-ASN-007 | F005 / CP-03 | AC-F005-016, AC-F005-017, AC-F005-018, AC-F005-027, AC-F005-037, AC-F005-041 | TC-F005-016, TC-F005-017, TC-F005-018, TC-F005-027, TC-F005-037, TC-F005-041 | Planned |
| BR-004 | FR-ASN-008 | F005 / CP-03 | AC-F005-019, AC-F005-020, AC-F005-027, AC-F005-041 | TC-F005-019, TC-F005-020, TC-F005-027, TC-F005-041 | Planned |
| BR-004 | FR-ASN-009 | F005 / CP-03 | AC-F005-021, AC-F005-022, AC-F005-023, AC-F005-024, AC-F005-027, AC-F005-032, AC-F005-036 | TC-F005-021, TC-F005-022, TC-F005-023, TC-F005-024, TC-F005-027, TC-F005-032, TC-F005-036 | Planned |
| BR-004 | FR-ASN-010 | F005 / CP-03 | AC-F004-054, AC-F005-010, AC-F005-030, AC-F005-031, AC-F005-040 | TC-F004-054, TC-F005-010, TC-F005-030, TC-F005-031, TC-F005-040 | Planned |
| BR-004 | FR-ASN-011 | F005 / CP-03 | AC-F005-033, AC-F005-034, AC-F005-035, AC-F005-036 | TC-F005-033, TC-F005-034, TC-F005-035, TC-F005-036 | Planned |
| BR-004 | FR-ASN-012 | F005 / CP-03 | AC-F005-018, AC-F005-019, AC-F005-037, AC-F005-038 | TC-F005-018, TC-F005-019, TC-F005-037, TC-F005-038 | Planned |

BR mapping note: FR-CNV-* serve BR-003 (authored, approved content) and prepare BR-005 (conversation execution, CP-04); FR-UX-* are mapped to BR-003 and BR-012 (business-owned authoring and governance). The BR column for FR-CNV and FR-UX is a proposal for the owner to confirm.

## 2. Non-functional requirements (CP-03 additions)
| NFR | CP-03 acceptance | Planned test | Note |
|---|---|---|---|
| NFR-ACC-001 | AC-F004-049, AC-F004-051, AC-F004-062, AC-F005-026, AC-F005-028 | TC-F004-049, TC-F004-051, TC-F004-062, TC-F005-026, TC-F005-028 | Keyboard operation, axe, UI/UX gate |
| NFR-AUD-001 | AC-F004-046 | TC-F004-046 | One audit row per lifecycle command; chain verifies |
| NFR-PERF-003 | AC-F004-052, AC-F005-029 | TC-F004-052, TC-F005-029 | Proposed local thresholds: validation p95 ≤ 1 s; rule evaluation p95 ≤ 20 ms; intake p95 ≤ 500 ms retained |
| NFR-REL-001 | AC-F004-045, AC-F004-063, AC-F004-064 | TC-F004-045, TC-F004-063, TC-F004-064 | Atomic Submit, bundle and lifecycle commands under fault injection |
| NFR-REL-002 | AC-F005-039 | TC-F005-039 | Evaluator failure is explicit (EVALUATION_ERROR); request never lost |
| NFR-SEC-001 | AC-F004-044, AC-F004-055, AC-F004-056, AC-F004-066, AC-F005-018, AC-F005-037 | TC-F004-044, TC-F004-055, TC-F004-056, TC-F004-066, TC-F005-018, TC-F005-037 | Authoring, governance and assignment authorisation and scope |
| NFR-SEC-003 | AC-F004-046, AC-F005-017, AC-F005-037 | TC-F004-046, TC-F005-017, TC-F005-037 | No input value in decision traces, events, audit or logs |
| NFR-SEC-004 | AC-F004-023, AC-F004-069 | TC-F004-023, TC-F004-069 | Exposure levels and expected answers protected at authoring time; runtime enforcement is CP-04 |

## 3. CP-03 acceptance gate ([CP-03.md](../checkpoints/CP-03.md))
| Gate bullet | Acceptance criteria |
|---|---|
| Reusable blocks, typed variables and routing validated | AC-F004-011..023 (question types, modules, pinning, conditions, routing, reachability, tokens, exposure), AC-F004-025, AC-F004-026, AC-F004-061, AC-F004-063 (invalid graph cannot be submitted) |
| Frozen staging and distinct maker/checker; activation preserves prior assignment | AC-F004-016, AC-F004-026, AC-F004-034..041, AC-F004-063..065 (atomic Submit, lifecycle, immutability, separation of duties, evidence, atomic publish and bundle); AC-F004-017, AC-F004-043, AC-F004-067, AC-F005-025 (pins preserved, reproducible) |
| Assignment simulator shows rule trace and unresolved/conflict | AC-F005-019, AC-F005-020 (simulator); AC-F005-007, AC-F005-008, AC-F005-039, AC-F005-040 (unresolved); AC-F005-011, AC-F005-013 (conflict and overlap reporting); AC-F005-016, AC-F005-037 (stored trace) |
| UI/UX compliance per design-system §7 G-7 | AC-F004-051, AC-F005-028 (with AC-F004-047..050, AC-F004-072..080, AC-F005-026, AC-F005-027, AC-F005-041) |

## 4. Owner journeys (direction of 1 Jan 2027, §15)
| Journey | Criterion | Test |
|---|---|---|
| J1 Create a simple five-question survey from scratch | AC-F004-079 (a); also AC-F004-072, AC-F004-073 | TC-F004-079, TC-F004-072, TC-F004-073 |
| J2 Create a survey using reusable modules | AC-F004-079 (b); also AC-F004-062, AC-F004-074 | TC-F004-079, TC-F004-062, TC-F004-074 |
| J3 Add a conditional question | AC-F004-079 (c); also AC-F004-061 (g), AC-F004-077 | TC-F004-079, TC-F004-061, TC-F004-077 |
| J4 Add answer-specific routing | AC-F004-079 (d); also AC-F004-019, AC-F004-075 | TC-F004-079, TC-F004-019, TC-F004-075 |
| J5 Configure greeting, conclusion and evaluation instructions | AC-F004-079 (e); also AC-F004-058, AC-F004-031 | TC-F004-079, TC-F004-058, TC-F004-031 |
| J6 Preview the complete survey | AC-F004-079 (f); also AC-F004-024, AC-F004-056 | TC-F004-079, TC-F004-024, TC-F004-056 |
| J7 Submit, review, approve and publish | AC-F004-079 (g); also AC-F004-034, AC-F004-047, AC-F004-080 | TC-F004-079, TC-F004-034, TC-F004-047, TC-F004-080 |
| J8 Configure and simulate customer-to-survey assignment | AC-F005-041 (a); also AC-F005-026, AC-F005-019 | TC-F005-041, TC-F005-026, TC-F005-019 |
| J9 Understand why a callback case received a particular survey | AC-F005-041 (b); also AC-F005-018, AC-F005-027 | TC-F005-041, TC-F005-018, TC-F005-027 |

For each journey the test records screens visited, required actions, mandatory configuration, defaults used and advanced groups opened, and stores the count as a regression baseline. The counts are measured, not estimated: none exists until the journeys are implemented and run.

## 5. Owner direction of 1 Jan 2027 → criteria
| Direction section | Acceptance criteria |
|---|---|
| §2 Business-user simplicity is mandatory | AC-F004-072..080, AC-F005-041 |
| §3 Unified Survey Studio experience | AC-F004-061, AC-F004-062, AC-F004-073, AC-F004-079, AC-F004-080 |
| §4 Simplify question creation | AC-F004-011, AC-F004-012, AC-F004-072, AC-F004-075 |
| §5 Reusable modules | AC-F004-013..017, AC-F004-061, AC-F004-074 |
| §6 Conversation configuration | AC-F004-029, AC-F004-030, AC-F004-032, AC-F004-058, AC-F004-059 |
| §7 Variables and business context | AC-F004-010, AC-F004-022, AC-F004-023, AC-F004-069, AC-F004-077 |
| §8 Separate business authoring from administrative configuration | AC-F004-048, AC-F004-050, AC-F004-076, AC-F004-077 |
| §9 Assignment rules | AC-F005-001..009, AC-F005-019, AC-F005-026, AC-F005-031, AC-F005-040, AC-F005-041 |
| §10 Reassignment and incorrect survey withdrawal | AC-F005-021..025, AC-F005-032..036, AC-F004-042 |
| §11 Simplify governance and versioning | AC-F004-034..040, AC-F004-063..067, AC-F004-080 |
| §12 Evaluation configuration | AC-F004-012, AC-F004-031, AC-F004-060, AC-F004-071 |
| §13 Data protection and compliance | AC-F004-033, AC-F004-068..070, AC-F004-032, AC-F005-017, AC-F005-037 |
| §14 Existing UI design system | AC-F004-050, AC-F004-051, AC-F005-028 |
| §15 Complete and simplify the mockups (journeys) | §4 above |
| §16 Contract and specification consistency | AC-F005-023 (e) (HTTP 200 pending), AC-F005-030 (controlled codes, CP-02 compatibility), AC-F005-022 (event naming), AC-F004-063 (invalid graph), AC-F004-033 (`test_only` read-only), AC-F005-019 and AC-F005-037 (simulator values vs stored traces), AC-F005-038 and AC-F005-040 (missing inputs, overlaps, defaults, invalid requests), AC-F004-053 |

## 6. Golden scenarios and system tests
| ID | Previous mapping | Mapping from revision 0.4.0 of the matrix | Reason |
|---|---|---|---|
| G003 | TC-F004-002, TC-F009-002 | TC-F004-024, TC-F005-002, TC-F009-002 | The old TC-F004-002 ("selected-client conditional, choices, numeric validation and branch test") is split across the new criteria; TC-F004-002 now tests the schema editor. |
| ST-003 (version pin) | TC-F005-003, TC-F012-001 | TC-F005-025, TC-F004-017, TC-F004-043, TC-F004-067, TC-F012-001 | The old TC-F005-003 is now TC-F005-025; module and configuration pin invariance and reproducibility added. |
| ST-002 (scope isolation and SoD) | TC-F001-003, TC-F001-007, TC-F002-015, TC-F003-001, TC-F010-002 | adds TC-F004-037, TC-F004-044, TC-F004-065, TC-F004-066, TC-F005-018 | Decision-time SoD and authoring scope. |

## 7. Revision 0.1.0 → current criterion mapping
| Old (one-line) | Current |
|---|---|
| AC-F004-001 (draft, compose, missing refs, types, protected variables not in preview) | AC-F004-009, AC-F004-015, AC-F004-016, AC-F004-018, AC-F004-024 |
| AC-F004-002 (conditional, choices, numeric, branch, no free code) | AC-F004-011, AC-F004-018, AC-F004-019, AC-F004-021, AC-F004-022 |
| AC-F004-003 (invalid target, unreachable mandatory, duplicate id, conflicting route, stage valid graph) | AC-F004-013, AC-F004-019, AC-F004-020, AC-F004-026, AC-F004-063 |
| AC-F004-004 (separate approval, mutation denied, prior assignment unchanged) | AC-F004-036, AC-F004-037, AC-F004-043, AC-F004-065 |
| AC-F004-005 (render variables, required values, reject publish without approval/evidence) | AC-F004-022, AC-F004-024, AC-F004-035, AC-F004-040, AC-F004-056 |
| AC-F005-001 (fixture yields intended survey with trace; conflict/unknown blocks) | AC-F005-002, AC-F005-007, AC-F005-011, AC-F005-016 |
| AC-F005-002 (explicit approved code; disallowed/unknown rejected or pending) | AC-F005-003, AC-F005-008, AC-F005-031 |
| AC-F005-003 (publish newer; queued case pinned; explicit reassign with reason; history unchanged) | AC-F005-022, AC-F005-023, AC-F005-025 |

## 8. Coverage check (script-generated)
| Check | Result |
|---|---|
| Every FR has at least one AC | Yes (43 of 43) |
| The seven FRs flagged as thin each have at least two ACs | Yes: FR-PRG-001 3; FR-SUR-005 2; FR-SUR-010 2; FR-CNV-001 2; FR-CNV-002 2; FR-CNV-003 2; FR-ASN-002 3 |
| FRs with a single AC | None |
| Every AC cites at least one FR or NFR | Yes (121 of 121) |
| Every AC has at least one TC | Yes (121 of 121) |
| Every TC names an existing AC | Yes (121 tests) |
| Every FR cited by an AC exists in a spec | Yes |

Seven previously thin requirements, before → after (criteria): FR-PRG-001 1 → 3 (AC-F004-001, AC-F004-033, AC-F004-055); FR-SUR-005 1 → 2 (AC-F004-024, AC-F004-056); FR-SUR-010 1 → 2 (AC-F004-025, AC-F004-057); FR-CNV-001 1 → 2 (AC-F004-029, AC-F004-058); FR-CNV-002 1 → 2 (AC-F004-030, AC-F004-059); FR-CNV-003 1 → 2 (AC-F004-031, AC-F004-060); FR-ASN-002 1 → 3 (AC-F005-003, AC-F005-031, AC-F005-040).

Criteria that still depend on open items: AC-F004-052 and AC-F005-029 (proposed performance thresholds, owner to confirm); AC-F004-079 and AC-F005-041 (journey baselines exist only after the first implemented run); AC-F004-029 (English-only allow-list pending OD-005); all wording fixtures are placeholders pending OD-002. No criterion asserts production or compliance approval.

## 9. Owner refinements F-1..F-12 → criteria, scenarios and batches (added 1 Jan 2027, start of Milestone 1)
Every row is **planned** until the named test has run; the milestone evidence records what was executed.

| # | Refinement | Criterion | Scenario | Batches (M1 part in bold) |
|---|---|---|---|---|
| F-1 | Navigation grouping as mocked; Harbour retained | AC-F004-081 | TC-F004-081 | **CP-03C**, CP-03F, CP-03H |
| F-2 | Business status labels on operations screens; API and database values unchanged | AC-F004-082 | TC-F004-082 | **CP-03C** |
| F-3 | Ten advanced groups under one collapsed "More options" | AC-F004-083 | TC-F004-083 | CP-03F |
| F-4 | Accepted: hold and withdrawal by the checker only, reassignment, 512 KiB document limit, bounded re-evaluation (100 per call), local performance figures | AC-F004-084 (document limit), AC-F005-042 (hold, reassignment, bounded re-evaluation); performance: existing AC-F004-052, AC-F005-029 | TC-F004-084, TC-F005-042, TC-F004-052, TC-F005-029 | **CP-03B** (program and rule-set documents), CP-03D, CP-03E, CP-03G, CP-03H, CP-03I |
| F-5 | Field sharing only within program-level limits; required verification cannot be disabled by a survey author | AC-F004-085 | TC-F004-085 | **CP-03B**, **CP-03C**, CP-03E, CP-03F |
| F-6 | No purchase detail before verification; validation, preview and future runtime respect the gates | AC-F004-086 | TC-F004-086 | CP-03E, CP-03F (runtime: CP-04) |
| F-7 | Mobile read-only screens present read-only controls | AC-F004-087 | TC-F004-087 | **CP-03C**, CP-03F, CP-03H |
| F-8 | Mockup action counts are the usability targets | AC-F004-088 (with AC-F004-079, AC-F005-041) | TC-F004-088 | **CP-03C** (record only), CP-03F, CP-03H, CP-03I |
| F-9 | Remaining minor mockups completed in the frontend batches | AC-F004-089 | TC-F004-089 | **CP-03C**, CP-03F, CP-03H |
| F-10 | Database, environment, infrastructure and UI governance constraints preserved | AC-F004-090 | TC-F004-090 | **Every batch** |
| F-11 | Full regression suites run; planned scenarios never described as passed | AC-F004-091 | TC-F004-091 | **Every batch** |
| F-12 | M1 program publishing does not depend on M2 surveys; placeholder restriction not weakened; cases stay pending | AC-F005-043 | TC-F005-043 | **CP-03B**, CP-03G |

Counts after this addition: F004 91 criteria and 91 scenarios; F005 43 criteria and 43 scenarios (134 in total). Identifiers AC-F004-001..080 and AC-F005-001..041 are unchanged.

### Owner corrections at the close of Milestone 1 (1 Jan 2027)
| Correction | Criterion | Scenario | Specified in |
|---|---|---|---|
| `test_only` in the release evidence returned by the API | AC-F004-040, AC-F004-070 (unchanged text; now satisfiable) | TC-F004-040, TC-F004-070 | contract `ReleaseEvidence.test_only`; design §2.5 |
| Customer field order controlled by business users | AC-F004-092 | TC-F004-092 | design §4.6; `program-document.v1` `field_order`; PRG-004 |
| Synthetic insurance program: seeded approved version | F004 preconditions (CP-03 fixture set publishes version 2 through the lifecycle service) | fixture loader tests | data model §5 "Seed"; M1 evidence §10 |
| Artefact type names, change-note length, actor references | — (documents only) | — | cp03-data-model 0.2.1 |
| `ASN-005` reconciled with `ASN-015` and F-12 | AC-F005-012 (revised), AC-F005-043 | TC-F005-012, TC-F005-043 | design §8.3 |
| Actor display names | AC-F004-094 | TC-F004-094 | design §11.5 |
| Program retirement | AC-F004-093 | TC-F004-093 | design §2.4 |

Counts after this addition: F004 94 criteria and 94 scenarios; F005 43 criteria and 43 scenarios (137 in total).

### Milestone 1 scope of the existing criteria
Criteria whose behaviour Milestone 1 delivers for **programs and rule sets (version-1 documents)**; the same criteria are completed for modules, profiles and surveys in Milestone 2 and for version-2 rule sets in Milestone 3, and "each type" in a criterion is reported per type as delivered.

| Batch | Criteria (M1 part) |
|---|---|
| CP-03B | AC-F004-001..005, 007, 008 (rule documents in version-1 form), 026, 033 (program, rule set), 034..041, 044..046, 053 (M1 operations), 054, 055, 063..067 (program, rule set), 070 (evidence flag); AC-F004-084, 085, 090, 091; AC-F005-043 |
| CP-03C | AC-F004-048 (customer fields in the structured editor), 050 and 051 (M1 screens), 070 (notice), 078 and 080 (program versions); AC-F004-081, 082, 085, 087, 088, 089, 090, 091 |
| Not in M1 | Calculated fields (AC-F004-006, 068; CP-03D, which delivers the condition engine); PRG-010 survey contracts (CP-03E); everything for modules, profiles, surveys, version-2 rules, simulator, decisions, hold and withdrawal |

## 10. Milestone 2 (CP-03D, CP-03E, CP-03F) — executed criteria (1 Jan 2027)

The criterion-by-criterion table with test names is in [M2-evidence.md](../acceptance-evidence/CP-03/M2-evidence.md) §2. Summary:

| Batch | Criteria executed | Where |
|---|---|---|
| CP-03D | AC-F004-006, -018, -021, -068 (engine, calculated fields); modules and styles: -009, -027, -033, -034, -039, -042, -044, -084 | `tests/unit/conditions`, `tests/integration/surveys` |
| CP-03E | AC-F004-010…-017, -019, -020, -022…-026, -028…-032, -035, -040, -043, -046, -056…-061, -063, -067, -069, -071 (a), -085, -086; AC-F005-012 (c) | `tests/unit/surveys`, `tests/integration/surveys` |
| CP-03F | AC-F004-072…-075, -077, -079 (a)–(g), -081, -083, -084, -087, -088, -089 (Milestone 2 screens) | `tests/unit/m2-studio.test.ts`, `tests/component/cp03-m2.test.tsx`, `e2e/survey-studio.spec.ts`, `e2e/screens.spec.ts` |

Lifecycle criteria that say "each type" are executed for PROGRAM, ASSIGNMENT_RULE_SET (version-1 documents), QUESTION_MODULE, CONVERSATION_PROFILE and SURVEY. Remaining for Milestone 3: version-2 rule sets, hold, release, withdraw, decisions, simulator, J8–J9, calculated fields stored at intake. Remaining for Milestone 4: performance and the regression guard.

## 11. Milestone 2 closure and Milestone 3 (CP-03G, CP-03H) — executed criteria (1 Jan 2027)

Only what was run. File names are in `CallBackSurvey-backend/tests` and `CallBackSurvey-frontend`.

**Milestone 2 closure (owner corrections):**

| Criterion | What is tested | Where |
|---|---|---|
| AC-F004-086 (F-6), AC-F004-095 | Neutral opening before verification in both styles and four surveys; every early ending in the preview; never shown as completed | `integration/assignment/test_fixture_corrections.py`, `integration/assignment/test_selection_api.py` (several-modules test), `e2e/m3/selection.spec.ts` |
| AC-F004-096 | Changing a pinned library version in a draft | `tests/unit/m3-selection.test.ts` |
| AC-F004-097 | Unused shells; Retire through the guarded command | `test_fixture_corrections.py`; `e2e/m3/z-screens.spec.ts` (retire dialog and refusal) |
| AC-F004-098 | Human-paced journey under the normal limit; the wait screen | `e2e/paced/human-paced.spec.ts`, `e2e/paced/wait-screen.spec.ts`, `tests/component/cp03-m3.test.tsx`, `tests/unit/m3-selection.test.ts` |
| AC-F004-058 (b) revised | Style preselected only when one is live; server refuses a draft without a style | existing `test_studio_api.py`; `e2e/survey-studio.spec.ts` |
| Fixture corrections through the lifecycle | A corrected fixture becomes a new version; a draft in the way is never removed silently | `test_fixture_corrections.py` |

**Milestone 3:**

| Batch | Criteria executed | Where |
|---|---|---|
| CP-03G | AC-F005-001, -002, -003, -006, -007, -008, -009, -010 (engine and CP-02 regression suite), -011, -013, -014, -016, -017, -018 (summary and detail permissions), -019, -020, -021, -022, -023, -024, -025, -030 (route inventory and response schemas), -031, -033, -034, -035, -036, -037, -038 (rule, default, missing-information, overlap and request-rejected gaps), -039, -040, -042; AC-F004-006 and FR-PRG-004 (calculated fields stored at intake) | `unit/assignment/test_engine.py`, `integration/assignment/test_selection_api.py`, `contract/test_openapi_conformance.py`, `integration/db/test_migrations.py` |
| CP-03H | AC-F005-026, -027, -028, -041 (J8, J9); AC-F004-087 (small screens), -088 (action counts) | `e2e/m3/selection.spec.ts`, `e2e/m3/z-screens.spec.ts`, `tests/component/cp03-m3.test.tsx`, `tests/unit/m3-selection.test.ts` |

**Not executed in Milestone 3, stated plainly:**

| Criterion | Why |
|---|---|
| AC-F005-004 (full operator-by-type matrix at rule level), AC-F005-005 (decimal comparisons in rules) | The condition engine's matrix and decimal tests from Milestone 2 cover the engine; no rule-level matrix was added |
| AC-F005-012 (d) | `test_only = false` cannot be stored (database check); the check `ASN-012` is unit-tested only |
| AC-F005-015 | Publish is blocked by any error found on re-validation, including a test example that now fails; the three named causes were not each tested at the API |
| AC-F005-029 | Performance: deferred to Milestone 4 by the owner |
| AC-F005-032 | Re-evaluation against a superseded program version's own rule set is implemented (the case's pinned program version is used) but has no dedicated test |
| AC-F005-038 (e) in a browser, AC-F005-026 keyboard-only run | The rule builder is built from the same keyboard-operable controls as Milestone 2; no keyboard-only journey was recorded for it |

**Artefact types:** hold, release, withdraw and affected cases exist for surveys only (as designed). Retire has a button for programs, survey selection (replaced versions), surveys, library modules and conversation styles; it was exercised in a browser for a survey (refused while selected by live rules) and at the API for programs and surveys.

## 12. Milestone 3 closure and Milestone 4 (CP-03I) — executed criteria (1 Jan 2027)

Only what was run. File names are in `CallBackSurvey-backend/tests`, `CallBackSurvey-backend/scripts` and `CallBackSurvey-frontend`. Results of the runs are in [CP-03-acceptance-proposed.md](../acceptance-evidence/CP-03/CP-03-acceptance-proposed.md) §5.

**Discrepancy between §11 and the Milestone 3 evidence, reconciled.** §11 listed AC-F005-032 as having "no dedicated test", while M3-evidence §3 cited `test_a_waiting_case_is_rechecked_against_its_own_program_version` for it. Both were partly right: that test existed and ran in Milestone 3, and it covers a case re-checked with the rules of its own program version after a newer version is live, with an **optional** new field. It did not cover a changed schema with a required field, a survey that no longer fits the pinned version, or the absence of a live rule set. Those are now covered by a dedicated test (below); the Milestone 3 test is kept.

**Criteria left open in §11, now executed:**

| Criterion | What is tested | Where |
|---|---|---|
| AC-F005-004 | Every operator on its type through a selection rule: true (rule applies), false ("Otherwise"), absent (case waits, field named; or skipped) — 44 operator cases; presence, emptiness, all/any/not over true, false and unknown; defects (wrong operator, value outside the allowed values or bounds, backwards range, depth 5, 51 comparisons, a shape the document does not allow) | `unit/assignment/test_rule_matrix.py` |
| AC-F005-005 | A decimal customer field compared exactly through a rule, including 20 significant digits; the unmarked text field accepts only text comparisons | `unit/assignment/test_rule_matrix.py` |
| AC-F005-012 (a), (b) | A rule selecting a survey that is not live: warning, acknowledgement required, in the release evidence, rule set goes live, cases wait | `integration/assignment/test_m4_acceptance.py::test_a_survey_that_is_not_live_yet_is_a_warning_and_a_failing_example_blocks` |
| AC-F005-012 (c) | A live survey that needs fields the program does not have: error at Submit | `test_m4_acceptance.py::test_a_live_survey_that_no_longer_fits_the_program_blocks_publishing`; `integration/assignment/test_m3_closure.py::test_pick_lists_offer_only_what_fits_and_the_service_still_checks` |
| AC-F005-012 (d) | Enforceable boundaries while `test_only` cannot be false: no writable field (422); database check (existing `integration/db/test_cp03_schema.py`); `ASN-012` raised by the validation pipeline on the stored rule set when the program is marked not test-only | `test_m4_acceptance.py::test_malformed_targets_and_test_only_surveys_are_errors` |
| AC-F005-012 (e) | A malformed survey code: `ASN-001`, Submit refused | same test |
| AC-F005-015 (a)–(d) | Publish blocked when a survey stopped being live after the review (`ASN-015`), when a live survey no longer fits (`ASN-005`; see the boundary note), when an example no longer holds (`ASN-010`); allowed for a reviewed not-live survey; state unchanged on a block; exactly one live rule set throughout | `test_m4_acceptance.py` (three tests) |
| AC-F005-029 | 50 rules × 10 comparisons: 10,000 in-process evaluations; the CP-02 intake workload (10 callers, 1,000 requests) with that rule set published; every case read back and compared | `scripts/perf_cp03.py` (`make perf-cp03`) |
| AC-F004-052 | A survey of 12 sections and 120 steps (40 with conditions, 30 routes): 200 validations and 20 submissions, through the API | `scripts/perf_cp03.py` |
| AC-F005-032 | A waiting case after a new program version with a **required** new field and its own rules, and a survey republished needing that field: re-check uses the pinned version's rules and fields (`SURVEY_INCOMPATIBLE_WITH_CASE_PROGRAM`), manual choice refused, no row refers to the new version; no live rule set for the pinned version (`NO_ACTIVE_RULE_SET`) | `test_m4_acceptance.py::test_a_waiting_case_is_never_evaluated_with_a_newer_program_version` |
| AC-F005-038 (e) in a browser | With "Allow external systems to choose a survey" on, the check asks for a refused-request example, Submit is blocked, the example is written in the dialog and the block clears | `e2e/m3/t-closure.spec.ts` |
| AC-F005-026 keyboard-only | Rule with an "all of" list containing an "any of" group, survey, "if information is missing", reorder, "Otherwise", a test example saved and run, Submit: no pointer event; read back after reload; the approver's view | `e2e/paced/keyboard-rules.spec.ts` (run with `E2E_RATE_LIMIT=300 pnpm e2e keyboard`: ordinary session lengths, normal rate limit) |

**Boundary note for AC-F005-015 (b).** Both synthetic programs require verification by one of their own customer fields, so no survey that can be published fits one of them and later stops fitting it. The Submit-time error is demonstrated through the API with a real unsuitable survey. For the Publish-time re-check, the change is introduced at the one function that reads compatibility; the refusal, the unchanged state and the later successful publish are the real Publish command. No database protection is bypassed.

**New criteria from the owner's decisions (decisions record §10):**

| Criterion | Where |
|---|---|
| AC-F005-044 independent expected results | `test_m3_closure.py::test_an_expected_result_is_the_authors_own_and_is_never_rewritten`; `tests/unit/m4-selection.test.ts`; `e2e/m3/t-closure.spec.ts` (mismatch journey); `e2e/m3/selection.spec.ts` (J8, review table) |
| AC-F005-045 what the rules select, whether it can be used, what happens | `test_m3_closure.py::test_a_hold_does_not_change_what_the_rules_select_and_never_makes_it_assignable`; `test_m4_acceptance.py` (not-live survey); `tests/unit/m4-selection.test.ts`; `e2e/m3/t-closure.spec.ts` (hold journey) |
| AC-F005-046 survey pick-lists | `test_m3_closure.py::test_pick_lists_offer_only_what_fits_and_the_service_still_checks`; `tests/unit/m4-selection.test.ts`; `e2e/m3/t-closure.spec.ts`; manual assignment: existing `test_supervisor_assigns_reassigns_and_is_refused_after_an_attempt` |
| AC-F005-047 simulator repeating groups | `tests/component/cp03-m4.test.tsx`; `e2e/m3/t-closure.spec.ts` (repeating-group journey); `tests/unit/no-program-code.test.ts` (unchanged) |
| AC-F005-048 single survey, several modules, end to end | `test_m3_closure.py::test_the_selected_survey_carries_every_module_the_customer_needs`, `::test_no_rule_order_leaves_out_a_module_the_customer_needs`, `::test_the_service_follow_up_program_is_untouched_by_the_insurance_corrections`; existing `test_one_survey_with_several_applicable_modules` |
| AC-F005-049 concurrent supervisor assignment | `integration/assignment/test_assignment_concurrency.py` |
| AC-F005-050 cases from before decisions were stored | `test_m3_closure.py::test_a_case_from_before_decisions_were_stored_has_no_invented_history`; existing component test of the panel wording |
| AC-F004-099 verification retries in the preview | `test_m3_closure.py::test_the_selected_survey_carries_every_module_the_customer_needs` |
| Protected explanations (AC-F005-018, -037; decision 3.9) | `test_m3_closure.py::test_protected_explanations_stay_protected` |

Counts after this addition: F004 99 criteria (AC-F004-001..099); F005 50 criteria (AC-F005-001..050).

**Not executed, stated plainly:** see the proposed acceptance record §11 (remaining limitations): TC-F004-095..098 exist as criteria with tests but have no rows in `F004/test-scenarios.md`; no test measures whether real business users find the screens easy; nothing authored has been spoken by a model.

## 13. Final CP-03 closure — executed criteria (1 Jan 2027)

Only what was run. Results of the runs are in [CP-03-acceptance.md](../acceptance-evidence/CP-03/CP-03-acceptance.md).

**Documented scenarios completed.** `05-features/F004-survey-studio/test-scenarios.md` now has TC-F004-095..098. The criteria (AC-F004-095..098) and their executed tests already existed and are listed in §11; the new rows name the same tests. After this change every F004 criterion 001..099 and every F005 criterion 001..052 has a scenario row with the same number (checked by script at closure: no criterion without a scenario, no scenario without a criterion).

| Criterion | What was shown | Executed by |
|---|---|---|
| AC-F004-095..098 | Unchanged from §11; scenario rows added | as §11 |
| AC-F005-051 | Optional Yes/No values are Yes, No or not provided in the shared form; a missing value is left out; validation, condition evaluation and survey selection treat it as missing | backend `tests/unit/assignment/test_optional_boolean.py` (14 cases); frontend `tests/component/cp03-closure.test.tsx`, `tests/unit/schema-form.test.ts`, `tests/component/cp03-m4.test.tsx` (expectations corrected: they had recorded the silent "No") |
| AC-F005-052 | A hold is shown beside the published status; a decided review is worded as a record | `tests/component/cp03-closure.test.tsx`; `e2e/m3/z-screens.spec.ts` (screens 247, 248) |

**Not executed, stated plainly.** AC-F005-051 was not run in a browser or through the HTTP API, because neither synthetic program has an optional Yes/No field and no fixture or development data was changed to add one. It is shown on the real functions: the form components, the schema validator intake uses, the condition engine and the selection engine.

