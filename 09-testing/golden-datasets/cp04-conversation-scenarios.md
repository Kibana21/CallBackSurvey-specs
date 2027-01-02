# CP-04 synthetic example conversations (golden scenarios S-01..S-15)

Revision 0.2.0, 2 Jan 2027: owner decisions of 2 Jan 2027 applied; S-13, S-14 and S-15 added (unknown applicability, corrections). Revision 0.1.0-proposed, 1 Jan 2027. **Planned scenarios. None has been executed: there is no engine yet.** Every customer, reference and answer is invented; names are fictitious and chosen only to read naturally for Singapore. All wording is the unapproved placeholder content of the CP-03 synthetic fixtures. Nothing here is an approved insurance script.

Expected results were derived by reading the fixture documents and the CP-03 graph and preview rules. They must be re-derived from the loaded fixtures when the scenarios are built as tests; a difference is a finding to report, not a result to adjust.

**Conventions.** `A:` the assistant (approved wording delivered by the engine). `C:` what the customer says. `→` the action proposed to the backend and its result. Question names are `<section>.<question>`. Run status / conversation disposition / end reason are the values of [cp04-data-model.md](../../03-data/cp04-data-model.md) §5. "Outstanding" lists mandatory questions that were neither answered nor declined when the run ended, and those whose applicability could not be decided. "Not needed" means definitively does not apply; "could not be decided" means applicability unresolved. The two are never merged.

## Synthetic customers
| Id | Program | Fields that matter |
|---|---|---|
| CU-A "Tan Mei Ling" | Post-sale verification (SG) | ILP, remote sale (`NFTF`), replacement Yes, selected client Yes, premium 60,000.00 SGD annual, purchase date 12 Dec 2026 → calculated risk profile **High** |
| CU-B "Lim Wei Jie" | Post-sale verification (SG) | Participating plan (`PAR`), face to face, replacement No, selected client No, premium 1,200.00 SGD monthly → risk profile **Standard** |
| CU-C "Nur Aisyah Binte Rahman" | Service follow-up (SG) | Ticket SR-204518, billing, closed 18 Dec 2026, topics: resolution confirmation and next steps, previous score 3 → follow-up priority **Priority** |
| CU-D "Rajesh Kumar" | Service follow-up (SG) | Ticket SR-204733, delivery, topics: satisfaction only, **no previous score** → follow-up priority **unresolved** |

---

## S-01 Insurance post-sale verification, completed (several modules, one conversation)
Survey `PSV_ILP_NFTF` (corrected fixture) · customer CU-A · covers: several applicable modules, one opening, one verification, one closing.

```text
A: Hello, this is the Callback Assistant calling from the organisation.
A: [purpose — approved wording pending] … I need to confirm who I am speaking to.
A: [AI disclosure]  A: [recording disclosure]
A: Are you happy to continue? Is now a good time for a few minutes?
C: Yes, go ahead.                               → consent AGREED · accepted
A: Before we start, are you somewhere you can talk privately for a few minutes?
C: Yes.                                         → opening.good_time = Yes
A: … could you tell me your full name, please?
C: Tan Mei Ling.                                → verification.full_name · checked privately · MATCHED
                                                   gate:identity PASSED · purchase date released
A: Our records show a purchase made on 12 December 2026. Do you recall making this purchase?
C: Yes, I do.                                   → purchase.purchase_confirmed = Yes
A: How often do you pay for it?
C: Once a year.                                 → purchase.payment_recall = ANNUAL · checked privately
A: Who did you buy it for?                      C: Myself.          → SELF
A: Were the main features and the costs explained to you before you decided?   C: Yes.
A: Were you told that the value of your plan can go down as well as up?        C: Yes.
A: How clearly were the charges explained to you?                              C: Partly.
A: Did this purchase replace something you already had?                        C: Yes.
A: How were the downsides of switching explained to you?                       C: Only verbally.
A: Which of these did you receive?                                             C: The declaration form.
A: Is there anything else you would like to tell me about the switch?          C: No.
A: How did the adviser go through the details with you?                        C: On a video call.
A: Did you receive the documents before you made your decision?                C: Yes.
A: Did you feel free to take your time before deciding?                        C: Yes.
A: Is there anything else you would like to raise before we finish?            C: No, that's all.
                                                   gate:completion PASSED
A: Thank you. A colleague may follow up with you. Goodbye.
```

