# F009 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F009-001 | AC-F009-001 | No answer does not produce PASS; customer callback request coexists with captured fields. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F009-002 | AC-F009-002 | Test golden red flag/concern/unanswered/verification failure; invalid LLM schema no PASS. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F009-003 | AC-F009-003 | Inject model timeout; retry evaluation only; unchanged inputs no duplicate results; versioned re-evaluation. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F009-004 | AC-F009-004 | Check evidence pointers/time and output schema; external source only approved own results. Capture observed outputs + DB/audit evidence where relevant. |
