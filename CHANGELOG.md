# Changelog

## 0.2.1

- Rate reasoning depth by the decisions and dependencies in the requested work.
- Review the reference labels for the full routing benchmark. With the revised
  prompt and `gpt-5.4-mini`, Axon matched the expected tier on **162 of 218
  prompts (74.31%)**, up from 152 of 218 (69.72%) with the original prompt on
  the same reviewed labels. The Gate matched 12/12, the Judge matched 150/206,
  and the run completed with zero classification errors and zero fallbacks.
  See the [evaluation report](eval_fresh_report.md) for the full comparison.

## 0.2.0

- Add Jev as an optional Judge backend alongside LLM Judges, selected with
  `judge.provider: "jev"`. Existing Judge configurations continue to work.
- Evaluate the same four rubric axes in one TypeSafe System One request using
  built-in fetch, with no new dependency or Node runtime requirement.
- Route Jev errors directly to the configured fallback completion tier. No
  automatic second Judge, confidence threshold, or ranking of backend quality.
- Support backend selection in the evaluation harness with
  `AXON_JUDGE_PROVIDER=llm|jev`, and record the backend in run metadata.
- Include the previously ignored routing test suite in source control and release
  checks. Refresh two stale heuristic expectations to match existing Gate rules.
- Fix CommonJS loading of TanStack's ESM-only packages by loading providers on
  demand. Check built ESM and CommonJS entry points before publication.

Jev output is structured and its price is zero; the API can still report output
token usage. This release does not change Axon's experimental savings estimates
into measured token costs. Live accuracy and latency depend on the selected
backend and should be evaluated against the integrating application's workload.
