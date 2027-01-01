# Screen inventory

Visual and interaction design for every screen listed here is governed by [design-system.md](design-system.md) (authoritative; §7 Governance).
| Screen | Key contents/actions | Checkpoint |
|---|---|---|
| Sign-in/access denied | enterprise SSO via Next.js BFF (synthetic selector local/test only), safe errors, session expiry, sign-out | CP-01 |
| Access admin/audit | roles/permissions/SoD view, role-assignment grant/revoke with scope and reason, audit search, integrity verification result | CP-01 |
| Callback case list | ID, source/reference, program, market, status, assignment/outcome, due, filters, pagination | CP-02 |
| Case detail | immutable context snapshot authorised, assignment versions & reason, timeline, cancellation; attempts/evidence/review tabs progressively | CP-02 |
| Program configuration | input/output schema, survey assignment, profile refs, status/version | CP-03 |
| Survey Studio | blocks/question types, graph routing, variable registry, state/prompt preview, staged/published versions, diff, approval | CP-03 |
| Assignment simulator | synthetic inputs, evaluated rule trace, selected version/unknown | CP-03 |
| Text simulator | state, candidate answer, backend validation, next action and trace | CP-04 |
| Browser test console | schema form, stage version, start/end, timer, interruption, live transcript/checklist | CP-05 |
| Call history | attempts incl no-answer, duration, dispositions, evidence status, outcome, search/filter | CP-05 |
| Call detail | secure playback, timestamped transcript, question response revisions, flags/evidence seek, trace | CP-05 |
| Evaluation panel | original result, rule trace, failure/retry, version and findings | CP-06 |
| Review workbench | queue/SLA, assignment, evidence seek, review decision, follow-up, close reason | CP-06 |
| Test Lab | run suite, version pin, actual metrics, regression diff and release evidence | CP-07 |
| Call queue | due, priority, retries, calling window, cancel/reschedule/reconcile | CP-08 |
| Dashboard/reports | definitions, denominators, filters, contact/completion, confirmed vs suspected, cost | CP-09 |
| Integration diagnostics | source identity/permissions, registered endpoint, signed delivery status/retry | CP-02/09 |

Prototype screenshots in 99-references/prototype/screenshots inspire live call and replay workflow; they are not final UI, and the replay selector bug is not copied into implementation.
