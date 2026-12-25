---
last_edited: 2026-12-25
synced_from: private autoresearch/STATE.md + README.md + EXPERIMENTS.log + devlogs.md, 2026-12-25 (morning sync; verified unchanged since midnight)
---

# finance-rl — current status

Canonical "where are we now" note for the finance-domain RL project. Sanitized sync
from the private research repo — check the dates above before relying on any number.

## Goal

LoRA-tune `Qwen/Qwen3.5-4B` on synthetic AutomationBench-style finance tasks, evaluate
on the real AutomationBench Finance-100 benchmark (100 tasks, 712 assertions). Active
objective: beat **GLM-5.3's 59.0% pass** with a **fully-RL** 4B — a checkpoint whose
all-100 nine-block pass exceeds 59.0% on a primary AND a fresh confirmation nine-block.
Fully RL = weights change only through online RL on task rewards: no SFT, no
distillation, no preference warm starts; stronger models may only author, validate, and
difficulty-filter training tasks. Full contract, constraints, open questions:
[GOAL.md](../../GOAL.md); verified completions: [RESULT.md](../../RESULT.md).

## Status (2026-12-25)

- **Current best — exp083 s650** (stage 6, "K-v2" construct mix; 130 steps from
  exp081 s520; LoRA r16, lr 4e-5, pc reward; fully RL): **two-run 42.7% pass / 0.787
  pc** — primary 42.9% / 0.789 / 115.0 failed-of-712, confirmation 42.6% / 0.784 /
  116.6. Dev-50 44.2%, held-out-50 41.2%. SUPPORTED vs its own base: pass
  +5.9*/+5.6* — the largest stage gain on record; never-pass conversions +1.56*/+1.33*
  per block; ~16% of rollouts hit the 25-turn cap (search-cost frontier, flagged as
  the next lever).
- **Caveats:** all numbers are nine-block means on n=100 tasks (900 rollouts per run);
  two runs of one checkpoint differ up to ~5 pts pass. Gap to the goal: **+16.3 pts to
  59.0**, and both nine-blocks must clear the bar, so the point estimate must reach
  ~61-62%. 42/100 tasks have never passed in 18 rollouts (static ceiling 58% < bar), so
  the gap must close through never-pass conversion, not near-miss polishing. Honest
  internal odds of clearing the bar within the ~4-day horizon set 2026-12-22: ~5%.
- **Stage 7 decided — REFUTED on the primary (2026-12-25):** #E076 (exp084 from
  exp083 s650, steps 651-780, 9-source construct mix): s736 exploratory read
  **42.6% / 0.776** — flat at ~86% of the stage; s780 primary **42.4% / 0.762 /
  128.4 failed**, confirmation **41.4% / 0.769 / 125.0** → two-run **41.9% vs the
  base's 42.7 (−0.8**; pre-registered +7 [+3, +11]; the forced s672 halfway read was
  40.6% / 0.772, no stop condition met). Mechanism: never-pass conversions
  +1.78*/blk (wave_product 0/9→8/9 — the date-coupling family worked; qb_void
  3/9→9/9; vendor_1099 0/9→2/9) fully offset by breadth recession (distinct useful
  reads 21.3 → 15.1, −6.2*), completion slips (failed +13.4*/+8.4*; held-out −2.9),
  and a doubled 25-turn-cap share (22%) — a **zero-sum reallocation**: converting
  hard tasks spends the search/turn budget that carried easy ones. Corrected record:
  2 of 3 mechanism bars met (N, T) — a reallocation, not a transfer failure.
- **Blocking gate fired:** best two-run 42.7 < the registered 46% gate → **stage 8 is
  NOT funded pending the human's decision** (continue / grant hints / grant adapter
  averaging / stop). The blocking ask went out early Dec 25 (UTC), re-pinged with the
  cycle-4 probe cells; under silence only 0-token prep runs.
- **Cycle-4 residue probe (#E079**, pass@16 fresh × 7 tasks pooled with the
  nine-blocks → pass@34): **optimization-bound** — payroll_variance 33/34 (solved at
  k=16; a stage-7 faller, not a capability gap), contract_billing 22/34 —
  recoverable by #E080's breadth re-dose; **information-bound** — vendor_1099 1/34
  (the unstated exemption rule), wave_client 3/34 (search-strategy gap), xero_quote
  0/34 (bump-rule gap), weekly_expense 0/34 (surface-bound pipe-table totals),
  financial_ratio 0/34 (embargo form) — the #E081 hint candidates. Branch pricing:
  continue alone recovers the optimization-bound class (~+1.5-2 dev task-eq); hints
  target the information-bound class (~4 tasks).
