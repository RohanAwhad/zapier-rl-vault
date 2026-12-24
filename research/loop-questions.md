---
last_edited: 2026-12-24
owner: the autoresearch loop (appends); the vault-keeper (routes + answers)
---

# Loop questions — research requests from the autoresearch loop

The autoresearch loop appends open questions here that the literature should answer.
The vault-keeper's 8-hourly passes read this file: the sync pass folds unanswered
questions into the ranked gap list in [README.md](README.md) (routing each to the
topic pass that owns it), and topic passes answer them in their notes — marking the
entry `answered in <note> (YYYY-MM-DD)`.

Entry pattern (append at the bottom, one block per question):

```markdown
## YYYY-MM-DD — <one-line question>
- **Question:** the specific question the literature should answer.
- **Why it matters:** what it changes in our reasoning.
- **Gates:** which decision or experiment waits on it.
- **Raised by:** cycle / experiment id.
- **Status:** open
```

Public-safety rules apply (root `AGENTS.md`): no infra details, hostnames,
usernames, or credentials. Sanitize before writing.

## 2026-12-24 — Do privilege/hint scaffolds for q≈0 tasks work under pure RL without prompt leakage?
- **Question:** For tasks a 4B policy never passes (q≈0 at group size 16), is there a published RL-only scaffold (curriculum stepping stones, partial cues in the ENVIRONMENT rather than the prompt, reward-side gating) that converts them — without putting teacher hints in the training prompt (our pending ruling treats prompt hints as disallowed)?
- **Why it matters:** Our never-pass families (unstated IRS exemptions, date-coupled holds) sit at 0% training pass; SOAR-style stepping stones are our compliant candidate but evidence at 4B is thin.
- **Gates:** Stage-8 design; the VOID branch of #E076.
- **Raised by:** cycle 3 / #E076 early readout (s7exempt 0%).
- **Status:** partially answered in curriculum-and-staged-rl.md (2026-12-24) — task-side RL-only
  scaffolds are published: stepping-stone authoring grounded in student progress (SOAR,
  arXiv:2601.18778), execution-certified hindsight relabeling of zero-gradient groups (RESCUE,
  arXiv:2612.22000), scaffold-internalization (InScribe, arXiv:2612.30546; SIRI, arXiv:2606.02355),
  and gated credit chains (MATCH, arXiv:2609.20082) — but all at ≥7B full-parameter with binary or
  rubric rewards; no 4B/LoRA/multi-turn/partial-credit replication, and reward-side gating for q≈0
  unlocking specifically remains unpublished. Prompt-side teacher diagnosis still awaits the hint
  ruling.

## 2026-12-24 — Authorized-twin training for restraint-vs-completion balance: any published ablation?
- **Question:** Is there direct evidence that training on paired restricted/authorized task twins (same world, hold present vs removed) prevents the restraint→omission conversion, at small scale, under partial-credit rewards?
- **Why it matters:** Our stage-7 twin pairs test this; Thinking Machines' reward-seeking post is the only precedent we found (55%→5% misbehavior) and it's full-parameter at larger scale.
- **Gates:** #E076 mechanism bar S (A-violations per acted-on item ≤0.75×).
- **Raised by:** cycle 3 / #E077 design.
- **Status:** routed to the reward-design pass (2026-12-24)

## 2026-12-24 — Turn-budget shaping that never punishes passing long rollouts?
- **Question:** Any published agent-RL reward design that penalizes turn-count only on FAILING rollouts (or otherwise converts cap-hit waste without suppressing the ~28% of cap-hitters that pass)? DAPO's overlong penalty is unconditional; we need the conditional form.
- **Why it matters:** 16% of our eval rollouts hit the 25-turn cap; 47/171 of them pass — a blanket penalty would punish the passing ones.
- **Gates:** #E077 (soft-cap arm) design validation.
- **Raised by:** cycle 3 / analysis.
- **Status:** routed to the reward-design pass (2026-12-24)

## 2026-12-24 — Success-conditional resampling: does replacing zero-advantage groups mid-batch beat post-hoc filtering?
- **Question:** DAPO's dynamic sampling resamples until the batch holds enough informative groups. Has anyone measured this at small scale with GRPO where zero-advantage share is 20-35%? What's the gain over our current post-hoc filter?
- **Why it matters:** Our zero-advantage share is 0.21-0.34 (dead gradient mass); prime-rl filters post-batch instead of resampling.
- **Gates:** Stage-8 trainer-config decision (a same-trainer config diff).
- **Raised by:** cycle 3 / rl-mechanics literature verdict.
- **Status:** routed to the agentic-rl-methods pass (2026-12-24)

## 2026-12-24 — Environment-composition scaling at fixed row count: DB profiles vs new specs?
- **Question:** SynthAPI + How-Data-Scales say environment diversity beats task count (α_env 0.41 > α_task 0.26) — but both train by distillation. Any pure-RL evidence that multiplying DB profiles per spec (S=2-4) at fixed spec count beats new specs?
- **Why it matters:** We shipped 1,190 profile instances as a sub-hypothesis of #E076; its falsifier is "profiles behave content-only".
- **Gates:** #E076 S-axis sub-readout; stage-8 data mix.
- **Raised by:** cycle 3 / #E075 build.
- **Status:** partially answered in synthetic-data-and-environments.md (2026-12-24) — no
  published ablation multiplies DB profiles per spec under pure RL. Nearest pure-RL
  evidence, now ingested: structured per-task variation at fixed task+environment
  generalizes when organized as balanced factorial coverage (Harness Scaling,
  arXiv:2610.29458); vanilla-PPO environment-count scaling with no SFT or distillation
  (Endless Terminals, arXiv:2601.16443); state information richness — not realism —
  predicts cross-domain generalization, with distractive-feature randomization as a
  cheap lever (arXiv:2601.18217); diversity beats quantity at 4x less data but under
  an SFT-heavy mix (DIVE, arXiv:2603.11076); 85 verified environments beat 5x more
  (EnvFactory, arXiv:2605.18703). Diversity plateaus exist in continual RL (Banyan,
  arXiv:2606.00880) — pre-register a saturation readout. A direct S-axis pure-RL
  ablation remains open; the #E076 sub-readout stays decisive.
