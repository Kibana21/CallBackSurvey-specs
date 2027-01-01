# F003 — Test scenarios

Revision 0.4.0-proposed (CP-02A final). **Final draft — owner approval pending.** Planned, not executed. Local only (ADR-015), schema `callbacksurvey_test` (ADR-016), synthetic data. Factory-inserted cases and attempts (D-05) exist only under `tests/`; a static test asserts that no `src/` code inserts into `call_attempts`. Each scenario checks persisted rows and audit.

| Test ID | Acceptance | Layer | Procedure | Expected result / evidence |
|---|---|---|---|---|
| TC-F003-001 | AC-F003-001 | API integration (parametrised) | Seed 40 SG/MY × A/B cases; list as OPS, a source-A-scoped assignment, SUP, ADM, machine; GET one out-of-scope case. | Expected sets; 403/403; 404; full pages. |
| TC-F003-002 | AC-F003-002 | API integration | 60 cases; page with limit 25; insert 3 between pages; each filter; tamper the cursor; reuse a cursor with another filter. | 25/25/10, no duplicates or gaps; exact filters; 422 ×2. |
| TC-F003-003 | AC-F003-003 | API integration + scan | Accept examples 01 and 06 with sentinel values; read list and details; compare `context_summary` with the schema leaves. | Pointers/classes equal; INTERNAL-only values; 0 sentinel hits. |
| TC-F003-004 | AC-F003-004 | API integration | GET `/context` as SUP, out-of-scope SUP, OPS, AUD, REV; then with the audit writer patched to raise; spy on decrypt. | 200 (+ audit, no-store) / 404 / 403 / 403 / 404; forced failure 503, no context, decrypt not called. |
| TC-F003-005 | AC-F003-005 | Unit + API | Factory NO_ANSWER and CONNECTION_FAILED attempts on a READY case; read the detail; transition property test. | READY, null outcome, `has_live_attempt` false; no attempt-driven CLOSED. |
| TC-F003-006 | AC-F003-006 | API integration | Accept → cancel; timeline as SUP (limit 1 paging) and with a source token. | Ordered, complete, controlled codes only; 403 for source. |
| TC-F003-007 | AC-F003-007 | API integration | Cancel READY and PENDING_ASSIGNMENT cases as OPS; check rows, event, outbox, audit, `xmin`; send a free-text reason. | 200 CANCELLED; version +1; one transaction id; 422. |
| TC-F003-008 | AC-F003-008 | API integration | Factory IN_PROGRESS case + live attempt; cancel as SUP. | 202; flag set; status unchanged; event/outbox/audit. |
| TC-F003-009 | AC-F003-009 | Unit table + concurrency | 9 states × {cancel without / with live attempt}; API per illegal state; stale version; 10 concurrent cancels. | Table matches §1; codes per AC; one success; 0 changes on rejection. |
| TC-F003-010 | AC-F003-010 | DB integration | UPDATE/DELETE attempts (rolled-back savepoints) on snapshots, assignments, case events and ACTIVE version content; a permitted ACTIVE → SUPERSEDED state change; decrypt after cancellation. | Trigger errors; the state change succeeds; equal document; hash unchanged. |
| TC-F003-011 | AC-F003-011 | Unit + component | `can_start` over states × assignment × survey executability; render a PENDING_ASSIGNMENT detail. | Only READY + assigned + executable is startable (none in CP-02); banner in `role="status"`. |
| TC-F003-012 | AC-F003-012 | API integration | Cancel twice (original version, then current version) on a CANCELLED case and on a cancel-requested case; count events, outbox and audit before and after. | 409 `ALREADY_CANCELLED` / `CANCEL_ALREADY_REQUESTED`; 0 new rows; version unchanged. |
| TC-F003-013 | AC-F003-013 | Component (Vitest) + static | Render detail/context components with 4 payloads (3 programs + an unseen fixture schema); grep `src/` for program codes and field names. | Correct labels, fieldsets and "Protected" markers; 0 static hits. |
| TC-F003-014 | AC-F003-014 | Component + API | Generate forms for each schema; assert controls and constraints; submit valid data; bypass client validation with a crafted BFF request. | Controls per AC; valid 201; crafted 422. |
| TC-F003-015 | AC-F003-015 | API integration | `GET /manual-intake/programs` as OPS and as a persona without SG scope. | Expected lists; no API sources. |
| TC-F003-016 | AC-F003-016 | Playwright + axe | Flows in the AC, with keyboard-only variants and forced error/forbidden/empty responses; API on port 8001. | All pass; axe 0 serious/critical; navigation gating for 4 personas. |
