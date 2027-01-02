# CP-04 planning review — risks, gaps, limitations and consistency

Revision 0.2.0, 2 Jan 2027: updated after the owner's decisions of 2 Jan 2027 ([record](CP-04-owner-decisions.md)). Revision 0.1.0, 1 Jan 2027. Specification review report for the CP-04 planning package (stored here as CLAUDE.md requires). Nothing is implemented. Findings are the agent's; decisions are the owner's.

## 1. Consistency with CP-03 acceptance and handover
Each row of the handover's §4 ("interfaces and guarantees that conversation execution must consume") against this package:

| # | CP-03 guarantee | Where CP-04 honours it |
|---|---|---|
| 1 | Exact pinned survey version | Architecture §6.1, §8; data `survey_runs.survey_version_id`, `assignment_id`, `configuration_hash`; AC-F006-007 |
| 2 | Frozen module and style content in one document | The compiler reads only `definition_document`; AC-F006-007, 025 |
| 3 | Compiled routing and `condition.v1` | State ids = graph node ids; the existing evaluator only; AC-F006-022, 023. No `survey-definition.v3` needed |
| 4 | Versioned context and calculated facts | `evaluate_derived` on the pinned program version; unresolved has no value; AC-F006-017 |
| 5 | Field-sharing and verification restrictions | Compiler §6 V-1..V-10; AC-F006-027, 028 |
| 6 | Mandatory-question coverage | Completion gate; AC-F006-005, 019 |
| 7 | One opening, verification, closing; fixed handlers | AC-F006-010..015 |
| 8 | Hold and withdrawal check at start, same transaction | Architecture §8; AC-F006-008 |
| 9 | Superseded pinned versions remain valid | AC-F006-008 |
| 10 | Response revisions, answer statuses, three results separate, flags are candidates | Data §3.4, §5; AC-F006-018, 035, 038 |

The handover's "things CP-04 must not assume" are respected: no wording is treated as approved; the preview is not treated as a model simulation; ADR-005 and ADR-007 stay provisional; no answer carry-over (Q4-10); no relay, queue or worker is used.

## 2. Conflicts between existing requirements: resolved by the owner on 2 Jan 2027
C-1..C-10 are tabulated in [conversation-execution.md](../../02-architecture/conversation-execution.md) §12 with their resolution.

| Conflict | Resolution |
|---|---|
| C-1 handover disposition; C-2 time-limit disposition | `INCOMPLETE` for both; end reasons `HUMAN_HANDOFF`, `MAX_DURATION` (Q4-3) |
| C-3 failed completion check; C-4 declined essential question | `INCOMPLETE`; and `UNVERIFIABLE` with verification status independent (Q4-4) |
| C-5 opt-out | Record and end; no suppression service in CP-04; mechanism before operational outbound calling (Q4-2) |
| C-6 "not a good time" | Polite early ending; derived snapshot state stays (Q4-6) |
| C-7 tool list | Eight tools, provisional (Q4-8) |
| C-8 sequence | P4-1 option A |
| C-9 run without attempt; C-10 per-state prompt versus three modes | Approved as proposed (D4-04, D4-07) |

**One residue in accepted code.** C-1 and C-2 are differences inside accepted CP-03 code (`model.HANDLER_DISPOSITIONS` versus `preview.DISPOSITIONS`). They affected nothing in CP-03 because no conversation was executed. After Q4-3, two values of `HANDLER_DISPOSITIONS` contradict the owner's decision. Aligning them (and the one unit test that lists them) is proposed as a named item of CP-04C and awaits the owner's confirmation with the M1 authorisation; no code was changed by this package.

**A new, deliberate difference from the CP-03 preview.** The engine ends a conversation as incomplete when a mandatory question is unclear or its applicability could not be decided; the static preview does not evaluate completion and shows the walk reaching the closing. This is documented (architecture §4.7) and is the stated exception in AC-F006-052. The preview is not changed.