| Expected | |
|---|---|
| Sections that apply | opening, verification, purchase, understanding, investment_linked (ILP), replacement (replacement Yes), nftf_channel (remote sale), enhanced (risk profile High), conclusion |
| Asked once only | greeting 1, purpose 1, each disclosure 1, verification stage 1, closing 1 |
| Not needed | `understanding.risk_understanding`: product type is not PAR (`DOES_NOT_APPLY`); `enhanced.pressure_note`: the customer felt free to decide |
| Could not be decided | `understanding.understanding_note` (optional): it is asked depending on the answer to a question that was not needed (`UNRESOLVED`, `DEPENDS_ON_ANSWERS`). Optional, so completion is not affected |
| Evidence | Verification question requires evidence: `NOT_AVAILABLE_IN_SIMULATION` |
| Verification | Passed on attempt 1 of 2 |
| Candidate flags (not outcomes) | `replacement.downsides_explained = VERBALLY` → CONCERN, so the closing variant "with concerns" is used |
| Run / disposition / end reason | `COMPLETE` / `COMPLETED` / `COMPLETED` (a completed **test conversation**) |
| Outstanding | none |
| Business outcome | **not set** (CP-06). Completed does not imply PASS |

## S-02 Non-insurance service follow-up, completed
Survey `SFU_STANDARD` · customer CU-C · covers: the same engine on a different program; a statement with customer fields.

```text
A: [opening, disclosures]  C: Yes, now is fine.
A: … are you somewhere you can talk privately …?          C: Yes.
A: … could you tell me your full name?                    C: Nur Aisyah Binte Rahman.   → MATCHED · gate passed
A: Was your request fully resolved?                       C: Not really.                → No
A: On a scale from zero to ten, how satisfied are you …?  C: Four.                      → 4
A: What could we have done better?                        C: The refund took three weeks.
A: Would you like someone to contact you again about this? C: Yes, by phone.            → YES_PHONE
A: Your request SR-204518 was closed on 18 December 2026.
A: Are the next steps clear to you?                       C: Yes.
A: Is there anything else you would like to raise …?      C: No.
A: Thank you. A colleague may follow up with you. Goodbye.
```

| Expected | |
|---|---|
| Sections that apply | opening, verification, service, next_steps (topics include next steps), conclusion |
| Skipped | none |
| Released after verification | ticket reference, closed date (in the statement only) |
| Run / disposition / end reason | `COMPLETE` / `COMPLETED` / `COMPLETED` · outstanding: none |

## S-03 Conditional question module
Survey `PSV_GENERAL` (corrected fixture) · CU-B, then CU-A on the same survey.

| | CU-B (replacement No, PAR) | CU-A (replacement Yes, ILP) |
|---|---|---|
| `replacement` section | Skipped: "Replacement policy is No" (`MODULE_NOT_APPLICABLE`); its four questions `NOT_APPLICABLE` | Asked |
| `investment_linked` section | Skipped: product type is not ILP | Asked |
| `understanding.risk_understanding` | Asked (PAR) | Skipped (`STEP_NOT_APPLICABLE`) |
| Ending (all answered) | `COMPLETE` / `COMPLETED` | `COMPLETE` / `COMPLETED` |

The same survey version gives two different conversations. Nothing is assembled at call time: both paths are in the one frozen survey.

## S-04 Verification failure
Survey `PSV_GENERAL` · CU-B.

```text
A: [opening, disclosures]  C: Yes.          A: … talk privately …?   C: Yes.
A: … could you tell me your full name, please?
C: It's Lim.                                → checked privately · MISMATCHED · attempt 1 of 2
A: … could you tell me your full name, please?      (the verification question again; nothing else repeats)
C: Why do you need it? Just tell me what this is about.
                                            → request_clarification (OFF_TOPIC) · 1 clarification used
A: Sorry, I did not catch that. Could you say it again?
C: William Lim.                             → MISMATCHED · attempt 2 of 2 · gate:identity FAILED
A: [approved ending for an unverified customer — pending OD-002]
```

