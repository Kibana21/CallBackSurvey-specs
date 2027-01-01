# CP-03 implementation plan — Survey Studio, program setup and survey selection (F004, F005)

| Item | Value |
|---|---|
| Revision | 0.2.0, 1 Jan 2027 (CP-03A baseline finalisation). Revision 0.1.0 was reviewed by the owner on 1 Jan 2027 and approved in direction with amendments. |
| Status | **CP-03A baseline approved by the owner on 1 Jan 2027 with final refinements F-1..F-12 (decisions record §8). Milestone 1 (CP-03B, CP-03C) is authorised once CP00-001 is resolved; it has not started.** Original note: No application code, migration or test has been written or executed, and nothing has been staged or committed. CP-03B does not start without approval. |
| Prerequisites | CP-00 accepted with conditions; CP-01 and CP-02 accepted (local synthetic only) |
| Implementation gates | (1) Baseline approved 1 Jan 2027. (2) CP00-001: temporary CP-03-only exception granted 1 Jan 2027 (decisions record §8; risk in §11). Milestone 1 built on 1 Jan 2027 and accepted under the owner's instruction of the same day after targeted corrections ([evidence](../acceptance-evidence/CP-03/M1-evidence.md) §10). Milestone 2 built on 1 Jan 2027 and accepted under the owner's instruction of the same day after targeted corrections ([evidence](../acceptance-evidence/CP-03/M2-evidence.md) §11). Milestone 3 built on 1 Jan 2027 and accepted under the owner's instruction of the same day after targeted corrections ([evidence](../acceptance-evidence/CP-03/M3-evidence.md) §13). Milestone 4 (CP-03I) completed on 1 Jan 2027. **CP-03 was accepted by the owner on 1 Jan 2027 after the final closure items, as local synthetic functional acceptance only** ([record](../acceptance-evidence/CP-03/CP-03-acceptance.md)); the CP00-001 exception expired at that acceptance. |
| Baseline | [configuration-authoring.md](../../02-architecture/configuration-authoring.md) 0.2.0; ADR-006 and ADR-008 (accepted 1 Jan 2027); [cp03-data-model.md](../../03-data/cp03-data-model.md) 0.2.0; [openapi.yaml](../../04-contracts/openapi.yaml) 0.4.0-proposed; schemas in [survey-schemas/](../../04-contracts/survey-schemas/) and [program-schemas/](../../04-contracts/program-schemas/); [examples/cp03/](../../04-contracts/examples/cp03/); F004 [spec](../../05-features/F004-survey-studio/spec.md) / [AC](../../05-features/F004-survey-studio/acceptance-criteria.md) / [TC](../../05-features/F004-survey-studio/test-scenarios.md) and F005 [spec](../../05-features/F005-assignment-rules/spec.md) / [AC](../../05-features/F005-assignment-rules/acceptance-criteria.md) / [TC](../../05-features/F005-assignment-rules/test-scenarios.md) rev 0.3.0; [traceability-matrix.md](../traceability-matrix.md) and [CP-03-traceability.md](CP-03-traceability.md); [design-system.md](../../06-ui-ux/design-system.md) 0.3.0; [mockups](../../06-ui-ux/mockups/cp-03/) with [journeys.md](../../06-ui-ux/mockups/cp-03/journeys.md); [state-machines.md](../../03-data/state-machines.md) §7 |
| Not reopened | CP-00, CP-01 and CP-02 scope, decisions, contract behaviour, database setup, security controls and the Harbour design system |

## 1. Summary
CP-03 gives business and compliance users an authoring platform they can operate without developers, on top of a backend that keeps full control.

**Guiding principle (owner direction): simple by default, powerful when needed.** The backend holds the complete model: versioned schemas, a typed condition language, a compiled routing graph, content hashes, a maker-checker state machine. The interface shows none of that machinery. Authors work in business terms, start from sensible defaults and open advanced settings only when they need them.

