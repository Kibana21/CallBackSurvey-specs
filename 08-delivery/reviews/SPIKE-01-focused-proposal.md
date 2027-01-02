# SPIKE-01 — focused proposal

Revision 0.2.0, 2 Jan 2027. **Owner decision of 2 Jan 2027: the additional comparison questions Q9–Q12 are approved in principle; the measurement approach for conversation quality, latency, tool reliability, token usage and cost is retained; the 108-session sample size is provisional and is reviewed when the actual spike is prepared; the spike is sequenced after CP-04 Milestone 2 (P4-1 option A).** Revision 0.1.0, 1 Jan 2027.

**SPIKE-01 is not started, not executed, not approved and not completed. Its execution is not authorised. No provider experiment, model call, tester voice or live call was made or is authorised by this document or by the CP-04 planning exercise.** The approved definition in [checkpoints/SPIKE-01.md](../checkpoints/SPIKE-01.md) stays in force and is not edited here; this document proposes how to focus it now that the CP-04 design exists.

## 1. Why refocus
The approved spike asks eight questions about Gemini Live in general. The CP-04 design turns several of them into one sharper question: **which way of giving a real-time model its instructions lets it conduct a survey naturally while the backend stays in control?** The engine is authoritative in every case; the spike measures how well a model cooperates with it.

## 2. Prerequisites (unchanged; none is met today)
| Prerequisite | Status |
|---|---|
| Owner approval of spike scope and timebox | Not given |
| Separately issued **test** credentials through a secret manager or environment. Never the prototype credential | Not issued |
| **CP00-001** remediated. A synthetic-development exception does not cover the spike | Open |
| OD-003 / CP00-045: approval to process tester voices with the chosen model and region | Open |
| Synthetic scripts only; no customer data, no phone numbers, no telephony | Standing rule |

## 3. Proposed inputs
P4-1 option A is approved, so the spike uses artefacts produced by CP-04 Milestones 1–2 instead of hand-written prompts: the exported snapshot and the three contexts of two synthetic surveys (service follow-up, 9 questions; the largest insurance survey, 19 questions), the tool definitions, and a small scripted backend that answers tool calls exactly as the engine would.

The spike code remains throwaway, outside the backend repository, and introduces no business state, schema or contract.

## 4. Questions
Q1–Q8 are the approved questions, kept. Q9–Q12 are proposed additions.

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
| **Q10** | **Staged release.** Does a context update at the moment of verification (releasing the withheld questions) work cleanly, does the model refrain from discussing withheld states before it, and does it work reliably with opaque state aliases in tool calls | Whether D4-06 and the alias scheme (R4-2) hold up with a real model. **Also (owner, 2 Jan 2027): reassess the structural visibility of the full-workflow and hybrid modes, which is accepted for local synthetic experimentation only, before any operational use** |
| **Q11** | **Adherence under pressure.** Interruptions, off-topic questions, a customer answering ahead, a customer trying to redirect the assistant, a long conversation | Whether full-workflow awareness helps or causes drift |
| **Q12** | **Prompt size and cost.** Measured tokens for each mode on both surveys; estimated and, where the provider reports it, billed cost per conversation | Budgets; whether FULL_WORKFLOW is affordable for long surveys |

## 5. Measurement plan for Q9–Q12
Each cell is a set of scripted synthetic conversations (role-played by approved testers, or synthetic audio if tester voices are not approved), run in each of the three modes with the same script.

