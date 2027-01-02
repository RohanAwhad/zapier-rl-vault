---
topic: "LoRA / PEFT for RL fine-tuning: rank capacity, target modules, merging"
last_ingested: 2027-01-02
seed: none (topic built from scratch; no prior note)
---

# LoRA / PEFT for RL fine-tuning: rank capacity, target modules, merging

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion
benchmark (per-task named tools, 25 turns). Best 49.06% (two-run nine-block; +9.94 gap to the 59.0% bar) vs GLM-5.3
reference 56.9% nine-block; fully-RL (no SFT, no distillation, no preference tuning);
LoRA r16 over GatedDeltaNet + attention + MLP at lr 4e-5; partial-credit verifiable reward;
staged re-banding curriculum. Pain points judged against: 42/100 never-pass carrier tasks,
restraint-vs-completion tension, epoch-timestamp decoding, deterministic single-check
failures (zero GRPO variance), search-breadth collapse (channels tried 3.19 -> 1.56),
entropy decay (0.46 -> 0.31), single-run eval noise of +-5-10 pts.

## Papers

### LoRA Without Regret ([Thinking Machines industry report, Sep 2025](https://thinkingmachines.ai/blog/lora/))

- **Takeaway:** Across Llama-3/Qwen3 SFT and RL experiments, LoRA "fully matches the
  learning performance of FullFT when running policy gradient algorithms for reinforcement
  learning, even with ranks as low as 1"; RL "requires very low capacity" because
  policy-gradient episodes carry O(1) bits — MATH with ~10,000 problems × 32 samples
  "only needs to absorb 320,000 bits," while rank-1 LoRA on Llama-3.1-8B already has 3M
  parameters. LoRA must cover all layers (MLP-inclusive): attention-only at rank 256
  (0.25B params) underperforms MLP-only at rank 128 (0.24B params). Optimal LoRA LR is
  ~10x the FullFT optimum (preliminarily ~15x for runs under ~100 steps) and roughly
  rank-independent; LoRA is also less tolerant of large batch sizes than FullFT,
  independent of rank.
- **Applies to us?** **Yes — the anchor result for our rank question.** Argues r16 is not
  storage-bound for GRPO: even our partial-credit reward (tens of bits per episode) is far
  below r16 capacity. Also validates our all-module coverage (GatedDeltaNet + attention +
  MLP) as the configuration that matches full FT; implies our lr 4e-5 sits ~10x above a
  full-FT-equivalent LR; and warns about the LoRA × large-batch interaction in GRPO.
  Caveats: not peer-reviewed; math/reasoning RL with scalar rewards, not multi-turn tool
  agents.

### LoRA Learns Less and Forgets Less ([arXiv:2405.09673](https://arxiv.org/abs/2405.09673), 2024; TMLR)

- **Takeaway:** On code and math (instruction tuning ~100K pairs; continued pretraining
  20B tokens), "in the standard low-rank settings, LoRA substantially underperforms full
  finetuning," but "LoRA better maintains the base model's performance on tasks outside
  the target domain," mitigates forgetting "more than common regularization techniques
  such as weight decay and dropout," and "helps maintain more diverse generations." Full
  fine-tuning learns perturbations "with a rank that is 10-100X greater than typical LoRA
  configurations."
- **Applies to us?** **Yes — both halves matter.** "Forgets less / more diverse
  generations" says our search-breadth collapse (3.19 -> 1.56) and stage-to-stage drift
  are not LoRA artifacts — full FT would likely be worse on breadth; LoRA is the right
  tool for protecting base-model breadth across a staged curriculum. "Learns less" bites
  exactly where training must install genuinely new knowledge (epoch-timestamp decoding)
  rather than re-weight existing behavior — the one place a rank raise could plausibly pay.

### LoRA vs Full Fine-tuning: An Illusion of Equivalence ([arXiv:2410.21228](https://arxiv.org/abs/2410.21228), 2024; v3 2025)

- **Takeaway:** LoRA-trained weight matrices grow "intruder dimensions" — "new,
  high-ranking singular vectors" that full FT does not produce. Forgetting is "vastly
  localized to the intruder dimension": causally scaling down their singular values
  post-fine-tuning "significantly improves modeling of the pre-training distribution with
  a minimal drop in downstream task performance." Under sequential fine-tuning, LoRA
  models "accumulate intruder dimensions" and tend to perform worse.
- **Applies to us?** **Yes — directly, because the staged curriculum is sequential LoRA
  training** (each stage continues from the previous checkpoint on re-banded data).
  Intruder accumulation is a concrete, measurable candidate mechanism for stage-boundary
  degradation. Cheap diagnostic: SVD the accumulated adapter delta at each stage
  boundary; cheap intervention: scale down intruder singular values and re-eval. Caveat:
  all evidence is SFT-style; untested under RL.

### LoRA vs. Full Fine-Tuning: A Theoretical Perspective ([arXiv:2605.19018](https://arxiv.org/abs/2605.19018), 2026)

- **Takeaway:** Linear-regression analysis of excess risk: "LoRA can outperform full
  fine-tuning when the difference between the pretraining and the downstream tasks is
  effectively low-rank," and "using a very small rank can improve test accuracy in certain
  settings, even though it limits model expressivity" (implicit regularization).
  Experiments suggest the tradeoffs "extend beyond linear regression."
- **Applies to us?** **Yes — as the framing for the rank decision.** The r16 question
  reduces to: is the base -> finance-agent shift low-rank (re-weighting existing tool /
  reasoning behavior — small rank may even help) or high-rank (new skills like timestamp
  decoding)? Theory predicts a uniform rank raise helps only in the second case — so a
  rank ablation should be paired with an SVD-based shift-rank estimate of accumulated
  deltas to interpret a null result.

### You Only Need Minimal RLVR Training: Extrapolating LLMs via Rank-1 Trajectories ([arXiv:2605.21468](https://arxiv.org/abs/2605.21468), 2026)

- **Takeaway:** "RLVR weight trajectories are extremely low-rank and highly predictable":
  "the majority of downstream performance gains are captured by a rank-1 approximation of
  the parameter deltas," with near-linear magnitude evolution. RELEX extrapolates future
  checkpoints from a short observation window, matching or exceeding full RLVR with "as
  few as 15% steps" and extrapolating "up to 10-20x beyond the observed prefix"
  (Qwen2.5-Math-1.5B, Qwen3-4B-Base, Qwen3-8B-Base); "neither increasing the subspace
  rank nor employing non-linear modeling yields further gains."
- **Applies to us?** **Yes — the strongest capacity evidence, at our model class.** If
  full-parameter RLVR on Qwen3-4B-Base effectively travels a rank-1 path, r16 LoRA cannot
  be the binding constraint on what GRPO stores. Bonus: RELEX-style extrapolation could
  pre-screen checkpoints (predict which will improve) before paying for nine-block evals.
  Caveats: math/code RLVR with scalar rewards; multi-turn agent RL with a shifting task
  mix may be less predictable — though deterministic-failure tasks may make it more so.

### Linear Dynamics in the RLVR Training of Large Language Models ([arXiv:2601.04537](https://arxiv.org/abs/2601.04537), 2026)

- **Takeaway:** "Across various model families, RL algorithms, and training
  configurations, RLVR consistently enters a robust linear regime" — weights and
  teacher-forced log-probabilities evolve highly linearly (R^2 > 0.7) — because
  high-variance RLVR gradients "act as a low-pass filter to concentrate optimization
  along a stable, low-dimensional drift." Weight-space extrapolation with periodic
  re-grounding matches standard RL at "a 6.1x training speedup"; output-space
  extrapolation "effectively bypasses late-stage model collapse," averaging "+4.2%" over
  standard RL on math and coding benchmarks.
- **Applies to us?** **Yes.** The low-pass-filter view explains why long stages may stop
  converting never-pass tasks (drift sinks below the noise being filtered). Re-grounded
  extrapolation and the late-stage-collapse bypass are directly usable knobs for the
  staged loop; linearity is also a cheap health check on a stage (is it still in the
  linear regime?). Caveat: same domain limits as the paper above.

### When Gradient Importance Lies: Adaptive LoRA Rank Allocation Fails Under GRPO ([arXiv:2605.07366](https://arxiv.org/abs/2605.07366), 2026; EMNLP 2026 negative-results workshop)

- **Takeaway:** Gradient-magnitude-driven per-layer rank allocation, which helps under
  SFT, fails under GRPO: proportional allocation "degrades accuracy by 4.5 points
  compared to uniform allocation (70.0% vs. 74.5%)" on Qwen 2.5 1.5B / GSM8K at identical
  parameter budgets. The GRPO gradient landscape is flat (max/min layer importance 2.17x,
  versus >10x reported for SFT), and non-uniform allocation self-amplifies (spread 2.17x
  -> 3.00x; assigned rank causally determines gradient share, r = 0.972). The authors
  flag the result as single-seed and single-task.
- **Applies to us?** **Yes — validates uniform r16 and forbids a tempting
  "optimization."** If rank is raised, raise it uniformly across modules; do not transfer
  SFT-era importance-based allocation into GRPO. The flat-gradient finding also means no
  module family is safely excludable — consistent with our all-module coverage. Caveat:
  the SFT-side >10x figure is attributed second-hand (Shi et al., 2024, as cited there) —
  not independently verified here.

### Spectral and Subspace Dynamics of LoRA in Supervised Fine-Tuning and Reinforcement Learning ([arXiv:2611.08414](https://arxiv.org/abs/2611.08414), 2026)

- **Takeaway:** On math reasoning, "RL concentrates the [singular] spectrum at every
  learning rate, while SFT expands it at moderate learning rates; moreover, RL rotates
  the singular subspaces much faster than SFT at small learning rates." The cause is
  isolated by interpolation: "group-mean baseline subtraction" (GRPO's advantage
  baseline). Tailoring the update — "in RL, we flatten the part of the update outside the
  current LoRA increment span to promote subspace rotation" — gives the best performance
  among compared methods in most settings.
- **Applies to us?** **Yes — the mechanistic core of this topic for us.** GRPO's own
  baseline shrinks the effective rank of LoRA updates (spectral concentration) — a
  dynamics-level capacity loss that nominal r16 does not protect against, and a plausible
  mechanism behind our breadth/entropy decay. Their spectrum-flattening regularizer is a
  concrete, cheap candidate intervention. Caveat: math RL; multi-turn group-relative
  advantages over 25-turn episodes are untested.

### Reasoning-Preserving Fine-Tuning of Post-RL LLMs with Null-Basis LoRA ([arXiv:2609.25618](https://arxiv.org/abs/2609.25618), 2026)

- **Takeaway:** RL-trained reasoning "activations concentrate in low-dimensional
  subspaces, leaving substantial null-space capacity for adaptation"; NB-LoRA
  reparameterizes LoRA through an estimated null basis so subsequent SFT "matches
  standard LoRA in adaptation performance" while "maintain[ing] reasoning accuracy near
  pre-fine-tuning levels," generalizing to held-out reasoning benchmarks.
- **Applies to us?** **Partially.** The direction is inverted (they SFT after RL; our
  constraint is RL-only, so the method as such is out of scope). Two things transfer:
  (a) independent evidence that RL-acquired behavior occupies a low-dimensional subspace,
  reinforcing the "r16 not capacity-bound" reading; (b) if later curriculum stages erode
  earlier stages' behaviors, a null-space constraint on new adapter directions is a
  PEFT-native, non-SFT way to protect them.

### Hybrid-LoRA: Bridging Full Fine-Tuning and Low-Rank Adaptation for Post-Training ([arXiv:2605.18822](https://arxiv.org/abs/2605.18822), 2026)

- **Takeaway:** In RLVR post-training (GRPO/GSPO), PEFT "often suffer[s] from a
  noticeable performance gap compared to full fine-tuning... for complex reasoning
  tasks." Hybrid-LoRA full-fine-tunes a small subset of modules — ranked by a
  "Hybrid-LoRA Score" for sensitivity to low-rank adaptation — and LoRAs the rest; it
  "closely matches full fine-tuning performance under a 10% full fine-tuning module
  budget," improving "up to 5.65% and on average 4.36%" over the best PEFT baseline.
- **Applies to us?** **Partially — the dissenting voice, and a module-ranking tool.**
  This is the one paper claiming a real LoRA-vs-full-FT gap under RLVR, in tension with
  the rank-1-trajectory and LoRA-equivalence results above; the disagreement is itself
  informative (the gap may live in specific modules, not in rank). The hybrid conflicts
  with our locked serving constraint (policy served as base + LoRA), but the sensitivity
  score is the principled way to decide which module families (GatedDeltaNet vs
  attention vs MLP) deserve rank first if r16 grows.

### Reasoning and Tool-use Compete in Agentic RL: From Quantifying Interference to Disentangled Tuning ([arXiv:2602.00994](https://arxiv.org/abs/2602.00994), 2026)

- **Takeaway:** Co-training reasoning and tool-use on shared parameters in agentic RL
  causes interference — "misaligned gradient directions," quantified by their Capability
  Effect Attribution (CEA). DART, which "decouples parameter updates for reasoning and
  tool use via separate low-rank adaptation modules," "outperforms all joint-optimization
  baselines and approaches the 2-Agent upper bound across thirteen benchmarks on
  retrieval-augmented QA and NL2SQL."
- **Applies to us?** **Yes — the most actionable target-modules result.** Our
  restraint-vs-completion tension is plausibly the same phenomenon: two capabilities with
  conflicting gradients sharing one adapter. Splitting adapter capacity by behavior/token
  type (act vs abstain vs reason) keeps a single policy — the modules sum into one
  adapter at serve time, so it stays within the base + LoRA eval contract with no
  test-time ensembling. CEA is also a ready-made instrument to test the interference
  hypothesis on our traces. Caveat: their domains are shallower than 25-turn finance
  tool flows.

### WARP: On the Benefits of Weight Averaged Rewarded Policies ([arXiv:2406.16768](https://arxiv.org/abs/2406.16768), 2024)

- **Takeaway:** Merging RL-trained policies in weight space — an exponential moving
  average as a dynamic KL anchor, spherical interpolation across independently
  fine-tuned policies, and linear interpolation back toward the initialization, applied
  iteratively — "progressively refin[es] the KL-reward Pareto front, achieving superior
  rewards at fixed KL" on GEMMA policies.
- **Applies to us?** **Partially — mechanics, not objective.** We have no reward model
  and no KL anchor, but the mechanics transfer: EMA / checkpoint weight-averaging is an
  ensemble-free stabilizer that fits the locked eval contract (a merged policy is a
  single policy) and could damp the +-5-10 pt checkpoint-to-checkpoint noise; merging
  independently-seeded runs is the natural extension. Caveat: demonstrated for RLHF with
  KL; untested under verifiable-reward GRPO.

### Model Merging Scaling Laws in Large Language Models ([arXiv:2509.24244](https://arxiv.org/abs/2509.24244), 2025; ICML 2026)

- **Takeaway:** Merging follows "a compact power law that links model size and expert
  number: the size-dependent floor decreases with model capacity, while the merging tail
  exhibits clear diminishing returns in the number of experts," holding across Average,
  TA, TIES, and DARE. "Most gains arrive early, and variability shrinks as more experts
  are included"; gains fall "roughly as 1/k."
- **Applies to us?** **Partially.** Sets expectations if we merge checkpoints or
  specialist adapters: the first few merges carry almost all the gain, and the ceiling is
  set by base-model capacity — with a 4B base, merging cannot manufacture GLM-5.3-level
  performance. Enables planning a merge experiment cheaply (predict returns before
  running it).

### Position: Pause Recycling LoRAs and Prioritize Mechanisms to Uncover Limits and Effectiveness ([arXiv:2506.13479](https://arxiv.org/abs/2506.13479), 2025)

- **Takeaway:** Reusing LoRAs via merging or routing "often fails to logically integrate
  knowledge across disjoint fine-tuning datasets, especially when such knowledge is
  underrepresented during pretraining"; both parameter averaging and dynamic adapter
  selection fail composition on synthetic two-hop reasoning and math word problems. The
  paper "cast[s] doubt on its feasibility as a truly data-free approach."
- **Applies to us?** **Yes — as the boundary condition on merging.** Never-pass carrier
  tasks are exactly the shape that defeats merging: the deciding rule is rare in
  pretraining and lives in a message the request only alludes to. Do not expect merging a
  restraint-focused adapter with a completion-focused adapter (or adapters across
  construct mixes / stages) to compose that knowledge; composition must come from the
  training signal, not merge arithmetic.

### The Illusion of Diversity: Aligning LLM Exploration via Effective Entropy ([arXiv:2611.15493](https://arxiv.org/abs/2611.15493), 2026; NeurIPS 2026)

- **Takeaway:** Token/sequence entropy is "blind" — it "structurally fail[s] to
  distinguish between effective reasoning and potential hallucinations," creating "an
  illusion of diversity, where high entropy tends to signal chaotic degeneration."
  Effective Entropy counts "diversity exclusively within the valid subspace"; VEPO builds
  it into RLVR and beats GRPO on six math benchmarks (1.5B and 7B
  DeepSeek-R1-Distill-Qwen models), with "more distinct strategies on commonly solved
  MATH500 problems" under matched-correct evaluation and three-seed comparisons.
- **Applies to us?** **Partially — adjacent to the LoRA topic, but aimed at two named
  pain points.** Our entropy decay (0.46 -> 0.31) may partly be healthy noise removal
  rather than exploration loss; channels-tried (3.19 -> 1.56) is already a
  validity-aware, behavior-level signal. A validity-aware entropy diagnostic (diversity
  within passing/plausible rollouts) would settle which story is true before paying for
  anti-collapse interventions. Any VEPO-style objective change must stay within the
  verifiable-reward constraint.

### Recurrent-State Dynamics and Trust-Region Anchoring in Hybrid Linear-Attention LLMs Under RLVR ([alphaXiv](https://www.alphaxiv.org/abs/2612.recurrent-state-dynamics-trust-region-anchoring-hybrid-rlvr), 2026) (new, evening)

- **Takeaway:** Mechanistic study of exactly our architecture class: hybrid models
  "such as Qwen3.5-4B... interleave 24 Gated DeltaNet recurrent layers with 8
  full-attention layers, yet post-training with reinforcement learning with verifiable
  rewards (RLVR) still constrains only short-horizon output-token probabilities." Under
  high-LR unnormalized output-KL GRPO (lr 5e-5, single seed), hybrid Qwen3.5-4B "loses
  20.83 percentage points on 16K RULER and 41.67 points on 16K Variable Tracking while
  keeping exact-copy NIAH-MK at 100.0%," whereas pure-Transformer Qwen3-4B "loses 0.00
  points at 16K" (difference-in-differences -16.67/-33.33 pts, p = 0.0036/0.0025);
  freezing all 24 recurrent layers "still leaks 0.1413 peak drift through upstream
  representation shifts." The decisive control: "moving to a stabilized low-learning-rate
  trainer (sequence-mean normalization, zero-variance prompt masking, lr = 2 × 10⁻⁵)
  eliminates 16K and 28K RULER forgetting across every tested arm." RSA-GRPO-Neg —
  penalizing chunk-boundary Frobenius recurrent-state drift on negative-advantage
  rollouts only, with βKL = 0 — cuts final late-layer drift 13.7× below a differential
  two-LR LoRA arm and wins zero-shot procedural arithmetic by +14.93 points (3 seeds)
  while remaining "statistically indistinguishable" on held-out math and RULER; state
  anchoring "does not prevent output-head entropy explosion under unnormalized GRPO."
- **Applies to us?** **Yes — the first study found of GatedDeltaNet hybrids under GRPO
  with a LoRA arm, closing this note's zero-literature gap.** Three transfers:
  (a) the long-context forgetting risk of our architecture class is
  trainer-regime-dependent, and their stabilizers (sequence-mean normalization,
  zero-variance prompt masking, lower LR) are checkable config items before we blame
  the adapter; (b) chunk-boundary Frobenius state drift is a cheap stage-health metric
  we do not log; (c) output-KL does not constrain the recurrent state — a mechanism
  class for silent long-horizon degradation that our 25-turn episodes would surface as
  task failures. Caveats: single-author, alphaXiv-native (not peer-reviewed), key
  comparisons single-seed or n=3 — weight accordingly.

### Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention ([arXiv:2605.22791](https://arxiv.org/abs/2605.22791), 2026; NeurIPS 2026) (new, evening)

- **Takeaway:** Delta-rule linear attention's edit "still uses a single scalar gate to
  control two different things: how much old content to erase on the key side and how
  much new content to commit on the value side." Gated DeltaNet-2 separates them with
  "a channel-wise erase gate b_t and a channel-wise write gate w_t," "reducing to KDA
  when both gates collapse to the same scalar and to Gated DeltaNet when the decay also
  collapses." At 1.3B parameters on 100B FineWeb-Edu tokens it achieves "the strongest
  overall results among Mamba-2, Gated DeltaNet, KDA, and Mamba-3 variants," with the
  advantage "most pronounced on long-context RULER needle-in-a-haystack benchmarks."
- **Applies to us?** Architecture context, not recipe — our base ships the scalar-tied
  Gated DeltaNet this paper generalizes. Two uses: it names the design limitation
  (erase/write coupling) of the memory our LoRA adapters write into, and it implies
  that any long-context degradation we measure is architectural (fixable only by a
  next-gen base), not adapter-side. No RL or fine-tuning content.

### Kimi Linear: An Expressive, Efficient Attention Architecture ([arXiv:2510.26692](https://arxiv.org/abs/2510.26692), 2025) (new, evening)

- **Takeaway:** "A hybrid linear attention architecture that, for the first time,
  outperforms full attention under fair comparisons across various scenarios --
  including short-context, long-context, and reinforcement learning (RL) scaling
  regimes." Kimi Delta Attention "extends Gated DeltaNet with a finer-grained gating
  mechanism"; a 3B-activated/48B-total layerwise hybrid of KDA and Multi-Head Latent
  Attention "outperforms full MLA with a sizeable margin across all evaluated tasks,
  while reducing KV cache usage by up to 75%."
