# Calling Jev (and other models) for typed, confidence-scored classification over OpenAI-compatible endpoints

Research for ticket #8. Researched 2026-12-11.

> **Source access caveat.** This session's network policy blocked `typesafe.ai`, `docs.typesafe.ai`,
> `api.typesafe.ai`, `vercel.com` and `ai-gateway.vercel.sh`, so the live TypeSafe docs, OpenAPI URL
> and Vercel docs could not be read directly. Instead, the main sources are **first-party source code**:
> TypeSafe's official Python SDK (its wire models are generated from `https://api.typesafe.ai/openapi.json`),
> TypeSafe's official agent skill and LLM adapter, the Vercel AI SDK repository (provider docs and
> gateway client), `openai/openai-go`, `ggml-org/llama.cpp` and `ollama/ollama`. All were cloned at the
> commits listed under Sources. Facts that come only from web-search snippets of pages I could not open
> are marked **(unverified: snippet)**.

## TL;DR

- **Jev is not a chat model, so it cannot be called through `/chat/completions`.** It answers *typed
  questions* about a `state`: **Noul** (P(true)), **Choice** (one of N options, with a full
  distribution), **Score** (an ordered rubric, giving an expected level and a distribution) and **Box**
  (an image region). Every answer comes back as typed JSON with probabilities, and Choice and Score
  answers also carry a `confidence` statistic.
- **There are two wire protocols for typed decisions, and both take a configurable base URL:**
  1. **TypeSafe System One**, `POST {base}/v1/systemone`. It is TypeSafe-native and has become a
     de-facto standard. Ollama (≥ v0.35, with local decision models), llama.cpp `llama-server`,
     Vercel AI Gateway's TypeSafe-compatible route and others serve it.
  2. **OpenAI Decisions**, `POST {base}/v1/decisions`. OpenAI's own typed-decision API
     (predicate/choice/score, GA in Oct 2026 per press coverage, `gpt-6-luna`). **Vercel AI Gateway
     serves Jev through this OpenAI-shaped endpoint** at `https://ai-gateway.vercel.sh/v1/decisions` with
     `model: "typesafe-ai/jev"` (unverified: snippet of Vercel docs). It is also wrapped by
     **`openai-go` v4 (`client.Decisions.New`)**.
- **To keep every call "OpenAI-compatible with a configurable base URL", use OpenAI Decisions as the
  canonical wire for Jev.** Point it at Vercel AI Gateway, or at OpenAI for `gpt-6-luna`. Use
  chat-completions with strict `json_schema` only for plain LLMs, as a fallback or for comparison.
  Calling TypeSafe *directly* (with the key the user already has) needs the System One shape. The
  thinnest adapter is a ~100-line field-renaming translator (mapping below), or simply a second small
  `net/http` client.
- **Go:** there is no official TypeSafe Go SDK. `github.com/openai/openai-go/v4` (v4.4.0) covers chat
  completions, structured outputs and Decisions, and takes `option.WithBaseURL`. A System One client is
  trivial to write with the standard library. Many unofficial Go clients exist, but none is endorsed.
- **Cost and limits (Jev):** output tokens are free per the OpenAPI schema. Input is about
  **$0.042 per 1M tokens** (third-party pages, consistent across sources). The context limit is **64k
  tokens per request and 32k per question**, or **262k** with the opt-in long-context header (per the
  Vercel AI SDK provider docs). TypeSafe claims 70–500 ms end-to-end latency (unverified: snippet).

## 1. Jev's API surface

### 1.1 Native TypeSafe API (System One)

From the official Python SDK `typesafe-sdk` (constants, endpoint builders and wire models generated
from the OpenAPI spec):

| Item | Value |
|---|---|
| Base URL | `https://api.typesafe.ai`, overridable via `TYPESAFE_BASE_URL` |
| Decide | `POST /v1/systemone` |
| List models | `GET /v1/models`, which returns `{models:[{name, description, release_date}]}` |
| Auth | `Authorization: Bearer $TYPESAFE_API_KEY` |
| Default model | `jev-latest` (alias; the response `model` names the resolved build) |
| Model IDs | `jev-1.13.0`, `jev-1.14.0`, `jev-latest` (stable alias), `jev-preview` (includes previews), per the AI SDK provider docs |
| SDK default timeout | 10 s per HTTP operation |
| SDK retries | 408, 429 and 5xx, honouring `Retry-After` / `retry-after-ms` |
| Images | multipart/form-data, with the JSON body as part `request` plus image parts. PNG/JPEG only, flagged experimental (`TypeSafe-Danger-Zone-Images: true`) |
| Long context | header `TypeSafe-Danger-Zone-Long-Context: true` raises 64k/32k to 262k. Same price, but slower and less accurate |

