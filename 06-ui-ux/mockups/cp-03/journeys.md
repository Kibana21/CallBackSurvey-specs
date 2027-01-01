# CP-03 mockups, revision 2 — user-journey walkthroughs

Date: 1 Jan 2027. Companion to [index.html](index.html) (open it and use the "Journeys" row; each step below is `#jN-S` in the page) and the captures in [screenshots/](screenshots/) (`JNN-S-name-WIDTH.png`, `RNN-S-name-WIDTH.png`).

**Status of the numbers.** Action counts are read from the mockup design. Nothing is implemented, so nothing was measured in an application. "Action" means one deliberate user step: choosing a button or menu item, typing one value, or picking one option. Moving focus and scrolling are not counted. The counts are proposed as the baseline for the measurable simplicity criteria (FR-UX-001..004).

Interface wording follows configuration-authoring.md §11.2. The dark navigator band and the purple dashed labels in the page are review aids and are not part of the application.

## Journey 1 — Create a simple five-question survey from scratch
| | |
|---|---|
| Screens visited | Survey Studio list → New survey dialog → the survey's Questions tab (one workspace; the question editor is a side panel) |
| Required actions | 1 New survey · 2 type the survey name · 3 Create survey · then per question: Add question, type the wording (+ for a choice question: pick the type and type each option; for an optional question: pick Optional) · finally Submit for approval, type "what changed", confirm |
| Count | Setup 3. Yes/No mandatory question: **2** (Add question, wording). The five example questions: 2 + 7 + 4 + 3 + 7 = 23. Submit 3. **Total 29**, of which 14 are typing option labels and choosing types for the three non-Yes/No questions. |
| Mandatory configuration | Survey name; at least one question; each question's wording; options for choice questions; "what changed" on submit |
| Defaults that remove effort | Program and conversation style are preselected in the dialog; the survey code is generated from the name; greeting, disclosure and closing come from the style; answer type defaults to Yes / No; Mandatory is preselected; "When to ask" is Always; "What happens next" is the next question that applies; answer names are generated |
| Hidden until requested | All ten "More options" groups stay collapsed for the whole journey (step 6 states this); Conversation, Customer fields, Evaluation and Routing picture tabs are never opened |
| Frames | `j1-1` … `j1-6` |

## Journey 2 — Create a survey using reusable modules
| | |
|---|---|
| Screens visited | Survey Studio Questions tab with the "Insert from library" side panel |
| Required actions | Per module: 1 Insert from library (at the chosen position) · 2 Insert on the module's row. Optional: pick a version other than the live one. |
| Count | **2 per module.** The example survey uses six library modules: 12, plus the 3 setup actions of journey 1. The verification module is already there when the style requires it. |
| Mandatory configuration | None beyond choosing the module |
| Defaults that remove effort | The live version is preselected; modules that need customer fields the program does not have are marked "Not available here" instead of failing later; the required verification module is inserted automatically |
| Hidden until requested | Version choice (a dropdown on the row); section settings (library version, "When to include this section", Duplicate, Move, Remove) appear only when a section is selected; the Module library screen is not visited |
| Frames | `j2-1`, `j2-2` |

## Journey 3 — Add a conditional question
| | |
|---|---|
| Screens visited | Survey Studio Questions tab |
| Required actions | 1 Add question · 2 type the wording · 3 set "When to ask" to "Only when…" · 4 pick the customer field · 5 pick the comparison · 6 pick the value |
| Count | **6** for one condition; +4 for each further condition (Add condition, field, comparison, value) |
| Mandatory configuration | Wording; one complete condition once "Only when…" is chosen |
| Defaults that remove effort | Conditions are joined with "all" by default; customer fields are picked by label; values are offered from the field's allowed values; the sentence is written for the author |
| Hidden until requested | Groups ("any of…") and nested conditions; a condition on a whole section is in section settings ("When to include this section") |
| Frames | `j3-1`, `j3-2` |

## Journey 4 — Add answer-specific routing
| | |
|---|---|
| Screens visited | Survey Studio Questions tab; optionally the Routing picture tab |
| Required actions | 1 select the question · 2 open "What happens next" · 3 Add a rule for an answer · 4 pick the answer · 5 pick where to go |
| Count | **5** for the first rule; +3 for each further rule. Viewing the Routing picture: +1. |
| Mandatory configuration | None: without a rule the conversation continues to the next question that applies |
| Defaults that remove effort | Destinations are a fixed list (a later question, the next section, the conclusion, hand over to a person, two endings), so nothing is typed; an impossible choice (going backwards) is explained in plain words with a "Show me" link |
| Hidden until requested | The whole group is collapsed by default; rules with conditions ("Add a rule with conditions") are a second, separate button |
| Frames | `j4-1` … `j4-3` |

