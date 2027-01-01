# CP-03 Milestone 1 (CP-03B backend, CP-03C frontend) — evidence for owner review

Date: 1 Jan 2027. Status: **Proposed for owner review. Not an acceptance record; CP-03 is not accepted and Milestone 2 has not started.** Prepared by the implementation agent. Nothing was staged, committed or pushed in any repository.

Specs: working tree on `a80e3a7` (uncommitted CP-03A baseline plus the additions listed in §7). Backend: working tree on `86bae5b`. Frontend: working tree on `3446573`.

CP00-001: worked under the owner's temporary CP-03-only exception ([CP-03-owner-decisions.md](../../reviews/CP-03-owner-decisions.md) §8). `GoogleLive/` and the credential files were not opened, listed, read, moved or modified. No AI provider call, real customer data or telephony. The finding is still open and unremediated.

## 1. How this milestone was built (reconciliation)
The Milestone 1 instruction was submitted more than once, and a background agent from an earlier conversation had started CP-03B. It was stopped at the owner's request and its work was reviewed, not discarded.

| Kept from the earlier partial work | Review result |
|---|---|
| `migrations/versions/0010_config_lifecycle.py` | Sound. Extended with three integrity triggers the data model requires (authorship only while DRAFT; deferred check that reviews and lifecycle events reference an existing version). |
| `modules/configuration/models.py`, `validation.py`, `diff.py`, `faults.py`; additions to `core/errors.py`, `audit/actions.py`, `core/testdb_ops.py`, `api/middleware.py` | Kept unchanged apart from one added exemption for the body-less `validate` operations. |
| Test schema had an earlier 0010 applied | Downgraded to 0009 and re-upgraded with the final file; `alembic check` reports no drift. |
| Duplicate criteria | None: the refinement criteria were written once (AC-F004-081..091, AC-F005-042..043). The coverage script confirms 91/91 and 43/43 with unique ids. |

Written after the reconciliation: the lifecycle service, read models, API schemas and router, all backend tests, and the whole frontend batch.

## 2. What was delivered
**Backend (CP-03B)**
- Migration `0010_config_lifecycle` (authoring columns, `program_document`, REJECTED and WITHDRAWN states, replaced guard functions, one draft and one candidate per artefact, `test_only` check, authors, reviews with evidence, lifecycle events, triggers).
- One lifecycle service for programs and rule sets: create draft (empty, copied, carry-forward), save with optimistic lock and authorship, validate, **atomic Submit for approval**, approve (no author can approve; bound to the content hash), return, cancel submission, discard, publish with supersession, retire. A program version and its initial rule set move together as a release bundle.
- One validation pipeline (PRG-001..005, -007, -008, -009, -012; ASN-001, -004, -008, -015), one difference service, release evidence, reviews inbox and detail, version history.
- 33 contract operations routed (programs 8, program lifecycle 7, rule sets 5, rule-set lifecycle 7, history and differences 4, reviews 2), each with its contract permission and per-object scope (outside scope: 404).

**Frontend (CP-03C)**
- Shared components: `ui/dialog` (the two existing dialogs migrated to it), lifecycle status vocabulary, `ui/disclosure-group`, `ui/validation-summary`, `ui/diff-view`, `ui/list-row`.
- Navigation groups Review (Approvals) and Program setup (Programs), permission-gated; Authoring entries are not shown until their milestones.
- Program setup: program list and "New program"; Overview (details, verification required, manual intake); Customer fields (structured editor: groups, repeating groups, lists, text, choice, whole number, decimal, yes/no, date; required or optional; data protection label; sharing limit; read-only technical definition); History (versions, what changed, full history, technical details).
- Approvals: inbox (To do, Decided), review page (what you are approving, accepted items, changes, parts of the release, technical details), approve, return to author, publish.
- Business status labels on the operations screens (owner refinement F-2).

## 3. Commands run and actual results (final code)
| Command | Where | Result |
|---|---|---|
| `make check` (ruff, ruff format, mypy --strict, dependency allowlist, detect-secrets, pip-audit, ruff S, pytest) | backend | **exit 0**; mypy: no issues in 177 files; pip-audit: no known vulnerabilities; **392 passed** (349 before Milestone 1 + 43 new); leak scan ok |
| `alembic downgrade 0009`, `upgrade head`, `check` with `APP_ENV=test` | backend, schema `callbacksurvey_test` | round-trip succeeded; "No new upgrade operations detected" |
| `alembic upgrade head`; `callbacksurvey seed synthetic` | backend, schema `callbacksurvey` (development) | 0009 → 0010 applied; seed reported 0 new rows (CP-02 seed rows kept) |
| `pnpm check` (gen:api, eslint, prettier, tsc, vitest, dependency allowlist, audit, secret scan) | frontend | **exit 0**; **119 passed** (76 before + 43 new); no known vulnerabilities; secret scan ok |
| `pnpm e2e` (Playwright, Chromium, test schema, own API, issuer and BFF) | frontend | **exit 0; 33 passed** (25 CP-01/CP-02 + 6 Milestone 1 journeys + 2 screenshot journeys); zero CSP violations; axe serious/critical = 0 on every visited screen; leak scan ok |
| Contract and schema validation script (read-only; session scratchpad) | specs | 0 errors: 124 operations on 108 paths (97 CP-03); 195 references resolve; 27 pre-existing operations unchanged; 18 JSON Schema files meta-checked; 39 examples valid; 7 of 7 defective documents rejected; criteria coverage 91/91 and 43/43 |
| SHA-256 of both `.env.local` files before and after | both repos | identical (files were hashed, never opened for viewing or edited) |

