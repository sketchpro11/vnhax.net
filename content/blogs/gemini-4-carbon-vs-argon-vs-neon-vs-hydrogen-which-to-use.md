---
title: "Gemini 4 Carbon vs Argon vs Neon vs Hydrogen: Which Model to Use After the 1 December Price Change"
description: "Google now has four Gemini 4 models. What each is for, prices before and after 1 December 2026, Google's benchmarks, GitHub Copilot changes, and a simple way to pick one."
date: "2026-11-27"
updatedAt: "2026-11-27"
author: "Umar Hashmi"
category: "Google AI & Research"
tags: ["google", "gemini-4", "gemini-4-carbon", "gemini-4-neon", "gemini-4-hydrogen", "gemini-4-argon", "gemini-api", "pricing"]
---

> **Quick answer (checked 27 November 2026):** Google's Gemini 4 family now has four models. **Carbon** is the most capable and most expensive, **Argon** is the October flagship that Google still recommends for most software engineering, **Neon** (released 18 November) sits between them, and **Hydrogen** (12 November) is the fast, cheap one. On **1 December 2026** Carbon and Argon go from **$2 / $10 to $4 / $20** per million input/output tokens. Neon stays at **$3 / $15** and Hydrogen at **$1.50 / $7.50**. GitHub Copilot will **remove Argon on 14 December** and points users to Carbon. If you are on Argon today, December is a good moment to re-test on Neon and Hydrogen.

In six weeks Google went from one Gemini 4 model to four. Argon arrived on 13 October, Carbon became generally available on 10 November, Hydrogen followed on 12 November and Neon on 18 November. Add the price change on 1 December, and a lot of teams now have the same question: which one should I actually be paying for?

This guide puts the four side by side, using only Google's announcements, model cards, the Gemini API pricing page and GitHub's changelog (all linked at the end). I haven't run my own benchmarks on these models, so every score below is Google's own reporting, and I say where Google's numbers are hard to compare.

## The four models in one table

| | Gemini 4 Carbon | Gemini 4 Argon | Gemini 4 Neon | Gemini 4 Hydrogen |
|---|---|---|---|---|
| **Generally available** | 10 Nov 2026 | 13 Oct 2026 | 18 Nov 2026 | 12 Nov 2026 |
| **Model ID** | `gemini-4-carbon` | `gemini-4-argon` | `gemini-4-neon` | `gemini-4-hydrogen` |
| **Google's role for it** | "Tasks that test the limits of a model's intelligence" | "The majority of software engineering and knowledge work" | "Balances depth and efficiency" | "Rapid execution across diverse agentic workflows" |
| **Context** | 1M (input + output) | 1M (input + output) | 1M | 1M |
| **Price until 30 Nov** (input / output per 1M) | $2 / $10 | $2 / $10 | $3 / $15 | $1.50 / $7.50 |
| **Price from 1 Dec** | **$4 / $20** | **$4 / $20** | $3 / $15 | $1.50 / $7.50 |
| **Free tier in the Gemini API** | No | No | No | Yes |
| **GitHub Copilot** | Pro+, Max, Business, Enterprise | Being removed on 14 Dec | Pro+, Max, Business, Enterprise | Pro, Pro+, Max, Business, Enterprise |

Google's model cards list a **March 2026** knowledge cutoff for Argon, Neon and Hydrogen. Carbon's pages don't state one.

## What changes on 1 December

The introductory prices for Carbon and Argon end on 30 November. From 1 December, Google's [pricing page](https://aistudio.google.com/docs/pricing) lists:

| Per 1M tokens | Carbon and Argon, until 30 Nov | Carbon and Argon, from 1 Dec |
|---|---|---|
| Input | $2.00 | $4.00 |
| Output (thinking tokens count as output) | $10.00 | $20.00 |
| Cached input | $0.10 | $0.20 |
| Batch / Flex input / output | $1.00 / $5.00 | $2.00 / $10.00 |
| Priority input / output | $3.60 / $18.00 | $7.20 / $36.00 |

Neon and Hydrogen have **no scheduled change** on that page. Neon's Batch and Flex rates are $1.50 / $7.50, and Hydrogen's are $0.75 / $3.75.

The result is a new price order. Until 30 November, Argon is cheaper than Neon. **From 1 December, Argon costs a third more than Neon** for the same number of tokens.

### What one task costs

Take an agent task that reads **200,000 tokens** and writes **20,000 tokens** (including thinking), at standard rates:

| Model | Until 30 Nov | From 1 Dec |
|---|---|---|
| Carbon | $0.60 | **$1.20** |
| Argon | $0.60 | **$1.20** |
| Neon | $0.90 | $0.90 |
| Hydrogen | $0.45 | $0.45 |

How it's calculated, for Carbon from 1 December: 0.2 × $4 + 0.02 × $20 = $0.80 + $0.40 = $1.20.

Real bills will differ, because the models don't write the same number of tokens for the same job. Google itself says Carbon uses more tokens than Argon. So treat this table as the price per token, and measure the tokens per task on your own work.

## Gemini 4 Carbon: the top model, with a top price

