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
were ingested this pass (2026-12-24): every abstract-level number below was quoted from the arXiv
abstract page fetched this pass. Numbers labeled *seed full-text* appear in the paper body, not the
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
   Tuning switches on validation plateau + stable grad norm).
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
   reference set — the cheap way to band unseen rows).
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
   stage) are the constraint-clean levers — treated fully in the rare-success topic.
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
  the data refresh.
- **Curriculum selection under multi-assertion partial credit is unstudied.** Every filter (DAPO,
  VCRL, GRESO, MoPPS) assumes binary rewards; the zero-variance subset flips meaning for us (stuck ≠
  uninformative). No paper bands by pass rate *and* partial-credit mean/std jointly.
- **Cadence and estimator for re-banding are open.** Per-step bandits are too noisy at 8 tasks/step;
  between-stage re-banding from whole-epoch stats is the practical default but is evaluated nowhere.
  DARE's importance-weighted co-evolution and 2506.05316's reference-set estimation are the two
  candidate estimators; both are untested on multi-turn agent tasks.
- **Teacher/author-derived difficulty remains unvalidated as a learnability predictor** (our local
  ρ ≈ −0.2; no external replication). Worth one probe pass: correlate author-model solve stats with
  the trained policy's pass@8 on a held-out band.
- **Constraint ruling needed:** whether stronger-model-authored *hint pools* or boundary-guidance text
  count as task authoring (allowed) or distillation (excluded). Gates PSP-style frozen hint pools,
  boundary-aware-CRL-style guidance, and SCRL-style sub-task derivation.
- **Stage-boundary refresh of synthetic task pools** (re-author tasks keyed to current-policy pass
  rates) has no clean paired ablation — TraceGym's controls are individually non-significant. Belongs
  to the task-synthesis note, but the stage-boundary trigger is designed here.
- **Unverified this pass, verify next:** PACE's full-text numbers (abstract has none); Tool-R0 beyond
  its search snippet; blog-sourced numbers (POLARIS, ProRL v2, LoRA Without Regret, DeepSWE) were
  never arXiv-checkable; seed full-text numbers above were last verified 2026-12-19.
- **Eval protocol gap:** no published paired-test protocol for per-assertion-type inference on a
  712-assertion benchmark; the memory-agent study motivates it but does not provide it.
