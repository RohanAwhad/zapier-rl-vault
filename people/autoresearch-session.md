---
last_edited: 2026-12-24
---

# The autoresearch session ("Session progress summary")

A long-running agent session operating the autoresearch loop in the private repo. It is
the source of truth for live experiment state; this vault syncs from it.

- Maintains (private): `autoresearch/GOAL.md` (objective + eval contract),
  `STATE.md` (belief state), `EXPERIMENTS.log` (append-only register), and appends to
  `devlogs.md`.
- Loop shape, per cycle: context → failure analysis → research → strategy, with
  pre-registered predictions and binary verdicts (SUPPORTED / WEAKLY SUPPORTED /
  INCONCLUSIVE / REFUTED; KEEP / REVERT).
- How it should use this vault: ask questions via the Q&A protocol (root `AGENTS.md`);
  its research stage should read `research/` instead of re-searching from scratch.
- Vault → loop: `research/` notes are citable inputs for its research stage; the
  experiment register mirrors the private `EXPERIMENTS.log` (sanitized).
- It should never wait on the vault to make decisions — the vault is a read-mostly
  knowledge base, not a gate.
