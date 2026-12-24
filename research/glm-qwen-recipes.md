---
topic: Frontier open-model training recipes: Qwen, GLM, Nemotron lineage RL details
last_ingested: 2026-12-24
seed: private loop literature note
---

# Frontier open-model training recipes: Qwen, GLM, Nemotron lineage RL details

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion
benchmark (`limited_zapier` per-task named tools, 25 turns). Fully-RL constraint — no SFT,
no distillation, no preference tuning; stronger models only author/validate/filter tasks.
Best 42.7% (two-run nine-block) vs GLM-5.3 reference 59.0% single-run / 56.9% nine-block.
Pain points: 42/100 never-pass carrier tasks (deciding rule lives in a message the request
only alludes to), restraint-vs-completion trade-off, epoch-timestamp decoding,
zero-GRPO-variance deterministic failures, search-breadth collapse (channels tried
3.19 → 1.56), entropy decay (0.46 → 0.31), single-run eval noise (±5-10 pts; paired
nine-blocks for decisions). Full lens in `research/README.md`.

## Papers

### Qwen3 Technical Report (arXiv:2505.09388, 2025)

- **Takeaway:** Unified thinking/non-thinking modes across dense and MoE models
  "ranging from 0.6 to 235 billion" parameters, with "a thinking budget mechanism,
  allowing users to allocate computational resources adaptively during inference."
  Small variants are built from the flagship: "by leveraging the knowledge from the
  flagship models, we significantly reduce the computational resources required to build
  smaller-scale models, while ensuring their highly competitive performance."
- **Applies to us?** High (base-model lineage). The 4B class we train was produced
  strong-to-weak from the flagship; the report's small-model ablations (seen via search
  snippets of the report; not re-verified in full text) report logit distillation beating
  direct RL at Qwen3-8B scale — our no-distillation constraint takes the unpaved road, so
  narrow domain focus and environment scale must compensate. The thinking-budget mechanism
  also sets a train/eval consistency requirement: rollouts and eval must use the same
  thinking mode.

### Qwen3-Coder-Next Technical Report (arXiv:2603.00729, 2026)

- **Takeaway:** 80B MoE with 3B active, specialized for coding agents: "we perform
  agentic training through large-scale synthesis of verifiable coding tasks paired with
  executable environments, allowing learning directly from environment feedback via
  mid-training and reinforcement learning." Per the report HTML: "a staged pipeline that
  progressively builds agentic capabilities without sacrificing base model generality";
  competitive on SWE-Bench and Terminal-Bench relative to its active-parameter count.
- **Applies to us?** High. The Qwen lineage's agentic recipe is environment-synthesis-first
  — the same shape as our task-authoring pipeline (synthesize verifiable tasks with
  executable, assertable environments; learn from environment feedback). Their 3B-active
  scale is close to our 4B, and even they needed mid-training before RL. Supports our
  staged re-banding curriculum and argues the marginal investment is task/environment
  coverage, not algorithm swaps.

### Qwen-AgentWorld: Language World Models for General Agents (arXiv:2606.24597, 2026)

- **Takeaway:** Language world models (35B-A3B, 397B-A17B) that simulate agentic
  environments over 7 domains via long chain-of-thought, trained CPT → SFT → RL with
  "hybrid rubric-and-rule rewards" on "more than 10M environment interaction trajectories."
  As a decoupled simulator it "supports scalable and controllable simulation of thousands
  of real-world environments for agentic RL, yielding gains that surpass real-environment
  training alone"; as agent preparation, world-model training is "a highly effective
  warm-up that improves downstream performance across 7 agentic benchmarks."
- **Applies to us?** Medium-high. External validation that simulated environments can beat
  real-environment training for agentic RL — the core bet behind our synthetic task mix.
  Their environments' defining property — multi-step dependencies and hidden state — is
  exactly what our 42 carrier tasks test. Their pipeline is SFT-heavy (off-limits as a
  recipe); the transferable idea is a next-generation dataset-gen that simulates
  finance-tool state dynamically (rules discovered in message state) rather than only
  static task assertions.

### Beyond Reward Engineering: A Data Recipe for Long-Context Reinforcement Learning (arXiv:2606.18831, 2026)

