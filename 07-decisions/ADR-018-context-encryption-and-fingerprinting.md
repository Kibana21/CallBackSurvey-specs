# ADR-018 — Case-context envelope encryption and keyed request fingerprinting

Status: **Accepted — owner approval of CP-02 decisions D-07/D-08, 31 Dec 2026.** Resolves CP00-024 and CP00-027 for local synthetic development. Production key custody remains open (OD-012, CP-09).

## Context
Case context contains PII and confidential business data. ADR-016 gives every database reader the same credential, so database-level controls cannot separate staff, API and tooling access. Dedupe must not use unkeyed hashes of low-entropy personal data.

## Decision
### Context encryption
- A random 256-bit **data-encryption key (DEK)** is generated for each case. The serialised context document (RFC 8785 JSON of `{"phone_number"?, "variables"}`) is encrypted with **AES-256-GCM** under a random 96-bit nonce. The additional authenticated data (AAD) is the RFC 8785 JSON of `{case_id, program_version_id, input_schema_hash, kek_id}`.
- The DEK is wrapped with the **key-encryption key (KEK)** using AES key wrap (RFC 3394). `case_context_snapshots` stores `kek_id`, `wrapped_dek`, `nonce`, `ciphertext` and `aad_version`. Plaintext DEKs exist only in process memory.
- Decryption happens only for an authorised, audited context read (`getCaseContext`). Masked projections are computed at intake, so list and detail reads never decrypt.
- Library: `cryptography` (direct dependency). No custom cryptography.

### Request fingerprint
`payload_hash` = HMAC-SHA-256(`DEDUPE_HMAC_KEY`, RFC 8785 JSON of the envelope fields `program_code`, `market_code`, `survey_code` (if present), `phone_number` (if present) and `variables`). Absent optional fields are omitted, never defaulted. Validation never transforms the payload, so the canonical submitted form equals the validated form. `hash_key_id` is stored with each request, and replays are compared with the key identified there. The dedupe key is separate from the KEK and is not rotated in CP-02.

### Local key configuration (owner-supplied; never generated or written by tooling)
| Variable | Format | Needed from |
|---|---|---|
| `CONTEXT_KEK` | `<key_id>:<base64 of exactly 32 random bytes>`; `key_id` matches `^[a-z0-9-]{1,32}$` (e.g. `local-2026-12`) | Batch CP-02D (intake), in the backend `.env.local` |
| `DEDUPE_HMAC_KEY` | Same format, a different key and key id | Batch CP-02D |

Safe local generation (run it yourself; the value appears only in your terminal):
`python3 -c "import secrets,base64;print('local-2026-12:'+base64.b64encode(secrets.token_bytes(32)).decode())"`. Run it once per variable, paste each value into the backend `.env.local` (mode 600), and do not reuse a value between the two variables or between environments. `.env.example` carries placeholders only.

- The API refuses to boot (`CONFIG_INVALID`, no value echoed) if either variable is missing, malformed, not 32 bytes, or equal to the other. Tests and E2E generate ephemeral keys per run in process memory; they never read the developer's keys.

## Limitations (stated explicitly)
- **Local key custody is development-grade.** The keys live in a plaintext environment file on the developer machine, readable by that user. Anyone holding both the database contents and `.env.local` can decrypt every snapshot. There is no HSM, KMS, Vault, rotation or access logging of key use.
- **Crypto-shredding is not guaranteed erasure.** Destroying a wrapped DEK makes that snapshot unrecoverable only if no other copy of the DEK, the KEK-protected row or the plaintext exists (database backups, WAL archives, replicas, dumps, logs, memory). No shred command exists in CP-02. Retention and erasure policy is OD-008.
- The shared database credential can read ciphertext but cannot decrypt it without the environment key.
- Production requires managed key custody, rotation and separation of duties (OD-012, CP-09). Introducing KMS/HSM/Vault is out of scope for CP-02.

## Alternatives considered
Defer encryption until real data (simpler, but the immutable snapshot format would change later). pgcrypto (keys appear in SQL statements and logs). A single global data key (no per-case shredding). Unkeyed SHA-256 dedupe (low-entropy PII becomes guessable).

## Verification
AC-F002-010 (fingerprint), AC-F002-025 (no plaintext duplication), AC-F003-010 (decrypted context equals the original), and process tests for boot refusal on missing or malformed keys (AC-F002-027).
