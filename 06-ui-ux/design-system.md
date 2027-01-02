# UI design system — "Harbour" (light)

Revision 0.4.0 (2 Jan 2027, CP-04 Milestone 3 closure: §4.4). Revision 0.3.0 (1 Jan 2027, CP-03A). Revision 0.2.0 was **approved by the owner on 1 Jan 2027**; the CP-03 extensions in §4.1 and §5.1 were approved in principle on the same day, **subject to the owner's review of the revised CP-03 mockups**, and nothing in them is implemented. Tokens, palette, typography and the shell are unchanged. Mockups: the private design canvas "CallBackSurvey — visual direction (proposal)" (sign-in, shell, worklist, case detail, source administration). This document is the **authoritative UI/UX specification** for CallBackSurvey and is mandatory for all future development; the binding rules are in §7 (Governance), which every other instruction document references rather than restates.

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

### 4.1 CP-03 extensions (G-5; approved in principle, pending mockup review; to be built in `src/components/ui/`)
No new colour, type, radius or shadow tokens. No new library. Each component ships with its states and tests, and is registered in the design-system tests.

| Component | Purpose | Rules |
|---|---|---|
| `ui/dialog` | One shared dialog (confirm, reason select, optional comment) | Extracted from the cancel and revoke dialogs, which migrate to it unchanged in appearance. Focus-trapped; Escape closes; destructive actions outlined with icon and explicit text. |
| Lifecycle status vocabulary | Version status pills | Existing tones only: Draft neutral; Waiting for approval attention; Approved – not yet live in-progress; Live success; Replaced neutral outline; Returned error; Withdrawn error outline; Archived neutral muted; On hold attention with icon. Text plus colour always. Internal state codes are never displayed. |
| `ui/disclosure-group` | Collapsed advanced settings | Closed by default; header shows the title and a one-line summary of its content; keyboard operable (`button` with `aria-expanded`). |
| `ui/condition-builder` | "When to ask", "What happens next", calculated fields, selection rules | Edits and displays conditions as sentences; field picker by label; operator and value controls typed by the field; all/any groups to the depth the backend allows; never shows pointers or expressions. |
| `ui/field-picker` and `ui/token-input` | Insert a customer field into wording | Fields listed by label in the program's groups with data-protection label; inserted as a chip; plain textarea fallback. |
| `ui/section-list` with `ui/reorder-controls` and item menu | Sections and questions: add inline, insert between, duplicate, move up/down, remove | Buttons, not drag-and-drop; every action reachable by keyboard; insert affordance between items. |
| `ui/validation-summary` | Findings in plain language | Each finding links to and focuses the affected control; severity as icon plus text; reference code secondary. |
| `ui/rule-trace` | Simulator explanation and "Why this survey" | Rule rows with result pill; sentence explanation; missing information listed by field label; condition detail expandable where permitted; values only in the simulator. |
| `ui/diff-view` | Version differences | Added, changed, removed groups with before and after; not colour-only. |
| `ui/graph-canvas` | Routing picture | Generated SVG from the compiled graph; read-only; layered top-to-bottom; SVG geometry attributes only (no inline `style`, CSP unchanged); list alternative for screen readers. |
| `ui/split-pane` | Studio outline, editor and side panel | Layout dimensions only (VAC-01 exception class). Side panel stacks below at 1024 px. |
| `ui/toggle` | On/off settings | Built on the existing checkbox styles; label states the on and off meaning. |
| `ui/conversation-preview` | Preview transcript | Assistant and customer turns, skipped items with reasons, "checked privately" chip. |

**Built in CP-03C (Milestone 1), in `CallBackSurvey-frontend/src/components/ui/`:** `dialog` (the cancel-case and revoke-assignment dialogs now use it, unchanged in appearance), the lifecycle status vocabulary (`src/lib/labels.ts`, rendered by `version-status`), `disclosure-group`, `validation-summary` and `diff-view`. One addition recorded here under G-5: **`ui/list-row`**, the selectable row of an outline list (customer fields in Program setup; the same row is the basis of `ui/section-list` in CP-03F). It is a real button with `aria-current` for the selection, indentation by level, and existing tokens only. The remaining components in the table are built in CP-03F and CP-03H. The design-system tests now also check that every dialog is the shared one, that these components exist, and that version states are rendered only through the status vocabulary.

