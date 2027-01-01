# Checkpoint acceptance record — CP-02 (PROPOSED)

| Item | Value |
|---|---|
| Checkpoint | **CP-02 — Customer intake and callback case management (F002, F003)** |
| Status | **Proposed — not accepted.** The implementation agent cannot accept a checkpoint (AGENTS.md §7). Owner decision required. |
| Date | 1 Jan 2027 (local) |
| Baseline | CP-02A specification baseline approved by the owner on 31 Dec 2026: openapi 0.3.0-proposed, ADR-004 (accepted), ADR-017, ADR-018, data-classification 0.2.0, F002/F003 rev 0.4.0, plan 0.2.0 |
| Scope | Local synthetic development only. No real data, AI provider, telephony, Redis/TaskIQ/relay, Docker or CI/CD. `GoogleLive/` was not accessed. |

## 1. Revision reviewed (content tree hashes; temporary git index; no commit made)
| Repository | Base commit | Content tree at evidence time |
|---|---|---|
| CallBackSurvey-specs | `6444503` | `dfc71760440bd87552c65dd38b18fd96d3949fbb` (before this record and the status edits made with it) |
| CallBackSurvey-backend | `4cdec31` | `7b2cea29532ee51f172d1924cc0ffcbd7864e623` (computed before the final two tests and the `SPECS_REVISION` update; recompute at commit time) |
| CallBackSurvey-frontend | `61d155a` | `f5d3825f6db6bbaec5c3543bb3c4c3d2ef685512` |

The pre-existing owner change to `CallBackSurvey-frontend/AGENTS.md` (the Next.js agent block) was preserved untouched.

## 2. Pre-implementation validation (CP-02A gate)
| Check | Command | Result |
|---|---|---|
| OpenAPI 3.1 (standalone, dev-only tool) | `uvx --from openapi-spec-validator==0.7.1 openapi-spec-validator --schema 3.1.0 04-contracts/openapi.yaml` | `OK` |
| OpenAPI lint (second opinion, dev-only) | `npx @redocly/cli@1.34.3 lint 04-contracts/openapi.yaml` | Valid; 3 style warnings on accepted CP-01 content (no `license`; health endpoints without 4xx) — left unchanged |
| Contract/examples/schemas validator | scratch `validate_cp02a.py` (jsonschema 2020-12) | 62/62 checks passed; mutation checks rejected as expected |
| Decimal values | — | Confirmed: decimals are pattern-validated strings (no JSON `number` in the subset); UI renders verbatim and collects with `inputmode="decimal"`. Documented in program-schemas README and ADR-017 |

## 3. Final gate results (actual runs)
| Gate | Command | Result |
|---|---|---|
| Backend full gate | `make check` (ruff, format, mypy --strict, dependency allowlist, detect-secrets, pip-audit, tests) | **exit 0** (final run). **349 passed**; 0 vulnerabilities; leak scan ok (log_lines=532, responses=451, audit_rows=2964); secrets baseline unchanged |
| Backend additional tests | `tests/unit/test_cp02_static_boundaries.py`, `tests/integration/intake/test_log_hygiene.py` | 3 passed; included in the final `make check` above |
| Migration drift | `APP_ENV=test alembic check` | `No new upgrade operations detected.` Round-trip (downgrade base → upgrade head) passes in `test_round_trip_and_no_drift` |
| Frontend full gate | `pnpm check` (gen:api, eslint, prettier, tsc, vitest, deps allowlist, audit, secret scan) | **exit 0** (final run). 62 tests passed; 0 vulnerabilities; secret scan ok |
| End-to-end + accessibility | `pnpm e2e` (Chromium; API on 8001, issuer 8090, BFF 3000; schema `callbacksurvey_test`) | **20 passed** (15 CP-01 + 5 CP-02); leak scan ok (browser responses 1655 lines, 6 secret values checked) |
| Performance (AC-F002-019) | `make perf-intake` | **Target met** — see §5 |