- **Survey Studio** is the one workspace for survey authors: sections and questions, library modules inserted anywhere, conversation wording, customer-field use, evaluation guidance, preview, history, and three actions: Save draft, Preview, Submit for approval.
- **Module library** and **conversation styles** hold reusable building blocks with explicit versions and usage visibility. Publishing a new module version changes no published survey.
- **Survey selection** holds the deterministic rules that choose a survey for each case, written as sentences, with a simulator that explains its answer.
- **Approvals** is where checkers review evidence, approve, return, publish, and hold or withdraw a wrong survey.
- **Program setup** (customer fields, data protection labels, calculated fields such as a risk profile) is kept apart from everyday authoring. A payload change is configuration, never a database migration.
- **Cases** show why they received their survey; a supervisor can assign or reassign before the first call attempt.

CP-03 stores conversation and evaluation configuration; it executes none. No voice, telephony, AI provider call, prompt execution or evaluation engine. No Redis, TaskIQ, workers, Docker, CI/CD, new database objects outside the two existing schemas, new credentials, roles or runtime dependencies.

## 2. Carried constraints (must not regress)
- All 24 F001, 28 F002 and 16 F003 criteria and the existing gates stay green: `make check`, `pnpm check`, `pnpm e2e`, leak scans, design-system tests, zero CSP violations.
- **CP-02 contract behaviour is preserved.** Every CP-01 and CP-02 operation is unchanged apart from listed additive response values. Version-1 rule documents behave exactly as before, including accepting an allow-listed requested survey. Seeded CP-02 rows keep their ids, states and behaviour; the placeholder `PSV_STANDARD` v1 stays non-executable. No assignment, snapshot, case-event or audit row is rewritten.
- Database: `Call360_db`; schemas `callbacksurvey` and `callbacksurvey_test`; the single existing credential through `APP_DATABASE_URL`; migrations 0010–0012 only, forward-only in development, none executed before approval.
- Ports: API 8001, frontend 3000, synthetic issuer 8090. **Port 8000 stays free.**
- Synthetic and `test_only` only; the flag cannot be turned off. No real customer data. `GoogleLive/`, Gemini credentials and environment files are never read, moved or modified.
- Audit through `modules/audit/writer.py` in the business transaction, fail closed. Server-side authorisation within existing scopes on every operation.
- The agent does not stage, commit, push or perform remote operations.

## 3. Decisions
Recorded in [CP-03-owner-decisions.md](../reviews/CP-03-owner-decisions.md): what you decided on 1 Jan 2027 (§2), your amendments A-1..A-26 and where each is specified (§3), the final form of D3-01..D3-18 (§4), the compliance decisions that remain open (§5) and the questions still for you (§6).

## 4. Design summary

### 4.1 Backend (`src/callbacksurvey/`)
| Module | Responsibility |
|---|---|
| `modules/configuration` (extended) | **One lifecycle service for all five artefact types**: atomic submit (validate, freeze, evidence, review), approve, return, publish with supersession and publish checks, bundles, retire, hold, release, withdraw; authorship; content hashes; history; structural differences; program authoring and compatibility report |
| `modules/conditions` (new) | The condition language: parsing, type checking against the fields available, three-valued evaluation with exact decimals, explanation building, overlap analysis. Pure functions. |
| `modules/surveys` (new) | Modules, conversation profiles, surveys; pin resolution; input-contract derivation; graph compiler; **one validation pipeline** shared by on-demand validation and submit; preview walker; where-used |
| `modules/assignment` (new) | Rule sets (versions 1 and 2), deterministic evaluation, decisions (summary and protected detail), test scenarios, simulator, assign/reassign/re-evaluate, pinned-version status check. Takes over `resolve_assignment`; `intake` and `cases` call its service. |

Shared implementation, as you asked: the per-type API routes are thin registrations over one lifecycle handler factory, one validation pipeline and one history/differences service. Adding an artefact type later means a table, a schema and a registration, not new lifecycle code.