**Built in CP-03F (Milestone 2), in the same folder:** `condition-builder` (field, comparison and value as pick-lists; the sentence is written above the rows; "any of" groups only under More options), and four additions recorded here under G-5: **`ui/tab-list`** (in-page tabs with arrow-key movement, wrapping on small screens), **`ui/choice-group`** (a small set of choices as real radio buttons; selection shown by border and weight as well as colour), **`ui/wording-input`** (spoken wording with an "Insert customer field" picker; it replaces the planned `field-picker` and `token-input`) and **`ui/move-buttons`** (Move up / Move down, the reorder control of sections, questions and customer fields). `disclosure-group` can be opened from outside so one shortcut can open "More options" at the right group. `LinkTabs` now wraps on small screens. Existing tokens only. Not built as separate components: `graph-canvas` (the routing picture is an ordered list described in words), `split-pane`, `conversation-preview` (inside the Studio's Preview tab), `section-list` (built from `list-row`). `rule-trace` and `toggle` belong to CP-03H. The design-system tests require the five Milestone 2 components.

**Built in CP-03H (Milestone 3), in the same folder:** `rule-trace` (every rule in the order checked, its outcome as a status pill with words, conditions one by one where the viewer may see them, "not provided" named by field label; synthetic values appear only in the simulator) and one addition recorded here under G-5: **`ui/retry-later`** (the wait screen shown when the service asks a person to slow down: plain message, countdown of the wait the service gave, Try again enabled afterwards; nothing is retried automatically). Outside `ui/`, three shared pieces reuse existing components only: `customer-form` (a synthetic customer entered from the program's own customer fields; used by the survey preview, the simulator and test examples), `version-governance` (Retire, Stop using this version, Release hold; all on the shared dialog with structured reasons) and `why-this-survey` (the case panel). `toggle` was not built: On/Off on a rule and "Allow external systems to choose a survey" are ordinary check boxes with a text label, which needed no new component. The breadcrumb shows the current level and the one above it on narrow screens. Existing tokens only; no new colour, font or library. The design-system tests require `rule-trace` and `retry-later`, and the rule that lifecycle codes appear only in the status vocabulary now also covers the Milestone 3 screens.

**Extended at the close of Milestone 3 and in Milestone 4 (CP-03I), recorded here under G-5. No new component, token, colour, font or library:**
- **Schema-generated form (`schema-fields`)** gains a `compact` layout: one column with full-width controls and the Remove button under the entry, for narrow side panels. The manual request form is unchanged.
- **Synthetic customer form (`customer-form`)** now edits repeating groups with the schema-generated form: add, edit and remove entries up to the program's limit; an entry's optional values may be left empty; an optional list has a "provided" check box, because a list that was not sent is different from an empty list. It is used by the simulator, by test examples and by the survey preview.
- **Survey selection** (`selection-workspace`): the test-example table shows "Should give" as a pick-list the author sets, the result as a status pill with words, and for a failing example one sentence ("You expect … The rules select …"). The add-example dialog has a "What should happen" pick-list and a "Suggest from the rules" button; the suggestion is shown in a note and never saved unless the author keeps it. Overlaps are worded as "Can both apply" (confirmed) or "May both apply" (possible). Pick-lists offer only surveys that fit the program; a survey that cannot be used now carries its reason in brackets ("not live yet", "on hold").
- **Simulator**: when the rules select a survey that cannot be used now, the result is one warning note with three lines: "The rules select", "Can it be used now", "What happens".
- **Approval review**: the test-example table has "Should give" and "Gave" columns.

**Extended at the final CP-03 closure, recorded here under G-5. No new component, token, colour, font or library:**
- **Schema-generated form (`schema-fields`)**: an optional Yes/No value is a `.control` pick-list with "Not provided", "Yes" and "No", labelled "(optional)" like every other optional value. A required Yes/No value keeps its `.check` tick box. The Add and Remove buttons of a list are plain buttons, so they never send the form they sit in.
- **Version status (`version-status`)**: for a published survey version on hold, the status pill is followed by a second `StatusPill` (attention tone) reading "On hold · not in use". The lifecycle status keeps its own pill and wording. The read-only notice says "live, currently on hold".
- **Approval review**: a decided review is worded as a record ("What was reviewed", "nothing was live before it").

### 4.3 CP-04 extensions for the Conversation Playground (G-5; built in CP-04 Milestone 3, 2 Jan 2027)
No new colour, type, radius or shadow token. No new library. Built in `CallBackSurvey-frontend/src/components/ui/` and required by the design-system tests.

| Component | Purpose | Rules |
|---|---|---|
| `ui/conversation-turns` | The turns of a conversation: who spoke and what was said | Grouped by the part of the conversation, in the survey's own titles. Earlier parts fold to one line each (`button` with `aria-expanded`, "title · n turns") and can be opened; the part in progress is open. The newest assistant turn can be marked as the question that is waiting (border and tint, not colour alone). A verification answer is only ever the "Checked privately" tag. It shows what it is given and decides nothing. |
| `ui/reply-bar` | The reply area of a conversation | The question's title and wording; the one control that fits the answer type (two buttons for Yes/No, a button per choice, check boxes with Send, a number or text box with Send, Enter sends); "Declines to answer" and "Answer is unclear" as quiet buttons; every less common reply under one "Something else happened" menu; "Change an earlier answer" opens in place, with no dialog. For a question checked privately: "Gives the right answer", "Gives a wrong answer", "Type the answer instead". Focus returns to the first control on every turn. It reports what the tester chose; the service decides what it means. |
| `ui/code-block` | Read-only generated text (workflow JSON, a generated prompt) | Monospace, scrolls inside itself, keyboard-focusable region; Copy (with a polite confirmation) and "Save as file" of exactly the text shown; never editable. The caller states the size, and labels any token figure as an estimate. |
| Test-ending status vocabulary | How a test conversation ended, as a status pill | Existing tones only (`src/lib/playground.ts`): "Completed — test conversation" success; "Not completed — <reason>" attention; "In progress" in-progress. Never "Passed". Progress words: Done, In progress, Still to come, Not needed for this customer, Could not be determined, Not reached. |

Outside `ui/`, the Playground's own compositions (`src/components/playground/`) reuse existing components only: `test-setup` (with `customer-form` for a customer entered by hand), `conversation`, `summary`, `conversation-flow` (the routing-picture idiom of Survey Studio: dots, diamonds for the platform's checks, sections that collapse; a list alternative) and the advanced area (a closed `disclosure-group`, `LinkTabs`, `choice-group`, tables). Layout dimensions only: the conversation panel has a fixed height (`calc(100dvh - 15rem)`, at least 30 rem) and scrolls inside itself, with the reply area fixed below it (VAC-01 exception class). The design-system tests now also require the three components, scan the standard Playground screens for technical vocabulary, and check that no routing or applicability rule is written in the browser.

### 4.4 CP-04 Milestone 3 closure: refinements and extensions (G-5; built 2 Jan 2027 under the owner's closure instruction)
No new colour, type, radius or shadow token. No new library, theme or icon set. Everything below is in `CallBackSurvey-frontend/src/components/ui/`. Where this section differs from §4.3, this section is the later statement.

| Component | What changed or was added | Rules |
|---|---|---|
| `ui/conversation-turns` (refined) | Laid out as a conversation | What the assistant says is on the left, what the customer says on the right in the information tint, and what the platform checked or decided is a plain line between them headed "Platform". The speaker is always named in words (once for consecutive turns of one speaker, and for assistive technology on every turn), so side and tint are never the only cue. The question waiting for a reply keeps the brand border and tint. The tag on fixed text is **"Exact wording required"**, replacing "Said word for word": it states what the survey requires and does not suggest that wording was approved or that anything was spoken. |
| `ui/reply-bar` (refined) | Normal answers first, exceptional replies second | The question with "Change an earlier answer" beside it; the answer control; then one quieter row, "Or the customer:", with "Declines to answer", "Answer is unclear" and the "Something else happened" menu (opening upwards, so it never leaves the window). A whole-number range of at most eleven values is a row of number buttons **and** the box for typing an exact number; any other number is the box with its range. At a question checked privately: "Simulate a correct answer", "Simulate an incorrect answer", "Enter an answer manually". Focus returns to the answer control, not to a secondary action. |
| `ui/local-time` (new) | A moment as a person reads it | In the reader's own time zone with the zone named once the page is in the browser; in UTC, marked "UTC", before that. The UTC instant is always the element's `dateTime` and title. Used for a person's recent tests. Stored timestamps are unchanged. |
| `ui/steps` (new) | A short numbered sequence on one screen | An ordered list with the number in a marker beside each step's title, filled when the step has what it needs. Not a wizard: every step is on the page at once and nothing is locked. Used for the three steps of starting a test. |
| `ui/stat` (new) | Compact counts | A number with the words that say exactly what it counts, as a description list; a count that needs attention has a coloured rule and is still text; a count can link to its detail. Numbers come from the service; no total, percentage or chart is made up. Used in the test summary. |
| `ui/card` (extended) | `Card` accepts a `ref`; `SectionLabel` may be an `h4` | So a panel can be measured, and a label can sit under a step's heading. |
| `customer-form` (extended; shared with Survey Studio) | A date-and-time field is a date-and-time picker | Entered and stored in UTC, the label says "(UTC)", and an optional one can be left empty. It replaces typing a timestamp. Other field types are unchanged. |

**Layout of a test conversation (replaces the fixed height of §4.3).** The conversation panel measures where it starts and takes the height left in the window below it, and measures again when the window or anything above it changes size. Nothing is assumed about what is above: a notice for a held or withdrawn version, a wrapped header or an error no longer pushes reply controls out of the window. The reply area may take up to 85% of the panel and the conversation always keeps room of its own. From 1280 px the progress panel is as tall as the conversation panel and scrolls inside itself. Below 1280 px the progress panel folds to one line above the conversation ("Progress · Now: <section>") and opens on request, so the question and its controls come first on a small screen. On a window too short to fit the panel below the header, the panel takes the window's height and the page scrolls to it.

**Test summary.** Most important first: how the conversation ended; four separate results (the test, the conversation, customer verification, compliance evaluation); survey, customer and evidence; counts; actions. Lists appear only when they have rows (no empty list makes a statement). From 768 px the responses are a table; below it the same rows are stacked.

**Conversation flow picture.** A vertical path, section by section, closed by default. Solid marker: always asked. Dashed marker and dashed, inset box: asked only when a condition is met, with the condition in words. Diamond: checked by the platform. "Alternative ending" with its own mark wherever the conversation can end other than by completing. An answer that leads elsewhere is a control that opens and moves to where it leads. A legend explains the marks. Still the existing rendering idiom: no canvas, graph library or second schema.

**Status vocabulary in the Playground.** A version is "Published", "Awaiting approval" or "Draft" (never "Live": publishing a synthetic survey does not clear it for calls to customers; Survey Studio keeps its own approved vocabulary). A hold or withdrawal is a second pill beside the status: "On hold · not for calls to customers", "Withdrawn · not for calls to customers". Recent tests: "In progress", "Completed", "Ended — <reason>". Progress adds "The conversation ended here".

**Advanced testing** is a fourth tab of a test ("Advanced testing"), rendered only for the existing advanced permission and never selected unless chosen, with its three views as sub-tabs. It replaces the closed row at the bottom of the page, which lay below the conversation. **Approved mockup deviation (owner, 2 Jan 2027): no "Send a raw action" screen is built; the authorised developer operation is sufficient.**

### 4.2 Simplicity rules for author-facing screens (owner direction, mandatory)
Authoritative text: configuration-authoring.md §11. In summary: default fields only on first display; advanced groups collapsed; business terminology (§11.2 of that document); conditions as sentences; customer fields by label; no JSON, expressions, pointers, hashes, internal state codes or permission codes; author actions are Save draft, Preview and Submit for approval. Reviewer annotations and mockup navigation never appear in the application.

## 5. Screen compositions (CP-01 and CP-02)
- **Authentication:** split sign-in (brand panel and sign-in card); the synthetic persona selector, styled on the issuer at :8090 with its own static stylesheet, local/test only; signed-out page.
- **Overview:** Home (areas available to the user, plus a summary of their access); My access.
- **Access administration:** roles and permissions; role assignments (list, detail, grant, revoke dialog).
- **Audit:** event viewer (filter bar and table); integrity verification (form and result card).
- **System pages:** forbidden, not found and error.
- **Callback cases:** worklist (header, filter card, active-filter tags, table, pagination); case detail (header with status and actions, Summary/Timeline tabs, overview card, context viewer, assignment card, timeline, cancel dialog); full context page (audited notice); manual intake.
- **Sources:** source systems (table with a detail panel offering grants and status forms).

### 5.1 Screen compositions (CP-03; see screen-inventory.md and mockups/cp-03/)
- **Survey Studio:** survey list with new-survey dialog; workspace with tabs Questions, Conversation, Customer fields, Evaluation, Routing picture, Preview, History; header with status pill, plain validation summary and the three author actions.
- **Module library; Conversation styles:** list and editor reusing the Studio question editor and form patterns.
- **Survey selection:** rule list as sentences, default, switches, test scenarios; simulator (schema-generated synthetic form and explanation).
- **Approvals:** inbox table; review page (evidence, differences, components, collapsed technical details); shared dialogs; hold/withdraw and affected cases.
- **Program setup:** program list; customer fields tree and field form; calculated fields; read-only technical view.
- **Case detail:** Why this survey card; assign and reassign dialogs; hold/withdrawal banner.
- **Responsive rule for editors:** full editing at 1280 px and above; at 1024 px the side panel stacks under the editor; at 390 px editors are read-only with a notice, while lists, history, approvals, simulator results and the case panel remain usable.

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
| VAC-11 | Author-facing screens follow §4.2: default fields only, advanced groups collapsed on first display, interface terminology, no denied technical terms | Automated denied-terms scan of rendered author screens; component tests for collapsed state; journey tests (F004 FR-UX criteria) |

Screenshots of every implemented screen are captured after each frontend change and inspected by eye, not only through automated assertions.

## 7. Governance (mandatory; owner direction 1 Jan 2027)
This section is the single statement of UI/UX governance. `AGENTS.md` (specs and frontend), `CLAUDE.md`, the roadmap, checkpoint files, implementation plans, handover documents and acceptance records reference it instead of repeating it.

**G-1 Authority.** This document is the authoritative UI/UX specification. Where another document conflicts with it on visual or interaction matters, this document wins. Raise the conflict with the owner.

**G-2 Scope.** It applies to every future frontend feature and every checkpoint that adds or changes screens, starting with CP-03: Survey Studio, program configuration, assignment rules and the assignment simulator.

**G-3 Reuse, not reinvention.** New screens reuse the existing:
- application shell and sidebar;
- design tokens, typography scale and colour palette (§3);
- shared UI components in `CallBackSurvey-frontend/src/components/ui/`;
- buttons and form controls;
- tables and cursor pagination;
- dialogs and confirmation messages;
- status indicators;
- loading, empty and error states (§4).

New navigation entries go through the permission-filtered navigation configuration, and only for delivered, authorised features.

**G-4 No parallel visual systems.** No independent visual theme, alternative component or UI library, or inconsistent page layout without the owner's explicit approval.

**G-5 Extend the system.** When a screen needs something the system lacks, the agent adds or extends a shared component or token (in `src/components/ui/` and the `@theme` tokens) and records it in §3/§4 of this document in the same change. Isolated page-specific styling is not allowed. New tokens must fit the existing palette and scale. Changing existing token values, the palette or the shell needs owner approval.

**G-6 Automated validation.** The design-system tests are preserved and extended whenever the system grows:
- `tests/unit/design-system.test.ts` (VAC-01 tokens only, VAC-04 styled controls, documented exceptions, self-test);
- `tests/unit/cn.test.ts`;
- the E2E console CSP assertion;
- the navigation-gating tests.

They must never be weakened to make a change pass. New exceptions need a written reason in the exceptions list.

**G-7 Definition of done.** A checkpoint with frontend changes is not done until all of the following hold:
- VAC-01..VAC-11 (§6) are met;
- the design-system tests pass in `pnpm check`;
- `pnpm e2e` passes with zero CSP violations and axe serious/critical = 0;
- G-8 screenshots have been captured and inspected;
- the acceptance record contains a "UI/UX compliance" section.

**G-8 Visual verification.** Every newly implemented or changed screen is captured in a real browser (Playwright, `e2e/screens.spec.ts` or an equivalent journey), at minimum at 1280, 1440 and 1920 px desktop widths, plus 1024 px and 390 px for primary screens. The agent inspects the captures by eye, including loading, empty, error and dialog states where they exist, and fixes defects before reporting completion. Automated assertions alone are not sufficient.

**G-9 Plans and handovers.** Every checkpoint implementation plan and handover document includes a "UI/UX" section that:
- cites this document and its revision;
- lists the screens to be built and the shared components they reuse;
- names any proposed design-system extension (G-5);
- states the screenshot plan (G-8).

**G-10 Limits of this governance.** It does not authorise redesigning existing screens or adding infrastructure. Either requires a separate owner decision.