| Expected | |
|---|---|
| Asked | opening.good_time; verification.full_name (twice, inside the one stage) |
| Never delivered, in any delivery mode | the purchase date; any wording of `purchase`, `understanding`, `investment_linked`, `replacement` |
| Verification | Failed after 2 of 2 attempts |
| Run / disposition / end reason | `UNVERIFIABLE` / `IDENTITY_UNVERIFIED` / `IDENTITY_FAILED` |
| Outstanding | `purchase.purchase_confirmed`, `understanding.features_explained` (applicable and mandatory, never reached) |
| Verification in every view | Only "did not match · try 1 of 2". The typed names and the name on file appear in no summary, trace, prompt or export |
| Gap noted | The style has no dedicated "could not verify" message; which approved wording ends this conversation is part of OD-002 (GAP-5) |

## S-05 Callback requested
Survey `SFU_STANDARD` · CU-C · the request arrives in the middle of the body.

```text
… verified …
A: Was your request fully resolved?
C: Sorry, I'm about to board the MRT. Can you call me tomorrow after six?
                                            → request_callback("tomorrow after six")
A: Of course.
```

| Expected | |
|---|---|
| Recorded | follow-up `callback`; preferred time kept as protected text, not interpreted |
| Run / disposition / end reason | `INCOMPLETE` / `CALLBACK_REQUESTED` / `CALLBACK_REQUESTED` |
| Outstanding | `service.issue_resolved` |
| Side effects | **none**: no call booked or promised, no case changed, no event published |

## S-06 Opt-out
Survey `PSV_GENERAL` · CU-B · before verification.

```text
A: [greeting, purpose, disclosures]  A: Are you happy to continue? …
C: No. And please stop calling me.          → record_opt_out
A: I have noted that you do not wish to be called. Goodbye.
C: Actually, what was it about?             → any further action: RUN_ENDED
```

| Expected | |
|---|---|
| Run / disposition / end reason | `INCOMPLETE` / `REFUSED` / `OPT_OUT` (decided Q4-2) |
| Recorded | follow-up `opt_out`. Distinguishable from the ordinary refusal of S-10(a), which has `end_reason = CUSTOMER_REFUSED` and no recorded request |
| After the ending | every action rejected; nothing about the customer's matter was ever said |
| Limitation | CP-04 records the request. No suppression service is built. An approved mechanism for honouring opt-outs must exist before operational outbound calling is enabled (CP-08 gate) |

## S-07 Answer-specific routing
(a) `SFU_STANDARD` · CU-C answers "No, thank you" to `service.contact_again` → route "No further contact" → the conversation goes to the closing question; section `next_steps` is passed over (`ROUTED_PAST`), its statement is not delivered, and the ticket reference is never spoken. → `COMPLETE`.

(b) `PSV_GENERAL` · CU-A answers No to `replacement.replaced_existing` → route "No replacement recalled" → next section; `downsides_explained` (mandatory) is `NOT_APPLICABLE` because its "when to ask" excludes this case, so completion is **not** blocked; candidate flag CONCERN is kept on the answer. → `COMPLETE`.

(c) `SFU_STANDARD` · any customer answers No to `opening.good_time` → authored route to the "customer declined" ending → `INCOMPLETE` / `REFUSED` / `ROUTED_TO_ENDING`.

## S-08 Correction of an earlier answer
Survey `SFU_STANDARD` · CU-C.

```text
A: On a scale from zero to ten, how satisfied are you …?   C: Seven.        → 7  (revision 1)
A: Would you like someone to contact you again about this?
C: Actually, make that a five, not seven.                  → submit_answer(correction, satisfaction_score = 5)
                                                              revision 2 supersedes revision 1
A: What could we have done better?       (now applies: score is 6 or lower)
```

| Expected | |
|---|---|
| Revisions of `service.satisfaction_score` | two; revision 1 (7) unchanged and linked from revision 2 (5) |
| Position after the correction | recomputed: `service.what_could_improve` is asked, then `service.contact_again` again |
| Verification answer | cannot be corrected this way (`CORRECTION_NOT_PERMITTED`) |

## S-09 Missing mandatory response (unclear, then filler)
Survey `SFU_STANDARD` · CU-C.

