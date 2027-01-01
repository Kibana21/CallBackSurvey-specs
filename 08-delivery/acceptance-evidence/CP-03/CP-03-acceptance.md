# Checkpoint acceptance record — CP-03
Checkpoint: **CP-03 — Survey authoring and assignment (F004, F005)**
Date / approved by: **1 January 2027 / Project owner.** Written instruction "Final CP-03 Closure and Formal Acceptance" in the working session: CP-03 is formally accepted under that instruction if the targeted closure items pass and no material new blocker is discovered. Both conditions were met (below). Transcribed by the implementation agent.
Status: **Accepted — local synthetic functional acceptance only.** This is not production approval and not compliance approval. It does not extend the CP00-001 exception.

## What this acceptance is and is not
- **It is** the owner's acceptance that the CP-03 functionality (authoring, validation, maker-checker governance, survey selection, simulator, hold and withdrawal) is built and demonstrated on synthetic data, on one local machine.
- **It is not** approval to use real customer data, to call a customer, to connect an AI provider, or to deploy. No conversation has been executed, no model has spoken any authored wording, and no telephone call has been made.
- Every approval recorded inside the application is an approval of synthetic, test-only configuration on static evidence. None is a production or compliance approval. The compliance decisions listed in the proposed record §12 are still open.

## Revision accepted
The agent made no commits or pushes and staged nothing. **No revision identifier was invented and no tree hash was computed.**

| Repository | Last owner commit | State at acceptance |
|---|---|---|
| CallBackSurvey-specs | `634761a` (1 Jan 2027 19:34) | Uncommitted working tree on that commit: the Milestone 4 and closure specification changes and records |
| CallBackSurvey-backend | `2aca833` (1 Jan 2027 19:34) | Uncommitted working tree on that commit: the Milestone 4 code and tests, one closure test file, `SPECS_REVISION` |
| CallBackSurvey-frontend | `0723a13` (1 Jan 2027 19:34) | Uncommitted working tree on that commit: the Milestone 4 code and tests, the closure changes, `SPECS_REVISION` |

The owner's 19:34 commits hold the Milestone 1 to 3 work. Everything from Milestone 4 and this closure is uncommitted and is for the owner to review and commit. `SPECS_REVISION` in both code repositories now says this (it previously still described Milestone 3 as uncommitted on `a80e3a7`).

## Closure items (owner instruction §1 to §3)

| Item | Result |
|---|---|
| §1 Scenario rows for AC-F004-095..098 | Added as TC-F004-095..098, naming the tests that already existed and ran. A script check at closure found every F004 criterion (99) and every F005 criterion (52) with a scenario row of the same number, and no scenario without a criterion. Traceability §13 |
| §1 `SPECS_REVISION` | Reviewed and brought up to date in both code repositories, as above |
| §2 Optional Yes/No values | **Defect confirmed and fixed.** In the shared schema form an optional Yes/No value was a tick box, so "not provided" was sent and stored as No (and a Milestone 4 test had recorded that as expected). It is now a pick-list: Not provided, Yes, No. A value that is not provided is left out. Required Yes/No values are unchanged. The backend needed no change: validation, the condition engine and the selection engine already treated a missing value as missing, and this is now tested. AC-F005-051 |
| §2, found while testing | **Second defect fixed.** The Add and Remove buttons of a list inside the manual request form, and inside the Add example dialog, also sent the form. On a complete request form, "Add rider" submitted the request before the rider was entered. They are now plain buttons; a test asserts nothing is sent |
| §3 Hold status | A published survey on hold now shows "Live" (or "Replaced") **and** "On hold · not in use" beside the title, in Survey Studio and on its review page. The read-only notice says "live, currently on hold". The lifecycle state is unchanged. AC-F005-052 |
| §3 Historical review wording | A decided review is worded as a record: "What was reviewed", "First version: nothing was live before it.", and, when the version is on hold or withdrawn, a sentence that the approval is the record of the review. A pending review is unchanged |

No new dependency, column, database object, role, credential, queue or infrastructure. No contract change. No backend application code changed in the closure.

## Final verification (actual runs, final code, 1 Jan 2027)

| Gate | Command | Result |
|---|---|---|
| Backend: lint, types, security, all tests, contract, migrations, leak scan | `make check` | exit 0, **648 passed** (634 before, plus 14 for AC-F005-051); leak scan ok |
| Frontend: lint, types, format, unit and component tests, audit, secret scan | `pnpm check` | exit 0, **184 passed** in 22 files (176 before, plus 8) |
| Complete browser suite | `pnpm e2e` | exit 0, **64 passed**; zero CSP violations; leak scan ok |
| Migrations | `alembic current` (development schema) | `0012 (head)`; no migration added |

Order: backend gate, frontend gate, browser suite. No application code changed after them. Screens 247 and 248 were regenerated by that run and inspected by eye.

