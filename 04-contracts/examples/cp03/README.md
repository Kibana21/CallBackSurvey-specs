# CP-03 examples (synthetic; 0.4.0-proposed)

Each file is mapped in `manifest.json` to the schema it validates against. All content is synthetic and all wording is unapproved placeholder text. The same generic model is shown for two programs.

| Program | Files |
|---|---|
| Insurance post-sale verification (`POST_SALE_VERIFICATION`) | `POST_SALE_VERIFICATION.v3.input.schema.example.json` (v2 plus `x-value-type: decimal`; example only, not a seeded version), `program-document.…` (calculated field `risk_tier`, CONFIDENTIAL), `module.GEN_IDENTITY.v1`, `module.REPLACEMENT_DECLARATION.v1`, `profile.STANDARD_CALLBACK.v1`, `survey.PSV_GENERAL.draft`, `rules.…v2`, `scenarios.…` |
| Non-insurance service follow-up (`SERVICE_FOLLOW_UP`) | `program-document.…` (calculated field `follow_up_priority`), `module.SERVICE_SATISFACTION.v1`, `module.SERVICE_IDENTITY.v1` (verification by the name on the request, for a program without the insurance customer fields), `profile.FOLLOW_UP_FRIENDLY.v1` (verification not required), `survey.SFU_STANDARD.draft`, `rules.…v2` (default: wait for review), `scenarios.…` |
| Case events | `event.case-assigned-reassignment.json`, `event.case-assignment-required-unknown-input.json` |

The scenario sets meet the required coverage (ASN-014): one scenario per enabled rule, the default, a missing optional input (skipped in the insurance rule set, blocking in the service rule set), both rules true at once, and a survey named by the source while explicit requests are disabled (expected: request rejected). Scenario `variables` validate against the program schema named in the manifest.

Expected results in the scenario files are authored expectations. No evaluator exists yet, so they have not been executed.

## Milestone 2 fixture set (1 Jan 2027)
The module, conversation style and survey files here are also the **CP-03 synthetic fixture set** that `callbacksurvey seed synthetic` loads through the authoring services (F004 acceptance criteria, common preconditions): eight library modules (`GEN_OPENING`, `GEN_IDENTITY`, `PURCHASE_CONFIRMATION`, `PRODUCT_UNDERSTANDING`, `REPLACEMENT_DECLARATION`, `SERVICE_SATISFACTION`, `SERVICE_IDENTITY`, `GEN_CONCLUSION`), two conversation styles and three surveys (`PSV_GENERAL`, `PSV_ILP_NFTF`, `SFU_STANDARD`). They were revised when the checks were implemented so that every file passes the linter with no errors: a required question is no longer skipped by a route (`SUR-012`; skipping is expressed with "when to ask"), the identity modules compare the customer's name privately instead of speaking it before verification (`SUR-015`, `SUR-030`), and the surveys use only fields of the seeded program versions (no decimal annotation, no calculated field). The version-2 rule examples and scenario files remain Milestone 3 material.

## Milestone 3 additions (1 Jan 2027)

Synthetic, Singapore-only, for technical demonstration. They are not approved business, risk or compliance policies.

- **Calculated fields:** `risk_tier` ("Risk profile": High when the customer is a selected client and the premium is at least 50,000; Elevated when any one of selected client, replacement or that premium holds; otherwise Standard) and `follow_up_priority` (Priority for a previous score of 4 or less, Standard for 5 or more, left `UNRESOLVED` when no score was sent).
- **Conditional modules:** `ILP_UNDERSTANDING` (product type is ILP), `REPLACEMENT_DECLARATION` (replacement is Yes), `ENHANCED_VERIFICATION` (risk profile is High), `SERVICE_ESCALATION` (follow-up priority is Priority).
- **Survey variants built from the same modules:** `PSV_GENERAL`, `PSV_ENHANCED` (adds the investment-linked and replacement sections), `PSV_DETAILED` (adds the enhanced verification section as well), `PSV_ILP_NFTF`; `SFU_STANDARD`, `SFU_PRIORITY`.
- **Selection rules and test scenarios:** `rules.*.v2.json`, `scenarios.*.json`. Every scenario's expected result is what the engine gives; the backend test `test_every_saved_scenario_gives_its_expected_result` checks it.
- **Opening wording** of both conversation styles is neutral: nothing about a purchase or a service request is said before verification.

## Milestone 4 corrections (1 Jan 2027, owner instruction §4)

Synthetic, for technical demonstration; not approved business, risk or compliance content. The review of the survey variants against "one case, one survey, several modules" found that the order of the selection rules could leave out questions a customer needs, and one question asked twice:

| Finding | Correction (a new version through the lifecycle; nothing frozen was changed) |
|---|---|
| An investment-linked plan sold remotely is selected by the first rule and received the remote-sale survey, which had no investment-linked section and no enhanced verification section. A customer who was also High risk was therefore not asked those questions | `survey.PSV_ILP_NFTF.selection.json`: adds the investment-linked and enhanced verification sections (each applies by its own condition) |
| An investment-linked plan sold face to face with a Standard risk profile reaches "Otherwise" and received the general survey, which had no investment-linked section | `survey.PSV_GENERAL.selection.json`: adds the investment-linked section |
| The general module asked investment-linked customers how well they understand that the value can go down; the investment-linked module asks whether they were told the value can go down | `module.PRODUCT_UNDERSTANDING.v2.json`: the general question is asked for participating plans only. Every insurance variant is published again pinning it |

The files `survey.PSV_GENERAL.draft.json`, `survey.PSV_ILP_NFTF.draft.json` and `module.PRODUCT_UNDERSTANDING.v1.json` are unchanged: they remain the Milestone 2 fixture set, which is loaded first. The selection set in `seed/synthetic-cp03.json` then publishes the corrected documents as higher revisions. The rules and test examples are unchanged. Expected results in the scenario files are their author's statements; the backend test `test_every_saved_scenario_gives_its_expected_result` checks that the rules give them.
