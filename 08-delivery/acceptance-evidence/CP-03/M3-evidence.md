# CP-03 Milestone 3 (CP-03G backend; CP-03H frontend) — evidence for owner review

Date: 1 Jan 2027. Status: **accepted under the owner's instruction of 1 Jan 2027 after targeted corrections (§13).** Original status: built and submitted for owner review; not accepted. CP-03 is not accepted. Milestone 4 (CP-03I) has not been started, nor has CP-04, conversation execution, voice or telephony. Local, synthetic, test-only: no AI provider call, no real data, no telephony, `GoogleLive/` never opened, `.env.local` files not modified, nothing staged, committed or pushed. The CP00-001 exception was not widened; the credential finding stays open.

Milestone 2 was closed first under the owner's instruction of 1 Jan 2027: corrections and acceptance record in [M2-evidence.md](M2-evidence.md) §11; their test results are in §4 below.

## 1. Delivered functionality

| Area | What works in the application |
|---|---|
| Calculated fields at intake | Program-defined decision tables are evaluated by the platform when a request arrives (external or manual), deterministically, with the program version they belong to. A field left at its explicit "unresolved" value has no value: a rule that reads it cannot be decided. Values are stored as codes in the protected part of the decision only. No model is involved and no business column exists. |
| Survey selection rules | A rule set per program version: named rules with conditions over customer fields, calculated fields and case facts; order is the priority; each rule On or Off; the survey to select; "If information is missing: wait for review / skip this rule"; "Otherwise: select a default survey / leave the case waiting"; test examples. The first rule that applies wins; an undecidable rule blocks unless set to skip. Several rules may apply; one survey is selected. |
| Checks on rules | Duplicate positions, conditions using information that does not exist at intake, surveys outside the permitted list, rules that can never apply, surveys that do not fit the program (error) or are not live yet (accepted warning), rules that can both apply (information), test examples that fail, and missing test examples. Errors block Submit and Publish. |
| Test examples | A synthetic customer plus what it should give. They run on every check with the same engine as intake, are frozen with the version and listed in the release evidence shown to the approver. |
| Simulator ("Try an example") | For any rule-set version including a draft: calculated fields, every rule with its outcome (applies and used, also applies and not used, does not apply, cannot decide, skipped, switched off), the conditions one by one with the synthetic value entered, the selected survey and version, why a case would wait, and the sections of the selected survey that would apply, not apply, or depend on the conversation. It calls the backend engine; nothing is computed in the browser, stored or audited; no case is created. |
| Intake integration | External and manual intake: validate, keep the encrypted customer context, evaluate calculated fields and the live rules, select a usable survey version or leave the case waiting, store the decision and exact version references, write case events and audit, return the unchanged response. A replay returns the stored receipt and re-evaluates nothing. |
| Why this survey | On the case page: survey and version, the rule that applied or why the case waits (naming missing information, never a value), program, rule-set version, when and by whom, every rule's outcome, and the assignment history. Condition-by-condition detail, calculated values and expected sections are shown only to people who may view case details, on request, and each view is audited. |
| Manual assignment and reassignment | Supervisor only, with a structured reason: re-check the rules, or choose a survey the rules permit. Allowed for a waiting case, and for a ready case before any call attempt exists; refused afterwards. The earlier assignment row is kept unaltered. A re-check that still selects nothing is a recorded result, not an error. "Re-check waiting cases" for a program is explicit, bounded (50 from the screen, at most 100 per call) and recorded per case. Nothing is assigned or reassigned when rules or surveys are published. |
| Hold, release, withdrawal | Checker only, with reason and comment. Content and hashes never change. A held or withdrawn version is not assigned; new matching cases wait and say why. Open cases that use the version are listed, split by whether a call attempt exists, and show a banner. The status the future call-start check must consult is returned with the case's decisions. |
| Retire, unused items | See M2-evidence §11 (2.6). |
| Approvals | The existing inbox, review and publish screens now serve survey selection versions: rules in words, the test examples run at submission, differences, approve, return, publish. |

