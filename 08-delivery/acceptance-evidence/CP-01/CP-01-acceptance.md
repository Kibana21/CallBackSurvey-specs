# Checkpoint acceptance record — CP-01
Checkpoint: **CP-01 — Platform foundation and security (F001)**
Date / approved by: **31 December 2026 / Project owner** (explicit written acceptance in the working session; transcribed by the implementation agent)
Status: **Accepted — local synthetic development only. This is not production security approval.**

## Revision accepted
Content tree hashes of the working trees reviewed. They were computed with a temporary git index; no commit was made, and ignored files (`.env.local`, `.venv`, `node_modules`, build output) are excluded.

| Repository | Base commit | Accepted content tree |
|---|---|---|
| CallBackSurvey-specs | `c8a686a` | `7675b495f6cd0bffb35525d77c199c9212034c1b` (before this record and the status updates below) |
| CallBackSurvey-backend | `07bc7f8` | `28a1895259859a817eeeb46ed32580d336f3fb7c` |
| CallBackSurvey-frontend | `9202960` | `b13d4df10cac217674924deff064535d57ea4543` |

When the owner commits these trees, `git rev-parse HEAD^{tree}` should match the hashes above, for backend and frontend at least.

## Scope of acceptance (owner statement)
- All 24 F001 acceptance criteria (AC-F001-001..024).
- Final backend, frontend and end-to-end results: `make check` 195 passed; `pnpm check` 45 passed; `pnpm e2e` 15 passed; both leak scans clean.
- Defect fixes in sections 3 and 3a of [CP-01-acceptance-proposed.md](CP-01-acceptance-proposed.md) (revision 2).
- Implementation deviations in section 4 of the same record.
- The final database configuration: `Call360_db`, schema `callbacksurvey`, test schema `callbacksurvey_test`, single shared credential `callbacksurvey_user` (ADR-016 as amended and confirmed).
- Component-level accessibility verification of the runtime error pages.

The evidence and limitations are preserved unchanged in the proposed record (revision 2), [CP-01A-evidence.md](CP-01A-evidence.md) and [CP-01-progress.md](CP-01-progress.md) (historical).

## Conditions and open items (unchanged by this acceptance)
| Item | Status |
|---|---|
| CP00-001 (prototype credential) | **Unresolved.** The gate exception remains limited to isolated synthetic development in CP-01 and CP-02. It does not authorise access to or use of the file. |
| Database least-privilege separation (ADR-016) | **Open.** CP-09 production blocker. |
| Independent audit anchoring (ADR-014, OD-013) | **Open.** CP-09 production blocker. |
| Enterprise OIDC activation and validation (OD-001) | **Open.** Only the synthetic issuer has been exercised. |
| Group-based SoD residual risk (OD-014) | Accepted residual risk; revisit before production |
| In-process rate limiting, local unanchored checkpoints, Chromium-only E2E, `openapi-typescript` maintenance mode, audit append p95 144.5 ms at 50 writers | Documented limitations |

## Gate
Owner approval: **CP-01 accepted, 31 December 2026, for local synthetic development only.** CP-02 may be planned. CP-02 implementation requires the pre-start items in the [handover](../../handover/CP-01-completion-CP-02-handover.md) to be resolved and the owner's approval of a CP-02 plan.
