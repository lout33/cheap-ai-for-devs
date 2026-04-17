# Cheap + High-Quality AI Options

> Seed dataset for the first version of **Cheap AI for Devs**.
>
> Verification rule: prefer official pricing pages. Prices and terms change often, so every entry should be treated as time-sensitive.

Last updated: 2026-04-02

## Recommended Seed Entries

| Provider | Provider Type | Category | Best Pick(s) | Best For | Pricing Unit | Verified Pricing Snapshot | Quality Signal | Quality Source | Why It Matters | When To Use | When Not To Use | Last Checked | Official Source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DeepSeek | direct | cheap default API | `deepseek-chat`, `deepseek-reasoner` | Cheap serious coding, chat, agents | per 1M tokens | `deepseek-chat`: $0.28 input / $0.42 output / $0.028 cache hit | Strong value-tier intelligence in third-party tracking | Artificial Analysis model leaderboard | Probably the clearest cheap-with-real-capability default | High-volume coding/chat where cost matters most | You need premium trust/compliance posture or top-end hardest-task accuracy | 2026-04-02 | https://api-docs.deepseek.com/quick_start/pricing |
| OpenAI | direct | cheap closed model | GPT-5.4 mini, GPT-5.4 nano | Reliable production defaults, coding, agents | per 1M tokens | mini: $0.75 / $4.50, nano: $0.20 / $1.25, Batch API -50% | OpenAI positions GPT-5.4 mini strongly for coding/subagents; broader GPT-5.4 family has strong third-party quality signal | OpenAI model announcement + Artificial Analysis | Best cheap-ish closed-model default if you want safer ecosystem/reliability | You want strong coding quality without going full premium | Lowest possible cost is the main goal | 2026-04-02 | https://openai.com/api/pricing/ |
| Anthropic | direct | premium coding model | Sonnet 4.6, Haiku 4.5 | Premium coding and higher-quality agent work | per 1M tokens | Sonnet 4.6: $3 / $15, Haiku 4.5: $1 / $5, Batch -50% | Strong premium-tier quality signals across coding and general model rankings | Artificial Analysis + vendor model pages | Important benchmark for “worth paying more?” decisions | Coding quality matters more than raw spend | You are optimizing for cheap-first usage | 2026-04-02 | https://claude.com/pricing#api |
| Google Gemini API | direct | long-context / multimodal | Gemini 3.1 / 2.5 family | Long-context, multimodal, search-grounded apps | mixed official pricing modes | Batch API -50%, Google Search grounding $14/1k queries, file-search embeddings $0.15/M, Gemini 3.1 Flash Live text $0.75 / $4.50 | Strong third-party intelligence/perf signals for Gemini 3 family | Artificial Analysis + Google model/pricing pages | Strong option when multimodal + search + context matter together | Search-grounded apps, long docs, multimodal flows | You need a simpler single-row text-only pricing story | 2026-04-02 | https://ai.google.dev/gemini-api/docs/pricing?hl=en |
| Groq | direct | fast open-model serving | GPT-OSS 120B, GPT-OSS 20B, Llama 4 Scout | Ultra-fast chat/coding on open models | per 1M tokens | GPT-OSS 120B: $0.15 / $0.60, GPT-OSS 20B: $0.075 / $0.30, Llama 4 Scout: $0.11 / $0.34 | Official speed claims are unusually strong; third-party sources also support the speed/value profile | Groq models docs + Artificial Analysis | Best “speed per dollar” option here | Latency-sensitive agents, high-throughput tooling | You need top closed-model quality | 2026-04-02 | https://groq.com/pricing |
| Fireworks | direct | open-model platform | GPT-OSS 120B/20B, DeepSeek V3 family, MiniMax M2 | Production open-model infra, agents, embeddings | per 1M tokens | GPT-OSS 120B: $0.15 / $0.60, GPT-OSS 20B: $0.07 / $0.30, DeepSeek V3 family: $0.56 / $1.68, embeddings from $0.008/M | Strong provider breadth; useful for open-model production stacks | Official pricing + model/platform coverage | One of the better “many serious open models in one place” providers | Standardizing on one open-model provider | You only need one cheapest model, not provider breadth | 2026-04-02 | https://fireworks.ai/pricing |
| Together AI | direct | open-model platform | GPT-OSS 120B, Mistral Small 3, DeepSeek V3.1, Kimi K2.5 | Broad open-model access and experimentation | per 1M tokens | GPT-OSS 120B: $0.15 / $0.60, Mistral Small 3: $0.10 / $0.30, DeepSeek V3.1: $0.60 / $1.70, Kimi K2.5: $0.50 / $2.80 | Breadth and practicality matter more than a single flagship score here | Official pricing + provider breadth | Great “try serious open models without managing many vendors” option | Exploration and broad open-model access | You want a tighter, less noisy shortlist | 2026-04-02 | https://www.together.ai/pricing |
| Qwen (Alibaba Cloud / DashScope) | direct | value-menu platform | qwen3.5-flash, qwen3-max, qwen coder family | Cheap-to-premium menu, coding, agents, multimodal | per 1M tokens | Global `qwen3.5-flash` starts around $0.029 input / $0.287 output; broad ladder from cheap flash to premium max tiers | Strong real-use signal for local and hosted coding/agent flows; broad official product menu | Alibaba pricing + API refs + repeated Reddit/X use | Strongest under-covered value-model candidate; likely deserves active ranking, not just watchlist | Cheap fallback-primary, local/hybrid stacks, broad menu shopping | Region/mode pricing can be confusing; not yet as simple a story as DeepSeek | 2026-04-02 | https://www.alibabacloud.com/help/en/model-studio/model-pricing |
| GLM / Z.AI | direct | coding-agent value model | GLM-5, GLM-4.7, GLM-4.7-FlashX | Coding, agentic engineering, paid replacement candidate | per 1M tokens | GLM-5: $1 / $3.2, GLM-4.7: $0.6 / $2.2, GLM-4.7-FlashX: $0.07 / $0.4 | Good real builder replacement anecdotes, plus clean official pricing | Z.AI docs + repeated Reddit replacement/fallback use | Credible serious alternative that deserves more than watchlist status | Coding-plan replacement, hosted fallback, value-oriented engineering | Timeout/support/ops trust concerns hold it back from top-tier trust | 2026-04-02 | https://docs.z.ai/guides/overview/pricing |
| MiniMax | direct | cheap throughput coding | MiniMax M2.7 | High-volume loops, coding-agent throughput, repetitive tool use | per 1M tokens | M2.7: $0.3 input / $1.2 output per 1M tokens | Real use signal exists for cheap tool-heavy loops and testing sessions | MiniMax pricing + coding tools docs + Reddit use reports | Good role-player for cheap throughput workloads | Smoke tests, repetitive tool calls, fallback loops | Weaker trust for deep codebase understanding / greenfield builds | 2026-04-02 | https://platform.minimax.io/docs/guides/pricing-paygo |
| Kimi / Moonshot | direct | rising value candidate | kimi-k2.5, kimi-k2 | Coding, agentic workflows, long-context usage | per 1M tokens (RMB surfaced publicly) | Homepage shows `kimi-k2.5` at ¥4 input / ¥21 output / ¥0.70 cache-hit; `kimi-k2` / thinking variants also listed | Real interest and some paid usage, but trust is less stable than Qwen/GLM | Moonshot platform + repeated Reddit/X mentions | Worth tracking as a rising option, especially for speed/value interest | Hosted fallback, some long-context / agent use | Service overload and local heaviness weaken trust | 2026-04-02 | https://platform.moonshot.cn/ |
| Voyage AI | specialist | embeddings / rerank | voyage-4, voyage-4-lite, voyage-code-3, context-3 | Embeddings and reranking | per 1M tokens | voyage-4-lite: $0.02/M, voyage-4: $0.06/M, voyage-4-large: $0.12/M, voyage-code-3/context-3: $0.18/M, rerank-2.5-lite: $0.02/M | Retrieval specialist with strong market reputation; should be paired with external embedding benchmarks | MTEB-style benchmark family + vendor docs | Standout specialist for retrieval/search-heavy stacks | RAG, search, retrieval, rerank-heavy apps | You need a general chat/coding model | 2026-04-02 | https://docs.voyageai.com/docs/pricing |
| Cerebras | direct | subscription coding | Code Pro, Code Max | Heavy coding via subscription | monthly subscription | Code Pro: $50/mo up to 24M tokens/day; Code Max: $200/mo up to 120M tokens/day | Interesting economics for sustained code-heavy use | Official pricing page | Very attractive if you hammer coding models every day | Daily high-volume coding, subscription economics | You need apples-to-apples API token pricing | 2026-04-02 | https://www.cerebras.ai/pricing |
| OpenRouter | router | routing / fallback | Multi-provider routing/catalog | Routing, fallback, model arbitrage | varies by routed model | Example official model listing: Gemma 4 31B $0.14 / $0.40 | Best treated as a meta-provider, not a model-quality winner by itself | Official model catalog + provider coverage | Useful for redundancy and model arbitrage | You want one API over many providers/models | Cheapest direct pricing is the only thing you care about | 2026-04-02 | https://openrouter.ai/models |
| Cohere | specialist | multilingual / retrieval | Aya Expanse, Embed, Rerank | Multilingual + enterprise retrieval | per 1M tokens where public | Aya Expanse: $0.50 / $1.50, legacy Command-light: $0.30 / $0.60, Command: $1 / $2 | Still relevant in enterprise retrieval/search context | Official pricing + enterprise positioning | Worth tracking for retrieval/search sections | Multilingual and enterprise retrieval scenarios | You want a hero “cheap coding” recommendation | 2026-04-02 | https://cohere.com/pricing |