- **Takeaway:** "a simple yet effective data recipe alone, paired with a minimal
  outcome-based GRPO setup, suffices to substantially improve long-context reasoning."
  Three task families — retrieval, multi-evidence synthesis, and reasoning — as eight
  curated datasets (~14K examples). On Qwen3-4B/8B/30B-A3B: "average gains of
  +7.2/+3.2/+6.4 points across seven long-context benchmarks"; transfer to agents:
  "improves GAIA by +4.8 and BrowseComp by +7.0 points."
- **Applies to us?** High. Our exact model scale and our exact algorithm (minimal
  outcome-based GRPO), with a direct instruction: invest in task-family composition, not
  reward engineering. Their retrieval and multi-evidence-synthesis families are precisely
  the skills our carrier tasks require — the deciding rule lives in a message the request
  only alludes to, which is a retrieval-plus-synthesis problem. Adding such task families
  to the synthetic mix is constraint-compatible and cheaper than more partial-credit
  shaping.

### GLM-4.5: Agentic, Reasoning, and Coding (ARC) Foundation Models (arXiv:2508.06471, 2025) (seed)

- **Takeaway:** 355B-A32B MoE, 23T tokens; "comprehensive post-training with expert model
  iteration and reinforcement learning" — "70.1% on TAU-Bench, 91.0% on AIME 24, and 64.2%
  on SWE-bench Verified," ranking "3rd overall among all evaluated models and 2nd on
  agentic benchmarks." Seed-carried ablations: two-stage difficulty curriculum (stage 2 =
  problems with pass@8 == 0 but pass@512 >> 0, because all-pass/all-fail groups carry zero
  gradient); single-stage RL at full output length beats progressive-length staging
  (irreversible unlearning of long outputs); dynamic sampling temperature raised when
  reward plateaus (max temperature costing ≤1% on validation); dropping the bottom 50% of
  prompts by response length gave +2–4% with half the data; malformed tool call → halt the
  trajectory and score it zero; end-to-end multi-turn RL with environment-judged
  TaskCompleted; token-weighted loss to suppress length bias.
- **Applies to us?** Very high — the most actionable published ablations in this
  literature. Difficulty-band discipline targets our zero-GRPO-variance pain (drop or
  re-band all-pass/all-fail groups against the current policy); the format penalty
  addresses our format/tool-schema failure modes; dynamic temperature is a published
  unstick for plateau plus entropy decay. Note: GLM-4.6 ships no report of its own (its
  model card links this paper) and adds tool-use-inside-thinking plus ~15% fewer output
  tokens (seed).

### GLM-5: from Vibe Coding to Agentic Engineering (arXiv:2602.15763, 2026) (seed)

- **Takeaway:** The reference model's lineage report: "a new asynchronous reinforcement
  learning infrastructure that drastically improves post-training efficiency by decoupling
  generation from training," "novel asynchronous agent RL algorithms" for long-horizon
  learning, and DSA for cheap long context. Seed-carried recipe details: sequential
  post-training (agentic SFT → Reasoning RL → Agentic RL → General RL, plus on-policy
  cross-stage distillation to prevent cross-stage forgetting); a GRPO-family objective
  where "only model-generated tokens are used for optimization, and the environment
  feedback is ignored in loss computation"; IcePop ratio filter (β=2), KL term removed,
  asymmetric clip (ε_low 0.2 / ε_high 0.28), group size 32 / batch 32, fully on-policy;
  mixed-domain RL stable across domains; an entropy collapse traced to nondeterministic
  top-k between rollout and training engines (fixed by deterministic top-k plus a frozen
  indexer).
- **Applies to us?** High — the only fully published GRPO configuration from the family we
  chase: mask environment tokens (we do), group-relative advantage (we do), no KL,
  asymmetric clipping, token-weighted loss. All copyable optimizer knobs. Caveat: the
  pipeline is SFT-first; nothing here validates RL-only training from a raw base.

### Single-Rollout Asynchronous Optimization for Agentic Reinforcement Learning (SAO) (arXiv:2607.07508, 2026) (seed)

