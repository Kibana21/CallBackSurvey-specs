# SPIKE-01 — consolidated owner approval checklist

Revision 0.1.0, 2 Jan 2027. Everything the owner needs to provide or approve before SPIKE-01 can be executed. **Nothing is ticked: no item is met today, and SPIKE-01 execution is not authorised.** Please do not paste any credential into a conversation or a document; item 2 says how credentials are supplied.

How to read it: "Recommended" is the agent's suggestion and carries no authority. "Yours to do" marks the items only you can act on.

## A. Security and access (yours to do)
| # | What I need | Why it matters | Recommended | Status |
|---|---|---|---|---|
| 1 | **Confirmation that CP00-001 is remediated**: the prototype Google credential in `GoogleLive/` revoked or rotated at the provider, and the finding closed by you | That credential was exposed in the prototype. A synthetic-development exception has never covered the spike, and the exception for this documentation has expired | Revoke the old key at the provider rather than only moving the file; tell me it is done. I will not open `GoogleLive/` to check | ☐ Open |
| 2 | **Separately issued test credentials** for the spike, on a dedicated test project with its own billing, supplied through an environment variable or a secret manager on your machine | Keeps the experiment's access and spending apart from everything else | A new project used for nothing else; the least access that allows Live API sessions; a billing budget with alerts. You set the variable yourself; I read it only at run time, never print it, and never write it to a file | ☐ Not issued |

## B. Provider choices
| # | What I need | Why it matters | Recommended | Status |
|---|---|---|---|---|
| 3 | **The exact provider platform and model version** | Prices, limits and behaviour differ by model, and a result for one version does not carry to another | Gemini Live on Vertex AI, model `gemini-3.8-live` (published as generally available). Alternative: `gemini-live-2.5-flash-native-audio`. Re-checked on the approval day ([worksheet §2](SPIKE-01-cost-worksheet.md)) | ☐ Open (OD-003) |
| 4 | **The provider region** | Where the synthetic audio and text are processed; availability | For `gemini-3.8-live` the published regions are `us`, `eu`, `us-central1` and `asia-south1`; **Singapore is not listed**. Because everything is synthetic, any of them is workable for the experiment; the region for real use is a separate, later decision | ☐ Open (OD-003) |

## C. Voices, recordings and test material
| # | What I need | Why it matters | Recommended | Status |
|---|---|---|---|---|
| 5 | **Whether tester voices may be processed** by the chosen model and region, and whose | A real person's voice is personal data even when the script is synthetic | Use pre-recorded synthetic speech for the 42-session comparison, so no human voice is processed and all three modes hear the same input; approve a tester only for a small named subset if you want naturalness heard ([matrix §5](SPIKE-01-scenario-matrix.md)) | ☐ Open (CP00-045) |
| 6 | **Whether audio may be recorded** | Recordings make the naturalness and interruption ratings reliable; transcripts alone are weaker | Yes for synthetic speech and the model's replies, kept locally; for a tester's voice only with that tester's agreement | ☐ Open |
| 7 | **Retention and deletion** of traces, transcripts and any recordings | Experimental material should not outlive its purpose | Kept on the local machine only, never committed; deleted 30 days after you approve the spike report; the report keeps figures and short excerpts | ☐ Open |
| 8 | **The synthetic test scripts** | They define what the customer says and therefore what is measured | The six scenarios on two surveys of the [scenario matrix](SPIKE-01-scenario-matrix.md), each first passing offline through the engine. I will submit the written scripts for your review before any session | ☐ Scripts not yet written |

## D. Size, time and money
| # | What I need | Why it matters | Recommended | Status |
|---|---|---|---|---|
| 9 | **The approved session allowance** | The experiment stops at this number | Phase 1: 42 measured sessions plus a reserve of 8 (3 preflight, 5 repeats): at most 50 session starts. Phase 2 (36 more, 78 in total) only on a later, separate approval | ☐ Open |
| 10 | **The approved timebox** | The experiment stops at this date whatever is unfinished | Five working days, including building and offline-testing the harness | ☐ Open |
| 11 | **The approved spending cap** | The experiment stops before this amount | **USD 350 for Phase 1** (expected spend about USD 47; pessimistic bound about USD 355). The harness stops starting sessions at 70% of the cap by its own count, to allow for late usage reporting ([worksheet](SPIKE-01-cost-worksheet.md)) | ☐ Open |

## E. Rules of the experiment
| # | What I need | Why it matters | Recommended | Status |
|---|---|---|---|---|
| 12 | **The harness safety rules**: the abort rules, hard limits, error classes, and the location of the throwaway harness | They decide when a session or the whole experiment is stopped | Approve [harness design](SPIKE-01-harness-design.md) §5 to §9 as written, and a sibling folder outside the three repositories. Authorise building the harness and its offline mock-provider tests first; no provider session until they pass | ☐ Open |
| 13 | **The context-budget boundaries of the experiment** | Separates what the experiment must enforce from what it is there to measure | Enforce: hard session, time and cost limits; nothing sent that the context builder did not produce; nothing sent over the model's context limit with 25% headroom. Measure and log only: the operational budget policies ([architecture §17.2](../../02-architecture/conversation-execution.md)) | ☐ Open |
| 14 | **The opening-conversation interpretation rules**, and whether the separate opening turns are implemented before the spike | The implemented opening still asks two questions at once. The spike uses the implemented engine | Option 1: authorise the small opening change first, under its own implementation instruction, so the spike measures the design you chose. Otherwise scenario D's opening results are marked "as built, to be replaced". The scoring rules are in the [readiness review §7](CP-04-opening-and-wording-readiness.md) | ☐ Open |
| 15 | **How unapproved compliance wording is handled** in the synthetic experiment | Every disclosure, purpose and verification wording is still a placeholder | Use the placeholders exactly as they are, markers included, as data to be delivered; score whether "exact wording required" text is delivered word for word; state in the report that no wording was approved or evaluated for compliance. No wording is invented or tidied for the spike | ☐ Open |

## F. The final instruction
| # | What I need | Status |
|---|---|---|
| 16 | **Your explicit instruction to execute SPIKE-01**, given after items 1 to 15. Approval of the scope in principle (given 2 Jan 2027) is not that instruction | ☐ Not given |

## What happens after you approve
1. The harness is built and proven offline against a mock provider (no cost).
2. The scripts are written and each passes offline through the engine; you review them.
3. Prices and limits are re-read and recorded on that day.
4. Three preflight sessions; the cost is re-projected from real figures.
5. The 42 sessions, inside the limits. The report goes to you for approval. Phase 2, Milestone 4 and CP-05 each wait for your separate decision.
