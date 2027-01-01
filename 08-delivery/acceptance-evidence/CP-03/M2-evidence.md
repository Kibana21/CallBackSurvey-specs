# CP-03 Milestone 2 (CP-03D, CP-03E backend; CP-03F frontend) — evidence for owner review

Date: 1 Jan 2027. Status: **accepted under the owner's instruction of 1 Jan 2027 after the corrections in §11.** CP-03 is not accepted. (When this record was first submitted, Milestone 3 had not been started.) Local, synthetic, test-only: no AI provider call, no real data, no telephony, `GoogleLive/` never opened, `.env.local` files not modified, nothing staged, committed or pushed.

Milestone 1 was closed first under the owner's instruction of 1 Jan 2027; its corrections and acceptance record are in [M1-evidence.md](M1-evidence.md) §10.

## 1. Delivered functionality

| Area | What works in the application |
|---|---|
| Module library | List, create, edit, reorder, duplicate and remove questions; "Where used"; history and differences; the shared lifecycle (draft → submit → approve by another person → publish → replaced / retired). |
| Conversation styles | Who is calling, opening, disclosures, closing, unclear answers, no-response steps, call length, situations (wrong number, callback, refusal, opt-out, handover, language). Platform-enforced behaviour is shown read-only. |
| Survey Studio | One workspace with tabs: Questions, Conversation, Customer fields, Evaluation, Routing picture, Preview, History. A survey is sections: written in the survey or inserted from the library at an exact version. |
| Question editor | Wording, answer type (Yes / No, single choice, multiple selection, free text, number, statement), mandatory or optional, "When to ask". Everything else is inside one collapsed "More options" (what happens next, more conditions, clarification, answer recognition, response handling, answer on file, assistant instructions, conversation examples, things to listen for, indicators, answer name). |
| Conditions | One `condition.v1` engine (three-valued) used by questions, sections, routes, verification rules and calculated fields. The builder shows field, comparison and value as pick-lists and writes the sentence for the author. |
| Routing | Option-based rules ("If the answer is … then …") with a fixed list of forward destinations. The routing picture is generated, read-only, and described in words. |
| Validation | 30 survey checks (SUR-001…030) plus program and rule checks, shown in plain language with a link to the item. Errors block Submit; warnings need the author's acceptance and are shown to the approver. |
| Version freezing | Submit resolves every pin, stores a self-contained copy, the compiled routing, the input contract and content hashes. The database refuses later content changes. |
| Preview | The whole conversation for a synthetic customer with sample answers; changing a field or an answer re-walks it. Nothing is stored. Values checked privately are never shown. |
| Evaluation configuration | Instructions, the four fixed outcomes with guidance text, indicators. Guidance only: nothing is scored (OD-015). |
| Calculated fields | Program setup tab: decision-table fields, validated (PRG-006, PRG-011) and evaluable. |
| Approvals | The Milestone 1 inbox, review and publish screens now serve modules, styles and surveys through the same services. |

Reused, not duplicated: lifecycle, approval, versioning, audit, authorisation and validation services of Milestone 1 (`modules/configuration/lifecycle.py` gained a per-type hook registry; `modules/surveys` registers into it). Migration **0011** adds modules, styles and survey columns.

## 2. Criteria and tests

"Executed" means a test that ran and passed in §3. **Types implemented and tested for every lifecycle criterion: PROGRAM, ASSIGNMENT_RULE_SET (version-1 documents), QUESTION_MODULE, CONVERSATION_PROFILE, SURVEY.** Not yet: version-2 rule sets, hold, release and withdraw (Milestone 3).