**Request** (`SystemOneRequest`):

```json
{
  "model": "jev-latest",
  "state": {"description": "ACME COFFEE #123 CARD PURCHASE", "amount": "-4.50", "counterparty": "Acme Coffee"},
  "questions": {
    "category": {
      "type": "choice",
      "instructions": "Which expense category does `description` belong to?",
      "criteria": {"groceries": "Food bought to cook at home", "eating_out": "Cafes, restaurants, takeaway", "transport": null}
    },
    "is_business": {
      "type": "noul",
      "instructions": "This purchase is a business expense.",
      "criteria": {"true": "Bought for the business", "false": "A personal purchase such as a coffee on the weekend"}
    },
    "fit": {"type": "score", "instructions": "How well does any category fit?", "criteria": ["None fits", "Partly fits", "Clearly fits"]}
  }
}
```

- `state` is a string, object or array. `questions` is a map of 1 or more entries keyed by IDs you
  choose. Question IDs are *not* shown to the model, but option names are.
- `instructions` and criteria descriptions may be strings or JSON objects/arrays.
- Limits per the AI SDK provider docs: Choice takes 1–255 options and Score takes 1–10 levels.

**Response** (`SystemOneResponse`):

```json
{
  "model": "jev-1.14.0",
  "answers": {
    "category":    {"type": "choice", "choice": "eating_out", "confidence": 0.86, "probabilities": {"groceries": 0.06, "eating_out": 0.9, "transport": 0.04}},
    "is_business": {"type": "noul", "noul": 0.12},
    "fit":         {"type": "score", "score": 1.9, "confidence": 0.9, "legend": {"0": "None fits", "1": "Partly fits", "2": "Clearly fits"}, "probabilities": {"0": 0.0, "1": 0.1, "2": 0.9}}
  },
  "usage": {"input_tokens": 180, "output_tokens": 12}
}
```

(Values are illustrative. A real recorded Jev response with the same shape is in the adapter repo's
test fixtures.)

**How confidence and probabilities come back**

- **Noul:** `noul` is P(yes/true) in [0,1]. There is no separate confidence.
- **Choice:** `choice` (the argmax), `probabilities` (per option, summing to about 1) and `confidence`.
- **Score:** `score` is the *probability-weighted expected level* (it can be fractional), plus
  `probabilities` per level, `legend` and `confidence`.
- **Box:** edges as fractions, plus a nullable `confidence`.
- Values are **rounded to 2 decimal places**, so distributions may sum to 0.99 or 1.01 (AI SDK provider docs).
- **`confidence` is not the top option's probability.** It measures how concentrated the distribution
  is. TypeSafe's own adapter computes the Choice confidence as `(max(p) − 1/n) / (1 − 1/n)`, and the
  Score confidence as 1 − (mean absolute distance from the mode, normalised by a uniform distribution).
  TypeSafe's skill says outright that *"Confidence is rarely the gate"*. It suggests **0.7 / 0.3**
  thresholds for Noul, with an explicit "unsettled" band in between, and reading the Score
  distribution, not just the mean, because a two-peaked distribution averages toward the middle.
- TypeSafe guidance: Choice always picks *something* and Box always returns a box. Pair either with a
  companion Noul ("does any option fit?"). As of Jev 1.14 this works better than a "none of the above"
  option.

### 1.2 Via Vercel AI Gateway (`typesafe-ai/jev`)

The gateway model catalog in `@ai-sdk/gateway` (v4.0.166) lists decision models
`typesafe-ai/jev`, `typesafe-ai/jev-1.13.0` and `typesafe-ai/jev-1.14.0`, alongside other vendors'
decision models (`openai/gpt-6-luna-decisions`, `google/gemini-decision-1`, Perplexity, Liquid and others).

There are three access paths. The first is confirmed in source; the other two come from
Vercel changelog/doc snippets:

1. **AI SDK** (`experimental_decide({ model: 'typesafe-ai/jev', ... })`). Internally the client POSTs
   to `https://ai-gateway.vercel.sh/v4/ai/decision-model` with header
   `ai-decision-model-specification-version: 4`. This is the AI SDK's private protocol, not a public API.
   In the AI SDK's normalised shape, Noul is renamed `boolean` and its value is `probability`.
   Confidence and legend move to `providerMetadata.typesafe`.
