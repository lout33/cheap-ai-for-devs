# Cheap AI for Devs

Cheap AI for developers who run long coding sessions, agents, and real repo work.

**Cheap is for bounded work. Premium is for judgment under ambiguity.**

This repo is not a "best model" leaderboard.

It is an opinionated operating guide for keeping AI coding reliable and affordable.

The public repo stays simple. The research workspace stays local and ignored. The public output is the conclusion.

> Current snapshot:
> - pricing and model conclusions last refreshed on `2026-04-02`
> - workflow and Reddit reality-check last refreshed on `2026-04-16`

## 60-Second Operating Manual

| Situation | Default path | Add this | Escalate when |
|---|---|---|---|
| routine implementation from a clear plan | **DeepSeek V3.2** or **GPT-5.4 mini** | plan file, tests, and tight task scope | the work becomes ambiguous or cross-file risk rises |
| long refactor or long agent session | cheap execution model | file-based memory like `CLAUDE.md`, `PLAN.md`, or a work log | compaction or drift starts erasing constraints |
| debugging weird behavior | **Claude / Sonnet** or **GPT-5.4 family** | repro steps, failing test, and hard evidence | the model starts looping or the bug spans multiple systems |
| code review or merge gate | AI as a first-pass filter | human review, diffs, and explicit pass/fail exits | business logic or integration risk is high |
| latency-sensitive tooling | **Groq + GPT-OSS** | narrow scope and a fallback provider | speed is no longer worth the quality tradeoff |
| retrieval-heavy app work | cheap orchestration model + **Voyage AI** | retrieval evals and narrow success criteria | synthesis quality becomes the main bottleneck |

## What Devs Actually Need Right Now

The strongest repeated need is not "find the one smartest cheap model."

It is:

- predictable cost and quota transparency
- durable memory across long sessions
- stronger verification because agents often look done before they are done
- AI that fits diffs, debugging, tests, and review surfaces cleanly
- help with delivery friction after code is generated

Broader dev communities also keep repeating a harder truth:

**code generation is often no longer the main bottleneck**

Review load, CI, acceptance criteria, release friction, and subtle bug cleanup still dominate.

## The Workflow That Matches Reality

The best default stack is usually a workflow, not a vendor.

Use this pattern:

1. use a cheap default for bounded work
2. externalize memory before the session gets messy
3. force explicit verification exits
4. pay premium only when judgment, debugging, or final review risk is high

In short:

`cheap/default for bounded work -> file-based memory -> explicit verification -> premium for ambiguity`

That is closer to how serious users actually behave than the usual "best model" debate.

## Hard Rules

- a cheap model that yaps is not actually cheap
- bigger context without persistent memory is still brittle
- an agent saying "done" is not evidence
- faster code generation can increase review burden
- stable spend is a product feature
- routing is normal; loyalty is not

## Current Picks By Job

| Job | Start here | Why it earns the slot |
|---|---|---|
| cheapest serious execution default | **DeepSeek V3.2** | strongest cheap throughput default in the current evidence set |
| safer cheap-ish closed workhorse | **OpenAI GPT-5.4 mini** | better ecosystem trust without jumping straight to premium pricing |
| premium judgment fallback | **Claude / Sonnet** or **OpenAI GPT-5.4 family** | strongest fit for hard debugging, ambiguous work, and final review |
| speed-first open stack | **Groq + GPT-OSS** | strongest speed-per-dollar story for latency-sensitive workflows |
| broad open-model platform | **Fireworks** | strong option when one open-model provider matters more than one cheapest endpoint |
| routing and fallback layer | **OpenRouter** | useful when portability and redundancy matter more than absolute simplicity |
| under-covered value option | **Qwen** | strongest move-up candidate for developers who want a broader cheap-to-premium menu |
| retrieval specialist | **Voyage AI** | best specialist choice here for embeddings and rerank-heavy workloads |

### Watchlist

- **GLM**: credible cautious-pilot value option, but ops and trust caveats still matter
- **MiniMax**: useful cheap throughput fallback, but not yet a high-trust primary
- **Kimi**: promising for agentic and long-context work, but still less trust-stable than the leaders above
- **Gemma 4**: strong excitement, but not enough stable long-session developer evidence yet

## When Cheap Works Best

Cheap models are usually good enough when the work is:

- clearly scoped
- repetitive or verbose
- easy to verify
- based on an already-good plan
- low-risk enough to supervise cheaply

This is where throughput wins.

## When Premium Earns Its Cost

Premium spend usually survives for one reason: trust under ambiguity.

Pay more when you need:

- architecture decisions
- hard debugging
- ambiguous requests
- safer multi-file refactors
- final review before shipping
- better first-shot judgment when loops are expensive

This is where judgment wins.

## Failure Modes That Matter More Than Benchmark Bragging

- cheap but verbose models can erase their own price advantage
- giant context windows still degrade if you do not externalize memory
- AI code review can filter obvious issues, but it still misses what matters most without human context
- tool quality is not only model quality; diff visibility, approvals, debugger fit, and workflow ergonomics matter too
- fast code generation does not automatically reduce lead time if review and release are still the bottleneck
- hidden quotas and pricing changes can force tool switching overnight

## Startup Credits, Briefly

Startup credits are useful, but they are not the center of gravity for serious developer workflows.

The main rules are:

- start with clearly documented first-party AWS or GCP paths
- treat partner-model or marketplace billing as unsafe until verified
- assume coverage boundaries matter more than headline credit amounts

Best starting points for generic founders:

- **AWS Activate Founders**
- **Google for Startups - Start tier**
- **Microsoft for Startups**

Biggest founder warning:

**If a partner model appears inside a cloud UI, that does not mean your credits cover it.**

## What This Repo Optimizes For

- predictable spend over pretty sticker prices
- durable workflow memory over context-window marketing
- verification over blind autonomy
- routing discipline over model loyalty
- delivery reality over benchmark theater

## How These Calls Were Made

This snapshot combines four evidence layers:

1. official pricing and startup-program pages
2. benchmark sanity checks
3. Reddit and X usage patterns
4. editorial judgment

The workflow framing now weights Reddit more heavily because it surfaces the pain that actually changes tool choice:

- quota pain
- compaction drift
- review burden
- debugging friction
- delivery bottlenecks after codegen

Social signal is useful for workflow reality.

It is **not** the source of truth for pricing or official credit coverage.

## Why This Repo Exists

Most AI lists still stop too early.

They usually give you one of these:

- price tables
- benchmark rankings
- startup perk lists
- vague "best model" recommendations

That is not enough.

The better question is:

**What is the cheapest reliable operating mode for this class of work?**

If this snapshot is stale or wrong, open an issue or PR with the official source or the exact evidence that changes the call.
