---
topic: Curriculum and staged RL — difficulty filtering, re-banding, stage-boundary data refresh
last_ingested: 2027-01-02
seed: private loop literature note
---

# Curriculum and staged RL: difficulty filtering, re-banding, stage-boundary data refresh

**Project lens:** LoRA-tune Qwen3.5-4B (r16 on attention/MLP/GatedDeltaNet, lr 4e-5) with online GRPO on
GLM-5.3-authored synthetic AutomationBench-style finance tool-agent tasks; eval on the real 100-task /
712-assertion benchmark (per-task named tools, 25 turns, 8192-token per-turn cap). Fully-RL: no SFT, no
distillation, no preference tuning — stronger models only author/validate/filter tasks. Best 49.06% pass
(two-run nine-block; +9.94 gap to the 59.0% bar) vs GLM-5.3 reference 59.0% single-run / 56.9% nine-block. Pain points: 42/100
never-pass "carrier" tasks (deciding rule lives in a message the request only alludes to),
restraint-vs-completion trade-off, deterministic single-check failures with zero GRPO variance,
search-breadth collapse (channels tried 3.19 → 1.56), entropy decay 0.46 → 0.31, eval noise ±5-10 pts
on single runs (paired nine-blocks for decisions).

**Provenance and verification status.** Entries marked **(seed)** carry over from the private loop's
literature analysis (2026-12-19; its numbers were checked against full texts there). Unmarked entries
were ingested on 2026-12-24, in two same-day passes (the last eleven in the evening pass), except the
last twelve, ingested in the midnight pass on 2026-12-25 (routed from the zero-sum-reallocation loop
question), and the last seven, ingested in the morning pass on 2026-12-25 (gap-targeted: re-banding
cadence estimators, retention measurement, fresh agentic postings), and the last thirteen,
ingested in the afternoon pass on 2026-12-25 (priority: hints and privileged information in
training prompts as a curriculum device — the hint arm was granted the same day — then the
staged-vs-joint, cadence, and curriculum-entropy opens), and the last three, ingested in the
morning pass on 2026-12-26 (routed leads — TRUSTEE and ResearchTree, both verified from their
full texts — plus a search-found hint-dosage mechanism), and the last two, ingested in the
evening pass on 2026-12-26 (retention-dose scheduling for the stage-9 retention arm:
variance-prioritized retention replay and a scheduled solved/unsolved-pool retest design, the
latter full-text-verified), and the last one, ingested in the overnight pass on 2026-12-27
(a routed lead: the exploration cost of truthful auxiliary information, full-text-verified);
and the last one, ingested in the morning pass on 2026-12-27 (a live-priority search find:
per-sample exposure-balanced data organization, the nearest published form of epoch-exposure
control, abstract-verified);
and the last one, ingested in the evening pass on 2026-12-27 (a search find on the same
gap: filter-induced update-mixture drift under dynamic sampling, with an inverse-acceptance
target-allocation controller, abstract-verified);
and the last three, ingested in the eleventh pass on 2026-12-28 (live-priority searches on
the running replay arm's published basis and nearest neighbors: off-policy consolidation by
replaying training logs, a plasticity-preserving replay regularizer, and a
diversity-preserving replay archive, all abstract-verified);
and the last two, ingested in the twelfth pass on 2026-12-28 (live-priority searches on the
averaging-vs-replay consolidation fork and on dose floors for under-powered task-family
launches: a moving-recipient merging-vs-distillation arithmetic and a recipe-level instance
of checkpoint averaging as late-stage diversity retention, both abstract-verified),
and the last three, ingested in the thirteenth pass on 2026-12-28 (a routed lead from the
architectures pass — entropy-gradient-orthogonal policy projection for continual-RLVR
retention — plus search finds on within-run forgetting measurement and
suppression-triggered diversity replay, all abstract-verified);
and the last three, ingested in the fourteenth pass on 2026-12-29 (consolidation-ordering
and family-allocation searches prompted by the live weighted-blend consolidation read and
the queued dose-floor launch: a mix-vs-merge paradigm comparison, a backward-transfer-
guided task scheduler, and a resource-constrained domain-allocation rule, all
abstract-verified);
and the last four, ingested in the morning pass on 2026-12-30 (a mastered-instantly/saturation
vocabulary round prompted by the first form-gate ship/drop readouts, run beside the standing
curriculum sweep after the web-search backend rate-limited: a saturation-recycling rule for
mastered rows, a rubric-level repair covering both zero-variance regimes, a boundary-selection
plus-stepping-stone combination, and a frontier-regeneration dataset design, all
abstract-verified);
and the last one, ingested in the evening pass on 2026-12-30 (a scheduled/
protected-dose vocabulary round prompted by the live stage-11 mix, run beside the
standing curriculum sweep after the web-search backend rate-limited again: a
quantile-threshold target curriculum for rare-constraint training,
abstract-verified);
and the last two, ingested in the overnight pass on 2026-12-31 (a
dose-breadth-frontier round prompted by the third local zero-sum reading: an
answer-preserving format-reformulation curriculum for zero-signal problems and a
reward-conditioned entropy diagnostic, both abstract-verified);
and the last two, ingested in the overnight pass on 2027-01-01 (a
mechanism round run while the #E095 dose-breadth pair trains: an
implicit-curriculum theory of RLVR training dynamics and a controlled
pretraining/midtraining/RL interplay study, both abstract-verified);
and the last one, ingested in the overnight pass on 2027-01-02 (a
retention/replay round in the standing curriculum sweep: a
freshness-aware prioritized experience replay — the retention-dose
cluster's priority-staleness rule — abstract-verified);
every
abstract-level number below was quoted from the arXiv abstract page fetched in the pass that added
the entry. Numbers labeled *seed full-text* appear in the paper body, not the
abstract, and inherit the seed's full-text verification. Items flagged inline could not be fully
verified this pass. Several supporting sources are practitioner blogs, not arXiv papers.

## Papers

### AceReason-Nemotron (arXiv:2505.16400, 2025) (seed)

- **Takeaway:** Staged RL recipe: "first training on math-only prompts, then on code-only prompts",
  with "curriculum learning with progressively increasing response lengths" (abstract). Math-only RL
  gives "+14.6% / +17.2% on AIME 2025 for the 7B / 14B models". *Seed full-text:* at the 24K-context
  stage, re-filtering to the prompts the current model solves ≤6/16 (2.2K hard subset vs full 49K)
  yields AIME24/25 65.9/52.5 vs 63.3/51.1 (+2.6/+1.4); constant LR 1e-6 across stages.
- **Applies to us?** Partial — the transferable piece is the stage-boundary *data re-filter* keyed to
  the current policy's own solve rate, which is where the +2.6/+1.4 lives. Context-length staging is
  moot for us (the 8192 per-turn cap does not bind), and the recipe is single-turn math/code with full
  FT from a distilled start — excluded as a whole under FULLY-RL.

### rStar2-Agent (arXiv:2508.20722, 2025) (seed)

- **Takeaway:** 14B agentic code-tool RL reaching "average pass@1 scores of 80.6% on AIME24 and 69.8%
  on AIME25" in "only 510 RL steps"; the recipe "starts with non-reasoning SFT and progresses through
  multi-RL stages" (abstract). *Seed full-text:* stage 3 re-filters the pool with the latest policy
  (8 rollouts, drop 8/8-solved; 42K→17.3K prompts), resets the optimizer, runs 125 steps:
  AIME24/25 77.0/64.8 → 80.6/69.8 (+3.6/+5.0). Continuing past the peak collapsed and could not be
  recovered.
- **Applies to us?** Direct mechanics for stage-boundary refresh — re-filter by current-policy pass
  rate, then stop at the first dev drop. The SFT start is excluded under FULLY-RL; the re-filter
  mechanics and the post-peak-collapse warning are the closest published staging lineage to our
  setting.

### The Art of Scaling Reinforcement Learning Compute for LLMs — ScaleRL (arXiv:2510.13786, 2025) (seed)

- **Takeaway:** First large-scale RL-compute ablation, "more than 400,000 GPU-hours". Finds "(1) Not
  all recipes yield similar asymptotic performance, (2) Details such as loss aggregation,
  normalization, curriculum, and off-policy algorithm primarily modulate compute efficiency without
  materially shifting the asymptote" (abstract). *Seed full-text:* No-Positive-Resampling (drop
  prompts with pass ≥0.9) and zero-variance filtering *raise* the asymptote; group size
  8/16/24/32 gives asymptotes 0.585/0.610/0.590/0.595 (±0.02).
- **Applies to us?** Direct — the only at-scale evidence separating "curriculum as ordering" (efficiency
  only) from "curriculum as filtering" (asymptote shifts). Licenses our G=8 on average (G 8≈16≈32
  at fixed batch) — but that average is over the rare-success tail our stuck tasks occupy (see
  synthesis).

### Skywork Open Reasoner 1 (arXiv:2505.22312, 2025) (seed)

- **Takeaway:** Long-CoT RL with average accuracy across AIME24/25 + LiveCodeBench rising "from 57.8%
  to 72.8% (+15.0%) for the 32B model and from 43.6% to 57.5% (+13.9%) for the 7B model"; thorough
  entropy-collapse analysis (abstract). *Seed full-text:* 8K→16K context staging ends at the same
  AIME24 (≈60) as starting at 16K — staging saves ~100 h per 1k steps but does not lift the ceiling;
  100%-solved prompts dropped each stage; KL to the original model stalled stage 2, so β→0.
- **Applies to us?** Counter-evidence on staging as a ceiling-lifter: boundaries pay off only via the
  data refresh, not the re-start. KL-reference resets are moot for us (our GRPO has no reference-model
  KL). Entropy mitigations are optional: our 0.46→0.31 decay is not a collapse.

### Don't Just Fine-tune the Agent, Tune the Environment (arXiv:2510.10197, 2025) (seed)

