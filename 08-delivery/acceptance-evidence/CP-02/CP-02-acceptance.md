# Checkpoint acceptance record — CP-02
Checkpoint: **CP-02 — Customer intake and callback case management (F002, F003)**
Date / approved by: **1 January 2027 / Project owner.** Explicit written acceptance in the working session; transcribed by the implementation agent.
Status: **Accepted — local synthetic development only.** This is not production approval. It does not extend the CP00-001 exception.

## Revision accepted
The owner committed the reviewed work. The agent made no commits or pushes and staged nothing. Content trees come from `git rev-parse <commit>^{tree}`. Working-tree hashes come from a temporary git index, with ignored files excluded (`.env.local`, `.venv`, `node_modules`, build output).

| Repository | Accepted commit | Content tree | Reconciliation |
|---|---|---|---|
| CallBackSurvey-backend | `86bae5b` (1 Jan 2027 08:46) | `4eb520819993dc5253d07bd29f24ffe7c18a6dfa` | Working tree clean. It is identical to the tree cited in the proposed record §1. The final `make check` ran after this commit on this exact tree. |
| CallBackSurvey-frontend | `2893cd7` (1 Jan 2027 09:06) | `56466d1a0b67c4d555fc3491dfa47c3ca809dbe3` | It is identical to the tree cited in the proposed record §1. The final passing `pnpm check` and `pnpm e2e` ran on this application code. |
| CallBackSurvey-specs | `d5ec052` (1 Jan 2027 09:06) | `a1afabf770f6f46f4fc68b7169b13ce7239ec2f9` | Plus the uncommitted governance update approved by the owner (below) |

**Uncommitted documentation at acceptance (no application code):**
- **Specs**, working tree `09f41740440d57b7952a7b62d2b2e346d664762b`, computed before this record and the status updates below:
  - design-system §7 Governance;
  - `AGENTS.md` rule 9 and `CLAUDE.md`;
  - roadmap UI/UX rule;
  - acceptance template;
  - CP-03 UI/UX section;
  - navigation and screen-inventory headers;
  - the UI/UX compliance section of the proposed record.
- **Frontend:** `AGENTS.md` §10–§11 and `CLAUDE.md` governance references. Working tree `f7ab3984f0fb2784209baf9f7853832953675935` is `2893cd7` plus these two instruction files only.

**Test evidence reconciliation:**
- The final successful runs were `pnpm check` (finished 08:54), `pnpm e2e` (finished 08:56) and backend `make check` (finished 08:59).
- Later changes were checked by file modification time. Only frontend `AGENTS.md` and `CLAUDE.md` (instruction documents) changed after those runs, and the formatting and lint checks passed after the edits. No backend file changed.
- **No application code changed after the final successful test execution, so no regression re-run was required.**

## Scope of acceptance (owner statement)
- The functional implementation of F002 (callback intake) and F003 (case management).
- All **44** CP-02 acceptance criteria (AC-F002-001..028, AC-F003-001..016), each mapped to passing tests in §4 of [CP-02-acceptance-proposed.md](CP-02-acceptance-proposed.md).
- CP-01 regression results: all 24 CP-01 criteria remain green.
- Final results: backend `make check` **349 passed**; frontend `pnpm check` **76 passed**; `pnpm e2e` **25 passed**; leak scans clean; zero CSP violations; performance target met (intake p95 52.23 ms, case read p95 37.19 ms, target ≤ 500 ms).
- The frontend redesign and the Harbour design system, revision 0.2.0 ([design-system.md](../../../06-ui-ux/design-system.md)), including the permanent UI/UX governance (§7, G-1..G-10) approved with this acceptance.
- The documented limitations in §9 of the proposed record and in [UI-redesign-evidence.md](UI-redesign-evidence.md).

The evidence is preserved unchanged in [CP-02-acceptance-proposed.md](CP-02-acceptance-proposed.md) and [UI-redesign-evidence.md](UI-redesign-evidence.md). The proposed record's §1 cites the owner's 08:46 base commits. Its backend and frontend content trees match the accepted commits above.

## Conditions and open items (unchanged by this acceptance)
| Item | Status |
|---|---|
| CP00-001 (prototype credential) | **Unresolved.** The gate exception covered isolated synthetic development only until the end of CP-02 and is **not extended**. Remediation or a new explicit owner decision is required before SPIKE-01 or CP-03. `GoogleLive/` was not accessed or modified. |
| Database least privilege (ADR-016), audit anchoring (OD-013), enterprise OIDC (OD-001) | Open; CP-09 production blockers |
| Local key custody (ADR-018) | Development-grade; no KMS/HSM; key deletion is not guaranteed erasure |
| Outbox relay, `processed_events` | Deferred (CP-06; D-17). Outbox rows accumulate unpublished. |
| Reviewer `case.read_context` (T-level) | Returns 404 until review tasks exist (CP-06) |
| Next.js built-in 500 document | Fails closed under the CSP, but unstyled, no `lang`, and its Reload needs JavaScript. Accepted rather than weakening the CSP. |
| Organisation logo | Local recreation for local review only, pending the official asset |
| In-process rate limiting, Chromium-only E2E, single-machine performance figures, cosmetic constraint-name prefix | Documented limitations |

## Gate
Owner approval: **CP-02 accepted, 1 January 2027, for local synthetic development only.**

CP-03 may be **planned** but not implemented. Implementation requires:
- the pre-start items in the [CP-02 completion and CP-03 handover](../../handover/CP-02-completion-CP-03-handover.md) §6 to be resolved or waived, including CP00-001;
- the owner's approval of a CP-03 plan that includes the design-system UI/UX section (G-9).
