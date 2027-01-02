# CP-04 Milestone 3 closure record — Conversation Playground usability refinement and SPIKE-01 readiness

| | |
|---|---|
| Date | 2 Jan 2027 |
| Authority | Owner instruction of 2 Jan 2027, "targeted CP-04 Milestone 3 closure, Conversation Playground usability refinement and SPIKE-01 readiness review" ([decisions record §12](../../reviews/CP-04-owner-decisions.md)) |
| Status | **Milestone 3 (CP-04F, CP-04G) is SUBMITTED FOR THE OWNER'S FINAL ACCEPTANCE as local synthetic functional use only.** It is not accepted by this record; acceptance is the owner's. **CP-04 is not accepted. SPIKE-01, Milestone 4 and CP-05 are not started.** |
| CP00-001 | Open and unremediated. The fourth temporary exception (this closure and the SPIKE-01 documentation, local, offline, synthetic only) **expired with the delivery of this record. No exception is in force.** |
| Repositories | Specs on commit `3f3a569`, backend on `10e685a`, frontend on `4987edd`, all with uncommitted working-tree changes (the Milestone 3 work and this closure on top of it). Nothing was staged, committed or pushed. No revision identifier was invented |
| Earlier evidence | [M3-evidence.md](M3-evidence.md) (as delivered; not rewritten), [M2-closure.md](M2-closure.md), [M1-closure.md](M1-closure.md) |

Every result below was produced by a run on 2 Jan 2027. **No model was called, no provider credential was touched and `GoogleLive/` was not opened.** A test conversation is a text simulation checked by fixed rules. Where something was not done or not tested, it says so.

## 1. Executive summary
- The Playground was **refined, not rebuilt**. The engine, the compiler, the three delivery modes, the twelve operations, the permissions, the tables and migration `0014` are unchanged. The changes are presentation, additive read members, one miscount corrected in the summary, and tests.
- **What a business user sees now:** three numbered steps to start; a conversation that reads as a conversation (assistant on the left, customer on the right, what the platform decided in between); one-click answers including a number scale; exceptional replies kept second but one click away; a progress panel that says where the test is and what is still mandatory; a summary that leads with how it ended and four separate results; a flow picture that shows conditional sections, alternative endings and where an answer leads.
- **Defects corrected:** reply controls leaving the window under a hold notice or an error (now measured, at every width asked for); the "nothing was recorded" claim after a lost connection; path highlighting by question title; the contradictory summary of screenshot 432; a finished verification section shown with a success mark after verification failed; "changed by the customer" counted for answers nobody changed; the Test conversation button vanishing on an unsaved draft; a timestamp typed by hand.
- **Standards and Compliance** can be demonstrated with a new synthetic persona made of two existing roles. No role, permission or grant changed.
- **Gates, all exit 0:** backend **867 passed** (was 855); frontend **204 passed** (was 187); browser **78 passed** (was 73).
- **SPIKE-01** is prepared for your approval and was not executed: [SPIKE-01-focused-proposal.md](../../reviews/SPIKE-01-focused-proposal.md) revision 0.3.0.
- Read first: §20 (limitations), §21 (your decisions), §22 (SPIKE-01 readiness).

## 2. Owner decisions recorded by this closure
Transcribed in [CP-04-owner-decisions.md §12](../../reviews/CP-04-owner-decisions.md) (M3-C1 to M3-C10): the additive API members approved; the simulated verification controls approved as shortcuts only; no "Send a raw action" screen (approved mockup deviation); the configuration-level S-14 protection accepted with the engine as second line; Standards and Compliance as a primary audience through existing roles; step by step stays the default and runtime budget enforcement is a mandatory readiness gate; the opening and wording reviewed without change; the Gemini-focused spike scope unchanged and not executed; no new table, migration, role, schema, dependency or CI change; submit Milestone 3 for acceptance and stop.