2. **OpenAI-compatible Decisions API**, `POST https://ai-gateway.vercel.sh/v1/decisions`. It
   "accepts OpenAI's Decisions request and response format, so you can … point the OpenAI SDK at the
   gateway's /v1 base URL" (unverified: snippet of `vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions`).
   The older `POST /v1/evaluate` is **deprecated** in favour of `/v1/decisions` (unverified: snippet).
3. **TypeSafe-compatible API**: keep a TypeSafe client and change only the base URL to
   `https://ai-gateway.vercel.sh/typesafe` (unverified: snippet; Vercel changelog around 2026-09-22).

Gateway extras that matter for classification:

- **Conditional decision fallbacks** (in source/docs): retry an uncertain answer on another model, for
  example `{question, confidenceBelow: 0.6}` for Choice/Score or
  `{question, probabilityBetween: [0.4, 0.6]}` for Noul, combined with `any`/`all`/`atLeast`. This is
  documented for the AI SDK under `providerOptions.gateway.models`. The snippet says `/v1/decisions`
  supports the same idea.
- The gateway docs say Jev is **not** reachable through the gateway's OpenAI chat-completions,
  Anthropic-compatible or Cohere-compatible endpoints (unverified: snippet).
- Gateway pricing and markup for Jev were not readable (vercel.com blocked).

### 1.3 Pricing, context, latency, rate limits

| Fact | Value | Confidence |
|---|---|---|
| Output tokens | free ("Output tokens are currently free of charge", from the OpenAPI `Usage` schema) | primary |
| Input price | $0.042 per 1M tokens (one aggregator says $0.04 for 1.14/latest) | third-party, consistent |
| Context | 64k tokens/request (state + all questions), 32k/question (state + one question). 262k with long-context opt-in, same price | AI SDK provider docs, which cite docs.typesafe.ai/models |
| Latency | TypeSafe claims 70–500 ms end-to-end. Independent tests: ~300–400 ms warm, ~1 s after idle gaps | snippets only |
| Rate limits | one source says 1,200 RPM / 250k tok/s; others say none published | unverified |
| Release | `jev-latest` release_date example 2026-09-15; Jev 1.14 around 2026-10-14 | OpenAPI example / snippets |
| Free tier | none advertised | snippet |

For scale: classifying 10,000 bank lines at about 300 input tokens each is about 3M tokens, roughly
$0.13 on direct TypeSafe pricing.

## 2. Can Jev's typed decisions go through OpenAI chat-completions / structured outputs?

**Not natively.** Jev produces no text, and every known gateway rejects it on `/chat/completions`.
OpenRouter reportedly returns 400 "is a decisions model, use /api/alpha/decisions" (unverified,
community docs). There are three ways to stay OpenAI-shaped:

**(a) Use OpenAI's Decisions API shape (recommended "OpenAI-compatible" path).** The wire format,
taken from `openai-go` `decision.go` and the AI SDK OpenAI decision model:

```json
POST {base}/decisions
{
  "model": "typesafe-ai/jev",
  "input": [{"role": "user", "content": [{"type": "input_json", "data": {"description": "ACME COFFEE #123"}}]}],
  "questions": [
    {"type": "predicate", "name": "is_business", "instructions": "This purchase is a business expense."},
    {"type": "choice", "name": "category", "instructions": "Which category?", "choices": [{"value": "eating_out", "description": "Cafes, restaurants"}, {"value": "groceries"}]},
    {"type": "score", "name": "fit", "instructions": "How well does any category fit?", "levels": [{"label": "0", "description": "None fits"}, {"label": "1", "description": "Partly"}, {"label": "2", "description": "Clearly"}]}
  ]
}
→ {"model": "...", "answers": [
    {"type": "predicate", "name": "is_business", "probability": 0.12},
    {"type": "choice", "name": "category", "choice": "eating_out", "confidence": 0.86, "probabilities": [{"value": "eating_out", "probability": 0.9}, ...]},
    {"type": "score", "name": "fit", "score": 1.9, "confidence": 0.9, "probabilities": [{"value": 2, "probability": 0.9}, ...]},
    {"type": "refusal", "name": "..."}],
   "usage": {"input_tokens": ..., "output_tokens": ..., "input_tokens_details": {"cached_tokens": ...}}}
```