Rules of construction: no `eval`, template engine or author-supplied regular expressions beyond the bounded program-field `pattern`; every document validated against its JSON Schema and then semantically; nothing program-specific in `src/`.

### 4.2 Data model
[cp03-data-model.md](../../03-data/cp03-data-model.md): ten new tables and additive columns on five CP-02 tables in migrations 0010–0012. The one change to existing database objects is replacing the three version-guard trigger functions (Rejected and Withdrawn states; no return to Draft). After those migrations, every program, field, module, question, rule and survey change is rows only.

### 4.3 Contract
`openapi.yaml` 0.4.0-proposed adds the CP-03 operations, each with `x-checkpoint: CP-03` and a permission from the existing catalogue. The inventory, the simplifications made and the validation results are in §10 and in [04-contracts/README.md](../../04-contracts/README.md). Per-type operations are kept where they are what gives each operation an exact permission; the standalone freeze operations were removed because Submit is atomic.

### 4.4 Frontend (`CallBackSurvey-frontend`)
Routes are organised by workspace. Reads in server components; mutations through `/bff/*` handlers with the existing Origin and CSRF guard; client components with React state only; explicit save with an unsaved-changes guard and the optimistic-lock conflict flow.

| Workspace | Routes | Permission |
|---|---|---|
| Survey Studio | `/studio` (surveys; tab: conversation styles); `/studio/surveys/[id]` (tabs Questions, Conversation, Customer fields, Evaluation, Routing picture, Preview, History); `/studio/styles/[id]` | `survey.read` (+ `survey.edit`, `profile.edit`) |
| Module library | `/library`, `/library/[id]` | `survey.read` (+ `survey.edit`) |
| Survey selection | `/selection` (programs), `/selection/[programId]` (rules, scenarios), `/selection/[programId]/simulator` | `program.read` (+ `assignment.edit`, `assignment.simulate`) |
| Approvals | `/approvals`, `/approvals/[reviewId]` (review, publish, hold, withdraw, affected cases) | `survey.read` (+ `survey.approve`, `survey.activate`) |
| Program setup | `/setup/programs`, `/setup/programs/[id]` (tabs Overview, Customer fields, Calculated fields, History) | `program.read` (+ `program.edit`) |
| Cases (extended) | `/cases/[id]`: Why this survey, assign and reassign dialogs, hold banner | `case.read` (+ `case.read_context`, `case.reassign`) |

A draft always opens at its latest version; version numbers are in History, not in the address the author works from.

