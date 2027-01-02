# CP-04 Milestone 1 closure record

| | |
|---|---|
| Date | 2 Jan 2027 |
| Authority | Owner instruction of 2 Jan 2027, "I authorize the targeted Milestone 1 closure activities below, followed by Milestone 2" ([decisions record §10](../../reviews/CP-04-owner-decisions.md)) |
| Result | **All closure gates passed and no material finding remains. Milestone 1 (CP-04B, CP-04C) is recorded as ACCEPTED FOR LOCAL SYNTHETIC FUNCTIONAL USE ONLY**, as that instruction directs when the gates pass. This is not production, compliance or security approval. **CP-04 is not accepted.** |
| Evidence | [M1-evidence.md](M1-evidence.md) (as delivered), this record, and the logs named below |

## 1. Finding F-1 corrected: the preview and an unresolved calculated field
Authorised as a small, named correction to accepted CP-03 functionality.

- **Before.** The CP-03 preview read a calculated field that no rule had resolved as if it had a value, so a condition on it was FALSE and the section was reported as "does not apply".
- **Now.** The preview uses the same lookup as survey selection and the conversation engine (`with_derived`): an unresolved calculated field has no value, the condition is UNKNOWN, and the preview reports `CONDITION_UNKNOWN` ("could not be determined"). The three outcomes stay distinct: applies, does not apply (`MODULE_NOT_APPLICABLE`, `STEP_NOT_APPLICABLE`), could not be determined (`CONDITION_UNKNOWN`).
- **The engine was not changed** for this. The approved distinction between the static preview and the runtime completion decision is preserved: the preview still does not evaluate the completion check, and the parity test still asserts that one difference.
- Code: `modules/surveys/preview.py` (the lookup of `derived:` facts). Tests: new `tests/unit/surveys/test_preview_unresolved_calculated.py` (the three outcomes on the priority follow-up fixture); `tests/unit/conversation/test_preview_parity.py` now requires equality for case s12.

## 2. Observation investigated: "Not a good time" led to the refusal ending
**Confirmed as incorrect behaviour, and corrected.**

| Where the customer says it | Before | Now |
|---|---|---|
| The consent question ("Is now a good time?"), reply "not a good time" | Ended `NOT_AVAILABLE`, disposition `INCOMPLETE` (already correct) | Unchanged |
| The opening question of the fixtures ("are you somewhere you can talk privately?"), answer No. The authored route is labelled "Not a good time" and points at the "customer declined" ending, because authors have no other ending to choose | **Snapshot:** route to `end:END_REFUSED`. **Execution:** disposition `REFUSED`, end reason `ROUTED_TO_ENDING`. Wrong under Q4-6 | **Snapshot:** route to `handler:not_available`, then `end:NOT_AVAILABLE`. **Execution:** the polite "not a good time" wording, disposition `INCOMPLETE`, end reason `NOT_AVAILABLE`, nothing booked or promised |
| The customer does not agree to continue, or refuses later | `REFUSED` (`CONSENT_REFUSED`, `CUSTOMER_REFUSED`) | Unchanged |

- **Rule applied (compiler, version `cp04-snapshot-2`).** A route from a question of the opening section to the "customer declined" ending is compiled to the "not a good time" ending. A refusal is recorded by the consent question or by the customer saying so at any point. **No user-authored survey, module or fixture was changed.** The stored CP-03 routing graph is unchanged; the snapshot differs from it only by this one rewrite and the derived ending, and the compiler test states both.
- **The CP-03 preview was aligned in the same way** (its ending for that route is now `NOT_AVAILABLE`, with the same wording), so preview and engine agree. One accepted CP-03 test expectation was updated (`tests/integration/surveys/test_studio_api.py`).
- **Residual, for your awareness.** The rule is derived, not authored: an author cannot currently express "this opening answer is a refusal". If that is ever needed, the clean remedy is an explicit "not a good time" ending in Survey Studio, which was not authorised here. The routing picture in Survey Studio still labels that branch "Ended: customer declined"; correcting the label is among the Milestone 3 notes.
- Tests: `test_unavailability_is_never_recorded_as_a_refusal` (snapshot of all six fixtures, and five execution paths), the parity case s07-c, and the API test (the labels "Not a good time" and "Customer did not agree to continue").