### 3a. CP-01 regression
All 24 CP-01 criteria remain covered by their original tests, which all pass: the 195 CP-01 backend tests (3 adapted to the registry-bound classification, the retired machine-client setting and the extended route inventory), 45 CP-01 frontend tests and 15 CP-01 E2E tests. Backend total 349 = 195 CP-01 + 154 CP-02; frontend 62 = 45 + 17; E2E 20 = 15 + 5.

## 4. Acceptance criteria → evidence (44 criteria)
Backend paths are relative to `CallBackSurvey-backend/tests`; frontend paths to `CallBackSurvey-frontend`.

| AC | Evidence (tests) | Result |
|---|---|---|
| AC-F002-001 | `integration/intake/test_intake_api.py::test_valid_request_creates_case_for_bound_source`; contract test | Pass |
| AC-F002-002 | `…::test_source_cannot_be_supplied` (2) | Pass |
| AC-F002-003 | `…::test_denials_before_any_write` (7 variants a–g, row counts + `access.denied` counts) | Pass |
| AC-F002-004 | `…::test_envelope_defects` (11), `…::test_transport_defects` (413/400/415) | Pass |
| AC-F002-005 | `…::test_variable_defects` (5), `…::test_unsupported_program`; `unit/configuration/test_schema.py::test_validator_pointers_and_codes` (13) | Pass |
| AC-F002-006 | `…::test_survey_code_rules` | Pass |
| AC-F002-007 | `…::test_identical_replay` | Pass |
| AC-F002-008 | `…::test_conflicting_replay` (3) | Pass |
| AC-F002-009 | `integration/intake/test_intake_concurrency_faults.py::test_concurrent_identical_requests` ({201:1, 200:19}), `::test_concurrent_conflicting_variants` | Pass |
| AC-F002-010 | `…::test_fingerprint_is_keyed_and_contains_no_context`; `unit/core/test_crypto.py::test_fingerprint_is_keyed_canonical_hmac` | Pass |
| AC-F002-011 | `…::test_single_transaction_write_set` (deltas, envelope + payload schemas, single `xmin`) | Pass |
| AC-F002-012 | `…::test_pending_assignment` | Pass |
| AC-F002-013 | `…::test_fault_injection_leaves_nothing` (6 points incl. audit append; chain head unchanged; no orphans; retry 201, replay 200), `::test_fault_hook_refused_outside_test` | Pass |
| AC-F002-014 | `…::test_receipt_only_and_no_call_activity`; `unit/test_cp02_static_boundaries.py` (no outbound/provider imports; no runtime `call_attempts` writer) | Pass |
| AC-F002-015 | `…::test_source_reads_only_own_cases` (7-key view, identical 404s, `/result` 404, 403 without read scope) | Pass |
| AC-F002-016 | `…::test_manual_intake_scope`, `::test_manual_intake_disallowed_program`; E2E `e2e/cases.spec.ts` test 1 | Pass |
| AC-F002-017 | `integration/sources/test_sources_api.py` (4 tests); E2E test 3 | Pass |
| AC-F002-018 | Suite-wide leak scans (backend + E2E); `integration/intake/test_log_hygiene.py`; `integration/cases/test_cases_api.py::test_masked_projections` | Pass |
| AC-F002-019 | `scripts/perf_intake.py` via `make perf-intake` (§5) | Pass (target met) |
| AC-F002-020 | `…::test_different_programs_same_tables` | Pass |
| AC-F002-021 | `integration/db/test_cp02_schema.py::test_new_program_structure_without_schema_change` (third program `APPOINTMENT_CONFIRMATION`, nested object + array; `information_schema.columns` and `alembic_version` unchanged; `src/` unchanged) | Pass |
| AC-F002-022 | `…::test_schema_evolution_compatibility_and_replay` (rows byte-identical; v1 schema validation by pinned hash; v1 SUPERSEDED, content unchanged) | Pass |
| AC-F002-023 | same test: replay 200 with no new business rows; v1-shaped new request 422 `/variables/policy/riders`; v2 request pinned to v2 | Pass |
| AC-F002-024 | `…::test_loader_refuses_invalid_documents`; `unit/configuration/test_schema.py::test_unsupported_schemas_refused` (10), `::test_validation_never_opens_a_socket`; unknown keys top-level/nested/array-item (`test_variable_defects`, unit, `test_nested_validation_pointers`) | Pass |
| AC-F002-025 | `…::test_nested_validation_pointers` (9) | Pass |
| AC-F002-026 | `…::test_no_plaintext_duplication`; `unit/configuration/test_schema.py::test_masked_projection_holds_only_internal_values` | Pass |
| AC-F002-027 | `process/test_boot_refusal_cp02.py` (6 variants: missing/malformed/short/equal keys, `AUTH_MACHINE_CLIENTS` set); `unit/core/test_config.py::test_retired_machine_clients_refused_for_api` | Pass |
| AC-F002-028 | `…::test_replay_never_bypasses_current_authorisation` | Pass |
| AC-F003-001 | `integration/cases/test_cases_api.py::test_list_scope_isolation`, `::test_full_pages_when_scope_filters` | Pass |
| AC-F003-002 | `…::test_filters_and_stable_cursor` | Pass |
| AC-F003-003 | `…::test_masked_projections`; E2E test 1 | Pass |
| AC-F003-004 | `…::test_context_retrieval` (audit before disclosure; forced audit failure → 503, decrypt not called); E2E test 2 | Pass |
| AC-F003-005 | `…::test_dimensions_stay_separate`; `unit/cases/test_domain.py::test_no_attempt_driven_completion` | Pass |
| AC-F003-006 | `…::test_timeline`; E2E test 2 | Pass |
| AC-F003-007 | `…::test_cancel_ready_and_pending` (single `xmin`; free text → 422) | Pass |
| AC-F003-008 | `…::test_cancel_during_live_attempt` (202) | Pass |
| AC-F003-009 | `…::test_cancel_rejections_and_race`; `unit/cases/test_domain.py::test_cancel_decision_table` (18); `test_intake_concurrency_faults.py::test_concurrent_cancels_single_winner` (one 200, nine 409) | Pass |
| AC-F003-010 | `integration/db/test_cp02_schema.py::test_immutability_triggers` (11 statements); `unit/core/test_crypto.py` | Pass |
| AC-F003-011 | `unit/cases/test_domain.py::test_start_guard`; `…::test_unresolved_assignment_visible`; E2E banner | Pass |
| AC-F003-012 | `…::test_cancel_during_live_attempt` (repeat), `…::test_cancel_rejections_and_race`; `unit/cases/test_domain.py::test_terminal_and_flag_checks_precede_version_check` | Pass |
| AC-F003-013 | `tests/component/cp02-screens.test.tsx` (generic context, unseen schema); `tests/unit/no-program-code.test.ts` | Pass |
| AC-F003-014 | `tests/component/cp02-screens.test.tsx` (form controls, arrays, decimals, submission shape, server errors); `tests/unit/schema-form.test.ts`; E2E test 1 | Pass |
| AC-F003-015 | `…::test_manual_intake_program_listing` | Pass |
| AC-F003-016 | `e2e/cases.spec.ts` (4 serial tests, axe on every screen), `e2e/accessibility.spec.ts` "CP-02 worklist and generated intake form keyboard reachability"; navigation gating component tests | Pass |