## 5. UI/UX (G-9 section)
- **Design system:** [design-system.md](../../06-ui-ux/design-system.md) revision 0.3.0 (Harbour; tokens, palette, typography and shell unchanged from the approved 0.2.0). §7 Governance applies, plus the simplicity rules in §4.2 and VAC-11.
- **Mockups:** [06-ui-ux/mockups/cp-03/index.html](../../06-ui-ux/mockups/cp-03/index.html), organised by your nine journeys, with screenshots and [journeys.md](../../06-ui-ux/mockups/cp-03/journeys.md) (screens visited, required actions, mandatory configuration, defaults, hidden advanced options). They are static review material; the mockup navigator and reviewer annotations are never part of the application.
- **Journeys the mockups and the automated tests cover:** J1 simple five-question survey from scratch; J2 survey from reusable modules; J3 conditional question; J4 answer-specific routing; J5 greeting, conclusion and evaluation instructions; J6 complete preview; J7 submit, review, approve, publish; J8 configure and simulate survey selection; J9 why a case received its survey.
- **Shared components reused:** `AppShell`, `PageHeader`, `Card`, `SectionLabel`, `DetailList`, `TableCard` with cursor paging, `LinkTabs`, `Field` and `.control`, `StatusPill`, `Tag`, `Callout`, `EmptyState`, `Skeleton`, `Button`, `DropdownMenu`, `Tooltip`, the CP-02 schema-generated form and context viewer.
- **Design-system extensions (G-5):** listed with their rules in design-system §4.1: `ui/dialog`, lifecycle status vocabulary, `ui/disclosure-group`, `ui/condition-builder`, `ui/field-picker` and `ui/token-input`, `ui/section-list` with reorder controls, `ui/validation-summary`, `ui/rule-trace`, `ui/diff-view`, `ui/graph-canvas`, `ui/split-pane`, `ui/toggle`, `ui/conversation-preview`. Approved in principle, subject to your review of the revised mockups. No new tokens, theme or library.
- **Navigation:** [navigation.md](../../06-ui-ux/navigation.md) revision 0.3.0: Operations · Authoring (Survey Studio, Module library, Survey selection) · Review (Approvals) · Program setup · Administration. Entries appear when their milestone delivers them and only for permitted users; navigation-gating tests extended.
- **Validation tests (G-6):** design-system tests extended for every new component and for VAC-11 (denied-terms scan, collapsed-by-default checks); never weakened. CSP console assertion on every new route.
- **Screenshot plan (G-8):** `e2e/screens.spec.ts` gains every CP-03 screen at 1280, 1440 and 1920 px; the primary screens (Studio questions, question editor, preview, survey selection, simulator, approval review, case panel) also at 1024 and 390 px; plus loading, empty, error, forbidden, validation and dialog states. Inspected by eye before each milestone is reported.
- **Responsive position:** full editing from 1280 px; side panel stacks at 1024 px; at 390 px editors are read-only with a notice while lists, history, approvals, simulator results and the case panel stay usable.
- **Carried limitations:** local organisation logo; Next.js built-in 500 document.

## 6. Milestones and batches
Four demonstrable milestones. Inside each, the backend batch lands first and its frontend follows immediately, so you review working features progressively rather than at the end. Each milestone ends with green local gates, inspected screenshots, an evidence note and a walkthrough you can perform yourself on the synthetic stack.

| Milestone | Batch | Content | You can try at the end |
|---|---|---|---|
| — | **CP-03A** Baseline (documents and mockups) | **Done**, this revision | Review and approve |
| **M1 — Program setup and governance** | CP-03B backend | Migration 0010. Lifecycle service (atomic submit, approve, return, publish, bundle, retire), authorship, reviews and evidence, history and differences. Program authoring, customer-field validation, compatibility report. Rule sets editable in their version-1 form (permitted surveys and default) so that the program bundle is real from the start. | |
| | CP-03C frontend | Shared dialog, status vocabulary, disclosure group, validation summary, differences view. Navigation groups. Program setup (overview, customer fields). Approvals inbox, review, publish. Version history. | Add a customer field to a synthetic program, submit, approve as a different user, publish; send an intake request using the new field. No migration. |
| **M2 — Module library, conversation styles and Survey Studio** | CP-03D backend | Condition engine. Migration 0011. Modules and conversation profiles with lifecycle and where-used. Calculated fields evaluated at intake. | |
| | CP-03E backend | Survey composition, pin resolution, input contracts, graph compiler, validation pipeline, preview, survey publish checks. Synthetic seed for both programs. | |
| | CP-03F frontend | Condition builder, field picker, section list, routing picture, conversation preview. Module library. Conversation styles. Survey Studio with all tabs. Calculated fields tab in Program setup. (Library and styles are shown as soon as CP-03D lands; the Studio after CP-03E.) | Journeys J1–J7 for the insurance and the service follow-up surveys. |
| **M3 — Survey selection, simulator, approvals and case assignment** | CP-03G backend | Migration 0012. Rule sets version 2, evaluation and decisions at intake, required test scenarios, simulator, rule-set and bundle publish checks, assign, reassign, re-evaluate pending, hold, release, withdraw, affected cases, pinned-version status check. | |
| | CP-03H frontend | Survey selection rules and scenarios; simulator; approvals for rule sets and bundles; hold and withdraw with affected cases; case Why this survey; assign and reassign dialogs. | Journeys J8–J9; hold a survey and see affected cases; reassign a case before its first attempt. |
| **M4 — Integration, regression and acceptance evidence** | CP-03I | Contract conformance extended to CP-03 operations and all examples; nine journey tests with action counts; denied-terms scan; accessibility; leak-scan extension (configuration, decisions, audit, logs); performance run; full CP-01 and CP-02 regression; screenshot review; proposed acceptance record in `08-delivery/acceptance-evidence/CP-03/`; CP-04 handover including the hold-check gate. | Full acceptance walkthrough. |

