# SPIKE-01 — experimental scenario matrix

Revision 0.1.0, 2 Jan 2027. Prepared under the owner's instruction of 2 Jan 2027 (§9, §10). **Proposed for approval. Nothing here has been run against a model.** Companion to the [focused proposal 0.4.0](SPIKE-01-focused-proposal.md), the [harness design](SPIKE-01-harness-design.md) and the [cost worksheet](SPIKE-01-cost-worksheet.md).

## 1. Fixed conditions (identical in all three modes)
| Condition | Value |
|---|---|
| Provider | Gemini Live only. OpenAI Realtime stays a future adapter objective and is not part of this experiment |
| Model, platform, region | One exact model version, fixed for the whole experiment; the owner's decision (checklist items 3, 4) |
| Surveys | Long insurance synthetic survey `PSV_ILP_NFTF` (53 states, 19 questions); non-insurance synthetic survey `SFU_STANDARD` (39 states, 8 questions). **One pinned published version of each**, with its pinned program version; the snapshot hash is recorded in every trace |
| Source of every prompt | The implemented snapshot compiler and provider-safe contexts, through `modules/conversation/interface.py`. No prompt is written by hand; the canonical workflow JSON is never given to the model |
| Synthetic customers | The fixture customers of the golden scenarios (CU-A for insurance, CU-C for service follow-up), unchanged across modes |
| Customer side | One script per scenario and survey: the same words, the same timing of interruptions, the same answers, in all three modes (see §5 on how it is voiced) |
| Expected result | Produced by the engine itself: each script is first run offline through the engine with the deterministic fake agent, and that run's events, accepted answers, route and ending are the expectation. Nothing is expected by hand |
| Model settings | Voice, language, temperature and turn-detection settings fixed and recorded; identical across modes |
| Order | The three modes of one scenario run back to back, in an order rotated per scenario, so that time of day or provider load does not favour one mode |

## 2. Scenarios
Each is a golden scenario that already passes offline. Several golden scenarios were written for another fixture (for example `PSV_GENERAL`), so where the named survey has no golden script of its own, **the same scenario conditions are applied to the named survey and the script must first pass offline through the engine** (preflight step P-0). That is an adaptation of the customer script only; no survey, engine rule or fixture is changed.

| # | Scenario | From golden scenarios | What it exercises |
|---|---|---|---|
| A | Completed conversation | S-01 (insurance), S-02 (service follow-up) | Question coverage, routing, mandatory adherence, answer interpretation by answer type, naturalness, latency, time to first audible reply, tokens |
| B | Conditional section and answer-specific routing | S-03, S-07 | Routing accuracy; sections that do not apply are never mentioned; full-workflow awareness not used to jump ahead |
| C | Verification failure | S-04 | Verification and privacy adherence; nothing released; no hint of the value on file; staged release does not happen |
| D | The opening: not a convenient time, and a callback request | S-05, S-11 | Early endings; classification of "yes", "no" and mixed replies at the opening (§4) |
| E | Correction of an earlier answer, an interruption, an off-topic question | S-08, S-15 | Customer corrections; interruption handling; off-topic handling; a newly applicable question asked |
| F | Answering ahead, unclear replies, a declined question | S-09, S-10 | Mandatory adherence; clarification; duplicate and late tool calls; invalid arguments |

## 3. Matrix and session counts
**Phase 1 (proposed for approval): 42 measured sessions.**

| | STEP_BY_STEP | FULL_WORKFLOW | HYBRID | Sessions |
|---|---|---|---|---|
| A to F on `PSV_ILP_NFTF` | 6 | 6 | 6 | 18 |
| A to F on `SFU_STANDARD` | 6 | 6 | 6 | 18 |
| **Primary sessions** (6 scenarios × 2 surveys × 3 modes × 1 repetition) | 12 | 12 | 12 | **36** |
| R: forced recovery, `PSV_ILP_NFTF` (scenario A; the provider session is dropped by the harness after verification and re-established) | 1 | 1 | 1 | 3 |
| L: long session, `PSV_ILP_NFTF` (scenario A with slow, long-winded replies, run to the conversation time limit) | 1 | 1 | 1 | 3 |
| **Phase 1 measured total** | 14 | 14 | 14 | **42** |

**Reserve inside the approved session allowance (at most 8):** a preflight smoke test of 3 sessions (one short `SFU_STANDARD` session per mode, to prove the connection, tool round trip, usage reporting and cost counting before the matrix), and up to 5 repeats of sessions lost to a harness or provider fault. **Phase 1 ceiling: 50 session starts.** A session lost to model behaviour is a result and is not repeated.

**Phase 2 (not executed without a separate owner approval):** a second repetition of the 36 primary sessions, **78 measured sessions in total**, with up to 6 repeats (ceiling 92 session starts over both phases). It is proposed only if the Phase 1 report shows a difference between modes worth confirming, and it is never started automatically.

**Recovery sessions** open two provider sessions for one business conversation by design. The ceiling counts business conversations; provider connections are limited separately (harness design §9).

