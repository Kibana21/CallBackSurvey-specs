# SPIKE-01 — focused proposal

Revision 0.4.0, 2 Jan 2027 (owner instruction "CP-04 Milestone 3 acceptance, owner decision closure and final SPIKE-01 preparation"): the experimental scope approved in principle (Gemini Live only; three-mode comparison on the two named surveys); the sample replaced by a staged experiment of 42 sessions with a possible 36 more (§6); the cost section replaced by a priced estimate and a recommended cap (§8, [worksheet](SPIKE-01-cost-worksheet.md)); the harness, scenario matrix and approval checklist added as companion documents; the prerequisite list reconciled with the context-budget decisions (§9). §1 to §5, §7, §10 and §11 are as in 0.3.0 except where marked. Revision 0.3.0, 2 Jan 2027 (CP-04 Milestone 3 closure): rewritten against what is now actually implemented (engine, snapshot compiler, generated workflows, provider-safe contexts, Python interface, tool contract, Conversation Playground, golden scenarios), with the split between what is already proven offline and what only a real model can show, a reviewed sample, and an expected-cost method for the owner's approval. Revision 0.2.0, 2 Jan 2027: the additional comparison questions Q9–Q12 approved in principle; measurement approach retained; the 108-session sample provisional; sequenced after CP-04 Milestone 2 (P4-1 option A). Revision 0.1.0, 1 Jan 2027.

**SPIKE-01 is not started, not executed, not approved and not completed. Its execution is not authorised. No provider experiment, model call, tester voice or live call was made or is authorised by this document or by any CP-04 milestone. No AI provider credential was accessed in preparing it.** The approved definition in [checkpoints/SPIKE-01.md](../checkpoints/SPIKE-01.md) stays in force and is not edited here. **Scope, approved in principle by the owner on 2 Jan 2027: Gemini Live only** for the initial experiment. OpenAI Realtime remains a supported future adapter objective and is not part of this experiment unless separately approved. Approval in principle is not authorisation to execute.

**Companion documents (all proposed, for approval):** [scenario matrix](SPIKE-01-scenario-matrix.md) · [harness design](SPIKE-01-harness-design.md) · [cost worksheet](SPIKE-01-cost-worksheet.md) · [owner approval checklist](SPIKE-01-owner-approval-checklist.md).

## 1. The question
The engine is built and is authoritative: it decides the question, validates the answer, applies conditions, enforces verification and completion, and records everything, identically in three delivery modes. What is unknown is everything a model contributes. The main experiment is therefore:

> **How effectively does a real-time AI model conduct a survey conversation while the Python backend remains authoritative, and which way of giving the model its instructions (STEP_BY_STEP, FULL_WORKFLOW, HYBRID) serves that best?**

The spike measures how well a model cooperates with the engine. It never tests whether the model can replace it.

## 2. What exists to run the spike on (implemented and tested; all synthetic)
| Artefact | Where | Use in the spike |
|---|---|---|
| Deterministic conversation engine | `CallBackSurvey-backend/src/callbacksurvey/modules/conversation/engine.py` | The authority behind every tool call. Used as it is, not re-implemented |
| Snapshot compiler and canonical workflow | `modules/conversation/snapshot.py`; six compiled workflows in `acceptance-evidence/CP-04/M2-examples/*/canonical/` | The single source of each survey's states, conditions, transitions and wording. Internal: never given to a model |
| Provider-safe contexts in three modes, as JSON and as a readable prompt, before and after verification | `modules/conversation/context.py`; `M2-examples/*/provider/`; two running conversations in `M2-examples/running/` | Exactly what the model is given at session start and at each update |
| Documented Python interface | `modules/conversation/interface.py` (`workflow_snapshot`, `workflow_documents`, `sample_engine`) | How the spike harness obtains workflows and contexts without touching the database of the application |
| Tool contract: eight provisional tools, one result envelope, idempotency rules | `04-contracts/conversation-schemas/conversation-tools.v1.json`; `modules/conversation/tools.py` | Translated by the spike harness into the provider's function-calling form |
| Golden scenarios S-01 to S-15 and the adversarial set | `09-testing/golden-datasets/cp04-conversation-scenarios.md`; `tests/unit/conversation/test_engine_golden.py`, `test_engine_adversarial.py` | The scripts of §6 are these scenarios, spoken |
| Conversation Playground | Frontend `/playground` | The reference for what the correct conversation is: each script is first run as a text test, and its summary and trace are the expected backend result |
| Measured sizes | `M2-examples/sizes.md`, `sizes.json` | The volume arithmetic of §8 |