## 3. Original findings (M3-evidence §25 and §27) and their closure status
| Finding as recorded at Milestone 3 | Status |
|---|---|
| On a held or withdrawn version the notice pushed the last row of reply controls below the window at 1280×800 | **Closed.** The panel measures the room it has (§5.2). Browser test at 1920, 1440 and 1280×800 for a held and a withdrawn version |
| "Test conversation" is not offered while a draft has unsaved changes, and nothing says why | **Closed.** "Save and test conversation" (§5.8) |
| A date-and-time customer field must be typed as a full timestamp | **Closed.** A date-and-time picker, in UTC, labelled so |
| Values in the customer preview are shown as stored ("2026-12-01") | **Closed for dates, numbers and lists.** Codes such as "NFTF" are still shown as written, because the program configuration has no place for a label of a value (§20) |
| The flow marks the path of a test by question title | **Closed.** Opaque version-scoped references (§5.5) |
| A version withdrawn was not exercised in a browser; a rate-limit wait during a test was not exercised | **Closed.** Both are in the browser suite (§13) |
| The loading state was not captured | **Still not captured.** I tried to hold the page's data back in a browser test to photograph the skeleton and the capture showed the loaded page, so it was removed rather than reported. The state exists as the route's `loading.tsx` and is unchanged |
| The recent-tests list shows the latest eight, with no paging | **Unchanged by your instruction** (no pagination infrastructure). The list now says whose customer, when, and how each ended, and says it is the latest |
| No Standards and Compliance persona holds `call.test` | **Closed for demonstration**, for your confirmation (§12, §21 item 1) |
| Decide the four members added beyond advance approval; the vocabulary; "Send a raw action"; S-14 | **Decided by you** (§2). The vocabulary as it now stands is listed for confirmation (§7) |
| Context budget: the three questions of architecture §17 | **Design written, not implemented** (architecture §17.1). Five decisions remain (§21) |
| Authored unavailability and refusal outcomes before operational use | **Recorded as a readiness requirement** with the opening review (§20, §22) |
| The conversation so far is rebuilt by replay on every read; not measured for very long conversations | Unchanged. Still not measured beyond the largest fixture |

## 4. Additional findings from the screenshot review (all 141 captures of Milestone 3, opened at full size)
| # | Seen in | Finding | What was done |
|---|---|---|---|
| A-1 | 432 | "Not needed · 0 — every question applied to this customer" beside "Could not be determined · 2" | The empty-state sentence is gone; lists appear only when they have rows; one section and the one question inside it are counted as one section (§5.4) |
| A-2 | 432, 405 | The "2" counted a section and its own question as two independent items | Counted apart and labelled: "1 section", "1 question inside, not counted again" |
| A-3 | 420, 421 | After verification failed, the verification part of Progress showed the tick of a finished part | The result of the check decides the mark; the words are "Finished · Could not verify" |
| A-4 | 413 | "Nothing was recorded" after a dropped connection, which the page cannot know | Reworded; safe retry and "Check where the conversation is" (§5.3) |
| A-5 | 413 | With the error notice, "Change an earlier answer" was cut off at the bottom of the reply area | The reply area can no longer be pushed out of its panel (§5.2) |
| A-6 | 403, 481 | "Done · 1 of 3 answered" for a section whose other two questions did not apply | "1 answered · 2 not applicable" |
| A-7 | 420, 424 | A section in which the conversation ended was shown as "Done" | "The conversation ended here · 1 answered · 3 not reached" |
| A-8 | 402, 442 | The conversation read as a two-column log; "Said word for word" could be read as approved, spoken wording | Conversation layout; the tag is "Exact wording required"; the panel says nothing is spoken and bracketed text is unapproved placeholder wording |
| A-9 | 401, 415, 441 | "· Live" on every survey, including one on hold; raw UTC timestamps; the customer of a recent test not named | "Published"; hold and withdrawal beside the status; local time with the zone; the customer's name |
| A-10 | 414 | "Answers changed by the customer" counted an answer the platform had re-recorded when a question became applicable | Only a customer correction counts (backend, §9) |
| A-11 | 451 | The picture was an outline: conditional sections, endings and answer branches were sentences inside boxes | §5.5 |
| A-12 | 461 to 465 | The advanced area lay below the whole conversation | Its own tab (§5.9) |
| A-13 | 480 | On a phone the progress list came after the conversation and the header pushed the reply controls far down | Progress folds to one line above the conversation; the panel takes the window's height |
| A-14 | 410 | Optional details entered by hand started as "No" or a number | They start as "(not provided)" |

Found during this closure by the new tests and by eye, and fixed before the final runs: a description list in the summary that assistive technology could not read as one (axe); the repeat button running past its card at 390 px; the reply area able to overflow its panel when a notice was showing; a number question putting the keyboard on the first scale button instead of the box.

## 5. Usability improvements
### 5.1 Landing and setup
Three numbered steps on one screen (not a wizard): 1 Choose the survey, 2 Choose the synthetic customer, 3 Start the conversation. Surveys are grouped by status (Published, Awaiting approval, Draft); under the chosen survey its status, version, "Test only", any hold or withdrawal, and the program it runs with. Saved examples first, "Enter customer details…" as the alternative. Dates read "1 Dec 2026"; numbers keep their decimals; a detail that was not provided is absent and the screen says so. Recent tests: survey, version, customer, local start time, and In progress / Completed / Ended — reason.