- **Applies to us?** **Partially — the healthy-end anchor for our architecture class:**
  GatedDeltaNet-family hybrids hold up under RL scaling regimes at frontier scale,
  countering the worry that hybrid memory is inherently RL-fragile. Scale and recipe
  mismatch flagged: 48B-total MoE with a full post-training stack, not 4B LoRA GRPO.
  Pairs with the alphaXiv study above, which shows the fragile end under unstable
  trainers.

### Evaluating Parameter Efficient Methods for RLVR ([arXiv:2512.23165](https://arxiv.org/abs/2512.23165), 2025) (new, morning)

- **Takeaway:** "The first comprehensive evaluation of over 12 PEFT methodologies
  under RLVR" (DeepSeek-R1-Distill families, math reasoning). Three findings:
  "structural variants, such as DoRA, AdaLoRA, and MiSS, consistently outperform
  LoRA"; "a spectral collapse phenomenon in SVD-informed initialization
  strategies (e.g., PiSSA, MiLoRA)," attributed to "a fundamental misalignment
  between principal-component updates and RL optimization"; and "extreme
  parameter reduction (e.g., VeRA, Rank-1) severely bottlenecks reasoning
  capacity." Body tables (via the paper's HTML; flagged — not in the abstract):
  full FT 44.9 vs LoRA (1.55% params) 42.5 vs rank-1 40.5 average accuracy, with
  r16 at 43.9; the hierarchy holds in Qwen-7B scaling experiments.
- **Applies to us?** **Yes — the sharpest LoRA-vs-full datapoint under RLVR yet.**
  A consistent ~2-point LoRA-vs-full gap plus a rank-1 bottleneck sits in
  tension with the rank-1-equivalence (LoRA Without Regret) and rank-1-trajectory
  (RELEX) results — resolvable as: RLVR *deltas* may be low-rank, but
  *constraining the search* to extreme low rank bottlenecks optimization. DoRA is
  now the twice-named drop-in alternative (also Structure Over Scale), so the
  cheap r16-vs-DoRA ablation is doubly motivated; SVD-style init tricks are
  now contraindicated under RL. Caveats: distilled-reasoner bases, math domain,
  scalar rewards.

### FuRA: Full-Rank Parameter-Efficient Fine-Tuning with Spectral Preconditioning ([arXiv:2605.22869](https://arxiv.org/abs/2605.22869), 2026) (new, morning)

- **Takeaway:** Identifies "spectral preconditioning as the missing ingredient:
  reparameterizing each weight matrix through its full-rank singular value
  decomposition (SVD) and freezing one singular basis constrains updates to the
  pretrained column space, yielding a preconditioned optimization scheme that
  outperforms unconstrained Full FT at the same trainable parameter count."
  FuRA factorizes W = LSR with "the large core L fixed to the pretrained
  block-wise SVD basis" and only R plus the singular values trained; it
  "consistently outperforms Full FT across multiple settings, including ... LLM
  reinforcement learning for mathematical reasoning," and the 4-bit QFuRA beats
  QLoRA.
- **Applies to us?** **Partially — the architectural answer to this note's
  spectral-concentration core.** Where the spectrum-flattening regularizer
  (2611.08414) fights GRPO's baseline-induced concentration inside the LoRA span
  and the effective-rank regularizer (below) widens it, FuRA sidesteps both by
  preserving the pretrained spectrum and adapting within it — beating *both*
  LoRA and full FT under RL. Not drop-in for us (a new adapter class changes the
  serving contract), but it names the design axis any r16 follow-up should
  measure: spectral structure, not just parameter count.

### Maximizing Capacity Utilization of LoRA Adapters for Mitigating the Learning-Forgetting Trade-off ([arXiv:2611.17191](https://arxiv.org/abs/2611.17191), 2026) (new, morning)

- **Takeaway:** LoRA "often underperforms full fine-tuning, especially in
  heterogeneous and continual-learning settings in which substantial forgetting
  occurs"; the identified contributor is that "standard LoRA updates have
  effective rank far below their configured rank, limiting how broadly the update
  energy is distributed." Fix: "a simple, stable, differentiable, and SVD-free
  Rényi-2 effective-rank regularizer" on the LM loss — in mixed-domain rank
  sweeps on three models with multiple seeds, "a penalty weight of λ=0.01 lowers
  mean Wiki perplexity at every tested rank of at least 16 relative to
  unpenalized LoRA," and "effective rank is not only a post-hoc diagnostic of
  adapter quality, but a trainable objective for improving the learning-forgetting
  frontier."
- **Applies to us?** **Yes — closes this note's effective-vs-nominal-rank open
  from the SFT side, in our rank regime (≥16).** One differentiable penalty term
  makes effective rank trainable; under GRPO the collapse mechanism differs
  (group-mean baseline, 2611.08414), so its RL transfer is the open question —
  but the paper's diagnostic (effective rank ≪ configured rank by default)
  is exactly what our own SVD logging should expect to see at stage boundaries.

### Learning Rate Scaling across LoRA Ranks and Transfer to Full Finetuning ([arXiv:2602.06204](https://arxiv.org/abs/2602.06204), 2026) (new, morning)

- **Takeaway:** The μA framework characterizes how optimal LoRA LR should scale
  with model width and adapter rank: "two regimes: one where the optimal learning
  rate remains roughly invariant across ranks, and another where it scales
  inversely with rank," with the regime set by initialization and the LoRA
  scaling factor α. It also identifies "a configuration that allows learning rate
  transfer from LoRA to full finetuning"; experiments "across language, vision,
  vision–language, image generation, and reinforcement learning tasks validate
  our scaling rules" (the RLVR results sit in the paper's Fig. 6, via HTML —
  flagged).
- **Applies to us?** **Yes — the rank×LR-sweep gap now has theory plus RL
  validation.** Any rank ablation we run must first pin (init, α) and re-tune LR
  per the regime, or a rank change silently confounds LR — the exact false
  negative this note warned about. Bonus: the LoRA→full-FT LR transfer gives a
  cheap way to price a full-parameter control run if the LoRA-vs-full question
  ever needs a same-trainer answer.

### KDA+: Understanding and Mitigating Recurrent State Instability ([arXiv:2611.34051](https://arxiv.org/abs/2611.34051), 2026) (new, morning)

- **Takeaway:** Gated DeltaNet-2 "suffers from training failures during
  long-context training"; the mechanism: "the asymmetry between reading and
  modification directions during erasure ... yields non-normal erase operators
  whose directional gains accumulate across tokens, triggering exponential state
  growth even without new writes." KDA+ combines Kimi Delta Attention's
  symmetric delta update with "independent channel-wise erase and write gates
  while preserving non-expansive state propagation," with an "O(√T) upper bound on
  recurrent state growth." At 1.6B: +6.80 points 128K average RULER (recurrent
  setting) and +0.62 average across nine downstream tasks (hybrid setting) over
  GDN-2.
- **Applies to us?** **Architecture context, one generation ahead.** Our base
  ships the scalar-tied GDN that GDN-2 generalized, so this specific
  erase-asymmetry failure is not ours; but it is the pretraining-side mirror of
  the alphaXiv study's recurrent-state drift under RLVR — same signature
  (exponential/accumulating state growth), different trigger — and it firms the
  cheap health metric both papers point to: log recurrent-state norms at
  chunk boundaries during long episodes.

### Attention Amnesia in Hybrid LLMs: When CoT Fine-Tuning Breaks Long-Range Recall, and How to Fix It ([arXiv:2606.11052](https://arxiv.org/abs/2606.11052), 2026; EMNLP 2026) (new, morning)

