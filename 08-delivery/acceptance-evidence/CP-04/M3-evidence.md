# CP-04 Milestone 3 evidence — Conversation Playground (CP-04F, CP-04G)

| | |
|---|---|
| Date | 2 Jan 2027 |
| Scope | Targeted Milestone 2 closure, then batches CP-04F and CP-04G: the Conversation Playground frontend on the real Conversation Execution Engine, with the backend and specification changes the owner named or approved |
| Authority | Owner instruction of 2 Jan 2027 ([decisions record §11](../../reviews/CP-04-owner-decisions.md)) |
| Status | **Milestone 3 implemented; awaiting the owner's review. CP-04 is not accepted. Milestone 4, SPIKE-01 and CP-05 are not started.** |
| CP00-001 | Open and unremediated. The third temporary exception (Milestone 2 closure and Milestone 3; local, offline, synthetic only) **expired with the delivery of this package. No exception is in force.** |
| Repositories | Specs on commit `3f3a569`, backend on `10e685a`, frontend on `4987edd`, all with uncommitted working-tree changes. Nothing was staged, committed or pushed |

Every result below was produced by a run on 2 Jan 2027. **No model was called. A test conversation is a text simulation: it is not an AI voice conversation, and no voice, telephone line or provider was involved.** Where something was not done or not tested, it says so.

## 1. Executive summary
- A business user can now test a survey as a conversation: choose the survey, choose a synthetic customer, Start. **Measured: three primary actions** from the Playground, two from a survey in Survey Studio, one to repeat a test with the same customer.
- Every question, answer check, route, correction, verification and completion decision comes from the existing Python engine through the Milestone 2 operations. The browser holds no rule and remembers nothing: after a reload the page reads the conversation again from the service.
- The summary says "Completed — test conversation", never "Passed", and keeps apart: not needed for this customer, could not be determined, mandatory without an answer, mandatory declined.
- Anyone who may read surveys can read the whole conversation flow as a picture and as a list, without administrator access.
- Advanced testing (generated prompt and workflow JSON in three delivery modes, technical responses, execution trace) is one closed row, shown only to a person holding the existing advanced permission.
- Gates: backend **855 passed**, frontend **187 passed**, browser **73 passed** (the 64 earlier journeys and 9 new ones). All exit 0.
- Things you should know first: §25 (limitations and deviations), §26 (changes to accepted checkpoints) and §27 (decisions).

## 2. Milestone 2 closure record
[M2-closure.md](M2-closure.md). In short: all eight findings dealt with as you decided; S-14 covered in the three modes (with the finding that the platform refuses the exact S-14 survey before it can run); context-budget behaviour recorded by tests with its limitations stated for Milestone 4 and SPIKE-01; the intermittent timeout did not recur. **Milestone 2 is recorded as accepted for local synthetic functional use only.**

## 3. Implementation summary
| Deliverable | Where |
|---|---|
| Playground landing and test setup | `src/app/(protected)/playground/page.tsx`, `components/playground/test-setup.tsx` |
| Conversation | `components/playground/conversation.tsx`, with the shared `ui/conversation-turns` and `ui/reply-bar` |
| Summary | `components/playground/summary.tsx` |
| Conversation flow (in a test and on its own page) | `components/playground/conversation-flow.tsx`, `playground/flow/[versionId]/page.tsx` |
| Advanced testing | `components/playground/advanced.tsx`, `advanced-options.tsx`, shared `ui/code-block` |
| BFF | `src/app/bff/conversation-tests/route.ts` (start), `…/[id]/[command]/route.ts` (reply, end); existing Origin and CSRF guard |
| Reads | `src/server/playground-data.ts`, in server components |
| Navigation; Survey Studio | One entry; one optional "Test conversation" button |

