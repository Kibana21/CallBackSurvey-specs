# Authoritative state machines
State changes occur only via domain commands with permissions, optimistic version/lock and event/audit. State names below are canonical for target contracts; no conflation of outcome with lifecycle.

## Case lifecycle
- PENDING_ASSIGNMENT -> READY (approved assignment) or CANCELLED (authorised before dial).
- READY -> SCHEDULED (due job) or IN_PROGRESS (authorised manual/browser attempt) or CANCELLED.
- SCHEDULED -> IN_PROGRESS (attempt claim) or READY (schedule withdrawn) or CANCELLED only after ensuring no live claim.
- IN_PROGRESS -> READY (attempt ended, retry eligible); PENDING_EVALUATION (survey/evidence to evaluate); PENDING_REVIEW (unverifiable/contact policy or irrecoverable issue); cancellation request during active call recorded separately, end/reconcile first.
- PENDING_EVALUATION -> PENDING_REVIEW (default pilot even on PASS; or incomplete/error policy). Retry evaluation leaves case PENDING_EVALUATION with visible error/retry state.
- PENDING_REVIEW -> IN_REVIEW (claimed), READY (authorised callback), CANCELLED (authorised with reason and no live attempt).
- IN_REVIEW -> PENDING_REVIEW (release/reassign), READY (approved callback), CLOSED (authorised decision), or CANCELLED (authorised terminal reason and audit).
- CLOSED/CANCELLED terminal; reopening is an explicit later policy, disabled initially. Historical outcomes unaffected by reschedule.

## Attempt lifecycle
CREATED -> DIALING (external channel) / CONNECTED (browser), then RINGING (optional), CONNECTED, ENDING, ENDED. FAILED/UNKNOWN are separate operational states requiring reconciliation; only transition to final ENDED once authoritative status verified, or authorised irrecoverable disposition recorded. No duplicate concurrent attempts: partial unique constraint/lease fencing, provider idempotency where supported. Persist raw provider reason protected. Technical disposition nullable until final, CONNECTED_COMPLETED, NO_ANSWER, BUSY, VOICEMAIL, WRONG_DESTINATION (confirmed transport), CONNECTION_FAILED, DISCONNECTED, TIMEOUT, CANCELLED, UNKNOWN; a voicemail detector may be uncertain, no definitive outcome inferred. Conversation disposition independent: NOT_STARTED, COMPLETED, WRONG_PERSON, REFUSED, CALLBACK_REQUESTED, UNRESPONSIVE, IDENTITY_UNVERIFIED, UNSUPPORTED_LANGUAGE, INCOMPLETE. End reason and phase distinguish caller vs runtime when known.

## Survey run
NOT_STARTED -> IN_PROGRESS -> COMPLETE / INCOMPLETE / UNVERIFIABLE. Mandatory gates, required applicable answers and evidence validation before COMPLETE. Declined/unverifiable can be a captured status but not satisfactory. Final outcome only after evaluation, never from voice finish alone.

## Version lifecycle
DRAFT (mutable) -> STAGING (immutable snapshot) -> PENDING_APPROVAL -> APPROVED -> ACTIVE -> SUPERSEDED/ARCHIVED. Failed tests/approval require new draft, not mutation of frozen snapshot. Only one active release per program/market policy; explicit activation and prior release supersession atomic. Staging test calls pinned; no real customer on staging. Store resolved program/survey/block/profile/rule hashes with case assignment and actual executed attempt.

## Evaluation/review
Evaluation run QUEUED -> RUNNING -> SUCCEEDED/FAILED (retry creates a new run or idempotent same command, preserving prior results). Outcome PASS/REVIEW/ESCALATE/UNVERIFIABLE/INCOMPLETE; human decision distinct. Review OPEN -> ASSIGNED -> IN_REVIEW -> CLOSED or RETURNED; release/reassign audited. Outcome webhook is status event, not closure approval.
