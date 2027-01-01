# Audit records and hash-chain integrity

**Status:** Proposed (v0.2.0). This resolves review finding CP00-020 and is recorded in ADR-014. Independent anchoring is a **production blocker** (OD-013). It is not required for CP-01 synthetic environments.

## 1. Scope
The audit log records security- and compliance-relevant actions: authentication outcomes visible to the backend, authorisation denials, access-control changes, audit reads and verifications, and, from later checkpoints, case transitions, configuration publication, evidence access and review decisions. The audit log is not an application log and not telemetry. Business domain events and the outbox are separate (`03-data/event-catalogue.md`).

## 2. Record structure (`audit_events`)
| Field | Rule |
|---|---|
| audit_event_id | UUID |
| organisation_id | Single configured organisation (ADR-013) |
| chain_id | Chain identifier. Initially one chain per organisation (`org:<organisation_code>`). |
| sequence | bigint, starts at 1, contiguous per chain; UNIQUE(chain_id, sequence) |
| occurred_at / recorded_at | timestamptz UTC; `recorded_at` set by the database at insert |
| actor_type / actor_ref | STAFF / SOURCE / SYSTEM / ANONYMOUS; opaque internal reference, never a name or email |
| action | Dotted code from the action catalogue (§7) |
| entity_type / entity_ref | Opaque references only |
| outcome | SUCCEEDED / DENIED / FAILED |
| correlation_id | Request correlation ID |
| details | JSONB validated against a per-action schema; minimal; **no PII, secrets, tokens, transcript or context values**; before/after recorded as references or field names, not values, for sensitive data |
| hash_version | Integer; initial value 1 |
| prev_hash | Hash of the previous record in the chain; genesis = 64 × "0" |
| hash | SHA-256 (lowercase hex) over the RFC 8785 (JCS) canonical JSON of all fields above except `hash` and `recorded_at` |

## 3. Append-only enforcement
**Local development and CP-01 to CP-08 (ADR-016):** a single credential (`APP_DATABASE_URL`) owns all objects in the `callbacksurvey` schema.
- A `BEFORE UPDATE OR DELETE` row trigger and a `BEFORE TRUNCATE` statement trigger on `audit_events` raise an exception for ordinary statements by any role.
- No API route mutates or deletes audit records. The application code has no update/delete path for audit rows.
- **Limitation:** the same credential, or any privileged database owner, can disable the triggers, alter or drop the tables, or rewrite rows directly. In this architecture, protection against a privileged owner rests **only** on hash-chain verification (§5), which detects inconsistent chains but cannot detect a consistently recomputed rewrite without independent anchoring (§6). This is **not** tamper-proof storage and **not** database-level privilege isolation.

**Production (required before production deployment, CP-09; unchanged requirement):**
- Migrations run under a **migration owner role**. The API connects as a separate **application role**, granted `INSERT, SELECT` on `audit_events` and `SELECT, UPDATE` on `audit_chain_heads`, with **no** `UPDATE`, `DELETE` or `TRUNCATE` on `audit_events`. The BFF connects as a role limited to session storage.
- The triggers remain as defence in depth. Only an explicit, audited retention procedure (OD-008) may disable them.

## 4. Writing and concurrency
- `audit_chain_heads(chain_id PK, last_sequence, last_hash, row_version)` holds the chain tip.
- Writes that accompany a business change occur **in the same transaction** as that change. The writer runs `SELECT … FOR UPDATE` on the chain head as the **last** step before commit, computes `sequence = last_sequence + 1` and `hash`, inserts the event and updates the head. If the audit write fails, the business change rolls back (fail closed).
- Writes without a business change (access denials, audit reads, verifications) use their own short transaction.
- Locking the chain head last keeps the lock hold short and avoids lock-order deadlocks.
- Read-access audit (e.g. `audit.queried`, later evidence access) is written **before** the data is returned. If that write fails, the request returns `503 DEPENDENCY_UNAVAILABLE` and no data.
- **Throughput:** a single chain serialises audit appends. CP-01 must measure append latency under 50 concurrent writers (AC-F001-014). If measured contention breaches the NFR-PERF-003 budget, chains may be partitioned (e.g. per entity family) through an ADR-014 amendment. Verification is then per chain, plus checkpoints that cover all chain heads.

## 5. Verification
- The verifier recomputes every hash in a requested range. It checks contiguous sequences, `prev_hash` linkage, and that the last record matches `audit_chain_heads`. It reports the **first** failing sequence and the reason: `HASH_MISMATCH`, `SEQUENCE_GAP`, `PREV_HASH_MISMATCH`, `HEAD_MISMATCH` or `CHECKPOINT_MISMATCH`.
- It is available through `POST /api/v1/audit-integrity/verifications` (permission `audit.verify`, bounded range) and a CLI command for operators. Each verification writes an `audit.verified` event.
- Scheduled verification runs as a TaskIQ task once TaskIQ is deployed (ADR-011; planned CP-06). The scheduling interval is an owner decision.

