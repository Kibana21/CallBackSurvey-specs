# CP-03 — owner decisions record

Revision 0.3.0, 1 Jan 2027 (adds §10: Milestone 3 closure and Milestone 4). Revision 0.2.0, 1 Jan 2027 (CP-03A). Transcribed by the agent from the owner's written direction in the working session; the owner's message is the authority if this record differs. It records what was decided, what was amended, and what is still open. **No implementation is authorised by this record.**

## 1. Gates before CP-03 implementation (CP-03B onward)
| Gate | Status | Note |
|---|---|---|
| **CP-03A baseline approval** | **Requested** | The revised baseline listed in the plan §1. Implementation waits for your explicit approval. |
| **CP00-001** (prototype credential in `GoogleLive/`) | **Temporary exception for CP-03 only (owner, 1 Jan 2027); finding still unremediated; see §8** | The earlier exception ended with CP-02. Your CP-03 direction explicitly does **not** extend it. Options: (a) remediate (revoke and rotate the key at the provider, remove the file from the working folder, confirm it was never committed), or (b) record a new exception limited to isolated local synthetic CP-03 development, with an end condition. CP-03 needs no provider access, so (a) costs the project nothing. The agent has not accessed `GoogleLive/` or any credential. |

## 2. Decided on 1 Jan 2027
| Item | Decision |
|---|---|
| Architecture direction | Approved, subject to the amendments in §3 |
| ADR-006, ADR-008 | **Accepted** with amendments; files updated |
| D3-01 .. D3-18 | Accepted in principle (table in §4 shows the final form of each) |
| RS-1 .. RS-7 (reassignment and resume, OD-011) | Accepted with amendments; RS-8 added (hold and withdrawal) |
| Design system | Harbour retained; extensions approved in principle, **subject to your review of the revised mockups** |
| Permission model | Existing roles and permissions; no new roles, permission codes or database credentials |
| Sequencing | CP-03A..I kept, delivered as four demonstrable milestones with backend and frontend together where dependencies allow; assignment rules stay in CP-03 |
| Scope limits | No voice execution, telephony, AI provider calls or evaluation engine in CP-03; synthetic and `test_only` only; infrastructure and environment constraints unchanged |

## 3. Amendments you directed, and where they are now specified
| # | Amendment | Specified in |
|---|---|---|
| A-1 | **Simple by default, powerful when needed**; business users never see JSON, state machines, fact registries, hashes, internal state codes, graph compilation, database structures or permission codes | configuration-authoring.md §11; ADR-008 §6; design-system §4.2, VAC-11; AGENTS.md rule 10 |
| A-2 | Simplicity is a **measurable acceptance requirement** | F004 FR-UX-001..004 and their criteria; nine automated journeys |
| A-3 | Survey Studio is the primary workspace; minimal navigation; no wizards; Module library kept but modules insertable from the Studio | §11.1; screen inventory; mockups |
| A-4 | Simple question creation; advanced settings progressively disclosed | §11.1 rules 1–3; `ui/disclosure-group` |
| A-5 | Business terminology in the interface | §11.2 terminology table |
| A-6 | Program setup separated from everyday authoring; navigation by responsibility | §11.3; navigation.md |
| A-7 | Author actions are Save draft, Preview, Submit for approval; simple status summaries; full lifecycle history for governance users | §2.1, §2.2 |
| A-8 | **Submit for approval is one atomic backend operation**; no invalid routing graph can be frozen or submitted | §2.2 (L3+L4); ADR-006 §2; contract (no separate freeze operation) |
| A-9 | Program and initial rule set: approval and publishing atomic | §2.2, §2.4 |
| A-10 | All authors excluded from approving; approval bound to reviewed content; rejected versions immutable; corrections are new versions | §2.2 L5–L6, §2.3 |
| A-11 | Existing cases keep pinned versions; publishing never reassigns; reassignment only by an authorised supervisor before the first attempt | §6.7 RS-1..RS-5; ADR-006 §5 |
| A-12 | Re-evaluation uses the case's pinned program version and schema; never an incompatible newer schema | §6.3 step 0 and step 4; RS-2, RS-7 |
| A-13 | Manual re-evaluation that still finds no survey returns **HTTP 200** with the pending result and reason | RS-2; contract `assignCase` |
| A-14 | Unknown rule inputs block by default | §6.3 step 2 (D3-09) |
| A-15 | Survey compatibility validated whenever a survey version is published | §2.4 |
| A-16 | **External survey selection disabled by default** for new rule sets; enabled only through approved configuration; CP-02 behaviour preserved for version-1 documents | §6.3; validation ASN-013 |
| A-17 | **Hold or withdraw** an incorrect published survey without changing its content: no new assignments, affected cases identifiable, no future call execution (mandatory gate at CP-05 and CP-08), authorised remediation, audit history | §12; ADR-006 §6; state-machines §7; CP-05.md and CP-08.md gates; data model `configuration_version_holds`, WITHDRAWN state |
| A-18 | No raw customer values in stored traces, logs or audit; simulator values kept distinct from stored case traces | §6.5; data model §4 |
| A-19 | Calculated (derived) values are classified, not assumed INTERNAL | §4.2; validation PRG-011 |
| A-20 | `test_only` cannot be disabled | §7.5; PRG-012; database check; contract has no writable flag |
| A-21 | Evaluation: canonical outcome model kept; survey-specific instructions, outcome guidance, rubrics, indicator tags, answer definitions; dispositions and outcomes stay separate; no evaluation engine | §7.4, §10 |
| A-22 | Generic model shown for an insurance program and a non-insurance service follow-up | Contract examples for both; criteria; mockups |
| A-23 | Conversation configuration complete; profiles give reusable defaults; surveys override only permitted wording; platform-enforced behaviour distinguished | §7.1–7.2; mockups |
| A-24 | How configuration is consumed by later checkpoints | §10 |
| A-25 | Complete controlled reason codes; event naming aligned with CP-02; documents reconciled | §13; §9; event catalogue |
| A-26 | API reviewed and simplified without cosmetic reduction; shared internal implementation | plan §4.3; contracts README |

