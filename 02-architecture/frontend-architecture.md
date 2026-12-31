# Frontend architecture
Next.js/React with TypeScript, organised into feature modules (cases, programs, survey studio, calls, review, admin, analytics). The API client is generated and validated against the contract. No business scoring or state transition happens only in the browser. All routes are protected and API permissions are enforced server-side; hiding controls is not sufficient. No provider credentials go into the browser bundle. The browser test voice transport uses an authorised short-lived stream/session grant, never raw provider keys.

## Backend-for-frontend (BFF) authentication (ADR-012)
- The Next.js server is a **confidential OIDC client**. It uses the Authorization Code flow with PKCE against the enterprise IdP. The IdP configuration and claim mapping are OD-001.
- The browser receives only an opaque session cookie: `__Host-cbs_session`, with `HttpOnly`, `Secure` (also on local HTTPS; plain-HTTP localhost is permitted only in `local`), `SameSite=Lax`, `Path=/` and no `Domain`.
- Session state (subject reference, token set, expiry) is held **server-side** in a BFF session table in PostgreSQL. It lives in a separate `bff` schema, uses a dedicated least-privilege role, and tokens are encrypted at rest with a BFF-held key. No Redis is required.
- Session lifetime (proposed; needs security approval under OD-001): idle timeout 30 minutes, absolute timeout 8 hours. The refresh token is used only server-side. The session ID is rotated on sign-in.
- **CSRF:** every state-changing request to the BFF must pass both an Origin check and a per-session anti-CSRF token header. Otherwise it is rejected with `403`.
- **API calls:** BFF route handlers call FastAPI with `Authorization: Bearer <access token>` and propagate `X-Correlation-ID`. FastAPI performs authorisation itself.
- **Sign-out:** destroy the server session, clear the cookie, revoke the refresh token where the IdP supports it, and perform RP-initiated logout where configured. Browser back-navigation after sign-out must not render protected data, so protected pages are served with `Cache-Control: no-store`.
- **Synthetic local authentication:** in `local` and `test` only, the BFF offers a synthetic user selector. It obtains tokens from the synthetic issuer, which uses the same claim contract. Production builds and configurations fail to start if this is enabled.

## UI behaviour
Lists use server-side pagination, filtering and sorting. Loading, empty, access-denied, partial-data, retryable-error and reconnect states are explicit. State and outcome are shown as separate visible labels, and status is never encoded by colour alone. Live views stream event updates with a sequence cursor (SSE is proposed), fetch persisted detail after reconnect, and avoid duplicate rendering. Call start and end actions require confirmation and permission as the workflow requires. Review playback seeks to the evidence offset when allowed. A missing recording is shown as missing, never replaced with fake media.

The staging authoring form is generated from the input schema with type, required, default and access metadata. Where authorised, it previews the redacted resolved prompt and shows graph validation, the release diff, the version pin, approval and test evidence. Generated inputs never contain expected identity secrets or hidden validation facts. See 06-ui-ux.
