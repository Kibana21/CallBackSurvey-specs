# SPIKE-01 — Gemini Live technical feasibility

Status: Planned (proposed v0.2.0); **not started, not executed, not approved**. This resolves CP00-011.

**Sequence (owner decision, 2 Jan 2027).** SPIKE-01 is no longer a prerequisite of CP-04 Milestones 1–3. It remains a mandatory gate for: finalising provider-dependent decisions; CP-04 Milestone 4 closure; finalising ADR-005 and ADR-007; formal CP-04 acceptance; and CP-05 voice integration. Its own prerequisites below are unchanged.

**Additional questions (approved in principle, 2 Jan 2027).** Q9–Q12 of the [focused proposal](../reviews/SPIKE-01-focused-proposal.md): comparison of step-by-step, full-workflow and hybrid context; staged release at verification; adherence under pressure; prompt size and cost. The measurement approach for conversation quality, latency, tool reliability, token usage and cost is retained. The 108-session sample is provisional and is reviewed when the spike is prepared.

**Scope approved in principle; sample replaced (owner decision, 2 Jan 2027, with the CP-04 Milestone 3 acceptance).** Gemini Live only for the initial experiment (OpenAI Realtime remains a future adapter objective, not part of it unless separately approved); the actual implemented engine, snapshot compiler, provider-safe contexts, Python interface, tool schemas and golden scenarios; a three-mode comparison on the long insurance and the service follow-up synthetic surveys. **The provisional 108-session sample is replaced by a staged experiment: 42 sessions initially (36 primary, 3 forced recovery, 3 long session), and a possible further 36 (78 in total) only on a separate approval.** The five-working-day timebox is retained. Details: [proposal 0.4.0](../reviews/SPIKE-01-focused-proposal.md), [scenario matrix](../reviews/SPIKE-01-scenario-matrix.md), [harness design](../reviews/SPIKE-01-harness-design.md), [cost worksheet](../reviews/SPIKE-01-cost-worksheet.md). **Approval in principle is not authorisation to execute: the status above is unchanged, and everything the owner must provide or approve first is in the [owner approval checklist](../reviews/SPIKE-01-owner-approval-checklist.md).** The questions, constraints, outputs and gate below are unchanged.

## Prerequisites
- CP-00 approval of this spike's scope and timebox.
- Approved, separately issued **test** credentials supplied through a secret manager or environment. **Not** the prototype service-account file; implementation agents must not read or use that file. A CP00-001 gate exception for synthetic development does **not** cover SPIKE-01.
- OD-003 approval for processing tester voices with the selected model and region (CP00-045).
- Synthetic scripts only. No customer data, no phone numbers, no telephony.

## Timebox
Proposed: 5 working days of engineering effort. The owner may adjust it. If the timebox ends, the spike stops and reports what is known.

## Questions to answer, with measured evidence
1. **Mid-session updates:** can system instructions and the tool list be changed during a live session? What are the latency, the ordering guarantees and any audio artefacts? If they can't be changed, compare two fallbacks: per-state session re-establishment, and a single session with a static tool set plus backend-side rejection.
2. **Tool calling:** tool-call reliability and argument fidelity in native-audio mode, and whether BEH-012 (record before speaking) can be enforced. Measure duplicate and late calls (cf. the prototype's 8 duplicate `finish_survey` calls).
3. **Latency:** p50/p95 from caller end-of-turn to first audible reply, with and without a backend tool round-trip; and time to first greeting with and without a warm session (BEH-026).
4. **Session limits:** maximum session duration, context limits, resumption/reconnect behaviour and the implications for the 900 s cap (BEH-024).
5. **Turn detection:** whether the BEH-021 VAD defaults and the barge-in cancellation behaviour can be configured as specified.
6. **Language:** behaviour when switching between English and Mandarin (BEH-003); transcript language labels.
7. **Exact wording:** whether a fixed disclosure can be delivered verbatim, or needs controlled playback (CP00-034).
8. **SDK/runtime:** compatibility of the Gemini SDK and ADK (if used inside the adapter only) with pinned Python 3.12 (ADR-001); available regions (OD-003).

## Constraints
- The spike code is throwaway. It lives outside the backend repository (or on a clearly marked spike branch) and is not merged.
- No business state, schema or contract is introduced by the spike.
- Results are reported as measured values with sample sizes. No extrapolated vendor claims.

## Outputs
A spike report stored at `08-delivery/reviews/SPIKE-01-report.md`, containing:
- measured results for each question;
- a recommendation for ADR-005/ADR-007 (primary approach plus fallback);
- the changes required to `02-architecture/conversation-engine.md`, `02-architecture/voice-runtime.md` and the BEH defaults;
- open risks.

The owner approves the report before CP-04 Milestone 4 and before CP-04 is accepted.

## Gate
- [ ] All 8 questions answered with evidence, or explicitly marked unanswered with a reason.
- [ ] Recommendation recorded and owner decision captured.
- [ ] Confirmation that no customer data or prototype credentials were used.