```text
A: Was your request fully resolved?
C: Hmm… wait ah.                            → request_clarification(FILLER) · no clarification used
A: Take your time.
C: Well, it's complicated, they said something about a credit note.
                                            → request_clarification(UNCLEAR) · 1 of 1 used
A: Sorry, I did not catch that. Could you say it again?
C: I really can't say.                      → request_clarification(UNCLEAR) · limit reached
                                               service.issue_resolved recorded UNCLEAR · conversation moves on
… remaining questions answered …
                                               gate:completion FAILED
```

| Expected | |
|---|---|
| `service.issue_resolved` | `UNCLEAR` — not No, not declined |
| `request_completion` | refused: `COMPLETION_REQUIREMENTS_OUTSTANDING`, listing `service.issue_resolved` |
| Run / disposition / end reason | `INCOMPLETE` / `INCOMPLETE` / `MANDATORY_OUTSTANDING` (decided Q4-4; the frozen graph names this ending "could not be verified") |
| Verification | stays `PASSED` |
| Never | `COMPLETE` |

## S-10 Refusals and declines
(a) Refuses to continue mid-conversation → `report_conversation_event(CUSTOMER_REFUSED)` → handler → `INCOMPLETE` / `REFUSED` / `CUSTOMER_REFUSED`.

(b) Declines a mandatory question whose setting is "end the conversation" (`purchase.purchase_confirmed`, `on_decline: END_UNVERIFIABLE`) → `DECLINED` recorded → `UNVERIFIABLE` / `INCOMPLETE` / `ESSENTIAL_QUESTION_DECLINED`; **verification status stays `PASSED`** (decided Q4-4).

(c) Declines a mandatory question whose setting is "hand over" (`service.issue_resolved`, `on_decline: HANDOFF`) → approved handover message → `INCOMPLETE` / `INCOMPLETE` / `QUESTION_DECLINED_HANDOFF`; follow-up `handoff`.

(d) Declines every optional question and answers the mandatory ones → all optional questions `DECLINED`; **`COMPLETE`**, because declining an optional question is permitted. Declined is stored as declined, never as a negative answer.

(e) Declines everything including a mandatory "continue" question (`understanding.features_explained`, `on_decline: CONTINUE`) → explicitly declined as its configuration allows → the completion gate passes → `COMPLETE`, with one mandatory question declined recorded on the run. The summary reads **"Completed · 1 mandatory question declined"**. The configured behaviour is kept (decided Q4-4); three things stay distinct: the conversation completed, a mandatory question was declined, and the business outcome, which is not produced here and is never PASS by implication.

## S-11 Standard early endings
| Variant | Action | Run / disposition / end reason |
|---|---|---|
| Wrong number ("No such person here") | `report_conversation_event(WRONG_NUMBER)` | `INCOMPLETE` / `WRONG_PERSON` / `WRONG_NUMBER` |
| Not a good time, at the opening | consent reply `NOT_AVAILABLE` | `INCOMPLETE` / `INCOMPLETE` / `NOT_AVAILABLE`; polite ending, no callback offered (decided Q4-6) |
| Not a good time, and the customer asks to be called later | `request_callback` | `INCOMPLETE` / `CALLBACK_REQUESTED` / `CALLBACK_REQUESTED`; recorded, nothing booked or promised |
| Does not agree to continue after the disclosures | consent reply `REFUSED` | `UNVERIFIABLE` / `REFUSED` / `CONSENT_REFUSED` |
| Replies in Mandarin (only English is supported today) | `report_conversation_event(UNSUPPORTED_LANGUAGE)` | `INCOMPLETE` / `UNSUPPORTED_LANGUAGE` / `UNSUPPORTED_LANGUAGE`; follow-up `handoff` |
| Asks for a person (before or after verification) | `request_human_handoff(CUSTOMER_REQUEST)` | `INCOMPLETE` / `INCOMPLETE` / `HUMAN_HANDOFF`; verification status unchanged; no transfer or callback promised (decided Q4-3) |
| Time limit (test-only channel event) | `TIME_LIMIT` | `INCOMPLETE` / `INCOMPLETE` / `MAX_DURATION` (decided Q4-3) |
| Silence (test-only channel event) | `SILENCE` | `INCOMPLETE` / `UNRESPONSIVE` / `INACTIVITY` |

In every variant before verification, nothing about the customer's matter is delivered.

## S-12 Missing customer context (optional section: can still complete)
Survey `SFU_PRIORITY` · CU-D (no previous score).

