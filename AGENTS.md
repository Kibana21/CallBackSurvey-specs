# Instructions for implementation agents

This repository is the source of truth for CallBackSurvey; read it before working in the backend/frontend repositories. Do not treat files in 99-references as requirements unless a current requirement explicitly incorporates them.

1. Identify the active delivery checkpoint and its dependency gates in 08-delivery/roadmap.md. Read only the relevant shared specs, feature spec, contract, and ADRs; record any conflict or open decision. Stop for owner input if it affects security, compliance or a required contract. Do not invent business rules.
2. Propose a concrete implementation plan and affected files. Build only the checkpoint's scope as a vertical slice; avoid speculative microservices/frameworks. Use Python for the backend, strict typing, migrations, deterministic tests, Pydantic validation and simple modules. Preserve provider interchangeability where required, but implement only supported adapters in scope.
3. Do not hardcode customer or policy master data, secrets, market labels, survey rules, prompt versions or provider credentials in application code. Synthetic fixtures only. Never use a real phone number, connect to live telephony, or send real customer data to a model until separately authorised.
4. Invariants: a case is not a call attempt or model session; approved configuration versions are immutable; mandatory gates are backend-controlled; provider event/answer handling is idempotent; original evidence and evaluation are never overwritten; audit access and changes; mask PII; enforce authorisation server-side.
5. API and persisted schema changes require explicit migration and contract updates. Contract mismatch blocks acceptance; do not silently relax validation. Keep raw model outputs untrusted and validate all tool actions against the current state and allowed permissions.
6. Run tests mapped to acceptance criteria. Report exact commands and results, failing tests, security gaps, assumptions, implemented/deferred items, and evidence paths. No invented test counts, certification, performance or approvals.
7. Never mark a checkpoint accepted without owner approval. Write a proposed acceptance record in 08-delivery/acceptance-evidence. No automatic repository push or deployment.
8. Preserve existing workflow and use the designated repos. Do not duplicate specs into code repos; read the shared specs at an explicitly configured path (e.g. ../CallBackSurvey-specs).
9. UI/UX is governed by [06-ui-ux/design-system.md](06-ui-ux/design-system.md), the authoritative specification for the approved light crimson "Harbour" design system. Every frontend feature and every checkpoint with frontend changes must comply with its §7 Governance (G-1..G-10), which covers:
   - reuse of the shell, tokens and shared components;
   - no independent themes or component libraries without owner approval;
   - extending the design system instead of page-specific styling;
   - preserved validation tests;
   - UI/UX compliance in the definition of done;
   - real-browser screenshots inspected by eye;
   - a UI/UX section in every plan and handover.
10. **Simple by default, powerful when needed (owner direction, 1 Jan 2027).** Author-facing screens are for business and compliance users. Follow [configuration-authoring.md §11](02-architecture/configuration-authoring.md): interface terminology, sensible defaults, progressive disclosure, and no JSON, expressions, state definitions, hashes, internal state codes or permission codes in author workflows. The simplicity criteria (F004 FR-UX-001..004) are acceptance requirements. Mockup navigation and reviewer annotations are never built into the application.

