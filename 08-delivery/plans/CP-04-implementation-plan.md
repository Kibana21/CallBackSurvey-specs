# CP-04 implementation plan — Conversation Execution Engine, workflow snapshot and Conversation Playground (F006)

| Item | Value |
|---|---|
| Revision | 0.3.0, 2 Jan 2027: status updated for the owner's acceptance of Milestone 3 (local synthetic functional use only); §4a added, the future work recorded by the owner's decisions M3-A3 to M3-A7 and where each is proposed to be implemented (none authorised). Revision 0.2.0, 2 Jan 2027: owner decisions of 2 Jan 2027 incorporated. Revision 0.1.0-proposed (1 Jan 2027) was reviewed by the owner and approved in direction with decisions and refinements |
| Status | **Milestones 1, 2 and 3 accepted for local synthetic functional use only ([M1 closure](../acceptance-evidence/CP-04/M1-closure.md), [M2 closure](../acceptance-evidence/CP-04/M2-closure.md), [M3 acceptance](../acceptance-evidence/CP-04/M3-acceptance.md) of 2 Jan 2027, on the evidence of the [M3 closure record](../acceptance-evidence/CP-04/M3-closure.md)).** That acceptance is not production, compliance, real-data, telephony or provider-integration approval, and not confirmation of business user UAT. **CP-04 is not accepted.** Milestone 4 not started and not authorised. Nothing is staged or committed. CP-04 is not accepted.** Planning baseline approved by the owner on 2 Jan 2027 |
| Gates before Milestone 1 | Met on 2 Jan 2027: a temporary CP00-001 exception limited to M1 (expired at delivery of the M1 evidence) and the owner's explicit authorisation of CP-04B and CP-04C including migration `0013` (decisions record §9) |
| Gates before Milestone 2 | Met on 2 Jan 2027 (decisions record §10) |
| Gates before Milestone 3 | Met on 2 Jan 2027 (decisions record §11) |
| Gates later | The owner's review before each of M2, M3, M4. **Approved SPIKE-01 report** before M4 closure, ADR-005/ADR-007, CP-04 acceptance and CP-05 |
| Baseline | [Decisions record](../reviews/CP-04-owner-decisions.md) · [conversation-execution.md](../../02-architecture/conversation-execution.md) 0.2.0 · [conversation-snapshot-compiler.md](../../02-architecture/conversation-snapshot-compiler.md) 0.2.0 · [cp04-data-model.md](../../03-data/cp04-data-model.md) 0.2.0 · [cp04-api-and-tool-contracts.md](../../04-contracts/cp04-api-and-tool-contracts.md) 0.2.0 with [schemas](../../04-contracts/conversation-schemas/) and [examples](../../04-contracts/examples/cp04/) · F006 [spec](../../05-features/F006-conversation-engine/spec.md) / [AC](../../05-features/F006-conversation-engine/acceptance-criteria.md) / [TC](../../05-features/F006-conversation-engine/test-scenarios.md) rev 0.4.0 · [scenarios](../../09-testing/golden-datasets/cp04-conversation-scenarios.md) S-01..S-15 · [mockups](../../06-ui-ux/mockups/cp-04/index.html) revision 2 with [journeys](../../06-ui-ux/mockups/cp-04/journeys.md) · [SPIKE-01 proposal](../reviews/SPIKE-01-focused-proposal.md) · [risks and review](../reviews/CP-04-planning-review.md) · [traceability](CP-04-traceability.md) |
| Not reopened | CP-00..CP-03 scope, decisions, contracts, database setup, security controls, the Survey Studio authoring experience and the Harbour design system |

## 1. Summary

CP-04 makes a published survey executable. A deterministic Python engine reads the frozen survey that Survey Studio already produces and conducts one controlled conversation: it decides the question, validates the answer, applies conditions and routes, enforces verification and completion, and records everything. A compiler produces the complete workflow of the survey as one canonical snapshot. A Conversation Playground lets people test all of it by clicking or typing replies, with no model, no voice and no telephone call.

**For a business user nothing becomes harder (owner requirement, mandatory).** Survey Studio is unchanged. There is nothing new to configure. Testing a survey takes three actions: choose the survey, choose a synthetic customer, Start. The result is a plain summary, and the flow of questions can be read as an outline and a diagram without any special access. Everything technical is chosen by the platform and kept in an optional advanced area that only users with the existing advanced permission see.

