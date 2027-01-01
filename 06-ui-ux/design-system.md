# UI design system — "Harbour" (light)

Revision 0.2.0 (1 Jan 2027). **Approved by the owner on 1 Jan 2027.** Mockups: the private design canvas "CallBackSurvey — visual direction (proposal)" (sign-in, shell, worklist, case detail, source administration). This document is mandatory for every frontend feature (CallBackSurvey-frontend AGENTS.md §11).

## 1. Principles (unchanged intent, now specified)
- An original enterprise interface for CallBackSurvey, visually distinct from any reference product. Prototype screenshots inform composition only: card panels, small uppercase section labels, labelled field grids and status pills. Third-party brands are never copied.
- Brand assets: a configurable **organisation brand slot** (logo + organisation name) appears in the sidebar and on sign-in. At the owner's request (1 Jan 2027), the slot shows the insurer's badge as drawn in the prototype (crimson rounded badge with lettering), recreated as a local SVG in `public/brand/` for the owner's local application only. The owner confirms authorisation; replace it with the official asset from the brand owner before any wider use. Published or shared design pages use a neutral placeholder instead.
- Light neutral background with a crimson brand accent and a thin crimson rule under the header (colour scheme informed by the owner-supplied prototype reference, 1 Jan 2027), dense but readable tables, status always shown as text plus colour, real data only, and no fabricated metrics or placeholder features.
- Navigation shows only delivered features the user is authorised to use. UI gating is a usability aid; the backend remains the control.
- Keyboard accessible, visible focus, WCAG 2.1 AA contrast, no auto-play, PII masked in lists, destructive actions confirmed with a structured reason.

## 2. Technology (owner-authorised 1 Jan 2027)
- **Tailwind CSS** (build-time CSS; tokens as CSS variables).
- **shadcn/ui** components copied into `src/components/ui/`, built on **Radix UI** primitives where behaviour matters (Dialog, DropdownMenu, Tooltip, Tabs, Select, Checkbox, RadioGroup).
- **Lucide React** icons.
- **Self-hosted Inter** font via `next/font/local`, because the CSP is `font-src 'self'`.
- No other UI libraries.
- **CSP stays strict** (`style-src 'self' 'nonce-…'`, no `'unsafe-inline'`):
  - styles come from the compiled stylesheet;
  - server-rendered `style="…"` attributes are not used;
  - Radix positioning, which is applied from JavaScript after mount, is permitted.

  E2E fails on any CSP violation in the browser console.
- Implementation notes (CSP):
  - every route is rendered per request so Next.js can apply the nonce (the not-found page calls `connection()`);
  - the account menu uses a non-modal Radix DropdownMenu, because the modal variant injects an un-nonced scroll-lock `<style>`;
  - the organisation logo is a plain `<img>`, because `next/image` emits an inline `style` attribute.
