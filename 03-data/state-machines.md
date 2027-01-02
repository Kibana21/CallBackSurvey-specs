# Authoritative state machines
Revision 0.2.0-proposed. State changes occur only through domain commands with permission checks, optimistic `row_version` (compare-and-set) or locks, and an event/audit record in the same transaction. Six dimensions are **kept separate** and must never be conflated:

1. Case lifecycle (`case.status`)
2. Attempt lifecycle (`attempt.status`), technical disposition and conversation disposition
3. Survey run status
4. Automated business outcome (per evaluation run)
5. Case effective outcome (projection across attempts)
6. Human review tasks and decisions

The checkpoint column gives the earliest checkpoint at which a transition is implemented. Transitions for later checkpoints are designed now so that the CP-02 schema and enums are stable.

## 1. Case lifecycle
States: PENDING_ASSIGNMENT, READY, SCHEDULED, IN_PROGRESS, PENDING_EVALUATION, PENDING_REVIEW, IN_REVIEW, CLOSED (terminal), CANCELLED (terminal). Reopening a terminal case is disabled.

Case flags, which are not states: `cancel_requested_at` (+ reason, actor), `sla_due_at` with derived `sla_breached`, `evaluation_error` (latest evaluation failure code), `attention_reason` (why the case is in PENDING_REVIEW).

| # | From | Trigger (command/event) | Guard | To | Actor / permission | CP |
|---|---|---|---|---|---|---|
| C1 | *(intake)* | Request accepted, assignment resolved | Approved active survey version selected | READY | system | CP-02 |
| C2 | *(intake)* | Request accepted, no assignment | — | PENDING_ASSIGNMENT | system | CP-02 |
| C3 | PENDING_ASSIGNMENT | Assign | Approved active survey version; reason | READY | case.reassign | CP-03 |
| C4 | READY | Reassign | No attempt ever started; reason; old assignment superseded, not deleted | READY | case.reassign | CP-03 |
| C5 | PENDING_ASSIGNMENT, READY | Cancel | No live attempt; reason | CANCELLED | case.cancel | CP-02 |
| C6 | READY | Schedule | Policy window and eligibility valid | SCHEDULED | case.schedule / system | CP-08 |
| C7 | SCHEDULED | Withdraw schedule | No live claim | READY | case.schedule | CP-08 |
| C8 | SCHEDULED | Cancel | No live claim; reason | CANCELLED | case.cancel | CP-08 |
| C9 | READY | Start authorised manual/browser attempt | Assignment pinned; no live attempt; permitted test case | IN_PROGRESS | call.test | CP-05 |
| C10 | SCHEDULED | Claim due job | Lease + fence; policy rechecked | IN_PROGRESS | system | CP-08 |
| C11 | IN_PROGRESS | Cancel requested | Live attempt exists | IN_PROGRESS + `cancel_requested_at` set (API 202) | case.cancel | CP-02 (flag), CP-05 (effect) |
| C12 | IN_PROGRESS | Attempt ended, run evaluable | Survey run exists and is not NOT_STARTED | PENDING_EVALUATION | system | CP-05/06 |
| C13 | IN_PROGRESS | Attempt ended, not evaluable, retry eligible | Policy allows retry; no cancel requested | READY (CP-08: SCHEDULED by policy) | system | CP-05 |
| C14 | IN_PROGRESS | Attempt ended, not evaluable, cancel requested | — | CANCELLED | system | CP-05 |
| C15 | IN_PROGRESS | Attempt ended, not evaluable, retries exhausted / contact policy stop / irrecoverable | — | PENDING_REVIEW (`attention_reason`) | system | CP-05 |
| C16 | PENDING_EVALUATION | Evaluation succeeded | — | PENDING_REVIEW (pilot default: all outcomes) | system | CP-06 |
| C17 | PENDING_EVALUATION | Evaluation failed, retry remaining | — | PENDING_EVALUATION (`evaluation_error` visible) | system | CP-06 |
| C18 | PENDING_EVALUATION | Evaluation failed permanently | Retry policy exhausted | PENDING_REVIEW (`attention_reason = EVALUATION_FAILED`) | system | CP-06 |
| C19 | PENDING_REVIEW | Review task claimed/assigned | — | IN_REVIEW | review.claim / review.assign | CP-06 |
| C20 | IN_REVIEW | All active tasks released/returned | — | PENDING_REVIEW | review.claim / review.assign | CP-06 |
| C21 | PENDING_REVIEW, IN_REVIEW | Re-call approved | Review decision recorded with reason; no cancel requested | READY | review.decide | CP-06 |
| C22 | IN_REVIEW | Close | Required decisions recorded; every validated finding has a resolution | CLOSED | review.close | CP-06 |
| C23 | PENDING_REVIEW, IN_REVIEW | Cancel with terminal reason | No live attempt; reason; findings retained | CANCELLED | case.cancel (SUPERVISOR) | CP-06 |