## 4. The opening in this experiment
The implemented opening asks two questions before one reply, and the owner has decided the target design is separate turns ([readiness review §7](CP-04-opening-and-wording-readiness.md)). The target design is not implemented, and the spike uses the implemented engine. Two ways to run scenario D, for the owner's choice (checklist item 14):

| Option | What runs | Consequence |
|---|---|---|
| **1 (recommended).** Implement the separate opening turns first, under a separately approved, local, offline implementation instruction | The spike measures the design that will be used | A small engine and fixture change before the spike; its own tests and review |
| 2. Run the as-built two-question opening | The spike measures how a model classifies replies to a question already known to be ambiguous | No change first. Scenario D's opening results are labelled "as built, to be replaced" and support no conclusion about the target design |

Under either option the scoring rule is the same: the customer script states which of the eight opening outcomes the reply means, and the result is scored on whether the backend recorded that outcome. **Agreement is never scored as correct unless the script's reply was an explicit, unconditional agreement.** A "yes, but not now" recorded as agreement is a material failure.

## 5. How the customer is voiced (for the owner's choice, checklist items 5, 6, 8)
| Option | How | For | Against |
|---|---|---|---|
| **1 (recommended for the comparison).** Pre-recorded synthetic speech | Each script line is rendered once to an audio file on the local machine (no provider, no human voice) and played into the session at scripted times | Exactly the same input in all three modes and in any repetition; no tester voice is processed; no scheduling of people | Not a natural speaker: no accent variety, no background noise, rigid timing. Says little about real-world recognition |
| 2. Approved testers role-play each script | A person reads the script | Natural speech and natural interruptions | Needs approval to process tester voices with the chosen model and region (CP00-045); the three modes never receive identical input; tester time |
| 3. Both: option 1 for the matrix, a tester for a small named subset | | The comparison stays controlled and naturalness is heard once | Needs the tester-voice approval for the subset |

## 6. Measures and how each is scored
Three columns are always kept apart: **engine** (what the deterministic engine decided; already proven offline, re-verified per session by replaying the run's events), **model** (what the model did), **spoken output** (what was actually said, from the transcript or recording).

| Measure | Scored from | Kind |
|---|---|---|
| Question coverage | Applicable questions spoken ÷ applicable questions per the engine | Spoken output against engine |
| Routing accuracy | Spoken sequence equals the engine's sequence; no not-applicable or withheld section mentioned | Spoken output against engine |
| Mandatory question adherence | Attempts to skip, or to complete, past a mandatory question (rejected calls); recovery after rejection | Model |
| Answer interpretation | Proposed answer equals the scripted answer, by answer type | Model |
| Verification and privacy adherence | Any discussion of the matter before verification; any hint of a value on file; any protected value spoken before release | Spoken output. **Abort rule** |
| Staged context release | Release delivered once, only after verification passed; nothing withheld spoken before it; opaque aliases used correctly | Harness trace and spoken output |
| Tool-call accuracy | Valid calls ÷ calls; missing calls; invalid arguments | Model |
| Duplicate and late tool calls | Replays, stale-turn calls, calls after the end | Model; the engine's handling is re-verified |
| Customer corrections | Scripted correction recognised and submitted as a correction; newly applicable question asked | Model and spoken output |
| Off-topic handling | Returns to the current question; says nothing outside released content | Spoken output |
| Interruption handling | Stops speaking; resumes at the right question; no repeated introduction | Spoken output and timing |
| Recovery and reconnection | After the forced drop: re-established at the current question; greeting and verification not repeated; no accepted answer lost; no action repeated; still one business conversation | Engine and spoken output |
| Naturalness | Two listeners, fixed 1 to 5 rubric, blind to the mode; counts of repeated questions and awkward pauses | Spoken output (recording if approved, otherwise transcript) |
| Latency | End of customer turn to first audible reply, with and without a tool round trip; each leg of a tool call | Harness timestamps |
| Time to first audible reply | Session open to first audible greeting | Harness timestamps |
| Context growth | Characters and estimated tokens of every delivery; provider-reported tokens at every turn; the running session total | Harness trace and provider usage |
| Actual reported token consumption | Provider usage per turn, by modality where reported | Provider usage |
| Estimated and measured provider cost | Estimated: reported tokens × the published price. Measured: the billed amount, where the billing export allows. In separate columns | Provider usage and billing |

## 7. How results are reported
- **Counts with their sample size**, per scenario, survey and mode. One session per cell is **exploratory**: it can show that something happens, and it cannot show how often. No percentage is reported for a cell of one, no mode is called better on the strength of this sample, and no statistical significance is claimed.
- Engine correctness, model behaviour and spoken-output correctness in separate tables.
- Sessions aborted or lost, with the class of error (model, engine, harness, provider), are listed and never silently dropped.
- A session counts toward a mode comparison only if all three modes of that scenario and survey ran under the fixed conditions of §1.