## 4. Final form of D3-01 .. D3-18
| ID | Decision (as accepted, with amendments) |
|---|---|
| D3-01 | "Module" replaces "block"; interface names: Module library, library module |
| D3-02 | Rejected state added; a frozen version never returns to Draft; rework is a new version |
| D3-03 | `survey.approve` / `survey.activate` govern all configuration types; edit permissions per type; no catalogue or matrix change |
| D3-04 | Submitting copies pinned module and profile content into the survey (self-contained) |
| D3-05 | Routes forward-only; default is the next applicable question |
| D3-06 | Meta-schema 1.1: optional decimal annotation on string leaves (shown to users as the field type "Decimal number") |
| D3-07 | Rules select a survey code; cases get its live version; compatibility checked at every publish |
| D3-08 | Derived facts in CP-03, shown as calculated fields, **with a required classification** (A-19) |
| D3-09 | Unknown inputs block by default; per-rule option to skip |
| D3-10 | Rule test scenarios are synthetic, stored with the rule set; simulator input never stored; **required scenario coverage** defined (ASN-014) |
| D3-11 | Routing picture generated and read-only; no graph or drag-and-drop library |
| D3-12 | Program version and initial rule set are one bundle: **atomic submit, approve and publish** |
| D3-13 | One profile type (conversation profile); evaluation guidance in the survey |
| D3-14 | Everything is `test_only`; **the flag is read-only** (A-20) |
| D3-15 | No new runtime dependencies |
| D3-16 | Contract merged into `openapi.yaml` 0.4.0-proposed and schemas moved to permanent folders in CP-03A |
| D3-17 | Local performance targets (validation p95 ≤ 1 s for a 12-section, 120-step survey; rule evaluation adds p95 ≤ 20 ms; intake p95 ≤ 500 ms kept). Accepted in principle; confirm or change the figures when you approve the baseline. |
| D3-18 | English only until the language decision; per-language text already in the schemas |

## 5. Compliance decisions: all remain open
Your direction keeps every compliance decision open. CP-03 uses placeholder wording and static approval evidence for synthetic configuration only, and **no CP-03 approval implies production or compliance approval** (this statement is part of the release evidence shown to checkers).

