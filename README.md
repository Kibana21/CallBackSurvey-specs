# CallBackSurvey — CP-00 specification baseline

**Revision:** 0.2.0 · 31 December 2026 · **Status:** CP-00 accepted with conditions ([acceptance record](08-delivery/acceptance-evidence/CP-00-acceptance.md))

CallBackSurvey is a standalone, API-driven customer callback and evidence platform. Its initial business use case is Singapore insurance post-sale verification. The upstream application submits customer contact details and business context, and CallBackSurvey manages everything from intake to verified results. It is not a CRM or policy administration system. It is designed for a single enterprise organisation (ADR-013).

## What changed in 0.2.0
This revision remediates the CP-00 specification review. See [CP-00-remediation.md](08-delivery/reviews/CP-00-remediation.md) and the per-finding [disposition register](08-delivery/reviews/CP-00-finding-dispositions.md). In summary:
- CP-01 runs on PostgreSQL only. TaskIQ + Redis remain the target background execution architecture, deployed when a checkpoint first needs asynchronous tasks (planned CP-06; ADR-011).
- Authentication uses a Next.js BFF.
- New [access-control model](02-architecture/access-control-model.md) and [audit integrity design](02-architecture/audit-integrity.md).
- CP-01 API contracts added.
- Measurable F001 acceptance criteria.
- Separated lifecycles and outcomes.
- [Conversation behaviour requirements](01-requirements/conversation-behaviour-requirements.md) carried over from the prototype.
- The [SPIKE-01](08-delivery/checkpoints/SPIKE-01.md) Gemini Live feasibility spike.

## Start here
1. [Product vision](00-product/product-vision.md), [scope](00-product/scope.md), [glossary](00-product/glossary.md).
2. [Business requirements](01-requirements/BRD.md), [functional requirements](01-requirements/functional-requirements.md), [behaviour requirements](01-requirements/conversation-behaviour-requirements.md), [non-functional requirements](01-requirements/non-functional-requirements.md), [proposed insurance policy baseline](01-requirements/compliance-policy-baseline.md).
3. [Solution architecture](02-architecture/solution-architecture.md), [security](02-architecture/security-architecture.md), [access control](02-architecture/access-control-model.md), [audit integrity](02-architecture/audit-integrity.md), [conversation engine](02-architecture/conversation-engine.md), [voice runtime](02-architecture/voice-runtime.md).
4. [Domain model](03-data/domain-model.md), [state machines](03-data/state-machines.md), [API contract](04-contracts/openapi.yaml).
5. [Roadmap](08-delivery/roadmap.md), [CP-00 acceptance](08-delivery/checkpoints/CP-00.md), [decisions](07-decisions/index.md), [reviews](08-delivery/reviews/).

## Repository convention
- `CallBackSurvey-specs`: authoritative requirements, contracts, decisions, acceptance.
- `CallBackSurvey-backend`: Python implementation and backend tests.
- `CallBackSurvey-frontend`: TypeScript/Next.js implementation (including the BFF) and browser tests.
- `AGENTS.md` supplies coding-agent rules. Point coding agents in the implementation repositories at this specs repository.

## Authority of documents
- Product and architecture documents define shared constraints.
- Feature specs and contracts are authoritative for detailed behaviour.
- Later features are deliberately elaborated as their checkpoint approaches; no later feature is silently considered approved.
- Raise conflicts instead of guessing.
- `99-references/` holds historical evidence, not current implementation instructions.
- The root-level `google-live-requirements.md` and `screenshots/` are **superseded** duplicates of the prototype reference and are kept only for history.

The original prototype code and credentials live outside this repository. Implementation agents must not read, copy or use prototype credential files.

## Status
- CP-00: Accepted with conditions (31 Dec 2026). CP00-001 remains **unresolved**; its first synthetic-development exception covered CP-01/CP-02 only. A separate temporary exception granted by the owner on 1 Jan 2027, limited to isolated, local, synthetic CP-03 development (no AI provider calls, real customer data or telephony; not remediation or production security approval; expires at CP-03 acceptance; does not extend to later checkpoints) is recorded in [CP-03-owner-decisions.md](08-delivery/reviews/CP-03-owner-decisions.md) §8.
- CP-01: **Accepted** 31 Dec 2026 for local synthetic development only ([record](08-delivery/acceptance-evidence/CP-01/CP-01-acceptance.md)); production security items remain open.
- CP-02: **Accepted** 1 Jan 2027 for local synthetic development only ([record](08-delivery/acceptance-evidence/CP-02/CP-02-acceptance.md)).
- UI/UX: the [Harbour design system](06-ui-ux/design-system.md) is authoritative and mandatory (§7 Governance).
- CP-03: **Accepted** 1 Jan 2027 as local synthetic functional acceptance only, not production or compliance approval ([record](08-delivery/acceptance-evidence/CP-03/CP-03-acceptance.md)). The temporary CP00-001 exception expired at that acceptance; CP00-001 is open and unremediated.
- CP-04: planning baseline approved by the owner on 2 Jan 2027 ([plan](08-delivery/plans/CP-04-implementation-plan.md), [decisions record](08-delivery/reviews/CP-04-owner-decisions.md)). **Milestone 1 (engine, snapshot compiler, run persistence) accepted for local synthetic functional use only on 2 Jan 2027** ([closure](08-delivery/acceptance-evidence/CP-04/M1-closure.md)). **Milestone 2 (provider-safe contexts in three delivery modes, staff API, internal Python interface) accepted for local synthetic functional use only on 2 Jan 2027** ([closure](08-delivery/acceptance-evidence/CP-04/M2-closure.md)). **Milestone 3 (Conversation Playground) accepted for local synthetic functional use only on 2 Jan 2027** ([acceptance record](08-delivery/acceptance-evidence/CP-04/M3-acceptance.md)); not production, compliance, real-data, telephony or provider-integration approval. Milestone 4 not started and not authorised. **CP-04 not accepted.** All five temporary CP00-001 exceptions of 2 Jan 2027 have expired; CP00-001 is open and unremediated.
- SPIKE-01: not started, not executed, not completed. Experimental scope approved in principle on 2 Jan 2027 (Gemini Live only; 42 sessions initially); **execution not authorised**: see the [owner approval checklist](08-delivery/reviews/SPIKE-01-owner-approval-checklist.md). Mandatory before CP-04 Milestone 4, CP-04 acceptance and CP-05.
- CP-05 onward: Planned, not implemented or tested, and not authorised.
- Open decisions: [decision register](07-decisions/index.md).