- **Takeaway:** Environment Tuning: agents learn "directly from problem instances without relying on
  pre-collected expert trajectories", via "a structured curriculum, actionable environment augmentation
  that provides corrective feedback, and fine-grained progress rewards"; using "only 400 problem
  instances" from BFCL it is competitive in-distribution and superior out-of-distribution (abstract;
  ICLR 2026). *Seed full-text:* Qwen2.5-7B 7.00 → single-stage GRPO 17.42 (which "collapsed within 70
  steps") → 36.92 across four stages switched on validation plateau plus stable grad-norm; stages are
  confounded with hint removal.
- **Applies to us?** Direct structure — the only staged tool-agent RL recipe without an SFT cold start,
  at a task-pool scale (400) close to ours. The confound means it evidences *plateau-triggered stage
  switching*, not a clean curriculum effect; do not cite it as isolated-curriculum proof.

### Online Difficulty Filtering for Reasoning Oriented Reinforcement Learning (arXiv:2504.03380, 2025) (seed)

- **Takeaway:** Theory + practice of difficulty bands: "expected policy improvement is lower-bounded by
  the variance of task-level success probabilities, implying that selecting tasks of intermediate
  difficulty maximizes learning efficiency"; balanced filtering gives "up to +12% gains in less than
  half the training steps of standard GRPO" (abstract; EACL 2026). *Seed full-text:* the (0.3, 0.7)
  pass-rate band gives avg 30.1 vs 26.3 unfiltered (+3.8, 3B); one-sided filters underperform no
  filter; offline filtering ≤ +2.1.
- **Applies to us?** Direct — the theoretical foundation for banding. For rewards in [0,1],
  Var(r) ≤ μ(1−μ), so the variance rationale extends to partial credit. Headroom is smaller for us:
  only ~2.5% of our base-policy groups have zero partial-credit variance, so most groups already
  carry signal that binary-reward math RL has to manufacture by filtering.

### VCRL: Variance-based Curriculum Reinforcement Learning (arXiv:2509.19803, 2025) (seed)

- **Takeaway:** Uses group-reward variance as the difficulty signal — "samples that are too easy or too
  difficult have a lower variance, while samples with moderate difficulty have a higher variance" — and
  dynamically controls sample difficulty from it; wins across five math benchmarks and two models
  (abstract). *Seed full-text:* keeps prompts with normalized reward variance ≥ κ plus a replay bank;
  Qwen3-8B-Base 57.76 vs GSPO 53.09 (+4.67); Qwen3-4B-Base 26.68 → 49.43.
- **Applies to us?** Direct estimator, same model family as ours (Qwen3-4B). But the partial-credit
  trap bites: a task failing the same deterministic assertion in all 8 rollouts has ≈0 variance, so a
  variance filter drops exactly our stuck tasks. Adopt the band + replay-bank structure with an
  explicit stuck-task carve-out (fixed share or larger per-source group, never variance-weighted).

### Act Only When It Pays (GRESO) (arXiv:2506.02177, 2025) (seed)

- **Takeaway:** "Prompts that are uninformative in one epoch of training are likely to remain
  uninformative in future epochs"; pre-rollout skipping of predicted-uninformative prompts achieves
  "up to 2.4x wall-clock time speedup in rollout and up to 2.0x speedup in total training time without
  accuracy degradation" (abstract).
- **Applies to us?** Partial — the temporal-consistency finding is the license for re-banding from
  slightly stale rollout statistics: retire mastered tasks on last-epoch stats, but keep an
  exploration share for unsolved ones (staleness is asymmetric: mastered rarely un-masters; unsolved
  can become solvable). Same trap as VCRL: "uninformative" (zero-variance) includes our stuck tasks;
  the skip must not be applied to them.

### A Step Harder, Not a Step Too Far (arXiv:2610.13669, 2026) (seed)

- **Takeaway:** Re-estimates sample difficulty under the current policy (fixed estimates "can become
  misaligned"), then stages the active band progressively harder: GSM8K test accuracy
  0.6591 ± 0.0077 (moderately harder band) vs 0.6449 ± 0.0024 (fixed medium) vs 0.6405 ± 0.0053
  (harder still), across three random seeds — progression helps but is non-monotonic (abstract).
- **Applies to us?** Direct for re-banding cadence: at each stage boundary re-estimate bands with the
  current policy and drift the frontier *mildly* harder (toward pass 1-4/8), never to a hard-only
  pool. Small-scale GSM8K evidence, but the only paper isolating "how much harder to drift" with
  seeds and error bars.

### Rethinking Easy-to-Hard: Limits of Curriculum Learning in Post-Training for Deductive Reasoning (arXiv:2603.27226, 2026) (seed)

- **Takeaway:** Systematic study of difficulty-based *sequencing* on deductive-reasoning benchmarks:
  "no robust advantage in difficulty-based sequencing over standard random sampling in either accuracy
  or response length", persisting "across both supervised fine-tuning (SFT) and reinforcement learning
  (RL)" and across model families and schedules (abstract).
- **Applies to us?** Direct counter-evidence — spend stage boundaries on *selection* (which tasks stay
  in the pool, at what share), not *ordering* (sequence within a stage). Supports keeping our
  per-stage shuffle and putting all design effort into the band mixture.

### Not Every User Says It All (arXiv:2610.24294, 2026) (seed)

- **Takeaway:** For tool agents trained/evaluated with weak (masked) simulated users on tau2-bench and
  ToolWOZ: "no policy trained with weak users, through fixed masks, mixtures or a curriculum, serves
  weak users better than the strong-trained policy beyond run-to-run noise" (abstract). StaGPO
  (state-grouped step credit) reaches 76.8% on ToolWOZ for Qwen3.5-2B, 4.8 pts above GRPO — but within
  a recipe with a small SFT cold start.
- **Applies to us?** Direct same-family counter-evidence: curriculum over task-difficulty mixtures
  moved nothing beyond run-to-run noise for Qwen3.5-2B/4B tool agents. Calibrates expectations for our
  re-banding to "at or below our noise floor, readable only with paired nine-blocks". The StaGPO gains
  required an SFT cold start we cannot use.

### DARE: Difficulty-Adaptive Reinforcement Learning with Co-Evolved Difficulty Estimation (arXiv:2605.09188, 2026)

- **Takeaway:** Diagnoses three limits of difficulty-aware selection: "difficulty estimates become
  inaccurate under policy drift, data selection alone yields limited final-performance gains, and
  inference efficiency remains largely unchanged". DARE "co-evolves difficulty estimation with the
  policy via self-normalized importance sampling, maintains diverse difficulty coverage through a
  symmetric Beta sampling distribution, and applies tailored training strategies across difficulty
  tiers with adaptive compute allocation" (abstract, v2 2026-12).
- **Applies to us?** Direct for re-banding mechanics: difficulty must be *re-estimated under the
  current policy* (importance-weighted, not stale offline bands), and coverage should span all tiers
  (symmetric Beta ≈ frontier + replay + exploration shares) rather than a narrow band. Tier-adaptive
  compute maps onto per-source group sizes. Validated on reasoning domains; multi-turn agent transfer
  untested.

### PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning (arXiv:2612.23090, 2026)

- **Takeaway:** Agentic-RL curriculum over a pool of partial rollouts from "pre-error contexts",
  grouped by task type and diagnosed error type, "prioritizes categories with larger recent reductions
  in diagnosed error incidence"; within a category it favors contexts with "lower prefix policy drift,
  less recent reuse, and larger predictive entropy differences"; "full-task rollouts preserve learning
  from initial states and continually refresh the error statistics and context pool". Evaluated on
  ALFWorld, WebShop, and search QA across two model sizes (abstract). **Flag:** the abstract carries no
  numbers; effect sizes are unverified until the full text is read.
- **Applies to us?** Partial — the refresh logic is exactly a stage-boundary data refresh for agents:
  re-prioritize by *progress* (error-incidence deltas) rather than raw difficulty, and keep full-task
  rollouts in the mix to refresh the statistics. It also uses "skill-conditioned on-policy
  self-distillation", which is constraint-gray under FULLY-RL; the category-selection and pool-refresh
  components look separable, but the paper must be read in full before adoption.

### Curriculum Reinforcement Learning Can Incentivize Reasoning Capacity in LLMs Beyond the Base Model (arXiv:2606.22317, 2026)

- **Takeaway:** Frames RLVR as re-weighting existing sampling probability (pass@1 up, pass@k flat or
  down); proposes boundary-aware curriculum RL: "first uses pass@k sampling to locate the current
  reasoning capacity boundary, then applies targeted teacher guidance to examples near or beyond that
  boundary, and finally uses RL to consolidate". "Average pass@256 improves by 9.8 percentage points
  over the base models and by 10.3 percentage points over Vanilla RLVR" (abstract).
- **Applies to us?** Partial — the *diagnosis* applies directly: our 42/100 never-pass tasks straddle a
  pass@k boundary, and pass@k probing is the right instrument to separate truly-q=0 tasks from
  near-misses before re-banding. The *fix* is teacher guidance on boundary examples —
  distillation-shaped and excluded under FULLY-RL unless the task-authoring ruling covers it. Adopt
  the boundary-locating selection; not the guidance.

### What Training Data Teaches RL Memory Agents: An Empirical Study of Curriculum Effects (arXiv:2605.23067, 2026)

- **Takeaway:** Controlled study holding architecture, RL algorithm, and hyperparameters fixed and
  varying only the training curriculum (in-domain vs mixed-benchmark vs out-of-domain) for
  memory-augmented QA agents: "curriculum composition acts as a fine-grained lever on specialization
  rather than a uniform scaling factor"; "the mixed curriculum yields the strongest overall F1 on both
  evaluation sets"; "per-type differences substantially exceed aggregate differences, indicating that
  single-number benchmark comparisons systematically underreport curriculum effects". Also: binary
  exact-match reward "produces no learning signal at the small group sizes (G = 4)" (abstract).
- **Applies to us?** Direct methodologically: judge re-banding by per-assertion-type effects on the
  712-assertion benchmark, not only the 100-task pass rate (which swings ±5-10 pts anyway); keep the
  finance-domain pool mixed rather than over-narrowed; and the small-G binary-reward null is
  independent evidence for our partial-credit reward.

### InScribe: Internalizing Scaffolds through Agentic Reinforcement Learning (arXiv:2612.30546, 2026)

- **Takeaway:** Names our exact failure — "a task on which every rollout fails yields no
  group-relative solver signal and is discarded" — and treats harnesses and hints as "scaffolds:
  supports put up during training and taken down once the policy has learned what they made
  reachable". Stage I trains the policy to write its own one-use harness before each task; Stage II
  continues on tasks a Stage-I probe leaves unsolved, adding "a verifier-informed teacher diagnosis
  as context rather than as a prediction target". A 9B student beats stock RL "by 7.49 percentage
  points on Terminal-Bench 2.0 and 6.74 on SWE-bench Verified", evaluated "with no generated harness
  and no teacher hint", and the gains "hold under harnesses it never trained with" (abstract; ICLR
  2027).
- **Applies to us?** **Direct for the loop question — the closest published q≈0 recipe.** Shows
  scaffolded training can leave eval-clean gains in the weights (our eval contract untouched).
  Constraint split: the self-written harness is policy-generated (clean), but the Stage-II diagnosis
  sits in the training context — prompt-side teacher text, pending our hint ruling. Gaps: 9B
  full-parameter coding agents, binary verifiable rewards; not 4B LoRA multi-turn partial credit.

### SIRI: Self-Internalizing Reinforcement Learning with Intrinsic Skills for LLM Agent Training (arXiv:2606.02355, 2026)

- **Takeaway:** Agents "discover, validate, and internalize skills without external skill generators
  or inference-time skill banks": warm up with GiGPO to collect successful skill-free trajectories,
  mine compact skills from the policy's own successful plain rollouts, validate via "paired
  skill-augmented and skill-free rollouts", then "distill only beneficial skill-guided action tokens
  into the plain policy". At inference "the agent runs with the original prompt only"; Qwen2.5-7B
  improves GiGPO "from 0.908 to 0.930 on ALFWorld and from 0.728 to 0.813 on WebShop", and
  "self-mining ... can achieve performance comparable to distillation with closed-source large
  model" (abstract; EMNLP 2026).
- **Applies to us?** **Partial — scaffold-internalization evidence, constraint-gray fix.** Validates
  train-with-scaffold/eval-without, and that *self-mined* skills match teacher-given ones (kills the
  "our scaffold would be weaker" objection). The distill phase is own-trajectory self-distillation —
  the same constraint-gray middle path as feedback-conditioned self-distillation (distillation note);
  mining/validation are pure RL. ALFWorld/WebShop at 7B, not tool-schema agents.

### RESCUE: Rescuing Zero-Gradient Groups in Agent RL through Execution-Certified Hindsight Relabeling (arXiv:2612.22000, 2026)

- **Takeaway:** In SWE-agent RL "60% to 80% fail under binary rewards, and under group-relative
  policy optimization a task whose rollouts all fail yields zero gradient". RESCUE recycles a failed
  rollout into positive training data "only when execution shows its patch achieved behavior that
  transfers beyond the originating implementation" — reusing per-test results already computed for
  reward, requiring "a separate implementation to reproduce the behavioral change", screening out
  tests "that merely restate the original diff", and back-translating the certified behavior "into a
  synthetic issue with a fail-to-pass test" that trains a separate hindsight channel while "leaving
  on-policy GRPO unchanged". At matched budget, 7B resolution rises "from 14.1% to 18.2%", "ahead of
  reward-shaping, replay, task-generation, and hindsight-SFT baselines", matching the discard
  baseline's final performance with "0.61× the rollouts" (abstract; AAAI 2027).
- **Applies to us?** **Direct for the loop question — the hint-free stepping-stone mechanism.** The
  scaffold enters as a *new task* authored from the rollout's own certified execution evidence,
  never as prompt text; the certification gates (independent reproduction, no diff-restating tests)
  are exactly the verifier-soundness checks a relabeler needs. Caveats: the hindsight channel is
  self-trajectory training (constraint-gray, same ruling as SIRI's distill phase); repo-level SWE,
  7B/14B, binary rewards. Our analogue: back-translate partial-assertion passes on never-pass tasks
  into certified easier neighbors.

### MATCH: Model-Aware Tool Learning with Curriculum Scheduling and Hierarchically Gated Rewards (arXiv:2609.20082, 2026)

- **Takeaway:** Two coupled diagnoses: "fixed-threshold curricula can become misaligned with the
  policy's evolving capability boundary, and additive rewards can leak argument-level credit when
  the predicted tool is wrong". MACL keeps "reward-derived sample difficulty that co-evolves with
  the policy", each epoch selecting "samples near the current capability boundary together with a
  top-k pool of harder cases"; HTGR "scores tool name, argument key, and argument value as a gated
  chain, granting credit at each level only when prerequisites hold", and "the same HTGR rewards
  drive both GRPO updates and MACL's difficulty refresh". API-Bank 72.19% / BFCL V3 62.87%, with
  "consistent improvements across four backbones from two model families" (abstract).
- **Applies to us?** **Direct — the published reward-side gating + re-banding loop.** Gated credit
  chains stop additive partial credit from rewarding wrong-tool flukes (a variance-restoring repair
  aimed at our deterministic single-check failure mode), and closing the loop so the same gated
  reward feeds band selection is exactly our re-banding design. Tool-call granularity (name → key →
  value) maps to assertion families; finance-agent multi-turn behavior and LoRA scale untested.

### Where Groups Split: A Probe Prior for Nonzero Within-Group Variance in RL Post-Training (arXiv:2610.25325, 2026)

- **Takeaway:** GRPO "learns from a prompt only when the rewards in the sampled group disagree",
  but "pass rate is a weak forecast of that future" — two same-pass-rate prompts can diverge, one
  into the splitting range, one toward a unanimous ceiling. Aperture trains a small pool subset with
  the same recipe, scores every prompt on base and probe checkpoints, and plugs the pair into "the
  probability that a group of the training size is all wrong or split"; the static prior "improves
  greedy accuracy over uniform GRPO and raises the fraction of groups with a nonzero advantage" at
  1.7B and 4B, and "still helps when it is combined with dynamic sampling or with selective
  rollouts" (abstract).
- **Applies to us?** **Direct for the re-banding estimator gap.** The first concrete estimator for
  *which tasks will split next stage* (not just which split now), validated at our scale class;
  replaces static pass-rate bands at stage boundaries. Binary-verifier math — under partial credit
  the split probability generalizes to within-group reward spread, which is our local build.
  Abstract-level numbers only.

### Advantage Collapse in Group Relative Policy Optimization: Diagnosis and Mitigation (AVSPO) (arXiv:2605.21125, 2026)

- **Takeaway:** Names the failure "advantage collapse": "homogeneous rewards within a group ...
  yield near-zero advantages and vanishing gradients"; introduces the Advantage Collapse Rate (ACR),
  "the first diagnostic metric quantifying the proportion of training batches with ineffective
  gradients", which "strongly predicts training stagnation and final performance" across 0.5B-14B.
  AVSPO "injects virtual reward samples, guided by real-time ACR monitoring, to enable learning
  from homogeneous groups without additional model rollouts", reducing collapse "by 58-63% relative
  to GRPO" with "consistent accuracy gains of 4-6 percentage points across all model scales"
  (abstract; ICML 2026).
- **Applies to us?** **Direct for zero-variance handling — the only rollout-free repair.** DAPO-style
  resampling spends rollouts; AVSPO spends none, which matters at our budget, and ACR is a drop-in
  dashboard metric for our 0.21-0.34 zero-advantage share. What a "virtual reward sample" is and how
  it avoids biasing the baseline is an abstract-level mystery — full text required before adoption;
  math reasoning, binary rewards, full FT.

### A-RSI: Adaptive Task Refresh for Zero-Data Multimodal Self-Improvement (arXiv:2610.38568, 2026)

- **Takeaway:** Splits refresh into *when* vs *what*: "training dynamics determine when to acquire
  new experience, while the answers to new tasks remain independently checkable". "A-RSI monitors
  reward variation and accuracy in training logs to refresh a task pool when its learning signal
  declines, without consulting validation or test scores"; tasks come from "a static library of
  model-authored programs". On the primary eleven-benchmark suite it "raises the performance average
  from 57.77 to 61.05 with 800 fresh tasks" (abstract; the refreshing-vs-static-pool continuation
  numbers are full-text, seen in search snippets only — unverified).
- **Applies to us?** **Direct for the stage-boundary refresh trigger.** A training-log-only trigger
  (reward variation + accuracy decline) fires refreshes without eval runs — cheaper and more reactive
  than plateau-on-dev; the model-authored, independently-checkable task contract is our authoring
  pattern. Multimodal QA self-improvement, not multi-turn agents; trigger transfer untested in our
  regime.

### Learning at the Frontier: Targeted Reinforcement Learning for Deep Research Agents (arXiv:2612.39101, 2026)

- **Takeaway:** Under rubric-item pass-rate rewards, "once a task is mastered, the scores of
  trajectories on that task pack together, and the relative update in the group becomes weak".
  Rubric-only rewrites "easily turn facts that the query does not state into new scoring
  conditions"; instead it rewrites the whole task with "evidence that has already been retrieved,
  that the query and the rubric have not yet used", so "the query and the rubric items are then
  rewritten together". On Qwen3-8B it "improves all six datasets over supervised fine-tuning" with
  "more stable training than rewriting only the rubric items" (abstract; preprint, 2026-12-23).
- **Applies to us?** **Direct — stage-boundary refresh under partial credit, our model family.** Two
  design rules transfer: refresh must rewrite request and checks *together* (rubric-only rewrites
  manufacture our carrier-task trap — scoring conditions the request never states), and new facts
  should come from evidence the policy already retrieves (keeps the rewrite well-posed).
  Deep-research report agents, 8B, three-days-old preprint; effect sizes unverified beyond abstract.

### When RLVR Shrinks the Reasoning Boundary: Diagnosing Pass@k Inversion (arXiv:2607.20543, 2026)

- **Takeaway:** After RLVR "the policy may solve fewer distinct problems than its base model at
  large k"; the loss "concentrates on boundary prompts, where the base model contains rare correct
  trajectories that are recoverable by sampling but too sparse to reliably appear in finite RLVR
  rollout groups" — an "absence-of-evidence failure". Proof-of-concept Per-Problem Base Anchoring
  ("sharpen prompts with sufficient frozen-base correct evidence, and anchor risky prompts to the
  base distribution") "improves both pass@1 and high-budget coverage over matched GRPO" across
  three seeds on a 3000-prompt regime-controlled study (abstract).
- **Applies to us?** **Direct diagnosis, gray fix.** Adds a mechanism and urgency to the base-model
  pass@k probe: rare base-correct trajectories on boundary tasks erode before finite rollout groups
  ever sample them — probe the never-pass pool *early* and track pass@k across stages, not only
  pass@1. The PBA fix is prompt-side base-evidence injection (hint-ruling territory). Single-author
  preprint, math-only evidence; treat as hypothesis until replicated.

### TSR: Trajectory-Search Rollouts for Multi-Turn RL of LLM Agents (arXiv:2602.11767, 2026)

- **Takeaway:** Where rewards are sparse or delayed, "naive trajectory sampling can hinder
  exploitation and induce mode collapse"; TSR performs "lightweight tree-style search to construct
  higher-quality trajectories by selecting promising actions and trajectory prefixes during rollout
  generation", staying "compatible with standard policy-gradient optimizers". Gains of "up to 15
  percentage points" on Sokoban, FrozenLake, and WebShop with convergence in fewer optimization
  steps, "trading additional training-time rollout compute for stronger policies that require no
  search at inference time" (abstract; ICLR 2026 workshop).
- **Applies to us?** **Partial — a rare-success surfacing lever, not a curriculum.** Searched
  rollouts raise the odds that a q≈0 task emits one informative success for banding to amplify,
  with inference-time behavior untouched (eval contract preserved). Toy environments,
  workshop-scale evidence; untested against the BroRL quantity lever
  ([arXiv:2510.01180](https://arxiv.org/abs/2510.01180)) at real task scale.

### A Practitioner's Guide to Multi-turn Agentic Reinforcement Learning (arXiv:2510.01132, 2025)

- **Takeaway:** Empirical recipe across environment, reward, and policy pillars on TextWorld,
  ALFWorld, and SWE-Gym. Environment: task complexity acts through "sizes of the state and action
  spaces as well as optimal solution length", and "even simple environments within a domain can
  provide signal on how well an agent can generalize to more complex tasks". Reward: "dense
  turn-level rewards accelerate training" but "performance and stability is highly dependent on the
  choice of RL algorithm" (abstract).
- **Applies to us?** **Partial — band-composition and densification calibration.** The simple→complex
  generalization finding is published support for keeping an easy-band share (beyond 1-shot RLVR and
  Hard Examples) — easy rows carry signal about hard-row generalization; the reward-algorithm
  interaction warns that partial-credit densification verdicts are trainer-specific, not universal.
  Its SFT:RL budget-split findings are out of scope under FULLY-RL.

### On the Primacy Bias in RLVR Training (arXiv:2611.04061, 2026)

- **Takeaway:** Names primacy bias in RLVR — "the tendency of models to over-rely on already-learned
  representations, disproportionately improving performance on problems they already handle well
  while underexploring harder ones that require departing from those representations". Mixed-data
  RLVR "tends to further sharpen performance on easier problems while yielding only marginal gains
  on harder ones"; hard problems "are actually the ones that help most in expanding the model's
  reasoning capabilities", yet "prolonged training on these hard problems may also hurt and lead to
  forgetting on easy problems". This reconciles conflicting RLVR observations: on OOD domains where
  the base model is weak, hard-problem gains expand reasoning, while on well-trained domains
  "forgetting can reduce performance and mask genuine gains obtained from hard problems" (abstract).
- **Applies to us?** **Direct diagnosis of the stage-7 zero-sum.** A residue-only diet is exactly
  "prolonged training on hard problems": never-pass conversion was real, and the reads −6.2* is the
  predicted forgetting masking it. Predicts the residue share should be bounded and mixed with
  mastered data, not run alone to saturation. Reasoning-domain evidence; the mechanism transfers as
  hypothesis until our paired re-run.

### Locked at the Entrance, Open Inside: Where RLVR Narrows the Solution Space (arXiv:2608.29188, 2026)

- **Takeaway:** Disentangles access vs execution in RLVR breadth loss on Countdown (solution space
  exhaustively enumerable into "entrance families"): "solution coverage falls by up to 67%, halving
  even on problems solved across all checkpoints"; "per-token likelihood shifts are 11x–16x larger
  prior to the first arithmetic operation than during downstream reasoning"; supplying "only an
  unselected entrance prefix restores completion rates in low-access families by over an order of
  magnitude (0.018 → 0.212 under PPO)" — alternative solutions remain executable but stop being
  initiated. "Surface prompting fails to recover diversity", but entrance-targeted interventions
  succeed: "late-layer parameter interpolation with early checkpoints increases solution coverage by
  37% at no loss in pass@1". Early-step entropy collapse recurs across six math benchmarks at 7B/14B
  and is "not an inevitable byproduct of reasoning optimization": an SFT baseline preserves "more
  than double the coverage", and "staged SFT–DPO–RLVR pipelines retain early-step entropy" (abstract;
  two-author preprint).
- **Applies to us?** **Direct mechanism for the reads collapse — plus a constraint-legal repair.**
  Breadth dies at the *first action* (which channel to open), not during execution — so stage 7's
  −6.2* reads is entrance narrowing, an entrance-level readout (first-tool-call distribution) is the
  cheap diagnostic, and late-layer interpolation with the stage-6 checkpoint is a merge-time knob
  LoRA makes trivial. The SFT/SFT–DPO retention routes are excluded under FULLY-RL; the interpolation
  route is not. Countdown plus math benchmarks only; treat as mechanism hypothesis.

### Learning to Solve Hard Problems in RL for LLMs by Never Giving Up (arXiv:2609.13443, 2026)

- **Takeaway:** The "Matthew Effect in RL for LLMs": RL shows "large improvements on easy problems
  that an LLM is already good at solving, but small improvements on hard problems" — not only because
  hard problems need more compute, but because "modern RL methods are exacerbating the issue by
  wasting too much compute on easy problems and instead should dynamically reallocate how they use
  compute". NGU "keeps generating samples for a problem until one is correct"; asynchronous RL then
  "naturally uses fewer samples to filter out easy problems and allocates more compute to solving
  harder problems". "On the math benchmark Deepscaler, NGU improves performance per compute,
  especially on harder problems"; on the coding task Manufactoria, "standard GRPO with a per-test
  reward fails to fully solve problems that have a range of easy and difficult tests" while "NGU
  iteratively improves, solving harder and harder tests" (abstract).
- **Applies to us?** **Direct — the in-pool alternative to residue-stage isolation.** Converting
  never-pass tasks via per-problem adaptive sampling inside a *mixed* pool keeps mastered tasks in
  the data (their gradients maintain the easy band) while spending extra rollouts where q≈0 — the
  compute-reallocation half of decoupling conversion from breadth loss. Two cautions: per-test
  (partial-credit) rewards under uniform sampling failed on mixed-difficulty problems at standard
  GRPO — our per-assertion credit shares that exposure; and NGU's asynchronous machinery is not in
  our synchronous trainer, so the transferable form is adaptive per-task group sizes. Math/coding
  evidence.

### Depth-Breadth Synergy in RLVR: Unlocking LLM Reasoning Gains with Adaptive Exploration (DARS) (arXiv:2508.13755, 2025)

- **Takeaway:** Analysis of GRPO "reveals a bias that down-weights difficult, low-accuracy problems".
  DARS (Difficulty Adaptive Rollout Sampling) "re-weights difficult problems by using targeted,
  multi-stage rollouts", yielding "consistent gains in Pass@K"; meanwhile "increasing rollout size
  alone does not improve performance and may actually impair it", while "scaling the batch size to
  increase breadth via full-batch updates significantly boosted Pass@1 metrics", stemming from
  "higher token-level entropy". DARS-Breadth, combining both, "demonstrates simultaneous gains in
  both Pass@K and Pass@1", confirming "depth (adaptive exploration) and breadth (scaling iteration
  instances) are orthogonal and complementary dimensions" (abstract).
- **Applies to us?** **Direct counter-evidence that the zero-sum is a law.** Depth (hard-task
  compute) and breadth (instance count) gains are simultaneously reachable when allocation is
  adaptive — the coupling we measured is a property of our stage design, not of RL at small scale.
  Two calibration points: uniformly larger rollout groups can hurt (consistent with our G=8 choice),
  and batch/breadth scaling raises token entropy — the stage-6 breadth-fix mechanism. Math/code
  reasoning; group-size schedules need re-derivation under partial credit.

### Learning to Solve, Forgetting to Retain: Correct-Set Turnover in RLVR (ReMind) (arXiv:2606.03087, 2026)

- **Takeaway:** "Previously solved problems quietly become unsolvable as training proceeds" — framed
  as *correct-set turnover*, "the coupled dynamics of solution acquisition and regression over the
  mastered set", so that "retention becomes an explicit optimization target alongside acquisition".
  Establishes the "repair-window principle: the cost of restoring a regressed prompt grows sharply
  with review delay, defining a low-cost window that standard RLVR pipelines fail to exploit".
  ReMind "tracks mastered prompts and periodically reintroduces them to remind the model of previous
  solutions", using "pre-rollout batch replacement" that "incurs zero additional rollout overhead";
  it "consistently improves performance over GRPO, DAPO, and replay baselines" across 20 benchmarks
  with Qwen3-VL and Qwen2.5-Math (abstract; method name verified from the paper HTML).
- **Applies to us?** **Direct for replay-share tuning — the cheapest stage-8 addition.** A fixed
  mastered-prompt share in every batch *is* pre-rollout batch replacement (no rollout bill), and the
  repair-window principle says a between-stage-only review cadence is the *expensive* setting —
  regressed reads wait a whole stage for a repair gradient. Directly shapes #E080: pair the breadth
  re-dose with a mastered-set review share. Binary/verifier rewards, cross-modal reasoning tasks;
  the partial-credit analogue is untested.

### Beyond Forgetting: Diagnosing and Harnessing Shared Reasoning in Continual RLVR (arXiv:2608.18574, 2026)

- **Takeaway:** Studies continual RLVR (updating the model as each task arrives) against rerunning
  multitask RLVR (MTRL), via Continual Reasoning Gym ("a continual-RLVR environment that organizes
  text and visual reasoning tasks into five task sequences"). "Sequential RLVR exhibits modest
  forgetting, yet its final performance remains below that of MTRL" — and decomposition shows
  "forgetting accounts for only part of the gap"; the rest is lost *shared reasoning*
  ("transferable reasoning structure allows training on one task to support others on average").
  Continual Prompt Replay (CPR) "replays previous-task prompts and regenerat[es] their responses
  with the current policy"; "on average, only CPR reaches MTRL-level performance" (abstract).
- **Applies to us?** **Direct — the closest published staged-vs-joint ablation and its repair.** A
  sequential stage can underperform a mixed stage by more than its visible forgetting (shared
  reasoning decays silently), and CPR is the fix: *prompt* replay with on-policy regeneration — no
  stored trajectories, so it dodges the self-trace-replay constraint ruling entirely. Local form:
  keep a previous-stage prompt share in stage 8's pool. Full-parameter reasoning tasks, scale
  unstated in the abstract; LoRA/multi-turn untested.

### RL Forgets! Towards Continual Policy Optimization (arXiv:2607.04364, 2026)

- **Takeaway:** Against the "RL is inherently resistant to forgetting" view, MRCL (a "Multimodal
  Reasoning Continual Learning benchmark built from recent and diverse multimodal reasoning tasks")
  shows "standard reinforcement learning still suffers from catastrophic forgetting during continual
  post-training". Root cause is an objective mismatch: "The KL regularization used in common policy
  optimization methods is evaluated on current-task data, whereas forgetting is caused by behavioral
  drift on prior-task distributions". CPO is "a replay-free method grounded in a prior-task
  behavioral KL objective" that "derives a local Fisher surrogate from the historical KL objective
  and uses parameter movement as a gradient-free proxy for Fisher sensitivity, enabling sparse
  regularization with negligible additional overhead"; it "consistently reduces forgetting while
  maintaining effective adaptation and preserving broader pretrained capabilities" at three model
  scales (abstract).
- **Applies to us?** **Partial — the retention-term design if stage 8 adds one.** Our GRPO carries
  no reference-model KL at all, and this paper explains why bolting on a standard one would not
  protect stage-6 capabilities anyway (current-task KL misses prior-task drift). CPO's replay-free
  prior-task behavioral KL is the published shape: reference = previous-stage checkpoint. Costs: a
  second model in memory plus Fisher-surrogate machinery; multimodal reasoning domain; LoRA-scale
  behavior unknown. (Previously flagged unverified in the distillation note; abstract now verified.)

### Toward Plasticity-Preserving KL Regularization for Capability Retention in LLM RL (CoKL) (arXiv:2608.01743, 2026)

- **Takeaway:** Standard "full-policy KL regularization constrains the entire response distribution
  and may unnecessarily restrict exploration and target-task learning". CoKL "narrows the
  preservation constraint from the full output distribution to correctness-conditioned response
  distributions", regularizing "the relative probability allocation among reference-supported
  correct responses without directly anchoring incorrect outputs or total correctness mass" — while
  "full-policy forward and reverse KL regularization induce a strict optimal correctness gap when
  the reference policy is imperfect", which CoKL avoids. Instantiated with forward KL and "a
  practical finite-group training objective"; validated "in controlled multi-solution environments
  and continual post-training settings across multiple model scales" with a more favorable
  target-vs-retention balance than existing regularizers (abstract).
- **Applies to us?** **Direct for the constraint shape — anchor breadth, not mass.** If a retention
  term enters stage 8, CoKL says preserve the *distribution among correct solutions* (which distinct
  reads lead to passes) rather than total correctness or the full distribution — protecting exactly
  what our reads metric counts while leaving never-pass learning unblocked by construction. The
  finite-group objective is GRPO-compatible. Math reasoning evidence; LoRA untested; reference =
  base vs previous checkpoint is our design call.

### ARMOR: Stabilizing On-Policy LLM RL with Off-Policy Anchor Samples (arXiv:2607.10481, 2026)

- **Takeaway:** Locates a training fragility in "over-optimization, where models exploit training
  heuristics at the expense of generalizable reasoning"; reverse-KL regularization is "often
  insufficient in this regime, as it fails to ensure comprehensive coverage of the reference
  distribution". ARMOR shifts "from passive penalty to active sample stabilization": (1) "Anchor
  Rollout, which leverages off-policy data from the reference policy to preserve established
  solution patterns", and (2) "Mixed Optimization, which reformulates the policy objective to enable
  controlled exploration without relying on auxiliary losses". It "mitigates validation collapse,
  enabling sustained performance improvements over extended training horizons" on reasoning
  benchmarks (abstract).
- **Applies to us?** **Partial — the anchor-share mechanism.** Mixing a share of
  previous-checkpoint rollouts into the batch is a data-side preservation knob that survives
  extended training — complementary to ReMind/CPR, which replay *prompts* with the current policy
  while ARMOR anchors with the *reference* policy's responses. Off-policy data in our GRPO would
  need importance-weight care (their mixed objective is the enabler). Reasoning benchmarks only.

### Prosperity before Collapse: How Far Can Off-Policy RL Reach with Stale Data on LLMs? (M2PO) (arXiv:2510.01161, 2025)

- **Takeaway:** Asynchronous RL with stale rollouts exhibits a "prosperity-before-collapse
  phenomenon: stale data can be as informative as on-policy data if exploited properly". M2PO
  (Second-Moment Trust Policy Optimization) "constrains the second moment of importance weights to
  suppress only extreme outliers while preserving informative updates", sharply reducing "the
  fraction of clipped tokens under high staleness (from 1.22% to 0.06% over training)". Across six
  models (1.7B–32B) and eight benchmarks it delivers "stable off-policy training even with data
  stale by at least 256 model updates" and "matches on-policy performance" (abstract).
- **Applies to us?** **Partial — the staleness tolerance behind re-banding cadence.** Rollout
  statistics stay informative far longer than a stage boundary, so slightly stale banding/review
  data is not the hazard; the trainer's response to off-policy outliers is. Licenses cheap per-epoch
  mastered-set review (ReMind) without fresh evals, and M2PO's clipping is the trainer-side enabler
  if anchor/replay shares ever go off-policy. Math reasoning evidence.

### ComplexConstraints and Beyond: Expert Rubrics for RLVR (arXiv:2606.09118, 2026)

- **Takeaway:** Studies "expert-curated rubric-based evaluation as a unified mechanism for
  measurement and reinforcement-learning rewards" across complex instruction following and
  "enterprise agentic tasks"; identifies rubric-design choices "including maximum viable atomicity,
  intent-aware criterion design, and LLM-judge calibration". ComplexConstraints: a 75-prompt
  benchmark with 1,559 rubric criteria plus a disjoint 1,000-prompt training set, "10-40 atomic
  criteria per prompt". "Training a 4B model on ComplexConstraints improves mean criterion pass
  rate by +15.5 pp on a held-out split, bringing it within 0.5 pp of the untrained baseline of a
  roughly 60x larger Qwen3 model", transferring "+8.4 pp on AdvancedIF and +10.1 pp on
  MultiChallenge"; in the stateful CoreCraft environment, "rubric-reward RL likewise transfers to
  out-of-distribution benchmarks (+4.5 pp BFCL, +7.4 pp tau^2-Bench, +6.8 pp Toolathlon)"
  (abstract; GEM workshop at ACL 2026).
- **Applies to us?** **Partial — the closest published neighbor of our reward at our scale.**
  Per-prompt multi-criterion rubrics (10-40 criteria) mirror our per-task assertion families, at 4B,
  with agentic OOD transfer — evidence that fine-grained partial credit at this scale trains and
  generalizes. But the rewards are LLM-judge rubrics, not programmatic assertions: a different (and
  less auditable) hacking surface — our extensional verifier stays preferable, and the
  verifier-soundness gates still apply. Not about banding/selection.

### MoDoMoDo: Multi-Domain Data Mixtures for Multimodal LLM Reinforcement Learning (arXiv:2505.24871, 2025)

- **Takeaway:** Multi-dataset RLVR creates "conflicting objectives from interaction among diverse
  datasets, highlighting the need for optimal dataset mixture strategies". MoDoMoDo formalizes the
  mixture problem and "proposes a data mixture strategy that learns to predict the RL fine-tuning
  outcome from the data mixture distribution, and consequently optimizes the best mixture". The best
  mixture "improves the post-trained model's accuracy on out-of-distribution benchmarks by an
  average of 5.24% compared to the same model post-trained with uniform data mixture" (abstract).
- **Applies to us?** **Partial — stage-mix tuning machinery.** Predicting stage outcome from mixture
  composition is the formal version of choosing stage-8 shares (residue vs mastered-review vs
  fresh). But fitting the predictor needs many training runs (we run ~2 per stage) and the evidence
  is multimodal multi-dataset RLVR, not staged agents — design inspiration for pre-registering
  mixture→outcome readouts, not a recipe.

### Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning (arXiv:2612.00091, 2026)

- **Takeaway:** Rigorous audit of staleness in async LLM RL — "exact per-sample lag control,
  held-out evaluation, at least four seeds per main comparison ... and 348 runs on eight H200
  GPUs". With the clipped behaviour-policy ratio, "lags up to 8 cost nothing, while lags of 16 to
  32 cost 2.5 to 7.7 points of on-policy pass rate and nothing measurable on held-out problems".
  The difficulty coupling survives: "at lag 32, making only hard curriculum levels stale costs 5.8
  points on those levels, versus 0.6 for easy levels" — but the mechanism is sequence-level
  divergence (growing "as L^0.98 τ^1.30" with generated tokens and lag), not loss curvature. Every
  stale-sample *rejection* rule tested, "including GAS, a version cap and a divergence threshold,
  lowers pass rate by 1.3 to 10.5 points by discarding long responses that drive learning", while
  "keeping all samples matches synchronous training update for update while making updates 1.9
  times faster". Recipe: "record behaviour log-probabilities, clip, keep the data, and spend
  unavoidable lag on short responses"; the same pattern holds at 7B (abstract).
- **Applies to us?** **Direct for the cadence gap — the difficulty-conditioned staleness budget.**
  Quantifies the asymmetry GRESO asserted qualitatively: at matched lag, stale statistics on
  easy/mastered tasks cost ~nothing (0.6 pts) while equal staleness on hard tasks costs ~10× more
  (5.8 pts) — so re-banding and mastered-set review cadence should be *difficulty-conditioned*
  (last-epoch stats suffice for the mastered band; hard-band stats need current-policy
  re-estimation), and keep-and-clip corroborates M2PO's clipping over rejection. Caveats:
  single-author preprint auditing its own proposal; measures *gradient* staleness in async
  rollouts, not banding-statistic staleness — the transfer to selection cadence is inference;
  math/code, 7B, binary rewards.

### Actor-Curator: Co-adaptive Curriculum Learning via Policy-Improvement Bandits for RL Post-Training (arXiv:2602.20532, 2026)

- **Takeaway:** Learns "a neural curator that dynamically selects training problems from large
  problem banks by directly optimizing for expected policy performance improvement". Formulates
  problem selection "as a non-stationary stochastic bandit problem", derives "a principled loss
  function based on online stochastic mirror descent", and establishes "regret guarantees under
  partial feedback". It "consistently outperforms uniform sampling and strong curriculum
  baselines", with "relative gains of 28.6% on AIME2024 and 30.5% on ARC-1D over the strongest
  baseline and up to 80% speedup" (abstract).
- **Applies to us?** **Direct counterpoint in the cadence gap — a principled selection estimator,
  not a heuristic bandit.** The standing objection is that per-step bandits are too noisy at our
  8 tasks/step (SEC, DUMP); Actor-Curator answers with a *learned* curator trained on observed
  policy improvements with regret guarantees under partial feedback — the estimator class our
  between-stage re-banding lacks. Fitting a neural curator on our observation stream and pool
  scale is likely impractical, so the transferable piece is the objective: select for expected
  policy improvement, not static difficulty labels. Binary-reward reasoning benchmarks.

### Learning at the Right Pace: Adaptive Data Scheduling Improves LLM Reinforcement Learning (ADS) (arXiv:2606.22305, 2026)

- **Takeaway:** Uniform sampling "ignores the semantic structure of the training data and the
  evolving capability of the training policy". ADS is "a dual-level data scheduling framework that
  combines adaptive sampling across semantic clusters with policy-boundary sample selection": it
  "adapts the inter-cluster sampling distribution to prioritize clusters within the policy's
  current reach", and within each cluster "tracks prompts near the policy's capability boundary
  ... to obtain informative relative advantages". "Improves average accuracy by 5.5% over Group
  Relative Policy Optimization (GRPO)" across three LLMs and seven reasoning benchmarks, and
  "consistently improves RL methods with different objective designs" (abstract).
- **Applies to us?** **Direct for the cadence gap — the two-timescale design.** Separates *what*
  to re-estimate fast (per-task boundary membership inside a cluster) from *what* to adapt slowly
  (cluster/family-level shares) — the published form of "per-step task bandits are too noisy, but
  family-level mixture shares can move faster than stage boundaries". Maps onto our
  construct-family × band structure. Binary rewards, single-turn reasoning; the partial-credit
  definition of the boundary (which tasks sit at the informative-variance frontier) is our local
  build.

### DFAR: Demonstration-Free Agentic Reinforcement Learning with Curriculum Reward for Visually-Rich Document Question Answering (arXiv:2612.31885, 2026)

- **Takeaway:** Cold-start agentic RL that "requires no expert tool-use trajectories": "cold-start
  reinforcement learning driven only by final-answer rewards tends to produce invalid calls and
  inefficient exploration". DFAR formulates the task as "an evidence-constrained multi-step
  decision process in which local perception actions may operate only on pages exposed by prior
  interactions, ensuring both executability and consistent evidence provenance", and adds "a
  curriculum reward that progresses from action executability to evidence relevance and answer
  correctness, guiding the policy from valid interaction to effective evidence acquisition and
  answering". Best results on ViDoSeek, SlideVQA, and MMLLongBench, "improving over the
  Qwen3-VL-8B backbone by an average of 16.72% and surpassing the strongest compared baseline by
  2.17%" (abstract; AAAI 2027).
- **Applies to us?** **Partial — the published staged *reward-component* ladder for a demo-free
  multi-step tool agent.** A constraint-legal shape for making never-pass rollouts informative:
  stage partial-credit components (valid interaction → correct evidence acquisition → answer) so
  training credits evidence-seeking even while the deciding assertion never passes — the
  reward-side complement to task-side scaffolds. Caveats: components stage globally across
  training, not gated per-task on q≈0; vision-doc QA, 8B full-parameter; our schema-constrained
  tools already enforce executability, so the transferable rung is evidence-acquisition credit.

### Reasoning or Memorization? Direction-Aware Diversity Exploration in LLM Reinforcement Learning (DiRL) (arXiv:2606.10346, 2026)

- **Takeaway:** Existing exploration methods "encourage diversity in semantic or gradient spaces,
  without distinguishing what drives this diversity. A trajectory may appear novel because it
  follows a new reasoning process, or because it varies memorized patterns and shortcuts.
  Rewarding both cases equally may steer exploration toward memorization rather than genuine
  reasoning improvement." DiRL extracts a reasoning-vs-memorization direction from model
  representations, constructs "direction-weighted gradient features to characterize rollout
  updates", and shapes rewards "to amplify reasoning-aligned exploration while suppressing
  memorization-aligned variations", integrating "seamlessly into standard Group Relative Policy
  Optimization (GRPO)" (abstract).
- **Applies to us?** **Partial for the reads-metric gap — the published "useful diversity" axis.**
  Our reads metric counts distinct *useful* reads, and the hard part is defining useful. DiRL
  operationalizes useful-vs-spurious novelty from the policy's own representations — the
  instrument a reads-style retention readout needs to separate genuinely new evidence-acquisition
  behavior from token-level churn. It is an exploration reward, not a retention metric (couples
  to the reward-design breadth-reward cluster: DIVER/DPEPO/PSE), single-turn math/general
  reasoning; the representation probe under LoRA at 4B is untested.

### Mapping Post-Training Forgetting in Language Models at Scale (arXiv:2510.17776, 2025)

- **Takeaway:** "Not all forgetting is equal: Forgetting one fact (e.g., a U.S. president or an
  API call) does not 'average out' by recalling another." Proposes "a sample-wise paradigm to
  measure what is forgotten and when backward transfer occurs": counts "1->0 transitions (correct
  before post-training, incorrect after) to quantify forgetting and 0->1 transitions to quantify
  backward transfer. Traditional task averages conflate these effects." Chance-adjusted variants
  for multiple-choice. Across post-training stages, model sizes, and data scales: domain-continual
  pretraining shows "moderate forgetting with low-to-moderate backward transfer"; "RL/SFT
  post-training applied to base models and Instruction tuning yields moderate-to-large backward
  transfer on math and logic with overall low-to-moderate forgetting"; RL/SFT on
  instruction-tuned models is data-scale-sensitive; "Model merging does not reliably mitigate
  forgetting" (abstract).
- **Applies to us?** **Direct for the retention-measurement gap — the transition-counting
  instrument.** Per-sample 1→0 / 0→1 counting is the churn-beside-net-delta diagnostic applied to
  *stage transitions*: count assertion-level transitions between stage checkpoints instead of net
  pass-rate deltas, which "conflate" acquisition and regression — the measurement form ReMind's
  correct-set turnover and our nine-block churn reporting both imply. RL on instruction-tuned
  models (our setting: GRPO on a post-trained base) is exactly its data-scale-sensitive arm, so
  stage-8 shares sit in its unmeasured regime. Single-turn knowledge/math benchmarks, not
  behavior breadth.

### CapTrack: Multifaceted Evaluation of Forgetting in LLM Post-Training (arXiv:2603.06610, 2026)

- **Takeaway:** Argues the accuracy-centric view of forgetting "is insufficient for modern
  foundation models" and instead defines "forgetting as systematic model drift that degrades
  behavior and user experience". CapTrack is "a capability-centric framework ... that combines a
  behavioral taxonomy with an evaluation suite centered on capability-specific metrics", studied
  across post-training algorithms, domains, and model families "up to 80B parameters". Finds
  "forgetting extends beyond parametric knowledge, with pronounced drift in robustness and
  default behaviors"; instruction fine-tuning "induces the strongest relative drift" while
  preference optimization "is more conservative and can partially recover lost capabilities";
  "no universal mitigation emerges" (abstract).
- **Applies to us?** **Partial — legitimizes behavior-level retention metrics, the class our
  reads readout belongs to.** Published evidence that forgetting must be measured at the
  capability/behavior level (robustness, default behaviors), not just accuracy — the framing
  under which a distinct-reads retention metric is a first-class measurement rather than a local
  invention. But its taxonomy covers general post-training (SFT-heavy), not staged RL curricula,
  and nothing like multi-turn exploration breadth; instrument templates only.

### From Self-Distillation to Self-Practice: Privileged Information for Multi-Turn Agents (PSP) (arXiv:2609.29051, 2026)

- **Takeaway:** Shows that on-policy self-distillation conditioned on privileged information (PI)
  "teaches the student to act with confidence but without the information behind it" in multi-turn
  agents — "its performance falls well short of plain RL, in the worst case below the untrained
  base model". PSP instead "keeps the PI and moves it from the loss to the sampler": "when the
  student's rollouts on a task mostly fail, we inject a short per-task instruction written by an
  analyzer model, sample the task again with the instruction in context, and train on the result
  with an unchanged GRPO objective. The privileged information stays in the prompt and never
  enters the loss." Best average score in every AppWorld / SWE-bench Verified setting across three
  students and "the only method that consistently outperforms plain GRPO, with relative
  improvements over GRPO of 7% to 58% in average score" (abstract). *Seed full-text (last verified
  2026-12-19):* AppWorld task completion 13.2 → 21.8 at Qwen3-4B (GRPO n=8); frozen hint pools 19.6
  and one fixed hint 14.0 (both below refreshed hints); hint-transfer gradient cosine 0.09; 128
  unguided samples rescued only 12/82 all-fail tasks where 8 hinted samples rescued 21/82.
- **Applies to us?** **Direct — the granted hint arm's exact published contract.** Analyzer-model
  short per-task instructions, injected only where measured rollouts mostly fail (our
  probe-confirmed q≈0 families), PI never in the loss (no teacher tokens as targets), unchanged
  GRPO, eval prompts untouched. The full-text numbers add two design warnings: refreshed hints
  beat frozen pools and single fixed hints (variety matters), and hint-conditioned gains do not
  gradient-transfer (cosine 0.09) — the weights learn from the successes hints make reachable,
  not from the hint text. Promoted to a full entry here after the 2026-12-25 hint ruling (compact
  entry retained in the synthetic-data note). AppWorld/SWE-bench, binary scores, full-parameter —
  not partial credit at LoRA scale.

### AutoScaffold: AI-Guided Scaffolding for Reinforcement Learning of Language Models (arXiv:2611.14515, 2026)

- **Takeaway:** Unifies "training-time scaffolds, such as strategies or hints added to the prompt
  during training" into an adaptive loop with "minimal domain-specific information and no human
  intervention during training": "a frozen teacher periodically examines this experience,
  diagnoses bottlenecks, and designs scaffolds in two forms: (i) strategies shared across a class
  of tasks and (ii) hints for individual hard tasks, adjusting the content and amount of support
  as the student learns. The scaffolds are removed at evaluation." Evaluated scaffold-free,
  students beat their RL baselines in all four domains — ALFWorld +7.2 success, search-QA +4.0
  exact match, GPU kernels +5.0, and math "surpass[ing] QuestA's reported accuracy using
  approximately one-third as many student training steps". Central analysis: the teacher "shifts
  its scaffolds from step-by-step workflows to targeted fixes as the student improves", and "its
  revised scaffolds help the student learn more than keeping the previous scaffold or using no
  scaffold" (abstract).
- **Applies to us?** **Direct — the stage-8 hint-pair design problem, solved end-to-end at agent
  scale.** Two scaffold granularities (class-level strategies ≈ our construct families; per-task
  hints ≈ our q≈0 rows), adaptive content *and amount* (against our composed-odds 0.15-0.25),
  scaffolds stripped at eval (our eval contract), and the decisive design law: hints must be
  *revised* as the student improves — a frozen hint pool is the documented loser. The frozen
  teacher is our task-author model, so the granted authoring channel covers it. ALFWorld/QA/math/
  kernels; reward types and parameterization unstated in the abstract; not partial credit at 4B
  LoRA.

### Self-Hinting Language Models Enhance Reinforcement Learning (SAGE) (arXiv:2602.03143, 2026)

- **Takeaway:** Under sparse terminal rewards, GRPO "often stalls because rollouts within a group
  frequently receive identical rewards, causing relative advantages to collapse". SAGE has the
  policy "sample a compact hint h (e.g., a plan or decomposition)" per prompt and generate the
  solution conditioned on (x,h); "the task reward R(x,τ) is unchanged; hints only increase
  within-group outcome diversity under finite sampling, preventing GRPO advantages from
  collapsing". "At test time, we set h=∅ and deploy the no-hint policy without any privileged
  information." Central finding: "sampling diverse self-hints serves as an adaptive curriculum
  that tracks the learner's bottlenecks more effectively than fixed hints from an initial policy
  or a stronger external model" — +2.0 Llama-3.2-3B-Instruct, +1.2 Qwen2.5-7B-Instruct, +1.3
  Qwen3-4B-Instruct across six benchmarks (abstract).
- **Applies to us?** **Direct twice over.** (a) Zero-variance repair: hint-conditioning
  manufactures within-group diversity in all-fail groups — a conditioning-variance repair beside
  prompt-population groups (FST/E-SPL) that costs no extra rollouts and touches no reward. (b)
  Hint-curation law for #E081: *diverse, refreshed* hints track bottlenecks better than fixed
  hints "from a stronger external model" — a caution against one static author-model hint per
  q≈0 family; compose hint variety per row. Qwen3-4B datapoint in-family; single-turn
  verifiable-reward domains; no-hint deployment mirrors our eval contract.

### Learning to Hint for Reinforcement Learning (HiLL) (arXiv:2604.00698, 2026)

- **Takeaway:** Hint-based RL recovers non-zero updates on hard prompts, but "existing hints are
  usually fixed rather than adapted to the current reasoner, and a hint that creates learning
  signal under the hinted input does not necessarily improve the no-hint policy used at test
  time". HiLL jointly trains a hinter and a reasoner: the hinter "generates hints online
  conditioned on the current reasoner's incorrect rollout, allowing hint generation to adapt to
  the reasoner's evolving errors". Introduces **hint reliance** — "how strongly correct hinted
  trajectories depend on the hint" — with a transferability result: "lower hint reliance implies
  stronger transfer from hinted success to no-hint success", used to define "a transfer-weighted
  reward for training the hinter" (abstract; no headline numbers in the abstract).
- **Applies to us?** **Direct — the no-hint-twin requirement gets its measurable quantity.** The
  ruling requires every hint row to ship a no-hint twin; HiLL says what to *measure* on that pair
  — hint reliance — and that low-reliance hints are the ones that transfer. Error-conditioned
  hint authoring (hints keyed to the current policy's actual failures) is A-RSI's refresh logic
  at hint level. Constraint note: HiLL trains a hinter policy; we substitute the author model
  writing hints from failed rollouts — the fixed-hint limitation it names is the same static-pool
  risk AutoScaffold and SAGE flag. Math-reasoning benchmarks; abstract-verified only.

### Don't Tell the Answer, Truly Guide the Reasoning During RL Rollouts (HINT / Affinity) (arXiv:2510.09388, 2025)

- **Takeaway:** Names "low training affinity" as the core failure of guidance-injected RL and
  introduces "Affinity, the first quantitative metric for monitoring the compatibility between
  external guidance and the model's intrinsic policy". Instead of revealing partial answers,
  HINT "supplies Meta-Hints, which act as abstract cognitive scaffolding to guide the model in
  articulating solutions independently", plus Affinity-Aware Policy Optimization (AAPO), "which
  dynamically modulates the learning objective based on the Affinity". Outperforms strong
  baselines "while exhibiting superior stability and robust generalization to out-of-distribution
  tasks" (abstract; Findings of ACL 2026; v3 2026-12-18).
- **Applies to us?** **Direct — the when-hints-stop-helping monitor.** Affinity is a drop-in
  dashboard metric for stage 8: guidance that destabilizes the policy should be modulated or
  retired by measurement, not left in place. The Meta-Hint rule — abstract scaffolding, never
  partial answers — independently converges with NuRL's "abstract and high-level" finding and
  EpiC's reflection-contrast precondition (distillation note): three sources now say hint *form*
  is abstract guidance, not solution content. Single-turn CoT reasoning; AAPO's objective
  modulation needs a trainer-side check (our GRPO has no reference-model KL).

### KnowRL: Boosting LLM Reasoning via Reinforcement Learning with Minimal-Sufficient Knowledge Guidance (arXiv:2604.12627, 2026)

- **Takeaway:** Hint-based RL "typically scale[s] guidance by adding more tokens, which introduce
  redundancy, inconsistency, and extra training overhead"; KnowRL "treats hint design as a
  minimal-sufficient guidance problem", decomposing guidance into "atomic knowledge points (KPs)"
  and using Constrained Subset Search "to construct compact, interaction-aware subsets".
  Identifies "a pruning interaction paradox — removing one KP may help while removing multiple
  such KPs can hurt". KnowRL-Nemotron-1.5B: "Without KP hints at inference ... 70.08 average
  accuracy, already surpassing Nemotron-1.5B by +9.63 points; with selected KPs, performance
  improves to 74.16" across eight 1.5B-scale benchmarks (abstract).
- **Applies to us?** **Partial — hint *content* design at small scale.** The ruling says "short
  hints"; KnowRL operationalizes short as minimal-sufficient: decompose the hint, search subsets,
  keep the smallest set that restores learning signal. The pruning paradox warns that hint-set
  tuning is non-monotone — leave-one-out ablations can mislead; subset-level evaluation is the
  valid instrument. No-hint inference already beats the base (+9.63), evidence that a
  hint-conditioned stage leaves eval-clean gains. 1.5B math reasoning; LoRA/multi-turn untested.

### Credit-Guided Scaffolding for Reinforcement Learning of LLM Reasoning (CGS) (arXiv:2612.30147, 2026)

- **Takeaway:** On "the hardest problems — those where the base policy rarely produces a correct
  rollout — few positive trajectories are sampled, on-policy updates have little successful
  behavior to amplify, and the student effectively stops improving". CGS: "during training we
  transiently expose the student to a portion of a stronger teacher's correct reasoning, and
  gradually withdraw that scaffolding so that the final stage of training is plain RL under the
  verifiable reward alone. The scaffolding restores a learning signal on problems where the
  verifiable reward by itself provides little, while the fading schedule ensures the converged
  policy is still trained against the verifiable objective." On a strict-difficulty MATH subset:
  15.37% test-hard accuracy — "+12.2 pp over outcome-only GRPO (3.17%), and +1.2 pp over SFT
  followed by outcome GRPO (14.21%)" (abstract; v1 2026-12-18).
- **Applies to us?** **Direct — the published fading schedule.** Stage 8's hint share need not be
  a constant 10-15%: schedule it to decay so late training is hint-free, making the converged
  policy one that was optimized against the bare verifiable reward — the no-hint eval contract
  trained-in, not just tested-in. The strict-difficulty subset is our q≈0 analogue. Mechanism
  caveat: whether "a portion of a stronger teacher's correct reasoning" enters prompt context or
  the loss is abstract-ambiguous — under the ruling only the prompt-side reading is legal, so
  verify in the full text before citing the mechanism. Math-only, single-turn, scale unstated.

### SKILL0: In-Context Agentic Reinforcement Learning for Skill Internalization (arXiv:2604.02268, 2026)

- **Takeaway:** A training-time scaffold curriculum for agents that "begins with full skill
  context and progressively withdraws it. ... A Dynamic Curriculum then evaluates each skill
  file's on-policy helpfulness, retaining only those from which the current policy still benefits
  within a linearly decaying budget, until the agent operates in a fully zero-shot setting."
  Scaffold-free gains over the standard RL baseline: "+9.7% for ALFWorld, +6.6% for Search-QA,
  and +10.1% for WebShop", at under 0.5k tokens per step (abstract).
- **Applies to us?** **Direct — per-item withdrawal with an on-policy benefit gate.** The
  when-hints-stop-helping rule operationalized: keep a hint only while the *current* policy still
  benefits from it, measured on-policy, under a decaying budget — the per-family version of CGS's
  global fade and the closest published analogue for retiring hint-pairs as a family's probe pass
  rate lifts. Skills are structured packages rather than short hints; the zero-shot end state
  matches our eval contract. ALFWorld/Search-QA/WebShop; scale and reward type unstated in the
  abstract.

### Guide, Then Let Go: Gap-Adaptive Teacher Scheduling for Sparse-Reward Agentic RL (GATS) (arXiv:2609.37898, 2026)

- **Takeaway:** Adds on-policy-distillation guidance to sparse-reward agent RL and finds "the
  benefit of this guidance depends on the performance gap between the teacher and the student" —
  helpful while the teacher "substantially outperforms" the student, but "as the gap narrows and
  eventually reverses, however, continued distillation becomes less beneficial and may hinder
  further improvement". GATS weights the OPD term by the teacher-student gap, "gradually
  reduc[ing] teacher guidance as the student approaches the teacher's reference performance and
  withdraw[ing] it once that reference is reached" — which "enables GATS to leverage task-trained
  teachers smaller than the student". +4.37-11.87% over reward-only GRPO across ALFWorld/WebShop/
  ScienceWorld under matched student rollout budgets, three Qwen2.5 teacher-student pairs
  (abstract).
- **Applies to us?** **Partial — the gap law, not the mechanism.** Token-level OPD guidance is
  excluded under FULLY-RL, but the scheduling law transfers: guidance pays while the
  guidance-source outperforms the student on the family and *hinders* once the gap closes — so
  the hint arm needs a pre-registered retirement trigger (family pass rate vs a reference), not
  only a fade. The smaller-than-student teacher corollary suggests our own earlier checkpoints
  could author hints once a family lifts (a self-practice direction). Binary success rewards;
  distillation-based method.

### On-Policy Distillation with Curriculum Turn-level Guidance for Multi-turn Agents (Guided-OPD) (arXiv:2606.15912, 2026)

- **Takeaway:** OPD for multi-turn agents fails because "small student errors compound across
  turns and push the trajectory out of the teacher's familiar state distribution, so the
  teacher's supervision becomes least reliable precisely where the student needs it most".
  Guided-OPD "mixes teacher- and student-generated turns within each rollout and schedules the
  teacher's intervention probability along a curriculum that decays to zero", so "strong guidance
  keeps early trajectories close to the teacher distribution and is then gradually withdrawn to
  recover the purely on-policy regime used at inference". Distilling Qwen3 students from a
  Qwen3-30B-A3B teacher: "average relative gains of 21.1% in Score and 25.5% in Success Rate over
  vanilla OPD, with larger gains on smaller students" on ALFWorld/ScienceWorld/WebShop (abstract).
- **Applies to us?** **Excluded as a whole (teacher tokens as actions), two transferable
  designs.** (a) Per-turn decaying intervention — the finest-grained withdrawal schedule
  published, relevant if hint placement ever becomes per-decision. (b) The compounding-drift
  warning: hint-conditioned early turns can push later turns somewhere the hint-free eval
  distribution never visits — a reason our hints are short task-level instructions, not
  step-by-step guidance. Cross-register conceptually with the OPD family in the distillation
  note.

### ACLArena: Agent Continual Learning in Multi-stage Post-training (arXiv:2609.23989, 2026)

- **Takeaway:** Framework for studying agent continual learning across sequential capability
  stages: builds "a sequential training pipeline" and conducts "an in-depth analysis that
  explains the mechanisms of forgetting and generalization from two complementary perspectives,
  the model level and the token level"; "systematically compare[s] multi-teacher on-policy
  distillation, self-distilled fine-tuning, and model merging" for recovering prior capabilities
  while preserving new ones; proposes "a new ACL recipe that combines offline replay over
  high-quality trajectories with a routed network of multiple LoRA experts each specialized via
  RL" (abstract; under review; four reasoning and agentic tasks, in- and out-of-domain).
- **Applies to us?** **Direct for the staged-vs-joint open — the closest agent-scale multi-stage
  analysis.** First mechanistic (model + token level) account of what sequential agent stages
  forget and why, at a LoRA-relevant scale class, with a repair menu that includes routed LoRA
  experts — the stage-8+ design fork if single-adapter continuation keeps hitting the zero-sum.
  Constraint split: offline trajectory replay waits on the self-trace-replay ruling and the OPD
  arms are excluded; the forgetting analysis and routed-expert recipe are ingestible now. Not a
  clean staged-vs-single ablation at ≤8B multi-turn partial credit — the restart-control arm
  stays ours.

### Manifold Bandits: Bayesian Curriculum Learning over the Latent Geometry of Large Language Models (BMC) (arXiv:2606.19750, 2026)

- **Takeaway:** Reframes problem sampling "as a manifold-structured bandit problem with
  endogenous non-stationarity: problems are related through the model's latent representation
  space, and sampling decisions can steer how learning signals evolve across that space". BMC
  "organizes problems into a hierarchical task tree and applies Bayesian learning to guide
  sampling". Empirical core: "different sampling strategies induce non-trivial tradeoffs between
  productivity (learning signal), diversity (coverage of the task manifold), and utility
  (evaluation relevance)", and "prioritizing difficulty alone is insufficient for strong
  downstream performance" (abstract; no headline numbers).
- **Applies to us?** **Partial — the seventh cadence estimator, and the first with diversity
  inside the selection objective.** The productivity/diversity/utility triangle is the
  selection-side statement of our breadth-vs-conversion coupling: banding purely on
  informativeness (difficulty) is the documented loser, and coverage of the task manifold
  (construct-family coverage) must be a named term in the sampler. The hierarchical task tree
  maps onto our family × band structure. Single-turn reasoning; the partial-credit multi-turn
  build stays ours.

### Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of LLMs (arXiv:2612.08005, 2026)

- **Takeaway:** On RLOO with Countdown arithmetic: "adaptively increasing curriculum complexity
  based on training accuracy" plus "difficulty-conditioned entropy regularization [that]
  encourages more exploration for difficult examples while avoids unnecessary exploration noise
  for easier ones" reaches "up to 44.7% and 51.2% pass@1 on medium and hard difficulty questions
  respectively", beating flat-entropy baselines "while preserving performance at pass@16
  knowledge ceiling" — flat entropy "can either help with reliability or knowledge ceiling",
  the combined method does both. Also reports "smoother training dynamics and better
  generalization ... especially with an extended intermediate difficulty stage" (abstract;
  single-author).
- **Applies to us?** **Partial — the per-band entropy dial.** First paper to condition entropy
  regularization on difficulty band — the config-level knob linking our banding to the
  entropy-decay pain point (more exploration on the hard band, less noise on the mastered band),
  with pass@k-ceiling preservation as the breadth-protection readout. The extended-intermediate-
  stage finding calibrates our ~50%-band emphasis. Single-author, Countdown-only, RLOO, scale
  unstated — a design hypothesis, not a recipe.

### TRUSTEE: Tool Learning with Environments Fully Simulated by a Free 8B LM (arXiv:2604.17739, 2026)

- **Takeaway:** NeurIPS 2026 (main track, v5 2026-12-22). Tool-calling RL in environments fully
  simulated by a free Qwen3-8B (task generation, user simulation, tool simulation, trajectory
  evaluation), trained with GRPO on Qwen3-4B/8B/8B-Base, "paired with an adaptive curriculum
  learning mechanism that controls task difficulty dynamically" (abstract). *Full text:* difficulty
  is an authoring-time dial (range 1-100) steering six generation dimensions — number of tools,
  expected calls, interaction turns, system-prompt specificity (four levels, from hands-on
  instructions down to "You are a helpful assistant."), user persona × query ambiguity, and
  verifier-criteria strictness (five levels: meeting user intent → using expected tools correctly
  → no hallucination → no redundant trials → efficiency); it moves ±δ=3 per iteration on the
  batch-average reward (η_low=0.0, η_high=0.5), with a soft-curriculum ε=0.5 that samples
  dimensions randomly within the current difficulty to preserve task diversity. Rewards are
  ternary {−1, 0, 1} from the simulated verifier.
- **Applies to us?** **Partial — the curriculum mechanics; the environment-simulation half is
  synthetic-data-note material.** Three transferable designs: (a) difficulty as an *authoring-time*
  parameter rather than a filter over a fixed pool — our stage-boundary refresh could steer the
  task generator's own dimensions instead of only re-banding; (b) system-prompt specificity as a
  graded scaffold dimension whose hardest level is the bare general prompt — a prompt-side fade
  trained *toward* our eval contract; (c) efficiency/restraint criteria ("no redundant trials",
  "efficiency") enter only at later difficulty stages — restraint pressure staged after
  competence, the curriculum-side answer to composing efficiency penalties with new-signal mixes.
  The per-iteration batch-reward trigger is an online, training-log-only controller beside A-RSI.
  Caveats: the verifier is LLM-simulated (a hacking surface our programmatic assertions avoid),
  stateless REST tools dominate (BFCL Multi-Turn 7.88 default, 1.00 stateful, at Qwen3-8B-Base),
  full-parameter, no partial credit.

### ResearchTree: Measuring the Research Horizon of Language Models (Curriculum RL) (arXiv:2612.39702, 2026)

- **Takeaway:** Turns research papers into trees of self-contained problems (main result at the
  root, atomic steps with reference solutions at the leaves) and proposes Curriculum RL, which
  "trains a model bottom-up through the trees, from atomic steps to larger composite problems"
  (abstract). *Full text:* Qwen3.5-9B with LoRA + GRPO (CISPO loss), single-turn tool-free,
  rubric rewards from a local judge with a length penalty; problems grouped by tree *height*.
  Curriculum RL (atomic steps 176 updates, then heights 1/2/3 at 40/24/16) vs Batch RL drawing
  all heights every update in proportion (~72/16/8/4%) at matched data, budget, and seed, with
  the comparison fixed in advance: Curriculum RL ends +0.046 [0.037, 0.056] ahead on held-out
  heights 1-3 pooled under the reward judge (higher on 217/284 problems, 20/22 papers);
  +0.100 vs +0.054 over the base; under an independent judge the lead halves (+0.021
  [0.014, 0.030]). Batch RL "stops improving after about 160 updates" and ends level with
  Curriculum RL's atomic-stage-only checkpoint; the authors "trace the gap to batch-wide reward
  normalization and to updates spent on atomic steps that are already learned." Training on
  atomic steps alone transfers upward (+0.076/+0.058/+0.035 on heights 1-3), surviving
  length/format controls, and gains appear on outside benchmarks (PRL-Bench +5.5; answer-checked
  pools +0.1 to +2.9).
- **Applies to us?** **Direct for two standing gaps.** (a) The first clean staged-vs-mixed-batch
  ablation at our configuration class (LoRA + GRPO + Qwen3.5) with a pre-registered readout:
  mixed batches let already-learned easy rows eat updates while batch-wide normalization
  down-weights the hard ones — the Matthew-effect diagnosis with its causal test attached, and
  the mechanism our stage boundaries exist to exploit. (b) Height (decomposition depth) is a
  difficulty axis that needs no pass-rate estimates, and atomic-step-first training transfers
  upward into composites — published support for stepping-stone ordering. Caveats: single-turn
  tool-free, LLM-judge rubric rewards (lead halves under the independent judge — grader coupling),
  one seed per method, and a resume bug discarded 16 of Curriculum RL's planned updates (against
  it); not multi-turn partial credit.

### Placing Puzzle Pieces Where They Matter: Question Augmentation for RL (PieceHint) (arXiv:2604.15830, 2026)

- **Takeaway:** Names the hint-*dosage* failure mode: "uniform hint provision may introduce
  redundant information while missing critical reasoning bottlenecks, and excessive hints can
  reduce reasoning diversity, causing pass@k degradation" (abstract). PieceHint scores
  ground-truth reasoning steps for importance (novelty/difficulty/impact), allocates hint counts
  by the training model's own measured pass rate (hard rows up to 3 pieces, medium rows half,
  easy rows zero — "preserving exploration"), and withdraws hints progressively: every
  N_check=2 samples of a problem, remove the least-valuable piece first, keeping critical
  bottlenecks longest; evaluation runs hint-free. Nemotron-1.5B reaches 62.6 avg across six math
  benchmarks (fixed hints 60.8, positional-prefix StepHint 58.8, base 55.5) "while preserving
  pass@k diversity across all k values"; in the case study the single critical-bottleneck step
  alone lifts pass@16 to 28.1% where the three routine prefix steps together give 6.2%.
- **Applies to us?** **Partial — the overshoot design rule for the hint arm, not the hint form.**
  PieceHint's hints are solution content (excluded under our fact-not-answer gate; its scoring
  model is GPT-4). The transferable pieces: dosage keyed to measured difficulty (extends our
  probe-confirmed q≈0 gating with the zero-hints-for-easy-rows rule that protects exploration),
  per-row withdrawal on a sampling counter removing least-valuable content first (a schedule
  beside SKILL0's benefit gate and CGS's global fade), and pass@k as the hint-arm diversity
  readout — the published instrument for reading hint-driven diversity loss beside our R3 gate.
  Single-turn math, binary rewards, 1.5B-7B full parameter, GRPO.

### MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay (arXiv:2612.30181, 2026)

- **Takeaway:** Studies RL-trained LLM memory builders (compressing multi-session dialogues into
  external memory), where existing rewards "leave retention under-supervised" — later memory
  maintenance "can therefore render previously answerable questions unanswerable without these
  rewards noticing", a failure mode formalized as *silent forgetting* and measured with "a
  longitudinal protocol separating never-acquired, stably retained, and silently forgotten
  outcomes, plus the normalized Memory Retention Length (nMRL)". MemRetain "replays historical
  questions against the current memory as a retention reward"; uniform replay already reduces
  forgetting, yet a training-side diagnosis shows "it squanders most of its budget: ∼75% of
  replay groups score identically across rollouts and carry no retention signal", so
  Variance-Prioritized Replay "allocates the budget to questions whose cross-rollout answer
  variance predicts informative GRPO gradients". On LoCoMo, LongMemEval, and PerLTQA it reduces
  the silent-forgetting rate "by 1.69, 1.33, and 0.61 points over the MemBuilder baseline (RL
  without replay)" while improving end-of-dialogue accuracy and nMRL on all three (abstract).
- **Applies to us?** **Direct — the first published allocation rule for a scheduled retention
  dose.** A uniform mastered-set dose would hit exactly the waste MemRetain quantifies (∼75%
  identical-score replay groups ≈ our 0.21-0.34 zero-advantage share): dose rows should be
  selected by cross-rollout variance, not sampled uniformly — the group-informativeness logic
  of our banding filters applied to the *retention* channel, i.e. the dose-allocation half of
  the stage-9 scheduled-dose design. Its never-acquired / stably-retained / silently-forgotten
  split is the longitudinal form of the 1→0/0→1 transition counting already registered
  (arXiv:2510.17776). Caveats: dialogue-memory construction, not staged tool-agent curricula;
  answerability there is binary, so the partial-credit dose analogue is our build.

### Prioritized Replay for RL Post-training (arXiv:2601.02648, 2026)

- **Takeaway:** Problem-level prioritization for GRPO post-training with priority ω = p(1−p) —
  the mean squared group advantage — "derived from empirical success statistics", so the
  schedule "naturally focuses training on problems that are neither consistently solved nor
  consistently failed, while deprioritizing those that contribute little gradient information",
  requiring "no predefined difficulty tiers, auxiliary predictors, or external labels";
  deployment adds "heap-based prioritized sampling and periodic retesting of solved and
  unsolved problems to mitigate starvation and forgetting" (abstract). *Full text (v1 HTML):*
  solved and currently-unsolvable problems leave the heap into separate pools retested every 10
  steps (one solved, three unsolved) via min-heaps keyed by most-recent-test timestamp
  (round-robin, oldest first); a still-solved retest applies no gradient update, a regressed one
  re-enters the heap with positive priority; tolerance bands (p ≥ 1−ε) absorb estimation noise;
  12.5% of batches are sampled uniformly for exploration. Proof-of-concept at Qwen2.5-7B GRPO on
  a stratified 1,000-problem GURU subset: the prioritized sampler "almost always outperforms
  uniform sampling" on MATH-500 and AIME 2024 pass@1/pass@4 within 250 steps; beyond that,
  performance "began to fluctuate and appeared to plateau"; prioritization amplifies gradient
  magnitude, so "learning rates tuned for standard GRPO may become overly aggressive".
- **Applies to us?** **Partial — deployment-grade mechanics for scheduled retention doses and
  the stuck-task carve-out.** The solved-pool retest is a published retention dose: scheduled,
  round-robin, and conditional — no gradient while the retested row stays solved, so the dose's
  rollout bill converts to signal only where regression appears — and the symmetric unsolved-pool
  retest is the never-pass starvation guard at a published cadence (the operational form of the
  fixed-share carve-out already derived). The ω = p(1−p) identity (E[A²] = p(1−p)) is the
  binary-reward special case of variance banding. Caveats: single-author proof-of-concept, one
  seed, binary math rewards at 7B full-parameter, self-reported late-stage instability, and the
  score's symmetry around p = 1/2 (p = 0.25 ranks with p = 0.75) has no partial-credit analogue,
  where mean and variance decouple.

### Feedback Is Not a Free Lunch: The Exploration Cost of Auxiliary Information in Agentic Algorithm Discovery (arXiv:2612.36306, 2026)

- **Takeaway:** Adds truthful diagnostics beyond a score ("auxiliary feedback") to LLM
  program-discovery agents under matched budgets: across 15 algorithmic and engineering
  tasks, "adding auxiliary feedback improves the best-found score on some tasks but lowers it
  on others" (five higher, eight lower, two unchanged). On a data-center control task, "for
  each of five models, the best run with sustained auxiliary feedback earns a lower score and
  tries fewer new ways of using information to choose control actions than the best run
  without the extra feedback" — best-run exploration breadth Q falls (e.g. 110 → 42) as
  feedback-aligned refinement rises (refinement share vs breadth ρ = −0.82 across auxiliary
  runs; −0.50 controlling for model). A controlled auxiliary-guided Bayesian-optimization
  analog isolates the dose law: the same truthful signal "improves search under moderate
  guidance" (+0.089 [0.038, 0.140]) "but can lead search to miss a better region under strong
  guidance" (−0.080 [−0.135, −0.026]; better basin discovered 0/41 vs 36/41), and
  interrupting strong guidance with the history retained restores exploration (0.895 → 1.017;
  basin 36/41). Fixed-history agentic continuations: "removing auxiliary diagnostics can
  improve subsequent discovery relative to retaining them" — higher best-found score on 7 of
  8 tasks (abstract + full text).
- **Applies to us?** **Direct as a mechanism-level warning for auxiliary-signal dosage — no
  current-stage change.** Hints were retired from stage 9 locally as a prompt-crutch
  (hinted-twin reliance), and the stage-9 retention doses are plain probe-routed rows with no
  auxiliary signals, so this prices *future* auxiliary-signal designs, not the running build.
  It names a second, distinct cost beside our local hint failure: ours was a transfer failure
  (hint-conditioned success never carried to hint-free prompts); this one is exploration
  narrowing that bites even when the feedback is truthful and non-crutch. Three upgrades to
  the registered cluster: (a) PieceHint's pass@k diversity loss was prompt-side solution
  content in single-turn math — this extends the exploration-cost evidence to evaluator-side
  diagnostics in agentic search, matched across five models; (b) the moderate-vs-strong
  dose-response is the dosage law the withdrawal schedules implement (CGS global fade, SKILL0
  per-item benefit gates, GATS gap-adaptive retirement), with the interruption result as
  controlled proof that removal-with-history recovers exploration; (c) its Q metric (distinct
  new action-information dependencies explored beyond the seed) is a published inference-time
  analog of the reads-breadth side of the R3 gate — any future arm attaching diagnostics or
  feedback to flip-style reversal rows to speed re-learning should pre-register a breadth
  guard, since sustained signals suppress exactly the alternative-seeking R3 protects.
  Caveats: program-writing discovery agents (no tools, no partial credit), inference-time
  search behavior rather than RL training, five frontier models, none at 4B/LoRA — the
  transfer to GRPO training-data design is inference, not replication. (Compact-registered
  in the tools note's 2026-12-26 night pass; promoted to a full entry here.)

### SDO: Structure-Aware Data Organization for Efficient LLM Post-Training (arXiv:2607.27273, 2026)

- **Takeaway:** Treats data organization as a training-time feedback loop rather than static
  preprocessing: fixed grouping "construct[s] fixed partitions before training and cannot adapt
  to the evolving sample exposure during optimization. As a result, all samples receive similar
  exposure despite their different optimization needs, leading to redundant updates for some
  samples while leaving others under-optimized." SDO "operates epoch by epoch on frozen external
  embeddings": within each epoch, "locality-aware batching forms coherent mini-batches via KNN
  neighborhood traversal"; across epochs, "exposure-balanced scheduling records per-sample
  participation and reduces the sampling probability of over-exposed samples to preserve
  long-term coverage." "Across SFT, DPO, and GRPO, SDO accelerates convergence, with the largest
  gains observed in the early-to-mid phase, producing more coherent gradients and more balanced
  accuracy across question types without permanently excluding training samples" (abstract; the
  abstract carries no headline numbers).
- **Applies to us?** **Direct — the nearest published form of epoch-exposure control, found by
  searching for the stage-9 collapse's design failure.** The retention arm's late-phase collapse
  (mid-stage +1.1 n.s. → −5.2 at the endpoint, training-side reward silent, with the small flip9
  families at ~8.7/~16 epochs over the last 78 steps as the mechanism hypothesis) is SDO's
  diagnosis at family scale: uniform exposure "despite ... different optimization needs" buying
  "redundant updates" that end in a policy-level regression. The transferable mechanism is the
  participation ledger — record per-row (per-family) sampling counts across the stage and
  down-weight over-exposed rows — a bookkeeping change to our mix assembly that needs no
  embeddings (construct-family labels already do the grouping), and "more balanced accuracy
  across question types" is the published form of the family-balance readout our
  per-assertion-type reads already provide. Boundaries that keep the stage-10 design ours: SDO
  is per-sample, not per-family — nothing keys an exposure budget to family size; it is an
  efficiency method (convergence acceleration, gains "early-to-mid phase"), not a
  late-phase-collapse guard; down-weighting is not rotation or removal; and the abstract states
  no numbers, scale, or benchmarks. Family-size-keyed exposure caps, late-phase data rotation,
  and tail-of-stage replay-share scheduling remain unpublished (dated nulls below).

### Gradient Eligibility Is Not Learning Utility: Hidden Curricula in Vision-Language RL (arXiv:2612.09666, 2026)

- **Takeaway:** Formalizes how zero-variance handling silently reallocates training exposure.
  In GRPO with binary rewards, "only mixed groups containing both correct and incorrect
  responses provide a relative correctness signal", and dynamic sampling keeps them — so
  "queries that keep producing mixed groups accumulate more updates, creating a hidden
  curriculum that can shift the task mixture used for updates even when the nominal data
  mixture stays fixed". Predicts this persistence before RL via *response demand* — "the
  median thinking-token length from a fixed probe VLM" — which "predicts persistence beyond
  the target model's initial success rate". Persistence is not value: in matched three-seed
  interventions on Qwen3-VL-2B-Thinking, high-demand pools "consume 1.68-2.12 times as many
  generated tokens as low-demand pools at the same update budget", yet low-demand training
  "yields 2.17 percentage points greater held-out pass@1 gains". The repair makes allocation
  an explicit choice: "a lightweight inverse-acceptance controller that adjusts sampling
  using past acceptance rates, without changing the filter", reducing "deviation from a
  chosen target allocation by 55-62% across three seeds at comparable generation cost"; the
  demand-persistence pattern reproduces across Qwen and MiMo-VL families at 2B-7B (abstract;
  extended version of papers accepted to the VLM4RWD and Pre to Post workshops at NeurIPS
  2026).
- **Applies to us?** **Direct for the exposure gap — the second published allocation
  mechanism, and controlled evidence that maldistribution is net-harmful, not merely
  inefficient.** SDO (entry above) balances exposure under the sampler; this shows the
  *filter* is also an exposure lever: any acceptance-rate filter — dynamic sampling, or the
  pre-registered binary-pass-keyed zero-advantage filter (arXiv:2609.13866,
  agentic-rl-methods note) — concentrates updates on persistent rows at fixed nominal mix.
  Two consequences for the stage-10 ledger: count *update* shares (post-filter), not nominal
  sampling shares, or the ledger misreads where training actually went; and the
  low-demand-beats-high-demand result is published single-turn support for the stage-9
  collapse read (small flip9 families at ~8.7/~16 epochs) — over-exposure shows up as a
  capability regression, not just wasted compute. The inverse-acceptance controller is the
  cheapest published guard: a per-row acceptance ledger steering sampling back toward the
  target mix, no filter change, no extra rollouts at comparable generation cost; response
  demand is the free pre-RL forecast of which rows will eat the budget (its probe is
  thinking-token length; our analog is a rollout-length probe). Boundaries that keep the
  design ours: per-query, not per-family; binary rewards, single-turn thinking tasks, 2B-7B
  VLMs; no family-size keying, no late-phase rotation, no tail-of-stage dose scheduling
  (dated nulls below).

