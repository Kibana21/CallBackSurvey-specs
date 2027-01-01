# ADR-006 — Immutable, version-pinned configuration

Status: **Accepted — owner, 1 Jan 2027** (CP-03 direction, with amendments). Applies from CP-03. Detail: [configuration-authoring.md](../02-architecture/configuration-authoring.md) §2, §3.3, §6.7, §12.

## Context
Every call must be reproducible, queued cases must not drift when configuration changes, and a wrong published configuration must be stoppable without rewriting history.

## Decision
1. Programs, question modules, conversation profiles, surveys and assignment rule sets are versioned artefacts with one lifecycle: Draft → (frozen) → Waiting for approval → Approved → Live → Replaced, plus Returned (rejected), Withdrawn and Archived.
2. Content is mutable only in Draft. **Submit for approval is one atomic command** that validates the draft, resolves and pins its dependencies, fixes its content hash, stores the release evidence and creates the review. A version that fails validation, including an invalid routing graph, is never frozen or submitted. From then on the version is immutable and is never deleted; a rejected version stays as it was and corrections are a new version.
3. Publishing requires approval by someone who is **not any author** of the version or of a version bundled with it, bound to the content hash that was reviewed, and replaces the previous live version atomically. A program version and its initial rule set are submitted, approved and published together, atomically.
4. A published survey contains the exact content of the module and profile versions it pins. Publishing a newer module or profile version changes no survey. Publishing a survey version checks its compatibility with every live rule set that can select it.
5. Each case pins program version, survey version and rule-set version with a configuration hash when it is assigned, before any attempt. **Publishing never changes or reassigns an existing case.** The only change to a case's assignment is an explicit, audited assignment or reassignment by an authorised supervisor **before the first call attempt**, which adds a new assignment record and keeps the old one. Re-evaluation always uses the case's pinned program version and its schema, never a newer one.
6. An incorrect published survey version is put **on hold** (reversible) or **withdrawn** (permanent) without modifying or deleting its frozen content. Held and withdrawn versions receive no new assignments; affected cases are identifiable; remediation is explicit and audited. **Checking the pinned version's status at call start is a mandatory prerequisite for any real call execution** (gates recorded in CP-05 and CP-08).
7. Previously approved configuration stays reproducible: frozen documents are self-contained and retained in every state.

## Alternatives considered
Mutable configuration read at dial time (rejected: calls not reproducible, queued cases drift). References resolved at run time (rejected: a module change would alter approved surveys). Returning rejected versions to Draft under the same number (rejected: the reviewed content would be lost). Editing or deleting a wrong published version (rejected: destroys evidence).

## Consequences
More stored versions; authors deliberately update pins; a survey cannot be hot-fixed, only held, withdrawn and superseded. Database triggers back the service rules, but the shared development credential can bypass them (ADR-016): tamper resistance, not tamper-proofing, until CP-09. Call-start enforcement of holds does not exist until CP-05.

## Verification
F004 governance criteria and F005 pinning, reassignment and hold/withdraw criteria ([CP-03-traceability.md](../08-delivery/plans/CP-03-traceability.md)).