Contract conformance: `contract/test_openapi_conformance.py::test_route_inventory_matches_contract` (implemented routes = CP-01 + CP-02 operations; CP-05/06/08 unrouted) and `::test_cp02_responses_validate_against_contract` (all 13 CP-02 operations, success and error responses validated against contract 0.3.0). In-house approach, no Schemathesis.

## 5. Performance (AC-F002-019; NFR-PERF-003) — actual run, 1 Jan 2027
| Item | Value |
|---|---|
| Workload | 10 concurrent workers; 1,000 intakes (50% POST_SALE_VERIFICATION v1, 50% SERVICE_FOLLOW_UP v1); then 1,000 staff `GET /api/v1/callback-cases/{id}` (masked CaseDetail) |
| Transport / DB | Real uvicorn HTTP on loopback, single process; `callbacksurvey_test`; in-process rate limiter raised for the measurement |
| Machine | Apple M4 Max, 16 cores, 64 GiB; Darwin 25.3.0 arm64; Python 3.12.12; PostgreSQL 15.12 (Homebrew) |
| Intake | p50 45.18 ms · **p95 52.23 ms** · p99 65.87 ms · max 99.29 ms · 0 errors · 214.8 req/s |
| Case GET | p50 32.49 ms · **p95 37.19 ms** · p99 49.59 ms · max 52.40 ms · 0 errors · 297.1 req/s |
| Target | p95 ≤ 500 ms — **met** (local laptop measurement; not an SLA) |

