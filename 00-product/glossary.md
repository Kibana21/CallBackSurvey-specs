# Glossary
| Term | Definition |
|---|---|
| Program | Versioned business use case, input/output schemas, assignment, approved profile references and policies |
| Survey version | Immutable, approved question graph (composed from pinned module versions at authoring time) with metadata and rule references; the unit selected by case assignment |
| Question module (formerly "block") | Reusable versioned set of questions with its own conditions and routes; a published survey contains the exact content of the module versions it pins |
| Conversation profile | Versioned reusable conversation configuration: persona, instructions, greeting, disclosures, handlers, inactivity steps, conclusion. Shown to authors as "conversation style" |
| Calculated field (derived fact) | Program-defined value computed by a decision table from input variables, e.g. a risk profile; deterministic, classified, never model-inferred |
| Customer fields | Interface name for a program's input variables |
| Survey selection | Interface name for assignment rules; the stored explanation is shown as "Why this survey" |
| Hold / withdrawal | Controls that stop a published survey version being assigned or executed without changing its content (ADR-006) |
| Profile | Versioned voice/agent, execution or evaluation config with approved provider/model policy |
| State | Runtime active conversation phase with allowed questions, tools and transitions |
| Case | Verification obligation for one request; stable upstream reference |
| Context snapshot | Validated immutable facts supplied at intake (not master data) |
| Attempt | One dial/browser interaction; no-answer attempts count |
| Session | Individual provider connection during an attempt |
| Survey run | Assessment for one attempt; status NOT_STARTED / IN_PROGRESS / COMPLETE / INCOMPLETE / UNVERIFIABLE |
| Response revision | Append-only answer mutation linked to question, attempt, time and evidence |
| Technical disposition | Contact/transport end reason |
| Conversation disposition | What happened conversationally (e.g. refusal) |
| Business outcome | Rule-derived automated classification per evaluation run: PASS / REVIEW / ESCALATE / UNVERIFIABLE, or null (not determined). INCOMPLETE is a run status, not an outcome |
| Case effective outcome | Projection across all attempts; unresolved validated findings from earlier attempts are never erased by later incomplete attempts (state-machines.md §5) |
| Candidate flag | OK/CONCERN/RED_FLAG proposed by the model during the call; never authoritative |
| Validated finding | Finding accepted by post-call evaluation with evidence references; resolved only by human review decision |
| Finding | Suspected issue with evidence; validation status CANDIDATE / VALIDATED / NOT_VALIDATED; resolution UNRESOLVED / CONFIRMED / DISMISSED / INCONCLUSIVE via human decision; not confirmed mis-selling by automation |
| Review decision | Separate human assessment, with reason, actor and timestamp |
| Staging | Immutable test snapshot; distinct from released production config |
| Outbox | PostgreSQL table written in the same transaction as the state change; the outbox relay publishes records to TaskIQ at least once (ADR-011) |
| Organisation | The single enterprise organisation operating the platform; always-present scope dimension (ADR-013), not SaaS tenancy |
| BFF | Next.js backend-for-frontend holding the OIDC session server-side; browser receives only an opaque HttpOnly cookie |
| Audit chain | Per-chain sequence of audit records linked by SHA-256 hashes; verified and checkpointed; anchored independently before production |
| Role assignment | Grant of one role to a user or IdP group within an organisation/market/program/source scope |
| Evidence | Recording, transcript segments, tool results, answers and version lineage |