**For the future**, the same engine serves browser voice, speech-to-speech models and telephony through adapters. Three ways of giving a model its instructions (step by step, full workflow, hybrid) are renderings of the same snapshot; the backend behaves identically in all three. Step by step is the platform default.

## 2. Scope

| In CP-04 | Not in CP-04 |
|---|---|
| Engine, answer validation, conversation lifecycle, run persistence, corrections, recovery | Any model or provider call; provider adapters; credentials |
| Snapshot compiler; JSON, readable prompt, business-readable flow | Voice, audio, recordings, transcripts, timers (CP-05) |
| Provider-safe context in three delivery modes, with opaque aliases; size and budget; explicit fallback | Call attempts, browser test console (CP-05) |
| Eight provisional tools with idempotency | Evaluation, findings, business outcomes (CP-06) |
| Start gate for hold and withdrawal (built and tested; wired to attempts in CP-05) | Test Lab suites, regression, release gates, test evidence for approval (CP-07) |
| Conversation Playground: test, summary, conversation flow, advanced inspection | Telephony, scheduling, callback booking, opt-out suppression (CP-08) |
| Adapter interfaces, fake agent, scripted interpreter | New infrastructure, workers, roles, permission codes, credentials, dependencies |

## 3. Carried constraints (must not regress)
- All CP-01, CP-02 and CP-03 criteria and gates stay green: `make check`, `pnpm check`, `pnpm e2e`, leak scans, design-system tests, zero CSP violations. The CP-03 preview keeps its behaviour and responses.
- Survey Studio, Module library, Conversation styles, Survey selection, Approvals and Program setup gain no mandatory field or step (AC-F006-056).
- Database `Call360_db`; schemas `callbacksurvey` and `callbacksurvey_test`; the one credential; one additive migration (`0013`), created and applied only after authorisation. No new database role, schema or credential.
- Ports 3000, 8001, 8090; port 8000 free. `.env.local` files untouched; no new environment variable is required. Existing credentials are not moved.
- Synthetic and test-only. No real customer data, AI provider call, tester voice or telephone call. `GoogleLive/` is never opened, listed, read, moved or modified.
- No new runtime dependency or infrastructure; the dependency allow-list test is unchanged. No GitHub Actions or CI/CD.
- The agent does not stage, commit or push.

## 4. Milestones (sequence approved by the owner on 2 Jan 2027; each ends with a demonstration and stops for review)

| Milestone | Content | Before SPIKE-01? | Demonstrable result |
|---|---|---|---|
| **M1 — Engine and canonical workflow** (backend; batches CP-04B, CP-04C) | Migration 0013 and the four tables; snapshot compiler (canonical document with aliases, hash, storage); **real snapshots compiled and validated for every published synthetic fixture, including the largest insurance survey, and compared with the frozen definition**; engine; answer validation; lifecycle and endings; unknown applicability and completion; tool dispatcher with the idempotency rules; persistence and encryption; response corrections; version pinning; hold and withdrawal start gate; golden scenarios S-01..S-15; adversarial scenarios; event replay and recovery; regression tests and CP-03 preview parity | Yes | All scenarios and the adversarial set pass from the command line; a run can be replayed from its events; the hold gate refuses; the evidence table of compiled snapshots |
| **M2 — Contexts and read API** (backend; CP-04D, CP-04E) | Context builder for the three modes with the visibility and metadata rules; readable prompt; business-readable flow; size and budget with explicit fallback; staff API (eleven operations); the three access tiers; contract merged into `openapi.yaml`; mode-equivalence suite | Yes | The same script gives identical backend results in three modes; contexts, prompts and the flow can be fetched for any fixture; leak and metadata scans pass |
| **M3 — Conversation Playground** (frontend + BFF; CP-04F, CP-04G) | Setup; conversation with reply controls that stay in reach; plain summary; Conversation flow tab; "Test conversation" button; for the advanced permission: generated prompt and raw JSON, delivery mode, technical responses, trace, raw tool calls | Yes | A business user tests a survey in three actions, reads the summary and the flow; an advanced user inspects the same run technically |
| **M4 — Provider-neutral closure** (CP-04H) | Adapter interface and capability record finalised **against the approved SPIKE-01 report**; any contract change the report requires; final tool contracts; ADR-005 and ADR-007 text; full security, regression and performance closure; proposed acceptance record | **No: needs the approved report** | Proposed acceptance record with evidence for every criterion |