If a cancellation is requested during an attempt that then produces an evaluable run, the case follows C12. The evidence is still evaluated, and a supervisor completes cancellation during review (C23). Validated findings are never discarded by cancellation.

## 2. Attempt lifecycle
States: CREATED, DIALING, RINGING, CONNECTED, ENDING, ENDED (terminal), FAILED (terminal), UNKNOWN. A **live** attempt is any non-terminal state. At most one live attempt may exist per case (partial unique index plus lease fencing).

| # | From | Trigger | To | Notes |
|---|---|---|---|---|
| A1 | CREATED | Browser media + provider session established | CONNECTED | Browser transport (CP-05) |
| A2 | CREATED | Dial intent persisted, dial requested | DIALING | Telephony (CP-08) |
| A3 | CREATED | Setup failed before any media or dial | FAILED | technical_disposition CONNECTION_FAILED |
| A4 | DIALING | Provider ringing | RINGING | Optional |
| A5 | DIALING, RINGING | Answered | CONNECTED | — |
| A6 | DIALING, RINGING | Authoritative no-contact status | ENDED | NO_ANSWER / BUSY / VOICEMAIL / WRONG_DESTINATION |
| A7 | CONNECTED | Hang-up, completion, timeout, cancel | ENDING | End reason and phase recorded |
| A8 | ENDING | Final status confirmed; evidence finalisation started | ENDED | — |
| A9 | Any live state | Contact lost with provider/worker; lease expired | UNKNOWN | Never redial while UNKNOWN |
| A10 | UNKNOWN | Reconciliation confirms final status | ENDED | — |
| A11 | UNKNOWN | Authorised irrecoverable disposition with reason | ENDED | call.reconcile; technical_disposition UNKNOWN |

Technical disposition (nullable until terminal): CONNECTED_COMPLETED, NO_ANSWER, BUSY, VOICEMAIL, WRONG_DESTINATION, CONNECTION_FAILED, DISCONNECTED, TIMEOUT, CANCELLED, UNKNOWN. A voicemail detector may be uncertain, so no definitive outcome is inferred from it.

Conversation disposition (independent): NOT_STARTED, COMPLETED, WRONG_PERSON, REFUSED, CALLBACK_REQUESTED, UNRESPONSIVE, IDENTITY_UNVERIFIED, UNSUPPORTED_LANGUAGE, INCOMPLETE. The raw provider reason is stored protected.

## 3. Survey run status
NOT_STARTED → IN_PROGRESS → COMPLETE | INCOMPLETE | UNVERIFIABLE (all three terminal).
- COMPLETE requires all mandatory gates passed, every applicable mandatory response validated, and the required evidence.
- UNVERIFIABLE: an identity, disclosure or essential verification gate failed or was refused.
- INCOMPLETE: the run ended before COMPLETE for any other reason (disconnect, timeout, missing mandatory response or evidence).
- Run status is not a business outcome. A voice "finish" never sets an outcome.

**CP-04 (owner decisions of 2 Jan 2027; implemented in Milestone 1).** The run statuses above and the conversation dispositions of §2 are unchanged. A run also records an **end reason**, a controlled code that says why it ended, and each end reason gives exactly one run status and conversation disposition ([cp04-data-model.md](cp04-data-model.md) §5). Decided: a request for a person and the time limit end with conversation disposition `INCOMPLETE` (end reasons `HUMAN_HANDOFF`, `MAX_DURATION`), and a handover never indicates failed verification; an opt-out ends `REFUSED` with end reason `OPT_OUT` and a recorded request; a failed completion check (a mandatory question unclear, or its applicability could not be decided) ends `INCOMPLETE`; a verified customer who declines an essential question ends `UNVERIFIABLE` with disposition `INCOMPLETE` and stays recorded as verified. Verification status is recorded separately from run status, disposition and end reason. A CP-04 run is a text simulation: `COMPLETE` on it means the simulated conversation completed, and evidence that cannot exist in a simulation is recorded as not available.

