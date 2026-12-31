# Delivery roadmap
Each checkpoint is a review gate and vertical slice. Planned scope only, no code or test execution yet.
| Checkpoint | Deliverable | Prerequisite | Status |
|---|---|---|---|
| [CP-00](checkpoints/CP-00.md) | Specification baseline: Agree product boundary, requirements hierarchy, domain and lifecycle, proposal architecture, initial contracts, checkpoint ordering and open decisions. | None | Proposed |
| [CP-01](checkpoints/CP-01.md) | Foundation: F001; create runnable backend/frontend, access/audit/config and test infrastructure. | CP-00 | Planned |
| [CP-02](checkpoints/CP-02.md) | Callback intake and case management: F002/F003 initial; source registry, API intake, seeded program/schema/assignment, list/detail, cancellation, audit/outbox. | CP-01 | Planned |
| [CP-03](checkpoints/CP-03.md) | Survey authoring/assignment: F004/F005; program/profile management, structured Survey Studio, graph lint, approval and rules. | CP-02 | Planned |
| [CP-04](checkpoints/CP-04.md) | Conversation execution: F006; deterministic engine, tools, prompt compiler and text simulator. | CP-03 | Planned |
| [CP-05](checkpoints/CP-05.md) | Browser voice and evidence MVP: F007/F008; real-time Gemini adapter browser, fake adapter, recordings/transcripts/playback and call trace. | CP-04 | Planned |
| [CP-06](checkpoints/CP-06.md) | Evaluation/review: F009/F010; idempotent semantic evaluation + deterministic rules and review queues; scoped result API. | CP-05 | Planned |
| [CP-07](checkpoints/CP-07.md) | Test Lab: F012; staging pinned versions, schema tests, audio replay, simulations, model metrics, release gate. | CP-06 | Planned |
| [CP-08](checkpoints/CP-08.md) | Scheduling and telephony: F011/F014; durable job scheduler, retry policies and Genesys transport. | CP-07 | Planned |
| [CP-09](checkpoints/CP-09.md) | Production readiness: F013 + cross-cutting hardening; dashboards, webhooks, observability, cost, recovery and security. | CP-08 | Planned |

## Incremental rule
CP-00 scope is proposed, CP-01 and CP-02 acceptance detailed; future phases are initial specifications. Do not start next CP before gate approval. Elaboration just-in-time: API/schema, UI, acceptance, provider-specific behaviour and unresolved decisions for the next checkpoint. No commit/push/deployment implied.
