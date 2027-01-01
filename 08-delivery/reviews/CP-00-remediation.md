# CP-00 remediation report — baseline 0.2.0-proposed

| Item | Value |
|---|---|
| Date | 31 December 2026 |
| Prepared by | Claude Code (implementation agent). **Proposal only; not an acceptance record.** |
| Inputs | [CP-00-spec-review.md](CP-00-spec-review.md) (57 findings), [prototype-delta.md](prototype-delta.md), owner directions 1–16 (31 Dec 2026) |
| Baseline | 0.1.0-proposed (git `7e539f3`) → **0.2.0-proposed** (uncommitted working tree) |
| Per-finding detail | [CP-00-finding-dispositions.md](CP-00-finding-dispositions.md) |
| CP-00 status | **Proposed.** Not accepted. No backend or frontend code was written. |

## 1. How the owner directions were applied
| # | Direction | Where applied |
|---|---|---|
| 1 | Retain Python/FastAPI/Pydantic/SQLAlchemy/Alembic/PostgreSQL/Next.js | ADR-001 (Python 3.12 pinned), solution-architecture |
| 2 | Modular monolith; workers when required | ADR-002, solution/deployment architecture |
| 3 | PostgreSQL store + outbox; defer TaskIQ/Redis deployment (clarified: TaskIQ + Redis is the target, see §8) | ADR-003, ADR-011, backend/deployment architecture, CP-01/CP-02 scope |
| 4 | Single enterprise organisation with organisation scope | ADR-013, access-control-model §2, data model, scope.md |
| 5 | Next.js BFF, enterprise OIDC, protected cookies; synthetic auth disabled in production | ADR-012, frontend-architecture, security-architecture, AC-F001-011/021/022 |
| 6 | Complete permission catalogue and role × permission × scope matrix | [access-control-model.md](../../02-architecture/access-control-model.md) (37 permissions, 7 roles, O/S/T levels, SOD-001..004) |
| 7 | Append-only audit, hash chain, concurrency, independent anchoring | [audit-integrity.md](../../02-architecture/audit-integrity.md), ADR-014, OD-013 |
| 8 | Missing CP-01 API contracts | openapi.yaml: 11 CP-01 operations plus shared parameters, headers, responses and problem codes |
| 9 | Measurable F001 Given/When/Then and NFR mapping | F001 AC/TC 001–024; traceability-matrix NFR section |
| 10 | Assignment selects an approved survey version | ADR-008, FR-ASN-001, F005, conversation-engine, compliance baseline |
| 11 | Separate lifecycles, run, outcome and review; findings not erased | state-machines.md (rewritten: C1–C23, A1–A11, §3–§7), contracts, data model |
| 12 | In-call flags candidates; post-call evaluation authoritative; separate human review | ADR-009, conversation-engine, FR-CON-003, FR-EVAL-002, F009/F010 |
| 13 | Preserve prototype; mark root duplicates superseded | Banners on `google-live-requirements.md` and `screenshots/README.md`; `99-references/prototype/README.md`; README authority section |
| 14 | Role-play tips in Test Lab; focus as survey metadata; preserve behaviour requirements | F012, FR-QA-001, survey-definition `metadata.focus`, [conversation-behaviour-requirements.md](../../01-requirements/conversation-behaviour-requirements.md) (BEH-001..013, 020..026) |
| 15 | Time-boxed Gemini Live feasibility spike | [SPIKE-01.md](../checkpoints/SPIKE-01.md); prerequisite of CP-04; ADR-005/007 provisional |
| 16 | Finding-disposition register | [CP-00-finding-dispositions.md](CP-00-finding-dispositions.md) |

**Credential constraint:** during remediation the prototype service-account file was not opened, printed, copied, moved, modified or transmitted. One historical partial read occurred during the initial review, before the no-access instruction; it is disclosed in §10. The owner asked for it to stay in place, so it remains. CP00-001 stays open as an owner action.

## 2. Findings resolved
**Resolved, no owner decision needed (7):** CP00-009, 021, 022, 025, 050, 054, 056.

**Resolved in the specs, owner approval pending (15):** CP00-002, 005, 012, 013, 016, 018, 019, 020, 031, 032, 035, 037, 038, 043, 055.

**Partially resolved (11):**

