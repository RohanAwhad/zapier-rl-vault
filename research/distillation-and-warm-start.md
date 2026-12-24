---
topic: Distillation and warm-start for RL: when SFT-first helps and when RL erases it
last_ingested: 2026-12-24
seed: none
---

# Distillation and warm-start for RL: when SFT-first helps and when RL erases it

**Project lens:** Fully-RL training of Qwen3.5-4B (LoRA r16, online GRPO via prime-rl) on
GLM-5.3-authored synthetic AutomationBench-style finance tool-agent tasks, evaluated on the
real 100-task / 712-assertion benchmark (per-task named tool surfaces, 25 turns). No SFT, no
distillation, no preference tuning — stronger models may only author/validate/filter tasks.
Current best 42.7% pass (two-run nine-block) vs GLM-5.3 reference 59.0% single-run / 56.9%
nine-block. Pain points this topic speaks to: 42/100 never-pass "carrier" tasks,
restraint-vs-completion trade-off, zero GRPO variance on deterministic single-check failures,
search-breadth collapse (3.19 → 1.56 channels tried), entropy decay (0.46 → 0.31), eval noise
(±5-10 pts single-run).

*Ingestion pass 2026-12-24, built from scratch (no seed note). Quotes and numbers are from the
arXiv abstract pages fetched this pass — full text where flagged — never from memory. See
Verification notes at the end.*

*Evening pass 2026-12-24 (second same-day pass): twelve further entries appended below the
original fifteen, each marked (evening) — same verification standard, abstract pages fetched
this pass; the OPD survey entry quotes its arXiv HTML (v3) directly and closes that gap item.
Search priorities: when RL erases vs preserves warm starts, teacher-free / feedback-conditioned
distillation variants for agents, and agentic evidence on the pass@k amplification-vs-learning
debate.*

## Papers

### DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv:2501.12948, 2025)