Reused, not duplicated: the Milestone 1 lifecycle, approval, evidence, audit and authorisation services (rule sets move through the same commands as every other type); the one condition engine; the Milestone 2 preview walker for "expected sections". New code: `modules/assignment` (engine, service, model, test fault point), `modules/conditions/overlap.py`, hold and withdraw commands in the lifecycle service, migration **0012**.

### Survey composition (owner clarification §3)
One case has one assigned survey version. The survey and its pinned conversation style own the opening, disclosures, consent, verification, handlers and closing; business modules contribute questions. Several modules can apply to one customer in one conversation, each by its own condition, in the authored order. Recorded in configuration-authoring.md §14 with the checks that enforce it. No multi-survey assignment, parent-child case or orchestration was added.

## 2. Synthetic demonstrations (all Singapore, all test-only, not approved policies)

| Demonstration | Content |
|---|---|
| Insurance composition | Survey "Post-sale verification — detailed": opening check, identity verification, purchase confirmation, product understanding, investment-linked questions (product type is ILP), replacement declaration (replacement is Yes), enhanced verification questions (calculated risk profile is High), closing question. Five synthetic customers (general only; + investment-linked; + replacement; both; all three) are previewed by an automated test and in a browser: one opening, one verification, one closing each time; every applicable mandatory question asked. |
| Insurance selection | Calculated field "Risk profile" (High / Elevated / Standard from selected client, replacement and premium). Rules: 1 investment-linked sold remotely → remote sale survey; 2 High risk → detailed; 3 Elevated risk → enhanced; 4 large rider cover → enhanced (skipped when the amount is missing); otherwise → general. Four survey variants built from the same published modules. |
| Non-insurance | Service follow-up: its own customer fields, calculated field "Follow-up priority" (unresolved without a previous score), rules (priority → priority survey; satisfaction topic → standard survey; otherwise wait), its own modules and surveys, its own decisions. No application code differs between the two programs. |

## 3. Criterion-by-criterion coverage

The executed and not-executed criteria, with the test that covers each, are in [CP-03-traceability.md](../../plans/CP-03-traceability.md) §11. Owner scenarios of instruction §5.4:

| Scenario | Test (backend unless marked) |
|---|---|
| Higher-priority rule match; lower-priority rule match; default | `test_intake_selects_the_survey_and_records_one_decision` (7 customers through real intake) |
| Several matching rules, one survey | same (remote sale with high risk); `test_simulator_explains…` ("also applies, not used") |
| Missing decision information; UNKNOWN results; explicit pending | `test_missing_information_unknown_and_explicit_pending`; `test_unknown_blocks_or_is_skipped_as_configured` |
| No eligible executable survey | `test_hold_release_and_withdraw…` (withdrawn: "not live"); `test_target_check_and_version_1_documents…` |
| Manual supervisor assignment; reassignment before the first attempt; refusal after an attempt | `test_supervisor_assigns_reassigns_and_is_refused_after_an_attempt`; browser J9 |
| Held or withdrawn survey versions | `test_hold_release_and_withdraw_keep_content_and_stop_new_assignments`; browser hold journey |
| New rules without changing existing assignments; identical replay | `test_new_rules_change_no_existing_case_and_pending_cases_wait_to_be_rechecked` |
| Customer data protected in decision records | `test_calculated_fields_drive_rules_and_stay_in_the_protected_detail` (sentinel scan of decisions, events, outbox, audit); `test_stored_forms_hold_no_customer_value`; suite-wide leak scan |
| Several applicable modules; one opening and closing | `test_one_survey_with_several_applicable_modules`; browser "one survey, several modules" |
| Mandatory questions across module boundaries | `test_a_route_may_not_skip_a_mandatory_question_of_another_module` |
| Module version changes not affecting frozen surveys | `test_a_new_module_version_changes_no_frozen_survey_or_assignment` |
| Evaluator failure never loses a request | `test_an_evaluator_failure_never_loses_a_request` |
| Case re-checked against its own pinned program version | `test_a_waiting_case_is_rechecked_against_its_own_program_version` |
| Concurrency, idempotency, transaction failure | existing intake concurrency and fault suite (now with an `after_decision` fault point: a failure after the decision is written rolls the whole intake back); unique index on replaced assignments; case row locked for every assignment command |

