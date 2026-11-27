---
title: "Claude Opus 5.5 vs Claude Fable 5.2: Which Model to Use, Price and What Changed From Fable 5.1"
description: "Claude Opus 5.5 vs Fable 5.2 compared from Anthropic's docs: price ($4/$20 vs $8/$40), specs, benchmarks, when to escalate, and the breaking changes when you move from Fable 5.1."
date: "2026-10-07"
updatedAt: "2026-11-27"
author: "Umar Hashmi"
category: "Anthropic & Claude Models"
tags: ["anthropic", "claude-opus-5-5", "claude-fable-5-2", "claude-fable-5-1", "llm-comparison", "coding-agents"]
---

> **Quick answer (checked 27 November 2026):** Start with **Claude Opus 5.5** ($4 / $20 per million input/output tokens). Anthropic calls it its "strongest daily driver" and says most workloads should start there. Move to **Claude Fable 5.2** ($8 / $40), released on **9 November 2026**, when Opus 5.5 at high effort still falls short on demanding reasoning or long-horizon agent work. Fable 5.2 replaces Fable 5.1 as Anthropic's top generally available model: it is **20% cheaper** than Fable 5.1, scores higher on every benchmark Anthropic published, and blocks fewer legitimate requests. If you are upgrading from Fable 5.1, read the four breaking changes below first.

*This article first compared Opus 5.5 with Fable 5.1. On 27 November 2026 I rewrote it for Fable 5.2, which is now the model Anthropic recommends for escalation. A short section on Fable 5.1 stays at the end for anyone still running it.*

All facts below come from Anthropic's announcement, model pages, migration guide and pricing page, linked at the end. I haven't run my own benchmarks; every score is Anthropic's.

## The short version