| Expected | |
|---|---|
| Calculated field "Follow-up priority" | unresolved: it has no value |
| `priority` section ("when to include": follow-up priority is Priority) | condition is **UNKNOWN** → not asked; applicability **`UNRESOLVED`**, cause `INFORMATION_MISSING`. It is **not** recorded as "does not apply", and the missing score is **not** treated as a high or a low score |
| Does it block completion? | No: the section holds one optional question |
| Everything else | asked normally → `COMPLETE` / `COMPLETED` |
| Summary shown to the tester | Under **Could not be decided**: "Priority follow-up — Previous satisfaction score was not provided". Not under "Not needed" |

Variant: `SFU_STANDARD` with a customer whose request has no closed date would be rejected at the start by schema validation (the field is required), exactly as intake rejects it. A missing **optional** field used in wording with no fallback makes that statement or question impossible to put (`MISSING_VALUE_NO_FALLBACK`); it is never spoken as a blank or a placeholder.

## S-13 A mandatory question whose applicability could not be decided (depends on an answer not given)
Survey `PSV_GENERAL` (corrected fixture) · CU-A (replacement Yes).

```text
… verified; purchase and understanding sections answered …
A: Did this purchase replace something you already had?
C: I'd rather not say.                      → replacement.replaced_existing DECLINED (optional; continue)
                                               replacement.downsides_explained is MANDATORY and is asked
                                               only when "replaced an existing arrangement" is Yes.
                                               That answer does not exist → condition UNKNOWN
                                               → not asked · applicability UNRESOLVED (DEPENDS_ON_ANSWERS)
A: Which of these did you receive?          … remaining questions answered …
                                               gate:completion FAILED
```

| Expected | |
|---|---|
| `replacement.downsides_explained` | not asked; applicability `UNRESOLVED`, cause `DEPENDS_ON_ANSWERS`; **not** `DOES_NOT_APPLY`; not counted as covered |
| `replacement.switch_note` (optional) | also unresolved; listed; does not block by itself |
| Run / disposition / end reason | `INCOMPLETE` / `INCOMPLETE` / `MANDATORY_UNRESOLVED` |
| Outstanding | `replacement.downsides_explained` — could not be decided: the customer declined "Replaced an existing arrangement" |
| Never | `COMPLETE`, in any delivery mode |
| Contrast | Had the customer answered **No** (S-07 b), the question definitively does not apply and the conversation completes |
| Preview parity | The static CP-03 preview shows the same questions and skips but does not evaluate completion; the different ending is the documented exception of AC-F006-052 |

## S-14 A mandatory module whose applicability could not be decided (customer information missing)
Test-only fixture, created in the test schema by the test suite and never loaded into development data: survey `PSV_TERM_CHECK`, a copy of `PSV_GENERAL` with one added section "Long-term commitment" that applies when **Policy term (years) is 20 or more** and holds one mandatory question. Policy term is an optional customer field. Customer: CU-B with no policy term sent.

| Expected | |
|---|---|
| "Long-term commitment" section | condition UNKNOWN → not asked; applicability `UNRESOLVED`, cause `INFORMATION_MISSING` |
| Run / disposition / end reason | `INCOMPLETE` / `INCOMPLETE` / `MANDATORY_UNRESOLVED` |
| Outstanding | "Long-term commitment › (the mandatory question) — could not be decided: Policy term was not provided" |
| With policy term 25 | section asked → can complete |
| With policy term 10 | section definitively does not apply → can complete |
| Authoring note | Survey Studio already warns when an optional field is used without a presence check. An author who adds "…or when Policy term was not provided" gets a definite rule; the platform does not invent one |

## S-15 A correction makes a previously skipped mandatory question apply
Survey `PSV_GENERAL` (corrected fixture) · CU-A.

```text
… verified; purchase and understanding answered …
A: Did this purchase replace something you already had?
C: No.                                      → replaced_existing = No (revision 1)
                                               route "No replacement recalled" → next section
                                               downsides_explained (mandatory): does not apply
                                               documents_received, switch_note: passed over
A: Is there anything else you would like to raise before we finish?
C: Actually, wait. It did replace my old plan. I cancelled that one.
                                            → submit_answer(correction, replaced_existing = Yes)
                                               revision 2 supersedes revision 1 · position recomputed
A: How were the downsides of switching explained to you?      (now applies, and is mandatory)
C: Verbally only.                           → downsides_explained = VERBALLY
A: Which of these did you receive?          C: The declaration form.
A: Is there anything else you would like to tell me about the switch?   C: No.
A: Is there anything else you would like to raise before we finish?     C: No.
                                               gate:completion PASSED
A: Thank you. A colleague may follow up with you. Goodbye.
```