## Suggested Categories For The Repo

### Best cheap default APIs

- DeepSeek
- OpenAI GPT-5.4 mini / nano
- Google Gemini (selected family entries)

### Best heavy-coding options

- OpenAI GPT-5.4 mini
- Anthropic Sonnet 4.6
- Cerebras Code Pro / Max

### Best open-model platforms

- Groq
- Fireworks
- Together AI

### Best embeddings / retrieval

- Voyage AI
- Fireworks embeddings
- Cohere

### Best routing / fallback layer

- OpenRouter

## Editorial Notes

- Do not treat the cheapest entry as the best entry automatically.
- Price per token is not the whole story; output quality, speed, reliability, and token efficiency matter.
- The repo should explain when paying more is worth it and when it is not.

## Benchmark Stack To Support "High-Quality" Claims

Use these sources for README claims and internal ranking logic:

- **Artificial Analysis** — overall quality, price, speed, latency: https://artificialanalysis.ai/leaderboards/models
- **Arena Code** — coding quality: https://arena.ai/leaderboard/code
- **Arena Text** — general human-preference quality: https://arena.ai/leaderboard/text
- **Arena Search** — grounded search / retrieval-answer quality: https://arena.ai/leaderboard/search
- **SWE-bench Verified** — real software issue-solving: https://www.swebench.com/verified.html
- **Terminal-Bench** — long-horizon tool-using coding agents: https://www.tbench.ai/docs
- **LiveCodeBench** — contamination-resistant coding quality: https://livecodebench.github.io/leaderboard_v5.html
- **MTEB** — embeddings / retrieval quality: https://embeddings-benchmark.github.io/mteb/

## Suggested README-Safe Featured Picks

If the public README needs a short, opinionated table, start with:

1. **DeepSeek V3.2** — best cheap serious default
2. **OpenAI GPT-5.4 mini** — best cheap-ish closed model for coding/agents
3. **Groq + GPT-OSS** — best fast open-model serving
4. **Fireworks** — best broad open-model provider
5. **Voyage AI** — best specialist retrieval entry

## Under-covered value-model cluster

These now deserve explicit treatment in the repo:

- **Qwen** — strongest move-up candidate from watchlist
- **GLM** — credible pilot candidate with reliability caveats
- **MiniMax** — cheap high-throughput fallback, not high-trust primary
- **Kimi** — promising, but still less trust-stable than Qwen/GLM
