# CP-02 implementation plan — Customer intake and callback case management (F002, F003)

| Item | Value |
|---|---|
| Revision | 0.2.0, 31 Dec 2026 (CP-02A finalisation). Rev 0.1.0 was approved with amendments on the same day. |
| Status | CP-02A baseline **approved** by the owner (31 Dec 2026). CP-02B–G **implemented** (1 Jan 2027); proposed acceptance record in `08-delivery/acceptance-evidence/CP-02/`. CP-02 is **not accepted** until the owner says so. |
| Prerequisites | CP-00 accepted with conditions; CP-01 accepted (local synthetic only) |
| Normative baseline | [openapi.yaml](../../04-contracts/openapi.yaml) 0.3.0-proposed; [program-schemas/](../../04-contracts/program-schemas/); [cp02-case-events.schema.json](../../04-contracts/event-schemas/cp02-case-events.schema.json); [examples/cp02/](../../04-contracts/examples/cp02/); [ADR-017](../../07-decisions/ADR-017-hybrid-relational-json-storage.md); [ADR-018](../../07-decisions/ADR-018-context-encryption-and-fingerprinting.md); ADR-004 (accepted); [F002 spec](../../05-features/F002-callback-intake/spec.md) / [AC](../../05-features/F002-callback-intake/acceptance-criteria.md) / [TC](../../05-features/F002-callback-intake/test-scenarios.md) rev 0.4.0; [F003 spec](../../05-features/F003-case-management/spec.md) / [AC](../../05-features/F003-case-management/acceptance-criteria.md) / [TC](../../05-features/F003-case-management/test-scenarios.md) rev 0.4.0; [data-classification.md](../../03-data/data-classification.md) 0.2.0; [logical-data-model.md](../../03-data/logical-data-model.md) "CP-02 physical model"; [access-control-model.md](../../02-architecture/access-control-model.md) §8; [audit-integrity.md](../../02-architecture/audit-integrity.md) §7 CP-02 additions |
| Not reopened | CP-00 and CP-01 scope, decisions, database configuration and security controls |

## 1. Summary
CP-02 delivers a vertical slice for any callback program:
- A registered, active, granted source submits a generic envelope with a program-specific JSON `variables` document.
- One PostgreSQL transaction validates the document against the program's versioned schema, fingerprints it with a keyed hash, pins an approved assignment (or PENDING_ASSIGNMENT) and stores an encrypted, immutable context snapshot with a masked projection. Case events, outbox records and audit are written in the same transaction.
- Staff work from masked views, read the context only with explicit permission (audited before disclosure), read a timeline and cancel cases (202 cancel-requested while an attempt is live).
- Administrators manage the source registry; operations officers use a schema-generated manual synthetic intake form.

Insurance (POST_SALE_VERIFICATION) and service follow-up (SERVICE_FOLLOW_UP) programs share the same API and tables.

Not introduced: Redis, TaskIQ, outbox relay, `processed_events`, Docker, CI/CD, Kubernetes, KMS/HSM/Vault, new database users/databases/schemas/credentials, monitoring infrastructure, calls, telephony, AI providers or real data.

## 2. Carried constraints (must not regress)
- All 24 F001 criteria and the CP-01 gates (`make check`, `pnpm check`, `pnpm e2e`, both leak scans) stay green.
- Database setup is unchanged:
  - `Call360_db`, schemas `callbacksurvey` / `callbacksurvey_test`, single credential `callbacksurvey_user` via `APP_DATABASE_URL`;
  - pinned `search_path`, test-target and destructive-operation guards;
  - no creation of databases, roles or schemas; Alembic migrations 0006–0009 only, forward-only in development.
- Audit only through `modules/audit/writer.py`, appended last in the same transaction, fail closed.
- Classification stays fail-closed, and staff and machine principals stay disjoint.
- `GoogleLive/` and its credential are never touched. CP00-001 stays open, and its exception ends with CP-02. No SPIKE-01, AI calls or real telephony.
- The agent does not commit, push or perform remote operations, and never writes the owner's `.env.local` files.
- **Port 8000 stays free** for the owner's other application. The API runs on **8001** (§8).