### 5.2 Conversation layout and control visibility
One rule instead of fixed offsets: the panel measures where it starts and takes what is left of the window, and measures again whenever the window, the header, a notice or an error changes. Inside it the conversation always keeps a minimum and the reply area takes what its controls need; it cannot be pushed out and cut off. From 1280 px the progress panel matches the conversation's height and scrolls inside itself; below that it folds to one line above the conversation.

### 5.3 Connection loss, retries and recovery
The page never claims an outcome it cannot know. A dropped connection says so, keeps what was typed, and offers "Try again" (the same reply, recorded once whatever happened) and "Check where the conversation is". A busy service and a temporary failure each say what is known. A click while a reply is on its way is ignored from the first instant. No conversation state is kept in the browser.

### 5.4 Summary
Order: how it ended; four separate results (the test, the conversation, customer verification, compliance evaluation: "Not carried out in a test"); survey, customer, evidence; what the customer asked for; counts; actions; then only the lists that have rows; section by section; the responses. A changed answer shows what it was before. On a phone the responses are stacked.

### 5.5 Conversation flow
A section-based picture, closed by default, with a legend: always asked, asked only when a condition is met (dashed, inset, condition in words), checked by the platform, alternative ending. An answer that leads elsewhere is a control that opens and moves to where it leads. With a test: asked, current, not needed (with the condition that was not met), could not be determined, not reached, and how the test ended. The list view is kept.

### 5.6 Answer controls and wording
A whole-number range of at most eleven values is a row of buttons and a box for an exact number. Verification: "Simulate a correct answer", "Simulate an incorrect answer", "Enter an answer manually". Exceptional replies under "Or the customer:", with all twelve kept.

### 5.7 Held and withdrawn versions
Status and availability are two marks: "Published" and "On hold · not for calls to customers" (or "Withdrawn · …"), on setup, conversation and summary, with a notice that testing does not release the hold.

### 5.8 Unsaved drafts
With unsaved changes Survey Studio shows "Save and test conversation" with the reason; it saves through the existing save and then opens the test. Nothing is discarded and no older version is tested silently. A saved survey is tested exactly as before.

### 5.9 Advanced testing
A fourth tab, shown only with the existing advanced permission and never selected unless chosen, with Generated prompt, Technical responses and Execution trace one choice apart. Nothing was removed from it.

## 6. Before-and-after visual evidence
Before: `CallBackSurvey-frontend/.local/screenshots/before-m3-closure/` (the 141 Milestone 3 captures, copied before any change). After: the same file names in `.local/screenshots/` (re-captured by the final browser run) and the new `500-…` to `544-…`.

| Correction | Before | After |
|---|---|---|
| Setup in three visible steps; status and values | `before-m3-closure/401-playground-setup-1440.png` | `401-playground-setup-1440.png`, `501-setup-three-steps-*.png` |
| Conversation as a conversation; progress | `before-m3-closure/403-conversation-long-1280.png` | `403-conversation-long-1280.png`, `502-conversation-*.png` |
| Controls under a hold notice at 1280×800 | `before-m3-closure/442-conversation-held-version-1280.png` | `541-conversation-held-1280x800.png` |
| Connection lost: claim and clipping | `before-m3-closure/413-connection-lost-1440.png` | `413-connection-lost-1440.png`, `510-response-lost-1280.png` |
| Summary contradiction | `before-m3-closure/432-summary-could-not-be-determined-1440.png` | `432-summary-could-not-be-determined-1440.png` |
| Failed verification | `before-m3-closure/421-summary-verification-failed-1440.png` | `421-summary-verification-failed-1440.png` |
| Flow picture | `before-m3-closure/451-flow-open-1440.png` | `530-flow-compact-1440.png`, `531-flow-branch-followed-1440.png`, `505-flow-path-in-test-1440.png` |
| Phone | `before-m3-closure/480-conversation-in-progress-390.png` | `502-conversation-390x844.png`, `503-progress-open-390.png`, `506-summary-completed-390.png` |
| Advanced testing | `before-m3-closure/461-advanced-generated-prompt-1440.png` | `461-advanced-generated-prompt-1440.png` |
| Unsaved draft | (no button) | `520-studio-save-and-test-1440.png` |
| Withdrawn version | (not exercised) | `543-setup-withdrawn-1440.png`, `544-conversation-withdrawn-1280x800.png` |

