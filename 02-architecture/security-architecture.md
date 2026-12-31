# Security and privacy

## Threat boundary
Untrusted inputs are callers, external payloads, model outputs and provider webhooks. The network edge validates authentication, source scopes, IDs, lengths and rate limits. Models have no database credentials and cannot execute arbitrary tools. Sensitive context is accessible only by state and permission. Identity reference values are never revealed and recall is never coached. OTP, Singpass and password values are never collected. Identity criteria and recording/AI disclosure requirements need approval (OD-002). The system must not imply that the AI is a human officer.

## Identity and authorisation
- **Staff:** enterprise OIDC through the Next.js backend-for-frontend (BFF). See [frontend-architecture.md](frontend-architecture.md) and ADR-012. The browser never holds OIDC tokens. The BFF presents the staff access token to FastAPI as a bearer token. FastAPI validates issuer, audience, signature (JWKS), expiry and the claim contract. It never trusts identity headers supplied by the BFF.
- **Machines:** OAuth2 client credentials, or approved workload identity/mTLS, mapped to exactly one registered source. The source is derived from the credential and never from the request body. Machine principals hold only `callbacks.*` scopes.
- **Synthetic local authentication:** a synthetic identity issuer with the same claim contract is available only when `APP_ENV` is `local` or `test`. Both the API and the BFF **refuse to start** in production (or any environment not explicitly listed) if synthetic authentication is enabled, the synthetic issuer is trusted, or required secrets are missing.
- **Authorisation:** deny by default. The permission catalogue, roles, scope model (organisation, market, program, source, object) and separation-of-duty rules are in [access-control-model.md](access-control-model.md). Maker ≠ checker. Privileged roles do not imply access to recordings, evidence, review or audit content.
- **Audit:** sign-in failures visible to the backend, permission changes, data access, media playback/download, case transitions, rule versions and decisions are audited. See [audit-integrity.md](audit-integrity.md).
- **Edge:** rate limiting (`429` + `Retry-After`). CSRF protection on BFF mutations (SameSite cookie + Origin check + anti-CSRF token). Short-lived stream and media grants. No unauthenticated static paths.

## Data protection
TLS in transit. Encrypted DB and object storage, and managed secrets. Dedicated service identities with least privilege. Credentials are rotated. Logs and traces are redacted. Evidence storage is restricted and playback is short-lived and authorised. Unrestricted context is never sent to the model; approved regions, retention and provider use restrictions apply. Raw provider payloads and prompts may contain sensitive data: store only the protected evidence that is needed, and never put it in telemetry by default. Customer data is not used for model training without an explicitly approved basis. Tests use synthetic data only, with environment isolation.

Field-level encryption of the case context, and the key hierarchy for crypto-shredding, are decided before CP-02 (CP00-027).

Upstream webhooks contain opaque IDs plus the approved output, an HMAC signature and timestamp, a replay window and the minimum fields. They go only to pre-registered HTTPS endpoints with SSRF controls. Arbitrary per-case callback URLs are never accepted.

## Credentials hygiene
No credential files are committed to any CallBackSurvey repository. Secret scanning is a CI gate from CP-01. Prototype credentials outside the CallBackSurvey repositories are not read, copied or used by implementation agents. Remediating the existing prototype service-account key is an owner action (CP00-001). Any provider access for SPIKE-01 or CP-05 uses separately approved test credentials supplied through a secret manager or environment, never a file in a repository.

## Evidence/audit
Audit is append-only and hash-chained, with independent anchoring required before production (ADR-014). Original evidence is immutable until a policy-authorised retention action; revisions and decisions are appended. Purges follow the approved retention schedule, support legal hold, log deletion metadata, and handle downstream copies and backups per policy. Audit read access is recorded. Privacy, legal, security and compliance approval is required before any real data is used.