Earlier end-to-end runs in this session failed and were fixed; they are listed in §6 because two of them were real defects.

## 4. Criteria: executed in Milestone 1
"Executed" means a test that ran and passed in the runs of §3. Where a criterion says "each type", only **programs and version-1 rule sets** were executed; modules, profiles and surveys follow in Milestone 2 and version-2 rule sets in Milestone 3. No criterion is claimed as complete for CP-03.

| Criterion | Executed part | Test |
|---|---|---|
| AC-F004-001, -055 | Program creation, metadata round-trip, refusals by persona and scope | `test_create_program_metadata_and_refusals` |
| AC-F004-002, -003 | Supported constructs validate; defect table PRG-001..005; Submit blocked with the report | `test_cp03_validation_diff.py`, `test_defective_schema_blocks_submit` |
| AC-F004-004, AC-F005-043 | New optional field published with no structural change; earlier case unchanged; request with the new field accepted; case pending `NO_ACTIVE_SURVEY_VERSION`; placeholder survey untouched | `test_add_field_submit_approve_publish_then_intake`; e2e walkthrough |
| AC-F004-005 (a)–(e) | PRG-007 ×4, PRG-008; acknowledgement required; recorded in evidence | `test_compatibility_warnings_and_missing_rule_set`, `test_compatibility_report` |
| AC-F004-007 | Carry-forward, PRG-009, bundle submit, approve and publish in one transaction | lifecycle tests |
| AC-F004-026, -034, -035, -039 | Atomic Submit, state path, refused commands, rework as a new version, cancel, discard | lifecycle tests |
| AC-F004-036 | Database refuses content changes, deletes, truncation and forbidden transitions, including REJECTED and the new guarded columns | `test_cp03_schema.py` |
| AC-F004-037, -038, -065 | No author (of any bundle member) can approve; `access.denied` audited; approval bound to the content hash | `test_no_author_can_approve_and_approval_is_bound_to_content` |
| AC-F004-040, -070 | Immutable evidence with validation report, difference summary, authors; stored `test_only`; notice on the review screen | lifecycle tests; component and e2e |
| AC-F004-041, -045 | One live version at every instant; concurrent saves and publishes; no partial change | `test_lifecycle_concurrency.py` |
| AC-F004-044, -066 | Persona matrix for program and rule-set operations; machine token refused; program-scoped maker sees nothing of another program | lifecycle tests |
| AC-F004-046 | One audit row per version per command, one lifecycle event per transition, safe details, chain verifies | lifecycle and concurrency tests |
| AC-F004-053 | Route inventory equals the 33 Milestone 1 operations; every response validated against the contract | `test_openapi_conformance.py`, `tests/support/cp03.check` |
| AC-F004-054 | CP-01 and CP-02 suites unchanged and green; migration round-trip; no drift; leak scans | §3 |
| AC-F004-063, -064 | Faults after freeze, evidence, first event, second member and inside the audit append commit nothing; bundle never half-approved or half-live | fault tests |
| AC-F004-027, -028, -067 | History, differences in both directions, reproducible content hash (program versions) | `test_history_differences_inbox_and_scope` |
| AC-F004-048, -050, -051, -078, -080 | Structured editor writes the expected definition; explicit states; gated navigation; findings link to and focus the field; author actions only; read-only non-drafts | `tests/unit/program-fields.test.ts`, `tests/component/cp03-m1.test.tsx`, design-system tests, e2e |
| AC-F004-081 (F-1) | Groups and order; gating; undelivered workspaces not linked | component and e2e |
| AC-F004-082 (F-2) | Label table one-to-one; no raw status code on the case list or case detail; filter still sends the code | `labels.test.ts`, e2e |
| AC-F004-084 (F-4) | 512 KiB limit on program and rule-set draft saves (413, nothing echoed) | `test_draft_document_size_limit` |
| AC-F004-085 (F-5) | Program side: limits and verification flag stored, validated, part of the hash; sharing control in Program setup | backend and component tests |
| AC-F004-087 (F-7) | At 390 px: notice, no enabled editing control, no author actions, no overflow | component and e2e |
| AC-F004-088 (F-8) | Milestone 1 walkthrough measured for information: **21 required actions** (maker 14, checker 7), see `.local/m1-walkthrough-actions.json`. The approver part is 7 actions; the approved mockup lists 7 (steps 5–11 of journey 7). No journey baseline is set in Milestone 1. | e2e |
| AC-F004-089 (F-9) | Program overview and version history built from drawn patterns and shared components only | design-system tests, screenshots |
| AC-F004-090 (F-10) | No role, database or schema DDL; migrations 0001–0010 in one chain; no runtime dependency added; no program-specific name or prototype path in `src/`; environment files unchanged | `test_cp03_static_boundaries.py`, §3 |
| AC-F004-091 (F-11) | This table and §3 | — |

