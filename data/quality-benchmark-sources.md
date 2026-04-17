# Quality Benchmark Sources

This file documents the sources the repo should use when it says a model is "high-quality", "top-tier", or "worth paying more for".

Last updated: 2026-04-02

## Core Benchmark Stack

| Source | Best For | Why It Matters | How To Use It |
|---|---|---|---|
| Artificial Analysis | Overall quality, price, speed, latency | Best all-around independent comparison source for README-level model positioning | Use for overall ranking and price/perf framing |
| Arena Code | Coding quality | Human preference signal specifically for coding outputs | Use to support coding-model claims |
| Arena Text | General output quality | Human-preference signal for non-coding output quality | Use for broad "general quality" claims |
| Arena Search | Search / grounded-answer quality | Useful when the product cares about search-grounded answers rather than embeddings only | Use for search-quality claims |
| SWE-bench Verified | Real software issue-solving | Strong practical evidence for coding-agent usefulness | Use for premium coding model justification |
| Terminal-Bench | Tool-using / terminal agent work | Useful for long-horizon coding agents, not just snippet generation | Use for agentic coding sections |
| LiveCodeBench | Contamination-resistant coding quality | Good independent coding benchmark | Use as supporting evidence for coding picks |
| MTEB | Embeddings / retrieval quality | Standard retrieval and embeddings benchmark family | Use for embeddings/rerank sections |

## Recommended Evidence Rules

### For coding models

Prefer at least two of:

- Arena Code
- SWE-bench Verified
- Terminal-Bench
- LiveCodeBench

### For general models

Prefer:

- Artificial Analysis
- Arena Text

### For retrieval / embeddings

Prefer:

- MTEB
- Arena Search when the use case is search-grounded answers

## README Wording Guardrails

- Say **"high-quality"** only when there is at least one external quality source plus a good practical use-case fit.
- Say **"top-tier"** only when the model is strong on more than one external source or clearly premium by market consensus.
- Say **"worth paying more for"** when the evidence supports a real jump in coding quality, reliability, or context capability.
- Do not rely on vendor pages alone for global ranking claims.