## 3. Approved decisions (owner, 31 Dec 2026) and amendments
| ID | Decision as approved | Amendment applied in CP-02A |
|---|---|---|
| D-01 | ADR-004 accepted | Product boundary text added (not a CRM/PAS/master; multiple independent cases per customer) |
| D-02 | Synthetic insurance field set; no DOB or agent attribution | The fields are **program-specific variables** in a nested JSON schema, never columns (ADR-017) |
| D-03 | Outcome enum, C1–C23 and projection shape approved; CP-02 implements C1, C2, C5, C11 | — |
| D-04 | 202 + `cancel_requested_at` | Repeats: 409 `ALREADY_CANCELLED` / `CANCEL_ALREADY_REQUESTED`, checked before the version, with **no** event/outbox/audit side effects |
| D-05 | Minimal `call_attempts`, test-factory only | No production path creates attempts |
| D-06 | Cancel + resubmit with a new reference; references stay consumed | — |
| D-07 | Envelope encryption, `CONTEXT_KEK` | Formats, generation, timing and limitations documented (ADR-018); no shred command; deleting a key is not guaranteed erasure |
| D-08 | HMAC-SHA-256 / RFC 8785 fingerprint, `DEDUPE_HMAC_KEY` | Replay compared using the original request's `hash_key_id`; replays are never re-validated against newer versions |
| D-09 | Trusted source/program synthetic markers; contact preferences → CP-08 | CP-02 registers synthetic sources only (`real_traffic_not_authorised`) |
| D-10 | Source vs staff projections; context via `/context` | Context decrypted only after authorisation and **audited before disclosure** (audit failure → 503, no data) |
| D-11 | Classification framework | Conservative: case-linked insurance attributes are CONFIDENTIAL; `external_reference_id` must be opaque and is not logged; controlled reason codes; no free-text cancel notes in CP-02 |
| D-12 | Audit context views, mutations, intake outcomes, denials | — |
| D-13 | `case_events` timeline | Responsibilities separated: timeline (`case_events`), accountability (`audit_events`), publication (`outbox_events`) |
| D-14 | Source registry; `AUTH_MACHINE_CLIENTS` retired | Grants are exact (program, market) pairs; replay never bypasses current source controls |
| D-15 | `jsonschema` runtime dependency; `cryptography` direct | No Schemathesis or other new framework; contract checks reuse the CP-01 in-house approach |
| D-16 | p95 ≤ 500 ms measured locally | Workload, concurrency, hardware and results recorded; a miss goes to the owner for an explicit decision |
| D-17 | `processed_events` deferred | — |
| D-18 | Manual intake through MANUAL sources | Source, program and market restrictions enforced server-side for submission, source selection and the eligible-program listing |
| **ADR-017** | *(new, owner direction)* Hybrid relational + JSON document storage | Applies to context now and to future survey definitions, question modules, rule conditions, conversation states and responses |

## 4. Design summary
Normative detail lives in the baseline documents listed above. Implementation-relevant points:

### 4.1 Backend modules (`src/callbacksurvey/`)
| Module | Responsibility |
|---|---|
| `modules/sources` | Registry, grants, identity-binding lookup (per request, no cache), CLI registration |
| `modules/configuration` | Program/survey/rule versions as JSONB documents; meta-schema validation on load; `jsonschema` validator with no retrieval, no coercion and `date`/`date-time` format checks only; classification map; masked-projection builder; assignment resolution; version immutability; `is_executable` guard |
| `modules/intake` | Pipeline in F002 spec (authorise → envelope → fingerprint → replay → validate → persist) |
| `modules/cases` | Case aggregate, transition table (C1–C23 encoded, C1/C2/C5/C11 reachable), snapshots, assignments, `case_events`, projections, queries with SQL scope predicates, keyset cursors, cancel |
| `modules/outbox` | Outbox writer (no relay) |
| `core/crypto` | KEK/DEK envelope (AES-256-GCM + AES key wrap), HMAC fingerprint, fail-closed key loading |

