# Non-functional requirements

Revision 0.2.0-proposed. Acceptance mapping of NFRs is in 08-delivery/traceability-matrix.md (NFR section). All numeric targets below are **proposed POC/initial acceptance targets**, not measured results or production SLAs; refine with the owner and approved provider/network constraints.

| ID | Requirement | Verification / initial target |
|---|---|---|
| NFR-SEC-001 | Enterprise OIDC via Next.js BFF with server-side sessions and protected cookies; server RBAC with organisation/market/program/source scopes; service identities with source scopes; deny by default; synthetic auth refused outside local/test | Negative authentication/authorisation tests; source isolation |
| NFR-SEC-002 | TLS, encrypted DB/object storage, secret manager/no committed credentials | Config inspection, key rotation drill |
| NFR-SEC-003 | Do not place PII/recordings/transcripts/raw prompts in generic logs/traces | Synthetic sentinel scan, masked UI fields, controlled downloads |
| NFR-SEC-004 | State-dependent data access; no expected recall values before validation; untrusted prompt inputs | Adversarial tool/prompt and disclosure tests |
| NFR-AUD-001 | Append-only audit events with SHA-256 hash chain, serialised per-chain sequence, verification and checkpoints (audit-integrity.md); restricted access, correlation; independent anchoring before production | DB mutation denial, tamper/verification detection, concurrency contiguity, access event; anchoring verified at CP-09 |
| NFR-DATA-001 | Data minimisation and configurable retention/legal hold with approved deletion | Retention test with synthetic data; no production policy assumed |
| NFR-DATA-002 | Model and storage region/processing approved before customer use | Recorded governance decision and regional config |
| NFR-REL-001 | Persist state and PostgreSQL outbox transactionally; outbox relay publishes to TaskIQ at least once; TaskIQ consumers idempotent; Redis loss recoverable from PostgreSQL (ADR-011) | Kill worker between commit/publish; reconcile without duplicate case/call |
| NFR-REL-002 | Distinguish missing/partial evidence, incomplete survey, provider and evaluation errors | Fault injection, no false PASS |
| NFR-REL-003 | DB and object backup/restore; operational reconciliation | Restore drill; proposed RPO/RTO to be agreed |
| NFR-PERF-001 | Initial 10 concurrent independent browser test calls | Controlled load test; verify no lost answers/cross-session leakage; quota check |
| NFR-PERF-002 | Measure audible response delay P50/P95; separate turn detection, model and playback | Proposed POC goal P95 <= 2s for simple turn where feasible, not a vendor promise |
| NFR-PERF-003 | Intake/read APIs measured under representative load; proposed P95 <= 500ms excluding external calls | Load with 10 callers + intake; queue/timeouts recorded |
| NFR-OBS-001 | Correlated case/attempt/session/tool/trace IDs, latency histograms, queue depth, errors, costs | Synthetic trace drill; alerts and runbook |
| NFR-ACC-001 | Keyboard navigation, focus and accessible status labels; responsive operations UI | Playwright keyboard tests and manual review |
| NFR-QUAL-001 | Golden scenario regression; mandatory gates 100% on agreed fixture suite; compare classification precision/recall | Fixed versioned dataset; human adjudication; actual threshold pending |
| NFR-PORT-001 | Provider adapters and capability matrix; test fake adapter | Contract tests for provider events; no claim every provider has feature parity |

Production availability/backup SLO, max retained audio, permitted languages, retry and contact policy, review SLA and quality thresholds require approval before real usage. Test and production data, queues, credentials and evidence prefixes must be isolated.
