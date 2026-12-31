# F005 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F005-001 | AC-F005-001 | Fixture ILP+NFTF+selected-client yields intended resolved graph with rule trace; conflict/unknown blocks. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F005-002 | AC-F005-002 | Approved explicit matches; disallowed/unknown rejected or pending review per documented config. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F005-003 | AC-F005-003 | Publish newer version; original queued case pinned; explicit reassign reason required; no change historical run. Capture observed outputs + DB/audit evidence where relevant. |
