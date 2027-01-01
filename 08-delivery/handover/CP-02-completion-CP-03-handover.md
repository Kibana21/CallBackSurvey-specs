# CP-02 completion and CP-03 handover (for a fresh Claude Code session)

Date: 1 Jan 2027 · CP-02 **accepted** for local synthetic development only ([record](../acceptance-evidence/CP-02/CP-02-acceptance.md)) · **CP-03 not started.**

CP-03 implementation is **blocked** until the items in §6 are resolved or waived. The first of these is CP00-001, whose exception ended with CP-02 and has not been extended. The owner must also approve a CP-03 plan.

## 1. Start here (read in this order)
1. `CallBackSurvey-specs/AGENTS.md` (rule 9: UI/UX governance) and `CLAUDE.md`. The specs repository is the only source of requirements; `99-references/` is history only.
2. `08-delivery/roadmap.md` (pre-start deadlines, UI/UX rule) and `08-delivery/checkpoints/CP-03.md` (scope, UI/UX section, acceptance gate).
3. **`06-ui-ux/design-system.md`**, the authoritative UI/UX specification (Harbour 0.2.0), especially §7 Governance. Also `06-ui-ux/screen-inventory.md` (CP-03 screens) and `06-ui-ux/navigation.md` (Design group).
4. ADRs that bind CP-03:
   - ADR-006 (version pinning) and ADR-008 (hybrid surveys), both still **Proposed**;
   - ADR-017 (hybrid relational + JSON; `survey_versions.definition_document` is reserved for CP-03);
   - ADR-011, ADR-013, ADR-015, ADR-016, ADR-018.

   Also read `07-decisions/index.md` (OD-002, OD-005, OD-011).
5. `05-features/F004-survey-studio/` and `05-features/F005-assignment-rules/`. Their criteria are still one-line and must be elaborated: CP00-052/053.
6. Contracts and data:
   - `04-contracts/survey-schemas/` (survey-definition schema; known debt in `04-contracts/README.md`);
   - `04-contracts/program-schemas/` (program input meta-schema; `assignment-rule-document.v1.schema.json`);
   - `03-data/logical-data-model.md` (configuration model from CP00-048) and `03-data/state-machines.md` §7.
7. Implementation rules: `CallBackSurvey-backend/AGENTS.md` and `CallBackSurvey-frontend/AGENTS.md`. Frontend §11 holds the design-system implementation rules.

## 2. What CP-02 delivered (accepted)
**Backend** (`CallBackSurvey-backend` at `86bae5b`):
- migrations 0006–0009:
  - source registry;
  - configuration: program versions with JSON input schemas, survey placeholder, assignment rules, guard triggers;
  - requests, cases, AES-256-GCM encrypted context snapshots, assignments, case events, outbox, append-only triggers;
  - `call_attempts` (schema only).
- machine intake with a token-bound source, fail-closed classification, idempotent replay (HMAC-SHA-256 over RFC 8785) and conflict 409;
- program-schema validation with JSON pointers;
- transactional write set with fault injection;
- assignment resolution (READY / PENDING_ASSIGNMENT);
- case list/detail with masking;
- audited full-context retrieval;
- timeline;
- cancellation (C5/C11, 202 during a live attempt);
- staff manual intake;
- source administration;
- boot refusal for missing or weak keys.

**Frontend** (`CallBackSurvey-frontend` at `2893cd7`):
- worklist, case detail (Summary/Timeline tabs, schema-driven context viewer, assignment card, cancel dialog);
- audited full-context page;
- schema-generated manual intake form;
- source registry screens;
- the **Harbour** redesign of every CP-01 and CP-02 screen (shell, sidebar, account menu, tokens, shared components), plus the styled synthetic persona selector.

**Tests at acceptance:** backend 349, frontend 76, Playwright 25 (including 5 screenshot journeys); leak scans clean; zero CSP violations; performance p95 intake 52.23 ms and case read 37.19 ms.

**Seeded and sample data (dev schema `callbacksurvey`):**
- synthetic configuration: 3 program versions, 1 survey placeholder, 2 sources;
- review cases: REVIEW-PSV-001/002 (READY), REVIEW-PSV-003 (CANCELLED), REVIEW-SFU-001 (PENDING_ASSIGNMENT), REVIEW-MAN-001 (manual).

