# CP-03 — proposed acceptance record (Survey authoring and assignment; F004, F005)

Checkpoint: CP-03 · Date: 1 Jan 2027 · Prepared by: implementation agent · **Status when written: PROPOSED.** **Outcome: accepted by the owner on 1 Jan 2027 after the final closure items — see [CP-03-acceptance.md](CP-03-acceptance.md).** This record is kept as the evidence it was; the closure changed two of its statements (§11: optional Yes/No values and the missing scenario rows are resolved) and the test counts (now in the acceptance record).

Specs revision: working tree on `634761a` (uncommitted changes listed in §13). Backend: working tree on `2aca833`. Frontend: working tree on `0723a13`. Nothing was staged, committed or pushed.

**What this record is and is not.** CP-03 delivers authoring, validation, governance and survey selection on synthetic data, locally. It does **not** deliver conversation execution, any AI-provider integration, voice, telephony or calls to real customers, and it is not production-ready. Every approval recorded inside the application is an approval of synthetic, test-only configuration on static evidence; none is a production or compliance approval (§12).

Milestone records: [M1](M1-evidence.md) (accepted), [M2](M2-evidence.md) (accepted), [M3](M3-evidence.md) (accepted under the owner's instruction of 1 Jan 2027, §13 there). This record covers Milestone 4 (CP-03I) and the checkpoint as a whole.

## 1. Final delivered functionality

| Area | What works in the application |
|---|---|
| Program setup | Customer fields (types, groups, repeating groups, order, data-protection labels, sharing limits), calculated fields as decision tables, versioned and approved; a payload change is configuration, never a migration |
| Module library and conversation styles | Reusable question modules and styles with explicit versions, where-used, and no effect on published surveys when a new version is published |
| Survey Studio | One workspace: sections and questions, library modules, conversation wording, customer-field sharing, evaluation guidance, generated routing picture, preview (including early endings and verification retries), history; Save draft, Preview, Submit for approval |
| Governance | One lifecycle for five artefact types: atomic submit, maker-checker with separation of duties, release evidence, publish, retire, hold, release, withdraw; append-only history and audit |
| Survey selection | Rules as sentences, order is priority, "if information is missing", "Otherwise", test examples with the author's own expected result, checks, simulator with every rule explained |
| Case assignment | Selection at intake with a stored decision; "Why this survey"; protected condition detail; supervisor assign and reassign before any call attempt; bulk re-check; pinned versions never changed by publishing |
| Two synthetic programs | Insurance post-sale verification and a non-insurance service follow-up, with no program-specific code |

Changed in Milestone 4: test examples with independent expected results; what the rules select reported apart from availability; publication checks reconciled with F-12; pick-lists restricted to surveys that fit; repeating groups in the simulator; verification retries in the preview; synthetic survey variants corrected; a fixture-loader safeguard; one rate-limit rounding defect fixed. No migration, no new dependency, no new infrastructure.

## 2. Owner decisions and approved deviations

All decisions are in [CP-03-owner-decisions.md](../../reviews/CP-03-owner-decisions.md): §2–§4 (baseline), §8 (F-1..F-12), §9 (Milestone 2 closure), §10 (Milestone 3 closure and Milestone 4, M4-1..M4-20). Deviations accepted by the owner and still in force:

| Deviation | Accepted in |
|---|---|
| Display names use a safe fallback; no stored names or directory | M4-2 |
| An empty rule set needs no test example; possible overlaps need none | M4-5 |
| A hold does not affect whether a test example passes | M4-6 |
| A deliberately listed survey that is not executable yet is a warning, not an error | F-12, M4-7 |
| Expected sections are shown in simulations; protected on real cases | M4-10 |
| Cases from before decisions were stored have no decision | M4-11 |
| `ui/toggle`, `ui/graph-canvas`, `ui/split-pane`, `ui/field-picker`, `ui/token-input`, `ui/conversation-preview` were not built as separate components | M2-evidence §4, M3-evidence §10 |
| Browser tests run in stages; the keyboard-only journey runs in the paced configuration | M3-evidence §10; this record §5 |

Reconciliations made in Milestone 4 that change criterion text (nothing relaxed): AC-F005-004 (depth and size defects are `ASN-003`, as `condition.v1` states), AC-F005-012 and AC-F005-015 (with F-12), new AC-F005-044..050 and AC-F004-099.

## 3. Criterion-by-criterion traceability

The full mapping is in [CP-03-traceability.md](../../plans/CP-03-traceability.md): §9–§10 (Milestones 1 and 2), §11 (Milestone 3), §12 (Milestone 4, with the test for every criterion that was open). Totals: F004 99 criteria, F005 50 criteria. Every criterion in §12 has a test that ran and passed in the runs of §5. Criteria that say "each type" were run for all five artefact types.

Acceptance gate of [CP-03.md](../../checkpoints/CP-03.md):

| Gate | Evidence |
|---|---|
| Reusable blocks, typed variables and routing validated | M2-evidence §2; backend suite |
| Frozen staging, distinct maker and checker, activation preserves prior assignment | M1-evidence §4, M2-evidence §2; `test_new_rules_change_no_existing_case…` |
| Simulator shows rule trace and unresolved or conflict | M3-evidence §3; `e2e/m3` |
| Simplicity criteria and nine journeys | §7 below |
| Hold and withdrawal without content change; affected cases; status check for CP-05/CP-08 | M3-evidence §3; `pinned_status`, `may_start_call` |
| Both programs end to end with no migration | M3-evidence §2; `test_m3_closure.py` |
| UI/UX compliance (G-7) | §8 below |

## 4. Defects found in Milestone 4 and fixed

| Found by | Defect | Fix |
|---|---|---|
| Review of the synthetic variants (owner instruction §4) | An investment-linked remote sale that was also High risk received a survey without the investment-linked and enhanced sections; an investment-linked face-to-face sale with a Standard profile received no investment-linked section | Fixture corrections as new versions through the lifecycle |
| Same review | "Value can go down" asked twice of investment-linked customers | General question limited to participating plans (module version 2) |
| New test | A malformed survey code appeared in the new pick-list data | Filtered; it is reported by `ASN-001` |
| Browser journey | With "Allow external systems to choose a survey" on, the required refused-request example could not be written in the interface, so such a rule set could never be submitted | The example dialog can name the survey a sending system asked for |
| Wait-screen run | The wait reported by the rate limiter was rounded down; "Try again" at the end of the countdown could be refused again | Rounded up; unit test over fractional seconds |
| Looking at screenshots | The "Should give" list was cut to "Post-sale ver…"; the table was wider than its column and clipped "Remove" | Table moved to full page width |
| Looking at screenshots | Rider fields cramped in the simulator's side panel | Compact single-column layout in the shared entry form |
| Looking at screenshots | The seeded placeholder survey was offered under "Also allow" | Not offered unless already listed |
| Looking at screenshots | Screen 248 was captured while loading | Screenshot step waits for the page |

Test-side mistakes on the way (selectors, a closed panel, a 10-second idle session ending the keyboard journey) were corrected in the tests; none was resolved by weakening an assertion.

## 5. Actual final test results (final code, 1 Jan 2027)

Only what was run. All on the local machine, synthetic data, test schema `callbacksurvey_test`.

| Gate | Command | Result |
|---|---|---|
| Backend quality gate: lint, format, strict types, dependency allow-list, secret scan, vulnerability audit, all tests (unit, integration, contract conformance of every CP-01/02/03 operation and example, process, migration round-trip and drift check), log and response leak scan | `make check` in `CallBackSurvey-backend` | **exit 0; 634 passed**; leak scan ok (1,789 log lines, 1,651 responses, 12,201 audit rows). 77 more tests than at Milestone 3 (557) |
| Frontend quality gate: API types regenerated from the contract, lint, format, types, unit and component tests, dependency allow-list, audit, secret scan | `pnpm check` in `CallBackSurvey-frontend` | **exit 0; 176 passed** (21 files) |
| Complete browser suite (production build, own API and issuer, test schema): CP-01, CP-02, Milestones 1–3 and the Milestone 4 journeys, including the case panel whose wording changed at the end of Milestone 3 | `pnpm e2e` | **exit 0; 64 passed**; zero CSP violations; no serious or critical accessibility finding; leak scan ok (2,645 API log lines, 10,655 browser responses, 6 secret values checked). Run after the last frontend change |
| Human-paced journey and keyboard-only rule authoring, normal limit and ordinary session lengths | `E2E_RATE_LIMIT=300 pnpm e2e human-paced keyboard` | **exit 0; 2 passed**. 113 service requests in 48 s, none refused; keyboard journey: 0 pointer events |
| Wait screen at the limit | `E2E_RATE_LIMIT=8 pnpm e2e wait-screen` | **exit 0; 1 passed** (one refusal, then success after the countdown) |
| Performance | `make perf-cp03`, `make perf-intake` | exit 0; §6 |

Order of the final runs: backend gate, frontend gate, browser suite, paced runs, performance; then two small frontend changes from the visual review (a list filter and a screenshot wait), after which the frontend gate and the complete browser suite were run again with the results above. The backend was not changed after its final `make check`. The paced runs and the performance run were not repeated after those two frontend changes.

One run failed and was repeated after a fix, stated plainly: the wait-screen run failed once at its last step because of the rounding defect in §4; it passes since the fix.

## 6. Performance (AC-F004-052, AC-F005-029)

Local engineering targets on one development machine (Apple M4 Max, 16 cores, 64 GB; Python 3.12.12; PostgreSQL 15.12; uvicorn single process, loopback). **Not production SLAs and not evidence of voice-call concurrency.** Report: `CallBackSurvey-backend/.local/perf-cp03.json`.

| Workload | p50 | p95 | p99 | Target (p95) | Other |
|---|---|---|---|---|---|
| Survey validation: 12 sections, 120 steps, 40 with conditions, 30 routes; 200 runs through the API, one caller | 43.3 ms | **46.4 ms** | 62.5 ms | ≤ 1,000 ms: met | 22.8 per second |
| Freeze (Submit): 20 runs, recorded separately | 94.8 ms | 106.5 ms | 116.2 ms | none set | validation, pin resolution, graph, hashing, evidence, review, audit in one transaction |
| Rule evaluation: 50 rules × 10 comparisons, 10,000 in-process evaluations including the calculated field | 0.68 ms | **1.24 ms** | 1.29 ms | ≤ 20 ms: met | max 22.1 ms (one outlier); 0 incorrect results |
| Intake: 10 concurrent callers, 1,000 requests, the 50-rule set published for the insurance program; both programs | 74.8 ms | **103.4 ms** | 122.6 ms | ≤ 500 ms: met | 125.4 per second; 0 errors; **1,000 of 1,000 cases read back and correct** |
| CP-02 workload unchanged (no CP-03 fixtures), for comparison | 59.4 ms | 78.6 ms | 96.3 ms | ≤ 500 ms | intake; case read p95 50.4 ms |

Conditions: the per-person rate limit is raised for the measuring process only, because one synthetic source sends all requests in a few seconds; the application default (300 per minute) is unchanged, and these figures are processing times, not what one caller is permitted to send. No result cache; warm-up excluded as listed in the report. Intake is slower than in CP-02 (p95 52 ms then) because it now evaluates calculated fields and rules and stores a decision. No target was missed, so nothing was optimised.

## 7. Usability: nine journeys

Measured by the browser suite (`.local/m2-journeys.json`, `.local/m3-journeys.json`). Targets are the approved mockup counts.

| Journey | Target | Measured | Note |
|---|---|---|---|
| J1 five-question survey | 29 | 26 | as Milestone 2 |
| J2 survey from modules | 2 per module + setup | 14 | as Milestone 2 |
| J3 conditional question | 6 | 6 | |
| J4 answer-specific routing | 5 | 5 | |
| J5 greeting, conclusion, evaluation | 5 | 5 | |
| J6 preview | 2 | 1 | |
| J7 submit, review, approve, publish | author 3–4, approver 7 | 4, 7 | |
| J8 one rule with one condition | 6 | 6 | |
| J8 one test example | 3 (name, customer, expected result) | **3** | Changed workflow: the author chooses the expected result. Opening and confirming the dialog are 2 further presses, which the mockup does not count. "Suggest from the rules" is optional (+1) |
| J8 simulate a saved example | 2 | 2 | |
| J9 understand why | 1 | 1 | |
| J9 condition detail / re-check / choose a survey | +1 / 3 / 5 | 1 / 3 / 5 | |

Also run: the rule-authoring journey by keyboard only (AC-F005-026). These measure actions and vocabulary, not whether real business users find the screens easy; no user session was held.

## 8. Design-system compliance and screenshot review

- Harbour only: existing tokens, shell and shared components; no new theme, colour, font or library; design-system tests pass unweakened. Extensions recorded under G-5 in design-system.md §4.1 (compact layout of the schema form; repeating groups in the customer form; wording and layout of the selection screens).
- Business labels are used; technical codes stay under "Technical details" or as small reference codes. The denied-terms scan covers every selection, simulator and case screen visited.
- 322 captures of 145 screens and states, regenerated by the final browser run, in `CallBackSurvey-frontend/.local/screenshots/`.

**Inspected by eye in Milestone 4:**

| What | How |
|---|---|
| New and changed screens 261–271, 262 and 264 again after the layout fix, 266, 269 at 390 px, 271 | Opened individually at full size |
| The Milestone 3 screens not individually opened before (200, 203, 205–210, 212–214, 220, 222–229, 240–246, 248, 250, 253–257, 259, and dialogs 111 and 152), plus 263, 265, 267, 268, 270 | Contact sheets of three screens at 1440 px; text legible |
| Every CP-03 screen at 1280 and 1920 px (80 captures) | Contact sheets of six; layout only, text too small to read |
| Every CP-03 screen at 1024 and 390 px (66 captures) | Contact sheets of eight; 390 px legible, 1024 px layout only |
| The two regenerated mockup captures (`J05-1`, `J06-1`) | `J06-1` opened at 1440; all eight files checked by script for the old wording, overflow and console errors |

Not done: the 1280, 1920 and 1024 px captures were not read at full size, so small text defects at those widths could have been missed. Screen 248 was re-captured by the final run after its fix and opened at full size: it shows the review page with the hold banner. Observations left as they are: at 390 px wide tables scroll sideways inside their card (for example the test examples show the name column first); the simulator's rule trace words a repeating-group condition as "Riders matches"; the read-only rules page still shows the "needed before you can submit" note.

Accessibility: axe reports no serious or critical finding on any screen visited; the rule builder, reorder, "Otherwise", the example dialog and Submit are operable by keyboard alone; loading, empty, error, forbidden and rate-limit states are unchanged and covered by the existing component and browser tests.

## 9. Migration and database status

| Schema | Head | How verified |
|---|---|---|
| `callbacksurvey_test` | 0012 | Round-trip and drift check inside `make check` |
| `callbacksurvey` (development) | 0012 | `alembic current`; forward only; **no migration was added in Milestone 4** |

One database (`Call360_db`), the two existing schemas, the one existing credential; no database object, role or credential was created. `.env.local` files are unchanged (both last modified 1 Jan 07:31, before this work).

Development data, read back after loading the corrected fixtures with `callbacksurvey seed synthetic` (5 corrected fixtures published as new versions; 0 drafts set aside; no conflict): insurance program versions 1 and 2 replaced, **version 3 archived and still containing the spouse-name field**, version 4 live; the corrected surveys and module live as new versions with the earlier ones replaced; 5 cases, 5 assignments and 1 decision as before (four cases predate stored decisions and show that).

## 10. Security and privacy validation

Local tests only; **no production-security approval is implied.**

| Check | Result |
|---|---|
| Authorisation and scope on every CP-03 operation; persona matrices; separation of duties at decision time | Pass (backend suite) |
| Protected explanations: summary with case access; condition detail, calculated values and expected sections only with context access, each view audited; nothing for the sending system | Pass (`test_protected_explanations_stay_protected`) |
| No customer value in decisions, case events, outbox, audit or logs | Pass (sentinel scans; suite-wide leak scan) |
| Secret scans (detect-secrets; frontend secret scan), dependency audits, forbidden-package allow-list (no AI, telephony, Redis or TaskIQ package) | Pass |
| Browser: strict CSP with zero violations; session cookie and CSRF tests; response leak scan | Pass |
| Contract: CP-01 and CP-02 operations unchanged; Milestone 4 changes additive | Pass (conformance tests) |

Reviewed, no change made: a rule name, survey name or "selected by rule n" is operational data visible with case access and can suggest something about a customer (for example "High risk profile"). This is the residual inference recorded in configuration-authoring §6.5 and is an owner decision before real data (OD-008).

Not accessed: `GoogleLive/` and the Gemini credential files. No AI-provider call, no real customer data, no telephone call.

## 11. Remaining limitations

- Nothing authored has been spoken by a model; the preview is a static walk of the graph. Release evidence is static.
- Hold and withdrawal stop assignment and flag cases. Refusing to start a call is a gate for CP-05 and CP-08; nothing starts a call today.
- AC-F005-015 (b) at Publish is demonstrated with the environment change introduced at one function, because the two synthetic programs cannot produce it through the API (traceability §12).
- `test_only` cannot be false, so the test-only compatibility rule is shown in the validation pipeline and by the database check, not on stored non-test data.
- Overlap analysis is exact only for simple comparisons on customer fields.
- In a repeating-group entry a Yes/No field cannot be left "not provided" (as on the manual request form).
- Colleague names are known only for people who have signed in since the portal started. English only. All wording is placeholder.
- The shared credential can bypass immutability triggers (ADR-016). No relay or worker is deployed.
- `SPECS_REVISION` in the two code repositories was not updated. F004 test-scenario rows for AC-F004-095..098 are missing from `test-scenarios.md` (the criteria and their tests exist).
- No OpenAPI 3.1 meta-validator is installed; contract structure is checked by the project's own tests.

## 12. Outstanding compliance decisions, and what approval means here

Synthetic authoring approval is **not** production or compliance approval. Still open, unchanged by CP-03 (decisions record §5): AI disclosure wording and timing, persona and brand, identity verification means and sensitive data (OD-002, CP00-004); recording and consent timing (CP00-047); languages (OD-005, CP00-033); obligations register (CP00-046); compliance-owned wording library; opt-out and handoff commitments (CP00-008); outcome rule table (OD-015); interim release evidence (CP00-049); handling of real data (OD-008).

## 13. Outstanding production-readiness blockers

- **CP00-001: the prototype credential finding is open and unremediated.** The temporary exception covers local synthetic CP-03 work only, **expires at CP-03 acceptance** and does not extend to CP-04, SPIKE-01 or provider access.
- No conversation engine, model integration, voice runtime, telephony, evaluation, scheduling, relay or workers; no deployment, CI/CD, observability, backup or recovery design exercised; single-process rate limiter; local synthetic identity issuer.
- All compliance decisions of §12.

Uncommitted work for the owner to review and commit: specs (criteria, design §16, contract, examples, decisions, traceability, evidence, handover, status lines, eight mockup captures); backend (selection engine and validation, lifecycle publish guard, preview retries, fixture loader and manifest, rate-limit rounding, tests, `scripts/perf_cp03.py`, `AGENTS.md` §7a); frontend (selection workspace, simulator, customer and schema forms, review page, helpers, tests and browser specs).

## 14. Handover and review

CP-04 handover: [CP-03-completion-CP-04-handover.md](../../handover/CP-03-completion-CP-04-handover.md). CP-04 is not started.

The application is running for review: portal http://localhost:3000, API on 8001, synthetic issuer on 8090; port 8000 untouched.

## Gate
Owner decision: **accepted on 1 Jan 2027** under the instruction "Final CP-03 Closure and Formal Acceptance" ([CP-03-acceptance.md](CP-03-acceptance.md)). CP-04, voice execution, LLM integration and telephony are not started and not authorised.
