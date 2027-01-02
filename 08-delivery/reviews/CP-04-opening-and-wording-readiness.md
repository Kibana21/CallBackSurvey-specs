# CP-04 — opening conversation and spoken-wording readiness review

| | |
|---|---|
| Date | 2 Jan 2027 |
| Revision | 0.2.0, 2 Jan 2027: §7 added, the owner's decisions on the opening given with the Milestone 3 acceptance (target design, interpretation rules, required changes). §1 to §6 are the review as delivered (0.1.0) and are unchanged. **Nothing in §7 is implemented** |
| Authority | Owner instruction of 2 Jan 2027, Milestone 3 closure, §20 |
| Kind | A review. **No conversation logic, wording, fixture or configuration was changed by it.** No wording is proposed or approved here |
| Sources read | `modules/conversation/engine.py` (`_consent`, `_clarify`, the consent-gate walk), `modules/conversation/snapshot.py`, `modules/surveys/graph.py` (`is_unavailability_route`), the six compiled snapshots in `08-delivery/acceptance-evidence/CP-04/M2-examples/*/canonical/workflow-snapshot.json`, the Playground screenshots 402 and 442 |
| Result | The backend is unambiguous once it is given a classified reply. **What a customer's spoken reply means is ambiguous in four ways (A-1 to A-4), and must be resolved before any real-time voice conversation.** Recorded as operational readiness requirements in §5 |

## 1. What happens at the opening today
Every one of the six synthetic surveys compiles to the same opening, from the conversation style:

| Order | State | What the assistant says | Waits for a reply? |
|---|---|---|---|
| 1 | Greeting and purpose | Two utterances: the greeting; the purpose (marked "[Approved wording pending OD-002]") | No |
| 2 | Assistant and recording disclosure | Two utterances, both "said word for word": the AI disclosure placeholder and the recording disclosure placeholder (both "pending OD-002") | No |
| 3 | Customer agrees to continue (the platform's consent check) | **Two questions together:** "Are you happy to continue?" and "Is now a good time for a few minutes?" | **Yes: one reply** |
| 4 | The survey's own first question, "Good time to talk" (Opening check section, both synthetic programs) | "Before we start, are you somewhere you can talk privately for a few minutes?" | Yes |

So before the first reply the customer hears **six utterances, the last two of them questions**, and after agreeing is asked a third question about the same subject.

The one reply at step 3 has exactly three meanings in the compiled workflow:

| Reply | Engine behaviour (as built) | Ending |
|---|---|---|
| Agrees to continue now | The disclosure gate passes; the conversation continues | — |
| Does not agree to continue | The gate fails | "Customer did not agree to continue" (a refusal) |
| Not a good time | Treated as the unavailability event, not as a gate failure | "Not a good time" (not a refusal; owner decision Q4-6) |
| Unclear, once | The assistant asks again (one clarification is allowed) | — |
| Unclear, twice | "No clear agreement to continue is not agreement": the gate fails | **"Customer did not agree to continue" (a refusal)** |

At step 4, the answer "No" follows an authored route. In the fixtures that route points at the "customer declined" ending, and the derived rule of the Milestone 1 closure (`is_unavailability_route`: a route from a question of the opening section to that ending) makes the engine end it as "Not a good time". The owner accepted that rule for local synthetic testing only and directed that it is not to be extended (M2-F3).

## 2. Assessment: are agreement, refusal and unavailability distinguished unambiguously?
**In the backend: yes.** Given one of the three values, the engine's behaviour is deterministic, the three outcomes are recorded differently (gate passed; gate failed with end reason `CONSENT_REFUSED`; end reason `NOT_AVAILABLE`), and the tests cover each.

**In a spoken conversation: no.** The three values are a classification somebody must make from what the customer said, and the way the question is put makes that classification unreliable:

| # | Ambiguity | Why it matters |
|---|---|---|
| A-1 | **Two yes/no questions, one reply.** "Yes" answers both only by assumption. **"No" cannot be classified**: it may mean "I do not agree" (a refusal) or "it is not a good time" (unavailability). The two lead to different recorded outcomes, and later to different follow-up (a refusal is not an invitation to call again; unavailability is) | The distinction the owner required (Q4-6, M2-F4) rests on a reply the question itself makes ambiguous |
| A-2 | **Mixed replies have no value.** "Yes, but not right now", "I'm happy to talk but I'm driving", "Who is this?" are none of the three. Whoever interprets the reply must choose, and nothing authored says how | A model would decide this unaided. That is an interpretation rule, not a wording matter |
| A-3 | **An unclear reply twice becomes a refusal.** After the one permitted clarification the gate fails and the conversation is recorded as "did not agree to continue" | A customer who was merely hard to understand, or on a bad line, is recorded as having refused. Whether that is the intended record is a decision, not an implementation detail |
| A-4 | **Availability is asked twice and means two things.** Step 3 asks whether now is a good time; step 4 asks whether the customer can talk privately, and its "No" is labelled "Not a good time" and ends the call as unavailability through a derived rule, although its authored route points at the refusal ending | The same ending is reached by a platform check and by a survey question; the survey question's outcome depends on a rule authors cannot see or choose |

**In the Playground none of this shows**, because the tester clicks one of three labelled buttons: the classification is done by the person testing. The text simulation recognises a typed reply at this step only when it is an option's own label, so "yes" or "no" typed there is treated as unclear. The Playground therefore demonstrates the backend's three outcomes and says nothing about whether a real customer's reply can be sorted into them.

## 3. Other places where several assistant utterances are delivered together
Found by reading every state of the compiled snapshots of all six fixtures.

| Where | What is said together | A reply expected after it? | Note |
|---|---|---|---|
| Greeting and purpose | Greeting; purpose | No, the conversation moves straight on | Fine in text. In voice the customer may speak here (barge-in); what happens then is undecided (BEH-021, SPIKE-01 Q5) |
| Assistant and recording disclosure | AI disclosure; recording disclosure, both exact | No | Whether a fixed disclosure can be delivered word for word by a model, or needs controlled playback, is open (CP00-034, SPIKE-01 Q7) |
| Consent check | The two questions of §1 | **Yes, one** | A-1 to A-3 |
| The whole opening | Steps 1 to 3 arrive as one block: six utterances before the first reply | Yes, one | Long uninterrupted speech before the customer's first turn |
| Callback request | "Of course." then "When would suit you better?" | Yes: the preferred time, as the customer's words | An acknowledgement and a question; not ambiguous |
| Closing | Two alternative wordings exist ("Thank you for your time. Goodbye." and a variant when concerns were raised); one is chosen | No | Alternatives, not said together |
| A statement before a question (for example "Request summary" then "Next steps understood" in the service follow-up survey) | A said-only step followed at once by the next question | Yes, to the question only | Unambiguous: one question |
| After an answer | Any acknowledgement, then the next question | Yes, to the question only | Unambiguous |
| Verification failed | One exact placeholder utterance | No; the conversation ends | Single utterance |

Only the consent check asks **more than one question** before one reply.

## 4. Wording status
- Every identity, purpose, AI-disclosure, recording-disclosure and verification-failure wording in the fixtures is a placeholder and carries its marker ("[Approved wording pending OD-002]", "[Approved AI disclosure wording — pending OD-002]", "[Placeholder wording pending OD-002]", "[Placeholder wording]"). **The markers were not removed and must stay until the wording is approved.** This review neither proposes nor approves any wording.
- Until the Milestone 3 closure the conversation screen labelled some utterances "Said word for word". That label reported the delivery instruction authored for the utterance (exact rather than paraphrased). **It never meant that the wording had been approved, nor that anything was spoken or played:** a test conversation is text, no audio exists, and no model or voice delivered it. **Changed at the closure (2 Jan 2027):** the label is now "Exact wording required", which states what the survey requires of the utterance and implies neither; the progress panel of a test also says that nothing is spoken aloud and that text in square brackets is placeholder wording that has not been approved ([design-system.md §4.4](../../06-ui-ux/design-system.md)). The change is to a label only; no wording, marker or conversation logic was changed.
- "Are you happy to continue?" and "Is now a good time for a few minutes?" are paraphrasable wordings of the conversation style. Their content is part of what §5 asks to be decided.

## 5. Operational readiness requirements (to resolve before real-time voice conversations; none is resolved here)
| # | Requirement | Owner of the decision |
|---|---|---|
| R-1 | **Explicit, authored outcomes for unavailability and for refusal** at the opening, chosen by the author, replacing the derived opening-route rule for operational use (already recorded under AC-F006-074 by decision M2-F3; restated here) | Owner; Survey Studio design at the checkpoint that takes it up |
| R-2 | Decide whether agreement to continue and availability are **one question or two turns**. If one, its wording must make "No" classifiable; if two, the order and what each "No" leads to | Owner and compliance (OD-002) |
| R-3 | An **interpretation rule for mixed and conditional replies** ("yes, but later"; a question in return) that does not leave the choice to a model unaided | Owner; input from SPIKE-01 (answer interpretation) |
| R-4 | Decide the **record for a reply that stays unclear** at the consent check: refusal (as built), unavailability, or a separate "no clear agreement" outcome | Owner and compliance |
| R-5 | Decide whether a survey's own "good time to talk" question may end the call as unavailability, given the platform has already asked (A-4) | Owner |
| R-6 | How the disclosures are delivered word for word in voice (model speech or controlled playback), and what happens if the customer interrupts them | CP00-034; SPIKE-01 Q5, Q7 |
| R-7 | Approved wording for every placeholder | OD-002, CP00-047 |

**Not changed and not to be changed without the owner's decision:** the consent check, its three values, the one permitted clarification, the derived opening-route rule, every wording and every placeholder marker.

## 6. Not verified
No model, voice or customer was involved. Nothing above is a measurement of how customers actually reply; A-1 to A-4 are read from the design and the compiled workflows. How often a real-time model misclassifies the opening reply is a question for SPIKE-01, which is not started and not approved.

## 7. Owner decisions on the opening (2 Jan 2027, given with the Milestone 3 acceptance)
Recorded from the owner's instruction "CP-04 Milestone 3 acceptance, owner decision closure and final SPIKE-01 preparation", §6 ([decisions record §13](CP-04-owner-decisions.md), M3-A6). **This section records an approved target design and proposed changes. Nothing is implemented: the engine, the compiler, the fixtures and every wording are as §1 describes, and no engine change is made without a separately approved implementation instruction.** No compliance wording is proposed or approved here and no placeholder marker is removed.

### 7.1 What was decided
| Requirement (§5) | Decision | Kind |
|---|---|---|
| R-2 (one question or two turns) | **Decided: separate turns.** Asking two questions and expecting one reply introduces unnecessary ambiguity, particularly for a real-time voice model | Approved design |
| R-4 (a reply that stays unclear) | **Decided: it is not a refusal.** If the reply is still unclear after the permitted clarification, the conversation does not proceed and the outcome records that clear agreement was not obtained. Consent is never inferred | Approved design |
| R-3 (mixed replies) | **Decided in principle:** a reply such as "yes, but not now" is never treated as agreement to continue now. Deterministic interpretation and clarification rules are to be recorded (§7.4, proposed) | Approved principle; rules proposed |
| R-1 (authored outcomes) | **Decided:** the derived opening-route heuristic is replaced by explicit authored outcomes **before operational use**. Configuration-driven and reusable for non-insurance programs; nothing insurance-specific in the engine | Approved design; proposed implementation |
| R-5 (the survey's own availability question) | **Decided in part:** the duplicate availability question in the survey's opening section is to be reviewed. A separate authored question about speaking privately may remain, with a purpose distinct from general availability | Approved direction; review outstanding |
| R-6 (word-for-word delivery), R-7 (approved wording) | **Not decided.** Unchanged: CP00-034, SPIKE-01 Q5 and Q7, OD-002, CP00-047 | Unresolved |

### 7.2 Target design: the opening as separate turns
| Turn | Content | Reply expected |
|---|---|---|
| 1 | Greeting and the appropriate disclosures | None |
| 2 | Whether now is a convenient time to talk | One reply, about availability only |
| 3 | Explicit agreement to continue | One reply, about agreement only |
| 4 | Identity verification | As today |
| 5 | Survey questions | As today |

**The final ordering and the exact wording remain subject to the applicable compliance and wording approval** (OD-002). In particular, whether a disclosure must precede the convenience question, and whether turns 2 and 3 may be reordered, is a compliance matter and is not settled by this record.

### 7.3 Outcomes the system must distinguish
| Outcome | Meaning | As built today | Change needed |
|---|---|---|---|
| Customer agreed to continue | An explicit, unconditional agreement to the agreement question | Consent value `AGREED`; gate passes | None to the outcome. It must come from turn 3 only |
| Customer explicitly declined | An explicit refusal | End reason `CONSENT_REFUSED` (disposition `REFUSED`) | None to the outcome. **It must no longer be reached by an unclear reply** |
| Customer is unavailable at the moment | Not a convenient time; no request made | End reason `NOT_AVAILABLE` (not a refusal, Q4-6) | Reached from turn 2 by an authored outcome, not by the derived route rule |
| Customer requested a callback | Asks to be called at another time | Event and end reason `CALLBACK_REQUESTED`, with a follow-up record | None to the outcome. Available at turns 2 and 3 |
| Customer requested no further calls | Asks not to be called again | Event and end reason `OPT_OUT`, with a follow-up record | None to the outcome. Takes precedence over every other reading (§7.4) |
| **No clear agreement was obtained** | The reply stayed unclear after the permitted clarification | **Does not exist.** Recorded today as `CONSENT_REFUSED`, which the owner has decided is wrong | **A new end reason** (§7.5) |
| No response | Silence | Channel event `SILENCE`, end reason `INACTIVITY` (disposition `UNRESPONSIVE`) | None to the outcome |
| Technical failure | The conversation could not continue for a technical reason | End reason `TECHNICAL_FAILURE` with a failure code | None to the outcome |

Six of the eight outcomes already exist as distinct end reasons. One is new; one (`CONSENT_REFUSED`) keeps its meaning and loses a path that led to it.

### 7.4 Proposed deterministic interpretation and clarification rules
**Proposed for the owner's and compliance confirmation; not implemented.** The principle: a model reports what it heard as a set of plain signals, and the **engine**, not the model, applies a fixed precedence table. The model never chooses the outcome of a mixed reply.

Signals a reply may carry (a closed list): agreement; refusal; not now (any deferral or qualification of time or place, for example "later", "I'm driving", "not right now"); callback request; no further calls; a question in return; unclear; no response.

Precedence, applied by the engine to the reported signals, highest first:

| Order | If the reply contains | Outcome |
|---|---|---|
| 1 | No further calls | Customer requested no further calls |
| 2 | Callback request | Customer requested a callback |
| 3 | Not now, with or without an agreement ("yes, but not now") | Customer is unavailable at the moment. **Never agreement** |
| 4 | Refusal | Customer explicitly declined |
| 5 | Agreement and nothing else | At turn 2: available, go to turn 3. At turn 3: agreed to continue |
| 6 | A question in return, or unclear | Clarify once (rule below) |
| 7 | No response | The existing silence handling |

Further rules:
- **Agreement needs positive evidence.** Agreement to continue is recorded only from an explicit affirmative reply to the agreement question itself. A "yes" to the convenience question is availability, not agreement. Silence, a change of subject or a reply to a different question is never agreement.
- **One clarification**, as the conversation style already permits (`default_max_clarifications`). The question is put again. If the second reply is again unclear or a question in return, the conversation does not proceed and ends as "no clear agreement was obtained".
- **A question in return** ("who is this?") is answered only from content already released and authored for the purpose; if none exists it is treated as unclear. Whether it should count against the one clarification is **proposed as yes and left for confirmation**.
- **Conflicting signals** always resolve to the more cautious outcome, by the order above.
- The same table serves any program; nothing in it is insurance-specific.

### 7.5 Required changes and where each is proposed to be implemented
None is authorised. Each needs a separately approved implementation instruction. The proposed placement is recorded in the [CP-04 implementation plan §4a](../plans/CP-04-implementation-plan.md).

| # | Change | Where | Note |
|---|---|---|---|
| O-1 | The conversation style compiles the opening as separate states: disclosures, convenience question, agreement question | `snapshot.py` (the consent state becomes two states), conversation style (profile) configuration | Configuration-driven; the compiled workflow changes, so the workflow snapshot and context examples are regenerated |
| O-2 | The agreement gate passes only on an explicit agreement at the agreement state | `engine.py` (`_consent`, the consent-gate walk) | The existing gate, with one path removed |
| O-3 | A new end reason for "no clear agreement was obtained". **Proposed name `CONSENT_NOT_OBTAINED`**, run status `INCOMPLETE`, disposition `INCOMPLETE` (existing values; no new disposition) | `engine.py` (`REASONS`), `snapshot.py` (`ENDINGS`), `views.py` (business label), `03-data/cp04-data-model.md` §5, the OpenAPI enumeration | **Additive contract change.** If the database check on `end_reason` enumerates values, an additive migration is needed in the implementing batch; to be confirmed then. The disposition is for the owner and compliance to confirm |
| O-4 | Signals and the precedence table of §7.4 | Tool contract (`submit_answer` for the consent type gains a signals member, or an equivalent), `engine.py` | **Additive tool-contract change**; the tool contracts are provisional until Milestone 4 |
| O-5 | Explicit authored outcomes for unavailability and refusal at the opening, chosen by the author; the derived rule `is_unavailability_route` retired for operational use | `modules/surveys/graph.py`, `snapshot.py`, Survey Studio (a small authoring control), AC-F006-074 | Touches Survey Studio: presented as a plain choice, under the design system and the simplicity rules |
| O-6 | Review of the survey's own "good time to talk" question in both synthetic programs; keep a privacy question only where its purpose is distinct | Synthetic fixtures, through new versions by the normal lifecycle (backend AGENTS.md §7a) | Fixture content, not engine logic |
| O-7 | The Playground's opening controls and the typed-answer simulation follow the new states | Frontend `/playground`, `views.py` | Presentation only; not a redesign |

**Proposed sequencing.** O-1 to O-4 and O-6 as one small batch **before SPIKE-01**, so that the spike measures the design the owner chose (owner's choice: [approval checklist](SPIKE-01-owner-approval-checklist.md) item 14); O-5 and O-7 with it or in Milestone 4. All of it before any operational use.

### 7.6 Still unresolved
1. The order of disclosures, convenience and agreement, and every wording (compliance; OD-002, CP00-047).
2. The disposition to record for "no clear agreement was obtained", and whether it permits a later call.
3. Whether a question in return counts against the one clarification.
4. Whether the privacy question remains in each survey's opening section, and what its "No" leads to.
5. Word-for-word delivery of disclosures in voice (CP00-034; SPIKE-01 Q5, Q7).
