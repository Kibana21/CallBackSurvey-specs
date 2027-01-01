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

## Follow-up round (owner review, 1 Jan 2027)
Targeted items only; no further redesign.

1. **Typography tokens (VAC-01 completed).**
   - Eight named type tokens (`text-display|title|heading|body|body-sm|small|caption|label`, each with a line height) plus named letter-spacing, radius and shadow tokens are declared in `@theme` (`src/app/globals.css`) and documented in design-system §3.
   - All 117 arbitrary text sizes across 37 files were mapped onto the tokens, as were arbitrary tracking, radius and shadow values. 13 px, 14.5 px, 15/17 px and 11.5 px were consolidated into 13.5, 14, 16 and 11 px.
   - Defect found and fixed: `tailwind-merge` did not know the custom size tokens and treated `text-body` as a colour, silently dropping `text-white` from the sign-in button. axe caught it as a colour-contrast failure. The tokens are now registered in `src/lib/cn.ts`, with a regression test (`tests/unit/cn.test.ts`).
2. **Validation check.** `tests/unit/design-system.test.ts` (part of `pnpm test`/`pnpm check`) rejects the following in `src/`:
   - arbitrary font-size, line-height, letter-spacing, font, radius and shadow values;
   - inline font sizes;
   - raw hex colours.

   Documented exceptions: the product-mark SVG's two colours. Layout dimensions are out of scope by definition. A self-test proves that every rule detects a planted violation, and a probe file with `text-[13px]` was confirmed to fail the check before it was removed.
3. **Cancellation dialog screenshot.** The journey now opens a PENDING_ASSIGNMENT case, waits for "Cancel case", opens the dialog and asserts it and its Reason field before capturing `26-cancel-dialog-1440.png`. It closes with Escape without cancelling.
4. **Root-level error page.** `global-error.tsx` now has a `lang`, a `<title>`, a JavaScript-free "Return to the home page" link and `retry`. Verified against the production build with the backend stopped while signed in (scripts and JSON results in the session scratchpad):

   | Check | Root `global-error` (real failure) | Next.js built-in 500 document (`/_global-error`, prerendered) |
   |---|---|---|
   | HTTP status | 500 | 500 (probe) |
   | CSP header | unchanged, no `unsafe-inline` | same header |
   | CSP violations | **0** | 23 (all its scripts and inline styles blocked: fails closed) |
   | Script execution | nonce-bearing app scripts | **none** (Next runtime did not start) |
   | Content | styled "Something went wrong"; alert; Try again; home link (works without JS) | unstyled "This page couldn't load … Reload"; Reload button needs JS |
   | Leaks internals | no | no |
   | `lang` | `en` | missing |
   | axe serious/critical | **0** | `html-has-lang` |

   The built-in document is documented as a known limitation in design-system §2. The CSP was not weakened.
5. **Logo.** Retained for local review only, pending the owner's authorised official asset.

## Verification (actual runs, 1 Jan 2027, after the follow-up round)
| Command | Result |
|---|---|
| `pnpm check` (frontend) | exit 0; **76** unit/component tests (62 earlier + 12 design-system + 2 class-merge); audit and secret scan clean |
| `pnpm e2e` | exit 0; **25 passed** (15 CP-01 + 5 CP-02 + 5 screenshot journeys); zero CSP violations; leak scan OK |
| Backend `make check` (re-run for the record; backend code unchanged this round) | exit 0; **349 passed**; leak scan OK |

Screenshots: `CallBackSurvey-frontend/.local/screenshots/` (62 PNGs, local only), including `26-cancel-dialog-1440.png`. Re-inspected by eye after the token change: sign-in, worklist, case detail, cancel dialog and error pages.

## Test adaptations (selectors only; assertions unchanged in intent)
- `signOut` opens the account menu before choosing "Sign out".
- The CP-02 navigation assertions are scoped to the Primary navigation landmark.
- Component tests mock `usePathname`.
- The context-section assertion checks the "Policy › Premium" group heading.
- The error-boundary tests pass `retry` (Next.js 16.3 API).
- The E2E accessibility helper now reports offending selectors on failure.

## Known gaps
- Next.js's built-in 500 document cannot carry a nonce. Under the CSP it fails closed but is unstyled, lacks `lang`, and its Reload button needs JavaScript (see above).
- The organisation logo is a local recreation, pending the official asset.
- Long tables scroll horizontally at 1280–1440 px (by design, VAC-05). For example, the worklist's Created column sits at the scroll edge at 1440 px.