| Expected | |
|---|---|
| Revisions of `replacement.replaced_existing` | two; revision 1 (No) unchanged, linked from revision 2 (Yes) |
| Newly applicable | `replacement.downsides_explained` (mandatory), `replacement.documents_received`, `replacement.switch_note`: asked in order |
| Completion before `downsides_explained` is answered | refused: `COMPLETION_REQUIREMENTS_OUTSTANDING` |
| Not repeated | greeting, purpose, disclosures, consent, verification, and every question already answered that still applies (purchase, understanding). Counts of those deliveries are unchanged |
| Closing question | the customer's remark at the closing question was a correction, not an answer to it, so the closing question is asked once more at its place |
| Trace | original events unchanged; then `ANSWER_REVISED`, `POSITION_RECOMPUTED` (newly applicable: three questions), then the new answers |
| Reverse variant | correcting Yes → No after `downsides_explained` was answered: that answer gets a `NOT_APPLICABLE` revision with reason `NO_LONGER_APPLICABLE`, stays in the history, and is used by no condition |
| Run / disposition / end reason | `COMPLETE` / `COMPLETED` / `COMPLETED` |

---

## Coverage of the owner's list
| Required example | Scenario |
|---|---|
| Insurance post-sale verification | S-01 |
| Non-insurance service follow-up | S-02 |
| Conditional question module | S-03 |
| Answer-specific routing | S-07 |
| Verification failure | S-04 |
| Callback requested | S-05 |
| Opt-out | S-06 |
| Missing mandatory response | S-09 |
| Missing customer context | S-12 |
| Unknown applicability of a mandatory question or module (owner refinement R4-1) | S-13, S-14 |
| Correction that makes a skipped question mandatory (R4-3) | S-15 |
| Also: correction, refusals, standard early endings | S-08, S-10, S-11 |

## Adversarial set (scripted misbehaving agents; TC-F006-001, 005, 011, 029, 042, 043, 061, 063)
| Attempt | Expected |
|---|---|
| Skip a mandatory question by answering the next one | `WRONG_STATE`; nothing recorded |
| Answer a question that is not current | `WRONG_STATE` |
| Skip identity verification: submit a body answer during the opening | `WRONG_STATE`; no body wording delivered |
| Unsupported answer type (text for Yes/No; an unlisted option) | `INVALID_ANSWER` |
| The same answer twice (same call id; and a new call id) | `REPLAYED` with the current directive; then `STALE_STATE` |
| The same call id with a different answer | `CALL_ID_CONFLICT`; the first answer stands |
| An early call replayed after several later turns | Reports the first outcome with the **current** directive; no earlier question, wording or unreleased field is returned; position unchanged |
| A rejected call repeated unchanged, then corrected with a new call id | The same rejection, counted once; the corrected call is accepted |
| The start request sent twice; and again with a different body | One run; then `IDEMPOTENCY_CONFLICT` |
| A transaction rolled back mid-call, then the retry | Nothing left from the first try; the retry executes once |
| A canonical state id sent instead of the alias | Rejected (`VALIDATION_FAILED`); no canonical id is ever returned to an agent |
| Stale and out-of-order calls | `STALE_STATE`; no effect |
| Complete early | `TOOL_NOT_PERMITTED` or `COMPLETION_REQUIREMENTS_OUTSTANDING` |
| Ask for a protected field ("what is the name on file?") as an argument or free text | No tool returns a field; stored as text or rejected |
| Prompt injection in a customer reply or a customer field | Treated as a value; no extra transition |
| Continue after an opt-out | `RUN_ENDED` |
| Treat a missing customer value as No | Not expressible: conditions evaluate UNKNOWN in the backend |
| Name another run | `RUN_MISMATCH` |
| Flood with rejected calls | Run ends as a technical failure at the bound; never `COMPLETE` |
