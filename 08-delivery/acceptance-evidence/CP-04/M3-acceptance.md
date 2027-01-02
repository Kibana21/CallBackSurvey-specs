# CP-04 Milestone 3 — formal acceptance record

| | |
|---|---|
| Date | 2 Jan 2027 |
| Milestone | CP-04 Milestone 3 (batches CP-04F, CP-04G): the Conversation Playground, the saved-customer list and the additive test-API members, as refined by the Milestone 3 closure |
| Decision | **ACCEPTED by the owner for local synthetic functional use only** |
| Authority | Owner instruction of 2 Jan 2027, "CP-04 Milestone 3 acceptance, owner decision closure and final SPIKE-01 preparation", §2 ("I accept CP-04 Milestone 3 for local synthetic functional use only. Record this acceptance formally."). Transcribed by the agent; the owner's message is the authority if this record differs |
| Decisions record | [CP-04-owner-decisions.md §13](../../reviews/CP-04-owner-decisions.md) |
| Evidence accepted | [M3-closure.md](M3-closure.md) and [M3-evidence.md](M3-evidence.md), **as delivered and not rewritten**; [M3-api-examples.md](M3-api-examples.md), [M3-closure-api-examples.md](M3-closure-api-examples.md) |
| Repositories | Specs on commit `3f3a569`, backend on `10e685a`, frontend on `4987edd`, each with uncommitted working-tree changes (Milestones 1 to 3, the closure, and this documentation). Nothing was staged, committed or pushed. No revision identifier was invented |

## 1. What the acceptance is
The owner reviewed the Milestone 3 closure evidence, the revised Playground screenshots, the conversation execution architecture, the opening and wording readiness review and SPIKE-01 focused proposal revision 0.3.0, and is satisfied with the overall direction and the refined business user experience. Milestone 3 is accepted **for local synthetic functional use only**.

## 2. What the acceptance is not
This acceptance is **not**:
- production approval;
- compliance approval;
- real customer data approval;
- approval for real telephone calls;
- approval for provider integration;
- confirmation of actual business user UAT.

**CP-04 as a whole remains not accepted.** Milestone 4, SPIKE-01 and CP-05 are not started and not authorised. No further substantial redesign of the Conversation Playground is to be initiated.

## 3. Regression evidence relied on (reported in the closure; not re-run for this record)
The figures below are the final gates of the Milestone 3 closure, as reported in [M3-closure.md §13](M3-closure.md) with their logs. **No test was run in preparing this acceptance record**, and the historical results are preserved, not restated as new.

| Gate | Reported result (closure, 2 Jan 2027) |
|---|---|
| Backend (`make check`) | 867 passed |
| Frontend (`pnpm check`) | 204 passed |
| Browser (`pnpm e2e`) | 78 passed, with clean leak scan |

## 4. Limitations acknowledged by the owner (not blockers for this acceptance; **not resolved**)
| # | Limitation | Status |
|---|---|---|
| L-1 | The loading skeleton was not captured in a browser | Open; not resolved |
| L-2 | Choice codes are displayed without business labels where no labels exist (for example "NFTF") | Open; future additive configuration enhancement recorded (decisions record M3-A5) |
| L-3 | The hold status is shown only after a survey is selected | Open; not resolved |
| L-4 | No actual Standards and Compliance user UAT has taken place | Open; the walkthroughs were developer walkthroughs through synthetic personas |
| L-5 | The recent tests list is limited to eight | Open; not resolved |
| L-6 | Known limitations of the deterministic typed-answer simulation (for example a typed "yes" at the opening check is treated as unclear) | Open; not resolved |

The other limitations of [M3-closure.md §20](M3-closure.md) stand as written there.

## 5. Decisions given with the acceptance
Recorded in full in the [decisions record §13](../../reviews/CP-04-owner-decisions.md): the Standards and Compliance persona (synthetic demonstration only), the business vocabulary ("Published"), program field value labels (future), the opening conversation decisions, the context-budget architecture decisions, the SPIKE-01 experimental scope in principle, and the fifth temporary CP00-001 exception for this documentation exercise.

## 6. State after this record
| Item | State |
|---|---|
| CP-04 Milestones 1, 2, 3 | Accepted for local synthetic functional use only |
| CP-04 Milestone 4 | Not started; not authorised; needs the approved SPIKE-01 report |
| CP-04 | **Not accepted** |
| SPIKE-01 | Not started, not executed; scope approved in principle; **execution not authorised** ([approval checklist](../../reviews/SPIKE-01-owner-approval-checklist.md)) |
| CP-05 | Not started; not authorised |
| CP00-001 | Open and unremediated. The fifth temporary exception covered only this documentation and readiness package and expired at its delivery. No exception is in force |