## 3. Environment (no secrets here)
- **Database:** PostgreSQL 15.12, localhost:5432, `Call360_db`. Schemas `callbacksurvey` (dev) and `callbacksurvey_test` (tests); single user `callbacksurvey_user` (ADR-016). Configuration is in each repository's gitignored `.env.local` (mode 600). **Never print, copy or regenerate it.**
  - Backend variable names: `APP_DATABASE_URL`, `CONTEXT_KEK`, `DEDUPE_HMAC_KEY`, `API_PORT=8001`, `SYNTHETIC_ISSUER_*`.
  - `AUTH_MACHINE_CLIENTS` is retired; the API refuses to boot if it is set.
- **Ports:** API **8001**, BFF **3000**, synthetic issuer **8090**. **Port 8000 is reserved for the owner's other application. Never use it.**
- **Never touch `GoogleLive/` or its credential file** (CP00-001).
- No git commits or pushes unless the owner asks. No CI/CD, Docker, Redis/TaskIQ, outbox relay, KMS, or new database roles, schemas or credentials.

## 4. Commands
| Purpose | Backend (`make …`) | Frontend (`pnpm …`) |
|---|---|---|
| Full gate | `check` | `check` (then `e2e`) |
| E2E | — | `e2e`: starts API, issuer and BFF on the test schema with ephemeral keys. Stop local services on 3000/8001/8090 first. |
| DB | `db-check`, `migrate`, `migrate-test`, `seed` | — |
| Run | `issuer`, `run` | `build && start` (production) or `dev` |
| Performance | `perf-intake` | — |

Screenshots for visual review are written by `e2e/screens.spec.ts` to `.local/screenshots/`.

## 5. Gotchas learned in CP-02 (avoid re-debugging)
**CSP and Next.js**
- The CSP is strict (`style-src 'self' 'nonce-…'`), and every route must render dynamically so the nonce applies. `not-found.tsx` calls `connection()`.
- Server-rendered `style=` is blocked, so don't use `next/image` for brand assets.
- The Radix **modal** DropdownMenu injects an un-nonced `<style>`; use `modal={false}`.
- Next.js's built-in 500 document is prerendered without a nonce (accepted limitation).
- Error boundaries use Next.js 16.3's `retry`.
- `next dev`/`next build` rewrite the Next.js agent block in `CallBackSurvey-frontend/AGENTS.md` between its `BEGIN`/`END` markers. Keep your own sections outside them.

**Design system**
- `tailwind-merge` must know every custom token (`src/lib/cn.ts`). Otherwise `text-body` is treated as a colour and silently drops `text-white`.
- Scrollable table regions must be focusable (axe `scrollable-region-focusable`); `TableCard` handles it.

**E2E**
- Page-header actions duplicate nav link names. Scope navigation assertions to `getByRole("navigation", { name: "Primary" })`.
- Sign-out is in the account menu.

**Database**
- In PL/pgSQL guard triggers, reference `NEW.column`.
- Use `JSONB(none_as_null=True)` for nullable documents.
- The DB session time zone is pinned to UTC.

**Tooling**
- The secret scanner flags shifted baseline lines; keep line positions stable and use an allowlist pragma on new hash lines.
- macOS `sed` has no `\b`; use `perl -pi`.
- The machine intake credential is the `SYNTHETIC_ISSUER_MACHINE_CLIENTS` entry for `synthetic-source-client`. Use it in memory only.

## 6. Must be addressed before CP-03 implementation starts
### 6.1 Blocking owner actions and decisions
| Item | Decision or action needed | Reference |
|---|---|---|
| **CP00-001** | Remediate the prototype credential, or record a new explicit owner decision. The exception ended with CP-02 and is **not** extended. | CP-00 acceptance; `08-delivery/reviews/CP-00-remediation.md` |
| ADR-006 | Accept immutable, version-pinned configuration (still Proposed; needed by CP-03) | `07-decisions/ADR-006-version-pinning.md` |
| ADR-008 | Accept the hybrid structured survey model, in which assignment selects only approved versions (still Proposed; needed by CP-03) | `07-decisions/ADR-008-hybrid-surveys.md` |
| CP00-004 / OD-002 | Persona name, voice and brand; AI-disclosure wording; identity checks (interim: BEH-001/002 forbid a human-officer claim and require disclosure). Consent and recording timing (CP00-047) may follow at CP-05. | `01-requirements/conversation-behaviour-requirements.md`; `07-decisions/index.md` |
| CP00-033 / OD-005 | Approved language set and translation policy (interim: unsupported language → human route) | same |
| CP00-046 | Obligations register (compliance-owned) | — |
| CP00-049 | Interim release evidence expected for CP-03 | — |
| OD-011 (reassignment part) | Reassignment and resume rules across attempts for CP-03 assignment changes (snapshot correction already decided in D-06: cancel + resubmit) | `07-decisions/index.md` |

