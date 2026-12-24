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

## Open questions / gaps

- No paper in this pass ablates SFT-warm-start vs pure RL on a multi-turn, partial-credit
  tool-agent benchmark like ours (25 turns, 712 assertions). Tool-Star [2505.16410] and SDPO
  [2601.20802] are nearest but short-horizon. Next pass: search for multi-turn agent RL
  cold-start ablations, 2025-2026.
- The 2026 OPD survey [arXiv:2604.00626] was verified via abstract but only skimmed; its
  interactive-agent and RL-integration sections could reshape the middle-path options.
  Profile it fully next pass.
- Qwen3's strong-to-weak distillation and long-CoT cold start (the frontier recipe for our
  own model family) is not yet ingested — high priority: it tells us whether Qwen3.5 bases
  were built expecting a warm start.
- RL-after-distillation is unresolved in this set: DeepSeek's distilled students got no RL
  stage [2501.12948]; whether RL on a distilled small model recovers exploration or
  compounds imitation lock-in [2504.11468] is unknown from what we have read. Directly
  relevant if the constraint is ever revisited.
- Entropy-preserving objectives beyond DAPO's Clip-Higher (e.g., Clip-Cov/KL-Cov-style
  entropy control) were not covered this pass; candidate for the entropy-decay pain point.
- Nothing found on our specific failure shapes: epoch-timestamp decoding, deterministic
  single-check zero-variance in agent settings, restraint-vs-completion trade-offs. DAPO is
  the nearest proxy for zero-variance; the rest look like genuine gaps — worth a focused
  search on agent-RL failure attribution next pass.
- Jump Start's corruption thresholds [2604.02527] are bandit-specific; we have no analogous
  alignment estimate between our synthetic bands and the real benchmark. Methodological
  import candidate: compute task-level alignment scores and check whether never-pass task
  composition correlates with them.
- Distilled RL's cross-family case study (a 1.5B student from a different-family teacher,
  per its HTML surfaced in search snippets) is the closest published analog to a GLM-5.3 →
  Qwen3.5-4B teacher-student pairing; full-text read pending.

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