**The owner's scope for the first authorisation is M1 only** (CP-04B and CP-04C). M2, M3 and M4 do not begin without the owner's review of M1.

SPIKE-01 remains mandatory for: the default delivery mode of a voice adapter; how and how often context is updated inside a provider session; context budgets; tool-schema translation and call-id stability per provider; whether "record before speaking" can be enforced with a given model; exact-wording delivery; final ADR-005 and ADR-007; CP-04 acceptance; CP-05.

### Batches
*(The future items recorded on 2 Jan 2027 follow this table, in §4a.)*
| Batch | Milestone | Content |
|---|---|---|
| CP-04A | — | Planning package and owner decisions (done: 1–2 Jan 2027) |
| CP-04B | M1 | Migration 0013; models; snapshot compiler and storage; compiler tests; real snapshots for every fixture (TC-F006-020..026, 062) |
| CP-04C | M1 | Engine, validator, lifecycle, unknown applicability, corrections, dispatcher and idempotency, run service, start gate, replay; unit, simulation, golden and adversarial tests; preview parity. Named item for confirmation: two values of the CP-03 constant `HANDLER_DISPOSITIONS` (decisions record §6 item 3) |
| CP-04D | M2 | Context builder with aliases and provider-form conditions, renderers, budget; equivalence suite; metadata scans |
| CP-04E | M2 | Staff API, access tiers, contract, API and persistence tests, leak scans |
| CP-04F | M3 | Playground standard experience including Conversation flow; journey, usability, long-conversation and accessibility tests |
| CP-04G | M3 | Advanced testing area |
| CP-04H | M4 | Adapter interfaces, spike-driven changes, closure, proposed acceptance record |

## 4a. Future work recorded by the owner's decisions of 2 Jan 2027 (none authorised; each needs a separately approved implementation instruction)
Recorded with the Milestone 3 acceptance ([decisions record §13](../reviews/CP-04-owner-decisions.md)). **Nothing in this section is part of an authorised batch.** The placement is a proposal. No Playground redesign is implied by any item.

| # | Item | What it is | Proposed place in delivery | Touches |
|---|---|---|---|---|
| F-1 | Least-privilege business access for testing surveys (M3-A3) | Standards and Compliance users able to test surveys without automatically holding survey approval or publishing rights | **Before production**; designed with the production entitlement model (access control, CP-09 readiness at the latest). Needs its own owner decision, because it changes role definitions | `02-architecture/access-control-model.md`; roles and grants. **No change now** |
| F-2 | Survey Studio vocabulary aligned with the Playground (M3-A4) | "Published" in place of "Live" as the business-facing lifecycle label in Survey Studio; lifecycle status kept apart from operational availability. Labels only: no lifecycle code, database value, transition or API semantic changes | A small cosmetic item with the **next batch that touches Survey Studio screens** (candidate: the opening authoring control, F-5). CP-03 is not reopened solely for it | Frontend labels; design system vocabulary; the affected component and browser tests |
| F-3 | Display labels for configured choice values (M3-A5) | A program may give each allowed value of a choice field a business display label (for example for `NFTF`). Program-specific configuration; the integration value is unchanged; rules, conditions, captured responses and API payloads keep canonical values | A future additive configuration enhancement; candidate: with Milestone 4 or the first checkpoint that extends program configuration. **No program schema change or migration now** | `04-contracts/program-schemas` (additive); program setup screen; read views that show customer values |
| F-4 | Opening as separate turns, with the eight outcomes and deterministic interpretation rules (M3-A6) | Readiness review §7.5 items O-1 to O-4, O-6 and O-7: separate compiled states; agreement only from the agreement turn; the new end reason for "no clear agreement was obtained"; signals and precedence applied by the engine; fixture review | **Proposed as one small batch, CP-04O, before SPIKE-01** if the owner chooses (approval checklist item 14); otherwise in Milestone 4 (CP-04H). Before any operational use in either case | `snapshot.py`, `engine.py`, `views.py`, conversation style configuration, tool contract (additive), data model §5, OpenAPI enumeration, synthetic fixtures by new versions, Playground opening controls |
| F-5 | Explicit authored opening outcomes replacing the derived route rule (M3-A6; AC-F006-074) | The author chooses what unavailability and refusal at the opening lead to; `is_unavailability_route` retired for operational use | With F-4 or in Milestone 4; **before operational use** | `modules/surveys/graph.py`, `snapshot.py`, one plain authoring control in Survey Studio (design system and simplicity rules apply) |
| F-6 | Runtime context-budget enforcement (M3-A7) | Architecture §17.2: admission with allowances, recheck before every delivery, explicit fallback at creation and re-establishment, the budget-exceeded ending and wording, the shortening marker and schema revision, run events, the adapter capability record, the calibrated headroom | **Milestone 4 (CP-04H), after the approved SPIKE-01 report, before operational provider integration** | `context.py`, `service.py`, `conversation-context.v1` (additive revision), run events, advanced views |
| F-7 | SPIKE-01 experimental harness | [Harness design](../reviews/SPIKE-01-harness-design.md): standalone, throwaway, outside the three repositories | **SPIKE-01**, on the owner's execution instruction. Not a CP-04 batch; nothing of it enters the application | None in the application |

