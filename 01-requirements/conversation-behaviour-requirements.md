# Conversation and voice behaviour requirements (BEH)

**Status:** Proposed (v0.2.0). This resolves review finding CP00-035 and implements direction 14: *preserve the original conversational behaviour requirements unless explicitly replaced*.

**Source:** prototype `99-references/prototype/google-live-requirements.md`, §5.3, §5.4 and §5.6. That source is historical; this document is the current requirement. Each item stays in force unless a cited decision replaces it.

These requirements are implemented through the agent/behaviour profile and prompt compiler (F006, CP-04) and the voice runtime (F007, CP-05). They are verified in Test Lab (F012, CP-07). FR-CON-006 (conversation) and FR-VOC-005 (runtime) cover them. All wording the customer hears must come from approved, versioned content (compliance-policy-baseline). The examples below describe intent, not approved scripts.

## Conversation behaviour
| ID | Requirement | Prototype | Status / qualification |
|---|---|---|---|
| BEH-001 | Tone: warm, polite, calm. Short spoken sentences. No lists, markdown, emoji or heavy slang. A light local register is allowed when the approved profile specifies it. | FR-A1 | Retained. Persona name, human-sounding identity, accent and brand are **pending** CP00-004 / OD-002. The agent must not claim to be a human officer (security-architecture). |
| BEH-002 | Opening: greet the customer by approved name form, introduce the caller organisation/unit and purpose (the named policy, brief, for the customer's protection), give the approved recording and AI disclosure, and ask whether now is a good time. Policy details are disclosed only after the identity gate. | FR-A2 | Retained with change: identity gate before policy details (FR-CON-005); disclosure wording pending OD-002. |
| BEH-003 | Language: mirror the customer's language among **approved** languages, offer an alternative when the customer struggles, and switch back when the customer does. Recorded answers and summaries are stored in English **and** the original-language transcript is preserved. | FR-A3 | Retained. Approved language set pending OD-005/CP00-033 (before CP-03). Unapproved language → human route. |
| BEH-004 | Ask one question at a time, in natural wording, in survey order. Where the customer has already answered a later question, the answer is captured as a candidate and confirmed when that question is reached. Never read rubric, check or red-flag notes aloud. | FR-A4 | Retained. Free reordering is replaced by backend-controlled order (FR-CON-001). |
| BEH-005 | Recall and comprehension questions are open-ended. Never reveal the expected value or describe the product before the customer attempts an answer. Explain afterwards using approved content. | FR-A5 | Retained (strengthened: the expected value is backend-only). |
| BEH-006 | Give a short, varied acknowledgement after each answer. For a vague or worrying answer, ask at most the configured number of gentle follow-ups (default 1). Stay neutral; never accuse the customer or the selling agent. | FR-A6 | Retained. |
| BEH-007 | Remedial explanation: when the customer is unaware of, or misunderstands, an important point (e.g. free-look), explain it simply using approved remedial content before moving on. | FR-A7 | Retained. Content must be approved and versioned (no LLM-invented legal text). |
| BEH-008 | When the customer declines a question, record response status DECLINED (distinct from any flag) and continue or end according to the approved path. | FR-A8 | Changed: the flag is no longer forced to CONCERN. Outcome effect per compliance-policy-baseline. |
| BEH-009 | Never repeat the introduction or the question just asked. On filler, noise or "hello?", wait or offer "take your time" (`wait_for_customer`). Never treat filler as an answer. | FR-A9 | Retained. |
| BEH-010 | Closing: thank the customer. Where concerns exist, state the approved follow-up wording without promising refunds or outcomes. Then end the call. Completion is accepted only through the backend completion gate. | FR-A10 | Retained with change: the backend gate decides completion. |
| BEH-011 | Never mention tools, flags, scoring, rules or internal systems to the customer. | FR-A11 | Retained. |
| BEH-012 | Record each answer **before** speaking the next conversational turn (tool call first, then one short turn with acknowledgement and next question). Never claim an action succeeded before the backend confirms it. | FR-T2 | Retained; provider feasibility verified in SPIKE-01. |
| BEH-013 | Confirm low-confidence or unclear answers before recording them (bounded clarification). | Gap §9.2 | Retained (FR-CON-004, G006). |

## Voice runtime behaviour
| ID | Requirement | Prototype | Status / qualification |
|---|---|---|---|
| BEH-020 | Barge-in: when the customer interrupts, cancel queued agent audio immediately and record delivered-audio offsets. | FR-L4 | Retained (FR-VOC-002). |
| BEH-021 | Turn detection defaults: low start-of-speech sensitivity, 200 ms prefix padding, 700 ms end-of-speech silence. Configurable per voice profile. Defaults are re-validated in SPIKE-01 and CP-05. | FR-L5 | Retained as initial defaults. |
| BEH-022 | Browser echo gate: while agent audio plays (+200 ms), microphone frames below the configured RMS threshold (default 0.02) are replaced with silence. Louder speech passes so barge-in still works. Browser echo cancellation, noise suppression and AGC are enabled. | FR-L6 | Retained for the browser transport only. |
| BEH-023 | Microphone audio is neither forwarded nor recorded before the attempt is started. | FR-L3 | Retained (privacy). |
| BEH-024 | Hard maximum call duration, configurable per execution profile, default 900 s. The call ends through the approved closing path and records TIMEOUT. | FR-L7 | Retained as default. |
| BEH-025 | Ordered inactivity steps (prompt, re-prompt, end) per execution profile. The silence timer starts after delivered speech ends. | §7 / voice-runtime | Retained. |
| BEH-026 | Warm line (pre-opened provider session for browser test mode) is optional. It must not start recording or the attempt early, and idle warm sessions close after the configured limit (default 300 s). Whether to keep it is decided after SPIKE-01 latency results. | FR-L1, FR-L9 | **Pending decision** (SPIKE-01). It does not apply to telephony. |