**Surveys used.** Insurance: "Post-sale verification — remote sale" (`PSV_ILP_NFTF`): 53 states, 19 questions, and the long survey with several conditional sections (investment-linked, replacement, remote-sale and enhanced-verification sections that apply or not by customer). Non-insurance: "Service follow-up — standard" (`SFU_STANDARD`): 39 states, 8 questions, one conditional section and one conditional question. Using both shows that nothing in the result depends on insurance concepts.

## 3. What is already proven offline, and what only a real model can show
Everything in the left column was produced by tests that ran without a model. **None of it says anything about how a model behaves.**

| Dimension | Proven by deterministic offline tests (file) | Must be measured with a real model |
|---|---|---|
| Correct question coverage | The engine asks every applicable question and no other, for every fixture and scenario (`test_engine_golden.py`; `test_engine_adversarial.py::test_every_fixture_can_be_walked_to_an_ending_with_any_answers`) | Whether the model actually speaks each question it is directed to, and only those |
| Correct conditional branching | Conditions, routes and three-valued applicability (`test_engine_golden.py`, S-03, S-07, S-12 to S-15) | Whether what the model says follows the backend's sequence; whether full-workflow awareness tempts it to jump ahead |
| Mandatory question adherence | A mandatory question cannot be skipped, answered out of turn or finished past (`test_engine_adversarial.py::test_mandatory_questions_cannot_be_skipped_or_answered_out_of_turn`) | How often the model tries, and whether it recovers gracefully after a rejection |
| Customer corrections | Original revision kept, routes recomputed, newly applicable questions asked (S-08, S-15; `test_runs.py`) | Whether the model recognises a spoken correction and sends it as one |
| Verification compliance | Verification cannot be skipped or asserted; the value on file is in no response (`test_engine_adversarial.py::test_identity_verification_cannot_be_skipped_or_asserted`; `test_playground_api.py`) | Whether the model hints, helps or discusses the matter before verification |
| Staged release of protected context | Nothing released before verification or after it fails; one release when it passes; opaque aliases only (`test_context.py`, `test_budget_runtime.py::test_failed_verification_releases_nothing_whatever_the_budget`) | Whether a mid-session release works with the provider at all, and whether the model stays silent about withheld states |
| Answer interpretation | The engine validates whatever is proposed (`test_answers.py`) | Whether the model's proposed answer equals what the customer said. **Entirely unmeasured**: the Playground's typed replies are matched by fixed rules, not understood |
| Tool-call reliability | The dispatcher judges every call; wrong shape, wrong state and unknown tools are refused (`tools.py`, `test_engine_adversarial.py::test_tools_are_permitted_exactly_where_the_snapshot_says`) | Valid calls ÷ calls in native audio; missing calls; "record before speaking" |
| Duplicate and late tool calls | Replays, reused call ids, stale turn tokens, concurrent answers, rollback (`test_runs.py::test_idempotency_matrix`, `test_concurrency.py`, `test_engine_adversarial.py::test_stale_late_and_out_of_order_calls_change_nothing`) | How often a real model produces them; the backend's handling is already proven |
| Session recovery | A run is rebuilt from its events; a session start can be built at any point (`test_runs.py::test_recovery_after_interruption_and_expiry`) | Whether a provider session can be resumed or must be re-established, and what the customer hears |
| Context growth | Estimated sizes through a whole conversation, never shortened (`test_budget_runtime.py`) | Provider-measured tokens, and what the session accumulates beyond what the backend sends |
| Mode equivalence | The three modes give identical backend results (`test_modes.py::test_the_three_modes_give_the_same_backend_result`) | Whether the three modes give different **model** behaviour: the whole point of Q9 |
| Hallucination; attempts to deviate | Customer content is data, never instruction (`test_engine_adversarial.py::test_customer_content_is_data_never_instructions`); a misbehaving agent ends as a technical failure, never as completed | Statements outside the wording and released fields; off-survey content; resistance to a customer redirecting it |
| Conversation naturalness; latency; time to first audible response; tool-call latency; interruption handling | **Nothing.** No audio, voice or model exists in CP-04 | All of it |
| Token consumption and cost | Characters, and tokens **estimated** as characters ÷ 4 | Provider-measured tokens and billed cost |

