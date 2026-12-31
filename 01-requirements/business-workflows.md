# End-to-end workflows

## Intake and assignment
1. Authorised source submits program, market, reference and input variables. Validate schema and source permission before write.
2. In one transaction establish dedupe key, case + restricted immutable context, selected immutable configuration snapshot and audit/outbox. If no assignment matches, persist a visible PENDING_ASSIGNMENT case; no dial.
3. Return case ID; case queue exposes state, deadline, assignment reason. No default/fallback survey unless explicitly approved by rules. Assignment selects one approved, active survey version (ADR-008); it never composes blocks per case.

## Author and publish
Maker builds draft survey graph from versioned blocks, variables, question rubric, exception rules and output schema. Compiler validates type, reachability, transition/tool permissions and variable access. Freeze staging snapshot; test it, review diff; checker (different maker identity) approves and activates an immutable release. Already queued and running cases remain pinned; reassignment is explicit, authorised and audited (never mutate historical attempts).

## Execute
Operator initiates test/authorised attempt or scheduler claims due work with lease/fencing. Create attempt and session identifiers; connect; run welcome/AI disclosure, approved recording process and identity gates before policy disclosure. Only relevant context/tools are provided; one question at a time. Backend validates each tool result, persists evidence and response revision, chooses next applicable state. Inactivity, refusal, wrong person, call later, unsupported language or interruption follow approved exception paths. Complete only when gates pass; end for timeout/disconnect with incomplete status. All attempts recorded, including no answer.

## Finalize/evaluate
Persist actual playback bounds, transcript and recording metadata; explicitly label incomplete/missing media. Run idempotent post-call analysis by attempt + evaluation profile version; semantic extraction/classification with evidence pointers; validate schema and deterministic rules. In-call flags are candidates; the post-call evaluation is the authoritative automated classification (ADR-009). Store original evaluation; create human review task for flags, unverified/incomplete gate/evidence, or required sample. A retry retains earlier findings and begins a new run by default; the case effective outcome never lets a later incomplete attempt erase an earlier unresolved validated finding (state-machines.md §5).

## Review/close
Reviewer claims task, sees recording-linked answers and findings, corrects only through revisions/decision with rationale. Can request re-call or escalate; authorised supervisor closes according to program policy. Default pilot workflow requires human closure; suspected and confirmed findings remain separate. Status/result delivered to authorised source via API/webhook (at-least-once signed event).

## Recovery
Reconcile stuck attempts against provider status; stale lease is not sufficient proof call ended. Never blindly redial uncertain attempts. Retry evidence/evaluation separately without another call. Operator can mark irrecoverable evidence with reason and route review. Webhook delivery retry is independent of evaluation.