- **Takeaway:** CoT SFT "systematically degrades long-context recall in hybrid
  linear-attention models" (HypeNet, Jet-Nemotron): "HypeNet-9B on NIAH-S2@256K
  decreases from 67.2% to 9.4%," worsening with harder retrieval and longer
  context. Mechanism: "CoT-SFT biasing attention gradients toward short-range
  patterns, disrupting query-key projections (W_Q, W_K) that are responsible for
  long-range routing." QK-Restore — training-free, restoring only W_Q/W_K from
  the pre-SFT checkpoint — recovers it ("HypeNet-5B ... improves S3@256K from
  65.4% to 76.4%") while preserving reasoning gains.
- **Applies to us?** **Yes — hybrid long-context fragility is
  fine-tuning-type-dependent, and the map now has both halves.** CoT-SFT breaks
  attention-side routing (this paper); unstable RLVR breaks recurrent-state
  stability (the alphaXiv study). Two consequences: (a) our fully-RL constraint
  avoids the SFT failure mode by construction — a concrete argument for the
  constraint on hybrid bases; (b) the damage concentrates in W_Q/W_K, which are
  LoRA targets in our stack — frozen bases plus low-rank deltas cannot fully
  overwrite routing projections, so our adapter setup is incidentally the
  protective geometry, and Q/K-projection drift is the thing to watch in our
  accumulated deltas.

### Coverage, Not Targeting: A Structural Regime in Multi-Turn Agent Credit Assignment ([arXiv:2609.02417](https://arxiv.org/abs/2609.02417), 2026) (new, midday)

- **Takeaway:** Defines verifier information density "V_d = k/C (the fraction of an
  agent's C-step causal chain whose per-turn correctness the verifier exposes)" and
  shows terminal-state verifiers "sit deep in a low-V_d regime where targeting is the
  wrong axis." On τ²-bench retail (base Qwen3-14B, with 8B and 4B reported for the
  scale analysis; training is GRPO with LoRA rank 16, lr 5e-5 — config from the paper
  body, not the abstract), "a continuous dense reward spread uniformly beats the sparse
  binary outcome reward (net-harmful on 4/5 seeds), while concentrating the same
  advantage on progress turns or on random turns is equally harmful: targeting is
  second-order." Mechanism: terminal verification collapses observable signal to a
  single final-write turn (k=1 in 98% of rollouts) while success requires a 5-8 step
  prerequisite chain (measured V_d ≈ 0.15 on τ², ≈ 0.4 on BFCL V3, synthetic crossover
  V_d* ~ 0.8). A ternary three-level reward retains 96% of the dense gain; the effect
  reproduces across families on a tool-specialized Llama-3.1 agent (ToolACE-2-8B,
  Δ = -0.048 over 32 pre-registered seeds); a reward-to-go arm reaches full-coverage
  parity; under binary rewards 0.50-0.75 of groups have nonzero advantage variance
  (mean 0.65) versus 0.75-1.00 (mean 0.90) under dense; on τ² the effect appears only
  above a capability floor ("the only open family of this scale class that cleared that
  benchmark's floor in our tests").
- **Applies to us?** **Yes — the first controlled study of our training-configuration
  class: GRPO + LoRA r16 on multi-turn tool agents with dense partial-credit rewards**
  (τ²-style DB-state verification), and it lands on our design's side: uniform dense
  beats binary (binary degrades the base), resolution is cheap (ternary ≈ uniform), and
  reward-to-go is the only targeting-adjacent arm that reaches parity. Three transfers:
  (a) V_d is measurable on our 712-assertion suite — count what fraction of the 25-turn
  causal chain our assertions expose before buying any per-turn credit machinery;
  (b) the group-trainability numbers (0.65 → 0.90 informative-group share) are the
  first published quantification of the zero-variance repair our partial credit claims;
  (c) the matched-concentration shuffled control is the pre-registered guard any
  per-turn credit claim must clear — and it predicts uniform spreading is the default
  those must beat. Caveats: single-first-update isolation ("longer-horizon training
  dynamics are outside the scope"), C=5-8 chains vs our 25 turns, softmax-attention
  Qwen3 bases (no GDN hybrid), 14B-primary.

### SFT or RL for Tool-Calling Agents? A Controlled Study Across Data, Method, and Scale ([arXiv:2609.17848](https://arxiv.org/abs/2609.17848), 2026; EMNLP 2026 REALM workshop) (new, midday)

- **Takeaway:** "We evaluate supervised fine-tuning (SFT) with LoRA, reinforcement
  learning (RL) via Group Relative Policy Optimization (GRPO), and SFT followed by
  GRPO across six Qwen3 models from 0.6B to 32B parameters, covering both
  in-distribution performance and cross-dataset transfer. SFT with LoRA is the
  strongest in-distribution method throughout the 0.6B-32B range and best in 15 out of
  18 experimental settings. On cross-dataset transfer, the methods are closer: GRPO
  wins 29 out of 54 settings where training and test datasets differ, but its margin
  over SFT averages under one point, and SFT->GRPO is rarely strongest in either
  comparison. Dataset mixing gives consistently strong transfer... Additional analysis
  further confirms that LoRA outperforms full-parameter fine-tuning, demonstrating that
  LoRA better preserves pretrained agentic behavior."
- **Applies to us?** **Yes, twice.** (a) The LoRA-vs-full question gains its first
  tool-agent-domain datapoint, and it favors the adapter: LoRA beats full FT because
  it "better preserves pretrained agentic behavior" — the forgetting-protection half of
  "learns less, forgets less" measured in our domain. Against the ~2-point math-domain
  LoRA deficit (2512.23165), the verdict is now domain-dependent, and for a staged
  curriculum on a post-trained base the adapter is the better-supported choice, not a
  compromise. (b) The SFT-vs-RL boundary is base-dependent: SFT-LoRA wins
  in-distribution on Qwen3 here while SFT degrades the post-trained Qwen3.5 line (Tmax,
  glm-qwen-recipes.md) — "already strong performance" remains the hinge — and RL's
  transfer edge averages under one point, bounding the fully-RL constraint's price at
  this scale. Caveats: tool-calling datasets, not 25-turn agents; the GRPO arm's
  parameterization is unstated in the abstract (LoRA-vs-full in the RL arm unverified —
  flagged); workshop paper.

### On-Policy Attention Linearization (OPAL) ([arXiv:2609.31947](https://arxiv.org/abs/2609.31947), 2026) (new, evening)

- **Takeaway:** Distilled hybrid models — most softmax layers replaced by linear
  attention; their students retain 9 of 36 full-attention layers and use "Gated
  DeltaNet (GDN) as the linear attention layer" (paper HTML, Table 5; flagged —
  abstract says only "linear attention") — "often collapse on long-context
  retrieval and reasoning tasks, particularly when operating in thinking mode,"
  because "linear attention layers must compress context into a fixed-size
  state, their errors compound over long sequences. As off-policy distillation
  never teaches the student model to recover from this drift, tasks that
  necessitate longer sequence lengths become especially challenging." OPAL has
  "the hybrid attention student sample its own long-context trajectories and
  receive[] dense supervision from the frozen full-attention teacher"; applied
  to Qwen3-4B and MiMo-7B-RL-0530 it recovers "87-94% of full-attention
  performance on commonsense reasoning, 100% on needle-in-a-haystack (NIAH)
  retrieval, and 83-93% on mathematical reasoning with only 3B training tokens,"
  without SFT or RLVR.
- **Applies to us?** Yes — mechanism and warning, not recipe. (a) Independent
  confirmation that recurrent-state drift compounds over long sequences and that
  recovery from it is an *on-policy learning problem*: "the student is never
  explicitly trained to recover from states induced by its own mistakes" under
  off-policy supervision. Our online GRPO rollouts are the only constraint-legal
  channel through which our GDN-hybrid policy learns to operate under its own
  drift — which short probes and static evals never exercise. (b) Their fix
  (frozen full-attention teacher) is banned under FULLY-RL, so the paper prices
  the risk instead: a hybrid never trained on its own long-horizon drift fails
  late-episode retrieval in ways brief evaluations miss. (c) Provenance flag:
  their students are *converted* hybrids (full-attention Qwen3-4B/MiMo-7B with
  attention layers replaced by GDN), not the shipped GDN-hybrid base we train;
  no LoRA, no RL, no partial credit — the distillation-side complement to the
  alphaXiv study's RL-side account of the same drift.

### Kwen: From Post-Trained Qwen to Fixed-State Recurrence ([arXiv:2612.28848](https://arxiv.org/abs/2612.28848), 2026) (new, 2026-12-26)

- **Takeaway:** Converts post-trained Qwen3.5 hybrid teachers into fully
  recurrent models: the teacher's GDN layers become ordinary Kimi Delta
  Attention and the teacher's full-attention layers become expanded-state KDA
  (ES-KDA), "doubling the recurrent state capacity at those former attention
  layers," with "compatible teacher projections and GDN decay parameters"
  transferred, then the replacement mixers adapted "under teacher supervision
  before fine-tuning the full model." Motivating mechanism for the fixed-state
  family: KDA-style compression means "later updates can overwrite earlier
  associations before a relevant query arrives, impairing long-range
  retrieval." At 2B and 4B the converted models "recover substantial
  performance on knowledge, mathematics, and coding," with "reasoning-intensive
  tasks improv[ing] more gradually"; Kwen 4B "averages 96.5% over nine tasks
  and six input lengths from 4K to 128K while keeping request-state allocation
  fixed," with a 131 MiB vs 4,158 MiB request cache at 128K and "1.65 times
  faster" optimized runtime.
- **Applies to us?** **Yes — architecture context and mechanism, not recipe**
  (teacher-supervised conversion is constraint-banned; no RL, no LoRA).
  (a) The fourth independent instance of GDN-family state-degradation
  sensitivity (with pretraining-side GDN-2/KDA+, RL-side alphaXiv, decoding-side
  HALO) and the first to state the failure as *content interference* —
  associations overwritten before the query arrives — rather than state-norm
  drift. Stated for KDA; our GDN is the same fixed-state delta-rule family with
  coarser gating (Kimi Linear, above). It is the most direct published
  mechanism candidate for our carrier failures: the deciding rule is written
  into the recurrent state early and subsequent tool outputs keep writing
  before the turn that needs it. (b) That state expansion at the former
  attention layers is what "support[s] capability recovery" says the binding
  constraint in this class is state capacity, not parameters — and our base
  keeps 8 full-attention layers carrying exactly that retrieval load.
  Caveats: conversion study (architecture surgery, not fine-tuning of a
  shipped hybrid); single submission, not peer-reviewed.

### Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers ([arXiv:2612.25687](https://arxiv.org/abs/2612.25687), 2026; NeurIPS 2026 SLM-Agents workshop) (new, 2026-12-26)

- **Takeaway:** Linear-attention models "compress their input into a
  fixed-size state and while processing tokens must decide what information to
  retain," so an advance question "should facilitate this selection." Tested on
  multi-document QA with the question placed before or after the context:
  "Contrary to expectation, both a recurrent model (RWKV-7 7.2B) and a hybrid
  model (Qwen3.5 0.8B) recall less when the question appears first."
  "Low-rank adaptation on question-first data reverses this result, enabling
  selective retention at lengths far beyond fine-tuning and even beyond the
  pretrained context window"; fine-tuning "makes state writing, erasing, and
  decay depend on question relevance, a behavior we call selective memory,"
  and "varying question reliability during training controls the trade-off
  between selectivity and breadth."
- **Applies to us?** **Yes — the closest GDN-cluster finding to the carrier
  mechanism, on our model family.** (a) Our episodes are question-first by
  construction (the user request precedes the environment messages carrying
  the deciding rule), and the default finding is that question-first placement
  *impairs* hybrid recall — a position-of-question effect no ingested paper
  covers, and a concrete reason the rule message may be weakly written into
  the GDN state or overwritten later (Kwen's mechanism, above). (b) LoRA alone
  trains relevance-gated state writing/erasing/decay — the recurrent layers'
  state mechanics are adapter-trainable, answering a piece of this note's
  GDN-as-LoRA-targets gap at 0.8B. (c) The trade-off dial warns both ways:
  our requests only *allude* to the deciding rule, so a question-relevance
  gate could discard exactly the alluded-to content — selective memory must
  not overshoot into dropping un-requested-looking but decisive messages.
  Caveats: 0.8B (below our band), multi-document QA not tool agents,
  adaptation is SFT-style (not RL), workshop paper.

### Eliciting the Recall Capacity of Linear Attention ([arXiv:2611.32969](https://arxiv.org/abs/2611.32969), 2026) (new, 2026-12-26)

- **Takeaway:** Linear attention shows "a disproportionate deficit relative to
  softmax attention in associative recall (AR) in language modeling,"
  investigated through natural-language evaluations, synthetic recall tasks,
  and targeted training interventions. State-size "quantif[ies] the role" in
  how many items can be recalled, "with a similar empirical scaling across the
  tested linear-attention architectures," and "even a single layer at scale
  can learn to retrieve thousands of associations across long distances."
  Yet "standard language model training does not reliably teach a linear model
  to copy from context, whereas a comparable softmax model learns to do so";
  in-context sentence repetition and context-sensitive loss reweighting
  "improve recall-intensive benchmark performance and narrow the long-distance
  AR gap to the softmax baseline" with no architecture, token-budget, or step
  changes, "at a slight cost to general language modeling." Conclusion: the
  architectures "have substantial capacity for recall," but their inductive
  biases and standard training "make it difficult to develop this capability
  without dedicated incentives."
- **Applies to us?** **Yes — the capacity-vs-incentive split for exactly our
  failure class.** GDN-side retrieval of a mid-episode rule is not a
  state-capacity wall — the capacity is present even in a single layer — it is
  an incentive problem: standard training leaves it underdeveloped. That
  reframes the 42 never-pass carrier tasks: rule retrieval is a behavior the
  base plausibly can express but our signal has not paid for (zero-variance
  groups block the payment), independent of adapter rank. Under FULLY-RL the
  "dedicated incentive" must be reward-side (assertions that score rule
  application) or data-side (rule-bearing surfaces in synthetic tasks); their
  levers (repetition, loss reweighting) are LM-training-side and so banned or
  out of reach. Caveats: pretraining/LM-training study, no RL, no LoRA; the
  tested architectures are not named in the abstract (flagged).

### NExt: Low-rank Optimization Trajectories Modeling for LLM RLVR Acceleration ([arXiv:2604.11446](https://arxiv.org/abs/2604.11446), 2026) (new, 2026-12-26 night — routed from the evening RL pass; compact in agentic-rl-methods.md)

- **Takeaway:** Re-examines parameter dynamics during RLVR and finds "the
  rank-1 subspace of the model does not evolve linearly, and its dominance
  over the original parameters is further amplified during LoRA training" —
  so prior linear parameter extrapolation is insufficient. NExt (Nonlinear
  Extrapolation of low-rank trajectories) "train[s] the model using LoRA and
  extract[s] the rank-1 subspace of parameter differences at multiple
  training steps," trains a predictor over the extracted subspaces, and
  "perform[s] the predict-extend process to extrapolate model parameters,
  achieving the acceleration of RLVR," reducing "computational overhead by
  approximately 37.5%" while remaining "compatible with a wide range of RLVR
  algorithms and tasks."
- **Applies to us?** **Yes — the #E084 pre-flight evidence from the
  rank/spectral side this note owns** (the pilot framing sits in the compact
  registration in agentic-rl-methods.md). (a) The dominant subspace of a
  LoRA-RLVR run both moves and *amplifies* non-linearly, so an average of two
  checkpoints is generically off-trajectory — the averaging pilot's parity
  gates are load-bearing, not a formality. (b) Rank-1 subspace extraction at
  multiple steps is a cheap, training-free diagnostic to run before any eval
  spend: check whether the candidate checkpoints share a dominant direction,
  and whether the run's own rank-1 dominance is still growing (averaging
  mid-growth freezes an immature direction). (c) It sharpens the tension with
  the linear-dynamics result (arXiv:2601.04537 above): the *full* trajectory
  may be near-linear while the *dominant rank-1* component is not — our SVD
  logging should track both. Caveats: an acceleration paper, not
  consolidation; math/code RLVR; working-paper status (not peer-reviewed);
  no multi-turn or partial-credit setting.

### LambdaMix: Steerable Multi-Objective Group-Relative Preference Optimization with Jointly Trained Low-Rank Adapters ([arXiv:2611.09634](https://arxiv.org/abs/2611.09634), 2026) (new, 2026-12-26 night — routed from the evening RL pass; compact in agentic-rl-methods.md)

- **Takeaway:** "Jointly trains one low-rank adapter per objective over a
  frozen base model," where "one preference vector selects the adapter
  mixture that generates responses and weights the separately normalized
  rewards used to update the adapters," so "a single training run supports
  changing preferences at inference without further optimization." On
  helpfulness/harmlessness and math-while-following-instructions across four
  models it "achieves higher hypervolume than all evaluated conditioned and
  policy merging baselines," while using "fewer training completions" and
  storing "fewer adapter parameters than a set of GRPO specialist policies";
  "varying adapter mixtures and objective weights together gives wider score
  ranges and higher coverage than varying either alone."
- **Applies to us?** **Yes, for the mixture surface — with the boundary
  stated.** (a) Weighted LoRA mixtures over a frozen base are trainable and
  steerable *under group-relative online RL*: mixture weights are a live dial
  during training, not just a post-hoc averaging knob. Constraint read: the
  "preference" is a multi-objective weighting vector, not preference-pair
  tuning — the banned family is not involved. (b) It is the trained form of
  the per-behavior adapter split this note already carries (DART,
  arXiv:2602.00994): act/restraint objectives as separate adapters composed
  by a weighting vector. (c) Boundary: LambdaMix trains its mixture jointly
  from scratch; #E084 averages checkpoints of *one* run post hoc — the paper
  validates the mixture surface, not the consolidation operation. Caveats:
  helpfulness/harmlessness and instruction-following objectives, not
  multi-turn partial-credit agents; adapter rank and model sizes unstated in
  the abstract (flagged); preprint, under review.

### When Model Merging Rivals Joint Multi-Task Reinforcement Learning: A Task-Vector Geometry Analysis ([arXiv:2607.16062](https://arxiv.org/abs/2607.16062), 2026; v2 2026-12-11) (new, 2026-12-26 night)

- **Takeaway:** Builds "the missing comparison" — merge vs the joint baseline
  merging claims to replace: two Qwen3-8B LoRA-r16 specialists (difficulty-1
  and difficulty-2 AppWorld tasks, LOOP in its on-policy regime, reward =
  fraction of the task's unit tests passed; all from the paper body, flagged)
  merged via TIES and RAM+ and pitted against a jointly trained model on the
  same data. "On task-goal completion, merging matches joint RL — and every
  merge variant is statistically indistinguishable." Geometry explains the
  null: the specialists' task vectors are "near-orthogonal (cosine 0.06–0.10)
  despite 65% support overlap," with sign agreement at chance and "a small,
  shared direction that grows over training," calibrated "against a
  random-init floor and a same-run ceiling to confirm it reflects learning,
  not the low-rank parameterisation" — random rank-16 adapters give
  |cos|<10^-4 while same-run checkpoint pairs reach cos ≈ 0.78–0.81 (body).
  "Because direction and support are decoupled, support- and sign-based
  merging (RAM, TIES) collapse to near-uniform averaging." On AppWorld's
  continuous per-task score, "joint and both specialists significantly
  outscore the merges (Wilcoxon p≤0.016)" — a metric-sensitivity result, not
  a capability claim: the effect "reverses relative to TGC," the merges track
  the per-task *average* of specialist competence, and joint shows no
  emergence over best-of-specialists (body).
- **Applies to us?** **Yes — the closest published configuration to #E084
  anywhere: LoRA r16, multi-turn tool agents, verifiable unit-test
  partial-credit rewards, merging under RL.** Four loads: (a) the
  floor/ceiling calibration is the pilot's parity-gate instrument verbatim —
  same-run checkpoint-pair cosine (expect ≈0.8) against a random-adapter
  floor (≈10^-4) brackets what "shared direction" means before any
  averaged-adapter eval is spent; (b) the partial-credit caveat is the
  sharpest warning: merges matched binary completions while losing diffuse
  partial-credit progress, so #E084's readout must pair nine-block pass-rate
  parity with per-assertion partial-credit deltas — the cost surfaces on the
  continuous metric first; (c) averaging is competence-averaging (tracks the
  per-task mean, not the max), so an averaged adapter should not be expected
  to recover either input's best behaviors; (d) 65% support overlap at cos
  0.06–0.10 is the caution against reading "same modules touched" as "same
  thing learned" — the confusion the intruder-dimension and
  spectral-concentration entries already flag. Boundary: cross-specialist
  merge-vs-joint, not same-run checkpoint averaging — the #E084 operation
  itself stays untested. Caveats: single seed per model, 8B (top of our
  band), AppWorld with LOOP/RLOO rather than GRPO, ~10 RL iterations.

### PoEM: Predicting RL Outcomes from Existing Policies ([arXiv:2609.30226](https://arxiv.org/abs/2609.30226), 2026) (new, 2026-12-26 night)

- **Takeaway:** Asks "given a new reward function, is it possible to predict
  the policy RL would produce without actually training on that reward?" —
  and answers yes: "if the new reward function can be written as a linear
  combination of existing ones, then the optimal policy can be expressed as a
  combination of the existing policies in log-probability space"; "even in
  cases where the rewards are not linearly connected, we observe that
  policies learned through RL often span an approximately low-rank subspace
  across rewards," with the combination weights "estimated using only the
  reward or basis policy outputs on the samples." Evaluated "across
  programmatic and learned rewards for open-ended generation, with additional
  experiments on math reasoning, tool calling, and image generation."
- **Applies to us?** **Partially — the averaging-surface boundary marker for
  #E084.** (a) The principled combination surface for RL policies is
  *log-probability space*, not weight space: a weighted log-prob combination
  of existing policies can approximate the policy a different reward mix
  would produce, without training. Our serving contract (base + one LoRA,
  single policy) cannot deploy a log-prob mixture, and freezing one into
  weights would be distillation (banned) — so weight-space adapter averaging
  is an approximation to an operation that is exact one space over, and its
  gap is measurable in log-prob terms. (b) The low-rank-across-rewards
  observation says consolidation-fork siblings plausibly share a low-rank
  log-policy subspace — checkable on stored rollouts with no training.
  Caveats: outcome-prediction is the goal, not consolidation; no LoRA or
  adapter-merging mechanics; tool calling appears only as an auxiliary
  experiment; model sizes unstated in the abstract (flagged); preprint.

### The Surprising Effectiveness of Deleting Weights in LLM Post-Training ([arXiv:2611.10866](https://arxiv.org/abs/2611.10866), 2026; NeurIPS 2026) (new, 2026-12-27 midday)

- **Takeaway:** "Zeroing fewer than 0.05% of its weights, with no other
  modification, matches full fine-tuning (FFT) at scale across three LLM
  post-training regimes: reinforcement learning with verifiable rewards,
  supervised fine-tuning, and on-policy distillation." Deletion Tuning "learns
  a binary mask over the gate projection of transformer blocks"; "the trained
  mask is hundreds to thousands of times smaller than the corresponding FFT
  checkpoint, and Deletion Tuning forgets far less." Under RL specifically, "its
  prior-task accuracy stays near the base level while FFT, LoRA, and random
  sparse fine-tuning lose up to 5.4 points." Geometry: analyzed "using stable
  rank, spectrum drift, and principal-weight overlap... Deletion Tuning is
  closest to FFT across the three measures."
- **Applies to us?** **Yes — the PEFT-under-RLVR axis gains a non-low-rank
  member whose retention claim lands on the staged curriculum.** (a) Under RL,
  deletion keeps prior-task accuracy near base while LoRA loses up to 5.4
  points — beside the tool-calling LoRA-beats-full result (2609.17848) this
  frames plain LoRA as the retention-weak member of the RL-PEFT family in
  sequential settings, the mirror image of the intruder-dimension story (LoRA
  adds directions; deletion removes them). (b) The geometry triad (stable rank,
  spectrum drift, principal-weight overlap) is a ready-made instrument set for
  our accumulated-adapter SVD logging at stage boundaries. (c) Not adoptable
  as-is: a gate-projection mask changes the serving contract, and the RL
  evidence is not multi-turn/partial-credit; model sizes unstated in the
  abstract (flagged).

### LiT: Towards Efficient Training for Continual Learning Intelligence ([arXiv:2611.41224](https://arxiv.org/abs/2611.41224), 2026) (new, 2026-12-27 midday)

- **Takeaway:** Asks whether parameter-efficient training needs low-rank
  parameterization at all: LiT "directly optimizes a uniformly random subset of
  model weight coordinates without imposing low-rank constraints." "Under
  matched trainable parameter budgets, LiT outperforms LoRA in both continual
  learning and reinforcement learning settings. On TRACE, LiT outperforms LoRA
  by up to 18.95 points in sequential learning, while reducing performance
  degradation relative to single-task training by up to 58.2% when merging
  independently trained updates." "In reinforcement learning, LiT outperforms
  both LoRA and full fine-tuning across all six evaluated settings," with
  "substantially less degradation to general capabilities and safety alignment"
  across both settings.
- **Applies to us?** **Partially — the second sparse-subset datapoint against
  LoRA under RL, in the sequential framing that matches our staged
  curriculum.** The load-bearing comparative claim: at matched parameter
  budgets, unstructured random sparse updates beat low-rank ones under RL — so
  beyond the registered math-domain (2512.23165) and tool-calling (2609.17848)
  datapoints, "which adapter geometry under RL?" is a three-way question
  (low-rank vs structured vs unstructured-sparse), and our all-module r16 sits
  in it by assumption, not by evidence. Caveats: model sizes and RL tasks
  unstated in the abstract (flagged); preprint; no GDN-hybrid bases, no
  multi-turn partial-credit agents.

### Steepest Paths First: The Initial Fisher Geometry of Reasoning RL ([arXiv:2611.39758](https://arxiv.org/abs/2611.39758), 2026) (new, 2026-12-27 midday)

- **Takeaway:** Decomposes RLVR weight displacements "using the pre-RL
  trajectory Fisher information matrix into a six-dimensional leading subspace
  D6 and its orthogonal complement E⊥" (Qwen3-0.6B primary). A single BF16
  weight shift along the top Fisher direction u0 — "roughly 10^-5 of all
  parameters carry half its energy" — "raises Qwen3-0.6B's held-out MATH
  accuracy by 13.77 percentage points and increases mean response length by a
  factor of 4.2." Splitting 40-step GRPO displacements: "restoring only the D6
  component reproduces about 60% of the held-out accuracy gain, while adding
  E⊥ recovers nearly all of the remainder." Dynamics: "Early in training,
  cross-problem reproducible reward gradients concentrate in D6 to release
  latent thinking or formatting habits in the base model (base-model mode
  arbitrage). Near step 20, these shared gradients weaken sharply alongside
  rising 4k truncation, and learning shifts toward diffuse updates in E⊥ that
  improve accuracy and error recovery from corrupted prefixes (orthogonal
  refinement)."
- **Applies to us?** **Yes — the sharpest geometry-level account of the split
  this note carries between low-rank deltas and what RL learns.** (a) It is the
  weight-space mechanism for the amplification line (2504.13837;
  sparse-policy-selection 2605.06241; thinking leakage 2610.14270): mode release
  concentrates in a ~10^-5-parameter subspace, while accuracy and
  error-recovery gains arrive as diffuse orthogonal updates — so rank-1
  trajectory evidence (RELEX) plausibly measures the mode-release half, and
  low-rank adapter capacity is the wrong shape for the refinement half,
  sharpening the storage-vs-optimization distinction. (b) The two-phase
  timeline (mode arbitrage → orthogonal refinement) is a stage-health readout
  our SVD logging can watch: deltas still highly concentrated late in a stage
  may mean the run is releasing modes, not refining. (c) 0.6B math single-turn;
  preprint; parameterization of the GRPO runs unstated in the abstract
  (flagged).

### Cannot Forget, Cannot Stop: Rounding to Nearest Stalls the Recurrent State of Hybrid Reasoning Models ([arXiv:2612.29580](https://arxiv.org/abs/2612.29580), 2026) (new, 2026-12-27 midday)

- **Takeaway:** "Serving engines such as vLLM often store the recurrent state
  of hybrid language models in bf16 to save memory. On problems from recent
  math competitions, all ten reasoning models we test hit the token limit more
  often with bf16 than with fp32. At budgets up to 32K tokens, accuracy drops
  by up to 9.2 points where vLLM defaults to bf16 and 20 points when bf16 is
  chosen manually or via deployment recipes." Cause: "rounding to nearest...
  stalls updates smaller than half a unit in the last place (0.5 ULP). The
  Gated DeltaNet models we study lose state decay in their slowest heads,
  while Nemotron's Mamba-2 models lose small writes." Repairs: "bf16 with
  stochastic rounding matches fp32, as does our deterministic fp32-scale
  format on Gated DeltaNet." In practice "heavy load can mask the failure
  because vLLM rebuilds the state from tokens after preemption."
- **Applies to us?** **Yes — an eval-infrastructure confound for exactly our
  architecture class, and the GDN state-degradation cluster's first
  serving-side member.** (a) If our eval server stores the GDN recurrent state
  in bf16 (the vLLM default), slow-decay heads silently lose state decay,
  rollouts hit token limits more often, and accuracy can drop by up to 9.2
  points — a config-level bias that masquerades as policy behavior and lands
  directly on our per-turn-cap pathologies; the preemption-masking clause means
  it bites hardest on quiet, low-load eval runs. Action: audit
  recurrent-state precision in the serving stack before reading any
  cap-hitting or late-episode failure as capability. (b) Mechanism-wise it
  joins pretraining-side state growth (GDN-2/KDA+), RL-side drift (the alphaXiv
  study), and decoding-side degradation (HALO) as the numerics leg of the same
  story. (c) Math-competition evals, not tool agents; ten models, sizes
  unstated in the abstract (flagged); preprint.

### GRPO Training Dynamics for Small Language Models ([arXiv:2609.39321](https://arxiv.org/abs/2609.39321), 2026) (new, 2026-12-28)

- **Takeaway:** "A systematic study of GRPO fine-tuning for SLMs ranging from
  1.5B to 7B parameters under a practical single-node 8xA100 compute budget,"
  spanning "multiple model families and reasoning domains, including
  mathematics, coding, and multiple-choice question answering (MCQ) in
  science." Analyzes "how group size affects policy convergence, training
  stability, and downstream benchmark performance," characterizes
  "tensor-level update dynamics during GRPO training," and investigates
  "whether the choice of LoRA target modules and layers can improve the
  performance of GRPO-tuned models." Headline split: initial GRPO-tuned models
  "outperform their base counterparts on approximately 80% of mathematical
  benchmark evaluations" but "demonstrate limited capability on MCQ and code
  reasoning tasks"; "guided by our mechanistic evaluations, we refined our
  LoRA and reward-shaping configurations to improve performance in latter
  domains."
- **Applies to us?** **Yes — the first found paper that varies LoRA target
  modules and layers under one GRPO recipe, inside the 1.5B-7B band, across
  multiple families.** (a) The module-coverage half of this note's anchor
  (all-layer, MLP-inclusive coverage) has SFT-era and single-study support
  under RL; this is direct variation evidence that module/layer choice moves
  GRPO outcomes, with tensor-level update dynamics as the mechanism window —
  the same class of readout our accumulated-adapter SVD logging planned.
  (b) The group-size axis (convergence, stability, downstream score) is a
  config dial we hold fixed; their sweep is the published neighbor any
  group-size change should be read against. (c) The domain split (~80% of
  math evaluations improved, MCQ/code limited until LoRA and reward-shaping
  refinement) is another instance of the base-competence /
  domain-conditionality pattern the sibling note carries
  (small-model-capacity.md). Caveats: math/coding/MCQ reasoning, not tool
  agents; no partial-credit rewards; LoRA rank and exact module sets unstated
  in the abstract (flagged); a practical-guidance study at single-node scale.

### T-Router: Learning Thalamic Routing for Reasoning with Parameter-Efficient Reinforcement Learning ([arXiv:2609.39109](https://arxiv.org/abs/2609.39109), 2026) (new, 2026-12-28)

- **Takeaway:** Parameter-efficient RL "aims to improve reasoning with a
  compact trainable interface to a pretrained model"; T-Router "concentrates
  adaptation on the reuse of completed computations": "a compressed,
  addressable bank preserves block changes; a depth-recurrent controller
  conditions their selection and relative-scale writeback" — "learn which
  earlier contributions a receiving layer uses, and with what influence" —
  while "correctness rewards train the interface while preserving backbone
  parameters and layer order." On an 8.95B-parameter backbone, T-Router
  allocates "41.73M parameters (0.466% of the backbone)" and achieves
  "83.64 +/- 1.16 MathAvg after GSM8K RL, compared with 73.79 +/- 1.83 for
  full-parameter GRPO across three evaluation rounds"; "at a comparable
  parameter budget and with matched retries, it exceeds LoRA's 77.28 +/- 1.95
  MathAvg, improving all three task families and raising mean AIME accuracy
  from 48.33 to 60.56." "Capacity-controlled comparisons favor addressable
  block changes and recurrent context; separate search training extends the
  interface to tool-mediated reasoning."
- **Applies to us?** **Partially — the fourth PEFT-geometry datapoint under
  RL, and the strongest matched-budget comparison against LoRA yet.**
  (a) Beside deletion masks (2611.10866) and random sparse subsets
  (2611.41224), the "which adapter geometry under RL?" question gains
  computation-reuse routing: an addressable bank of block changes with a
  recurrent controller beats both LoRA and full-parameter GRPO on their
  suite — plain low-rank adapters now trail at least three alternative
  geometries under RL evidence, each with a retention or capacity story
  attached. (b) The capacity-controlled comparison design
  (parameter-budget-matched, matched retries) is the instrument pattern the
  r16-vs-DoRA ablation this note names as cheapest already follows. (c) Not
  adoptable for us: a new interface class changes the base+LoRA serving
  contract, the backbone is 8.95B math-reasoning, and the tool extension is
  "separate search training," not multi-turn RL. Caveats: single backbone;
  math/retrieval domains; preprint; interface internals beyond the
  bank/controller split unstated in the abstract (flagged).

### Orthogonal Subspace Learning for Language Model Continual Learning (O-LoRA) ([arXiv:2310.14152](https://arxiv.org/abs/2310.14152), 2023; EMNLP 2023 Findings) (new, 2026-12-28 midday — loop-question anchor)

- **Takeaway:** "Orthogonal low-rank adaptation (O-LoRA)" for continual learning:
  "O-LoRA learns tasks in different (low-rank) vector subspaces that are kept
  orthogonal to each other in order to minimize interference," "induces only
  marginal additional parameter costs and requires no user data storage for
  replay," and "outperforms state-of-the-art methods" on continual-learning
  benchmarks while it "excels in preserving the generalization ability of LLMs
  on unseen tasks."
- **Applies to us?** **Yes — the namesake anchor for the orthogonal-subspace
  question, SFT-side.** The mechanism is PEFT-native and constraint-legal under
  FULLY-RL: a projection/regularization on adapter gradients that keeps each
  new task's low-rank updates off the span of previously learned subspaces —
  no supervision change. What does not transfer: all evidence is sequential
  SFT with supervised objectives and clean task boundaries — nothing about
  advantage-weighted updates, group-relative baselines, or a fixed champion
  policy as the protected reference. The RL-side survival question is answered
  by the GRPO-side entries below; O-LoRA supplies the projection mechanics and
  the retention claim only.

### Sculpting Subspaces: Constrained Full Fine-Tuning in LLMs for Continual Learning ([arXiv:2504.07097](https://arxiv.org/abs/2504.07097), 2025) (new, 2026-12-28 midday — loop-question anchor)

- **Takeaway:** Continual full fine-tuning via adaptive SVD: the method
  "dynamically identifies task-specific low-rank parameter subspaces and
  constrains updates to be orthogonal to critical directions associated with
  prior tasks, thus effectively minimizing interference without additional
  parameter overhead or storing previous task gradients." On encoder-decoder
  (T5-Large) and decoder-only (LLaMA-2 7B) models it "achieves state-of-the-art
  results, up to 7% higher average accuracy than recent baselines like O-LoRA,"
  and "maintains the model's general linguistic capabilities,
  instruction-following accuracy, and safety throughout the continual learning
  process by reducing forgetting to near-negligible levels."
- **Applies to us?** **Partially — the second anchor, and the one that names
  what the protected set is.** Its protected set is the prior tasks'
  "critical directions," estimated adaptively per module from accumulated
  deltas — exactly the estimator a champion-orthogonal specialist program
  needs, since our champion is a weight-averaged blend whose used directions
  must be estimated rather than read off a single run. Boundaries: full
  fine-tuning (not adapter-side), SFT objectives, and the constraint is
  against prior-task directions inside one lineage — not a fixed champion
  policy during RL, and no verifiable rewards anywhere.

### Unraveling LoRA Interference: Orthogonal Subspaces for Robust Model Merging (OSRM) ([arXiv:2505.22934](https://arxiv.org/abs/2505.22934), 2025; ACL 2025) (new, 2026-12-28 midday — loop-question anchor)

- **Takeaway:** LoRA merging fails through "a previously overlooked interplay
  between model parameters and data distributions"; OSRM "constrain[s] the
  LoRA subspace *prior* to fine-tuning, ensuring that updates relevant to one
  task do not adversely shift outputs for others." The constrained subspaces
  "can seamlessly integrate with most existing merging algorithms, reducing
  the unintended interference among tasks"; across eight datasets, three
  widely used LMs and two large LMs, the method "not only boosts merging
  performance but also preserves single-task accuracy" and "exhibits greater
  robustness to the hyperparameters of merging."
- **Applies to us?** **Yes — the specialist-program template, and the bridge
  between this note's two live axes (subspace constraint and merging).**
  Pre-constraining each specialist's LoRA subspace so its updates cannot shift
  outputs another specialist owns is the published design that would make
  blend-style averaging safe as the parent count grows — the exact
  dilution-with-more-parents failure the 3-way blend read showed. Boundaries:
  SFT-side fine-tunes, merging of separately trained experts, no RL, no
  verifiable rewards; the constraint is applied at fine-tuning time, so an RL
  version must project GRPO's adapter gradients — the survival question below.

### DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts ([arXiv:2612.39741](https://arxiv.org/abs/2612.39741), 2026; ICLR 2027) (new, 2026-12-28 midday — routed from the frontier-recipes pass)

- **Takeaway:** Existing merging methods "are largely developed for supervised
  fine-tuning and do not account for the distinctive structure of
  reinforcement learning with verifiable rewards (RLVR) updates," which
  exhibit "(i) apparent sparsity under low-precision representation, and (ii)
  substantial heterogeneity in update energy across experts." These properties
  "make sparsification-based heuristics unreliable and cause existing spectral
  methods to impose an uneven, supply-determined allocation of delivered
  energy, which strongly affects axis-wise recovery after merging." DESA
  "explicitly reallocates expert-level delivered energy while preserving a
  shared spectral frame," introducing "controlled budget equalization across
  experts together with retention floors that prevent under-allocation to
  experts whose capabilities are sensitive to reduced budget"; "across both
  language and vision-language RLVR expert pools, DESA consistently
  outperforms strong baselines in average accuracy and recovery."
- **Applies to us?** **Yes — the averaging axis gains its first merging method
  built for RLVR structure, and it names the mechanism behind our dilution
  read.** (a) Update-energy heterogeneity across RL-trained experts means
  uniform/spectral averaging under-allocates low-energy parents — the
  published form of the 3-way blend's losses concentrating on the
  1/6-weight member's exclusives; DESA's retention floors are the named
  repair to pre-register against blend dilution. (b) It composes with the
  registered cluster rather than replacing it: Sparsity Curse
  (2606.18521, [distillation-and-warm-start.md](distillation-and-warm-start.md))
  supplies the fragility mechanism, PSA (2612.03299, same note) the
  spectral-frame + polar-orthogonalization approach, merge-vs-joint
  (2607.16062 above) the pc-vs-completion metric split — DESA adds the
  energy-allocation layer on top. (c) Boundaries: cross-expert pools (not
  same-run checkpoint averaging — the #E084 operation stays untested),
  language/VLM RLVR pools with model sizes and domains unstated in the
  abstract (flagged); no multi-turn partial-credit agents.

### GCPO: Diagnosing and Constraining Subspace Geometry in Rollout RL for LLMs ([arXiv:2608.11674](https://arxiv.org/abs/2608.11674), 2026) (new, 2026-12-28 midday)

- **Takeaway:** Introduces "Principal-Subspace Overlap, a dimension-corrected
  measure of individual rollout updates relative to the dominant singular
  subspaces of pretrained weights. Despite low average overlap, transient
  spikes often precede performance degradation." GCPO (Geometrically
  Constrained Policy Optimization) "applies hard bilateral orthogonal
  projections to constrain updates to the complementary subspaces, preventing
  such excursions by construction." Across "mathematical reasoning, code
  generation, and tool-use tasks on Qwen3-8B and GLM4-9B, GCPO consistently
  outperforms GRPO and recent variants, including DAPO and GSPO, improving
  over the base models and the strongest baseline by up to 27.69 and 2.37
  points, respectively," while it "preserves general capabilities, eliminates
  response-length inflation, and stabilizes policy entropy."
- **Applies to us?** **Yes — the first published hard orthogonal-subspace
  constraint inside GRPO-family RL, and the loop question's survival answer.**
  (a) The constraint (project each rollout's update off the dominant singular
  subspaces of the pretrained weights) survives advantage-weighted updates and
  is *stabilizing*: entropy stabilizes, length inflation disappears, general
  capabilities hold — and the failure mode it prevents (subspace-overlap spikes
  preceding degradation) is our late-stage-collapse family, suggesting
  per-step subspace-overlap logging as a stage-health readout beside the
  existing SVD instrumentation. (b) The reference is pretrained-weight
  subspaces, not a champion's used directions — the champion-complement form
  stays untested — but the projection machinery, the diagnostic, and the
  stability result are directly portable to a LoRA-side implementation
  (project the adapter gradient instead of the full update). (c) Boundaries:
  parameterization unstated in the abstract (flagged — the measure implies
  full-parameter updates), 8B-9B, reasoning/tool-use benchmarks rather than
  25-turn partial-credit episodes; preprint.

### Not How Many, But Which: Parameter Placement in Low-Rank Adaptation ([arXiv:2605.12207](https://arxiv.org/abs/2605.12207), 2026) (new, 2026-12-28 midday)

- **Takeaway:** The parameter-placement problem — a fixed budget of k
  trainable entries in LoRA's B matrix (A frozen): "under supervised
  fine-tuning, random and informed subsets achieve comparable performance.
  Under GRPO on base models, random placement fails to improve over the base
  model, while gradient-informed placement recovers standard LoRA accuracy."
  Mechanism: "SFT gradients are low-rank and directionally stable, so any
  subset accumulates coherent updates; GRPO gradients are high-rank and
  near-orthogonal across steps, so only elements with consistently signed
  gradients retain the learning signal." The scoring procedure "identifies
  these critical parameters in under 10 seconds at less than 0.5% of training
  cost," and selected parameters "concentrate on residual-stream-writing
  projections (V, O, Down), stable across model families and scales
  (1.5B - 8B)."
- **Applies to us?** **Yes — the sharpest mechanism evidence on what survives
  GRPO's advantage-weighted updates, plus a target-module finding.**
  (a) GRPO's per-step gradients being near-orthogonal *across steps* cuts both
  ways for an orthogonal-complement specialist: a fixed subspace constraint
  does not fight GRPO's own geometry (updates are already near-orthogonal
  step-to-step), but the signal that survives a projection concentrates where
  gradients keep a consistent sign — so the pre-flight for any
  champion-complement arm is to compare the champion's used directions
  against the specialist's consistently-signed gradient directions (overlap =
  the falsifier). (b) The V/O/Down (residual-stream-writing) concentration is
  a placement prior for any subspace-constrained arm and joins the
  module-coverage evidence (2609.39321 above). Caveats: base models, math,
  B-matrix entry placement (unstructured sparse) rather than subspace
  projection; preprint.

