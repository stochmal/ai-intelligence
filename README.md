# AI Model Intelligence vs API Cost

**Live:** **https://stochmal.github.io/ai-intelligence/**

A single, self-contained HTML page that maps every frontier and mid-tier LLM you can call over an API to its **independent intelligence score** and its **real token price**.

Use it to decide what to route to which model — not just which model is smartest.

Or open `index.html` directly in any browser. No build step, no server, no dependencies, no network calls — it works offline.

> **Snapshot: 2026-12-24 · 20 models · Index v5.1.1**
> Scores and prices move weekly. Verify against the provider's pricing page before budgeting.

## What's in it

| Section | What it does |
|---|---|
| **Model comparison** | Sortable table of 20 models with intelligence, parameters, input / output / cached prices, blended cost, score-per-dollar and context window. Filter by tier (frontier / mid / budget / open weights) or provider. |
| **Intelligence vs price** | Log-scale scatter plot — bubble size = context window. Colour-coded by tier, re-coloured for light/dark theme. |
| **Architecture & parameters** | Total vs active parameters for every MoE model that discloses them, with a sparsity bar showing how much of the model is dormant per token. |
| **Cost calculator** | Estimate a monthly bill from your token mix, including a cache-hit-rate assumption and an approximate cost-per-call figure. |
| **Call them directly** | Copy-paste Python snippets for OpenAI, Anthropic, Google, xAI, DeepSeek and Moonshot. |
| **How to read this** | What the score means, what the prices exclude, and the data caveats. |

### Using the table

- **Hover or keyboard-focus any column header** for an explanation of what that column means and how to read it.
- **Click a header to sort.** Price-like columns sort ascending by default; capability columns descending.
- **Keyboard:** `Tab` to a header → `Enter` / `Space` sorts, `Escape` dismisses the tooltip.
- **Touch:** first tap on a header opens its tooltip, a second tap sorts.
- Dark mode by default, with an OS-preference-aware light theme toggle. The choice is remembered.

## Reading the numbers

- **Score** — Artificial Analysis Intelligence Index **v5.1.1**: nine held-out evaluations averaged across knowledge work, coding, science and general reasoning.
- **Blended\*** — `(3 × input + output) / 4`, i.e. a 3:1 input-to-output ratio.
- **Score / $** — intelligence points per dollar of blended cost. Higher is better value.
- **Parameters** — for mixture-of-experts models, *active per token* over *total*. `not published` means the lab discloses no figure.
- **Tags** — `open` = weights are publicly downloadable; `dep.` = deprecated, requests auto-route elsewhere.
- Prices are **standard-tier list rates in USD per 1M tokens**, before caching, batch discounts, long-context surcharges or priority multipliers.

Every score in this snapshot was measured directly on v5.1.1 — no **est.** mappings. Parameter figures marked **est.** are reported rather than lab-confirmed.

## Models covered (20)

Anthropic · OpenAI · Google · xAI · Moonshot AI · MiniMax · Z.ai · Mistral · DeepSeek · Alibaba

New since the 19 Dec snapshot: **Claude Opus 5.6**, **Claude Sonnet 5.6**, **GPT-6.3 Astra**, **GPT-6.1 Terra**, **Qwen4 Max**, **Mistral 5 Flash** and **Claude Haiku 5.5**. Dropped: Gemini 4 Argon, GPT-6.2 Astra, Mistral Large and DeepSeek V4 Pro — all superseded or no longer scored on the current index.

Also including **Gemini Helium** and **DeepSeek V4.1 Flash 1214** (both released December 2026).

## Updating the data

Everything lives in one file. Open `index.html` and edit the `MODELS` array near the top of the `<script>` block — each model is one object:

```js
{ id, name, provider, score, input, output, cache, ctx, tier, open,
  sub, use, total, active, arch, confirmed, detail }
```

Optional flags:

- `scoreEst: true` — the score is mapped from another index version; shows an **est.** badge.
- `dep: true` — deprecated; shows a **dep.** badge.
- `cache: null` — no cached-input price is published.
- `total` / `active: null` — parameters are undisclosed.

`blend` and `value` are **derived automatically** — do not set them.

Add a `PROVIDERS` entry if you introduce a new vendor, and update the `Snapshot` date in the header and the notes section.

Pushing to `main` **redeploys automatically** via GitHub Pages (~30–60 s). No CI workflow file is needed; `.nojekyll` skips the Jekyll build.

## Feedback

Spotted a stale price, a wrong score, or a model that should be listed? Corrections and tips welcome on X → **[@AI_GPT42](https://x.com/AI_GPT42)**. Scores move weekly and independent listings sometimes settle days after launch, so corrections are genuinely useful.

## Caveats

This is a **static snapshot**, not a live feed. Scores are not comparable across index versions — v5 was a hard reset that pushed most open-weight models down, and the December 2026 v5.1 re-index reads roughly three points lower than v5.0.2 (v5.1.1 then added context auto-compaction, which recovered a couple of points for the most verbose models). Model names are trademarks of their respective owners.

## Sources

[Artificial Analysis](https://artificialanalysis.ai/intelligence-index) · [OpenAI](https://openai.com/api/pricing/) · [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) · [Google Gemini](https://ai.google.dev/gemini-api/docs/pricing) · [xAI](https://docs.x.ai/) · [DeepSeek](https://www.deepseek.com/)