`input` may also be a plain string. A Choice `value` may be a string *or a boolean*. OpenAI adds
`prompt_cache_key` and `safety_identifier`. Whether Vercel's Jev route returns `confidence` and the
score legend in this shape could not be verified.

**(b) Thinnest adapter between System One and Decisions** (pure field mapping, no semantics lost
except the Score legend and Box):

| System One | OpenAI Decisions |
|---|---|
| `state` (string/object/array) | `input` (string, or a user message with `input_text`/`input_json`) |
| `questions: {id: {...}}` (map) | `questions: [{name: id, ...}]` (array) |
| `type: "noul"`, `criteria: {true, false}` | `type: "predicate"`. Append the criteria to `instructions` (the AI SDK does `"Criteria for true:\n…"`) |
| `choice.criteria: {label: desc}` | `choices: [{value: label, description: desc}]` |
| `score.criteria: [desc0, desc1, …]` | `levels: [{label: "0", description: desc0}, …]` |
| `answers.{id}.noul` | `answers[name].probability` |
| `probabilities: {label: p}` | `probabilities: [{value, probability}]` |
| `legend` | not returned. Rebuild it from the request |
| `box` | not supported |
| — | `refusal` answer type (map to an error) |

**(c) Emulate with a plain LLM over chat-completions + strict JSON Schema.** TypeSafe publishes
exactly this as `system-one-adapter-python`. It builds a per-request schema
`{"answers": {<id>: …}}` where Noul is a probability in [0,1] or a bool, Choice is a `Literal` of labels
or an object with one probability property per label, and Score is an int index or a per-level
probability object. It sends this as `response_format: {type: "json_schema", json_schema: {name, schema, strict: true}}`
on chat-completions for custom base URLs, and uses the Responses API on api.openai.com. It strips
`title`/`minimum`/`maximum` from the schema for provider compatibility, then validates and normalises
locally with corrective retries. **The probabilities are self-reported by the LLM, not logprobs, and
are not calibrated.** The AI SDK's Anthropic decision adapter likewise returns only a prompted P(true)
for booleans and *no* distributions for Choice/Score.

## 3. Structured output / tool calling across OpenAI-compatible providers

| Provider (OpenAI-compat endpoint) | `response_format: json_schema` | Tools | Logprobs | Typed decision endpoint |
|---|---|---|---|---|
| **OpenAI** `api.openai.com/v1` | yes, strict (chat + Responses) | yes | yes (chat) | **`/v1/decisions`** (gpt-6-luna) |
| **Anthropic** OpenAI-compat (`api.anthropic.com/v1/`) | only `json_schema` with `strict: true`. `json_object`/`text` return 400, and `strict` must be present (snippet of official docs + ogx PR) | yes, but the function `strict` flag is **ignored** (no schema guarantee) | — | none. Native Messages API `output_config.format` gives schema-constrained output, but *only on the native API* (TypeSafe adapter docstring) |
| **OpenRouter** `openrouter.ai/api/v1` | yes on supporting models. Set `provider.require_parameters: true` to avoid silent routing to non-supporting endpoints (snippet of docs) | yes | model-dependent | Jev reportedly at `/api/alpha/decisions` and `/api/v1/systemone` as `typesafe/jev-1.13` (unverified, community) |
| **Ollama** `localhost:11434/v1` | yes (local only, **not Ollama Cloud**) | yes, but **no `tool_choice`** | **not supported** | **`/v1/systemone`** with local decision models (`nimble`, `clef`, …), Ollama ≥ v0.35 |
| **llama.cpp** `llama-server` | yes (grammar-based) | yes | yes | **`/v1/systemone`** with GGUF decision models (e.g. `ggml-org/OpenJev-GGUF`). The docs say probabilities are temperature-scaled and "not guaranteed to be calibrated for your data" |
| **Vercel AI Gateway** `ai-gateway.vercel.sh/v1` | yes (snippet) | yes | — | **`/v1/decisions`** (Jev and others), plus `/typesafe` System One passthrough (snippet) |

Takeaways: strict JSON Schema is the common denominator for LLMs, but semantics differ. The
Anthropic compat layer is the weakest, and Ollama has no logprobs, so logprob-derived confidence is
not portable. For calibrated probabilities you need a native decision endpoint.

## 4. Go client options

