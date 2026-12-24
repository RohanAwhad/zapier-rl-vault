---
topic: Curriculum and staged RL — difficulty filtering, re-banding, stage-boundary data refresh
last_ingested: 2026-12-24
seed: private loop literature note
---

# Curriculum and staged RL: difficulty filtering, re-banding, stage-boundary data refresh

**Project lens:** LoRA-tune Qwen3.5-4B (r16 on attention/MLP/GatedDeltaNet, lr 4e-5) with online GRPO on
GLM-5.3-authored synthetic AutomationBench-style finance tool-agent tasks; eval on the real 100-task /
712-assertion benchmark (per-task named tools, 25 turns, 8192-token per-turn cap). Fully-RL: no SFT, no
distillation, no preference tuning — stronger models only author/validate/filter tasks. Best 42.7% pass
(two-run nine-block) vs GLM-5.3 reference 59.0% single-run / 56.9% nine-block. Pain points: 42/100
never-pass "carrier" tasks (deciding rule lives in a message the request only alludes to),
restraint-vs-completion trade-off, deterministic single-check failures with zero GRPO variance,
search-breadth collapse (channels tried 3.19 → 1.56), entropy decay 0.46 → 0.31, eval noise ±5-10 pts
on single runs (paired nine-blocks for decisions).

**Provenance and verification status.** Entries marked **(seed)** carry over from the private loop's
literature analysis (2026-12-19; its numbers were checked against full texts there). Unmarked entries
were ingested on 2026-12-24, in two same-day passes (the last eleven in the evening pass); every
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
   into new scoring conditions — our carrier-task trap, manufactured by the fix itself).