| ID | Decision | Interim position in CP-03 | Needed by |
|---|---|---|---|
| OD-002 / CP00-004 | AI disclosure wording and timing | Disclosure step mandatory and not removable; placeholder wording | Before non-synthetic content; CP-05 |
| OD-002 / CP00-004 | Persona name, brand, voice | Neutral "Callback Assistant"; never claims to be human | Same |
| OD-002 | Identity verification means; whether SENSITIVE_PII may be collected | Synthetic check only; SENSITIVE_PII refused | Before any real program |
| CP00-047 | Recording and consent timing | Placeholder wording | CP-05 |
| OD-005 / CP00-033 | Languages and translation policy | English only | Before adding a language |
| CP00-046 | Obligations register | Not built; surveys carry focus and rubric text | Before production surveys |
| — | Whether exact wording must come from a compliance-owned library | Free authoring, checker approval | Before production surveys |
| — | Opt-out commitments; what a handoff may promise | Wording and disposition only | CP-08 |
| OD-015 | Outcome rule table | Not executed; guidance text only | CP-06 |
| CP00-049 | Interim release evidence | Static evidence accepted for CP-03 only | Revisit at CP-04, CP-07 |
| OD-008 | Data handling for real data, including whether protected decision detail should be encrypted | Clear storage with protected access and audit (no values stored) | Before real data |

## 6. Decisions still requested from you
| # | Question | Recommendation |
|---|---|---|
| Q-1 | Approve the CP-03A baseline | — |
| Q-2 | CP00-001 (§1) | Remediate. **Answered 1 Jan 2027: not remediated; temporary CP-03-only exception (§8).** |
| Q-3 | Review the revised mockups and confirm the design-system extensions | — |
| Q-4 | Confirm the controlled code lists in configuration-authoring.md §13 (assignment change, retire, hold and withdrawal reasons) | As listed |
| Q-5 | Who may place a hold or withdraw: the checker (`survey.activate`) as specified, or also the supervisor? | Checker only; supervisors remediate cases |
| Q-6 | Should a hold or withdrawal interrupt a call already in progress? | Decide at CP-05; CP-03 does not build it |
| Q-7 | Confirm the performance figures in D3-17 | As listed |
| Q-8 | The remaining open points in the plan §11 | As recommended there |

## 7. Status of the CP-03 pre-start findings
| Finding | Status |
|---|---|
| CP00-001 | **Open and unremediated; temporary CP-03-only exception granted 1 Jan 2027 (§8); expires at CP-03 acceptance** |
| CP00-004 / OD-002, CP00-033 / OD-005, CP00-046 | Open by your direction; interim synthetic defaults in place |
| CP00-026 | Resolved in the baseline (lifecycle and activation scope), pending baseline approval |
| CP00-028 | Resolved in the baseline (survey, module, profile and condition schemas with validated examples), pending baseline approval |
| CP00-029 | Resolved in the baseline (fact registry with producers; old example superseded), pending baseline approval |
| CP00-049 | Interim static evidence accepted for CP-03 only |
| CP00-052 / 053 | Resolved in the baseline (F004 and F005 criteria, scenarios, traceability), pending baseline approval |
| OD-011 (reassignment) | Decided (RS-1..RS-8); answer carry-over across attempts deferred to CP-04/05 |
| OD-014 | No matrix change; descriptions widened |

## 8. Final approval of the CP-03A baseline (owner, 1 Jan 2027)
The owner approved the revised CP-03A baseline, architecture direction, mockups, design-system extensions and the milestone plan, with these refinements. **Milestone 1 (CP-03B, CP-03C) is authorised to start only once the separate CP00-001 gate is resolved.** The agent stops for review at the end of Milestone 1.

| # | Refinement | Specified in |
|---|---|---|
| F-1 | Navigation grouping as mocked (Authoring incl. Survey selection; Review; Program setup); Harbour retained | navigation.md |
| F-2 | Business status labels on operations screens too ("Ready for callback", "Waiting for survey assignment"); API and database values unchanged | configuration-authoring.md §11.2. This changes the text on accepted CP-02 screens; their tests are updated in CP-03C. |
| F-3 | The ten advanced groups sit under one collapsed "More options" section | §11.1 rule 2 |
| F-4 | Accepted: hold and withdrawal (checker only), reassignment, 512 KiB document limit, bounded re-evaluation (100 per call), local performance figures (D3-17) | Q-4..Q-8 closed as recommended |
| F-5 | Survey field sharing only within program-level limits; required verification cannot be disabled by a survey author | §4.4; `field_sharing_limits`, `verification_required` in the program document; SUR-028, SUR-029 |
| F-6 | No purchase detail before verification; validation, preview and future runtime respect the disclosure and verification gates | §4.4; SUR-030; mockup wording corrected |
| F-7 | Mobile read-only screens present read-only controls | §11.4; applied in the frontend batches |
| F-8 | Mockup action counts are the usability targets; a more complicated first implementation is not adopted as the baseline | §11.4; criteria notes |
| F-9 | Remaining minor mockups are completed in the relevant frontend batches; no further planning exercise | plan §6 |
| F-10 | All database, environment, infrastructure and UI governance constraints preserved | plan §2 |
| F-11 | Full regression suites, including integration and frontend checks, run during implementation; planned scenarios are never described as passed until executed | plan §12 |
| F-12 | M1 program publishing does not depend on M2 surveys and does not weaken the placeholder restriction; cases without an eligible survey stay pending | §2.4; ASN-015 |