### Weight-Space Geometry of Offline Reasoning Training ([arXiv:2606.23740](https://arxiv.org/abs/2606.23740), 2026; ICML 2026 workshop) (new, 2026-12-28 midday)

- **Takeaway:** Trains "six methods (SFT, RFT, DFT, RIFT, Offline GRPO, DPO)
  on identical math rollouts from a single base model (Qwen3-4B) with
  attention-only LoRA," analyzing deltas via "cosine similarity,
  principal-angle subspace analysis, linear mode connectivity, and CKA."
  Findings: "SFT, RFT, and RIFT have nearly colinear weight deltas (cosine
  >= 0.97, top-1 principal angle ~7 deg median over 144 modules)";
  "Offline GRPO adds a substantial component orthogonal to the SFT direction
  (~67% globally, up to ~86% in late layers) while staying in the SFT loss
  basin"; and "DPO sits in a near-orthogonal subspace, shows a
  mode-connectivity barrier, and collapses late-layer CKA to ~0.46" (DPO also
  tops accuracy at a 10x smaller learning rate, so norm and accuracy gaps
  reflect loss and optimizer choices jointly — the authors flag the
  learning-rate-matched comparison as future work).
- **Applies to us?** **Partially — Qwen3-4B LoRA-scale evidence that
  GRPO-family updates naturally carry a large orthogonal component relative
  to other training directions.** For the loop question this is the raw
  material: RL updates already move in directions SFT-style training does
  not, so a champion-orthogonal specialist is not fighting the optimizer's
  natural geometry. For the averaging axis it adds the same warning as NExt
  and the Fisher split: deltas rich in orthogonal components (GRPO, DPO)
  behave differently under weight-space combination than colinear ones, with
  DPO's mode-connectivity barrier the published extreme of merging across
  near-orthogonal subspaces. Caveats: offline losses on teacher rollouts
  (distillation-adjacent setting), attention-only LoRA, single-turn math,
  workshop paper — weight accordingly.

### How Long Can a Delta-Rule Memory Keep a Changing Fact? ([arXiv:2612.43991](https://arxiv.org/abs/2612.43991), 2026) (new, 2026-12-29)

- **Takeaway:** Delta-rule layers (DeltaNet, Gated DeltaNet) "store facts in
  one matrix that every token erases a little and rewrites." Left alone, the
  mean half-life of what a head writes is "at most about 0.69 d/b tokens for
  independent, identically distributed tokens, for key dimension d and mean
  write strength b, whatever the keys and the keep gate" (4d/b for dependent
  tokens in stationary text), and the mean per-token update "ranks the
  half-lives of the heads within each of five public checkpoints with rank
  correlation 0.898 to 0.993." For changing facts, "a value copied from read
  to write collects the interference of every read," with an exact count of
  how many changes a value is guaranteed to survive under bounded read
  strength and interference; a value "snapped to the nearest valid value at
  each change survives any number of changes if every read error stays below
  a threshold" (logarithmic width suffices for snapping where copying needs
  linear). Empirically, a small trained Gated DeltaProduct memory "fails after
  about 2000 to 2500 updates even with longer training texts," per-step value
  correction carries it to 16,000, and "on a Gated DeltaNet memory neither the
  unmodified memory nor the codes learn the task, while the network lasts in
  all ten."
- **Applies to us?** **Yes — the GDN cluster's first survival arithmetic,
  aimed at exactly the carrier mechanism.** (a) The rule written into the
  state at an early turn is a "fact" whose survival is bounded per head by
  ≈0.69·d/b (i.i.d.) or 4d/b (stationary text) tokens — so whether a carrier
  rule can in principle survive from its message to the turn that needs it is
  computable per head from write-strength statistics, a free pre-check that
  composes with the cluster's existing instruments (Kwen's
  overwrite-before-query interference is the discrete-write companion to this
  continuous per-token erosion; the alphaXiv chunk-boundary drift metric is
  the training-side readout). (b) Read-interference is a second decay channel
  the cluster lacked: every re-read of the rule degrades it, and our agents
  re-read state through tool calls, so late-episode rule re-reads arrive
  pre-eroded. (c) The head-ranking statistic (mean per-token update predicts
  half-life at ρ 0.898-0.993) makes the check cheap — no half-life
  measurement needed. (d) The state-tracking failure (an uncorrected GDN
  memory never learns the task) is a capacity datum against the
  latent-capacity reading (2611.32969 above) and beside Delta-Softmax's
  rank-ceiling counterpoint: capacity is architecture- and
  correction-conditional, which keeps the repair frame training-signal-side
  for us (their corrections are architecture-side). Caveats: single-author
  preprint; idealised-memory theory plus small trained memories (Gated
  DeltaProduct, a GDN memory), not shipped hybrid LLMs under RL; the five
  public checkpoints are unnamed in the abstract (flagged); no LoRA, no RL.

### SpillKV: Recoverable Forgetting with Bounded Working Memory (arXiv:2612.24831, 2026) (new, 2026-12-29 midday — routed from the 2026-12-29 tools pass)

- **Takeaway:** A bounded-working-memory paradigm for hybrid
  recurrent-attention backbones (GDN + GQA), "organized by when the question
  is known." Write side: "a lightweight write-time router learns recoverable
  forgetting: keeping implicit constraints that would otherwise go unsearched
  while letting easily locatable passages spill to the archive, outperforming
  forced retention even when allowed to leave slots empty." Read side:
  query-first streaming "pins the question in front and reads arbitrarily
  long inputs in one pass under constant GPU memory: GDN recurrent state
  tracks what to look for across chunks, while a bounded GQA pool preserves
  what was said via online rescoring." On frozen 9B and 35B models up to 1M
  tokens it "approaches full-context KV caching on long-document benchmarks,
  and matches or surpasses it on implicit-constraint and selective-retention
  tasks, at a fixed memory footprint"; the authors name their own open
  challenge: "recognizing autonomously when evidence is missing remains the
  central open challenge."
- **Applies to us?** **Yes — the GDN cluster's memory-management member,
  aimed at exactly the carrier shape.** (a) The write-time criterion — keep
  what "would otherwise go unsearched," spill what is locatable on demand —
  is the first published *norm* for what a recurrent state should hold, and
  it is recoverability-conditioned rather than question-relevance-conditioned:
  our allusion-only requests never say what to look for, so the deciding
  rule is precisely the "implicit constraint" their router retains while
  locatable passages spill. It composes with the cluster's legs: Kwen's
  overwrite-before-query is the failure this prevents, Selective Memory's
  relevance gating carries the overshoot risk (a question-relevance gate
  discards alluded-to content; a recoverability gate keeps it), and the
  survival arithmetic (2612.43991) prices the per-head budget the router
  allocates. (b) The query-first read side is the memory-management-level
  fix for the question-first recall deficit Selective Memory measured — but
  it presumes the query names what to look for, which our allusive requests
  do not; the two halves bracket the carrier mechanism's open middle. (c)
  Not adoptable: inference-time memory machinery on frozen 9B/35B models, no
  RL, no LoRA, no fine-tuning content, and our serving contract (base + one
  LoRA) is locked — mechanism and objective framing for the cluster, not a
  recipe; their closing open challenge is our carrier problem stated
  verbatim. Caveats: their hybrid pairs GDN with a bounded GQA pool (our
  base pairs GDN with full-attention layers); 9B/35B are above our band;
  preprint.

### Encoding Is Not Control: Which System-Prompt Rules Do Hybrid LLMs Read from Their Recurrent State? (arXiv:2612.50760, 2026) (new, 2027-01-01 early-morning — routed from the 2027-01-01 frontier-recipes pass)

- **Takeaway:** Hybrid models "keep a KV cache in only a few attention layers
  and summarise the rest of the context in a fixed-size recurrent state,"
  making it "tempting to evict old tokens, including the system prompt, from
  the attention cache and rely on the state" — so which channel is
  behaviorally *read*? Factorial position-aligned cache surgery — "the state
  and the attention KV each come from a context with the target rule, a
  neutral rule, or a contrary rule, and an interaction contrast separates
  four regimes (recurrent-dominant, KV-dominant, cooperative, redundant)" —
  across seven hybrids from four developers: "language rules are
  recurrent-dominant in Qwen3.5-4B and 9B, cooperative at 2B, in OLMo-Hybrid
  and in Nemotron, and KV-dominant in Granite"; "eight to sixteen heads in
  the third quarter of the recurrent stack are necessary and sufficient for
  the language in Qwen3.5-4B while the system prompt is visible," while
  "capitalisation, literal prefixes and instructed personas are read from the
  KV cache, alone or together with the state." The title result: "linear
  probes on the state decode the requested language through unseen
  paraphrases and negations at 100% in all four probed models, including
  Granite, which reads the language from its KV cache, so encoding is not
  control"; behaviorally, "on 150 System-IFEval prompts, the state alone
  stays within two points of a neutral prompt, while the KV alone recovers
  44-84% of the prompts the intact model satisfies." Design conclusion:
  "the rules of the system prompt must stay pinned in the attention KV of
  hybrid models, but the rest of the prompt need not."
- **Applies to us?** **Yes — the GDN cluster's read-side leg, on our exact
  base family.** (a) The carrier mechanism's write-side legs (Kwen's
  overwrite-before-query, Selective Memory's relevance gating, the survival
  arithmetic's per-head half-lives) now meet their missing readout frame: a
  rule can be present in the recurrent state — probe-decodable at 100% —
  without being behaviorally read, so every probe-based diagnostic in this
  program (the residue probe's optimization-bound vs information-bound split,
  the pending base-model pass@k probe and its top-5-alternatives readout)
  certifies presence, not control; the read is a separate, trainable channel.
  (b) The localization composes with the cluster's per-head instruments:
  8-16 heads in the third quarter of the recurrent stack carrying the
  language read is the same narrow-head-set shape as the survival
  arithmetic's per-head half-life ranking and Corrected Fisher's per-head
  memory lengths — the read channel is a small, findable head set inside our
  adapter-target layers. (c) The rule-type split (language recurrent-dominant
  at 4B/9B; formatting/persona KV-read; state-alone ≈ neutral on the mixed
  System-IFEval set) makes eviction-style serving decisions
  rule-type-dependent — beside the bf16 recurrent-state stall (2612.29580
  above), the second serving-side audit member for our hybrid evals: a
  mid-episode rule message pushed out of the attention KV loses most of its
  behavioral force even when the state holds a decodable copy. (d) The
  four-regime factorial is the first published instrument separating written
  from read on a shipped hybrid; adapted to our episodes it asks whether the
  trained policy reads the deciding rule from the state or from attention —
  the write/read split the 25-turn/712-assertion readout lacks.
  Boundaries: cache-surgery study, no RL, no LoRA, no training content;
  system-prompt rules, not mid-episode tool messages; the abstract does not
  reconcile the state-alone System-IFEval aggregate with the language rule's
  recurrent dominance (read them as different conditions); two-author
  preprint posted Dec 31 — weight accordingly.

### Rethinking LoRA Initialization for Robust Asymmetric Learning Rates (initAA) (arXiv:2610.32142, 2026; NeurIPS 2026) (new, 2027-01-01 midday — routed from the 2027-01-01 morning curriculum pass)

- **Takeaway:** Against LoRA-variant proliferation, the central practical
  question is "reducing the cost and brittleness of LR selection": once tuned,
  "vanilla LoRA can remain competitive with many proposed LoRA variants."
  LoRA+'s asymmetric LRs ("a larger LR for the up-projection matrix B than for
  the down-projection matrix A") make the ratio η_B/η_A itself a brittle
  hyperparameter: "large ratios can improve adaptation, but under the standard
  LoRA initialization they can also cause unstable training and
  ratio-dependent performance collapse." A signal–noise decomposition of LoRA
  dynamics identifies the source: under standard initA the update "contains an
  initialization-induced noise term whose magnitude can be affected by the LR
  for B, η_B, the initialization scale β, and the adapter rank r," and "this
  non-vanishing noise can limit the performance gains expected from LoRA+
  style asymmetric LRs" in practical fine-tuning. The proposed initAA "scales
  the variance of A as σ_A² ∝ n⁻² while keeping B₀=0," reducing "the
  initialization-noise energy by an additional factor of 1/n, stabilizing
  asymmetric LoRA training while preserving zero initial adapter output."
  Empirically it "substantially widens the stable LR region across
  initialization scales, adapter ranks, and LoRA update multipliers," "reduces
  best-ratio drift, prevents the high-ratio collapse observed with standard
  initA," and makes the width-based guideline η_B ≈ n·η_A "a useful starting
  point for finite pretrained models."

- **Applies to us?** **Yes — the #E095 form-null's training-dynamics half now
  has a published init-side account, and the fresh-form retry menu gains a
  fourth, config-legal dial.** (a) The #E095 mechanism read — the fresh-LoRA
  form's early dynamics (random A at the standing LR) destroying the staged
  base — is exactly this paper's noise term under standard initA: a
  non-vanishing perturbation riding every update, with magnitude set by
  precisely the dials that arm varied (init scale, rank, the B-side LR). It
  names the fresh-adapter retry candidates the verdict already listed
  (warm-started A, much lower LR, a fraction of the steps) and adds a fourth:
  the n⁻²-rescaled A variance, which shrinks the noise by 1/n at unchanged
  zero-start (B₀ = 0) — an init change only, fully inside the base + LoRA
  serving contract. (b) It composes with the rank×LR scaling regimes
  (2602.06204 above): the regime is set by initialization and α, so any rank
  or LR change must pin init first, and initAA is now the named init that
  makes the pin robust. (c) Boundaries: fine-tuning-side evidence (no
  policy-gradient/GRPO arm stated in the abstract — flagged); NeurIPS 2026
  (peer-reviewed); whether GRPO's advantage-weighted updates carry the same
  init-noise term, and whether the #E095 projection's validated protection
  composes with an initAA init, are both untested — so the #E097 resume-form
  routing stands; this prices the fresh-form retry, it does not reopen it.

