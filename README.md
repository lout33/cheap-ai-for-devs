# Cheap AI for Devs

Cheap, high-quality AI options for developers who burn a lot of tokens.

**Cheap is for throughput. Premium is for judgment.**

This repo is for people who already use AI heavily and want better answers to questions like:

- What is actually cheap enough to use every day?
- Which models are still good enough for serious coding and agents?
- When is a premium model worth the extra spend?
- Which startup credit programs are real, and what do they actually cover?

This is **not** a giant free-AI list.

The goal is to help builders route cheap by default, escalate when needed, and avoid wasting money on bad defaults, weak subscriptions, or misleading credit programs.

If you want the single best file to share, use:

- [`SHARE-READY.md`](./SHARE-READY.md)

## Current snapshot

If you only want the current editorial view, start here:

- [`data/current-rankings.md`](./data/current-rankings.md)

### Top model / provider picks right now

| Rank | Entry | Status | Why it matters right now |
|---|---|---|---|
| 1 | **DeepSeek V3.2** | **Proven** | strongest cheap serious default for throughput in the current evidence set |
| 2 | **OpenAI GPT-5.4 mini** | **Proven** | best cheap-ish closed-model default when you want more ecosystem trust |
| 3 | **Qwen** | **Rising** | strongest under-covered value-model candidate with real local and hosted usage signal |
| 4 | **Groq + GPT-OSS** | **Rising** | strongest speed-per-dollar story for high-throughput workflows |
| 5 | **Fireworks** | **Rising** | strong open-model platform choice when you want breadth in one place |
| 6 | **OpenRouter** | **Rising** | fits the routing/fallback behavior real users keep describing |
| 7 | **GLM** | **Rising** | credible value-model replacement candidate with real builder signal and cleaner pricing |
| 8 | **MiniMax** | **Rising** | useful as a cheap throughput fallback for loops and repetitive sessions |

### Top startup-credit picks right now

| Rank | Program | Status | Why it matters right now |
|---|---|---|---|
| 1 | **AWS Activate Founders** | **Proven** | lowest-friction starting point for many founders |
| 2 | **Google for Startups — Start tier** | **Proven** | strong if your stack already fits GCP / Gemini / Vertex |
| 3 | **Microsoft for Startups** | **Rising** | still worth pursuing for upside, despite friction risk |
| 4 | **Azure startup credit offer** | **Proven** | practical early Azure entry point |
| 5 | **Modal for Startups** | **Rising** | strong option if GPU-heavy workloads are core to the product |

### What is on watchlist

- **Gemma 4** — strong excitement, but not enough stable long-session use yet
- **Kimi** — promising value candidate, but trust is still less stable than Qwen or GLM
- **OpenAI for Startups** — important enough to monitor, but public value is still too unclear to rank highly

## What this repo covers

### 1. Throughput picks: cheap but serious AI options

The main focus is not “free.”

It is the set of models, providers, and plans that give heavy users the best value without dropping into junk-tier quality.

These are the options that make sense when the work is:

- clearly scoped
- repetitive or verbose
- easy to verify
- low-risk enough to supervise cheaply

### 2. Founder and startup credits

The second focus is startup credits for teams building with AI.

Not just who offers credits, but:

- who can actually get them
- how much friction there is
- what founders keep getting wrong
- what usage is often **not** covered

The dangerous part of startup credits is not just approval friction.

It is false confidence about coverage.

### 3. Real user behavior

This repo also tracks what heavy users actually do.

Reddit and X repeatedly point to the same pattern:

> Cheap by default. Premium when necessary.

Deeper version:

> Cheap models are good enough for throughput. Premium models are where developers still buy trust, judgment, and safer handling of ambiguous work.

## Best starting points

These are the most useful first picks from the current research set.

If you want the live editorial ranking instead of the broader research set, use:

- [`data/current-rankings.md`](./data/current-rankings.md)

| Pick | Role | Why start here | Best for | Why not use it for everything |
|---|---|---|---|---|
| **DeepSeek V3.2** | throughput pick | Cheapest serious default in the current dataset | high-volume coding, chat, agents | weaker trust/compliance story than premium US vendors |
| **OpenAI GPT-5.4 mini** | balanced default | Strong cheap-ish closed-model default | coding, subagents, safer production default | much pricier than true value-first options |
| **Qwen** | value-menu pick | Strongest under-covered value-model candidate with real builder adoption | local/hybrid coding, hosted fallback-primary, broad cheap-to-premium menu | pricing/deployment story is broader and messier than DeepSeek |
| **Groq + GPT-OSS** | speed pick | Best speed-per-dollar option | low-latency agents, high-throughput workflows | not top closed-model quality |
| **Fireworks** | platform pick | Great open-model provider breadth | teams standardizing on one open-model platform | not always the single cheapest direct path |
| **GLM** | pilot pick | Credible value-model replacement candidate with real builder signal | coding-plan replacement, hosted fallback, value-oriented engineering | timeout/support/ops trust concerns still matter |
| **MiniMax** | throughput fallback | Real role-player for cheap tool-heavy loops and repetitive sessions | smoke tests, repetitive tool calls, cheap throughput | not trusted enough yet for deep primary use |

For the full notes and source links, see:

- [`data/cheap-high-quality-ai-options.md`](./data/cheap-high-quality-ai-options.md)