## Journey 5 — Configure greeting, conclusion and evaluation instructions
| | |
|---|---|
| Screens visited | Conversation tab → (optional) Customer fields tab → Evaluation tab, all inside the same survey |
| Required actions | 1 open Conversation · 2 edit the greeting · 3 edit the conclusion · 4 open Evaluation · 5 edit the evaluation instructions |
| Count | **5.** Inserting a customer field into wording: +2 (Insert customer field, pick the field). Editing guidance for an outcome: +1 each. |
| Mandatory configuration | None: the style's wording and empty evaluation guidance are valid |
| Defaults that remove effort | The conversation style supplies persona, tone, disclosure, unclear-answer handling, no-response timings, wrong number, callback, refusal, opt-out, handover and closing; only greeting, purpose and conclusion can be overridden per survey; the four outcomes are fixed and pre-listed |
| Hidden until requested | The full style editor (opened from "Open the style"); how each customer field is shared (Customer fields tab, with defaults from the data protection label); platform-enforced behaviour is shown read-only |
| Frames | `j5-1` … `j5-3` |

## Journey 6 — Preview the complete survey
| | |
|---|---|
| Screens visited | Preview tab |
| Required actions | 1 Preview · 2 pick a saved synthetic example |
| Count | **2.** Entering a custom synthetic customer instead: one action per field changed, plus Update preview. |
| Mandatory configuration | None |
| Defaults that remove effort | A saved example and "all satisfactory" sample answers are preselected, so the whole conversation is shown on opening |
| Hidden until requested | Per-question sample answers; values that are never shared appear only as "Checked privately" |
| Frames | `j6-1` (insurance), `j6-2` (service follow-up) |

## Journey 7 — Submit, review, approve and publish
| | |
|---|---|
| Screens visited | Author: Submit dialog. Approver: Approvals inbox → Review page → Make live page. |
| Required actions | Author: 1 Submit for approval · 2 tick each item to accept (only if there is one) · 3 type what changed · 4 confirm. Approver: 5 open Approvals · 6 Review · 7 Approve · 8 tick "I reviewed" · 9 Approve version · 10 Publish (from the inbox) · 11 Make this version live |
| Count | Author **3–4**, approver **7**. Returning instead of approving: Return to author, type the reason, Return version (3). |
| Mandatory configuration | "What changed"; acknowledgement of each item to accept; a reason when returning |
| Defaults that remove effort | One command submits (no separate freeze); checks run automatically; the evidence is assembled for the approver; the publish checks run when the page opens |
| Hidden until requested | Internal status names and content fingerprints sit under "Technical details"; full differences, routing picture and preview are links |
| Frames | `j7-1` … `j7-4` |

## Journey 8 — Configure and simulate customer-to-survey assignment
| | |
|---|---|
| Screens visited | Survey selection (rules and test examples on one page) → Try an example |
| Required actions | Per rule: 1 Add rule · 2 type its name · 3–5 field, comparison, value · 6 pick the survey. Then: set "Otherwise" (1), add each test example (name, pick or enter the customer, expected result: 3), Try an example (1), Show which survey (1). |
| Count | **6** for a one-condition rule (+4 per extra condition). The example (two rules, "Otherwise", five test examples, one simulation): 10 + 6 + 1 + 15 + 2 = **34**. |
| Mandatory configuration | At least an "Otherwise" choice; the required test examples (one per rule, one for "Otherwise", one with missing information, one per overlap) |
| Defaults that remove effort | Order is the priority; "If information is missing" defaults to Wait for review; "Allow external systems to choose a survey" is off; overlaps and unreachable rules are reported automatically |
| Hidden until requested | Grouped conditions; "skip this rule"; the allow-external toggle with its warning |
| Frames | `j8-1`, `j8-2` |

## Journey 9 — Understand why a callback case received a particular survey
| | |
|---|---|
| Screens visited | Callback cases list → Case page (the "Why this survey" panel is on the Summary tab) |
| Required actions | 1 open the case |
| Count | **1.** Supervisor viewing condition detail: +1. Reassigning (no call attempted): Reassign survey, choose how, pick survey, pick reason, Reassign (5). Assigning a waiting case by re-checking: Assign survey, pick reason, Re-check now (3). |
| Mandatory configuration | A reason for any assignment change |
| Defaults that remove effort | The summary (survey, version, the rule that applied or the information that was missing) is shown without any action; "Re-check the rules" is preselected for a waiting case |
| Hidden until requested | Condition-by-condition detail (protected; needs permission to view case details; viewing is recorded); customer values are never shown in the panel |
| Frames | `j9-1` … `j9-3` |

## Reference screens
| Group | Frames |
|---|---|
| Program setup (programs, customer fields, calculated fields) | `r1-1` … `r1-3` |
| Module library (list, module editor) | `r2-1`, `r2-2` |
| Conversation style (list, full editor) | `r3-1`, `r3-2` |
| History and differences | `r4-1` |
| Hold and withdraw (version page with affected cases; an affected case) | `r5-1`, `r5-2` |
| Design-system extensions | `r6-1` |

## Screenshot coverage
128 captures: all 38 journey and reference steps at 1440, 1280 and 1920 px; the seven primary screens (Survey Studio questions, question editor, preview, survey selection, simulator, approval review, case "Why this survey") also at 1024 px (icon rail, side panel stacked) and 390 px (stacked, with a read-only notice on editing screens). Three journey steps reuse the same screen (`j3-1` and `j4-1` repeat `j2-2`), so there are 36 distinct screens.