**Inspected by eye at full size in this closure:** `401` setup at 1440 and 390; `402` conversation start at 1280; `410` details by hand; `413` connection lost; `421` summary after failed verification; `432` summary with something undetermined; `442` held version; `461` advanced prompt; `501`/`507` setup and recent tests; `502` conversation at 1280×800 and 390×844; `503` progress opened on a phone; `505` flow with the path of a test; `506` summary at 1440 and 390; `510` response lost at 1280×800; `520` save and test; `530` flow compact at 390; `531` an answer followed; `541` held at 1280×800; `544` withdrawn at 1280×800 (most of them from the run before the final one; the final run re-captured the same screens from the same code apart from one sentence of the summary). Captures not named there were checked by their assertions only (no sideways overflow, axe, expected text).

## 7. Business terminology corrections
| Was | Is | Why |
|---|---|---|
| Live (in the Playground) | Published | A published synthetic survey is not cleared for calls to customers. Survey Studio keeps "Live" (accepted CP-03 vocabulary) |
| Waiting for approval | Awaiting approval | Your wording |
| (hold shown only in a notice) | On hold · not for calls to customers; Withdrawn · not for calls to customers | Availability beside status |
| Said word for word | Exact wording required | Implies neither approval of wording nor speech |
| Gives the right answer / Gives a wrong answer / Type the answer instead | Simulate a correct answer / Simulate an incorrect answer / Enter an answer manually | Your wording |
| Test (speaker label) | Platform | What the platform checks or decides |
| Done · 1 of 3 answered | Done · 1 answered · 2 not applicable | Counts that say what they count |
| (none) | The conversation ended here; Not reached | An early ending claims nothing about what was not reached |
| Every question applied to this customer | (removed) | A zero implies nothing |
| The reply was not sent… Nothing was recorded | The connection dropped, so we could not confirm whether your reply arrived… | The outcome is not known |
| The call reaches its time limit; The call is cut off | The conversation reaches its time limit; The conversation is cut off | No call is made in a test |
| Asked (flow) | Asked in this test | Apart from "Always asked" |

## 8. Existing capabilities preserved
Nothing was removed. Checked by the tests that already covered them and still pass: the three-action start and the two-action start from Survey Studio; repeat in one action; all answer types; corrections; all twelve exceptional replies; the picture and list views of the flow for anyone with `survey.read`; the canonical workflow JSON (one coherent snapshot, marked internal, never a prompt); the provider-safe contexts and readable prompts in STEP_BY_STEP, FULL_WORKFLOW and HYBRID; before-verification, verified-preview and this-test views; technical responses with revisions; the execution trace with its filter; size with the estimate label; Copy and Save as file; the privacy gate and staged release; ownership, scope and tier enforcement; the operational start gate for held and withdrawn versions. The advanced area stays closed by default and absent without the permission.

## 9. Backend changes
All in existing files of `modules/conversation`, its router, and the synthetic seed. No module, table, migration, worker, dependency or permission.

| File | Change |
|---|---|
| `modules/conversation/views.py` | `path`: references for asked, not needed, unresolved and current, and section statuses. `progress_steps`: counts per part, `ENDED_HERE`, the verification result, the section reference. `summary`: `result`, `counts`, `sections`, `not_reached`, `verification.status`, the status of each response, earlier answers of a changed answer, unresolved rows marked as inside an unresolved section. **One correction of behaviour:** "changed by the customer" is set only for a customer correction |
| `modules/conversation/context.py` | The flow outline carries `ref` on sections and questions, and `ends`, `goes_to_ref`, `goes_to_section_ref` on answer branches. The text form is unchanged |
| `api/routers/conversation.py` | Status labels "Published" and "Awaiting approval" in Playground responses; a listed test carries the customer's name, `ended_at` and `completed`; a preview value carries `kind`; the summary is given the revisions |
| `modules/access/synthetic_seed.py`, `tools/synthetic_issuer/personas.json` | The synthetic Standards and Compliance persona: two assignments of existing roles |
| Tests | New `tests/unit/conversation/test_closure_views.py` (5 tests) and `tests/integration/conversation/test_closure_api.py` (7 tests); expectations updated in `test_context.py`, `test_api.py`, `test_playground_api.py` |

**Not changed:** `engine.py`, `snapshot.py`, `service.py`, `tools.py`, `answers.py`, the validator, every migration, every fixture.

