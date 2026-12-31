# F012 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F012-001 | AC-F012-001 | Stage v1, edit v2, queued test retains v1; production reports exclude test. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F012-002 | AC-F012-002 | Deterministic scenario suite and expected outcome diff; harness failures counted separately. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F012-003 | AC-F012-003 | Run matched fixtures/config; store actual counts/metrics and human adjudication, not invented benchmarks. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F012-004 | AC-F012-004 | Missing/failed mandatory gate blocks release; approved evidence links version. Capture observed outputs + DB/audit evidence where relevant. |
