# CP-04 mockups, revision 2 — Conversation Playground journeys

Date: 2 Jan 2027. Companion to [index.html](index.html) (open it and use the "Journeys" row; each step is `#jN-S` in the page) and the captures in [screenshots/](screenshots/) (`JN-S-name-WIDTH.png`).

**Status.** Revision 1 (1 Jan 2027) was **approved overall by the owner on 2 Jan 2027**, with refinements. Revision 2 applies them: the business-readable conversation flow is a standard tab for anyone who may read the survey; only raw workflow JSON, generated prompts, delivery modes, raw tool calls and the technical trace stay under the existing advanced permission; the current question and the reply controls stay in reach in long conversations; "skipped" is split into not needed and could not be decided; a held version can be tested under a prominent notice. Nothing is implemented. The mockups reuse the shell, tokens and component styles of the approved CP-03 mockups unchanged; the only additions are layout rules. The dark navigator band and the purple dashed notes are review aids and are never part of the application. Action counts are read from the design, not measured in an application; they are the targets for AC-F006-053.

**Governing rules.** [design-system.md](../../design-system.md) §7 (G-1..G-10) and §4.2; configuration-authoring.md §11; the owner's "Business user simplicity" requirement of 1 Jan 2027 and decisions of 2 Jan 2027 (F006 FR-CON-017).

## Who sees what (existing permissions only; no new role, code or administration screen)
| Tier | Existing permission | Held today by | Sees |
|---|---|---|---|
| Test | `call.test` | Operations Officer, Survey Maker, Survey Checker | Setup, conversation, summary |
| Flow | `survey.read` | Every role that can read surveys, including makers and checkers | The Conversation flow tab |
| Advanced | `config.admin` | Platform Admin | The Advanced testing row: Generated prompt (and raw workflow JSON, delivery mode), Technical responses, Trace (and raw tool calls) |

## Journey 1 — Test a survey (business user)
| | |
|---|---|
| Who | Survey Maker, Survey Checker, Operations Officer |
| Screens | One page per test with three tabs: Conversation, Summary, Conversation flow |
| Primary actions to start | **3**: choose the survey · choose a synthetic customer · Start conversation. From a survey's "Test conversation" button in Survey Studio: **2** |
| Then | One action per reply: the answer control that fits the question (Yes / No, an option, a number and Send), or "Declines to answer", "Answer is unclear", or one pick from "Something else happened" |
| Mandatory configuration | None beyond the survey and the customer |
| Chosen by the platform | How the conversation is run (step by step), which program version fits the survey, every identifier, limits and time-outs |
| Hidden | Everything under Advanced testing. For this user it is not rendered at all |
| Frames | `j1-1` setup, `j1-2` conversation, `j1-3` summary, `j1-4` conversation flow |

**Long conversations (`j1-2`).** The conversation scrolls inside its own panel. Earlier sections fold to one line each ("Customer verification · 2 turns · verified on the first try") and can be opened. The current question is repeated above the reply controls, which are fixed at the bottom of the panel, so neither scrolls out of reach. Keyboard focus returns to the reply control after each turn and Enter sends.

**Summary (`j1-3`).** Questions asked, the customer's responses, what was **not needed** for this customer, what **could not be decided** (with what was missing), the verification result, mandatory questions outstanding or declined, and how the conversation ended. A completed test is labelled "Completed · test conversation" and states that no recording or transcript exists in a test. It also states that whether the answers are satisfactory is decided later by evaluation and review.

**Conversation flow (`j1-4`).** The whole survey as a picture and as a list: opening, the platform's checks, questions by title, sections that collapse, "when to ask" as a sentence, answer branches, endings, and what can happen at any point listed once. It is the routing picture Survey Studio already has, with the standard endings added. No identifiers, JSON or prompt. Makers and checkers need no administrator access for it.

## Journey 2 — Early endings and a held version
| | |
|---|---|
| Frames | `j2-1` the customer could not be verified; `j2-2` the customer asks not to be called again; `j2-3` testing a version that is on hold |
| What the user sees | A plain statement of why it ended; that it is **not** a completed survey; which mandatory questions were never asked; what was not shared with the assistant; the customer's request. For a held version: a prominent notice that it cannot be used for calls to customers, and that it can still be tested |
| What the user does not see | Status codes, dispositions, state names; the customer's verification answer or the value on file (only "did not match · try 1 of 2") |

## Journey 3 — Advanced testing (advanced permission only)
| | |
|---|---|
| Who | Users holding `config.admin` |
| Where | One row, "Advanced testing", at the bottom of a test, **closed by default**. Opening it shows three tabs |
| Frames | `j3-1` Generated prompt · `j3-2` Technical responses · `j3-3` Trace |
| Generated prompt | What a model would be given: delivery mode (step by step, full workflow, hybrid), readable prompt, context JSON or raw workflow JSON, the moment in the conversation, approximate size, Copy and Export. Read-only. States that nothing is sent anywhere. Steps appear under neutral codes (s001…) and content after verification is withheld until verification, exactly as a model would receive it |
| Technical responses | Every question with status, recorded value and revisions; a corrected answer keeps its first value; a verification answer is never shown |
| Trace | Every action in order with the result, including the ones the platform refused; "Send a raw action" for developers |
| Technical terms | Allowed here and only here: state ids, codes, the delivery mode name, the snapshot fingerprint |

