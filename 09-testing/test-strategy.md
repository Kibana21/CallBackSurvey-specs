# Test strategy
Layered tests: deterministic domain rule/state/assignment/compiler unit tests; real isolated Postgres/API integration and migration tests, OAuth scope/PII/negative permissions and idempotency concurrency; fake adapter contract tests and worker recovery; frontend component/accessibility/Playwright E2E; controlled text, audio replay, simulated multi-turn calls and independent human listening; sandbox telephony at CP-08 only with approved number/credentials. Golden data versioned and synthetic or separately authorised. No real customer PII or hardcoded provider keys in fixtures.

## Measurement
Measure task outcome, exact data capture, mandatory gate coverage, semantic classification precision/recall (label uncertainty separately), human override, false-negative categories, audio recognition/language/clarification, p50/p95 caller end-of-turn to first useful audible reply, dropped audio, barge-in, incomplete sessions, cost, evidence availability. Compare identical fixture/transport/input/model/cadence and fixed grader, independently adjudicate sample; distinguish invalid test run from failed task. Do not mark PASS based on LLM judge alone. Use expected deterministic assertions where possible; evaluate LLM output against labelled data and record false positives/negatives. Minimum initial 100% mandatory gate coverage on accepted fixtures; owner approves thresholds for semantic quality/go-live. Concurrency test target 10 independent browser calls, actual quota and measured results recorded.

## Golden scenarios
See golden-datasets/synthetic-scenarios.json; expected states and outcomes are draft example policy for test design, not approved production rules. Traceable to TC-F006/F007/F008/F009/F012. Expand dataset per six reference demo scenarios and market-approved language/edge cases.

## Test run record
Version hash of survey/program/profile, model/transport/config, dataset version, scenario IDs, prompt/rule version, audio references, expected/observed structured outcomes, tool/event history, timing and usage, invalid run reason, human review and evidence. Pin staging version at queue time. No tests marked run until actually executed.
