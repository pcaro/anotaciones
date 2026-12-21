Title: model-capabilities: domain tiers for AI models on top of models.dev
Date: 2026-12-21 12:00
Category: IA
Tags: ai, models, benchmarks, opencode, models-dev, tools
Slug: model-capabilities-prime-radiant
Lang: en
featured_image: /images/model-capabilities.png
Summary: Prime Radiant's model-capabilities publishes S/A/B/C tiers across 20 capability axes, effort guidance, and cost/capability frontiers on top of models.dev, with open JSON and built-in OpenCode filters. Right next to aa-opencode.

[model-capabilities](https://primeradiant.com/model-capabilities/) (source at [prime-radiant-inc/model-capabilities](https://github.com/prime-radiant-inc/model-capabilities)) is an open AI model capability database built on top of `models.dev`, refreshed daily via GitHub Actions and published as both a static explorer and machine-readable artifacts with no API key required.

![Prime Radiant model-capabilities web explorer](/images/model-capabilities.png)

What makes it stand out from the usual leaderboards:

- **Domain tiers instead of a single score**: ranks 600+ models into `S / A / B / C` tiers (calibrated with a Bayesian Beta-IRT model over the rolling 6-month active cohort) across **20 specific axes** —software engineering, terminal ops, architecture, UI, long horizon, orchestration, fast grunt, and more— combining independent benchmarks (Epoch AI, Terminal-Bench, LMArena, OSWorld-V2, Aider Polyglot, OpenRouter).
- **Effort guidance and cost frontiers**: alongside tiers, it tracks recommended reasoning effort (`high`, `xhigh`, `max`) and a *Frontiers* view for cost vs. capability.
- **Built for tools and agents**: publishes [`capabilities.json`](https://primeradiant.com/model-capabilities/capabilities.json), [`capabilities.md`](https://primeradiant.com/model-capabilities/capabilities.md), and `llms.txt` under MIT / CC-BY 4.0, no sign-up or keys needed.

## How it relates to aa-opencode

I built [aa-opencode](https://pablocaro.es/en/aa-opencode) ([GitHub](https://github.com/pcaro/aa-opencode)) to scratch the exact same itch: looking at the OpenCode catalog and figuring out which models are actually worth picking instead of guessing by name.

They complement each other nicely. `aa-opencode` pulls from Artificial Analysis (which requires an API key and heuristic slug matching) to surface **output speed (tok/s)** and **actual OpenCode vs. public price differences** alongside broad intelligence and coding indices. `model-capabilities`, on the other hand, already uses canonical `models.dev` IDs —it even ships with built-in **OpenCode** and **OpenCode Go** provider filters— and fills in what was missing: per-task tier breakdowns, effort guidance, and daily update history.

With `capabilities.json` open and already keyed by `models.dev` IDs, wiring it into `aa-opencode` as a second data source (or feeding `capabilities.md` straight to an agent) is almost trivial.

*Original sources*: [primeradiant.com/model-capabilities](https://primeradiant.com/model-capabilities/) and [prime-radiant-inc/model-capabilities](https://github.com/prime-radiant-inc/model-capabilities)