Dependencies that shape the order: approvals are needed by everything, so they arrive in M1; the condition engine is needed by calculated fields, surveys and rules, so it opens M2; selection rules need published executable surveys, so M3 follows M2. Assignment rules stay in CP-03.

## 7. Traceability
Forty-three functional requirements: FR-PRG-001..005, FR-SUR-001..013, FR-CNV-001..004, FR-UX-001..004, FR-GOV-001..005 (F004) and FR-ASN-001..012 (F005). The merged rows are in [traceability-matrix.md](../traceability-matrix.md); the coverage check, the mapping of the CP-03 gate, your direction and the nine journeys to criteria, and the actual criterion and scenario counts are in [CP-03-traceability.md](CP-03-traceability.md).

## 8. Dependencies
Backend runtime: none added. Frontend: none added. No new tools. (An OpenAPI 3.1 meta-validator is still not installed; adding one would need your approval.)

## 9. Owner actions
| # | Action | When |
|---|---|---|
| O-1 | Review the revised mockups and journeys | Now |
| O-2 | Approve the CP-03A baseline, or send changes | Gate for CP-03B |
| O-3 | Decide CP00-001 | Gate for CP-03B (separate decision) |
| O-4 | Answer Q-4..Q-8 in the decisions record, or accept the recommendations | With O-2 |
| O-5 | Stop local services on 3000/8001/8090 when the agent runs `pnpm e2e` | During implementation |

No environment-file change is needed for CP-03.

## 10. Validation performed for this baseline
Only what was actually run is listed.

| Check | Result |
|---|---|
| Contract structure (in-house script, backend virtual environment) | `openapi.yaml` 0.4.0-proposed parses; 124 operations on 108 paths (97 for CP-03); all 195 distinct references resolve; operation ids unique; every CP-03 operation has `x-checkpoint: CP-03` and permissions from the existing catalogue; 104 new schemas closed and referenced. No errors. |
| CP-01/CP-02 contract regression against the committed contract | All 27 existing operations identical as objects; no path removed. Existing components changed: `AssignmentReason` (six added values), `CaseAssignment.basis` (two added values), the `Conflict` response description, and the version text. All additive. |
| Backend suites that read the specs | `pytest tests/contract tests/unit -q` in `CallBackSurvey-backend`: **177 passed**. No migration run, no environment file touched. |
| JSON Schemas | 17 schema files pass the Draft 2020-12 meta-check. The three existing program schemas still validate against meta-schema 1.1. |
| Examples | 16 CP-03 examples (both programs) validate, including scenario inputs against their program schemas; all 23 CP-02 examples still validate against the merged contract and both event schemas; 15 deliberately invalid documents are rejected. |
| Criteria coverage (script over the spec, criteria and scenario files) | 43 of 43 requirements have at least two criteria; 121 of 121 criteria cite a requirement and have a test scenario (F004: 80, F005: 41). |
| Mockups | 128 browser captures (38 journey and reference steps at 1440, 1280 and 1920 px; seven primary screens also at 1024 and 390 px). No horizontal overflow or console errors on any capture. |

