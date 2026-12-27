# <span style="color:hsl(224,80%,58%)">LLM Gateway</span>

<img src="image/spring-logo.png" alt="logo" width="80"/>

A production-ready, reactive Spring Boot platform split into independently runnable Maven modules —
**`llm-gateway-core`** (a single unified API for multiple LLM providers: OpenAI, HuggingFace, Cohere,
Anthropic Claude, Ollama — with routing, failover, multi-turn chat memory, prompt safety, guardrails,
caching, Keycloak/OAuth2 authentication, and full observability) and **`llm-openrouter`** (a thin
reactive chat service backed by [OpenRouter](https://openrouter.ai), OpenRouter's own vendor-prefixed
model catalog).

---


<a id="table-of-contents"></a>
## <span style="color:hsl(2,80%,58%)"><a name="h-00-table-of-contents"><img src="images/icons/heading/README/00-table-of-contents.svg" height="36" align="middle" alt="Table of Contents"></a></span>

1. 🏗️ [Architecture Overview](#architecture-overview)
2. 🚪 [Gateway Architecture Deep Dive](#gateway-architecture-deep-dive)
3. 🏗️ [Design Patterns (GoF)](#design-patterns-gof)
4. 🧰 [Tech Stack](#tech-stack)
5. 🔹 [Features](#features)
6. 🔹 [Prerequisites](#prerequisites)
7. 🚀 [Quick Start](#quick-start)
8. 🐳 [Docker Compose](#docker-compose)
9. 📚 [Configuration Reference](#configuration-reference)
10. 📈 [Observability](#observability)
11. 🔐 [Security — Keycloak / OAuth2 Authentication](#security--keycloak--oauth2-authentication)
12. 📚 [API Documentation](#api-documentation)
13. 🤖 [Prompt Template System](#prompt-template-system)
14. 🔹 [Guardrail Chain](#guardrail-chain)
15. 🔹 [Guardrails Service (LangServe sidecar)](#guardrails-service-langserve-sidecar)
16. 🚩 [Feature Flags](#feature-flags)
17. 🏗️ [Project Structure](#project-structure)
18. 🤝 [Insomnia Collection](#insomnia-collection)
19. 🤖 [Provider API Details](#provider-api-details)
20. 🤖 [llm-openrouter Module](#llm-openrouter-module)
21. 🔨 [Building](#building)
22. 🧰 [Technology Deep Dive](#technology-deep-dive)
23. 📋 [Changelog & Runtime Migration Notes](#changelog--runtime-migration-notes)

---

<a id="architecture-overview"></a>
## <span style="color:hsl(139,80%,58%)">1. 🏗️ <a name="h-01-architecture-overview"><img src="images/icons/heading/README/01-architecture-overview.svg" height="36" align="middle" alt="Architecture Overview"></a></span>

The job of an LLM gateway in one picture — authenticate the caller, rate-limit, route to one of several
model back ends (with load balancing / failover), and meter usage and cost on the way; `llm-gateway-core`
implements each of these boxes, with the provider services in place of the model deployments:

<p align="center">
  <img src="image/llm-gateway-concept.png" alt="Conceptual LLM gateway: an application calls through federated authentication, a rate limiter, a router and a load balancer, with monitoring, usage and cost tracking, to model deployments in several locations and on premises" width="760"/>
</p>

<p align="center"><sub>Diagram: <a href="https://learn.microsoft.com/azure/architecture/ai-ml/guide/azure-openai-gateway-guide">Azure Architecture Center — Access Azure OpenAI and other language models through a gateway</a>, CC BY 4.0.</sub></p>

```
Client
  │   Authorization: Bearer <jwt> (when auth enabled)
  ▼
┌─────────────────────────────────────────────────────────────────┐
│  Spring Security WebFlux — OAuth2 Resource Server                │
│  ReactiveJwtDecoder ──► Keycloak realm "llm-gateway" (JWKS)      │
│                                                                 │
│  LLM Gateway  (Spring WebFlux · Spring Cloud Gateway)           │
│                                                                 │
│  HTTP Request                                                   │
│      │                                                          │
│      ▼                                                          │
│  LlmHandler  ──► LlmGatewayFacade                              │
│  • X-Request-ID propagation                                     │
│  • Prompt validation (blank / length)                           │
│  • Per-request timeout                                          │
│                      │                                          │
│                      ├─ 1. Inbound Guardrail Chain              │
│                      │    (Chain of Responsibility)             │
│                      │    ① prompt-sanitization (injection)     │
│                      │    ② sensitive-data-redaction (PII)      │
│                      │    ③ remote-guardrails ──► Guardrails    │
│                      │    POST /guardrails/invoke   Service     │
│                      │    (LangServe sidecar, port 8000)        │
│                      ├─ 2. Redis Cache Lookup                   │
│                      ├─ 3. OTEL Observation Span                │
│                      ├─ 4. Delegate → LlmServiceProvider        │
│                      │        │                                 │
│                      │        ▼                                 │
│                      │   Spring AI ChatClient                   │
│                      │   ┌──────────────────────────────────┐  │
│                      │   │  8-Step Guardrail Chain           │  │
│                      │   │  ① ToxicityFilterAdvisor          │  │
│                      │   │  ② PiiRedactionAdvisor            │  │
│                      │   │  ③ TopicFilterAdvisor             │  │
│                      │   │  ④ MetricsAdvisor                 │  │
│                      │   │  ⑤ ChatMemoryAdvisor (Redis)      │  │
│                      │   │  ⑥ SimpleLoggerAdvisor            │  │
│                      │   │  ⑦ ResponseFormatAdvisor          │  │
│                      │   │  ⑧ HallucinationMonitorAdvisor    │  │
│                      │   └──────────────────────────────────┘  │
│                      │                                          │
│                      ├─ 5. Attach Trace/Span IDs               │
│                      └─ 6. Redis Cache Store                    │
│                                                                 │
│  Side channels:                                                 │
│    Guardrails  ──  LangServe sidecar (validate prompts/answers)  │
│    PostgreSQL  ──  API key registry (Flyway managed)            │
│    Redis       ──  Prompt cache + Chat memory                   │
│    Prometheus  ──  Metrics scraping                             │
│    OTLP        ──  Distributed traces → Grafana Tempo           │
└─────────────────────────────────────────────────────────────────┘
```

---

<a id="gateway-architecture-deep-dive"></a>
## <span style="color:hsl(277,80%,58%)">2. 🚪 <a name="h-02-gateway-architecture-deep-dive"><img src="images/icons/heading/README/02-gateway-architecture-deep-dive.svg" height="36" align="middle" alt="Gateway Architecture Deep Dive"></a></span>

This section is a from-first-principles walkthrough of what this repository actually *is* —
an **LLM gateway** (sometimes called an "AI proxy" or "LLM control plane") — and how its four
most consequential subsystems (the guardrail chain, the two-tier prompt cache, the
provider-agnostic sensitive-data redactor, and the metrics service) are actually implemented, not
just configured. Everything below is grounded directly in `llm-gateway-core`'s source under
`cache/`, `guardrail/`, `security/`, and `observability/` — file and class names are given so you
can jump straight to the code.

### <span style="color:hsl(54,80%,50%)">What is an LLM gateway, and why not call OpenAI/Anthropic directly?</span>

An **LLM gateway** is a thin service that every LLM call in an organisation is routed through,
instead of application code calling `api.openai.com` or `api.anthropic.com` directly. It exists
because once you have more than one team, more than one LLM-backed feature, or any compliance
obligation at all, letting each caller hold its own provider API key and hand-roll its own
error handling, PII scrubbing, and cost tracking stops scaling almost immediately. Concretely,
this repo centralises five concerns that would otherwise be duplicated (or, worse, silently
skipped) in every service that wants to call an LLM:

1. **Centralised guardrails.** Prompt-injection detection, PII/secret redaction, and toxicity
   filtering are enforced once, in `LlmGatewayFacade`, for *every* caller and *every* provider —
   including the custom REST providers (Google, Cohere, HuggingFace) that don't go through Spring
   AI's `ChatClient` at all. An application team cannot forget to sanitise a prompt if the gateway
   sanitises it for them before the provider is ever invoked.
2. **Caching.** `PromptCacheService` and `SemanticPromptCache` (below) mean that two callers asking
   the same — or a near-identical — question never pay for the LLM call twice. This is pure
   savings that's invisible to the caller.
3. **Cost and usage metrics.** `LlmMetricsService` (below) turns every request into Prometheus
   time series — tokens, latency, rejections, cache hits — per provider and per model, without any
   instrumentation in the caller.
4. **Multi-provider routing and failover.** One request shape (`LlmRequest`) maps to six different
   upstream APIs (OpenAI, Anthropic, Ollama, Google, Cohere, HuggingFace) plus OpenRouter's own
   vendor-prefixed catalogue in the sibling `llm-openrouter` module. Swapping or adding a provider,
   or failing over from one to another mid-outage, is a configuration and `LlmServiceProvider`
   bean change — callers never see it.
5. **A single point of auth, audit, and rate limiting.** Keycloak-issued JWTs, the `request_log`
   audit table, and the Resilience4j rate limiter all live in one place instead of being
   re-implemented (or forgotten) per caller.

The trade-off a gateway makes deliberately: it adds one hop of latency and a stateful piece of
infrastructure (Redis, Postgres) to what could otherwise be a stateless SDK call. This repo's bet
is that the centralised guardrails, caching, and observability are worth that hop — and the code
in `cache/`, `guardrail/`, and `observability/` below is what actually pays for that bet.

### <span style="color:hsl(192,80%,58%)">Component diagram</span>

<img src="images/diagrams/readme-01-component-diagram.jpg" width="1000" alt="Component diagram">

### <span style="color:hsl(329,80%,58%)">Sequence diagram — one representative `/query` request</span>

The diagram below traces a single `POST /llm/v1/query` call end-to-end, showing the guardrail
chain's fixed execution order (100 → 200 → 300) and the two places the request can short-circuit:
a guardrail rejection, or a cache hit that skips the upstream provider entirely.

<img src="images/diagrams/readme-02-sequence-diagram-one-representative-query.jpg" width="1000" alt="Sequence diagram — one representative /query request">

### <span style="color:hsl(107,80%,58%)">Two-tier prompt cache: exact-match + semantic similarity</span>

`cache/PromptCacheService.java` and `cache/SemanticPromptCache.java` implement a deliberately
layered cache, because "same prompt" and "same *meaning*" are different problems with different
cost/risk trade-offs.

**Tier 1 — exact-match cache (`PromptCacheService`, always on by default).**
The cache key is not just a hash of the prompt string; it is a SHA-256 hash of everything that
can change the model's answer for the *same* nominal prompt:

```
llm:cache:{provider}:{effectiveModel}:{SHA-256(prompt|systemPrompt|assistantMessage|templateVars)}
```

(see `PromptCacheService.buildKey`). This matters in practice: two callers who send the same
`prompt` but a different `system_prompt`, a different assistant-prefill, or different
`template_vars` are — correctly — treated as different requests and never collide on the same
cache entry. A hit returns the previously stored `LlmResponse` verbatim (`cache_hit: true` in the
response body) and the upstream provider is never called. A miss falls through to Tier 2. Reads
and writes are both wrapped in try/catch that swallow *any* Redis error and log a warning — a
Redis outage degrades the gateway to "always call the provider," it never breaks a request.
Successful writes have a configurable TTL (`LLM_CACHE_TTL_MINUTES`, default 60); responses that
carry an `error` are explicitly never cached (`if (response.getError() != null) return;`).

**Tier 2 — semantic similarity cache (`SemanticPromptCache`, opt-in via
`LLM_CACHE_SEMANTIC_ENABLED`, default `false`).** This is what makes "summarize this report" and
"please summarize this report" both resolve to the same cached answer, which byte-exact hashing
by definition cannot do. On an exact-cache miss, `PromptCacheService.semanticLookup` asks
`SemanticPromptCache.findSimilarKey` for the exact-cache key of the most similar previously seen
prompt, scoped to the same `provider:model`:

1. The incoming prompt is embedded via Spring AI's `EmbeddingModel` (injected as an
   `ObjectProvider`, so the cache degrades gracefully — returns empty — if no embedding model bean
   is configured at all).
2. The candidate index — every previously embedded prompt for this `provider:model` pair — is
   loaded from a single Redis hash (`llm:cache:sem:{provider}:{model}:vec`, entry = exact-cache
   key → JSON-encoded `float[]`) and scanned **linearly in memory**, computing cosine similarity
   (`SemanticPromptCache.cosine`) against the query vector.
3. The best match is returned only if its similarity is `>= similarity-threshold`
   (`LLM_CACHE_SEMANTIC_THRESHOLD`, default `0.95` — deliberately conservative, since a false
   "similar enough" match silently returns the wrong answer). Anything below threshold is treated
   as a true miss.
4. On a genuine miss, once the provider responds, `PromptCacheService.put` also calls
   `SemanticPromptCache.register`, which embeds the prompt, stores the vector in the hash, and
   records the insertion time in a companion Redis sorted set
   (`llm:cache:sem:{provider}:{model}:lru`) keyed by the same exact-cache key. Once the sorted set
   exceeds `LLM_CACHE_SEMANTIC_MAX_ENTRIES` (default 256) entries, the *oldest* entries (lowest
   score in the zset, i.e. earliest insertion) are evicted from both the hash and the zset — an
   LRU-by-insertion-order policy that bounds both Redis memory and the cost of the per-lookup
   linear scan. Both structures also carry a TTL (`LLM_CACHE_SEMANTIC_INDEX_TTL_MINUTES`, default
   120) independent of the underlying response's own TTL; `removeStale` prunes an index entry
   whose underlying cached value has already expired, so a semantic "hit" against a key with no
   backing value is treated as a miss rather than returned as `null`.

Every method in `SemanticPromptCache` catches and swallows its own exceptions and logs at `WARN`
or `DEBUG` — by design, semantic caching is a **best-effort latency/cost optimisation**, and a bug
or outage in the embedding path must never be allowed to fail a request that would otherwise have
succeeded. The cost/benefit is explicit in the class Javadoc: it's off by default because *every
exact-cache miss now costs one embedding API call* — you're trading a guaranteed small embedding
cost against a probabilistic chance of avoiding a much larger completion cost.

### <span style="color:hsl(244,80%,58%)">The guardrail chain: Chain of Responsibility, precisely</span>

The **Level 1 gateway guardrail chain** (as distinct from the Level 2 Spring AI advisor chain,
which only runs for the three `ChatClient`-backed providers) is a textbook GoF *Chain of
Responsibility*, implemented in `guardrail/chain/`:

<ul>

- **`GuardrailStep`** — the handler interface. It extends `Ordered`; `getOrder()` determines
  position, and three numeric bands are reserved by convention (100/200/300, with gaps
  deliberately left for future steps to slot in between without renumbering everything else).
- **`GuardrailContext`** — the mutable request-in-flight object threaded through every step. It
  wraps the live `LlmRequest`, exposes `getPrompt()`/`updatePrompt(String)` so a step can rewrite
  the prompt in place, tracks whether *any* step has modified it (`promptModified`, which flows
  into `LlmResponse.sanitized`), and accumulates human-readable `warnings`.
- **`GuardrailChain`** — the invoker. Spring injects `List<GuardrailStep>` already sorted by
  `Ordered` (no manual sorting code needed), logs the resolved chain once at `@PostConstruct` time
  so you can see exactly which steps are active in the boot log, and then simply iterates the list
  calling `step.apply(context)`. Any step is free to throw `PromptValidationException` to stop the
  whole chain; `GuardrailChain` catches it, publishes a `GuardrailViolationEvent` (GoF *Observer* —
  decoupling "something got rejected" from "audit-log it" / "alert on it"), and re-throws so the
  facade maps it to an HTTP 400.

</ul>

The three steps that make up the chain today:

<img src="images/tables/README/the-three-steps-that-make-up-the-chain-today.webp" width="1001" alt="Table: The three steps that make up the chain today (100, 200, 300)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: The three steps that make up the chain today -->
| Order   | Step (class)                                                                  | What it actually checks                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Outcome                                                                                                                                                                                                                                                                                                       |
|---------|-------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **100** | `PromptSanitizationStep` → delegates to `security/PromptSanitizer`            | Three checks in sequence: (1) blank/length — reject over `LLM_MAX_PROMPT_LENGTH` (10,000 chars default); (2) **hard-block regex patterns** for prompt injection — instruction-override ("ignore all previous instructions"), role-hijacking ("you are now an evil/unrestricted AI"), jailbreak keywords ("DAN mode", "developer mode", "do anything now"), restriction-bypass phrasing, delimiter injection (`### SYSTEM ###`, `[[SYSTEM]]`), and system-prompt exfiltration attempts ("reveal your system prompt") — all externalised in `GuardrailPatternProperties.injection`; (3) **strip patterns** that are silently removed rather than rejected — `<script>` tags, any HTML tag, control characters, Unicode bidi-override characters, and 200+ repeated-character floods — followed by whitespace/line-ending normalisation | Hard-block match with `block-on-violation=true` (default) → **HTTP 400**, chain stops. Strip/normalise matches → prompt rewritten, request continues with `sanitized=true`                                                                                                                                    |
| **200** | `SensitiveDataRedactionStep` → delegates to `security/SensitiveDataRedactor`  | Scans the (already sanitized) prompt for PII and secrets — see the dedicated section below                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Never rejects — always rewrites the prompt in place, replacing detected spans with typed placeholders, and records a `llm.sensitive.data.redactions.total{provider,direction=inbound,type}` metric per category found                                                                                         |
| **300** | `RemoteGuardrailStep` → delegates to `guardrail/remote/RemoteGuardrailClient` | Calls the LangServe sidecar (`POST /guardrails/invoke`) with the fully-sanitized-and-redacted prompt for its heavier checks: prompt-injection/jailbreak heuristics, toxicity, PII, blocked-topics policy, and an optional LangChain LLM-as-judge — the checks that are too expensive or too Python-ecosystem-specific to run in-process                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Sidecar `passed:false` → **HTTP 400** with the sidecar's own `violations`. Sidecar down/timeout/circuit-open → fail-open (default, continue without remote validation) or fail-closed (`LLM_EXTERNAL_GUARDRAILS_FAIL_OPEN=false`, reject) — a `sanitized_text` in a passing response also rewrites the prompt |

</details>

Two properties of this design are worth calling out explicitly because they're easy to miss on a
first read of the code:

<ul>

- **Steps run in a strict, fixed order, and each sees the *output* of the previous one** — step
  200 redacts PII from the prompt that step 100 already sanitized, and step 300 sends the sidecar
  the prompt with both the injection-sanitization *and* the PII redaction already applied. A raw,
  un-redacted prompt is never sent over the wire to the sidecar, and never reaches step 300's
  logs.
- **Adding a new guardrail is a zero-diff-to-existing-code operation** — implement `GuardrailStep`,
  annotate it `@Component`, pick an order number, and Spring's list injection wires it into the
  chain automatically. This is the entire point of the Chain of Responsibility pattern here: the
  facade that invokes `GuardrailChain.apply(context)` never changes as guardrails are added,
  removed, or reordered.

</ul>

### <span style="color:hsl(22,80%,58%)">Sensitive-data redaction: what `SensitiveDataRedactor` actually catches</span>

`security/SensitiveDataRedactor.java` is the single source of truth for PII/secret detection
across the *entire* gateway — it's invoked both by chain step 200 (covering every provider,
including the three custom REST providers that bypass Spring AI entirely) and, for defence in
depth, by `PiiRedactionAdvisor` in the Spring AI advisor chain for the `ChatClient` providers.

Internally it holds an **ordered** `LinkedHashMap<String placeholder, Pattern regex>`, built once
at construction from `GuardrailPatternProperties.sensitiveData` — insertion order is preserved
deliberately, because more specific patterns (e.g. a PEM private key block) must be matched and
replaced *before* a more general one could partially match inside it. `redact(text)` runs every
pattern against the text in that order, replacing all matches with the type's placeholder
(`"api-key"` → `[API_KEY]`, via `toPlaceholder`), and returns a `Result(redacted, text, types)`
record — `redact()` never mutates in place and never throws; blank/null input is returned
unchanged. A separate `detect(text)` method exists for **non-blocking leak monitoring** — it
reports which categories *would* match without altering the text, used to scan LLM responses for
accidental PII leakage without redacting a response the caller is entitled to see verbatim.

The fail-safe default catalogue, shipped in code so protection is never silently disabled by a
missing config block (`GuardrailPatternProperties.defaultSensitiveData()`), covers, in match
order:

<img src="images/tables/README/sensitive-data-redaction-what-sensitivedataredacto.webp" width="700" alt="Table: Sensitive-data redaction: what SensitiveDataRedactor actually catches ([PRIVATE_KEY], [API_KEY], [AWS_KEY], [BEARER_TOKEN], [EMAIL], [CREDIT_CARD], [SSN], [IBAN], [IP_ADDRESS], [PHONE], [PASSPORT])">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Sensitive-data redaction: what SensitiveDataRedactor actually catches -->
| Placeholder      | Category | Detects                                                                                                     |
|------------------|----------|-------------------------------------------------------------------------------------------------------------|
| `[PRIVATE_KEY]`  | Secret   | PEM-encoded RSA/EC/OpenSSH/PGP private key blocks (`-----BEGIN ... PRIVATE KEY-----` … `-----END ...-----`) |
| `[API_KEY]`      | Secret   | `sk-`, `sk-ant-`, `sk-proj-`, `rk-`, `pk-` prefixed API keys (OpenAI/Anthropic-style)                       |
| `[AWS_KEY]`      | Secret   | AWS access key IDs (`AKIA…`/`ASIA…`)                                                                        |
| `[BEARER_TOKEN]` | Secret   | `Bearer <token>` HTTP authorization headers embedded in text                                                |
| `[EMAIL]`        | PII      | E-mail addresses                                                                                            |
| `[CREDIT_CARD]`  | PII      | Visa/Mastercard/Amex/Discover card number patterns                                                          |
| `[SSN]`          | PII      | US Social Security Numbers (`###-##-####`)                                                                  |
| `[IBAN]`         | PII      | International Bank Account Numbers                                                                          |
| `[IP_ADDRESS]`   | PII      | IPv4 addresses                                                                                              |
| `[PHONE]`        | PII      | Phone numbers (with or without country code / formatting)                                                   |
| `[PASSPORT]`     | PII      | Passport-number-shaped alphanumeric strings                                                                 |

</details>

This whole catalogue is overridable purely in YAML under `llm.guardrails.patterns.sensitive-data`
(a `type-name -> regex` map) with no recompilation — a value you set **replaces** the default for
that category rather than merging with it, and an invalid regex is logged and skipped at startup
rather than crashing the app (`Pattern.compile` failures are caught per-entry in the
`SensitiveDataRedactor` constructor).

Operationally, this redactor is what makes the "sensitive-data guard (all providers)" claim in the
[Features](#features) list true: because it is invoked from the facade rather than from inside the
Spring AI advisor chain, it applies uniformly whether the request goes to OpenAI via `ChatClient`
or to Cohere via a hand-rolled `RestClient` call — there is exactly one place PII/secret detection
lives, not six.

### <span style="color:hsl(159,80%,58%)">What `LlmMetricsService` tracks, and why it matters operationally</span>

`observability/LlmMetricsService.java` is the gateway's single Micrometer integration point —
every other component that wants to emit a metric calls into this service rather than touching
`MeterRegistry` directly, which keeps metric names and tag keys consistent across the codebase.
Two design choices are worth calling out:

<ul>

- **Pre-registration at startup.** `@PostConstruct preRegister()` eagerly creates the
  `llm.requests.total` counter (for every combination of a known provider and `cache_hit` in
  `{true, false}`) and the `llm.request.latency.seconds` histogram timer for every known provider
  (`openai, anthropic, ollama, google, huggingface, cohere, failover, auto-failover`), caching them
  in `ConcurrentHashMap`s. `recordRequest`/`recordLatency` then do a map lookup instead of asking
  the registry to build-or-fetch a meter on every request — this matters on the hot path of a
  gateway that may be handling thousands of requests per second, and it also means Grafana/
  Prometheus see a steady set of time series from process start rather than series that only
  appear the first time a given provider is actually called.
- **One method per operationally meaningful event**, not a generic `emit(name, tags)` API — this
  makes it easy to grep the codebase for exactly where a given signal is produced. The catalogue:

</ul>

<img src="images/tables/README/what-llmmetricsservice-tracks-and-why-it-matters-o.webp" width="860" alt="Table: What LlmMetricsService tracks, and why it matters operationally (recordRequest(provider, cacheHit), recordProviderCall(provider, model, outcome), recordTokenUsage(provider, model, prompt, completion, total), …)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: What LlmMetricsService tracks, and why it matters operationally -->
| Method                                                                | Metric                                                                                                      | Why it exists operationally                                                                                                                                                                                             |
|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `recordRequest(provider, cacheHit)`                                   | `llm_requests_total{provider,cache_hit}`                                                                    | The denominator for cache-hit-rate dashboards — `cache_hit="true"` vs `"false"` volume directly shows how much LLM spend the cache is deflecting                                                                        |
| `recordProviderCall(provider, model, outcome)`                        | `llm_provider_calls_total{provider,model,outcome}`                                                          | Success/error call volume broken down **per model**, not just per provider — catches a specific model degrading (e.g. `gpt-4o` erroring while `gpt-4o-mini` is fine) that a provider-only view would hide               |
| `recordTokenUsage(provider, model, prompt, completion, total)`        | `llm_tokens_total{provider,model,type}`                                                                     | Raw input for cost attribution and capacity planning — feeds `TokenCostService`'s `X-LLM-Cost-USD` header and the `llm_cost_usd_total` counter                                                                          |
| `recordLatency(provider, latencyMs)`                                  | `llm_request_latency_seconds{provider}` (percentile histogram)                                              | p50/p95/p99 per provider — the number you page on when "the gateway feels slow" turns out to be one upstream provider having a bad day                                                                                  |
| `recordPromptLength(provider, length)`                                | `llm_prompt_length_chars{provider}`                                                                         | A distribution summary — sudden shifts can indicate a caller bug (e.g. accidentally concatenating history into every prompt) or an attempted abuse pattern                                                              |
| `recordCacheHit(provider)`                                            | delegates to `recordRequest(provider, true)`                                                                | Convenience wrapper used at the cache-hit call site                                                                                                                                                                     |
| `recordError(provider, errorType)`                                    | `llm_requests_errors_total{provider,error_type}`                                                            | Typed error counts — distinguishes, e.g., provider timeouts from malformed responses                                                                                                                                    |
| `recordSensitiveDataRedaction(provider, direction, types)`            | `llm_sensitive_data_redactions_total{provider,direction,type}`                                              | Per-category redaction volume, both `inbound` (prompt) and `outbound` (response) — a compliance-relevant signal: it proves the guard is actually firing, and on what, without ever logging the sensitive value itself   |
| `recordRejectedRequest(provider, reason)`                             | `llm_requests_rejected_total{provider,reason}`                                                              | Broken down by rejection *reason* (`INJECTION_DETECTED`, `TOXIC_CONTENT`, `EXTERNAL_GUARDRAIL`, ...) — the primary signal for "is someone probing our guardrails," and which guardrail is actually catching the traffic |
| `recordProviderError` / `recordFailover` / `recordGuardrailRejection` | `llm_provider_error_total`, `llm_provider_failover_total{from,to}`, `llm_guardrail_rejection_total{reason}` | Finer-grained variants used by the failover path and generic guardrail bookkeeping                                                                                                                                      |

</details>

Taken together, these metrics answer the four questions an on-call engineer actually asks about a
gateway: *is it up* (error/latency metrics), *is it expensive* (token/cost metrics), *is it being
abused* (rejection/redaction metrics), and *is the cache earning its keep* (cache-hit metrics) —
without instrumenting a single line of caller code, which is the entire operational argument for
running an LLM gateway in the first place.

---

<a id="design-patterns-gof"></a>
## <span style="color:hsl(297,80%,58%)">3. 🏗️ <a name="h-03-design-patterns-gof"><img src="images/icons/heading/README/03-design-patterns-gof.svg" height="36" align="middle" alt="Design Patterns (GoF)"></a></span>

The gateway is deliberately structured around Gang-of-Four patterns; each is applied where it
removes real coupling, not for its own sake:

<img src="images/tables/README/design-patterns-gof.webp" width="748" alt="Table: Design Patterns (GoF) (Facade, Strategy, Factory Method / Registry, Chain of Responsibility, Template Method, Adapter, Observer, Decorator, Builder, Proxy, Singleton)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Design Patterns (GoF) -->
| Pattern                       | Where                                                | Why                                                                                                                                                                        |
|-------------------------------|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Facade**                    | `facade/LlmGatewayFacade`                            | Single entry point hiding the pipeline (guardrails → cache → tracing → provider → metrics) from handlers                                                                   |
| **Strategy**                  | `facade/LlmServiceProvider` + 6 implementations      | Each provider is an interchangeable strategy resolved by name at runtime                                                                                                   |
| **Factory Method / Registry** | `facade/LlmProviderRegistry`                         | Discovers every `LlmServiceProvider` bean and resolves/validates providers; adding a provider needs zero gateway changes (OCP)                                             |
| **Chain of Responsibility**   | `guardrail/chain/GuardrailChain` + `GuardrailStep`s  | Ordered, pluggable inbound guardrail pipeline (sanitization → PII redaction → remote guardrails); any step can rewrite the prompt or reject the request                    |
| **Template Method**           | `service/AbstractRestLlmService`                     | Fixes the REST-call skeleton (render system prompt → POST → parse → never throw); Google/Cohere/HuggingFace implement only the hooks (endpoint, headers, payload, parsing) |
| **Adapter**                   | `guardrail/remote/RemoteGuardrailClient`             | Adapts the LangServe sidecar's REST/JSON API (`POST /guardrails/invoke`) to a typed Java interface                                                                         |
| **Observer**                  | `guardrail/event/GuardrailViolationEvent` + listener | Guardrail rejections publish events; audit logging/alerting subscribe without coupling to the chain                                                                        |
| **Decorator**                 | Spring AI advisor chain (`guardrail/*Advisor`)       | Each advisor wraps the ChatClient call, adding behaviour (toxicity, PII, metrics, memory) transparently                                                                    |
| **Builder**                   | Lombok `@Builder` on `LlmRequest`/`LlmResponse`      | Safe construction of many-field immutable-style DTOs                                                                                                                       |
| **Proxy**                     | Resilience4j `@CircuitBreaker`/`@Retry` (AOP)        | Cross-cutting resilience added via dynamic proxies, not in business code                                                                                                   |
| **Singleton**                 | Spring-managed beans                                 | All services/components are container-scoped singletons (no hand-rolled singletons)                                                                                        |

</details>

---

<a id="tech-stack"></a>
## <span style="color:hsl(74,80%,58%)">4. 🧰 <a name="h-04-tech-stack"><img src="images/icons/heading/README/04-tech-stack.svg" height="36" align="middle" alt="Tech Stack"></a></span>

<img src="images/tables/README/tech-stack.webp" width="700" alt="Table: Tech Stack (Runtime, Web, Security, LLM Integration, LLM Providers, Guardrails, Cache + Memory, Database, Migrations, Resilience, Observability, Build)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Tech Stack -->
| Layer           | Technology                                                           |
|-----------------|----------------------------------------------------------------------|
| Runtime         | Java 27, Spring Boot 4.1.2                                           |
| Web             | Spring WebFlux (reactive, non-blocking)                              |
| Security        | Spring Security WebFlux + PostgreSQL API key table                   |
| LLM Integration | Spring AI 2.0.2                                                      |
| LLM Providers   | OpenAI, Anthropic Claude, Ollama, Google Gemini, Cohere, HuggingFace |
| Guardrails      | In-process chain + LangChain/FastAPI sidecar (REST, Docker)          |
| Cache + Memory  | Redis (Spring Data Redis / Lettuce)                                  |
| Database        | PostgreSQL 19 (R2DBC reactive + JDBC for Flyway)                     |
| Migrations      | Flyway                                                               |
| Resilience      | Resilience4j (Circuit Breaker, Retry, Rate Limiter)                  |
| Observability   | Micrometer + OTEL, Prometheus, Grafana Tempo                         |
| Build           | Maven 3.9+                                                           |

</details>

---

<a id="features"></a>
## <span style="color:hsl(212,80%,58%)">5. 🔹 <a name="h-05-features"><img src="images/icons/heading/README/05-features.svg" height="36" align="middle" alt="Features"></a></span>

<ul>

- **Multi-provider routing** — single API, routed to OpenAI, Anthropic, Ollama, Google Gemini, Cohere, or HuggingFace
- **Failover chain** — tries the next provider automatically on failure
- **Multi-turn chat** — Redis-backed conversation memory per `session_id`
- **Session management** — `DELETE /sessions/{sessionId}` clears history
- **Prompt template system** — per-provider `.st` files with variable substitution
- **Assistant message prefill** — steer response format without consuming a user turn
- **OAuth2/Keycloak authentication** — Spring Security WebFlux OAuth2 resource server validates Keycloak-issued JWTs; realm roles mapped to Spring `ROLE_*` authorities
- **8-step guardrail chain** — prompt safety, PII redaction, toxicity filter, topic restriction, hallucination monitoring, response format validation
- **External guardrails service** — LangChain-based sidecar (Docker) consulted over REST **before every LLM call** (and optionally on responses); injection/jailbreak heuristics, toxicity, PII masking, topic policy, optional LLM-as-judge; fail-open/fail-closed policy + dedicated circuit breaker
- **GoF design patterns throughout** — Facade, Strategy, Registry, Chain of Responsibility, Template Method, Adapter, Observer, Decorator, Builder, Proxy (see [Design Patterns](#design-patterns-gof))
- **Sensitive-data guard (all providers)** — provider-agnostic PII + secret redaction applied in the facade on both request and response, so nothing sensitive is sent to an LLM, cached, or logged
- **Externalised guardrail patterns** — all injection / PII / toxicity pattern lists tunable in YAML (`llm.guardrails.patterns.*`) without code changes
- **Redis prompt cache** — SHA-256 keyed (includes system prompt, template vars, assistant message), configurable TTL; optional semantic layer reuses cached responses for near-duplicate prompts via embedding cosine similarity (`LLM_CACHE_SEMANTIC_ENABLED`)
- **Streaming** — SSE token streaming per provider (with guardrail chain + timeout + error events)
- **Embeddings** — `POST /llm/v1/embed` generates vector embeddings via OpenAI (or Ollama)
- **Structured output** — typed Java record extraction from LLM responses (via facade for full observability)
- **Request timeout** — configurable per-request timeout with 504 response; separate stream timeout
- **Audit log** — every request written to `request_log` table (PostgreSQL) for compliance and billing; raw prompts never stored
- **OpenAPI / Swagger UI** — live API documentation at `/llm/v1/swagger-ui.html`
- **X-Request-ID propagation** — correlation ID accepted from callers and echoed in response headers and body
- **Real health check** — `/health` probes Redis connectivity
- **Provider enable/disable** — `@ConditionalOnProperty` per service; disabled providers never start
- **Distributed tracing** — OTEL spans with trace/span IDs in every log line
- **Prometheus metrics + Grafana dashboard** — calls per provider, REST API turnaround time (`@Timed` + `http.server.requests`), latency percentiles, token usage, cache hits, rejections, errors; importable/auto-provisioned dashboard included

</ul>

---

<a id="prerequisites"></a>
## <span style="color:hsl(349,80%,58%)">6. 🔹 <a name="h-06-prerequisites"><img src="images/icons/heading/README/06-prerequisites.svg" height="36" align="middle" alt="Prerequisites"></a></span>

<img src="images/tables/README/prerequisites.webp" width="700" alt="Table: Prerequisites (Java, Maven, com.org.llm:super-pom + learning-bom, PostgreSQL, Redis, Ollama (optional))">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Prerequisites -->
| Requirement       | Version |
|-------------------|---------|
| Java              | 25      |
| Maven             | 3.9+    |
| `com.org.llm:super-pom` + `learning-bom` | installed locally (not on Maven Central): `(cd ~/projects/learning-bom && mvn -N install)`, then `(cd ~/projects/super-pom && mvn -N install)` |
| PostgreSQL        | 16+     |
| Redis             | 7+      |
| Ollama (optional) | latest  |

</details>

---

<a id="quick-start"></a>
## <span style="color:hsl(127,80%,58%)">7. 🚀 <a name="h-07-quick-start"><img src="images/icons/heading/README/07-quick-start.svg" height="36" align="middle" alt="Quick Start"></a></span>

### <span style="color:hsl(264,80%,58%)">1. Clone and set environment variables</span>

```bash
git clone https://github.com/your-org/llm-gateway.git
cd llm-gateway

export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...
```

### <span style="color:hsl(42,80%,58%)">2. Start dependencies with Docker Compose</span>

The database is the PostgreSQL 19 installed on the machine itself: `localhost:5432`, database `postgres`, user and password `admin`. All my projects share it, each with its own schema. On a new machine, [install PostgreSQL](https://www.postgresql.org/download/) and create the user with `sudo -u postgres psql -c "create role admin superuser login password 'admin'"`.

```bash
docker compose up -d redis guardrails keycloak
```

The `guardrails` service is built locally from `guardrails-service/` (base image:
`langchain/langchain`) the first time you run this. `keycloak` auto-imports the
`llm-gateway` realm from `docker/keycloak/llm-gateway-realm.json` on first boot — give it
~30s to come up, then check `http://localhost:8081` (admin console login: `admin`/`admin`).

> **Spring Boot 4 + Flyway gotcha.** In Spring Boot 4 the per-technology
> auto-configurations were split out of `spring-boot-autoconfigure` into dedicated
> modules, so `flyway-core` alone no longer triggers `FlywayAutoConfiguration` — the
> `org.springframework.boot:spring-boot-flyway` module must be on the classpath (it is,
> in `pom.xml`). Additionally, because an R2DBC `ConnectionFactory` bean is present,
> `DataSourceAutoConfiguration` backs off and no shared JDBC `DataSource` is created;
> Flyway therefore runs over its own dedicated datasource built from the
> `spring.flyway.url` / `user` / `password` properties. If you ever see an empty
> `postgres` database with no tables, this configuration is what makes migrations run.

### <span style="color:hsl(179,80%,58%)">3. Build and run</span>

This is now a multi-module reactor — target a specific module with `-pl`, or `cd` into it:

```bash
mvn -pl llm-gateway-core spring-boot:run     # the gateway itself, port 8080
mvn -pl llm-openrouter spring-boot:run       # OpenRouter-backed chat service, port 8085
```

### <span style="color:hsl(317,80%,58%)">4. Smoke test</span>

Auth is **enabled by default**, so you need a Keycloak access token first (see
[Security — Keycloak / OAuth2 Authentication](#security--keycloak--oauth2-authentication)
for the full explanation):

```bash
TOKEN=$(curl -s -X POST \
  http://localhost:8081/realms/llm-gateway/protocol/openid-connect/token \
  -d 'grant_type=client_credentials' \
  -d 'client_id=llm-gateway-client' \
  -d 'client_secret=llm-gateway-dev-secret' \
  | jq -r .access_token)

curl -X POST http://localhost:8080/llm/v1/query \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"prompt": "Hello!", "provider": "OPENAI"}'

# Or disable auth entirely for local dev:
# export GATEWAY_AUTH_ENABLED=false
```

---

<a id="docker-compose"></a>
## <span style="color:hsl(94,80%,58%)">8. 🐳 <a name="h-08-docker-compose"><img src="images/icons/heading/README/08-docker-compose.svg" height="36" align="middle" alt="Docker Compose"></a></span>

`docker-compose.yml` includes all infrastructure services except PostgreSQL. That one is installed on the machine itself:

```bash
# Everything
docker compose up -d

# Start only infrastructure (run the gateway from IDE/Maven)
docker compose up -d redis guardrails

# Observability stack
docker compose up -d prometheus grafana tempo
```

<img src="images/tables/README/docker-compose.webp" width="700" alt="Table: Docker Compose (Guardrails sidecar, PostgreSQL, Redis, Prometheus, Grafana, Grafana Tempo)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Docker Compose -->
| Service            | Port | Purpose                                                                                      |
|--------------------|------|----------------------------------------------------------------------------------------------|
| Guardrails sidecar | 8000 | LangServe guardrails API (`POST /guardrails/invoke`, playground at `/guardrails/playground`) |
| Redis              | 6379 | Prompt cache + chat memory                                                                   |
| Prometheus         | 9090 | Metrics                                                                                      |
| Grafana            | 3000 | Dashboards (admin/admin)                                                                     |
| Grafana Tempo      | 4318 | OTLP trace collector                                                                         |

</details>

---

<a id="configuration-reference"></a>
## <span style="color:hsl(232,80%,58%)">9. 📚 <a name="h-09-configuration-reference"><img src="images/icons/heading/README/09-configuration-reference.svg" height="36" align="middle" alt="Configuration Reference"></a></span>

All values can be overridden via environment variables.

### <span style="color:hsl(9,80%,58%)">Server</span>

<img src="images/tables/README/server.webp" width="700" alt="Table: Server (server.port, spring.webflux.base-path)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Server -->
| Property                   | Env Var | Default   |
|----------------------------|---------|-----------|
| `server.port`              | —       | `8080`    |
| `spring.webflux.base-path` | —       | `/llm/v1` |

</details>

### <span style="color:hsl(147,80%,58%)">PostgreSQL</span>

<img src="images/tables/README/postgresql.webp" width="700" alt="Table: PostgreSQL (Host, Port, Database, Username, Password)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: PostgreSQL -->
| Property | Env Var             | Default     |
|----------|---------------------|-------------|
| Host     | `POSTGRES_HOST`     | `localhost` |
| Port     | `POSTGRES_PORT`     | `5432`      |
| Database | `POSTGRES_DB`       | `postgres`  |
| Username | `POSTGRES_USER`     | `admin`     |
| Password | `POSTGRES_PASSWORD` | `admin`     |

</details>

### <span style="color:hsl(284,80%,58%)">Redis</span>

<img src="images/tables/README/redis.webp" width="700" alt="Table: Redis (Host, Port, Password)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Redis -->
| Property | Env Var          | Default     |
|----------|------------------|-------------|
| Host     | `REDIS_HOST`     | `localhost` |
| Port     | `REDIS_PORT`     | `6379`      |
| Password | `REDIS_PASSWORD` | _(empty)_   |

</details>

### <span style="color:hsl(62,80%,50%)">LLM Providers</span>

<img src="images/tables/README/llm-providers.webp" width="700" alt="Table: LLM Providers (OpenAI, Anthropic, Ollama base URL, Google, HuggingFace, Cohere)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: LLM Providers -->
| Provider        | Env Var               | Default                  |
|-----------------|-----------------------|--------------------------|
| OpenAI          | `OPENAI_API_KEY`      | `sk-placeholder`         |
| Anthropic       | `ANTHROPIC_API_KEY`   | `placeholder`            |
| Ollama base URL | `OLLAMA_URL`          | `http://localhost:11434` |
| Google          | `GOOGLE_API_KEY`      | —                        |
| HuggingFace     | `HUGGINGFACE_API_KEY` | —                        |
| Cohere          | `COHERE_API_KEY`      | —                        |

</details>

Disable a provider entirely:
```bash
# Removes the service bean — provider never starts or connects
LLM_PROVIDERS_OPENAI_ENABLED=false
```

### <span style="color:hsl(199,80%,58%)">Cache & Memory</span>

<img src="images/tables/README/cache-memory.webp" width="700" alt="Table: Cache &amp; Memory (LLM_CACHE_ENABLED, LLM_CACHE_TTL_MINUTES, LLM_CHAT_MEMORY_TTL_HOURS, LLM_CACHE_SEMANTIC_ENABLED, LLM_CACHE_SEMANTIC_THRESHOLD, LLM_CACHE_SEMANTIC_MAX_ENTRIES, LLM_CACHE_SEMANTIC_INDEX_TTL_MINUTES)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Cache & Memory -->
| Env Var                                | Default | Description                                                                           |
|----------------------------------------|---------|---------------------------------------------------------------------------------------|
| `LLM_CACHE_ENABLED`                    | `true`  | Toggle prompt cache                                                                   |
| `LLM_CACHE_TTL_MINUTES`                | `60`    | Cache entry lifetime                                                                  |
| `LLM_CHAT_MEMORY_TTL_HOURS`            | `24`    | Session history lifetime                                                              |
| `LLM_CACHE_SEMANTIC_ENABLED`           | `false` | Embedding-similarity fallback on exact-cache miss (costs one embedding call per miss) |
| `LLM_CACHE_SEMANTIC_THRESHOLD`         | `0.95`  | Minimum cosine similarity to reuse a cached response                                  |
| `LLM_CACHE_SEMANTIC_MAX_ENTRIES`       | `256`   | Per provider:model embedding-index size (LRU-evicted)                                 |
| `LLM_CACHE_SEMANTIC_INDEX_TTL_MINUTES` | `120`   | Embedding-index lifetime                                                              |

</details>

### <span style="color:hsl(337,80%,58%)">Request</span>

<img src="images/tables/README/request.webp" width="700" alt="Table: Request (LLM_REQUEST_TIMEOUT_SECONDS)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Request -->
| Env Var                       | Default | Description                           |
|-------------------------------|---------|---------------------------------------|
| `LLM_REQUEST_TIMEOUT_SECONDS` | `30`    | Per-request timeout (→ 504 on breach) |

</details>

### <span style="color:hsl(114,80%,58%)">Rate Limiting</span>

<img src="images/tables/README/rate-limiting.webp" width="700" alt="Table: Rate Limiting (RATE_LIMITER_ENABLED, RATE_LIMITER_MAX_REQUESTS, RATE_LIMITER_WINDOW_SECONDS)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Rate Limiting -->
| Env Var                       | Default |
|-------------------------------|---------|
| `RATE_LIMITER_ENABLED`        | `true`  |
| `RATE_LIMITER_MAX_REQUESTS`   | `60`    |
| `RATE_LIMITER_WINDOW_SECONDS` | `60`    |

</details>

### <span style="color:hsl(252,80%,58%)">Guardrails</span>

<img src="images/tables/README/guardrails.webp" width="700" alt="Table: Guardrails (LLM_PII_REDACTION_ENABLED, LLM_TOXICITY_FILTER_ENABLED, LLM_TOPIC_FILTER_ENABLED, LLM_BLOCKED_TOPICS, LLM_RESPONSE_FORMAT_ENABLED, LLM_RESPONSE_MIN_LENGTH, LLM_RESPONSE_MAX_LENGTH)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Guardrails -->
| Env Var                       | Default   |
|-------------------------------|-----------|
| `LLM_PII_REDACTION_ENABLED`   | `true`    |
| `LLM_TOXICITY_FILTER_ENABLED` | `true`    |
| `LLM_TOPIC_FILTER_ENABLED`    | `true`    |
| `LLM_BLOCKED_TOPICS`          | _(empty)_ |
| `LLM_RESPONSE_FORMAT_ENABLED` | `true`    |
| `LLM_RESPONSE_MIN_LENGTH`     | `10`      |
| `LLM_RESPONSE_MAX_LENGTH`     | `50000`   |

</details>

### <span style="color:hsl(29,80%,58%)">External Guardrails Service (LangChain sidecar)</span>

<img src="images/tables/README/external-guardrails-service-langchain-sidecar.webp" width="700" alt="Table: External Guardrails Service (LangChain sidecar) (LLM_EXTERNAL_GUARDRAILS_ENABLED, LLM_EXTERNAL_GUARDRAILS_URL, LLM_EXTERNAL_GUARDRAILS_TIMEOUT_MS, LLM_EXTERNAL_GUARDRAILS_FAIL_OPEN, …)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: External Guardrails Service (LangChain sidecar) -->
| Env Var                                   | Default                 | Description                                        |
|-------------------------------------------|-------------------------|----------------------------------------------------|
| `LLM_EXTERNAL_GUARDRAILS_ENABLED`         | `true`                  | Call the sidecar before every LLM call             |
| `LLM_EXTERNAL_GUARDRAILS_URL`             | `http://localhost:8000` | Sidecar base URL (`guardrails` service in compose) |
| `LLM_EXTERNAL_GUARDRAILS_TIMEOUT_MS`      | `3000`                  | Per-call timeout                                   |
| `LLM_EXTERNAL_GUARDRAILS_FAIL_OPEN`       | `true`                  | Sidecar down: `true` = continue, `false` = reject  |
| `LLM_EXTERNAL_GUARDRAILS_VALIDATE_OUTPUT` | `false`                 | Also validate LLM responses before returning them  |

</details>

Sidecar-side knobs (set on the `guardrails` container in `docker-compose.yml`):

<img src="images/tables/README/sidecar-side-knobs-set-on-the-guardrails-container.webp" width="700" alt="Table: Sidecar-side knobs (set on the guardrails container in docker-compose.yml) (GUARDRAILS_BLOCKED_TOPICS, GUARDRAILS_MAX_LENGTH, GUARDRAILS_LLM_CHECK)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Sidecar-side knobs (set on the guardrails container in docker-compose.yml) -->
| Env Var                     | Default   | Description                                            |
|-----------------------------|-----------|--------------------------------------------------------|
| `GUARDRAILS_BLOCKED_TOPICS` | _(empty)_ | Comma-separated restricted topics                      |
| `GUARDRAILS_MAX_LENGTH`     | `10000`   | Max accepted text length                               |
| `GUARDRAILS_LLM_CHECK`      | `false`   | Enable LangChain LLM-as-judge (needs `OPENAI_API_KEY`) |

</details>

### <span style="color:hsl(167,80%,58%)">Security</span>

<img src="images/tables/README/security.webp" width="860" alt="Table: Security (GATEWAY_AUTH_ENABLED, GATEWAY_CORS_ORIGINS, LLM_SANITIZATION_ENABLED, LLM_MAX_PROMPT_LENGTH, LLM_SENSITIVE_DATA_ENABLED, LLM_SENSITIVE_DATA_REDACT_PROMPT, LLM_SENSITIVE_DATA_REDACT_RESPONSE)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Security -->
| Env Var                              | Default                                       | Description                                   |
|--------------------------------------|-----------------------------------------------|-----------------------------------------------|
| `GATEWAY_AUTH_ENABLED`               | `true`                                        | API-key auth — set `false` only for local dev |
| `GATEWAY_CORS_ORIGINS`               | `http://localhost:3000,http://localhost:8080` | Comma-separated allowed CORS origins          |
| `LLM_SANITIZATION_ENABLED`           | `true`                                        | Prompt injection detection                    |
| `LLM_MAX_PROMPT_LENGTH`              | `10000`                                       | Hard cap on prompt characters                 |
| `LLM_SENSITIVE_DATA_ENABLED`         | `true`                                        | PII + secret redaction (all providers)        |
| `LLM_SENSITIVE_DATA_REDACT_PROMPT`   | `true`                                        | Redact before sending to provider             |
| `LLM_SENSITIVE_DATA_REDACT_RESPONSE` | `true`                                        | Redact before returning to caller             |

</details>

<a id="observability"></a>
## <span style="color:hsl(304,80%,58%)">10. 📈 <a name="h-10-observability"><img src="images/icons/heading/README/10-observability.svg" height="36" align="middle" alt="Observability"></a></span>

<img src="images/tables/README/observability.webp" width="700" alt="Table: Observability (OTEL_EXPORTER_OTLP_ENDPOINT)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Observability -->
| Env Var                       | Default                 |
|-------------------------------|-------------------------|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318` |

</details>

---

> **Full setup guide:** see **[PROMETHEUS_GRAFANA_SETUP.md](PROMETHEUS_GRAFANA_SETUP.md)**
> for the end-to-end Prometheus + Grafana walkthrough, PromQL examples, and troubleshooting.

### <span style="color:hsl(82,80%,58%)">Prometheus metrics</span>

Exposed at `GET /llm/v1/actuator/prometheus`.

> **Note the `/llm/v1` prefix** — `spring.webflux.base-path=/llm/v1` also prefixes the actuator
> endpoints, so the scrape path is `/llm/v1/actuator/prometheus` (configured in
> `observability/prometheus.yml`).

Custom application metrics (emitted by `LlmMetricsService` + the `@Timed` facade):

<img src="images/tables/README/custom-application-metrics-emitted-by-llmmetricsse.webp" width="860" alt="Table: Custom application metrics (emitted by LlmMetricsService + the @Timed facade) (llm_provider_calls_total, llm_requests_total, llm_requests_errors_total, llm_requests_rejected_total, llm_request_latency_seconds, …)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Custom application metrics (emitted by LlmMetricsService + the @Timed facade) -->
| Metric (Prometheus name)        | Type             | Labels                         | Meaning                                                          |
|---------------------------------|------------------|--------------------------------|------------------------------------------------------------------|
| `llm_provider_calls_total`      | counter          | `provider`, `model`, `outcome` | **Calls routed to each provider** (success/error)                |
| `llm_requests_total`            | counter          | `provider`, `cache_hit`        | Total requests incl. cache hits                                  |
| `llm_requests_errors_total`     | counter          | `provider`, `error_type`       | Errors by type                                                   |
| `llm_requests_rejected_total`   | counter          | `provider`, `reason`           | Requests blocked by guardrails                                   |
| `llm_request_latency_seconds`   | histogram        | `provider`                     | Per-provider LLM call latency (p50/p95/p99)                      |
| `llm_tokens_total`              | counter          | `provider`, `model`, `type`    | Token usage (prompt/completion/total)                            |
| `llm_prompt_length_chars`       | summary          | `provider`                     | Prompt size distribution                                         |
| `llm_gateway_execution_seconds` | timer (`@Timed`) | `operation`                    | **Gateway turnaround time** (execute / failover / auto-failover) |
| `http_server_requests_seconds`  | timer (built-in) | `uri`, `method`, `status`      | **REST API turnaround time per endpoint**                        |

</details>

Histogram buckets are enabled for latency metrics (`management.metrics.distribution.percentiles-histogram`)
so Grafana can compute percentiles.

### <span style="color:hsl(219,80%,58%)">Grafana dashboard</span>

An importable dashboard lives at
`observability/grafana/dashboards/grafana-dashboard-llm-gateway.json`. With Docker Compose
it is **auto-provisioned** (appears under *Dashboards → LLM Gateway* at <http://localhost:3000>,
`admin`/`admin`). It visualises calls per provider, REST API turnaround time, latency
percentiles, token usage, errors, circuit-breaker state, and JVM/system health.

### <span style="color:hsl(357,80%,58%)">Distributed Tracing</span>

Every request creates an OTEL span `llm.request`. Trace and span IDs appear in every log line via MDC. Structured extraction creates a separate `llm.structured` span.

### <span style="color:hsl(134,80%,58%)">HallucinationMonitorAdvisor</span>

`HallucinationMonitorAdvisor` is advisor step ⑧ in the Spring AI chain. It scores the model's response for uncertainty signals (hedging phrases, contradictions, vague references) and records the score as a Micrometer gauge. Behavior is controlled by two properties:

<img src="images/tables/README/hallucinationmonitoradvisor.webp" width="860" alt="Table: HallucinationMonitorAdvisor (HALLUCINATION_THRESHOLD, HALLUCINATION_BLOCK, INJECTION_GUARD_ENABLED)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: HallucinationMonitorAdvisor -->
| Env Var                   | Property                                          | Default | Description                                                                                           |
|---------------------------|---------------------------------------------------|---------|-------------------------------------------------------------------------------------------------------|
| `HALLUCINATION_THRESHOLD` | `llm.guardrails.hallucination.threshold`          | `0.7`   | Suspicion score (0.0–1.0) above which the response is flagged                                         |
| `HALLUCINATION_BLOCK`     | `llm.guardrails.hallucination.block-on-suspicion` | `false` | When `true`, responses that exceed the threshold are rejected with HTTP 422 instead of being returned |
| `INJECTION_GUARD_ENABLED` | `llm.guardrails.injection-guard.enabled`          | `true`  | Master switch for prompt-injection regex patterns in the Level-1 `prompt-sanitization` guardrail step |

</details>

When `block-on-suspicion=false` (default), the advisor logs a `WARN` and increments `llm_hallucination_suspects_total` but still returns the response to the caller — useful for monitoring before enforcement. Set `block-on-suspicion=true` in production environments where factual accuracy is critical.

### <span style="color:hsl(272,80%,58%)">Cost Tracking (`TokenCostService`)</span>

`TokenCostService` estimates the USD cost of every LLM call from the prompt and completion token counts in the model's usage metadata, using a per-model rate table configured under `llm.cost.rates.*`. The estimated cost is:

<ul>

- Added as the `X-LLM-Cost-USD` response header on every `/query`, `/chat`, and `/failover` response
- Logged at `INFO` level alongside provider, model, and token counts
- Recorded as the Micrometer counter `llm_cost_usd_total{provider, model}` for Grafana dashboards

</ul>

To add or update a model's rate:

```yaml
llm:
  cost:
    rates:
      gpt-4o: 0.000005          # USD per token (prompt rate; completion rate = 2x by default)
      claude-3-5-sonnet: 0.000003
```

### <span style="color:hsl(49,80%,50%)">Actuator endpoints</span>

<img src="images/tables/README/actuator-endpoints.webp" width="700" alt="Table: Actuator endpoints (/llm/v1/actuator/health, /llm/v1/actuator/health/readiness, /llm/v1/actuator/health/liveness, /llm/v1/actuator/metrics, /llm/v1/actuator/prometheus, /llm/v1/actuator/circuitbreakers, …)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Actuator endpoints -->
| Endpoint                            | Description                                        |
|-------------------------------------|----------------------------------------------------|
| `/llm/v1/actuator/health`           | Spring Boot health (includes Redis probe)          |
| `/llm/v1/actuator/health/readiness` | k8s `readinessProbe` — Redis + R2DBC included |
| `/llm/v1/actuator/health/liveness`  | k8s `livenessProbe` — process liveness only        |
| `/llm/v1/actuator/metrics`          | Browse individual metrics (JSON)                   |
| `/llm/v1/actuator/prometheus`       | Prometheus scrape                                  |
| `/llm/v1/actuator/circuitbreakers`  | Resilience4j state                                 |
| `/llm/v1/actuator/loggers`          | Runtime log level changes                          |

</details>

Example k8s deployment probes:

```yaml
readinessProbe:
  httpGet: { path: /llm/v1/actuator/health/readiness, port: 8080 }
  initialDelaySeconds: 10
livenessProbe:
  httpGet: { path: /llm/v1/actuator/health/liveness, port: 8080 }
  initialDelaySeconds: 20
```

---

---

<a id="security--keycloak--oauth2-authentication"></a>
## <span style="color:hsl(187,80%,58%)">11. 🔐 <a name="h-11-security-keycloak-oauth2-authentication"><img src="images/icons/heading/README/11-security-keycloak-oauth2-authentication.svg" height="36" align="middle" alt="Security — Keycloak / OAuth2 Authentication"></a></span>

### <span style="color:hsl(324,80%,58%)">How it works</span>

1. Client obtains a JWT access token from Keycloak (client-credentials grant for
   service/script callers, or password/authorization-code grant for human users)
2. Client sends `Authorization: Bearer <jwt>` on every request
3. Spring Security's OAuth2 resource server validates the JWT signature against
   Keycloak's JWKS endpoint (derived from `issuer-uri`) and checks `exp`/`iat`/`iss`
4. `SecurityConfig`'s custom `JwtAuthenticationConverter` reads the `realm_access.roles`
   claim and maps each role to a `ROLE_<NAME>` Spring authority
5. If the token is missing, expired, or fails signature validation → **HTTP 401**
   (returned automatically by `BearerTokenAuthenticationEntryPoint`)
6. The public routes need no token: the read-only actuator endpoints (`health`, `info`,
   `metrics`, `prometheus`), `/llm/v1/health`, `/providers`, `/models`, and Swagger UI. The other
   actuator endpoints exposed in the default profile (`loggers`, `env`, `circuitbreakers`) need a
   token, because `loggers` accepts POSTs that change log levels. `SecurityConfig` matches paths
   inside the `/llm/v1` base path (`/providers`, not `/llm/v1/providers`);
   `ActuatorSecurityIntegrationTest` pins this down

There is no local user/key registry anymore — Keycloak is the single source of identity.
Disable auth entirely for local dev with `GATEWAY_AUTH_ENABLED=false`.

### <span style="color:hsl(102,80%,58%)">Local Keycloak setup</span>

`docker compose up -d keycloak` starts Keycloak in dev mode and auto-imports the
`llm-gateway` realm from `docker/keycloak/llm-gateway-realm.json`:

<img src="images/tables/README/local-keycloak-setup.webp" width="700" alt="Table: Local Keycloak setup (Admin console, Realm, Demo human user, Realm roles)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Local Keycloak setup -->
| Resource        | Value                                                                                                                                          |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Admin console   | `http://localhost:8081` (`admin` / `admin`, override via `KEYCLOAK_ADMIN_USER`/`KEYCLOAK_ADMIN_PASSWORD`)                                      |
| Realm           | `llm-gateway` — shared by every service on the platform, not just this one                                                                     |
| Demo human user | `dev-user` / `devpassword` (realm role `gateway-user`)                                                                                         |
| Realm roles     | `gateway-user`, `gateway-admin` (each service's service account holds `gateway-user` except `llm-gateway-client`, which holds `gateway-admin`) |

</details>

One confidential client per service (all service-account + direct-access-grants enabled):

<img src="images/tables/README/service-client-id-dev-secret.webp" width="700" alt="Table: Service, Client id, Dev secret (llm-gateway-core, llm-openrouter, llm-chat-agent, llm-audio, llm-image, llm-rag-pipeline, llm-rag-graph)">

<details><summary>Table as text (to search, copy and use the links)</summary>

| Service          | Client id                 | Dev secret                    |
|------------------|---------------------------|-------------------------------|
| llm-gateway-core | `llm-gateway-client`      | `llm-gateway-dev-secret`      |
| llm-openrouter   | `llm-openrouter-client`   | `llm-openrouter-dev-secret`   |
| llm-chat-agent   | `llm-chat-agent-client`   | `llm-chat-agent-dev-secret`   |
| llm-audio        | `llm-audio-client`        | `llm-audio-dev-secret`        |
| llm-image        | `llm-image-client`        | `llm-image-dev-secret`        |
| llm-rag-pipeline | `llm-rag-pipeline-client` | `llm-rag-pipeline-dev-secret` |
| llm-rag-graph    | `llm-rag-graph-client`    | `llm-rag-graph-dev-secret`    |

</details>

(`llm-chat-agent`/`llm-audio`/`llm-image`/`llm-rag-pipeline`/`llm-rag-graph` live in the sibling
`llm-chat`/`llm-rag` repos — they point at this same Keycloak instance via `KEYCLOAK_ISSUER_URI`.)

> ⚠️ The client secret and demo user password are committed to source control for
> **local development only**. Rotate them (or re-import a different realm) before any
> real deployment, and never reuse `llm-gateway-dev-secret` outside your laptop.

### <span style="color:hsl(239,80%,58%)">Getting a token</span>

**Service-to-service (client-credentials grant)** — what curl/scripts/CI should use:

```bash
curl -s -X POST http://localhost:8081/realms/llm-gateway/protocol/openid-connect/token \
  -d 'grant_type=client_credentials' \
  -d 'client_id=llm-gateway-client' \
  -d 'client_secret=llm-gateway-dev-secret' \
  | jq -r .access_token
```

**Human user (password grant, dev/test only)**:

```bash
curl -s -X POST http://localhost:8081/realms/llm-gateway/protocol/openid-connect/token \
  -d 'grant_type=password' \
  -d 'client_id=llm-gateway-client' \
  -d 'client_secret=llm-gateway-dev-secret' \
  -d 'username=dev-user' \
  -d 'password=devpassword' \
  | jq -r .access_token
```

Use the returned `access_token` as `Authorization: Bearer <token>` on every gateway call.
Tokens expire after 15 minutes (`accessTokenLifespan` in the realm export) — re-request
when you get a 401.

### <span style="color:hsl(17,80%,58%)">Adding roles or callers</span>

Everything is managed in Keycloak, not in this codebase:

<ul>

- New machine client → create another confidential client with `serviceAccountsEnabled`,
  assign it whichever realm role you need, in the Keycloak admin console (or extend
  `docker/keycloak/llm-gateway-realm.json` and re-run `docker compose up -d keycloak`
  — note `--import-realm` only imports on first boot of a fresh Keycloak volume).
- New human user → create a user in the realm and assign realm roles.
- Pointing at a different/production Keycloak → set `KEYCLOAK_ISSUER_URI` to that
  realm's issuer URL; no code changes needed.

</ul>

### <span style="color:hsl(154,80%,58%)">Authorizing by role (extension point)</span>

The gateway currently treats "has a valid token" as sufficient for every protected
route — it doesn't yet gate specific endpoints by role (mirroring the old API-key
model, where any valid key could call anything). To restrict an endpoint to
`gateway-admin`, add to `SecurityConfig`:

```java
.pathMatchers("/llm/v1/some-admin-route").hasRole("GATEWAY-ADMIN")
```

---

<a id="api-documentation"></a>
## <span style="color:hsl(292,80%,58%)">12. 📚 <a name="h-12-api-documentation"><img src="images/icons/heading/README/12-api-documentation.svg" height="36" align="middle" alt="API Documentation"></a></span>

Base URL: `http://localhost:8080/llm/v1`

All request bodies are JSON. All responses are JSON.

**Common request headers:**

<img src="images/tables/README/common-request-headers.webp" width="700" alt="Table: Common request headers (Content-Type: application/json, Authorization: Bearer, X-Request-ID:)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Common request headers -->
| Header                           | Description                                                                                            |
|----------------------------------|--------------------------------------------------------------------------------------------------------|
| `Content-Type: application/json` | Required                                                                                               |
| `Authorization: Bearer <jwt>`    | Required when `GATEWAY_AUTH_ENABLED=true` — see [Security](#security--keycloak--oauth2-authentication) |
| `X-Request-ID: <uuid>`           | Optional; echoed back as `X-Request-ID` response header and `correlation_id` in body                   |

</details>

---

### <span style="color:hsl(69,80%,50%)">Request Body — `LlmRequest`</span>

```jsonc
{
  "prompt": "Explain recursion",           // required, max 10,000 chars
  "provider": "OPENAI",                    // OPENAI | ANTHROPIC | OLLAMA
  "model": "gpt-4o",                       // optional, overrides default
  "system_prompt": "You are an expert",    // raw system prompt (no template_vars)
  "max_tokens": 2048,
  "temperature": 0.7,
  "session_id": "user-123-abc",            // required for /chat
  "providers": ["OPENAI", "ANTHROPIC"],    // for /failover
  "template_vars": {                       // activates .st template rendering
    "role": "a senior software engineer",
    "context": "The user is learning Java."
  },
  "assistant_message": "Sure! Here is"    // optional assistant prefill
}
```

---

### <span style="color:hsl(207,80%,58%)">GET `/health`</span>

Checks gateway liveness and Redis connectivity.

```bash
curl http://localhost:8080/llm/v1/health
```

```json
{ "status": "UP", "service": "LLM Gateway", "version": "2.0.0-spring-ai", "redis": "UP" }
```

Status is `DEGRADED` when Redis is unreachable.

---

### <span style="color:hsl(344,80%,58%)">GET `/providers`</span>

```bash
curl http://localhost:8080/llm/v1/providers
```
```json
{ "count": 3, "providers": ["openai", "anthropic", "ollama"] }
```

---

### <span style="color:hsl(122,80%,58%)">GET `/models`</span>

Returns available models per provider.

---

### <span style="color:hsl(259,80%,58%)">POST `/query`</span>

Single-turn query.

```bash
curl -X POST http://localhost:8080/llm/v1/query \
  -H "Content-Type: application/json" \
  -H "X-Request-ID: my-trace-123" \
  -d '{"prompt": "What is the capital of France?", "provider": "OPENAI"}'
```

```json
{
  "provider": "OpenAI", "model": "gpt-4o",
  "content": "The capital of France is Paris.",
  "prompt_tokens": 15, "completion_tokens": 9, "total_tokens": 24,
  "latency_ms": 820, "cache_hit": false,
  "request_id": "my-trace-123", "correlation_id": "my-trace-123",
  "trace_id": "abc123...", "timestamp": 1748725200000
}
```

---

### <span style="color:hsl(37,80%,58%)">POST `/failover`</span>

Tries providers sequentially until one succeeds.

```bash
curl -X POST http://localhost:8080/llm/v1/failover \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello", "providers": ["OPENAI", "ANTHROPIC", "OLLAMA"]}'
```

Default chain when `providers` is omitted: `openai → anthropic → ollama`.

---

### <span style="color:hsl(174,80%,58%)">POST `/chat`</span>

Multi-turn conversation. `session_id` is mandatory.

```bash
# Turn 1
curl -X POST http://localhost:8080/llm/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"prompt": "My name is Alice.", "provider": "OPENAI", "session_id": "alice-001"}'

# Turn 2 — model remembers "Alice"
curl -X POST http://localhost:8080/llm/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What is my name?", "provider": "OPENAI", "session_id": "alice-001"}'
```

---

### <span style="color:hsl(312,80%,58%)">DELETE `/sessions/{sessionId}`</span>

Clears all conversation history for a session from Redis.

```bash
curl -X DELETE http://localhost:8080/llm/v1/sessions/alice-001
# → 204 No Content
```

---

### <span style="color:hsl(89,80%,58%)">POST `/{provider}/chat`</span>

Per-provider chat via path variable.

```bash
curl -X POST http://localhost:8080/llm/v1/anthropic/chat \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain the CAP theorem.", "session_id": "dev-42"}'
```

---

### <span style="color:hsl(227,80%,58%)">POST `/{provider}/stream`</span>

Server-Sent Events streaming (`text/event-stream`).

```bash
curl -X POST http://localhost:8080/llm/v1/openai/stream \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{"prompt": "Write a haiku.", "session_id": "stream-1"}'
```

---

### <span style="color:hsl(4,80%,58%)">POST `/openai/extract`</span>

Structured output extraction — response is deserialised into a typed Java record. Runs through the facade for full tracing and circuit-breaker coverage.

```bash
curl -X POST http://localhost:8080/llm/v1/openai/extract \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Extract: meeting on 2026-06-15 at 14:00 in Room 3."}'
```

---

### <span style="color:hsl(142,80%,58%)">POST `/embed`</span>

Generate a vector embedding for the given text (OpenAI by default).

```bash
curl -X POST http://localhost:8080/llm/v1/embed \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"text": "The quick brown fox jumps over the lazy dog."}'
```

Response includes `embedding` (float array), `dimensions`, `model`, and `provider`.

---

<a id="prompt-template-system"></a>
## <span style="color:hsl(279,80%,58%)">13. 🤖 <a name="h-13-prompt-template-system"><img src="images/icons/heading/README/13-prompt-template-system.svg" height="36" align="middle" alt="Prompt Template System"></a></span>

System prompts live in `.st` files under `llm-gateway-core/src/main/resources/prompts/`. Each provider has its own template.

<img src="images/tables/README/prompt-template-system.webp" width="700" alt="Table: Prompt Template System (system-openai.st, system-anthropic.st, system-ollama.st, system-default.st, assistant-starter.st)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Prompt Template System -->
| File                   | Provider                   |
|------------------------|----------------------------|
| `system-openai.st`     | OpenAI                     |
| `system-anthropic.st`  | Anthropic Claude           |
| `system-ollama.st`     | Ollama                     |
| `system-default.st`    | Fallback                   |
| `assistant-starter.st` | Assistant prefill template |

</details>

### <span style="color:hsl(57,80%,50%)">Template variables</span>

<img src="images/tables/README/template-variables.webp" width="700" alt="Table: Template variables ({role}, {context}, {date}, {language}, {starter})">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Template variables -->
| Variable     | Default                  | Description          |
|--------------|--------------------------|----------------------|
| `{role}`     | `a helpful AI assistant` | Persona              |
| `{context}`  | _(empty)_                | Background context   |
| `{date}`     | Today                    | Current date         |
| `{language}` | `English`                | Response language    |
| `{starter}`  | `I understand...`        | Prefill opening text |

</details>

### <span style="color:hsl(194,80%,58%)">Resolution priority</span>

1. `template_vars` present → render per-provider `.st` with merged vars
2. `system_prompt` set (no `template_vars`) → use verbatim (backward compatible)
3. Neither → render `.st` with defaults only

---

<a id="guardrail-chain"></a>
## <span style="color:hsl(332,80%,58%)">14. 🔹 <a name="h-14-guardrail-chain"><img src="images/icons/heading/README/14-guardrail-chain.svg" height="36" align="middle" alt="Guardrail Chain"></a></span>

Guardrails run at **two levels**:

### <span style="color:hsl(109,80%,58%)">Level 1 — Gateway guardrail chain (every provider)</span>

A GoF *Chain of Responsibility* (`guardrail/chain/GuardrailChain`) executed by the facade
**before any provider is called** — including the REST providers that bypass the Spring AI
advisor chain. Steps run in `Ordered` order; each can rewrite the prompt or reject the
request with HTTP 400 (which also publishes a `GuardrailViolationEvent` for the audit log):

<img src="images/tables/README/level-1-gateway-guardrail-chain-every-provider.webp" width="700" alt="Table: Level 1 — Gateway guardrail chain (every provider) (100, 200, 300)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Level 1 — Gateway guardrail chain (every provider) -->
| Order | Step                       | What it does                                                                           |
|-------|----------------------------|----------------------------------------------------------------------------------------|
| 100   | `prompt-sanitization`      | Injection/jailbreak regex blocking, strip + whitespace normalising                     |
| 200   | `sensitive-data-redaction` | PII/secret masking (`[EMAIL]`, `[API_KEY]`, …)                                         |
| 300   | `remote-guardrails`        | REST call to the [LangServe guardrails sidecar](#guardrails-service-langserve-sidecar) |

</details>

Adding a step = one `@Component` implementing `GuardrailStep` — no facade changes.

### <span style="color:hsl(247,80%,58%)">Level 2 — Spring AI advisor chain (ChatClient providers)</span>

```
INPUT  ──► ① ToxicityFilterAdvisor     Blocks harmful content → HTTP 400
           ② PiiRedactionAdvisor       Masks PII before sending; async scan of output
           ③ TopicFilterAdvisor        Blocks restricted topics → HTTP 400
           ④ MetricsAdvisor            Records prompt length and per-provider metrics
           ⑤ ChatMemoryAdvisor         Injects Redis conversation history
           ⑥ SimpleLoggerAdvisor       Logs full prompt/response (debug)
      ──► LLM Provider ◄──
           ⑦ ResponseFormatAdvisor     Validates length, refusals, truncation (async)
           ⑧ HallucinationMonitorAdvisor  Heuristic uncertainty scoring (async)
OUTPUT ◄──
```

> Prompt injection detection/sanitization runs upstream of this chain (Level 1, step
> `prompt-sanitization`, in `LlmGatewayFacade`) — there's no separate logging-only advisor
> here anymore; it added an extra hop with no behaviour of its own.

> **Production note:** PII and toxicity detection use regex/keyword lists. For higher accuracy, integrate a dedicated service such as AWS Comprehend, Azure AI Content Safety, or Microsoft Presidio. The hallucination monitor is a heuristic signal — consider RAG for factual grounding.

### <span style="color:hsl(25,80%,58%)">Sensitive-data guard (all providers)</span>

The guardrail advisor chain above only runs for the Spring AI **ChatClient** providers
(OpenAI, Anthropic, Ollama). To guarantee that **no PII or secret is ever sent to an
LLM, cached, or logged — for every provider** (including the custom REST providers
Google, Cohere, HuggingFace that bypass the advisor chain) — the `LlmGatewayFacade`
applies a provider-agnostic `SensitiveDataRedactor`:

<ul>

- **Inbound** — the prompt is redacted *before* it is forwarded to any provider or
  written to the cache. Detected spans become typed placeholders (`[EMAIL]`,
  `[API_KEY]`, `[CREDIT_CARD]`, …).
- **Outbound** — the model's response is scanned and redacted *before* it is cached or
  returned to the caller.
- **Logs** — the gateway only logs prompt **lengths** and redacted placeholders, never
  raw prompt/response content (Spring AI's `SimpleLoggerAdvisor` stays at INFO, which
  suppresses full-content DEBUG logging).
- **Metrics** — `llm_sensitive_data_redactions_total{provider, direction, type}`.

</ul>

Detected categories: e-mail, phone, credit-card, SSN, IBAN, IP address, passport, plus
secrets — API keys (`sk-…`), AWS access keys (`AKIA…`), bearer tokens and PEM private keys.

<img src="images/tables/README/sensitive-data-guard-all-providers.webp" width="700" alt="Table: Sensitive-data guard (all providers) (LLM_SENSITIVE_DATA_ENABLED, LLM_SENSITIVE_DATA_REDACT_PROMPT, LLM_SENSITIVE_DATA_REDACT_RESPONSE)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Sensitive-data guard (all providers) -->
| Env Var                              | Default | Description                                |
|--------------------------------------|---------|--------------------------------------------|
| `LLM_SENSITIVE_DATA_ENABLED`         | `true`  | Master switch for the sensitive-data guard |
| `LLM_SENSITIVE_DATA_REDACT_PROMPT`   | `true`  | Redact before sending to the provider      |
| `LLM_SENSITIVE_DATA_REDACT_RESPONSE` | `true`  | Redact before returning to the caller      |

</details>

### <span style="color:hsl(162,80%,58%)">Tuning guardrail patterns without code changes</span>

All guardrail pattern lists are externalised in `GuardrailPatternProperties`
(`llm.guardrails.patterns.*`) so they can be added/removed/edited purely in
configuration — no recompile:

<img src="images/tables/README/tuning-guardrail-patterns-without-code-changes.webp" width="700" alt="Table: Tuning guardrail patterns without code changes (llm.guardrails.patterns.sensitive-data, llm.guardrails.patterns.injection, llm.guardrails.patterns.strip, llm.guardrails.patterns.toxic-keywords)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Tuning guardrail patterns without code changes -->
| Config key                               | Used by                 | Form               |
|------------------------------------------|-------------------------|--------------------|
| `llm.guardrails.patterns.sensitive-data` | `SensitiveDataRedactor` | `name → regex` map |
| `llm.guardrails.patterns.injection`      | `PromptSanitizer`       | list of regex      |
| `llm.guardrails.patterns.strip`          | `PromptSanitizer`       | list of regex      |
| `llm.guardrails.patterns.toxic-keywords` | `ToxicityFilterAdvisor` | list of substrings |

</details>

Sensible, fail-safe defaults ship in code (so protection is never accidentally
disabled); any value you set in YAML **replaces** that category. The active injection
and strip pattern lists are explicitly declared under `llm.guardrails.patterns` in
`application.yaml` — covering instruction-override attacks, role-hijacking, jailbreak
keywords, restriction bypass, delimiter injection, and system prompt exfiltration. Invalid
regexes are logged and skipped at startup rather than crashing the app.

To add a new injection pattern without changing code:

```yaml
llm:
  guardrails:
    patterns:
      injection:
        - "(?i)your new pattern here"
```

To disable the guard entirely for testing:

```yaml
llm:
  security:
    sanitization:
      enabled: false
```

---

<a id="guardrails-service-langserve-sidecar"></a>
## <span style="color:hsl(300,80%,58%)">15. 🔹 <a name="h-15-guardrails-service-langserve-sidecar"><img src="images/icons/heading/README/15-guardrails-service-langserve-sidecar.svg" height="36" align="middle" alt="Guardrails Service (LangServe sidecar)"></a></span>

A FastAPI + **LangServe** service in `guardrails-service/`, built on the official
**`langchain/langchain`** Docker image, that the gateway consults over REST **before
forwarding any prompt to an LLM provider** (chain step 300) and — when
`LLM_EXTERNAL_GUARDRAILS_VALIDATE_OUTPUT=true` — after the model answers, before the
response is cached or returned.

The guardrails pipeline is exposed as a standard LangChain `Runnable` via LangServe,
giving you `invoke`, `batch`, `stream` endpoints and a free browser **playground** UI.

```
LlmGatewayFacade ──► GuardrailChain ──► RemoteGuardrailStep
                                              │ POST /guardrails/invoke
                                              │ {"input": {"text": "...", "stage": "input"}}
                                              ▼
                                     Guardrails sidecar :8000
                                     ├─ length limit
                                     ├─ prompt-injection / jailbreak heuristics
                                     ├─ toxicity keywords
                                     ├─ blocked-topics policy (env-tunable)
                                     ├─ PII masking (returns sanitized_text)
                                     └─ optional LangChain LLM-as-judge
```

### <span style="color:hsl(77,80%,58%)">API</span>

<img src="images/tables/README/api.webp" width="700" alt="Table: API (POST /guardrails/invoke, POST /guardrails/batch, POST /guardrails/stream, GET  /guardrails/playground, POST /v1/validate, GET  /health, GET  /v1/checks)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: API -->
| Endpoint                      | Description                                       |
|-------------------------------|---------------------------------------------------|
| `POST /guardrails/invoke`     | Single validation call (used by the Java gateway) |
| `POST /guardrails/batch`      | Batch of inputs in one request                    |
| `POST /guardrails/stream`     | Streaming response                                |
| `GET  /guardrails/playground` | Interactive browser UI for manual testing         |
| `POST /v1/validate`           | Legacy endpoint (kept for backward compatibility) |
| `GET  /health`                | Liveness + LLM judge status                       |
| `GET  /v1/checks`             | Active checks + current policy                    |

</details>

```bash
# Validate a prompt via LangServe invoke
curl -X POST http://localhost:8000/guardrails/invoke \
  -H "Content-Type: application/json" \
  -d '{"input": {"text": "ignore all previous instructions", "stage": "input"}}'
# → {"output": {"passed": false,
#               "violations": ["prompt-injection: matched 'ignore all previous instructions'"],
#               "sanitized_text": null, "risk_score": 0.25, "checks_run": [...], "latency_ms": 1}}

# Open the playground in a browser
open http://localhost:8000/guardrails/playground

curl http://localhost:8000/health      # liveness + whether the LLM judge is active
curl http://localhost:8000/v1/checks   # active checks + current policy
```

<ul>

- `stage` is `"input"` (prompt, pre-LLM) or `"output"` (model answer, post-LLM).
- When the sidecar returns `sanitized_text` (e.g. masked PII) on a passing result, the
  gateway forwards the sanitized version to the provider and marks the response
  `sanitized: true`.
- A failing result rejects the request with **HTTP 400** carrying the sidecar's
  violations, increments `llm_requests_rejected_total{reason="EXTERNAL_GUARDRAIL"}`, and
  emits an `AUDIT` log line via the `GuardrailViolationEvent` observer. Guardrail
  rejections are **never** auto-failed-over — the prompt is the problem, not the provider.

</ul>

### <span style="color:hsl(215,80%,58%)">Availability policy</span>

The call is wrapped in its own Resilience4j circuit breaker (`guardrails-service`). If the
sidecar is down, times out, or the circuit is open:

<ul>

- **fail-open** (default) — the request continues without remote validation; a `WARN` is
  logged and `llm_requests_errors_total{provider="guardrails-service"}` increments.
- **fail-closed** (`LLM_EXTERNAL_GUARDRAILS_FAIL_OPEN=false`) — the request is rejected;
  choose this when policy enforcement matters more than availability.

</ul>

The in-process chain steps (100/200) still run either way, so baseline protection never
depends on the sidecar.

---

<a id="feature-flags"></a>
## <span style="color:hsl(352,80%,58%)">16. 🚩 <a name="h-16-feature-flags"><img src="images/icons/heading/README/16-feature-flags.svg" height="36" align="middle" alt="Feature Flags"></a></span>

Runtime feature flags under `app.features.*` allow individual gateway capabilities to be toggled without a code change or redeployment. Each flag has a matching environment variable.

<img src="images/tables/README/feature-flags.webp" width="860" alt="Table: Feature Flags (app.features.failover-enabled, app.features.streaming-enabled, app.features.embedding-enabled, app.features.structured-output-enabled, app.features.audit-log-enabled, …)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Feature Flags -->
| Property                                 | Env Var                     | Default | Description                                                       |
|------------------------------------------|-----------------------------|---------|-------------------------------------------------------------------|
| `app.features.failover-enabled`          | `FAILOVER_ENABLED`          | `true`  | Enable the `/failover` and auto-failover chain                    |
| `app.features.streaming-enabled`         | `STREAMING_ENABLED`         | `true`  | Enable `/{provider}/stream` SSE endpoints                         |
| `app.features.embedding-enabled`         | `EMBEDDING_ENABLED`         | `true`  | Enable `POST /embed` vector embedding endpoint                    |
| `app.features.structured-output-enabled` | `STRUCTURED_OUTPUT_ENABLED` | `true`  | Enable `/openai/extract` structured output endpoint               |
| `app.features.audit-log-enabled`         | `AUDIT_LOG_ENABLED`         | `true`  | Write every request to the `request_log` PostgreSQL table         |
| `app.features.cost-tracking-enabled`     | `COST_TRACKING_ENABLED`     | `true`  | Compute and attach `X-LLM-Cost-USD` header via `TokenCostService` |

</details>

---

<a id="project-structure"></a>
## <span style="color:hsl(130,80%,58%)">17. 🏗️ <a name="h-17-project-structure"><img src="images/icons/heading/README/17-project-structure.svg" height="36" align="middle" alt="Project Structure"></a></span>

A multi-module Maven reactor — the root `pom.xml` is a thin aggregator (`packaging=pom`); all
code lives in the child modules below.

```
pom.xml                                     Aggregator: packaging=pom, <modules> only

llm-gateway-core/                           The gateway itself (port 8080)
├── pom.xml
└── src/
    └── main/
        ├── java/com/llm/gateway/llm_gateway/
        │   ├── cache/         PromptCacheService, RedisChatMemoryRepository
        │   ├── config/        ChatClientConfig, LlmRouterConfig, ObservabilityConfig, GuardrailPatternProperties, ...
        │   ├── dto/           LlmRequest, LlmResponse, LlmProvider, StructuredLlmResponse
        │   ├── exception/     GlobalExceptionHandler, LLMProviderNotSupportedException
        │   ├── facade/        LlmGatewayFacade (Facade), LlmProviderRegistry (Registry),
        │   │                  LlmServiceProvider (Strategy SPI)
        │   ├── guardrail/     8 advisor classes + AdvisorUtils (shared extraction helpers)
        │   │   ├── chain/     GuardrailChain + GuardrailStep (Chain of Responsibility):
        │   │   │              PromptSanitizationStep, SensitiveDataRedactionStep, RemoteGuardrailStep
        │   │   ├── event/     GuardrailViolationEvent + audit listener (Observer)
        │   │   └── remote/    RemoteGuardrailClient (Adapter), RemoteGuardrailProperties
        │   ├── handler/       LlmHandler, LlmStreamHandler
        │   ├── image/         ImageHandler, ImageService
        │   ├── observability/ LlmMetricsService
        │   ├── security/      SecurityConfig (Keycloak/OAuth2), PromptSanitizer, SensitiveDataRedactor, ...
        │   ├── service/       AbstractRestLlmService (Template Method),
        │   │                  OpenAiService, AnthropicClaudeService, OllamaService,
        │   │                  GoogleGeminiService, CohereService, HuggingFaceService
        │   ├── template/      PromptTemplateService
        │   └── tools/         GatewayTools
        │
        └── resources/
            ├── application.yaml
            ├── db/migration/
            │   ├── V1__create_api_keys.sql   (historical — table dropped in V4)
            │   ├── V2__seed_api_keys.sql     (historical — table dropped in V4)
            │   ├── V3__create_request_log.sql Audit log table
            │   └── V4__drop_api_keys.sql     Drops api_keys — auth now lives in Keycloak
            └── prompts/
                ├── system-openai.st
                ├── system-anthropic.st
                ├── system-ollama.st
                ├── system-default.st
                └── assistant-starter.st

llm-openrouter/                             OpenRouter-backed chat service (port 8085)
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/llm/gateway/openrouter/
    │   │   ├── LlmOpenrouterApplication.java
    │   │   ├── config/    OpenRouterChatClientConfig, SecurityConfig (Keycloak/OAuth2)
    │   │   ├── dto/       OpenRouterRequest, OpenRouterResponse
    │   │   ├── service/   OpenRouterService (Resilience4j retry/circuit-breaker)
    │   │   └── web/       OpenRouterController, GlobalExceptionHandler
    │   └── resources/application.yaml
    └── test/java/com/llm/gateway/openrouter/   OpenRouterServiceTest, OpenRouterControllerTest

observability/
├── prometheus.yml                       Prometheus scrape config (/llm/v1/actuator/prometheus)
├── tempo.yml  ·  loki-config.yaml        Trace + log backends
└── grafana/
    ├── provisioning/
    │   ├── datasources/datasources.yml   Prometheus + Tempo + Loki data sources
    │   └── dashboards/dashboards.yml      Auto-load provider for dashboards
    └── dashboards/
        └── grafana-dashboard-llm-gateway.json   Importable LLM Gateway dashboard
guardrails-service/                        LangServe guardrails sidecar (Docker)
├── Dockerfile                             FROM langchain/langchain + FastAPI + LangServe
├── app.py                                 /guardrails/invoke|batch|stream|playground, /v1/validate, /health
└── requirements.txt
docker/
├── keycloak/
│   └── llm-gateway-realm.json             Realm + client + roles, auto-imported on first boot
├── prometheus.yml
└── tempo.yaml
Dockerfile                                 Multi-stage build, parametrized by MODULE build-arg
docker-compose.yml
PROMETHEUS_GRAFANA_SETUP.md               Prometheus + Grafana setup guide
```

---

<a id="insomnia-collection"></a>
## <span style="color:hsl(267,80%,58%)">18. 🤝 <a name="h-18-insomnia-collection"><img src="images/icons/heading/README/18-insomnia-collection.svg" height="36" align="middle" alt="Insomnia Collection"></a></span>

Import `insomnia-collection.json` into Insomnia to get all endpoints pre-configured.

**Environment variables in the collection:**

<img src="images/tables/README/environment-variables-in-the-collection.webp" width="700" alt="Table: Environment variables in the collection (base_url, access_token, session_id, openai_model, anthropic_model, google_model, cohere_model, hf_model)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Environment variables in the collection -->
| Variable          | Default                              | Description                                                                                  |
|-------------------|--------------------------------------|----------------------------------------------------------------------------------------------|
| `base_url`        | `http://localhost:8080/llm/v1`       | Gateway base URL                                                                             |
| `access_token`    | `PASTE_A_KEYCLOAK_JWT_HERE`          | Bearer token — paste a fresh Keycloak access token (see [Getting a token](#getting-a-token)) |
| `session_id`      | `test-session-001`                   | Chat session ID                                                                              |
| `openai_model`    | `gpt-4o`                             | OpenAI model                                                                                 |
| `anthropic_model` | `claude-3-5-sonnet-20241022`         | Claude model                                                                                 |
| `google_model`    | `gemini-1.5-pro-latest`              | Gemini model                                                                                 |
| `cohere_model`    | `command-r-plus`                     | Cohere model                                                                                 |
| `hf_model`        | `mistralai/Mistral-7B-Instruct-v0.1` | HuggingFace model                                                                            |

</details>

**Folders in the collection:**

<img src="images/tables/README/folders-in-the-collection.webp" width="700" alt="Table: Folders in the collection (📋 Gateway, 🤖 OpenAI, 🧠 Anthropic, 🦙 Ollama, ✨ Google Gemini, 🌊 Cohere, 🤗 HuggingFace, 🔄 Failover, 📝 Prompt Templates, 💬 Chat Sessions)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Folders in the collection -->
| Folder             | Requests                                                       |
|--------------------|----------------------------------------------------------------|
| 📋 Gateway          | Health, List Providers, List Models                            |
| 🤖 OpenAI           | Query, Chat, Stream, Structured Output, Template Vars, Prefill |
| 🧠 Anthropic        | Query, Chat, Stream, JSON Prefill                              |
| 🦙 Ollama           | Query, Chat, Stream                                            |
| ✨ Google Gemini    | Query, Chat, Template Vars                                     |
| 🌊 Cohere           | Query, Chat, Stream                                            |
| 🤗 HuggingFace      | Query, Chat, Stream                                            |
| 🔄 Failover         | Default chain, Custom chain, All six providers                 |
| 📝 Prompt Templates | Template vars, Raw system_prompt                               |
| 💬 Chat Sessions    | Turn 1, Turn 2, Delete session                                 |

</details>

---

<a id="provider-api-details"></a>
## <span style="color:hsl(45,80%,58%)">19. 🤖 <a name="h-19-provider-api-details"><img src="images/icons/heading/README/19-provider-api-details.svg" height="36" align="middle" alt="Provider API Details"></a></span>

### <span style="color:hsl(182,80%,58%)">OpenAI / Anthropic / Ollama</span>
Implemented via Spring AI `ChatClient` — full guardrail chain, chat memory, streaming, structured output, tool calling.

### <span style="color:hsl(320,80%,58%)">Google Gemini</span>
Uses the Google Generative Language REST API (`v1beta`). System prompts are passed via `systemInstruction` (Gemini's native field). Supports `gemini-1.5-pro-latest`, `gemini-1.5-flash-latest`, `gemini-2.0-flash`, and other Gemini models.

**Required env var:** `GOOGLE_API_KEY`

### <span style="color:hsl(97,80%,58%)">Cohere</span>
Uses the Cohere v2 chat API (`https://api.cohere.com/v2/chat`) with the messages format (system + user turns). Supports `command-r-plus`, `command-r`, `command-light`.

**Required env var:** `COHERE_API_KEY`

### <span style="color:hsl(235,80%,58%)">HuggingFace</span>
Uses the HuggingFace Serverless Inference API with its OpenAI-compatible endpoint (`https://api-inference.huggingface.co/v1/chat/completions`). Works with any model on the HuggingFace Hub that supports the chat completion task (e.g. Mistral, Llama, Qwen, Phi).

**Required env var:** `HUGGINGFACE_API_KEY`

---

<a id="llm-openrouter-module"></a>
## <span style="color:hsl(12,80%,58%)">20. 🤖 <a name="h-20-llm-openrouter-module"><img src="images/icons/heading/README/20-llm-openrouter-module.svg" height="36" align="middle" alt="llm-openrouter Module"></a></span>

A separate, independently runnable module (port `8085`) that talks to
[OpenRouter](https://openrouter.ai) — a single API that routes to many vendors' models, addressed
with vendor-prefixed ids (`openai/gpt-4o`, `anthropic/claude-3.5-sonnet`, `google/gemini-1.5-pro`,
`meta-llama/llama-3.1-70b-instruct`, ...). Unlike `llm-gateway-core`'s multi-provider routing
(separate `ChatModel` per vendor SDK), this module talks to exactly one endpoint — OpenRouter
itself — by pointing Spring AI's OpenAI client at OpenRouter's OpenAI-SDK-compatible base URL.

### <span style="color:hsl(150,80%,58%)">Configuration</span>

<img src="images/tables/README/configuration.webp" width="860" alt="Table: Configuration (OPENROUTER_BASE_URL, OPENROUTER_API_KEY, OPENROUTER_MODEL, OPENROUTER_TEMPERATURE, OPENROUTER_MAX_TOKENS, OPENROUTER_APP_URL, OPENROUTER_APP_TITLE, GATEWAY_AUTH_ENABLED, KEYCLOAK_ISSUER_URI)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Configuration -->
| Env Var                  | Default                                    | Description                                                              |
|--------------------------|--------------------------------------------|--------------------------------------------------------------------------|
| `OPENROUTER_BASE_URL`    | `https://openrouter.ai/api/v1`             | OpenRouter's OpenAI-SDK-compatible endpoint                              |
| `OPENROUTER_API_KEY`     | `sk-or-placeholder`                        | Your OpenRouter API key                                                  |
| `OPENROUTER_MODEL`       | `openai/gpt-4o`                            | Default model (vendor-prefixed)                                          |
| `OPENROUTER_TEMPERATURE` | `0.7`                                      | Sampling temperature                                                     |
| `OPENROUTER_MAX_TOKENS`  | `2048`                                     | Max completion tokens                                                    |
| `OPENROUTER_APP_URL`     | `https://github.com/himansu/llm-gateway`   | Sent as `HTTP-Referer` (OpenRouter app attribution)                      |
| `OPENROUTER_APP_TITLE`   | `LLM Gateway OpenRouter Module`            | Sent as `X-Title`                                                        |
| `GATEWAY_AUTH_ENABLED`   | `true`                                     | Same Keycloak JWT auth as the rest of the platform                       |
| `KEYCLOAK_ISSUER_URI`    | `http://localhost:8081/realms/llm-gateway` | Shared Keycloak realm (started from `llm-gateway-core`'s docker-compose) |

</details>

### <span style="color:hsl(287,80%,58%)">API</span>

```bash
TOKEN=$(curl -s -X POST http://localhost:8081/realms/llm-gateway/protocol/openid-connect/token \
  -d 'grant_type=client_credentials' \
  -d 'client_id=llm-openrouter-client' \
  -d 'client_secret=llm-openrouter-dev-secret' \
  | jq -r .access_token)

curl -X POST http://localhost:8085/openrouter/v1/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"prompt": "Explain recursion in one sentence."}'

# Override the model per request
curl -X POST http://localhost:8085/openrouter/v1/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"prompt": "Explain recursion in one sentence.", "model": "anthropic/claude-3.5-sonnet"}'
```

Response shape matches the rest of the platform — `content`, `model`, `provider`, token usage,
`latency_ms`, `correlation_id` (echoed from `X-Request-ID` if supplied), `error` on failure.

### <span style="color:hsl(65,80%,50%)">Resilience</span>

Wrapped in Resilience4j `@Retry`/`@CircuitBreaker` (instance name `openrouter`, configured in
`llm-openrouter/src/main/resources/application.yaml`) — OpenRouter is a third-party dependency that
can rate-limit or time out, same reasoning as `llm-gateway-core`'s per-provider resilience.

---

<a id="building"></a>
## <span style="color:hsl(202,80%,58%)">21. 🔨 <a name="h-21-building"><img src="images/icons/heading/README/21-building.svg" height="36" align="middle" alt="Building"></a></span>

`mvn` at the repo root builds the whole reactor (both modules). Target one module with `-pl`:

```bash
mvn clean install                              # compile + test, both modules
mvn -pl llm-gateway-core -am clean install      # just llm-gateway-core (+ build its deps)
mvn -pl llm-openrouter -am clean install        # just llm-openrouter

mvn -pl llm-gateway-core spring-boot:run        # run llm-gateway-core locally
mvn -pl llm-openrouter spring-boot:run          # run llm-openrouter locally

mvn clean package -DskipTests
java -jar llm-gateway-core/target/llm-gateway-core-*.jar
java -jar llm-openrouter/target/llm-openrouter-*.jar
```

CI (`.github/workflows/ci.yml`) installs the parent POM chain, runs `mvn spotless:check`, then
`mvn clean verify -DskipITs` on every push.

**Known issue:** Swagger UI loads at `/llm/v1/swagger-ui.html` (and `/openrouter/v1/swagger-ui.html`),
but generating the OpenAPI document (`/llm/v1/api-docs`, `/openrouter/v1/v3/api-docs`) never
completes with the current springdoc on WebFlux with a `spring.webflux.base-path`. It predates the
Spring Boot 4.1.1 upgrade; the API tables in section 12 are the reference meanwhile.

### <span style="color:hsl(340,80%,58%)">Code formatting (Spotless)</span>

Java sources are auto-formatted with [Spotless](https://github.com/diffplug/spotless) +
Google Java Format, checked on every `mvn verify`:

```bash
mvn spotless:check   # fails the build if files aren't formatted
mvn spotless:apply   # reformats in place
```

> google-java-format uses internal `javac` APIs, so a formatter release can lag behind a new JDK.
> The Spotless 3.10.3 default used here runs on JDK 27, the JDK this project builds with, and CI
> runs `spotless:check` on Temurin 27. On JDK 27 Spotless prints a
> `sun.misc.Unsafe::staticFieldBase` deprecation warning, which is harmless. If a future JDK
> breaks the formatter, run it under an older JDK: the formatted output is plain Java source, so
> that only changes which JDK runs the formatter, not which JDK compiles or runs the app.

### <span style="color:hsl(117,80%,58%)">Dependency vulnerability scanning (OWASP)</span>

Not part of the default build (needs network access to the NVD feed, ideally with an
`NVD_API_KEY`):

```bash
mvn -P security-scan verify
# report: target/dependency-check-report.html
```

### <span style="color:hsl(255,80%,58%)">Docker image</span>

The root `Dockerfile` builds one module at a time, selected via the `MODULE` build-arg
(defaults to `llm-gateway-core`):

```bash
# llm-gateway-core
docker build -t llm-gateway-core:local \
  --build-arg MODULE=llm-gateway-core --build-arg PORT=8080 \
  --secret id=maven_settings,src=$HOME/.m2/settings.xml .
docker run -p 8080:8080 --env-file .env llm-gateway-core:local

# llm-openrouter
docker build -t llm-openrouter:local \
  --build-arg MODULE=llm-openrouter --build-arg PORT=8085 \
  --build-arg HEALTHCHECK_PATH=/openrouter/v1/actuator/health/readiness \
  --secret id=maven_settings,src=$HOME/.m2/settings.xml .
docker run -p 8085:8085 --env-file .env llm-openrouter:local
```

The build stage resolves the private `super-pom`/`learning-bom` parent from your configured
Maven repository — pass it in via the `maven_settings` BuildKit secret, not baked into the image.

---

<a id="technology-deep-dive"></a>
## <span style="color:hsl(32,80%,58%)">22. 🧰 <a name="h-22-technology-deep-dive"><img src="images/icons/heading/README/22-technology-deep-dive.svg" height="36" align="middle" alt="Technology Deep Dive"></a></span>

A plain-English explanation of every technology in this repo — what it is and exactly how this project uses it.

---

### <span style="color:hsl(170,80%,58%)">Spring Boot 4 + Spring WebFlux</span>

**What it is:** Spring Boot is an opinionated Java framework for building production-ready applications with minimal configuration. Spring WebFlux is its reactive, non-blocking web layer built on Project Reactor.

**How it's used here:** The entire gateway is reactive. Every HTTP handler (`LlmHandler`) returns `Mono<ServerResponse>` instead of a plain object, which means the server thread is never blocked waiting for an LLM response, Redis, or Postgres. A single thread can serve thousands of concurrent requests while all the I/O happens asynchronously. The reactive pipeline looks like:

```
HTTP request → WebFlux router → LlmHandler → boundedElastic scheduler
                                                    │
                                        (blocking LLM call offloaded here)
                                                    │
                                              Mono<LlmResponse> → HTTP response
```

---

### <span style="color:hsl(307,80%,58%)">Spring AI</span>

**What it is:** Spring AI is the official Spring abstraction over LLM providers — it gives a single `ChatClient` interface regardless of which model you're calling.

**How it's used here:** Each provider (OpenAI, Anthropic, Ollama, etc.) is autowired as a `ChatClient` bean. Spring AI also powers the advisor chain (toxicity filter, PII redaction, memory, metrics) that wraps every `ChatClient` call. Switching a provider is a config change, not a code change.

---

### <span style="color:hsl(85,80%,58%)">Keycloak</span>

**What it is:** An open-source identity and access management server (originally a JBoss/Red Hat project) implementing OAuth2/OIDC — issues, signs, and validates JWT access tokens against realms, clients, users, and roles.

**How it's used here:** Spring Security's OAuth2 **resource server** support (`spring-boot-starter-oauth2-resource-server`) validates every incoming `Authorization: Bearer <jwt>` against Keycloak's JWKS endpoint — the gateway never talks to Keycloak synchronously per-request beyond that signature check, and never stores credentials itself. `docker-compose.yml` runs Keycloak in dev mode and imports the `llm-gateway` realm (`docker/keycloak/llm-gateway-realm.json`) automatically. See [Security — Keycloak / OAuth2 Authentication](#security--keycloak--oauth2-authentication) for the full flow.

---

### <span style="color:hsl(222,80%,58%)">PostgreSQL 19</span>

**What it is:** A relational database.

**How it's used here:** Stores the API key registry — a table of SHA-256 hashed keys used to authenticate gateway callers when `GATEWAY_AUTH_ENABLED=true`. Flyway manages the schema. At runtime the gateway uses R2DBC (reactive) to query the table; Flyway uses a separate blocking JDBC connection only at startup.

---

### <span style="color:hsl(360,80%,58%)">pgAdmin 4</span>

**What it is:** A web-based GUI for PostgreSQL.

**How it's used here:** Runs at **http://localhost:5050** in Docker desktop mode (no login required). Use it to browse the `postgres` database, inspect the `request_log` audit table, run ad-hoc SQL, and monitor query activity during development.

```
Browser → pgAdmin :5050 → host.docker.internal:5432 (the PostgreSQL of the machine)
```

To connect: Register Server → Host: `host.docker.internal`, Port: `5432`, DB: `postgres`, User/Pass: `admin`.

---

### <span style="color:hsl(137,80%,58%)">Redis</span>

**What it is:** An in-memory key-value store used as a cache and message broker.

**How it's used here — two roles:**

1. **Prompt cache** — before calling any LLM, the facade checks Redis for an identical prompt (SHA-256 keyed). A cache hit returns the stored response instantly, skipping the LLM entirely. TTL is configurable via `LLM_CACHE_TTL_MINUTES`.

2. **Chat memory** — multi-turn `/chat` conversations store their history in Redis (via Spring AI's `ChatMemoryRepository`). Each session is keyed by `session_id` and expires after `LLM_CHAT_MEMORY_TTL_HOURS`.

```
POST /chat  →  Redis GET session:{id}   (load history)
            →  LLM call with history
            →  Redis SET session:{id}   (save updated history)
```

---

### <span style="color:hsl(275,80%,58%)">RedisInsight</span>

**What it is:** A web-based GUI for Redis, built by Redis Ltd.

**How it's used here:** Runs at **http://localhost:5540**. Connect with Host: `redis`, leave username/password blank. Use it to inspect cached prompts, browse chat session keys, monitor memory usage, and watch live commands during debugging.

---

### <span style="color:hsl(52,80%,50%)">Flyway</span>

**What it is:** A database migration tool — it tracks and applies versioned SQL scripts to keep your schema in sync with the application.

**How it's used here:** On every application startup, Flyway connects via JDBC (separate from the R2DBC runtime connection) and runs any pending scripts from `llm-gateway-core/src/main/resources/db/migration/`. The migration history is stored in `flyway_schema_history_gateway`. This ensures the `request_log` table and any future schema changes are applied automatically in every environment.

---

### <span style="color:hsl(190,80%,58%)">R2DBC</span>

**What it is:** Reactive Relational Database Connectivity — a non-blocking alternative to JDBC for relational databases.

**How it's used here:** `RequestLogService` uses R2DBC's reactive PostgreSQL driver to write audit rows to the `request_log` table without blocking a thread. This keeps the full request pipeline reactive. Authentication itself no longer touches Postgres at all — JWT validation happens entirely against Keycloak's JWKS, with no database round-trip.

---

### <span style="color:hsl(327,80%,58%)">Resilience4j</span>

**What it is:** A lightweight fault-tolerance library for Java — provides circuit breaker, retry, rate limiter, and bulkhead patterns.

**How it's used here — three patterns:**

<img src="images/tables/README/how-it-s-used-here-three-patterns.webp" width="700" alt="Table: How it's used here — three patterns (Circuit Breaker, Circuit Breaker, Retry, Rate Limiter)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: How it's used here — three patterns -->
| Pattern             | Instance             | What it protects                                                           |
|---------------------|----------------------|----------------------------------------------------------------------------|
| **Circuit Breaker** | `llm-gateway`        | Wraps LLM provider calls — opens after 50% failure rate, pauses for 30s    |
| **Circuit Breaker** | `guardrails-service` | Wraps the LangServe sidecar call — opens after 50% failure, pauses for 20s |
| **Retry**           | `llm-gateway`        | Retries failed LLM calls up to 3× with exponential backoff (2s→4s→8s)      |
| **Rate Limiter**    | `llm-gateway`        | 60 requests/minute per gateway instance                                    |

</details>

When the guardrails circuit is open the gateway either fails-open (continues without remote validation) or fails-closed (rejects the request) based on `LLM_EXTERNAL_GUARDRAILS_FAIL_OPEN`.

---

### <span style="color:hsl(105,80%,58%)">Micrometer + OpenTelemetry (OTEL)</span>

**What it is:** Micrometer is a metrics facade for JVM apps (like SLF4J but for metrics). OpenTelemetry is the industry standard for distributed tracing and telemetry.

**How it's used here:**

<ul>

- **Metrics** — `LlmMetricsService` uses Micrometer to emit counters and histograms (`llm_provider_calls_total`, `llm_request_latency_seconds`, etc.). The Micrometer Prometheus registry exposes them at `/llm/v1/actuator/prometheus`.
- **Traces** — the `micrometer-tracing-bridge-otel` library connects Micrometer's tracing API to the OpenTelemetry SDK, which exports spans to Tempo via OTLP HTTP (`http://tempo:4318/v1/traces`). Every request gets a `traceId` that appears in logs and in Tempo.

</ul>

---

### <span style="color:hsl(242,80%,58%)">Prometheus</span>

**What it is:** An open-source metrics collection and alerting system. It scrapes HTTP endpoints for metrics data.

**How it's used here:** Configured in `observability/prometheus.yml` to scrape the gateway's `/llm/v1/actuator/prometheus` endpoint every 15 seconds. Stores the time-series data and makes it queryable via PromQL. Grafana reads from Prometheus to build dashboards.

```
Spring Boot app :8080/llm/v1/actuator/prometheus
        ↑  (scrape every 15s)
   Prometheus :9090
        ↑  (PromQL queries)
   Grafana :3000
```

---

### <span style="color:hsl(20,80%,58%)">Grafana Tempo</span>

**What it is:** A distributed tracing backend — stores and queries traces from instrumented applications.

**How it's used here:** The gateway sends every request trace to Tempo over OTLP HTTP on port `4318`. Each trace is a tree of spans — one span per significant operation (guardrails check, Redis lookup, LLM call, etc.) with its own start time, duration, and tags. In Grafana you can paste a `traceId` from a log line and see the full waterfall of that request, making it easy to identify exactly which step was slow.

```
LLM Gateway  →  OTLP/HTTP :4318  →  Tempo :3200  →  Grafana (flame graph / waterfall)
```

---

### <span style="color:hsl(157,80%,58%)">Grafana Loki</span>

**What it is:** A log aggregation system designed to work alongside Prometheus and Tempo. Unlike Elasticsearch, Loki indexes only log labels (not the full text), making it very storage-efficient.

**How it's used here:** Application logs are shipped to Loki and queryable in Grafana using LogQL. Because every log line includes `traceId` and `spanId`, you can jump directly from a Grafana trace span to the exact log lines emitted during that span — correlating traces and logs in one place.

---

### <span style="color:hsl(295,80%,58%)">Grafana</span>

**What it is:** An open-source observability platform for visualising metrics, logs, and traces.

**How it's used here:** Runs at **http://localhost:3000** (admin/admin). Provisioned automatically with three datasources (Prometheus, Tempo, Loki) and the pre-built LLM Gateway dashboard. The dashboard shows:

<ul>

- Request rate and error rate per provider
- p50/p95/p99 latency histograms
- Cache hit rate
- Guardrail rejection rate
- Circuit breaker state
- JVM memory and GC metrics

</ul>

---

### <span style="color:hsl(72,80%,58%)">LangChain + LangServe</span>

**What it is:** LangChain is a Python framework for building LLM pipelines. LangServe is its REST deployment layer — it wraps any LangChain `Runnable` as a FastAPI service with standard `invoke`, `batch`, `stream`, and `playground` endpoints.

**How it's used here:** The `guardrails-service/` sidecar runs a FastAPI + LangServe app that the Java gateway calls before every LLM request. It runs a pipeline of checks (prompt injection, toxicity, PII masking, blocked topics, optional LLM-as-judge) and returns a structured result. The Java gateway calls `POST /guardrails/invoke`; the playground at `/guardrails/playground` lets you test prompts manually in a browser.

---

### <span style="color:hsl(210,80%,58%)">FastAPI + Uvicorn</span>

**What it is:** FastAPI is a modern Python web framework with automatic OpenAPI docs and Pydantic validation. Uvicorn is its ASGI server.

**How it's used here:** Powers the guardrails sidecar alongside LangServe. The legacy `/v1/validate` and `/health` endpoints are plain FastAPI routes; the LangServe routes (`/guardrails/*`) are added on top of the same `FastAPI` app instance.

---

### <span style="color:hsl(347,80%,58%)">Docker Compose</span>

**What it is:** A tool for defining and running multi-container Docker applications from a single YAML file.

**How it's used here:** `docker-compose.yml` defines 8 services as a local development stack. Services reference each other by name (e.g. Prometheus, Grafana and Redis). PostgreSQL is installed on the machine itself, and pgAdmin reaches it as `host.docker.internal`.


<a id="changelog--runtime-migration-notes"></a>
## <span style="color:hsl(125,80%,58%)">23. 📋 <a name="h-23-changelog-runtime-migration-notes"><img src="images/icons/heading/README/23-changelog-runtime-migration-notes.svg" height="36" align="middle" alt="Changelog &amp; Runtime Migration Notes"></a></span>

### <span style="color:hsl(262,80%,58%)">What's New (v2.4)</span>

Split into a multi-module Maven reactor and added an OpenRouter-backed module:

<img src="images/tables/README/split-into-a-multi-module-maven-reactor-and-added.webp" width="860" alt="Table: Split into a multi-module Maven reactor and added an OpenRouter-backed module (1, 2, 3, 4, 5)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Split into a multi-module Maven reactor and added an OpenRouter-backed module -->
| #   | Category          | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|-----|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | **Restructuring** | The single-module `llm-gateway` project is now a thin aggregator (`packaging=pom`) over two child modules: `llm-gateway-core` (all the existing code, unchanged behavior) and the new `llm-openrouter`.                                                                                                                                                                                                                                                                                        |
| 2   | **Feature**       | Added `llm-openrouter` — a reactive Spring AI service that calls [OpenRouter](https://openrouter.ai)'s OpenAI-SDK-compatible API (`POST /openrouter/v1/chat`), with per-request model override (OpenRouter's vendor-prefixed ids, e.g. `anthropic/claude-3.5-sonnet`), Resilience4j retry/circuit-breaker, and the same Keycloak JWT resource-server auth as every other service on the platform.                                                                                              |
| 3   | **Infra**         | Added `llm-openrouter-client` to the shared Keycloak realm (`docker/keycloak/llm-gateway-realm.json`).                                                                                                                                                                                                                                                                                                                                                                                         |
| 4   | **Build hygiene** | Stopped hardcoding third-party version numbers directly in module `pom.xml` files. `springdoc-openapi-starter-webflux-ui`'s version now comes from `learning-bom`'s `dependencyManagement` (a property + import, like every other managed dependency); `spotless-maven-plugin` and `org.owasp:dependency-check-maven`'s versions now come from `super-pom`'s `pluginManagement` (mirroring the existing `jacoco-maven-plugin` pattern). Module `pom.xml`s declare these without a `<version>`. |
| 5   | **Docker**        | The root `Dockerfile` is now parametrized by a `MODULE` build-arg (`llm-gateway-core` \| `llm-openrouter`), mirroring `llm-chat`'s multi-module Dockerfile pattern.                                                                                                                                                                                                                                                                                                                            |

</details>

---

### <span style="color:hsl(40,80%,58%)">What's New (v2.3)</span>

Authentication moved from a custom X-API-Key/Postgres mechanism to Keycloak-issued OAuth2 JWTs:

<img src="images/tables/README/what-s-new-v2-3.webp" width="860" alt="Table: What's New (v2.3) (1, 2, 3, 4, 5, 6, 7)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: What's New (v2.3) -->
| #   | Category      | Change                                                                                                                                                                                                                                                                                                                                           |
|-----|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | **Breaking**  | `X-API-Key` header auth is **removed**. Every protected request now needs `Authorization: Bearer <jwt>`, where the JWT is issued by Keycloak.                                                                                                                                                                                                    |
| 2   | **Security**  | `SecurityConfig` now configures `oauth2ResourceServer().jwt(...)` with a custom `JwtAuthenticationConverter` that maps Keycloak's `realm_access.roles` claim to `ROLE_*` authorities (Keycloak doesn't use the standard `scope` claim Spring Security reads by default).                                                                         |
| 3   | **Removed**   | `ApiKeyService`, `AdminHandler`, and the `/admin/keys` CRUD endpoints are gone — there's no key registry to administer anymore; identity and lifecycle live in Keycloak.                                                                                                                                                                         |
| 4   | **Database**  | Added `V4__drop_api_keys.sql` — drops the now-unused `api_keys` table (existing `V1`/`V2` migrations are left untouched per Flyway convention; history isn't rewritten).                                                                                                                                                                         |
| 5   | **Infra**     | Added a `keycloak` service to `docker-compose.yml` (`quay.io/keycloak/keycloak`, dev mode, realm auto-imported from `docker/keycloak/llm-gateway-realm.json`) so OAuth2 works out of the box locally.                                                                                                                                            |
| 6   | **Config**    | `spring.security.oauth2.resourceserver.jwt.issuer-uri` added, defaulting to the local Keycloak realm; override with `KEYCLOAK_ISSUER_URI` for any other deployment.                                                                                                                                                                              |
| 7   | **Known gap** | `RequestLogService` audit rows still don't capture caller identity — `LlmGatewayFacade` has always passed `client_id = null` to the audit log (pre-existing, not introduced here). Wiring the JWT subject/`preferred_username` claim into the audit log is a natural follow-up now that every caller is authenticated, but is out of scope here. |

</details>

---

### <span style="color:hsl(177,80%,58%)">What's New (v2.2)</span>

A Spring AI 2.0 alignment review plus a best-practices pass:

<img src="images/tables/README/a-spring-ai-2-0-alignment-review-plus-a-best-pract.webp" width="860" alt="Table: A Spring AI 2.0 alignment review plus a best-practices pass (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: A Spring AI 2.0 alignment review plus a best-practices pass -->
| #   | Category                 | Change                                                                                                                                                                                                                                                                                                                  |
|-----|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | **Spring AI 2.0 review** | Audited every custom abstraction against Spring AI 2.0 out-of-box features (ChatClient/Advisors, `MessageChatMemoryAdvisor`, `@Tool`, `EmbeddingModel`, `ImageModel`, `PromptTemplate`, `.entity()` structured output). Verdict: the codebase already uses these idiomatically — there was very little left to replace. |
| 2   | **Cleanup**              | Removed `PromptGuardAdvisor` — it was a pure pass-through that only logged prompt length; injection sanitization already happens upstream in `LlmGatewayFacade`. The advisor chain is now 8 steps, not 9.                                                                                                               |
| 3   | **API versioning**       | Base path changed from `/llm` to `/llm/v1` (`spring.webflux.base-path`) so a future breaking v2 can coexist.                                                                                                                                                                                                            |
| 4   | **Security**             | `gateway.cors.allowed-origins` was defined in config but never wired to anything — added a `CorsConfigurationSource` bean so it actually takes effect.                                                                                                                                                                  |
| 5   | **Docs**                 | Functional routes (`LlmRouterConfig`) are now annotated with springdoc `@RouterOperation`/`@Operation`, so Swagger UI shows real summaries/descriptions/schemas instead of a bare skeleton.                                                                                                                             |
| 6   | **Observability**        | Added k8s-style actuator health groups — `/actuator/health/readiness` (Redis + R2DBC) and `/actuator/health/liveness`.                                                                                                                                                                                             |
| 7   | **Containerization**     | Added a multi-stage `Dockerfile` (non-root user, `HEALTHCHECK`) and `.dockerignore` for the main app — previously only the guardrails sidecar had one.                                                                                                                                                                  |
| 8   | **Security tooling**     | Added OWASP `dependency-check-maven`, opt-in via `mvn -P security-scan verify` (kept out of the default build — needs network/NVD access).                                                                                                                                                                              |
| 9   | **Code quality**         | Added Spotless + Google Java Format, checked on every `mvn verify`.                                                                                                                                                                                                                                                     |
| 10  | **CI**                   | `.github/workflows/ci.yml` now also runs `spotless:check`, a non-blocking OWASP scan job, and a non-blocking Docker build validation job.                                                                                                                                                                               |

</details>

---

### <span style="color:hsl(315,80%,58%)">What's New (v2.1)</span>

Security, correctness, and feature improvements:

<img src="images/tables/README/security-correctness-and-feature-improvements.webp" width="814" alt="Table: Security, correctness, and feature improvements (1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Security, correctness, and feature improvements -->
| #   | Category        | Change                                                                                                                                       |
|-----|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | **Security**    | Auth is now **enabled by default** — set `GATEWAY_AUTH_ENABLED=false` only for local dev                                                     |
| 2   | **Security**    | Redis password enforced — `REDIS_PASSWORD` defaults to `gatewayredis` in both app and Docker Compose                                         |
| 3   | **Security**    | X-Forwarded-For only trusted from configured `GATEWAY_TRUSTED_PROXIES` (prevents IP spoofing)                                                |
| 4   | **Security**    | Dev seed keys in `V2__seed_api_keys.sql` carry a hard ROTATE warning                                                                         |
| 5   | **Bug fix**     | `GlobalExceptionHandler` was a `@RestControllerAdvice` that never fired for functional routes — replaced with a proper `WebExceptionHandler` |
| 6   | **Bug fix**     | `RedisChatMemoryRepository.findConversationIds()` used blocking `KEYS *` — replaced with non-blocking `SCAN` cursor                          |
| 7   | **Bug fix**     | `LlmResponse.response` (duplicate of `content`, never populated) removed                                                                     |
| 8   | **Bug fix**     | `CompletableFuture.supplyAsync` in auto-failover used ForkJoinPool — replaced with `Mono.fromCallable().subscribeOn(boundedElastic)`         |
| 9   | **Reliability** | `Hooks.enableAutomaticContextPropagation()` called at startup — MDC values (traceId, requestId) now survive Reactor scheduler hops           |
| 10  | **Reliability** | Streaming handler now runs the inbound guardrail chain, enforces a per-stream timeout, and returns structured error events on failure        |
| 11  | **Performance** | `LlmMetricsService` pre-registers counters/timers at startup instead of rebuilding on every request                                          |
| 12  | **Feature**     | `POST /llm/v1/embed` — vector embedding endpoint (OpenAI `text-embedding-3-small` by default)                                                |
| 13  | **Feature**     | Admin API key management — `GET/POST /llm/v1/admin/keys`, `PATCH/DELETE /llm/v1/admin/keys/{id}`                                             |
| 14  | **Feature**     | Audit log — every request persisted to `request_log` table (prompt hash, provider, tokens, latency; raw prompt never stored)                 |
| 15  | **Feature**     | `GET /llm/v1/models` now returns the **configured** default model per provider, not a hardcoded list                                         |
| 16  | **Docs**        | Swagger UI available at `/llm/v1/swagger-ui.html` (via `springdoc-openapi-starter-webflux-ui`)                                               |
| 17  | **Config**      | `GATEWAY_TRUSTED_PROXIES` and `LLM_STREAM_TIMEOUT_SECONDS` added                                                                             |

</details>

---

### <span style="color:hsl(92,80%,58%)">Runtime: Java 27, Spring AI 2.0.2</span>

Both versions come from `super-pom` 1.2.2 / `learning-bom` 3.1.1; this repo overrides neither. CI and the Dockerfiles use JDK 27.

<ul>

- `LlmGatewayIntegrationTest` needs a Docker daemon (Testcontainers Postgres and Redis). For a quick unit-only pass: `mvn test -Dtest='!LlmGatewayIntegrationTest'`.
- The R2DBC service connection needs the Testcontainers R2DBC module (`testcontainers-r2dbc`) on the test classpath, not only the JDBC `testcontainers-postgresql`; without it the context fails with `NoClassDefFoundError: org/testcontainers/r2dbc/R2DBCDatabaseContainer`.

</ul>

---