Not covered, stated plainly: two supervisors assigning the same case at the same instant is protected by the row lock, the version check and the unique index but has no concurrent test; AC-F005-004, -005 (rule-level), -012 (d), -015, -029 and the keyboard-only rule-builder run (traceability §11).

## 4. Commands run and results (final code)

Only what was actually run, on the final code unless a line says otherwise.

| Gate | Command | Result |
|---|---|---|
| Backend quality gate (lint, format, types, dependency allow-list, audit, all tests) | `make check` in `CallBackSurvey-backend` | **exit 0; 557 passed**; leak scan ok. Includes the CP-01 and CP-02 suites, Milestone 1 and 2 suites, 25 new integration tests (`tests/integration/assignment`), 9 new unit tests (`tests/unit/assignment`), contract conformance, and the migration round-trip and drift check on the test schema. |
| Frontend quality gate (API types regenerated, lint, format, types, unit and component tests, dependency allow-list, audit, secret scan) | `pnpm check` in `CallBackSurvey-frontend` | **exit 0; 166 passed** (19 files), 13 of them new for Milestone 3 and the corrections. Re-run after the last one-sentence wording change: same result. |
| Browser suite (production build, test schema, own API and issuer) | `pnpm e2e` | **exit 0; 60 passed**: 49 earlier tests (CP-01, CP-02, Milestone 1 and 2 journeys and screens) and 11 Milestone 3 tests. Zero CSP violations, no serious accessibility finding, leak scan ok. Run before the last one-sentence wording change in the case panel ("shown under Survey assignment"); not repeated after it. |
| Human-paced journey under the normal limit | `E2E_RATE_LIMIT=300 pnpm e2e human-paced` | **exit 0; 1 passed** (figures in §6). Run before the two label shortenings and the wording change above. |
| Wait screen | `E2E_RATE_LIMIT=8 pnpm e2e wait-screen` | **exit 0; 1 passed**. Same note. |

Runs that failed on the way, and why (all fixed before the results above):

- Backend: 7 of the existing tests failed after the first implementation (expectations about "rules arrive in Milestone 3", the route inventory, migration count, and fixture counts). Each was updated to the new, approved behaviour; none was weakened. A new-program draft was at first blocked by a required test example for a rule set with no rules; corrected (deviation 3).
- Browser suite, existing tests: 1 failure. A CP-02 case test found two fields labelled "Reason" after the assign dialog was added to the case page; the new dialog's label was renamed rather than the old test changed.
- Browser suite, Milestone 3: six iterations. Real defects found: an inline link distinguishable by colour only; a new rule defaulting to a survey of another program; the condition detail of an earlier decision staying on screen after a reassignment; a 44 px overflow at 390 px in the simulator; a contrast failure while a button changed style. Test-side mistakes: selectors and a sample customer that was already investment-linked.
- Full run, first attempt: the Milestone 3 stage could not load its fixtures because earlier journeys had left undecided submissions; the test-only loader now clears those with the ordinary commands.
- Paced run, first attempt: failed because the browser-test stack uses a 10-second idle session for the session tests; the paced run now uses ordinary session lengths.

## 5. Usability: J8 and J9 against the mockup targets

Measured by `e2e/m3/selection.spec.ts` and written to `CallBackSurvey-frontend/.local/m3-journeys.json`.

| Journey step | Mockup target | Measured |
|---|---|---|
| J8 one rule with one condition (Add rule, name, field, comparison, value, survey) | 6 | 6 |
| J8 one test example | 3 (name, customer, expected result) | 4: Add example, name, customer, then "Show which survey" and "Add example" counted together |
| J8 simulate a saved example | 2 | 2 |
| J9 understand why | 1 | 1 |
| J9 condition detail | +1 | 1 |
| J9 assign a waiting case by re-checking | 3 | 3 |
| J9 choose a survey / reassign | 5 | 5 |

