# UI redesign ("Harbour") — evidence (proposed)

Date: 1 Jan 2027. Status: **proposed for owner review**. This does not accept CP-02, and CP-03 has not started.

## Scope delivered
- Design system `06-ui-ux/design-system.md` 0.2.0 (owner-approved 1 Jan 2027). The frontend `AGENTS.md` §11 makes it mandatory.
- Stack: Tailwind CSS 4.3.5, shadcn-pattern components on Radix (DropdownMenu, Tooltip, Slot), Lucide React, self-hosted Inter. No backend or database change for styling.
- Application shell:
  - sidebar filtered by permissions, collapsible, shown as a rail below 1280 px;
  - header with breadcrumbs, the `SYNTHETIC · LOCAL` chip and an account menu (My access, Sign out);
  - organisation brand slot, a local SVG recreation at the owner's request, to be replaced with the official asset before wider use.
- Every CP-01 and CP-02 screen is restyled. The synthetic persona selector (issuer, local/test only) has a static stylesheet.
- The stray Next.js dev badge is removed (`devIndicators: false`).

## CSP findings fixed during the work
- A new E2E fixture (`e2e/fixtures.ts`) fails on any console CSP violation. It found two defects:
  1. The prerendered not-found page had no nonce, so its scripts were blocked. The page is now rendered per request with `connection()`.
  2. Radix's modal DropdownMenu injected an un-nonced `<style>`. The menu is now non-modal.
- axe found a non-focusable horizontal scroll region, which only appears when table rows are wide. `TableCard` is now a labelled, focusable region.

## Verification (actual runs, 1 Jan 2027)
| Command | Result |
|---|---|
| `pnpm check` (frontend) | exit 0; 64 unit/component tests, including the new VAC-04 static check; audit and secret scan clean |
| `pnpm e2e` | exit 0; 25 passed (the 20 existing tests plus 5 screenshot journeys); no CSP violations; leak scan OK |
| `make check` (backend, issuer page changed) | exit 0; 349 passed; leak scan OK |

Screenshots: `CallBackSurvey-frontend/.local/screenshots/` (61 PNGs, local only):
- 1280, 1440 and 1920 px for every screen;
- 1024 and 390 px for sign-in, worklist and case detail.

All were reviewed by eye.

## Test adaptations (selectors only; assertions unchanged in intent)
- `signOut` opens the account menu before choosing "Sign out".
- The CP-02 navigation assertions are scoped to the Primary navigation landmark, because the worklist also has a "New synthetic intake" action.
- Component tests mock `usePathname`.
- The context-section assertion checks the "Policy › Premium" group heading.

## Known gaps
- VAC-01 is partly met. Colours, radii and shadows come only from tokens, but pages still use arbitrary Tailwind type sizes (e.g. `text-[13.5px]`) instead of named type tokens. There is no lint rule yet.
- No cancel-dialog screenshot was captured: the journey's immediate visibility check skipped it. It should wait for the button instead. Cancellation is still exercised by `cases.spec.ts`.
- `global-error` is a client component and cannot be dynamically rendered. It stays prerendered and is reached only on a root-layout failure.