**Found in Milestone 1 (2 Jan 2027).** C-11: the accepted CP-03 preview treats an unresolved calculated field as a value, so a section that depends on it is shown as "does not apply"; the engine records "could not be decided", as the approved rule requires. Not resolved: it needs the owner's decision (architecture §15, finding F-1; evidence §9).

## 3. Gaps
| # | Gap | Effect | Proposal |
|---|---|---|---|
| GAP-1 | No language understanding without a model | Typed free text is matched exactly or is "unclear" | Answer buttons in the Playground; stated plainly on the screen (D4-12) |
| GAP-2 | The frozen graph has no node for "not a good time" at the opening, though the style has the wording and the preview the ending | The snapshot would differ from the graph | One derived state pair in the snapshot, documented and tested; Q4-6 |
| GAP-3 | Inactivity and maximum-duration timers need a voice runtime | Cannot occur by themselves in a text test | Engine handles the events; the Playground raises them by hand; timers in CP-05 |
| GAP-4 | An opt-out cannot be honoured on later calls | Recorded only | Suppression with CP-08; Q4-2 |
| GAP-5 | Conversation styles have no dedicated message for "could not verify" | The ending after a failed verification has no authored wording | Needs a style field or a decision to reuse the refusal wording; part of OD-002. Until then the synthetic fixtures use a placeholder. A new optional style field would be a `conversation-profile` schema revision, so it is **not** proposed inside CP-04 |
| GAP-6 | `evidence_required` cannot be satisfied in text: there is no transcript or recording | The completion gate cannot check evidence | In CP-04 the requirement is recorded as "not available in text simulation" and does not block a test; enforced from CP-05. FR-CON-005's evidence clause is therefore only partly testable in CP-04 |
| GAP-7 | Remedial explanations (BEH-007) are authored with a trigger condition; when exactly they are delivered relative to recording the answer is not specified | Order of wording | Proposed: after the answer is accepted, before the next question, as part of the directive; to confirm in M1 |
| GAP-8 | Languages: English only (OD-005) | BEH-003 cannot be tested beyond "unsupported language → handover" | As is |
| GAP-9 | `candidate_flags` for Yes/No are authored as `yes_candidate_flag` / `no_candidate_flag`; for choices per option. Number and free-text answers have none | No candidate for those types | As authored; evaluation is CP-06 |

