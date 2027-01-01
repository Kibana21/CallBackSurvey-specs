# Checkpoint acceptance record — CP-02 (PROPOSED)

> **Accepted by the owner on 1 Jan 2027** (local synthetic development only). See [CP-02-acceptance.md](CP-02-acceptance.md) for the formal record and revision reconciliation. The evidence below is preserved as proposed.

| Item | Value |
|---|---|
| Checkpoint | **CP-02 — Customer intake and callback case management (F002, F003)** |
| Status | **Proposed — not accepted.** The implementation agent cannot accept a checkpoint (AGENTS.md §7). Owner decision required. CP-03 has not started. |
| Date | 1 Jan 2027 (local); refreshed after the UI redesign follow-up round |
| Baseline | CP-02A specification baseline approved by the owner on 31 Dec 2026: openapi 0.3.0-proposed, ADR-004 (accepted), ADR-017, ADR-018, data-classification 0.2.0, F002/F003 rev 0.4.0, plan 0.2.0. UI: design system "Harbour" 0.2.0 (approved 1 Jan 2027) |
| Scope | Local synthetic development only. No real data, AI provider, telephony, Redis/TaskIQ/relay, Docker or CI/CD. `GoogleLive/` was not accessed. |

## 1. Revision reviewed (content tree hashes via a temporary git index; no commit or staging by the agent)
| Repository | Base commit (owner's commit, 1 Jan 2027 08:46) | Content tree at evidence time | Uncommitted files |
|---|---|---|---|
| CallBackSurvey-specs | `2f91d6d` | `2a454cc89cdddeda914beae3987de1486cf1dbf3` (before this record's final rewrite) | design-system and evidence updates |
| CallBackSurvey-backend | `86bae5b` | `4eb520819993dc5253d07bd29f24ffe7c18a6dfa` | none |
| CallBackSurvey-frontend | `77d6fc1` | `56466d1a0b67c4d555fc3491dfa47c3ca809dbe3` | 45 (UI follow-up round) |

Recompute the trees at commit time. The owner's Next.js agent block in `CallBackSurvey-frontend/AGENTS.md` is preserved; the design-system section (§11) sits outside it.

## 2. Pre-implementation validation (CP-02A gate)
| Check | Command | Result |
|---|---|---|
| OpenAPI 3.1 (standalone, dev-only tool) | `uvx --from openapi-spec-validator==0.7.1 openapi-spec-validator --schema 3.1.0 04-contracts/openapi.yaml` | `OK` |
| OpenAPI lint (second opinion, dev-only) | `npx @redocly/cli@1.34.3 lint 04-contracts/openapi.yaml` | Valid; 3 style warnings on accepted CP-01 content, left unchanged |
| Contract/examples/schemas validator | scratch `validate_cp02a.py` (jsonschema 2020-12) | 62/62 checks passed; mutation checks rejected as expected |
| Decimal values | — | Decimals are pattern-validated strings (no JSON `number`); the UI renders them verbatim and collects them with `inputmode="decimal"` |

## 3. Final gate results (actual runs, 1 Jan 2027)
| Gate | Command | Result |
|---|---|---|
| Backend full gate | `make check` (ruff, format, mypy --strict, dependency allowlist, detect-secrets, pip-audit, tests) | **exit 0**. **349 passed**; 0 vulnerabilities; leak scan ok (log_lines=532, responses=451, audit_rows=2964) |
| Migration drift | `APP_ENV=test alembic check` (inside the suite) | No new upgrade operations; round-trip passes |
| Frontend full gate | `pnpm check` (gen:api, eslint, prettier, tsc, vitest, deps allowlist, audit, secret scan) | **exit 0**. **76 tests** passed; 0 vulnerabilities; secret scan ok |
| End-to-end + accessibility | `pnpm e2e` (Chromium; API 8001, issuer 8090, BFF 3000; schema `callbacksurvey_test`; per-run ephemeral keys) | **25 passed** (15 CP-01 + 5 CP-02 + 5 UI screenshot journeys); zero console CSP violations; leak scan ok (6 secret values checked) |
| Performance (AC-F002-019) | `make perf-intake` | **Target met** (§5; measured earlier on 1 Jan 2027, backend unchanged since) |
| Root-level failure under CSP | scripted check against the production build with the backend stopped (UI evidence, item 4) | Root error page: HTTP 500, 0 CSP violations, 0 axe serious/critical, no internals |

### 3a. CP-01 regression
All 24 CP-01 acceptance criteria (AC-F001-001..024) remain covered by their original tests, and all pass in the runs above:
- **Backend:** 195 CP-01 tests (3 adapted earlier for the registry-bound classification, the retired machine-client setting and the extended route inventory).
- **Frontend:** 45 CP-01 tests (error-boundary tests now pass Next.js 16.3 `retry`; navigation tests mock `usePathname`).
- **E2E:** 15 CP-01 tests (sign-out goes through the new account menu; axe and keyboard checks unchanged).

Totals:

| Suite | Total | CP-01 | CP-02 | UI design system |
|---|---|---|---|---|
| Backend | 349 | 195 | 154 | — |
| Frontend | 76 | 45 | 17 | 14 (VAC-01/VAC-04 static checks, class-merge regression) |
| E2E | 25 | 15 | 5 | 5 (screenshot journeys) |

## 4. Acceptance criteria → evidence (44 criteria: F002 ×28, F003 ×16)
Backend paths are relative to `CallBackSurvey-backend/tests`; frontend paths to `CallBackSurvey-frontend`. "…" repeats the file named in the row above.

| AC | Criterion (summary) | Evidence (tests) | Result |
|---|---|---|---|
| AC-F002-001 | Bound machine source submits a valid request; case created from the token-bound source | `integration/intake/test_intake_api.py::test_valid_request_creates_case_for_bound_source`; contract test | Pass |
| AC-F002-002 | Source identity cannot be supplied in the body | `…::test_source_cannot_be_supplied` (2) | Pass |
| AC-F002-003 | Unbound client, disabled source, ungranted program etc. denied before any write | `…::test_denials_before_any_write` (7 variants a–g, row counts + `access.denied` counts) | Pass |
| AC-F002-004 | Envelope and transport defects rejected (422/413/400/415) | `…::test_envelope_defects` (11), `…::test_transport_defects` (413/400/415) | Pass |
| AC-F002-005 | Variable defects rejected against the ACTIVE program schema with JSON pointers | `…::test_variable_defects` (5), `…::test_unsupported_program`; `unit/configuration/test_schema.py::test_validator_pointers_and_codes` (13) | Pass |
| AC-F002-006 | `survey_code` allow-list rules | `…::test_survey_code_rules` | Pass |
| AC-F002-007 | Identical replay returns the original receipt (200) | `…::test_identical_replay` | Pass |
| AC-F002-008 | Conflicting replay of the same reference rejected (409) | `…::test_conflicting_replay` (3) | Pass |
| AC-F002-009 | Concurrent identical/conflicting requests: exactly one case | `integration/intake/test_intake_concurrency_faults.py::test_concurrent_identical_requests` ({201:1, 200:19}), `::test_concurrent_conflicting_variants` | Pass |
| AC-F002-010 | Keyed HMAC fingerprint, no context in the hash | `…::test_fingerprint_is_keyed_and_contains_no_context`; `unit/core/test_crypto.py::test_fingerprint_is_keyed_canonical_hmac` | Pass |
| AC-F002-011 | Single-transaction write set (request, case, snapshot, assignment, event, outbox, audit) | `…::test_single_transaction_write_set` (deltas, envelope + payload schemas, single `xmin`) | Pass |
| AC-F002-012 | No default survey → PENDING_ASSIGNMENT | `…::test_pending_assignment` | Pass |
| AC-F002-013 | Fault at any of 6 points leaves nothing behind; retry succeeds | `…::test_fault_injection_leaves_nothing` (6 points incl. audit append; chain head unchanged; no orphans; retry 201, replay 200), `::test_fault_hook_refused_outside_test` | Pass |
| AC-F002-014 | Receipt states acceptance only; no call activity | `…::test_receipt_only_and_no_call_activity`; `unit/test_cp02_static_boundaries.py` (no outbound/provider imports; no runtime `call_attempts` writer) | Pass |
| AC-F002-015 | Source reads only its own cases (identical 404s) | `…::test_source_reads_only_own_cases` (7-key view, identical 404s, `/result` 404, 403 without read scope) | Pass |
| AC-F002-016 | Manual intake restricted to the staff member's scope and eligible programs | `…::test_manual_intake_scope`, `::test_manual_intake_disallowed_program`; E2E `e2e/cases.spec.ts` test 1 | Pass |
| AC-F002-017 | Source registry: register, replace grants, disable (audited) | `integration/sources/test_sources_api.py` (4 tests); E2E test 3 | Pass |
| AC-F002-018 | Sentinel PII never appears in logs, responses or audit | Suite-wide leak scans (backend + E2E); `integration/intake/test_log_hygiene.py`; `integration/cases/test_cases_api.py::test_masked_projections` | Pass |
| AC-F002-019 | Performance: p95 ≤ 500 ms for intake and case read | `scripts/perf_intake.py` via `make perf-intake` (§5) | Pass (target met) |
| AC-F002-020 | Different program payloads stored in the same tables | `…::test_different_programs_same_tables` | Pass |
| AC-F002-021 | New program structure added without schema change | `integration/db/test_cp02_schema.py::test_new_program_structure_without_schema_change` (third program `APPOINTMENT_CONFIRMATION`, nested object + array; `information_schema.columns` and `alembic_version` unchanged; `src/` unchanged) | Pass |
| AC-F002-022 | Schema evolution keeps v1 cases intact and pinned | `…::test_schema_evolution_compatibility_and_replay` (rows byte-identical; v1 schema validation by pinned hash; v1 SUPERSEDED, content unchanged) | Pass |
| AC-F002-023 | Replay after evolution: original receipt; v1-shaped new request rejected | same test: replay 200 with no new business rows; v1-shaped new request 422 `/variables/policy/riders`; v2 request pinned to v2 | Pass |
| AC-F002-024 | Loader refuses schemas outside the supported subset | `…::test_loader_refuses_invalid_documents`; `unit/configuration/test_schema.py::test_unsupported_schemas_refused` (10), `::test_validation_never_opens_a_socket`; unknown keys top-level/nested/array-item (`test_variable_defects`, unit, `test_nested_validation_pointers`) | Pass |
| AC-F002-025 | Nested validation errors carry precise pointers | `…::test_nested_validation_pointers` (9) | Pass |
| AC-F002-026 | No plaintext duplication of protected values outside the encrypted snapshot | `…::test_no_plaintext_duplication`; `unit/configuration/test_schema.py::test_masked_projection_holds_only_internal_values` | Pass |
| AC-F002-027 | API refuses to boot with missing/weak/equal keys or the retired setting | `process/test_boot_refusal_cp02.py` (6 variants: missing/malformed/short/equal keys, `AUTH_MACHINE_CLIENTS` set); `unit/core/test_config.py::test_retired_machine_clients_refused_for_api` | Pass |
| AC-F002-028 | Replay never bypasses current authorisation | `…::test_replay_never_bypasses_current_authorisation` | Pass |
| AC-F003-001 | Worklist scoped by market/source/permission | `integration/cases/test_cases_api.py::test_list_scope_isolation`, `::test_full_pages_when_scope_filters` | Pass |
| AC-F003-002 | Filters and stable cursor paging | `…::test_filters_and_stable_cursor` | Pass |
| AC-F003-003 | Lists and detail masked by classification | `…::test_masked_projections`; E2E test 1 | Pass |
| AC-F003-004 | Full context only with `case.read_context`; audited before disclosure | `…::test_context_retrieval` (audit before disclosure; forced audit failure → 503, decrypt not called); E2E test 2 | Pass |
| AC-F003-005 | Case status and attempt outcomes kept as separate dimensions | `…::test_dimensions_stay_separate`; `unit/cases/test_domain.py::test_no_attempt_driven_completion` | Pass |
| AC-F003-006 | Timeline shows all case events in order | `…::test_timeline`; E2E test 2 | Pass |
| AC-F003-007 | Cancel READY/PENDING_ASSIGNMENT with a structured reason (C5) | `…::test_cancel_ready_and_pending` (single `xmin`; free text → 422) | Pass |
| AC-F003-008 | Cancel during a live attempt → cancellation requested (202, C11) | `…::test_cancel_during_live_attempt` (202) | Pass |
| AC-F003-009 | Invalid-state, stale-version and concurrent cancels rejected; single winner | `…::test_cancel_rejections_and_race`; `unit/cases/test_domain.py::test_cancel_decision_table` (18); `test_intake_concurrency_faults.py::test_concurrent_cancels_single_winner` (one 200, nine 409) | Pass |
| AC-F003-010 | Snapshots, assignments and events are immutable (triggers) | `integration/db/test_cp02_schema.py::test_immutability_triggers` (11 statements); `unit/core/test_crypto.py` | Pass |
| AC-F003-011 | Unresolved assignment visible; case cannot start | `unit/cases/test_domain.py::test_start_guard`; `…::test_unresolved_assignment_visible`; E2E banner | Pass |
| AC-F003-012 | Repeated cancel rejected correctly, terminal checks first | `…::test_cancel_during_live_attempt` (repeat), `…::test_cancel_rejections_and_race`; `unit/cases/test_domain.py::test_terminal_and_flag_checks_precede_version_check` | Pass |
| AC-F003-013 | Context rendered generically from the schema; no program code in the UI | `tests/component/cp02-screens.test.tsx` (generic context, unseen schema); `tests/unit/no-program-code.test.ts` | Pass |
| AC-F003-014 | Manual intake form generated from the program schema | `tests/component/cp02-screens.test.tsx` (form controls, arrays, decimals, submission shape, server errors); `tests/unit/schema-form.test.ts`; E2E test 1 | Pass |
| AC-F003-015 | Manual-intake program listing respects scope | `…::test_manual_intake_program_listing` | Pass |
| AC-F003-016 | CP-02 screens keyboard-accessible, axe clean, navigation gated | `e2e/cases.spec.ts` (4 serial tests, axe on every screen), `e2e/accessibility.spec.ts` "CP-02 worklist and generated intake form keyboard reachability"; navigation gating component tests | Pass |

All 44: **Pass** in the runs of §3. Contract conformance: `contract/test_openapi_conformance.py::test_route_inventory_matches_contract` (implemented routes = CP-01 + CP-02 operations; CP-05/06/08 unrouted) and `::test_cp02_responses_validate_against_contract` (all 13 CP-02 operations, success and error responses validated against contract 0.3.0). In-house approach, no Schemathesis.

## 4a. UI/UX compliance ([design-system.md §7](../../../06-ui-ux/design-system.md#7-governance-mandatory-owner-direction-1-jan-2027) G-7)
- **Screens:** every CP-01 and CP-02 screen, plus the synthetic persona selector, built on the shared shell, tokens and `src/components/ui/` components. Details in [UI-redesign-evidence.md](UI-redesign-evidence.md).
- **Design-system extensions:** typography, tracking, radius and shadow tokens (§3). Root-level error-page behaviour documented (§2).
- **Tests:** `pnpm check` 76 passed, including the VAC-01/VAC-04 static checks and the class-merge regression. `pnpm e2e` 25 passed, with zero CSP violations and axe serious/critical = 0 on every checked screen.
- **Screenshots:** `CallBackSurvey-frontend/.local/screenshots/`, 62 PNGs at 1280/1440/1920 px, plus 1024/390 px for primary screens, including empty, error and dialog states. Inspected by eye.
- **VAC-01..VAC-10:** met. Known exceptions: the built-in Next.js 500 document (§9) and the local logo, pending the official asset.

## 5. Performance (AC-F002-019; NFR-PERF-003) — actual run, 1 Jan 2027
| Item | Value |
|---|---|
| Workload | 10 concurrent workers; 1,000 intakes (50% POST_SALE_VERIFICATION v1, 50% SERVICE_FOLLOW_UP v1); then 1,000 staff `GET /api/v1/callback-cases/{id}` |
| Transport / DB | Real uvicorn HTTP on loopback, single process; `callbacksurvey_test`; in-process rate limiter raised for the measurement |
| Machine | Apple M4 Max, 16 cores, 64 GiB; Darwin 25.3.0 arm64; Python 3.12.12; PostgreSQL 15.12 |
| Intake | p50 45.18 ms · **p95 52.23 ms** · p99 65.87 ms · max 99.29 ms · 0 errors · 214.8 req/s |
| Case GET | p50 32.49 ms · **p95 37.19 ms** · p99 49.59 ms · max 52.40 ms · 0 errors · 297.1 req/s |
| Target | p95 ≤ 500 ms — **met** (local laptop measurement; not an SLA) |

## 6. Demonstrations required by the owner
- **Different payloads, same structure:** insurance and service-follow-up cases share one endpoint and the same tables (AC-F002-020).
- **New fields without a core-table change:** a third program with a new nested structure is added as configuration only (AC-F002-021).
- **Replay after schema evolution:** identical v1 replay returns the original receipt; new v1-shaped requests are rejected; v2 requests are pinned to v2 (AC-F002-022/023).
- **UI:** every CP-01 and CP-02 screen is redesigned to the approved design system; screenshots are in `CallBackSurvey-frontend/.local/screenshots/` (`UI-redesign-evidence.md`).

## 7. Database migrations and seed
- Alembic 0006 (source registry), 0007 (configuration with guard triggers), 0008 (requests, cases, encrypted snapshots, assignments, case events, outbox, append-only triggers), 0009 (`call_attempts`).
- Applied to `callbacksurvey_test` by the tests, and to the development schema `callbacksurvey` (head `0009`).
- `make seed` loaded the synthetic CP-02 configuration (3 program versions, 1 survey placeholder, 2 sources).
- Sample review cases (§8) were created through the real intake API and UI. No database structure, role, schema or credential was created.

## 8. Local review instructions (services running as of 1 Jan 2027)
**Services:**
- **Frontend (production build):** http://localhost:3000. Start with `pnpm build && pnpm start`.
- **Backend API:** http://127.0.0.1:8001. Start with `make run`.
- **Synthetic issuer:** http://127.0.0.1:8090. Start with `make issuer`.

Port 8000 is not used. Sign in at http://localhost:3000 → **Sign in** → choose a persona.

**Personas**
| Persona | What to review |
|---|---|
| Synthetic Operations Officer (SG) | Callback cases (masked), **New synthetic intake** (both programs), Source systems (read) |
| Synthetic Supervisor | Case detail, **Show full context** (audited), Timeline, **Cancel case** |
| Synthetic Compliance Reviewer | Callback cases (read). Full context returns "not found" until review tasks exist (CP-06) |
| Synthetic Platform Admin | Source systems (register, grants, disable), Roles & permissions, Role assignments (grant/revoke), Audit integrity. Audit search is denied (SoD-003) |
| Synthetic Auditor / Group Auditor | Audit search, Audit integrity, read-only access areas (Group Auditor gets the role through an IdP group) |
| Synthetic Survey Maker / Checker | Home and My access only (survey features are later checkpoints) |
| Synthetic No Roles | Explicit "no areas available" state |

**Sample callback cases (development schema)**
| Reference | Created via | Program | State to look at |
|---|---|---|---|
| REVIEW-PSV-001 | Machine API (`SYNTH_SOURCE`) | POST_SALE_VERIFICATION | READY, survey assigned |
| REVIEW-PSV-002 | Machine API | POST_SALE_VERIFICATION (annual premium 1250.50, replacement) | READY; decimal shown verbatim in full context |
| REVIEW-PSV-003 | Machine API, then cancelled by the Supervisor (DUPLICATE_REQUEST) | POST_SALE_VERIFICATION | CANCELLED; timeline shows the cancellation |
| REVIEW-SFU-001 | Machine API | SERVICE_FOLLOW_UP | PENDING_ASSIGNMENT; "Assignment unresolved" banner |
| REVIEW-MAN-001 | Manual intake UI (Operations Officer, `SYNTH_MANUAL`) | POST_SALE_VERIFICATION | READY |

Older synthetic cases from earlier checks may also appear.

**Suggested CP-01 walkthrough**
1. While signed out, open http://localhost:3000/admin/audit and sign in as the **Auditor**: you return to that page (deep link).
2. As the Platform Admin, open **Role assignments → Grant role** and try to grant SURVEY_CHECKER to `synthetic:maker` with market SG. You get a separation-of-duties refusal.
3. Grant OPERATIONS_OFFICER to a new reference, then **Revoke assignment**. A reason is required.
4. Try granting a role to `synthetic:platform-admin`. Self-assignment is refused.
5. Open **Audit search** as the Platform Admin. It is forbidden.
6. As the Auditor, filter **Audit search** by action (e.g. `access.role_assignment.created`), then **Audit integrity → Verify chain**. The result is VALID, not anchored.
7. Use the account menu → **Sign out**. The back button shows no protected data.

**Suggested CP-02 walkthrough**
1. As the Operations Officer, open **Callback cases** and filter by status or reference. Open REVIEW-PSV-001: protected values show "Protected" and there is no full-context link.
2. **New synthetic intake:** submit empty to see field guidance, then submit each program. Re-submitting the same reference with identical content shows "already submitted"; changed content is refused.
3. As the Supervisor, open REVIEW-PSV-002 → **Show full context**. As the Auditor, confirm `case.context_viewed` in Audit search.
4. On REVIEW-SFU-001 (Supervisor), read the unresolved-assignment banner and the **Timeline**, then **Cancel case** with a reason. Open REVIEW-PSV-003 to see a completed cancellation.
5. As the Platform Admin, open **Source systems** → SYNTH_SOURCE to view grants. **Register source** adds a synthetic source; disabling a source takes effect on the next request, replays included.
6. Optional API demonstration: the session scratchpad script `review/seed_cases.py` submits the sample requests as `synthetic-source-client`. Re-running it returns 200 replays. It reads the machine-client secret from `.env.local` in memory and prints none.

**Tests:**
- Backend: `make check`.
- Frontend: `pnpm check`, then `pnpm e2e`. Stop the local services on 3000, 8001 and 8090 first; the harness starts its own against `callbacksurvey_test`.

## 9. Known limitations and risks
**Security and data**
- Local key custody is development-grade, and deleting a key is not guaranteed erasure (ADR-018). There is no KMS/HSM and no crypto-shred command.
- The shared database credential can bypass the immutability and append-only triggers (ADR-016).
- Outbox rows accumulate unpublished until the relay arrives (CP-06); `processed_events` is deferred (D-17).
- Business context is not SQL-searchable by design (ADR-017).
- The REV `case.read_context` T-level grant returns 404 until review tasks exist (CP-06).

**Infrastructure and testing**
- The rate limiter is in-process. E2E runs on Chromium only. Performance figures are from one local machine.
- Check-constraint names carry the naming-convention prefix twice (pre-existing CP-01 behaviour, cosmetic).

**UI**
- Next.js's built-in prerendered 500 document cannot carry a CSP nonce. Under the unchanged CSP it fails closed (no script runs; readable unstyled text; no internals), but it lacks `lang` and its Reload button needs JavaScript. The application's own root error page is verified clean (UI evidence, item 4).
- The organisation logo is a local recreation at the owner's request, for local review only, pending the authorised official asset.
- Long tables scroll horizontally at 1280–1440 px (by design).

**Defects found and fixed before acceptance**
- 0007 guard-trigger column reference.
- JSON `null` vs SQL NULL for an empty survey definition.
- Session time zone.
- Un-nonced prerendered not-found page.
- Radix modal scroll-lock `<style>`.
- Non-focusable table scroll region.
- `tailwind-merge` dropping colour classes next to the new type tokens.

None remain open.

## 10. Open items unchanged by CP-02
| Item | Status |
|---|---|
| CP00-001 (prototype credential) | **Unresolved.** The exception for isolated synthetic development **ends with CP-02**. Remediation is required before SPIKE-01 or CP-03. |
| Database least privilege, audit anchoring (OD-013), enterprise OIDC (OD-001) | Production blockers, open (CP-09) |
| OD-010 result fields, OD-015 rule table | CP-06 |

## 11. Owner decision
- [ ] CP-02 accepted for local synthetic development (date / owner)
- [ ] Not accepted — reasons:

CP-03 must not start before acceptance.
