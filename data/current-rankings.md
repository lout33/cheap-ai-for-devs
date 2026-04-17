# Current Rankings

Editorial snapshot for **Cheap AI for Devs**.

This file answers a practical question:

> if you had to choose today, what looks proven, what is rising, and what should stay on watchlist?

Last updated: 2026-04-02

## How to read this snapshot

- **Proven** = strong repeated community signal + verification support
- **Rising** = real momentum, but still early
- **Watchlist** = promising, but not stable enough yet
- **High-risk** = useful, but trust/billing/coverage problems matter
- **Declining** = still relevant, but the value story is weakening

This is not a permanent leaderboard.

It is a **time-bound editorial ranking** based on:

1. Reddit and X usage signals
2. official pricing / program pages
3. benchmark sanity checks
4. editorial judgment

For the shortest raw social evidence trail behind this snapshot, see:

- [`exact-post-index.md`](./exact-post-index.md)

---

## Model / provider snapshot

### Throughput picks

| Rank | Entry | Status | Why it is here now | Main risk |
|---|---|---|---|---|
| 1 | **DeepSeek V3.2** | **Proven** | Strongest cheap serious default in current repo data; matches the social pattern of “cheap by default, premium when necessary” | trust/compliance concerns still matter for some teams |
| 2 | **OpenAI GPT-5.4 mini** | **Proven** | Best cheap-ish closed-model default for teams that want stronger ecosystem trust | still much pricier than true value-first options |
| 3 | **Qwen** | **Rising** | Strongest under-covered value-model candidate by social adoption, with real local and hosted use signal | benchmark evidence is good but not the strongest on the most dev-agent-relevant comparisons |
| 4 | **Groq + GPT-OSS** | **Rising** | Strong speed-per-dollar story and good fit for high-throughput workflows | quality ceiling remains below top premium closed models |
| 5 | **Fireworks** | **Rising** | Strong breadth for serious open-model usage; good platform choice when one-provider standardization matters | less clear single “hero” default than DeepSeek or GPT-5.4 mini |
| 6 | **OpenRouter** | **Rising** | Strong routing/fallback relevance in social signal; fits the multi-model strategy users actually describe | not the cheapest direct path and easy to misuse if you chase too many models |
| 7 | **GLM** | **Rising** | Credible replacement/pilot candidate with cleaner official pricing, real builder signal, and encouraging terminal-agent evidence | timeout/support/ops trust concerns remain a real drag |
| 8 | **MiniMax** | **Rising** | Real role-player for cheap tool-heavy loops and throughput sessions | not trusted enough yet for deep primary use |

### Judgment picks

| Rank | Entry | Status | Why it is here now | Main risk |
|---|---|---|---|---|
| 1 | **Anthropic Sonnet 4.6 / Claude family** | **Proven** | Still the clearest premium trust/judgment pick in the current evidence for planning, debugging, and hard multi-file work | repeated cost, limit, and trust-decay complaints are real |
| 2 | **OpenAI GPT-5.4 family** | **Rising** | Stronger closed-model default and credible judgment fallback for teams that want reliability plus ecosystem fit | may lose value fast if premium price is not justified in real workflows |
| 3 | **Google Gemini 3.1 / 2.5 family** | **Watchlist** | Attractive multimodal + long-context story and frequent use in routing stacks | social trust is still more mixed than the pricing story |

### Speed picks

| Rank | Entry | Status | Why it is here now | Main risk |
|---|---|---|---|---|
| 1 | **Groq** | **Proven** | Best speed-first option in current repo data | quality tradeoff still matters |
| 2 | **Cerebras Code Pro / Max** | **Rising** | Interesting economics for heavy coding subscription use | subscription comparison is harder than direct token pricing |

### Specialist picks

| Rank | Entry | Status | Why it is here now | Main risk |
|---|---|---|---|---|
| 1 | **Voyage AI** | **Proven** | Best retrieval/rerank specialist in current evidence set | not relevant if you only need chat/coding |
| 2 | **Cohere** | **Watchlist** | Still relevant in multilingual / enterprise retrieval | not a top cheap coding hero entry |

### Watchlist models / providers

These are interesting, but not stable enough to headline higher yet.

- **Gemma 4** — strong launch excitement on X, but not enough stable long-session developer evidence yet
- **Together AI** — useful breadth, but weaker current hero-case than Fireworks or OpenRouter routing
- **Kimi** — promising value candidate, but service/load trust is still less stable than Qwen or GLM
- **MiniMax / GLM class** — now moved out of generic watchlist and into active ranking with caveats