## 4. Risks
| # | Risk | Likelihood / impact | Mitigation |
|---|---|---|---|
| R-1 | SPIKE-01 shows a provider cannot update instructions mid-session | Medium / medium | The directive already travels in every tool result, so no mode depends only on pushed updates; fallback table in the spike proposal §7 |
| R-2 | A model given the full workflow talks about withheld or not-applicable questions | Unknown until tested / high for compliance | V-5 staged release; opaque aliases and provider-form conditions (V-11, V-12); STEP_BY_STEP is the approved default; measured in the spike (Q10, Q11) |
| R-3 | The engine and the accepted preview drift apart | Medium / medium | Shared functions and the parity suite (D4-03, AC-F006-052) |
| R-4 | Corrections with position recomputation behave unexpectedly for authors | Low / medium | Forward-only routes make the replay deterministic; S-08; can be switched off by decision D4-09 |
| R-5 | The Playground becomes a technical tool that business users avoid | Medium / high | FR-CON-017 and AC-F006-053..057 are acceptance criteria; advanced area closed and permission-gated; mockup review from a compliance user's seat |
| R-6 | Encrypted answers make later reporting harder | Certain / low now | Accepted consequence of ADR-017; any projection is a later, separate decision |
| R-7 | Append-only test data grows with no purge | Low in CP-04 | Synthetic only; retention decision Q4-12 before real data |
| R-8 | One shared database credential can bypass immutability triggers | Known (ADR-016) | Unchanged development limitation; CP-09 |
| R-9 | Disposition decisions (Q4-3, Q4-4) arrive late | Medium / medium | Marked blocking for M1; the mapping is one table in one module, so a late change is contained |
| R-10 | Test content is mistaken for approved wording | Medium / high | Every survey, snapshot, run and screen carries "Test only"; placeholders are visibly marked |
| R-11 | Scope creep toward the Test Lab (suites, saved test packs, regression) | Medium / medium | Excluded in the plan §2; the Playground has single tests and a recent-tests list only |
| R-12 | Prompt-size estimates are read as measurements | Medium / low | Labelled "approximate" in the schema, the API and the screen; measured values only from the spike |
| R-13 | Even with aliases, the shape of the workflow (how many states, which are mandatory, how they connect) is visible to a model before verification in the two full-workflow modes, and a survey's shape is weakly informative because the survey was chosen from the customer's details | Low / medium | Stated plainly in compiler §6. STEP_BY_STEP shows nothing beyond the current turn and is the default; full-workflow modes are for experimentation. If the residual is unacceptable for a survey, the structure of post-verification states can also be withheld until release (a one-line change of the projection, at the cost of the model knowing nothing of the conversation's length) |
| R-14 | Stricter handling of unknown applicability makes some existing synthetic conversations end as incomplete where the preview shows them reaching the closing | Certain for the affected paths / low | Only where a **mandatory** question's applicability is unknown (in the fixtures: the replacement question when the customer declines the question before it, S-13). Authors already get the linter warning and can write an explicit rule. Documented exception to preview parity |

## 5. Limitations of this planning package
- One snapshot example, written by hand and checked against the existing graph compiler for one survey. The insurance surveys were not written out; real snapshots for every fixture are an M1 deliverable (R4-6, AC-F006-062).
- Expected results of the twelve scenarios were derived by reading, not by running.
- No sizing for the larger surveys, no performance estimate, no accessibility test of the mockups.
- The tool and context contracts have not been tried with any model.
- Token counts are a characters ÷ 4 estimate.
- After the owner's decisions, ten existing documents were updated for sequence, gates, status, the `call.test` description and the approved Playground entry (plan §9). The remaining document changes are made in the batch that implements them.

## 6. Final review checks (actual results, 2 Jan 2027, after the amendments)

| Check | Result |
|---|---|
| Every acceptance criterion has a test scenario with the same number | 69 criteria, 69 scenarios, identical numbering 001..069, each scenario names its criterion (script) |
| Every identifier used in the package is defined in it or in the existing specifications | Checked by script over the 24 new or amended documents: FR-CON (17), D4 (14), Q4 (13), R4 (7), GAP (9), C (10), R (14), V (13), S (15) all defined where used; every CP00, OD, BEH, SUR, ADR and AC-F004 identifier cited exists in the existing specifications |
| Every relative link in the new and amended documents resolves | 166 relative links, none broken (script) |
| JSON examples parse and validate | 71 of 71 checks passed (plan §11) |
| Owner decisions reflected consistently | Script and search: the three access tiers and their permissions appear in the architecture, compiler specification, contracts, plan, decisions record, journeys and navigation; `MANDATORY_UNRESOLVED`, `CALL_ID_CONFLICT` and `NOT_AVAILABLE_IN_SIMULATION` appear in the architecture, data model, criteria and scenarios; no document still describes a workflow view inside the advanced area, a decision as pending that was decided, or twelve scenarios or 57 criteria. Search for proposal-stage wording found one stale scenario range, corrected |
| All three delivery modes use the same engine | By construction: the mode is an argument of the context builder only. Example check: identical directive in step-by-step and hybrid; identical standing instructions in all three. Behavioural equivalence is a planned test (AC-F006-031, 032), not a result |
| Mockups revision 2 reviewed against the design system | Revision 2: ten frames rendered in Chromium at 1440 px, the four standard screens also at 1024 and 390 px; no console error; no page overflow; inspected by eye. Existing tokens and component styles only. Accessibility checks, the 1280 and 1920 px widths and a real long conversation were not run on the static mockups |
| Accepted CP-01..CP-03 functionality changed | None. Documents touched outside the CP-04 package: roadmap, four checkpoint files, the `call.test` description, navigation, screen inventory, CLAUDE.md, README.md. No code, no contract (`openapi.yaml`), no schema of CP-03 |
