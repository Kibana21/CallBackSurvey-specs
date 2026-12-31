# Cross-cutting scenarios
- Request replay/race: concurrent same source + ID same payload; repeat returns same case; conflict with changed payload; same ID from another permitted source creates different case. Verify outbox transaction by rollback.
- Scope: machine client source A cannot access B; staff without case/evidence scope denied playback/download; survey maker cannot approve own draft; reviewer cannot alter original AI result.
- Version pin: stage/publish v1, queue call, activate v2, original case executes v1 with hashes; explicit reassignment authorized only before attempt; stale transition version rejected.
- State guard: model attempts to skip identity and disclose details; reject tool, no restricted fields in context. Prompt injection fields treated as data.
- Recover: crash between outbox commit and delivery, provider dial intent unknown, worker lease expires; dedupe, reconcile; no blind redial. Browser disconnect makes partial evidence explicit.
- Call trace: attempt/session/evaluation/review correlation, delivered audio seek, raw vs validated response, correction history and closure decision.
- Retention: synthetic expiry with legal hold denies deletion, approved purge logs removal metadata; access expires. Production retention policy pending.
- Performance: 10 independent synthetic browser streams initial target; measure response p50/p95, errors, queue depth, answer leakage/incorrect routing, task/recovery and costs. Report actual data and limits.
- External delivery: webhook signature/replay, dedupe, dead letter and retry, registered destination only, minimal approved output.