The one difference: a test example is not given an expected result by hand. The author enters the customer, is shown what the saved rules give, and confirms it. That is one more press than the mockup, and removes the need to know survey names, rule numbers or waiting reasons. "If information is missing" defaults to Wait for review, external survey requests are off, order is the priority; grouped conditions are inside "Edit conditions", and the permitted-survey list and external requests are under a collapsed "More options". The J8 and J9 runs did not open "More options". As with Milestone 2: the tests measure actions and vocabulary, not whether real business users find it easy.

## 6. Rate limiting (Milestone 2 closure 2.2)

- **Default unchanged:** 300 requests per person per minute, configurable with `RATE_LIMIT_PER_MINUTE`; the backend rate-limit tests are unchanged.
- **Fewer calls:** within one page load the portal asks once for the signed-in person, each list and each version (previously the layout and the page each asked for the person, and lists were fetched more than once); a version that is no longer a draft is not re-validated; frozen module and style content is kept for 60 seconds per session (from Milestone 2).
- **Human-paced evidence (normal limit):** one author, 30 actions with a 1.5-second pause between them (create a survey, add four questions, save, open every tab, update the preview, Save and preview, visit the library, styles and approvals, reopen the survey, History): 48 seconds, **113 service requests, busiest minute 113, none refused.** At that pace a person makes about 140 requests a minute, under half the limit. This is one journey on one machine, not a performance study; that is Milestone 4.
- **At the limit:** a page load shows "Please wait a moment": what happened, that nothing was changed or lost, the wait the service gave counted down, and Try again enabled afterwards (screenshot `260-please-wait-1440.png`, also 390). A command (save, submit, approve…) answered with 429 shows "You are working faster than the service allows. Nothing was changed. Wait a moment, then try again." and is never sent again automatically.
- **Browser-test override, kept separate:** the automated suite runs with 3000 per minute for its own API process only, labelled "BROWSER-TEST-ONLY OVERRIDE" in `playwright.config.ts`. It is not evidence about realistic use.
- Not done: no change to what a Studio page fundamentally loads (about ten calls when opening a draft); History is still loaded with the page rather than when its tab is opened.

## 7. UI/UX compliance and visual review

- Harbour design system only; existing tokens; no new colour, font or library. New shared components recorded in design-system.md §4.1 (`rule-trace`, `retry-later`; `customer-form`, `version-governance`, `why-this-survey` built from existing components). Design-system tests extended (two components required) and unweakened; one of them (lifecycle codes only through the status vocabulary) caught my first version of five files, which I corrected rather than excepting.
- Automated: no serious or critical accessibility finding on any screen visited; zero CSP violations; no sideways scrolling at 390 px on the selection, simulator and case screens; small screens are read-only for rule editing.
- Screenshots: `CallBackSurvey-frontend/.local/screenshots/`, files `200-…` to `260-…` for Milestone 3 and the Milestone 2 corrections (295 files in the folder in total).

**Inspected by eye** (1440 px unless stated). Files 204, 221, 247, 251-390 and 260 were viewed in the final capture; the others in a capture taken before the last fixes listed below, and not re-opened afterwards:

| Screen | Files | Result |
|---|---|---|
| Survey selection: live rules; draft with conditions open; checks with a "Must fix"; add-example dialog with result | 201, 202, 204, 207 | As the mockup: numbered rules as sentences, On/Off, "If information is missing", Otherwise, test examples with Passes, checks and side cards. |
| Simulator: selected survey with "also applies", sections of the survey | 211 (1440 and 390) | As the mockup, plus the sections card. |
| Case: Why this survey assigned; with condition detail; 390 px | 251, 252, 251-390 | Panel reads top to bottom: survey, version note, reason, rules. |
| Review page with a hold and affected cases; survey on hold | 258, 247 | Banner, table and actions as the mockup. |
| Preview with all three conditional modules; early ending | 221 | One greeting block, one verification, one closing. |
| Calculated fields with content | 230 | Decision table readable as sentences. |
| Wait screen | 260 | Plain card, countdown. |
| Milestone 2 screens left open: Customer fields, Evaluation, History, Section settings, unverified preview | 116, 117, 120, 137, 121 | Fine. 121 and 137 showed the displaced header: capture artefact (M2-evidence §11, 2.8). |

**Not individually opened:** the other sizes of the files above (1280, 1920, 1024), and files 200, 203, 205, 206, 208-210, 212-214, 220, 222-229, 240-246, 248, 250, 253-257, 259, and the re-captured 111 and 152 dialogs. They were produced by tests that assert their content and the absence of overflow, but I did not look at each.

**Defects found by looking, and fixed:** the checks card listed six separate "may both apply" boxes (now one line); on a live version it showed "needs the author's acceptance" items that were already accepted (now a one-line "passed when submitted"); "at least one of Riders…" read "Riders matches"; "More options" wrapped onto two lines; at 390 px the "Show condition detail (your view is recorded)" button was wider than its card (label shortened, note moved beneath); a note under the simulator result caused sideways scrolling at 390 px; breadcrumbs with four levels wrapped under the header on narrow screens (now the current level and the one above).

## 8. Demonstration instructions

The application is running: portal http://localhost:3000, API on 8001, synthetic issuer on 8090 (port 8000 untouched). Development data was brought up to date with `make migrate` (0012) and `callbacksurvey seed synthetic --replace-drafts`.

Sign in at http://localhost:3000 with the persona named in each step (Sign in, then choose the persona; use the account menu to sign out).

1. **Configure a calculated field.** *Synthetic Survey Maker* → Program setup → Programs → "Post-sale verification (synthetic)" → **Calculated fields**. "Risk profile" is there, read-only. To change or add one: **Create new draft from this version** → **Add calculated field** → label, possible values (one per line), **Add a rule** (field, comparison, value, "the value is"), "Otherwise the value is" → **Save draft** → **Submit for approval**. Approve and publish as in step 2. (A new program version carries its survey selection with it.)
2. **Create and publish survey selection rules.** *Synthetic Survey Maker* → Survey selection → "Post-sale verification (synthetic)" → **Create new draft from this version** → **Add rule** → name it, pick the customer field, comparison and value, pick "Survey to select". Then **Add example** → name → set the customer → **Show which survey** → **Add example**. **Submit for approval** → tick the items to accept → say what changed → confirm. Sign out; *Synthetic Survey Checker* → Approvals → **Review** → **Approve** → tick → **Approve version** → **Publish** → **Make this version live**.
3. **Test rules with the simulator.** Any of Maker, Checker or *Synthetic Operations Officer* → Survey selection → a program → **Try an example** → choose a "Saved example" (or change the fields) → **Show which survey**. Try "Remote investment-linked sale with a high risk profile" (two rules apply, the first is used), "Ordinary sale" (otherwise), and, in Service follow-up, "Previous score not provided…" (the case would wait).
4. **Submit different synthetic customers.** *Synthetic Operations Officer* → New synthetic intake → Program POST_SALE_VERIFICATION. Use a new External reference each time and, for example: (a) Product type PAR, Sales channel F2F, Premium 800.00 → general; (b) ILP and NFTF → remote sale; (c) PAR, F2F, tick Replacement policy → enhanced; (d) PAR, F2F, Premium 60000.00, tick Selected client → detailed. For Service follow-up: Previous satisfaction score 3 → priority survey; no score → the case waits.
5. **Observe the assigned survey.** After each submission the case page opens: status "Ready for callback" and the survey under "Why this survey".
6. **Inspect Why this survey.** On the case page the panel shows the survey and version, "Selected by rule …", program, rule-set version, and each rule's outcome. As *Synthetic Supervisor*, **Show condition detail** adds the conditions, the calculated value and the sections expected to apply (the view is recorded in the audit log).
7. **Resolve a pending assignment.** *Synthetic Supervisor* → Callback cases → open the waiting Service follow-up case → **Assign survey** → "Re-check the rules" → pick a reason → **Re-check now** (it still waits: a message says so). Then **Assign survey** → **Choose a survey** → pick one → reason → **Assign**. From the cases list, **Re-check waiting cases** does the re-check for a whole program.
8. **Reassignment and a held version.** *Supervisor* → a "Ready for callback" case with no call attempt → **Reassign survey** → Choose a survey → reason → **Reassign**; open **Assignment history**. Hold: *Synthetic Survey Checker* → Survey Studio → "Service follow-up — priority (synthetic)" → **Stop using this version** → Put on hold → reason and explanation → **Put on hold**. Submit another priority request as Operations Officer: it waits with "The selected survey is on hold". As Supervisor, open a case that uses the held version (banner), and from the survey page follow **See the cases it affects**. Checker → **Release hold**.
9. **Preview one survey where several modules apply.** *Synthetic Survey Maker* → Survey Studio → "Post-sale verification — detailed (synthetic)" → **Preview**. Set Product type ILP, Replacement policy Yes, Selected client Yes, Premium amount 60000.00 → **Update preview**: the investment-linked, replacement and enhanced verification sections all appear. Set Product type PAR, Replacement No, Selected client No to see general questions only.
10. **One greeting, disclosure, verification and closing.** In the same preview there is one "Greeting and introduction" block (nothing about the purchase before verification), one "Customer identity verification" section and one "Closing", whatever modules apply. Under "What the customer does" choose an early ending (for example "The customer asks to be called back") → **Update preview**: the conversation stops, no closing is spoken and the preview says "The survey is not completed."

