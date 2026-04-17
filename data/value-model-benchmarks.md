# Value Model Benchmarks

Benchmark-backed comparison notes for the value-model cluster:

- DeepSeek
- Qwen
- Kimi
- MiniMax
- GLM

This file exists because pricing and social signal alone are not enough.

Last updated: 2026-04-02

## Best benchmark sources for public claims

### Tier 1 — safest benchmark sources

| Source | URL | Best For | Notes |
|---|---|---|---|
| Artificial Analysis | https://artificialanalysis.ai/models/open-source | broad comparison | Best single hub for broad model comparison across value-model families |
| Arena AI | https://arena.ai/leaderboard/text | general quality / preference | Good for broad human-preference signal |
| LiveBench | https://livebench.ai/ | reasoning + coding | Strong for coding/reasoning, lower contamination |
| SWE-bench | https://www.swebench.com/ | software-engineering | Best public benchmark family for real SWE-style issue-solving |

### Tier 2 — useful but narrower

| Source | URL | Best For | Notes |
|---|---|---|---|
| Aider leaderboard | https://aider.chat/docs/leaderboards/ | code editing | Very useful for repo-editing style workflows |
| Terminal-Bench | https://www.tbench.ai/leaderboard/terminal-bench/2.0 | terminal-agent workflows | Important, but model + scaffold are entangled |

## Benchmark-backed takeaways by category

## 1. Coding / code-editing

### Aider leaderboard

Source: https://aider.chat/docs/leaderboards/

Verified current relative picture from the extracted benchmark pass:

1. **DeepSeek-V3.2-Exp (Reasoner)** — 74.2%
2. **DeepSeek-R1 (0528)** — 71.4%
3. **DeepSeek-V3.2-Exp (Chat)** — 70.2%
4. **Qwen3 235B A22B** — 59.6%
5. **Kimi K2** — 59.1%

### Coding read

- **DeepSeek** has the strongest benchmark-backed coding/editing case in this cluster.
- **Qwen** and **Kimi** are competitive, but clearly behind DeepSeek on this source.
- **Qwen** is real, but this benchmark does not support ranking it above DeepSeek for coding edits.

## 2. Agentic SWE / tool use

### SWE-bench Verified and related agentic comparisons

Sources:

- https://www.swebench.com/
- https://huggingface.co/MiniMaxAI/MiniMax-M1-80k
- https://huggingface.co/moonshotai/Kimi-K2-Instruct

### SWE-style read

From the extracted benchmark pass:

- **Kimi K2** has a strong public case for agentic SWE among these value/open families.
- **MiniMax M1** also looks strong here.
- **Qwen3** looks clearly weaker on public SWE-style evals than Kimi / MiniMax.
- **DeepSeek** remains relevant, but not clearly dominant on these SWE-style results.

## 3. Terminal / agent workflow usefulness

### Terminal-Bench

Source: https://www.tbench.ai/leaderboard/terminal-bench/2.0

Verified relative picture from the extracted benchmark pass:

- **GLM 5** family entries looked strong
- **Kimi K2.5** entries sat mid-pack
- **MiniMax M2.5** entries were competitive
- **DeepSeek V3.2** lagged some of the newer GLM/MiniMax/Kimi entries here
- **Qwen 3 Coder 480B** entries were lower on the visible leaderboard slice

### Terminal-agent read

- **GLM** has a more serious benchmark case for terminal-agent workflows than the repo originally showed.
- **MiniMax** and **Kimi** are more benchmark-defensible for agentic workflows than a simple social read would imply.
- **Qwen** has weaker current public terminal-agent evidence than its social momentum suggests.

## 4. Reasoning / general quality

### DeepSeek

Source: https://huggingface.co/deepseek-ai/DeepSeek-R1

The extracted benchmark pass supports this:

- **DeepSeek** has the clearest benchmark case in the cluster for hard reasoning/math-heavy tasks.

### Kimi

Source: https://huggingface.co/moonshotai/Kimi-K2-Instruct

The extracted benchmark pass supports this:

- **Kimi** looks better than Qwen on several broad quality and livebench-style comparisons.
- **Kimi** is competitive with DeepSeek-V3-class models on broad quality, but does not displace DeepSeek’s strongest reasoning case.

### MiniMax

Source: https://huggingface.co/MiniMaxAI/MiniMax-M1-80k

The extracted benchmark pass supports this:

- **MiniMax** is not the clean winner on pure reasoning.
- Its stronger benchmark case is long-context and agentic/software-engineering usefulness.

### GLM

Sources:

- https://huggingface.co/zai-org/GLM-4.5
- https://docs.z.ai/guides/llm/glm-4.5

### GLM read

- **GLM** looks promising.
- But its public benchmark presentation is less clean and less auditable than DeepSeek / Kimi / MiniMax.
- The repo should stay careful about over-ranking GLM on benchmark evidence alone.

## 5. Long context

### MiniMax M1

Source: https://huggingface.co/MiniMaxAI/MiniMax-M1-80k

The extracted benchmark pass supports this:

- **MiniMax** has the strongest long-context benchmark case among the named value/open models in this pass.
- That makes it more interesting than a pure social read would suggest.

## Practical ranking implications

### Strongest benchmark-backed conclusions

1. **DeepSeek** should stay high for reasoning-heavy and code-editing-heavy use.
2. **Kimi** deserves more respect for agentic/tool-use strength than for pure coding leadership.
3. **MiniMax** deserves serious weight for long-context + agentic SWE.
4. **Qwen** is real, but benchmark evidence does not currently support over-ranking it above DeepSeek/Kimi/MiniMax on the most dev-agent-relevant evals.
5. **GLM** is promising, but lower-confidence on benchmark auditability than the others.

## Updated model-family read

| Model family | Social signal | Benchmark signal | Editorial read |
|---|---|---|---|
| DeepSeek | very strong | very strong for reasoning/coding | keep high |
| Qwen | strong | mixed-to-good, but not leading on the most useful dev-agent benchmarks | rising, but not over-promote |
| Kimi | moderate-to-strong | strong on agentic/tool-use benchmarks | more serious than earlier repo treatment |
| MiniMax | moderate | strong on long-context and agentic SWE | deserves more weight than a generic watchlist mention |
| GLM | moderate | promising but less auditable | keep as cautious rising/pilot |

## Repo-safe phrasing rules

- Say **DeepSeek** has the strongest benchmark case for coding/reasoning in this cluster.
- Say **Qwen** has strong adoption signal, but benchmark evidence is more mixed than its social momentum.
- Say **Kimi** and **MiniMax** have stronger benchmark cases for agentic workflows than the repo originally showed.
- Say **GLM** looks promising, but public benchmark auditability is weaker.