**Not repeated in the closure, stated plainly:**
- The paced runs (human-paced journey, keyboard-only rule authoring, wait screen) and the performance runs. Their Milestone 4 results stand as recorded in the proposed record §5 and §6. No backend application code changed since the performance run; the frontend changes are the form control, two buttons' type, a status pill and review wording.
- AC-F005-051 was not run in a browser or through the HTTP API. Neither synthetic program has an optional Yes/No field, and no fixture or development data was changed to add one. It is shown on the real form components, the schema validator that intake uses, the condition engine and the selection engine.

## Scope of acceptance
- The functional implementation of F004 (program setup, module library, conversation styles, Survey Studio, validation, preview, routing picture, maker-checker governance, hold and withdrawal) and F005 (calculated fields, survey selection rules, independent test examples, simulator, automatic and supervisor assignment, "Why this survey", pending-case resolution).
- **151** CP-03 acceptance criteria: AC-F004-001..099 and AC-F005-001..052, mapped to tests in [CP-03-traceability.md](../../plans/CP-03-traceability.md) §10 to §13.
- Milestones 1 to 4, with the evidence preserved unchanged in [M1-evidence.md](M1-evidence.md), [M2-evidence.md](M2-evidence.md), [M3-evidence.md](M3-evidence.md) and [CP-03-acceptance-proposed.md](CP-03-acceptance-proposed.md).
- Performance as recorded in the proposed record §6 (one development machine; not an SLA).
- The Harbour design system with the extensions recorded in design-system §4.1.

## Limitations accepted by the owner
Named in the instruction:
- **Indirect publication-compatibility test boundary.** AC-F005-015 (b) at Publish is demonstrated with the change introduced at the one function that reads it, because the two synthetic programs cannot produce it through the API.
- **Display-name fallback.** Colleague names are known only for people who have signed in since the portal started; otherwise a neutral label is shown (decision 3.1).
- **Synthetic-only limitations**, as listed in the proposed record §11. One entry there is now out of date: "a Yes/No field cannot be left not provided" was fixed in this closure.

Remaining minor limitations, recorded at closure:
- Lists of surveys (Survey Studio list, version history, "where used") show the lifecycle status only. The hold is shown on the survey's own page, its review page, in the simulator, in pick-lists and on affected cases. The list contract does not carry the hold.
- AC-F005-051 has no browser or API-level run (above).
- On the review page the approval note and its added sentence are not separated by punctuation after a quoted comment. Cosmetic; left so that no code changed after the final runs.
- The 1280, 1920 and 1024 px captures from Milestone 4 were reviewed as contact sheets for layout only.
- Paced and performance runs were not repeated in the closure (above).

## Boundaries kept
- Development data preserved, checked read-only after the final runs: 5 cases, 5 assignments, 5 snapshots, 1 decision; program version 3 (the user-authored draft with the spouse-name field) is still `ARCHIVED` with its content; version 4 is live. Automated tests used the isolated test schema only.
- `GoogleLive/` and the Gemini credential files were not accessed, listed, moved or modified. `.env.local` in both repositories is unchanged (modification time 1 Jan 07:31).
- No AI-provider call, real customer data or telephone call. No database role, credential, queue, dependency, CI/CD or deployment infrastructure. Ports 3000, 8001 and 8090; port 8000 untouched.
- Nothing staged, committed or pushed.

## Conditions and open items (unchanged by this acceptance)
| Item | Status |
|---|---|
| **CP00-001 (prototype credential)** | **Open and unremediated.** The temporary exception covered isolated, local, synthetic CP-03 work only. **It expired with this acceptance.** It does not extend to CP-04, SPIKE-01, provider access or any later checkpoint. Remediation or a new, explicitly scoped owner decision is needed before any further work |
| Compliance decisions | Open: AI disclosure wording and timing, persona and brand, identity verification and sensitive data (OD-002, CP00-004); recording and consent timing (CP00-047); languages (OD-005, CP00-033); obligations register (CP00-046); wording library; opt-out and handoff (CP00-008); outcome rules (OD-015); interim release evidence (CP00-049); real data (OD-008) |
| Production readiness | No conversation engine, model integration, voice, telephony, evaluation, scheduling, relay or workers; no deployment, CI/CD, observability, backup or recovery; single-process rate limiter; local synthetic identity issuer; one shared database credential (ADR-016) |
| Hold and withdrawal at call start | Hold and withdrawal stop assignment and flag cases today. Refusing to start a call is a gate the future call-start path must enforce (CP-04 handover §4) |

## Gate
Owner approval: **CP-03 accepted, 1 January 2027, as local synthetic functional acceptance only.**

CP-04 is **not started and not authorised**. Nor are SPIKE-01, AI-provider integration, voice processing or telephony. The gates are in the [CP-03 completion and CP-04 handover](../../handover/CP-03-completion-CP-04-handover.md) §1. The agent waits for the owner's next instruction.