2. **Difficulty is a property of the current policy; re-estimate it at every boundary.** Fixed
   difficulty estimates go stale under policy drift (DARE, new; A Step Harder), but prompt value is
   temporally consistent enough that last-epoch statistics suffice for *retiring mastered* tasks
   (GRESO). Author-model/teacher-derived difficulty is not validated anywhere as a learnability
   predictor, and our own probe data agrees (Spearman −0.15 to −0.19 vs base pass@8): band by the
   trained policy's own rollout history, and re-grade with an RL-trained checkpoint rather than the
   author model when a grader is involved (Magistral, [arXiv:2506.10910](https://arxiv.org/abs/2506.10910),
   seed full-text).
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
   way deterministic single-check failures stop zeroing whole groups.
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
   run it early, and track pass@k across stages, not only pass@1.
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
   → (only if ruled legal) context diagnosis.

Sibling topics carried by the seed but out of scope here (awaiting their own notes): synthetic
task/environment generation and verifier quality (TraceGym [arXiv:2612.23755](https://arxiv.org/abs/2612.23755),
ScaleEnv [arXiv:2602.06820](https://arxiv.org/abs/2602.06820), IFBench
[arXiv:2507.02833](https://arxiv.org/abs/2507.02833)), rare-success hint and start-state curricula
(PSP, Depth Before Breadth, Where-to-Start
[arXiv:2610.19349](https://arxiv.org/abs/2610.19349)), turn-level credit assignment (GiGPO
[arXiv:2505.10978](https://arxiv.org/abs/2505.10978), StaGPO [arXiv:2610.24294](https://arxiv.org/abs/2610.24294),
SCRL's span credit), and LoRA continuation/precision mechanics (ReLoRA lineage, BF16-merge rounding).
Where those intersect staging/curriculum, their IDs appear above.

## Open questions / gaps

- **No clean staged-vs-single-stage ablation exists for ≤8B LoRA multi-turn agents.** PACE is the
  closest and confounds the curriculum with self-distillation; Environment Tuning confounds staging
  with hint removal. Our stage-2 arm needs a restart control (same start, unchanged pool) to isolate
  the data refresh. *(2026-12-24 evening: two partial datapoints added — A-RSI's refreshing-vs-static
  arms in multimodal QA and Learning at the Frontier's task-rewrite-vs-rubric-rewrite at 8B
  deep-research agents; neither is our scale/domain, so the restart-control arm remains ours to run.)*
- **Curriculum selection under multi-assertion partial credit is unstudied.** Every filter (DAPO,
  VCRL, GRESO, MoPPS) assumes binary rewards; the zero-variance subset flips meaning for us (stuck ≠
  uninformative). No paper bands by pass rate *and* partial-credit mean/std jointly. *(2026-12-24
  evening: still true — Aperture and AVSPO are binary-reward too; MATCH's gated chain is the only
  partial-credit-aware credit design found, and it gates tool-call levels, not band selection.)*
- **Cadence and estimator for re-banding are open.** Per-step bandits are too noisy at 8 tasks/step;
  between-stage re-banding from whole-epoch stats is the practical default but is evaluated nowhere.
  DARE's importance-weighted co-evolution and 2506.05316's reference-set estimation are the two
  candidate estimators; both are untested on multi-turn agent tasks. *(2026-12-24 evening: Aperture
  is now a third candidate — probe-checkpoint split probability, validated at 1.7B/4B — and MATCH
  co-evolves band selection with the policy inside training; both binary-reward, so the
  partial-credit extension is still ours to build.)*
- **Teacher/author-derived difficulty remains unvalidated as a learnability predictor** (our local
  ρ ≈ −0.2; no external replication). Worth one probe pass: correlate author-model solve stats with
  the trained policy's pass@8 on a held-out band.
- **Constraint ruling needed:** whether stronger-model-authored *hint pools* or boundary-guidance text
  count as task authoring (allowed) or distillation (excluded). Gates PSP-style frozen hint pools,
  boundary-aware-CRL-style guidance, and SCRL-style sub-task derivation. *(2026-12-24 evening: the
  queue grew — InScribe's verifier-informed teacher diagnosis in the training context, PBA's
  frozen-base correct evidence in prompts, and SIRI/RESCUE's own-trajectory distill/relabel channels
  all wait on the same ruling.)*
- **Stage-boundary refresh of synthetic task pools** (re-author tasks keyed to current-policy pass
  rates) has no clean paired ablation — TraceGym's controls are individually non-significant. Belongs
  to the task-synthesis note, but the stage-boundary trigger is designed here. *(2026-12-24 evening:
  A-RSI supplies the trigger design — training-log reward variation, no eval runs — and Learning at
  the Frontier the rewrite target — query and checks together, from retrieved evidence; a paired
  ablation at our scale still does not exist.)*
- **No published reward design unlocks credit specifically on q≈0 tasks.** MATCH's gated chain
  repairs credit leakage on wrong-tool calls; nothing shapes the reward to make a never-pass task's
  deciding sub-behavior visible to the group. Reward-side gating for q≈0 conversion remains ours to
  design and pre-register. *(2026-12-24.)*
- **q≈0 scaffold evidence is all ≥7B full-parameter** (InScribe 9B, RESCUE 7B/14B, SIRI 7B; SOAR's
  seed evidence 3B). None at 4B LoRA multi-turn partial credit, so the stage-8 lever ordering
  (relabel → author → diagnose) is inference from mechanisms, not a replicated recipe. *(2026-12-24.)*
- **Unverified this pass, verify next:** PACE's full-text numbers (abstract has none); Tool-R0 beyond
  its search snippet; blog-sourced numbers (POLARIS, ProRL v2, LoRA Without Regret, DeepSWE) were
  never arXiv-checkable; seed full-text numbers above were last verified 2026-12-19. Evening-pass
  additions, all abstract-verified only: AVSPO's virtual-sample mechanism; A-RSI's refresh-arm
  numbers (search-snippet); Learning at the Frontier's effect sizes (preprint, 2026-12-23); pass@k
  inversion (single-author preprint — treat as hypothesis); TSR (toy domains, workshop).
- **Eval protocol gap:** no published paired-test protocol for per-assertion-type inference on a
  712-assertion benchmark; the memory-agent study motivates it but does not provide it.
