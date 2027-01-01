@AGENTS.md

# CallBackSurvey — Specifications Repository

## Repository purpose
This repository is the authoritative source of product,
functional, technical and architectural specifications
for CallBackSurvey.

## Current checkpoint
CP-03 — Survey authoring and assignment: **CP-03A baseline approved by the owner on 1 Jan 2027 with final refinements F-1..F-12 (08-delivery/reviews/CP-03-owner-decisions.md §8). CP00-001 is NOT remediated: the owner granted a temporary exception on 1 Jan 2027 for isolated, local, synthetic CP-03 development only (no AI provider calls, real data or telephony; expires at CP-03 acceptance; does not extend to later checkpoints). Milestone 1 (CP-03B, CP-03C) and Milestone 2 (CP-03D, CP-03E, CP-03F) are accepted under the owner's instructions of 1 Jan 2027 (08-delivery/acceptance-evidence/CP-03/M1-evidence.md §10, M2-evidence.md §11). Milestone 3 (CP-03G, CP-03H: survey selection, simulator, case assignment and its explanation, hold and withdrawal) is built and awaiting owner review (08-delivery/acceptance-evidence/CP-03/M3-evidence.md); it is not accepted and CP-03 is not accepted.** Do not start Milestone 4 (CP-03I), CP-04, conversation execution, voice or telephony until the owner says so. One case has one assigned survey version; a survey may contain several independently applicable modules (02-architecture/configuration-authoring.md §14). Never open, list or read `GoogleLive/` (owner instruction). CP-00, CP-01 and CP-02 are accepted (CP-02 on 1 Jan 2027, local synthetic only). Start with 08-delivery/plans/CP-03-implementation-plan.md, 08-delivery/reviews/CP-03-owner-decisions.md and 02-architecture/configuration-authoring.md (§11 is the mandatory business-user simplicity direction).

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