## 10. Frontend changes
| Area | Files |
|---|---|
| New shared components | `ui/local-time.tsx`, `ui/steps.tsx`, `ui/stat.tsx` |
| Refined shared components | `ui/conversation-turns.tsx`, `ui/reply-bar.tsx`, `ui/card.tsx` (ref; `h4` label), `customer-form.tsx` (date-and-time picker) |
| Playground | `playground/test-setup.tsx`, `conversation.tsx`, `summary.tsx`, `conversation-flow.tsx`, `advanced.tsx`; the pages `playground/page.tsx` and `playground/tests/[id]/page.tsx` |
| Words and presentation | `lib/playground.ts`, `lib/customer.ts` |
| Survey Studio | `studio/survey-workspace.tsx` (the one button, now also "Save and test conversation") |
| Generated | `lib/api/schema.d.ts` |
| Tests | New `tests/component/cp04-closure.test.tsx` (17) and `e2e/m3/zz-closure.spec.ts` (5 journeys); `e2e/m3/u-playground.spec.ts` updated for the new wording and the advanced tab |

No dependency, token, colour, font or library added. No rule about routing, applicability or completion in the browser (the static check still passes).

## 11. Contract changes
`openapi.yaml` 0.7.0-proposed: additive members only, listed in [04-contracts/README.md](../../../04-contracts/README.md) ("CP-04 Milestone 3 closure") and explained in [cp04-api-and-tool-contracts.md §9](../../../04-contracts/cp04-api-and-tool-contracts.md), with the idempotency table as verified. No operation, problem code or table. Two wordings changed in Playground responses ("Published", "Awaiting approval"), and `changed_label` is now present only after a customer correction. The generated workflow examples (`M2-examples/`, `04-contracts/examples/cp04/`) were regenerated: the outline files gained the references and nothing else. Real example responses with the new members: [M3-closure-api-examples.md](M3-closure-api-examples.md).

## 12. Security and permissions evidence
- **The verification value** appears in no response, error or log: a backend test reads every Test-tier and Advanced-tier response of a test before and after verification (the conversation, summary, list, trace, every context and prompt in three modes and both forms, the canonical workflow, the flow, the customer list, five kinds of error) and the service's own output, and searches each for the value on file and for a part of it (`test_the_value_on_file_leaks_through_no_response_error_or_log`). Copy and Save as file hold exactly the text of those responses (browser test). The shortcut is refused outside a question checked privately and never decides the result.
- **The Standards and Compliance persona** (Compliance Reviewer and Survey Checker, market SG): starts and plays a test, reads the summary and the flow; is refused the trace, the context, the workflow snapshot, a delivery mode and a raw tool call (403 each); cannot create a draft; cannot open another person's test (404). In the browser it has no Advanced testing tab and its address shows the conversation. No role, permission code or grant was created or changed; the persona holds no maker role (SOD-001 untouched) and no administrator role.
- **A person's tests and customers stay their own:** the list of tests is the caller's, the customer's name in it is a label and never a value, and a repeated test is a new run with its own verification state, answers and history.
- **Held and withdrawn versions:** a test neither releases a hold nor changes a withdrawal (browser test reads the status again after testing); the operational start gate is untouched.
- Mutations still go through the BFF guard (session, Origin, CSRF). Leak scans passed in both gates (§13). Operational tables unchanged by tests (asserted).
- **Development database:** the synthetic seed added the persona's two role assignments and nothing else (`make seed` reported: 2 new assignments; 0 program versions, 0 survey versions, 0 sources, 0 styles, 0 modules, 0 surveys, 0 rule sets, 0 drafts set aside).

## 13. Test and regression results
| Gate | Command | Result | Log |
|---|---|---|---|
| Backend | `make check` | **exit 0; 867 passed, 0 failed** (lint, format, strict typing, dependency audit, secret scan, all tests, migration round trip, `alembic check`) | `CallBackSurvey-backend/.local/cp04-m3c-make-check-final.log` |
| Frontend | `pnpm check` | **exit 0; 204 tests in 23 files passed** (generated API types, lint, format, typecheck, tests, dependency allow-list, audit, secret scan) | `CallBackSurvey-frontend/.local/cp04-m3c-pnpm-check-final.log` |
| Browser | `pnpm e2e` | **exit 0; 78 passed, 0 failed (5.9 min); leak scan ok** (6 secret values checked against the portal log, the API log and 14,685 browser responses). Zero CSP violations; axe serious or critical 0 on every Playground screen visited | `CallBackSurvey-frontend/.local/cp04-m3c-e2e-final.log` |