Google calls Carbon its "strongest model with state-of-the-art cybersecurity and long horizon capabilities". It first went to vetted cyber defenders on 28 October through the Fairwind Program, then to all paying developers, enterprises and Google AI Ultra subscribers on 10 November.

**Google's headline numbers:**
- 59 on the Artificial Analysis Intelligence Index v5.0, ranked #1 at the time.
- SEC-bench Pro 88.2%, ExploitGym 54.8% and CWE-bench 71.0% for finding, exploiting and patching vulnerabilities.
- WebDev Arena 1768 Elo.
- #1 on CursorBench 4.0, Perplexity WANDR and Zapier AutomationBench.

**Specs worth knowing:** 1,048,576 tokens of unified context. The default synchronous output limit is 65,536 tokens, and longer answers are possible with long decode.

**Use it when** a task really is at the edge: a long, open-ended research job, a hard multi-step refactor, or security work. It is not the model to leave on for everyday chat.

## Gemini 4 Argon: still recommended, but squeezed

When Carbon launched, Google said Argon "remains the ideal choice for the majority of software engineering and knowledge work". That was true on price too, as long as both cost $2 / $10.

From 1 December, Argon costs exactly the same as Carbon, while newer models undercut it:

- **Neon is cheaper** ($3 / $15 vs $4 / $20).
- **Hydrogen is close on Google's own index.** Google reports Hydrogen at 51 on the Artificial Analysis Intelligence Index at its default thinking level, versus 50 for Argon, at less than half Argon's December price.
- **GitHub Copilot is dropping it.** GitHub's [13 November changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december) lists Argon for removal from all Copilot experiences on **14 December 2026**, with Carbon as the suggested replacement.

Argon still has strengths in Google's October table: 68.9% on the Vals Index (ahead of Claude Opus 5.5's 67.0%), 77.9% on DeepSWE v1.1, and a 0.7% prompt-injection success rate on Gray Swan's test. For a full breakdown, see our [Gemini 4 Argon guide](/blog/gemini-4-argon-features-and-benchmarks).

## Gemini 4 Neon: the new middle option

Neon is the newest model, released on 18 November. Google says that "while Carbon tackles your hardest, long-horizon projects and Hydrogen handles fast everyday execution, Neon balances depth and efficiency."

**Google's comparison table** (from the [Neon model card](https://deepmind.google/models/model-cards/gemini-4-neon/)) puts it against Claude Opus 5.5 and GPT-6.2 Sol:

| Benchmark | Gemini 4 Neon | Claude Opus 5.5 | GPT-6.2 Sol |
|---|---|---|---|
| Artificial Analysis Index v5.0.1 | 61 | 59 | 57 |
| Vals Index v2.2 | 70.9% | 70.1% | 66.1% |
| CursorBench 4.1 | 65.4% | 58.1% | not listed |
| Terminal-Bench 4.1 | 65.2% | 65.8% | 61.5% |
| FrontierCode 2.0 | 46.2% | 47.3% | 43.8% |
| AutomationBench | 56.3% | 42.5% | 41.3% |

So on Google's own numbers, Neon is roughly level with Opus 5.5 on terminal and frontier coding tests, ahead on knowledge work and business automation, and priced below Opus 5.5's $4 / $20.

**Two cautions:**
1. These are Google's measurements, not an independent test.
2. Carbon's "59, #1" was on index **v5.0** and Neon's "61, #3" is on **v5.0.1**. Don't compare those two scores as if they came from the same test.

**Where it runs:** the paid Gemini API and AI Studio, Gemini for business, the Gemini app for Pro and Ultra subscribers, Google Antigravity for paid subscribers, and GitHub Copilot. In Antigravity, Google also describes Neon as an orchestrator that directs parallel Hydrogen subagents.

## Gemini 4 Hydrogen: the cheap daily driver

Hydrogen, released on 12 November, is the model Google calls its "daily driver for agentic workflows". It is the only Gemini 4 model on the **free tier** of the Gemini API, and it is priced flat across its whole 1M-token context.

**Google's numbers** compare it with Claude Sonnet 5.5, and they cut both ways:
- **Hydrogen ahead:** Agents' Last Exam 71.6%, AutomationBench-AA 76.1%, HLE-Diamond 58.8%.
- **Sonnet 5.5 ahead:** Terminal-Bench 4.1 (63.9% vs 57.0%) and OSWorld 2.1 computer use (83.9% vs 77.6%).

**A detail most coverage misses:** from **1 January 2027**, Gemini 3.8 Flash's standard price rises to $1.50 / $7.50, exactly Hydrogen's price. GitHub is already replacing 3.8 Flash with Hydrogen in Copilot. If you run 3.8 Flash in production, plan a Hydrogen test before the new year.

## How to choose: a simple routing rule

Based on what Google says each model is for, and on the December prices, this is the order I'd test in:

1. **Start with Hydrogen** for chat, extraction, classification, RAG answers and simple agent steps. It's the cheapest and has a free tier for prototyping.
2. **Move to Neon** when Hydrogen's answers aren't good enough: multi-file coding, analysis, longer agent runs.
3. **Use Carbon** only for the jobs where Neon still fails: the hardest long-horizon, research or security work.
4. **Keep Argon only if your own tests show it wins** on your tasks. Since it costs the same as Carbon from December, there's little reason to pick it by default.

To make that decision with data instead of launch charts:
- Pull **20–30 real tasks** from your logs.
- Run each one on your current model and the candidates.
- Record **quality, output tokens and cost per task**, not just pass/fail. A cheaper model that writes three times as many tokens can cost more.
- Use **Batch or Flex** for anything that doesn't need an instant answer. They cost half the standard rate.

## What changes in GitHub Copilot

GitHub's [13 November deprecation notice](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december) affects Gemini users directly:

| Model being removed | Date | GitHub's suggested replacement |
|---|---|---|
| Gemini 4 Argon | 14 Dec 2026 | Gemini 4 Carbon |
| Gemini 3.8 Flash | 14 Dec 2026 | Gemini 4 Hydrogen |

Carbon and Neon are available in Copilot Pro+, Max, Business and Enterprise. Hydrogen is also available in Copilot Pro. GitHub bills them at the provider's list price under usage-based billing, so the 1 December increase applies to Carbon in Copilot as well. If your organization pins Argon in a model policy, update it before 14 December.

## My take

The Gemini 4 line-up only makes sense once you look at the December prices. Until 30 November, Argon and Carbon are cheaper than Neon. From 1 December, those two double, and the newer Neon and Hydrogen become the practical defaults for most work.

If I were budgeting today, I would move routine traffic to **Hydrogen**, test **Neon** for the coding and analysis tasks I currently send to Argon, and keep **Carbon** for the small share of jobs that need the extra depth. Those are recommendations from the published prices and Google's own positioning, not from my own benchmarks, so check them on your workload first.

## Frequently asked questions

### Which Gemini 4 model is the most powerful?
Google describes **Gemini 4 Carbon** as its strongest model, built for "tasks that test the limits of a model's intelligence". It is also the most expensive from 1 December, at $4 / $20 per million tokens.

### Is Gemini 4 Argon being discontinued?
Not in the Gemini API, according to the pages checked on 27 November 2026. **GitHub Copilot** is removing it on 14 December 2026 and recommends Gemini 4 Carbon instead.

### Will Gemini 4 Neon get more expensive like Carbon and Argon?
Google's pricing page lists no scheduled change for Neon. It is $3 / $15 per million input/output tokens.

### Is any Gemini 4 model free?
Yes. **Gemini 4 Hydrogen** is available on the free tier of the Gemini API. Carbon, Argon and Neon are paid-tier only.

### Do thinking tokens count toward the price?
Yes. Google bills thinking tokens as output tokens, which is the expensive side of the bill.

### Gemini 4 Neon vs Claude Opus 5.5: which is better?
In Google's own table, Neon and Opus 5.5 are close on Terminal-Bench 4.1 (65.2% vs 65.8%) and FrontierCode 2.0 (46.2% vs 47.3%), and Neon leads on AutomationBench and CursorBench. Neon is also cheaper ($3 / $15 vs $4 / $20). These are Google's numbers, so test both on your own tasks.

## Sources

- Google: [Introducing Gemini 4 Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/) (28 October 2026)
- Google: [Gemini 4 Carbon is now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) (10 November 2026)
- Google: [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) (18 November 2026)
- Google: [Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) (12 November 2026)
- Google: [Introducing Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) (13 October 2026)
- Google AI Studio: [Gemini API pricing](https://aistudio.google.com/docs/pricing) and [Gemini 4 Carbon model page](https://aistudio.google.com/docs/models/gemini-4-carbon)
- Google DeepMind model cards: [Gemini 4 Neon](https://deepmind.google/models/model-cards/gemini-4-neon/), [Gemini 4 Hydrogen](https://deepmind.google/models/model-cards/gemini-4-hydrogen/), [Gemini 4 Argon](https://deepmind.google/models/model-cards/gemini-4-argon/)
- GitHub Changelog: [Upcoming deprecation of selected GitHub Copilot models in December](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december) (13 November 2026)
- GitHub Changelog: [Gemini 4 Carbon in GitHub Copilot](https://github.blog/changelog/2026-11-10-gemini-4-carbon-in-github-copilot/), [Gemini 4 Hydrogen in GitHub Copilot](https://github.blog/changelog/2026-11-13-gemini-4-hydrogen-in-github-copilot), [Gemini 4 Neon in GitHub Copilot](https://github.blog/changelog/2026-11-18-gemini-4-neon-in-github-copilot/)

Related on VNHAX: [Gemini 4 Argon explained](/blog/gemini-4-argon-features-and-benchmarks) · [Gemini 3.8 Flash Cyber explained](/blog/what-is-gemini-3-8-flash-cyber-explained) · [Claude Opus 5.5 vs Fable 5.2](/blog/claude-opus-5-5-vs-claude-fable-5-1-comparison) · [How to cut AI coding agent API costs](/blog/how-to-cut-ai-coding-agent-api-costs-token-proxies)
