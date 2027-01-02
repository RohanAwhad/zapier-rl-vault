---
last_edited: 2027-01-02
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
  ruling. *Morning update (2026-12-25, architectures pass, small-model-capacity.md):* pure-RLVR
  q≈0 conversion now has two existence proofs with no hints and no scaffolds — ProRL's paper
  body (arXiv:2505.24864; 1.5B full-parameter: "many tasks where the base model fails to
  produce any correct solutions regardless of the amount of sampling" reach "100% pass rates,"
  gains anti-correlating with base pass@128) and Ariadne (arXiv:2511.00710; RLVR solves maze
  tasks where the base scores "0% accuracy despite increasing pass@k sampling budgets,"
  transferring zero-shot). Both are full-parameter and far from tool agents (VLM spatial
  navigation; 1.5B math/logic), so the 4B/LoRA/multi-turn/partial-credit replication gap
  stands. *Ruling update (2026-12-25 afternoon sync):* the premise is superseded — the
  human GRANTED GLM-authored hints in training prompts for the probe-confirmed q≈0
  families (eval prompts verbatim; every hint row ships a no-hint twin; no teacher
  tokens as targets), so the prompt-side arm is live as #E081; the RL-only-scaffold
  question stays open for whatever hints do not reach, and SOAR-style stepping stones
  remain the complement, not just the fallback. *Update (2026-12-26 afternoon sync):*
  the prompt-side arm was refuted locally — exp086 (hints 12%) regressed to 36.9%
  with a 33.8% eval turn-cap blowout, the no-hints control read flat (40.6%), and
  the hint families did not transfer to dev in any variant (vendor_1099 0/9
  everywhere); hints are RETIRED from stage 9 (hinted twins 77% vs primaries 24%).
  The RL-only-scaffold question is now the live route to the information-bound
  residue, and SOAR-style stepping stones regain priority over the fallback role.
  *Update (2026-12-27 midnight sync):* the cycle-5 arbiter read (#E085) sharpened
  the routing — three instrumented nine-blocks show the never-pass noise core
  fails low-entropy (the fail side is at-or-above the passing anchor's confidence
  in 21/22 cells; ρ = S_fail/S_pass never exceeds 1.5 on any arm): committed
  wrong priors, not exploration deficits. Stage 9 therefore routes retention
  doses (#E086, with full enumeration doses) + SCPO step credit (#E087, offline
  gate passed) as the live arms; the curriculum pilot stays parked and entropy
  management stays off the watch list. SOAR-style stepping stones remain the
  complement for information-bound rows the doses don't reach.

## 2026-12-24 — Authorized-twin training for restraint-vs-completion balance: any published ablation?
- **Question:** Is there direct evidence that training on paired restricted/authorized task twins (same world, hold present vs removed) prevents the restraint→omission conversion, at small scale, under partial-credit rewards?
- **Why it matters:** Our stage-7 twin pairs test this; Thinking Machines' reward-seeking post is the only precedent we found (55%→5% misbehavior) and it's full-parameter at larger scale.
- **Gates:** #E076 mechanism bar S (A-violations per acted-on item ≤0.75×).
- **Raised by:** cycle 3 / #E077 design.
- **Status:** answered in reward-design.md (2026-12-24, evening pass) — yes, at 4B. Shortcuts and
  Boundaries (arXiv:2611.12865) trains Qwen3.5-4B Base with GRPO on paired authorization twins
  (same physical task, score, and dynamics; only the allowance cap differs) with a binary
  history-level violation penalty (λ=1): expanded-authority use stays at 45/48 (task-only 48/48)
  while restricted-context violations fall 36/48 → 4/48 and safe completion reaches 44/48
  (task-only 12/48); safety transfers to unseen changing-evidence tasks (safe completion 53.1% →
  89.1%) with full real work retained — restraint did not convert to omission. Learned Restraint
  (arXiv:2608.18351) independently trains Qwen3.5-4B with deterministic per-action auditors and a
  sufficient-authority-envelope penalty: excess-authority errors 4.56% → 0.79% (0.17×, under the
  0.75× bar-S ratio) with capability retention and prompt-directed improvement. Residual gap vs
  our setting: both leave parameterization unstated (LoRA untested) and use graded/binary rewards —
  no per-assertion partial-credit replication; #E076's twin readout stays decisive locally.

## 2026-12-24 — Turn-budget shaping that never punishes passing long rollouts?
- **Question:** Any published agent-RL reward design that penalizes turn-count only on FAILING rollouts (or otherwise converts cap-hit waste without suppressing the ~28% of cap-hitters that pass)? DAPO's overlong penalty is unconditional; we need the conditional form.
- **Why it matters:** 16% of our eval rollouts hit the 25-turn cap; 47/171 of them pass — a blanket penalty would punish the passing ones.
- **Gates:** #E077 (soft-cap arm) design validation.
- **Raised by:** cycle 3 / analysis.
- **Status:** partially answered in reward-design.md + agentic-rl-methods.md (2026-12-24, evening
  pass) — the failing-only conditional form is still unpublished, so #E077's condition remains
  locally novel. Published neighbors now ingested: RLVP (arXiv:2607.07435) — verifiable path
  penalties supply the within-group variance that outcome rewards lack (including in all-fail
  groups), the outcome reward anchors against the inaction trap, four design rules for penalties;
  Budget-Aware Rewards (arXiv:2610.28409) — 11-objective sweep at Qwen3.5-4B on AppWorld: sigmoid
  overspend penalty best within-budget success, fixed negative best natural compliance, penalties
  keyed to exceeding a stated budget; PlanPO (arXiv:2608.17289) — the success-conditioned mirror
  (efficiency credit among passing trajectories only); BudgetMix (arXiv:2611.06483,
  small-model-capacity.md) — vary interaction budgets during training instead of shaping.
  Adopt RLVP's design rules as #E077 pre-registered checks; use 2610.28409's sigmoid finding for
  the ramp shape. *Overnight update (2026-12-25, reward-design.md):* the outcome-conditioned
  mirror now exists — penalize-length-only-on-correct works (26% shorter, accuracy held) while
  penalize-every-answer collapses to 3-token outputs with reward still rising, because in all-fail
  groups the penalty is the only within-group variance (arXiv:2612.23441) — the sharpest published
  risk analysis for #E077's failing-only form; and ALP (arXiv:2506.05256) supplies the safeguard:
  gate β by per-prompt solve rate so never-pass tasks explore unhindered. Pre-registered checks
  now include the collapse signature (reward rising while lenient accuracy falls).
  *Update (2026-12-26 afternoon sync):* both local reads are in — #E077's
  failing-only soft cap is a confirmed cost fix (cap 22% → ~3% at flat pass) with
  the R1 enumeration breach (0.52x) matching the predicted suppression, and the
  stage-8 stack (#E083/exp088) halved the hint-driven blowout (33.8% → 18.1%) at
  flat pass; the soft cap now enters #E086 as a designed anchor9-only component,
  with EAPO-style difficulty conditioning / ALP's solve-rate gate as the
  pre-registered R1-safe rule to verify.

## 2026-12-24 — Success-conditional resampling: does replacing zero-advantage groups mid-batch beat post-hoc filtering?
- **Question:** DAPO's dynamic sampling resamples until the batch holds enough informative groups. Has anyone measured this at small scale with GRPO where zero-advantage share is 20-35%? What's the gain over our current post-hoc filter?
- **Why it matters:** Our zero-advantage share is 0.21-0.34 (dead gradient mass); prime-rl filters post-batch instead of resampling.
- **Gates:** Stage-8 trainer-config decision (a same-trainer config diff).
- **Raised by:** cycle 3 / rl-mechanics literature verdict.
- **Status:** partially answered in agentic-rl-methods.md (2026-12-24, evening pass) — no
  published small-scale A/B of mid-batch resampling vs post-hoc zero-advantage filtering exists,
  so the same-trainer config diff stays decisive. What the pass added: the group-std identity
  (arXiv:2607.00152) proves divide/drop/filter are three operations on one number — the group std
  is exactly the update size for right-or-wrong rewards — so our un-normalized-advantage +
  post-hoc-filter stack is one coherent dial setting, with a corollary for per-prompt weighting
  and group-size allocation; RIDGE (arXiv:2610.25330) replaces resampling with posterior banding
  that only mixed groups move, beating dynamic sampling at 29.6% fewer rollouts and 32.7% fewer
  tool calls — direct evidence the resampling bill is real. See also curriculum-and-staged-rl.md's
  DA3PO (dynamic-sampling filtering amplifies incorrect responses on hard prompts), AVSPO
  (zero-rollout virtual samples), Aperture (split-probability probe prior at 1.7B/4B), and RESCUE
  (hindsight relabeling of zero-gradient groups): the literature favors cheaper-than-resampling
  repairs at every turn. *Overnight update (2026-12-25, agentic-rl-methods.md):* the efficiency
  question is now answered from the selection side — TSC (arXiv:2611.39369) reaches DAPO's
  accuracy at ~half the rollouts by predicting split prompts before generation (one-shot
  filtering recovers half to two thirds of its gain; a graded-reward research-agent arm included),
  so mid-batch resampling is rollout-dominated at small scale in published evidence; and the
  filter-metric audit (arXiv:2609.13866) shows filter *semantics* are safety-critical under shaped
  rewards — binary-outcome filtering holds (EM 0.754) where shaped-score filtering collapses
  (0.040) at Qwen2.5-1.5B LoRA — a pre-registered config candidate: key the filter on binary pass,
  keep pc for the advantage. The same-trainer config diff stays decisive.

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

## 2026-12-25 — Zero-sum reallocation: does any published agent-RL stage avoid trading breadth for never-pass conversion?
- **Question:** When an RL stage converts never-pass tasks, is there published evidence of maintaining search breadth (distinct useful reads) simultaneously — e.g. via step-level credit, breadth-tied process rewards, or data mixing — at small scale? We measured conversion +1.78 task-eq/blk alongside reads -6.2* and cap +14pts.
- **Why it matters:** Stage 6 gained +6.2 by fixing breadth; stage 7 lost -0.8 by spending it. If the two are coupled at 4B, the path to 59% needs a decoupling mechanism, not more residue data.
- **Gates:** Stage-8 design; the blocking-ask decision.
- **Raised by:** cycle 3 / #E076 result.
- **Status:** partially answered in curriculum-and-staged-rl.md (2026-12-25, midnight pass) — no
  published agent-RL stage converts never-pass tasks while measuring search breadth (our reads
  metric stays locally novel), but the zero-sum is now literature-named and the coupling is shown
  to be a design property, not a law. Mechanisms: primacy bias — prolonged hard-problem training
  expands capability yet forgets easy-problem performance (arXiv:2611.04061); entrance narrowing —
  breadth is lost at the first action while alternative solutions stay executable (arXiv:2608.29188);
  compute misallocation / the Matthew Effect (arXiv:2609.13443, arXiv:2508.13755). Constraint-legal
  repair menu, cheapest first: mastered-prompt review via pre-rollout batch replacement at zero
  rollout cost, with the repair-window principle (restoration cost grows with review delay — review
  per-epoch, not per-stage) (ReMind, arXiv:2606.03087); previous-stage prompt replay regenerated
  with the current policy — the only tested method reaching joint-multitask-training performance
  (arXiv:2608.18574); in-pool adaptive compute reallocation instead of residue isolation, with
  simultaneous Pass@K and Pass@1 gains (NGU arXiv:2609.13443; DARS-Breadth arXiv:2508.13755);
  retention terms (prior-task behavioral KL arXiv:2607.04364; correctness-conditioned KL that
  anchors breadth of correct solutions without blocking new-task learning arXiv:2608.01743;
  anchor rollouts arXiv:2607.10481); and weight-space interpolation with earlier checkpoints
  (+37% solution coverage at no pass@1 loss — trivial under LoRA) (arXiv:2608.29188). Caveats:
  all evidence is single-turn reasoning or multimodal at full parameter; breadth-tied process
  rewards and step-level credit for retention remain unpublished. #E080's R3 ≥ 0.9x gate stays
  decisive, now designed against a published menu. *Overnight update (2026-12-25, RL pass,
  reward-design.md):* breadth-tied process rewards are now published — potential-based diversity
  incentives with anti-hacking heuristics (DIVER, arXiv:2509.26209), step-level
  diverse-action/state-transition rewards (DPEPO, arXiv:2604.24320), duplicate-observation
  penalties (PSE, arXiv:2610.25957) — and SCPO (arXiv:2606.25852) supplies step-level credit for
  the useful progress inside *failed* rollouts via successful-sibling comparison, the reward-side
  mirror of the misattribution half of this question. Still unpublished: tying them to retention
  across stage transitions and reads-style breadth measurement in a conversion stage — the R3
  gate stays decisive, now with a reward-side menu to draw from.
  *Update (2026-12-27 morning sync):* the retention arm's local test landed —
  exp089 (#E086) REFUTED at two-run 38.8% vs the base's 44.0: the published
  repair menu (previous-prompt replay + mastered review + scheduled
  construct doses) did NOT hold the union in our multi-turn partial-credit
  setting, and the damage is late-phase (s832 +1.1 n.s. → s910 −5.2) with
  small-family over-exposure the mechanism hypothesis (f9enum 60 rows ~8.7
  epochs, f9wave 19 ~16) — a retention-dose-scheduling datapoint: dose size ×
  epoch exposure binds, not just dose composition. The step-credit arm
  (exp090, same mix) is the remaining decoupling test; its read lands
  ~20:30 UTC.
   *Update (2026-12-27 afternoon sync):* the endpoint slipped — exp090's
   mid-stage s832 read landed instead (40.9%, −2.3 n.s., behind the
   retention arm's +1.1 at the same step; the SCPO midread confirms the
   credit mechanism: flip 63.6%, read-step advantage −0.239 → −0.040,
   0 ordering violations), and a spot preemption at step 839 pushed the
   s910 isolation read to ~09:00-11:00 UTC Dec 28.
   *Update (2026-12-28 morning sync):* the s910 isolation read slipped again
   (exp090 at s861 ~06:30 UTC; s910 due ~13:00 UTC). Meanwhile the replay
   sibling #E089 read its endpoint — exp091 completed its one-pass
   own-trajectory replay cleanly (clip-frac 0.246→0.07 monotone, canaries
   above baseline = no forgetting) but s880 r9f 42.4% (−0.8 n.s.) with
   win-churn (vendor_1099 6→1, qb_customer_onboard 5→1 vs credit_limit
   2→6, qb_void 2→5): the retention-dose family converts nothing net while
   reallocating, so the zero-sum coupling now has two cycle-6 datapoints
   (the refuted retention mix and the clean replay pass) and the decoupling
   test still rides exp090's credit variant. Averaging, meanwhile, moved the
   field: blend B 46.83 two-run SUPPORTED (new best) — the consolidation
   half of the fork is paying where the dose half is not.
   *Update (2026-12-29 afternoon sync):* the first local decoupling datapoint
   landed — the carrier arm (#E090) converted AND restored breadth
   simultaneously: exp092 s880 two-run 49.06 (+5.2*/+3.4* over its s832
   base) with R3 breadth 12.96 vs the base's 9.29 (+3.66*), enumeration R1
   tripled to 6.00, cap 1%, and failing counts DOWN −16.8/−5.0 — the
   exchange rate strongly positive for the first time (stage 7's zero-sum
   ran 1:2.3 against). The dose-law design (only the at-bar surface
   construct + scheduled zero-pad carriers + the anchor re-band, ≤ 4-epoch
  caps, stop-draw kill-switches) is what separated it from the refuted
  retention mix; whether the decoupling generalizes past one stage is the
  open question cycle 7 inherits.
   *Update (2026-12-31 midnight sync):* the stage-11 read re-coupled the
   trade — exp094 s928 r9f 47.89 vs the champion's 49.56: the dosed
   carriers converted (vendor_1099 2→4/9 at its bar, qb_bill 1→4/9) but
   R3 fell 12.96 → 10.32 (−2.64*) and R1 6.00 → 3.67 (−2.33*) with the
   xero_quote canary tripped 5→2/9 — the third dose-breadth
   reallocation (stages 7, 9a, 11), and the first showing WHERE the
   coupling lives: a NEW-family dose share (target11 + llc11 at 20%
   combined) pulls the R3/R1 base that stage 10's carriers-only mix had
   restored, so the exchange ran negative after stage 10's
   strongly-positive read. Cycle 8's design question is the
   dose-breadth frontier; the r9c replicate and the two-run verdict are
   pending. *Update (2026-12-31 morning sync):* the verdict landed —
   two-run 47.39 (r9c 46.89): **#E093 REFUTED on the aggregate; the
   champion stands**. The generalization question is answered: the
   decoupling does NOT survive a new-family dose under the data-mix
   gradient channel — the targeted carriers converted exactly as
   designed while the breadth guards failed a third time, and stage
   10's strongly-positive exchange is localized to carriers/re-band
   only. The pre-registered routing attacks the frontier head-on:
   **#E095 GCPO is now the critical arm** (the champion-complement
   projection blocks the dose's gradient from the champion's used
   subspace by construction; MECHANISM-SUPPORTED = targets convert
   AND R3 holds), with **#E094 OPD-3T** (per-token KL transfer, no
   data-mix gradient at all) as the second leg — and the literature
   menu for the frontier is live (Cog-DRIFT's answer-preserving
   format-reformulation converts q≈0 with pass@k rising; ResRL's
   optimizer-side projection modulates negative gradients; RCEA's
   verifier-conditioned entropy instruments the breadth channel).
   *Update (2027-01-01 midnight sync):* the projection arm is now LIVE —
   the #E095 matched pair launched Dec 31 evening (exp095 GCPO-projected
   vs exp096 plain sibling, same stage-11 mix on a parity-validated
   staged champion base; step-1 O_excess at the −O_null floor = fully
   projected), making this menu's optimizer-side-projection member the
   running local test: MECHANISM-SUPPORTED reads churn ≤ half the
   sibling's at conversions ≥ sibling − 1 task-eq with R3 ≥ 11.7 held;
    endpoints land Jan 1 UTC morning. Cycle 8 decided the reframe:
    MERGING DROPPED (the race rule) and **OPD-3T is the decisive leg**
    (the only solo-clearing scenario; its machinery is built + validated,
    launch-ready); #E096 (the reverse-axis descendant probe) and #E097
    (the conditional stage-12 re-band) are registered.
    *Update (2027-01-01 morning sync):* the pair's first verdict landed
    and reframed the frontier before the mechanism bars could read:
    **the fresh-LoRA staged-base form is REFUTED at lr 4e-5** — the plain
    sibling (exp096) collapsed to two-run 10.39 (9.89 / 10.89; pc 0.320 /
    0.347 — fresh-LoRA training on the staged champion base destroyed the
    model by step 24) and the projected arm (exp095) read 16.89 / 0.561 at
    its step-24 mid-read: also collapsed, but the projection HALVED the
    damage (pc 0.330 → 0.561; failed 394.9 → 261.2 vs the sibling at the
    same step). The mechanism finding splits this entry's coupling from
    the new failure: the fresh-LoRA destruction is a TRAINING-DYNAMICS
    failure running substantially INSIDE the champion's used subspace
    (blocked by construction — the projection's protection is real), the
    OPPOSITE geometry from the dose-breadth reallocation (stages 7/9a/11),
    whose resume-form updates sit OUTSIDE the used subspace — so the
    optimizer-side-projection lever and the zero-sum coupling were never
    the same fight, and the MECHANISM-SUPPORTED contrast is MOOT (both
    arms order-of-magnitude below the two-run ≥ 49.06 no-harm bar; the
    collapse replicates across the sibling's two nine-blocks, far outside
    the ±5-10-pt single-run noise band). The pre-registered FORM-NULL
    branch FIRES: stage 12 routes to #E097 (the protection-preserving
    re-band in the resume form), the projection survives as validated
    machinery awaiting a viable form (a warm-started A, a much lower LR,
    or a fraction of the steps), and OPD-3T (#E094 — which resumes from
    the champion, no fresh LoRA) remains the decisive leg; the formal
    verdicts + the lane pick log at the 12:00Z wake-up.
    *Update (2027-01-01 afternoon sync):* the wake-up's decision is logged —
    #E095 formal (the fresh-LoRA form REFUTED at lr 4e-5 stands; exp095's
    endpoint reads deferred behind the launch, the verdict known from the
    mid-read; stage 12's re-band rides the FORM-NULL branch as registered)
    and **OPD-3T (exp097) LAUNCHED ~13:51 UTC**: the decisive leg runs 48
    steps resuming from the champion (no fresh LoRA) over the 16-source
    owner-routed mix with the 7 LoRA teachers served on one inference
    server — the step-904 five-trigger D3 mid read, then the endpoint
    reads as THE decisive evidence (the only solo-clearing scenario: the
    published IND capture band 96-103%). The midday literature now
    brackets those readouts: SWE-Ladder's privileged-content law
    [2610.33667, distillation-and-warm-start.md] — stage-specific minimal
    evidence routed rule-based to a frozen teacher, distilled in repair
    order, reversal costing 5 points — is the same-scale published
    counterpart of the owner-routed design, and the matched-supervision
    null's protocol bar [2612.43771] (paired reads + matched-passes
    accounting; seeds dominate small-n contrasts) governs how the reads
    are judged.

