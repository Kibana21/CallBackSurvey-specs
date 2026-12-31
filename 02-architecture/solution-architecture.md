# Solution architecture

## Boundary and deployment units
Standalone API-driven callback platform. External sources own customer/policy context; the platform owns requests, cases, snapshots, calls, survey responses and audited results. No CRM/PAS or customer/agent master.

```mermaid
flowchart TD
  Source[Authorised source] --> API[FastAPI control plane]
  UI[Next.js operations portal] --> API
  API --> DB[(PostgreSQL)]
  API --> O[Transactional outbox]
  O --> W[TaskIQ workers]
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

One modular Python codebase, three deployable processes: API, async voice workers, task workers/scheduler. Shared domain services/repositories, no direct cross-module table mutations without interfaces. Postgres transactions hold authoritative state. Redis broker/coordination is expendable; durable outbox and scheduler records in DB; reconcile messages after restart. Object storage holds evidence, DB indexes and hashes it; no static unauthenticated recordings. UI receives authorised SSE/WebSocket events, queries durable state after reconnect. See backend, voice and security docs.

## Major components
- Programs define approved input/output schema, assignment policy and call disposition actions. Survey references resolve at case assignment; freeze complete snapshot.
- Case intake authority is the authenticated source; supplied source ID cannot override credential claims.
- Conversation engine is provider-neutral, executes structured state graph with allowed tools and domain rules. Prompt compiler provides scoped context; semantic interpretation is untrusted. Browser demo is an adapter, not production recording authority.
- Evaluation is asynchronous, versioned and replayable. Preserve original model output in protected evidence with schema validation; rules decide automated result. Human decisions are separate.
- Result API and signed webhooks disclose only program-approved result fields and the opaque references needed to track case.

## Process + failure boundaries
API does not block on audio or inference. Workers claim durable jobs atomically, with leases and fencing; before live dial verify case still eligible and no active attempt. Persist provider dial intent/idempotency reference before dial; reconcile unknown outcome with provider and require manual action if unsupported. Stale lease alone never authorises another call. Use bounded backpressure, explicit provider quota/concurrency settings, timeouts and per-call isolation. Evaluation failure is retryable independent of call. Handle duplicate/out-of-order events based on source ID/sequence; do not infer audio played just because generated. Redis failure does not erase case state.

## Initial assumptions
Python 3.12+, uv, FastAPI, Pydantic, SQLAlchemy 2 async + Alembic, PostgreSQL, Redis + TaskIQ, Next.js/React TypeScript, OpenTelemetry, object storage with local development equivalent. Model use starts with existing Gemini Live browser workflow; no production provider/region selected yet. Architecture supports adapters for OpenAI Realtime/GPT-Live/chained voice and telephony, not mandated for early implementation. See ADR register.