### Replay, Don't Resample: Off-Policy Consolidation of Long-Horizon RL Experts (MRPD) (arXiv:2611.24059, 2026)

- **Takeaway:** Consolidating per-domain RL experts is normally redone with multi-teacher
  on-policy distillation; MRPD instead replays the experts' own training logs through the
  student "in the experts' order": "at each step, the policy gradient is recomputed on these
  scored trajectories", with the final experts' distributions distilled at the logged
  prefixes. "Following the experts' own trajectory reduces the training-inference mismatch
  and keeps the student within the clip range, so the replay is off-policy in origin but
  quasi-on-policy throughout consolidation"; it "samples nothing and calls no environment or
  reward model", costs "about a seventh of the compute used to train them", and beats both
  online RL baselines and MOPD on three long-horizon agentic domains. Decomposition: "the
  replayed trajectories carry most of the gain", and "both the policy gradient and the
  distillation term add to it"; "the order of the logs matters more than their amount or
  rewards, suggesting that expert training logs are a curriculum, not a data mixture"
  (abstract).
- **Applies to us?** **Direct — the published basis of the running replay arm (#E089/exp091,
  registered there as "MRPD PG-only own-trajectory replay").** Three design confirmations:
  replaying stored own-policy rollouts with recomputed policy gradients stays quasi-on-policy
  under a PPO clip (our clip on stored-vs-current logprob ratios); log *order* dominates
  amount and rewards — published support for the chronological, never-shuffled, one-pass
  choice; and the trainer-only cost profile (no generation, no reward model) is the
  rollout-free property the arm's smoke read already showed. One boundary to pre-register
  against: MRPD's decomposition says the PG channel carries most but not all of its gain —
  its distillation term adds too — and that term is constraint-banned for us (teacher
  targets), so the PG-only variant may under-capture. Setting differs: multi-expert
  consolidation into a student, not a single-policy retention dose over a peak window;
  scale and parameterization unstated in the abstract.

### DyJR: Preserving Diversity in Reinforcement Learning with Verifiable Rewards via Dynamic Jensen-Shannon Replay (arXiv:2603.16157, 2026)

- **Takeaway:** Experience replay for GRPO "reus[es] accurate samples for direct policy
  updates, but this can incur additional storage costs and concentrate the policy on a
  narrow set of solutions". DyJR argues "historical data should prioritize sustaining local
  policy plasticity rather than simply reinforcing accuracy" — "a persistent ability to
  remain backtrackable and switchable with respect to recent successful trajectories" — and
  "replaces direct replay policy-gradient updates with a regularization signal that
  discourages premature over-commitment to a single Rank-1 trajectory", over a "Time-
  Sensitive Dynamic Buffer" that "us[es] FIFO and adaptive sizing to retain only temporally
  proximal samples, synchronizing with model evolution". It "improves over GRPO as well as
  baselines such as RLEP and Ex-GRPO, while maintaining training efficiency comparable to
  the original GRPO" on math, Text-to-SQL, and coding; "Rank-k token probability evolution
  and semantic-mode analyses show reduced concentration and greater retention of
  alternative continuations", with "matched admission-objective comparisons and repeated
  runs" (abstract; NeurIPS 2026).
- **Applies to us?** **Direct as the published caution for the exp091 mechanism — direct
  replay PG updates concentrate the policy.** The failure mode it names is what the arm's
  pre-registered guards watch: the per-window clip-frac stop-draw and the mastered-sample
  canary are concentration detectors, and the peak-window-only bank is its
  temporally-proximal-buffer rule in miniature. Its alternative shape — replay as
  regularization against a dynamic reference rather than as gradient — is the named
  fallback if the guards fire; the constraint cost is that a reference distribution reopens
  the KL-side design our trainer currently avoids. Boundary: sustained replay beside live
  training, not a one-pass retention dose; single-turn math/SQL/code domains; scale
  unstated in the abstract.

### EliteReplay: Preserving Diverse Solutions in RL Post-Training via Quality-Diversity Search (arXiv:2610.22290, 2026)

- **Takeaway:** RL post-training "can narrow the set of solutions the model can produce";
  EliteReplay pairs GRPO with an "elite" archive built by quality-diversity search:
  "before training, we use the frozen base model to collect solutions that span distinct
  approaches; during training, GRPO is combined with a replay loss on this archive",
  yielding "a post-trained model that improves accuracy while preserving more of the base
  model's solution diversity". On multiple text-to-SQL tasks it "achieves a higher pass@128
  than all baselines, producing up to 77% more distinct correct strategies than the
  strongest baselines", "outperforming existing methods in strategy retention", and "covers
  both interpretations nearly twice as often as the strongest baseline" on ambiguous
  questions (abstract).
- **Applies to us?** **Partial — the breadth-keyed member of the retention-dose cluster,
  and a published strategy-retention readout.** The registered doses key on correctness
  (MemRetain's variance-prioritized replay; Prioritized Replay's solved-row retests); this
  one keys the dose on breadth — the archive preserves *distinct correct strategies*
  (pass@128, strategy retention, ambiguous-question coverage), the published target nearest
  our R3 reads gate. Constraint split: the archive is frozen-base-model solutions consumed
  by a replay loss — base-lineage and self-generated at the source, but supervised on
  stored outputs, so it sits in the same gray zone as SIRI/RESCUE's own-trajectory channels
  (ruling pending) and the loss shape is excluded as-is under FULLY-RL; the metric and the
  QD archive construction (distinct-approach coverage before training) are ingestible.
  Single-turn text-to-SQL; scale unstated in the abstract.

### The Arithmetic of LLM Post-Training: Merging and Distillation on a Moving Recipient (arXiv:2612.17722, 2026)

- **Takeaway:** Asks "how an update learned along one trajectory composes with a model advancing
  along another": a fixed RLVR or OPD update from one source lineage is transferred "via merging
  or distillation, onto successive checkpoints of a peer lineage differing only in random seed"
  (Qwen3 0.6B-8B). "Transferred updates stay portable across lineages and preserve their
  teacher's problem-level signature across both gained and lost problems", but direct addition
  "depends sharply on recipient progress" — "the same RLVR or OPD update improves early
  checkpoints while degrading mature ones". The headline law: "Once direct addition turns
  harmful, weight averaging overtakes same-size peer distillation and matches or exceeds TIES
  merging", because "as the recipient matures, teacher-only opportunity shrinks while
  recipient-only capability grows, and peer distillation forfeits items that weight averaging
  preserves" — post-training updates "act as state-dependent operators whose utility depends
  jointly on the transferred update and the recipient's current capabilities" (abstract;
  preprint 2026-12-10).
- **Applies to us?** **Direct for the exp091-vs-blend-B consolidation ruling — the published
  mechanism boundary on the fork the local read opened.** The local parents are mature
  late-stage checkpoints (the s780s), exactly the regime where averaging preserves
  recipient-only items that distillation-shaped consolidation forfeits — and MRPD's
  distillation term (constraint-banned here) is that channel family, so the local
  "MRPD-by-replay loses to MRPD-by-averaging" read now has a mechanism hypothesis behind it.
  It also prices future sibling designs: transferred updates stay portable across seed-peer
  lineages, so composing sibling arms was legal by construction. Boundaries: it composes a
  delta onto a moving recipient (the local blends average two full sibling checkpoints — its
  merging arm, not its direct-addition arm), its peers differ only by seed rather than data
  mix, there is no replay arm — the averaging-vs-replay A/B stays locally decided — and
  domains/reward types are unstated in the abstract; cross-register with the averaging
  cluster in [lora-peft-for-rl.md](lora-peft-for-rl.md) (merge-vs-joint, NExt, PoEM).

### Goedel-Prover-V2: Scaling Formal Theorem Proving with Scaffolded Data Synthesis and Self-Correction (arXiv:2508.03613, 2025)

- **Takeaway:** A staged theorem-proving recipe — "scaffolded data synthesis: We generate
  synthetic tasks of increasing difficulty to train the model to master increasingly complex
  theorems" — built "on the standard expert iteration and reinforcement learning pipeline",
  with averaging as the third named ingredient: "Model averaging: We merge model checkpoints
  to mitigate the decrease in model output diversity in later stages of training".
  Goedel-Prover-V2-8B "reaches 84.6% pass@32 on MiniF2F and outperforms DeepSeek-Prover-V2-671B
  under the same metric, despite being 80X smaller" (abstract; models, code, and data released).
- **Applies to us?** **Partial — the first registered recipe-level instance of checkpoint
  averaging deployed as a late-stage breadth-retention repair inside a staged RL curriculum.**
  Late-stage diversity decay is countered by averaging own checkpoints rather than by a replay
  or retention dose — the recipe-side mirror of the local fork where blend B cleared the
  family-blend base bar while the exp091 replay dose read flat — and its pass@32/pass@184
  readouts are the coverage-style metrics the diversity argument implies. Caveats: the
  averaging contribution is unquantified in the abstract (checkpoint count, stage placement,
  and the averaging-vs-no-averaging delta need the full text); the expert-iteration stages are
  constraint-gray under FULLY-RL (own-trajectory supervised rounds), so the scaffolded-difficulty
  curriculum and averaging mechanics are the ingestible pieces; 8B/32B full-parameter, binary
  Lean verification, single-turn — not partial credit at LoRA scale.

### Isothermal Policy Gradients: Eliminating Cross-Task Mode-Sharpening Collapse in Continual LLM Self-Improvement (L-IPG) (arXiv:2612.34288, 2026)

- **Takeaway:** Diagnoses sequential-RLVR forgetting and exploration loss as *cross-task
  entropy spillover*: across four models from the Qwen2.5 and Llama-3.2 families (1.5B to
  7B), "fixed-prefix token-level entropy gradients align across arithmetic search,
  grade-school math, science question answering and Python coding" — mean cross-domain
  cosine similarity is "1.05 to 2.63 times higher in late transformer layers than in early
  layers and reaches 0.668 in the final RMSNorm of Qwen2.5-1.5B" — related to radial logit
  scaling and formalized as "a first-order cross-task entropy spillover law". L-IPG
  "projects the policy gradient within each layer onto the subspace orthogonal to the
  entropy gradient"; under a raw gradient step "the projection preserves conditional
  entropy to first order while retaining a descent direction whenever the projected
  gradient is nonzero", and it "requires neither replay data nor a reference policy".
  Training Countdown-3 → GSM8K → ARC-Challenge in sequence (MBPP as an unseen coding
  probe), final mean Pass@1 across the three training tasks improves "by 9.44 percentage
  points on Qwen2.5-1.5B (95% CI [7.19, 11.75]), 9.77 on Qwen2.5-3B [7.03, 12.50] and 5.24
  on Llama-3.2-3B [3.29, 7.26]" over GRPO, with gains over KL-regularized GRPO of "6.09 to
  8.46 percentage points"; intervals use "a paired bootstrap over evaluation prompts with
  one training seed per configuration" (abstract; routed lead from the architectures pass,
  which registers it as the second published RL-side orthogonal projection in
  [lora-peft-for-rl.md](lora-peft-for-rl.md)).
- **Applies to us?** **Direct for the retention menu — its first optimizer-side member:
  neither replay, nor a retention term, nor checkpoint averaging.** The spillover law is a
  mechanism-level account of the stage-7 zero-sum: one construct family's updates sharpen
  modes on the others because the *entropy* gradients — not the reward gradients — align
  across tasks, with alignment concentrating in late layers (our adapter coverage spans
  attention/MLP/GatedDeltaNet across depth, so the per-layer form is the natural
  transplant; the LoRA-rank projection of the adapter update onto the entropy-orthogonal
  subspace is our build, untested anywhere). Constraint-clean by construction — no replay
  data, no reference policy, the two channels our trainer already avoids — and it beats
  KL-regularized GRPO (6.09-8.46), pricing the retention-term family (CPO/CoKL) it would
  replace. Boundaries: single-turn binary-verifier tasks, parameterization unstated in the
  abstract, one training seed per configuration, no multi-turn/partial-credit evidence. For
  the authorized orthogonal-subspace specialist program, its protected direction is the
  *entropy* gradient, not a champion's used directions — the champion-complement
  composition stays locally novel (the loop-question verdict in lora-peft-for-rl.md
  stands).

### Beyond Chance: Measuring and Reducing Within-Task Forgetting in RLVR (AGN) (arXiv:2612.11064, 2026)