| Finding | Done | Remaining | Deadline |
|---|---|---|---|
| CP00-003 | ADRs aligned; approval moved to CP-00 exit | Formal acceptance | CP-00 exit |
| CP00-007 | Run status vs outcome separated in all contracts | Rule table approval (OD-015) | Enum shape: CP-02; rules: CP-06 |
| CP00-011 | Spike defined | Spike execution and report | CP-04 |
| CP00-014 | Storage abstraction stated | Cloud decision (OD-012) | CP-09 |
| CP00-017 | SSE proposed | Final choice | CP-05 |
| CP00-028 | Survey metadata added | Full schema redesign | CP-03 |
| CP00-041 | CP-01 operation responses tailored | CP-02 operations | CP-02 |
| CP00-048 | Minimal configuration tables named | Detailed design | CP-02 |
| CP00-052 | F001 rewritten | F002/F003, then later features | CP-02 / each checkpoint |
| CP00-053 | F001 covers every clause | Other features | Each checkpoint |
| CP00-057 | `reviews/` created | Owner git tag/commit | CP-00 exit |

## 3. Findings deferred, with target checkpoints (23)
| Deadline | Findings |
|---|---|
| Before SPIKE-01 | CP00-045 |
| Before CP-02 | CP00-006, 023, 024, 027, 036, 039, 042, 044 |
| Before CP-03 | CP00-004, 026, 029, 033, 046, 049 |
| Before CP-04 | CP00-008, 030 |
| Before CP-05 | CP00-015, 034, 047 |
| Before CP-06 | CP00-010, 040 |
| Before CP-09 | CP00-051 |

These deadlines also appear in [roadmap.md](../roadmap.md) and in each checkpoint file's "Pre-start findings" section.

## 4. Decisions still awaiting owner approval
| # | Decision | Reference | Needed by |
|---|---|---|---|
| A1 | Remediate the prototype credential, **or** record a gate exception limited to isolated synthetic development (CP-01/CP-02); retention is not permission to use; CP00-001 stays open | CP00-001 | CP-00 exit; remediation before SPIKE-01 |
| A2 | Formal acceptance of ADR-001, 002, 003, 011, 012, 013, 014 | CP00-003 | CP-00 exit |
| A3 | Approve the CP-01 contract additions | CP00-002 | CP-00 exit |
| A4 | Approve the role × permission × scope matrix and SoD rules, including SOD-001 strict maker/checker separation, SOD-003 admin exclusions, AUDITOR evidence read/playback, and group-SoD residual risk | OD-014; CP00-037/043 | CP-00 exit |
| A5 | Approve the audit design; later choose the anchoring mechanism, key custody and intervals | ADR-014; OD-013 | Design: CP-00 exit; anchoring: CP-09 |
| A6 | Session lifetimes (proposed 30 min idle, 8 h absolute) and IdP claim contract | OD-001 | Production; proposal acceptable for CP-01 |
| A7 | Approve F001 acceptance criteria AC-F001-001..024 | CP00-052 | CP-00 exit |
| A8 | Approve SPIKE-01 scope, 5-day timebox, test credentials and tester-voice processing | CP00-011/045; OD-003 | Before SPIKE-01 |
| A9 | Confirm prototype removals and the BEH set; warm line (BEH-026) after SPIKE-01 | CP00-035/055 | CP-00 exit / CP-04 |
| A10 | Confirm outcome enum shape (INCOMPLETE is a run status only) and case effective-outcome rule | OD-015; CP00-007/019 | Shape: CP-02; rules: CP-06 |
| A11 | Approve case transition table and 202 cancel-requested semantics | CP00-018/038 | CP-02 |
| A12 | All decisions listed as deferred with "Yes" in the disposition register | CP-00-finding-dispositions.md | Per deadline |

## 5. Files changed
**New in this step (8), plus the two earlier review files:**
- `01-requirements/conversation-behaviour-requirements.md`
- `02-architecture/access-control-model.md`
- `02-architecture/audit-integrity.md`
- `07-decisions/ADR-013-organisation-scope.md`
- `07-decisions/ADR-014-audit-integrity.md`
- `08-delivery/checkpoints/SPIKE-01.md`
- `08-delivery/reviews/CP-00-finding-dispositions.md`
- `08-delivery/reviews/CP-00-remediation.md` (this file)
- Earlier review files: `08-delivery/reviews/CP-00-spec-review.md` (unchanged) and `prototype-delta.md` (updated with v0.2.0 dispositions)

**Modified (71):**