## 9. Migration status

| Schema | Revision | How |
|---|---|---|
| `callbacksurvey_test` | 0012 | Round-trip (down to base, up to head) and drift check run by `tests/integration/db/test_migrations.py` inside `make check`: passed |
| `callbacksurvey` (development) | 0012 | `make migrate`, forward only |

0012 as built is described in cp03-data-model.md §8. One addition to the plan: a unique index so that an assignment can be replaced at most once.

## 10. Deviations from the approved specifications

| # | Item | What I did |
|---|---|---|
| 1 | Contract: additive fields and one query parameter | Listed in 04-contracts/README.md "Milestone 3 implementation notes". Nothing removed or renamed. |
| 2 | Test-example expectations | Confirmed from the engine's result rather than typed (see §5). The stored scenario is the contract's `TestScenario`. |
| 3 | Required test examples start with the first rule | A rule set with no enabled rule needs no example; otherwise creating a new program would be blocked by an example about nothing. |
| 4 | Exact overlap only for customer fields | Pairs involving a calculated field are reported as "may both apply" and need no example, because such a pair may be impossible to satisfy. |
| 5 | A hold is ignored when judging test examples | A hold is an operational state; otherwise placing a hold would make an unrelated rule-set draft fail. |
| 6 | Publish check AC-F005-015 (a) | A selectable survey with no live version does not block publishing by itself (owner refinement F-12, as in Milestone 1); it blocks when a test example expecting that survey fails. |
| 7 | `toggle` component not built | Check boxes with text labels were enough. |
| 8 | Browser tests run in two stages | The earlier journeys run on the world they were written for; the selection fixtures are then loaded through the lifecycle (test-only command `test-db load-selection`) and the Milestone 3 journeys run. |
| 9 | Mockup PNGs | Two mockup frames had their opening wording corrected in the HTML; the stored PNG captures of those frames were not regenerated. |

## 11. Decisions requiring your attention

