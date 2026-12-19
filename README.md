# AI Model Intelligence vs API Cost

A single, self-contained HTML page that maps every frontier and mid-tier LLM you can call over an API to its **independent intelligence score** and its **real token price**.

Use it to decide what to route to which model — not just which model is smartest.

**Live:** https://stochmal.github.io/ai-intelligence/

Or open `index.html` in any browser. No build step, no server, no dependencies, no network calls — it works offline.

## What's in it

| Section | What it does |
|---|---|
| **Model comparison** | Sortable table of 17 models with intelligence, parameters, input/output/cached prices, blended cost, score-per-dollar and context window. Filter by tier (frontier / mid / budget / open weights) or provider. |
| **Intelligence vs price** | Log-scale scatter plot — bubble size = context window. Colour-coded by tier, re-coloured for light/dark theme. |
| **Architecture & parameters** | Total vs active parameters for every MoE model that discloses them, with a sparsity bar showing how much of the model is dormant per token. |
| **Cost calculator** | Estimate a monthly bill from your token mix, including a cache-hit-rate assumption and an approximate cost-per-call figure. |
| **Call them directly** | Copy-paste Python snippets for OpenAI, Anthropic, Google, xAI, DeepSeek and Moonshot. |
| **How to read this** | What the score means, what the prices exclude, and the data caveats. |

Dark mode by default with an OS-preference-aware light theme toggle; the choice is remembered.

## Reading the numbers

- **Score** — Artificial Analysis Intelligence Index **v5.0.2**: nine held-out evaluations averaged across knowledge work, coding, science and general reasoning.
- **Blended\*** — `(3 × input + output) / 4`, i.e. a 3:1 input-to-output ratio.
- **Score / $** — intelligence points per dollar of blended cost. Higher is better value.
- Prices are **standard-tier list rates in USD per 1M tokens**, before caching, batch discounts, long-context surcharges or priority multipliers.

Scores marked **est.** are mapped onto v5.0.2 from an index-v5.1 result rather than measured directly on the same version as the rest of the table.

## Caveats

This is a **static snapshot**, not a live feed. Scores and prices move weekly — verify against the provider's pricing page before budgeting. Model names are trademarks of their respective owners.

## Sources

[Artificial Analysis](https://artificialanalysis.ai/intelligence-index) · [OpenAI](https://openai.com/api/pricing/) · [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) · [Google Gemini](https://ai.google.dev/gemini-api/docs/pricing) · [xAI](https://docs.x.ai/) · [DeepSeek](https://www.deepseek.com/)