### Representation Drift in Continual Learning: LoRA versus N-gram Memory (arXiv:2610.14921, 2026) (new, 2027-01-01 midday — the fresh-adapter-vs-resume form round)

- **Takeaway:** Asks "which part of a modern LLM should absorb continual
  updates, by measuring how each choice changes the model's internal
  representations." On a 48-layer mixture-of-experts model with a "native
  pretrained N-gram memory," a seven-task chain is trained "under three
  update mechanisms with identical data and budgets: updating only the
  N-gram memory table, continually training one shared LoRA adapter, and
  training a fresh LoRA per task that is merged into the backbone," capturing
  "fixed-context representations at every layer and task boundary." Drift on
  general math and code inputs: "26%/15% (relative RMS)" for the memory table,
  "against 64%/35% for merged and 97%/39% for shared LoRA"; the memory drift
  "does not grow with the number of tasks: it reaches 25% after the first task
  and stays there for all seven, while both LoRA variants keep accumulating."
  The memory form's cost: it "acquires new tasks more weakly and its stored
  tasks interfere with one another, losing as much old-task NLL as shared
  LoRA." The forgetting law: it "is governed by drift on the learned tasks'
  own inputs, measured from the checkpoint at which each was learned, not by
  generic drift (Spearman rho=0.85; rho=0.71 on Llama-3-8B)," with the exact
  relation that "with a frozen head, every pairwise logit margin changes by
  the projection of drift onto a head-difference direction." Design
  conclusion: "write new knowledge only into the memory table and keep the
  backbone fixed."

- **Applies to us?** **Yes — the #E095/#E097 training-form question's first
  published controlled A/B on the drift axis, and the published law behind the
  nine-block-parity preservation readout.** (a) The form split: fresh-per-task
  adapters merged into the backbone drift *less* than the shared/continued
  adapter on generic inputs (64%/35% vs 97%/39%) — yet both forms accumulate
  drift without bound, and the paper's forgetting law explains why the
  generic-drift direction is the wrong readout anyway: forgetting tracks drift
  on the *learned tasks' own inputs*, which is exactly what #E095's collapse
  measured (the fresh adapter's destruction ran inside the champion's used
  subspace) and what a generic-capability probe would have missed. The
  bounded-drift third form (the memory table) is unavailable to us — no such
  module in our base+LoRA contract — so the resume form's advantage remains
  locally designed, now against a published drift accounting. (b) The exact
  projection relation (logit margins change by drift projected onto
  head-difference directions) is the mechanism-level form of the registered
  leakage law (2611.04192, leftovers below): preservation is decided by
  decision-side parity on the protected task distribution, not by
  parameter-subspace narrowness — the discipline the #E095 preservation
  readout already ran. (c) Boundaries: SFT continual learning, no RL, no
  verifiable rewards, no partial credit; single author; the primary backbone
  is an idiosyncratic N-gram-memory MoE (48 layers, above our band), with the
  forgetting law replicated on Llama-3-8B; whether each fresh adapter trains
  against the already-merged backbone or the original is not stated in the
  abstract (flagged — the #E095 form trained against the staged base
  directly).

## Synthesis for the project

- **Rank capacity is very unlikely to be the wall.** Three independent lines converge:
  information-theoretic (policy-gradient episodes carry O(1) bits, so even rank-1 LoRA on
  an 8B exceeds what a MATH-scale run can teach); measured geometry (RLVR weight
  trajectories are captured by rank-1 approximations on Qwen3-4B-Base, and RLVR settles
  into a linear low-dimensional drift); direct LoRA-vs-full-FT equivalence under RL. For
  the open question "is 4B + LoRA r16 capacity-bound below 59%?" the literature's answer
  is: not in storage. A uniform rank raise should not be the first spend — and if tried,
  it needs an SVD-based estimate of the actual delta rank to be interpretable.
- **The live capacity risk is dynamic, not static.** GRPO's group-mean baseline
  concentrates the LoRA singular spectrum — effective rank shrinks as training proceeds
  even at nominal r16 — a plausible feed into our search-breadth collapse (3.19 -> 1.56)
  and entropy decay (0.46 -> 0.31). The literature offers a targeted countermeasure
  (flatten the update spectrum outside the current adapter span) and warns against the
  wrong one (importance-based per-layer rank allocation backfires under GRPO: -4.5 pts).
- **Module coverage beats rank.** LoRA matches full FT only when applied to all layers,
  MLP-inclusive; attention-only underperforms even at matched parameters. Our
  GatedDeltaNet + attention + MLP coverage matches the recipe — but no study covers
  gated-delta / linear-attention hybrids as LoRA targets, so treat that as hypothesis.
- **Restraint-vs-completion is probably an interference problem, and PEFT has a native
  fix.** Reasoning and tool-use gradients misalign under shared parameters in agentic RL,
  and separating them into distinct low-rank modules recovers most of a two-agent upper
  bound. The same architecture — separate adapters for act vs abstain behaviors, merged
  at serve time — fits the base + LoRA serving constraint and the no-test-time-ensembling
  rule while splitting the gradients that currently fight inside one adapter.
- **Sequential stages have a known failure signature.** LoRA accumulates intruder
  dimensions under sequential training, and forgetting concentrates there; the staged
  re-banding curriculum is exactly that regime. Cheap diagnostics (SVD of accumulated
  deltas at stage boundaries) and interventions (intruder scale-down, null-space
  constraints, EMA anchors) exist before any expensive re-run.
- **Merging helps a little, early, and predictably — but cannot compose rare knowledge.**
  Weight averaging across checkpoints/runs improves RL policies and would damp
  checkpoint-level eval noise within protocol; returns follow ~1/k, so stop after the
  first few merges. But data-free merging fails precisely on knowledge underrepresented
  in pretraining — the carrier-task shape. Converting the never-pass pool must come from
  the reward/training signal, not merge arithmetic.
- **Our exploration metrics may be telling two different stories.** Raw entropy conflates
  degeneration with valid exploration; the validity-aware view plus our channels-tried
  metric suggest checking whether entropy decay is healthy denoising before
  intervening. Relatedly, LoRA's own regularization preserves generation diversity
  better than full FT — one more reason not to abandon adapters for this project.
- **Extrapolation is a free lever for the staged loop.** If our runs inherit the linear
  low-dimensional regime, checkpoint extrapolation can pre-screen checkpoints before
  nine-block evals and late-stage collapse can be detected (or bypassed) — a direct
  answer to eval-noise-driven decision costs. Deterministic single-check failures (zero
  GRPO variance) should make our trajectories *more* predictable than math RLVR, not
  less.
- **(Evening pass) GatedDeltaNet-under-RL is no longer zero literature — and the first
  evidence points at the trainer regime, not the adapter.** The controlled
  hybrid-vs-Transformer comparison (alphaXiv study above) localizes long-context
  forgetting to the hybrid's recurrent state under unstable GRPO, but stabilization
  (sequence-mean normalization, zero-variance prompt masking, lower LR) eliminated it in
  every tested arm; recurrent-state anchoring (RSA-GRPO-Neg) was a targeted extra, not a
  prerequisite. Architecture context (Gated DeltaNet-2, Kimi Linear) brackets the design
  space. Open for us: whether differential LR across recurrent vs attention LoRA targets
  (their M3 arm) matters under partial-credit rewards — a candidate config ablation.
- **(Morning pass) The r16 question is now a measurable design space, not a single
  yes/no.** Four new levers with RL evidence: the first 12-method PEFT-under-RLVR
  evaluation (2512.23165: LoRA trails full FT by ~2 points at 1.5B-7B math, DoRA-class
  variants close the gap, extreme low rank bottlenecks); trainable effective rank
  (2611.17191: Rényi-2 regularizer, rank≥16 regime, forgetting frontier); rank×LR
  scaling rules validated under RLVR (2602.06204: two regimes by init/α, LoRA→full-FT
  LR transfer); and spectral preconditioning that beats full FT under RL (2605.22869).
  The apparent contradiction with rank-1-trajectory evidence (RELEX) dissolves into a
  distinction: low-rank *deltas* are where RLVR ends up, but the *search* needs rank
  slack — storage capacity and optimization capacity are different dials. None of the
  four is tested on multi-turn partial-credit agents; the hybrid-architecture angle adds
  a fifth lever (frozen W_Q/W_K under LoRA as protective geometry, 2606.11052). The
  same-trainer r16-vs-DoRA(+regularizer) ablation on our stack is now the cheapest
  decisive read.
- **(Midday pass) Multi-turn agent RL under LoRA is no longer unstudied — and the
  first controlled read supports the dense-uniform design.** arXiv:2609.02417 runs
  GRPO + LoRA r16 on multi-turn tool agents with dense partial-credit rewards and
  finds uniform spreading beats both binary outcomes (net-harmful) and any concentrated
  per-turn targeting, with ternary resolution capturing 96% of the gain — so our
  per-assertion partial credit is the right *shape*, and the open local question
  becomes its *coverage* (V_d of our 712 assertions), not its resolution or targeting.
  Its zero-variance quantification (informative-group share 0.65 → 0.90) and its
  shuffled-control guard are adoptable on our traces for free. Meanwhile arXiv:2609.17848
  makes the LoRA-vs-full verdict domain-dependent — LoRA trails full FT by ~2 points in
  math RLVR but beats it in tool-calling post-training by preserving pretrained
  agentic behavior — so for our staged curriculum on a post-trained base, the adapter
  is now the evidence-backed choice, not the storage compromise.
- **(Evening pass) The GDN-drift picture now has all three training-type views — and
  one shared lesson.** Pretraining-side state growth (GDN-2/KDA+), RL-side
  recurrent-state drift under unstable GRPO (the alphaXiv study), and now
  distillation-side compounding drift with on-policy recovery (OPAL, 2609.31947
  above) all point the same direction: hybrid long-context failure is a *state-drift*
  phenomenon whose repair must be exercised on-policy, not architected — off-policy
  supervision never demonstrates recovery from self-induced drift. For our stack that
  is an argument that online GRPO over full 25-turn episodes is not just the training
  method but the *protective* mechanism for the hybrid base, and that any curriculum
  or eval change shortening effective episode length silently removes the only channel
  that teaches drift recovery. OPAL's teacher-supervised fix is banned for us, so the
  residual risk is quantified, not repaired: watch late-episode recall in our traces
  before attributing failures to capacity or reward.