## 3. Failed verification: privacy gate and ending wording
- The privacy gate is unchanged: after a failed verification nothing about the customer's matter is said, no protected field is released, and no body question is asked.
- The ending is no longer silent. The verification check now carries one wording, spoken when verification finally fails: **"[Placeholder wording pending OD-002] I am sorry, I am not able to continue with this call. Thank you for your time. Goodbye."** It is marked as a placeholder in the same way as the fixtures' own unapproved wording, and it discloses nothing.
- It is a platform constant in the compiler. **The conversation-style schema was not extended** and no production wording was introduced. Approved wording remains open decision OD-002 (gap GAP-5).
- Test: `test_failed_verification_ends_with_a_marked_placeholder_and_discloses_nothing`.

## 4. Review of the data-model deviations (cp04-data-model.md §12)
Each deviation was checked against the approved guarantees. **No material incompatibility was found.**

| Deviation | Security and encryption | Integrity | Versioning | Conclusion |
|---|---|---|---|---|
| No nonce column; each encrypted value is `nonce || ciphertext` | A fresh random 96-bit nonce per value (`os.urandom(12)`), AES-256-GCM, one data key per run wrapped by the existing key-encryption key. The authenticated data names the run and the row (`run`, `event:<seq>`, `revision:<question>:<no>`), so a value cannot be moved to another row or run. Equivalent to the approved envelope; nonces are never reused because none is stored or derived | Unchanged | Unchanged | Preserved |
| `client_request_id`, `request_hash` on runs | The request hash is keyed (HMAC); no customer value is stored in clear | A unique index prevents two runs for one request | Unchanged | Preserved; strengthens R4-4 |
| `current_state_id` nullable | None | A run that ends with no message rests at no state; the status and end-reason check constraints still hold | Unchanged | Preserved |
| `run_kind = 'ATTEMPT'` used by the start gate | A case run stores no copy of the case's context | The kind-and-links check constraint holds | The run pins the assignment's survey and program versions | Preserved |
| Evidence status limited to the two simulation values | A simulation can never hold an operational evidence status | Check constraints on both tables | Unchanged | Preserved; stricter than approved |
| `arguments_hash` covers the turn token | Keyed hash; no value in clear | A replay with a different turn token is detected | Unchanged | Preserved |
| Event type `CHANNEL_EVENT_RECEIVED`; replay counter in the state | None | Needed for replay of a run from its events; the counter is excluded from the replay comparison | Unchanged | Preserved |
| Revisions for questions not asked only when the finding changes | None | The history stays append-only and complete for applicability | Unchanged | Preserved |

The three append-only triggers (update, delete, truncate refused) and the immutable, hashed snapshot per survey version, program version, schema version, compiler version and definition hash are as approved.

## 5. Regression gates (actual results, 2 Jan 2027)
| Gate | Command | Result |
|---|---|---|
| Backend: lint, format, mypy strict, security, every CP-01, CP-02, CP-03 and CP-04 test, migration round trip and `alembic check` | `make check` | **exit 0; 781 passed, 0 failed** (778 at Milestone 1 delivery, plus 3 closure tests). Log: `CallBackSurvey-backend/.local/cp04-m1-closure-make-check.log` |
| Frontend: types, lint, format, typecheck, unit and component tests, dependency allow-list, audit, secret scan | `pnpm check` | **exit 0; 184 tests in 22 files passed**. Log: `CallBackSurvey-frontend/.local/cp04-m1-closure-pnpm-check.log` |
| Browser regression (the gate not run at Milestone 1 delivery) | `pnpm e2e` | **exit 0; 64 passed, 0 failed (4.3 min); leak scan ok**. Log: `CallBackSurvey-frontend/.local/cp04-m1-closure-e2e.log` |

Included in the backend gate: the CP-04 golden scenarios (19 tests), adversarial scenarios (13), persistence, encryption, idempotency, concurrency and replay (12), preview parity (17 and 1), snapshot compiler (34 and 2).

The three local review services on ports 3000, 8001 and 8090 were stopped for the browser suite and started again afterwards. No other process was stopped. Port 8000 was not used.

## 6. Changes to accepted CP-03 functionality made by the closure
| Change | Authority |
|---|---|
| Preview: an unresolved calculated field is "could not be determined" | Your approval of F-1 |
| Preview: an opening answer that ends the conversation ends as "not a good time" | Your instruction to align incorrect behaviour with Q4-6 |
| `tests/integration/surveys/test_studio_api.py`: one expectation (the ending above) | Follows from the line above |

Nothing else of CP-01, CP-02 or CP-03 was changed.

## 7. Statement
No material unresolved finding remains from Milestone 1. Findings F-2 to F-6 of the evidence package were informational; F-5 (problem codes in the contract) is closed by Milestone 2, and F-7 (browser suite) is closed by §5. **Milestone 1 is accepted for local synthetic functional use only. CP-04 is not accepted.**
