# CP-02 API examples (synthetic)

Each file is mapped in `manifest.json` to the schema it validates against (and, for requests, to the program schema its `variables` must satisfy, or must fail). All values are synthetic.

| Scenario | Files | Operation → status |
|---|---|---|
| Insurance compliance submission | 01 request, 02 response | submitCallback → 201 READY |
| Identical replay | 01 request again, 03 response | submitCallback → 200 (original receipt; no new business rows) |
| Conflicting replay | 04 request (premium changed), 04 problem | submitCallback → 409 IDEMPOTENCY_CONFLICT |
| Replay after schema evolution (v2 ACTIVE) | 01 request again → 03 response; 05 v1-shaped new request → 05 problem; 05 v2 request → 05 response | 200 original receipt / 422 `/variables/policy/riders` / 201 pinned to v2 |
| Different generic program, pending assignment | 06 request (SERVICE_FOLLOW_UP), 06 response | submitCallback → 201 PENDING_ASSIGNMENT |
| Source-facing retrieval | 07 | getCase (source) → 200 SourceCaseView |
| Staff masked retrieval | 08 (insurance: everything masked), 09 (generic: only INTERNAL `campaign_code` in clear) | getCase (staff) → 200 CaseDetail |
| Authorised context retrieval | 10 | getCaseContext → 200 (audited, no-store) |
| Cancellation | 11 request, 11 response | cancelCase → 200 CANCELLED |
| Cancellation during live attempt; repeat | 12 response, 12 problem | cancelCase → 202 / 409 CANCEL_ALREADY_REQUESTED |
| Manual synthetic intake | 13 | submitManualCallback → 201 |
| Case events (case_events + outbox envelope) | 14, 15, 16 | — |

Examples 01 and 06 share an identical envelope and differ only in `variables`, so the same API and tables serve both programs (ADR-017).
