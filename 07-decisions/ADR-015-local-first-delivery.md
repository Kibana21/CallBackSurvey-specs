# ADR-015 — Local-first development; pipeline and infrastructure automation deferred

Status: **Accepted** — owner direction, 31 Dec 2026 (CP-00 acceptance record). Applies from CP-01.

## Context
The application is initially developed and tested locally. No remote repository hosting service can be assumed. Infrastructure must be proportionate to the current checkpoint.

## Decision
- All development, build, migration, testing, linting, formatting, type-checking and security-validation activities are executable locally through documented commands. Each implementation repository provides one local quality-gate command.
- Local execution results are the checkpoint acceptance evidence.
- Not introduced until a checkpoint requirement justifies it and the owner approves it: CI/CD pipelines, GitHub Actions or other host-specific workflow configuration, automated deployment, Kubernetes/Helm, Terraform, Argo CD, Jenkins, SonarQube, cloud provisioning automation, external secrets-management infrastructure, and additional monitoring infrastructure.
- Local Git may be used for version control. Agents do not commit, push or perform remote operations unless instructed.
- Quality controls are **not** weakened. Every check previously described as a CI gate (secret scan, dependency audit, lint, type check, tests, migration checks, E2E, accessibility) remains mandatory as a local gate.
- Local runtime services are limited to those the checkpoint requires. For CP-01 that is PostgreSQL only.

## Alternatives considered
Hosted CI from CP-01; containerised full environment.

## Consequences
Evidence depends on a disciplined local process: a clean checkout, pinned tool versions, and recorded commands and outputs. Pipeline automation can be added later without changing the checks themselves.

## Verification
AC-F001-024 / TC-F001-024 (local quality gate); CP-01 evidence record.
