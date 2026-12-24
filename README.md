---
last_edited: 2026-12-24
---

# zapier_vault

Public memory vault for a single private research project: **training Qwen3.5-4B (LoRA,
online RL only) to pass the AutomationBench Finance benchmark**.

This vault is the durable, shareable half of that project's memory. The private repo
holds infrastructure and full logs; this one holds what survives an individual session:

- **Status** — where the project is right now
- **Findings** — established results with their evidence and caveats
- **History** — era-by-era distillation of every experiment line (2026-09 → today)
- **Research** — a continuously-ingested literature library (arXiv surveys mapped to the
  project's open problems)

## Why a vault

Agent sessions are ephemeral; the knowledge they produce shouldn't be. Any session — the
research loop, a literature surveyor, a fresh thread — can read this repo for full
context, ask it questions, and append what it learns. Git history is the audit trail.

## Entry point for agents

Read [`AGENTS.md`](AGENTS.md) first: vault map, update rules, public-safety rules, Q&A
protocol, and the research-ingestion protocol.

## Current headline (2026-12-24)

Fully-RL Qwen3.5-4B: **12.7% → 42.7% pass** on the real 100-task benchmark
(nine-rollout protocol, two-run confirmed). Active goal: beat GLM-5.3's 59.0%.
Details: [`projects/finance-rl/README.md`](projects/finance-rl/README.md).