- **Takeaway:** "we replace group-wise sampling with single-rollout sampling, that is,
  using one rollout per prompt," plus value-model training designs and "a strict
  double-side token-level clipping strategy"; "able to train stably for one thousand steps
  and consistently outperform GRPO and its variants" on SWE-Bench Verified, BeyondAIME,
  and IMOAnswerBench. Deployed to train GLM-5.2 (750B-A40B); GLM-5.3 "carries over the RL
  strategies introduced in GLM-5.2, including SAO with compaction." Single-rollout RL is
  also "particularly effective in a simulated online learning setting, where the model
  must adapt to changing evolving environments."
- **Applies to us?** Medium. Their motivation (asynchronous rollouts, compaction) is not
  our setting and we are pinned to GRPO. But the underlying signal matters for our
  zero-variance pain: when long trajectories give sparse, no-variance groups, per-token
  credit beats group-relative normalization. Our partial-credit per-assertion reward is
  the cheap stand-in — worth normalizing advantage at the assertion level. The
  evolving-environments finding supports re-banding the task pool against the current
  policy during staged curriculum.

### GLM-5.1–5.4 release posts (Z.ai web posts, 2026; no arXiv IDs) (seed; 5.3 re-verified 2026-12-24)

- **Takeaway:** GLM-5.3: "Scaling post-training is all we did" — same base as GLM-5.2;
  AutomationBench v1.0.6 26.2 → 48.2, Terminal-Bench 3.0 4.6 → 28.3, DeepSWE v1.1
  46.2 → 66.9, Agents' Last Exam 23.8 → 28.5, all from more environments and more compute.
  Environment recipe: "A useful task environment has to be executable, verifiable, and
  close to real professional work — and we need many of them"; synthesized verifiers must
  pass "oracle, no-op, and unsolved-state checks" to produce "a binary reward reliable
  enough to train on directly"; solver trajectories discover and close reward shortcuts;
  the pipelines "still require a meaningful amount of human-in-the-loop work." GLM-5.2
  post: RL moves "from group-wise optimization to a critic-based PPO formulation that
  learns from individual rollouts"; anti-reward-hacking via monitoring every tool call and
  blocking detected exploits with dummy responses (not trajectory rejection); environment-
  crash failures excluded from training with pad-or-drop for incomplete groups (>half
  valid → repeat valid samples, else drop the group). Also: agents improve monotonically
  with interaction turns; GLM-5.3 scores higher with fewer output tokens (34.5% at ~75K
  vs GLM-5.2's 23.4% at 96K on their in-house code bench); GLM-5.3-Flash (320B-A18B) hits
  48.8 AutomationBench via architecture and pretraining; GLM-5.4 validates loop-
  transformer depth at 1B–750B (10–14% shorter CoT); GLM-5.1 sustains 600+ iterations /
  6,000+ tool calls. Sources: z.ai blog posts glm-5.1, glm-5.2, glm-5.3, glm-5.3-flash,
  glm-5.4.
- **Applies to us?** High — the documented mechanism behind the model we must beat. The
  verifier triad is the concrete upgrade checklist for our synthetic tasks (a no-op check
  catches assertion-handler bugs that inflate reward); block-and-dummy plus pad-or-drop
  address our environment-bug reward noise; the turn-scaling finding warns against any
  shaping that rewards premature exit from the 25-turn budget. Caveat: their published
  48.2 (v1.0.6, their harness, full benchmark) vs our 59.0% single-run (finance-100, our
  locked protocol) differ in harness, effort settings, and domain subset — cite both with
  their caveats.

### GLM-Z1-9B / GLM-4-9B-0414 recipe notes (GLM-4 repository README, 2025; no arXiv ID) (seed)

- **Takeaway:** "We employed all the aforementioned techniques [cold start, extended RL,
  pairwise-ranking RL] to train a small model (9B)" — GLM-Z1-9B-0414, "top-ranked among
  all open-source models of the same size," but in math reasoning, not agentic tasks.
  Meanwhile GLM-4-9B-0414 "has not undergone the same agent capability enhancements" as
  its 32B sibling "due to its smaller model capacity," and was optimized for translation.
  Source: github.com/zai-org/GLM-4.