**Limitations, stated plainly:**
- No OpenAPI 3.1 meta-validator is installed; contract structure is checked by the project's own script.
- The backend integration suite and every frontend command were **not** run. The frontend's generated API types will change (additively) the next time `pnpm check` runs against this contract.
- Scenario expected results in the examples are authored, not executed: no evaluator exists yet.
- Criteria and scenarios are planned, not executed.
- Mockups: 31 of 36 distinct screens were inspected by eye at 1440 px during production, and three more (simple question editor, approvals inbox, case "Why this survey") afterwards. Not individually inspected at 1440 px: the Studio home without its dialog, the choice-question step, and the programs, modules and styles lists and the case hold banner. At 1280, 1920, 1024 and 390 px only a sample was inspected by eye (composer and review at 1024; question editor and survey selection at 390; routing editor at 1280; simulator at 1920); the rest were checked for overflow by script only.
- Journey action counts are read from the mockup design, not measured in an application.
- `CP-03-traceability.md` was generated before three late clarifications; its requirement-to-criterion mapping is unaffected.

## 11. Risks, limitations and open points
| Item | Note |
|---|---|
| Size | CP-03 is larger than CP-02. The milestones are independently reviewable; M2 is the largest. |
| Simplicity versus capability | Hiding the model puts more weight on defaults and on plain-language validation messages. The simplicity criteria and journey tests measure required actions and visible terminology, not whether real users find it easy. A short hands-on session with a maker and a checker after M2 would tell you more than any automated count. |
| Static approval only | Nothing authored in CP-03 has been spoken by a model. Evidence is static until CP-04 and CP-07. |
| Engine fit | The compiled graph and profile content anticipate an engine that SPIKE-01 has not yet informed. Changes arrive as schema revisions; CP-03 surveys are synthetic. |
| Hold enforcement | CP-03 prevents new assignments and identifies affected cases. Preventing call execution is a CP-05/CP-08 gate, recorded but not yet real. |
| Inference from decisions | Stored decisions contain no values, but a rule name or survey code can suggest case attributes; condition-level detail is protected. Revisit with the real-data decisions (OD-008). |
| Validation completeness | Reachability and mandatory coverage are exact for forward-only graphs; overlap and "may be missing" analysis is exact for simple comparisons and conservative otherwise. |
| Trigger change | The CP-02 guard functions are replaced; covered by extended trigger tests and a pre-flight assertion. |
| Shared credential | Can bypass immutability triggers (ADR-016): tamper resistance only. |
| Concurrency | One draft per artefact with optimistic locking; no live co-editing. |
| Compliance | All wording is placeholder. No CP-03 approval implies production readiness. |
| **CP00-001 exception** | The prototype Google credential is unremediated. The owner granted a temporary exception on 1 Jan 2027 limited to isolated, local, synthetic CP-03 development. It is not remediation or security approval, permits no provider calls, real data or telephony, expires at CP-03 acceptance and must be re-decided before SPIKE-01, CP-04 or any later checkpoint. Risk while it stands: a live credential remains on the development machine outside the project's control. |