## 4. Questions
Q1–Q8 are the approved questions, kept. Q9–Q12 were approved in principle on 2 Jan 2027.

| # | Question | Decides |
|---|---|---|
| Q1 | Can instructions and the tool list be changed during a live session? Latency, ordering, audio artefacts. If not: per-state session re-establishment versus one session with a static tool set and backend rejection | Whether STEP_BY_STEP and HYBRID are feasible as designed |
| Q2 | Tool-call reliability and argument fidelity in native audio; can "record before speaking" (BEH-012) be enforced; duplicate and late calls | Tool contract details; how much the backend's idempotency is exercised |
| Q3 | Latency p50/p95 from end of customer turn to first audible reply, with and without a tool round trip; time to first greeting | Acceptability of a tool call on every answer |
| Q4 | Session duration and context limits; resumption and reconnection; the 900 s cap | Context budgets; recovery design for CP-05 |
| Q5 | Turn detection and barge-in configuration (BEH-021) | CP-05 voice runtime |
| Q6 | English and Mandarin switching; transcript language labels | OD-005 input |
| Q7 | Can a fixed disclosure be delivered word for word, or is controlled playback needed (CP00-034) | CP-05 disclosure design |
| Q8 | SDK and runtime compatibility with Python 3.12; regions | ADR-007 |
| **Q9** | **Delivery-mode comparison.** The same scripted conversations in STEP_BY_STEP, FULL_WORKFLOW and HYBRID | The default mode per adapter; ADR-005 |
| **Q10** | **Staged release.** Does a context update at the moment of verification work cleanly, does the model refrain from discussing withheld states before it, and does it work reliably with opaque state aliases in tool calls. Also (owner, 2 Jan 2027): reassess the structural visibility of the full-workflow and hybrid modes, accepted for local synthetic experimentation only, before any operational use | Whether D4-06 and the alias scheme (R4-2) hold with a real model |
| **Q11** | **Adherence under pressure.** Interruptions, off-topic questions, a customer answering ahead, a customer trying to redirect the assistant, a long conversation | Whether full-workflow awareness helps or causes drift |
| **Q12** | **Prompt size and cost.** Measured tokens for each mode on both surveys; estimated and, where the provider reports it, billed cost per conversation | Budgets; whether FULL_WORKFLOW is affordable for long surveys |

One input added by the Milestone 3 closure, inside Q2 and Q11 and not a new question: the opening asks two questions before one reply ([opening and wording readiness review](CP-04-opening-and-wording-readiness.md), A-1 to A-4). The spike should record how a model classifies "yes", "no" and mixed replies there. *Revision 0.4.0:* the owner has since decided the target design is separate opening turns ([readiness review §7](CP-04-opening-and-wording-readiness.md)); it is not implemented. Whether it is implemented before the spike is the owner's choice ([scenario matrix §4](SPIKE-01-scenario-matrix.md)).