- **Takeaway:** Pure GRPO on DeepSeek-V3-Base — "we bypass the conventional supervised
  fine-tuning (SFT) phase before RL training" — lifts AIME 2024 pass@1 "from an initial 15.6%
  to 77.9%". Two full-text findings matter more to us than the headline: 7B-dense and 16B-MoE
  bases "consistently failed to yield meaningful improvements" under pure RL ("the
  effectiveness of reinforcement learning from base models is highly dependent on the
  underlying model capacity" — their gains came from 32B upward); and RL-only Qwen2.5-32B-Zero
  scored 47.0 AIME24 vs 72.6 for a student SFT'd on 800k R1-generated samples — "smaller
  models relying on the large-scale RL mentioned in this paper require enormous computational
  power and may not even achieve the performance of distillation."
- **Applies to us?** Yes — the load-bearing citation in both directions. It is the strongest
  published warning that our FULLY-RL constraint is the expensive path at small scale, and the
  strongest evidence that distillation transfers what RL cannot create. Counterweights: their
  domain is long-CoT math/coding, not multi-turn tool use; their final R1 pipeline still
  begins with a cold-start SFT stage ("we collect thousands of cold-start data"); and their
  distilled students never got an RL stage, so the distill-vs-RL comparison is confounded.

### SFT Memorizes, RL Generalizes: A Comparative Study of Foundation Model Post-training (arXiv:2501.17161, 2025)

- **Takeaway:** On GeneralPoints (arithmetic card game) and V-IRL (navigation), RL with
  outcome rewards "generalizes across both rule-based textual and visual variants" while
  "SFT, in contrast, tends to memorize training data and struggles to generalize
  out-of-distribution scenarios." The twist: "SFT remains essential for effective RL
  training; SFT stabilizes the model's output format, enabling subsequent RL to achieve its
  performance gains."
- **Applies to us?** Yes — the cleanest articulation of the division of labor we gave up:
  SFT buys format stability, RL buys generalization. In our stack, the partial-credit
  verifiable reward must do the stabilization SFT would do. It reframes our format-adjacent
  failures (epoch-timestamp decoding, deterministic single-check misses) as candidates for
  the missing format-stabilization stage rather than pure capability gaps.

### SFT or RL? An Early Investigation into Training R1-Like Reasoning Large Vision-Language Models (arXiv:2504.11468, 2025)

- **Takeaway:** "SFT can significantly undermine subsequent RL by inducing 'pseudo reasoning
  paths' imitated from expert models" — "prolonged, hesitant, less informative steps, and
  incorrect reasoning." While "SFT helps models learn reasoning formats, it often locks
  aligned models into imitative, rigid reasoning modes that impede further learning." Their
  RL-first model (VLAA-Thinker, Qwen2.5VL 3B base) led the 4B scale on the Open LMM Reasoning
  leaderboard, "surpassing the previous state-of-the-art by 1.8%."
- **Applies to us?** Yes — the best defense of the FULLY-RL constraint in this set: teacher
  traces (ours would be GLM-5.3's) teach format but can lock in imitative modes that block
  RL. Caveats: multimodal math reasoning, not tool agents; the documented harm came from
  imperfect expert traces — which our author-validate-filter task pipeline exists to control
  on the data side.

### Advancing Multimodal Reasoning: From Optimized Cold Start to Staged Reinforcement Learning (ReVisual-R1) (arXiv:2506.04207, 2025)

- **Takeaway:** Dissecting MLLM reasoning pipelines yields three findings: "Effective cold
  start initialization is critical" — "initializing with carefully selected text data alone
  can lead to performance surpassing many recent multimodal reasoning models, even before
  multimodal RL"; "Standard GRPO applied to multimodal RL suffers from gradient stagnation,
  which degrades training stability and performance"; and a later text-only RL phase
  "further enhances multimodal reasoning" (staged training balancing the two skills).
- **Applies to us?** Partially — the domain is multimodal perception, not tool agents, but
  two claims transfer: initialization choice can dominate the RL stage's contribution (so
  measure what our base snapshot already carries before crediting GRPO), and staged RL with
  phase-specific objectives works — support for our staged re-banding curriculum. "Gradient
  stagnation" in standard GRPO is an independent warning for our entropy decay.

### Tool-Star: Empowering LLM-Brained Multi-Tool Reasoner via Reinforcement Learning (arXiv:2505.16410, 2025)

- **Takeaway:** Multi-tool collaborative RL (six tool types) built on a two-stage recipe:
  "(1) cold-start fine-tuning, which guides LLMs to explore reasoning patterns via
  tool-invocation feedback; and (2) a multi-tool self-critic RL algorithm with hierarchical
  reward design." Tool-use data is synthesized via tool-integrated prompting with hint-based
  sampling, then quality-normalized and difficulty-classified "from easy to hard"; evaluated
  on 10+ benchmarks.
- **Applies to us?** Yes — the closest published pipeline to ours (multi-tool agent RL,
  difficulty-banded synthetic data, hierarchical/partial rewards). The gap is informative:
  their recipe seeds tool-use patterns with cold-start SFT before RL; whether their RL stage
  alone would work is not ablated in the abstract. Tool-Star is the natural external
  benchmark for "what is our RL missing without stage (1)."

### Beyond Two-Stage Training: Cooperative SFT and RL for LLM Reasoning (BRIDGE) (arXiv:2509.06948, 2025)

- **Takeaway:** Coupling SFT and RLVR in a single stage "can be counterproductive because
  supervised updates are not uniformly beneficial for reward optimization." BRIDGE lets "SFT
  learn to supervise RL by selectively transferring knowledge that improves reward
  optimization," with a low-rank adapter coordinating objectives via a "cooperative-gain
  signal... defined as the reward of joint SFT-RL training over an RL-only baseline." Across
  five math benchmarks it beats "two-stage cold start, naive mixing," and other baselines by
  "over three points average absolute improvement," with "more stable training dynamics" and
  robustness under noisy rewards.
- **Applies to us?** Conceptually yes, mechanically no (it trains SFT gradients). It supplies
  the right criterion for any future constraint relaxation: a supervised component earns its
  place only if it improves reward optimization over an RL-only baseline — measurable in our
  loop as a cooperative-gain metric, not imitation loss. Their coordinator being a LoRA
  adapter matches our parameterization.

### Understanding R1-Zero-Like Training: A Critical Perspective (Dr. GRPO) (arXiv:2503.20783, 2025)

- **Takeaway:** "DeepSeek-V3-Base already exhibit 'Aha moment', while Qwen2.5 base models
  demonstrate strong reasoning capabilities even without prompt templates, suggesting
  potential pretraining biases." They identify "an optimization bias in Group Relative Policy
  Optimization (GRPO), which artificially increases response length (especially for incorrect
  outputs)," fix it with Dr. GRPO, and reach "43.3% accuracy on AIME 2024 with a 7B base
  model."
- **Applies to us?** Yes, twice. (a) Qwen-family bases carry strong latent behaviors —
  before attributing our 12.7 → 42.7 to reward learning, measure base-model pass@k on the
  real benchmark; gains may be amplification of pretraining priors. (b) GRPO's length bias
  is a concrete candidate mechanism for our per-turn 8192-token cap pressure and entropy
  decay; Dr. GRPO's unbiased estimator is a drop-in algorithm change that respects the
  constraint.

### Spurious Rewards: Rethinking Training Signals in RLVR (arXiv:2506.10947, 2025)

- **Takeaway:** "RLVR training with GRPO improves MATH-500 performance for Qwen2.5-Math-7B
  by 21.4 percentage points using randomly assigned rewards, nearly matching the 29.1-point
  gain from ground-truth rewards." Mechanism: "GRPO exhibits a clipping bias from the clip
  term, which can amplify high-prior behaviors learned during pretraining even without
  informative rewards" — one such behavior's frequency rose "from 65 percent to over 90
  percent." The effect is family-dependent: spurious rewards "often fail to produce gains for
  other model families, such as Llama3 or OLMo2."
- **Applies to us?** Yes — uncomfortable and directly on our stack (Qwen student, GRPO).
  Implications: a meaningful share of our gain could be clipping-bias amplification of
  pretrained tool-call priors, so don't over-credit reward design; amplification is
  selection, not search — consistent with our search-breadth collapse (3.19 → 1.56) being
  the same mechanism narrowing onto a high-prior channel; and the effect is Qwen-specific,
  so conclusions don't transfer freely across families.

### Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? (arXiv:2504.13837, 2025)

- **Takeaway:** Probing pass@k at large k across model families, RL algorithms, and
  math/code/visual benchmarks: "While RLVR-trained models outperform their base models at
  small k (e.g., k = 1), the base models achieve a higher pass@k score when k is large" —
  reasoning is "bounded by the base model," and "six popular RLVR algorithms perform
  similarly and remain far from optimal in leveraging the potential of the base model."
  Contrast: "distillation can introduce new reasoning patterns from the teacher and genuinely
  expand the model's reasoning capabilities." They call for "improved RL paradigms, such as
  continual scaling and multi-turn agent-environment interaction."
- **Applies to us?** Yes — the central paper for this topic. It predicts our GRPO sharpens
  pass@1 within the base model's support but does not create what the base cannot sample;
  the 42/100 carrier tasks (deciding rule in an alluded-to message) are the live test of
  that boundary. Two nuances cut our way: their evidence is single-turn math/code, and their
  own prescription — multi-turn agent-environment RL — is exactly our setting. It is also
  the sharpest argument that a GLM-5.3 teacher could add what GRPO cannot, which our
  constraint declines for now.

### The Invisible Leash: Why RLVR May or May Not Escape Its Origin (arXiv:2507.14843, 2025)

- **Takeaway:** Introduces "empirical support dynamics," matching "verified successes
  question by question" to expose changes that "aggregate accuracy can conceal." Across the
  evaluated aggregates, "the shrinkage of observed support outweighs its expansion: more
  questions lose a verified success than gain one at the stated sampling budgets. These
  losses occur alongside gains in pass@1." "Some RLVR models increase average token-level
  entropy while reducing final-answer entropy." Net: RLVR "can make existing successes more
  reliable while losing access to other verified solutions."
- **Applies to us?** Yes — the methodological mirror of our paired nine-block protocol,
  pushed one level deeper: track per-task support (pass at a fixed sampling budget) across
  checkpoints, not just aggregate pass. If our checkpoints lose previously-passed tasks
  while gaining new ones, the leash is tightening and exploration interventions should
  precede new-task pursuit. Also the cleanest frame for restraint-vs-completion: support
  shrinkage is the cost side of pass@1 gains.

### DAPO: An Open-Source LLM Reinforcement Learning System at Scale (arXiv:2503.14476, 2025)

- **Takeaway (full text):** On Qwen2.5-32B, AIME24 avg@32 ablation: naive GRPO 30 →
  +Overlong Filtering 36 → +Clip-Higher 38 → +Soft Overlong Punishment 41 → +Token-level
  Loss 42 → +Dynamic Sampling (DAPO) 50, beating DeepSeek-R1-Zero-Qwen-32B's 47 "using 50%
  training steps." Dynamic Sampling exists because same-reward groups give zero advantage
  and zero gradient ("we keep sampling until the batch is fully filled with samples whose
  accuracy is neither 0 nor 1"). Clip-Higher (εhigh = 0.28 vs εlow = 0.2) counters entropy
  collapse; overlong filtering masks truncated samples because "a sound reasoning process can
  be penalized solely due to its excessive length." They also note training-set reward
  "often exhibits little correlation with the accuracy on the validation set."
- **Applies to us?** Yes — the most directly actionable paper in this pass, and none of its
  fixes touch the constraint. Dynamic sampling is the published answer to our zero-variance
  groups (they filter all-correct/all-wrong; ours are often all-wrong deterministic
  single-check failures — filter zero-variance groups, resample to fill the batch).
  Overlong filtering/shaping maps to our 8192-token per-turn cap. Clip-Higher is the
  standard countermeasure for entropy decay 0.46 → 0.31. The training-reward/validation
  divergence is a direct warning against reading re-banding band statistics as progress.

### On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes (GKD) (arXiv:2306.13649, 2023)

- **Takeaway:** Classic distillation suffers "distribution mismatch between output sequences
  seen during training and those generated by the student during inference." GKD instead
  "trains the student on its self-generated output sequences by leveraging feedback from the
  teacher on such sequences," supports flexible student-teacher losses, and "facilitates the
  seamless integration of distillation with RL fine-tuning (RLHF)." Demonstrated on
  summarization, translation, arithmetic reasoning, and task-agnostic instruction
  distillation.
- **Applies to us?** Boundary case. It is the mechanism any future relaxation would use —
  teacher feedback on student rollouts inside the RL loop rather than as a warm start;
  denser than outcome reward, which is exactly what carrier-task credit assignment lacks.
  Under the constraint as written, a GLM-5.3 teacher signal is out; the same scaffolding
  with environment feedback instead of a teacher becomes SDPO (below).

### Distilled Reinforcement Learning for LLM Post-training (arXiv:2607.17247, 2026)

- **Takeaway:** Diagnoses both poles: "RL relies on coarse-grained outcome supervision,
  resulting in difficult credit assignment and limited capability to acquire new knowledge,"
  while on-policy distillation "unconditionally matches teacher logits... similar teachers
  provide little new knowledge, while substantially different teachers often yield
  ineffective guidance." Distilled RL "integrates teacher supervision into the RL objective"
  (reverse importance sampling with clipping, negative sample reset, sequence-level geometric
  normalization) and "substantially outperforms standard RL and OPD in terms of both pass@1
  and pass@k" in within-family and cross-family distillation settings.
- **Applies to us?** Yes as design intel, not as immediate recipe. It is the strongest
  recent claim that teacher knowledge can enter through the RL objective itself — no
  warm-start SFT, RL stays the outer loop — including cross-family teacher/student setups.
  That is the published form a constraint relaxation would most plausibly take. Its
  diagnosis of outcome-only RL ("limited capability to acquire new knowledge") names our
  carrier-task wall precisely.

### Reinforcement Learning via Self-Distillation (SDPO) (arXiv:2601.20802, 2026)

- **Takeaway:** Scalar outcome rewards create "a severe credit-assignment bottleneck," while
  "many verifiable environments actually provide rich textual feedback, such as runtime
  errors or judge evaluations, that explain why an attempt failed." SDPO "treats the current
  model conditioned on feedback as a self-teacher and distills its feedback-informed
  next-token predictions back into the policy... without any external teacher or explicit
  reward model." "Across scientific reasoning, tool use, and competitive programming on
  LiveCodeBench v6, SDPO improves sample efficiency and final accuracy over strong RLVR
  baselines"; with scalar-only feedback it uses "successful rollouts as implicit feedback
  for failed attempts," and at test time matches "best-of-k sampling or multi-turn
  conversations" with "3x fewer attempts."
- **Applies to us?** Yes — the most constraint-compatible paper here: no SFT stage, no
  external teacher, no preference tuning; it restructures the RL loop around feedback we
  already log (712 assertions' worth of per-turn failure text). It is a candidate mechanism
  for the carrier tasks: feedback-conditioned self-distillation is a legal way to expand
  support that GRPO cannot sample. Caveats: our assertion feedback must be tokenizable into
  context (it is), and its evidence is short-horizon tasks, not 25-turn agent rollouts.

### Jump Start or False Start? A Theoretical and Empirical Evaluation of LLM-initialized Bandits (arXiv:2604.02527, 2026)

- **Takeaway:** Warm-starting bandits with LLM-generated preference data helps only when
  aligned: "warm-starting remains effective up to 30% corruption, loses its advantage around
  40%, and degrades performance beyond 50%," and "when there is systematic misalignment,
  even without added noise, LLM-generated priors can lead to higher regret than a cold-start
  bandit." They derive "a sufficient condition under which LLM-based warm starts are
  provably better than a cold-start bandit" and show "estimated alignment reliably tracks
  when warm-starting improves or degrades recommendation quality."
- **Applies to us?** Yes, by analogy — the only formal treatment here of when a stronger
  model's synthetic priors help vs actively hurt. Our GLM-5.3-authored task distribution is
  a prior over the real benchmark; the 42/100 never-pass set is where misalignment would
  concentrate. Transferable discipline: estimate task-level alignment between training bands
  and the real set, and expect warm-start (and reward-signal) value to flip to harm below
  some misalignment threshold — their numbers are bandit-specific, the threshold logic is
  not.

### Does RL Expand the Capability Boundary of LLM Agents? A PASS@(k,T) Analysis (arXiv:2604.14877, 2026) (evening)

- **Takeaway:** Introduces PASS@(k,T) — jointly varying sampling budget k and interaction
  depth T — to separate capability expansion from reliability improvement in agentic tool use.
  "Contrary to the static-reasoning result, tool-use RL genuinely enlarges the capability
  boundary: the RL agent's pass-curve pulls above the base model's and the gap widens at large
  k rather than converging." Expansion is "specific to compositional, sequential information
  gathering; on simpler tasks RL behaves as prior work predicts," and "under matched training
  data, supervised fine-tuning regresses the boundary on the same compositional tasks,
  isolating self-directed exploration as the causal factor." Mechanism: "RL reweights the base
  strategy distribution toward the subset whose downstream reasoning more often yields a
  correct answer, with the improvement concentrated on how the agent integrates retrieved
  information."
- **Applies to us?** Yes — the single most consequential counter-weight this pass to the
  amplification-only reading [2504.13837, 2507.14843]: in settings shaped like ours (multi-turn
  tool use, compositional sequential information gathering — the carrier-task structure), RL
  expanded support while SFT regressed it under matched data. Imports: (a) the never-pass pool
  is not presumptively outside RL's reach on task-structure grounds — the base-model pass@k
  probe stays decisive, but the prior on its outcome just improved; (b) a PASS@(k,T) readout
  (vary rollouts and turn depth jointly) is a cheap upgrade to our eval protocol. Caveats:
  abstract states neither model scale nor reward shape, and the SFT arm's data provenance is
  unstated — fetch full text before the SFT-regression claim becomes load-bearing.

### When Pass@k Crossovers Are Real — and Why: Paired Inference and the Markov Kernel of RLVR (arXiv:2609.22547, 2026) (evening)

- **Takeaway:** Statistical audit of the pass@k crossover: adjacent pass@k estimates share
  generations, so "pointwise error bars cannot establish a crossover." A prompt-level
  multiplier bootstrap with simultaneous confidence bands finds that among nine public RLVR
  checkpoints "only one narrowly meets this criterion before multiplicity adjustment," and
  "asymmetric truncation can create, mask, or reverse crossovers." Certified crossovers appear
  for two 1.5B models (k≈10-60) but "two 7B models show no supported loss." Mechanism:
  conditional dispersion depresses pass@k for k≥2; "RLVR improves hard prompts on average,
  while late-k loss comes from a 2%-3% minority of base-solved prompts collapsing onto a
  repeated modal wrong answer and resisting prefix rescue up to 4,096 tokens." In controlled
  same-base runs on 3,000 problems, "all four GRPO arms fall behind near k≈200 and remain
  behind through k=4096, while SFT stays significantly ahead throughout."
- **Applies to us?** Yes, twice. (a) Methodological: the planned base-model pass@k probe must
  use paired inference (prompt-level bootstrap, simultaneous bands) or it will over-read
  noise; the paired variance decomposition ("adding prompts improves power more than deeper
  sampling") sizes the probe. (b) Substantively: the 2-3% collapse-onto-modal-wrong-answer
  minority quantifies the leash mechanism at our scale class (certified at 1.5B, absent at
  7B). The same-base controlled finding that SFT stays ahead of GRPO at large k is the
  strongest published pro-SFT datapoint in this debate and is logged against the constraint —
  with the caveat that it is single-turn competition math, not agentic.

### When RL Fails after SFT: Rejuvenating Model Plasticity for Robust SFT-to-RL Handoff (arXiv:2606.09932, 2026) (evening)

- **Takeaway:** "Checkpoints with excessive SFT often show limited improvement during RL,"
  attributed to "the loss of model plasticity: the reduced ability of an SFT-initialized
  policy to be effectively reshaped by subsequent RL" — such models "tend to produce
  over-confident token distributions and exhibit sharp parameter landscapes, which make them
  harder to optimize in the RL stage." Their fix, Rejuvenation, "restores plasticity while
  preserving useful SFT-acquired priors" via "base-anchored model fusion" plus "targeted
  neuron reset," consistently improving RL on over-trained SFT models across math and
  agentic tasks.
- **Applies to us?** Yes — the mechanism vocabulary for the erasure question exp048 (#E035)
  raised: RL erased our distillation warm start and re-converged to the from-scratch optimum,
  the benign pole of this paper's failure mode (the init was not excessive enough to trap RL).
  Imports if the constraint is ever revisited: pre-register a plasticity check on the
  initialized policy (output confidence/entropy, landscape sharpness) — this paper predicts
  warm starts fail when they make the policy over-confident — and Rejuvenation's base-anchored
  fusion is the published repair if a warm start ever gets stuck. Neither touches the current
  fully-RL path.

### Endogenous Forgetting in RL Post-Training (arXiv:2611.35529, 2026) (evening)

- **Takeaway:** Defines "endogenous forgetting" — "a model loses previously accessible
  behaviors due to non-stationarity that arises because the evolving model determines the
  effective data distribution" — as a barrier to scaling on-policy RL. Controlled isolation:
  supervised learning on an RL run's own successful traces "in temporal order leads to
  substantially more forgetting and lower solution coverage than training with a shuffled
  order." Mitigation: successful-trajectory replay "reduces forgetting and prompt-level
  performance oscillations, achieves comparable or higher final pass@1, and substantially
  improves solution coverage relative to standard RL."
- **Applies to us?** Yes — the general mechanism behind support shrinkage [2507.14843] and our
  exp048 erasure: the policy's own evolution re-determines its data distribution, so
  previously accessible behaviors drop out of visited states. Replay of the model's own
  successful rollouts is the constraint-adjacent repair (no teacher tokens; traces are
  self-generated) — but it is mechanically supervised learning on trajectories, so it needs
  the same explicit ruling the vault gave prefix replay: does self-trace replay inside the RL
  loop count as SFT under the constraint? The temporal-order confound (in-order replay forgets
  more than shuffled) is an implementation gotcha to pre-register. Abstract reports reasoning
  tasks only, no agentic evidence.

### ASTER: Agentic Scaling with Tool-integrated Extended Reasoning (arXiv:2602.01204, 2026) (evening)

- **Takeaway:** Names "interaction collapse" in tool-integrated-reasoning RL: models "fail to
  sustain multi-turn tool usage, instead degenerating into heavy internal reasoning with only
  trivial, post-hoc code verification." Systematically studies how cold-start SFT "induces an
  agentic, tool-using behavioral prior" and how "the interaction density of cold-start
  trajectories shapes exploration and downstream RL outcomes." Headline: "a small expert
  cold-start set of just 4K interaction-dense trajectories yields the strongest downstream
  performance, establishing a robust prior that enables superior exploration during extended
  RL training"; ASTER-4B reaches 90.0% on AIME 2025.
- **Applies to us?** Yes as diagnosis + data-pipeline intel, not as recipe (cold-start SFT is
  constraint-illegal). (a) Interaction collapse is the published twin of our search-breadth
  collapse (3.19 → 1.56 channels tried): degeneration into internal reasoning with trivial
  tool use is a trace-level failure signature to monitor in our rollouts. (b) The transposable
  finding is interaction *density* over volume — 4K interaction-dense trajectories beat larger
  looser sets — an actionable filter axis for synthetic task authoring (prefer tasks forcing
  genuine multi-step tool interaction per rollout) that touches no constraint. Caveats:
  math-TIR domain; parameterization and scale unstated in abstract; our 25-turn partial-credit
  setting is already interaction-dense by construction.

### Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe (arXiv:2604.13016, 2026) (evening)

- **Takeaway:** Two conditions govern OPD success: "(i) the student and teacher should share
  compatible thinking patterns; and (ii) even with consistent thinking patterns and higher
  scores, the teacher must offer genuinely new capabilities beyond what the student has seen
  during training." Via weak-to-strong reverse distillation, "same-family 1.5B and 7B teachers
  are distributionally indistinguishable from the student's perspective." Mechanism:
  successful OPD "is characterized by progressive alignment on high-probability tokens at
  student-visited states, a small shared token set that concentrates most of the probability
  mass (97%-99%)." Failing OPD is recovered by "off-policy cold start and teacher-aligned
  prompt selection." OPD's dense token-level reward "comes at a cost," and long-horizon
  distillation scaling is left open.
- **Applies to us?** Yes — the conditions paper for any future GLM-5.3 → Qwen3.5-4B
  relaxation: cross-family pairings fail condition (i) unless bridged by an off-policy cold
  start — which is exactly the SFT stage the constraint bans, so the literature and the
  constraint now agree that a casual cross-family warm start would likely fail. Condition (ii)
  formalizes Distilled RL's diagnosis [2607.17247]: a distributionally close teacher adds
  nothing. Mechanism caveat: 97-99% of probability mass in a small shared token set means OPD
  mostly sharpens what is already there — an amplification reading of distillation itself.

### Does On-Policy Distillation Really Distill? From Noisy Teacher to Self-Improvement (arXiv:2608.31046, 2026) (evening)

- **Takeaway:** Teacher supervision during OPD carries "substantial noise whose prevalence
  increases with teacher scale," yet "the student policy is insensitive to such noise."
  Learning "concentrates on low log-probability tokens, and using a single fixed negative
  advantage matches the performance of teacher-provided ones. This suggests that OPD works
  largely by suppressing low log-probability tokens, which requires no teacher." Proposes OPSA,
  "a supervision-free method using entropy-adaptive negative advantages" that suppresses tail
  tokens and redistributes mass among head tokens. On Qwen3-1.7B: +35.41 Avg@32 on AIME24 ("a
  263% relative gain"), more than doubles Pass@32 across three benchmarks, and "outperforms
  OPD by 16.77 points in Avg@32 on AIME24."
- **Applies to us?** Yes — the sharpest constraint-legal result this pass: a teacher-free,
  SFT-free, preference-free objective (entropy-adaptive negative advantages on the policy's
  own rollouts) that beats teacher-based OPD on our student's model family. It reframes two
  pain points: (a) entropy decay 0.46 → 0.31 may be partly the *useful* mechanism (tail
  suppression) rather than pure pathology — couples to the validity-aware-entropy diagnostic
  in agentic-rl-methods; (b) it predicts our GRPO gains concentrate in tail-token suppression
  — testable on our traces (token-entropy histograms of passed vs failed rollouts). Caveats:
  single-turn math at 1.7B; nothing shows support *expansion* — it suppresses noise, it does
  not create carrier-task behavior; and tail suppression is anti-exploration, so a naive
  adoption could deepen breadth collapse — pre-register a breadth readout before any trial.

### SDAR: Self-Distilled Agentic Reinforcement Learning (arXiv:2605.15155, 2026) (evening)

- **Takeaway:** On-Policy Self-Distillation "complements RL by introducing dense token-level
  guidance from a teacher branch augmented with privileged context," but transfers poorly to
  multi-turn agents: "compounding multi-turn instability destabilizes supervision, while
  skill-conditioned privileged guidance requires asymmetric treatment for negative teacher
  rejections may arise from imperfect skills retrieval or utilization." SDAR "treats OPSD as a
  gated auxiliary objective while keeping RL as the primary optimization backbone," mapping
  "detached token-level signals into a sigmoid gate, strengthening distillation on
  teacher-endorsed positive-gap tokens and softly attenuating negative teacher rejections."
  On Qwen2.5 and Qwen3 across ALFWorld, WebShop, and Search-QA: "+9.4% on ALFWorld, +7.0% on
  Search-QA, +10.2% on WebShop-Acc" over GRPO, avoiding naive-mixing instability, and
  "consistently outperforms hybrid RL–OPSD baselines across model scales."
- **Applies to us?** Yes — the published multi-turn-agent form of the "skill-conditioned
  self-teacher" constraint ruling flagged in the agentic-rl gap list. The teacher branch is a
  privileged-context view of the student's own policy (no external teacher) — SDPO's family,
  not SFT. Constraint status still hinges on what the privileged context contains: environment
  feedback (our per-assertion failure text) stays inside the constraint; ground-truth hints
  injected at training time fall under the pending hint-authoring ruling. The gated design (RL
  backbone, distillation auxiliary, negative-rejection attenuation) is the shape that would
  survive the constraint and answers a failure mode our noisy assertion feedback would hit.
  Caveats: short-horizon agent benchmarks, not 25-turn partial-credit tasks; per-experiment
  scales and LoRA compatibility unstated in the abstract.

### OPD Before RL: Warm-Starting Rubric-Based RL with On-Policy Distillation (arXiv:2610.02781, 2026) (evening)

- **Takeaway:** Two-stage framework for rubric-scored tasks: rubric-privileged on-policy
  distillation first — "a student without access to the rubric matches a rubric-aware
  teacher's next-token distributions at student-generated prefixes" — then RL on the rubric
  reward, which "improves beyond the observed distillation plateau." Across HealthBench,
  ResearchQA, and RubricHub Science the framework "achieves the highest scores among the
  methods evaluated," and "RP-OPD + RL shows limited signs of reward hacking on RubricHub
  Science, whereas the SFT + RL baseline increasingly receives high rewards for claims of
  rubric compliance without providing the required content."
- **Applies to us?** Partially — design intel for a hypothetical relaxation, plus a
  reward-hacking warning now. Our 712-assertion partial credit is a rubric in exactly their
  sense, so "SFT hacks the rubric, OPD-shaped warm starts do not" is a direct caution for any
  future warm-start experiment here (keep the extensional-verifier audits in reward-design in
  place before densifying). It also bears on RL-after-distillation: RL on top of an OPD-style
  init improved beyond its plateau rather than erasing it — the opposite pattern from exp048,
  plausibly because OPD trains at student-visited states while our refuted warm start was
  off-policy SFT. The rubric-aware teacher with logit access is teacher-token supervision:
  illegal as a recipe.

### Post-Training is About States, Not Tokens: A State Distribution View of SFT, RL, and On-Policy Distillation (arXiv:2605.22731, 2026) (evening)

- **Takeaway:** Reframes post-training methods by "the state distribution on which supervision
  is applied" ("a state is a prompt plus generated prefix"): "SFT trains on fixed dataset
  states, while RL and on-policy distillation (OPD) train on states induced by the current
  learner." Controlled study at Qwen3-0.6B-Base on GSM8K (TruthfulQA/MMLU retention): "a mild
  SFT run improves GSM8K with little forgetting, while a stress SFT run causes substantial
  retention loss"; "OPD from a degraded SFT teacher surpasses that teacher on GSM8K,
  TruthfulQA, and MMLU, despite using the teacher as its only supervision source"; "a
  lightweight on-policy RL run improves GSM8K while preserving retention." Conclusion: "the
  source and locality of training states can be as important as the form of the supervision
  signal."
- **Applies to us?** Partially — the conceptual frame for erasure-vs-preservation: what
  separates our GRPO from an SFT warm start is not the loss form but the state distribution
  (learner-visited vs fixed), which is the axis along which exp048's initialization was
  overwritten. The mild-vs-stress SFT dose-response and the OPD-from-degraded-teacher result
  anticipate 2606.09932 and 2604.13016 at smaller scale. Caveats: 0.6B, single-turn math,
  short single-author paper — vocabulary, not evidence at our scale.

### How Much Backtracking is Enough? Exploring the Interplay of SFT and RL in Enhancing LLM Reasoning (arXiv:2505.24273, 2025; v2 2026) (evening)

- **Takeaway:** Across eight reasoning tasks (Countdown, Sudoku, Arc 1D, Advanced Geometry,
  and others): "a regular SFT warm-up using self-sampled CoT sequences provides a modest boost
  to subsequent RL compared to training without any SFT warm-up; however, such gains saturate
  as tasks become more difficult." A backtracking-centric warm-up — synthetically varying
  explicit backtrack steps in the SFT data — shows "(i) longer CoTs containing backtracks
  stabilize and amplify RL, and (ii) the optimal backtrack depth scales with task difficulty:
  zero for Arc 1D, one for Countdown, and five or more for Sudoku."
- **Applies to us?** Partially — the cleanest published SFT-warm-up-vs-RL ablation set this
  pass, with two transferable lessons: warm-start gains shrink precisely where we need them
  (the hard band — consistent with exp048's null living on hard tasks), and what a warm start
  would need to contain to matter is *recovery behavior* (backtracks), not correct answers.
  Under the constraint both are moot as recipes (self-sampled SFT is still SFT), but the
  dose-response logic — warm starts pay on easy-to-medium and saturate on hard — is another
  argument that the never-pass pool would not have been rescued by the warm start we refuted.
  Puzzle-reasoning domain, single-turn.

### A Survey of On-Policy Distillation for Large Language Models (arXiv:2604.00626, 2026) (evening)

- **Takeaway (profiled from full arXiv HTML this pass, closing the "only skimmed" gap):**
  Formalizes OPD as f-divergence minimization over student-sampled trajectories and organizes
  the field along three axes (objective, signal source, stabilization). Load-bearing facts
  for us: off-policy exposure bias "has been shown to scale roughly with the square of
  sequence length" (the DAgger O(εT²) → O(εT) reduction is the on-policy payoff); G-OPD
  "formalizes an equivalence between standard OPD and dense KL-constrained reinforcement
  learning," with α>1 producing reward extrapolation where "the student discovers previously
  unseen, structurally sound reasoning paths in regions where the teacher's generation
  probability... is low but the outcome reward remains high"; adoption is industry-wide —
  "Qwen3..., DeepSeek-V4..., Gemma 2, and MiMo-V2-Flash all adopting OPD as a core training
  ingredient," with DeepSeek-V4 "replacing its mixed RL stage with pure multi-teacher OPD for
  model consolidation." Failure taxonomy: flawed prefix trap, self-play saturation, diversity
  collapse ("Pass@1 improves at the expense of Pass@k"), calibration-capability gap,
  multi-turn agentic failure modes. Agentic granularity spectrum (trajectory/turn/step/skill):
  TCOD's temporal curriculum ("up to +18 points over vanilla multi-turn OPD" on
  ALFWorld/WebShop/ScienceWorld), SOD's step-level divergence reweighting for tool-call
  cascades (Qwen3-4B teacher), MOPD's peer-conditioned success/failure rollout groups.
  Teacher-free family for the constraint: OPSD/SD-ZERO (bootstrapping "from its own
  generations by exploiting asymmetries in its output distribution across contexts"), OPSFT
  (generate-filter-train), SDFT (reverse-KL on own rollouts, "mathematically equivalent to
  trust-region RL with implicit KL regularization"), PAINT (overlap-adaptive partial-solution
  disclosure, "+2.9 over GRPO" on competition math).
- **Applies to us?** Yes — three ways. (a) It settles a semantics point for the constraint:
  OPD objectives *are* KL-constrained RL with a teacher-defined reward, so "no distillation"
  is properly read as banning teacher-derived signals, not objective shapes — anything with
  environment/feedback-derived rewards keeps the RL framing even when it looks like
  distillation (SDPO, OPSA, and the teacher-free cluster all sit inside this reading; the
  pending hint-authoring ruling still gates privileged-context variants). (b) The frontier
  uses OPD inside our student's own lineage (Qwen3), so the priors our GRPO amplifies were
  themselves distilled — the amplification question recurses one level down, strengthening
  the case for the base-model pass@k probe. (c) The rubric-based black-box corner (ROPD:
  teacher-authored rubrics score student rollouts; "Qwen3-4B student (68.75%) surpass[es] its
  GPT-5.2 teacher (67.08%)" on AIME 2025 with ~10× sample efficiency) is the nearest
  published thing to "stronger models only author/validate" — whether rubric-scoring during
  training counts as task validation (legal) or trajectory supervision (illegal) is now the
  sharpest constraint ruling on the table.

## Synthesis for the project

- **What our GRPO gains are made of.** Four independent results — pass@k bounds
  [2504.13837], support shrinkage [2507.14843], spurious-reward gains [2506.10947],
  base-model priors [2503.20783] — converge on one claim: current RLVR mostly re-weights
  behaviors the base model already has. It improves pass@1 while narrowing support, and on
  Qwen models sizable gains appear even with meaningless rewards. Our 12.7 → 42.7 climb is
  therefore plausibly amplification of Qwen3.5-4B's latent tool-agent behavior — and the
  42/100 never-pass carrier tasks are plausibly outside the base's support, where more
  GRPO steps, more rollouts, or harder bands stop paying. The cheapest decisive experiment
  this literature implies: measure base-model pass@k on the real benchmark.
- **When SFT-first would help us.** The literature is consistent about the conditions:
  format/behavior stabilization that RL then builds on [2501.17161, 2505.16410, 2506.04207];
  transfer of knowledge the base lacks [2504.13837, 2501.12948]; and small students —
  DeepSeek's own pure-RL attempts below 32B capacity "consistently failed" [2501.12948]. All
  three conditions describe exactly what the FULLY-RL constraint declines. Honest reading:
  the constraint should cost us at the carrier tasks, not at tool syntax or output format.
- **When SFT-first would hurt us.** Just as consistent: expert-trace SFT "locks aligned
  models into imitative, rigid reasoning modes" [2504.11468]; "supervised updates are not
  uniformly beneficial for reward optimization" [2509.06948]; and misaligned synthetic
  priors are worse than no prior [2604.02527]. The constraint's benefit is real, not just
  principled — and our synthetic-task alignment risk cuts against a hypothetical warm start
  and against our reward signal equally.
- **There is a middle path that keeps RL as the outer loop.** Dense guidance can enter
  inside RL rather than before it: GKD's teacher-on-rollout feedback [2306.13649], Distilled
  RL's teacher-supervised RL objective [2607.17247], and SDPO's self-distillation of
  environment feedback [2601.20802]. SDPO violates nothing we have committed to — no
  external teacher, no SFT stage — and targets our open wound: credit assignment on
  multi-assertion partial-credit failures. If carrier tasks are a support problem,
  feedback-conditioned self-distillation is the first constraint-legal lever to pull.
- **Our GRPO pathologies have published, constraint-legal fixes.** Zero-variance groups →
  dynamic sampling with resampling [2503.14476]; entropy decay and breadth collapse →
  Clip-Higher [2503.14476] and Dr. GRPO's unbiased estimator [2503.20783]; truncation noise
  at the 8192-token cap → overlong filtering/shaping [2503.14476]. These are
  algorithm/hyperparameter-level changes, not paradigm changes. The synthesis order should
  be: exhaust these before debating the constraint.
- **Evaluation discipline.** Support dynamics [2507.14843] validates our paired nine-block
  protocol and pushes it further — track per-task pass transitions across checkpoints and
  treat "lost a previously-passed task" as a first-class regression. DAPO's observation that
  training reward decorrelates from validation accuracy [2503.14476] warns against using
  re-banding band statistics as progress evidence.
- **On the reference gap.** The GLM-5.3 reference (59.0% single-run) is a larger, stronger
  model with its own post-training; this literature says the gap is partly a
  capability-support gap, not a tuning gap. Closing it within the constraint means changing
  what the policy samples (feedback conditioning, curriculum, exploration mechanics) — not
  just how samples are scored.
- **(2026-12-24 evening pass) The amplification-vs-learning debate now splits by task type —
  and our task type is the optimistic pole.** Static-reasoning evidence says RLVR is bounded
  by the base [2504.13837, 2507.14843]; the agentic evidence says otherwise: tool-use RL
  "genuinely enlarges the capability boundary" on compositional sequential
  information-gathering tasks, with SFT regressing that boundary under matched data
  [2604.14877]. The statistical audit [2609.22547] simultaneously deflates the crossover
  literature (most crossovers not real; certified at 1.5B, absent at 7B) and hardens one
  pro-SFT datapoint (same-base controlled runs: GRPO behind at k≈200, SFT ahead throughout) —
  in single-turn competition math. Net: the never-pass pool is not presumptively outside RL's
  reach on task-structure grounds; the base-model pass@k probe stays the decisive experiment,
  now with a published paired-inference protocol, and it should vary turn depth T, not just k
  [2604.14877].
- **(2026-12-24 evening pass) Why warm starts get erased — and why ours converged to the
  same optimum.** Three mechanisms now named: plasticity loss from excessive SFT
  (over-confident distributions, sharp landscapes) [2606.09932]; endogenous forgetting (the
  evolving policy re-determines its own data distribution; replay of own successes is the
  published repair) [2611.35529]; state-distribution mismatch (SFT trains on fixed states,
  RL on learner states) [2605.22731]. None predicts our actual exp048 result — an
  initialization erased *and* re-converged to the from-scratch optimum; the literature
  predicts stuck-or-different, not identical, so the erasure null stays locally novel. The
  nearest published counter-pattern is OPD-before-RL [2610.02781], where a
  student-visited-states init was built upon by RL rather than erased — state locality
  [2605.22731] is the discriminating variable to pre-register if the constraint is ever
  revisited.
- **(2026-12-24 evening pass) The constraint-legal dense-signal family is now crowded and
  mostly teacher-free.** SDPO's feedback-conditioned self-teacher [2601.20802] now has: a
  multi-turn agent instantiation with RL-backbone gating (SDAR [2605.15155], +7-10% over
  GRPO on ALFWorld/WebShop/Search-QA); a teacher-free entropy-shaping objective that beats
  teacher-based OPD (OPSA [2608.31046]); and the survey's teacher-free cluster (OPSD,
  SD-ZERO, OPSFT, SDFT, PAINT) [2604.00626]. Design space for the carrier-task mechanism:
  privileged context (assertion feedback vs hints — ruling pending), gating (SDAR's sigmoid
  gate handles noisy negative feedback), and granularity (trajectory/turn/step/skill). One
  caution: OPSA-style tail suppression is anti-exploration — any trial pre-registers a
  breadth readout against the 3.19 → 1.56 collapse.
- **(2026-12-24 evening pass) The base model's own priors were distilled — amplification
  recurses.** Qwen3 used OPD as a core training ingredient, and DeepSeek-V4 replaced its
  mixed-RL consolidation stage with pure multi-teacher OPD [2604.00626]. Our GRPO therefore
  amplifies priors that were themselves distilled into the lineage; the correct recursive
  reading of the 12.7 → 42.7 climb is "RLVR amplification of what distillation put there,"
  which strengthens (not weakens) the base-model pass@k probe: it measures what the lineage's
  OPD left in the 4B.
- **(2026-12-24 evening pass) Interaction density, not volume, is the cold-start lesson —
  and it is actionable inside the constraint.** ASTER's 4K interaction-dense trajectories
  beating larger sets [2602.01204], plus its interaction-collapse diagnosis, transpose to our
  pipeline as a task-filter axis (prefer tasks forcing genuine multi-step tool interaction
  per rollout) and a trace monitor (watch for internal-reasoning-with-trivial-tool-use
  degeneration) — neither touches the constraint. This is the distillation topic's most
  direct contribution to stage-8 task authoring.

## Open questions / gaps

- No paper in this pass ablates SFT-warm-start vs pure RL on a multi-turn, partial-credit
  tool-agent benchmark like ours (25 turns, 712 assertions). Tool-Star [2505.16410] and SDPO
  [2601.20802] are nearest but short-horizon. Next pass: search for multi-turn agent RL
  cold-start ablations, 2025-2026. **Partially answered by the 2026-12-24 evening pass:**
  ASTER [2602.01204] ablates cold-start interaction density for tool-integrated RL at 4B
  (math-TIR, not partial-credit agents), SDAR [2605.15155] runs GRPO vs gated
  self-distillation on multi-turn agent benchmarks, and 2604.14877 ablates SFT-vs-RL under
  matched data on compositional tool-use tasks. The exact 25-turn partial-credit ablation
  remains unpublished — our exp048/exp030 pair stays the closest evidence.
- The 2026 OPD survey [arXiv:2604.00626] was verified via abstract but only skimmed; its
  interactive-agent and RL-integration sections could reshape the middle-path options.
  Profile it fully next pass. **Answered by the 2026-12-24 evening pass:** profiled from
  full HTML; now a full entry above. Its agent/RL-integration sections did reshape the
  middle paths — G-OPD's OPD ≡ KL-constrained-RL equivalence, the agentic granularity
  spectrum (TCOD / SOD / MOPD), and the teacher-free cluster (OPSD / SD-ZERO / OPSFT /
  SDFT / PAINT) all entered the synthesis.
- Qwen3's strong-to-weak distillation and long-CoT cold start (the frontier recipe for our
  own model family) is not yet ingested — high priority: it tells us whether Qwen3.5 bases
  were built expecting a warm start. *Routing note (2026-12-24 evening pass):* owned by
  [glm-qwen-recipes.md](glm-qwen-recipes.md), which registers the Qwen3 report and flags
  the strong-to-weak ablation for full-text read (README gap 6). This pass adds the
  distillation-relevant half from the survey: Qwen3 used OPD as a core training ingredient
  [2604.00626], so the base's priors were distilled before we ever trained on them.
- RL-after-distillation is unresolved in this set: DeepSeek's distilled students got no RL
  stage [2501.12948]; whether RL on a distilled small model recovers exploration or
  compounds imitation lock-in [2504.11468] is unknown from what we have read. Directly
  relevant if the constraint is ever revisited. **Partially answered by the 2026-12-24
  evening pass:** 2610.02781 shows RL improving beyond an OPD-style warm start's plateau
  (rubric tasks), 2605.22731 shows OPD from a degraded teacher surpassing it, and 2606.09932
  maps when RL-after-SFT fails (plasticity). Still missing: an exploration-recovery
  measurement on a distilled small model at our scale — exp048 observed the erasure pole on
  one task distribution, not a breadth recovery curve.
- Entropy-preserving objectives beyond DAPO's Clip-Higher (e.g., Clip-Cov/KL-Cov-style
  entropy control) were not covered this pass; candidate for the entropy-decay pain point.
  *Touched from the opposite direction (2026-12-24 evening pass):* OPSA [2608.31046] shows
  entropy-adaptive tail suppression is itself a strong training signal (beats teacher OPD),
  implying part of the 0.46 → 0.31 decay may be useful denoising — strengthens the case for
  the validity-aware-entropy diagnostic before any entropy-preserving fix. Clip-Cov/KL-Cov
  ingestion stays open.
- Nothing found on our specific failure shapes: epoch-timestamp decoding, deterministic
  single-check zero-variance in agent settings, restraint-vs-completion trade-offs. DAPO is
  the nearest proxy for zero-variance; the rest look like genuine gaps — worth a focused
  search on agent-RL failure attribution next pass. *Adjacent evidence added (2026-12-24
  evening pass):* ASTER's interaction collapse [2602.01204] names the
  internal-reasoning-degeneration failure shape in tool-integrated RL — nearest published
  kin to our breadth collapse. Epoch-timestamp decoding and deterministic single-check
  zero-variance remain unclaimed.
- Jump Start's corruption thresholds [2604.02527] are bandit-specific; we have no analogous
  alignment estimate between our synthetic bands and the real benchmark. Methodological
  import candidate: compute task-level alignment scores and check whether never-pass task
  composition correlates with them.
- Distilled RL's cross-family case study (a 1.5B student from a different-family teacher,
  per its HTML surfaced in search snippets) is the closest published analog to a GLM-5.3 →
  Qwen3.5-4B teacher-student pairing; full-text read pending. *Advanced (2026-12-24 evening
  pass):* 2604.13016 supplies the conditions (thinking-pattern compatibility; teacher must
  add genuinely new capability) and the recovery recipe (off-policy cold start) for
  cross-family transfer — the full-text read of 2607.17247's case study stays pending.
- *(2026-12-24 evening pass, unresolved)* 2604.14877's abstract states neither model scale
  nor reward shape, and its SFT arm's data provenance is unstated — full text needed before
  its SFT-regression claim is load-bearing for us.
- *(2026-12-24 evening pass, unresolved)* Successful-trajectory replay [2611.35529] needs a
  constraint ruling (self-trace replay inside the RL loop: SFT or not?) plus an agentic
  replication at 4B/LoRA before any trial; the in-order-vs-shuffled confound must be
  pre-registered.
- *(2026-12-24 evening pass, unresolved)* OPSA's entropy-adaptive suppression is single-turn
  math; its effect on multi-turn breadth (our 3.19 → 1.56 channels) is untested and could be
  negative — any trial needs a breadth readout.
- *(2026-12-24 evening pass, unresolved)* The survey's rubric-based black-box corner (ROPD)
  and privileged-context family (OPSD / SDAR / PAINT) put two constraint rulings on the
  table: teacher-authored rubric scoring during training (task validation vs trajectory
  supervision), and privileged context = ground-truth hints vs environment feedback (the
  already-pending hint-authoring ruling).
- *(2026-12-24 evening pass, unresolved)* No published analog of exp048's
  erasure-with-identical-re-convergence; the closest bracket is 2606.09932 (plasticity loss)
  + 2610.02781 (OPD init built upon, not erased). State locality [2605.22731] is the
  discriminator to pre-register if the constraint is ever revisited.

## Verification notes

- All quotes are from arXiv pages fetched 2026-12-24: abstracts for every entry; full text
  (arXiv HTML) additionally for DeepSeek-R1 [2501.12948] (Sections 1-2; Appendices F.1, G.1)
  and DAPO [2503.14476] (Sections 1-4, Table 1).
- Search mis-hits checked and excluded: arXiv:2506.14876 (a high-energy physics paper — not
  "The Invisible Leash," which is 2507.14843); arXiv:2510.21245 (an SGLD convergence-theory
  paper — not the "SFT or RL?" paper, which is 2504.11468); arXiv:2510.20335 (an
  autonomous-parking paper — not the on-policy distillation paper, which is 2306.13649).
- Not verified, therefore not quoted: SDPO's better performance-forgetting trade-off vs
  GRPO (Table 5 of its HTML) appeared only in search snippets. Distilled RL [2607.17247],
  Tool-Star [2505.16410], and GKD [2306.13649] abstracts report no numeric results; their
  takeaways are qualitative claims from those abstracts.
- Suggested but unmeasured here: base-model pass@k on our benchmark (implied by
  2503.20783, 2506.10947, 2504.13837). We have not run it yet; it is the cheapest decisive
  experiment this pass recommends.
- Evening pass 2026-12-24: all twelve new entries verified against arXiv abstract pages
  fetched this pass (2604.14877, 2609.22547, 2606.09932, 2611.35529, 2602.01204, 2604.13016,
  2608.31046, 2605.15155, 2610.02781, 2605.22731, 2505.24273) plus the OPD survey 2604.00626
  via its arXiv HTML (v3), whose quotes are taken directly from the fetched text.
- Survey-nested numbers quoted in the survey entry (TCOD "up to +18 points", PAINT "+2.9 over
  GRPO", ROPD 68.75% vs 67.08% with ~10× sample efficiency, G-OPD reward extrapolation,
  DeepSeek-V4 consolidation practice) are quoted from the survey's HTML, not the primary
  papers — treat as survey-reported until the primaries are fetched.
- Not in abstracts, therefore flagged inline rather than asserted: 2604.14877's model
  scale/reward shape/SFT-arm provenance; SDAR's per-experiment scales and LoRA
  compatibility; ASTER's parameterization.
- Surfaced but not verified this pass, therefore not cited: arXiv:2607.04364 ("RL Forgets!"
  — abstract not fetched); arXiv:2511.18261 (recommender cold-start, off-topic) and
  arXiv:2505.22334 (multimodal cold-start RL; the note's ReVisual-R1 entry already covers
  that space) checked and excluded.
