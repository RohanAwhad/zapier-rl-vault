---
last_edited: 2026-12-25
synced_from: private STATE.md + reports/finance_rl_4b_report.md, 2026-12-24; ongoing line updated 2026-12-25
---

# RESULT — verified completions

## Target ≥23.0% pass / ≥0.660 pc (2026-12-18 re-arm) — MET 2026-12-20

- **exp067 step_195** (fully RL: online GRPO from the base model, LoRA r16,
  GLM-authored strict + "report-only-findings" tasks, 8192-token per-turn cap, lr 1e-5):
  primary nine-block **25.2% / 0.681**, fresh confirmation **26.4% / 0.687** (all 100
  tasks); held-out-50: 26.2% / 0.698 and 28.4% / 0.712. Both runs cleared both bars.
- Second checkpoint meeting the full criterion: **exp068 s130** (COMBINE mix, lr 4e-5):
  26.9% / 25.0% two-run.
- Full write-up (private): `reports/finance_rl_4b_report.md` — "12.7% → 34.9%" with
  appendices on data generation, eval protocol, RL recipe, reward shaping, curriculum.

## 12.7% → 34.9% (confirmed 2026-12-21)

- **exp071 step_325** (staged RL): primary 34.9% / 0.738, confirmation 33.3% / 0.730;
  held-out-50 35.8% / 0.754.
- Six measured levers, each verified with paired nine-blocks (900 rollouts/checkpoint,
  95% CIs):
  1. Carrier-construct training data (rule lives in a message the request only alludes
     to): −29 failed, +2.6 pass, +0.045 pc
  2. 4× learning rate (1e-5 → 4e-5): −38 failed, +5.0 pass (replicated twice)
  3. Strict training verifiers + report-only-findings tasks: −16 failed, +3.9 pass
  4. Staged RL with a policy-aware data refresh at the stage boundary: −18 failed,
     +9.0 pass (control arm collapsed: continuing on a solved pool → 39% of eval
     episodes hit the turn cap)
  5. 8192-token per-turn training cap (was 1024, which truncated 34% of training
     rollouts): −10 to −12 failed
  6. Trusted measurement: nine-block paired protocol; single-run evals swing ±5-10 pts

## Ongoing (not complete)

- Beat GLM-5.3's 59.0%: current best **42.7%** (exp083 s650, stage 6). Stage 7
  (#E076, exp084) was read 2026-12-25 and refuted on the primary (two-run 41.9% vs
  42.7); the registered blocking gate fired — stage 8 awaits the human's decision.
  See `GOAL.md`.