- **Root-level error pages** (verified 1 Jan 2027 with the production build, backend stopped, CSP unchanged):
  - `src/app/global-error.tsx` replaces the root layout when it fails (for example when the protected layout cannot reach the backend). Next.js renders a per-request error shell that carries the nonce, and the component renders in the client with the compiled stylesheet. Result: HTTP 500, zero CSP violations, `lang="en"`, no error details, zero serious or critical axe findings. It has a plain "Return to the home page" link that works without JavaScript, and "Try again" (`retry`).
  - **Limitation:** Next.js also prerenders its own built-in 500 document (`/_global-error`, "This page couldn't load") at build time. Because it is static, it has no nonce. If Next.js ever serves it, the CSP blocks all of its scripts and inline styles, so it fails closed. It shows readable, unstyled text with no data or internals. However, its "Reload" button needs JavaScript and does nothing (the browser's reload still works), and it lacks a `lang` attribute (axe `html-has-lang`). This is accepted rather than weakening the CSP with `'unsafe-inline'` or hashes of framework markup. Revisit it if a Next.js release allows the built-in document to be replaced or rendered dynamically.

## 3. Tokens
| Token | Value | Use |
|---|---|---|
| `--bg` | `#F5F7FA` | App canvas |
| `--surface` | `#FFFFFF` | Cards, sidebar, header, tables |
| `--surface-muted` | `#F8FAFC` | Table header, quiet panels |
| `--border` | `#E3E8EF` | Card/hairline borders |
| `--border-strong` | `#CBD5E1` | Inputs, secondary buttons |
| `--text` | `#0F172A` | Primary text |
| `--text-secondary` | `#475569` | Secondary text (7.0:1 on white) |
| `--text-muted` | `#64748B` | Labels, captions (4.8:1 on white) |
| `--accent` | `#C8102E` | Primary actions, focus ring, active nav indicator, header rule (white text 5.9:1) |
| `--accent-strong` | `#A50E25` | Links, active nav text, active tab |
| `--accent-soft` | `#FDEEF1` | Active nav and selected-row tint |
| `--info` | `#2563EB` on `#F5F8FF` | Informational callouts (kept blue, distinct from the brand accent) |
| Status: ready | `#1D4ED8` on `#EFF4FF` | READY / active |
| Status: attention | `#92400E` on `#FEF3C7` | PENDING_ASSIGNMENT, synthetic-environment chip |
| Status: in progress | `#0F766E` on `#CCFBF1` | IN_PROGRESS |
| Status: neutral | `#475569` on `#F1F5F9` | CANCELLED, CLOSED |
| Status: error/disabled | `#B91C1C` on `#FEE2E2` | Disabled source, errors; destructive buttons are outlined or `#991B1B`, always with an icon and explicit text, so they are not confused with the crimson primary |
| Status: success | `#065F46` on `#ECFDF5` | Confirmations |

- **Typography (Inter):** the named type tokens below are the only permitted font sizes. Identifiers (references, codes, hashes) use a monospace stack.

  | Token (Tailwind utility) | Size / line height | Use |
  |---|---|---|
  | `text-display` | 32 / 40 | Sign-in brand statement only |
  | `text-title` | 22 / 28 | Page and dialog-level titles (one H1 per page) |
  | `text-heading` | 16 / 24 | Dialog titles, section headings, brand statement body |
  | `text-body` | 14 / 20 | Body text, primary buttons |
  | `text-body-sm` | 13.5 / 20 | Tables, form controls, secondary buttons, callouts |
  | `text-small` | 12.5 / 18 | Field labels, detail labels, field errors |
  | `text-caption` | 12 / 16 | Hints, metadata, tags, tooltips |
  | `text-label` | 11 / 16 | Uppercase section labels, table headers, chips |

  Letter spacing uses `tracking-heading` (−0.01em), `tracking-chip` (0.06em) or `tracking-label` (0.08em). Radii use `rounded-control`, `rounded-inner` (10 px), `rounded-card`, `rounded-panel`, `rounded-check` (4 px) or `rounded-full` (pills). Shadows use `shadow-card`, `shadow-overlay` or `shadow-nav-active`. All are declared once in the `@theme` block of `src/app/globals.css` and registered with `tailwind-merge` in `src/lib/cn.ts` (otherwise a size token can silently remove a colour class).
- **Exceptions (VAC-01):** layout dimensions are not design tokens and may use arbitrary values where the layout needs them: grid templates, table minimum widths, dialog widths, the page maximum width and the off-screen skip-link offset. The product-mark SVG artwork may use its two literal colours. Any other exception must be added, with a reason, to the exceptions list in `tests/unit/design-system.test.ts`.
- **Spacing:** 4-px base with 8/12/16/20/28 steps. Page padding 28 px; card padding 16–20 px; grid gaps 16–20 px.
- **Radius:** 8 px for controls, 12 px for cards, 14 px for sign-in panels, 999 px for pills.
- **Elevation:** a single soft card shadow, plus a deeper one for menus and dialogs only. No gradients or decorative imagery; motion is limited to ≤150 ms state transitions and honours `prefers-reduced-motion`.

## 4. Components (each with loading, empty, error and disabled states)
- **Buttons:** primary, secondary, destructive, ghost, icon (with `aria-label`); minimum height 36 px (44 px on touch layouts).
- **Form controls:** input, select, checkbox, radio group, textarea; label above the control; required or optional marker; inline error linked by `aria-describedby`; a form-level alert.
- **Data table:** sticky header style, row hover, monospace identifiers, status pill column, horizontal scroll container, cursor pagination ("Next page"; no invented totals).
- **Feedback and overlays:** card; status pill; tag; tabs (link-based, `aria-current`); dialog (Radix, focus-trapped, structured reason select); toast/confirmation (`role="status"`); tooltip (Radix, keyboard-reachable trigger).
- **Navigation and state:** breadcrumbs; skeleton loader; empty state (with a next action); error state (with correlation ID, no internals).
- **Application shell:**
  - persistent 256-px sidebar, collapsible to a 64-px icon rail (preference kept in `localStorage`; no server change), and shown as the rail automatically below 1280 px;
  - groups: Operations and Administration, with future groups added only when delivered;
  - Lucide icons;
  - header with breadcrumbs, a compact `SYNTHETIC · LOCAL/TEST` chip (local/test only), and an account menu with My access and Sign out;
  - the organisation brand slot.
- **Schema-driven context viewer:** fields grouped into sections derived from JSON-pointer prefixes (e.g. `/policy/premium/amount` → section "Policy › Premium"); each row shows label, value or "Protected" lock with classification tag; arrays as a list or a masked row. No program-specific code.
- **Schema-generated form:** the same subset as the backend meta-schema; objects become sections, arrays become repeatable rows with add/remove up to `maxItems`, and decimals are text inputs with `inputmode="decimal"`.

## 5. Screen compositions (CP-01 and CP-02)
- **Authentication:** split sign-in (brand panel and sign-in card); the synthetic persona selector, styled on the issuer at :8090 with its own static stylesheet, local/test only; signed-out page.
- **Overview:** Home (areas available to the user, plus a summary of their access); My access.
- **Access administration:** roles and permissions; role assignments (list, detail, grant, revoke dialog).
- **Audit:** event viewer (filter bar and table); integrity verification (form and result card).
- **System pages:** forbidden, not found and error.
- **Callback cases:** worklist (header, filter card, active-filter tags, table, pagination); case detail (header with status and actions, Summary/Timeline tabs, overview card, context viewer, assignment card, timeline, cancel dialog); full context page (audited notice); manual intake.
- **Sources:** source systems (table with a detail panel offering grants and status forms).

## 6. Visual acceptance criteria (VAC; apply to every screen)
| ID | Criterion | Verification |
|---|---|---|
| VAC-01 | Typography, spacing, radius and colour come only from the tokens above; no ad-hoc values in pages | Static check (`tests/unit/design-system.test.ts`, run by `pnpm test`): no arbitrary font-size, line-height, letter-spacing, font, radius or shadow values, no inline font sizes and no raw hex colours in `src/`, except the documented exceptions; a self-test proves each rule detects a violation |
| VAC-02 | Page composition: header (title, description, primary action), then content cards; consistent content width and page padding | Screenshot review |
| VAC-03 | Clear hierarchy: one H1 per page; section labels; secondary text in secondary colour | Screenshot review; axe heading checks |
| VAC-04 | Reusable components only; no unstyled native controls where a styled component exists | Static check (`tests/unit/design-system.test.ts`): every `<input>`, `<select>` and `<textarea>` uses the shared `.control`/`.check` style, and every raw `<button>` outside `components/ui` uses `buttonVariants` |
| VAC-05 | Tables readable: ≥ 13 px, ≥ 44 px rows, aligned columns, status as pill and text, horizontal scroll rather than overflow | Screenshots at 1280, 1440 and 1920 px |
| VAC-06 | Correct rendering at 1280×800, 1440×900 and 1920×1080; adaptive at 1024 px (collapsed sidebar) and 390 px (stacked) | Playwright screenshots at each size, reviewed visually |
| VAC-07 | Contrast AA and visible keyboard focus on every control | axe (0 serious/critical) and the existing keyboard/focus test |
| VAC-08 | Professional loading (skeleton), empty (with next action) and error (with correlation ID) states on each data page | Component tests and screenshots |
| VAC-09 | No development overlays, debug text or broken layout (dev-tools badge disabled; zero console CSP violations) | E2E console assertion and screenshot review |
| VAC-10 | Only implemented, authorised features are visible; no fabricated data or metrics | Navigation-gating tests; review |

Screenshots of every implemented screen are captured after each frontend change and inspected by eye, not only through automated assertions.