### 6.2 Specification work to complete and approve (the agent can draft)
| Item | Work | Reference |
|---|---|---|
| CP00-028 | Redesign the survey-definition schema: blocks, question types, rubric, gates, compound predicates, translations. It becomes `survey_versions.definition_document` (ADR-017). | `04-contracts/survey-schemas/` |
| CP00-029 | Fact/variable registry; fix the example's semantic defects (unreachable `greeting_done`, missing default transitions) | `04-contracts/README.md` |
| CP00-026 | Version lifecycle per artefact (program, survey, rule, profile): draft → staged → approved/active → superseded, maker/checker, activation preserving prior assignment | `03-data/state-machines.md` §7 |
| CP00-052 / CP00-053 | Elaborate F004/F005 acceptance criteria and test scenarios as measurable Given/When/Then, with traceability | `05-features/F004…`, `F005…`, traceability matrix |
| Contracts | Internal authoring APIs: programs, survey versions, graph lint, approval, activation, assignment rules and simulator. No invented endpoints. | `04-contracts/openapi.yaml` |
| UI mockups | Survey Studio, program configuration, assignment rules and simulator, built on Harbour (§7 below). Owner review before coding, as required by CP-03.md. | `06-ui-ux/` |
| CP-03 plan | Batches, AC traceability, migrations, and the **G-9 UI/UX section**, for owner approval **before** coding | `08-delivery/plans/` |

### 6.3 Carried constraints (they must not regress)
- All CP-01 and CP-02 criteria and gates stay green, including the design-system tests, zero CSP violations and the leak scans.
- CP-03 must extend the CP-02 configuration model compatibly (CP00-048). Pinned assignments on existing cases are never rewritten (ADR-006).
- No real data, AI provider calls or telephony. Synthetic fixtures only.
- Production blockers stay open: database least privilege, audit anchoring (OD-013), enterprise OIDC (OD-001), key custody (OD-012).

## 7. UI/UX governance (mandatory; authoritative text in [design-system.md §7](../../06-ui-ux/design-system.md#7-governance-mandatory-owner-direction-1-jan-2027))
Summary for this handover; §7 wins on any difference.
- **G-1** The design system is the authoritative UI/UX specification.
- **G-2** It applies to every frontend feature and every checkpoint with screens, starting with CP-03: Survey Studio, program configuration, assignment rules and simulator.
- **G-3** Reuse the existing shell and sidebar, tokens, typography, palette, shared components, buttons and form controls, tables and pagination, dialogs and confirmations, status indicators, and loading, empty and error states.
- **G-4** No independent theme, alternative component library or inconsistent layout without the owner's explicit approval.
- **G-5** Extend the design system rather than styling a single page. New shared components and tokens are recorded in design-system §3/§4 in the same change. Changing existing tokens, the palette or the shell needs approval.
- **G-6** Preserve and extend the design-system validation tests; never weaken them.
- **G-7** UI/UX compliance is part of the definition of done for every checkpoint with frontend changes.
- **G-8** Capture real-browser screenshots of every new or changed screen at 1280/1440/1920 px, plus 1024/390 px for primary screens, and inspect them by eye.
- **G-9** Every plan and handover has a UI/UX section.
- **G-10** The governance does not authorise redesigns or new infrastructure.

**Expected CP-03 design-system extensions (G-5, each for owner approval in the CP-03 plan):**
- a shared `ui/dialog` extracted from the cancel and revoke dialogs;
- a survey graph canvas and node styles;
- a version diff view;
- a rule-trace / simulator result view;
- a status vocabulary for draft, staged, approved, active and superseded.

## 8. UI/UX (G-9 section for this handover)
- **Design system:** `06-ui-ux/design-system.md` revision 0.2.0 (Harbour, approved 1 Jan 2027).
- **Screens CP-03 is expected to add** (per `screen-inventory.md`):
  - program configuration;
  - Survey Studio (blocks, routing graph, variable registry, previews, versions, diff, approval);
  - assignment rules;
  - assignment simulator.
- **Reuse:**
  - `AppShell` with new "Design" navigation entries (permission-gated, delivered features only);
  - `PageHeader`, `Card`, `TableCard` with cursor pagination, `Field`/`.control`, `StatusPill`, `Callout`, `EmptyState`, `Skeleton`, `LinkTabs`, `Button`.
- **Screenshot plan:** extend `e2e/screens.spec.ts` with every CP-03 screen and its empty, error and dialog states, at the G-8 viewports.
- **Known UI limitations carried over:**
  - the local organisation logo, pending the official asset;
  - the Next.js built-in 500 document.