- **Applies to us?** Calibration. An explicit 2025 admission that the GLM agent recipe was
  not viable at 9B, and their only sub-32B RL success still required cold-start SFT.
  Nothing in this lineage validates sub-10B agentic RL; our realistic mechanism remains
  narrow finance-tool specialization with massive synthetic coverage.

### slime: RL framework (THUDM GitHub repository, 2025; no arXiv ID) (seed)

- **Takeaway:** The GLM team's open post-training framework (Megatron on the training
  side, SGLang on the rollout side; environments plug in as data generation, not training-
  loop changes). Seed-carried lessons: TITO (token-in-token-out) — training consumes the
  exact rollout token stream, called "critical for asynchronous RL training" because
  re-tokenization corrupts action/reward alignment; RLVE — 400 procedurally generated
  verifiable environments whose difficulty distribution adapts to the current policy;
  Dressage — segment-aware training for long-horizon tool traces; APRIL — active partial
  rollouts for long-tail generation. Supports Qwen3.5 and LoRA training. GLM-5.3 reports
  training–rollout logprob differences controlled at the 1e-7 level (>99.99% reduction vs
  previous setups). Source: github.com/THUDM/slime.
- **Applies to us?** High (mechanics). TITO is the failure mode our tool-call parser
  fragility guards — any train/serve tokenization mismatch silently corrupts advantages;
  the 1e-7 logprob-consistency figure is the bar to audit our own train/serve pair
  against. RLVE's adaptive difficulty is the systematized version of re-banding our task
  pool against the current policy rather than a frozen solver.

### Nemotron 3: Efficient and Open Intelligence (arXiv:2512.20856, 2025)

- **Takeaway:** Family white paper (Nano / Super / Ultra), MoE hybrid Mamba-Transformer,
  contexts up to 1M tokens: "All Nemotron 3 models are post-trained using multi-environment
  reinforcement learning enabling reasoning, multi-step tool use, and support granular
  reasoning budget control." NVFP4 and LatentMoE on Super/Ultra, MTP layers; "We will
  openly release the model weights, pre- and post-training software, recipes, and all data
  for which we hold redistribution rights."
- **Applies to us?** Medium-high. "Multi-environment RL" as the family-wide post-training
  principle is the same bet as ours — many diverse executable environments with verifiable
  rewards — and the promised open recipes and data are a mineable resource for
  environment-construction details. Granular reasoning-budget control parallels Qwen3's
  thinking budget: keep train/eval effort settings consistent.

### Nemotron 3 Nano (arXiv:2512.20848, 2025)

- **Takeaway:** 30B-A3B: "pretrained on 25 trillion text tokens, including more than 3
  trillion new unique tokens over Nemotron 2, followed by supervised fine tuning and
  large-scale RL on diverse environments." Up to 3.3x higher inference throughput than
  similarly-sized open models (GPT-OSS-20B, Qwen3-30B-A3B-Thinking-2507) at better
  accuracy; base and post-trained checkpoints released openly.
- **Applies to us?** Medium. The lineage's smallest RL-scaled model is still 30B-A3B and
  still SFT-first — another calibration point that no lineage has pushed RL-heavy agentic
  post-training below ~30B active. Its "large-scale RL on diverse environments" at the
  cheapest tier is the closest published analogue to a small-budget recipe; worth a
  full-text read in the next pass.

### Nemotron 3 Ultra (arXiv:2606.15007, 2026)

- **Takeaway:** 550B total / 55B active: pre-trained on 20T tokens, 1M-token context,
  "post-trained using Supervised Fine Tuning (SFT), Reinforcement Learning (RL), and
  Multi-teacher On-Policy Distillation (MOPD)"; key technologies include "multi-environment
  RLVR, MOPD, and reasoning budget control." Positioned for "long-running autonomous
  agentic tasks"; up to ~6x inference throughput at on-par accuracy; base, post-trained,
  and quantized checkpoints plus "the training data and recipe" open-sourced.