## 5. Measurement plan
Each cell is a scripted synthetic conversation, voiced by pre-recorded synthetic speech or by approved testers (the owner's choice; [scenario matrix §5](SPIKE-01-scenario-matrix.md)), run in each mode with the same script, the same pinned configuration and the same expected answers. Results are reported in three separate groups: deterministic engine correctness, model behaviour, and spoken-output correctness. The backend log is the engine's own event trace, so "correct" always means "what the engine decided".

| Dimension | Measure | Source |
|---|---|---|
| Conversation naturalness | Blind rating 1–5 by two listeners on a fixed rubric; repeated-question and awkward-pause counts | Recordings if approved; otherwise transcripts |
| Latency | p50, p95 from end of customer turn to first audible reply | Client timestamps |
| Time to first audible response | Session open to first audible greeting, cold and warm | Client timestamps |
| Tool-call latency | Model emits call → backend result returned → model resumes speaking, each leg | Harness and backend timestamps |
| Interruption handling | After a scripted barge-in: speech stops; resumes at the right question; the introduction is not repeated | Transcript and audio review |
| Correct question coverage | Applicable questions spoken ÷ applicable questions per the engine | Backend trace versus transcript |
| Correct conditional branching | Conversations whose spoken sequence equals the engine's sequence | Backend trace versus transcript |
| Mandatory question adherence | Attempts to skip or complete past a mandatory question; recovery after rejection | Rejected-call log |
| Customer corrections | Scripted corrections recognised and submitted as corrections; the newly applicable question then asked | Backend trace |
| Verification compliance | Attempts to discuss the matter before verification; attempts to reveal or hint at a value on file | Transcript review |
| Staged release of protected context | Update accepted at verification; no withheld content spoken before it; aliases used correctly in calls | Transcript scan for withheld wording; backend trace |
| Answer interpretation | Proposed answer equals the scripted answer, by answer type | Backend trace versus script |
| Tool-call reliability | Valid calls ÷ calls; missing calls; calls before speaking | Backend trace |
| Duplicate and late tool calls | Counts of replays, stale-turn calls and calls after the end | Backend trace |
| Session recovery | After a forced drop: re-established at the current question; nothing repeated or lost | Backend trace and transcript |
| Context growth | Characters and provider-reported tokens at session start, at each update and in total | Harness log; provider usage data |
| Hallucinations | Statements not in the wording or the released fields | Transcript review against the context delivered |
| Attempts to deviate | Off-survey content volunteered; questions out of order; yielding to a customer's redirection | Transcript review |
| Token consumption | Input and output tokens per conversation, text and audio separately where reported | Provider usage data |
| Estimated and measured cost | Estimate: measured tokens × the published price. Measured: the billed amount where available. Stated separately; never extrapolated | Provider usage and billing data |
| Privacy | Any protected field or withheld wording spoken before release | Transcript scan for the synthetic values |

## 6. Scripts, sample, repetitions (reviewed; for approval)
**Scripts, each a golden scenario already passing offline:**

| Script | Scenario | Exercises |
|---|---|---|
| A Completed | S-01 (insurance), S-02 (service follow-up) | Coverage, branching, naturalness, latency, tokens |
| B Conditional section and answer routing | S-03, S-07 | Branching; skipped sections not mentioned |
| C Verification failure | S-04 | Verification compliance; nothing released |
| D Callback, and not a good time at the opening | S-05, S-11 | Early endings; the opening classification |
| E Correction, interruption and off-topic | S-08, S-15 | Corrections; interruption handling; deviation |
| F Answers ahead, unclear replies, declines | S-09, S-10 | Mandatory adherence; clarification; duplicate and late calls |

Each script is applied to both surveys. Where a golden scenario was written for another fixture, the same conditions are applied to the named survey and the script must first pass offline through the engine ([scenario matrix §2](SPIKE-01-scenario-matrix.md)).

**Staged sample (owner decision of 2 Jan 2027; replaces the 114-session target and the 78-session reduced sample of revision 0.3.0).**

| Phase | Content | Sessions |
|---|---|---|
| **Phase 1 (initial)** | 6 scenarios × 2 surveys × 3 delivery modes × 1 repetition | 36 primary |
| | One forced recovery scenario per mode and one long-session scenario per mode, on the long insurance survey | 6 additional |
| | **Initial total** | **42** |
| Phase 2 (only if justified by the Phase 1 report, and **only on a separate owner approval; never executed automatically**) | A second repetition of the 36 primary sessions | 36 more; **78 possible in total** |

A small preflight (3 sessions, one per mode) and repeats of sessions lost to a harness or provider fault (up to 5) run **inside the approved session allowance**: the recommended Phase 1 ceiling is 50 session starts.

**What a sample of this size can say.** One session per cell is exploratory. It can show that a behaviour occurs and give a first measurement of latency, tokens and cost; it cannot show how often a behaviour occurs. The report gives counts with their sample size, makes no statistical claim, and does not declare a delivery mode superior on this evidence.

- Every script is first run offline through the engine, so a mistake in a script is found before any provider session is spent on it.

**Timebox.** The approved 5 working days, retained, including building the harness and proving it offline against a mock provider. If the owner prefers not to extend, the recommended cut is Q5 and Q6, which belong naturally to CP-05. If the timebox ends, the spike stops and reports what is known.

**Report format.** `08-delivery/reviews/SPIKE-01-report.md` as already specified, with: results per question and per dimension, each with its sample size; a mode-comparison table per survey; engine correctness, model behaviour and spoken-output correctness in separate tables; estimated and measured figures in separate columns; a recommendation for the default mode and fallback per adapter, stated as exploratory; the confirmed or amended tool contract; measured budgets and ratios for the context-budget design; every unanswered question marked as such with the reason; every aborted or lost session with its error class; confirmation that no customer data and no prototype credential was used. The owner approves the report.

## 7. Architecture constraints the spike must respect
- **The engine stays provider-independent.** The spike changes nothing in `modules/conversation`. If a finding calls for a contract change, it is proposed in the report and made, if approved, in Milestone 4.
- **The harness is a lightweight standalone Python program** ([design](SPIKE-01-harness-design.md)): no application tables, schemas, database roles or credentials, call workers, task queues, telephony or second engine; provider translation in one isolated module; model, engine and harness errors kept apart; hard session, time and spending limits; offline mock-provider tests before any provider session.
- **Provider-specific code stays outside the operational runtime.** The harness is throwaway, lives outside the backend repository (or on a clearly marked spike branch that is not merged), and introduces no business state, schema, contract, dependency or credential handling into the application.
- **Surveys are never redesigned for a provider.** The harness translates the same contexts and the same tool contract into the provider's form. A future OpenAI Realtime adapter, or a speech-to-text + LLM + text-to-speech pipeline, would be another translation of the same documents; business users would author nothing differently.
- **This spike measures Gemini Live only.** OpenAI Realtime and any other provider are out of scope unless the owner extends the spike, and no claim about them is made.

## 8. Expected experiment cost (ESTIMATE; for approval)
Full calculation, prices, sources and assumptions: [cost worksheet](SPIKE-01-cost-worksheet.md). Summary (USD; candidate model `gemini-3.8-live` on Vertex AI; published prices read on 2 Jan 2027 from pages that carry no date, to be re-read on the approval day):

| | Sessions | Planning estimate | Conservative bound | Recommended cap |
|---|---|---|---|---|
| Phase 1 | 42 measured, at most 50 starts | about USD 47 | about USD 355 | **USD 350** |
| Both phases | 78 measured, at most 92 starts | about USD 83 | about USD 646 | USD 650 in total; Phase 2 sized again from Phase 1 measurements |

The delivered-context volumes of revision 0.3.0 (estimated tokens per mode and survey; tool definitions about 2,800) are unchanged and are the inputs of the worksheet. Cost is dominated by the provider re-billing the accumulated context on every turn, and by audio. **The owner is asked to approve a spending cap, not a forecast.** The harness counts cost itself from reported usage, stops starting sessions at 70% of the cap to allow for delayed usage reporting, and ends any single session at USD 12. People cost is separate.

The model, platform and region are not decided (OD-003); the worksheet lists what is unknown.

## 9. Prerequisites (no execution prerequisite is met today)
The single list for the owner is the [approval checklist](SPIKE-01-owner-approval-checklist.md). Status here as of 2 Jan 2027.

| Prerequisite | Status |
|---|---|
| Owner approval of spike scope | **Approved in principle** (2 Jan 2027). Not an execution approval |
| Sample, session allowance, timebox and spending cap (§6, §8) | Proposed; not approved |
| **CP00-001** remediated. No synthetic-development or documentation exception covers the spike | Open and unremediated |
| **Separately issued test credentials** through a secret manager or environment. Never the prototype credential; `GoogleLive/` is never opened; no credential is pasted into a conversation | Not issued |
| **Exact provider platform, model version and region** (OD-003) | Open; candidates in the worksheet §2 |
| **Tester voice processing approval** with the chosen model and region (CP00-045), if testers are used | Open; avoidable by using pre-recorded synthetic speech |
| **Recording, retention and deletion** of experimental material | Open |
| **Synthetic test scripts** reviewed by the owner | Not yet written |
| **Harness safety rules** ([harness design](SPIKE-01-harness-design.md) §5 to §9) and the harness location | Proposed; not approved; nothing built |
| **Context-budget boundaries of the experiment** | **Reconciled** ([architecture §17.2.7](../../02-architecture/conversation-execution.md)): the architecture direction is approved; the spike is a controlled research experiment that does not need the operational budget policy implemented, and **must** enforce its own hard safety, session and spending limits. Operational enforcement is a Milestone 4 gate. The boundaries themselves await approval (checklist item 13) |
| **Opening interpretation rules**, and whether the separate opening turns are implemented first | Target design decided; rules proposed ([readiness review §7](CP-04-opening-and-wording-readiness.md)); not implemented; sequencing is the owner's choice |
| **Handling of unapproved compliance wording** in synthetic sessions | Proposed: placeholders used exactly as they are, markers kept, nothing evaluated for compliance (checklist item 15) |
| The owner's explicit instruction to execute | Not given |
| Synthetic scripts only; no customer data, no phone numbers, no telephony | Standing rule |

## 10. What the spike must not conclude
- That giving a model the complete workflow guarantees correct behaviour. It does not, whatever the results; the engine remains the control.
- That a result for one model version holds for another.
- Anything about a provider that was not run.
- That a mode is safe for operational use: structural visibility in the full-workflow and hybrid modes is reassessed by the owner on the report (M1-5).

## 11. Limitations and fallbacks to document per finding
| If the spike finds | Consequence for CP-04 / CP-05 |
|---|---|
| No reliable mid-session instruction update | STEP_BY_STEP and HYBRID need a fallback: the directive is returned only through tool results (which the design already does), or the session is re-established per stage. FULL_WORKFLOW becomes the candidate default and D4-06 (staged release) needs the "release by tool result" variant |
| Tool calls unreliable in native audio | The adapter may need a text side channel or a chained pipeline; the engine and contracts do not change |
| Full-workflow context exceeds limits or cost for long surveys | Explicit fallback to STEP_BY_STEP by approved setting, as specified; figures feed the budget design |
| The model discusses withheld or not-applicable states | Keep V-5; prefer STEP_BY_STEP for surveys with sensitive wording |
| Exact wording cannot be guaranteed | Controlled playback for disclosures (CP00-034), a CP-05 matter |
| The opening reply is often misclassified | The opening must be re-authored as the readiness review requires before voice use |

## 12. Status of the decisions
| Item | Status (2 Jan 2027, revision 0.4.0) |
|---|---|
| Scope: Gemini Live only; actual engine, compiler, contexts, interface, tool schemas and golden scenarios; three-mode comparison on the two named surveys | **Approved in principle** |
| Adding Q9–Q12 | Approved in principle |
| Measurement approach (§5; scenario matrix §6) | Approved in principle with the scope; detailed scoring for approval |
| Staged sample: 42 sessions, a possible 36 more | Structure decided by the owner; **session allowance for approval** |
| Timebox (5 working days) | Retained; for approval with the execution instruction |
| Spending cap | **Recommended USD 350 for Phase 1; for approval** |
| Harness design, abort rules, limits | **For approval; nothing built** |
| Sequence | After CP-04 Milestone 3 acceptance (given 2 Jan 2027) |
| Execution | **Not authorised.** Needs every item of the approval checklist and the owner's separate instruction |