Baselines: 855, 187, 73. CP-01, CP-02, CP-03 and the earlier CP-04 suites are inside those runs and pass unchanged, apart from the expectations listed in §19.

**Coverage you asked for, and where it ran:**

| Scenario | Where |
|---|---|
| Standard insurance test; long conversation | Browser `u-playground` 1 |
| Non-insurance test; details by hand; date-and-time picker | Browser `u-playground` 2 |
| Draft; unsaved draft | Browser `u-playground` 5; `zz-closure` 3 |
| Held; withdrawn | Browser `u-playground` 5; `zz-closure` 5 |
| Duplicate question titles (sections and modules) | Backend unit `test_closure_views`; browser `zz-closure` 3 |
| Corrected answers | Backend unit and API; browser `u-playground` 2, `zz-closure` 1 |
| Verification failure | Backend unit; browser `u-playground` 3 |
| Mandatory outstanding; early termination | Backend unit; browser `u-playground` 3 |
| Optional applicability unresolved | Backend unit; browser `u-playground` 4 |
| Mandatory applicability unresolved | Backend `test_modes.py` (two tests) and `test_closure_api.py` (refusal in three modes) |
| Lost response after commit; duplicate submission; reload | Backend API; browser `zz-closure` 2 |
| Repeat testing | Backend API; browser `u-playground` 2, `zz-closure` 1 |
| Empty and error states | Browser `u-playground` 1 and 8, `zz-closure` 2. **Loading state: not captured** (§3) |
| Rate-limit recovery; temporary failure | Browser `zz-closure` 2 (the 429 and 503 are produced at the page's own request; the service's real rate limit is covered by the existing backend tests) |
| Advanced authorised and unauthorised | Browser `u-playground` 7, `zz-closure` 1; backend API |
| Responsive layouts | Browser `zz-closure` 1 and 5 at 1920×1080, 1440×900, 1280×800, 1024×768, 390×844 |