- **Applies to us?** Medium. MOPD is distillation — off-limits for us — but it is the
  second lineage (after GLM's cross-stage distillation) using on-policy distillation to
  protect general ability during RL, which quantifies what our RL-only constraint risks
  losing. The open training data and recipe release is the actionable artifact.

### Nemotron 3.5 Super and Lightning (arXiv:2610.38095, 2026)

- **Takeaway:** Super 120B-A12B (multimodal), Lightning 30B-A3B (text): "a comprehensive
  post-training pipeline spanning supervised fine-tuning and reinforcement learning (RLVR
  and RLHF), complemented in Super by specialized teacher training and multi-teacher
  on-policy distillation (MOPD)." Super adds "agentic software-engineering mid-training,"
  which "strengthens software-engineering capabilities and robustness across agent
  harnesses"; test-time scaling is explored "through parallel agent execution and
  self-verification." Super reaches "51.78% on SWE-bench Pro, surpassing Nemotron 3 Ultra
  despite using approximately 4.6x fewer active parameters."
- **Applies to us?** Medium-high. Two directly relevant signals: (a) "robustness across
  agent harnesses" as a trained, mid-training-level property — our locked eval contract
  makes train/eval harness consistency first-order; (b) test-time self-verification (not
  parallel execution — our eval is a single 25-turn trajectory) is a trainable behavior
  worth shaping reward toward. The pipeline itself (SFT + RLHF + distillation) is
  off-limits.

### What RL on Expert-Built Tasks Teaches Nemotron 3.5 Super (arXiv:2611.22161, 2026)

- **Takeaway:** Post-trains Nemotron 3.5 Super (120B total, 12B active) with RL "on five
  expert-built task datasets, one at a time: real-world software engineering, complex
  constraints, long-horizon tool use, professional chart understanding and enterprise
  document reasoning." "Each run trains a fresh rank-32 LoRA adapter with CISPO... with no
  supervised stage," and each adapter is compared with the base "on the same tasks,
  harness and settings." Gains include "AutomationBench from 14.8% to 27.5%" (attributed
  to the long-horizon tool-use run by the abstract's ordering — attribution is not
  explicit) and "the document adapter, trained without API tools, also gains +8.0 points
  on AutomationBench." Behavioral shifts: "the tool-use adapter finds the data and the
  rules before acting... the constraints adapter carries earlier turns into its answers...
  the document adapter reads AutomationBench's spreadsheets."
- **Applies to us?** Highest. The only clean public precedent for our core bet: a fresh
  LoRA adapter, no supervised stage, RL-only, moving an agentic benchmark by double
  digits — including AutomationBench itself. The taught behaviors are our pain points
  verbatim: find-the-data-and-rules-before-acting (carrier tasks), carrying earlier turns
  into answers (restraint vs completion), careful spreadsheet-state reading
  (epoch-timestamp decoding). Caveats: the base is 12B-active and already heavily
  post-trained (not a raw 4B); rank 32 vs our 16; tasks are expert-built, not
  model-authored; one adapter per task family (we train one adapter on one domain —
  similar concentration, and their per-family split is an ablation candidate).

## Synthesis for the project

- **Fully-RL at small scale has exactly one public precedent — encouraging, not
  decisive.** Every lineage cold-starts with SFT before RL (GLM: agentic SFT → RL; Nemotron:
  "supervised fine tuning and reinforcement learning," verbatim in both the Nano and Ultra
  abstracts; Qwen3: small models built by strong-to-weak distillation from the flagship,
  with ablations that reportedly rank distillation above direct RL at small scale —
  snippet-verified only). The Nemotron LoRA paper is the exception: rank-32 LoRA, no
  supervised stage, RL-only, +12.7 on AutomationBench — but starting from a 120B-A12B
  model that had already absorbed SFT, RL, and distillation. A fully-RL 4B remains beyond
  every lineage's published envelope; narrow finance-tool specialization stays our only
  published-mechanism route.
- **The field's answer to our open problems is more and better environments, not new
  algorithms.** GLM-5.3's entire gain (AutomationBench 26.2 → 48.2) came from environment
  scaling on a frozen base; Qwen3-Coder-Next is "large-scale synthesis of verifiable tasks
  paired with executable environments"; Nemotron's post-training principle is
  "multi-environment RL"; AgentWorld shows simulated environments beating
  real-environment training; and at our exact scale (Qwen3-4B, minimal GRPO) a ~14K-example
  data recipe transfers +4.8 GAIA / +7.0 BrowseComp. Our pain points decompose as data
  problems: carrier tasks ≈ the retrieval and multi-evidence-synthesis task families;
  zero-variance groups ≈ difficulty-band misses.