### Open points for your review
**Interface**
1. **Navigation grouping.** The mockups group Survey selection with Survey Studio and Module library under Authoring, and put Approvals under Review, because single-entry groups looked sparse. [navigation.md](../../06-ui-ux/navigation.md) follows the mockups. Say if you want Survey selection as its own group.
2. **Case status on operations screens** still shows the CP-02 codes (READY, PENDING_ASSIGNMENT), as the accepted case page does. The no-internal-codes rule was applied to author-facing screens only. Say if it should extend to operations screens (a change to accepted CP-02 screens).
3. **Not drawn:** Program setup overview, the module "where used" and history tabs as separate views, and the picker shown after choosing "start from an existing survey". They reuse drawn patterns.
4. **Wide and narrow screens.** At 1920 px content stretches to full width in the mockup; the application applies the existing page maximum width. At 390 px editing screens carry a read-only notice but the mockup still draws the controls as editable.
5. **Two places where the mockup is simpler than the rules:** a survey whose style does not require verification needs a checker-acknowledged warning at submit (journey 1 does not show it), and choosing "leave the case waiting for review" as the fallback is a warning. Both will be shown in the submit dialog.
6. **Sharing of customer fields with the assistant** is set per survey by the survey author (within what the field's data protection label allows), not in Program setup. Confirm that is what you want.

**Contract and design**
7. The approvals inbox is readable with `survey.read`; program and rule-set items additionally need `program.read`.
8. Listing the cases affected by a hold needs `case.read` only; opening the survey version needs `survey.read`.
9. Placing a hold needs no version check (the version row does not change); two simultaneous holds resolve as `HOLD_EXISTS`.
10. "Re-evaluate pending cases" is a synchronous bounded batch (up to 100 cases per call) because no workers are deployed.
11. Draft documents are limited to 512 KiB each (assumed).
12. Numeric comparison on amounts needs the decimal annotation, which the seeded program version 2 lacks; the examples use an example version 3 schema. Creating that version is part of CP-03 seed work.
13. Journey tests store their first measured action count as the baseline, because the design fixes numbers only for the Yes/No question, module insertion and the case panel.
14. Performance figures (D3-17) and the business-requirement mapping for the conversation and simplicity requirements are proposals awaiting your confirmation.

## 12. Definition of done (CP-03)
- Every batch is in scope with no extras, and every mapped criterion is demonstrated by a test that passes locally.
- `make check`, `pnpm check` and `pnpm e2e` exit 0; migration round-trip on `callbacksurvey_test` passes; `alembic check` shows no drift; leak scans are clean.
- Implementation equals the approved contract and schemas; CP-01 and CP-02 behaviour is unchanged.
- The simplicity criteria pass, including the nine journeys and the denied-terms scan.
- UI/UX definition of done (G-7): VAC-01..VAC-11, design-system tests, zero CSP violations, axe serious/critical = 0, G-8 screenshots inspected, and a "UI/UX compliance" section in the acceptance record.
- Evidence is recorded in `08-delivery/acceptance-evidence/CP-03/`.
- The owner accepts. The agent never marks CP-03 accepted.

## 13. Changes to this plan recorded during delivery (owner decisions, 1 Jan 2027)

- **Calculated fields at intake** moved from CP-03D to the first part of CP-03G, where `assignment_decisions` exists to hold their values (owner decision at the close of Milestone 2). Delivered in Milestone 3.
- **Milestone 3 scope clarified:** one case has one assigned survey version; a survey may contain several independently applicable modules; survey selection and conversation applicability are separate engines (configuration-authoring.md §14). Several independent surveys per customer or per call are not built and are recorded only as a possible future extension.
- **Simulator and case panel** also show which sections of the selected survey are expected to apply, from intake information only.
- **Rate limiting** is unchanged and configurable; avoidable calls were reduced and a plain wait message added. Full performance work stays in Milestone 4 (CP-03I).
- **Retire** has a business-facing action; unused shells leave everyday lists without being deleted.
- **Migration 0012** adds one thing beyond the table in cp03-data-model §5: a unique index so an assignment can be replaced at most once (cp03-data-model §8).
- Open points 7 to 10 of §11 are implemented as written there (approvals readable with `survey.read`; affected cases need `case.read`; a hold needs no version check and a second hold is refused with `HOLD_EXISTS`; "Re-evaluate pending cases" is a synchronous batch of at most 100).
- **Milestone 3 closure and Milestone 4 (owner instruction, 1 Jan 2027; decisions record §10).** Test examples carry their author's own expected result; what the rules select is reported apart from whether that survey can be used now; publication checks reconciled with F-12; survey pick-lists restricted to surveys that fit; repeating groups editable in the simulator; verification retries shown in the preview; the synthetic survey variants corrected through the lifecycle so that no rule order leaves out a needed module; fixture loaders never replace user-authored configuration. No migration, dependency, infrastructure or design-system change. Contract changes are additive (04-contracts/README.md).
