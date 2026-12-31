# Glossary
| Term | Definition |
|---|---|
| Program | Versioned business use case, input/output schemas, assignment, approved profile references and policies |
| Survey version | Immutable question graph and applicable rule references used by a case |
| Question block | Reusable versioned set of questions; published survey pins resolved block versions |
| Profile | Versioned voice/agent, execution or evaluation config with approved provider/model policy |
| State | Runtime active conversation phase with allowed questions, tools and transitions |
| Case | Verification obligation for one request; stable upstream reference |
| Context snapshot | Validated immutable facts supplied at intake (not master data) |
| Attempt | One dial/browser interaction; no-answer attempts count |
| Session | Individual provider connection during an attempt |
| Survey run | Assessment for one attempt; may be incomplete |
| Response revision | Append-only answer mutation linked to question, attempt, time and evidence |
| Technical disposition | Contact/transport end reason |
| Conversation disposition | What happened conversationally (e.g. refusal) |
| Business outcome | Rule-derived survey classification (PASS/REVIEW/ESCALATE/UNVERIFIABLE, or incomplete) |
| Finding | Suspected issue with evidence; not confirmed mis-selling |
| Review decision | Separate human assessment, with reason, actor and timestamp |
| Staging | Immutable test snapshot; distinct from released production config |
| Outbox | Transactional durable record for at-least-once async processing |
| Evidence | Recording, transcript segments, tool results, answers and version lineage |