- **`github.com/openai/openai-go/v4`** (official, v4.4.0, Go ≥ 1.26 per go.mod, commit 2026-12-10).
  - `option.WithBaseURL(...)` / `OPENAI_BASE_URL`. This covers chat completions with
    `ResponseFormatJSONSchema`, Responses, tools, and **`client.Decisions.New(ctx, openai.DecisionNewParams{...})`**,
    which posts to `{base}/decisions` and returns typed `DecisionAnswerUnion` (`AsPredicate/AsChoice/AsScore/AsRefusal`).
  - **Gotcha 1:** v4 **refuses authenticated plain-HTTP requests to remote hosts**. Only `localhost` and
    loopback IPs are allowed, and only with `option.WithUnsafeAllowHTTP()`. An Ollama/llama.cpp box on
    another tailnet node over `http://100.x.y.z` will error, so it needs HTTPS (e.g. a Tailscale cert)
    or loopback. Loopback requests also bypass custom transports and proxies.
  - **Gotcha 2:** the Decisions types took a **breaking change in a minor release** (instructions became
    a union). Pin the exact version.
- **TypeSafe System One in Go:** there is no official SDK (the official repos are Python and
  TypeScript only). The API is one JSON POST, so a ~100–150-line `net/http` client with typed structs
  mirroring `SystemOneRequest`/`SystemOneResponse`, Bearer auth, a 10 s timeout and retry on
  408/429/5xx with `Retry-After` matches the official SDK's behaviour. The same client works against
  TypeSafe, Vercel `/typesafe`, Ollama and llama.cpp just by changing the base URL. Unofficial Go clients
  exist (e.g. `mattn/go-jev`, `kataras/jev`, `stefafafan/jev`, `zhirschtritt/typesafe-go`), but none is
  endorsed by TypeSafe. Evaluate them before adopting one, or write your own.
- Alternative: LiteLLM or another gateway as a sidecar to normalise everything. This adds a process,
  which goes against the single-binary self-hosted design.

## Implications for the design

1. **Model the classifier as typed questions, not prompts.** Define an internal Go interface roughly
   like `Decide(ctx, state any, questions map[string]Question) (map[string]Answer, Usage, error)`, with
   `Noul | Choice | Score`, and keep answers as full distributions. That is the common subset of System
   One, OpenAI Decisions and LLM emulation.
2. **Adopt two wire adapters behind it, both base-URL-configurable:**
   - `systemone` (native TypeSafe with the user's existing key; also local Ollama/llama.cpp decision
     models for fully offline classification, which suits a privacy-sensitive finance app);
   - `openai-decisions` via `openai-go` (Vercel AI Gateway `typesafe-ai/jev`, OpenAI `gpt-6-luna`);
   - optionally an `llm-jsonschema` fallback via chat-completions + strict schema (any LLM; probabilities
     uncalibrated, so tag the source).
   If the ticket's "every call OpenAI-compatible" constraint is strict, `openai-decisions` via Vercel
   is the only fully OpenAI-shaped way to reach Jev, at the cost of routing data through Vercel.
3. **Store the provenance of every suggestion:** model ID as returned (the resolved build, not the
   alias), adapter, raw probabilities, confidence and the question version. Probabilities from
   different providers are **not comparable**, so thresholds must be per model.