## 6. Demonstrations required by the owner
- **Different payloads, same structure:** insurance and service-follow-up cases accepted by the same endpoint into the same tables (AC-F002-020; E2E test 1).
- **New fields without core-table change:** a third program with a new nested structure is added as configuration data only; the column inventory and Alembic version are unchanged (AC-F002-021).
- **Replay after schema evolution:** v2 activated; identical v1 replay returns the original receipt with no new business rows; new v1-shaped requests are rejected; v2 requests are pinned to v2 (AC-F002-022/023).

## 7. Database migrations and seed
- Alembic 0006 (source registry), 0007 (configuration with guard triggers), 0008 (requests, cases, encrypted snapshots, assignments, case events, outbox, append-only triggers), 0009 (`call_attempts`).
- Applied to `callbacksurvey_test` by the tests, and to the development schema `callbacksurvey` with `make migrate` (head `0009`).
- `make seed` loaded the synthetic CP-02 configuration (3 program versions, 1 survey placeholder, 2 sources) from `seed/synthetic-cp02.json` plus the specs program schemas.
- No databases, roles, schemas or credentials were created.

## 8. Local run instructions
1. **Done at the owner's request (1 Jan 2027):** in the backend `.env.local`, `AUTH_MACHINE_CLIENTS` was removed, and `CONTEXT_KEK`, `DEDUPE_HMAC_KEY` (independent random 32-byte keys, different key ids, never displayed) and `API_PORT=8001` were added; the file stays mode 600.
2. **Done at the owner's request:** in the frontend `.env.local`, `BACKEND_BASE_URL` was set to `http://127.0.0.1:8001`.
3. Start the stack:
   - backend: `make issuer`, then `make run` (API on http://127.0.0.1:8001);
   - frontend: `pnpm dev` (http://localhost:3000).
   - Port 8000 is not used.
4. Sign in as a synthetic persona:
   - **Operations Officer** → *New synthetic intake* (generated form; try both programs), *Callback cases*;
   - **Supervisor** → case detail, *Show full context* (audited), *Timeline*, *Cancel case*;
   - **Platform Admin** → *Source systems*.
5. Tests:
   - backend: `make check`;
   - frontend: `pnpm check`, then `pnpm e2e` (free ports 3000/8001/8090 first; the harness uses ephemeral keys and needs nothing from your env files);
   - performance: `make perf-intake`.

## 9. Known limitations and risks
- Local key custody is development-grade, and deleting a key is not guaranteed erasure (ADR-018). There is no KMS/HSM and no crypto-shred command.
- The shared database credential can bypass the immutability and append-only triggers (ADR-016; tamper resistance, not tamper-proofing).
- Outbox rows accumulate unpublished until the relay arrives (planned CP-06); `processed_events` is deferred (D-17).
- Business context is not SQL-searchable by design (ADR-017). Worklists filter on operational columns only.
- The REV `case.read_context` T-level grant returns 404 until review tasks exist (CP-06).
- Check-constraint names carry the naming-convention prefix twice; this pre-existing CP-01 behaviour is kept for consistency (cosmetic).
- The rate limiter is in-process (CP-01 limitation). E2E runs on Chromium only. Performance figures are from a single local machine.
- Fixed during implementation (found by the new tests, before acceptance):
  - a guard-trigger column-reference defect in 0007;
  - JSON `null` vs SQL NULL for an empty survey definition;
  - session time zone, now pinned to UTC.

  None of these remain open.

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