Routers: `api/routers/intake.py`, `cases.py`, `sources.py`. Modules talk only through service interfaces. Nothing program-specific (codes, field names, labels) appears in `src/`; it lives in seed fixtures only.

### 4.2 Data model
14 new tables in migrations 0006–0009 (logical-data-model.md "CP-02 physical model").
- **Relational columns:** operational fields only.
- **JSONB:** `program_versions.input_schema` / `classification_map`, `survey_versions.definition_document` (null in CP-02), `assignment_rule_versions.rule_document`, `case_context_snapshots.masked_projection`, `case_events.payload`, `outbox_events.envelope`.
- **Encrypted document:** `case_context_snapshots.ciphertext`.

A new program is configuration data only (AC-F002-021).

### 4.3 Frontend (`CallBackSurvey-frontend`)
| Route | Content | Permission |
|---|---|---|
| `/cases` | Worklist (filters status/program/market/source/reference, cursor paging, masked) | `case.read` |
| `/cases/[id]` | Summary (operational fields, pinned assignment, reason codes, cancellation, "SLA not set"), generic `context_summary` renderer ("Protected" for masked leaves), Timeline tab, unresolved-assignment banner, "Show context" (server-side fetch, `no-store`) for `case.read_context`, cancel dialog (reason-code select) | `case.read` (+ `case.read_context`, `case.cancel`) |
| `/cases/new` | Manual synthetic intake: program/source pickers from `listManualIntakePrograms`; form generated from the input schema (fieldsets for objects, add/remove rows for arrays, native constraints); no insurance-specific code | `case.create` |
| `/admin/sources`, `/admin/sources/[id]`, `/admin/sources/new` | Registry list/detail/register, grants, enable/disable with reason codes | `source.read` / `source.admin` |

BFF mutation handlers `/bff/cases/[id]/cancel`, `/bff/manual-callback-requests`, `/bff/sources`, `/bff/sources/[id]/program-grants`, `/bff/sources/[id]/status` reuse the CP-01 Origin + CSRF guard. Types are regenerated from contract 0.3.0. No new frontend dependencies. No Survey Studio, attempt, review or telephony screens.

## 5. Implementation batches
| Batch | Content | Exit criteria |
|---|---|---|
| **CP-02A — Specification finalisation** | **Done** (this revision): contract 0.3.0, program schemas, event schemas, examples, ADR-017/018, data model, classification, source authorisation, F002/F003 specs/AC/TC, traceability, register updates | **Owner approves the CP-02A baseline** |
| CP-02B — Local port, source registry and machine identity | (1) Default API port 8001 in `.env.example`, Makefile help, frontend `.env.example` and the Playwright web-server config (owner action O-2). (2) Migration 0006; `sources` module; classification rework; `require_source`; source API + CLI; retire `AUTH_MACHINE_CLIENTS` with boot refusal; audit actions | AC-F002-003 (a,b,e,f), -017, -027 (machine-clients part); all F001 tests green (AC-F001-004 re-pointed to registered sources) |
| CP-02C — Minimal configuration model | Migration 0007; `configuration` module; meta-schema loader; validator and error mapping; masked-projection builder; assignment resolution; immutability triggers; seed extension (both programs, v2 APPROVED, sources) | AC-F002-005, -006, -024, -025 (unit level); AC-F003-010 (configuration part) |
| CP-02D — Intake | Migration 0008; `core/crypto`; `intake`; case creation; `case_events` + `outbox`; fault hook (test only); concurrency | AC-F002-001..016, -018, -020..028 |
| CP-02E — Case management API | Migration 0009; list/detail/source view/timeline/context/cancel; transition table; test-only attempt factory | AC-F003-001..012, -015 |
| CP-02F — Frontend | Screens and BFF handlers in §4.3; generic context renderer; schema-driven form; component tests | AC-F003-013, -014 |
| CP-02G — Hardening and evidence | Extend the CP-01 in-house contract conformance tests to the CP-02 operations (route inventory + response-schema validation + all `examples/cp02` fixtures); Playwright + axe; leak-scan extension; performance run; full CP-01 regression; proposed acceptance record in `08-delivery/acceptance-evidence/CP-02/` | AC-F002-019, AC-F003-016; `make check`, `pnpm check`, `pnpm e2e` exit 0 |