| Criteria | Executed part | Test |
|---|---|---|
| AC-F004-006, -068 | Calculated fields: decision tables, defects, data protection label | `tests/unit/conditions/test_engine.py`; PRG-006/011 in `test_cp03_validation_diff.py` |
| AC-F004-009, -033, -044, -058 | Create each type with a first draft; starting content; style preselection | `test_create_each_type_with_a_first_draft_and_no_second`, `test_single_live_style_is_preselected_with_its_verification_module` |
| AC-F004-010, -016, -026, -034, -040, -046, -067 | Submit freezes a self-contained survey (copy, routing, contract, pins, evidence) | `test_submit_freezes_a_self_contained_survey` |
| AC-F004-011, -012, -013, -018…-023, -029…-032, -059, -069, -085, -086 | Question, placement, verification, condition, route, wording, sharing and style checks; compiled routing | `tests/unit/surveys/test_linter.py` (24 tests) |
| AC-F004-014, -070 | Fixture set loaded through the lifecycle by two fixture actors; all test-only | `test_fixture_set_is_loaded_through_the_lifecycle` |
| AC-F004-015, -017 | Exact pins only; a newer module version changes no survey | `test_pins_are_exact_versions_and_only_published_ones` |
| AC-F004-021 | Three-valued evaluation, every operator, limits | `test_engine.py` (10 tests) |
| AC-F004-024, -056, -069, -086 | Preview for replacement and non-replacement customers; stores nothing | `test_preview_walks_the_conversation_and_stores_nothing`; e2e J6 |
| AC-F004-025, -057 | Routing picture for a draft with errors; stable; read-only | `test_routing_picture_is_generated_and_links_findings`; e2e J4 |
| AC-F004-026 (a)(b), -035, -039, -063 | Blocked submissions change nothing; rework | `test_blocked_submissions_change_nothing` |
| AC-F004-027, -034, -039, -042, -044, -084 | Modules and styles: same lifecycle, retire, 512 KiB limit | `test_modules_and_styles_follow_the_same_lifecycle` |
| AC-F004-028, -060 | Differences between survey versions | `test_differences_between_survey_versions` |
| AC-F004-042, AC-F005-012 (c) | Publish checked against programs that can select the survey (ASN-005, ASN-015; version-1 rules) | `test_publish_is_checked_against_the_programs_that_can_select_the_survey` |
| AC-F004-043 | Publishing never changes an existing case (module, style, survey) | `test_publishing_never_changes_an_existing_case` |
| AC-F004-071 (a) | Non-insurance survey previewed and assigned with no structural change | `test_service_follow_up_uses_the_same_engine`; e2e service follow-up |
| AC-F004-072, -073, -075, -077, -083, -084 | Question defaults, generated names, one collapsed "More options", conditions in words, no technical vocabulary | `tests/unit/m2-studio.test.ts` (17), `tests/component/cp03-m2.test.tsx` (8) |
| AC-F004-079 (a)–(g), -088 | Journeys J1–J7 in a real browser, action counts recorded and guarded | `e2e/survey-studio.spec.ts` (11 tests) |
| AC-F004-081, -087 | Navigation groups and gating; small-screen read-only with no sideways scrolling | `e2e/program-setup.spec.ts`, `e2e/survey-studio.spec.ts` |
| AC-F004-036 | Database refuses content changes on the new tables | `tests/integration/db/test_cp03_schema.py` |
| Contract | Every Milestone 2 operation validated against OpenAPI (18 module, 18 style, 19 survey operations) | `test_openapi_conformance.py` |

Not executed in Milestone 2 (Milestone 3 or 4): AC-F004-045, -047 (hold/withdraw parts), -052 (performance), AC-F005 other than -012 (c) and -043, journeys J8–J9, calculated fields stored at intake.

### Journey action counts (AC-F004-088)

| Journey | Mockup target | Measured | Note |
|---|---|---|---|
| J1 five-question survey | 29 | **26** | Measured with two-option choice questions. Setup is 4, not 3: two styles are live in the fixture set, so the style is chosen. Each option beyond two costs 2 actions (Add option, label); the mockup counts 1. |
| J2 survey from library modules | 3 + 2 per module | **14** (4 setup + 5 modules × 2) | Verification module is already there. |
| J3 conditional question | 6 | **6** | |
| J4 answer-specific routing | 5 | **5** | "Change what happens next" opens the group in one step. |
| J5 greeting, closing, evaluation | 5 | **5** | |
| J6 preview | 2 | **1** | The whole conversation shows on opening; there is no saved-example picker. |
| J7 submit / approve and publish | 3–4 / 7 | **4 / 7** | 4 because one warning needed acceptance. |

No advanced group was opened in J1, J2, J6 or J7. The measured counts are the guarded baseline in the test.

## 3. Commands run and actual results (final code)

| Command | Result |
|---|---|
| `make check` (backend: ruff, format, mypy --strict, dependency allowlist, detect-secrets, pip-audit, pytest) | **exit 0; 522 passed**; mypy clean on 198 files; no known vulnerabilities |
| `alembic downgrade` / `upgrade` round-trip on `callbacksurvey_test`; `alembic check` | passed; "No new upgrade operations detected" |
| `pnpm check` (frontend: gen:api, eslint, prettier, tsc, vitest, allowlist, audit, secret scan) | **exit 0; 153 passed** (17 files) |
| `pnpm e2e` (Playwright, production build, test schema) | **exit 0; 49 passed**; zero CSP violations; axe serious/critical = 0 on every screen checked; leak scan ok |