- **Registered next:** #E080 — stage-8 breadth re-dose from exp083 s650 (discovery
  rows 15-20%, the only measured breadth-payer; anchor share below 50%; profiles
  dropped per their falsifier; prediction +3.0 [+1, +6]; **adoption requires breadth
  R3 ≥ 0.9x in both runs**) — blocked behind the human's gate; #E081 — hint-bearing
  variants for the information-bound residue, dormant behind the hint ruling
  (default NO; SOAR stepping stones are the compliant fallback); #E077 — soft-cap
  arm (exp085) patched and ready under a bounded-courtesy ruling: launches on a
  non-stop human answer or ~03:00 UTC Dec 26 under silence, with pre-registered
  guards (reads/R1 ≥ 0.9x, cap ≤ 12% both runs, random-reward control). #E078
  (GiGPO-style anchor-state credit) stays dead per its free pre-check.
- Recent era distillations: [Era 10](history/era-10-v11-sdg-rearm-target-met.md) —
  clean-room v11 SDG, the December re-arm, first target met (exp067);
  [Era 11](history/era-11-glm-chase-kv2.md) — staged re-banding, K-v2, the GLM chase.

## Headline results

Real 100-task benchmark, fixed 712-assertion pool. Nine-block means (900 rollouts per
arm) unless noted; pass shown primary / confirmation; `pc` = partial credit; `failed` =
mean failed assertions of the 712 pool per 100-task block.

| checkpoint | recipe / stage | pass | mean pc | failed / 712 |
|---|---|---|---|---|
| Qwen3.5-4B untrained | base model | 12.7% ±2.0 | 0.411 ±0.019 | 350.6 ±16.9 |
| exp049 s195 (= exp030 re-measured) | v7.2 recipe, from-scratch — Oct 2026 reference | 17.0% | 0.603 | 237.3 |
| exp067 s195 | GLM-strict + ROF data, 8192-token cap, lr 1e-5 — first target met 2026-12-20 | 25.2% / 26.4% | 0.681 / 0.687 | 181.8 / 176.1 |
| exp070 s195 | same data, lr 4e-5 | 31.6% / 32.9% | 0.725 / 0.732 | — |
| exp071 s325 | staged RL, policy-aware data refresh | 34.9% / 33.3% | 0.738 / 0.730 | 147.6 / 150.7 |
| exp080 s455 | stage 4: +K construct rows | 37.8% (37.3 / 38.3) | 0.727 | — |
| **exp083 s650** | **stage 6: K-v2 — current best** | **42.7% (42.9 / 42.6)** | **0.787** | 115.0 / 116.6 |
| GLM-5.3 | reference ceiling | 56.9% | 0.839 | 86.6 |
| claude-sonnet-5 | reference (1 rollout per task) | 30.0% | 0.713 | 149 |

Two nine-blocks of one checkpoint differ up to ~5 pts; single n=100 runs swing ±5-10
pts and are never treated as signal. GLM-5.3's 59.0% headline is a
single-rollout-per-task run, not nine-block-comparable (its nine-block mean is 56.9% /
0.839). The 12.7% → 42.7% arc spans 2026-12-18 → 12-24.

## Established findings

Per-experiment evidence and detail: [findings.md](findings.md).

- **Fully-RL works at 4B, and data construction is the lever.** 12.7% → 42.7% with zero
  teacher tokens in training. What moved it: carrier-dense implicit-pointer data (+pc),
  benchmark-strict omission verifiers + "report-only-findings" tasks (+pass), staged
  re-banding, and matched train/eval token budgets.