## 4. Screens and user journeys delivered
| Screen | Who | What it does |
|---|---|---|
| Conversation Playground | Test permission | Synthetic-only notice (no call, no case change, no callback, no telephone line, nothing to an AI model); 1 Survey; 2 Synthetic customer (saved example, or "Enter customer details…" with the program's own fields); 3 Start conversation; your recent tests |
| Test conversation · Conversation | Test permission, own test | What was said, grouped by the survey's sections with earlier ones folded; the current question and its reply controls fixed below; progress part by part; End test |
| · Summary | Same | How it ended; survey and version; synthetic customer; verification; questions asked and responses; changed answers; not needed; could not be determined; mandatory without an answer; mandatory declined; customer requests; recording and transcript not available in a test; Test again with the same customer, Start a new test, Return to Survey Studio |
| · Conversation flow | Survey readers | The whole conversation as a picture and a list, with the path of this test marked |
| Conversation flow of a survey | Survey readers (no test permission needed) | The same flow for a survey version |
| Advanced testing | Advanced permission | Generated prompt (this test now; whole survey before verification; a preview after verification for no customer; canonical workflow, marked internal), three delivery modes, readable prompt or JSON, Copy, Save as file, characters and an estimated token count; Technical responses; Execution trace |

Reply controls: two buttons for Yes/No; a button per choice; check boxes with Send; a number or text box with Send (Enter sends); for a question checked privately "Gives the right answer", "Gives a wrong answer", "Type the answer instead". Quiet buttons: "Declines to answer", "Answer is unclear". One menu, "Something else happened": not a good time, asks to be called back, does not want to continue, asks not to be called again, asks for a person, wrong number, language not supported, says nothing, time limit, call cut off. "Change an earlier answer" opens in place.

## 5. Components reused
Application shell, sidebar and breadcrumbs; `PageHeader`, `Card`, `SectionLabel`, `DetailList`; `TableCard` and `Table`; `StatusPill`, `Tag`; `Field`, `.control`, `.check`; `Button` and `buttonVariants`; `Callout`, `EmptyState`, `Skeleton`; `LinkTabs`; `ChoiceGroup`; `DisclosureGroup`; `DropdownMenu`; `customer-form` with `schema-fields` (details entered by hand); `TestOnlyTag`; the problem-message pattern; the route `loading.tsx` and the existing error and not-found pages. The flow picture reuses the idiom of the Studio routing picture.

## 6. Backend and API changes
All in the existing `modules/conversation` and its router. No new module, table, worker, dependency or permission.

| Change | Files |
|---|---|
| `listSurveyTestCustomers` (M2-F2) | `api/routers/conversation.py` |
| `transcript`, `progress.steps`, `customer`, `flow_path.could_not_be_decided`, `answered[].control`, link identifiers on a test; `customer` on a summary | `modules/conversation/views.py`, `service.recorded_actions`, the router |
| `customer.same_as_test_id`; reply kind `ON_FILE` | `api/schemas_cp04.py`, `views.py`, the router |
| One statement of the "not a good time" rule; `ends_as` on routing-picture edges | `modules/surveys/graph.py`, `surveys/service.py`, `conversation/snapshot.py` |
| Flow wording ("customer declined to continue"; codes as written) | `modules/conversation/context.py` |
| `call.test` description; technical-tester persona | migration `0014`, `access/catalogue_amendments.py`, `access/synthetic_seed.py`, `tools/synthetic_issuer/personas.json` |
| Contract examples generated | `scripts/generate_cp04_m2_examples.py` |

## 7. Frontend changes
New: the files of §3, `src/lib/playground.ts`, three shared components. Changed: `shell/nav-config.ts` and `shell/sidebar.tsx` (one entry and its icon), `studio/workspace-shell.tsx` and `studio/survey-workspace.tsx` (one optional button), `studio/survey-tabs.tsx` (routing-picture wording), the survey page (whether the button is offered), `lib/api/schema.d.ts` (generated), `tests/unit/design-system.test.ts` (three new checks). No dependency added; the allow-list check passed.

## 8. Database changes
**One migration, `0014`, approved by you when asked during the work.** Data only: it rewrites the description and first-use checkpoint of the one `call.test` catalogue row. It creates, alters and drops nothing (checked by test). Applied to the test schema by the suite and to the development schema with `make migrate`. The development schema also received **two role assignments** for the new synthetic persona through `make seed`, which reported: 2 new assignments and nothing else (no program, survey, module, style, rule set or draft touched). No table, role, schema or credential was added.

## 9. Backend test results
`make check`: **exit 0; 855 passed, 0 failed** (150 s). Lint, format, strict typing on 256 files, dependency audit, secret scan, every test, migration round trip, `alembic check`. Log: `CallBackSurvey-backend/.local/cp04-m3-make-check-final.log`. Baseline before any change: 839 passed.

New or extended in this work: `test_playground_api.py` (6), `test_budget_runtime.py` (5), `test_modes.py` (+2, S-14), `test_contract_examples.py` (2), `test_matrix_conformance.py` (+1), and extended assertions in `test_api.py`, `test_access_api.py`, `test_openapi_conformance.py`, `test_cp03_static_boundaries.py`, `test_context.py`.

**Failures seen during the work, as they happened.** One full run ended 853 passed, 1 failed: the static test that pinned the migration chain at 0013; updated for the approved 0014. Targeted runs failed several times on my own new tests or code while writing them (wrong expectations, a contract not yet updated, an identifier not serialised in a conflict response); each was corrected and is covered by the passing tests above.

## 10. Frontend test results
`pnpm check`: **exit 0; 187 tests in 22 files passed** (generated API types, lint, format, typecheck, unit and component tests, dependency allow-list, audit, secret scan). Log: `CallBackSurvey-frontend/.local/cp04-m3-pnpm-check.log`. Baseline: 184. After that run only browser-test files changed; lint and format were run again and passed.

## 11. Browser test results
`pnpm e2e`: **exit 0; 73 passed, 0 failed (5.4 min); leak scan ok** (6 secret values checked against the portal log, the API log and 13,592 browser responses). Log: `CallBackSurvey-frontend/.local/cp04-m3-e2e.log`. Baseline: 64. Real backend, real engine, test schema; nothing about a conversation is mocked (the one network interception simulates a dropped connection).

The nine new journeys (`e2e/m3/u-playground.spec.ts`) and the 27 required journeys they cover:

| Test | Required journeys |
|---|---|
| Empty state; insurance test in three actions; long conversation | 1, 3, 4, 6, 20 (in a test), 25, 27 (empty) |
| Non-insurance test with details entered by hand | 5, 7, 10, 12, 23, 24, 26, 27 (error) |
| How a conversation can end | 8, 13, 14, 15, 16, 17, 18 |
| Not needed; could not be determined | 9, 11 |
| A draft from Survey Studio; a held version | 2, 19 |
| Flow for a survey reader; who sees what | 20, 22 |
| Advanced testing; absent and refused for others | 21, 22 |
| A test that does not exist; another person's test; a survey that cannot be tested | 27 |
| Tablet and phone | — (§14) |

**Failures seen while writing these journeys, and what they were.** Product defects found and fixed: §20. Mistakes in my own tests (a survey title, a section title, a button name, whitespace in a comparison, two ambiguous locators): corrected. One of them mattered: the draft journey at first tested the live version because I had guessed the button's name; it now creates a draft and checks that "Draft" is what is tested.

**Not exercised in a browser:** a version withdrawn (held was); the loading skeleton (it exists as the route's `loading.tsx` and was not captured); a rate-limit wait during a test (the message exists; the wait screen is covered by the earlier paced suite, which was not re-run).

## 12. Acceptance-criteria coverage
[CP-04-traceability.md §9](../../plans/CP-04-traceability.md). Passed by tests that ran: AC-F006-030 to 033, 045, 047 to 050, 053 to 057, 064, 067, 068 and the new 070 to 074. Unchanged and still in part: 006 (needs a model) and 051 (adapter capability refusal, Milestone 4). Nothing is proposed as accepted; acceptance is yours.

## 13. Requirement traceability
The same document, §9, maps each criterion to the test that ran. The owner's Milestone 3 instruction maps to this package section by section (its §20 list is the numbering used here).

## 14. Accessibility evidence
- axe (WCAG 2.0 A, AA and 2.1 AA): **0 serious or critical findings** on every Playground screen visited, including the advanced views and at 1024 and 390 px.
- Found by axe during the work and fixed: two contrast failures and a scrollable panel that could not be reached by keyboard (§20).
- Keyboard: focus is on the reply control after every turn (asserted on every turn of the long conversation); Enter sends; the menu closes with Escape; folded sections, flow sections and the advanced row are buttons with `aria-expanded`.
- Labels: every control has a visible label; status is always text with colour; the conversation and the progress panel are labelled regions.
- Not tested: a screen reader in use; only axe and keyboard behaviour were checked.

## 15. Design-system compliance evidence (G-7)
- Shared shell and components only; no new token, colour, font or library. Three new shared components and the ending vocabulary are recorded in [design-system.md §4.3](../../../06-ui-ux/design-system.md).
- `tests/unit/design-system.test.ts` passed, with three new checks (the components exist; no technical vocabulary on standard screens; no rule in the browser).
- Zero CSP violations in the browser suite. Captures at 1280, 1440 and 1920 px for every screen and also at 1024 and 390 px for the primary ones; no horizontal page overflow at any width (asserted).

## 16. Browser screenshots
`CallBackSurvey-frontend/.local/screenshots/`, files `400-…` to `481-…` (141 files; 40 screens and states). **Inspected by eye:** `400` empty landing, `401` setup, `403` long conversation at 1280×800, `405` summary, `442` conversation on a held version, `451` flow opened, `461` generated prompt (all at the desktop width named in the file) and `480` conversation at 390 px. **Not opened individually:** the others; they were checked by the assertions only (no overflow, axe, expected text). Defects seen by eye and fixed: §20, items 6 and 7.

## 17. Business Usability Evidence
**A simulated review, not user acceptance.** The walkthroughs below were done by the implementing agent acting through the synthetic personas in a real browser. No Standards and Compliance officer or other business user has used or approved these screens.

Standard journeys:
1. Test a survey: Conversation Playground → choose survey → (a saved customer is already offered; change it if wanted) → Start conversation → answer with the buttons → See the summary.
2. Test from a survey: Survey Studio → the survey → Test conversation → Start conversation.
3. Change an answer: Change an earlier answer → pick the question → give the new answer.
4. Repeat: Test again with the same customer.
5. Read the flow: the Conversation flow tab, or "See the whole conversation flow of this survey".

Criteria of your §13.7, each checked by an assertion that ran:

| Criterion | Result |
|---|---|
| Standard test starts within three primary actions | 3 measured (§18) |
| Completed without opening advanced settings | Yes; the advanced row is not rendered for these personas |
| No JSON or prompt editing | None exists anywhere; advanced views are read-only |
| Question and reply controls in reach in a long conversation | Asserted on each of 19 replies (42 turns) at 1280×800 |
| Correct an earlier answer without restarting | Yes |
| Understand why questions were skipped | Summary lists each with its reason in words |
| Unresolved kept apart from not needed | Separate lists, separate marks in the flow and in progress |
| Completion kept apart from a compliance pass | "Completed — test conversation"; "It is not a pass…"; the word "Passed" asserted absent |
| Repeat without re-entering details | One action |
| No additional mandatory step in Survey Studio | One optional button; the CP-03 journeys and their action counts pass unchanged |
| Useful error guidance | Out-of-range answer, stale reply, lost connection, test not found, survey that cannot be tested: each in words with a next step |
| Advanced hidden by default | Closed row; closed options on setup |
| Unauthorised users cannot reach advanced | Not rendered; not rendered when asked for by address; the service refuses (backend tests) |

## 18. Measured standard journey action counts
From `CallBackSurvey-frontend/.local/cp04-m3-journeys.json`, written by the browser run:

| Journey | Primary actions | Actions |
|---|---|---|
| Start from the Playground | **3** | choose the survey; choose the synthetic customer; Start conversation |
| Start from a survey in Survey Studio | **2** | Test conversation; Start conversation |
| Repeat with the same customer | **1** | Test again with the same customer |
| The largest insurance survey | 19 replies | 42 turns said in all |

The first saved customer is offered already, so a tester who accepts it starts in two actions; the count above includes choosing one deliberately.

## 19. Persona walkthrough findings
| Persona (existing permissions) | Can do | Findings |
|---|---|---|
| Survey Maker | Test live surveys and own drafts; summary; flow; button in Survey Studio | First action obvious. Could not pass verification with a saved example (fixed, §20 item 1). The button is hidden while a draft has unsaved changes, with nothing saying why (remaining, §25) |
| Survey Checker | The same; put a version on hold and still test it | The hold notice is clear on all three screens. On a held version the notice pushes the last row of reply controls slightly below the window at 1280×800 (remaining, §25) |
| Standards and Compliance officer | **Limitation: no such persona exists.** The nearest, Compliance Reviewer, holds `survey.read` and not `call.test`: it can read the flow and cannot start a test. Nothing was granted | If your Standards and Compliance officers are to run tests, they need a role that holds `call.test` (for example Survey Checker). Your decision (§27) |
| Operations Officer | Test live surveys; enter a customer by hand | Entering details works with the program's own fields. A date-and-time field expects a full timestamp typed by hand (remaining, §25) |
| Supervisor (reads surveys, no test permission) | Flow only | The page says "Choose a survey" and offers the flow; no Start is shown |
| Technical tester (Platform Admin + Operations Officer) | Everything, including advanced | Advanced is closed until opened; the canonical workflow is marked internal |
| Platform Admin alone | Nothing in the Playground | No entry; the address leads to the "no access" page. As you decided (M2-F1) |

## 20. Usability defects discovered and fixed
| # | Defect | Fix |
|---|---|---|
| 1 | With a saved example a tester could not know the verification answer (it is never shown), so verification could only fail | "Gives the right answer" / "Gives a wrong answer"; the service supplies the value and never returns it |
| 2 | After a reply the newest turn ended a few pixels out of view, because the reply area changes height | The panel is pinned again whenever its size changes |
| 3 | A survey that cannot be run was explained as "Some customer details are missing…" | "This survey cannot be tested yet…", with what to fix |
| 4 | The progress panel made the whole page scroll on a long survey, and then could not be scrolled by keyboard | It scrolls inside itself and is focusable |
| 5 | Two text contrasts below AA in the conversation panel; an undistinguishable link inside a notice | Darker text; white reply area; underlined link |
| 6 | The flow showed product codes as "Ilp", "Nftf", "Par" | Codes are shown as written |
| 7 | The flow and the routing picture still said "customer declined" for a refusal | "Customer declined to continue", apart from "Not a good time" |
| 8 | The closed advanced row listed technical words in its summary line | Plain summary line |
| 9 | The question's title was not shown with its wording, so a tester could not tell which question of the survey was being asked | Title and "Mandatory"/"Optional" above the wording |

## 21. Permission and security verification
- Server-side, by backend tests: the new operation is refused without `call.test` (403, audited), 404 outside scope, 401 without a token; `same_as_test_id` works only for the caller's own test; `ON_FILE` never returns the value; the value on file, the verification answer and personal fields appear in no response of any tier, including the transcript. The Milestone 2 tier, ownership and scope tests still pass.
- In the browser: a maker never sees advanced testing, including when its address is typed; a supervisor's attempt to start a test through the BFF is refused; another person's test is "not found"; a Platform Admin alone has no entry.
- Mutations go through the existing BFF guard (session, Origin, CSRF). The browser never calls the backend and receives no token.
- Leak scans passed in the backend gate and the browser suite. Nothing is written to the browser console or to browser storage by the Playground.
- Operational tables (requests, cases, assignments, case events, outbox, attempts) are unchanged by tests (asserted).

## 22. Updated API contract and examples
[`openapi.yaml`](../../../04-contracts/openapi.yaml) 0.6.0-proposed; inventory in [`04-contracts/README.md`](../../../04-contracts/README.md); what was added and why in [cp04-api-and-tool-contracts.md §8](../../../04-contracts/cp04-api-and-tool-contracts.md). Real example requests and responses as the contract now stands: [M3-api-examples.md](M3-api-examples.md) (generated by the API tests). The contract examples in `04-contracts/examples/cp04/` are now generated and validated by test.

## 23. Representative generated workflow JSON and prompts
Unchanged in kind from Milestone 2 and regenerated: [`M2-examples/`](M2-examples/) (six surveys; canonical workflow, outline, provider-safe contexts and prompts in three modes, before and after verification; two running conversations). The outline files changed only in the two wordings of §20 items 6 and 7. In the application the same documents are read through Advanced testing (§24, journey 8).

## 24. Manual walkthrough instructions
Open **http://localhost:3000**, choose "Sign in", then the persona named. Everything is synthetic. Use the buttons to answer; at a "checked privately" question choose "Gives the right answer" unless told otherwise.

1. **A standard insurance test.** Sign in as *Synthetic Survey Maker*. Conversation Playground → Survey: "Post-sale verification — remote sale (synthetic)" → keep the offered customer → Start conversation. Answer to the end, then "See the summary".
2. **A non-insurance test.** Same persona. Start a new test → "Service follow-up — standard (synthetic)" → Start conversation.
3. **A draft from Survey Studio.** Survey Studio → "Service follow-up — standard" → "Create new draft from this version" → "Test conversation" → Start conversation. (This creates a draft in your development data; discard it afterwards if you do not want it.)
4. **A conditional question.** In journey 2, answer "Issue resolved": Yes and "Satisfaction score": 9. "What could be better" is not asked. The summary lists it under "Not needed for this customer".
5. **Changing an answer.** In the same conversation, before the end: "Change an earlier answer" → "Satisfaction score" → 3. "What could be better" is now asked, and the summary shows the change.
6. **Verification failure.** Start a test and choose "Gives a wrong answer" twice. Or an incomplete conversation: "Something else happened" → "Asks to be called back".
7. **The whole conversation flow.** On any test, the "Conversation flow" tab; "Open all sections"; switch between Picture and List. Or sign in as *Synthetic Supervisor*, who can read the flow and cannot start a test.
8. **The generated prompt and workflow JSON.** Sign in as *Synthetic Technical Tester*. Start any test → at the bottom, "Advanced testing" → "Generated prompt" → choose what to show, the delivery mode and the form → Copy, or Save as file.

## 25. Known limitations and deviations
**Limitations**
- Text simulation only, English only, synthetic data only. No model; how a model behaves in any delivery mode is unmeasured and is SPIKE-01's subject. The three modes giving identical backend results says nothing about real models.
- Typed replies are matched word for word; the screen says so.
- On a held or withdrawn version the notice takes about 66 px, so at 1280×800 the last row of reply controls is slightly below the window. Not fixed after the final browser run, so that no untested change was delivered. The fix is a smaller panel height when a notice is shown.
- "Test conversation" is not offered while a draft has unsaved changes, and nothing says why.
- A date-and-time customer field entered by hand must be typed as a full timestamp.
- Values in the customer preview are shown as stored ("NFTF", "2026-12-01").
- The flow marks the path of a test by question title; two questions with the same title in one survey would share a mark.
- The recent-tests list shows the latest eight, with no paging.
- The conversation so far is rebuilt by replaying the run on every read. Fast for tests of this size; not measured for very long conversations.
- Context-budget limitations: [M2-closure.md §3](M2-closure.md).

**Deviations from the approved mockups**
- The customer preview shows no personal field (the mockup showed the display name): your instruction not to expose unauthorised fields or verification values.
- "Send a raw action" is not built (§27).
- The "Still required" box of the conversation screen is not built; outstanding mandatory questions are in the summary.
- "Type the customer's words instead" is not a separate link: text questions have a text box, and a question checked privately has "Type the answer instead".
- Added and not in the mockups: the right-answer and wrong-answer buttons; "Change an earlier answer" in place; the question's title above its wording.
- The navigation entry is shown to survey readers, not only to testers, because the flow needs only `survey.read`.
- Endings use your corrections: "Human assistance requested", "Not a good time".

## 26. Changes affecting previously accepted checkpoints
Listed in [M2-closure.md §4](M2-closure.md): the routing-picture wording in Survey Studio (CP-03) and one browser expectation for it; the migration-chain test; the catalogue conformance tests; the flow wording. Also: Survey Studio gains one optional button and the shell one navigation entry. The CP-01 to CP-03 suites pass.

## 27. Remaining decisions before SPIKE-01 and Milestone 4
1. **Confirm or decline what I added beyond your advance approval:** the `ON_FILE` reply, `answered[].control`, the two link identifiers and `ends_as` (contracts document §8).
2. **Who tests for Standards and Compliance.** No existing persona is a Standards and Compliance officer with `call.test`. Decide which existing role they hold.
3. **The interface vocabulary** ("Completed — test conversation", "Not completed — …", "Not needed for this customer", "Could not be determined", "Gives the right answer") needs your confirmation, as the mockup notes asked.
4. **"Send a raw action"**: build it in the advanced area, or leave the operation without a screen.
5. **Context budget:** the three questions at the end of architecture §17.
6. **Authored unavailability and refusal outcomes** before operational use (M2-F3).
7. **S-14:** whether the platform's refusal of such a survey is the intended protection (then S-14 is a second line of defence only).
8. Unchanged: CP00-001; SPIKE-01 approval, credentials and sample; the operational semantics of a hold during a conversation before CP-05; opt-out handling before outbound calling; retention before real data; all wording (OD-002).

## 28. Recommended next steps
1. Try the eight journeys of §24 and read §25 to §27.
2. Have one or two real Standards and Compliance users try journeys 1, 5 and 7 unprompted; that is the acceptance test this package cannot provide.
3. Decide §27 items 1 to 4; they are small and shape the closure of Milestone 3.
4. Decide CP00-001 and SPIKE-01 before any further work. No exception is in force.