| Area | Files |
|---|---|
| Root | `README.md`, `google-live-requirements.md` (banner only), `screenshots/README.md` (banner only) |
| 00-product | `glossary.md`, `personas.md`, `scope.md` |
| 01-requirements | `business-workflows.md`, `compliance-policy-baseline.md`, `functional-requirements.md`, `non-functional-requirements.md` |
| 02-architecture | `backend-`, `conversation-engine`, `deployment-`, `frontend-`, `security-`, `solution-architecture`, `voice-runtime` |
| 03-data | `data-dictionary.md`, `domain-model.md`, `event-catalogue.md`, `logical-data-model.md`, `state-machines.md` |
| 04-contracts | `openapi.yaml`, `README.md`, `event-schemas/domain-event.schema.json`, `examples/survey-definition.json`, `survey-schemas/program-output.schema.json`, `survey-schemas/survey-definition.schema.json`, `webhook-schemas/case-event.schema.json` |
| 05-features | F001 (spec, AC, TC); F004, F005, F009, F010, F011, F012, F013 (spec); F006, F007 (spec, AC, TC) |
| 06-ui-ux | `navigation.md`, `screen-inventory.md` |
| 07-decisions | ADR-001, 002, 003, 005, 007, 008, 009, 011, 012; `index.md` |
| 08-delivery | `roadmap.md`, `traceability-matrix.md`; checkpoints CP-00, 01, 02, 03, 04, 05, 06, 09 |
| 09-testing | `test-strategy.md`, `test-scenarios/system-tests.md`, `golden-datasets/synthetic-scenarios.json` |
| 99-references | `prototype/README.md` |

**Not changed:**
- `99-references/prototype/google-live-requirements.md` and its screenshots (preserved verbatim).
- `CallBackSurvey-backend` and `CallBackSurvey-frontend` (no code).
- `GoogleLive/` (no file touched, including the credential file).

Nothing was committed. `CLAUDE.md` is still untracked.

## 6. Validation results
Executed 31 Dec 2026 with a throwaway virtualenv in the session scratchpad (`jsonschema`, `pyyaml`, `openapi-spec-validator`), run as `python -I validate.py <specs-root>`. **Result: 49 of 49 checks passed** (final run, after fixing the defects listed below).

| Area | Checks (all PASS on final run) |
|---|---|
| OpenAPI | Valid OpenAPI 3.1 (18 operations, 17 paths). Every operation declares `x-permissions` and `x-checkpoint`. Every `x-permissions` value exists in the catalogue. 11 CP-01 operations present. Problem codes listed in the README. No `latest_outcome` and no INCOMPLETE outcome. |
| JSON Schemas & examples | 5 schemas well-formed (Draft 2020-12). `survey-definition.json` and `callback-request.json` validate (against the program input and CallbackRequest schemas). Sample RoleAssignment, AuditVerificationResult and CaseDetail (null outcome) validate. CaseDetail rejects `effective_outcome=INCOMPLETE`. Golden dataset parses; all 18 scenarios carry `tests[]`. |
| Internal references | All relative Markdown links resolve. Explicit spec paths in README and the disposition register exist. |
| Requirement coverage | Every FR is in the matrix and in its feature spec. Feature-spec FR text is identical to the catalogue. Every matrix AC and TC exists. Every AC has a TC and every TC maps to an AC. Every AC is traced. AC requirement references are valid. All 17 NFRs are traced. F001 has 24 Given/When/Then ACs. 20 BEH requirements are defined and traced. |
| Checkpoint dependencies | No feature depends on a later checkpoint. FR checkpoint equals feature checkpoint. The roadmap chain is linear CP-00→CP-09, with SPIKE-01 a prerequisite of CP-04. All 11 checkpoint files exist. |
| Access matrix | 37 permission rows equal the catalogue, with 7 role columns. Cells use only O/S/T/—/S¹. PLATFORM_ADMIN has no evidence, review or `audit.read` grant. Maker and checker are separated. Role codes match the OpenAPI enum. |
| Review consistency | The disposition register covers all 57 findings, with severities identical to the review. No stale v0.1 terms remain (INCOMPLETE outcome, `latest_outcome`, TaskIQ as current, 0.1.0). |

**Defects found by validation and fixed during this remediation:**
1. `POST /api/v1/callback-requests` lacked `x-permissions` (pre-existing). Added `[]`, meaning a source OAuth scope only.
2. The disposition register used a shorthand path. Expanded it.
3. My first FR-table insertion in F006/F007 dropped a row; it was re-inserted and verified by the FR-sync check.
4. One validator false positive (`NFR-…` matched as `FR-…`). The validator was corrected; the specs were unaffected.

**Not validated (outside what static checks can establish):**
- Whether the proposed designs are feasible (SPIKE-01).
- Compliance correctness of outcome rules.
- Semantic correctness of the illustrative survey example (known defect CP00-029).
- Behaviour of any implementation (none exists).

## 7. Remaining blockers to CP-01
CP-01 must not start until all of the following are complete:
1. **Owner sign-off of CP-00** (gate in [CP-00.md](../checkpoints/CP-00.md)), including A2 (ADR acceptance), A3 (contracts), A4 (matrix/SoD, OD-014), A5 (audit design) and A7 (F001 ACs).
2. **CP00-001:** the owner records either remediation of the prototype service-account credential or an explicit risk acceptance while the file is retained. This is not a technical dependency of CP-01, which uses no provider credentials, but it is a CP-00 exit item.
3. **A9:** owner confirmation of the prototype delta removals (CP-00 gate item 1).

