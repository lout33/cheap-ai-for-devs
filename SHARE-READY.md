# Cheap AI for Devs — Share-Ready Summary

Cheap AI for Devs is a repo for developers who use a lot of AI and want better answers to one practical question:

**What is actually worth using right now if you care about both cost and output quality?**

## Core thesis

**Cheap is for throughput. Premium is for judgment.**

That is the clearest pattern across the current research.

- cheap models win on scoped, repetitive, easy-to-verify work
- premium models still earn their keep on planning, debugging, review, and ambiguous work
- the best setup is usually a routing strategy, not loyalty to one model

## Why this repo exists

Most AI lists are too shallow.

They usually stop at one of these:

- price tables
- free credits
- benchmark rankings
- startup perk directories

That is not enough.

This repo tries to answer:

- what heavy users are actually choosing
- what is trending versus what is proven
- when paying more is worth it
- which startup credits are real and what they actually cover

## Current top picks

### Models / providers

1. **DeepSeek V3.2** — strongest cheap throughput default right now
2. **OpenAI GPT-5.4 mini** — best cheap-ish closed-model default
3. **Qwen** — strongest under-covered value-model candidate with real builder adoption
4. **Groq + GPT-OSS** — strongest speed-per-dollar story
5. **Fireworks** — strong open-model platform choice
6. **OpenRouter** — fits the routing/fallback workflow real users describe
7. **GLM** — credible value-model replacement candidate with real builder signal
8. **MiniMax** — useful cheap throughput fallback for loops and repetitive sessions

### Startup credits

1. **AWS Activate Founders** — easiest strong starting point
2. **Google for Startups — Start tier** — strong if your stack fits GCP / Gemini / Vertex
3. **Microsoft for Startups** — high upside, but more friction risk
4. **Azure startup credit offer** — practical early Azure entry point
5. **Modal for Startups** — strong for GPU-heavy AI-native teams

## Strongest truths from the research

### 1. Users are optimizing for routing

The strongest Reddit/X pattern is not “everyone found one best model.”

It is:

- cheap workhorse by default
- premium fallback when the task gets hard
- specialist tool where needed

That routing logic now clearly includes the value-model cluster too:

- **Qwen** looks like the strongest move-up candidate from the old watchlist bucket
- **GLM** looks viable enough for cautious pilot status
- **MiniMax** looks useful as a role-player for cheap throughput
- **Kimi** still looks more promising than proven

### 2. Trust is what premium models sell

Premium models are not surviving just because they are “smarter.”

They survive because users still pay for:

- better judgment
- safer multi-file work
- fewer loops and stalls
- stronger debugging under ambiguity

### 3. Startup-credit risk is mostly a coverage problem

The biggest founder mistake is assuming:

> if it appears inside the cloud UI, the credits must cover it

That assumption keeps failing in the real world.

## Evidence model

This repo uses four layers together:

1. **Reddit + X** for fast-moving user reality
2. **official docs** for hard pricing and program rules
3. **benchmarks** for quality sanity checks
4. **editorial judgment** for the final ranking

## Why Reddit and X matter here

New good models show up constantly.

That means static lists go stale fast.

Reddit and X are where you see:

- people switching tools
- quota pain showing up in real workflows
- token-burn complaints
- new cheap models becoming “good enough”
- startup-credit billing confusion in the wild

That is exactly why Qwen, GLM, MiniMax, and Kimi deserved a second pass instead of being left as one vague watchlist bullet.

That does **not** make Reddit/X the pricing source of truth.

It makes them the **truth layer for real usage**.

## Best raw evidence files

If someone wants the shortest path to the exact posts behind the claims, start here:

- [`data/exact-post-index.md`](./data/exact-post-index.md)

Then go deeper with:

- [`data/current-rankings.md`](./data/current-rankings.md)
- [`data/ranking-framework.md`](./data/ranking-framework.md)
- [`data/reddit-source-pack.md`](./data/reddit-source-pack.md)
- [`data/x-source-pack.md`](./data/x-source-pack.md)

## One-sentence description

Cheap AI for Devs is a community-informed, verification-backed repo that tracks which AI tools are actually worth using right now for heavy users, and which startup credits are real enough to matter.