**Not executed (planned for later batches):** AC-F004-006, -008 (rule conditions), -009..-025, -029..-033 (other types), -042, -043 (all five types), -047 (survey journey), -049, -052, -056..-062, -068, -069, -071..-077, -079, -083, -086; every F005 criterion except AC-F005-043 (its CP-03B part). Calculated fields are deliberately blocked with `PRG-006` until the condition engine exists (CP-03D).

## 5. UI/UX compliance (G-7)
- Design-system extensions recorded in [design-system.md](../../../06-ui-ux/design-system.md) §4.1 (built list and `ui/list-row`). No new token, theme, library or runtime dependency.
- Design-system tests extended (shared dialog only, extension components present, version states only through the status vocabulary) and never weakened; they caught a raw button in the first version of the editor, which became `ui/list-row`.
- Screenshots: `CallBackSurvey-frontend/.local/screenshots/` (111 files): 23 new captures of the Milestone 1 screens at 1280, 1440 and 1920 px, with 1024 and 390 px for the program list, overview, customer fields, history changes, inbox and review, plus the dialogs and the blocked, read-only, not-found and auditor states. **Inspected by eye at 1440 px:** customer fields, submit dialog, review, history changes, approvals inbox, case list (also at 1280 px); **at 390 px:** customer fields. The others were checked by the automated assertions only.
- Two things changed after inspection: a truncated option in the sharing control, and the case-list status column, which the longer business labels had widened (the label now wraps).

