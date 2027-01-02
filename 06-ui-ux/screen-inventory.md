# Screen inventory

Visual and interaction design for every screen listed here is governed by [design-system.md](design-system.md) (authoritative; §7 Governance).
| Screen | Key contents/actions | Checkpoint |
|---|---|---|
| Sign-in/access denied | enterprise SSO via Next.js BFF (synthetic selector local/test only), safe errors, session expiry, sign-out | CP-01 |
| Access admin/audit | roles/permissions/SoD view, role-assignment grant/revoke with scope and reason, audit search, integrity verification result | CP-01 |
| Callback case list | ID, source/reference, program, market, status, assignment/outcome, due, filters, pagination | CP-02 |
| Case detail | immutable context snapshot authorised, assignment versions & reason, timeline, cancellation; attempts/evidence/review tabs progressively | CP-02 |
| Survey Studio (primary authoring workspace) | Survey list and new-survey dialog (blank or from an existing survey); tabs Questions (sections, inline questions, insert from library, duplicate, reorder, simple question editor with collapsed advanced groups), Conversation (style selection, permitted wording overrides, platform-enforced panel), Customer fields (use and sharing level), Evaluation (instructions, outcome guidance, indicators), Routing picture (generated, read-only), Preview (synthetic profile, full conversation), History; actions Save draft, Preview, Submit for approval | CP-03 |
| Module library | Reusable modules, versions, where used; module editor (same question editor) | CP-03 |
| Conversation styles | Conversation profile list and editor (persona, instructions, greeting, purpose, response guidelines, inactivity, wrong number, callback, refusal, opt-out, handoff, conclusion) | CP-03 |
| Survey selection | Rules as sentences with priority, default, missing-information behaviour, external selection switch, test scenarios; simulator with explanation | CP-03 |
| Approvals | Inbox; review with release evidence and differences; approve, return, publish; hold, withdraw and affected cases | CP-03 |
| Version history and differences | Per artefact; status summary for authors, full lifecycle for governance users | CP-03 |
| Program setup | Program list; customer fields (types, required, constraints, data protection label), calculated fields, read-only technical view; kept apart from everyday authoring | CP-03 |
| Case detail (extended) | Why this survey (summary; protected condition detail), assign and reassign dialogs, hold/withdrawal banner | CP-03 |
| Conversation Playground (replaces "Text simulator"; design approved 2 Jan 2027, not delivered) | Test setup (survey, synthetic customer, Start); conversation with reply controls that fit each question and stay in reach; plain summary (asked, answered, not needed, could not be decided, verification, mandatory outstanding or declined, how it ended); Conversation flow (outline and diagram) for anyone who may read the survey; Advanced testing for the advanced permission only (generated prompt and raw workflow JSON, delivery mode, technical responses, technical trace, raw tool calls). Mockups: [mockups/cp-04/](mockups/cp-04/) | CP-04 |
| Browser test console | schema form, stage version, start/end, timer, interruption, live transcript/checklist | CP-05 |
| Call history | attempts incl no-answer, duration, dispositions, evidence status, outcome, search/filter | CP-05 |
| Call detail | secure playback, timestamped transcript, question response revisions, flags/evidence seek, trace | CP-05 |
| Evaluation panel | original result, rule trace, failure/retry, version and findings | CP-06 |
| Review workbench | queue/SLA, assignment, evidence seek, review decision, follow-up, close reason | CP-06 |
| Test Lab | run suite, version pin, actual metrics, regression diff and release evidence | CP-07 |
| Call queue | due, priority, retries, calling window, cancel/reschedule/reconcile | CP-08 |
| Dashboard/reports | definitions, denominators, filters, contact/completion, confirmed vs suspected, cost | CP-09 |
| Integration diagnostics | source identity/permissions, registered endpoint, signed delivery status/retry | CP-02/09 |

Prototype screenshots in 99-references/prototype/screenshots inspire live call and replay workflow; they are not final UI, and the replay selector bug is not copied into implementation.

CP-03 screens follow configuration-authoring.md §11 (simple by default; interface terminology; no technical identifiers in author workflows). Mockups: [mockups/cp-03/](mockups/cp-03/) with journey walkthroughs in `journeys.md`. Mockup navigation and reviewer annotations are review aids and are never part of the application.
