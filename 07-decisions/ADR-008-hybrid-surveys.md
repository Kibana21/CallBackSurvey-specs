# ADR-008 — Hybrid structured survey

Status: **Accepted — owner, 1 Jan 2027** (CP-03 direction, with amendments; earlier direction 31 Dec 2026). Applies from CP-03. Detail: [configuration-authoring.md](../02-architecture/configuration-authoring.md) §3–§7, §10, §11.

## Context
Structured compliance plus natural interaction, authored by business and compliance users rather than engineers, for any callback program (insurance verification is the first use case, not the only one).

## Decision
1. A survey is structured configuration, not a prompt: ordered sections made of reusable module versions or inline questions; typed questions with conditions, forward-only routes and capture rules; one conversation profile; evaluation guidance. There is **one authoring environment, Survey Studio**; no separate script studio.
2. Modules are composed into a survey **at authoring time**. The composed survey is validated, frozen, approved and published as a whole. **Assignment selects one approved, published survey version** with deterministic rules and never composes modules per case. Conditional applicability is evaluated inside the approved survey.
3. Conditions everywhere (calculated fields, applicability, routes, gates, assignment rules) use one declarative, typed language with no executable code. Every fact has a declared producer. Program-specific context, including a risk profile, is configuration (input variables and calculated fields), never platform logic.
4. The conversation frame, the disclosure, identity and completion gates, the standard handlers and their dispositions are fixed by the platform. Authors configure wording and guidance; they cannot remove a gate or bypass it with routing. Telephony dispositions, conversation dispositions and business evaluation outcomes remain separate, platform-defined concepts.
5. The server compiles each frozen survey into an explicit graph stored with it. The engine (CP-04) executes the graph; the model never decides state, gates or outcomes. The graph is shown to authors as a generated, read-only routing picture.
6. **Simple by default, powerful when needed.** The full model stays in the backend. The interface uses business language, sensible defaults and progressive disclosure, and never requires authors to write JSON, expressions or state definitions. Business-user simplicity is a measured acceptance requirement (F004 FR-UX-001..004).
7. CP-03 defines and stores conversation and evaluation configuration only. It introduces no model call, prompt execution, telephony or evaluation engine.

## Alternatives considered
Pure prompt (rejected: no enforceable gates). Rigid IVR scripts (rejected: poor conversation). Per-case composition at assignment (rejected: untested, unapproved variants). Free-form graph or state-machine editing by authors (rejected: not usable by business users; error-prone). Exposing the technical model directly in the interface (rejected by the owner).

## Consequences
A compiler and linter are part of the product. Some flows are deliberately not expressible (backward jumps; loops other than bounded clarification). Engine needs discovered in SPIKE-01 or CP-04 arrive as schema revisions, not edits to published surveys. The interface needs a maintained terminology map and automated simplicity checks.

## Verification
F004 composition, validation, pinning and simplicity criteria; F005 selection criteria ([CP-03-traceability.md](../08-delivery/plans/CP-03-traceability.md)).
