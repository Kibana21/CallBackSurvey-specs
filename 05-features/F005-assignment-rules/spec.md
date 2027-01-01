# F005 — Configurable survey assignment

Revision 0.3.0 (1 Jan 2027, CP-03A baseline). **For owner approval; nothing implemented.** Incorporates the owner direction of 1 Jan 2027.

Status: Proposed | Checkpoint: CP-03 | Business requirement(s): BR-004 | Dependencies: F003, F004

## Objective
Select exactly one approved, published survey version for each case from typed case facts, pin it, and be able to explain the selection. Rules are configuration owned by business users. Reusable modules are composed at authoring time (F004), never per case at assignment (ADR-008).

## Scope
- Rule builder: prioritised rules with AND/OR conditions over program variables, derived facts and case facts; explicit-request allow-list; default behaviour.
- Deterministic evaluation, with defined behaviour for unknown inputs and for no match.
- Stored decision traces; assignment explanation on the case.
- Simulator with synthetic profiles; saved test scenarios as release evidence.
- Manual assignment, reassignment before the first attempt, and explicit re-evaluation of pending cases.

## Exclusions
- Risk scoring inferred by a model. A risk profile is either a supplied input variable or a derived fact defined as a decision table (F004, FR-PRG-004).
- Reassignment after an attempt exists, and resuming answers across attempts (OD-011; see RS-4 and RS-6).
- Time-relative conditions ("within the last 30 days").
- Scheduling, eligibility windows and contact policy (CP-08).

## Design references
[configuration-authoring.md](../../02-architecture/configuration-authoring.md) §4 (fact registry), §6 (conditions, rule semantics, conflicts, traces, simulator, reassignment RS-1..RS-8), §8.3 (validation), §12 (hold and withdrawal), §13 (controlled codes); [assignment-rule-document.v2](../../04-contracts/program-schemas/assignment-rule-document.v2.schema.json).

## Functional requirements
FR-ASN-001..003 keep their approved identifiers; their statements are restated precisely. The others are new. In the interface this feature is called **Survey selection** and the stored decision is shown as **Why this survey**.

| ID | Statement |
|---|---|
| FR-ASN-001 | A rule set for a program version holds ordered rules, each a typed deterministic condition over that program version's input variables, derived facts and case facts, selecting one `survey_code`. Evaluation selects that survey's published version. Nothing is composed at assignment time. |
| FR-ASN-002 | When an intake request names a survey, it is used only if the rule set allows explicit requests and lists the code; otherwise the request is rejected. A requested code is never silently replaced. New rule sets have explicit requests disabled; enabling them is a warning acknowledged by the maker and visible to the checker. Version-1 rule documents keep their CP-02 behaviour. |
| FR-ASN-003 | The assignment pins program version, survey version, rule-set version and a configuration hash. Later publishing never changes an existing assignment. |
| FR-ASN-004 | Conditions support comparison operators appropriate to each type (equality, membership, ordering and ranges for integers, decimals and dates, boolean tests, array containment and counts, presence tests) combined with AND, OR and NOT to a bounded depth. Operators and values are type-checked when the rule set is validated. |
| FR-ASN-005 | Evaluation is deterministic: explicit request, then enabled rules in unique priority order with first match, then the default. A rule whose condition is unknown either blocks (case left pending, default) or is skipped, as configured per rule. With no match and no default survey the case is left pending with a reason code. |
| FR-ASN-006 | Validation reports duplicate priorities, unreachable rules, targets outside the allow-list or without a compatible survey version, possible unknown inputs, overlapping rules (information) and a pending default (warning). Saved test scenarios must all pass before freeze. |
| FR-ASN-007 | Every evaluation for a case stores an append-only decision trace (rule results, leaf results, derived-fact codes, outcome and basis or pending reason) without any input value. The case screen explains the assignment from the stored trace. |
| FR-ASN-008 | The simulator evaluates a synthetic profile against a chosen rule set in any state and shows which rules matched, which did not and why, including values, lower-priority matches and the selected survey version or pending reason. It persists nothing. |
| FR-ASN-009 | An authorised supervisor assigns a pending case or reassigns a ready case that has never had an attempt, by re-evaluation or by choosing an allow-listed survey, with a reason code. Re-evaluation uses the rule set and schema of the case's pinned program version and never a newer schema; a survey incompatible with that program version is not selected. A re-evaluation that still selects no survey returns HTTP 200 with the pending reason. The previous assignment is superseded, never altered, and both are audited. Publishing never reassigns; pending cases are re-evaluated only by an explicit command. |
| FR-ASN-011 | A checker can place a hold on, release, or withdraw a published survey version without changing its content. Held and withdrawn versions are never assigned; affected open cases are listed and flagged; a check function reports whether a case's pinned version may be executed (its use at call start is a mandatory gate for CP-05 and CP-08); remediation is by authorised reassignment or cancellation; every action is audited. |
| FR-ASN-012 | The stored decision for a case separates a summary (rule results, outcome, names of missing fields) readable with case access from protected condition-level detail readable only with context access. Neither contains input values. Simulator results show the synthetic values entered and are never stored. Saved scenarios must cover each enabled rule, the default, a missing input, each reported overlap and, where explicit requests are enabled, a non-permitted request. |
| FR-ASN-010 | Version-1 rule documents (allow-list and default) remain valid with unchanged behaviour. CP-02 intake results for the seeded configuration are unchanged. |

## Interfaces
- API: rule-set operations, `simulateAssignment`, `assignCase`, `listCaseAssignmentDecisions`, `getCaseAssignmentDecisionDetail`, `reevaluatePendingCases` and the survey hold and withdrawal operations in [openapi.yaml](../../04-contracts/openapi.yaml) 0.4.0-proposed (`x-checkpoint: CP-03`).
- UI: Assignment rules (per program), Simulator, and the "Why this survey" panel and assign/reassign dialog on the case detail page.

## Error and recovery expectations
As F004. Assignment commands use the case `row_version`; a stale version returns 409 `VERSION_CONFLICT` with no change. An evaluation failure during intake never loses the request: the case is created PENDING_ASSIGNMENT with a reason code, as in CP-02.

## Completion gate
[acceptance-criteria.md](acceptance-criteria.md) and [test-scenarios.md](test-scenarios.md). RS-1..RS-8 were approved by the owner on 1 Jan 2027 with amendments (configuration-authoring.md §6.7, §12).