4. **Decision logic belongs in code.** Ask atomic questions (category Choice + "does any category
   fit?" Noul + "is this a transfer between own accounts?" Noul), then map them to auto-post / suggest /
   ask-the-user with thresholds (start at 0.7/0.3 for Noul, read Choice probabilities directly), not the
   `confidence` field alone.
5. **Batch per transaction:** all questions about one bank line go in one request, because state is
   paid for once and questions run in parallel. Keep categories ≤ 255 options (Choice limit). For larger
   charts of accounts, use a hierarchical/beam approach (TypeSafe has a hierarchical classification
   cookbook) or pre-filter candidates in code.
6. **Budget:** costs are negligible at personal scale (well under $1/month at Jev input prices). Latency
   of about 0.3–1 s per call means bulk import should run concurrently with a bounded worker pool.
7. **Privacy:** sending transaction descriptions to TypeSafe or Vercel shares financial data with a
   third party. Make the provider configurable and allow a local-only mode (Ollama/llama.cpp
   `/v1/systemone`).
8. **Failure handling:** treat API errors as errors, never as "no" (TypeSafe guidance). Handle
   `refusal` answers on the Decisions wire. Honour `Retry-After`.

## Open questions / unknowns

- Through which channel does the user's existing Jev access run: a TypeSafe API key, Vercel AI
  Gateway, or OpenRouter? This decides the default adapter.
- Exact field-level schema of Vercel's `/v1/decisions` for `typesafe-ai/jev`: whether `confidence` and
  the score legend are returned, and Vercel's price and markup for Jev. vercel.com was blocked, so this
  needs a live probe.
- Official TypeSafe rate limits and the authoritative context and pricing tables (docs.typesafe.ai/models
  was blocked). Third-party numbers conflict.
- Whether TypeSafe itself will offer an OpenAI-Decisions-shaped endpoint (nothing found).
- Calibration quality of Jev versus local decision models on *bank-transaction* text. This needs a
  labelled sample and a small eval (see the hierarchical/consistency cookbooks).
- OpenRouter's Jev endpoints are from community write-ups only.
- `openai-go` v4 requires Go 1.26. Check that against the project's Go toolchain choice.

## Sources

Primary (source code / first-party docs, cloned 2026-12-11):

- TypeSafe agent skill: https://github.com/typesafe-ai/skills, `skills/typesafe-ai/SKILL.md` @ 302eea662c (2026-10-23)
- TypeSafe Python SDK: https://github.com/typesafe-ai/typesafe-sdk-python @ 023fdc925d (2026-11-25): `src/typesafe_sdk/constants.py`, `_core/constants.py`, `_core/endpoints.py`, `_core/retry.py`, `_schemas/models.py` (generated from https://api.typesafe.ai/openapi.json)
- TypeSafe System One adapter (LLM emulation, recorded live Jev response): https://github.com/typesafe-ai/system-one-adapter-python @ e1d4cc9382 (2026-09-22): `README.md`, `_schema.py`, `_utils/confidence_metrics.py`, `providers/openai.py`, `providers/anthropic.py`, `tests/expected_responses/test_live_typesafe_response_matches_reference_shape.json`
- Vercel AI SDK: https://github.com/vercel/ai @ 79c87ff726 (2026-12-11): `content/providers/01-ai-sdk-providers/105-typesafe-ai.mdx`, `00-ai-gateway.mdx`, `03-openai.mdx`, `content/docs/03-ai-sdk-core/32-decisions.mdx`, `packages/gateway/src/gateway-decision-model.ts`, `gateway-model-catalog.ts`, `packages/openai/src/openai-decision-model.ts`
- openai-go: https://github.com/openai/openai-go @ 915613b2c0 (2026-12-10, v4.4.0): `decision.go`, `decision_test.go`, `README.md` (base URL, HTTP restrictions), `CHANGELOG.md`
- llama.cpp server: https://github.com/ggml-org/llama.cpp @ e43fe3ba5c (2026-12-11): `tools/server/README.md` §"POST /v1/systemone"
- Ollama: https://github.com/ollama/ollama @ 41f5fe100f (2026-12-10): `server/routes.go`, `docs/capabilities/decision.mdx`, `docs/api/openai-compatibility.mdx`, `docs/capabilities/structured-outputs.mdx`

Not reachable from this session (blocked); cited only via search snippets:

- TypeSafe docs index: https://docs.typesafe.ai/llms.txt ; models: https://docs.typesafe.ai/go/models.md ; OpenAPI: https://api.typesafe.ai/openapi.json
- Vercel: https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions ; https://vercel.com/docs/ai-gateway/modalities/decision ; https://vercel.com/docs/ai-gateway/modalities/evaluation ; https://vercel.com/changelog/ai-gateway-now-supports-typesafe-clients-and-an-http-api-for-jev ; https://vercel.com/changelog/openai-decisions-api-now-available-on-ai-gateway
- OpenAI Decisions announcement: https://openai.com/index/decisions-api/ ; guide: https://developers.openai.com/api/docs/guides/decisions
- Anthropic OpenAI SDK compatibility: https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk ; strict-required report: https://github.com/ogx-ai/ogx/pull/6113
- OpenRouter structured outputs: https://openrouter.ai/docs/guides/features/structured-outputs
- Ollama structured outputs: https://docs.ollama.com/capabilities/structured-outputs

Third-party (pricing/latency/OpenRouter-Jev; lower trust):

- Pricing: https://www.eesel.ai/blog/typesafe-jev-pricing ; https://openrouter.ai/models/typesafe/jev-1.13
- Latency: https://www.datacamp.com/blog/system-one-models-jev ; https://www.eesel.ai/blog/en/jev-ultrafast.md
- OpenRouter Jev endpoints: https://github.com/Justmalhar/awesome-jev-apps/blob/main/docs/openrouter-decisions-api.md