Each batch ends with green local gates and a short evidence note. The owner may review after any batch.

## 6. Traceability
FR → AC → TC mapping is in [traceability-matrix.md](../traceability-matrix.md) rev 0.3.0. There are 12 CP-02 FRs (FR-INT-001..007, FR-CASE-001..005), 28 F002 ACs and 16 F003 ACs. Every AC maps to at least one FR or NFR, and every FR to at least one AC. NFR-SEC-001/-002/-003, NFR-REL-001, NFR-PERF-003 and NFR-ACC-001 have CP-02 criteria.

## 7. Dependencies
- Backend runtime: **+ `jsonschema`** (already locked as a dev dependency; promoted to runtime); **`cryptography`** declared directly (already locked through `pyjwt[crypto]`). `make security` is run after the change.
- Frontend: none. No Schemathesis.

## 8. Owner actions and timing
| # | Action | When | Notes |
|---|---|---|---|
| O-1 | Approve the CP-02A baseline | Now | Gate for CP-02B |
| O-2 | API port 8001. Your currently running session already uses 8001 through process environment variables. To make it permanent, set `API_PORT=8001` in the backend `.env.local` and `BACKEND_BASE_URL=http://127.0.0.1:8001` in the frontend `.env.local` | Before CP-02B (or whenever convenient) | The agent changes only the `.env.example` defaults and the Playwright config in CP-02B. Port 8000 is never used by the stack again |
| O-3 | **Remove `AUTH_MACHINE_CLIENTS` from the backend `.env.local`** | **When CP-02B lands** (the agent will notify you at that moment); from then on the API refuses to boot while it is set | Do not remove it earlier: the CP-01 build still needs it until CP-02B replaces it |
| O-4 | Add `CONTEXT_KEK` and `DEDUPE_HMAC_KEY` to the backend `.env.local`, in the format and with the generation command in ADR-018 | Before running the API locally after CP-02D (tests use ephemeral keys and need nothing from you) | Two different values; never shared or reused |
| O-5 | CP00-001 remediation | Before SPIKE-01 or CP-03 | The exception expires with CP-02 |

## 9. Risks, deviations and limitations
| Item | Note |
|---|---|
| Local key custody | Development-grade: plaintext env file on the developer machine; no rotation or HSM. Key deletion is not guaranteed erasure (backups and copies). Production custody is CP-09/OD-012 (ADR-018). |
| Shared DB credential bypasses triggers | Same acknowledged limitation as audit (ADR-016); triggers give tamper resistance, not tamper-proofing. |
| Context is not SQL-searchable | By design (ADR-017). Worklists filter on operational columns only; reporting on context fields needs a governed projection decision. |
| Supported schema subset | Deliberately narrow (no `number`, no deep nesting). Extending it is a contract change. |
| Unpublished outbox growth | Rows accumulate until CP-06; negligible with synthetic data. The drain decision is made at CP-06. |
| Factory-only attempts | Under `tests/` only; a static check enforces this. |
| REV `case.read_context` (T) unusable before CP-06 | By design (no review tasks yet). |
| Deviation D-17 | `processed_events` deferred. |
| Performance | Local laptop only; not an SLA. |
| Validation limits of CP-02A | Contract and examples were validated with `jsonschema` (2020-12) and a reference-resolution check. A full OpenAPI 3.1 meta-validation tool is not installed; adding one would need approval. |

## 10. Definition of done (CP-02)
- Every batch is in scope with no extras, and the mapped ACs are demonstrated by tests that pass locally.
- `make check`, `pnpm check` and `pnpm e2e` exit 0. The migration round-trip on `callbacksurvey_test` passes, `alembic check` shows no drift, and leak scans are clean.
- Implementation equals contract 0.3.0.
- Evidence (commands, versions, outputs, exit codes, hardware, limitations) is recorded in `08-delivery/acceptance-evidence/CP-02/`.
- **Owner approval is required; the agent never marks CP-02 accepted.**