## 5. Design summary
- **Backend:** one new package `modules/conversation` (snapshot, engine, answers, context, tools, service, models, interpreter, adapters), one router, one schema module. Pure functions at the core. [Architecture §3](../../02-architecture/conversation-execution.md).
- **Data:** four tables, three of them append-only; answer values and test customers encrypted with the existing pattern; applicability, evidence status and declined mandatory questions recorded explicitly. [Data model](../../03-data/cp04-data-model.md).
- **Contract:** eleven staff operations in three access tiers; eight tools with one result envelope and thirteen error codes. [Contracts](../../04-contracts/cp04-api-and-tool-contracts.md).
- **Frontend:** routes under `(protected)/playground`, BFF handlers under `/bff/conversation-tests`, reads in server components, mutations through the existing Origin and CSRF guard. No business rule in the browser: the page renders what the backend returns.
- **Reuse:** the complete list of existing components and how each is used is in [architecture §2](../../02-architecture/conversation-execution.md).

## 6. UI/UX (G-9 section)
Authority: [design-system.md](../../06-ui-ux/design-system.md) revision 0.3.0, §7 Governance G-1..G-10; simplicity rules §4.2 and configuration-authoring.md §11; owner requirement "Business user simplicity" of 1 Jan 2027 and the decisions of 2 Jan 2027 (F006 FR-CON-017; AC-F006-053..057, 064, 067). The mockups were approved overall by the owner on 2 Jan 2027; revision 2 applies the refinements.

**Three access tiers, existing permissions only:**
| Tier | Permission | Sees |
|---|---|---|
| Test | `call.test` | Setup, conversation, summary |
| Flow | `survey.read` | The Conversation flow tab: outline and diagram in business terms |
| Advanced | `config.admin` | The Advanced testing area |

**Screens** ([mockups](../../06-ui-ux/mockups/cp-04/index.html)):
| Screen | Tier | Shared components reused |
|---|---|---|
| Playground landing and test setup | Test | Shell, page header, card, `.control` select, `customer-form` and `schema-fields`, table for recent tests, empty state |
| Active conversation | Test | Conversation preview turns, buttons, choice group, field, status pill, callout |
| Test summary | Test | Card, table, status pill, callout, definition list |
| Verification failure; opt-out | Test | Same as conversation and summary |
| Conversation flow | Flow | Routing picture (existing graph and list), disclosure group, tag, sentence conditions |
| Generated prompt and raw workflow JSON | Advanced | Tab list, choice group, read-only code block, buttons (Copy, Export) |
| Technical responses | Advanced | Table, status pill, disclosure for revisions |
| Trace | Advanced | `rule-trace` row pattern, table, filter |

**Proposed design-system extensions (G-5), none with a new token, colour, font or library**, recorded in the design system document in the batch that builds them:
1. `ui/conversation-turns`: the assistant/customer turn list of the Studio preview, lifted into a shared component so preview and Playground use one; gains collapsed earlier sections.
2. `ui/reply-bar`: the reply area, fixed at the bottom of the conversation panel (the current question, the answer control that fits it, "Declines to answer", "Answer is unclear", "Something else happened").
3. `ui/code-block`: read-only monospace block with Copy, for JSON and prompt text.
4. Status vocabulary additions for how a test ended, using existing tones.