No other finding blocks CP-01. Findings deferred to CP-02 and later do not block CP-01, but those due before CP-02 (§3) should be worked in parallel with CP-01 so that CP-02 isn't delayed. SPIKE-01 may run in parallel with CP-01 once A1 and A8 are settled.

## 8. Addendum — owner clarifications applied for final acceptance (31 Dec 2026)
| # | Clarification | Applied in |
|---|---|---|
| 1–2 | TaskIQ + Redis is the **target** background execution architecture; deployment deferred until a checkpoint requires it. PostgreSQL stays authoritative. The outbox and relay handle reliable publication to TaskIQ, not execution. No custom job framework. | ADR-011 (rewritten), ADR-002, ADR-003, index, solution/backend/deployment architecture, audit-integrity §5, logical data model, glossary, NFR-REL-001, traceability matrix, roadmap, CP-02/CP-05/CP-06, disposition CP00-012 |
| 3–4 | Python 3.12, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Next.js, modular monolith, separately deployable workers, single-organisation scope, OIDC + BFF, immutable versions, backend-controlled conversation state and evidence preservation are all retained | No change required. Confirmed by validation (§9). |
| 5 | Credential and GoogleLive retained unmodified and not accessed after the no-access instruction (historical access disclosed in §10). CP00-001 is an unresolved security finding. Any exception must be owner-recorded and limited to isolated synthetic development. Retention ≠ permission. | CP-00 gate, security-architecture, SPIKE-01, roadmap, disposition CP00-001 |
| 6 | CP-01 has no dependency on Gemini, real customer information or real telephony | CP-01 "Independence constraints" and gate item; F001 exclusions |
| 7 | Acceptance checklist | [CP-00-acceptance-checklist.md](CP-00-acceptance-checklist.md) |
| 8 | Later findings remain deferred; CP-01 scope unchanged | Disposition register (23 deferred); CP-01 scope text unchanged apart from the independence statement |
| 9 | Final consistency validation | §9 |

The deployment of TaskIQ, Redis and the relay is now **planned for CP-06**, or CP-05 if evidence finalisation needs asynchronous tasks. It was previously "relay worker at CP-02". CP-02 writes outbox records transactionally but deploys no relay or broker.

## 9. Final consistency validation (after clarifications)
Run with the same scratchpad validator, plus 12 checks specific to the clarifications. **Result: 61 of 61 checks passed.**
- All 49 checks from §6 pass again: OpenAPI, schemas, examples, links, coverage, dependencies, access matrix and review consistency.
- ADR-011 states TaskIQ + Redis as the target, the relay as publication only, and no custom framework.
- No competing PostgreSQL job-framework wording remains outside ADR-011.
- PostgreSQL is stated as authoritative in ADR-003 and ADR-011.
- CP-02 deploys no relay, TaskIQ or Redis.
- CP-01, F001 ACs and TCs contain no Gemini, provider or telephony dependency, and the CP-01 independence statement is present.
- The CP-00 gate records the credential exception rule.
- The retained architecture terms are present in their ADRs.
- The checklist covers every required area, and its 11 CP-01 operations match the contract.
- CP-01 scope is F001 only.
- CP-00 is not marked accepted anywhere.

During this step, two validator checks were tightened because the clarification made earlier wording legitimate ("TaskIQ workers"; "No custom job framework"). The specifications themselves needed no further fixes.

## 10. Credential access disclosure
During the **initial CP-00 review**, before any instruction not to access credentials, the agent ran a command that displayed the first 120 bytes of `GoogleLive/api_key.json`. Those bytes showed the credential type (`service_account`) and the GCP project ID. The private-key field was filtered from the output and was not displayed. During the remediation step, the agent ran a file-existence check (`ls`) on the same path. No other access occurred. The file was never modified, copied, moved or transmitted outside the local session.

Because the project ID appeared in the session transcript, the owner should take this exposure into account when deciding on CP00-001.

## CP00-001 exception for CP-03 (owner, 1 Jan 2027)
The owner granted a new temporary exception for CP00-001, limited to isolated, local, synthetic CP-03 development. It applies only to CP-03, permits no AI provider calls, real customer data or telephony execution, is not credential remediation or production security approval, expires upon CP-03 acceptance and does not extend automatically to any subsequent checkpoint. `GoogleLive/` and the credential files must not be accessed, read, modified or moved by the agent. The finding remains open and unremediated.