**CP00-001: temporary exception granted by the owner on 1 Jan 2027** (this supersedes an earlier same-day remark that it could be recorded as closed). The exception is limited to isolated, local, synthetic CP-03 development. It applies only to CP-03; permits no AI provider calls, real customer data or telephony; is **not** credential remediation or production security approval; **expires at CP-03 acceptance**; and does not extend to any later checkpoint. The agent must not access, read, modify or move `GoogleLive/` or the Gemini credential files. CP00-001 itself remains unremediated. Milestone 1 (CP-03B, CP-03C) may therefore start. Still open: every compliance decision in §5.

## 9. Owner decisions at the close of Milestone 2 and for Milestone 3 (1 Jan 2027)

Transcribed by the agent from the owner's written instruction "CP-03 — Milestone 2 Closure and Milestone 3 Implementation"; the owner's message is the authority if this record differs.

| # | Decision | Where it is now specified |
|---|---|---|
| M2-1 | The synthetic opening must be neutral before verification; published configuration is corrected through the normal version lifecycle, never edited | examples README; configuration-authoring §15 "Fixture corrections"; AC-F004-095 |
| M2-2 | Preview must represent consent refusal, failed verification, wrong number, refusal, callback request, opt-out, handover and other early endings | contract `SurveyPreviewRequest.customer_event`; AC-F004-095 |
| M2-3 | The rate limit is not raised globally; avoidable calls are reduced; a business-friendly message with `Retry-After`; no blind retry of commands; one human-paced journey under the normal limit; the browser-test override documented separately; full performance work deferred to Milestone 4 | configuration-authoring §15; AC-F004-098 |
| M2-4 | Strict mandatory-question validation is kept; completing, not applicable, refusal, failed verification, opt-out, handover and other early endings are distinct; `SUR-024` is information | configuration-authoring §14 rule 4; AC-F004-095 |
| M2-5 | Creating an item creates its first draft; one compatible live style is preselected, several require a choice; server validation stays | contract create operations; AC-F004-058 (b) revised |
| M2-6 | Unsaved changes: Preview and the Routing picture say so and offer Save and preview | design-system §4.1; AC-F004-096 screens |
| M2-7 | Changing a pinned module version reconciles indicators where safe, names what must be corrected, never removes referenced indicators, never touches published surveys | AC-F004-096 |
| M2-8 | Display names from existing trusted identity information, stable identifiers for audit, safe fallback, no new identity subsystem | configuration-authoring §11.5 (unchanged mechanism; see the Milestone 3 evidence for what the existing records do and do not support) |
| M2-9 | A business-facing Retire action on the guarded lifecycle; safe handling of unused drafts and shells; no deletion of published, referenced or historically significant configuration; no database manipulation | AC-F004-097 |
| M2-10 | The Request-holder verification module and the Service follow-up demonstration are approved | examples README |
| M2-11 | Calculated-field persistence moves to the first part of Milestone 3 | acceptance-criteria "Owner decisions at the close of Milestone 2" |
| M3-1 | One case has one assigned survey version at a time; a survey may contain several independently applicable modules; selection and conversation applicability are separate engines; the survey and its style own the whole call lifecycle | configuration-authoring §14 |
| M3-2 | Multiple independent surveys per customer or per call are outside this milestone; recorded only as a possible future extension | configuration-authoring §14, last paragraph |
| M3-3 | Milestone 3 uses migration 0012 within the approved data model; no new database, role, credential, queue or deployment system | cp03-data-model §8 |

## 10. Owner decisions at the close of Milestone 3 and for Milestone 4 (1 Jan 2027)

Transcribed by the agent from the owner's written instruction "CP-03 — Milestone 3 Closure and Milestone 4 Final Integration"; the owner's message is the authority if this record differs. The owner approved the overall architecture and implementation direction subject to these corrections, and directed: no further planning exercise, architectural redesign or UI redesign; Milestones 1 and 2 not reopened; CP-04 not started.