**Standard versus advanced.** The standard screens, including Conversation flow, contain no identifier, alias, code, JSON, mode name or tool name. Advanced testing is one closed `disclosure-group` at the bottom of a test, rendered only for the advanced permission; opening it shows Generated prompt, Technical responses and Trace.

**Long conversations.** The conversation panel scrolls inside itself; the current question and the reply controls stay fixed at its bottom; earlier sections collapse to one line each; focus returns to the reply control after every turn (AC-F006-067).

**For Milestone 3, found in Milestone 2 (needs the owner's decision before the screens are built):** (a) the Playground's customer picker needs the saved synthetic customers of a program; no approved operation lists them for the Test tier (a start request already accepts `saved_example_id`). (b) The seeded Platform Admin role holds `config.admin` and neither `call.test` nor `survey.read`, so the "Advanced testing" area of a test needs a person with two roles. (c) The routing picture of Survey Studio still labels the opening branch "Ended: customer declined"; the conversation flow of CP-04 shows "Ended: not a good time".

**Corrections recorded for Milestone 3 (owner, 2 Jan 2027; nothing built in M1):**
- Say **"Human assistance requested"**, not "Handed over to a person", wherever no transfer has occurred. This applies to the ending label in the summary, the Conversation flow picture and list, and the status vocabulary. The engine records a request (`end_reason = HUMAN_HANDOFF`, a recorded follow-up) and performs no transfer.
- **Distinguish customer unavailability from refusal.** "Not a good time" (`NOT_AVAILABLE`) must not be worded or coloured as a refusal; the Conversation flow picture in the mockups labels both early endings at the opening "Ended: customer declined", which is to be corrected to "Ended: not a good time" for the unavailability branch. The engine already records them differently.
- Keep the current question and the response controls accessible during long conversations (AC-F006-067).
- Preserve the standard Conversation flow tab (AC-F006-064) and the Harbour design system.
- Keep advanced technical functionality optional.

**Navigation:** one entry, "Conversation Playground", in the Authoring group, permission-filtered. One optional button, "Test conversation", on a survey in Survey Studio. No administration screen.

**Responsive:** full use at 1280 px and above; at 1024 px the progress panel stacks below the conversation; at 390 px the conversation and summary are usable and the advanced area is read-only.

**Screenshot plan (G-8):** every screen at 1280, 1440 and 1920 px, the standard screens also at 1024 and 390 px, including loading, empty, error and dialog states; captured by the browser suite and inspected by eye. The captures stored with this package are of static mockups, not of the application.

**Review from the seat of a Standards and Compliance user:** [journeys.md](../../06-ui-ux/mockups/cp-04/journeys.md).

## 7. Testing without a model
Unit, deterministic simulation, golden scenarios S-01..S-15, adversarial, snapshot compiler, mode equivalence, API and persistence, browser ([test-scenarios.md](../../05-features/F006-conversation-engine/test-scenarios.md)). Every test runs offline. 69 criteria, 69 scenarios, one to one ([traceability](CP-04-traceability.md)).

## 8. Dependencies
None added. No workflow engine, state-machine library, graph library, provider SDK or message queue.

## 9. Changes to existing documents
**Made on 2 Jan 2027 with the owner's decisions:** `08-delivery/roadmap.md`, `checkpoints/CP-04.md`, `SPIKE-01.md`, `CP-05.md`, `CP-08.md` (sequence and gates); `02-architecture/access-control-model.md` (description of `call.test` only); `06-ui-ux/navigation.md` and `screen-inventory.md` (the approved, not yet delivered, Playground); `CLAUDE.md` and `README.md` (status).

**Made with Milestone 1 (2 Jan 2027):** `02-architecture/conversation-engine.md` (pointer and tool list), `03-data/logical-data-model.md`, `03-data/event-catalogue.md` and `03-data/state-machines.md` (references to the CP-04 data model, the decided endings and the run end reason); as-built notes in the CP-04 architecture, compiler specification, data model and contracts.

**Made with Milestone 2 (2 Jan 2027):** `04-contracts/openapi.yaml` 0.5.0-proposed (eleven CP-04 operations, schemas, conflict response) and `04-contracts/README.md`; `conversation-context.v1` (terminal `ending`); as-built sections in the architecture, compiler, data-model and contracts documents; the preview corrections in configuration-authoring §5.6.

**Still to be made, each in the batch that implements it:**
| Document | Change | Batch |
|---|---|---|
| `04-contracts/openapi.yaml`, `04-contracts/README.md` | Merge the CP-04 operations (`x-checkpoint: CP-04`) and problem codes; register the new schemas | CP-04E |
| `06-ui-ux/design-system.md` | The four extensions (G-5) | CP-04F |
| `08-delivery/traceability-matrix.md` | F006 rows from CP-04-traceability.md | CP-04C onward, as criteria are executed |
| `07-decisions/index.md`, ADR-005, ADR-007 | Status after SPIKE-01 | CP-04H |

## 10. Owner actions now
1. Decide CP00-001 for implementation (remediation confirmed, or a new explicit exception).
2. Explicitly authorise Milestone 1 (CP-04B and CP-04C).
3. With that authorisation, confirm or decline the one named CP-03 alignment (decisions record §6 item 3).

## 11. Validation performed for this package (actual results)
Documentation checks only. No application test exists or was run.

| Check | How | Result (2 Jan 2027, after the amendments) |
|---|---|---|
| Proposed schemas are valid JSON Schema (2020-12) | `jsonschema` 4.26 in the backend's existing environment, from a throwaway script outside the repositories | Valid: snapshot, context, eight tool inputs, result envelope |
| Example snapshot, seven contexts, nine tool-call examples | Same script | **71 checks, 71 passed, 0 failed.** Includes the 58 checks of revision 0.1.0 and, new: every state has a unique opaque alias; no context contains a canonical state id, module code or question key; before verification no field label, condition, title or section name of an unreleased state is present; unreleased states carry only alias, type, stage, mandatory flag and transition kind and target; after release no gate, comparison or calculated-field condition is given |
| Example snapshot versus the **existing** graph compiler | Ran `modules/surveys/graph.compile_graph` (read-only, no database) on the `SFU_STANDARD` fixture and compared (1 Jan 2027; the states and transitions of the example are unchanged by the amendments, which added aliases only) | 37 graph nodes and 51 edges; same nodes, order, edges and mandatory flags, plus the documented derived pair |
| Sizes in the compiler specification §7 | Character counts of the regenerated example documents | As tabulated there. Token figures are estimates (characters ÷ 4) |
| Every criterion has a scenario; identifiers; links | Script over the package | Recorded in [CP-04-planning-review.md](../reviews/CP-04-planning-review.md) §6 |
| Mockups revision 2 | Rendered in Chromium with the frontend's existing Playwright; captures inspected by eye | Recorded in journeys.md and the planning review §6 |

**Not validated, stated plainly:** no engine, compiler, context builder or Playground exists, so no behaviour was executed; the expected results of S-01..S-15 were derived by reading the fixtures and the CP-03 rules; only one snapshot was written out by hand (real snapshots for every fixture are an M1 deliverable); no context was shown to any model; no performance figure exists; the mockups are static HTML, not the application, and were not tested for accessibility.

## 12. Risks, gaps and limitations
In [CP-04-planning-review.md](../reviews/CP-04-planning-review.md): risks R-1..R-14, gaps GAP-1..GAP-9, conflicts between existing documents C-1..C-10 with their resolution (also architecture §12).

## 13. Definition of done (CP-04)
1. Every AC-F006-001..069 demonstrated by a test that ran, with evidence; none reported from a plan.
2. `make check`, `pnpm check`, `pnpm e2e` exit 0; leak and metadata scans clean; zero CSP violations; axe serious/critical 0.
3. Migration round trip on the test schema; `alembic check` clean; development schema forward-only.
4. Contract merged and conformance tests passing.
5. Usability criteria AC-F006-053..057, 064 and 067 measured by the instrumented journeys.
6. UI/UX compliance section, screenshots inspected (G-7, G-8).
7. SPIKE-01 report approved and its consequences applied.
8. Proposed acceptance record written; the owner accepts. The agent never marks CP-04 accepted.