## 2026-12-25 — Construct-table transfer: why do trained total-line behaviors stay on prose surfaces?
- **Question:** Our totals family transferred to prose summaries (3 tasks) but never to pipe-table surfaces (depreciation 0/9). Any published analysis of surface-format binding in RL-trained agents — behaviors locked to the surface they were trained on?
- **Why it matters:** Depreciation is 1-2 checks from passing; its blocker is a table-format total row.
- **Gates:** Stage-8 data design (surface-profile coverage).
- **Raised by:** cycle 3 / #E076 E-bar.
- **Status:** partially answered in synthetic-data-and-environments.md (2026-12-25) — surface-form binding in
  RL-trained agents is now literature-documented, but for instruction surfaces, not content surfaces.
  RL-trained agents degrade on prompt formulations different from those used during RL training, with the
  sensitivity localized via internal representations and salient tokens and mitigated by a contrastive loss
  (arXiv:2410.19920); RL-finetuned small agents lose 21-52% success under controlled instruction paraphrases
  (ALFWorld-Para), "predominantly driven by object synonyms," despite retaining referent knowledge — a
  binding gap, not a knowledge gap — with a training-free binder recovering 17.5-49.1 pp and lifting
  GiGPO-7B 61.8% → 77.4% (arXiv:2611.07599); and perturbation audits on two agent suites find agents
  "rarely recognize altered inputs and often propagate corrupted information without verification"
  (arXiv:2610.21624). The repair principle is published at the instruction-tuning level: generalization to
  unseen instructions "only emerges" past an instruction-diversity threshold, and diversity-at-fixed-size
  beats adding similar data (Only-IF, arXiv:2410.04717; predecessor arXiv:2402.10891). Still unpublished:
  binding to content-surface formats (pipe-table vs prose evidence) in tool-agent RL, and surface-profile
  coverage as a repair in any agent-RL setting — so the depreciation 0/9 readout stays the decisive local
  experiment, now designed against published mechanisms: (a) run the knowledge-vs-binding diagnostic first
  (can the policy read a pipe-table total when asked directly? — if yes, it needs coverage, not
  capability); (b) instantiate surface profiles as a balanced-coverage axis (table encodings, prose, cue
  phrasing, label/ID visibility); (c) TraceGym-style failure-contract re-instantiation — minimal task
  change, verifier intact, pool disjoint — is the cheapest multiplier for surface variants of a bound
  family (arXiv:2612.23755).
  *Update (2026-12-27 midnight sync):* the stage-9 build localized the depreciation
  gap's training form — the supplement probe kept 39/40 no-hint totals primaries
  (exp085 s780 almost never solves the convention-stated-NOWHERE form) while
  solving 95% of fresh harder-profile stated-convention rows: the failure is
  coverage-shaped — capability present on stated forms, absent where the
  convention is stated nowhere. The combined f9tot dose (~126 routed rows pairing
  stated-convention frontier rows with the unstated hard form) rides exp089
  (#E086), so the decisive depreciation readout now gates the stage-9 retention
  arm rather than sitting unanswered.

## 2026-12-25 — SCPO/DARS-style step credit at 4B under pc-GRPO with LoRA: any implementation evidence?
- **Question:** Has anyone implemented sibling-referenced new-progress credit (SCPO) or dependency-discounted step rewards (DARS) with rule-based (non-LLM) predicate marking, at small scale, under GRPO with a partial-credit outcome anchor? Specifically: how are per-step rewards computed from executable assertions, what anchors them against the inaction trap, and what were the failure modes?
- **Why it matters:** Stage 7 proved our zero-sum problem (never-pass conversion +1.78/blk while distinct reads fell -6.2*): failing rollouts' useful reads score zero under episode-level pc. SCPO/DARS are the reward-side decoupling; #E080 is the data side. We need implementation detail before pre-registering a stage-9 (or stage-8 flank) arm.
- **Gates:** Stage-8/9 reward-design decision; the R3 anti-regression adoption condition.
- **Raised by:** cycle 4 / the human's reward-avenue question.
- **Status:** partially answered in reward-design.md (2026-12-25, evening pass — see its
  "Loop question (2026-12-25)" section; estimator-side cluster in agentic-rl-methods.md). Both
  anchors were read in full text. The mechanics are now fully specified: SCPO (arXiv:2606.25852)
  pays failed-sibling steps for *new* semantic progress along a successful sibling via a frozen
  cross-encoder matrix, monotonic single-use crediting (θ=0.6, λ=0.4, α=0.5/1.0), credit added
  only to failed step returns so it "cannot promote a failure to a success"; DARS
  (arXiv:2610.01207) computes signed clipped deltas of a dependency-weighted predicate potential
  (V/B/P events, w=e^(−λd), κ=0.3 deployed) on a step channel while the episode channel keeps
  the original outcome reward, with an anchor-free token interface for plain GRPO. The inaction
  trap is anchored by a commitment term on the same graph ("+0.3 on the first step at which
  answer enters V_t and −0.5 on the final step if it never does") — DARS's own ablation shows
  the unanchored form collapses (Search-R1 to 0% success, 96% never answering; WebShop −42
  points). Failure modes to pre-register: hard masking < soft attenuation (84.2% vs 94.3% in
  their λ sweep), chain serialization −14.2 on fan-out graphs, attenuation touches only 2-12% of
  trajectories, allocation-order waste in SCPO. Small-scale evidence is favorable (shaping pays
  most at small scale: SCPO's largest gains at 1.5B; Planner-R1's 8B-vs-32B sweep). Still
  unpublished — the residual: rule-based (non-LLM) predicate marking (nearest: VPR, PROVE,
  RLVMR), LoRA, a partial-credit outcome anchor, composition without anchor states, and any
  step-credit × retention (R3) measurement. The stage-8/9 reward-design fork can now be
  pre-registered against published components; the stage-9 flank would be first-of-kind on
  exactly the composition. *Update (2026-12-26 afternoon sync):* pre-registered as
  #E087 (cycle 5) — SCPO-style new-progress step credit on failed rollouts with
  rule-based sibling marking, behind a five-readout offline pre-crediting gate over
  the persisted 3-arm rollouts; wrappers per the published cautions:
  binary-pass-keyed filter, ordering invariant, uniform-spread control, ALP
  solve-rate gate, R3 ≥ 0.9x. The composition (pc outcome anchor + LoRA +
  rule-based marking) remains first-of-kind.
  *Update (2026-12-27 midnight sync):* the offline gate PASSED and the local
  implementation is validated — 62.7% sign-flip share, 0 ordering violations,
  re-credited read-step advantage +0.0073 vs the −0.185 baseline, phantom census
  0% with the binary-pass wrapper load-bearing (un-gated: 98% of all-fail groups
  admitted), marking fidelity 98.2% vs assertion-verified state diffs; the ported
  credit functions replay the gate's 5,701 mixed-group failures exactly (1e-12),
  and a zero-GPU pair smoke landed credit on exactly the read turn's 7/16
  trainable tokens. exp090 is staged at α 0.9 / θ 0.6 / λ 0.4 as an exact sibling
  of the exp089 mix — the first-of-kind composition now has its local test, with
  the published failure modes (inaction-trap anchoring, allocation order, α's
  thin passing window) pre-registered as its readouts.
  *Update (2026-12-27 morning sync):* exp090 is LIVE (launched with the
  exp089-mix sibling, steps 781-910) and its first-steps readouts reproduce
  the gate almost exactly — read-step advantage −0.195 → +0.002, sign-flip
  65.8% (gate 62.7%), 0 ordering violations, 0 phantom admissions (the
  binary-pass wrapper load-bearing live), 0 missing/span. The exp089
  sibling's REFUTATION (two-run 38.8% vs the base's 44.0, a late-phase
  collapse) makes exp090's read the pre-registered isolation: same
  data/mix/steps, credit variant — does step-credit mitigate a harmful mix?
  The R3 ≥ 0.9x anti-regression condition reads on its nine-blocks (~20:30
  UTC).
   *Update (2026-12-27 afternoon sync):* the nine-block read slipped to
   ~09:00-11:00 UTC Dec 28 (spot preemption at step 839; the resume watcher
   resubmitted from s832). The mid-stage read that did land keeps the
   mechanism on track: s832 r9m 40.9% (−2.3 n.s. vs the base; behind the
   retention arm's +1.1 on the same mix), flip share 63.6% (gate 62.7%),
   read-step advantage −0.239 → −0.040 (~83% of the mispricing recovered;
   offline predicted +0.007 — the live gap is the creditable-mass share),
   0 ordering violations — credit flows, pass does not follow yet.
   *Update (2026-12-28 morning sync):* the endpoint slipped again — exp090
   at s861 (~06:30 UTC), s910 due ~13:00 UTC Dec 28. Cycle 6 pre-registered
   the conditional SCPO sibling (exp093) on its tree, and the #E089 replay
   sibling's FLAT endpoint (s880 r9f 42.4, win-churn at clean mechanics)
   sharpens the isolation question: same base family, different
   consolidation channel — the s910 read is still the only incoming
   step-credit × data-mix datapoint.
   *Update (2026-12-28 afternoon sync):* the endpoint slipped a third time —
   exp090 reached s870 by ~14:50 UTC with the s910 tree due ~18:00-20:00 UTC;
   exp093's conditional and the replay bank's exp090 window still route on it,
   and the carrier sibling (exp092) sits queued behind exp090's resume, so
   both arms' decision reads land tonight.
   *Update (2026-12-29 morning sync):* two moves, neither a verdict. (1) The
   merge portfolio's round 2 closed the scpo-PARENT pairing direction — m2b
   (B ⊕ scpo832 0.7/0.3) 46.33: B-heavy weighting keeps 5 B wins but zero
   scpo exclusives and the 9.4% ramble persists, so no further scpo blend
   pairings (the step-credit question below is untouched by that read). (2)
   The step-credit isolation read is STILL pending: exp090's s910 went
   STABLE 04:22 UTC but its armed confirmation eval fired into a busy eval
   lane and died on engine init — re-fire pending on a cleared claim + free
   lane — so exp093's conditional routing stays open. The carrier sibling
   exp092, un-queued by a broken training-pool placement (20+ zero-minute
   placement failures), now trains directly on the A100 eval box from s832
   → s880 (live; ETA ~11:00-15:00 UTC).
   *Update (2026-12-29 afternoon sync):* both reads landed. (1) The isolation
   read: exp090's s910 r9f **41.1% / 0.779 / 114.4** — −2.1 n.s. vs the
   base exp085 s780, **+2.5 over its plain-GRPO sibling exp089 (38.6)**:
   the SCPO credit recovered ~half the mix's damage (prev9 held 0.968 vs
   0.879; credit_limit 7/9 vs 2/9; the read-conditional protection
   boundary held to the endpoint), and both stage-9-mix arms sit below the
   base — the data mix was the dominant problem. #E087 reads PARTIAL, NOT
   adopted; the algorithm is banked as validated machinery for a healthy
   mix (the cycle-7 arms may compose it). The re-fired r9c was still
   finishing at sync — the two-run sets the PARTIAL band and still routes
   the exp093 conditional (also −5 ⇒ no sibling; less ⇒ same-mix; flat+ ⇒
   SCPO becomes primary). (2) The carrier sibling broke through: exp092
    s880 = **49.06 two-run, the new champion** (see the zero-sum entry
    above) — the strongest local evidence yet that the mix, not the credit,
    was stage 9a's failure mode.
    *Update (2026-12-30 midnight sync):* the r9c landed and closed the
    question — exp090 s910 r9c **43.44 / 0.787 / 110.4 → two-run 42.28 =
    +3.45 over its plain-GRPO sibling (67% of the mix damage recovered)**:
    #E087 CLOSED in the PARTIAL band. The pre-registered routing resolved
    to "less regression" — but the conditional same-mix sibling (run-id
    exp093) is MOOT because the stage-9 MIX itself was the dominant failure
    (both arms below base); the SCPO algorithm is banked as validated
    machinery for a healthy mix (zero ordering violations;
    read-conditional protection held to the endpoint), and cycle 7 composes
    its locus into the OPD-3T arm's hybrid patch rather than re-running the
    harmful mix. The step-credit × data-mix datapoint is complete: credit
    protects, but cannot rescue a bad mix.

## 2026-12-28 — Two new directions from the human: multi-teacher on-policy distillation from RL parents, and orthogonal-subspace specialization
- **Question:** (1) Has anyone distilled MULTIPLE RL-trained teachers into one student where each teacher holds a DISCRETE mode (not a continuous skill level) — does per-token KL to multiple teachers preserve the modes or average them away? What resolves teacher disagreement on the same state (routing? per-task gating? mixture-of-experts distillation)? (2) For orthogonal-subspace LoRA training (Sculpting Subspaces arXiv:2504.07097, O-LoRA arXiv:2310.14152, OSRM arXiv:2505.22934): has anyone used it for RL (GRPO/RLVR) rather than SFT — constraining the POLICY-GRADIENT updates to the orthogonal complement of a champion's used directions? Does the orthogonality constraint survive RL's advantage-weighted updates?
- **Why it matters:** Our champion is a weight-averaged blend (46.83) of RL-trained siblings; averaging captures ~44% of the oracle headroom but dilutes with more parents. Distillation-from-parents and orthogonal-specialist-training are the two candidate mechanisms to hold MORE modes simultaneously — the human has authorized both (the distillation ban is amended for our own RL parents).
- **Gates:** The cycle-7 strategy design (the specialist program).
- **Raised by:** the human's standing directive amendment #2 (2026-12-28).
- **Status:** (2) orthogonal-subspace — answered in
  [lora-peft-for-rl.md](lora-peft-for-rl.md) (2026-12-28 midday pass; see its
  "Loop question (2026-12-28)" section): no published instance constrains
  GRPO/RLVR updates to a champion's orthogonal complement — the composition
  stays locally novel — but RL-side orthogonal-subspace constraints now exist
  in four published forms: GCPO (arXiv:2608.11674: hard bilateral orthogonal
  projections *inside GRPO* against pretrained-weight subspaces — beats
  GRPO/DAPO/GSPO on Qwen3-8B/GLM4-9B while "preserving general capabilities
  and stabilizing policy entropy," the survival answer), L-IPG
  (arXiv:2612.34288: policy gradient projected orthogonal to the entropy
  gradient, +5.24-9.77 Pass@1 over GRPO at 1.5B-3B, no replay/reference),
  Alpha-Stabler (arXiv:2609.34344: activation-gradient orthogonal-complement
  projection, 2,000-step-stable RLVR), and MRPO (arXiv:2602.02545:
  null-space initialization + effective-rank regularization at 4B). Survival
  mechanism evidence: GRPO gradients are "high-rank and near-orthogonal across
  steps," with signal surviving at consistently-signed positions
  (arXiv:2605.12207); offline GRPO deltas are ~67% orthogonal to the SFT
  direction at Qwen3-4B/LoRA (arXiv:2606.23740); GRPO capability is
  compressible-yet-fragile in a few leading directions, and SFT/GRPO updates
  are nearly orthogonal to each other (arXiv:2611.36453). The three SFT-side
  anchors are registered as full entries there (O-LoRA 2310.14152, Sculpting
  Subspaces 2504.07097, OSRM 2505.22934), and the averaging end gained DESA
  (arXiv:2612.39741, ICLR 2027: RLVR update-energy heterogeneity across
  experts + retention floors — the blend-dilution repair). The
  champion-complement specialist arm would be first-of-kind on the
  composition, built from published components; its decisive readouts
  (never-pass conversion vs champion preservation, signal discarded at
   champion/consistently-signed overlap) are unpublished. (1) multi-teacher
   distillation from RL parents — **answered in
   [distillation-and-warm-start.md](distillation-and-warm-start.md) (2026-12-28 evening
   pass; see its "Loop question (2026-12-28)" section and nine new entries):**
   multi-teacher on-policy distillation from RL teachers is a published, deployed
   paradigm (MOPD, arXiv:2606.30406: frozen per-domain RL teachers, per-prompt routing,
   per-token reverse KL on student rollouts; 91-95% per-domain headroom closure at
   Qwen3-30B-A3B plus a frontier-scale deployment), and the design laws are measured.
   Route, never pool: unrouted distillation from mixtures of teachers' output
   distributions fits each teacher worse than domain-routed distillation
   (arXiv:2612.11322). Same-origin teachers are the stability requirement — a
   stronger external teacher degrades the student and narrows its policy "toward a
   single mode" (2606.30406 controlled swap). Per-token KL erodes successful student
   modes the teacher disfavours even with ONE teacher (distillation overshoot;
   SPOD's success-masked supervision + probability floor, arXiv:2610.25034).
   Disagreement is resolved by per-prompt routing (the default), LoRA-rank gating
   protecting the remaining teachers (GMOPD, arXiv:2612.32062, 20 heterogeneous
   teachers), alignment-weighted intermediate-layer fusion (Depth-MOPD,
   arXiv:2612.28238, +8.2-14.5 over domain-routed), or merge-init +
   merge-as-online-reference at Qwen3-4B (arXiv:2612.28478 — our champion blend is
   exactly the merge-init case; negative-advantage erosion of the student's own
   winning modes is the pre-registered failure mode). Teacher provenance shapes
   retention: RLVR-teacher students retain prior capabilities where SFT-teacher
   students lose more (OPDArena, arXiv:2610.25651), with >95% recovery and no
   systematic forgetting on average (arXiv:2612.13544). Residuals stay locally novel
   for OPD-3T: every published teacher set is domain/task-family specialists — no
   published instance distils same-domain RL siblings each holding a DISCRETE mode;
   overlapping-state disagreement (two parents relevant to one task) is unresolved
   beyond routing/gating/fusion (theory: pooled gradients can interfere with
   unpredictable sign, arXiv:2612.40580, no LM training results); no
   LoRA/GRPO/partial-credit multi-turn instance at 4B, and the MOPD benchmark warns
   of "severe degradation on multi-turn agentic tasks" (arXiv:2612.36522) — our
   regime is the unstable one, so the paired nine-block stays the deciding readout;
   and no published student-as-MoE-over-teachers form exists (GMOPD's rank gate is
   nearest).
   *Update (2027-01-02 midnight sync):* the disagreement-resolution menu
   in (1) gained a fifth published mechanism — label-free per-token
   reliability weighting (TrustMOPD, arXiv:2609.23697, full entry in
   [distillation-and-warm-start.md](distillation-and-warm-start.md)):
   calibrated reference-relative teacher displacement as the allocation
   signal, near-one-hot at γ=7, with fixed example-level routing's
   within-trajectory non-adaptation its named failure mode — the
   published caution for the fixed owner map on 25-turn traces crossing
   capability boundaries.