- **Takeaway:** A measurement that "counts this within-task forgetting, while accounting
  for the sampling error of prompt completions". Under Dr. GRPO at the default verl
  learning rate it "detects no forgetting while validation accuracy makes the first 90% of
  its gain, and most of the forgetting builds up after accuracy has plateaued"; a KL
  penalty "holding the policy close to its plateau weights reduces forgetting but reduces
  further learning just as much". Decomposing each optimizer step into expected update and
  update noise (freezing Adam's second moment and varying the two independently) shows
  "forgetting grows in proportion to the update-noise variance". The fixed-compute repair,
  Adaptive Group Number (AGN), "moves answers from prompts that carry no gradient to
  prompts that still carry learning signal to reduce the update noise, and estimates the
  change in Adam's second moment to prevent Adam's renormalization from scaling the update
  noise back up"; at three times the default learning rate it "removes two thirds of the
  forgetting on Qwen3-0.6B and achieves 2.4 points higher accuracy on the validation set
  under Dr. GRPO", and "also forgets less on Qwen3-1.7B and Llama-3.2-1B-Instruct, and
  under PPO and DAPO" (abstract).
- **Applies to us?** **Direct twice over — the stage-9 late-phase collapse gets a published
  timing law and mechanism, and zero-variance reallocation gains a retention payoff beside
  its efficiency payoff.** (a) Timing: forgetting concentrates *after* the accuracy plateau
  — exactly the local s832-peak → s910-collapse shape (mid-stage peak confirmed, damage in
  the last 78 steps) — and the sampling-error-corrected transition count is the
  1→0/0→1 instrument ([arXiv:2510.17776](https://arxiv.org/abs/2510.17776)) with the error
  bar our ±5-10-pt noise demands; plateau-detection becomes retention policy, not just
  eval hygiene, so the checkpoint-every-20-30-steps rule gains a mechanism. (b) Mechanism:
  update-noise variance, not the expected update, drives forgetting — a third named cause
  beside the exposure and mixture-drift hypotheses cycle 6 instrumented, and one our
  0.21-0.34 zero-advantage share feeds directly: AGN is the dynamic-sampling family's
  zero-gradient reallocation with an Adam second-moment guard, so the pre-registered
  binary-pass-keyed filter rule composes with it rather than competing. Caveats: 0.6B-1.7B
  math models, single-turn binary rewards, Dr. GRPO/verl stack, and the KL-penalty null
  (retention bought at equal learning cost) calibrates retention-term expectations
  (CPO/CoKL) too.

### Preserving Reasoning Diversity in RLVR via Adaptive Replay (TAR) (arXiv:2610.24236, 2026)

- **Takeaway:** From "the perspective of finite-sample learning dynamics", "limited
  on-policy rollouts can progressively suppress semantically distinct but equally rewarded
  reasoning modes. Once a mode becomes sufficiently under-sampled, standard on-policy RLVR
  rarely recovers it." TAR "constructs a compact memory bank of diverse base-model
  solutions and selectively replays them through an adaptive mechanism that activates only
  when stored behaviors are being suppressed during RLVR"; across six mathematical
  reasoning benchmarks and two Qwen2.5 scales it "consistently achieves a better balance
  between reasoning performance and diversity preservation than existing
  diversity-preserving post-training methods, while substantially reducing the forgetting
  of correct base-model solutions" (abstract).
- **Applies to us?** **Partial — the dose-trigger design for the retention channel;
  family-confirmatory to EliteReplay ([arXiv:2610.22290](https://arxiv.org/abs/2610.22290)),
  with two ingestible pieces.** (a) The under-sampling irreversibility law is entrance
  narrowing ([arXiv:2608.29188](https://arxiv.org/abs/2608.29188)) and pass@k erosion
  ([arXiv:2607.20543](https://arxiv.org/abs/2607.20543)) restated as rollout dynamics — and
  it sets a measurement cadence for any breadth guard: suppression must be caught before a
  distinct read drops below the sampling floor, because on-policy recovery afterward is
  rare (stage-boundary R3 reads may be too coarse; the 20-30-step checkpoint grid is the
  natural monitoring window). (b) The dose fires on *measured suppression* rather than a
  schedule — the reactive form of the tail-of-stage replay-share scheduling gap, and a
  design input for the scheduled retest arm (#E090's fixed SCHEDULED share is the
  blind-dose form; TAR's trigger is the measured form). Boundaries: the replayed objects
  are base-model solutions consumed during RLVR — the same constraint-gray loss shape as
  EliteReplay (own-trajectory ruling pending; base-lineage at source but supervised on
  stored outputs) — single-turn math, binary rewards, Qwen2.5 scale; the suppression
  detector itself is the transferable, constraint-clean part.

### To Mix or To Merge: Toward Multi-Domain Reinforcement Learning for Large Language Models (arXiv:2602.12566, 2026)

- **Takeaway:** The first paradigm-level A/B of the two multi-domain RLVR training patterns:
  "mixed multi-task RLVR and separate RLVR followed by model merging" — "most of the works
  did not provide a detailed comparison and analysis about these paradigms." Across "math,
  coding, science, instruction following, and agent" domains with open-source datasets:
  "RLVR across domains exhibits small mutual interferences, and reasoning-intensive domains
  have mutually synergistic effects"; mechanisms analyzed "from the perspectives of
  information constraints, model prediction behavior and self-verification" (abstract; v4
  2026-09; code released).
- **Applies to us?** **Direct for the staged-vs-joint open — the published mix-vs-merge fork
  our consolidation ordering sits downstream of.** Cross-domain interference — the standard
  rationale for isolating stages — is measured small, and reasoning-heavy domains synergize:
  paradigm-level evidence that our construct-family stages lose little by mixing and that
  the boundary lever is data composition, not isolation. Boundaries that keep the local fork
  ours: no weighting axis, no replay arm, and its merge channel is a full specialist merge
  rather than a same-lineage sibling average — the averaging-vs-replay A/B and the weight
  curve stay locally decided (cross-register with the averaging cluster in
  [lora-peft-for-rl.md](lora-peft-for-rl.md) and the moving-recipient arithmetic,
  arXiv:2612.17722, entry above). Models, scale, and reward types unstated in the abstract.

### Omni-Thinker: Scaling Multi-Task RL in LLMs with Hybrid Reward and Task Scheduling (arXiv:2507.14783, 2025)

- **Takeaway:** Multi-task RL across "structured reasoning and open-ended generation" with a
  scheduler that "orders tasks according to accuracy backward transfer (BWT), reducing
  forgetting and improving multi-task performance": "gains of 6.2% over joint training and
  12.4% over model merging" across four domains. Hybrid rewards "integrate rule-based
  verifiable signals with preference-based evaluations from an LLM-as-a-Judge," and "simple
  assumptions on accuracy transfer yield accurate predictions of curriculum outcomes, with
  entropy dynamics explaining deviations due to generative tasks" (abstract; v3 2025-09).
- **Applies to us?** **Direct for the cadence gap — a tenth estimator family, and the
  sequencing null's first published boundary condition.** Ordering is keyed to measured
  backward transfer (the 1→0/0→1 transition quantity, arXiv:2510.17776) rather than
  difficulty, so ordering pays where the objective is forgetting reduction — refining, not
  contradicting, the registered difficulty-ordering null (Rethinking E2H) — and the
  transfer-assumption planning rule is a cheap between-stage mix planner. Its comparison
  points price both sides of the consolidation fork at once (scheduled ordering beat joint
  training *and* model merging in its setup). Constraint split: the LLM-as-judge preference
  half of the hybrid reward is excluded under our extensional-verifier design; the BWT
  scheduler is separable and constraint-clean (accuracy transitions only). Scale and model
  families unstated in the abstract.

### RLRS: Resource-Constrained Sampling for Long-Tailed Multi-Domain RLVR (arXiv:2612.22677, 2026)

- **Takeaway:** Training-resource allocation between "data-rich head domains and data-scarce
  tail domains": controlled single-domain experiments characterize "each domain's response to
  prompt diversity and continued optimization" — "some domains achieve most of their gains
  with few distinct prompts and limited optimization, while others benefit from greater
  diversity and continued training" — and "sampling domains in proportion to their size or
  with equal probability overlooks these differences in learning potential." RLRS "allocates
  training resources according to online estimates of domain learning potential," and within
  each domain "estimates prompt utility from mean absolute rollout advantages and samples
  higher-utility prompts more frequently," "strengthen[ing] prompt prioritization" as the
  estimates become more reliable; consistent gains "in overall accuracy over strong
  curriculum baselines" on long-tailed multi-domain VQA (abstract).
- **Applies to us?** **Direct for the family-keyed exposure gap — the nearest published form
  of both missing pieces.** (a) The single-domain dose-response characterization is a
  published minimum-dose probe: domains measurably differ in how many distinct prompts and
  how much continued optimization they need — the estimator shape the dose-floor launch
  design wanted for its routed family floors (ours are construct families inside one
  domain, not VQA domains, so the adaptation is ours). (b) Allocation keyed to measured
  learning potential, against both size-proportional and uniform defaults, is the first
  published challenge to the two defaults the gap names; nothing yet keys the budget to
  family size or caps exposure per family. (c) The within-domain prioritizer scores prompts
  by mean absolute rollout advantage — an advantage-magnitude estimator that, unlike
  ω = p(1−p) (arXiv:2601.02648, entry above), is defined under graded rewards and so
  transplants to partial credit directly. Caveats: vision-language VQA, reward type
  unstated in the abstract, and no exposure caps, late-phase rotation, or tail-of-stage
  scheduling (dated nulls below).

### Save Your Saturated Data: Learning Beyond Reward Saturation in Group-Based RL (arXiv:2609.33126, 2026)

- **Takeaway:** Names reward saturation as a data problem: as models improve, "existing
  training data can become reward-saturated: all sampled responses to the same problem might
  receive equally high rewards, where the group-relative learning signals vanish and leave
  previously useful data obsolete." Asks "whether useful learning signals can be recovered
  from such saturated data," studying interventions "at four levels of group-policy RL
  pipelines — data, rollout, reward, and advantage." Rollout-level wins: "nudging the policy
  to generate 'high-quality', incorrect solutions introduces rollouts with poor rewards into
  saturated groups as negative samples, which turns out to improve GRPO by 6.4% to 9.0%
  across Qwen3-1.7B and 4B"; temperature and auxiliary rewards "also restore non-zero
  advantages, but yield less consistent gains"; effective negatives "require informative
  negative trajectories"; the method "remains effective alongside unsaturated data" and "it
  supports iterative recycling of newly saturated examples" (abstract).
- **Applies to us?** **Direct for mastered-instantly rows — the first published recycle rule,
  against our retire default.** The form-gate drop (a family at 20% bite because ~80% of its
  window rows master instantly under the champion) draws on a menu whose every member removes
  or re-authors the row (retire: ScaleRL pass ≥0.9, GRESO; down-weight: TraceGym;
  re-instantiate: SWE-Carve; decode-side variance: Mixed-CUTS); this adds a within-row repair
  that keeps the mastered task and manufactures the missing within-group spread by injecting
  informative negatives, at Qwen3-4B, with a recycling cadence for rows that re-saturate —
  the iterative form matters for our re-banding stages, where mastered shares regrow each
  stage. Cautions: "nudging the policy" toward high-quality incorrect solutions is a
  generation-side mechanism whose steering needs the full text before any local build;
  single-turn math, binary rewards — which assertion-level failures count as informative
  negatives under partial credit is our design.

### RuACT: Recovering Inactive Rubrics as Adaptive Critics and Teachers (arXiv:2611.09597, 2026)

- **Takeaway:** Under group-relative optimization with rubric rewards, "a rubric that every
  sampled response fails (unreachable) or passes (saturated) gives all responses the same
  outcome and no learning signal; in Qwen3-4B medical training, 60.88% of query-rubric
  observations are inactive." The two states "lack different supervision: stating an
  unreachable rubric in the prompt raises its satisfaction from 1.13% to 91.25%, whereas
  responses that all pass a saturated rubric still differ in quality." RuACT assigns each
  inactive rubric "the role that supplies what it lacks": "Rubric as Teacher uses unreachable
  rubrics as privileged information for reward-gated on-policy self-distillation, and Rubric
  as Critic decomposes saturated rubrics into child rubrics that separate current responses
  while sharing the parent's weight." It "outperform[s] GRPO, rubric reweighting, and
  rubric-guided exploration on all four medical and scientific benchmarks with Qwen3-4B"
  (abstract).
- **Applies to us?** **Direct twice — the first zero-variance repair defined under graded
  (rubric) rewards, at our scale class.** (a) Mastered-instantly at criterion level: a
  saturated assertion decomposed into children that "separate current responses while sharing
  the parent's weight" is the criterion-level alternative to retiring a mastered row — the
  nearest published thing to the partial-credit banding gap (it repairs discrimination
  *inside* the reward, where our filters sit outside it). (b) The Teacher half is the hint
  arm's strongest criterion-level effect size (unreachable criterion stated in prompt:
  1.13%→91.25%) — but its "reward-gated on-policy self-distillation" channel is
  constraint-gray; under the ruling only the prompt-side placement is legal (PSP's
  PI-in-sampler contract; no teacher tokens as targets). Medical QA, rubric rewards,
  Qwen3-4B; not multi-turn tool agents, and child-decomposition authoring is the authoring
  channel's job.

### CASE: Learning at and Beyond the Competence Boundary for On-Policy Post-Training (arXiv:2612.06757, 2026)

- **Takeaway:** Names the gap between selection and practice: "persistent failures reveal
  capability deficits but do not by themselves create the new practice needed to overcome
  them." CASE "adapts both the response and task distributions: at each round, it retains
  tasks near the student's current competence boundary and uses a teacher agent to diagnose
  recurring failures and generate verified intermediate problems targeting the underlying
  weaknesses," training "from freshly sampled responses on the selected and generated tasks
  using group relative policy optimization with executable rewards." Evaluated "with
  Qwen-3.5-9B across code, math, and finance, including analyses of task selection,
  error-targeted generation, and teacher choice"; "the results show complementary gains from
  selection and generation, with an average pass@1 improvement of 7.69 percentage points over
  the base model on out-of-domain benchmarks" (abstract).
- **Applies to us?** **Direct for the q≈0 lever ordering — the first published run of boundary
  selection and stepping-stone authoring together, with complementarity measured.** The
  registered set isolates the halves (boundary selection: Aperture, ADS; stepping stones:
  SOAR; rewrite: Learning at the Frontier); CASE runs both in one loop — the teacher converts
  *recurring* failures into "verified intermediate problems" while selection keeps the
  boundary band — and reports the channels gaining together, at the closest model family
  (Qwen3.5-9B) with finance among the domains. Constraint-clean as described: the teacher
  authors/validates tasks (our authoring channel), executable rewards, no teacher tokens as
  targets. Caveats: parameterization unstated in the abstract (presumably full-parameter),
  per-domain gains not decomposed, "verified intermediate problems" inherit the
  verifier-soundness gates, and the domains are not multi-turn partial-credit tool agents.

### VisualReasoningGym: Adaptive and Verifiable RLVR Datasets for Compositional Reasoning Across Scientific and Natural Images (arXiv:2612.24740, 2026)

- **Takeaway:** States the mastered-instantly signature as a dataset-design mandate: "each
  image stays tied to a fixed question that provides learning signal only for some models,
  and only until they master it. Yet the same images and their annotations can support
  questions that recover that signal and increase the complexity of the reasoning task."
  Argues datasets "should be represented as a generative process over images, annotations,
  and reasoning operations, with questions generated during training at the policy's learning
  frontier, and during evaluation at increasing difficulty until the model fails";
  "rollout feedback adjusts compositional difficulty dynamically." Continuing RLVR from
  Qwen3-VL-8B "raises held-out accuracy by +17.9 points and pass@5 compositional proficiency
  from 4.68 to 6.07 of 8 levels," with transfer "to 11/14 external benchmarks and to another
  model family" (abstract).
- **Applies to us?** **Partial — the refresh rule in its same-assets form: regenerate at the
  frontier instead of dropping.** Our data-exhaustion signature (tasks all-pass late while
  eval stalls) and the form-gate mastered-instantly readouts both assume the fix changes
  *which* rows train; this keeps the asset base fixed and composes new frontier-keyed
  requests from it — the data-economics answer for a dropped family (same world/profile,
  harder composed requests) and the published form of keeping re-banding inside one authored
  base. The eval-side ladder ("increasing difficulty until the model fails") is a
  compositional-proficiency readout template. Caveats: vision compositional QA at 8B,
  question composition via parametric reasoning programs (our analogue is composing assertion
  ladders over one DB profile), and the dataset-machinery half is synthetic-data-note
  territory; multi-turn partial-credit transfer untested.

### Climbing the Ladder: Quantile-based Curricula for the Distributional Approximation of LLMs under Rare Constraints (arXiv:2612.26885, 2026)

- **Takeaway:** Casting constrained generation as approximating an energy-based target
  model, Distributional Policy Gradient (DPG) "fine-tunes the model on its own samples,
  reweighted via importance ratios relative to the target" — but it "only learns from
  policy samples that satisfy the constraint: when the constraint is rarely met, training
  receives almost no signal and policy updates are scarce". The curriculum repair: "a
  sequence of intermediate, easier targets interpolating between the base model and the
  final target, each approximated by DPG initialized with the policy learned at the
  previous stage" — derived "adaptively from the current policy's own samples through
  upper quantiles" of a continuous verifier score, either as "progressively stricter
  thresholds on the score (DPG-Step-Threshold)" or "exponential tilts of the base model
  with increasing score moments (DPG-Step-Moment). On lexical constraints with base
  satisfaction rates down to 10^-6, and on personalization constraints defined by a
  classifier, both variants avoid the collapse and the seed variance of vanilla DPG, and
  stay closer to the target distribution than a prompting-based approach" (abstract;
  preprint 2026-12-16).
- **Applies to us?** **Partial — the first registered curriculum that self-calibrates
  difficulty where pass rate ≈ 0 but a continuous verifier score exists.** Every
  pass-rate banding scheme is blind on never-pass rows (no mixed groups to find); our
  partial-credit score is exactly the continuous scale this needs, and placing the
  intermediate bar at the current policy's own score quantile guarantees a chosen
  fraction of own samples clears it — the within-task form of the ~50% informative
  band, and a staged-target alternative beside recycle-negatives (Save Your Saturated
  Data) and criterion decomposition (RuACT) in the zero-variance repair menu.
  Constraint split: DPG's objective is own-sample reweighted self-training — the
  SIRI/RESCUE constraint-gray class, not group-relative RL — and the domain is
  single-turn constrained generation (lexical and classifier-scored personalization
  constraints) with distribution-approximation closeness, not task success, as the
  metric. The transferable piece is the quantile-threshold staging: inside GRPO it
  becomes a per-task staged reward threshold on pc scores (binarizing pc at a
  self-calibrated quantile manufactures within-group variance on all-fail rows), with
  the pc-magnitude loss and G=8 quantile noise ours to pre-register.

### Cog-DRIFT: Exploration on Adaptively Reformulated Instances Enables Learning from Hard Reasoning Problems (arXiv:2604.04767, 2026)

- **Takeaway:** Names the q≈0 failure — "models cannot learn from problems that are too
  difficult to solve under their current policy, as these yield no meaningful reward
  signal" — and repairs it by *task reformulation*: hard open-ended problems become
  "cognitively simpler variants -- such as multiple-choice and cloze formats -- that
  preserve the original answer while reducing the effective search space and providing
  denser learning signals". The variants "span a spectrum from discriminative to
  generative tasks", staged by an adaptive curriculum from easier to harder formats so
  "this knowledge transfers back to improve performance on the original open-ended
  problems": originally unsolvable problems improve "absolute +10.11% for Qwen and
  +8.64% for Llama", beating standard GRPO and "strong guided-exploration baselines",
  and "Cog-DRIFT improves pass@k at test time, and the curriculum improves sample
  efficiency" (abstract).
- **Applies to us?** **Direct — a new constraint-clean rung in the q≈0 lever menu, and
  the frontier's first pass@k-raising conversion datapoint.** The scaffold is an
  authored task variant (same answer, smaller effective search space), never prompt
  text or teacher tokens — the authoring channel covers it, training formats never
  touch the eval contract, and it acts exactly where pass-rate banding is blind (a
  never-pass row has no mixed group to find; a discriminative variant of the same row
  manufactures one). The pass@k-at-test-time gain is published evidence that
  conversion need not tax breadth — the dose-breadth frontier's missing datapoint,
  single-turn though it is. Local transplant: reduced-search-space variants of
  carrier tasks (e.g. a single-turn form with the deciding message explicit), staged
  back toward the allusive multi-turn form, gated on probe-confirmed q≈0 families.
  Caveats: single-turn reasoning across two model families (scale unstated in the
  abstract); MC/cloze does not map literally to multi-turn tool agents; the
  reformulation inherits the verifier-soundness gates — a variant that fails to
  preserve the deciding rule manufactures the carrier-task trap in a new format.

### Not All Entropy Is Equal: Reward-Conditioned Entropy Allocation in RLVR (RCEA) (arXiv:2611.09448, 2026)

- **Takeaway:** Global token entropy "does not consistently track reasoning performance
  across optimization objectives" because it "conflates uncertainty in successful and
  failed trajectories, diversity across correct solution strategies, and variation
  among realizations of the same strategy". RCEA, a hierarchical diagnostic,
  "separates complete-trajectory entropy from average token entropy, conditions
  uncertainty on verifier outcome and process validity, measures correct-solution-mode
  retention, and connects these population-level quantities to local covariance-driven
  updates". Controlled sweeps over six RLVR objectives at two model scales: entropy
  trajectories "do not induce a stable ordering of reasoning accuracy"; token entropy
  is higher for verifier-failed than successful trajectories (confidence intervals
  exclude equality at 10 of 12 displayed endpoints); a local covariance approximation
  "predicts the direction of adjacent-checkpoint entropy change in 95.5% of nonfailed
  transitions"; and "every reportable trained endpoint exhibits some contraction in
  independently audited correct-solution-mode breadth". Conclusion: "entropy collapse
  should be diagnosed by which uncertainty is removed, rather than by global entropy
  alone" (abstract).
- **Applies to us?** **Partial — the breadth instrument the dose-breadth frontier
  needs, not a mechanism.** "Correct-solution-mode retention" is the published
  entropy-level form of our R3 reads gate, and the outcome-conditioned split dissolves
  the confound our single entropy number (0.46 → 0.31) carries: breadth among correct
  modes, exploration noise among failures, and same-strategy churn become separable
  quantities. The breadth-contraction-at-every-endpoint finding is the published
  single-turn form of our reads-collapse readings. Drop-in dashboard: log per-band
  entropy conditioned on verifier outcome at the standing 20-30-step checkpoint grid,
  beside the R3 reads — a zero-training readout for whether a conversion dose is
  taxing breadth before the endpoint read pays for it. Caveats: diagnostic only (no
  repair); single-turn reasoning at two unstated scales; binary verifier outcomes —
  the partial-credit analogue conditions on pc bands, and multi-turn first-action
  entropy (the entrance-narrowing readout,
  [arXiv:2608.29188](https://arxiv.org/abs/2608.29188)) is our build.

### On the Emergence of Implicit Curriculum in RLVR Learning Dynamics (arXiv:2602.14872, 2026)

- **Takeaway:** Theory of RLVR training dynamics for transformers on compositional reasoning
  tasks: "mixed-difficulty training naturally induces an implicit curriculum: without any
  explicit schedule, easier problems become learnable first and shape the frontier for harder
  ones, creating a learning progression from easy to hard during optimization". The
  curriculum's effectiveness "is governed by the smoothness of the difficulty spectrum": a
  smooth spectrum yields "a well-behaved relay regime, in which persistent gradient signals on
  easier problems make slightly harder ones tractable and keep training at the edge of
  competence", while "abrupt discontinuities" produce "grokking-type phase transitions with
  prolonged plateaus before progress recurs". Mechanisms validated "via controlled synthetic
  experiments and real-model RLVR runs" (abstract; ICML 2026, v3 2026-06).
- **Applies to us?** **Direct — a mechanism under two registered findings, and a dynamics
  account of the stuck-task regime.** (a) The difficulty-ordering null (Rethinking E2H) and
  our per-stage shuffle gain their training-dynamics explanation: a mixed pool self-organizes
  the easy→hard progression wherever the spectrum is smooth, so explicit ordering is redundant
  exactly where we don't order, and frontier banding is the external control that keeps
  training "at the edge of competence" (the ~50% informative regime's dynamic form). (b)
  Hypothesis: our 42 never-pass carrier rows sit at exactly the predicted failure case — the
  allusive-deciding-rule form is a spectrum discontinuity (no authored task trains between
  the restated and allusive forms of the same rule), so the relay regime cannot bridge it and
  the row occupies a grokking-type plateau. That re-grounds the q≈0 lever menu as
  *spectrum-smoothing*: stepping stones, format reformulations, and quantile thresholds all
  insert bridgeable intermediates where the mixed pool's implicit curriculum breaks. Caveats:
  theory via Fourier analysis on finite groups; real-model runs leave scale, parameterization,
  and reward shape unstated in the abstract; single-turn compositional tasks, not multi-turn
  partial credit.

### On the Interplay of Pre-Training, Mid-Training, and RL on Reasoning Language Models (arXiv:2512.07783, 2025)

- **Takeaway:** A "fully controlled experimental framework that isolates the causal
  contributions of pre-training, mid-training, and RL-based post-training", built on synthetic
  reasoning tasks with "explicit atomic operations, parseable step-by-step reasoning traces,
  and systematic manipulation of training distributions", evaluated on extrapolative
  generalization (more complex compositions) and contextual generalization (surface contexts).
  Findings: "RL produces true capability gains (pass@128) only when pre-training leaves
  sufficient headroom and when RL data target the model's edge of competence, tasks at the
  boundary that are difficult but not yet out of reach"; "contextual generalization requires
  minimal yet sufficient pre-training exposure, after which RL can reliably transfer";
  mid-training "significantly enhances performance under fixed compute compared with RL
  only"; process-level rewards "reduce reward hacking and improve reasoning fidelity"
  (abstract).
- **Applies to us?** **Partial — banding's load-bearing assumption gets its controlled causal
  test, and the exposure open gets its first published floor.** (a) Edge-of-competence
  targeting is shown *necessary* for true pass@128 capability gains (not pass@1
  re-weighting) — published support for keeping the frontier band the selection default and
  for reading banding outcomes at pass@k, not only pass@1. (b) "Minimal yet sufficient
  pre-training exposure" is the nearest published form of a dose floor: below it RL fails,
  above it RL transfers reliably — pretraining-side rather than curriculum-family-side, so
  the family-keyed floors stay locally designed, but the floor's existence-and-saturation
  shape is now on record. Boundaries: synthetic single-turn compositional reasoning, not
  multi-turn partial-credit agents; the mid-training finding concerns the base model's
  construction (outside a post-training-only constraint that starts from a given post-trained
  base); the process-reward finding is reward-design territory.

### Freshness-Aware Prioritized Experience Replay for LLM/VLM Reinforcement Learning (arXiv:2604.16918, 2026)

- **Takeaway:** Names *priority staleness* as the reason classic Prioritized Experience Replay
  fails when transplanted to LLM RL: on-policy trainers "discard all collected trajectories
  after a single gradient update" — wasteful "for agentic tasks where multi-turn environment
  interactions are expensive" — and "the rapid policy evolution of billion-parameter models
  renders stored priorities stale, causing old high-priority trajectories to dominate sampling
  long after they have become uninformative". Freshness-Aware PER "augment[s] any PER-based
  priority with a multiplicative exponential age decay grounded in effective sample size
  analysis" and claims to be "the first work to successfully apply PER to LLM/VLM reinforcement
  learning"; on "eight multi-step agentic, reasoning, and math competition tasks with 0.5B, 3B,
  and 7B models" it beats on-policy baselines ("+46% on NQ Search, +367% on Sokoban, and +133%
  on VLM FrozenLake"), "while standard PER without age decay consistently degrades performance"
  (abstract; v1 2026-04).
- **Applies to us?** **Partial — the retention-dose cluster's missing staleness rule, and a
  published caution for its own prioritized member.** The registered allocation rules keep
  replay priorities fresh by re-estimation (Prioritized Replay's scheduled solved/unsolved
  retests — whose self-reported late-stage fluctuation now has a mechanism) or dodge priorities
  entirely (MRPD's order-dominant one-pass; DyJR's temporally-proximal eviction buffer); this
  prices the in-between design: any *prioritized* retention dose — MemRetain's
  variance-prioritized replay included — inherits the stale-priority failure mode, and the
  ESS-grounded age decay is a wrapper over any priority, so the transplant is a decay term on
  the dose scheduler rather than a new priority. Multi-step agentic evidence at 0.5B-7B (NQ
  Search) is the nearest scale class in the replay cluster, where MRPD/DyJR/EliteReplay leave
  scale unstated. Boundaries: it is sample-efficiency replay across gradient updates, not a
  stage-boundary retention dose over a peak window — the #E089/exp091 shape is deliberately
  priority-free (MRPD's order law), so the two compose rather than compete; the replayed
  updates' off-policy handling (importance weighting vs clip) is unstated in the abstract;
  percentage gains are relative and partly on toy suites (Sokoban, VLM FrozenLake); nothing
  measures reads-style breadth — the R3 gate stays locally novel.

## Synthesis for the project

What this literature collectively says about our open problems. (Carried-over supporting papers keep
their seed verdicts; new finds are marked new.)

1. **Staging buys speed; only the stage-boundary data refresh moves the ceiling.** Where staging
   lifted a plateau, the boundary re-filtered data with the current policy's own pass rates
   (AceReason +2.6/+1.4; rStar2-Agent +3.6/+5.0; GLM-4.5's stage 2 on pass@8=0 ∧ pass@512>0
   problems, seed full-text). Where it
   didn't, staging was purely an efficiency device: Skywork-OR1's 8K→16K staging ends at the same
   AIME24 as starting wide; JustRL ([arXiv:2512.16649](https://arxiv.org/abs/2512.16649)) matches
   multi-stage recipes with a single stage at 2× less compute; ScaleRL's own framing puts "curriculum"
   among efficiency-modulating details. Our data-exhaustion signature (15-20% of tasks all-pass late
   in training while eval stalls) is exactly the pattern the re-filter papers act on — the boundary
   should change the *data*, nothing else (same LR, constant; plateau-triggered, not scheduled:
   ProRL [arXiv:2505.24864](https://arxiv.org/abs/2505.24864) resets on stagnation; Environment
   Tuning switches on validation plateau + stable grad norm). The evening pass adds the two missing
   refresh-design pieces: a training-log-only *trigger* (A-RSI,
   [arXiv:2610.38568](https://arxiv.org/abs/2610.38568): monitor reward variation and accuracy,
   refresh when learning signal declines — no eval runs) and a *rewrite rule* (Learning at the
   Frontier, [arXiv:2612.39101](https://arxiv.org/abs/2612.39101): rewrite request and checks
   together from evidence the policy already retrieved; rubric-only rewrites turn unstated facts
   into new scoring conditions — our carrier-task trap, manufactured by the fix itself). The
    morning pass adds a boundary condition: staging itself can move the endpoint with no data
    change at all — ResearchTree ([arXiv:2612.39702](https://arxiv.org/abs/2612.39702), new)
    holds trees, budget, and seed fixed and still finds bottom-up height-staged training beating
    proportional mixed batches (+0.046, pre-registered readout), because mixed batches spend
    updates on already-learned easy rows while batch-wide reward normalization down-weights the
    hard ones — *which rows share a batch* is a lever beside what the data contains.
    **Addendum (2026-12-30 morning pass):** the refresh menu gained a same-assets member:
    a fixed task provides signal "only until they master it," and regenerating frontier-keyed
    questions from the same underlying assets recovers it (+17.9 held-out points continuing
    RLVR from Qwen3-VL-8B; VisualReasoningGym,
    [arXiv:2612.24740](https://arxiv.org/abs/2612.24740), entry above) — the regeneration
    response to mastered rows, beside retire/down-weight/re-instantiate.
2. **Difficulty is a property of the current policy; re-estimate it at every boundary.** Fixed
   difficulty estimates go stale under policy drift (DARE, new; A Step Harder), but prompt value is
   temporally consistent enough that last-epoch statistics suffice for *retiring mastered* tasks
   (GRESO). Author-model/teacher-derived difficulty is not validated anywhere as a learnability
   predictor, and our own probe data agrees (Spearman −0.15 to −0.19 vs base pass@8): band by the
   trained policy's own rollout history, and re-grade with an RL-trained checkpoint rather than the
   author model when a grader is involved (Magistral, [arXiv:2506.10910](https://arxiv.org/abs/2506.10910),
   seed full-text). The morning pass prices the staleness asymmetry behind that rule: at matched lag,
   stale hard-curriculum levels cost 5.8 points where easy levels cost 0.6, and lags ≤8 are free under
   clipped ratios (GAS, [arXiv:2612.00091](https://arxiv.org/abs/2612.00091), new) — mastered-band
   statistics survive last-epoch reuse roughly an order of magnitude longer than hard-band statistics,
   so refresh cadence should be difficulty-conditioned. Two new estimator candidates: a learned curator
   selecting for expected policy improvement with regret guarantees under partial feedback
   ([arXiv:2602.20532](https://arxiv.org/abs/2602.20532), new), and two-timescale scheduling — slow
   family-level shares, fast per-task boundary tracking
   ([arXiv:2606.22305](https://arxiv.org/abs/2606.22305), new); both binary-reward.
3. **Selection is robust; ordering is null; over-selection hurts.** Frontier/mixed selection gives
   +2-5 pts or 1.7-2.4× speed-ups (Bae +3.8; VCRL +4.67 at 8B and 26.68→49.43 at Qwen3-4B-Base;
   learnability sampling [arXiv:2502.12272](https://arxiv.org/abs/2502.12272); PODS
   [arXiv:2504.13818](https://arxiv.org/abs/2504.13818) / AdaRFT
   [arXiv:2504.05520](https://arxiv.org/abs/2504.05520); LIMR
   [arXiv:2502.11886](https://arxiv.org/abs/2502.11886)). Ordering has no robust advantage
   (Rethinking E2H), and the same-family tool-agent null (Not Every User Says It All) says curriculum
   is not a guaranteed win at Qwen3.5-2B/4B scale. Over-filtering and hard-only pools actively hurt:
   hard-only 25.9 vs balanced 49.9 for tool agents (STAR,
   [arXiv:2603.21972](https://arxiv.org/abs/2603.21972), seed full-text; balanced ~1K prompts is its
   sweet spot — our pool scale); a ≤4/8-only subset underperformed full retention (POLARIS blog, same
   model family); keep an easy replay slot (1-shot RLVR
   [arXiv:2504.20571](https://arxiv.org/abs/2504.20571); Hard Examples
   [arXiv:2508.14094](https://arxiv.org/abs/2508.14094), seed full-text). Classic roots: PLR
   [arXiv:2010.03934](https://arxiv.org/abs/2010.03934), ACCEL
   [arXiv:2203.01302](https://arxiv.org/abs/2203.01302).
   **Addendum (2027-01-01 overnight pass):** the ordering null now has a training-dynamics
   mechanism — mixed-difficulty pools self-organize the easy→hard progression ("without any
   explicit schedule, easier problems become learnable first and shape the frontier for
   harder ones"), so ordering is redundant exactly where the difficulty spectrum is smooth
   ([arXiv:2602.14872](https://arxiv.org/abs/2602.14872), entry above); and banding's
   edge-of-competence default gains its controlled causal test — RL produces "true
   capability gains (pass@128) only when pre-training leaves sufficient headroom and when RL
   data target the model's edge of competence"
   ([arXiv:2512.07783](https://arxiv.org/abs/2512.07783), entry above), so banding outcomes
   should be read at pass@k, not only pass@1.
4. **The partial-credit trap is our main deviation from this literature.** Every published filter —
   DAPO's dynamic sampling ([arXiv:2503.14476](https://arxiv.org/abs/2503.14476); AIME24 42→50, seed
   full-text), VCRL's variance band, GRESO's skip, MoPPS's Beta posteriors
   ([arXiv:2507.04632](https://arxiv.org/abs/2507.04632); lag-bias fix
   [arXiv:2610.14913](https://arxiv.org/abs/2610.14913)) — assumes binary rewards where
   zero-variance means uninformative. Under our partial credit, zero variance concentrates in *stuck*
   tasks (deterministic single-check failures) that we must fix, not drop. Stuck tasks need a fixed
   sampling share, a larger per-source group size (Knapsack RL
   [arXiv:2509.25849](https://arxiv.org/abs/2509.25849): budget-neutral reallocation, Qwen3-4B
   59.2→61.9; CERO [arXiv:2606.05606](https://arxiv.org/abs/2606.05606)), or a rewrite. Two new cautions:
   DA3PO ([arXiv:2608.27982](https://arxiv.org/abs/2608.27982), new) shows dynamic-sampling filtering
   asymmetrically amplifies *incorrect* responses on hard prompts (a defect in exactly our stuck-task
   regime, fixable in <30 LoC); PAC ([arXiv:2608.30528](https://arxiv.org/abs/2608.30528), new) argues
   update-magnitude "learnability" misallocates rollouts and pairs it with recent *reward gains* under
   Thompson sampling. Per-step bandits remain too noisy at our 8 tasks/step (SEC
   [arXiv:2505.14970](https://arxiv.org/abs/2505.14970), DUMP
   [arXiv:2504.09710](https://arxiv.org/abs/2504.09710)); re-band between stages from whole-epoch
   statistics. TAC ([arXiv:2606.25178](https://arxiv.org/abs/2606.25178)) warns learnability-only
   bandits over-commit to dominant domains — keep under-represented construct families at a floor
   share. Speed-only selection tricks that still help at our fixed budget: rollout replay and
   reference-set difficulty estimation ([arXiv:2506.05316](https://arxiv.org/abs/2506.05316), new:
   23-62% time cut at GRPO parity by estimating unprobed prompts' difficulty from a small probed
   reference set — the cheap way to band unseen rows). Three evening-pass repairs extend the set:
   AVSPO ([arXiv:2605.21125](https://arxiv.org/abs/2605.21125)) injects virtual reward samples into
   homogeneous groups — the only repair costing zero extra rollouts — and contributes ACR, a
   batch-level ineffective-gradient rate we can log immediately; Aperture
   ([arXiv:2610.25325](https://arxiv.org/abs/2610.25325)) replaces static pass-rate banding with a
   base-vs-probe split probability, the first estimator that forecasts *future* group splits
   (1.7B/4B, binary rewards); and RESCUE
   ([arXiv:2612.22000](https://arxiv.org/abs/2612.22000)) recycles zero-gradient groups into
   certified hindsight tasks instead of discarding them. MATCH
   ([arXiv:2609.20082](https://arxiv.org/abs/2609.20082)) adds the credit-side complement: gating
   argument-level credit on prerequisite tool correctness plugs additive-reward leakage — one more
   way deterministic single-check failures stop zeroing whole groups. The afternoon pass adds a
   fourth conditioning-variance source: SAGE
   ([arXiv:2602.03143](https://arxiv.org/abs/2602.03143), new) samples a compact self-hint per
   prompt under an unchanged terminal reward, so hints "only increase within-group outcome
   diversity under finite sampling" — all-fail groups regain signal at zero extra rollouts, and
   the no-hint policy is what deploys at test. Untested under partial-credit rewards.
   **Addendum (2026-12-30 morning pass):** the mastered side of the trap now has published
   repairs beside the drop rule — recycle saturated rows by injecting *informative incorrect*
   rollouts as in-group negatives (+6.4-9.0% at Qwen3-1.7B/4B, iterative as rows re-saturate;
   [arXiv:2609.33126](https://arxiv.org/abs/2609.33126), entry above), or repair at criterion
   level by decomposing a saturated rubric criterion into children that "separate current
   responses while sharing the parent's weight" ([arXiv:2611.09597](https://arxiv.org/abs/2611.09597),
   entry above) — the first two zero-variance repairs defined under graded rather than binary
   rewards. Neither is band selection under partial credit; both are ingestible now.
5. **Never-pass tasks sit at a capacity boundary that re-banding alone will not cross.** RLVR gains
   concentrate within the base model's pass@k support (Yue et al.,
   [arXiv:2504.13837](https://arxiv.org/abs/2504.13837), seed full-text); boundary-aware curriculum RL
   moves pass@256 (+10.3 over vanilla RLVR) only by adding teacher guidance we cannot use
   ([arXiv:2606.22317](https://arxiv.org/abs/2606.22317), new); ProRL-style boundary expansion needs
   thousands of steps vs our ~200-step stages. So: use pass@k probes to split the 42 never-pass tasks
   into q≈0 (needs task/context change) vs near-miss (needs rollout reallocation or per-turn credit),
   and do not expect banding alone to rescue them. At q≈0, same-distribution sampling is not a
   substitute for context change (PSP, [arXiv:2609.29051](https://arxiv.org/abs/2609.29051): 128
   unguided samples rescued only 12/82 all-fail tasks while 8 hinted samples rescued 21/82; seed
   full-text); a class-(i) distribution shift
   (LoPE, [arXiv:2605.05566](https://arxiv.org/abs/2605.05566), Qwen3-4B 49.37→53.99) and own-state
   branching (Depth Before Breadth, [arXiv:2611.24697](https://arxiv.org/abs/2611.24697), forward
   stage) are the constraint-clean levers — treated fully in the rare-success topic. New: pass@k
   inversion ([arXiv:2607.20543](https://arxiv.org/abs/2607.20543)) supplies the erosion mechanism —
   rare base-correct trajectories on boundary prompts vanish before finite rollout groups sample
   them — so the probe is not just a split instrument but a *use-it-before-it's-gone* instrument:
   run it early, and track pass@k across stages, not only pass@1. The afternoon pass adds the
   hint arm's published application gate: PSP
   ([arXiv:2609.29051](https://arxiv.org/abs/2609.29051), now a full entry) injects its
   per-task instruction "when the student's rollouts on a task mostly fail" — measured rollout
   failure, not author-model judgment; our probe-confirmed q≈0 gating matches the published
   selection rule.
   **Addendum (2026-12-30 evening pass):** the lever menu gained a stepped-target rung
   that needs neither context change nor hints — when a continuous verifier score
   exists, staging intermediate targets at the current policy's own score quantiles
   makes rare-constraint self-training trainable where base satisfaction sits as low
   as 10^-6 and direct training collapses (DPG-Step,
   [arXiv:2612.26885](https://arxiv.org/abs/2612.26885), entry above):
   same-distribution sampling as a *stepped-target* curriculum rather than flat
   resampling. Boundary: the objective is own-sample reweighted self-training
   (constraint-gray, the SIRI/RESCUE class) and the metric is
   distribution-approximation closeness, not task success, so the base-model pass@k
   probe still decides which never-pass rows can pay a quantile threshold at all; the
   group-relative transplant is ours to design.

   **Addendum (2026-12-31 overnight pass):** the lever menu gained its first
   *answer-preserving format* rung — a too-hard task reformulated into a
   cognitively simpler variant (multiple-choice, cloze) that "preserve[s] the
   original answer while reducing the effective search space", staged
   discriminative→generative so knowledge "transfers back to improve performance
   on the original open-ended problems" (+10.11% Qwen on originally unsolvable
   problems; Cog-DRIFT, [arXiv:2604.04767](https://arxiv.org/abs/2604.04767),
   entry above) — constraint-clean task authoring beside stepping stones (SOAR),
   hindsight relabeling (RESCUE), and boundary rewriting (Learning at the
   Frontier), with the carrier-trap caution that the variant must preserve the
   deciding rule, not just the answer.
   **Addendum (2027-01-01 overnight pass):** the boundary now has a dynamics account — a
   spectrum with "abrupt discontinuities" breaks the relay regime that otherwise keeps
   training at the edge of competence, leaving "grokking-type phase transitions with
   prolonged plateaus before progress recurs" (arXiv:2602.14872, entry above). Our carrier
   rows are the predicted discontinuity case (nothing trains between the
   restated-deciding-rule and allusive-deciding-rule forms of the same rule), which
   re-grounds the lever menu as spectrum-smoothing — authored intermediates give the relay
   regime a bridgeable path — and suggests a cheap side-readout for any dosed family:
   time-to-plateau-exit beside the pass-rate delta.
6. **Stage mechanics for our stack.** Constant LR across stages in every published staged recipe
   (ProRL 2e-6, Skywork 1e-6, AceReason 1e-6; LoRA LR ≈10× FullFT per the LoRA-Without-Regret blog).
   KL/reference resets are moot (no reference-model KL in our GRPO). Continuing past a peak collapses
   irrecoverably (rStar2) — checkpoint every 20-30 steps, stop at the first dev drop. Never shrink the
   per-turn budget for a thinking Qwen (GLM-4.5,
   [arXiv:2508.06471](https://arxiv.org/abs/2508.06471); POLARIS's 24K→40K staging caused an
   irreversible drop, blog). Optimizer-reset-only plasticity fixes diverge (ReLoRA,
   [arXiv:2307.05695](https://arxiv.org/abs/2307.05695); COLA
   [arXiv:2401.04151](https://arxiv.org/abs/2401.04151) gains ≈ std) — continue one adapter; the
   numeric-precision side of continuation (BF16 merge rounding erasing small RL deltas) is a sibling
   topic. Adaptive turn caps beat fixed schedules, but schedules *hurt* short function-calling tasks
   (Elastic Horizon, [arXiv:2609.07247](https://arxiv.org/abs/2609.07247): TTI schedule −11 on BFCL;
   seed full-text); only adopt if 25-turn hits become material. Post-saturation rollout scaling per
   prompt is the alternative lever (BroRL, [arXiv:2510.01180](https://arxiv.org/abs/2510.01180)).
   Qualitative support for hard-tail emphasis exists at frontier scale (Kimi k1.5,
   [arXiv:2501.12599](https://arxiv.org/abs/2501.12599): sample ∝ 1 − success rate; WebRL
   [arXiv:2411.02337](https://arxiv.org/abs/2411.02337): failure-mined curricula, effect not
   isolated). E2H Reasoner ([arXiv:2506.06632](https://arxiv.org/abs/2506.06632)) shows LoRA
   curriculum effects are real but help mainly in cold-start/collapse regimes we are not in
   (Blocksworld Hard 38.8→53.3, MATH ≈0, rigid hard-switch collapsed a 3B model). SCRL
   ([arXiv:2605.22074](https://arxiv.org/abs/2605.22074), +4.1 at Qwen3-4B-Base) derives its
   sub-problem curriculum from references — constraint-gray. Do not use SPEED-RL
   ([arXiv:2506.09016](https://arxiv.org/abs/2506.09016)): its authors' v3 note reports experiment
   bugs. Self-evolving task proposers (Tool-R0 [arXiv:2602.21320](https://arxiv.org/abs/2602.21320),
   new, seen via search snippet only; R-Zero [arXiv:2508.05004](https://arxiv.org/abs/2508.05004);
   SPICE [arXiv:2510.24684](https://arxiv.org/abs/2510.24684)) co-train a proposer — excluded under
   our fixed-author constraint.
7. **Reading curriculum effects under our eval noise.** Effect sizes in this literature (+1-5 pts) are
   at or below our single-run noise floor (±5-10 pts). The memory-agent study's finding that
   per-type differences exceed aggregate differences is the practical recipe: evaluate re-banding with
   paired nine-blocks *and* per-assertion-type reads, never single n=100 deltas.
8. **q≈0 scaffold designs exist and are task-side, not prompt-side (cycle-3 loop question).** Three
   published mechanisms convert never-pass tasks without teacher hints in the training prompt:
   stepping-stone *task authoring* grounded in measured student progress (SOAR,
   [arXiv:2601.18778](https://arxiv.org/abs/2601.18778) — full entry in the synthetic-data note; the
   structure and well-posedness of the authored question matter more than its solvability, and
   useful stepping stones do not require the ability to solve the hard problems);
   *execution-certified hindsight relabeling* (RESCUE) — the failed rollout itself, certified against
   what it actually achieved, back-translates into a new easier task, so the scaffold *is* the
   training data, never prompt text; and *scaffold-internalization* (InScribe, SIRI) — train with a
   self-written harness or self-mined skill, evaluate with it removed, keep the gains. Reward-side
   gating exists as a published credit design (MATCH's HTGR gated chain) but for argument-level
   credit, not q≈0 unlocking. Every datapoint is ≥7B full-parameter (SOAR's seed evidence 3B),
   binary or rubric rewards, coding/webshop/deep-research domains — none at 4B LoRA multi-turn
   partial credit. Design order for stage 8 follows constraint legality: relabel → author neighbors
   → (only if ruled legal) context diagnosis. The morning pass adds the reward-side rung: DFAR
   ([arXiv:2612.31885](https://arxiv.org/abs/2612.31885), new) stages reward components (action
   executability → evidence relevance → answer correctness) to bootstrap demonstration-free
   multi-step tool RL where final-answer-only rewards produce "invalid calls and inefficient
   exploration" — constraint-legal and agentic, though components stage globally across training
   rather than being gated per-task on q≈0.
   **Addendum (2026-12-25 afternoon pass): the premise inverted — the hint arm was granted**
   (stronger-model-authored short hints in training prompts for probe-confirmed q≈0 families;
   eval prompts verbatim; every hint row ships a no-hint twin; no teacher tokens as targets),
   and the prompt-side designs turn out to be published and richer than the task-side ones. PSP
   ([arXiv:2609.29051](https://arxiv.org/abs/2609.29051)) is the exact contract: analyzer-written
   per-task instructions injected only where rollouts mostly fail, PI in the sampler never the
   loss, unchanged GRPO (AppWorld 13.2→21.8 at Qwen3-4B, seed full-text). AutoScaffold
   ([arXiv:2611.14515](https://arxiv.org/abs/2611.14515)) supplies the adaptive layer —
   class-level strategies plus per-task hints, *revised* as the student improves, with revised
   scaffolds beating frozen ones; SAGE ([arXiv:2602.03143](https://arxiv.org/abs/2602.03143))
   shows diverse self-hints act as an adaptive curriculum that tracks learner bottlenecks better
   than fixed hints from a stronger external model (+1.3 Qwen3-4B-Instruct); HiLL
   ([arXiv:2604.00698](https://arxiv.org/abs/2604.00698)) makes the no-hint-twin requirement
   measurable (hint reliance: lower reliance → stronger hinted-to-no-hint transfer); HINT
   ([arXiv:2510.09388](https://arxiv.org/abs/2510.09388)) contributes the Affinity monitor and
   the abstract-meta-hint form rule; KnowRL ([arXiv:2604.12627](https://arxiv.org/abs/2604.12627))
   the minimal-sufficient content rule; and CGS ([arXiv:2612.30147](https://arxiv.org/abs/2612.30147)),
   SKILL0 ([arXiv:2604.02268](https://arxiv.org/abs/2604.02268)), and GATS
   ([arXiv:2609.37898](https://arxiv.org/abs/2609.37898)) the withdrawal schedules (global fade to
   plain RL; per-item on-policy benefit gates under a decaying budget; gap-adaptive retirement
   keyed to teacher-student convergence). Design order for stage 8 updates: hint-pairs are now
   first-class (granted), stepping stones stay the complement for whatever hints do not reach,
   and the reliance/affinity/lift instrumentation decides when hint-pairs retire. Every datapoint
   is still single-turn math or binary-reward agents — none at 4B LoRA multi-turn partial credit,
   so #E081 remains first-of-kind with published instruments to adapt.
   **Addendum (2026-12-30 morning pass):** the lever ordering gained its first published
   *combination* evidence — retaining boundary tasks while a stronger teacher converts
   recurring failures into verified intermediate problems yields "complementary gains from
   selection and generation" at Qwen-3.5-9B across code, math, and finance under GRPO with
   executable rewards (CASE, [arXiv:2612.06757](https://arxiv.org/abs/2612.06757), entry
   above) — the author-neighbors rung runs beside the selection rung, not after it, and the
   teacher stays on the legal authoring side (tasks authored/verified, no teacher tokens as
   targets).
9. **Conversion and breadth loss are decoupled in the literature — the stage-7 zero-sum is a design
   property, not a law (cycle-3 loop question, midnight pass 2026-12-25).** Three mechanisms now
   name what stage 7 did: primacy bias — mixed-data RLVR sharpens easy problems while prolonged
   hard-problem training expands capability *and* forgets easy-problem performance
   ([arXiv:2611.04061](https://arxiv.org/abs/2611.04061)); entrance narrowing — solution breadth is
   lost at the first action (likelihood shifts 11-16× larger before the first operation; alternative
   solutions stay executable but stop being initiated), matching our reads metric, which is a
   first-action-heavy quantity ([arXiv:2608.29188](https://arxiv.org/abs/2608.29188)); and
   compute misallocation — uniform sampling wastes rollouts on easy problems while group-relative
   normalization down-weights the hard ones (the Matthew Effect,
   [arXiv:2609.13443](https://arxiv.org/abs/2609.13443);
   [arXiv:2508.13755](https://arxiv.org/abs/2508.13755)). The published repair menu, cheapest
   first: (a) *mix, don't isolate* — keep mastered/previous-stage prompts in every stage's pool:
   ReMind's mastered-prompt review via pre-rollout batch replacement costs zero extra rollouts, and
   its repair-window principle says review must be more frequent than stage boundaries (restoration
   cost grows with delay) ([arXiv:2606.03087](https://arxiv.org/abs/2606.03087)); CPR's
   previous-prompt replay with current-policy regeneration is the only tested method reaching
   joint-multitask-training performance, and its decomposition warns the sequential-stage deficit
   exceeds visible forgetting (shared-reasoning decay)
   ([arXiv:2608.18574](https://arxiv.org/abs/2608.18574)). (b) *reallocate compute inside the
   mixed pool* — NGU's sample-until-first-success and DARS's targeted multi-stage rollouts for hard
   problems; DARS-Breadth shows Pass@K and Pass@1 gains *simultaneously*, so the coupling is not
   inherent ([arXiv:2609.13443](https://arxiv.org/abs/2609.13443),
   [arXiv:2508.13755](https://arxiv.org/abs/2508.13755)). (c) *retention terms* — prior-task
   behavioral KL ([arXiv:2607.04364](https://arxiv.org/abs/2607.04364)), correctness-conditioned KL
   that anchors the distribution among correct solutions without blocking new-task learning or
   anchoring incorrect mass ([arXiv:2608.01743](https://arxiv.org/abs/2608.01743)), and anchor
   rollouts from a reference checkpoint ([arXiv:2607.10481](https://arxiv.org/abs/2607.10481)); our
   trainer currently has *no* retention term at any level. (d) *weight-space repair* —
   late-layer interpolation with earlier checkpoints (+37% solution coverage at no pass@1 loss), a
   merge-time knob under LoRA ([arXiv:2608.29188](https://arxiv.org/abs/2608.29188)). Staleness
   evidence ([arXiv:2510.01161](https://arxiv.org/abs/2510.01161)) licenses per-epoch review from
   slightly stale stats. The morning pass adds the missing measurement layer: sample-wise
   forgetting/backward-transfer transition counting across post-training stages
   ([arXiv:2510.17776](https://arxiv.org/abs/2510.17776), new), capability-level forgetting
   frameworks tracking robustness and default-behavior drift
   ([arXiv:2603.06610](https://arxiv.org/abs/2603.06610), new), and a reasoning-vs-memorization
   direction that separates useful from spurious novelty
   ([arXiv:2606.10346](https://arxiv.org/abs/2606.10346), new) — none measures reads-style breadth
   inside a multi-turn episode, but the R3 readout can now be assembled from published instrument
   templates rather than invented whole. What remains ours: every datapoint is single-turn
   reasoning or multimodal
   tasks at full parameter — none in a multi-turn partial-credit tool agent at 4B LoRA; no paper
   measures distinct-useful-reads-style breadth as the retention target (published targets are
   pass@k/coverage/benchmark accuracy); and #E080's R3 ≥ 0.9x gate stays the decisive local test,
   now designed against a published menu rather than a blank page.
   **Addendum (2026-12-25 afternoon pass):** stage 8 gains a *schedulable* lever class — the
   hint share itself. Published withdrawal schedules: a global fade ending in plain RL
   ([arXiv:2612.30147](https://arxiv.org/abs/2612.30147)), per-item on-policy benefit gates
   under a decaying budget ([arXiv:2604.02268](https://arxiv.org/abs/2604.02268)), and
   gap-adaptive retirement keyed to the teacher-student gap closing
   ([arXiv:2609.37898](https://arxiv.org/abs/2609.37898)); AutoScaffold shows revised
   scaffolds beat frozen ones ([arXiv:2611.14515](https://arxiv.org/abs/2611.14515)), and
   SAGE's hint diversity is itself an adaptive curriculum
   ([arXiv:2602.03143](https://arxiv.org/abs/2602.03143)). None measures reads-style breadth
   under a composed mix — #E080's R3 gate still decides.
   **Addendum (2026-12-28 pass):** the retention menu's replay channel is now published,
   with a design rule and a caution. Replaying stored own-policy rollouts with recomputed
   policy gradients is quasi-on-policy under a clip, and — the headline — "the order of the
   logs matters more than their amount or rewards": training logs are "a curriculum, not a
   data mixture" (MRPD, [arXiv:2611.24059](https://arxiv.org/abs/2611.24059)), published
   support for the never-shuffled one-pass retention dose (#E089), with the boundary that
   its distillation term (constraint-banned) carries part of the gain. The caution: direct
   replay PG updates concentrate the policy, and the published alternative is
   replay-as-regularization over a temporally proximal buffer (DyJR,
   [arXiv:2603.16157](https://arxiv.org/abs/2603.16157)) — the failure mode the #E089
   guards (clip-frac stop-draw, mastered canary) are registered detectors for. And the dose
   objective gains a breadth-keyed member: a quality-diversity archive preserving distinct
   correct strategies (EliteReplay, [arXiv:2610.22290](https://arxiv.org/abs/2610.22290)) —
   the published target nearest the R3 reads gate, though its loss shape is
   constraint-gray.

   **Addendum (2026-12-28 morning pass):** the consolidation fork the exp091 read opened now
   has its averaging side published too. Composing post-training updates across lineages is
   recipient-maturity-dependent, and once recipients mature, weight averaging preserves
   recipient-only items that peer distillation forfeits (arXiv:2612.17722, entry above) — the
   mechanism hypothesis behind blend B beating the replay dose — and a staged
   expert-iteration+RL recipe deploys checkpoint averaging specifically against late-stage
   diversity loss (arXiv:2508.03613, Goedel-Prover-V2, entry above). Still unpublished
   anywhere: an averaging-vs-replay A/B, and either channel measured on reads-style breadth
   in a multi-turn partial-credit agent — the #E084/#E088 ruling and the R3 readout stay
   locally decided.

   **Addendum (2026-12-28 evening pass):** the repair menu now has an optimizer side.
   Projecting each layer's policy gradient orthogonal to the entropy gradient removes the
   cross-task entropy spillover that makes sequential training forget — +5.24-9.77 final
   Pass@1 over GRPO with "neither replay data nor a reference policy" (L-IPG,
   [arXiv:2612.34288](https://arxiv.org/abs/2612.34288), entry above) — the first member
   that is neither data-side (replay/mixing), regularizer-side (KL/Fisher), nor merge-side
   (averaging). The within-run layer gained its measurement-and-mechanism paper: forgetting
   builds up *after* the accuracy plateau and grows in proportion to update-noise
   variance, so plateau-past training is the hazard window and zero-gradient reallocation
   doubles as a retention repair (AGN, [arXiv:2612.11064](https://arxiv.org/abs/2612.11064),
   entry above). And the dose shape gained a measured-trigger form: fire retention replay
   only on detected suppression, because under-sampled modes are rarely recovered
   on-policy (TAR, [arXiv:2610.24236](https://arxiv.org/abs/2610.24236), entry above) —
   reactive where ReMind, MemRetain, Prioritized Replay, and the scheduled retest arm are
   scheduled or prioritized.

   **Addendum (2026-12-29 overnight pass):** the fork's upstream paradigm question now
   has its published A/B — mixed multi-task RLVR vs separate-then-merge across five
   domains including agents finds "small mutual interferences" and reasoning-domain
   synergy (To Mix or To Merge, [arXiv:2602.12566](https://arxiv.org/abs/2602.12566),
   entry above) — and ordering gains its first retention-keyed scheduler: tasks ordered
   by measured backward transfer beat both joint training (+6.2%) and model merging
   (+12.4%) (Omni-Thinker, [arXiv:2507.14783](https://arxiv.org/abs/2507.14783), entry
   above). Neither touches the local fork — sibling-checkpoint averaging with a weight
   axis vs a one-pass replay dose at multi-turn partial credit — so the locally measured
   ordering (weighted-average > uniform > replay) stands, now bracketed by published
   paradigm-level evidence that isolation is not the load-bearing choice.

   **Addendum (2026-12-31 overnight pass):** the zero-sum has now been measured
   locally a third time (stage 11: the conversion dose converts its carrier
   families while the guard readouts read negative), which makes the dose-breadth
   frontier cycle 8's design question. The round contributes its two published
   edges: the first registered q≈0 conversion lever whose gains come with pass@k
   rising at test time (Cog-DRIFT, entry above — conversion and breadth gains in
   the same run, single-turn), and the first breadth instrument conditioned on
   verifier outcome (RCEA's correct-solution-mode retention, entry above — "every
   reportable trained endpoint exhibits some contraction in independently audited
   correct-solution-mode breadth" — a mid-stage dashboard readout for
   dose-taxes-breadth before the endpoint read pays for it). Neither is multi-turn
   partial credit at our scale; the frontier mechanism — a conversion dose that
   does not tax the guard families — stays locally designed.

   **Addendum (2027-01-02 overnight pass):** the replay channel's
   prioritization fork is now priced — classic PER transplanted to LLM/VLM RL
   degrades the policy because stored priorities go stale under policy
   evolution, and a multiplicative exponential age decay grounded in
   effective-sample-size analysis is the first published rule that makes
   prioritized replay work, at 0.5B-7B incl. multi-step agentic tasks
   (Freshness-Aware PER, [arXiv:2604.16918](https://arxiv.org/abs/2604.16918),
   entry above) — the staleness wrapper any prioritized retention dose needs,
   beside MRPD's order-first one-pass and DyJR's eviction buffer;
   reads-breadth readouts remain unmeasured, so the R3 gate stays ours.

Sibling topics carried by the seed but out of scope here (awaiting their own notes): synthetic
task/environment generation and verifier quality (TraceGym [arXiv:2612.23755](https://arxiv.org/abs/2612.23755),
ScaleEnv [arXiv:2602.06820](https://arxiv.org/abs/2602.06820), IFBench
[arXiv:2507.02833](https://arxiv.org/abs/2507.02833)), rare-success hint and start-state curricula
(PSP, Depth Before Breadth, Where-to-Start
[arXiv:2610.19349](https://arxiv.org/abs/2610.19349)), turn-level credit assignment (GiGPO
[arXiv:2505.10978](https://arxiv.org/abs/2505.10978), StaGPO [arXiv:2610.24294](https://arxiv.org/abs/2610.24294),
SCRL's span credit), and LoRA continuation/precision mechanics (ReLoRA lineage, BF16-merge rounding).
Where those intersect staging/curriculum, their IDs appear above. (PSP was promoted from this
sibling list to a full entry in the 2026-12-25 afternoon pass after the hint ruling; its compact
entry stays in the synthetic-data note.)

## Open questions / gaps

- **No clean staged-vs-single-stage ablation exists for ≤8B LoRA multi-turn agents.** PACE is the
  closest and confounds the curriculum with self-distillation; Environment Tuning confounds staging
  with hint removal. Our stage-2 arm needs a restart control (same start, unchanged pool) to isolate
  the data refresh. *(2026-12-24 evening: two partial datapoints added — A-RSI's refreshing-vs-static
  arms in multimodal QA and Learning at the Frontier's task-rewrite-vs-rubric-rewrite at 8B
  deep-research agents; neither is our scale/domain, so the restart-control arm remains ours to run.)*
  *(2026-12-25 midnight: the closest published staged-vs-joint ablation now exists — continual RLVR
  vs rerun multitask RLVR on Continual Reasoning Gym, where sequential training underperforms joint
  even with modest forgetting and only prompt replay closes the gap (arXiv:2608.18574) — but it is
  full-parameter text/visual reasoning, not agents at our scale.)*
  *(2026-12-25 morning: still true — GAS, Actor-Curator, ADS, and DFAR are single-pool or
  component-staging designs; the consolidation-schedule search surfaced no staged-vs-single arm
  at our scale.)*
  *(2026-12-25 afternoon: ACLArena (arXiv:2609.23989) is now the closest agent-scale study — a
  sequential multi-stage post-training pipeline with forgetting/generalization analyzed at model
  and token level and a routed-LoRA-expert repair recipe — but it compares integration paradigms
  (OPD, self-distilled fine-tuning, merging), not stage-vs-no-stage at fixed data, and is under
  review with scale unstated; the restart-control arm remains ours.)*
  *(2026-12-26 morning: ResearchTree (arXiv:2612.39702) is now the cleanest controlled
  staged-vs-mixed comparison anywhere — LoRA+GRPO at Qwen3.5-9B, matched trees/budget/seed, a
  pre-registered held-out readout, and a mixed-batch plateau with the batch-normalization
  diagnosis — but single-turn, tool-free, judge-scored; the multi-turn partial-credit
  restart-control arm remains ours.)*
  *(2026-12-27 overnight: re-searched staged/data-refresh designs — dated null; ResearchTree
  stays the nearest controlled ablation, and the restart-control arm at multi-turn partial
  credit remains ours.)*
  *(2026-12-27 evening: re-searched — dated null again; the newest curriculum postings are
  single-pool, self-evolving, or teacher-guided designs, and ResearchTree stays nearest.)*
  *(2026-12-28 evening: re-searched curriculum/staged postings via the arXiv API after the
  web-search backend rate-limited — dated null: the newest curriculum+GRPO postings are
  single-pool, adaptive-cadence, or multi-pool designs (a margin-aware decision-boundary
  curriculum for classification RLVR; a ZPD-tracked batch builder on visual sudoku; an
  EXP3-bandit leader over model pools), none a staged-vs-single ablation at agent scale;
  ResearchTree stays nearest, and the restart-control arm remains ours.)*
   *(2026-12-29 overnight: the consolidation fork's paradigm-level comparison now exists —
   To Mix or To Merge (arXiv:2602.12566, entry above) prices cross-domain interference
   small with reasoning-domain synergy across five domains including agents, and a
   BWT-guided scheduler beats both joint training and model merging (arXiv:2507.14783,
   entry above) — but neither is a stage-boundary ablation at ≤8B LoRA multi-turn
   partial credit; the restart-control arm remains ours.)*
   *(2026-12-29 morning: re-swept recent curriculum×GRPO/RLVR postings via the
   arXiv API (the web-search backend rate-limited again) — dated null: the
   newest posting in the space remains RLRS (2026-12-14, registered), and
   every other hit is registered or already left unregistered in earlier
   passes (MARPO, AdaC-GRPO, MGE-PO, KuaFu-Credit, VSR, Stackelberg); the
   restart-control arm remains ours.)*
   *(2026-12-29 evening: re-swept the same curriculum×GRPO/RLVR space via
   the arXiv API — dated null again: RLRS (2026-12-14) stays the newest
   on-lens posting, and the only unseen hits are self-evolving task
   generators (PhysEvolve, arXiv:2610.34921, excluded under the
   fixed-author constraint; ACE, arXiv:2612.40227, resurfaced and is
   cross-registered in the synthetic-data note), tech reports, and
   off-lens domains; the restart-control arm remains ours.)*
   *(2026-12-30 overnight: re-swept the same space plus the re-band/
   data-refresh vocabulary (re-banding, task/pool/data refresh) via the
   arXiv API after the web-search backend rate-limited again — dated
   null again: RLRS (2026-12-14) stays the newest on-lens posting (the
   round's only December movement is AdaC-GRPO v3 and MARPO, both
   already passed over off-lens), the refresh round's single on-lens hit
   is ArtRL (arXiv:2612.21970, registered in the synthetic-data note),
   and nothing is a staged-vs-single ablation at agent scale; the
   restart-control arm remains ours.)*
   *(2026-12-30 morning: re-swept the curriculum×GRPO/RLVR space plus a
   mastered/saturation vocabulary round via the arXiv API — dated null
   again on the ablation itself: the newest curriculum×GRPO posting is
   Twinkle (arXiv:2612.46397, already a compact in the synthetic-data
   note), and the round's on-lens finds (Save Your Saturated Data, RuACT,
   CASE, VisualReasoningGym — entries above) are recycling/repair/
   selection/refresh designs, none a staged-vs-single ablation at agent
   scale; the restart-control arm remains ours.)*
    *(2026-12-30 evening: re-swept the same space plus a scheduled/
    protected-dose vocabulary round via the arXiv API after the web-search
    backend rate-limited again — dated null again: the newest
    curriculum×GRPO postings remain the passed-over MARPO/OneModel/
    AdaC-GRPO v3, and the protected round returns only off-lens hits
    (quantum error correction, humanoid falling, a 2021 network-security
    paper); the restart-control arm remains ours.)*
    *(2026-12-31 overnight: re-swept the curriculum×RLVR space plus
    breadth/diversity vocabulary after the web-search backend rate-limited
    again — dated null on the ablation itself: the round's on-lens finds
    (Cog-DRIFT, RCEA, entries above) are a single-pool reformulation
    curriculum and an entropy diagnostic, none a staged-vs-single ablation
    at agent scale; the restart-control arm remains ours.)*
     *(2026-12-31 morning: re-swept the same space plus a newest-first
     curriculum-title sweep via the arXiv API — dated null again: nothing
     on-lens posted since the overnight pass (the newest titles are
     off-lens — combinatorial-optimization Ising decomposition, a grokking
     order/exposure/support disentanglement, ligand-design reward-entry
     timing, VLM self-evolution curriculum synthesis); the restart-control
     arm remains ours.)*
      *(2026-12-31 evening: re-swept via the arXiv API after the web-search
      backend rate-limited again — a "stage transition"×curriculum×RL round
      aimed at the locally measured stage-11 exchange read (what a targeted
      dose gains on its dosed families vs what it costs retained ones at a
      boundary), plus the standing curriculum×GRPO/RLVR sweep newest-first —
      dated null again: the exchange-rate round returns zero hits, so no
      published design prices a stage transition's conversion gains against
      its retention losses, and the sweep's newest on-lens posting remains
      Twinkle (2612.46397, registered as a compact in the synthetic-data
      note); the restart-control arm and the exchange-rate pricing stay
      ours.)*
      *(2027-01-01 overnight: re-swept curriculum/staged/exposure postings via
      web search — the round's two finds (arXiv:2602.14872, arXiv:2512.07783,
      entries above) are a training-dynamics theory and a controlled
      pretraining/RL interplay study, neither a staged-vs-single ablation at
      agent scale; the restart-control arm remains ours.)*
       *(2027-01-01 morning: re-swept the standing curriculum×GRPO/RLVR space
       via the arXiv API after the web-search backend rate-limited, plus a
       resume-vs-fresh-adapter training-form round prompted by the #E095
       form-null (fresh-LoRA training from the champion's base destroyed the
       model at lr 4e-5, so stage 12 routes to the resume form) — dated null
       again: nothing on-lens posted since the overnight pass (every sweep
       hit registered, previously passed over, or off-lens), and nothing
       publishes a fresh-adapter-vs-continued-adapter A/B under staged RL, so
       the restart-control arm and the resume-form re-band stay ours.)*
        *(2027-01-01 evening: re-swept via web search (the backend served
        every round this pass) — the standing curriculum sweep plus
        staged-vs-single, multi-teacher-staged-training, and
        resume-vs-fresh-restart rounds — dated null again: every hit
        registered, previously passed over, or off-lens, and nothing
        publishes a fresh-adapter-vs-continued-adapter A/B under staged
        RL, so the restart-control arm and the resume-form re-band stay
        ours.)*
         *(2027-01-02 overnight: re-swept staged-training postings
         via web search — dated null again: the round's staged hits
         are method papers and position pieces (an AAAI-40 two-stage
         action-entropy framework for LLM agents, snippet-verified
         only), none a staged-vs-single ablation at fixed data, and
         nothing publishes a fresh-adapter-vs-continued-adapter A/B
         under staged RL, so the restart-control arm, the resume-form
         re-band, and the exchange-rate pricing stay ours.)*
- **Curriculum selection under multi-assertion partial credit is unstudied.** Every filter (DAPO,
  VCRL, GRESO, MoPPS) assumes binary rewards; the zero-variance subset flips meaning for us (stuck ≠
  uninformative). No paper bands by pass rate *and* partial-credit mean/std jointly. *(2026-12-24
  evening: still true — Aperture and AVSPO are binary-reward too; MATCH's gated chain is the only
  partial-credit-aware credit design found, and it gates tool-call levels, not band selection.)*
  *(2026-12-25 midnight: still true for banding. Two adjacent datapoints — ComplexConstraints
  validates 10-40-criterion rubric rewards at 4B with agentic OOD transfer (arXiv:2606.09118), and
  NGU shows per-test rewards fail under uniform sampling on mixed-difficulty problems at standard
  GRPO (arXiv:2609.13443) — neither selects/bands by partial-credit statistics.)*
  *(2026-12-25 morning: still true — Actor-Curator and ADS select on binary-reward reasoning;
  DFAR stages reward components in a demo-free multi-step tool agent (arXiv:2612.31885) but
  bands nothing.)*
  *(2026-12-25 afternoon: still true — the entire hint/scaffold cluster ingested this pass (PSP,
  AutoScaffold, SAGE, HiLL, HINT, KnowRL, CGS, SKILL0, GATS) trains under binary or
  rubric-free verifiable rewards, and none bands or selects by partial-credit statistics.
  SAGE's hint-diversity mechanism is reward-shape-agnostic in principle but untested under pc.)*
  *(2026-12-26 morning: still true — TRUSTEE (arXiv:2604.17739) stages *verifier-criteria
  strictness* (five levels, ending in no-redundant-trials and efficiency) and ResearchTree
  (arXiv:2612.39702) stages by decomposition height, but both train under LLM-judged or ternary
  rewards; nothing bands by partial-credit statistics.)*
  *(2026-12-27 overnight: re-searched — dated null; still nothing bands or filters by
  partial-credit statistics.)*
  *(2026-12-27 evening: re-searched — dated null; the newest curriculum postings train
  under binary, rubric, or LLM-judged rewards.)*
  *(2026-12-28 evening: re-searched "partial credit" + curriculum directly — dated null:
  one arXiv hit in total (a verifier-precision study of rejection-sampling
  self-distillation, arXiv:2607.09709 — SFT-side and off-lens here), so still nothing
  bands or selects by partial-credit statistics.)*
  *(2026-12-29 morning: re-searched "partial credit" × curriculum/difficulty/band —
  dated null again: two hits total, a pre-registered SFT-vs-verifier-RL
  marginal-value study with a partial-credit programmatic verifier
  (arXiv:2611.07639, distillation/eval territory) and a VLM rubric-credit
  method (arXiv:2608.25580) — neither bands or selects by pc statistics.)*
   *(2026-12-29 evening: re-ran the "partial credit" × curriculum/banding/
   task-selection round — dated null again: the same two on-file hits
   (arXiv:2611.07639, arXiv:2607.09709) plus an LLM exam-grader study
   (arXiv:2609.29333, grader-side, off-lens); still nothing bands or
   selects by partial-credit statistics.)*
   *(2026-12-30 overnight: re-ran the same partial-credit round — dated
   null again: the two on-file hits (arXiv:2611.07639, arXiv:2607.09709)
   resurface beside fresh grader/benchmark entries (a geotechnical-FEM
   agent benchmark, arXiv:2612.09252, and an expert-authored SWE
   benchmark with weighted partial-credit graders, arXiv:2611.13246 —
   benchmarks-note territory if ingested anywhere); still nothing bands
   or selects training tasks by partial-credit statistics.)*
   *(2026-12-30 morning: the saturation round's nearest hit is now
   registered — RuACT (arXiv:2611.09597, entry above) repairs
   unreachable/saturated rubric criteria at Qwen3-4B via child
   decomposition, the first zero-variance repair defined under graded
   (rubric) rewards — but it repairs criteria inside the reward, not
   band selection over tasks; still nothing bands by partial-credit
   statistics.)*
    *(2026-12-30 evening: the round's nearest hit is now registered —
    DPG-Step (arXiv:2612.26885, entry above) stages training targets from
    the current policy's own continuous-score quantiles at base
    satisfaction rates down to 10^-6, the first self-calibrated threshold
    curriculum for the all-fail regime — but it stages the target under
    DPG, not band selection over tasks under GRPO; still nothing bands
    by partial-credit statistics.)*
    *(2026-12-31 overnight: dated null again on banding — the round's nearest
    new neighbor is a verifier-diversity instrument (arXiv:2612.29096:
    groups a code test suite's tests by the pass/fail columns they produce
    over twenty programs from a fixed checkpoint and counts distinct
    columns, the "effective constraint count" — "if no sampled program
    separates two tests, they state the same constraint"), which measures
    assertion redundancy under a fixed policy but does not band or select
    by partial-credit statistics; reward-design/synthetic-data territory
    if ingested anywhere.)*
     *(2026-12-31 morning: re-ran the "partial credit" × curriculum/banding/
     task-selection round — dated null again: three hits total, all
     previously judged (the pre-registered SFT-vs-verifier-RL marginal-value
     study, the LLM exam-grader study, The Verifier is the Curriculum);
     still nothing bands or selects training tasks by partial-credit
     statistics.)*
     *(2027-01-01 overnight: dated null again — nothing bands or selects
     training tasks by partial-credit statistics; the round's controlled
     interplay find (arXiv:2512.07783, entry above) confirms the
     edge-of-competence condition under fully controlled single-turn
     conditions but bands nothing.)*
      *(2027-01-01 evening: re-ran the partial-credit × banding/
      task-selection round via web search — dated null again: the
      round's hits are registered filters and off-lens grader-side
      entries; still nothing bands or selects training tasks by
      partial-credit statistics.)*
       *(2027-01-02 overnight: re-ran the graded-reward × banding/
       selection round via web search — dated null again: the round's
       graded-signal hits are reward-side or off-lens (a pc-reward
       search-agent recipe; a VLM puzzle curriculum banding by
       solution-space dispersion — hygiene below); still nothing bands
       or selects training tasks by partial-credit statistics.)*
- **Mastered-instantly rows now have a repair menu, but no published ship/drop rule.** The
  form-gate readouts (a family dropped at 20% bite because ~80% of its window rows master
  instantly under the champion) sit inside a menu whose members are each individually published
  with no published decision rule: retire-and-review (ScaleRL pass ≥0.9; GRESO; ReMind's repair
  window), down-weight-don't-drop (TraceGym full text: "a single solved group does not show
  that the decision has been learned"), re-instantiate harder (SWE-Carve, synthetic-data note),
  recycle with injected negatives (Save Your Saturated Data, entry above), decompose the
  saturated criterion (RuACT, entry above), or regenerate at the frontier from the same assets
  (VisualReasoningGym, entry above). Nothing publishes a family-level gate that chooses among
  them under partial credit — the ≥30-rows/≥30%-bite ship rule and its no-dose fallback stay
  locally designed. *(Raised 2026-12-30 morning pass.)*
  *(2026-12-31 morning: re-checked via the zero-variance sweep — dated null
  on the rule itself: the round's saturation-adjacent finds (adaptive
  temperature increase on all-correct residual prompts, arXiv:2511.04800;
  entropy-modulated direct rewarding of zero-variance groups, RL-ZVP,
  arXiv:2509.21880) are confirmatory to the registered recycle and
  de-zeroing menus, and nothing publishes a family-level ship/drop rule
  under partial credit.)*
  *(2027-01-01 overnight: re-checked the saturation/ship-drop vocabulary —
  dated null on the rule itself; the family-level gate stays locally
  designed.)*
   *(2027-01-01 evening: re-checked the mastery/saturation ship-drop
   vocabulary via web search — dated null again; the family-level gate
   stays locally designed.)*
    *(2027-01-02 overnight: re-checked the mastery/saturation
    ship-drop vocabulary — dated null again; the family-level gate
    stays locally designed.)*
- **Cadence and estimator for re-banding are open.** Per-step bandits are too noisy at 8 tasks/step;
  between-stage re-banding from whole-epoch stats is the practical default but is evaluated nowhere.
  DARE's importance-weighted co-evolution and 2506.05316's reference-set estimation are the two
  candidate estimators; both are untested on multi-turn agent tasks. *(2026-12-24 evening: Aperture
  is now a third candidate — probe-checkpoint split probability, validated at 1.7B/4B — and MATCH
  co-evolves band selection with the policy inside training; both binary-reward, so the
  partial-credit extension is still ours to build.)* *(2026-12-25 midnight: staleness evidence —
  rollouts stale by ≥256 updates stay informative under second-moment clipping (arXiv:2510.01161) —
  licenses whole-epoch-stat re-banding, and ReMind's repair-window principle (arXiv:2606.03087)
  pushes mastered-set *review* to per-epoch cadence, faster than our stage boundaries.)*
  *(2026-12-25 morning: the estimator set grew to six — GAS (arXiv:2612.00091) prices staleness
  by difficulty (hard levels 5.8 pts vs easy 0.6 at lag 32; lags ≤8 free under clipped ratios;
  keep-and-clip beats every stale-sample rejection rule, matching synchronous update-for-update
  at 1.9× speed), Actor-Curator (arXiv:2602.20532) replaces heuristic bandits with a learned
  policy-improvement curator (+28.6% rel. AIME2024, up to 80% speedup, regret guarantees under
  partial feedback), and ADS (arXiv:2606.22305) splits cadence across two timescales — slow
  family-level shares, fast per-task boundary tracking (+5.5% over GRPO, objective-agnostic).
  All binary-reward; the partial-credit multi-turn cadence build stays ours.)*
  *(2026-12-25 afternoon: the estimator set grew to seven, and the first puts diversity inside
  the selection objective — BMC (arXiv:2606.19750) frames sampling as a manifold-structured
  bandit (problems related through the policy's latent space; hierarchical task tree + Bayesian
  sampling) and shows difficulty-only prioritization loses to a productivity/diversity/utility
  tradeoff — the selection-side statement of our breadth-vs-conversion coupling; no headline
  numbers, single-turn reasoning.)*
  *(2026-12-26 morning: an eighth shape, generation-side this time — TRUSTEE
  (arXiv:2604.17739) moves an authoring-time difficulty dial ±3 per iteration on batch-average
  reward, with a 50% soft-curriculum probability of sampling dimensions randomly within the
  current difficulty; the selection-side estimator set stands at seven, and the partial-credit
  multi-turn cadence build stays ours.)*
  *(2026-12-26 evening: a ninth, non-parametric and fully model-driven — Prioritized Replay
  (arXiv:2601.02648) scores every problem by ω = p(1−p), the mean squared GRPO advantage
  computed from its own rollout history, with solved/unsolved pools retested round-robin every
  10 steps; single-author binary-reward proof-of-concept at Qwen2.5-7B with self-reported
  late-stage fluctuation, so the partial-credit multi-turn cadence build stays ours.)*
  *(2026-12-28 evening: re-searched — dated null for new estimator classes; the cadence
  machinery in the new postings (margin-aware decision-boundary prioritization, ZPD-tracked
  adaptive batches, EXP3 instruction-bandit leadership) is confirmatory to the registered
  nine plus the generation-side forms, in off-lens domains.)*
   *(2026-12-29 overnight: a tenth family — BWT-guided ordering (Omni-Thinker,
   arXiv:2507.14783, entry above): tasks ordered by measured accuracy backward transfer,
   +6.2% over joint training and +12.4% over model merging, with transfer-assumption
   planning of curriculum outcomes; ordering keyed to retention rather than difficulty,
   so the difficulty-sequencing null gains its first boundary condition. Hybrid
   binary/judge rewards, scale unstated — the partial-credit multi-turn cadence build
   stays ours.)*
- **No published curriculum mechanism controls epoch exposure per task family.** Uniform
  sampling inside a stage lets small families accumulate many epochs while large ones see a
  fraction of one, and nothing in this literature tracked or capped that until SDO
  (arXiv:2607.27273, entry above) — which is per-sample, efficiency-framed, and un-numbered.
  Nothing keys a sampling budget or exposure cap to family size, rotates data in the late phase
  of a stage, or schedules the replay/dose share across a stage's tail. *(2026-12-27 morning
  pass, raised by the stage-9 retention arm's late-phase collapse: mid-stage +1.1 n.s. → −5.2
  endpoint with training-side reward silent, small flip9 families at ~8.7/~16 epochs over the
  last 78 steps as the mechanism hypothesis, and the same-mix step-credit sibling (exp090) as
  the running isolation. Searched directly for epoch-exposure caps, per-family sampling
  budgets, family-size scheduling, late-phase data rotation, and replay-share scheduling —
  dated null on all but SDO's per-sample form. The family-size-keyed exposure budget a
  stage-10 redesign needs stays locally novel; per-row/per-family participation counts are the
  free instrument, loggable from mix assembly.)*
  *(2026-12-27 evening pass: re-searched exposure/allocation control — one genuine
  addition (arXiv:2612.09666, entry above): the filter-induced form of the drift
  (zero-variance handling concentrates updates on persistent rows "even when the nominal
  data mixture stays fixed"), a pre-RL persistence predictor (response demand), and an
  inverse-acceptance controller that holds the post-filter update mixture to a chosen
  target allocation (55-62% deviation reduction at comparable generation cost). It is
  per-query and binary-reward, so family-size-keyed budgets, late-phase rotation, and
  tail-of-stage replay-share scheduling remain unpublished and the family-keyed design
  stays locally novel.)*
  *(2026-12-28 pass: re-searched mid-run update-share drift measurement and control beyond
  the two registered mechanisms — "update mixture"/"update allocation"/"gradient mass"
  under GRPO/RL, and "effective task mixture" — dated null; PAC (arXiv:2608.30528)
  resurfaced and is confirmed registered, and the nearest new neighbor (gradient-mass
  purity routing, arXiv:2609.36724) is supervised multi-task router design, not RL
  training. Counting *update* shares post-filter (the 2612.09666 rule) stays the only
  published instrument; the family-keyed exposure budget remains locally novel.)*
   *(2026-12-28 morning pass: searched the dose-floor vocabulary directly — minimum
   dose/exposure/sample and dose-response alongside curriculum and RL, prompted by the exp092
   late-gain families launching under their ≥100-routed floors — dated null: the dose phrasing
   is owned by medical physics, and nothing publishes a minimum-dose requirement, a dose-floor
   estimator, or a launching-under-known-underpower protocol for curriculum task families; the
   ≥100-routed floors and their missed-floor fallback log stay locally designed.)*
   *(2026-12-28 evening pass: re-searched exposure/dose control — one nearest neighbor
   (TAR, arXiv:2610.24236, entry above): a retention dose activating on measured
   suppression of stored behaviors rather than a schedule — per-mode and reactive, not
   family-keyed; family-size-keyed budgets, late-phase rotation, and tail-of-stage
   scheduling remain unpublished and locally novel.)*
    *(2026-12-29 overnight pass: the nearest published form landed — RLRS
    (arXiv:2612.22677, entry above) allocates between head and tail domains by measured
    learning potential (against both size-proportional and uniform defaults),
    characterizes each domain's prompt-diversity/optimization dose response in
    controlled single-domain runs — the first published dose-floor-style probe — and
    prioritizes prompts by mean absolute rollout advantage, an estimator defined under
    graded rewards so the pc analogue exists. It is domain-granular VQA with no exposure
    caps, so per-family keying, late-phase rotation, and tail-of-stage scheduling
    remain unpublished and locally designed.)*
    *(2026-12-29 morning: re-swept allocation/exposure postings in the same API
    round — dated null; RLRS stays the newest and nearest published form, and
    nothing adds family-keyed exposure caps, late-phase rotation, tail-of-stage
    scheduling, or a minimum-dose estimator.)*
    *(2026-12-29 evening: searched the dose/exposure vocabulary directly
    (dose, exposure, minimum-effective × curriculum × GRPO/RLVR) — dated
    null on the exposure-cap and dose-floor opens: the round returns a
    multi-turn computer-use recipe controlling infeasible-task exposure at
    recipe level (EvoCUA-1.5, arXiv:2607.09773, hygiene below) and a
    June-2025 model-signal epoch selector (GAIN-RL, arXiv:2506.02281),
    neither family-keyed nor a dose-floor estimator; family-keyed caps,
    late-phase rotation, tail-of-stage scheduling, and minimum-dose floors
    remain unpublished and locally designed.)*
    *(2026-12-30 overnight: re-checked in the same API round — dated null
    again: no new allocation/exposure posting reaches the lens (the
    curriculum×GRPO sweep's newest hits are registered or off-lens);
    RLRS stays the nearest published form, and family-keyed caps,
    late-phase rotation, tail-of-stage scheduling, and minimum-dose
    floors remain unpublished and locally designed.)*
    *(2026-12-30 morning: re-checked in the same rounds — dated null
    again: nothing new on family-keyed caps, late-phase rotation,
    tail-of-stage scheduling, or minimum-dose floors, and RLRS stays the
    nearest published form.)*
     *(2026-12-30 evening: re-ran the dose/exposure vocabulary plus a
     protected-source round prompted by the live stage-11 mix — dated
     null again: the protected×curriculum×RL query returns three hits
     total, all off-lens; nothing publishes a protected-source share, a
     scheduled solved/unsolved retest under partial credit, or a
     family-keyed exposure cap, so the stage-11 SCHEDULED/PROTECTED
     shares stay locally designed.)*
    *(2026-12-31 overnight: re-checked in the same rounds — dated null
    again: nothing publishes a family-keyed exposure cap, a
    protected-source share, or a minimum-dose floor; RLRS
    (arXiv:2612.22677) stays the nearest published form, and the dose
    design stays locally run.)*
     *(2026-12-31 morning: re-checked in the same rounds — dated null again:
     the zero-variance and title sweeps return no allocation/exposure
     posting that reaches the lens; family-keyed caps, protected-source
     shares, and dose floors remain unpublished and locally designed.)*
     *(2027-01-01 overnight: the nearest published floor is now on record,
     pretraining-side — "contextual generalization requires minimal yet
     sufficient pre-training exposure, after which RL can reliably transfer"
     (arXiv:2512.07783, entry above); nothing keys a floor or exposure cap to
     curriculum task families during RL, so the family-keyed design stays
     locally novel.)*
- **Teacher/author-derived difficulty remains unvalidated as a learnability predictor** (our local
  ρ ≈ −0.2; no external replication). Worth one probe pass: correlate author-model solve stats with
  the trained policy's pass@8 on a held-out band.
- **Constraint ruling needed:** whether stronger-model-authored *hint pools* or boundary-guidance text
  count as task authoring (allowed) or distillation (excluded). Gates PSP-style frozen hint pools,
  boundary-aware-CRL-style guidance, and SCRL-style sub-task derivation. *(2026-12-24 evening: the
  queue grew — InScribe's verifier-informed teacher diagnosis in the training context, PBA's
  frozen-base correct evidence in prompts, and SIRI/RESCUE's own-trajectory distill/relabel channels
  all wait on the same ruling.)*
  *(2026-12-25 afternoon: RESOLVED for the hint arm — the human granted stronger-model-authored
  short hints in training prompts for probe-confirmed q≈0 families (eval prompts verbatim; every
  hint row ships a no-hint twin; no teacher tokens as training targets), with stage 8 composed
  as the breadth re-dose plus hint-pairs at 10-15% of the mix at composed odds 0.15-0.25.
  PSP-style refreshed hint pools, AutoScaffold-style adaptive revision, and
  boundary-aware-CRL-style guidance text are all legal under it — with the published caveat
  that refreshed/revised hints beat frozen pools (PSP full-text; AutoScaffold; SAGE). Still
  pending separately: SIRI/RESCUE own-trajectory distill/relabel channels, PBA frozen-base
  correct-evidence injection, and SCRL reference-derived sub-tasks.)*
  *(2026-12-30 morning: RuACT's reward-gated on-policy self-distillation
  (arXiv:2611.09597, entry above) joins the pending queue — its
  prompt-side rubric placement is the granted hint form; the
  distillation channel waits on the same ruling.)*
- **Stage-boundary refresh of synthetic task pools** (re-author tasks keyed to current-policy pass
  rates) has no clean paired ablation — TraceGym's controls are individually non-significant. Belongs
  to the task-synthesis note, but the stage-boundary trigger is designed here. *(2026-12-24 evening:
  A-RSI supplies the trigger design — training-log reward variation, no eval runs — and Learning at
  the Frontier the rewrite target — query and checks together, from retrieved evidence; a paired
  ablation at our scale still does not exist.)*
- **No published reward design unlocks credit specifically on q≈0 tasks.** MATCH's gated chain
  repairs credit leakage on wrong-tool calls; nothing shapes the reward to make a never-pass task's
  deciding sub-behavior visible to the group. Reward-side gating for q≈0 conversion remains ours to
  design and pre-register. *(2026-12-24.)* *(2026-12-25 morning: the closest published shape is now
  DFAR's staged reward-component ladder (arXiv:2612.31885) — crediting action executability and
  evidence relevance before answer correctness makes cold-start demo-free agentic RL trainable;
  but it stages components globally, not per-task on q≈0, so the per-task gating design stays
  ours.)*
  *(2026-12-25 afternoon: still true — the hint cluster repairs the *distribution* (which
  successes exist for the group to compare), not the *reward* (what a failed rollout earns);
  SCPO/DARS-style step credit stays the reward-side flank, routed to the reward-design pass.)*
- **q≈0 scaffold evidence is all ≥7B full-parameter** (InScribe 9B, RESCUE 7B/14B, SIRI 7B; SOAR's
  seed evidence 3B). None at 4B LoRA multi-turn partial credit, so the stage-8 lever ordering
  (relabel → author → diagnose) is inference from mechanisms, not a replicated recipe. *(2026-12-24.)*
  *(2026-12-25 afternoon: partially eased — the hint cluster adds small-scale datapoints (SAGE
  Qwen3-4B-Instruct +1.3; KnowRL 1.5B; PSP AppWorld at Qwen3-4B), but all are single-turn math or
  binary-reward agents at full parameter; the 4B/LoRA/multi-turn/partial-credit replication still
  does not exist, and the lever ordering now starts with hint-pairs.)*
  *(2026-12-30 morning: still true — the new small-scale datapoints (Save
  Your Saturated Data at Qwen3-1.7B/4B, RuACT at Qwen3-4B) are
  single-turn math/medical, not multi-turn partial-credit agents.)*
- **Published hint/scaffold curricula never run at our configuration.** Every hint-arm paper
  ingested this pass is single-turn math (SAGE, HiLL, HINT, KnowRL, CGS), binary-score agents
  (PSP, SKILL0, GATS), or distillation-based (GATS, Guided-OPD); none composes hint-pairs into a
  mixed partial-credit stage with no-hint twins, and none measures reads-style breadth or hint
  retirement dynamics under a composed mix. #E081 (stage-8 hint-pairs at 10-15%, composed odds
  0.15-0.25, breadth re-dose under the R3 gate) stays first-of-kind — now with published
  instruments to adapt: hint reliance (arXiv:2604.00698), Affinity (arXiv:2510.09388), on-policy
  per-item lift (arXiv:2604.02268), gap-adaptive retirement (arXiv:2609.37898), and
  AutoScaffold's revise-vs-freeze A/B (arXiv:2611.14515). *(Raised 2026-12-25 afternoon pass.)*
  *(2026-12-26 midnight pass: re-searched hint fading/withdrawal schedules and composed
  hint+breadth mixes — dated null: nothing new beyond the ingested cluster; withdrawal
  dynamics under a composed mix running beside a parallel no-hints control stay unmeasured
  anywhere, leaving the exp086/exp087 arm-vs-control read first-of-kind.)*
  *(2026-12-26 morning pass: re-searched composed-mix search-budget blowout and hint-overshoot
  designs — dated null on the blowout itself: no published analysis of turn-cap blowout under
  composed hint+breadth mixes (the nearest registered anchor, arXiv:2611.06483 in
  small-model-capacity.md, says multi-turn RL gains need the turn budget the blowout destroyed,
  but nothing studies the failure mode); the one new mechanism is PieceHint
  (arXiv:2604.15830): excessive/uniform hint provision reduces reasoning diversity and degrades
  pass@k, with difficulty-keyed dosage (zero hints on easy rows, "preserving exploration") and
  least-valuable-first per-row withdrawal as the published repair — dosage-and-withdrawal design
  inputs for the post-exp087 hint arm, still single-turn math at full parameter.)*
  *(2026-12-27 overnight pass: the routed lead landed as a full entry — Feedback Is Not a Free
  Lunch (arXiv:2612.36306) is the first matched multi-model evidence that sustained *truthful*
  auxiliary information narrows exploration breadth and lowers best-found scores, with a
  controlled dose-response (moderate guidance helps, strong guidance misses the better region)
  and a removal-recovers-exploration result that is the environment-channel form of the
  registered withdrawal schedules; with hints retired from stage 9 locally (prompt-crutch), it
  prices any future auxiliary-signal arm rather than the running build, and extends the
  PieceHint dosage warning from prompt-side solution content to evaluator-side diagnostics.)*
- **Retention is now a named optimization target, but no paper measures search breadth the way we
  do.** Correct-set turnover, primacy-bias forgetting, and entrance narrowing are published
  phenomena with published repairs (2026-12-25 midnight pass), yet every retention metric in that
  literature is pass@k, solution coverage, or benchmark accuracy — none tracks distinct-useful-reads
  breadth inside a multi-turn episode, and none of the repairs is validated in a multi-turn
  partial-credit agent. Our R3 readout (reads retention ≥ 0.9x) remains locally novel; the entrance
  study's first-action localization (arXiv:2608.29188) suggests instrumenting first-tool-call
  entropy alongside it. *(2026-12-25.)* *(2026-12-25 morning: the metric itself remains unmeasured
  anywhere, but its instrument layer now exists — per-sample 1→0/0→1 forgetting/backward-transfer
  counting across post-training stages (arXiv:2510.17776; task averages conflate the two
  directions), capability-level forgetting with robustness/default-behavior drift up to 80B
  (CapTrack, arXiv:2603.06610), and a useful-vs-spurious diversity direction from model
  representations (DiRL, arXiv:2606.10346). An assertion-level transition count plus a usefulness
  axis is assemblable from published parts; the assembled reads-retention readout stays locally
  novel.)*
  *(2026-12-25 afternoon: ACLArena (arXiv:2609.23989) adds the closest retention *analysis* —
  forgetting and generalization across sequential agent stages decomposed at model and token
  level — but it measures capability recovery, not distinct-reads breadth; the R3 readout stays
  locally novel.)*
  *(2026-12-26 midnight: re-searched enumeration/exploration guards under turn- or
  length-penalty shaping — dated null; no published instrument protects enumerative
  search breadth against penalty suppression (the entrance-narrowing mechanism,
  arXiv:2608.29188, remains the only ingested anchor), so a soft-cap enumeration
  guard stays locally novel.)*
  *(2026-12-26 evening: the retention dose itself gained its first published allocation rule
  and mechanics — MemRetain (arXiv:2612.30181) shows uniform retention replay squanders ~75%
  of its groups on identical cross-rollout scores and allocates the dose by predicted group
  variance (RL-trained dialogue-memory builders), and Prioritized Replay (arXiv:2601.02648)
  retests solved rows on a scheduled round-robin, applying no gradient while the retested row
  stays solved — dose-allocation and conditional-dose templates for the stage-9 scheduled-dose
  design; neither measures reads-style breadth in a multi-turn partial-credit agent, so the R3
  readout stays locally novel.)*
  *(2026-12-27 overnight: re-searched retention-dose allocation and reversal-row (flip-style)
  curricula — dated null on both: nothing beyond MemRetain / Prioritized Replay / ReMind; the
  nearest new finds stayed off-lens (PURL arXiv:2612.39528 — classic continual-RL forgetting
  certificates; CADRE arXiv:2612.05022 — robotics curriculum-stall reward repair). The routed
  lead contributes a published *inference-time* breadth instrument (its Q: distinct new
  action-information dependencies explored beyond the seed) — adjacent to reads, not a
  stage-transition retention metric; R3 stays locally novel.)*
  *(2026-12-28 pass: the replay channel of the retention-dose menu is now published — MRPD
  (arXiv:2611.24059, entry above) replays stored own-policy training logs with recomputed
  policy gradients (the running #E089 arm's basis; log order dominates amount and rewards),
  DyJR (arXiv:2603.16157, entry above) names direct-replay-PG concentration and replaces it
  with regularization over a temporally proximal buffer, and EliteReplay (arXiv:2610.22290,
  entry above) keys the dose to breadth (distinct correct strategies retained). None
  measures reads-style breadth inside a multi-turn partial-credit episode, and none is a
  one-pass chronological retention dose over a peak window — the #E089 read stays
  first-of-kind, now against published supports and a published concentration caution.)*
   *(2026-12-28 morning pass: the consolidation menu's averaging channel gained its two
   missing members — a moving-recipient arithmetic showing weight averaging preserves
   recipient-only items that peer distillation forfeits as recipients mature (arXiv:2612.17722,
   entry above) and a recipe-level checkpoint-averaging deployment against late-stage
   diversity loss in a staged RL curriculum (arXiv:2508.03613, entry above). Neither measures
   reads-style breadth in a multi-turn partial-credit agent, and no averaging-vs-replay A/B
   exists — the R3 readout and the exp091-vs-blend-B ruling stay locally decided.)*
   *(2026-12-28 evening pass: the menu's optimizer side is now published (L-IPG,
   arXiv:2612.34288, entry above: per-layer entropy-orthogonal projection, no
   replay/reference), and within-run forgetting has its measurement+mechanism paper (AGN,
   arXiv:2612.11064, entry above: post-plateau timing, update-noise-variance law);
   neither measures reads-style breadth in a multi-turn episode (Pass@1 retention +
   unseen-domain transfer; single-turn mode diversity), so the R3 readout stays locally
   novel — now with a gradient-projection lever, a sampling-error-corrected transition
   counter, and a suppression trigger as further instrument templates.)*
    *(2026-12-29 overnight pass: the paradigm-level mix-vs-merge A/B is now published
    (arXiv:2602.12566, entry above) — cross-domain interference small, reasoning domains
    synergistic, an agent domain included — but it has no weighting axis, no replay arm,
    and no same-lineage sibling averaging, so the averaging-vs-replay A/B, the weight
    curve, and the reads-breadth readout stay locally decided.)*
    *(2026-12-29 morning: re-searched merging/averaging × RLVR for the weighting
    axis — dated null again: every on-lens hit is already registered (DESA,
    PSA, the sparsity curse, the moving-recipient arithmetic), and none
    selects parent weights for merged same-lineage checkpoints; the weight
    curve stays locally run.)*
    *(2026-12-31 overnight: the instrument layer gained its reward-conditioned
    member — RCEA (arXiv:2611.09448, entry above) conditions entropy on
    verifier outcome and "measures correct-solution-mode retention", the
    published quantity nearest the reads gate, and finds "every reportable
    trained endpoint exhibits some contraction in independently audited
    correct-solution-mode breadth" — but it is single-turn entropy, not
    distinct-reads breadth inside a multi-turn episode, so the R3 readout
    stays locally novel. The conversion side gained its first
    pass@k-raising datapoint (Cog-DRIFT, arXiv:2604.04767, entry above),
    still single-turn; the dose-breadth frontier mechanism at agent scale
    remains unpublished and locally designed.)*
     *(2027-01-02 overnight: the replay channel gained its staleness
     rule — stored PER priorities go stale under policy evolution, and
     standard PER degrades LLM/VLM RL until a multiplicative
     exponential age decay grounded in effective-sample-size analysis
     makes prioritized replay work at 0.5B-7B incl. multi-step agentic
     tasks (arXiv:2604.16918, entry above) — a caution for the
     registered prioritized/retest members and a wrapper knob for any
     future prioritized dose; still nothing measures reads-style
     breadth in a multi-turn partial-credit episode, so the R3 readout
     stays locally novel.)*
- **Unverified this pass, verify next:** PACE's full-text numbers (abstract has none); Tool-R0 beyond
  its search snippet; blog-sourced numbers (POLARIS, ProRL v2, LoRA Without Regret, DeepSWE) were
  never arXiv-checkable; seed full-text numbers above were last verified 2026-12-19. Evening-pass
  additions, all abstract-verified only: AVSPO's virtual-sample mechanism; A-RSI's refresh-arm
  numbers (search-snippet); Learning at the Frontier's effect sizes (preprint, 2026-12-23); pass@k
  inversion (single-author preprint — treat as hypothesis); TSR (toy domains, workshop).
  *(2026-12-25 midnight pass: all twelve new entries are abstract-verified; full-text caveats —
  ReMind's method name came from the paper HTML (arXiv:2606.03087); the entrance study is a
  two-author preprint (arXiv:2608.29188); CPR's model scale is unstated in the abstract
  (arXiv:2608.18574); NGU needs the full text for its off-policy robustness details
  (arXiv:2609.13443).)*
  *(2026-12-25 morning pass: all seven new entries are abstract-verified only. Caveats — GAS is a
  single-author preprint auditing its own proposal (348-run rigor, but one group); Actor-Curator's
  curator-training cost at small pool scales is unstated; ADS's cluster machinery is single-turn
  reasoning; DFAR's numbers are backbone-relative averages (AAAI 2027 accepted, vision-doc QA);
  DiRL's representation direction is untested under LoRA; 2510.17776's chance-adjusted variants
  cover multiple-choice; CapTrack's taxonomy is SFT-heavy post-training, not staged RL.)*
  *(2026-12-25 afternoon pass: all thirteen new entries are abstract-verified. Full-text caveats —
  CGS's scaffold channel (prompt context vs loss) is abstract-ambiguous, and only the prompt-side
  reading is legal under the ruling, so verify before citing its mechanism; HiLL's abstract
  carries no numbers; AutoScaffold's reward types and parameterization are unstated; BMC reports
  no headline numbers; 2612.08005 is single-author on Countdown/RLOO with scale unstated;
  ACLArena is under review with scale unstated; GATS and Guided-OPD are distillation-based
  (excluded as methods, designs transferred); SKILL0's skills are structured packages, not short
  hints; PSP's full-text numbers inherit the seed's 2026-12-19 verification.)*
  *(2026-12-26 morning pass: all three new entries are abstract-verified, and TRUSTEE (v5) and
  ResearchTree (v1) are full-text-verified. Caveats — TRUSTEE's multi-turn evidence is weak
  (BFCL Multi-Turn 7.88 stateless / 1.00 stateful at Qwen3-8B-Base) and its verifier is
  LLM-simulated; ResearchTree ran one seed per method, its curriculum lead halves under the
  independent judge, and a resume bug discarded 16 of Curriculum RL's planned updates (against
  it); PieceHint's fixed-hint ablation number (60.8) is quoted from its appendix text, its
  hints are GPT-4-scored solution content (excluded as a form under our ruling), and LoRA is
  disabled in its config.)*
  *(2026-12-26 evening pass: both new entries are abstract-verified, and Prioritized Replay
  (2601.02648) is full-text-verified from the paper HTML — caveats: single-author, one seed,
  250-step proof-of-concept with the authors' own late-stage-fluctuation report, and its
  ω = p(1−p) priority presumes binary rewards (under partial credit the mean and the variance
  decouple); MemRetain's (2612.30181) SilF deltas (1.69/1.33/0.61 points) are abstract-quoted
  against its no-replay MemBuilder baseline in the dialogue-memory domain, and its replay
  groups are answerability checks, not partial-credit rollouts.)*
  *(2026-12-27 overnight pass: the one new entry (arXiv:2612.36306) is abstract- and
  full-text-verified; its matched-study numbers (5 higher / 8 lower / 2 unchanged; best-run
  breadth Q 110 → 42; refinement-vs-breadth ρ = −0.82; BO paired contrasts +0.089 [0.038,
  0.140] moderate vs −0.080 [−0.135, −0.026] strong; narrow-basin discovery 0/41 vs 36/41;
  removal beats retention on 7 of 8 fixed-history continuations) are quoted from the paper
  HTML. Search hygiene: βBPO (2612.38168) and Endogenous Forgetting (2611.35529) surfaced
  again and are confirmed already registered (small-model-capacity.md,
  distillation-and-warm-start.md); Refresh or Reweight (2612.02058) left unregistered —
  trainer-side async/quantized sampler-refresh mechanics, not task-data refresh; PURL
  (2612.39528) and CADRE (2612.05022) left unregistered as off-lens.)*
  *(2026-12-27 morning pass: the one new entry (SDO, 2607.27273) is abstract-verified only —
  no headline numbers, scale, or benchmarks in the abstract, per-sample rather than
  per-family, and an efficiency method rather than a collapse guard. Search hygiene: CERO
  (2606.05606) surfaced again and is confirmed already registered above; Backward Hint
  Annealing (2604.07747) left unregistered — its accuracy-keyed hint-exposure annealing plus
  per-question hint dropout (keeping no-hint rollouts throughout) is confirmatory to the
  registered withdrawal cluster (CGS 2612.30147, SKILL0 2604.02268, GATS 2609.37898,
  PieceHint 2604.15830), and its dropout rule is our no-hint-twin mandate; CGPO (2605.17807)
  left unregistered — text-to-image variance-keyed curriculum sampling with a
  proportional-fairness category calibration, off-lens domain and variance-keyed (the pc
  trap); CurateEvo (2607.06140) left unregistered — epoch-evolved executable curation for
  SFT+RL agents, same machinery family as the registered ArtRL/A-RSI refresh cluster;
  off-lens: Spurious Rewards Paradox (2601.11061, contamination mechanism), DIBA
  (2511.14045, RLVR membership auditing), DisCO (2505.12366, GRPO difficulty bias). Dated
  nulls: family-size-keyed exposure budgets, late-phase data rotation, tail-of-stage
  replay-share scheduling.)*
  *(2026-12-27 evening pass: the one new entry (arXiv:2612.09666) is abstract-verified
  (listing + abstract page); caveats — extended NeurIPS 2026 workshop paper, VLM domain,
  binary rewards, three seeds, one group. Search hygiene: Generative Curriculum Learning
  (2612.04319) left unregistered — writes the progression into synthetic pretraining data
  (SFT), the authoring-time-progression idea already registered via TRUSTEE; Unlocking the
  Unsolvable (2609.13997) left unregistered — teacher partial-trace curriculum is
  demonstration-shaped content excluded under the hint ruling, and its monotone-to-unguided
  withdrawal is confirmatory to CGS/SKILL0; PGB (2610.25704), ClosedLoopGaussian
  (2610.39056), and MGE-PO (2610.23245) left unregistered — cadence-estimator family
  members confirmatory to the registered set (gradient-clustered units, probe-paced band
  adjustment, entropy-keyed question weighting); VSR (2610.15888) left unregistered —
  variance-optimal allocation over replayed prefixes, the state-granularity form of the
  registered PACE-style partial-rollout pool, at toy-agent scale; KuaFu-Credit
  (2612.01942) left unregistered — turn-level credit with a penalty-weight curriculum,
  agentic-rl-methods territory; MTA-Zero (2610.33799), QbQ (2608.01522), and LURE
  (2608.21871) left unregistered — self-evolving task generation, excluded under the
  fixed-author constraint.)*
   *(2026-12-28 pass: all three new entries are abstract-verified from their arXiv pages.
   Caveats — MRPD consolidates per-domain experts into a student rather than dosing a single
   policy, and its PG-vs-distillation decomposition is abstract-level; DyJR (NeurIPS 2026
   accepted, with matched admission-objective comparisons and repeated runs) and
   EliteReplay leave model scale unstated in their abstracts; EliteReplay's replay loss on
   frozen-base-model solutions is constraint-gray (the SIRI/RESCUE own-trajectory ruling
   queue) and its domain is single-turn text-to-SQL. Search hygiene: PAC (2608.30528)
   resurfaced, confirmed registered above; gradient-mass-purity routing (2609.36724) left
   unregistered — supervised multi-task router design, not RL training; Honest Small
   Decision Models (2611.03755) left unregistered — SFT decision-model specialization
   collapse, off-lens; MTM (2610.01238) left unregistered — merge-time branch-mixture
   design, lora-peft territory; Cross-Source OPD (2612.06556) left unregistered —
   distillation-note territory (prompt source moves format-compliance behaviors); ZipRL
   (2605.28069) left unregistered — context-compression RL; Surface Cues (2611.26913) left
   unregistered — prompted numeric-format sensitivity in non-RL probing, not training
   degradation. Dated nulls: mid-run update-share drift measurement/control beyond
   SDO/2612.09666 (nothing further); numeric-format/value-fidelity degradation under RL
   training (leading zeros — nothing; the format-fidelity frame stays with the
   temporal-and-format gap in the index).)*
   *(2026-12-28 morning pass: both new entries are abstract-verified from their arXiv pages.
   Caveats — 2612.17722 is an 18-day-old two-author preprint composing a fixed update onto
   seed-peer recipients (its merging arm, not its direct-addition arm, is the local blend's
   shape), with domains and reward types unstated in the abstract; Goedel-Prover-V2's averaging
   contribution is unquantified in the abstract (checkpoint count, stage placement, and the
   averaging-vs-no-averaging delta await the full text), and its expert-iteration stages are
   constraint-gray under FULLY-RL. Search hygiene: Metrics-Weighted Averaging (2504.18580)
   surfaced and is confirmed already registered (distillation-and-warm-start.md); MaP
   (2510.09295) and ScheduleFree+ (2605.19095) left unregistered — pretraining-side checkpoint
   merging (evaluation smoothing; schedule-free theory), not RL consolidation; PreSO
   (2610.14001) left unregistered — OPSD self-distillation territory, distillation-note queue;
   SALSA (2411.01798) left unregistered — RLHF soup reference, off-window. Dated null:
   dose-floor/minimum-dose/underpowered-launch estimators for curriculum task families.)*
   *(2026-12-28 evening pass: all three new entries are abstract-verified from their arXiv
   pages. Caveats — L-IPG (2612.34288) is a seven-day-old three-author preprint with one
   training seed per configuration, parameterization unstated in the abstract, and
   single-turn binary-verifier tasks; its baselines are plain and KL-regularized GRPO, not
   any zero-variance-repaired variant. AGN (2612.11064) is 0.6B-1.7B math under Dr.
   GRPO/verl defaults; what "moves answers" concretely does to rollout groups, and how the
   Adam second-moment estimate is applied, need the full text before any local read. TAR
   (2610.24236) leaves its replay loss shape unspecified in the abstract (the same
   constraint-gray question as EliteReplay) and is single-turn math at Qwen2.5 scale; its
   code link is empty in the abstract page. Search hygiene: MARPO (2612.20757) and
   AdaC-GRPO (2610.13184) left unregistered — margin-aware classification RLVR and
   ZPD-tracked visual-sudoku curricula, off-lens domains confirmatory to the registered
   selection/cadence set; Stackelberg Alignment (2609.39076) left unregistered — EXP3
   instruction-bandit allocation over multi-LLM pools learning from preference signals,
   off-lens; "The Verifier is the Curriculum" (2607.09709) left unregistered —
   verifier-precision pricing in rejection-sampling self-distillation, SFT-side
   (synthetic-data/reward territory if ingested anywhere); OPDArena (2610.25651) left
   unregistered here — it studies learning and forgetting under on-policy distillation and
   finds students of RLVR-trained teachers retain prior capabilities where SFT-teacher
   students incur greater loss, distillation-note territory and directly relevant to the
   multi-teacher design routed there. Dated nulls: orthogonal/protected retention under
   sequential arms beyond L-IPG (the arXiv sweep's other hits are classic control/comms
   papers); partial-credit banding; staged-vs-single at our scale.)*
    *(2026-12-29 overnight pass: all three new entries are abstract-verified from their
    arXiv pages. Caveats — To Mix or To Merge (2602.12566) leaves models, scale, reward
    types, and the overall paradigm winner unstated in the abstract (the interference
    finding is quoted; v4 carries a released codebase, so the winner read is one full
    text away); Omni-Thinker (2507.14783) is a 2025-07 paper with scale and model
    families unstated, and its hybrid reward's LLM-as-judge preference half is
    constraint-excluded; RLRS (2612.22677) is vision-language VQA with reward type
    unstated and its dose-response characterization at domain granularity, not
    construct-family. Search hygiene: RcRL (2611.06244) left unregistered — a
    rubric-criteria curriculum combined with pairwise preferences in non-verifiable
    domains; preference-shaped objective (constraint-banned) and judge-based,
    confirmatory to the registered criteria-staging cluster (DFAR, TRUSTEE); ARMOR
    (2611.11771) left unregistered — RAG noise-robustness adaptive-curriculum
    meta-learning, off-lens; Replay on Demand (2609.40089) left unregistered — an
    emergent replay curriculum for continued *pretraining*, off-lens; Multi-Stage
    Evolutionary Model Merging (2601.06780) left unregistered — sentiment-specialist
    evolutionary merging, SFT-side, off-lens. Dated nulls: consolidation weighting
    axes (nothing publishes parent-weight selection for merged RLVR checkpoints — the
    weight curve stays locally run); averaging-vs-replay A/B (nothing new);
    partial-credit banding (nothing new).)*
    *(2026-12-29 morning pass: null — no entries added; the note holds at 77.
    Three arXiv API search rounds after the web-search backend rate-limited
    (a recent curriculum×GRPO/RLVR sweep; a "partial credit"×banding round; a
    merging/averaging×RLVR round); all descriptions quoted from the API
    abstracts fetched this pass. Search hygiene: COGENT (2612.30374) left
    unregistered — co-evolves a privileged-information generator with student
    feedback for on-policy self-distillation (outcome-calibrated hint
    selection with a multiplicative leakage-robustness ladder; the effective
    PI type shifts as student capability grows); its transfer channel is the
    OPSD channel whose ruling lives in
    [distillation-and-warm-start.md](distillation-and-warm-start.md), so it
    is a routed lead for the distillation pass, not an entry here. The
    verifier-RL marginal-value study (2611.07639) left unregistered — a
    pre-registered, fully reproducible SFT-vs-GRPO comparison on a
    partial-credit programmatic verifier where SFT dominates
    in-distribution and RL adds only under distribution shift; SFT-vs-RL
    regime-routing evidence for the distillation pass. ArgGYM (2609.38409)
    left unregistered — a procedural RLVR-compatible defeasible-reasoning
    environment with curriculum configurations, training Qwen3.5-4B;
    benchmarks/synthetic-data territory. Off-lens, left unregistered:
    TopoVerus (2611.13627, formal proof-repair curriculum), V-Rubrics
    (2608.25580, VLM rubric partial credit), OneModel (2612.16518,
    industrial query parsing), DLaR (2611.33962, latent-reasoning
    stochasticity curriculum), the document-extraction confidence
    curriculum (2611.30119), I2C-GRPO (2611.17534, DDoS-triage checklist
    rewards), and the data-centric financial post-training report
    (2609.10113). Dated nulls: staged-vs-single at our scale;
    partial-credit banding; family-keyed exposure caps and dose floors;
    consolidation weighting axes.)*
     *(2026-12-29 evening pass: null — no entries added; the note holds at
     77. Three arXiv API search rounds after the web-search backend
     rate-limited again (the standing curriculum×GRPO/RLVR sweep; a
     dose/exposure×curriculum round; a partial-credit×banding round); all
     descriptions quoted from the API abstracts fetched this pass. Search
     hygiene: the sample-efficiency framework study (2612.10086) left
     unregistered — its curriculum economics are confirmatory to the
     registered set (easy prompts cost "1.5x to 2.6x fewer tokens than
     mixed prompts, so skipping mastered prompts saves less compute than
     prompt counts suggest" — a pricing caveat for mastered/retention
     shares — and "medium-difficulty prompts remain near-optimal under
     variance-per-token curricula," the cost-normalized form of RIDGE's
     cost-divided sampling weight; single-turn math/coding, self-training
     framing), and its correlated-judge-false-positives finding is
     verification territory; EvoCUA-1.5 (2607.09773) left unregistered —
     a multi-turn computer-use RL recipe whose Dynamic Tri-Adaptive
     Curriculum "combines learnable tasks, difficult positive replay, and
     controlled infeasible-task exposure" with "policy-aware filtering and
     pass-rate calibration over verifiable synthesized tasks," all
     unisolated in the abstract and confirmatory to the registered
     exposure/replay clusters (recipe-level, imitation-prior pipeline,
     OSWorld scale above ours); GAIN-RL (2506.02281) left unregistered —
     angle-concentration per-epoch selection under GRPO against the
     "redundant exposure of identical queries under uniform data
     sampling," a June-2025 cadence-estimator member confirmatory to the
     registered set; PhysEvolve (2610.34921) left unregistered —
     verifier-grounded self-evolving task generation, excluded under the
     fixed-author constraint. Off-lens, left unregistered: the LLM
     exam-grader study (2609.29333), Granite Docling V2 (2611.37727),
     Dory1.0-4B (2611.03998), Option-GRPO (2611.23633, code-slop
     hierarchy), and the quantum-circuit optimizer (2611.35822). Dated
     nulls: staged-vs-single at our scale; partial-credit banding;
     family-keyed exposure caps and dose floors.)*
     *(2026-12-30 overnight pass: null — no entries added; the note
     holds at 77. Three arXiv API search rounds after the web-search
     backend rate-limited again (the standing curriculum×GRPO/RLVR
     sweep; a re-banding/task-refresh/pool-refresh/data-refresh round
     prompted by the live stage-11 re-band; the partial-credit ×
     curriculum/banding/task-selection round); all descriptions quoted
     from the API abstracts fetched this pass. Search hygiene: AdaC-GRPO
     (2610.13184, v3 2026-12-29) resurfaced and stays unregistered
     (ZPD-tracked visual-sudoku curriculum, off-lens, confirmatory to
     the registered cadence set); the refresh round's one adjacent
     unregistered shape — difficulty-stratified candidate pools
     refreshed during training under a signal-to-curvature score
     (2602.01207) — is offline preference optimization (constraint-
     banned, no group-relative structure); the partial-credit round's
     fresh hits are grader/benchmark entries (2612.09252, 2611.13246,
     2608.20521, 2607.02432 — benchmarks/grader territory if ingested
     anywhere). Dated nulls: staged-vs-single at our scale;
     partial-credit banding; family-keyed exposure caps and dose
     floors.)*
     *(2026-12-30 morning pass: four entries added; the note holds at 81.
     All four are abstract-verified (arXiv API sweeps plus the
     2612.06757 and 2612.24740 abstract pages); the web-search backend
     rate-limited again (429). Caveats — Save Your Saturated Data's
     negative-generation mechanism ("nudging the policy to generate
     'high-quality', incorrect solutions") needs the full text before
     any local build, and its evidence is single-turn math at
     Qwen3-1.7B/4B; RuACT's Teacher channel is reward-gated on-policy
     self-distillation (constraint-gray; only the prompt-side rubric
     placement is legal under the hint ruling) and its domain is
     medical QA; CASE leaves parameterization and per-domain
     decomposition unstated in the abstract (finance sits beside code
     and math at Qwen-3.5-9B) and its "verified intermediate problems"
     inherit the verifier-soundness gates; VisualReasoningGym is vision
     compositional QA at 8B with question composition via parametric
     reasoning programs — the dataset-machinery half routes to the
     synthetic-data pass. Search hygiene: TSC (2611.39369), RIDGE
     (2610.25330), Twinkle (2612.46397), SWE-Carve (2612.30583), and
     When the Loop Closes (2612.11854) resurfaced and are confirmed
     registered elsewhere (agentic-rl-methods, synthetic-data,
     small-model-capacity); PSRA (2609.33085) left unregistered —
     Bayesian sequential allocation over unguided vs
     strategy-conditioned arms with a preservation objective,
     confirmatory to SAGE's conditioning-variance plus TSC's
     pre-generation prediction; EPS (2609.15051) left unregistered —
     teacher rewrites of saturated/too-hard prompts that preserve task
     intent ("training-data refinement rather than output imitation"),
     confirmatory to Learning at the Frontier and the registered
     refresh cluster, MLLM domain; HeaPA (2601.22448) left unregistered
     — heap-based boundary sampling plus on-policy pool growth,
     confirmatory to Prioritized Replay/Aperture and the cadence set;
     GDRO (2601.19280) left unregistered — difficulty-group bandit
     sampling with compute-neutral rollout reallocation, confirmatory
     to Knapsack RL and the Matthew-effect cluster; RuCL (2602.21628)
     left unregistered — stratified rubric-weight curricula for VLMs,
     confirmatory to the criteria-staging cluster (DFAR, TRUSTEE) and
     off-lens; FrontierSD (2611.40408) left unregistered here —
     error-frontier localization with hindsight-rule self-distillation
     at Qwen3-1.7B/4B, a routed lead for the distillation pass;
     Video-HopChain (2609.25773) left unregistered — confidence-gated
     exploration on all-correct/all-incorrect groups, off-lens VLM
     domain, confirmatory to the registered conditioning repairs.
     Off-lens, left unregistered: the image-model variety-debt study
     (2612.44956), the RAG judge-gaming audit (2611.36485), the VLM
     safety-budget controller (2611.16628), the driving-QA Gemma study
     (2611.00828), the entropy-drift sign law (2610.34044), EPIG-Tree
     (2609.20004), DEEPO (2609.28570), the inverse-reasoning
     distillation paper (2610.18878), and Beyond Compression
     (2609.37066). Dated nulls: staged-vs-single at our scale;
     partial-credit banding; family-keyed exposure caps and dose
     floors.)*
      *(2026-12-30 evening pass: one entry added; the note holds at 82.
      The web-search backend rate-limited again (429); three arXiv API
      rounds (the standing curriculum×GRPO/RLVR sweep; a broad
      newest-first curriculum sweep; a scheduled/protected-dose
      vocabulary round prompted by the live stage-11 mix); all
      descriptions quoted from the API abstracts and the 2612.26885
      abstract page fetched this pass. Caveats — DPG-Step (2612.26885)
      is a 14-day-old preprint on single-turn constrained generation
      (lexical and classifier-scored personalization constraints) with
      distribution-approximation closeness as its metric, not task
      success; DPG is own-sample reweighted self-training, not
      group-relative RL. Search hygiene: OpenGradeBench (2612.46110)
      and EduGrade-All (2612.46072) left unregistered — K-12 grading
      benchmarks, benchmarks-note territory at most; ITG (2612.31934)
      left unregistered — preference-utility curriculum RL for
      personalization, preference-shaped objective (constraint-banned),
      off-lens; ACE (2612.40227) resurfaced and stays cross-registered
      in the synthetic-data note (self-evolving task generation,
      excluded under the fixed-author constraint); MARPO (2612.20757),
      OneModel (2612.16518), AdaC-GRPO v3 (2610.13184), KuaFu-Credit
      (2612.01942), DLaR (2611.33962), Option-GRPO (2611.23633), and
      PGB (2610.25704) resurfaced and stay passed over as previously
      judged. Dated nulls: staged-vs-single at our scale;
      partial-credit banding; family-keyed exposure caps,
      protected-source shares, and dose floors.)*
      *(2026-12-31 overnight pass: two entries added; the note holds at 84.
      The web-search backend rate-limited (429) again; five arXiv
      search-UI rounds (the standing curriculum×RLVR sweep; a
      curriculum×diversity×GRPO round; an RLVR×diversity sweep; a
      breadth×curriculum round; a difficulty×diversity×curriculum
      round), all descriptions quoted from the arXiv abstract pages
      fetched this pass. Caveats —
      Cog-DRIFT (2604.04767) leaves model scale unstated in the abstract
      (two model families, six reasoning benchmarks) and its
      reformulation-authoring details need the full text before any local
      build; RCEA (2611.09448) is a diagnostic with binary verifier
      outcomes at two unstated scales. Search hygiene: PICO (2610.36849)
      left unregistered — its policy-compatible expert-guided joint
      decoding for all-fail groups is expert-data-based
      (constraint-excluded as a method), and its transferable law (a
      hard-problem signal "must be both verifiably correct and
      sufficiently compatible with the current policy" or updates "decay
      into surface-level imitation rather than transferable reasoning")
      is confirmatory to PSP's gradient-cosine 0.09, HiLL's hint
      reliance, and Guided-OPD's compounding-drift warning; DeltaTTG
      (2610.17666) left unregistered — token-to-go progress meter
      redistributing advantages, agentic-rl-methods territory; RoAR
      (2610.34951) left unregistered — rollout-agreement reward for
      verified-correct rollouts, reward-design territory; the
      verifier-diversity instrument (2612.29096) left unregistered here
      (dated one-liner above; reward-design/synthetic-data territory);
      PATH (2608.26469) and AdaCuRL (2511.09478) left unregistered —
      curriculum-graph active learning and adaptive scheduling with
      revisitation, confirmatory to the registered allocation/cadence
      clusters; Limite 1B (2611.21646) left unregistered — from-scratch
      1B math tech report with KD+SFT+RLVR, off-lens; Compete Then
      Collaborate (2607.08255) left unregistered — teacher-competition
      data curation whose SFT-degradation finding is confirmatory to the
      distillation note; Twinkle (2612.46397), MARPO (2612.20757),
      AdaC-GRPO v3 (2610.13184), RcRL (2611.06244), Unlocking the
      Unsolvable (2609.13997), ArgGYM (2609.38409), QbQ (2608.01522),
      ROAM-GRPO (2611.25926), and the illusion-of-diversity paper
      (2611.15493) resurfaced and stay registered or passed over as
      previously judged. Dated nulls: staged-vs-single at our scale;
      partial-credit banding; family-keyed exposure caps,
      protected-source shares, and dose floors.)*
       *(2026-12-31 morning pass: null — no entries added; the note holds
       at 84. Five arXiv API search rounds after the web-search backend
       rate-limited again (the standing curriculum×GRPO sweep; a
       diversity×curriculum×reinforcement round aimed at the live
       dose-breadth question; the "partial credit" × curriculum/banding/
       task-selection round; a zero-variance × reinforcement round; a
       newest-first curriculum-title sweep); all descriptions quoted from
       the API abstracts fetched this pass. Search hygiene: the zero-
       variance round surfaced an unregistered de-zeroing cluster, all
       estimator- or distillation-side and left unregistered — RL-ZVP
       (2509.21880, ICLR 2026; entropy-modulated direct rewarding of
       zero-variance groups — the Sign-advantage/AVSPO family, binary
       rewards, agentic-rl-methods territory), ERPO (2511.04800; adaptive-
       temperature variance manufacture on all-correct residual prompts —
       a different paper from the registered AutoForge/ERPO 2512.22857,
       and confirmatory to Save Your Saturated Data's negative
       recycling), MDP-GRPO (2606.06058, ACL 2026; z-score-normalization
       pathology formalization under discrete multi-constraint rewards
       with dual-anchor/multi-temperature repairs), Prompt Replay
       (2603.21177; pass-rate-0.5-keyed prompt-only reuse, confirmatory
       to Prioritized Replay/VCRL/GRESO), EP-GRPO (2605.04960), CAST
       (2606.00172), and the steering-vector advantage repair
       (2610.40998, NeurIPS 2026) — credit-assignment/estimator territory
       owned by agentic-rl-methods.md; RSTG (2608.00782) and SKALD
       (2608.09826) — teacher-guided and skill-anchored de-zeroing
       through distillation channels, distillation-note territory;
       EmoGavel (2610.13353) — off-lens emotion-preference domain. LUA
       (2612.21273) left unregistered — curriculum-as-unit-test-selection:
       a learned informativeness score choosing which generated unit
       tests score RL rollouts, check-level selection beside the
       verifier-diversity instrument (2612.29096), verifier/reward-side
       territory; C-Vis (2612.15338) left unregistered — VLM
       self-evolution with autonomous curriculum synthesis, excluded
       under the fixed-author constraint; the grokking order/exposure/
       support disentanglement (2612.13412) left unregistered —
       algorithmic-task pretraining dynamics, off-lens. The
       diversity×curriculum round returns only registered or off-lens
       hits, so the dose-breadth frontier keeps exactly its two published
       edges (Cog-DRIFT's pass@k-raising reformulation, RCEA's
       outcome-conditioned breadth instrument) and the
       convert-without-breadth-loss mechanism at agent scale stays
       locally designed. Dated nulls: staged-vs-single at our scale;
       partial-credit banding; family-keyed exposure caps,
       protected-source shares, and dose floors.)*
        *(2026-12-31 evening pass: null — no entries added; the note holds
        at 84. The web-search backend rate-limited (429); four arXiv API
        search rounds (a "stage transition"×curriculum×RL round aimed at the
        locally measured stage-11 exchange read; the standing
        curriculum×GRPO/RLVR sweep, newest-first; a curriculum×retention
        round; a curriculum×trade-off×RL×LLM round), all descriptions quoted
        from the API abstracts fetched this pass. The exchange-rate round
        returns zero hits — no published design prices a stage transition's
        conversion gains against its retention losses — and the standing
        sweep's newest on-lens posting remains Twinkle (2612.46397,
        registered as a compact in the synthetic-data note), with everything
        else registered or previously passed over (RLRS, TSC, RIDGE, StaGPO;
        MARPO, OneModel, KuaFu-Credit, DLaR, PGB, MGE-PO, VSR,
        ClosedLoopGaussian, PhysEvolve, MTA-Zero). Search hygiene: KGPS
        (2607.27610) left unregistered — its Kalman-filtered latent
        success-rate tracking with process noise coupled to the magnitude of
        policy updates, plus posterior-expected-utility selection with
        uncertain-prompt revisits (rollout-free; DeepSeek-R1-Distill-7B
        math/planning/geometry), is confirmatory to the registered
        cadence/selection set (ARCUS's Kalman-filtered per-prompt tracking,
        2609.38018 in agentic-rl-methods.md; Aperture's split prior; GAS's
        difficulty-conditioned staleness pricing) and single-turn
        binary-reward, so the partial-credit cadence build stays ours; SPEAR
        (2509.22601) resurfaced and stays registered in the distillation
        note (self-imitation buffer, constraint-gray); the rounds' remaining
        hits are off-lens — KernelZero (2609.33074), a self-evolving
        proposer-coder co-training framework, excluded under the fixed-author
        constraint; VI-CuRL (2602.12579), confidence-first verifier-free
        selection; GRAB (2604.04415), video multi-objective balancing;
        BACM-RL (2604.01664), context-budget compression; INS-S1
        (2603.14463), SFT+RLAIF recipe; MemSifter (2603.03379), memory
        retrieval; ChipSeek (2507.04736), EDA; LT-OPD (2609.32353),
        token-compression OPD; TMS (2602.03073), reward-free SFT; LegalOne
        (2602.00642), mid-training recipe; classic multi-task RL forgetting
        (2503.01941) — and AMFT (2508.06944) is withdrawn under an
        academic-misconduct investigation. The dose-breadth frontier keeps
        exactly its two published edges (Cog-DRIFT, RCEA), so the
        exchange-rate pricing and the convert-without-breadth-loss mechanism
        at agent scale stay locally designed. Dated nulls: staged-vs-single
        at our scale; partial-credit banding; family-keyed exposure caps,
        protected-source shares, and dose floors.)*
         *(2027-01-01 overnight pass: two entries added; the note holds at 86.
         Web search worked this round (three rounds: the standing curriculum
         sweep plus a December-2026 check; an exposure/dose-floor and
         saturation/ship-drop round; a re-banding/spectrum-smoothness round);
         all descriptions quoted from the arXiv abstract pages fetched this
         pass. Caveats — 2602.14872 is an ICML 2026 full-version theory paper
         (v3 2026-06-29) whose real-model RLVR runs leave scale,
         parameterization, and reward shape unstated in the abstract, with a
         Fourier-analysis treatment of single-turn compositional tasks;
         2512.07783 (v1 2025-12-08) is synthetic single-turn compositional
         reasoning, and its mid-training finding concerns the base model's
         construction, outside a post-training-only constraint. Search
         hygiene: Anticipating the Consequences of Curriculum Decisions
         (2610.04604) left unregistered — joins online learning-progress
         estimates with LLM-informed estimates of downstream benefit and
         current-progress likelihood for automatic curricula in classic RL
         (Craftax, 256 textual goals), off-lens domain and confirmatory to
         the registered cadence/selection estimators (Actor-Curator's
         expected-policy-improvement objective); Training Foundation Models
         with a Single Algorithm (2610.40564) left unregistered — a
         likelihood-based unification placing pretraining/SFT/RL under one
         trainer over mixed static+RL-generated data with "conventional
         staged training as a special case", SFT-including so
         constraint-excluded as a method and pretraining-lifecycle scale,
         off-lens for difficulty-band staging; Learning on the Job
         (2510.04786) left unregistered — test-time curriculum assembly for
         targeted RL at deployment, off-lens (search-snippet-level only); the
         reverse-curriculum R3 study (2402.05808) left unregistered —
         pre-window (2024-02), start-state backtracking, confirmatory to the
         stepping-stone rung; RUA-R1 (2612.41437) resurfaced and stays
         cross-registered in the synthetic-data note; the rest of the round's
         hits are registered (2612.09666, 2610.38568, E2H, boundary-aware
         CRL, A Step Harder). Dated nulls: staged-vs-single at our scale;
         partial-credit banding; family-keyed exposure caps and dose floors;
         the family-level ship/drop rule; stage-transition exchange-rate
         pricing.)*
          *(2027-01-01 morning pass: null — no entries added; the note
          holds at 86. Three search rounds after the web-search backend
          rate-limited the first query (the standing curriculum×GRPO/RLVR
          sweep via the arXiv API, newest-first; a resume-vs-fresh-adapter
          training-form round; a warm-start-vs-fresh-restart round); all
          descriptions quoted from the API abstracts and the fetched
          abstract pages. Search hygiene: the training-form round returns
          nothing publishing a fresh-adapter-vs-continued-adapter A/B under
          staged RL — the registered anchors stand alone (the ReLoRA/COLA
          divergence for optimizer-reset-only restarts, the moving-recipient
          maturity law (arXiv:2612.17722, entry above), and ReAscent's
          re-init-and-inherit round (distillation note)), so the #E097
          resume-form re-band stays locally designed. Surfaced, left
          unregistered: arXiv:2610.32142 (an initialization-noise account
          of unstable asymmetric-LoRA learning rates — init-side SFT
          mechanics, lora-peft territory, not curriculum or RL).
          Resurfaced, confirmed registered or previously judged out:
          arXiv:2606.31813 (orthonormal LoRA initialization for RLVR —
          already routed to lora-peft territory in the distillation note's
          2026-12-25 hygiene block), arXiv:2606.09932 (SFT-to-RL plasticity
          rejuvenation — full entry in the distillation note),
          arXiv:2612.45686 (preemption-recovery infra), arXiv:2605.13405
          (pretraining-scale warmstarting, off-topic), arXiv:2612.11854
          (registered), and the standing sweep's passed-over set (MARPO,
          OneModel, AdaC-GRPO v3, DLaR, Option-GRPO, MGE-PO, PGB, VSR,
          KuaFu-Credit, Stackelberg, MTA-Zero). Off-lens: the 3D-MLLM
          functional-reasoning curriculum (2610.32262), the quantum-circuit
          optimizer (2611.35822), the Olmo-3 checkpoint study (2612.33300),
          and decision-focused reward-cost RL (2611.25597). The sweep's
          newest on-lens postings remain the overnight pass's two entries.
          Dated nulls: staged-vs-single at our scale; partial-credit
          banding; family-keyed exposure caps, protected-source shares,
          and dose floors; the family-level ship/drop rule;
          stage-transition exchange-rate pricing; the
          resume-vs-fresh-adapter form A/B.)*
           *(2027-01-01 evening pass: null — no entries added; the note
           holds at 86. Three web-search rounds (the standing curriculum
           sweep plus a December-2026 staged-training check and a
           staged-vs-single-ablation round; a fresh-vs-continued-adapter
           × multi-teacher-staged-training × mastery-ship-drop round; a
           resume-vs-fresh-restart × band-selection-under-graded-rewards
           round); all descriptions quoted from the search results and
           the fetched arXiv abstract pages. Search hygiene: TSR
           (2607.15587) left unregistered — transfer-selective replay
           for continual-SFT (a when-transfer-exists framework with
           zero-training task-signature selection and distillation-side
           stability), no RL or task-data staging, and the retention
           menu's replay channel already holds the RL-side members;
           μ-GRPO (2605.17570) left unregistered — its sequential
           "stages" are generation-optimization staleness batching
           (relaxed clipping plus negative-advantage veto, ~2×
           wall-clock at GRPO parity), the M2PO/GAS staleness cluster's
           lens, not task-data or difficulty staging. Resurfaced,
           confirmed registered or previously judged out: 2612.04319
           (Generative Curriculum Learning — passed over 2026-12-27
           evening: progression written into synthetic pretraining data,
           the authoring-time-progression idea already registered via
           TRUSTEE), 2610.04604 (Anticipating the Consequences of
           Curriculum Decisions — passed over 2027-01-01 overnight:
           classic-RL domain, confirmatory to the cadence/selection
           estimators), 2510.04786 (Learning on the Job — passed over
           2027-01-01 overnight: test-time curriculum assembly),
           2605.05802 (Selective Rollout — registered in
           agentic-rl-methods.md), 2504.03380 (Online Difficulty
           Filtering — seed entry above), 2602.14872 (entry above),
           2610.14921 (Representation Drift — registered in
           lora-peft-for-rl.md), 2607.25091 (small-scale RL robustness —
           full entry in small-model-capacity.md), 2604.09459 (the
           credit-assignment survey — full entry in
           agentic-rl-methods.md), 2611.33102 (RL recovered from own
           rollouts — held in the distillation note's hygiene chain),
           and 2607.07719 (ReCoLoRA — registered in lora-peft-for-rl.md).
           Off-lens: AgentSchool (2605.30144), the
           LLM-agents-for-education survey (2503.11733),
           continual-LoRA recommenders (2510.25093), in-context RL task
           inference (2612.32402), and Agent-RLVR (2506.11425,
           guidance-reward SWE training). The sweep's newest on-lens
           postings remain the overnight pass's two entries. Dated
           nulls: staged-vs-single at our scale; partial-credit banding;
           family-keyed exposure caps, protected-source shares, and dose
           floors; the family-level ship/drop rule; stage-transition
           exchange-rate pricing; the resume-vs-fresh-adapter form A/B.)*
            *(2027-01-02 overnight pass: one entry added; the note
            holds at 87. Three web-search rounds (the standing
            curriculum sweep plus a fresh-vs-continued-adapter round;
            a staged-training/data-refresh round plus a mastery
            ship-drop round plus a partial-credit band-selection
            round; a staged-method detail round plus a
            staged-vs-single/fresh-restart round); all descriptions
            quoted from the fetched arXiv abstract pages and search
            results. Caveats — Freshness-Aware PER (2604.16918)
            leaves its replayed updates' off-policy handling unstated
            in the abstract, reports relative percentage gains partly
            on toy suites (Sokoban, VLM FrozenLake beside NQ Search),
            and is v1 single-version with no seed count stated.
            Search hygiene: PuzzleCraft (2512.14944) left
            unregistered — exploration-aware curriculum for VLM
            puzzle-pretext RLVR (difficulty combined with
            solution-space dispersion to downweight collapsed prompt
            groups; puzzle rewards kept graded rather than flat or
            sparse, which "weakens group-relative learning signal"),
            off-lens domain, confirmatory to the registered
            cadence/selection cluster (BMC's diversity term, TAR's
            suppression trigger) with its graded reward on the reward
            side, not band selection under partial credit; RePro
            (2606.14302) left unregistered — retrospective
            progress-aware self-refinement (forward-then-reflect
            rollouts, self-generated progress differences) on
            WebShop/ALFWorld/Sokoban, step-credit/self-refinement
            territory owned by agentic-rl-methods.md, with an
            external-demonstration warmup that is constraint-gray;
            "When Instinct Guides and Insight Grounds" (AAAI-40
            two-stage action-entropy framework for LLM agents) left
            unregistered — snippet-verified only (the proceedings
            site bot-blocks fetches), a staged exploration-contraction
            method confirmatory to the registered entropy cluster
            (entrance narrowing, difficulty-conditioned entropy,
            L-IPG), not a staged-vs-single ablation; the long-horizon
            search-agent recipe (2510.24126) left unregistered — its
            "partial credit (+0.1 each)" reward structure and
            "behavioural bands" are reward-design territory, not
            banding by pc statistics (snippet-level only); SATURN
            (2505.16368) left unregistered — multi-stage SAT-task RL
            curriculum for math reasoning, confirmatory to the
            registered staged-recipe lineage, off-lens domain,
            snippet-level only; LLMZero (2606.18388) left
            unregistered — LLM-agent discovery of adaptive RL
            post-training strategies (LoRA throughout), harness/
            strategy-search territory, not task-data curriculum;
            ReLoRA (2606.02606, IEEE TSC) left unregistered —
            adapter-initialization knowledge reuse for evolving LLM
            services, lora-peft territory, unrelated to the
            registered optimizer-reset lineage (2307.05695); ActRe
            (act-before-reasoning, a two-stage web-agent RL
            framework) left unregistered — citation-level snippet
            only, a staged method, unverified. Resurfaced, confirmed
            registered or previously judged out: 2612.04319
            (Generative Curriculum Learning), 2610.13669 (A Step
            Harder, seed entry), 2607.07719 (ReCoLoRA), 2607.15587
            (TSR, ruled out 2027-01-01 evening), 2610.14921
            (Representation Drift), 2610.04604 (Anticipating
            Consequences), 2602.14872 (entry above) and 2604.09459
            (the credit-assignment survey, agentic-rl-methods note),
            2609.23989 (ACLArena), and RAGEN (2504.20073,
            agentic-rl-methods note). Dated nulls: staged-vs-single
            at our scale; partial-credit banding; family-keyed
            exposure caps, protected-source shares, and dose floors;
            the family-level ship/drop rule; stage-transition
            exchange-rate pricing; the fresh-vs-resumed-adapter form
            A/B.)*
- **Eval protocol gap:** no published paired-test protocol for per-assertion-type inference on a
  712-assertion benchmark; the memory-agent study motivates it but does not provide it.
