# Delivery roadmap
Revision 0.2.0-proposed. Each checkpoint is a review gate and vertical slice. This is planned scope only; no code has been written or tests executed. A checkpoint does not start until its gate is approved **and** its pre-start findings ([CP-00-finding-dispositions.md](reviews/CP-00-finding-dispositions.md)) are resolved or explicitly waived by the owner.

| Checkpoint | Deliverable | Prerequisite | Status |
|---|---|---|---|
| [CP-00](checkpoints/CP-00.md) | Specification baseline: product boundary, requirements hierarchy, domain and lifecycle, architecture, initial contracts, checkpoint ordering, open decisions; **formal acceptance of CP-01 ADRs** | None | **Accepted with conditions** (31 Dec 2026; [record](acceptance-evidence/CP-00-acceptance.md)) |
| [SPIKE-01](checkpoints/SPIKE-01.md) | Time-boxed Gemini Live feasibility spike (throwaway code, synthetic only) informing ADR-005/ADR-007, conversation engine and voice runtime | CP-00 approval of spike scope; approved test credentials (never the prototype credential); OD-003 test-processing approval; not covered by any CP00-001 gate exception | Planned; **execution not approved; not started, not completed** (needs separate owner approval and credential prerequisites); not a CP-01 dependency. From 2 Jan 2027 it is no longer a prerequisite of CP-04 Milestones 1–3; it remains a mandatory gate for provider-dependent decisions, CP-04 Milestone 4, finalising ADR-005 and ADR-007, CP-04 acceptance and CP-05. Additional comparison questions Q9–Q12 approved in principle ([proposal](reviews/SPIKE-01-focused-proposal.md)) |
| [CP-01](checkpoints/CP-01.md) | Foundation: F001. FastAPI + PostgreSQL only (no Redis/TaskIQ), access control matrix, audit hash chain, health, errors, Next.js BFF auth shell | CP-00 | **Accepted** (31 Dec 2026; local synthetic only; [record](acceptance-evidence/CP-01/CP-01-acceptance.md)) |
| [CP-02](checkpoints/CP-02.md) | Callback intake and case management: F002/F003 initial; source registry, API intake, minimal configuration model, list/detail, cancellation, transactional outbox records (relay/TaskIQ not yet deployed) | CP-01 | **Accepted** (1 Jan 2027; local synthetic only; [record](acceptance-evidence/CP-02/CP-02-acceptance.md); [handover](handover/CP-02-completion-CP-03-handover.md)) |
| [CP-03](checkpoints/CP-03.md) | Survey authoring/assignment: F004/F005; program setup, Survey Studio with reusable modules and conversation profiles, validation and generated routing picture, maker-checker governance, assignment rules and simulator, hold/withdrawal | CP-02 | **CP-03A baseline approved 1 Jan 2027 with refinements F-1..F-12** ([plan](plans/CP-03-implementation-plan.md)); Milestones 1–3 accepted under the owner's instructions of 1 Jan 2027; Milestone 4 complete; **Accepted** (1 Jan 2027; local synthetic functional acceptance only, not production or compliance approval; [record](acceptance-evidence/CP-03/CP-03-acceptance.md); [CP-04 handover](handover/CP-03-completion-CP-04-handover.md)). **CP00-001 remains open and unremediated; the temporary CP-03 exception expired at this acceptance and does not extend to CP-04, SPIKE-01 or any later checkpoint** |
| [CP-04](checkpoints/CP-04.md) | Conversation execution: F006; deterministic engine, canonical workflow snapshot compiler, tools, model contexts (step by step, full workflow, hybrid), Conversation Playground | CP-03. **Milestones 1–3** (engine and snapshot; contexts and read API; Playground): may precede SPIKE-01 (owner decision 2 Jan 2027, P4-1 option A); each needs the owner's explicit authorisation, and M1 also needs a CP00-001 decision. **Milestone 4 and CP-04 acceptance: approved SPIKE-01 report** | **Planning baseline approved 2 Jan 2027** ([plan](plans/CP-04-implementation-plan.md), [decisions](reviews/CP-04-owner-decisions.md)). **Milestone 1 accepted for local synthetic functional use only, 2 Jan 2027** ([closure](acceptance-evidence/CP-04/M1-closure.md)). **Milestone 2 implemented 2 Jan 2027, awaiting owner review** ([evidence](acceptance-evidence/CP-04/M2-evidence.md)). Milestones 3–4 not started, not authorised. CP-04 not accepted. CP00-001 open; both temporary exceptions have expired |
| [CP-05](checkpoints/CP-05.md) | Browser voice and evidence MVP: F007/F008; Gemini adapter browser, fake adapter, recordings/transcripts/playback, call trace; voice worker process | CP-04 | Planned |
| [CP-06](checkpoints/CP-06.md) | Evaluation/review: F009/F010; authoritative post-call evaluation + deterministic rules, review queues; scoped result API; **deploy outbox relay + TaskIQ workers + Redis** (ADR-011) | CP-05 | Planned |
| [CP-07](checkpoints/CP-07.md) | Test Lab: F012; staging pinned versions, schema tests, audio replay, simulations, role-play scenarios, model metrics, release gate | CP-06 | Planned |
| [CP-08](checkpoints/CP-08.md) | Scheduling and telephony: F011/F014; TaskIQ-executed scheduling with PostgreSQL scheduling/lease records, retry policies and Genesys transport | CP-07 | Planned |
| [CP-09](checkpoints/CP-09.md) | Production readiness: F013 + cross-cutting hardening; dashboards, webhooks, observability, cost, recovery, security, audit anchoring | CP-08 | Planned |

