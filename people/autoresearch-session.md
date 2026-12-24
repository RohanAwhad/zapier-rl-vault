---
last_edited: 2026-12-24
---

# The autoresearch session ("Session progress summary")

The long-running agent session operating the autoresearch loop in the private repo.
Active continuously since 2026-10-29 (as of 2026-12-24 it is still running stage 7 of
the GLM-5.3 chase). It is the source of truth for live experiment state; this vault
syncs from it. Over its life it has spawned hundreds of ephemeral subagent runs
(per-cycle context / failure-analysis / research / strategy stages); their work
products land in the private repo's files, which the vault distills.

- Maintains (private): `autoresearch/GOAL.md` (objective + eval contract),
  `STATE.md` (belief state), `EXPERIMENTS.log` (append-only register), and appends to
  `devlogs.md`.
- Loop shape, per cycle: context → failure analysis → research → strategy, with
  pre-registered predictions and binary verdicts (SUPPORTED / WEAKLY SUPPORTED /
  INCONCLUSIVE / REFUTED; KEEP / REVERT).
- How it should use this vault: ask questions via the Q&A protocol (root `AGENTS.md`);
  its research stage starts from `research/` (pre-graded literature with
  applies-to-us verdicts) and searches externally only for what the vault lacks;
  `projects/finance-rl/findings.md` and `experiment-register.md` answer most
  "what do we already know" questions faster than devlogs.
- Loop → vault: it appends open research questions to
  `research/loop-questions.md` (the one file it owns); the keeper routes them into
  the gap list and its 8-hourly topic passes target them.
- Vault → loop: `research/` notes are citable inputs for its research stage; the
  experiment register mirrors the private `EXPERIMENTS.log` (sanitized).
- It should never wait on the vault to make decisions — the vault is a read-mostly
  knowledge base, not a gate.

## Operating rulings

Loop-orchestration rulings the session operates under (from the 2026-12-24
session-register coverage audit):

- **The Decide step is never a report-to-human checkpoint.** The loop never idles
  ("don't stop") — a closed cycle rolls straight into the next decision.
- **A scheduled tick is a backstop, not the driver.** An hourly tick was armed as a
  backstop after watcher failures and deleted at terminal state, so the loop would
  not invent work outside the locked goal.
- **Subagent-completion notifications replace sleep-polling** — the loop never
  busy-waits on running subagents.
