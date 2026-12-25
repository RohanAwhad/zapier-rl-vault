---
topic: Curriculum and staged RL — difficulty filtering, re-banding, stage-boundary data refresh
last_ingested: 2026-12-25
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
were ingested on 2026-12-24, in two same-day passes (the last eleven in the evening pass), except the
last twelve, ingested in the midnight pass on 2026-12-25 (routed from the zero-sum-reallocation loop
question), and the last seven, ingested in the morning pass on 2026-12-25 (gap-targeted: re-banding
cadence estimators, retention measurement, fresh agentic postings); every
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
   → (only if ruled legal) context diagnosis. The morning pass adds the reward-side rung: DFAR
   ([arXiv:2612.31885](https://arxiv.org/abs/2612.31885), new) stages reward components (action
   executability → evidence relevance → answer correctness) to bootstrap demonstration-free
   multi-step tool RL where final-answer-only rewards produce "invalid calls and inefficient
   exploration" — constraint-legal and agentic, though components stage globally across training
   rather than being gated per-task on q≈0.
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
  *(2026-12-25 midnight: the closest published staged-vs-joint ablation now exists — continual RLVR
  vs rerun multitask RLVR on Continual Reasoning Gym, where sequential training underperforms joint
  even with modest forgetting and only prompt replay closes the gap (arXiv:2608.18574) — but it is
  full-parameter text/visual reasoning, not agents at our scale.)*
  *(2026-12-25 morning: still true — GAS, Actor-Curator, ADS, and DFAR are single-pool or
  component-staging designs; the consolidation-schedule search surfaced no staged-vs-single arm
  at our scale.)*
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
  design and pre-register. *(2026-12-24.)* *(2026-12-25 morning: the closest published shape is now
  DFAR's staged reward-component ladder (arXiv:2612.31885) — crediting action executability and
  evidence relevance before answer correctness makes cold-start demo-free agentic RL trainable;
  but it stages components globally, not per-task on q≈0, so the per-task gating design stays
  ours.)*
- **q≈0 scaffold evidence is all ≥7B full-parameter** (InScribe 9B, RESCUE 7B/14B, SIRI 7B; SOAR's
  seed evidence 3B). None at 4B LoRA multi-turn partial credit, so the stage-8 lever ordering
  (relabel → author → diagnose) is inference from mechanisms, not a replicated recipe. *(2026-12-24.)*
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
- **Eval protocol gap:** no published paired-test protocol for per-assertion-type inference on a
  712-assertion benchmark; the memory-agent study motivates it but does not provide it.