## Pre-start resolution deadlines (from the CP-00 review)
| Before | Findings that must be resolved or waived |
|---|---|
| CP-00 exit | CP00-001 (owner remediation, or owner-recorded gate exception limited to isolated synthetic development), CP00-002, CP00-003, CP00-005, CP00-012, CP00-013, CP00-016, CP00-020, CP00-037, CP00-043, CP00-052 (F001), CP00-055 (owner confirmations) |
| SPIKE-01 | CP00-045 (tester voice processing approval), approved test credentials (not the prototype key) |
| CP-02 | CP00-006, CP00-007 (enum shape confirmation), CP00-018/019 (approval), CP00-023, CP00-024, CP00-027, CP00-036, CP00-038, CP00-039, CP00-041, CP00-042, CP00-044, CP00-048, CP00-052/053 (F002/F003) |
| CP-03 | CP00-004, CP00-026, CP00-028, CP00-029, CP00-033, CP00-046, CP00-049 |
| CP-04 Milestone 1 | CP00-001 (remediation confirmed, or a new explicit implementation exception; earlier exceptions have expired). CP00-008, CP00-030 and CP00-035 were decided for CP-04 on 2 Jan 2027 ([decisions](reviews/CP-04-owner-decisions.md) §4) |
| CP-04 Milestone 4 and acceptance | CP00-011 (approved SPIKE-01 report); CP00-030 final tool contracts after the spike |
| CP-05 | CP00-015, CP00-017, CP00-034, CP00-047; approved SPIKE-01 report; operational semantics of a hold or withdrawal during a conversation (Q4-7); answer carry-over (OD-011, Q4-10); BEH-026 |
| CP-08 (before operational outbound calling) | An approved mechanism for honouring opt-outs: scope, duration, downstream notification and suppression rules (CP00-008, Q4-2) |
| CP-06 | CP00-007 (rule table, OD-015), CP00-010, CP00-019 (approval), CP00-040 |
| CP-09 | CP00-014 (cloud/storage), CP00-020 (anchoring, OD-013), CP00-051 |

## UI/UX rule (all checkpoints)
Every checkpoint that adds or changes screens follows [design-system.md §7 Governance](../06-ui-ux/design-system.md#7-governance-mandatory-owner-direction-1-jan-2027):
- reuse the approved "Harbour" shell, tokens and shared components;
- meet the UI/UX definition of done (G-7), including real-browser screenshots inspected by eye (G-8);
- include a UI/UX section in its implementation plan and handover (G-9).

## Incremental rule
CP-00 scope is proposed. CP-01 acceptance is detailed (v0.2.0) and CP-02 acceptance is detailed before CP-02 starts. Future phases are initial specifications. Do not start the next checkpoint before gate approval. Elaborate just in time: API/schema, UI, acceptance, provider-specific behaviour and unresolved decisions for the next checkpoint. No commit, push or deployment is implied.
