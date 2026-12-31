# CallBackSurvey — CP-00 specification baseline

**Revision:** 0.1.0-proposed · 31 December 2026 · **Status:** Proposed, pending owner approval

CallBackSurvey is a standalone, API-driven customer callback and evidence platform. Its initial business use case is Singapore insurance post-sale verification. The upstream application submits customer contact details and business context; CallBackSurvey manages everything from intake to verified results. It is not a CRM or policy administration system.

## Start here
1. [Product vision](00-product/product-vision.md), [scope](00-product/scope.md), [glossary](00-product/glossary.md).
2. [Business requirements](01-requirements/BRD.md), [functional requirements](01-requirements/functional-requirements.md), [non-functional requirements](01-requirements/non-functional-requirements.md), [proposed insurance policy baseline](01-requirements/compliance-policy-baseline.md).
3. [Solution architecture](02-architecture/solution-architecture.md), [conversation engine](02-architecture/conversation-engine.md), [voice runtime](02-architecture/voice-runtime.md).
4. [Domain model](03-data/domain-model.md), [state machines](03-data/state-machines.md), [API contract](04-contracts/openapi.yaml).
5. [Roadmap](08-delivery/roadmap.md), [CP-00 acceptance](08-delivery/checkpoints/CP-00.md), [decisions](07-decisions/index.md).

## Repository convention
- `CallBackSurvey-specs`: authoritative requirements, contracts, decisions, acceptance.
- `CallBackSurvey-backend`: Python implementation and backend tests.
- `CallBackSurvey-frontend`: TypeScript/Next.js implementation and browser tests.
- `AGENTS.md` supplies coding-agent rules. Point coding agents in the implementation repositories at this specs repository.

## How to use the pack
Extract the contents into the root of the specs repository, **not into an additional nested directory**. Back up any existing local specifications/README before merging; the original prototype specification and screenshots from the provided archive are preserved in `99-references/prototype/`. No Git metadata or credentials are included. Treat the baseline as a proposed design: resolve the blocking decisions before accepting implementation checkpoints.

Product and architecture documents define shared constraints. Feature specs and contracts are authoritative for detailed behaviour. Later features are intentionally elaborated when their checkpoint approaches; no later feature is silently considered approved. Raise conflicts instead of guessing. Reference material is historical evidence, not current implementation instructions.

The baseline includes detailed CP-01/CP-02 acceptance criteria and initial feature specs for subsequent checkpoints. Some schemas and API endpoints are future-phase target contracts; implementing a checkpoint does not imply enabling later features. No application code or production approval is included.

## Status
- CP-00: Proposed; owner sign-off pending.
- CP-01 onward: Planned, not implemented or tested.
- Open decisions: [decision register](07-decisions/index.md), [scope](00-product/scope.md).