| # | Decision | Where it is now specified or demonstrated |
|---|---|---|
| M4-1 | **Existing development data is protected.** The archived version 3 of the development insurance program (draft with a spouse-name field) is kept with its content and history and is not restored automatically. A fixture loader never replaces, discards, retires or overwrites user-authored configuration without separate explicit approval; a conflict is reported and that operation stops; automated fixture setup uses the isolated test schema; cases, snapshots, decisions and history are preserved; no direct manipulation of database records | Backend `AGENTS.md` §7a; `seed synthetic` has no replace option; `seed_cp03` raises outside the test schema when asked to set versions aside; configuration-authoring §16 |
| M4-2 | Display names: the safe fallback is accepted. No principals column, identity directory or external identity integration. Stable actor references stay for audit | configuration-authoring §11.5 (unchanged) |
| M4-3 | Rate limit: the default of 300 per person per minute is kept and configurable. The human-paced journey is not comprehensive performance evidence. The browser-test override stays separate. The wait screen, `Retry-After` and no automatic retry of commands are preserved | configuration-authoring §15; `playwright.config.ts`; `scripts/perf_cp03.py` states its own override |
| M4-4 | **Independent expected results.** The simulator-based workflow stays, but the author states the expected survey or waiting outcome; the simulator may suggest and the author may confirm or choose otherwise; saved expectations are never regenerated; failing required examples block Submit and Publish; the checker sees expected and actual | configuration-authoring §16; contract `ExpectedAssignment`, `ScenarioResult`; AC-F005-044 |
| M4-5 | An empty bootstrap rule set needs no artificial example. Once rules or default selection exist, coverage is enforced. Exact overlap detection stays; conservative warnings for complex conditions and calculated fields are acceptable and are told apart from confirmed overlaps; no constraint solver; no artificial scenarios for impossible combinations; where rules genuinely overlap, which priority wins is demonstrated | configuration-authoring §16; AC-F005-038, AC-F005-048 |
| M4-6 | An operational hold does not redefine the correctness of a test example. The survey the rules select, whether it is eligible now and the resulting outcome are distinguished. Holds stay visible and prevent assignment; passing examples never make a held or withdrawn survey assignable | configuration-authoring §16; AC-F005-045 |
| M4-7 | F-12 is preserved: a deliberately configured survey that is not executable yet is an explicit warning and its cases wait; missing, unauthorised or incompatible targets are never accepted silently; publishing stays blocked when required examples fail or other publication errors exist. AC-F005-012, AC-F005-015, `ASN-005`, `ASN-015` and F-12 are reconciled | configuration-authoring §2.4, §16 (table); AC-F005-012, AC-F005-015 revised |
| M4-8 | Survey pick-lists show surveys compatible with the program and permitted for the operation; rule authoring may include deliberately configured not-yet-executable surveys, clearly marked; manual case assignment offers eligible surveys only; an existing incompatible selection is shown with its error; server-side validation is not replaced by the list | contract `SurveyOption`, `ValidationReport.survey_options`; AC-F005-046 |
| M4-9 | Simulator repeating groups are editable (add, edit, remove; missing optional values; empty lists; existing limits) with the existing schema-driven form; no insurance-specific field or rider logic in the platform | AC-F005-047 |
| M4-10 | Expected sections may be shown in simulations (synthetic data). For real cases, calculated values, condition results and expected sections stay protected by case-context permission and audited access; restricted users, machine clients, logs, audit and outbox cannot obtain them | configuration-authoring §6.5; AC-F005-037; evidence "Security and privacy validation" |
| M4-11 | Cases created before decisions were stored are preserved and say so; nothing is fabricated or back-filled | AC-F005-050 |
| M4-12 | **One callback case → one assigned survey version → several applicable modules → one conversation.** No multi-survey orchestration. Actual intake, assignment and a preview of the exact selected version are validated together for a customer who meets the investment-linked, remote-sale, replacement and High-risk conditions at once; a higher-priority rule must not cause needed questions to be omitted; all supplied variants reviewed; fixture corrections through the ordinary lifecycle; no frozen version modified; nothing insurance-specific in the platform | configuration-authoring §14, §16; AC-F005-048; examples README "Milestone 4 corrections" |
| M4-13 | One greeting and disclosure sequence, one centrally managed verification stage including legitimate retries, all applicable required questions, one closing; early termination is not completion; conditions on incoming information and on earlier answers; what is known before the call is distinguished from what the conversation determines | AC-F004-099, AC-F005-048; contract `identity_failed_attempts` |
| M4-14 | Question duplication across general and specialised modules is resolved by authored questions and conditions, not by any automatic de-duplication | examples README; `module.PRODUCT_UNDERSTANDING.v2.json` |
| M4-15 | Outstanding criteria are closed with dedicated coverage (AC-F005-004, -005, -012 (d), -015, -029, -032, -038 (e), -026; AC-F004-052) and a concurrent supervisor-assignment test is added; no criterion is weakened or claimed without a run | CP-03-traceability §12; acceptance record |
| M4-16 | Milestone 4 performance: the approved local workloads and targets; isolated test schema; no new tools; a miss is diagnosed and reported; a test-only rate-limit override is never presented as normal performance. Local engineering targets, not production SLAs or evidence of voice-call concurrency | `scripts/perf_cp03.py`; acceptance record "Performance" |
| M4-17 | Harbour stays mandatory (design-system, G-1..G-10); no redesign; business labels; J1–J9 completed with final action counts; real-browser inspection at the mandated sizes; the two outdated mockup PNGs regenerated | acceptance record "UI/UX" |
| M4-18 | Boundaries unchanged: Python backend and current frontend stack; hybrid relational and JSON storage; no business columns, databases, roles, credentials, queues or infrastructure; no CRM or policy-administration dependency; `.env.local` untouched; `GoogleLive/` and Gemini credentials untouched; no AI-provider calls; no real customer data or telephone calls; ports 3000, 8001, 8090, with 8000 untouched; no CI/CD; nothing staged, committed or pushed | plan §2 |
| M4-19 | **The CP00-001 exception stays limited to local synthetic CP-03 work, expires at CP-03 acceptance and is not extended to CP-04, provider integration or any later checkpoint. The credential finding stays open and unremediated** | §8; roadmap; CP-04 handover |
| M4-20 | **Milestone 3 is recorded as accepted under this instruction** once its corrections and required tests pass. Milestone 4 is completed and the proposed CP-03 acceptance evidence and the CP-04 handover are prepared. The agent does not accept CP-03 on the owner's behalf and does not start CP-04, voice execution, LLM integration or telephony | M3-evidence §13; CP-03-acceptance-proposed.md; handover |

