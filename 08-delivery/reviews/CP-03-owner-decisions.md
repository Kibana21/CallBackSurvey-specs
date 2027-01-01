# CP-03 — owner decisions record

Revision 0.2.0, 1 Jan 2027 (CP-03A). Transcribed by the agent from the owner's written direction in the working session; the owner's message is the authority if this record differs. It records what was decided, what was amended, and what is still open. **No implementation is authorised by this record.**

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