## 6. Defects found by the gates and fixed
1. Contrast failure on the small "Ref. code" text of findings (axe, serious). Fixed.
2. A new field kept the placeholder internal name `new_field`, which is what a sending system would have to send. Its name now follows the label until the first save.
3. Draft author actions were still offered at 390 px. Now hidden there (F-7).
4. Carry-forward from a returned version copied no survey selection. Fixed (it copies that version's own selection).
5. **Found by the owner in the first walkthrough:** drafting the insurance program led to a refused submission with nothing in Approvals, because its seeded version 2 was already approved and had no review record. Fixed in the interface (see open point 9) with an end-to-end test of that exact path.
6. While fixing lint in my tests, an auto-fix removed four unrelated suppression comments from existing CP-01/CP-02 test files. Those four files were restored to their committed state; nothing else in them had changed.

## 7. Specification changes made in this milestone
- Recorded the CP00-001 exception consistently (README, roadmap, finding dispositions, owner decisions, CP-03.md).
- Added AC-F004-081..091, AC-F005-042..043 and their scenarios; CP-03-traceability §9.
- design-system.md §4.1 note (built components, `ui/list-row`).
- No change to the contract, the JSON Schemas or the data-model document.

## 8. Open points for the owner
| # | Point | What was done for now |
|---|---|---|
| 1 | **Contract gap:** `ReleaseEvidence` has no `test_only` field, but AC-F004-040 and -070 expect it in the evidence. | Stored in the database evidence; not returned by the API. Needs a contract addition or a criterion change. |
| 2 | Data-model document names artefact types `MODULE`, `PROFILE`, `RULE_SET`; the contract uses `QUESTION_MODULE`, `CONVERSATION_PROFILE`, `ASSIGNMENT_RULE_SET`. | Contract values implemented. The document should be corrected. |
| 3 | Data model: change note 500 characters, authors by `principal_id`; contract: comment 1000 characters, opaque actor references. | Contract followed (1000; `principal:<id>` references as in the audit log). |
| 4 | `ASN-005` (survey must have a live or approved version at freeze) conflicts with `ASN-015` and refinement F-12. | F-12 applied: a warning, never a block. Reconcile the wording at CP-03G. |
| 5 | AC-F004-055 (a) "market outside the organisation's markets": no market register exists. | Enforced through the caller's scope (404 outside it). |
| 6 | People are opaque references in the API; the mockups show names. | The interface shows "You" or "Colleague ab12". A name lookup needs a decision. |
| 7 | Test scenarios of rule sets are stored from migration 0012 (CP-03G). | Milestone 1 returns an empty list and refuses a non-empty one (422) rather than dropping it. |
| 8 | Survey selection is read-only in the Milestone 1 interface (carried forward with the program version); retire and the standalone rule-set decisions exist in the API only. | Editing arrives with CP-03H. |
| 9 | The seeded `POST_SALE_VERIFICATION` version 2 is APPROVED with no review record (CP-02 seed), so it is not in the Approvals inbox and blocks a new submission for that program until it is published or retired through the API. | **Fixed after the owner's first walkthrough hit it (1 Jan 2027):** Approvals now also lists approved versions that have no review record, the program page offers Publish to an approver, and the author sees up front why another version cannot be submitted. Covered by a new end-to-end journey. The CP-03 fixture set publishes version 2 (Milestone 2). |
| 10 | Field order in the editor follows the stored document order, which PostgreSQL JSONB does not preserve as authored. | Shown as stored. Author-controlled ordering would need an explicit order list (a schema decision). |
| 11 | Retire of a live program version: "in use" is interpreted as "an active source is still granted the program". | Confirm or restate the rule. |
| 12 | Validation results are computed on demand, not cached against `row_version`. | Revisit with the performance criterion (CP-03I). |
| 13 | Rule-set authoring code lives in `modules/configuration` for now. | It moves to `modules/assignment` when that module is created in CP-03G, as the plan states. |

## 9. Risks and limits
- Local, synthetic and test-only. No approval given here is a production or compliance approval.
- The shared database credential can bypass the immutability triggers (ADR-016).
- The development schema `callbacksurvey` is now at revision 0010 (forward-only).
- The end-to-end run needed ports 3000, 8001 and 8090; the three demo services this session had started earlier were stopped for it and restarted afterwards.

## 10. Corrections at the close of Milestone 1 and acceptance record (1 Jan 2027)

The owner approved the Milestone 1 evidence on 1 Jan 2027 subject to targeted corrections, with the instruction: "If the corrections pass and no material new blocker is discovered, record Milestone 1 as accepted under this instruction and proceed directly to Milestone 2."

| Correction | What was done | Test |
|---|---|---|
| `test_only` in release evidence | Added to the `ReleaseEvidence` contract (required, read-only), returned by the API, shown on the review and history screens | `test_release_evidence_returns_test_only`; component and e2e |
| Author-controlled order of customer fields and groups | Explicit `field_order` in the versioned program document (not JSON property order); Move up / Move down; kept through save, reload, new version, publish, previews and intake forms; technical names and schema hash unchanged; documents without it behave as before | `test_field_order_is_explicit_and_survives_the_lifecycle`; `tests/unit/m1-corrections.test.ts`; `e2e/program-zorder.spec.ts` (AC-F004-092) |
| Seeded Post-sale verification version | The seeded approved version is published by the ordinary Publish command from the documented synthetic fixture loader (`seed/synthetic-cp03.json`). No approval record was invented and no lifecycle state was edited. Existing cases and pinned versions are unchanged; both synthetic programs support normal authoring | `test_fixture_set_is_loaded_through_the_lifecycle` |
| Specification reconciliation | Artefact type names, change-note length (1000), actor references, release evidence, ASN-005 / ASN-015 / F-12: a program or rule may reference a deliberately not-yet-executable survey (warning; cases wait); missing, invalid, unauthorised or incompatible configuration is an error. No automatic reassignment of waiting cases | `test_cp03_validation_diff.py`, `test_publish_is_checked_against_the_programs_that_can_select_the_survey` |
| People shown by name | Names from the existing sign-in identity where available; stable identifiers kept for audit; safe fallback; no directory or integration added | component tests (AC-F004-094) |
| Program retirement | Refused while an active source grant, an unresolved case or a live dependency exists; history, snapshots and version references untouched | `test_retirement_keeps_grants_cases_and_history_intact` (AC-F004-093) |
| Scope | Singapore only; no market administration; validation caching and performance deferred; Milestone 3 functions left in Milestone 3 | — |

Regression after the corrections: backend `make check` exit 0, 395 passed; frontend `pnpm test` 127 passed. The browser suite was confirmed on the final Milestone 2 code: `pnpm e2e` exit 0, 49 passed, including every Milestone 1 journey and `program-zorder.spec.ts` (the first three runs after the corrections had failures, all in tests or in the change summary, fixed before that run).

**Acceptance record.** The corrections passed and no material new blocker was found. **Milestone 1 is recorded as accepted under the owner's instruction of 1 Jan 2027.** This is not acceptance of CP-03. Still open from §8 for the owner: durable person names (item added in M2-evidence §9), and the items marked for Milestone 3.

## Gate
Milestone 1: accepted under the owner's instruction of 1 Jan 2027 (see §10). CP-03 is not accepted.