| # | Item | What I did | Decision needed |
|---|---|---|---|
| 1 | **A draft in the development data was set aside.** The insurance program had a draft (version 3, adding a "spouse name" customer field, last saved 1 Jan 04:20 UTC by the Survey Maker persona) that blocked loading the Milestone 3 fixtures. | The loader refused by default. I re-ran it with `--replace-drafts`, which used the ordinary Discard command: the draft is now "Archived" version 3 in the program's History, with its content, and can be used as the start of a new draft. No row was edited or deleted. | If that draft was yours and you want it back: open it from History and choose "Create new draft from this version". |
| 2 | Display names | No change (M2-evidence §11, 2.5). Durable names for people who have not signed in since the portal started would need one additive column on the principals table (a CP-01 table) or a similar decision. | Accept the fallback, or approve that change. |
| 3 | Rate limit | Kept at 300; evidence in §6. | Whether 300 is the figure you want for authoring; a person working flat out at one action every 1.5 seconds uses about half of it. |
| 4 | Test examples are confirmed, not typed (§5) | One press more than the mockup. | Confirm. |
| 5 | Deviations 3, 4, 5 and 6 in §10 (when test examples are required; overlap with calculated fields; holds and test examples; publishing when a listed survey is not live) | As described. | Confirm or restate. |
| 6 | Expected sections are shown in the simulator to everyone who may simulate, and on a case only in the protected detail | Because on a real case they reveal facts about the customer. | Confirm. |
| 7 | Survey pick-lists show every survey of the market (grouped) | The checks catch a survey that does not fit. | Say if the list should be limited to surveys that fit the program. |
| 8 | Criteria not executed (traceability §11) | Listed, not claimed. | Whether any must be closed before Milestone 4 rather than in it. |
| 9 | The existing three development cases created before Milestone 3 have no stored decision | The panel says so. | — |

## 12. Remaining limitations

- Hold and withdrawal stop assignment and flag cases. Refusing to **start a call** with such a version is the gate for CP-05 and CP-08; the status and check function exist, nothing calls them yet because nothing starts a call.
- Performance (AC-F005-029, validation caching, full call-volume work): Milestone 4.
- Names of colleagues: as before, known only for people who have signed in since the portal started.
- The survey pick-lists in Survey selection show every survey of the market, grouped as "Already used by this program" and "Other surveys"; choosing one that does not fit the program is caught by the checks, not prevented in the list.
- Choice values of customer fields appear as the program defines them (for example ILP, NFTF); programs have no separate display labels for values.
- The simulator form edits single values and lists of choices; repeating groups (for example riders) keep the sample or saved-example content.
- English only until the language decision. All compliance wording is placeholder.
- Not measured: whether real business users find survey selection easy.

## 13. Corrections at the close of Milestone 3 and acceptance record (1 Jan 2027)

The owner reviewed this record, the plan, the decisions, the traceability matrix, the data model and the screenshots on 1 Jan 2027, approved the architecture and implementation direction subject to targeted corrections, and instructed: "Once Milestone 3 corrections and required tests pass, record Milestone 3 as accepted under this instruction." The decisions are transcribed in [CP-03-owner-decisions.md](../../reviews/CP-03-owner-decisions.md) §10. Results of the runs are in [CP-03-acceptance-proposed.md](CP-03-acceptance-proposed.md) §5; every test named here ran and passed on the final code.