## When paying more is worth it

Premium spend usually survives for one reason: trust.

Heavier users still pay more when they need:

- architecture decisions
- hard debugging
- ambiguous requests
- safer multi-file refactors
- final review and judgment calls

That is why this repo is organized around routing instead of pretending one model wins every job.

## Founder / startup credits worth checking first

For a generic founder, these are the most actionable starting points right now.

| Program | Why it matters | Main caveat |
|---|---|---|
| **AWS Activate Founders** | low-friction official starting point | bigger upside usually comes through provider/partner routes |
| **Google for Startups — Start tier** | strong entry point if you are using GCP / Gemini / Vertex | higher-value AI tiers are more gated |
| **Microsoft for Startups** | high upside on paper | support, policy, and coverage confusion show up often |
| **Azure startup credit offer** | useful early Azure starter credits | easy to over-assume what usage is covered |
| **Modal for Startups** | strong GPU-focused option for AI-native teams | more relevant if Modal is central to your infra |

Second-tier or more gated:

- DigitalOcean Startups
- Fireworks for Startups
- Anthropic for Startups
- MongoDB for Startups
- OpenAI for Startups watchlist

Full table:

- [`data/founder-startup-credits.md`](./data/founder-startup-credits.md)
- [`data/current-rankings.md`](./data/current-rankings.md)

## Founder warning: credits fail at the coverage layer

The most dangerous founder assumption is:

> If it appears inside the cloud provider’s AI product, my credits must cover it.

That assumption repeatedly fails.

This repo treats startup credits as useful, but risky unless you verify:

- whether the model is first-party or partner / marketplace billed
- whether the covered path is different from the convenient UI path
- whether billing can appear later even if the dashboard looks safe at first

The main founder question is not just “how much credit do I get?”

It is **what is actually covered?**

## The main idea behind this repo

The usual advice is still too shallow.

Most lists stop at one of these:

- price tables
- free credits
- model rankings
- startup perks

That is not enough.

The better question is:

**What do serious users actually choose when they care about both cost and output quality?**

That is why this repo uses four evidence layers together:

1. **official pricing and program pages**
2. **benchmark-backed quality sources**
3. **eligibility and friction notes for credits**
4. **social proof from Reddit and X**

## What real users keep saying

Across Reddit and X, the strongest repeated patterns are:

- devs separate **best model** from **best value**
- devs increasingly separate **throughput work** from **judgment work**
- a cheap model that burns too many tokens is not actually cheap
- many heavy coders now compare everything to **Copilot-level monthly value**
- cheap frontier-adjacent models are getting real attention, but not full trust
- startup credits are useful, but founders repeatedly get burned by unclear coverage and surprise billing on partner models

Current sharper read on the value-model cluster:

- **Qwen** has the strongest real-use signal in the under-covered group
- **GLM** is credible enough for cautious pilot status
- **MiniMax** is useful as a cheap throughput fallback, not a high-trust default
- **Kimi** is promising, but still less trust-stable than Qwen or GLM

Useful supporting note:

- [`data/social-signals.md`](./data/social-signals.md)
- [`data/reddit-source-pack.md`](./data/reddit-source-pack.md)
- [`data/x-source-pack.md`](./data/x-source-pack.md)

## Methodology

This repo tries to stay strict about what counts as evidence.

### Pricing and credits

- prefer official pricing pages
- prefer official startup program pages
- treat public amounts as time-sensitive
- track caveats instead of pretending offers are simpler than they are

### Quality claims

Do not trust vendor claims alone.

Primary benchmark stack:

- Artificial Analysis
- Arena Code / Text / Search
- SWE-bench Verified
- Terminal-Bench
- LiveCodeBench
- MTEB

Benchmark notes:

- [`data/quality-benchmark-sources.md`](./data/quality-benchmark-sources.md)

### Social signal

Reddit and X are used to understand:

- real pricing pain
- routing behavior
- trust concerns
- subscription fatigue
- founder credit friction

They are **not** the source of truth for pricing or official credit amounts.

## The practical takeaway

If you use AI heavily, the best setup is usually not one model or one vendor.

It is usually some version of this:

- cheap workhorse for daily implementation and low-risk throughput
- premium model for hard debugging, planning, review, and ambiguous work
- specialist provider for retrieval or reranking if needed
- credits used selectively, with clear understanding of what they really cover

## Current project files

- [`data/current-rankings.md`](./data/current-rankings.md)
- [`data/ranking-framework.md`](./data/ranking-framework.md)
- [`data/cheap-high-quality-ai-options.md`](./data/cheap-high-quality-ai-options.md)
- [`data/founder-startup-credits.md`](./data/founder-startup-credits.md)
- [`data/quality-benchmark-sources.md`](./data/quality-benchmark-sources.md)
- [`data/social-signals.md`](./data/social-signals.md)
- [`data/reddit-source-pack.md`](./data/reddit-source-pack.md)
- [`data/x-source-pack.md`](./data/x-source-pack.md)

## What this repo is not trying to be

- a generic free-AI directory
- an affiliate landing page
- a benchmark mirror
- a startup-perks spam list

## Status

This repo is still early, but the core direction is set:

- **primary:** cheap, high-quality AI for heavy users
- **secondary:** founder/startup credit paths for real builders

Next major step:

- turn the current rankings and source packs into a first public guide post