Earlier runs in this milestone failed and were fixed; the real defects they found are in §7.

## 4. Design-system compliance

- Harbour tokens, shell, buttons, status vocabulary, shared dialog, validation summary, tables and approval screens are reused. No new theme, token or UI library. `tests/unit/design-system.test.ts` passes and now also requires the five new shared components.
- New shared components (G-5), recorded in design-system §4.1: `ui/tab-list`, `ui/choice-group`, `ui/condition-builder`, `ui/wording-input`, `ui/move-buttons`. `ui/disclosure-group` can now be opened from outside.
- Not built as separate components: `ui/graph-canvas` (the routing picture is an ordered list in words), `ui/split-pane`, `ui/field-picker`, `ui/token-input` (folded into `wording-input`), `ui/conversation-preview` (inside the Studio). Say if you want any extracted.
- Screenshots were inspected by eye. Defects found that way and fixed are in §7.

## 5. Screenshots

`CallBackSurvey-frontend/.local/screenshots/` — 201 files; Milestone 2 screens are `110-…` to `162-…` (88 files) at 1280, 1440 and 1920 px, with 1024 and 390 px for the primary screens:

- 110–112 Survey Studio list, New survey dialog, conversation styles
- 113–121 live survey: questions, section (read-only), conversation, customer fields, evaluation, routing picture, preview, history, preview for an unverified customer
- 130–139 draft: new survey, question editor, choice with condition, More options, checks with "Must fix", blocked submit dialog, insert from library, section settings, submit dialog, waiting for approval (incl. 390 px read-only)
- 150–155 module library, module, New module dialog, empty module draft, conversation style, calculated fields (empty state)
- 160–162 approvals with a survey, survey review, open read-only

## 6. Demonstration (application is running)

Frontend http://localhost:3000 · API 8001 · synthetic issuer 8090. Port 8000 untouched.

**Create** — sign in as *Synthetic Survey Maker* → Survey Studio → **New survey** → name it (e.g. "Welcome call (synthetic)"), Program "Post-sale verification (synthetic)", style "Standard callback (synthetic)" → **Create survey**. The verification section is already there.
1. **Add question** → type the wording. That is a complete mandatory Yes / No question.
2. **Add question** → wording → **Single choice** → type the options.
3. **Insert from library** → **Insert** next to "Replacement declaration (synthetic)" (and any others).
4. Optional: select a question → "When to ask" → **Only when…**; or **Change what happens next** → **Add a rule for an answer**.

**Preview** — **Preview** tab. Change "Replacement policy" to Yes → **Update preview**: the replacement section appears. Change a sample answer to see routing.

**Submit** — **Submit for approval** (saves first) → tick any item needing acceptance → type what changed → **Submit for approval**.

**Approve and publish** — sign out; sign in as *Synthetic Survey Checker* → Approvals → **Review** → **Approve** → tick "I reviewed" → **Approve version** → **Publish** → **Make this version live**. The maker cannot approve their own submission.

Non-insurance: repeat with Program "Service follow-up (synthetic)" and style "Friendly follow-up (synthetic)"; insert "Service satisfaction (synthetic)".

## 7. Defects found and fixed in this milestone

| Found by | Defect | Fix |
|---|---|---|
| Browser journey | Inserting a library module whose questions use an indicator produced "Must fix" until the author listed the indicator by hand | The module's indicators are added to the survey's Evaluation tab on insert |
| Browser journey | A service follow-up survey could not pass: the program requires verification and the only library verification module needs an insurance field | New fixture module `SERVICE_IDENTITY`; New survey picks a verification module that fits the chosen program |
| Browser journey | Preview rejected the generated sample customer for a field format | Sample values are tested against the field's own format |
| Browser journey | Studio pages exceeded the API's per-user rate limit under automated speed | Frozen library and style content is cached per session for 60 s; see §9 item 1 |
| Axe | Low-contrast caption on section rows | Uses the secondary ink token |
| Visual review | A live survey did not show the questions of its library sections | They are listed read-only under each section |
| Visual review | Review page of a first version showed codes, a format marker and "n settings" | Names instead of codes; format marker removed from comparisons; "What this first version contains" |
| Visual review | Routing picture read "a field that is no longer available" for earlier answers | Answers are named; endings read "the call ends (…)" |
| Visual review / e2e | Sideways overflow at 390 px (program tabs; preview chip) | Tabs wrap; chip wraps; guard test added for the Studio |
| e2e | Submit was disabled until a separate Save | Submit saves first, then opens the dialog |

