# Cross-cutting scenarios
Revision 0.2.0-proposed. IDs are mapped in 08-delivery/traceability-matrix.md.
- **ST-001** Request replay/race: concurrent same source + ID same payload; repeat returns same case; conflict with changed payload; same ID from another permitted source creates different case. Verify outbox transaction by rollback.
- **ST-002** Scope: machine client source A cannot access B; staff without case/evidence scope denied playback/download; survey maker cannot approve own draft; reviewer cannot alter original AI result.
- **ST-003** Version pin: stage/publish v1, queue call, activate v2, original case executes v1 with hashes; explicit reassignment authorized only before attempt; stale transition version rejected.
- **ST-004** State guard: model attempts to skip identity and disclose details; reject tool, no restricted fields in context. Prompt injection fields treated as data.
- **ST-005** Recover: crash between outbox commit and delivery, provider dial intent unknown, worker lease expires; dedupe, reconcile; no blind redial. Browser disconnect makes partial evidence explicit.
- **ST-006** Call trace: attempt/session/evaluation/review correlation, delivered audio seek, raw vs validated response, correction history and closure decision.
- **ST-007** Retention: synthetic expiry with legal hold denies deletion, approved purge logs removal metadata; access expires. Production retention policy pending.
- **ST-008** Performance: 10 independent synthetic browser streams initial target; measure response p50/p95, errors, queue depth, answer leakage/incorrect routing, task/recovery and costs. Report actual data and limits.
- **ST-009** External delivery: webhook signature/replay, dedupe, dead letter and retry, registered destination only, minimal approved output.
