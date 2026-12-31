# Solution architecture

## Boundary and deployment units
Standalone API-driven callback platform. External sources own customer/policy context; the platform owns requests, cases, snapshots, calls, survey responses and audited results. No CRM/PAS or customer/agent master.

```mermaid
flowchart TD
  Source[Authorised source] --> API[FastAPI control plane]
  UI[Next.js operations portal] --> API
  API --> DB[(PostgreSQL)]
  API --> O[Transactional outbox in PostgreSQL]
  O --> RL[Outbox relay]
  RL --> Q[(Redis broker)]
  Q --> W[TaskIQ workers]
  W --> DB
  W --> V[Async Python voice workers]
  V --> C[Conversation engine + prompt compiler]
  C --> DB
  V <--> P[Provider adapter - Gemini first]
  V <--> T[Browser audio - later Genesys]
  V --> S[(Object storage)]
  W --> S
  W --> E[Evaluation + Python rules]
  E --> DB
  W --> H[Signed result webhooks]
  H --> Source
```

One modular Python codebase (ADR-002). Deployable processes are introduced only when required: CP-01 runs the API (plus the Next.js BFF); CP-02 writes transactional outbox records; voice workers are introduced at CP-05; the outbox relay, TaskIQ workers and Redis broker are deployed together when a checkpoint first requires asynchronous tasks (planned CP-06), later also running scheduling/dial jobs (CP-08). Shared domain services/repositories, no direct cross-module table mutations without interfaces. PostgreSQL transactions hold authoritative state, outbox and business scheduling/lease records (ADR-003). TaskIQ + Redis is the target background execution architecture (ADR-011); the outbox relay is responsible only for reliable publication to TaskIQ; Redis is non-authoritative and tasks are republished from PostgreSQL after broker loss. No custom job framework. Single enterprise organisation with an organisation scope dimension (ADR-013). Object storage holds evidence, DB indexes and hashes it; no static unauthenticated recordings. UI receives authorised SSE/WebSocket events, queries durable state after reconnect. See backend, voice and security docs.

## Major components
- Programs define approved input/output schema, assignment policy and call disposition actions. Survey references resolve at case assignment; freeze complete snapshot.
- Case intake authority is the authenticated source; supplied source ID cannot override credential claims.
- Conversation engine is provider-neutral, executes structured state graph with allowed tools and domain rules. Prompt compiler provides scoped context; semantic interpretation is untrusted. Browser demo is an adapter, not production recording authority.
- Evaluation is asynchronous, versioned and replayable. Preserve original model output in protected evidence with schema validation; rules decide automated result. Human decisions are separate.
- Result API and signed webhooks disclose only program-approved result fields and the opaque references needed to track case.

## Process + failure boundaries
API does not block on audio or inference. TaskIQ workers act on durable PostgreSQL business records with leases and fencing; before live dial verify case still eligible and no active attempt. Persist provider dial intent/idempotency reference before dial; reconcile unknown outcome with provider and require manual action if unsupported. Stale lease alone never authorises another call. Use bounded backpressure, explicit provider quota/concurrency settings, timeouts and per-call isolation. Evaluation failure is retryable independent of call. Handle duplicate/out-of-order events based on source ID/sequence; do not infer audio played just because generated. Broker failure (if one is later introduced) does not erase case state.

## Initial assumptions
Python 3.12 (pinned, ADR-001), uv, FastAPI, Pydantic v2, SQLAlchemy 2 async + Alembic, PostgreSQL, Next.js/React TypeScript BFF, OpenTelemetry, S3-compatible object storage abstraction with local emulator (from CP-05). TaskIQ + Redis target background execution, deployment deferred until required (ADR-011). Model use starts with existing Gemini Live browser workflow, subject to the SPIKE-01 feasibility outcome; no production provider/region selected yet. Architecture supports adapters for OpenAI Realtime/GPT-Live/chained voice and telephony, not mandated for early implementation. See ADR register.
