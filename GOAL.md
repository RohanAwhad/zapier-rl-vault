---
last_edited: 2026-12-25
synced_from: private autoresearch/GOAL.md + STATE.md + EXPERIMENTS.log, 2026-12-25 (morning sync; no milestones since midnight)
---

# GOAL — beat GLM-5.3's 59.0% pass with a fully-RL Qwen3.5-4B

## Outcome

LoRA-tuned `Qwen/Qwen3.5-4B`, trained only by online RL, beats **GLM-5.3's 59.0% pass
rate** on the real AutomationBench Finance-100 benchmark under the locked eval protocol:
a checkpoint whose all-100 nine-block pass is **> 59.0% on a primary AND a fresh
confirmation nine-block** (independent eval runs of the same checkpoint).

## Baseline (as of 2026-12-25)

- Current best: **exp083 s650** (stage 6, "K-v2" construct mix, from exp081 s520):
  two-run **42.7% / 0.787** (dev-50 44.2%, held-out-50 41.2%). SUPPORTED: +5.9 pass vs
  its base; mechanism bars met; never-pass conversions +1.56/+1.33 per block.
- Previous best exp080 s455: 37.8% / 0.727. Untrained base: 12.7% / 0.411.
- References (same protocol): GLM-5.3 nine-block 56.9% / 0.839 (its single run was
  59.0% / 0.835); Claude Sonnet 5 (1 rollout) 30.0% / 0.713.
- Gap: **+16.3 pts** to 59.0. Both nine-blocks must clear the bar, so the point
  estimate must reach ~61-62%.
- Pass is concentrated: 42/100 tasks never pass (18-rollout bands); exceeding 59%
  requires converting never-pass tasks, not polishing near-misses. GLM solves ~half of
  the 4B's never-pass dev tasks — that sub-pool is the learnable target.
- **Stage 7 (#E076, exp084 from exp083 s650) read and REFUTED on the primary
  (2026-12-25):** s736 exploratory 42.6% / 0.776 (flat at ~86% of the stage); s780
  primary 42.4% / 0.762 / 128.4 failed, confirmation 41.4% / 0.769 / 125.0 → two-run
  **41.9% vs the base's 42.7 (−0.8**; pre-registered +7 [+3, +11]). The never-pass
  frontier moved (+1.78*/blk: wave_product 0/9→8/9, qb_void 3→9/9, vendor_1099
  0/9→2/9) and DATE decode held (90.4%), but breadth receded (distinct useful reads
  −6.2*), completion slipped (held-out −2.9), and the 25-turn-cap share doubled to
  22% — a **zero-sum reallocation**, not a transfer failure (2 of 3 mechanism bars
  met). The forced s672 halfway read was 40.6% / 0.772 (no stop condition met).
  exp083 s650 stays the best confirmed.
- **The registered blocking gate fired** (best two-run 42.7 < 46%): stage 8 is NOT
  funded pending the human's decision (continue / grant hints / grant adapter
  averaging / stop). The ask went out early Dec 25 (UTC), re-pinged with the cycle-4
  probe cells; branch pricing: continue ~0.02-0.05, continue+hints ~0.15-0.25.
- **Cycle-4 residue probe (#E079**, 7 tasks × 16 fresh rollouts pooled with the
  nine-blocks → pass@34): the residue splits into **optimization-bound**
  (payroll_variance 33/34 — solved at k=16; contract_billing 22/34 — recoverable by
  a breadth re-dose) and **information-bound** (vendor_1099 1/34, wave_client 3/34,
  xero_quote 0/34, financial_ratio 0/34, weekly_expense 0/34 — hint/stepping-stone
  candidates).
- **Registered next:** #E080 — stage-8 breadth re-dose from exp083 s650 (prediction
  +3.0 [+1, +6]; adoption requires breadth R3 ≥ 0.9x in both runs), blocked behind
  the human's "continue"; #E081 — hint arm, dormant behind the hint ruling (default
  NO); #E077 — soft-cap arm held as a bounded courtesy (launches on a non-stop human
  answer or ~03:00 UTC Dec 26 under silence). #E078 (GiGPO-style credit) stays dead
  per its free pre-check.

## Constraints