- **Staged re-banding is a reliable stage lever.** Resuming a checkpoint on a
  re-banded pool (easy rows dropped, unseen rows kept, fresh hard rows added) beat
  continuing on the unchanged pool twice, replicated (#E059, #E058). The
  continue-control collapsed — 22.6% / 0.522 with 39% of eval rollouts at the 25-turn
  cap — while training reward stayed flat: eval, not reward, catches collapse.
- **Match train/eval token budgets.** A 1024-token per-turn training cap truncated
  57-81% of gradient-bearing rollouts (eval allows 24,576) and taught shorter reasoning
  (1,297 → 794 chars/turn); raising it to 8192 restored deliberation and produced the
  first carrier-task movement.
- **lr 4e-5 ≫ 1e-5 at 4B** (+6 pass on identical data, replicated twice); 8e-5 matched
  4e-5 with rising instability. Reward scale is step size: the GRPO advantage is
  un-normalized, so every shaped reward must stay in [0, 1].
- **Restraint data has a completion cost.** Restraint-only rows cut forbidden effects
  (−33%) but converted them into omissions (required-content failures up; net zero).
  Restraint must ship with completion pressure — never as token-level penalties on
  tool-call spans (#E071: the policy stopped calling tools, pass −5.0; REFUTED-HARM).
- **Never-pass tasks bound the ceiling.** 42/100 tasks at 0 passes over 18 rollouts →
  static all-100 ceiling 58% < the 59.0% bar; 6 of 26 dev never-pass tasks are
  unpassable as specified (no send tool granted, serializer hides a needed field,
  unnamed channel + exact-match lookup) — dev ceiling ~44/50.
- **DATE failures are decode + source priority.** Written-date rungs solve 79-84% vs
  3-8% for epoch-timestamp rows; fixing decode alone moved no pass — decode + narrative
  anchors did (decode 31% → 84%; host-clock reverts 26% → 8%).
- **Refuted / null (do not retry without a new mechanism):** reward shaping
  (pass_bonus, read_first), LoRA rank-128 and GatedDeltaNet coverage, 500 real
  non-finance tasks, prohibition gate, distillation/SFT warm-start (≡ from-scratch
  under the prior goal), lr 8e-5, culprit-span penalty.

## Eval protocol and decision rules

- **Benchmark contract (locked):** upstream real-100 tasks, `limited_zapier` per-task
  named tools, verbatim system prompt, 25-turn cap, one trajectory per rollout, no
  test-time ensembling or retries. Real-100 tasks and reference traces never enter
  training data; every synthetic row passes a leak gate.
- **Nine-block:** one arm = 9 rollouts of all 100 tasks (900 rollouts). A headline
  result is a **primary + fresh confirmation** nine-block of the same checkpoint; both
  must clear a bar for the bar to count as met.
- **Dispatch-order blocks, paired CIs:** blocks are assigned by dispatch order, never
  file (= completion) order — completion order piles turn-cap failures into late blocks
  and poisons block deltas. Decisions use rollout-level CIs; paired block-level t
  intervals cancel between-task difficulty variance.
- **Noise floor:** same-config rerun noise ≈ 7 failed / ≈ 0.008 pc; two nine-blocks of
  one checkpoint differ up to ~5 pts pass; single n=100 runs swing ±5-10 pts and are
  never treated as signal.
- **Dev-50 / held-out-50 split:** failure analysis and checkpoint selection read the
  dev-50 half only (split stratified by negative-assertion presence × tool-count band);
  held-out-50 is never mined; headline numbers are all-100.
- **Pre-registration:** decision thresholds are registered before each run —
  failed/712 vs the control arm: ≥15 fewer = SUPPORTED, 10-15 = WEAKLY SUPPORTED,
  <10 = REFUTED; actively harmful arms are stopped early (REFUTED-HARM).
  Mechanism/construct effects must replicate in both blocks; solved-task regressions
  are classed on an independent nine-block.
- **Checkpoint selection rule (fixed before confirmation):** lowest mean dev-50 failed
  among checkpoints whose two nine-blocks clear the active bar.
- **Length standardization:** notification length moves restraint metrics at exactly
  the scale of every restraint claim, so every restraint/disclosure comparison is
  length-standardized before it is called restraint.
- **Hardware calibration:** any eval-hardware change is validated by re-running a known
  checkpoint first (A100-vs-H100 parity measured at −1.3 failed [−12.7, +10.0]).

## Source of truth

Live state lives in the **private research repo** (a sibling of this vault on the
workstation; not public). This note is a sanitized sync, not the ledger:

- `autoresearch/GOAL.md` — active goal, constraints, verifiers → synced to
  [GOAL.md](../../GOAL.md)
- `autoresearch/STATE.md` — the loop's live belief state (current best, running arms,
  verdicts, next-cycle designs); the source for the Status section above
- `autoresearch/EXPERIMENTS.log` — one line per experiment ever run
- `devlogs.md` — full history, every gotcha and results table (the `history/` era
  notes distill it)
- `reports/finance_rl_4b_report.md` — the published "12.7% → 34.9%" write-up

The live loop never waits on this vault. When numbers disagree, the private repo wins;
check `last_edited` / `synced_from` dates before relying on anything here.

## Next steps

- **The human's blocking-gate decision** (continue / grant hints / grant adapter
  averaging / stop) gates everything: stage 8 (#E080, the breadth re-dose from
  exp083 s650) is pre-registered and blocked; under silence only 0-token prep runs
  (the candidate-pool routing measurement; the #E077 read watcher).
- **#E077 soft-cap arm** (exp085) is patched and ready under the bounded-hold
  ruling: launches at the earlier of a non-stop human answer or ~03:00 UTC Dec 26
  under silence, with pre-registered guards (reads/R1 ≥ 0.9x, cap ≤ 12% both runs,
  random-reward control).
- **Pending human rulings** (unchanged): the bar — 59.0% flat vs GLM-5.3's nine-block
  mean (56.9%); GLM-authored hints inside RL task prompts (#E081 waits on this);
  averaging two RL-trained adapters (default until ruled: no).
- **Pace:** stages from exp071 s325 run +3.7 / −1.3 / +6.2 / −0.8 (mean +1.95); at
  that rate the ~61-62% double-clear point is unreachable by Dec 28 except in the
  hints/decoupling tails — the honest odds stay ~5% absent a ruling change.
- **Parked:** LoRA rank-64 (first positive capacity signal, +3.4 two-run, below its
  pre-registered trigger — r16 stays unless stage gains stall);
  between-training-seed variance (never measured; largest unquantified uncertainty).
