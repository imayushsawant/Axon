# Axon

npm: [axon-llmrouter](https://www.npmjs.com/package/axon-llmrouter)

Axon is a TypeScript SDK that runs in-process and **picks a model for each prompt**. Configuration defines three tiers: expensive/capable (**Frontier**), mid (**Balanced**), and cheap/fast (**Fast**). Call `infer()` and Axon routes simple work away from Frontier.

Axon does not host models. API keys are supplied by the integrating application (OpenAI, Anthropic, Gemini, any OpenAI-compatible endpoint, or TypeSafe for a Jev Judge).

**Axon matched the expected tier on 74.31% of benchmark prompts (162/218).** With `gpt-5.4-mini` as Judge, the revised system prompt matched 10 more expected tiers on the same reviewed benchmark, up from 69.72%. [Full evaluation report](https://github.com/imayushsawant/Axon/blob/main/eval_fresh_report.md)

## How it decides

```
prompt
  → Gate (cheap heuristics)
      if it looks trivial → Fast, skip the Judge
      otherwise → Judge (developer-selected LLM or Jev rates four axes)
  → lookup table → Frontier | Balanced | Fast
  → call that tier’s model
```

If the chosen model fails, Axon tries the configured **fallback tier**, except when the Judge marked the work as **irreversible** and Frontier itself failed. Then inference stops and the integrating app decides what the end user sees.

Provider internals are not part of the public API. The surface is `new Axon(config)`, `infer()`, `classify()`, and `health()`.

## Install

```bash
npm install axon-llmrouter
```

Requires Node 18+.

```ts
import { Axon } from "axon-llmrouter";

const axon = new Axon({
  tiers: {
    frontier: { model: "gpt-5", apiKey: process.env.OPENAI_API_KEY! },
    balanced: { model: "claude-sonnet-4-5", apiKey: process.env.ANTHROPIC_API_KEY! },
    fast: { model: "claude-haiku-4-5", apiKey: process.env.ANTHROPIC_API_KEY! },
  },
  judge: { model: "gemini-2.5-flash", apiKey: process.env.GOOGLE_API_KEY! }, // optional; defaults to Fast
  fallbackTier: "balanced",
});

const result = await axon.infer("fix the spelling in this title");

if ("needsConfirmation" in result) {
  // No model answer. Use result.failedReason. result.response is not model text.
} else {
  result.response; // model text
  result.tier;     // "frontier" | "balanced" | "fast"
}
```

`judge` is optional. `fallbackTier` is one of the three tiers, not a fourth model.

### Choose the Judge backend

The Judge can use an LLM through TanStack AI or Jev through TypeSafe's API. Both
rate the same four axes and use the same tier lookup; choose based on your own evaluations.
Existing Judge configuration remains valid. You can also explicitly set `provider: "llm"`.

To select Jev, replace the `judge` field in the example above:

```ts
judge: {
  provider: "jev",
  model: "jev-latest",
  apiKey: process.env.TYPESAFE_API_KEY!,
  // timeoutMs: 10_000, // request + response body deadline
  // baseURL: "https://api.typesafe.ai/v1", // /systemone is appended
},
```

Jev sends the prompt, prior messages, code context, and metadata as structured state
with four Choice questions in one request. Valid selected labels are accepted regardless
of confidence. If either backend fails, `classify()` returns `judge_failed` and allocates
`fallbackTier`; `infer()` calls that tier for the answer. Axon never retries judging with
another backend. Jev is supported only as a Judge; the three completion tiers use LLMs.

The Jev adapter uses built-in fetch, requires no extra package, and keeps Node 18 support.
It makes one attempt with a default 10-second timeout. Jev has not yet been evaluated
against Axon's labeled dataset, so compare its quality and latency with your own workload
before relying on its routing decisions. `health()` probes completion tiers,
not Judge backends. Jev produces typed decisions without autoregressive text generation;
its API still reports output tokens, whose price is zero. See the
[API documentation](https://docs.typesafe.ai/introduction/quickstart) and
[pricing](https://help.typesafe.ai/articles/5187202169-how-much-does-jev-cost).

`classify(prompt)` runs Gate + Judge only (no completion on the allocated tier). It returns `allocatedTier`, `source` (`gate` | `judge` | `judge_failed`), and Judge axes when the Judge succeeded.

## Routing benchmark

The full benchmark compares each route with the expected tier in the reviewed labels. The best run used the revised Judge system prompt and completed with zero classification errors and zero fallbacks.

| Decision source | Tier match |
| --- | ---: |
| **Overall** | **74.31% (162/218)** |
| Gate | 100% (12/12) |
| LLM Judge | 72.82% (150/206) |

On the pruned benchmark, which removes repeated prompts and redundant guidance, the revised prompt matched 72.22% (104/144) overall versus 72.92% (105/144) for the original. [Run matrix and rubric scores](https://github.com/imayushsawant/Axon/blob/main/eval_fresh_report.md)

## Eval

Measure routing quality with a labeled CSV you supply. Axis labels are optional; treat them as indicative, not audited ground truth.

Set `AXON_JUDGE_PROVIDER=llm` (default) or `jev`. For Jev use a TypeSafe key in
`AXON_JUDGE_API_KEY` and a Jev model in `AXON_JUDGE_MODEL` (defaults to `jev-latest`
when omitted). Run each backend to a separate output CSV; the sidecar metadata records
the selected provider and model. Do not resume one backend's output with another backend.
Earlier local evaluation CSVs and reports capture previous LLM Judge runs; they are not
Jev results and do not establish Jev's accuracy or latency.

1. Copy `eval/prompts.template.csv` and fill `prompt, category, context, expected_tier, human_*`. `context` is `true` if the prompt would include project files, tagged code, or older chat; `false` otherwise. Axis columns may be blank.
2. `cp .env.example .env` and set `AXON_JUDGE_MODEL` / `AXON_JUDGE_API_KEY`. For an OpenAI-compatible host, also set `AXON_JUDGE_BASE_URL` and use that host’s catalog id as-is (Groq: `openai/gpt-oss-120b`). A non-empty `baseURL` sends `gpt-*` / `openai/...` through the compatible adapter instead of api.openai.com.
3. `npm run build` then:

```bash
npm run eval -- --input eval/prompts.csv
```

The harness calls **`dist/` `classify()`**. Rows with `context=true` get prompt-specific `priorMessages` and `codeContext` from `eval/evalContext.ts` (CSV `code_context` / `prior_messages` override when present). Results append to a CSV (resume-safe; `--fresh` overwrites), a sidecar `.meta.json` records Judge model and timestamps, and the report prints:

- Overall tier-match rate (target ≥ 80%)
- Gate-decided vs Judge-decided tier-match
- Per-axis agreement only where `human_*` labels are present **and** the row produced live Judge axes

## Context

```ts
await axon.infer("rewrite this function", {
  priorMessages: [{ role: "user", content: "earlier turn" }],
  codeContext: "function foo() {}",
  metadata: { requestId: "abc" },
});
```

Chosen-tier (and fallback) completion gets **prompt + priorMessages + codeContext**.
`metadata` is sent to the selected Judge but excluded from tier completions.

Pass context as a flat object (above) or as `{ context: { priorMessages, codeContext, metadata } }`.

## Providers (v1)


| Model string                                              | Adapter                                |
| --------------------------------------------------------- | -------------------------------------- |
| `gpt-*`, `o1` / `o3` / `o4`, `chatgpt-*`, or `openai/...` | OpenAI, unless `baseURL` is set        |
| `claude-*` or `anthropic/...`                             | Anthropic                              |
| `gemini-*` or `gemini/...`                                | Gemini                                 |
| anything else, or any of the above with `baseURL`         | OpenAI-compatible (`baseURL` required) |


OpenAI-compatible hosts need `baseURL`. With `baseURL` set, `gpt-*` and `openai/...` use that host (not api.openai.com) and the model string is sent as-is — keep `openai/` if the catalog requires it (`openai/gpt-oss-120b` on Groq). Without `baseURL`, those names use official OpenAI.

```ts
frontier: {
  model: "deepseek-chat",
  apiKey: process.env.DEEPSEEK_API_KEY!,
  baseURL: "https://api.deepseek.com",
}
```

Custom provider plugins are not supported in v1.

## What `infer()` returns



### Success

```ts
{
  response,      // model text
  tier,          // "frontier" | "balanced" | "fast"
  costSaved,     // experimental USD vs fallbackTier
  latencySaved,  // experimental ms vs fallbackTier
  usedFallback: false
}
```



### Degraded (Judge or allocated tier failed, fallback answered)

```ts
{
  response,      // fallback model text
  tier,          // the fallback tier that answered
  costSaved,
  latencySaved,
  usedFallback: true,
  failedStage,   // "judge" | "frontier" | "balanced" | "fast"
  failedReason
}
```



### Stopped (no model answer)

Axon did not produce a completion. Discriminant: `"needsConfirmation" in result`.

This happens when:

- Judge marked the prompt **irreversible** and **Frontier** live-failed (fallback is not used)
- The allocated tier **is** the fallback tier and that call failed
- Fallback was attempted and **also** failed

```ts
{
  needsConfirmation: true,
  allocatedTier,
  failedStage,
  failedReason,  // why the last model call failed
  usedFallback: false,
  response       // developer-facing note, not model output
}
```

The integrating app handles keys, outages, and end-user messaging. Do not show `response` as if it were the model's answer.

`costSaved` / `latencySaved` are **hardcoded experimental per-tier tables**, not live token usage.

## Health

```ts
await axon.health();
// { frontier, balanced, fast, fallback } → "ok" or "failed: invalid key" / "failed: missing baseURL"

await axon.health({ live: true }); // real API calls to the three tiers; costs money
```

Default health checks empty keys and missing `baseURL`, plus failures already seen during `infer()`. The constructor does not ping the network.