| | Claude Opus 5.5 | Claude Fable 5.2 |
|---|---|---|
| **Anthropic's description** | "Long-running agentic coding and knowledge work" | "Demanding reasoning and long-horizon agentic work" |
| **Released** | 22 September 2026 | 9 November 2026 |
| **Model ID** | `claude-opus-5-5` | `claude-fable-5-2` |
| **Input / output price (per 1M tokens)** | $4 / $20 | $8 / $40 |
| **Cache read** | $0.20 | $0.20 |
| **Fast mode (input / output)** | $8 / $40 | $16 / $80 |
| **Batch API** | 50% off | 50% off |
| **Context window / max output** | 1M / 128K | 1M / 128K |
| **Default effort** | medium | high |
| **Thinking** | Adaptive, always on | Adaptive, always on |
| **Latency (Anthropic's label)** | Moderate | Moderate |
| **Knowledge cutoff** | June 2026 | June 2026 |
| **Data retention** | Standard | **30-day retention required** (no Legacy ZDR unless Anthropic authorizes it) |

Per token, Fable 5.2 costs **exactly twice** Opus 5.5. Fable 5.1 cost 2.5 times as much, so the gap has narrowed.

## What Anthropic says about choosing

Anthropic's guidance is consistent across its pages:

- The Fable 5.2 announcement says that for most coding and knowledge tasks, users should "start with Claude Opus 5.5, our strongest daily driver".
- The [choosing-a-model page](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) says that if your evals at xhigh or max effort on Opus 5.5 "still fall short on demanding reasoning or long-horizon agentic work, move to Claude Fable 5.2".
- Fable 5.2 is described as "Anthropic's most capable model open to all customers", for agent sessions that run for hours, multistep deep research, and analysis carried through to a finished document, spreadsheet or deck.

So the decision isn't "coding model vs writing model". Both do both. It's a **cost-vs-ceiling** decision: Opus 5.5 for most work, Fable 5.2 for the hardest tail.

## Benchmarks Anthropic published

From Anthropic's Fable 5.2 announcement. Fable scores are at the highest available effort with safeguards on.

| Benchmark (what it tests) | Fable 5.2 | Opus 5.5 | Fable 5.1 |
|---|---|---|---|
| FrontierCode 2.0 (agentic coding) | 49.1% | 45.5% | 32.4% |
| FrontierSWE v2 (agentic coding) | 69.9% | 62.3% | 56.3% |
| AutomationBench (business workflows) | 51.4% | 42.5% | 31.4% |
| OSWorld 2.1 (computer use) | 89.3% | 87.2% | 83.5% |
| Humanity's Last Exam, with tools | 74.2% | 67.7% | 65.6% |
| Remote Labor Index | 41.3% | 21.3% | 17.9% |

Three details from the same announcement change how to read that table:

1. **Effort matters as much as the model.** At *high* effort, Anthropic reports Fable 5.2 at 45.3% on FrontierCode, essentially level with Opus 5.5's 45.5%. The big lead comes at xhigh.
2. **Medium-effort Fable can be the cheaper option.** Anthropic says Fable 5.2 at medium effort is about level with Opus 5.5 at max effort on FrontierCode, for roughly half the cost per task. So "Fable is twice the price" is per token, not always per task.
3. **The jump from 5.1 is large.** Fable 5.2 beats Fable 5.1 on every row, often by 10 points or more, and Anthropic says it generates output up to 30% faster.

These are vendor numbers on Anthropic's own harness. Use them to decide what to test, not as a final answer.

## Practical routing rule

This is how I would apply Anthropic's guidance in an agent or coding pipeline. It's my suggestion, not an Anthropic rule:

| Task | Start with | Escalate to Fable 5.2 when |
|---|---|---|
| Bug fixes, refactors, feature work | Opus 5.5 (medium) | Tests keep failing after raising Opus to high or xhigh effort |
| Code review on pull requests | Opus 5.5 | Rarely; keep cost per review low |
| Long research or analysis | Opus 5.5 (high) | The output misses key steps or conclusions at xhigh |
| Multi-hour autonomous agent runs | Test both | Opus 5.5 drifts or stalls before finishing |
| Dual-use security work | Opus 5.5 | You need deeper analysis; note Fable's cyber safeguards (below) |

Whichever you pick, **set the effort level explicitly**. Opus 5.5 defaults to medium and Fable 5.2 to high, so swapping model IDs without setting effort also changes how much each one thinks, and how much you pay.

## Moving from Fable 5.1 to Fable 5.2: what breaks

Changing the model ID is not enough. Anthropic's [migration guide](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide) lists four breaking changes:

1. **Changed history plus thinking blocks returns a 400.** If you change the system prompt, tools or earlier messages mid-conversation and then send thinking blocks back, the prefix check fails. Keep conversation history append-only. As a stopgap you can set `prefix_mismatch_behavior` to `"drop_block"`, but the guide warns this can raise output tokens.
2. **Fable 5.1 can't read Fable 5.2 thinking blocks.** If you fall back from 5.2 to 5.1, the API silently drops them. The request succeeds, but the first turn after the switch can cost more and run slower. Opus 5.5 can't read them either.
3. **The old computer-use tool fails.** `computer_20251124` returns a 400 everywhere except Amazon Bedrock. Switch to `computer_toolset_20260801` (no beta header, no name or display dimensions) and update your agent loop.
4. **Advisor pairing is stricter.** With the beta advisor tool, a Fable 5.2 executor only accepts Fable 5.2 or Mythos 5.2 as its advisor. Fable 5.1 as advisor returns a 400.

And three behavior changes that won't error but will surprise you:

- **"Don't think, just answer" no longer works.** At medium effort and above, Fable 5.2 keeps thinking even if the prompt asks it not to. Remove those lines and lower the effort level instead.
- **It may start its own subagents.** At xhigh and max effort in agentic coding, Fable 5.2 can launch subagents to review its work. That can be a large share of session cost.
- **Thinking counts toward `max_tokens`.** A small `max_tokens` can end the response after the thinking block with no text. Raise it or lower the effort.

Also note: Fable 5.2 rejects forced tool use (`tool_choice` of `any` or `tool`), prefill, `temperature`/`top_p`/`top_k`, and disabled or manual thinking budgets with a 400.

## Moving from Opus 5.5 to Fable 5.2

If you route hard tasks from Opus 5.5 to Fable 5.2, the guide flags:

- **Data retention:** Fable 5.2 requires 30-day retention. On the Claude API, requests without it return a 400.
- **Default effort:** high on Fable 5.2 vs medium on Opus 5.5. Set it explicitly.
- **No round trip of thinking:** Opus 5.5 can't read Fable 5.2 thinking blocks, so plan fallbacks as fresh turns.
- **Structured outputs** (`strict: true` and `output_config.format`) aren't supported in CMEK organizations on Fable 5.2.

## Safeguards: fewer unnecessary blocks

Fable 5.2 keeps classifiers that block high-risk cyber activity (such as exploit generation) and most research-biology tasks. Anthropic says they are "as robust as those of Fable 5.1", but in early testing they produced **about 55% fewer blocks overall**: about 60% fewer in cybersecurity and 40% fewer in biology. Blocked requests are answered by another Claude model instead (Opus 4.8 for cyber, Opus 5 for biology).

Organizations verified through Anthropic's Cyber Verification Program can use **Claude Mythos 5.2**, the same model with safeguards tuned for security work, at the same price. See [What is Claude Mythos?](/blog/what-is-claude-mythos-5-1-explained) for how that works.

## Where you can use them

Both models are on the Claude API, Amazon Bedrock, Google Cloud (Anthropic managed and Google managed), Microsoft Foundry and Claude Platform on AWS. Fable 5.2 doesn't need access approval on the API. In Claude apps, Anthropic says paid plans get Fable included for up to 50% of weekly usage limits on Pro and standard Team seats.

## If you're still on Fable 5.1

Fable 5.1 is still listed on Anthropic's models page at **$10 / $50** per million tokens, with a $0.25 cache read. Given that Fable 5.2 is cheaper, faster and stronger on every published benchmark, there's little reason to stay, apart from the migration work above. Plan the switch, test on a copy of your traffic, then move.

## My take

For most teams, the answer is unchanged: **Opus 5.5 is the default**. What changed in November is the escalation step. Fable 5.2 costs less than 5.1 and, by Anthropic's numbers, does much more, so the "premium tier" is easier to justify for the tasks that need it. The thing to watch is effort, not just the model: Fable 5.2 at medium effort may beat Opus 5.5 at max effort on cost per task, so test a few effort levels before deciding.

## Frequently asked questions

### Is Claude Fable 5.2 better than Opus 5.5?
On every benchmark in Anthropic's announcement, yes, at its highest effort. But it costs twice as much per token, and at high effort the coding gap on FrontierCode almost disappears (45.3% vs 45.5%). Anthropic still recommends starting with Opus 5.5.

### How much does Claude Fable 5.2 cost?
$8 per million input tokens and $40 per million output tokens, with $0.20 cache reads. Fast mode is $16 / $80. The Batch API is 50% off.

### Is Fable 5.2 cheaper than Fable 5.1?
Yes, by 20%: $8 / $40 versus $10 / $50.

### What is the model ID?
`claude-fable-5-2` on the Claude API. On Amazon Bedrock it is `global.anthropic.claude-fable-5-2`.

### Can I just swap claude-fable-5-1 for claude-fable-5-2?
Not safely. Check the four breaking changes above, especially edited conversation history with thinking blocks, the computer-use tool version and advisor pairing.

## Sources

- Anthropic: [Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2) (9 November 2026)
- Claude Platform Docs: [Claude Fable 5.2 overview](https://platform.claude.com/docs/en/models/fable-5-2/overview)
- Claude Platform Docs: [Fable 5.2 migration guide](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide)
- Claude Platform Docs: [Claude Opus 5.5 overview](https://platform.claude.com/docs/en/models/opus-5-5/overview)
- Claude Platform Docs: [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- Claude Platform Docs: [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) and [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)

Related on VNHAX: [What is Claude Mythos?](/blog/what-is-claude-mythos-5-1-explained) · [Gemini 4 Carbon vs Argon vs Neon vs Hydrogen](/blog/gemini-4-carbon-vs-argon-vs-neon-vs-hydrogen-which-to-use) · [Claude Sonnet 5.5 vs Sonnet 5](/blog/claude-sonnet-5-5-vs-sonnet-5-differences) · [Anthropic API version 2026-10-21 migration guide](/blog/anthropic-api-version-2026-10-21-migration-guide)