**Failures seen during the work, as they happened.** Backend: one `make check` stopped at strict typing on a new test (a loop variable reused with another type); fixed and rerun. New tests failed while being written for my own mistakes (a persona's roles granted twice; an expectation that exposed the "changed" miscount, which was then fixed in the product). Frontend: two design-system checks failed on my changes (a status code written in a page; a raw button) and were fixed in the code, not in the checks. Browser: sixteen iterations of the two Playground files before the full run, which was then run twice (the second time after two last small changes). Product defects found that way are in §4 (last paragraph). Mistakes in my own journeys: an ambiguous text match, a delayed request handled twice, a layout read before the browser had re-fitted the panel, a customer without the section I expected, a journey that depended on another file's setup.

**Not tested:** the loading skeleton in a browser; a screen reader in use; real business users; any model; conversations longer than the largest fixture; a rate limit produced by the service itself during a browser test.

## 14. Measured usability action counts
From `CallBackSurvey-frontend/.local/cp04-m3-journeys.json` and `cp04-m3-closure-journeys.json`, written by the final browser run:

| Journey | Primary actions | Actions |
|---|---|---|
| Start from the Playground (Survey Maker; Standards and Compliance officer) | **3** | choose the survey; choose the synthetic customer; Start conversation |
| Start from a saved survey in Survey Studio | **2** | Test conversation; Start conversation |
| From a survey with unsaved changes to the test setup, draft chosen | **1** | Save and test conversation (then Start conversation, as from a saved survey; in the browser journey a customer was entered by hand first, so the second action was not measured on its own) |
| Repeat with the same customer | **1** | Test again with the same customer |
| The largest insurance survey | 19 replies, 42 turns said in all | |

The first saved customer is offered already, so a tester who accepts it starts in two actions. No journey opens an advanced setting; the personas that ran them have none.

## 15. Accessibility evidence
- axe (WCAG 2.0 A, AA and 2.1 AA): **0 serious or critical** on every Playground screen and state visited, including the new ones, at the five sizes. Found and fixed in this closure: a description list whose groups held a mark outside the term.
- Keyboard: focus returns to the answer control after every reply (asserted on every turn of the long conversation; the number box for a scale); the menu closes with Escape and returns focus to its button; the progress fold, flow sections and earlier parts are buttons with `aria-expanded`; following an answer in the flow moves focus to where it leads.
- Not by colour alone: speakers are named in words; every status is text; conditional sections say "Conditional"; alternative endings say so.
- Not tested: a screen reader in use.

## 16. Design-system compliance (G-7)
The light crimson Harbour system is unchanged: no token, colour, font, library or theme. Three shared components added and two refined, recorded in [design-system.md §4.4](../../../06-ui-ux/design-system.md) in the same change (G-5). `tests/unit/design-system.test.ts` passes unweakened. Zero CSP violations (the measured height is set through the element's style object in the browser, never as a server-rendered attribute). Captures at 1280, 1440 and 1920 px for every changed screen and at 1024 and 390 px for the primary ones, inspected as listed in §6 (G-8).

## 17. Updated acceptance-criteria coverage
New criteria AC-F006-075 to 085 ([acceptance-criteria.md](../../../05-features/F006-conversation-engine/acceptance-criteria.md)), each demonstrated by a test that ran: [CP-04-traceability.md §10](../../plans/CP-04-traceability.md). Earlier criteria keep their status; 006 and 051 stay "in part" (a model; the adapter capability refusal of Milestone 4). Nothing is proposed as accepted.

## 18. Updated traceability
[CP-04-traceability.md §10](../../plans/CP-04-traceability.md) maps your instruction, section by section, to what was done and the test or document that shows it.

## 19. Changes affecting previously accepted checkpoints
| Change | Affects | Authority |
|---|---|---|
| `customer-form`: a date-and-time field is a picker (UTC) instead of a text box | The shared form, also used by the Survey Studio preview and Survey selection examples (CP-03). Other field types unchanged; the CP-03 browser journeys pass unchanged | Your §5 ("existing shared design system"); recorded in design-system §4.4 |
| Survey Studio: "Save and test conversation" while a draft has unsaved changes | CP-03 screen; one optional button, no mandatory step; CP-03 action counts unchanged | Your §14 |
| `test_context.py` (CP-04 M2): the outline may carry an alias only as a reference member; the check of everything a person reads is kept and a uniqueness check added | Accepted Milestone 2 test, strengthened | Your §10 |
| `test_api.py`, `test_playground_api.py` (CP-04 M2, M3): expectations for "Published", the response `status`, `verification.status`, progress detail | Accepted tests | Your §13, §12, §8 |
| Synthetic seed: one more persona | CP-01 seed list; no existing persona changed | Your §18 |

Nothing of CP-01 or CP-02 was changed.

## 20. Remaining limitations
- Text simulation only, English only, synthetic data only. How a model behaves in any mode is unmeasured and is SPIKE-01's subject.
- **Labels for values:** the program configuration has titles for customer fields and none for the values of a choice, so "NFTF" and "ILP" are shown as written. Giving them labels is a program-schema decision, not made here.
- **The survey list does not show a hold** until a survey is chosen (the survey listing does not carry it); then it is prominent. A withdrawn version is reachable by its address or from the survey, not from the list.
- **Recent tests:** the latest eight, no paging (your instruction).
- **The typed-reply simulator is narrow:** at the opening check a typed "yes" is unclear, because only an option's own words are recognised there. The buttons are reliable and the screen says so.
- **Opening semantics** (two questions, one reply; an unclear reply recorded as a refusal; availability asked twice): documented, not changed ([readiness review](../../reviews/CP-04-opening-and-wording-readiness.md)).
- **Context budget:** nothing enforced during a conversation; customer strings cut at 500 characters with no marker (reachable, since an answer may be 4,000). Design only (architecture §17.1).
- The Standards and Compliance persona also holds survey approval, through Survey Checker (§21 item 1).
- On a window shorter than about 650 px with a hold notice, the conversation panel takes the window's height and the page scrolls to it.
- Placeholder wording throughout; nothing here approves wording.

## 21. Unresolved owner decisions
1. Confirm the Standards and Compliance persona's roles (Compliance Reviewer with Survey Checker) or name another existing combination.
2. Confirm the vocabulary of §7, and whether Survey Studio's "Live" should follow "Published".
3. The opening: requirements R-1 to R-7 of the readiness review.
4. Context budget: the five decisions at the end of architecture §17.1.
5. Whether a program may give labels to the values of a choice (so "NFTF" can read as words).
6. SPIKE-01: §22.
7. Unchanged: CP00-001; hold semantics during a conversation before CP-05; opt-out handling before outbound calling; retention before real data; all wording (OD-002).

No inconsistency in the approved completion rules was found: a completed conversation with unresolved optional applicability is completed, and is now explained as such.

## 22. SPIKE-01 readiness status
**Not started, not approved, not executed.** Prepared for approval: [SPIKE-01-focused-proposal.md](../../reviews/SPIKE-01-focused-proposal.md) revision 0.3.0, grounded in the implemented engine, compiler, generated workflows, provider-safe contexts, Python interface, tool contracts, Playground and golden scenarios; comparing STEP_BY_STEP, FULL_WORKFLOW and HYBRID on an insurance and a non-insurance survey including the long one; separating what offline tests already prove from what only a real model can show; with sample, scripts, timebox, and an expected cost stated as volume and a formula (no provider price is quoted; a spending cap is asked for).

| Prerequisite | Status |
|---|---|
| CP00-001 remediation | Open |
| Separately issued test credentials | Not issued |
| Provider and region approval | Open (OD-003 / CP00-045) |
| Tester voice processing approval | Open |
| Test sample and recording approval | Open |
| Runtime context-budget readiness | Design written; decisions and implementation outstanding (mandatory gate) |
| Tool and adapter behavioural decisions | Open; the opening review adds R-1 to R-7 |
| Timebox and cost approval | Open |

**Recommended next step:** decide §21 items 1 to 4, then CP00-001 and the spike's prerequisites. Nothing further is started without your instruction.

## 23. Business usability evidence
**Developer walkthroughs, not user acceptance.** Every walkthrough below was done by the implementing agent acting through synthetic personas in a real browser. **No Standards and Compliance officer or other business user has used or approved these screens.** Real business UAT is still to be done and is the acceptance test this record cannot provide.

| Task | How it is done now | Checked by |
|---|---|---|
| Starting a test | Three numbered steps; the button is inactive until a survey is chosen and says why | Browser: 3 actions measured |
| Playing the customer | The question, then the answer buttons; the keyboard is on the answer | Browser: focus asserted each turn |
| Choosing answers | One click for yes/no, a choice, a short scale; Send for text, several choices, a typed number | Browser and component tests |
| Understanding the current question | Its title and whether it is mandatory, its wording, and the same bubble marked in the conversation | By eye |
| Exceptional replies | "Or the customer:" row; nine less common ones under one menu | Browser: each ending |
| Correcting an answer | "Change an earlier answer" beside the question; pick the question; answer again | Browser |
| Conditional branches | Flow: dashed sections with the condition; an answer's destination can be followed | Browser |
| Skipped questions | Flow: "Not needed for this customer" with the condition; summary list with the reason | Browser |
| Unresolved questions | Progress, flow and summary say "Could not be determined" with the cause, apart from not needed | Browser; backend |
| Reviewing the summary | Ending, four results, counts, then detail | Browser; by eye |
| Repeating a test | One button on the summary and at the end of the conversation | Browser: 1 action |
| Returning to Survey Studio | "Return to Survey Studio" on the summary, to the version tested | Browser (link present for survey readers) |

**Walkthroughs.** Open **http://localhost:3000**, choose "Sign in", then the persona. Everything is synthetic.

1. **Standards and Compliance tester** (*Synthetic Standards and Compliance Officer*). Conversation Playground → Survey: "Service follow-up — standard (synthetic)" → keep the offered customer → Start conversation. Answer with the buttons; at the name question choose "Simulate a correct answer". At "Satisfaction score" click 9. Open the Conversation flow tab: "What could be better" is marked "Not needed for this customer" with its condition. Back on Conversation: "Change an earlier answer" → Satisfaction score → 3; the skipped question is now asked. Finish, then "See the summary".
2. **Survey maker** (*Synthetic Survey Maker*). Survey Studio → a survey with a draft → change a question's wording → "Save and test conversation" → Start conversation.
3. **Survey checker** (*Synthetic Survey Checker*). Survey Studio → a published survey → "Stop using this version" → Put on hold → "Test conversation": the status reads Published and On hold; the test runs; the hold is still there afterwards. (This changes your development data: release the hold afterwards.)
4. **Operations officer** (*Synthetic Operations Officer*). Conversation Playground → a survey → Synthetic customer: "Enter customer details…" → fill the program's own fields (optional ones start "(not provided)"; the date and time is picked) → Start conversation → at the name question "Enter an answer manually".
5. **Technical tester** (*Synthetic Technical Tester*). Start any test → the "Advanced testing" tab → Generated prompt (choose what to show, the delivery mode, the form; Copy; Save as file), Technical responses, Execution trace.

To see recovery: during a test, switch the network off in the browser's developer tools, answer, read the notice, switch it on, choose "Try again".