## 8. Migration status

| Schema | Revision |
|---|---|
| `callbacksurvey_test` | 0011 (round-trip tested) |
| `callbacksurvey` (development) | 0011, forward-only; CP-03 fixture set seeded through the lifecycle (2 styles, 8 modules, 3 surveys; seeded program version published by the ordinary Publish command) |

No new database, role, credential, dependency or infrastructure.

## 9. Deviations and decisions requiring your attention

| # | Item | What I did | Decision needed |
|---|---|---|---|
| 1 | **Rate limit in browser tests.** A Studio page makes about 11 API calls; automated journeys exceed 300/min per user. | `RATE_LIMIT_PER_MINUTE=3000` for the Playwright API process only. Default unchanged; backend rate-limit tests unchanged. | Whether 300/min is right for interactive authoring. A fast human could reach it and would see "Something went wrong". |
| 2 | Calculated fields are validated and evaluable but **not stored at intake** (plan placed that in CP-03D). | Left for Milestone 3, where `assignment_decisions` arrives. | Confirm. |
| 3 | SUR-024 "no things to listen for" is reported once as Information, not per question as a warning. | Keeps J1 free of acceptance ticks. | Confirm. |
| 4 | SUR-012 is strict: a route may not skip a mandatory question unless its "When to ask" excludes that case. Adding a mandatory question after a library module that can jump to the closing is a "Must fix". | Message explains the two remedies. | Confirm the strictness. |
| 5 | Creating an item also creates its first draft (AC-F004-009); the contract text said the draft is created separately. | One action fewer for the author. | Confirm; I will align the contract text. |
| 6 | AC-F004-058 (b) (422 at `/profile` when two styles are live) cannot occur: the dialog requires a style. | Not implemented as written. | Confirm or restate. |
| 7 | Person names come from an in-memory record of people who have signed in to this server; otherwise a safe fallback. | No identity directory added. | Durable names need a decision. |
| 8 | Retire has an API and checks but no button. | — | Say if a screen is wanted in Milestone 3. |
| 9 | Preview and routing picture show the last saved draft. | A notice says so when there are unsaved changes. | — |
| 10 | Fixture approvals are made by two system fixture actors through the ordinary commands. | Documented in the seed manifest. | — |
| 11 | Fixture set grew by one module (`SERVICE_IDENTITY`). | Examples, manifest, seed and tests updated. | — |

## 10. Known gaps

- Hold, release, withdraw, version-2 selection rules, simulator, decisions and "Why this survey": Milestone 3.
- Performance criteria and validation caching: deferred as instructed.
- Languages: English only until the language decision.
- Calculated fields screen is captured in its empty state only; the synthetic programs that are live in the test schema have none.
- Changing a section to another library version does not add that version's new indicators automatically; the check reports it.
- Not measured: whether real business users find the Studio easy. The tests measure actions and vocabulary.

## 11. Corrections at the close of Milestone 2 and acceptance record (1 Jan 2027)

The owner reviewed this record and the screenshots on 1 Jan 2027 and approved the direction and implementation subject to targeted corrections and decisions, with the instruction: "If the corrections pass and no material new blocker is found, record Milestone 2 as accepted under this instruction and proceed directly to Milestone 3." Results of the runs are in [M3-evidence.md](M3-evidence.md) §4; the tests named here are listed there with their outcome.