## 6. Checkpoints and independent anchoring
- `audit_checkpoints(chain_id, sequence, hash, created_at, anchor_state, anchor_ref)` records the chain tip periodically (proposed: every 1,000 events or 15 minutes, whichever comes first; owner to confirm).
- **CP-01 (synthetic):** checkpoints are stored locally with `anchor_state = NOT_ANCHORED`. Verification compares the chain against them.
- **Before production (blocker):** each checkpoint must be **independently anchored**, outside the trust boundary of the database and application write path. This means the checkpoint is signed with a KMS-held key that the application database role cannot use for anything else, **and** the signed checkpoint is written to an independent write-once store (e.g. an object-lock/WORM bucket in a separate account or project) or to an RFC 3161 timestamping service. Verification must then detect truncation or wholesale rewrite by a database superuser back to the last anchor.
- **Residual risk:** events after the last anchor can be rewritten undetectably by someone with superuser access. The anchoring interval bounds this exposure, and the owner approves it (OD-013).
- This design gives tamper **evidence**. It does not make storage immutable.

## 7. CP-01 action catalogue
| Action | When |
|---|---|
| auth.token_rejected | Backend rejects a presented token (invalid, expired, wrong audience). Rate-limited sampling permitted. |
| access.denied | An authenticated principal is refused (403, or a 404 caused by scope) |
| access.role_assignment.created / .revoked | Role assignment change, with role, scope and reason reference |
| access.sod_violation_rejected | Assignment rejected by an SoD rule |
| audit.queried | Audit search executed (filters recorded, results not) |
| audit.verified | Integrity verification executed, with result |
| system.config_rejected | Boot refused due to invalid configuration (written to stderr if the DB is unavailable) |

### CP-02 additions (final draft, CP-02A)
| Action | When | Details (ids/codes only) |
|---|---|---|
| source.registered / source.program_grants_changed / source.status_changed | Source registry change | source_id, source_code, reason_code, grant codes, active |
| intake.request_accepted | New case created (API or manual) | request_id, case_id, program_code, market_code, initial_status, channel (API/MANUAL) |
| intake.request_replayed | Identical replay returned the original receipt | request_id, case_id, channel |
| intake.request_conflict | Same reference, different fingerprint | request_id, channel |
| case.cancelled / case.cancel_requested | C5 / C11 | case_id, reason_code, row_version |
| case.context_viewed | Successful unmasked context read; committed **before** the response is sent | case_id, field_pointers (never values) |

### CP-03 additions (CP-03A baseline, for owner approval)
| Action | When | Details (ids/codes only) |
|---|---|---|
| config.version.created / .saved / .discarded | Draft created, saved (every save), discarded | artefact_type, artefact code, version_id, version_no, row_version, content hash |
| config.version.submitted | Atomic submit (includes the freeze) | as above + review_id, bundle_id |
| config.version.approved / .rejected / .submission_cancelled | Review decision or cancellation | review_id, content hash, decided_by reference |
| config.version.published / .superseded / .retired | Publish (both rows in one transaction), retire | version ids, reason_code |
| config.version.hold_placed / .hold_released / .withdrawn | Hold or withdrawal of a survey version | version_id, hold_id, reason_code |
| case.assigned / case.reassigned | C3 / C4 | case_id, decision_id, old and new assignment ids, basis, reason_code |
| case.assignment_reevaluated | Re-evaluation that left the case pending | case_id, decision_id, pending reason |
| case.assignment_detail_viewed | Protected condition-level decision detail returned; committed before the response | case_id, decision_id |

Governance comments (review, hold, withdrawal) are stored on their own records, not in audit details. Simulations, previews and validations are not audited (no state change, synthetic input). No audit detail, lifecycle event or case event contains a customer value.

Denials use `access.denied` with reasons including `source_inactive` and `program_not_permitted`. Masked list/detail/timeline reads are not audited (D-12). `external_reference_id` values never appear in audit details.

The BFF records sign-in and sign-out outcomes as **telemetry**, not audit, because the backend cannot verify them. Moving sign-in audit to the backend is a decision for OD-001.

## 8. Retention
Audit details contain no PII, which allows longer retention than evidence. Deleting audit records conflicts with hash-chain verification. Any approved retention action must operate on whole chain segments that precede an anchored checkpoint, and must record a deletion checkpoint. The detailed policy is part of OD-008.