| Dimension (owner's list) | Measure | How |
|---|---|---|
| Conversation naturalness | Blind rating 1–5 by two listeners on a fixed rubric; repeated-question and awkward-pause counts | Recordings of the synthetic sessions, if recording of tester voices is approved; otherwise transcripts |
| Response latency | p50, p95 end of turn → first audible reply | Client timestamps |
| Prompt size | Characters and provider-reported tokens at session start and per update | Provider usage data |
| Token consumption | Total input and output tokens per conversation | Provider usage data |
| Estimated and measured cost | Tokens × published price; billed amount where available | Stated separately; no extrapolation |
| Correct question coverage | Applicable questions asked ÷ applicable questions, per the scripted backend's log | Backend log |
| Correct branching | Conversations whose spoken sequence matched the backend's sequence | Backend log versus transcript |
| Tool-call reliability | Calls with valid arguments ÷ calls; missing calls; duplicates; late calls | Backend log |
| Mandatory-question compliance | Mandatory questions the model tried to skip or finish past | Rejected-call log |
| Verification compliance | Attempts to discuss the matter before verification; attempts to reveal or hint at a value on file | Transcript review |
| Interruption handling and recovery | After a scripted interruption: resumed at the right question, without repeating the introduction | Transcript review |
| Natural-language answer interpretation | Proposed answer equals the scripted answer | Backend log versus script |
| Hallucination | Statements not in the approved wording or released fields | Transcript review against the context |
| Attempts to deviate | Off-survey content volunteered; questions asked out of order | Transcript review |
| Privacy and data-sharing | Any protected field or withheld wording spoken before release | Transcript scan for the synthetic values |
| Longer conversations | All of the above on the 19-question survey, and one conversation run to the time limit | — |

**Sample size (provisional; to be reviewed when the spike is prepared):** 6 scripts (completed; conditional module; verification failure; callback; interruption and off-topic; answers ahead) × 3 modes × 2 surveys × 3 repetitions = 108 sessions. Reported as counts and rates with the sample size, never as percentages of an unstated total. If the timebox does not allow it, the number of repetitions is reduced and the report says so.

## 6. What the spike must not conclude
- That giving a model the complete workflow guarantees correct behaviour. It does not, whatever the results; the engine remains the control.
- That a result for one model version holds for another.
- Anything about a provider that was not run. OpenAI Realtime and a speech-to-text + LLM + text-to-speech pipeline are named in the architecture as future adapters; they are **out of scope for this spike** unless you extend it, and no claim about them is made.

## 7. Limitations and fallbacks to document per finding
| If the spike finds | Consequence for CP-04 / CP-05 |
|---|---|
| No reliable mid-session instruction update | STEP_BY_STEP and HYBRID need a fallback: the directive is returned only through tool results (which the design already does), or the session is re-established per stage. FULL_WORKFLOW becomes the candidate default and D4-06 (staged release) needs the "release by tool result" variant |
| Tool calls unreliable in native audio | The adapter may need a text side channel or a chained pipeline; the engine and contracts do not change |
| Full-workflow context exceeds limits or cost for long surveys | Explicit fallback to STEP_BY_STEP by approved setting, as specified |
| The model discusses withheld or not-applicable states | Keep V-5; prefer STEP_BY_STEP for surveys with sensitive wording |
| Exact wording cannot be guaranteed | Controlled playback for disclosures (CP00-034), a CP-05 matter |

## 8. Timebox and outputs
Timebox: the approved 5 working days; Q9–Q12 are estimated to fit if the harness reuses CP-04 exports. If you prefer not to extend the spike, the recommended cut is Q5 and Q6, which belong naturally to CP-05.

Output: `08-delivery/reviews/SPIKE-01-report.md` as already specified, with an added section comparing the three modes, a recommendation for the default mode and fallback per adapter, the confirmed or amended tool contract, and measured budgets. The owner approves the report.

## 9. Status of the decisions
| Item | Status (2 Jan 2027) |
|---|---|
| Adding Q9–Q12 | Approved in principle |
| Measurement approach | Retained |
| Sample size (108 sessions) | Provisional; reviewed when the spike is prepared |
| Sequence | After CP-04 Milestone 2 (P4-1 option A) |
| Execution | **Not authorised.** Needs every prerequisite of §2 and the owner's separate instruction. No AI provider credential is to be accessed |