- Base model stays Qwen3.5-4B (hard). LoRA capacity may grow; policy served as base + LoRA.
- **Fully RL:** weights change only through online RL on task rewards. No SFT on
  teacher/expert trajectories, no distillation, no offline preference tuning. Stronger
  models (GLM-5.3 et al.) may author, validate, and difficulty-filter RL tasks and serve
  as references — the 4B never sees their tokens.
- Eval contract locked: upstream real-100, `limited_zapier` per-task named tools,
  verbatim system prompt, 25 turns, single trajectory per rollout, no test-time
  ensembling or retries.
- Finance-100 tasks and reference traces never enter training data; leak gates on every
  synthetic row.
- Concurrency ceiling on the model-serving platform (≤16 requests in flight).

## Verifiers

- Primary: all-100 nine-block (9 × 100 rollouts, dispatch-order blocks), paired block
  CI + rollout-level CI.
- Done: > 59.0% pass on primary AND confirmation nine-blocks of the same checkpoint.
- Decision thresholds pre-registered (failed/712: ≥15 fewer = SUPPORTED, 10-15 WEAK,
  <10 REFUTED); failure analysis on dev-50 only; held-out-50 never mined.
- Checkpoint selection rule: lowest mean dev-50 failed among checkpoints whose two
  nine-blocks clear the bar.

## Open questions (2026-12-24)

1. Bar: 59.0% flat, or GLM-5.3's nine-block mean (56.9%) under the identical protocol?
   (human decision)
2. Can the 4B learn epoch-timestamp decoding via RL (a coarse→fine ladder)? DATE-task
   rungs with written dates solve 79-84% vs 3-8% for epoch-timestamp rows.
3. Can completion pressure be paired with restraint constructs so negative AND positive
   checks improve together? (restraint data alone converts forbidden effects into
   omissions)
4. Do repeated data refreshes keep paying (~+5/stage) or saturate?
5. Is 4B + LoRA r16 capacity-bound below 59%? (rank was never raised; GatedDeltaNet
   coverage changed speed, not endpoint)
6. Is the residue a credit-assignment problem (one deterministic failing check per task
   → zero GRPO variance) that a turn-localised per-assertion advantage could fix?
7. How large is between-training-seed variance? (never measured)

## Goal history

- **2026-10-04 (superseded):** improve the training task distribution with focus on
  restraint. Closed 2026-10-06: four independent lever families (restraint supervision,
  dataset volume, act/abstain, distillation warm-start) all refuted at 4B under the
  then-locked reward.
- **2026-12-18 re-arm:** 4B became a hard constraint; reward shape and LoRA capacity
  became available levers; new SDG pipelines on GLM-authored tasks. Target ≥23.0% pass
  / ≥0.660 pc — **MET 2026-12-20** (exp067 s195: 25.2%/26.4% two-run).
- **2026-12-21:** staged RL with data refresh → exp071 s325: 34.9% / 0.738.
- **2026-12-22 (current):** bar raised to GLM-5.3's 59.0%. Cycles 1-3 → stage-6 K-v2
  (exp083 s650): 42.7% two-run. Stage 7 (#E076, exp084) training as of 2026-12-24.
- **2026-12-24 (evening):** stage-7 halfway check — the registered trigger forced an
  s672 eval: 40.6% / 0.772 single nine-block, no stop condition met; training
  continues toward s780. No new best; the bar and current best are unchanged.
- **2026-12-25 (midnight):** stage 7 (#E076) decided — REFUTED on the primary
  (two-run 41.9% vs 42.7): never-pass gains (+1.78*/blk) fully offset by breadth
  recession and completion slips. No new best; exp083 s650 holds. The blocking gate
  fired (< 46%): stage 8 awaits the human; the cycle-4 probe split the residue into
  optimization-bound vs information-bound (#E079), pricing the continue vs
  continue+hints branches.
- **2026-12-25 (morning):** no milestones — the blocking ask remains unanswered;
  stage 8 (#E080) stays blocked and only 0-token prep runs (the #E080
  candidate-pool routing measurement; the #E077 read watcher). exp083 s650
  holds; #E077's bounded hold runs toward ~03:00 UTC Dec 26 under silence.