| # | Correction or decision | What was done | Test or evidence |
|---|---|---|---|
| 2.1 | Opening wording before verification | Both synthetic conversation styles, the service survey's own greeting and the request-holder verification question no longer mention a purchase, a policy or a service request before verification. The two mockup frames that showed the old wording were corrected too (their PNG captures were not regenerated). Published configuration was not edited: the corrected fixtures carry a higher revision and are published as new versions through create, save, submit, approve and publish; the surveys that pin them are published again pinning the new style version; the earlier versions stay as "Replaced". | `test_the_opening_says_nothing_about_the_matter_before_verification`, `test_a_corrected_fixture_becomes_a_new_version_and_surveys_follow` |
| 2.1 | Preview of early endings | Preview can show: the customer does not agree to continue; it is not a good time; wrong person or number; callback request (with the "when would suit you" prompt); refusal; opt-out; request for a person; each at the start or at a chosen question; and failed verification as before. The standard handler speaks, nothing more is asked, no closing is spoken. | `test_one_survey_with_several_applicable_modules` (all seven events, mid-way callback, failed verification); `e2e/m3/selection.spec.ts`; screenshots 222-226 |
| 2.2 | Rate limiting | The default (300 per person per minute) is unchanged and still configurable. The BFF now asks once per page load for the signed-in person, each list and each version (per-request cache), no longer re-validates versions that are not drafts, and keeps the existing 60-second per-session cache of frozen content. A refused page load shows "Please wait a moment" with the wait from `Retry-After` counted down and "Try again" enabled afterwards; a refused command returns 429 with `Retry-After` and is never sent again automatically. The browser-test override remains for the automated suite only and is labelled as such in `playwright.config.ts`. | Human-paced journey under the normal limit and the wait-screen test: M3-evidence §4 and §6 |
| 2.3 | Mandatory questions | `SUR-012` stays strict. A completed survey, a question or section that does not apply, a refusal, a failed verification, an opt-out, a handover and any other early ending are reported as different things: only a walk that reaches the closing has `completion = COMPLETED`; every early ending is `ENDED_EARLY` with its conversation disposition and the list of applicable mandatory questions that were not asked. `SUR-024` stays information. | same tests as 2.1; `test_a_route_may_not_skip_a_mandatory_question_of_another_module` |
| 2.4 | Authoring experience | First draft created with the item (contract and criteria aligned). One live style is preselected, several require a choice; a draft without a style is still refused by the server. Preview and the Routing picture say "Your latest changes are not shown" and offer "Save and preview" / "Save and show". Changing a section to another library version adds the indicators that version uses, removes nothing, and lists in plain words every question or section of the survey that relies on a question the new version no longer has; published surveys are untouched. | `tests/unit/m3-selection.test.ts`; screenshots 227-229; AC-F004-058 (b) revised, AC-F004-096 |
| 2.5 | Display names | Unchanged mechanism, now also used on the Milestone 3 screens: the name from the sign-in service's own `name` claim, remembered by the portal for people who have signed in since it started; "You" for yourself; "System setup" for fixtures; otherwise a neutral "Colleague ····". I checked the existing durable records: `principals` holds no name; `bff_sessions` holds a name but keyed by the sign-in subject and deleted at sign-out, so it cannot name the author of an old change. Nothing was added. | component tests (AC-F004-094) |
| 2.6 | Retirement and unused items | A **Retire** button (checker) on approved, live and replaced versions of programs, surveys, library modules and conversation styles, and on replaced survey selection versions. It calls the existing guarded command; a refusal says what still depends on the version. Items whose every version was discarded before any went live are left out of the lists by default ("Show unused items" lists them); nothing is deleted. The three "Look …" shells are such items and no longer appear in the everyday list. No lifecycle state was added and no database row was edited. | `test_unused_shells_leave_everyday_lists_but_are_not_deleted`; screenshots 220, 242, 243 |
| 2.7 | Fixtures | Request-holder verification and the Service follow-up demonstration kept; everything synthetic and Singapore-only. | — |
| 2.8 | Visual review | Completed for the screens left open: Customer fields, Evaluation, History, New survey dialog, New module dialog, Section settings, Calculated fields (now also populated: screenshot 230). **Duplicated header and sidebar: a screenshot artefact, not a layout defect.** A full-page capture taken while the page is scrolled draws the sticky header and sidebar at the scroll position, which is what the unverified-preview capture showed (it was taken after pressing "Update preview" lower down). Captures are now taken from the top of the page. Genuine defects found and fixed during this review are listed in M3-evidence §7. | M3-evidence §7 |
| 2.9 | Calculated-field persistence | Recorded as moved to the first part of Milestone 3 and delivered there; it was never claimed as passed in Milestone 2. | AC-F005-009, AC-F005-016 |

**Acceptance record.** The corrections passed the regression runs recorded in M3-evidence §4 and no material new blocker was found. **Milestone 2 is recorded as accepted under the owner's instruction of 1 Jan 2027.** This is not acceptance of CP-03.

## Gate
Milestone 2: accepted under the owner's instruction of 1 Jan 2027 (see §11). CP-03 is not accepted.
