# F003 — Callback case management

Status: Proposed — CP-02A final draft (rev 0.4.0, 31 Dec 2026), owner approval pending | Checkpoint: CP-02 | Business requirement(s): BR-002, BR-010 | Dependencies: F001, F002 | Decisions: ADR-017, ADR-018; CP-02 plan D-01..D-18

## Objective
Provide durable case history, authorised and masked views, and lifecycle commands for callback cases of any program, without any customer master. Several independent cases may relate to the same customer; each has its own immutable context snapshot.

## Scope and exclusions
- **In scope:**
  - case worklist and detail (Summary and Timeline tabs);
  - authorised context view;
  - cancellation (C5) and cancel-request (C11 flag);
  - unresolved-assignment and non-executable-survey guards;
  - manual synthetic intake screen; source registry screens.
- **Out of scope:** Attempts, Responses and Review tabs (CP-05/06); reassignment C3/C4 (CP-03); scheduling (CP-08); survey authoring, call execution and telephony screens.

## Interfaces / UI
- API: `GET /api/v1/callback-cases`, `GET …/{case_id}` (staff `CaseDetail` / source `SourceCaseView`), `GET …/{case_id}/timeline`, `GET …/{case_id}/context`, `POST …/{case_id}/cancel`.
- UI: worklist, detail, timeline, context reveal, cancel dialog, generated intake form, source admin.

## Functional requirements
| ID | Statement |
|---|---|
| FR-CASE-001 | List and retrieve scoped cases with pagination, status, program, market, source, external reference and assignment reason; context masked unless `case.read_context` is held and audited. |
| FR-CASE-002 | Distinguish case, attempt, survey run, session, disposition and business outcome; show a timeline of all case events. |
| FR-CASE-003 | Apply the canonical state machine with optimistic revision; cancellation is permitted only when no attempt is live; a request during a live attempt sets a flag (202) and is reconciled later. |
| FR-CASE-004 | Snapshot context and assignment immutably, with their pinned program version, schema hash and classification; an absent assignment or a non-executable survey blocks execution. |
| FR-CASE-005 | Render case context and generate the manual-intake form from the case's (or program's) versioned input schema, with no program-specific UI code (ADR-017). |

## Lifecycle and cancellation rules (CP-02, normative)
- Implemented transitions: C1 (intake → READY), C2 (intake → PENDING_ASSIGNMENT), C5 (PENDING_ASSIGNMENT/READY → CANCELLED, no live attempt) and C11 (IN_PROGRESS with a live attempt → flag `cancel_requested_at`, HTTP 202). All other transitions of state-machines.md §1 are encoded in the transition table but not reachable through any CP-02 command.
- Command: `CancelCommand {reason_code, expected_row_version}`. The reason codes are listed in openapi `CancelReasonCode`. No free-text notes are accepted in CP-02.
- Check order:
  1. permission and scope (404 outside scope);
  2. CANCELLED → 409 `ALREADY_CANCELLED`;
  3. flag already set → 409 `CANCEL_ALREADY_REQUESTED`;
  4. other state outside C5/C11 → 409 `INVALID_STATE_TRANSITION`;
  5. version mismatch → 409 `VERSION_CONFLICT`.

  Terminal and flag checks precede the version check, so a retry after a lost response learns the true outcome. Rejected commands write **no** case event, outbox or audit row.
- Success writes `row_version + 1`, a case event (`CASE_STATUS_CHANGED` with transition `C5`, or `CASE_CANCEL_REQUESTED`), the matching outbox row and the audit record (`case.cancelled` / `case.cancel_requested`) in one transaction, under `SELECT … FOR UPDATE`.
- Snapshot correction (D-06): cancel, then resubmit with a **new** external reference. Snapshots are never edited.
- `effective_outcome` stays null until CP-06; `sla_due_at` stays null until OD-007 (CP-08).

## Projections
- **Source** (`SourceCaseView`): 7 operational fields only.
- **Staff** (`CaseDetail`): operational fields, pinned assignment, controlled reason codes, cancellation, and `context_summary` (only INTERNAL leaves in clear).
- **Context** (`CaseContext`): `case.read_context` and resource scope. It is decrypted only after authorisation, audited before disclosure (audit failure → 503 with no data), and sent with `Cache-Control: no-store`.

## Shared constraints
Apply 01-requirements/non-functional-requirements.md, 02-architecture/security-architecture.md, 03-data/state-machines.md, 03-data/data-classification.md and the contracts. The frontend never acts as the authorisation control.

## Error and recovery expectations
Validation and authorisation failures leave no partial mutations; duplicate commands are rejected without side effects; the UI shows pending/error/empty/missing/forbidden states.

## Completion gate
See acceptance-criteria.md (AC-F003-001..016) and test-scenarios.md. Record evidence and limitations; acceptance is never marked automatically.