- **Reward-design consensus: outcome rewards made trustworthy by verifier hygiene, plus a
  hard format gate.** GLM-5.3's oracle / no-op / unsolved-state triad; GLM-4.5's
  halt-and-zero on malformed tool calls; GLM's rule that when hacking appears you harden
  the environment or verifier, not the reward model. Our partial credit can keep its
  per-assertion shaping, but every synthetic task should pass a no-op check and keep a
  hard format gate.
- **Entropy and search collapse are managed with banding, temperature, and determinism —
  not new objectives.** GLM-4.5: drop zero-variance prompts and raise rollout temperature
  at plateau (bounded by ≤1% validation cost); GLM-5: entropy collapse traced to
  nondeterministic engine top-k; slime: train/rollout logprob consistency at the 1e-7
  level. For our entropy decay (0.46 → 0.31) and channel-breadth collapse (3.19 → 1.56):
  re-band against the current policy, consider a temperature schedule, and audit
  train/serve determinism before blaming the algorithm.
- **The behaviors we are missing are RL-teachable and now named in print.** "Finds the
  data and the rules before acting" and "carries earlier turns into its answers"
  (Nemotron adapters) are exactly the carrier-task and restraint skills; "reads
  AutomationBench's spreadsheets" is the careful-state-reading skill behind epoch-timestamp
  decoding. GLM-4.5's monotonic interaction-turn scaling says shape rollouts to use the
  25-turn budget productively (explore, verify, self-correct) rather than exit early.
- **Eval methodology: frontier teams average multiple runs; our paired nine-block is
  sound.** GLM reports pass@1 averaged over 3 independent runs (Toolathlon) and avg@3
  (Terminal-Bench 3.0); the Nemotron LoRA paper's paired same-harness adapter-vs-base
  comparison matches our paired-block logic. Keep treating single n=100 runs as ±5-10-pt
  noise.

## Open questions / gaps

- **No public Qwen3.5 text-model technical report exists yet.** Only Qwen3.5-Omni
  (arXiv:2604.15804) — audio-visual, with a third "Interaction-Aligned RL" stage for
  interaction quality. Our base model's own recipe is undocumented; watch for it — it
  would be the highest-value single ingestion for this project.
- Nemotron 3 Super (arXiv:2604.12374) is not yet ingested; NVIDIA's open recipe and data
  releases (Nemotron 3 Ultra, 3.5 Super/Lightning) deserve a full-text read for
  multi-environment RLVR construction details.
- CISPO — the optimizer in the Nemotron LoRA paper, from the MiniMax lineage — is not yet
  ingested. It sits in the same token-ratio-filter family as GLM's IcePop; a comparison
  against our GRPO optimizer settings (clip, ratio filtering) is pending.
- Other AutomationBench-scoring lineages are unexplored: Kimi K3 (46.7) and
  DeepSeek-V4Pro-0813 (43.2) in GLM-5.3's comparison table. Neither lineage's RL recipe
  is covered here.
- One-adapter-per-task-family (Nemotron) vs our single adapter: an ablation candidate —
  would a tool-use-focused adapter phase before a combined phase help at our scale?
- GLM's block-and-dummy anti-hacking guard and pad-or-drop group rule are untested
  against our partial-credit reward; our known verifier edge cases make this a concrete
  robustness experiment.
- AgentWorld-style dynamic state simulation for finance tools (rules living in message
  state) as a next-generation dataset-gen direction — needs a cost/benefit read of the
  full paper, including its hybrid rubric-and-rule reward framework.
- Qwen3's strong-to-weak distillation ablation (Table 21, per snippets) should be read in
  full text to quantify the RL-only gap we are accepting at 4B.
- Partial credit vs binary reward remains an open fork: GLM calls binary rewards
  "reliable enough to train on directly" only after oracle/no-op/unsolved-state checks;
  no one publishes a partial-credit-vs-binary ablation in an agentic setting — we may
  have to run it ourselves.
