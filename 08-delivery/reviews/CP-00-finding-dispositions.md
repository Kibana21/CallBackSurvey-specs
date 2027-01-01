# CP-00 finding-disposition register

| Item | Value |
|---|---|
| Baseline | 0.2.0-proposed (31 Dec 2026) |
| Source | [CP-00-spec-review.md](CP-00-spec-review.md) (57 findings) |
| Status | CP-00 accepted with conditions on 31 Dec 2026 ([acceptance record](../acceptance-evidence/CP-00-acceptance.md)). Statuses below are unchanged by that acceptance. Approvals due at CP-00 exit are given by the acceptance record; approvals due at later checkpoints remain pending. CP00-001 remains unresolved under a limited exception. |

**Disposition key:** **Resolved** (no owner decision needed); **Resolved — owner approval pending** (specs changed, owner must accept); **Partially resolved**; **Deferred** (deadline = target checkpoint start); **Open — owner action**.

Totals: Deferred: 23; Open — unresolved security finding: 1; Partially resolved: 11; Resolved: 7; Resolved — owner approval pending: 15

| ID | Sev | Disposition | Resolution | Rationale | Target / deadline | Affected files | Owner approval still required |
|---|---|---|---|---|---|---|---|
| CP00-001 | Critical | Open — unresolved security finding | No change to the credential file or GoogleLive prototype (retained unmodified at owner's direction; not accessed since the no-access instruction; one historical partial read during the initial review, before that instruction, is disclosed in CP-00-remediation.md §10). Retention is not permission to use. Credentials-hygiene rules, local secret-scan gate (ADR-015), prohibition on agent use; SPIKE-01 requires separately approved test credentials. CP-00 may only proceed with an owner-recorded gate exception limited to isolated synthetic development (CP-01/CP-02). | Remediation (rotate/revoke) is an owner action; the specs can only constrain use. | CP-00 exit (remediation or owner-recorded synthetic-only exception); remediation before SPIKE-01 or any real-provider use | 02-architecture/security-architecture.md, 05-features/F001-security/spec.md, 08-delivery/checkpoints/SPIKE-01.md, CP-00.md, README.md | Yes |
| CP00-002 | Critical | Resolved — owner approval pending | Added CP-01 operations: health live/ready, /me, permissions, roles, role-assignments (list/create/get/revoke), audit-events, audit-integrity verifications; shared parameters, headers, responses and problem codes. | Direction 8; unblocks CP-01 without inventing endpoints. | CP-00 exit | 04-contracts/openapi.yaml, 04-contracts/README.md | Yes (contract approval) |
| CP00-003 | Critical | Partially resolved | CP-01 ADRs aligned to owner directions and marked 'owner direction received'; ADR approval moved from CP-01 scope to the CP-00 exit gate. | Formal acceptance is still the owner's act. | CP-00 exit | 07-decisions/ADR-001,002,003,011,012,013,014, index.md, 08-delivery/checkpoints/CP-00.md, CP-01.md | Yes (formal acceptance) |
| CP00-004 | High | Deferred | Interim: BEH-001/BEH-002 forbid a human-officer claim and require AI disclosure; persona name, voice, accent and brand folded into OD-002. | Compliance/brand decision. | CP-03 | 01-requirements/conversation-behaviour-requirements.md, 07-decisions/index.md | Yes |
| CP00-005 | High | Resolved — owner approval pending | ADR-013: single enterprise organisation with an organisation scope dimension on all scoped records; no SaaS multitenancy. | Direction 4. | CP-00 exit | 07-decisions/ADR-013, 02-architecture/access-control-model.md, 03-data/*, 00-product/scope.md | Yes (formal acceptance) |
| CP00-006 | High | Deferred | Unchanged; minimum CP-02 field set (DOB, policy/application no., agent ref, purchase date, term, is_replacement) to be agreed with classification. | Privacy/data-minimisation decision. | CP-02 | 04-contracts/survey-schemas/program-input.schema.json (future) | Yes |
| CP00-007 | High | Partially resolved | Structure applied: INCOMPLETE is a run status only; outcome PASS/REVIEW/ESCALATE/UNVERIFIABLE or null; proposed rule table rewritten; enums updated in all contracts. | Direction 11; rule table is a compliance decision (OD-015). | CP-02 (enum shape confirmation); CP-06 (rule table) | 01-requirements/compliance-policy-baseline.md, 03-data/state-machines.md, data-dictionary.md, 04-contracts/openapi.yaml, webhook and program-output schemas, golden dataset | Yes |
| CP00-008 | Medium | Deferred | Unchanged; FR for human handoff/opt-out to be added. | Belongs to conversation elaboration. | CP-04 | — | Yes |
| CP00-009 | Medium | Resolved | Role-play tips retained as Test Lab scenario metadata. | Direction 14. | — | 05-features/F012-test-lab/spec.md, 01-requirements/functional-requirements.md (FR-QA-001), 09-testing/test-strategy.md | No |
| CP00-010 | Low | Deferred | Unchanged; reviewer capacity estimate with OD-004. | Needs volumes. | CP-06 | — | Yes |
| CP00-011 | High | Partially resolved | SPIKE-01 defined (8 questions, timebox, constraints, outputs); ADR-005/007, conversation-engine and voice-runtime marked provisional pending its report; CP-04 prerequisite added. | Direction 15; results not yet available. | Before CP-04 | 08-delivery/checkpoints/SPIKE-01.md, roadmap.md, CP-04.md, ADR-005, ADR-007, 02-architecture/conversation-engine.md, voice-runtime.md | Yes (spike scope and timebox) |
| CP00-012 | Medium | Resolved — owner approval pending | ADR-011: TaskIQ + Redis retained as target execution architecture; PostgreSQL authoritative; transactional outbox written from CP-02; outbox relay (publication only) + TaskIQ workers + Redis deployed together at first checkpoint needing async tasks (planned CP-06); no custom job framework. | Direction 3 as clarified 31 Dec 2026. | CP-00 exit | 07-decisions/ADR-011, ADR-002, ADR-003, 02-architecture/solution-architecture.md, 02-architecture/backend-architecture.md, 02-architecture/deployment-architecture.md, roadmap.md, CP-02/05/06.md | Yes (formal acceptance) |
| CP00-013 | Medium | Resolved — owner approval pending | ADR-012 and frontend-architecture: Next.js BFF, OIDC code + PKCE, server-side PostgreSQL sessions, __Host- HttpOnly cookie, CSRF, synthetic auth local/test only. | Direction 5; session lifetimes remain OD-001. | CP-00 exit | 07-decisions/ADR-012, 02-architecture/frontend-architecture.md, security-architecture.md | Yes (session lifetimes) |
| CP00-014 | Medium | Partially resolved | S3-compatible abstraction and local emulator stated for CP-05; cloud remains OD-012. | Not needed for CP-01. | CP-09 | 02-architecture/solution-architecture.md, deployment-architecture.md | Yes (OD-012) |
| CP00-015 | Medium | Deferred | Noted in deployment architecture as a CP-05 elaboration item. | Depends on SPIKE-01. | CP-05 | 02-architecture/deployment-architecture.md | No |
| CP00-016 | Low | Resolved — owner approval pending | Python 3.12 pinned in ADR-001; SDK compatibility checked in SPIKE-01. | Determinism. | CP-00 exit | 07-decisions/ADR-001, solution-architecture.md | Yes (formal acceptance) |
| CP00-017 | Low | Partially resolved | SSE proposed for staff live views. | Final choice with CP-05 elaboration. | CP-05 | 02-architecture/frontend-architecture.md | No |
| CP00-018 | High | Resolved — owner approval pending | Case lifecycle rewritten as transition table C1–C23 with guards, permissions, checkpoints and flags (cancel_requested_at, attention_reason, evaluation_error, SLA). | Direction 11. | CP-02 (approval) | 03-data/state-machines.md, logical-data-model.md, openapi.yaml (cancel_requested_at, 202) | Yes |
| CP00-019 | High | Resolved — owner approval pending | Case effective outcome projection defined; unresolved validated findings never erased by later attempts; exposed as effective_outcome. | Direction 11; aggregation is a compliance rule (OD-015). | CP-02 (shape), CP-06 (rule) | 03-data/state-machines.md §5, compliance-policy-baseline.md, openapi.yaml, webhook schema | Yes |
| CP00-020 | High | Resolved — owner approval pending | audit-integrity.md + ADR-014: record structure, JCS/SHA-256 chain, DB grants and trigger, same-transaction fail-closed writes, chain-head locking, verification API/CLI, checkpoints, independent anchoring before production; CP-01 ACs. | Direction 7; anchoring mechanism OD-013. | CP-00 exit (design); CP-09 (anchoring) | 02-architecture/audit-integrity.md, ADR-014, F001 AC/TC, NFR-AUD-001 | Yes |
| CP00-021 | Medium | Resolved | Review task state machine and projections to case status and API review_status defined. | Direction 11. | — | 03-data/state-machines.md §6, F010 spec | No |
| CP00-022 | Medium | Resolved | Attempt lifecycle transition table A1–A11 with terminal/live definitions. | Clarity. | — | 03-data/state-machines.md §2 | No |
| CP00-023 | Medium | Deferred | Interim default recorded in OD-011 (cancel + resubmit with new reference). | Product/compliance decision. | CP-02 | 07-decisions/index.md | Yes |
| CP00-024 | Medium | Deferred | Unchanged; keyed hash + RFC 8785 canonicalisation noted in contracts README. | CP-02 design. | CP-02 | 04-contracts/README.md | No |
| CP00-025 | Medium | Resolved | Envelope gained aggregate_type, aggregate_id, aggregate_version (required). | Needed for CP-02 outbox ordering/dedupe. | — | 04-contracts/event-schemas/domain-event.schema.json, 03-data/event-catalogue.md, logical-data-model.md | No |
| CP00-026 | Medium | Deferred | Unchanged; noted in state-machines §7. | CP-03 design. | CP-03 | 03-data/state-machines.md | No |
| CP00-027 | Medium | Deferred | Unchanged; flagged in security-architecture. | Security/privacy decision. | CP-02 | 02-architecture/security-architecture.md | Yes |
| CP00-028 | High | Partially resolved | Survey metadata (title, product, channel, tags, focus) added to schema and example; full redesign (blocks, rubric, gates, predicates, translations) deferred. | Do not elaborate CP-03 detail now. | CP-03 | 04-contracts/survey-schemas/survey-definition.schema.json, examples/survey-definition.json | Yes (rubric semantics) |
| CP00-029 | High | Deferred | Example's semantic defects documented as known debt in contracts README. | Fix with fact registry in CP-03. | CP-03 | 04-contracts/README.md | No |
| CP00-030 | High | Deferred | Deadline recorded in conversation-engine tools section. | CP-04 design. | CP-04 | 02-architecture/conversation-engine.md | No |
| CP00-031 | High | Resolved — owner approval pending | ADR-008, FR-ASN-001, F005, conversation-engine, compliance baseline: assignment selects an approved survey version; composition at authoring time; conditional applicability within survey. | Direction 10. | CP-00 exit | 07-decisions/ADR-008, 01-requirements/functional-requirements.md, 05-features/F005, 02-architecture/conversation-engine.md, compliance-policy-baseline.md, business-workflows.md, glossary.md | Yes (formal acceptance) |
| CP00-032 | Medium | Resolved — owner approval pending | ADR-009, conversation-engine, FR-CON-003, FR-EVAL-002, F009, data model: in-call flags candidates; post-call evaluation authoritative; human review separate; disagreement recorded. | Direction 12. | CP-00 exit | 07-decisions/ADR-009, conversation-engine.md, functional-requirements.md, F009 spec, logical-data-model.md, data-dictionary.md | Yes (formal acceptance) |
| CP00-033 | Medium | Deferred | BEH-003 retains mirroring among approved languages with English + original storage; approved set pending OD-005. | Compliance decision. | CP-03 | 01-requirements/conversation-behaviour-requirements.md | Yes |
| CP00-034 | Medium | Deferred | SPIKE-01 question 7 gathers evidence. | Depends on spike. | CP-05 | 08-delivery/checkpoints/SPIKE-01.md | Yes |
| CP00-035 | Medium | Resolved — owner approval pending | conversation-behaviour-requirements.md (BEH-001..013, BEH-020..026); FR-CON-006, FR-VOC-005, AC/TC-F006-006, AC/TC-F007-005. | Direction 14. | CP-04/CP-05 (BEH-026 decision) | 01-requirements/conversation-behaviour-requirements.md, functional-requirements.md, F006/F007 specs and AC/TC, traceability-matrix.md | Yes (confirm BEH set, BEH-026) |
| CP00-036 | High | Deferred | Listed in contracts README known debt. | CP-02 elaboration. | CP-02 | 04-contracts/README.md | Yes |
| CP00-037 | High | Resolved — owner approval pending | Complete permission catalogue (37 permissions, enforcement checkpoint each); case.cancel and missing permissions added. | Direction 6. | CP-00 exit | 02-architecture/access-control-model.md §3 | Yes (OD-014) |
| CP00-038 | Medium | Resolved — owner approval pending | Proposed 202 + cancel_requested_at for live attempts, consistent across state machine, contract and README. | Removes the 409 vs flag contradiction. | CP-02 | 03-data/state-machines.md, 04-contracts/openapi.yaml, README.md | Yes |
| CP00-039 | Medium | Deferred | Listed in contracts README known debt. | CP-02 elaboration. | CP-02 | 04-contracts/README.md | Yes (test marker) |
| CP00-040 | Medium | Deferred | Folded into OD-010. | Compliance decision. | CP-06 | 07-decisions/index.md | Yes |
| CP00-041 | Low | Partially resolved | CP-01 operations have tailored responses, Retry-After, 400/415; CP-02 operations still generic. | CP-01 priority. | CP-02 | 04-contracts/openapi.yaml | No |
| CP00-042 | Low | Deferred | Listed in contracts README known debt. | CP-02 elaboration. | CP-02 | 04-contracts/README.md | No |
| CP00-043 | High | Resolved — owner approval pending | Role × permission × scope matrix (7 roles × 37 permissions, O/S/T levels), scope semantics, SoD rules SOD-001..004, matrix-conformance AC. | Direction 6. | CP-00 exit | 02-architecture/access-control-model.md, personas.md, F001 AC-005/007 | Yes (OD-014) |
| CP00-044 | Medium | Deferred | Unchanged. | Privacy register for CP-02 masking. | CP-02 | — | Yes |
| CP00-045 | Medium | Deferred | Added to OD-003 and SPIKE-01 prerequisites. | Required before any real-provider test. | Before SPIKE-01 | 07-decisions/index.md, 08-delivery/checkpoints/SPIKE-01.md | Yes |
| CP00-046 | Medium | Deferred | Unchanged. | Compliance-owned. | CP-03 | — | Yes |
| CP00-047 | Medium | Deferred | Folded into OD-002. | Compliance decision. | CP-05 | 07-decisions/index.md | Yes |
| CP00-048 | High | Partially resolved | Minimal CP-02 configuration tables named in logical data model; detailed elaboration due before CP-02. | Prevent CP-03 rework. | CP-02 | 03-data/logical-data-model.md | No |
| CP00-049 | Medium | Deferred | Unchanged. | CP-03 release evidence. | CP-03 | — | Yes |
| CP00-050 | Medium | Resolved | Dependencies corrected: F007 +F001; F011 +F009,F010; F013 +F002. | Consistency. | — | 05-features/F007, F011, F013 specs | No |
| CP00-051 | Low | Deferred | Unchanged. | Pilot planning. | CP-09 | — | Yes |
| CP00-052 | High | Partially resolved | F001 rewritten: 24 measurable Given/When/Then ACs and 24 procedural TCs; F002/F003 deferred to pre-CP-02; others at their checkpoint. | Direction 9; CP-01 priority. | CP-02 (F002/F003); each later CP | 05-features/F001-security/acceptance-criteria.md, test-scenarios.md, spec.md | Yes (approve F001 ACs) |
| CP00-053 | High | Partially resolved | F001 FRs map to multiple ACs covering every clause; other features keep 1:1 until elaborated. | CP-01 priority. | Each later CP | 08-delivery/traceability-matrix.md | No |
| CP00-054 | High | Resolved | Traceability matrix now has NFR, BEH, golden-scenario and system-test sections; ST-001..009 IDs; golden scenarios carry tests[]. | Direction 9. | — | 08-delivery/traceability-matrix.md, 09-testing/test-scenarios/system-tests.md, golden-datasets/synthetic-scenarios.json, test-strategy.md | No |
| CP00-055 | High | Resolved — owner approval pending | prototype-delta.md updated with v0.2.0 dispositions and owner confirmations. | Direction 14. | CP-00 exit | 08-delivery/reviews/prototype-delta.md | Yes (confirm removals/BEH set) |
| CP00-056 | High | Resolved | Root google-live-requirements.md and screenshots/README.md carry SUPERSEDED banners; 99-references/prototype/README.md filled; README authority section. | Direction 13; content preserved. | — | google-live-requirements.md, screenshots/README.md, 99-references/prototype/README.md, README.md | No |
| CP00-057 | Low | Partially resolved | 08-delivery/reviews/ created. Tag v0.2.0-proposed, commit CLAUDE.md and meaningful commit messages are owner git actions (agent does not commit). | No commits without instruction. | CP-00 exit | 08-delivery/reviews/ | Owner action |

## CP-02 pre-start update (CP-02A, 31 Dec 2026)
The owner approved decisions D-01..D-18 with amendments on 31 Dec 2026 ([CP-02 plan](../plans/CP-02-implementation-plan.md) §3). This table supersedes the statuses above for the listed findings. The CP-02A specification baseline (contract 0.3.0-proposed, ADR-017/018, F002/F003 rev 0.4.0, classification register 0.2.0) awaits owner approval before implementation.

| ID | New disposition | Where resolved |
|---|---|---|
| CP00-006 | Resolved — owner decision D-02 | program-schemas/POST_SALE_VERIFICATION.v1; data-classification.md §3 |
| CP00-007 | Enum shape confirmed (D-03); rule table remains CP-06 (OD-015) | state-machines.md §3–5; openapi `Outcome` |
| CP00-018 / CP00-019 | Approved (D-03); CP-02 implements C1, C2, C5, C11 | state-machines.md §1, §5; F003 spec |
| CP00-023 | Resolved for CP-02 — D-06 (cancel + resubmit; reference stays consumed) | F003 spec; OD-011; ADR-004 |
| CP00-024 | Resolved — D-08 / ADR-018 | ADR-018; F002 spec |
| CP00-027 | Resolved for local development — D-07 / ADR-018; production custody OD-012/CP-09 | ADR-018; security-architecture.md |
| CP00-036 | Resolved — 9 new CP-02 operations | openapi.yaml 0.3.0-proposed |
| CP00-038 | Approved — D-04 | openapi `cancelCase`; F003 spec |
| CP00-039 | Resolved — D-09 (trusted source/program markers; contact preferences → CP-08) | access-control-model.md §8; openapi |
| CP00-041 | Resolved — tailored shared responses and 9 new codes | openapi.yaml; contracts README |
| CP00-042 | Resolved — D-10 (`SourceCaseView` vs `CaseDetail`) | openapi.yaml |
| CP00-044 | Resolved — register rev 0.2.0 (approval with the baseline) | data-classification.md |
| CP00-048 | Resolved — minimal configuration model (JSONB documents, ADR-017) | logical-data-model.md "CP-02 physical model" |
| CP00-052 / CP00-053 | Resolved — F002 (28) and F003 (16) measurable criteria with atomic FR coverage | F002/F003 acceptance-criteria.md, traceability-matrix.md |
| ADR-004 | Accepted (D-01) | ADR-004 |
| CP00-001 | **Unchanged — open.** The exception covers isolated synthetic development only until the end of CP-02 | CP-00 acceptance |

