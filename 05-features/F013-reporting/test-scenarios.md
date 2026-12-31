# F013 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F013-001 | AC-F013-001 | Compare SQL fixture denominators; all no-answer attempts counted for contact but not pass denominator. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F013-002 | AC-F013-002 | Low-volume/access checks; override rates and findings not reported as confirmed. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F013-003 | AC-F013-003 | Usage event dedupe, currency and cost per connected call/successful case; no fake pricing. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F013-004 | AC-F013-004 | Consumer handles duplicate; simulate endpoint failure/retry/replay; never send PII/access URL by default. Capture observed outputs + DB/audit evidence where relevant. |