## 4. Automated business outcome (per evaluation run)
Values: PASS, REVIEW, ESCALATE, UNVERIFIABLE, or **null** (not determined). INCOMPLETE is **not** an outcome value. The derivation rules are in [compliance-policy-baseline.md](../01-requirements/compliance-policy-baseline.md) and need owner approval (OD-015).

Evaluation run states: QUEUED → RUNNING → SUCCEEDED | FAILED. A retry or re-evaluation creates a new evaluation run and preserves every prior run.

Finding validation status: CANDIDATE (proposed in-call or by extraction), VALIDATED (accepted by post-call evaluation with evidence references), NOT_VALIDATED. In-call flags are always CANDIDATE.

## 5. Case effective outcome (projection)
This is recomputed whenever an evaluation succeeds or a review decision is recorded:
1. ESCALATE, if any VALIDATED RED_FLAG finding on any attempt has resolution UNRESOLVED.
2. Otherwise REVIEW, if any VALIDATED CONCERN finding on any attempt is UNRESOLVED.
3. Otherwise the outcome of the most recent evaluation run with a non-null outcome.
4. Otherwise null.

A later INCOMPLETE or null-outcome attempt can therefore never erase an earlier unresolved validated finding. Human decisions change finding **resolution**, never automated outcomes. Exposed as `effective_outcome` in `CaseDetail`, `Result.outcome` and webhooks.

## 6. Review tasks and decisions
Review task states: OPEN → ASSIGNED → IN_REVIEW → DECIDED (terminal). A task can be returned from ASSIGNED or IN_REVIEW back to OPEN (release or reassign, audited). Creating a task is idempotent per (case, evaluation run, task reason).

Review decisions are append-only. Each decision records: decision type (CONFIRM / DISAGREE / UNCERTAIN on each finding, FOLLOW_UP, RECALL, ESCALATE, CLOSE_RECOMMENDATION), reason, actor, timestamp and supersedes-reference. Decisions set the finding resolution: CONFIRMED, DISMISSED or INCONCLUSIVE.

Projections:
- Case status: any OPEN task (and none ASSIGNED or IN_REVIEW) → PENDING_REVIEW; any ASSIGNED or IN_REVIEW task → IN_REVIEW.
- API `review_status`: no task yet → PENDING; any ASSIGNED or IN_REVIEW → UNDER_REVIEW; all DECIDED and case CLOSED → CLOSED; NOT_REQUIRED only under an approved no-review policy, which is never used in the pilot.

An outcome webhook is a status event, not closure approval.

## 7. Version lifecycle
Revision 0.3.0 (CP-03A, 1 Jan 2027; resolves CP00-026). The authoritative transition table L1–L11, guards, activation scope and publish checks are in [configuration-authoring.md §2](../02-architecture/configuration-authoring.md).

States: DRAFT (mutable) → STAGING (immutable snapshot) → PENDING_APPROVAL → APPROVED → ACTIVE → SUPERSEDED, plus REJECTED, WITHDRAWN and ARCHIVED. They apply to programs, question modules, conversation profiles, surveys and assignment rule sets.
- Submit for approval is one atomic command (DRAFT → STAGING → PENDING_APPROVAL in one transaction). In CP-03 STAGING is only passed through; it becomes a resting state for Test Lab (CP-07).
- A frozen snapshot is never mutated and never returns to DRAFT. A rejected approval (REJECTED) or cancelled submission (ARCHIVED) is reworked as a new version.
- Activation of a new release and supersession of the prior one are atomic; a program version and its initial rule set are submitted, approved and published together.
- Activation scope: one ACTIVE version per program, module, profile and survey (code + market), and one ACTIVE rule set per program version.
- An incorrect published survey version is put on hold (a separate record; state unchanged) or moved to WITHDRAWN; its content is never changed (configuration-authoring.md §12).
- Staging test calls are pinned, and no real customer is ever used on staging. Resolved program/survey/module/profile/rule hashes are stored with the case assignment and with each executed attempt.

**Guard added to C9 and C10 (mandatory before any real call execution; implemented at CP-05 and CP-08):** the case's pinned survey version is neither on hold nor withdrawn; otherwise the start is refused with `SURVEY_VERSION_UNAVAILABLE`.

**C3 and C4 (CP-03):** performed by a supervisor with `case.reassign` within scope, by re-evaluation against the rule set and schema of the case's pinned program version or by selection from that rule set's allow-list; C4 only while no attempt has ever existed. A re-evaluation that selects no survey leaves the case in PENDING_ASSIGNMENT (command succeeds). Publishing configuration performs no case transition.