| # | Decision in §11 above / owner instruction | What was done | Test or evidence |
|---|---|---|---|
| 1 | The draft set aside in the development data (§11 item 1; instruction §2) | Not restored. Read back on 1 Jan 2027: version 3 of the development insurance program is `ARCHIVED`, still contains the spouse-name field, and is still attributed to the person who authored it. The loader option that set drafts aside no longer exists for the development schema; setting versions aside is refused outside the test schema. The rule is in backend `AGENTS.md` §7a | `test_a_draft_in_the_way_is_never_removed_silently`; read-only query recorded in the acceptance record §9 |
| 2 | Display names (3.1) | Safe fallback accepted; nothing changed | — |
| 3 | Rate limit (3.2) | Default 300 kept; the browser-test and performance overrides are labelled and separate. One defect found and fixed: the wait the service reported was rounded down, so "Try again" at the end of the countdown could be refused once more; it is now rounded up | `test_the_wait_given_is_never_shorter_than_needed`; `e2e/paced/wait-screen.spec.ts`; `e2e/paced/human-paced.spec.ts` |
| 4 | Independent expected results (3.3) | The author states what each test example should give; "Suggest from the rules" is optional; a differing choice is stated before saving; a failing example explains the difference and blocks Submit and Publish; nothing is regenerated; the approver sees "Should give" and "Gave". An example can also name the survey a sending system asked for, so the required refused-request example can be written | AC-F005-044 (traceability §12) |
| 5 | Required scenarios and overlaps (3.4) | Unchanged rule for an empty rule set. Confirmed and possible overlaps are worded differently ("Can both apply" / "May both apply"); only confirmed ones need an example. No solver | `test_the_fixture_rule_set_validates_and_required_coverage_is_enforced`; `e2e/m3/t-closure.spec.ts` |
| 6 | Holds and test examples (3.5) | The survey the rules select, whether it can be used now, and what happens to a case are reported separately in the example results, the simulator and the review; a held or withdrawn version stays unassignable | AC-F005-045 |
| 7 | Survey availability and F-12 (3.6) | AC-F005-012 and AC-F005-015 reconciled with `ASN-005`, `ASN-015` and F-12 (configuration-authoring §16). New guard: a survey that stopped being live after the review blocks publishing | `test_m4_acceptance.py` (five tests) |
| 8 | Survey pick-lists (3.7) | Rule pick-lists offer only surveys that fit the program; not-live surveys only once listed, with their status; a placeholder without questions is not offered; an existing unsuitable selection stays visible with its error; the service validates regardless | AC-F005-046 |
| 9 | Simulator repeating groups (3.8) | Add, edit, remove; optional values and lists; limits; the existing schema-driven form | AC-F005-047 |
| 10 | Protected explanations (3.9) | Verified, no code change needed: summary with case access; detail, calculated values and expected sections only with context access, audited; nothing for the sending system or people without case access; no customer or calculated value in events, outbox, audit or the summary | `test_protected_explanations_stay_protected` |
| 11 | Legacy cases (3.10) | Unchanged behaviour, now tested: no decision is invented | AC-F005-050 |
| 12 | Single survey, several modules (instruction §4) | The review found two gaps and one duplicated question in the synthetic variants; corrected through the lifecycle (examples README "Milestone 4 corrections"). Preview shows verification retries inside the one verification stage | AC-F005-048, AC-F004-099 |
| 13 | §3 "Not covered": two supervisors at the same instant | Covered | AC-F005-049 |
| 14 | §7 screenshots not individually opened | Reviewed in Milestone 4 (acceptance record §8) | — |
| 15 | §10 deviation 9: mockup PNGs | The two frames (`J05-1`, `J06-1`, eight files) were re-captured from the corrected HTML | files under `06-ui-ux/mockups/cp-03/screenshots/` |

**Changes to statements made above in this record.** §5: a test example is now given its expected result by its author (target 3 content actions met: name, customer, expected result; opening and confirming the dialog are two further presses). §10 deviations 2, 4, 5 and 6 are superseded by the decisions above. §12: "the survey pick-lists show every survey of the market" and "repeating groups keep the sample content" no longer apply.

**Milestone 3 is recorded as accepted under the owner's instruction of 1 Jan 2027.** This is the agent's record of that instruction taking effect after the corrections passed; the owner's message is the authority. CP-03 as a whole is **not** accepted.

## Gate
Milestone 3 accepted under the owner's instruction (§13). CP-03 was proposed for acceptance in [CP-03-acceptance-proposed.md](CP-03-acceptance-proposed.md) and accepted by the owner on 1 Jan 2027 ([CP-03-acceptance.md](CP-03-acceptance.md); local synthetic functional acceptance only).