- **(2026-12-26 pass) The GDN long-range-retrieval picture gained its capacity,
  mechanism, and trainability legs — all three point at incentives, not
  architecture.** Recall capacity is latent, not absent (2611.32969: a single
  linear-attention layer at scale retrieves thousands of associations, but standard
  training never elicits it without dedicated incentives); the failure mode is
  content interference (Kwen, 2612.28848: later updates overwrite earlier
  associations before the query arrives; state expansion at the former attention
  layers is what buys recovery); and relevance-gated state writing is
  LoRA-trainable, reversing the counter-intuitive question-first recall deficit in
  a Qwen3.5 hybrid (2612.25687). For the carrier pool this composes into one
  claim: the deciding rule is plausibly written into the recurrent state and then
  lost — by overwrite, by weak write, or by a relevance gate the allusive request
  never primes — and every leg says the repair is a training-signal problem (pay
  for retrieval), not an adapter-capacity or architectural one. None of the three
  is RL, so the RL-side exercise of retrieval under our own drift stays with
  online GRPO (OPAL's lesson), and the cluster's biggest missing number — long-run
  dynamics on a shipped hybrid under partial-credit multi-turn RL — remains ours.
- **(2026-12-26 night pass) Same-run adapter averaging is still untested in print —
  but its pre-flight instruments and failure signatures now are.** Four entries
  converge on the #E084 ruling: the rank-1 subspace of a LoRA-RLVR run evolves
  non-linearly and *amplifies* (NExt), so a checkpoint average is generically
  off-trajectory; merge-vs-joint at our configuration class (LoRA r16,
  multi-turn tool agents, unit-test partial credit) is a calibrated null on
  binary completion but loses diffuse partial-credit progress (2607.16062) —
  the pc metric is where averaging's cost surfaces first; mixture weights over
  adapters are a live, steerable dial under group-relative online RL
  (LambdaMix), though only when trained jointly; and the principled
  combination surface for RL policies is log-probability space (PoEM), which a
  base+LoRA serving contract cannot deploy. Net for #E084: run the parity gates
  (rank-1 extraction; floor/ceiling cosine calibration — same-run pairs ≈0.8 vs
  random-adapter floor ≈10^-4), read the result on per-assertion partial credit
  beside pass-rate parity, and expect averaging to be a competence-averaging
  operation (tracks the mean, not the max).

- **(2026-12-27 midday pass) The PEFT-alternative axis moved twice, the update
  geometry gained its sharpest split, and the GDN cluster gained a numerics
  leg.** Two non-low-rank PEFT results land on the RL side: deleting <0.05% of
  weights matches full FT under RLVR while beating LoRA on prior-task retention
  (2611.10866), and random sparse subsets beat both LoRA and full FT at matched
  budgets (2611.41224) — together they unsettle "LoRA is the right geometry
  under RL" beyond the registered math and tool-calling datapoints and name
  unstructured sparsity as the retention-strong geometry for sequential RL.
  The Fisher-geometry split (2611.39758) explains how rank-1 evidence and
  LoRA-vs-full disagreements can both hold: mode release concentrates in a
  ~10^-5-parameter subspace (carrying ~60% of the gain) while orthogonal
  refinement is diffuse — the two halves favor different adapter geometries,
  so "what r16 stores" and "what r16 lets the search reach" now have a measured
  decomposition. And the bf16 recurrent-state stall (2612.29580) is the
  serving-side member of the state-degradation cluster — a pre-flight check on
  every eval read of our hybrid base, not a training result. None of the four
  is RL on a GDN-hybrid LoRA at 4B; the standing opens stay ours.

- **(2026-12-28 morning pass) Module choice under GRPO has its first direct
  variation study, and the geometry menu is now four wide.** A 1.5B-7B
  multi-family GRPO sweep (2609.39321 above) varies LoRA target modules and
  layers under one algorithm and finds config refinements rescue weak domains
  (MCQ, code) — module/layer choice is a live GRPO dial, not an SFT-only one,
  though nothing in it tests GDN-hybrid targets, partial-credit rewards, or
  tool agents. T-Router (2609.39109 above) adds computation-reuse routing as
  a fourth PEFT geometry that beats LoRA at matched budget — beside deletion
  masks and random sparse subsets, plain low-rank adapters now trail three
  geometries under RL evidence, sharpening the case for the same-trainer
  r16-vs-alternative ablation. Neither touches GDN-hybrid bases, multi-turn
  agents, or verifiable partial credit; the standing opens stay ours.

- **(2026-12-28 midday pass) The orthogonal-subspace question is answered in
  parts, and the averaging axis gained its RLVR-native merging method.** The
  loop question's champion-complement form stays untested, but
  subspace-constrained GRPO now exists: GCPO's hard bilateral orthogonal
  projections (against pretrained-weight subspaces) beat GRPO/DAPO/GSPO at
  8B-9B while stabilizing entropy and preserving general capabilities — the
  survival answer. The mechanism evidence is favorable: GRPO's stepwise
  gradients are high-rank and near-orthogonal across steps with signal
  surviving at consistently-signed positions (2605.12207), and offline GRPO
  deltas are ~67% orthogonal to the SFT direction at Qwen3-4B/LoRA
  (2606.23740) — the constraint fights neither the optimizer's geometry nor
  its update direction. DESA names the blend-dilution mechanism (update-energy
  heterogeneity across RLVR experts) and its repair (budget equalization +
  retention floors); the three SFT-side anchors (O-LoRA, Sculpting Subspaces,
  OSRM) supply the projection mechanics, the protected-set estimator, and the
  mergeable-by-construction template. The champion-complement composition and
  its conversion readout stay ours (loop-question section below).

- **(Early-morning pass 2026-12-29) The GDN cluster gained its survival
  arithmetic — the carrier mechanism now has a per-head budget check.**
  2612.43991 (full entry above) bounds how long a fact written into a
  delta-rule state survives — half-life ≈0.69·d/b tokens i.i.d., 4d/b in
  stationary text, ranked per head by the cheap mean-per-token-update
  statistic — and adds read-interference as a second decay channel beside
  Kwen's discrete overwrite. For the carrier pool this makes the
  "rule-written-early-then-lost" story quantitative: whether a head can hold
  the deciding rule from its message to the turn that needs it is now a
  computable pre-check, not a guess, and the state-tracking failure (an
  uncorrected GDN memory never learns the task) keeps the cluster honest
  about capacity being correction-conditional. None of it is RL or LoRA
  evidence — the 25-turn/712-assertion readout stays ours.

- **(Midday pass 2026-12-29) The GDN cluster gained its memory-management
  member: retention now has a published decision rule.** SpillKV (2612.24831,
  full entry above) shows on frozen GDN+GQA hybrids that a write-time router
  keeping "implicit constraints that would otherwise go unsearched" while
  spilling locatable passages beats forced retention — recoverability, not
  question-relevance, is the retention criterion, and the alluded-to carrier
  rule is exactly the unsearchable class it protects. The read-side
  counterpart (query-first pinning, GDN state tracking what to look for)
  presumes the query names the target, which our allusive requests do not —
  the two halves bracket the carrier mechanism's open middle, and their
  stated open challenge ("recognizing autonomously when evidence is
  missing") is the allusion-reading gap. Inference-time machinery on frozen
  9B/35B models: no RL, no LoRA evidence, not a recipe for a locked
  base+LoRA contract — the 25-turn/712-assertion readout stays ours.

- **(Early-morning pass 2027-01-01) The GDN cluster gained its read-side leg
  — and its probe family a discipline.** Encoding Is Not Control (2612.50760
  above) factorially separates the state from the KV contribution to
  rule-following on seven hybrids: language rules are recurrent-dominant in
  Qwen3.5-4B/9B (8-16 heads in the third quarter of the recurrent stack
  necessary and sufficient), formatting/persona rules are KV-read, and the
  state decodes the requested language at 100% under linear probes in every
  probed model while state-alone behavior sits within two points of neutral
  on System-IFEval — encoding is not control. For the carrier pool this
  deepens the mechanism one level past the write-side legs (overwrite, weak
  write, relevance-gate overshoot): a surviving, decodable state trace still
  needs a *read*, and the read is a narrow head set inside our
  adapter-target layers — trainable surface, and the reason probe-based
  diagnostics certify presence rather than control. No RL, no LoRA,
  system-prompt rules rather than mid-episode tool messages; the
  25-turn/712-assertion readout stays ours.

- **(Midday pass 2027-01-01) The #E095 form-null gained its published
  mechanism account and its first form A/B — the retry dial set is now four
  wide, and the preservation readout has an exact law.** initAA (2610.32142
  above) supplies the init-side account of the fresh-adapter collapse's
  training-dynamics half: under standard initA every update carries a
  non-vanishing noise term scaled by init variance, rank, and the B-side LR —
  the exact dials the fresh arm varied — and the n⁻²-rescaled-A init shrinks
  it by 1/n at unchanged zero-start, a config-legal fourth retry dial beside
  warm-started A, lower LR, and fewer steps. The representation-drift A/B
  (2610.14921 above) is the form question's first controlled comparison:
  fresh-merged adapters drift less than shared-continued ones on generic
  inputs, yet both accumulate, and forgetting tracks drift on the learned
  tasks' own inputs (rho 0.85/0.71), not generic drift — the published reason
  the #E095 collapse (learned-task destruction inside the champion's used
  subspace) was invisible to any generic-capability reading, and the exact
  law behind the nine-block-parity preservation readout the program already
  runs. Neither paper is RL evidence (fine-tuning / continual-SFT; flagged),
  so the #E097 resume-form routing stands; what the pass adds is the priced
  retry menu should the fresh form ever be re-opened, and the readout
  discipline for whichever form stage 12 runs.

## Loop question (2026-12-28): orthogonal-subspace LoRA training under RL

*From [loop-questions.md](loop-questions.md), the standing directive's second
new direction: has anyone constrained POLICY-GRADIENT updates to the
orthogonal complement of a champion's used directions, and does the
orthogonality constraint survive RL's advantage-weighted updates?*

**Verdict: no published instance of the champion-complement form — but
RL-side orthogonal-subspace constraints now exist in four published forms, and
the survival question has favorable mechanism evidence at our scale.** A
specialist program built on the composition would be first-of-kind, from
published components.

**The three named anchors, all SFT-side (full entries above):**

- **O-LoRA (2310.14152)** — tasks learned in mutually orthogonal low-rank
  subspaces; sequential training without replay or forgetting; supplies the
  projection mechanics.
- **Sculpting Subspaces (2504.07097)** — the protected set is the prior
  tasks' "critical directions," estimated adaptively via SVD of accumulated
  deltas; supplies the estimator shape (and the headroom claim: +7% average
  accuracy over O-LoRA with near-negligible forgetting).
- **OSRM (2505.22934)** — subspaces constrained *before* fine-tuning so that
  merging is robust by construction; supplies the
  train-specialists-then-average template that would keep blend-style
  averaging safe as the parent count grows.

**RL-side orthogonal constraints — none yet against a champion's used
directions:**

1. **GCPO (2608.11674, full entry above) is the load-bearing find:** hard
   bilateral orthogonal projections *inside GRPO*, constraining each rollout
   update to the complement of the dominant singular subspaces of the
   pretrained weights. It beats GRPO/DAPO/GSPO on Qwen3-8B and GLM4-9B across
   math/code/tool-use while "preserv[ing] general capabilities, eliminat[ing]
   response-length inflation, and stabiliz[ing] policy entropy" — the
   constraint survives advantage-weighted updates and is stabilizing, not
   just tolerable. Reference = pretrained weights, not a champion.
2. **L-IPG (2612.34288)** — projects each layer's policy gradient "onto the
   subspace orthogonal to the entropy gradient" for continual-RLVR retention:
   +9.44/+9.77/+5.24 final Pass@1 over GRPO on Qwen2.5-1.5B/3B and
   Llama-3.2-3B, requiring "neither replay data nor a reference policy."
   Abstract verified this pass; the full entry belongs to
   [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md) (retention
   axis) — cited here as the second published RL-side orthogonal projection.
   One training seed per configuration.
3. **Alpha-Stabler (2609.34344)** — activation-space form: a controller
   "removes the principal-subspace component of activation gradients during
   backpropagation while preserving the orthogonal complement," stabilizing
   RLVR for 2,000 steps; its geometry finding ("effective control directions
   lie mainly in the low-variance complement of the activation principal
   subspace") is the activation-side counterpart of GCPO's weight-space
   claim. Left as a one-liner (preprint; not adapter-specific).
4. **MRPO (2602.02545)** — orthogonal *initialization* rather than a
   constraint: "Spectral Orthogonal Exploration (SOE) to eject the policy
   initialization into the null space of the bias manifold" plus an
   effective-rank regularizer in the objective, at 4B, "expanding the
   capability boundary beyond standard GRPO." Its capacity-axis reading is
   registered as a one-liner in
   [small-model-capacity.md](small-model-capacity.md); cited here as the
   null-space-init variant. Preprint with an anonymous repository; math-only.

**Does the constraint survive advantage-weighted updates? Three mechanism
results say yes, with named conditions:**

- **Parameter Placement (2605.12207, full entry above):** GRPO gradients are
  "high-rank and near-orthogonal across steps, so only elements with
  consistently signed gradients retain the learning signal." A fixed
  orthogonal-complement projection is compatible with that geometry — but the
  surviving signal concentrates at consistently-signed positions, so the
  pre-flight for any champion-complement arm is to compare the champion's
  used directions against the specialist's consistently-signed gradient
  directions; overlap there is the falsifier.
- **Weight-Space Geometry (2606.23740, full entry above):** offline GRPO on
  Qwen3-4B/LoRA already adds "~67% globally" of its delta orthogonal to the
  SFT direction — RL moves in directions other training does not, so
  orthogonality is not fighting the optimizer.
- **Retention Probe (2611.36453; abstract verified, one-liner below):**
  "the SFT and GRPO updates point in nearly orthogonal directions" and "the
  GRPO update is much more concentrated in a small number of directions.
  These leading directions contain most of the capability gain, but the
  learned ability also depends strongly on them" — compressible-yet-fragile.
  Two consequences: a champion's capability lives in a small estimated
  direction set (well-posed to protect), and unconstrained sibling updates
  interfere exactly there (why the constraint is worth paying for).

**The averaging end already carries the orthogonalization machinery:**
RLVR-trained experts' updates are "spread farther apart in parameter space,
forming near-orthogonal shortcuts that make aggregation inherently fragile"
(Sparsity Curse, 2606.18521, in
[distillation-and-warm-start.md](distillation-and-warm-start.md)); PSA
(2612.03299, same note) "polar-orthogonalizes the truncated bases across
experts to reduce cross-expert conflict"; DESA (2612.39741, full entry above)
allocates delivered energy with retention floors; OSRM (above) constrains
subspaces up front so merging is robust by construction.

**The residual, if we take it:** (a) no paper trains an RL specialist
constrained to a champion's orthogonal complement under GRPO — the
composition (O-LoRA-style separation + GCPO-style in-loop projection +
OSRM-style mergeable subspaces) is untested; (b) our champion is a
weight-averaged blend, so its "used directions" need estimation — the #E084
pre-flight instruments (rank-1 extraction at multiple steps, floor/ceiling
cosine calibration) are the natural estimator, with the correlated-lineage
parity reads already in hand; (c) the decisive readouts are unpublished:
whether a complement-constrained specialist converts *new* tasks (the
never-pass pool) or only avoids damaging the champion, and what fraction of
GRPO's signal the projection discards when champion directions overlap the
consistently-signed gradient directions. Constraint-legality is clean: the
projection is an optimizer-side reparameterization — no supervision change.

Adjacent non-LLM: IN-RIL (2505.10442, robotics) separates "possibly
conflicting gradient updates in orthogonal subspaces" when interleaving
imitation and RL — the only found RL-side orthogonal-separation use outside
LLM post-training.

**Re-search (2026-12-30 early-morning pass, #E095-relevant):** the
champion-complement composition stays unclaimed. The exact-phrase "orthogonal
subspace" × RL sweep returns only the two registered items (Weight-Space
Geometry 2606.23740, IN-RIL 2505.10442), and the broader GRPO × (orthogonal |
null-space | subspace-projection) sweep (31 hits, newest-first) returns
registered entries and off-domain applications. Two new adjacent mechanism
datapoints, registered as one-liners in the leftovers below: **Pion**
(arXiv:2605.19282) supplies the optimizer-side survival caution — Muon's
uniform spectral orthogonalization ("driving all singular values of the
momentum matrix toward 1") "collapses to zero" under GRPO RLVR on
Qwen3-1.7B/4B math, where "low-SNR gradients and the need to preserve
per-head specialization from prior training make whitening unstable," while
Pion's high-pass remedy (anchor dominant singular values at 1, suppress the
tail, per-head mode) beats AdamW — i.e. spectral intervention on
advantage-weighted updates survives when shaped and collapses when uniform,
a design constraint for any LoRA-side implementation of the projection (the
registered spectrum-flattening regularizer 2611.08414 is already the shaped
form: it flattens only outside the current adapter span). **ES-vs-GRPO**
(arXiv:2604.01499, COLM 2026) adds the connectivity half: the two optimizers'
solutions are "linearly connected with no loss barrier, even though their
update directions are nearly orthogonal" — near-orthogonality alone does not
create a merging barrier (DPO's mode-connectivity barrier is family-specific),
a datapoint for the parity-gate pre-flights and the paused blend lane.

**Re-search (2026-12-31 evening pass, #E095-relevant):** the champion-complement
composition stays unclaimed. The web-search orthogonal sweep's one fresh hit is
**GOPO** (arXiv:2602.21269) — "Group Orthogonalized Policy Optimization: Group
Policy Optimization as Orthogonal Projection in Hilbert Space" — which lifts the
group-relative update into L²(π_k), shows the simplex constraint reduces to a
linear orthogonality condition ⟨v, 1⟩ = 0, and finds that "because group-normalized
advantages sum to zero" the probability-conservation Lagrange multiplier vanishes
exactly, yielding clipping-free updates with an intrinsic dead-zone and "entropy
preservation in regimes where clipping-based methods plateau" on math benchmarks.
The orthogonal object there is the zero-mean function subspace behind the group
baseline itself — not a protected weight or activation direction set — so GOPO is
the function-space member of the orthogonal-projection family (beside GCPO's
weight-space, L-IPG's gradient-space, and Alpha-Stabler's activation-space
forms), not a champion-complement instance. Boundaries: single-author theory,
math-only, no LoRA, no multi-turn or partial-credit arm. The sweep's other
orthogonal-axis hit, Orthogonal Bottlenecks (arXiv:2605.26012, RLC 2026 — fixed
orthonormal projection constraining deep-RL encoder features to a
low-dimensional subspace), is classic model-free RL representation work:
off-lens, judged out.

**Re-search (2027-01-01 midday pass, #E095-verdict-relevant):** the
champion-complement composition stays unclaimed. The LoRA × GRPO
newest-first sweep (109 total, 25 newest examined) returns no
champion-complement instance — its hits are registered, cross-registered, or
off-lens (Scaffolding Compression, BB-GRPO, LossSlice, TIO, the
small-GRPO-judge flag, Structure Over Scale, the change-envelope paper,
MCPO, MinRSI, Twinkle, ShaderArt, plus off-lens applications) — and the
form round's two finds are training-form papers rather than projection
papers: initAA (2610.32142, full entry above) is the init-side account of
why the fresh arm of the #E095 pair collapsed at fixed LR (the initA noise
term), and the drift A/B (2610.14921, full entry above) supplies the
forgetting law that keeps the preservation readout decision-side. With the
fresh-LoRA form refuted, the projection's validated protection (halved
damage in vivo) awaits a viable carrier form; the readout discipline
transfers to the #E097 resume-form re-band unchanged.

## Open questions / gaps

- **Nobody studies our actual setting.** All RLVR evidence is math/code with scalar
  rewards and softmax-attention transformers. Multi-turn (25-turn) tool-agent RL with
  partial-credit per-assertion rewards — higher bits-per-episode, group-relative
  advantages over heterogeneous trajectories — is unstudied.
  **Partially answered (2026-12-25 midday pass):** arXiv:2609.02417 (full entry above)
  is the first controlled GRPO + LoRA-r16 multi-turn tool-agent study with dense
  partial-credit rewards (τ²-bench retail, Qwen3-14B primary + 8B/4B scale arms, BFCL
  V3, ToolACE-2-8B), including group-relative advantages over heterogeneous multi-turn
  trajectories — and its headline lands on our side (uniform dense > binary; binary
  net-harmful; per-turn concentration harmful). Residues that stay ours: 25-turn
  horizons with 712-assertion partial credit, GatedDeltaNet-hybrid bases, and long-run
  dynamics — their isolation covers only the first policy update.
- **GatedDeltaNet / linear-attention hybrids as LoRA targets: zero literature found.**
  Our module mix is untested territory; published module-coverage conclusions are
  hypotheses here, not guarantees. **Partially answered (2026-12-24 evening pass):** a
  controlled hybrid-vs-Transformer study of exactly our stack (Qwen3.5-4B, 24 GDN + 8
  attention layers, GRPO with a LoRA arm) now exists on alphaXiv (full entry above) —
  trainer-regime stabilization, not adapter geometry, was the decisive factor there;
  Gated DeltaNet-2 (arXiv:2605.22791) and Kimi Linear (arXiv:2510.26692) supply the
  architecture context. Still missing: rank/LR guidance for recurrent-layer targets
  specifically, and any evidence under partial-credit multi-turn rewards.
  *(Morning pass 2026-12-25: the bracket gained two more anchors — KDA+
  (arXiv:2611.34051, full entry above) supplies the pretraining-side state-growth
  mechanism for GDN-2-class erasure, and Attention Amnesia (arXiv:2606.11052, full
  entry above) adds the SFT-side attention-routing failure — so hybrid long-context
  fragility now has published mechanisms for both fine-tuning types, neither tested
  under multi-turn partial-credit RL.)*
  *(Midday pass 2026-12-25: re-searched hybrid linear-attention under RLVR — dated
  null; no new postings beyond the alphaXiv study and the architecture-context papers
  already ingested. Recurrent-layer-target rank/LR guidance and partial-credit
  multi-turn evidence on hybrid bases both remain missing.)*
  *(Evening pass 2026-12-25: the cluster gained its distillation-side anchor —
  OPAL (arXiv:2609.31947, full entry above) shows linear-attention long-context
  collapse is an on-policy-recovery problem ("off-policy distillation never teaches
  the student model to recover from this drift"), on students whose GDN layers are
  converted from full-attention teachers rather than our shipped hybrid. RL-side
  long-run dynamics under partial-credit multi-turn rewards remain unstudied — the
  25-turn/712-assertion readout stays ours.)*
  *(2026-12-26 morning pass: three same-family members landed — Kwen
  (arXiv:2612.28848, full entry above) names the overwrite-before-query mechanism
  and shows state capacity at the former attention layers is the recovery axis;
  Selective Memory (arXiv:2612.25687, full entry above) is the first
  Qwen3.5-hybrid LoRA study and trains relevance-gated state writing; Recall
  Capacity (arXiv:2611.32969, full entry above) shows the recall capacity is
  latent rather than absent. Still missing: rank/LR guidance for
  recurrent-layer targets, partial-credit multi-turn evidence on hybrid bases,
  and RL-side long-run dynamics — the 25-turn/712-assertion readout stays
  ours.)*
  *(2026-12-26 midday pass: re-searched hybrid linear-attention under RLVR and
  LoRA rank/module findings — dated null; the search rounds surfaced only
  already-registered items (GDN-2 2605.22791, spectral/subspace dynamics
  2611.08414, Hybrid-LoRA 2605.18822, the alphaXiv recurrent-state study) and
  one out-of-scope theory paper (SGD-convergence analysis of attention/LoRA
  trainability, arXiv:2605.07959 — no RL, no rank or target-module findings).
  Standing opens re-date unchanged: recurrent-layer-target rank/LR guidance,
  partial-credit multi-turn evidence on hybrid bases, intruder dimensions
  under RL, merging under verifiable-reward GRPO — and RL-side long-run
  dynamics on a shipped hybrid, which stays ours.)*
  *(Night pass 2026-12-26: re-searched hybrid linear-attention under RLVR and
  LoRA rank/module findings — dated null; nothing new beyond the registered
  cluster. The pass's yield landed on the averaging/merging axis instead: see
  the four new entries above and the merging gap below.)*
  *(Early-morning pass 2026-12-27: re-searched hybrid linear-attention under
  RLVR and LoRA rank/module findings — dated null again; the searches
  surfaced only registered items (the alphaXiv recurrent-state study, GDN-2,
  Kimi Linear, Structure Over Scale). The pass's yield landed on the
  small-model side (three entries in small-model-capacity.md);
  recurrent-layer-target rank/LR guidance, intruder dimensions under RL, and
  RL-side long-run dynamics on a shipped hybrid — the 25-turn/712-assertion
  readout — all stay ours.)*
  *(Midday pass 2026-12-27: re-searched hybrid linear-attention under RLVR —
  the RL-training literature is unchanged (dated null on that axis), but the
  cluster gained a serving-side member: bf16 recurrent-state storage (the vLLM
  default) stalls sub-ULP decay updates in GDN heads, raising token-limit hits
  and costing up to 9.2 points at eval (arXiv:2612.29580, full entry above) —
  a numerics confound, not a training result, and now the first pre-flight
  check on any hybrid-base eval read. Three architecture-context one-liners
  left below (Delta-Softmax, Memory Kernel Attention, Beyond Loop Escape).
  Recurrent-layer-target rank/LR guidance, intruder dimensions under RL, and
  RL-side long-run dynamics on a shipped hybrid — the 25-turn/712-assertion
  readout — all stay ours.)*
  *(Evening pass 2026-12-27: re-searched hybrid linear-attention under RLVR
  and LoRA rank/module findings — dated null on both axes; the sweep surfaced
  three adjacent one-liners left below (GlanceNav, Sparse State Expansion,
  MURL), none an RL-training or LoRA study on a shipped hybrid.
  Recurrent-layer-target rank/LR guidance, intruder dimensions under RL, and
  RL-side long-run dynamics on a shipped hybrid — the 25-turn/712-assertion
  readout — all stay ours.)*
  *(Morning pass 2026-12-28: re-searched hybrid linear-attention under RLVR
  via the arXiv API — dated null; the sweep returned only registered items
  (OPAL, Kimi Linear, Sparse State Expansion, MURL) and systems papers
  (HARTS prefix-sharing trainer, Pacemaker rollout orchestration — infra,
  not training dynamics). One adjacent lead verified and left as a one-liner
  below (Turnout, RL-governed attention switching in a converted dual-path
  hybrid). Recurrent-layer-target rank/LR guidance, intruder dimensions
  under RL, and RL-side long-run dynamics on a shipped hybrid — the
  25-turn/712-assertion readout — all stay ours.)*
  *(Evening pass 2026-12-28: re-searched via the arXiv API (linear
  attention × RLVR) — dated null; the query returns exactly one hit, OPAL
  (already a full entry above). Recurrent-layer-target rank/LR guidance,
  intruder dimensions under RL, and RL-side long-run dynamics on a shipped
  hybrid — the 25-turn/712-assertion readout — all stay ours.)*
  *(Early-morning pass 2026-12-29: re-searched via the arXiv API ("Gated
  DeltaNet" phrase + linear-attention × RL sweeps) — one new mechanism
  member registered (2612.43991, full entry above: fact-survival half-life
  arithmetic, read-interference, and a GDN state-tracking failure); the
  sweep's other GDN hits are serving/speculative-decoding systems papers
  (TreeStack 2612.44947, TurboDecode 2612.43779, PlateauTree 2612.40521,
  BLoCS-GDN 2612.27978, the Uno self-drafting trainer 2612.33910,
  StreamDelta 2612.28013, Varve KV-tiering 2612.22581) — infra, not
  training dynamics. Recurrent-layer-target rank/LR guidance, intruder
  dimensions under RL, and RL-side long-run dynamics on a shipped hybrid —
  the 25-turn/712-assertion readout — all stay ours.)*
  *(Midday pass 2026-12-29: re-searched via the arXiv API ("Gated DeltaNet"
  phrase + linear/hybrid-recurrent × RL sweeps + LoRA × GRPO rank/capability)
  — the training-dynamics axis stays null; the sweeps return the registered
  systems/context papers plus off-lens multimodal applications, and the one
  new GDN hit (Pay at the Event, arXiv:2612.38664 — event-conditioned
  recurrent writes plus binary-addressed associative memory, an
  efficiency-first architecture proposal with no post-training content) is
  registered as a one-liner leftover below. SpillKV (arXiv:2612.24831, full
  entry above) is the pass's GDN-cluster addition — memory management, not
  RL training. Recurrent-layer-target rank/LR guidance, intruder dimensions
  under RL, and RL-side long-run dynamics on a shipped hybrid — the
  25-turn/712-assertion readout — all stay ours.)*
  *(Evening pass 2026-12-29: re-searched via the arXiv API ("Gated DeltaNet"
  phrase, newest-first) — dated null on the training-dynamics axis again;
  the sweep's new GDN hits are off-lens application papers (a Qwen3.5-2B
  CCTV checklist decision model, arXiv:2612.44581; a prefix-trie
  position-bias fix for Qwen3.5 decision models that isolates the GDN state
  per option, arXiv:2612.17970; a Qwen4-35B-A3B decision-head architecture,
  arXiv:2612.41873) beside the already-registered serving/speculative-
  decoding papers. One adjacent mechanism datum surfaced by the thinking-
  token sweep and registered as a one-liner in
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md): looping hybrid
  middle layers needs a fresh recurrent state per pass (sharing the state
  loses the gain, arXiv:2612.36244) — consistent with the cluster's
  read-interference channel, not training dynamics. Recurrent-layer-target
  rank/LR guidance, intruder dimensions under RL, and RL-side long-run
  dynamics on a shipped hybrid — the 25-turn/712-assertion readout — all
  stay ours.)*
  *(Early-morning pass 2026-12-30: re-searched via the arXiv API ("Gated
  DeltaNet" phrase, newest-first) — dated null on the training-dynamics
  axis again; the sweep's new GDN hits are pretraining-architecture and
  memory-machinery papers, registered as one-liners below (Forecast,
  Corrected Fisher) or judged out (Orbit, Solar Delta Attention,
  Flash-GDN2, NuFormer 2.0), none an RL-training or LoRA study on a
  shipped hybrid. Recurrent-layer-target rank/LR guidance, intruder
  dimensions under RL, and RL-side long-run dynamics on a shipped hybrid —
  the 25-turn/712-assertion readout — all stay ours.)*
  *(Midday pass 2026-12-30: re-searched via the arXiv API ("Gated
  DeltaNet" phrase, newest-first, 156 total) — dated null on the
  training-dynamics axis again; the 20 newest hits are all registered
  one-liners, full entries, or judged-out items (Orbit, Forecast, TreeStack,
  Blue-Decide-2B, the survival-arithmetic paper, the serving/speculative-
  decoding set, Delta-Softmax, Beyond Loop Escape, NuFormer 2.0, and a
  Vietnamese cultural-heritage multimodal model report, arXiv:2612.20962 —
  application, no training content), none an RL-training or LoRA study on a
  shipped hybrid. Recurrent-layer-target rank/LR guidance, intruder
  dimensions under RL, and RL-side long-run dynamics on a shipped hybrid —
  the 25-turn/712-assertion readout — all stay ours.)*
  *(Evening pass 2026-12-30: re-searched with a fresh query form after the
  arXiv API and the web-search backend both rate-limited — the arXiv search
  UI's "linear attention" × GRPO sweep returns two hits, both already
  dispositioned (Pacemaker, the registered infra one-liner; ASI-Evolve, an
  off-lens AI-for-AI discovery framework) — dated null on the
  training-dynamics axis again; recurrent-layer-target rank/LR guidance,
  intruder dimensions under RL, and RL-side long-run dynamics on a shipped
  hybrid — the 25-turn/712-assertion readout — all stay ours.)*
  *(Early-morning pass 2026-12-31: re-searched via the arXiv API ("Gated
  DeltaNet" phrase, newest-first) — dated null on the training-dynamics
  axis again; the sweep's two fresh postings (a GGUF speculative-decoding
  inference engine, arXiv:2612.48743; a checksum-pinned multimodal
  decision-head architecture report on a 35B-A3B GDN-hybrid spine,
  arXiv:2612.41873) are serving- and application-side, and CacheUp
  (arXiv:2612.48623) was already judged out cross-note as hybrid-serving
  off-lens, so nothing here is an RL-training or LoRA study on a shipped
  hybrid. Recurrent-layer-target rank/LR guidance, intruder dimensions
  under RL, and RL-side long-run dynamics on a shipped hybrid — the
  25-turn/712-assertion readout — all stay ours.)*
  *(Midday pass 2026-12-31: re-searched via the arXiv API ("Gated
  DeltaNet" phrase, newest-first) — dated null on the training-dynamics
  axis again; the sweep's 20 newest hits are all already registered here
  or judged out (GGUFlash, CacheUp, Orbit, Forecast, TreeStack,
  Blue-Decide-2B, the survival-arithmetic entry, APUS-Reflex4,
  PlateauTree, TurboDecode, HALO, MKA, NuFormer 2.0, the bf16-stall
  entry, StreamDelta, BLoCS-GDN, Varve, QVăn-30B), none an RL-training
  or LoRA study on a shipped hybrid. Recurrent-layer-target rank/LR
  guidance, intruder dimensions under RL, and RL-side long-run dynamics
  on a shipped hybrid — the 25-turn/712-assertion readout — all stay
  ours.)*
  *(Evening pass 2026-12-31: re-searched via the arXiv search UI ("Gated
   DeltaNet" phrase, 158 total, newest ~50 examined) — dated null on the
   training-dynamics axis again; the newest hits are all registered
   one-liners, full entries, or judged-out items, and the deeper November
   stratum the window exposed (sliding-window GDN key construction
   arXiv:2611.33257, dual-timescale states arXiv:2611.32063,
   state-dependent chunk-boundary gating arXiv:2611.26637, Stiefel-frame
   associative memory arXiv:2611.36196, cuDNN GDN kernels arXiv:2611.36424,
   tiny-model mixer ablations arXiv:2611.30623, live request migration
   arXiv:2611.26153) is pretraining/serving/kernel architecture with no RL
   or post-training content — judged out by the established class rule
   (Orbit, Solar Delta Attention, Flash-GDN2) — with one on-lens exception
   registered as a one-liner in the leftovers below (Physics of Language
   Models Part 4.2). Recurrent-layer-target rank/LR guidance, intruder
   dimensions under RL, and RL-side long-run dynamics on a shipped
   hybrid — the 25-turn/712-assertion readout — all stay ours.)*
  *(Early-morning pass 2027-01-01: the routed Encoding Is Not Control lead
   (arXiv:2612.50760, full entry above) is the cluster's read-side leg —
   factorial position-aligned cache surgery finds language rules
   recurrent-dominant in Qwen3.5-4B/9B with 8-16 heads in the third quarter
   of the recurrent stack necessary and sufficient, formatting/persona rules
   KV-read, and probe decodability at 100% without behavioral control
   (state-alone within two points of neutral on System-IFEval); the
   "Gated DeltaNet" phrase sweep re-ran via the arXiv API (158 total, 25
   newest examined) and returned only registered or judged-out hits —
   dated null on the training-dynamics axis again — so
   recurrent-layer-target rank/LR guidance, intruder dimensions under RL,
   and RL-side long-run dynamics on a shipped hybrid — the
   25-turn/712-assertion readout — all stay ours.)*
   *(Midday pass 2027-01-01: re-searched via the arXiv API ("Gated
    DeltaNet" phrase, newest-first, 158 total, 25 examined) — dated null on
    the training-dynamics axis again; every hit is registered, previously
    judged out, or serving/speculative-decoding/kernel content (GGUFlash,
    CacheUp, Orbit, Forecast, TreeStack, Blue-Decide-2B, APUS-Reflex4,
    PlateauTree, TurboDecode, the bf16-stall entry, StreamDelta, BLoCS-GDN,
    Varve, Flash-GDN2, Delta-Softmax, the Qwen4 serving analysis). The
    pass's two registrations (initAA, the representation-drift A/B) are
    LoRA-training-form papers, not GDN-hybrid studies. Recurrent-layer-
    target rank/LR guidance, intruder dimensions under RL, and RL-side
    long-run dynamics on a shipped hybrid — the 25-turn/712-assertion
    readout — all stay ours.)*
   *(Evening pass 2027-01-01: re-ran the "Gated DeltaNet" phrase sweep via
    the arXiv API (158 total, 25 examined) — dated null again: no new
    postings since the midday sweep (the newest hit is still the Dec 30
    GGUF speculative-decoding engine), so every disposition above stands
    unchanged. Recurrent-layer-target rank/LR guidance, intruder dimensions
    under RL, and RL-side long-run dynamics on a shipped hybrid — the
    25-turn/712-assertion readout — all stay ours.)*
   *(Early-morning pass 2027-01-02: re-ran the "Gated DeltaNet" phrase
    sweep via the arXiv API (158 total, 25 examined) — dated null again:
    no new postings since the 2027-01-01 sweeps (the newest hit is still
    the Dec 30 GGUF speculative-decoding engine), so every disposition
    above stands unchanged. Recurrent-layer-target rank/LR guidance,
    intruder dimensions under RL, and RL-side long-run dynamics on a
    shipped hybrid — the 25-turn/712-assertion readout — all stay ours.)*
- **Do intruder dimensions form under RL?** All evidence is SFT-side; the question
  matters for the staged curriculum and for the one-deterministic-failing-check failure
  mode.
- **Effective vs nominal rank.** Spectral concentration means nominal r16 may behave like
  far less late in training. No paper measures whether raising nominal rank delays
  concentration, or whether the spectrum-flattening regularizer substitutes for it —
  worth one controlled pass on our stack. **Partially answered (2026-12-25 morning
  pass):** arXiv:2611.17191 (full entry above) shows effective rank is trainable via a
  Rényi-2 regularizer at rank≥16 in SFT/continual settings; arXiv:2512.23165 confirms
  the diagnostic side under RLVR (effective-rank/collapse behavior separates PEFT
  variants). Whether either delays GRPO's baseline-induced concentration under
  multi-turn partial-credit rewards stays ours to measure.
- **Rank x LR sweeps under RL.** With alpha/r scaling, optimal LR is predicted
  ~rank-independent; no RL study sweeps rank x LR at fixed data volume. A rank ablation
  without an LR check risks a false negative. **Answered (2026-12-25 morning pass):**
  arXiv:2602.06204 (full entry above) derives the two regimes and validates the scaling
  rules on RLVR tasks — the check to run before any rank change is now published.
- **Merging under verifiable-reward RL.** WARP is RLHF/KL-based; EMA/SLERP/checkpoint
  merging under GRPO with verifiable rewards is untested — including whether it helps
  or hurts never-pass task conversion. **Update (2026-12-26 night pass):** the
  #E084-priority searches landed four adjacent legs, all full entries above —
  NExt (arXiv:2604.11446: LoRA-RLVR rank-1 subspace evolves non-linearly and
  amplifies, so checkpoint averages are off-trajectory), LambdaMix
  (arXiv:2611.09634: preference-weighted adapter mixtures stay steerable under
  group-relative online RL, trained jointly), merge-vs-joint geometry
  (arXiv:2607.16062: LoRA-r16 AppWorld specialists — merging matches joint RL
  on binary completion while losing diffuse partial-credit progress, with the
  floor/ceiling cosine calibration as the parity-gate instrument), and PoEM
  (arXiv:2609.30226: the principled RL-policy combination surface is
  log-probability space). Same-run LoRA-checkpoint averaging under verifiable
  rewards stays untested in print; the #E084 readout must pair nine-block
  pass-rate parity with per-assertion partial-credit deltas.
  **Update (2026-12-28 midday pass):** DESA (arXiv:2612.39741, full entry
  above) is the first merging method built for RLVR structure — update-energy
  heterogeneity across RL-trained experts makes uniform and sparsification
  merging under-allocate low-energy parents, and its retention floors are the
  published repair to pre-register against blend dilution. Cross-expert
  pools, so same-run checkpoint averaging under verifiable rewards stays
  untested (the #E084 operation).
  **Update (2026-12-30 early-morning pass):** the orthogonal sweep surfaced
  two adjacent datapoints, registered as one-liners below — ES-vs-GRPO
  (2604.01499: solutions "linearly connected with no loss barrier, even
  though their update directions are nearly orthogonal") and Hyper-ES
  (2608.05541: CMA-ES over layer-wise DARE-TIES merge coefficients inside
  the descent subspace, beating GRPO-LoRA on math) — neither a same-run
  checkpoint-averaging instance, so the #E084 operation stays untested in
  print.
- **Champion-orthogonal-complement specialist training under GRPO (new
  standing open, 2026-12-28 midday pass):** no published instance — the
  loop-question residual (see the loop-question section above). Every
  component is now registered: in-loop orthogonal projection (GCPO),
  subspace-separation mechanics (O-LoRA), protected-set estimation (Sculpting
  Subspaces), mergeable-by-construction subspaces (OSRM), energy-aware
  merging (DESA). Open locally: the champion's used-directions estimator on
  a blended champion (#E084 pre-flight instruments), the
  consistently-signed-vs-champion overlap check (2605.12207's falsifier), and
  whether a complement-constrained specialist converts never-pass tasks or
  only preserves the champion. *(Evening pass 2026-12-28: re-searched
  orthogonal-subspace × RL via the arXiv API — dated null; the query's two
  hits are both already registered here (Weight-Space Geometry 2606.23740,
  IN-RIL 2505.10442), so the composition stays unclaimed.)*
  *(Early-morning pass 2026-12-30: re-searched both query forms — dated
  null again; the sweep's two new mechanism datapoints (Pion 2605.19282,
  ES-vs-GRPO 2604.01499) are registered in the loop-question re-search
  above and the leftovers below; the composition stays unclaimed, and
  #E095's k=8 pre-flight proceeds from the registered component set.)*
  *(Midday pass 2026-12-30: the LoRA × GRPO newest-first re-sweep (105
  total; the web-search backend rate-limited, so the arXiv API carried the
  pass) returns no champion-complement instance either — its 25 newest hits
  are registered, cross-registered, or off-lens, with LossSlice
  (arXiv:2612.46746) re-surfacing as the infra entry
  [agentic-rl-methods.md](agentic-rl-methods.md) registered this morning.
  The sweep's one unregistered on-lens hit, the declared-change-envelope
  paper (arXiv:2611.04192, one-liner in the leftovers below), supplies the
  champion-preservation caution: narrow LoRA/GRPO updates are not
  decision-local, so #E095's preservation readout stays decision-side
  (nine-block parity), not parameter-side.)*
  *(Evening pass 2026-12-30: the LoRA × GRPO re-sweep re-ran via the arXiv
  search UI (105 total; the newest 50 examined) and returns no
  champion-complement instance — its one unregistered on-lens find is
  ES-family (CoPES, one-liner in the leftovers below), not
  orthogonal-subspace; the composition stays unclaimed, and #E095's k=8
  pre-flight proceeds from the registered component set.)*
  *(Early-morning pass 2026-12-31: the LoRA × GRPO newest-first re-sweep
  (arXiv API; the web-search backend rate-limited) returns no
  champion-complement instance either — its 20 newest hits are
  registered, cross-registered, or off-lens (TIO 2612.35696 and LossSlice
  2612.46746 re-surface as cross-registered entries; ShaderArt, a VLM
  shader-code-generation paper, is off-lens), so the composition stays
  unclaimed and #E095's k=8 pre-flight proceeds from the registered
  component set.)*
  *(Midday pass 2026-12-31: re-searched both #E095-relevant forms via
  the arXiv API — the exact-phrase "orthogonal subspace" × (GRPO or RL)
  sweep returns only the two registered items (Weight-Space Geometry
  2606.23740; IN-RIL 2505.10442) plus one off-lens posting (a cs.DB
  text-to-GQL system report whose "Orthogonal Subspace Merging" is SVD
  merging of its own fine-tunes, arXiv:2611.39540), and the LoRA × GRPO
  newest-first sweep (107 total, 25 examined) returns no
  champion-complement instance either — its newest hits are registered,
  cross-registered, or off-lens (the change-envelope paper 2611.04192
  re-surfaces as the registered preservation-readout constraint; the
  already-cut-listed prompt-internalization candidate 2612.10844
  re-surfaces at v3 as distillation-family; the one fresh title, a
  Bayesian-optimization-over-few-parameters comparison against GRPO
  [arXiv:2610.18504], is tiny-parameter-regime stat.ML with no rank or
  target-module content, judged out), so the composition stays
  unclaimed and #E095's k=8 pre-flight proceeds from the registered
  component set.)*
  *(Evening pass 2026-12-31: re-searched via web search plus the arXiv
   API LoRA × GRPO newest-first sweep (107 total, 20 examined) — no
   champion-complement instance; its one fresh orthogonal-axis find,
   GOPO (2602.21269), is registered in the loop-question re-search
   above as the function-space projection form of the group update (the
   orthogonality is the group baseline, not a protected direction set),
   so the composition stays unclaimed and #E095's k=8 pre-flight
   proceeds from the registered component set.)*
   *(Early-morning pass 2027-01-01: re-searched while the #E095 pair runs —
    the exact-phrase "orthogonal subspace" × (GRPO or RL) sweep returns
    three hits, all registered or off-lens (the cs.DB text-to-GQL report
    2611.39540, Weight-Space Geometry 2606.23740, IN-RIL 2505.10442), and
    the LoRA × GRPO newest-first sweep (109 total, 30 newest examined)
    returns no champion-complement instance either — its one fresh posting
    (Scaffolding Compression, 2612.51096) is cross-registered judged-out
    in agentic-rl-methods.md — so the composition stays unclaimed and the
    live read proceeds from the registered component set.)*
    *(Midday pass 2027-01-01: re-searched while the #E095 verdict logs —
     the LoRA × GRPO newest-first sweep (109 total, 25 examined) returns no
     champion-complement instance; its hits are registered,
     cross-registered, or off-lens, so the composition stays unclaimed. With
     the fresh-LoRA staged-base form refuted, the projection survives as
     validated protective machinery awaiting a viable carrier form, and the
     question rides the #E097 resume-form re-band.)*
    *(Evening pass 2027-01-01: re-searched — the LoRA × GRPO newest-first
     sweep ran 50 deep via the arXiv search UI (109 total), the first
     window past every prior newest-30 cut, exposing an August-October
     stratum: still no champion-complement instance and no new
     rank/target-module/merging content — the stratum's LoRA hits are
     off-lens applications (VLM detection and generation, TTS, telecom,
     translation, unlearning, privacy), carried in kind by the registered
     ES cluster (DART-ES, dispositioned below), or distillation-pass
     territory (Residual Advantage, dispositioned below); the composition
     stays unclaimed and rides the #E097 resume-form re-band.)*
    *(Early-morning pass 2027-01-02: the LoRA × GRPO newest-first re-sweep
     (arXiv API, 109 total, 30 examined) returns no champion-complement
     instance either — its newest hits are the already-cross-registered
     Scaffolding Compression (2612.51096) and BB-GRPO (2612.50540), the
     rest registered or off-lens; the composition stays unclaimed and
     rides the #E097 resume-form re-band.)*
- **Fresh-adapter vs resumed-adapter training form under staged RL (new
  standing open, 2027-01-01 midday pass):** the #E095 form-null (fresh LoRA
  on the staged champion base destroyed the model; the projection halved the
  damage) has no published RL-side A/B — the 2027-01-01 morning curriculum
  pass's training-form round and this pass's round both return none under
  staged RL or GRPO. The nearest published pieces are registered this pass:
  initAA's initialization-noise account (2610.32142, full entry above — the
  init-side mechanism for why fresh random-A adapters are destructive at
  fixed LR, with the rescaled-A init as the repair dial) and the
  fresh-merged vs shared-LoRA drift A/B (2610.14921, full entry above — SFT
  continual learning, generic-drift readout, both forms accumulating). Open
  locally and ours: whether the resumed adapter (the #E097 form) avoids the
  init-noise term by construction, and whether any fresh-form retry (initAA,
  warm-started A, lower LR, fewer steps) can pass the two-run no-harm bar
  the plain form missed by an order of magnitude.
  *(Evening pass 2027-01-01: the 50-deep LoRA × GRPO window returns no
  RL-side form A/B either; the open is unchanged and rides #E097.)*
  *(Early-morning pass 2027-01-02: the LoRA × GRPO re-sweep returns no
  RL-side form A/B either; the open is unchanged and rides #E097.)*
- **Validity-aware entropy for tool agents.** VEPO is math-only; an agent-trajectory
  analog (diversity within passing/solvable rollouts) is missing but buildable from our
  channels-tried metric.
- **Unverified leads surfaced in search, not yet ingested:** K-Merge, online continual
  adapter merging ([arXiv:2510.13537](https://arxiv.org/abs/2510.13537)); geometric-alignment
  merging of preference deltas ([arXiv:2606.00357](https://arxiv.org/abs/2606.00357));
  GRPO aggregation-bias correction ([arXiv:2605.04077](https://arxiv.org/abs/2605.04077));
  entropy-dynamics diagnosis of RLVR instability ([arXiv:2611.36306](https://arxiv.org/abs/2611.36306));
  Exploration Hacking ([arXiv:2604.28182](https://arxiv.org/abs/2604.28182)); and the
  Shi et al. (2024) SFT layer-concentration claim (top 30% of layers carry >80% of
  gradient signal) cited second-hand by arXiv:2605.07366. *(Evening pass: 2611.36306's
  abstract was fetched this pass and the paper ingested as a full entry in
  reasoning-models-and-rl.md — entropy is that note's topic; the rest remain leads.)*
- **Evening-pass leftovers (2026-12-24):** no paper yet measures effective-vs-nominal
  LoRA rank under GRPO spectral concentration as training proceeds (our own SVD logging
  remains the only path); rank x LR sweeps under RL and intruder dimensions under RL
  are still absent; the alphaXiv hybrid study is single-author and needs replication
  before any config change; merging under verifiable-reward GRPO remains untested.
- **Morning-pass leftovers (2026-12-25):** abstract-verified but left out for fit or
  slot count — LiteLoRA ([arXiv:2606.28117](https://arxiv.org/abs/2606.28117);
  continual-LoRA adapters "exhibit significant low-rank redundancy" with overlapping
  subspaces, gating cuts active adapters 20-70% — supports the read that sequential
  re-banding stages largely reuse one subspace; SFT/CL evidence); MADA-RL
  ([arXiv:2607.18006](https://arxiv.org/abs/2607.18006); LoRA-only debate-style RL at
  1.5B, +2.0 pts with 16× fewer trainable params, "approaches, but does not surpass"
  full-FT-trained baselines — multi-agent composition conflicts with our single-policy
  serving). Unverified (search snippet only): EDA, a gated delta-rule variant decoupling
  erase/write addresses ([arXiv:2606.26560](https://arxiv.org/abs/2606.26560)). Intruder
  dimensions under RL and merging under verifiable-reward GRPO remain the two open
  items from yesterday.
- **Midday-pass leftovers (2026-12-25):** arXiv:2609.17848's GRPO arm does not state
  its parameterization in the abstract (LoRA-vs-full in the RL arm unverified) — fetch
  the full text before citing it as LoRA-RL evidence; its SFT arm is LoRA, so the
  LoRA-beats-full finding may be SFT-only. arXiv:2609.02417's LoRA-r16/lr-5e-5 details
  come from the paper body (Appendix D), not the abstract — verified against the HTML
  this pass. Same-run LoRA-checkpoint averaging under verifiable rewards and intruder
  dimensions under RL remain open from prior passes.
- **Evening-pass leftovers (2026-12-25):** HALO
  ([arXiv:2612.33231](https://arxiv.org/abs/2612.33231); abstract fetched) —
  block-diffusion adaptation of GDN hybrids; notes GDN "suffers from state
  degradation across heavily masked tokens," a third independent instance of
  GDN state-degradation sensitivity (pretraining-side GDN-2/KDA+, RL-side
  alphaXiv, decoding-side HALO), but its fix is lightweight SFT for parallel
  decoding — architecture context only, not ingested as a full entry. A
  "harness adapters" result (small LoRAs over a frozen base, async GRPO) surfaced
  via a secondary weekly-roundup blog with no locatable primary — not ingested.
- **Night-pass leftovers (2026-12-26):** two surfaced-but-not-ingested leads from
  the #E084 searches, both outside this note's lens: GTR-Turbo
  (arXiv:2512.13043; search snippet only, abstract not fetched) uses a merged
  checkpoint as a free teacher/corrector for agentic VLM training — the merge is
  in service of teacher supervision (constraint-banned use), VLM domain;
  Isothermal Policy Gradients (arXiv:2612.34288; search snippet only) targets
  cross-task mode-sharpening collapse in continual LLM self-improvement — a
  retention/curriculum axis that belongs to curriculum-and-staged-rl.md, not the
  adapter lens.
  *(Midday pass 2026-12-28: L-IPG's abstract is now verified via the arXiv
  API — it "projects the policy gradient within each layer onto the subspace
  orthogonal to the entropy gradient," improving final mean Pass@1 by
  +9.44/+9.77/+5.24 over GRPO on Qwen2.5-1.5B/3B and Llama-3.2-3B with no
  replay data and no reference policy (one training seed per configuration);
  cited in the loop-question section above as the second RL-side orthogonal
  projection. The full entry stays routed to curriculum-and-staged-rl.md.)*

- **Midday-pass leftovers (2026-12-27):** Delta-Softmax Attention
  ([arXiv:2612.20844](https://arxiv.org/abs/2612.20844); abstract fetched, v3
  2026-12-24) — next-generation architecture context: makes full attention
  key-selectively erasable and claims fixed-size recurrences "hit a strict rank
  ceiling" (a counterpoint to the latent-capacity reading of 2611.32969), with
  matched GDN-2 hybrid baselines at 125M/345M and a Zero-LoRA +
  RL-for-selective-erasure arm on frozen Qwen3.5-9B; left out as a full entry
  because it is an architecture proposal whose LoRA/RL arm manages memory
  pools, not post-training. Memory Kernel Attention
  ([arXiv:2612.32150](https://arxiv.org/abs/2612.32150); abstract fetched) —
  pretraining-side delta-rule overwrite protection: attending to past write
  keys and values during training raises retention under repeated edits
  (88.57% → 92.92% strict recall across 30 matched seeds) in the top recurrent
  layer of a GDN variant; mechanism-adjacent to Kwen's overwrite-before-query
  interference, but synthetic-scale with no RL or LoRA. Beyond Loop Escape
  ([arXiv:2612.19633](https://arxiv.org/abs/2612.19633); abstract fetched) —
  weight-space editing on our model family: truncating the decay horizon of
  four recurrent GDN heads (selected by a base-model-only rule) ends thinking
  repetition loops and raises MATH-500 ~14 points at 2B/4B/9B, but the gain
  survives forced termination in only one of four settings — mostly
  loop-ending, the truncation rule (2612.02436) once more; no RL, no LoRA.

- **Evening-pass leftovers (2026-12-27):** three finds from the
  hybrid-linear-attention × RL sweep, all verified against abstracts and left
  as one-liners. GlanceNav
  ([arXiv:2611.30900](https://arxiv.org/abs/2611.30900)) — the nearest
  published instance of an RL stage on a 4B GDN-hybrid agent carrying a
  recurrent state through whole episodes: a vision-language navigator whose
  GDN layers carry episode-long state, keyframes selected "by how much each
  frame changes the recurrent state" (a state-saliency retention criterion —
  the free piece for the carrier mechanism), and a Counterfactual Rewind RL
  stage that rewinds a drifting rollout and has an expert correct a few
  actions (constraint-banned mechanism; embodied domain; outcome credit);
  whole-episode training with inference-matched memory echoes OPAL's
  on-policy-recovery lesson. Sparse State Expansion
  ([arXiv:2507.16577](https://arxiv.org/abs/2507.16577)) — architecture
  context: expands the fixed contextual state into multiple partitions,
  "effectively decoupling parameter size from state capacity," with row-sparse
  top-k updates; "after reinforcement learning (RL) training, our 2B SSE-H
  model achieves state-of-the-art mathematical reasoning performance among
  small reasoning models" (64.5 AIME24) — the state-capacity-is-the-dial
  datapoint beside Kwen's recovery finding, at 2B under RL. MURL
  ([arXiv:2612.04928](https://arxiv.org/abs/2612.04928)) — RL-learned
  visual-token retention policies for linear-attention backbones on
  Qwen3.5-4B/9B with the backbone frozen (a lightweight selector + history gate
  trained on video-level caption feedback): the external-module alternative to
  Selective Memory's adapter-side state gating — retention as a learned
  harness module rather than LoRA behavior; streaming-video domain, no LoRA on
  the backbone, no tool agents.

- **Morning-pass leftovers (2026-12-28):** Turnout
  ([arXiv:2611.27500](https://arxiv.org/abs/2611.27500); abstract fetched) —
  adaptive attention switching for post-hoc linearized hybrids: a dual-path
  model (original full-attention path kept, distilled linear path added) in
  which "a learned policy to control when each layer switches from full to
  linear attention" is trained "with reinforcement learning using a reward
  that balances answer correctness and memory use," beating fixed switching
  and static hybrids on the accuracy-efficiency frontier. Left as a
  one-liner: the hybrid is converted (distilled linear path, not our shipped
  GDN base), the reward is memory-shaped rather than a verifiable outcome,
  and there is no LoRA or long-horizon agent setting — the cluster's
  RL-governed-attention-mode adjacent member, not GDN-under-RLVR training
  evidence.

- **Midday-pass leftovers (2026-12-28):** two loop-question one-liners,
  verified against abstracts and left unregistered as full entries.
  Alpha-Stabler ([arXiv:2609.34344](https://arxiv.org/abs/2609.34344)) —
  activation-space orthogonal-complement projection for RLVR: a Predictor
  monitors principal-subspace intrusion for early collapse warnings and a
  Controller "removes the principal-subspace component of activation
  gradients during backpropagation while preserving the orthogonal
  complement," stabilizing training for 2,000 steps across five LLMs and six
  verifiable-reward tasks; left out because it is activation-side (not
  adapter geometry), and its collapse-warning instrument duplicates what the
  async collapse monitor already covers on our stack. Retention Probe
  ([arXiv:2611.36453](https://arxiv.org/abs/2611.36453)) — controlled
  SFT-vs-GRPO retention study on identical data: retention difference
  depends on the *subsequent* domain (math 49.68% vs 49.98%, code 84.29% vs
  78.03%, summarization 95.02% vs 72.58%), SFT and GRPO updates point in
  nearly orthogonal directions, and the GRPO update is concentrated in few
  leading directions that carry both the gain and the fragility; left out as
  a full entry because its stage-transition framing belongs to
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md), and this note
  carries its geometry claim in the loop-question section above.

- **Early-morning-pass leftovers (2026-12-29):** the routed
  Clover-35B-A3B-Preview lead
  ([arXiv:2611.24636](https://arxiv.org/abs/2611.24636); abstract fetched
  this pass; routed from the 2026-12-29 frontier-recipes pass, which judged
  out its recipe half) is judged out for the GDN cluster too. It is a
  pretraining-side technical report of a 35B-A3B block-diffusion MoE whose
  GDN content is an architecture design — "recurrent memory of previously
  generated context" combined with bidirectional intra-block attention, with
  "historical memory readout compet[ing] with current-block tokens in a
  shared softmax" and a zero-initialized right-context convolution branch —
  evaluated only through agent scores and serving throughput; no RL, no
  fine-tuning, no LoRA, and no state-degradation or failure mechanism, so
  there is nothing here for the training-side questions this cluster tracks,
  and HALO (2612.33231, one-liner above) already carries the
  block-diffusion-GDN category with the failure claim. The pass's other
  sweeps (LoRA × GRPO, thinking tokens × RL) surfaced only registered,
  cross-registered, or off-lens items — TIO (2612.35696) is a full entry in
  [tool-use-training.md](tool-use-training.md), the hidden-curricula
  response-demand study (2612.09666) in
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md), the GRPO-vs-RFT
  controlled comparison (2610.25812) in
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md),
  and the small-GRPO-judge (2612.33182) and behaviour-checker (2612.11061)
  papers remain off-lens flags from the 2026-12-28 evening pass.

- **Midday-pass leftovers (2026-12-29):** Pay at the Event
  ([arXiv:2612.38664](https://arxiv.org/abs/2612.38664); abstract fetched;
  ICLR 2027) — an architecture proposal introducing an event-conditioned
  recurrent block (FLINT: a low-cost diagonal carry at every token,
  Householder transitions only at learned event gates, so "the expensive
  transition work grows with the number of events and not with the sequence
  length") plus a fixed-size binary-addressed associative memory (EGAM),
  1.2x faster than Gated DeltaNet-2 at known-mask density 0.1 with matched
  perplexity at 122M scale. Left as a one-liner: efficiency-first
  architecture design, no RL, no LoRA, no post-training of a shipped
  hybrid — the transition-work-vs-associative-storage write split is the
  mechanism-adjacent piece beside Selective Memory's relevance gating, and
  nothing in it moves the training questions this cluster tracks. The LoRA ×
  GRPO rank/capability re-sweep (arXiv API) returned only registered or
  off-lens entries — dated null; the same-trainer r16-vs-DoRA ablation
  stays the cheapest decisive read.

- **Evening-pass leftovers (2026-12-29):** the LoRA × GRPO newest-first
  re-sweep (arXiv API) returned only registered, cross-registered, or
  off-lens entries — dated null on the rank/capability axis again. The one
  new on-lens-adjacent find, MCPO (Margin-Credit Policy Optimization,
  [arXiv:2611.14015](https://arxiv.org/abs/2611.14015); abstract fetched —
  top-2-margin token-credit spreading with mean-preserving advantages,
  "MiniCPM5-2B-Base with LoRA for 200 steps," +6.55 macro avg@32 over GRPO
  with a Qwen3-4B-Base replication improving "for all three seeds (+4.75)"),
  is token-level credit assignment — agentic-rl-methods territory, flagged
  for that pass. An enterprise text-to-SQL deployment report with a
  Qwen2.5-3B LoRA SFT+GRPO stack
  ([arXiv:2612.28376](https://arxiv.org/abs/2612.28376)) is an application
  paper with no rank or target-module content. The same-trainer
  r16-vs-DoRA ablation stays the cheapest decisive read.

- **Early-morning-pass leftovers (2026-12-30):** the Gated DeltaNet and
  orthogonal-subspace sweeps' new finds, all abstract-verified this pass.
  Forecast ([arXiv:2612.46228](https://arxiv.org/abs/2612.46228)) — a
  delta-rule write-mechanism result: because the arriving token participates
  in constructing the write key, "the update residual can vanish even when
  the preceding query failed to predict the incoming observation, decoupling
  memory updates from actual prediction errors"; cross-step query tying
  ("today's query is tomorrow's key") is the architectural repair, and
  controlled ablations inside Gated DeltaNet confirm the tying "uniquely
  improves perplexity, retrieval, and sensitivity to distant evidence." Left
  as a one-liner: it sharpens the cluster's weak-write channel — the third
  loss route for the carrier rule (beside Kwen's discrete overwrite and the
  relevance-gate overshoot) — with a controlled in-GDN ablation;
  pretraining-side architecture design, no RL, no LoRA. Corrected Fisher
  ([arXiv:2612.12939](https://arxiv.org/abs/2612.12939)) — training-free
  per-head state pruning: Fisher importance measured in a finite
  calibration window "underestimat[es] the relative importance of heads
  whose memory lengths are long compared with the window," a bias "largely
  hidden in perplexity and zero-shot accuracy" and corrected by per-head
  memory lengths (GDN 1.3B; the correction also improves retrieval on the
  hybrid Qwen3.5-2B). Left as a one-liner: per-head memory length as the
  allocation statistic is the inference-time cousin of the survival
  arithmetic's mean-per-token-update ranking (2612.43991 above) and composes
  with SpillKV's retention criterion — the heads that hold rules longest are
  exactly the ones short-window importance estimates undervalue; no RL, no
  LoRA. Hyper-ES ([arXiv:2608.05541](https://arxiv.org/abs/2608.05541)) —
  CMA-ES over layer-wise DARE-TIES merge coefficients inside the span of a
  run's own gradient descent directions, "consistently outperform[ing]
  GRPO-LoRA by 1%" on math at three backbones: the automated, layer-wise
  form of the 1-D weight-curve grids the blend rounds ran by hand (#E091
  round 2); left out as a full entry because the evidence is math-domain
  preprint and the divergent-parent merge lane is paused (#E092), the
  aligned-ancestor family blends the only live consolidation merge. Pion
  ([arXiv:2605.19282](https://arxiv.org/abs/2605.19282)) and ES-vs-GRPO
  ([arXiv:2604.01499](https://arxiv.org/abs/2604.01499), COLM 2026) —
  registered in the loop-question re-search above. Judged out: Orbit
  ([arXiv:2612.47027](https://arxiv.org/abs/2612.47027)) — group-theoretic
  state-tracking theory whose Orbit-O blocks beat Gated DeltaNet-2 test loss
  at 250M/500M, pretraining-side architecture with no training content;
  Solar Delta Attention ([arXiv:2612.08728](https://arxiv.org/abs/2612.08728))
  and Flash-GDN2 ([arXiv:2612.14177](https://arxiv.org/abs/2612.14177)) —
  decay-resolution and kernel/stability papers for GDN-2-class pretraining,
  a generation ahead of our shipped GDN; Brainstacks
  ([arXiv:2604.01152](https://arxiv.org/abs/2604.01152)) — MoE-LoRA stack
  accumulation with randomized-SVD null-space projection against prior
  directions, but SFT-family sequential training with RL (DPO/GRPO) only as
  a post-hoc compatibility boundary; NuFormer 2.0
  ([arXiv:2612.30145](https://arxiv.org/abs/2612.30145)) — a GDN+softmax
  finance event-sequence foundation-model report (2B, credit-risk
  prediction), no RL/LoRA/agent content; Learned Rotations
  ([arXiv:2612.25732](https://arxiv.org/abs/2612.25732)) — orthogonal
  activation-compression bases for pipeline-parallel GRPO, systems/infra.
  Routed: Agentic-OPD ([arXiv:2611.12799](https://arxiv.org/abs/2611.12799))
  — surfaced by the orthogonal sweep ("post-RL capability recovery as a
  stage orthogonal to improvements in the RL algorithm"); judged out for
  this note and flagged for the distillation pass:
  [distillation-and-warm-start.md](distillation-and-warm-start.md) owns the
  checkpoint-pool OPD mining it publishes ("the union of problems solved
  across checkpoints far exceeds any single one"; a 4B student surpassing
  frontier models on deep search), which is directly OPD-3T/exp097-relevant
  under the amended own-RL-parents-legal constraint.

- **Midday-pass leftovers (2026-12-30):** the LoRA × GRPO newest-first sweep
  surfaced one unregistered on-lens datapoint. Where Did the Update Go?
  Certifying Declared Change Envelopes for Model Updates
  ([arXiv:2611.04192](https://arxiv.org/abs/2611.04192); abstract fetched) —
  update-locality certification across "LoRA and full fine-tuning, preference
  optimization, reinforcement learning, and knowledge editing on models from
  1.5B to 72B parameters": narrow updates leak widely ("domain and policy
  LoRA updates keep only about 7-36% of the decisions they change inside the
  declared scope"), and "across 256 trained variants, leakage tracks the
  update's KL divergence to the incumbent on out-of-scope inputs (Spearman
  0.94)"; "none of the customary remedies" certifies a rule-like update
  without giving up much of its intended change, while "distilling the
  incumbent's decisions on unlabeled prompts in the deployment format does:
  anchored LoRA, GRPO, and (at a small learning rate) full fine-tuning
  updates certify 5% leakage from a few hundred to a few thousand unlabeled
  samples" — with the boundary that certificates "cover decision-like
  outputs only" (on open-ended chat, re-batching alone changes 11-21% of
  responses). Left as a one-liner because the primary content is a
  certification methodology, but its two loads land on this note's live
  axes: (a) parameter-narrow updates are not decision-local — out-of-scope
  KL, not subspace placement, is the measured predictor of out-of-scope
  decision change, the published law behind the parity-gate discipline the
  #E095 champion-complement arm and every stage transition in the staged
  curriculum already run (read decisions, not parameter geometry);
  (b) the certifying anchor — distilling the incumbent's decisions on
  unlabeled deployment-format prompts — is constraint-legal here under the
  amended own-RL-parents ruling (the incumbent is our own RL champion),
  making it the published form of an incumbent-anchor term for specialist
  arms and stage transitions alike, composable with the retention-term and
  negative-advantage-erosion guards already registered. Caveats:
  deployment-safety framing, decision-like outputs only; models and update
  families unnamed beyond the 1.5B-72B range (flagged); preprint.

- **Evening-pass leftovers (2026-12-30):** the LoRA × GRPO newest-first sweep
  (arXiv search UI; 105 total, newest 50 examined — both search backends
  rate-limited, so the UI carried the pass) surfaced one unregistered on-lens
  datapoint. CoPES ([arXiv:2608.02391](https://arxiv.org/abs/2608.02391);
  abstract fetched, v3 Dec 6) — Cooperative Parameter-subspace Evolution
  Strategy for resource-constrained agentic post-training: "Tool-using large
  language model (LLM) agents produce long, multi-turn trajectories, making
  gradient-based post-training memory-intensive," so ES-family full-parameter
  updates re-enter the geometry menu at matched memory: "requiring less than
  one-eighth the theoretical GPU memory of full-parameter GRPO on Qwen3.5-4B
  math, CoPES recovers 92% of GRPO's validation-accuracy gain at 16 updates
  within GRPO's peak GPU-hour budget" (versus 67% for standard ES), and "at
  the 16-step checkpoint, it also outperforms standard ES and LoRA-based
  GRPO across all evaluated pass@k metrics on five math benchmarks," with a
  Qwen3.5-9B transfer arm and multi-hop QA arms at 4B. Left as a one-liner:
  it is the ES cluster's third member (beside ES-vs-GRPO 2604.01499 in the
  loop-question re-search above and Hyper-ES 2608.05541 in the early-morning
  leftovers) and the first to beat the LoRA-GRPO baseline on pass@k at our
  base class — a geometry-alternative datapoint for the "which adapter
  geometry under RL?" question, not an adapter method (full-parameter
  perturbation updates leave the base+LoRA serving contract); math and
  multi-hop QA, no partial credit, no GDN-hybrid base, and the pass@k
  comparison sits at a 16-update checkpoint (early-training regime).

- **Evening-pass leftovers (2026-12-31):** Physics of Language Models, Part
  4.2 ([arXiv:2611.24963](https://arxiv.org/abs/2611.24963); abstract verified
  from the arXiv search UI; v2 Dec 2) — 64 from-scratch pretraining runs
  (1.3B-8B, 1-2T tokens) spanning Transformers and three linear-model
  families. Two loads for this cluster: (a) with its Canon local-mixing
  layers, "the simplest linear model, gated linear attention, matches Gated
  DeltaNet and outperforms Mamba2 even at 8B/1T" ("the extra machinery of
  Gated DeltaNet and Mamba2 may do little more than mix neighboring
  tokens"); (b) the capacity claim — "linear models that match or beat
  Transformers on these benchmarks cannot, in fact, reliably retrieve
  information from a short 500-token context," and no base model,
  Transformer or linear, reliably beats random guessing on the simplest
  latent two-hop question without CoT prompting. Left as a one-liner: it is
  the pretraining-scale leg of the recall-capacity debate this cluster
  carries (capacity latent 2611.32969 vs rank ceiling Delta-Softmax vs
  correction-conditional 2612.43991 vs pretraining-default-unreliable here)
  and it sharpens the carrier story — our 24 GDN layers plausibly do not
  carry mid-episode rule retrieval by default, so the 8 full-attention
  layers' load is heavier than benchmark parity suggests, and the two-hop
  finding is the pretraining-side form of the allusion-reading gap.
  Boundaries: pure-linear arms (not our GDN/attention hybrid),
  from-scratch pretraining at 1-8B, no RL, no LoRA, no post-training. The
  November-stratum GDN-architecture papers named in the gap re-date above
  are judged out (pretraining/serving/kernel class rule), as is Orthogonal
  Bottlenecks ([arXiv:2605.26012](https://arxiv.org/abs/2605.26012); RLC
  2026 — orthonormal bottleneck on deep-RL encoder features; classic
  model-free RL representation work, no LLM post-training, no
  protected-direction constraint).

- **Midday-pass leftovers (2027-01-01):** surfaced by the
  fresh-adapter-vs-resume form round and verified against abstracts.
  ReCoLoRA ([arXiv:2607.07719](https://arxiv.org/abs/2607.07719); abstract
  fetched) — spectrum-aware recursive consolidation for continual
  fine-tuning: adapters "initialized from a randomized SVD of the pretrained
  weight," per-layer effective ranks selected by an elbow criterion, and,
  before each new task, the current effective weight re-decomposed (rather
  than the original) "into a frozen residual, a slowly updated principal
  component, and a fresh adapter (recursive consolidation), so every task
  starts from the model that has already absorbed its predecessors"; best
  final average on three of four 7-8B backbones over a six-task continual
  GLUE sequence against rank-swept LoRA, PiSSA, AdaLoRA, and DoRA. Left as a
  one-liner: it is a third training form for the #E097 lane
  (consolidate-then-fresh — neither the refuted fresh-on-staged-base form
  nor the pure resume), but SFT-side, GLUE-scale, single-author — and its
  randomized-SVD init is PiSSA-family, the init class the registered
  12-method RLVR evaluation found spectrally collapse-prone under RL
  (2512.23165 above), so its GRPO transfer is contraindicated by registered
  evidence, not merely untested. Judged out from the same round: the
  red-teaming pair training a GRPO attacker against LoRA defender adapters
  (Attacker Diversity Reduction, arXiv:2611.19680 — safety-adversarial, no
  capability-training content) and the linear-attention architectures
  comparative survey (arXiv:2607.07953 — pretraining-side mechanism
  comparison across DeltaNet/GDN/KDA/GDN-2, the established
  pretraining/serving/kernel class rule).

- **Evening-pass leftovers (2027-01-01):** the 50-deep LoRA × GRPO window
  (back to August 2026) exposed three stratum items never before
  dispositioned, all verified against abstracts. Residual Advantage
  ([arXiv:2610.11519](https://arxiv.org/abs/2610.11519); v2 Dec 31) —
  treats the teacher-student probability residual as a bounded one-step
  reward that only redistributes credit among the steps of a response,
  composed with GRPO at Qwen3-1.7B/4B-Base students against a Qwen3-8B
  teacher (improves the sequence-advantage base in all 24 comparisons; a
  CoRA variant also adapts the teacher LoRA with verifier advantages on
  the scored student batch). Routed to
  [distillation-and-warm-start.md](distillation-and-warm-start.md): it is
  the advantage-channel OPD family (Robota-PD / OPHD class), not adapter
  geometry — v1 posted Oct 8, before every sweep window, so the
  distillation pass's own recent-window sweeps have not met it. SFT Leaves
  a Reproducible Signature in Activation Geometry
  ([arXiv:2610.17093](https://arxiv.org/abs/2610.17093)) — on Qwen3-1.7B's
  sparse co-activation graph, two LoRA-SFT reruns sit over half as far
  apart as either sits from the base, k runs certify no better than
  p=1/(k+1) under run exchangeability, and SFT and DPO occupy disjoint
  displacement ranges while light GRPO is a secondary non-detection.
  Judged out: SFT/DPO-side interpretability with no rank, module, or
  RL-training content — its run-to-run-band caution is already carried by
  the seed-dominated matched-supervision null [2612.43771] and the
  crossed-seed cluster in the benchmarks note. DART-ES
  ([arXiv:2610.06993](https://arxiv.org/abs/2610.06993)) — difficulty-aware
  reweighting plus rare-solvable replay for ES fine-tuning, "requiring
  less runtime and GPU memory than GRPO+LoRA" at competitive accuracy.
  Judged out as carried in kind: the geometry claim sits inside the
  registered ES cluster (ES-vs-GRPO 2604.01499, Hyper-ES 2608.05541,
  CoPES 2608.02391), and the difficulty-reweighting half is
  curriculum-pass territory.