## 11. Final closure and formal acceptance (owner, 1 Jan 2027)

Owner instruction "Final CP-03 Closure and Formal Acceptance". The owner reviewed the proposed acceptance record, the CP-04 handover, the decisions, the traceability matrix, the performance results and the screenshots, and approved the completed CP-03 architecture and implementation subject to the closure items below.

| # | Decision | Where it is recorded |
|---|---|---|
| C-1 | Complete the documented scenario rows for AC-F004-095..098; keep criteria, scenarios, traceability and executed-test references consistent | F004 `test-scenarios.md`; traceability §13 |
| C-2 | Review the `SPECS_REVISION` references; record the actual specification baseline and the uncommitted working-tree state; invent no revision and make no commit | `SPECS_REVISION` in both code repositories; acceptance record "Revision accepted" |
| C-3 | Optional Yes/No values in schema-driven customer forms are Yes, No or Not provided; missing stays missing; verified in manual intake, simulation, validation and condition evaluation; shared components and the approved schema model only | AC-F005-051 |
| C-4 | A published survey on hold shows an unambiguous operational hold status while keeping its published lifecycle state; historical review wording must not describe the current state; small wording fixes only, no redesign | AC-F005-052 |
| C-5 | **Accepted by the owner:** the indirect publication-compatibility test boundary (AC-F005-015 (b) at Publish), the display-name fallback (3.1), and the remaining synthetic-only limitations | acceptance record "Limitations accepted" |
| C-6 | **CP-03 is formally accepted under this instruction** if the closure items pass and no material new blocker is found. Acceptance is local, synthetic, functional acceptance; it is not production or compliance approval | `08-delivery/acceptance-evidence/CP-03/CP-03-acceptance.md` |
| C-7 | **CP00-001 stays open and unremediated. The temporary CP-03 exception expires at this acceptance and does not extend to CP-04 or SPIKE-01** | roadmap; CP-04 handover §1 |
| C-8 | Boundaries unchanged: development data and the archived user-authored program draft preserved; `GoogleLive/` and Gemini credential files never accessed; `.env.local` unchanged; no database role, credential, queue, dependency, CI/CD or deployment infrastructure; nothing staged, committed or pushed | acceptance record |
| C-9 | Do not start CP-04, SPIKE-01, AI-provider integration, voice processing or telephony. Wait for the owner's next instruction | CP-04 handover §1 |

