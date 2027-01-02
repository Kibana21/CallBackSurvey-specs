@AGENTS.md

# CallBackSurvey — Specifications Repository

## Repository purpose
This repository is the authoritative source of product,
functional, technical and architectural specifications
for CallBackSurvey.

## Current checkpoint
**CP-04 — Conversation execution: Milestone 1 (CP-04B, CP-04C) is ACCEPTED FOR LOCAL SYNTHETIC FUNCTIONAL USE ONLY (08-delivery/acceptance-evidence/CP-04/M1-closure.md). Milestone 2 (CP-04D, CP-04E: provider-safe contexts, the three delivery modes, the eleven staff operations, the internal Python interface) was IMPLEMENTED on 2 Jan 2027 under the owner's explicit authorisation and AWAITS THE OWNER'S REVIEW (08-delivery/acceptance-evidence/CP-04/M2-evidence.md). Do not start Milestone 3 (the Playground frontend), Milestone 4 or SPIKE-01. CP-04 is not accepted.** Both temporary CP00-001 exceptions of 2 Jan 2027 (Milestone 1; Milestone 1 closure and Milestone 2) have EXPIRED; CP00-001 is open and unremediated and no exception is in force, so any further work needs a new owner decision. Start with 08-delivery/reviews/CP-04-owner-decisions.md (decisions, refinements R4-1..R4-7, §9 and §10 the milestone authorisations) and 08-delivery/plans/CP-04-implementation-plan.md. Milestones 1–3 may precede SPIKE-01 (owner decision P4-1 option A); SPIKE-01 is not started, not approved and not completed, and stays a mandatory gate for provider-dependent decisions, Milestone 4, ADR-005/ADR-007, CP-04 acceptance and CP-05. Do not begin M3 or M4 without the owner's review of the preceding milestone. CP-04 adds no field, step or screen to Survey Studio (F006 FR-CON-017).

History of the preceding checkpoint follows.

CP-03 — Survey authoring and assignment (ACCEPTED 1 Jan 2027; next checkpoint not authorised): **CP-03A baseline approved by the owner on 1 Jan 2027 with final refinements F-1..F-12 (08-delivery/reviews/CP-03-owner-decisions.md §8). CP00-001 is NOT remediated: the owner granted a temporary exception on 1 Jan 2027 for isolated, local, synthetic CP-03 development only (no AI provider calls, real data or telephony; expires at CP-03 acceptance; does not extend to later checkpoints). Milestone 1 (CP-03B, CP-03C) and Milestone 2 (CP-03D, CP-03E, CP-03F) are accepted under the owner's instructions of 1 Jan 2027 (08-delivery/acceptance-evidence/CP-03/M1-evidence.md §10, M2-evidence.md §11). Milestone 3 (CP-03G, CP-03H) is accepted under the owner's instruction of 1 Jan 2027 "Milestone 3 Closure and Milestone 4 Final Integration" after its corrections (08-delivery/acceptance-evidence/CP-03/M3-evidence.md §13). Milestone 4 (CP-03I) is complete. CP-03 is ACCEPTED by the owner (1 Jan 2027, instruction "Final CP-03 Closure and Formal Acceptance") as local synthetic functional acceptance only, not production or compliance approval (08-delivery/acceptance-evidence/CP-03/CP-03-acceptance.md). The temporary CP00-001 exception EXPIRED at that acceptance: CP00-001 is open and unremediated and no exception is in force.** Do not start CP-04, SPIKE-01, conversation execution, AI-provider integration, voice or telephony: they need the owner's next instruction, a new CP00-001 decision (nothing carries over) and the gates in 08-delivery/handover/CP-03-completion-CP-04-handover.md §1. Milestone 4 and the closure are uncommitted working-tree changes on the owner's commits of 1 Jan 2027 19:34; agents do not commit. Fixture loaders never replace user-authored configuration (backend AGENTS.md §7a). One case has one assigned survey version; a survey may contain several independently applicable modules (02-architecture/configuration-authoring.md §14). Never open, list or read `GoogleLive/` (owner instruction). CP-00, CP-01 and CP-02 are accepted (CP-02 on 1 Jan 2027, local synthetic only). Start with 08-delivery/handover/CP-03-completion-CP-04-handover.md, 08-delivery/plans/CP-03-implementation-plan.md, 08-delivery/reviews/CP-03-owner-decisions.md and 02-architecture/configuration-authoring.md (§11 is the mandatory business-user simplicity direction).

## Working instructions
- Start with README.md.
- Follow the requirements and architecture decisions.
- Review specifications for completeness and consistency.
- Identify conflicting or missing requirements.
- Raise unresolved business and architecture decisions.
- Do not modify approved specifications without approval.
- Do not implement backend or frontend code before the owner approves the active checkpoint's plan and baseline.
- Store specification review reports in
  08-delivery/reviews/.
- Do not mark a checkpoint accepted without owner approval.
- For any UI work, follow `06-ui-ux/design-system.md` §7 Governance (see AGENTS.md rule 9).