### Benchmark-backed correction to the social picture

The benchmark layer changes the raw social read in a few important ways:

- **DeepSeek** remains the strongest benchmark-backed coding/reasoning case in the cluster
- **Qwen** has strong adoption signal, but benchmark evidence is more mixed than the social buzz
- **Kimi** and **MiniMax** have stronger benchmark cases for agentic workflows than the repo originally showed
- **GLM** looks stronger in terminal-agent contexts than its earlier repo treatment suggested, but public auditability is still weaker

---

## Credit-program snapshot

### Most actionable for generic founders

| Rank | Program | Status | Why it is here now | Main risk |
|---|---|---|---|---|
| 1 | **AWS Activate Founders** | **Proven** | Lowest-friction obvious starting point for many founders | larger upside usually requires provider/partner route |
| 2 | **Google for Startups — Start tier** | **Proven** | Strong practical path if your stack already fits GCP / Gemini / Vertex | higher-value tiers are more gated |
| 3 | **Microsoft for Startups** | **Rising** | High upside and still important enough to pursue | support / policy / coverage confusion are recurring risks |
| 4 | **Azure startup credit offer** | **Proven** | Straightforward early Azure entry point | easy to assume too much coverage |
| 5 | **Modal for Startups** | **Rising** | Strong if GPU-heavy workloads are central to the product | less useful if Modal is not core infrastructure |

### High-upside but gated

| Program | Status | Why it is here now | Main risk |
|---|---|---|---|
| **Fireworks for Startups** | **Watchlist** | relevant for VC-backed model-infra startups | not generic-founder friendly |
| **Anthropic for Startups** | **Watchlist** | potentially high value if Claude is central and VC connections exist | VC-partner gating |
| **MongoDB for Startups** | **Rising** | useful if Atlas/vector/retrieval stack is core | value depends heavily on stack fit |

### Coverage-risky or unclear

| Program | Status | Why it is here now | Main risk |
|---|---|---|---|
| **OpenAI for Startups** | **Watchlist** | important enough to monitor | public amount and practical value are still too unclear |
| **Any cloud-platform partner-model path** | **High-risk** | convenient UI often makes founders assume coverage | partner / marketplace billing confusion is the biggest trap |

---

## Biggest current truths

### 1. The repo should not rank one universal winner

The strongest current pattern is still:

- **cheap for throughput**
- **premium for judgment**

### 1b. The value-model cluster is more real than the repo originally showed

Qwen, GLM, MiniMax, and Kimi should not be treated as vague social mentions anymore.

- **Qwen** now looks like the strongest move-up candidate
- **GLM** looks good enough for cautious pilot status
- **MiniMax** looks useful as a cheap throughput fallback
- **Kimi** still looks more promising than proven

### 2. Trust is what keeps premium models alive

Premium models are not surviving because they are merely “smarter.”

They survive because users still pay for:

- better judgment
- fewer loops
- safer multi-file work
- better debugging under ambiguity

### 3. Startup-credit risk lives at the coverage layer

The biggest founder mistake is still assuming:

> if it appears inside the cloud UI, the credits must cover it

That assumption repeatedly fails.

## Exact social evidence behind this snapshot

Use these source files when you want to challenge or re-score the snapshot:

- [`exact-post-index.md`](./exact-post-index.md) — shortest raw-link path
- [`reddit-source-pack.md`](./reddit-source-pack.md) — deeper Reddit thread trail
- [`x-source-pack.md`](./x-source-pack.md) — deeper X post trail

---

## What would change next week’s rankings

### Move up quickly if:

- multiple builders switch to the same tool/model with concrete reasons
- daily-driver language keeps appearing
- shipped-output posts repeat across sources

### Move down quickly if:

- repeated quota pain shows up in unchanged workflows
- trust-decay complaints become common
- users explicitly switch away after bad reliability or token-burn experiences

### Keep on watchlist if:

- launch hype is strong but daily use is thin
- the tool is mostly described as fallback, not default
- there is excitement without long-session trust yet

---

## Source files behind this snapshot

- [`exact-post-index.md`](./exact-post-index.md)
- [`ranking-framework.md`](./ranking-framework.md)
- [`reddit-source-pack.md`](./reddit-source-pack.md)
- [`x-source-pack.md`](./x-source-pack.md)
- [`value-model-benchmarks.md`](./value-model-benchmarks.md)
- [`cheap-high-quality-ai-options.md`](./cheap-high-quality-ai-options.md)
- [`founder-startup-credits.md`](./founder-startup-credits.md)
- [`social-signals.md`](./social-signals.md)
