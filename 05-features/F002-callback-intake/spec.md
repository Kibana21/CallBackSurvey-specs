# F002 — Callback intake and source registration

Status: Proposed — CP-02A final draft (rev 0.4.0, 31 Dec 2026), owner approval pending | Checkpoint: CP-02 | Business requirement(s): BR-001, BR-014 | Dependencies: F001 | Decisions: ADR-004, ADR-017, ADR-018; CP-02 plan D-01..D-18

## Objective
Receive authenticated upstream requests for any callback program, validate their program-specific context, and create exactly one case per (source, external reference), with no direct dial.

## Scope and exclusions
- **In scope:** the generic envelope and intake API for every program; a seeded synthetic configuration; manual synthetic intake through a MANUAL source using the same pipeline; the source registry with machine identity binding.
- **Out of scope:**
  - program/schema authoring UI (CP-03+); configuration is seeded data in CP-02;
  - the result API (CP-06), contact preferences (CP-08) and webhooks (CP-09);
  - real sources or real data; production SSO or telephony.

## Interfaces / UI
- API: `POST /api/v1/callback-requests`, `POST /api/v1/manual-callback-requests`, `GET /api/v1/manual-intake/programs`, and source registry operations under `/api/v1/sources` (openapi 0.3.0-proposed).
- UI: manual intake form generated from the program schema; source registry administration.
- Responses: 201 new, 200 identical replay, 409 conflict, 422 validation, 401/403 denied, 413/415/400 transport errors.

## Functional requirements
| ID | Statement |
|---|---|
| FR-INT-001 | Register source identity, allowed (program, market) grants and synthetic marker; derive the source from the authenticated principal, never from the caller. |
| FR-INT-002 | POST callback-requests validates the envelope and the ACTIVE program input schema: size, required variables, types, bounds and the unknown-field policy (unknown fields rejected). |
| FR-INT-003 | Use unique (source_id, external_reference_id) and a keyed canonical fingerprint; an identical replay returns the original receipt; a different payload conflicts. |
| FR-INT-004 | In one transaction persist request, case, immutable encrypted context snapshot, approved assignment or PENDING_ASSIGNMENT, case events, outbox and audit; roll everything back on failure. |
| FR-INT-005 | Return stable case id, source reference and case status; initiate no telephony on intake; an authorised source can read its own permitted case (and later its result, CP-06). |
| FR-INT-006 | Program-specific business context is a JSON document defined by a versioned program input schema (closed supported subset with field classifications). A new program or field needs only a new program version, never a core-table change (ADR-017). |
| FR-INT-007 | Replays are recognised by (source, external reference) and fingerprint independently of later program-version changes, and always after current source authentication and authorisation. |

## Generic envelope
`CallbackRequest` = control fields `external_reference_id`, `program_code`, `market_code`, optional `survey_code`, optional `phone_number`, plus `variables` (the program-specific document).

- Control fields are operational and identical for every program. `external_reference_id` must be an opaque, bounded integration identifier with no personal data (pattern `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`); it is not written to logs.
- The body limit is 64 KiB. Insurance attributes live only in `variables` (see [program schemas](../../04-contracts/program-schemas/)).

## Intake processing and replay (normative)
1. **Authenticate and authorise the source.** The token must be classified MACHINE and bound to a registered source. The source must be active and hold `callbacks.write`, with a current grant for the exact requested (`program_code`, `market_code`). Synthetic sources may submit only to `test_only` program versions, and non-synthetic sources never to them. Any failure → denial, zero rows. These checks run **before** replay detection, so a disabled or ungranted source cannot obtain receipts.
2. **Validate the envelope** (program-independent): Pydantic strict, size limit, no coercion.
3. **Fingerprint** with HMAC-SHA-256 over RFC 8785 JSON of the fingerprint fields (ADR-018).
4. **Replay detection:** look up (source_id, external_reference_id). If a request exists, recompute the fingerprint with its recorded `hash_key_id`. If equal → 200 with the original receipt (current case status). If different → 409 `IDEMPOTENCY_CONFLICT`. A replay is **never re-validated against the current program version**. It creates no case, snapshot, assignment, case event or outbox row, and only one audit record (`intake.request_replayed` / `intake.request_conflict`). A consumed reference stays consumed after cancellation (D-06).
5. **New request:** validate `variables` against the ACTIVE program version's input schema (no retrieval, no coercion, no defaults; format checks limited to `date` and `date-time`). Resolve the assignment (below).
6. **Persist in one unit of work:**
   - `INSERT … ON CONFLICT (source_id, external_reference_id) DO NOTHING`. If a concurrent twin won, roll back and continue at step 4 with the committed row.
   - Otherwise insert the case, the sealed snapshot with its masked projection, the assignment (if any), the case events and outbox rows (same `event_id`s), and finally the audit append. Commit.
7. **Respond** 201 with the receipt.

Manual intake (`case.create`) runs the same pipeline. Step 1 is replaced by: the caller holds `case.create` with the requested program and market and the chosen MANUAL source inside scope (out-of-scope source → 404); the source holds the grant; and the program version has `manual_intake_allowed`.

## Synthetic configuration and assignment (CP-02)
- Configuration is data: `programs`, `program_versions` (input schema JSONB with `x-classification`, derived classification map, hashes, `test_only`, `manual_intake_allowed`), `surveys`, `survey_versions` (placeholder; `definition_document` null) and `assignment_rule_versions` (`rule_document` JSONB, schema version 1). CP-02 rows are seeded synthetic fixtures loaded through the configuration service, which validates each input schema against the meta-schema and each rule document against its schema. Nothing program-specific is hard-coded in Python.
- Seed set: `POST_SALE_VERIFICATION`/SG v1 (ACTIVE) and v2 (APPROVED, activated by evolution tests through the §7 lifecycle); `SERVICE_FOLLOW_UP`/SG v1 (ACTIVE, no default survey); survey `PSV_STANDARD` v1 ACTIVE placeholder; sources `SYNTH_SOURCE` (bound to the existing synthetic machine client) and `SYNTH_MANUAL`.
- Resolution:
  - A `survey_code` that is not in `allowed_survey_codes` → 422 `survey_not_permitted`.
  - Target = the requested code, otherwise the default.
  - No target → PENDING_ASSIGNMENT `NO_DEFAULT_SURVEY`. A target with no ACTIVE version → `NO_ACTIVE_SURVEY_VERSION`.
  - Otherwise READY, with an assignment pinned to exact version ids and `configuration_hash` = SHA-256 of RFC 8785 JSON of `{program_version_hash, survey_version_hash, rule_version_hash}`.
- **An ACTIVE survey placeholder without an approved executable definition never authorises conversation execution.** The CP-04/CP-05 start guard requires an approved, non-null definition (`SURVEY_NOT_EXECUTABLE` otherwise; AC-F003-011).

## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md, 03-data/data-classification.md and the contracts. Any conflict is an explicit design decision; later-checkpoint endpoints are not enabled early.

## Error and recovery expectations
Validation and authorisation failures leave no partial mutations. Problem bodies never echo submitted values. Unexpected failures record a safe correlation id and roll back fully; no fabricated success. The UI indicates pending, error, empty and missing states.

## Completion gate
See acceptance-criteria.md (AC-F002-001..028) and test-scenarios.md. Record evidence and remaining limitations; acceptance is never marked automatically.