## Review as a non-technical Standards and Compliance user
The standard screens were read as someone who writes and approves surveys and has never seen a state machine.

Changes made in revision 1:
| # | What such a user would stumble on | Change made |
|---|---|---|
| 1 | Two Send buttons, a typing box and five event buttons for one reply | One row: the answer control, "Declines to answer", "Answer is unclear", one "Something else happened" menu. Typing is a link |
| 2 | "Advanced testing" appeared, closed, on their screens | Not rendered for a user without the permission |
| 3 | The recent-tests table was cut off | Two columns |
| 4 | The flow picture's endings ran off the canvas | Narrower layout; shorter labels |
| 5 | Inconsistent result for the closing question between two views | Made consistent |
| 6 | A corrected answer showed only its final value | "4 · changed from 7 by the customer" |
| 7 | Error codes inside status pills | The pill says "Rejected"; the code is beside the description, advanced view only |

Changes made in revision 2 (owner decisions of 2 Jan 2027):
| # | Owner refinement or finding | Change made |
|---|---|---|
| 8 | Makers and checkers should not need Platform Admin access to understand the flow of questions | "Conversation flow" is a standard tab of every test and of a survey. The advanced area no longer contains a workflow view |
| 9 | Current question and reply controls must stay convenient in long conversations | Panel-internal scrolling, folded earlier sections, current question repeated above controls fixed at the bottom |
| 10 | "Skipped" hid the difference between "does not apply" and "we could not tell" | Two separate summary boxes: "Not needed for this customer" and "Could not be decided" |
| 11 | "Completed" could be read as "everything is in order" | "Completed · test conversation"; a box stating that recording and transcript do not exist in a test; mandatory questions declined shown beside outstanding ones |
| 12 | The flow picture said "Gate" | "Checked by the platform" |
| 13 | A held version could not be tried | Allowed, with a red notice on setup, conversation and summary |

Checked and left as designed:
- **Words.** The standard screens use: survey, customer, conversation, question, answer, mandatory, optional, verification, not needed, could not be decided, completed. None of: state, run, snapshot, prompt, tool, mode, JSON, token, hash, alias, disposition, or any code.
- **"Checked privately"** is the phrase Survey Studio already uses for an answer on file. Neither the tester's typed verification answer nor the value on file is shown anywhere (owner decision Q4-13).
- **"Test only"** and the synthetic-data warning are on every screen.
- **Placeholders** for unapproved wording are visibly marked, as in CP-03.
- **One honest limitation is stated on the screen**: typed replies are matched word for word in a test; the buttons are reliable.
- **Nothing to administer.** No list of all tests, no settings page, no snapshot screen, no permission screen.

Still for the owner:
- The wording of the endings ("Could not verify", "Asked not to be called", "Completed · test conversation", "Not needed for this customer", "Could not be decided") is proposed interface vocabulary and needs your confirmation when the screens are built, like the CP-03 status labels.

## Corrections recorded for Milestone 3 (owner, 2 Jan 2027)
Not applied to the mockups, which stay as approved (revision 2); to be applied when the screens are built.

| # | Correction | Where it applies |
|---|---|---|
| 14 | Use **"Human assistance requested"** rather than "Handed over to a person" where no transfer occurred | Summary ending label; Conversation flow picture ("Handed over to a person" ending) and list; status vocabulary |
| 15 | **Distinguish customer unavailability from refusal** | Conversation flow picture: the branch "Not a good time" currently ends at "Ended: customer declined"; it becomes "Ended: not a good time". Recent-tests list and summary use a separate label for unavailability |
| 16 | Keep the current question and response controls accessible during long conversations | Conversation (`j1-2`), as designed; acceptance criterion AC-F006-067 |
| 17 | Preserve the standard Conversation flow tab and the Harbour design system; keep advanced technical functionality optional | All screens |

## Design-system review (G-3, G-4, G-5)
| Check | Result |
|---|---|
| Shell, sidebar, header, breadcrumb, environment chip, account menu | Reused unchanged from the CP-03 mockups |
| Colours, type sizes, radii, shadows | Existing tokens only. No new colour: ending pills and the held-version notice use the existing success, attention, neutral and error tones |
| Components | Page header, cards, labelled field grids, `.control` inputs and selects, buttons (primary, secondary, ghost), tabs, tables, status pills, tags, callouts, conversation-preview turns, "checked privately" chip, sentence conditions, disclosure row, segmented choice, graph canvas and legend |
| New component styles proposed (G-5) | `conversation-turns` (lifted from the Studio preview, with folded sections), `reply-bar` (fixed at the bottom of the conversation panel), `code-block`, status words for how a test ended. To be added to the design system document in the batch that builds them |
| One primary action per screen | Start conversation; Send; Start a new test |
| Rendered check (revision 2) | Chromium: ten frames at 1440 px; the four standard screens also at 1024 and 390 px; no console error; no horizontal page overflow; captures inspected by eye |
| Not checked | Accessibility (axe, keyboard), the 1280 and 1920 px widths, and the fixed reply area with a real long conversation: these apply to the implemented screens (G-7, G-8; AC-F006-050, 067) and were not run on static mockups |
