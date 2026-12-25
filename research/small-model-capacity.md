---
topic: Small-model capacity under RL: what 3B-7B models can and cannot learn
last_ingested: 2026-12-24
seed: none — built from scratch in this pass
---

# Small-model capacity under RL: what 3B-7B models can and cannot learn

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion benchmark (per-task named tools, 25-turn budget). Best 42.7% pass (two-run nine-block) vs GLM-5.3 reference 59.0% single-run / 56.9% nine-block. Fully-RL constraint: no SFT, no distillation, no preference tuning — stronger models only author/validate/filter tasks. Pain points every paper is judged against: 42/100 never-pass "carrier" tasks (deciding rule lives in a message the request only alludes to), restraint-vs-completion trade-off, epoch-timestamp decoding, deterministic single-check failures giving zero GRPO variance, search-breadth collapse (channels tried 3.19 → 1.56), entropy decay (0.46 → 0.31), eval noise (single runs ±5-10 pts; paired nine-blocks for decisions).

First pass (2026-12-24): 15 papers. Every entry verified against the arXiv abstract page or the official arXiv API the same day; all numbers below are quoted from those abstracts, not memory. Unverified details are flagged inline.

Evening architectures pass (2026-12-24): +4 papers (one promoted from the cut list in the
gaps below), same verification rule.

## Papers

### Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? (arXiv:2504.13837, 2025)

- **Takeaway:** Across model families, RL algorithms, and math/coding/vision benchmarks, "the current training setup does not elicit fundamentally new reasoning patterns": RLVR-trained models win at small k, but "the base models achieve a higher pass@k score when k is large." Six RLVR algorithms "perform similarly and remain far from optimal in leveraging the potential of the base model," while "distillation can introduce new reasoning patterns from a teacher and genuinely expand the model's reasoning capabilities." NeurIPS 2025 oral.
- **Applies to us?** Yes — the load-bearing negative result for our fully-RL bet. If the base 4B puts near-zero probability on carrier-task behavior, verifiable-reward GRPO receives no gradient and cannot install it; our 42/100 never-pass set is plausibly outside the base distribution. It also predicts our search-breadth collapse: RLVR "narrows the model's exploration." Mitigating caveat: the authors themselves flag dense/process rewards, curriculum, and "multi-turn agent-environment interaction" as the directions where their bound may not hold — i.e., our exact setting.

### ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models (arXiv:2505.24864, 2025)

- **Takeaway:** Direct counterpoint to the above: "prolonged RL (ProRL) training can uncover novel reasoning strategies that are inaccessible to base models, even under extensive sampling." Method: "KL divergence control, reference policy resetting, and a diverse suite of tasks." RL-trained models "consistently outperform base models across a wide range of pass@k evaluations, including scenarios where base models fail entirely," and boundary gains "correlate strongly with task competence of base model and training duration."
- **Applies to us?** Yes — the strongest published case that the base-model ceiling is conditional, not fundamental. The conditions are concrete: long training, KL control, periodic reference resets, diverse tasks, and base competence on the task family. Model sizes are not stated in the abstract (flagged — fetch full text before citing scales). Practically: supports leaning harder on prolonged training with reference resets before adding new mechanisms.

### Scaling Up RL: Unlocking Diverse Reasoning in LMs via Prolonged Training (arXiv:2507.12507, 2025)

- **Takeaway:** Same group as ProRL; identifies "controlled KL regularization, clipping ratio, and periodic reference policy resets as critical components for unlocking long-term performance gains" on "a small language model," achieving "+14.7% on math, +13.9% on coding, and +54.8% on logic puzzle tasks."
- **Applies to us?** Yes — a recipe card for the stability half of our problem. Our entropy decay (0.46 → 0.31) and fast-then-plateau reward curves match their motivation; the +54.8% logic-puzzle jump is evidence that diverse, non-math task suites drive outsized RL gains, which supports our staged multi-band curriculum over narrow-band training.

### Reinforcement Learning for Reasoning in Small LLMs: What Works and What Doesn't (arXiv:2503.16219, 2025)

- **Takeaway:** GRPO on a 1.5B model under strict constraints (4×48GB GPUs, 24 hours): "AMC23 accuracy rising from 63% to 80% and AIME24 reaching 46.7%" using "only 7,000 samples and a $42 training cost." But "challenges such as optimization instability and length constraints emerged with prolonged training."
- **Applies to us?** Partially — evidence that small-model GRPO is cheap and effective, but the base is DeepSeek-R1-Distill-Qwen-1.5B (a distilled reasoner, not a raw base) and the domain is math, so the gains partly ride on inherited reasoning behaviors. The transferable warning is the length constraint: prolonged training pushes rollouts toward truncation, which under our 8192-token per-turn cap silently zeroes or biases advantages.

### JustRL: Scaling a 1.5B LLM with a Simple RL Recipe (arXiv:2512.16649, 2025)

- **Takeaway:** Single-stage training with fixed hyperparameters reaches SOTA on two 1.5B reasoning models ("54.9% and 64.3% average accuracy across nine mathematical benchmarks") with "2× less compute," improving monotonically over "4,000+ steps without the collapses or plateaus that typically motivate interventions." Ablations: "adding 'standard tricks' like explicit length penalties and robust verifiers may degrade performance by collapsing exploration."
- **Applies to us?** Yes, as a brake on complexity. Before adding machinery (extra reward shaping, verifier hardening, length penalties) to fight entropy decay or restraint failures, check whether the machinery itself is the cause. Each term in our partial-credit reward is a candidate exploration-collapse source; this paper says instability can vanish under a stable, scaled-up baseline.

### How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use (arXiv:2612.28037, 2026)

- **Takeaway:** Six models "0.8B-1.7B nominal parameters" (including a Qwen3.5-0.8B) each practice 1,200 multi-turn tool-use tasks built on BFCL tools. "Three that could not [already solve a multi-turn task] learned almost nothing from notes or examples, but fine-tuning taught them"; "only fine-tuning taught much, and its gains, up to 56 points on unseen practice-like tasks, shrank sharply on the benchmark." "Fine-tuning on expert answers also taught every model to call tools when none fits," and "models that cannot yet succeed must be shown the answer."
- **Applies to us?** Yes — the sharpest small-scale evidence on our carrier-task problem. Tasks beyond the model's current ability yield to weight updates with answer exposure, not to in-context signals. Under our fully-RL constraint the answer can only arrive through the environment (tool returns) or reward structure — this paper predicts prompting/retrieval alone will not rescue the 42. Its over-calling finding (training on expert completions degrades restraint) is our restraint-vs-completion trade-off in miniature.

### Teacher-Guided Tool Learning for Small Language Models via Bidirectional KL Constraints (arXiv:2610.18459, 2026)

- **Takeaway:** Premise: SLMs' "limited capabilities make it difficult for SLMs to discover effective tool use behaviors through reinforcement learning alone." SeTPO injects "reverse KL derived token-level teacher feedback into policy advantages on low reward trajectories" while "auxiliary forward KL supervision preserves teacher demonstrated behaviors"; it "achieves superior overall performance over supervised fine tuning, reinforcement learning, and distillation baselines" on BFCL v4 and API Bank "across all three student scales" (sizes not stated in the abstract — flagged).
- **Applies to us?** As a caution, not a recipe. This is the published counter-thesis to our fully-RL bet: pure RL under-explores tool-use behavior at small scale. Their remedy (teacher token-level feedback) is exactly what we forbid, so the actionable part is the diagnosis — we should measure whether our GRPO is discovering new tool strategies or only sharpening ones the base already samples (a base-model pass@k probe would distinguish these).

### Small agents should know what their tools do (arXiv:2610.35981, 2026)

- **Takeaway:** Small models "delete without asking, repeat writes, re-read state they already hold, and issue one call per turn where a short program would do." EffectWorld's effect-typed tools plus a replay verifier produce verified training data; LoRA on Qwen3-4B raises "task success from 53% to 99% in distribution, from 52% to 81% on a held-out split with unseen task kinds and distractor tools, and from 74% to 83% on an unseen domain, with about a third of the output tokens"; BFCL multi-turn goes "from 21.9 to 26.6." Pitfall: refusal templates in public tool-use corpora "teach a small model not to call tools, cutting BFCL non-live accuracy from 88.0 to 31.4" (filtering restores 84.8). "Positive examples, not negative ones, carry the learning."
- **Applies to us?** Findings yes, method no — training is on verified traces (SFT-style), which our constraint forbids. Three transferable results: (a) effect-safety and call-efficiency failures are a definable, trainable behavior class our reward could score explicitly; (b) positives carry learning and negative-only suppression adds nothing — matches our zero-variance, all-fail groups being useless; (c) authoring artifacts in training corpora transfer into pathologies — audit our synthetic datasets for template artifacts before blaming the policy.

### When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents (arXiv:2612.11854, 2026)

- **Takeaway:** Controlled null result: "across seven RLVR objective formulations... no formulation improves over its SFT initialization beyond seed noise" when rollouts are single-turn. Telemetry shows why: "on-policy importance ratios degenerate to unity, within-group reward variance collapses early," and "raising rollout entropy extends gradient-alive windows yet moves outcomes by nothing: the bottleneck is information, not exploration." Executing the tool loop during rollout repairs the smallest model: a 2B anchor that "completes only 4.3% of evaluation trajectories" "reaches 58.7% under multi-turn GRPO (p = 4.5e-129, n = 3 seeds)," with grounded finals rising "3.7% to 56.0%"; "48 of 52 points land by step 25." NeurIPS 2026 workshop paper, single author — weight accordingly.
- **Applies to us?** Yes — the most transferable diagnosis in this pass. Our reward already observes full 25-turn trajectories (good), but our deterministic single-check failures recreate their within-group variance collapse exactly: no contrast, no gradient. Their "information, not exploration" reframes our entropy debate — more sampling entropy on zero-information tasks is wasted compute; the fix is reward informativeness (partial credit) or band composition (re-banding), not temperature.

### Knowledge in the Harness, Reliability in the Weights: Teacher-Free Co-Evolution of an LLM Agent (arXiv:2611.15268, 2026)

- **Takeaway:** A 12B customer-service agent on τ²-bench where the model writes candidate policy rules into a skills harness (validated by code checks, counterexample self-review, paired retests, a noise-calibrated gate) and GRPO trains a LoRA on "complete multi-turn, tool-using conversations." After two rounds: "+12.5 pass^1 points in retail and 19.5 in airline, and... 18.4 and 22.0 pass^4 points," exceeding the benchmark's own reference agent by "11.8 and 8.0 pass^1 points and by 22.8 and 16.0 pass^4 points." Key split: "the rules rescue tasks the agent never solved... whereas the trained weights make solved tasks reliable."
- **Applies to us?** Yes, with a scale flag (12B, above our band). The knowledge/reliability split maps directly onto carrier tasks: the deciding rule that "lives in a message the request only alludes to" may be harness/retrieval knowledge that RL cannot internalize, while RL's real job is making the other 58 tasks reliable (pass^k, not pass^1). Their rules enter via inference-time context, not weight supervision — arguably compatible with our fully-RL constraint on the training side; worth an explicit decision on whether a rules layer is in or out of scope.

### What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents? (arXiv:2611.06483, 2026)

- **Takeaway:** Evaluating "across sampling breadth K and interaction depth T via Pass@(K,T)," trajectory-level RL advantages "depend on sufficient turn budgets, diminishing significantly when budgets tighten." Agentic RL "does not uniformly elevate single-step decision quality; rather, its strength concentrates in error recovery and long-horizon resilience." BudgetMix RL varies interaction budgets during training to stay robust across execution settings.
- **Applies to us?** Yes — our nine-block protocol is a Pass@(K,T)-family measurement, and this paper says turn budget is a first-class confound: tightening the 8192-token/turn or 25-turn budgets silently shrinks the achievable trajectory-level advantage, so caps must stay fixed across compared runs. It also predicts where our gains live (recovery/resilience, not first-turn precision) — testable against our traces.

### Rollout Pass-Rate Control: Steering Binary-Reward RL Toward Its Most Informative Regime (arXiv:2605.05112, 2026)

- **Takeaway:** For grouped binary rewards, the learning signal is "strongest near a 50% rollout pass rate under four criteria: reward entropy, group-filtering survival, leave-one-out (RLOO) advantage energy under Group Relative Policy Optimization (GRPO), and success-failure pair count." Prefix Sampling replays self-generated trajectory prefixes to steer skewed groups toward that band, delivering "2.01x and 1.55x end-to-end wall-clock speedups on Qwen3-14B and Qwen3-32B" (14B peak 0.274 → 0.295); "AIME 2025 experiments on 4B and 8B show the same pass-rate-control pattern."
- **Applies to us?** Yes — quantitative footing for our staged re-banding curriculum: bands should target ~50% rollout pass rate, and degenerate groups (0% or 100%) contribute nothing. Prefix replay is a constraint-compatible mechanism for never-pass tasks: restart failed tasks from successful prefixes so continuations see non-zero reward contrast — no SFT, no teacher, pure rollout manipulation. Includes 4B-scale evidence.

### Entropy Pacing Policy Optimization for Multi-Task Agentic Reinforcement Learning (arXiv:2607.07178, 2026)

- **Takeaway:** In multi-task agentic RL, "easier tasks may converge early to low-entropy policies that hinder learning on harder tasks, while harder tasks can, in turn, push easier tasks back toward high-entropy exploration," producing "inter-task entropy crossovers and frequent entropy spikes." EPPO replaces GRPO's fixed clipping threshold with "a task entropy-aware adaptive bound, tightening updates for over-confident tasks while relaxing them for under-explored ones."
- **Applies to us?** Yes — a named mechanism for part of our entropy decay: with staged bands co-training, easy-band convergence may be dragging down hard-band exploration, and our re-banding events may be causing the crossovers they describe. Task-wise adaptive clipping is a small, testable GRPO patch. Model sizes are not stated in the abstract (flagged).

### ECHO: Terminal Agents Learn World Models for Free (arXiv:2605.24517, 2026)

- **Takeaway:** GRPO "updates action tokens with sparse outcome-level rewards while ignoring environment responses already in the rollout." ECHO adds an auxiliary loss training the policy to predict the observation tokens resulting from its own actions, "reus[ing] the same forward pass as GRPO" with no extra rollouts. It "doubles GRPO pass@1 on TerminalBench-2.0: Qwen3-8B improves from 2.70% to 5.17%, and Qwen3-14B from 5.17% to 10.79%," and "from base Qwen3-8B, ECHO matches expert-SFT-then-GRPO performance... without expert demonstrations," recovering "roughly half of the expert-SFT initialization benefit."
- **Applies to us?** Yes — the most constraint-compatible substitute for the SFT initialization we forbid: self-supervised on the model's own rollouts, no distillation, no preference tuning. It teaches exactly what carrier tasks demand — extracting decision rules from environment messages. Scale is 8B/14B (above our band; flagged), but the mechanism is cheap and scale-agnostic (same forward pass).

### Structure Over Scale: Rethinking Adaptation for Reinforcement Learning with Verifiable Rewards (arXiv:2611.27148, 2026)

- **Takeaway:** Under a common cold-start GRPO protocol, "LoRA exhibits rank collapse: performance remains broadly stable at low rank, then fails abruptly as rank increases. On DeepMath-Hard... accuracy drops from 73.1% at r=64 to 4.7% at r=128." DoRA and QuanTA "remain stable over a wider tested optimization region and are competitive with [full fine-tuning] while updating less than 0.6% of the model parameters." Spectral analysis: "collapsed LoRA concentrates its update energy into relatively few effective directions." Proposes a "Model Maturity Hypothesis" tying best adaptation geometry to pre-training. TMLR 10/2026.
- **Applies to us?** Yes — our LoRA r16 sits in the stable regime, so outright rank failure is unlikely, but the spectral finding (update energy concentrating into few directions) is a mechanistic echo of our search-breadth collapse: the adapter geometry itself may be too low-rank to express diverse tool strategies. A cheap r16-vs-DoRA ablation tests whether breadth loss lives in the adapter. Evidence is at 8B bases (flagged).

### Diversity-Preserving RLVR via Information Projection (arXiv:2612.38168, 2026; ICLR 2027) (new, evening)

- **Takeaway:** GRPO "can also over-sharpen model output distributions, suppressing
  alternative correct responses and reducing solution diversity"; βBPO seeks "the policy
  that best preserves the response diversity of the base model at a target expected
  reward" via information projection under β-Bregman divergences, with divergence from
  the base policy as "a proxy for diversity loss." In tabular settings the projection
  flow provably "minimizes the corresponding divergence from the base policy at every
  attained reward level"; on math reasoning βBPO "maintains competitive Pass@1 while
  improving Pass@k at large sampling budgets, and achieves the KL-divergence-accuracy
  Pareto frontier." (On Qwen3-4B the paper reports a Pass@1024 of 61.1% vs 57.3% for the
  runner-up — read from the paper body via PDF text, not the abstract.)
- **Applies to us?** Yes — the breadth-collapse mechanism made principled and
  controllable. Our channels-tried collapse (3.19 → 1.56) is the behavioral shadow of
  exactly the over-sharpening they name, and the fix is an objective-level change
  (constraint-legal: no SFT, no distillation) with our model class (Qwen3-4B) in the
  evidence base. Caveats: math domains; and preserving diversity among *correct*
  responses does not install behavior the base never samples — it protects the pass@k
  tail, which matters for interpreting the never-pass probe, not for conversion itself.

### Nanbeige4.2-3B: Unlocking Agentic Capabilities in a Compact Model (arXiv:2607.22083, 2026) (new, evening)

- **Takeaway:** A "compact general agentic model with 3B non-embedding parameters,"
  pretrained "from scratch on 28T tokens with a Looped Transformer that reuses the layer
  stack to increase capacity without adding parameters." Post-training applies
  "mixed-mode RLHF over Think and Non-Think responses," "length-controlled reasoning RL
  to balance accuracy and reasoning efficiency, and agentic RL with outcome and process
  rewards to stabilize long-horizon training"; it "outperforms larger models, including
  Qwen3.5-9B and Gemma4-12B, across diverse agentic benchmarks."
- **Applies to us?** Yes, as calibration for the capacity question: a 3B model beating
  our base's larger sibling on agentic benchmarks says sub-4B agentic competence is not
  parameter-limited — the gap to 59% is recipe and signal, not size. Two
  constraint-legal knobs to consider: length-controlled reasoning RL and Think/Non-Think
  mixed-mode treatment. The SFT/RLHF components of their stack are banned for us, and
  LoRA is unmentioned (full-parameter post-training).

### Training Small Language Models for Transferable Tool Selection (arXiv:2610.31483, 2026) (new, evening)

- **Takeaway:** Tool selection over >10K-tool corpora: "Tool descriptions cannot all fit
  in context, and relevance-based retrievers only rank tools without knowing which are
  actually needed." A small open model trained via RL does the selection job
  proprietary-LLM-driven retrievers did: "On ToolBench, a Qwen3-8B model post-trained
  with our recipe outperforms Llama-4-Maverick (402B)," and "the trained model transfers
  directly to different retrievers and generalizes to new tool corpora in different
  domains."
- **Applies to us?** Partially. Evidence that RL installs a focused tool-selection
  competence at the top of our band (8B) that beats a 402B generalist — supports the
  bet that selection behavior is trainable at small scale. Their setting is single-shot
  selection over a retrieval corpus, not multi-turn execution; our per-task named tools
  make selection trivial by construction, so the transferable piece is the
  robustness/transfer finding (selection survives retriever and corpus changes),
  adjacent to our schema-rendering pain point.

### Towards Robust Reinforcement Learning for Small-Scale Language Model Agents (arXiv:2607.25091, 2026) (new, evening — promoted from this note's cut list)

- **Takeaway:** PPO on 70M-410M models (Pythia-70M/160M/410M, SmolLM2-135M/360M on
  TinyStories, CNN/DailyMail, Wikitext-103) surfaces "three reproducible failure modes":
  "silent LoRA parameter freezing in standard PEFT/TRL pipelines, numerical overflow in
  importance ratios when using bfloat16, and catastrophic policy collapse due to
  reward-model error." Fixes: "a merge-and-reinitialize adapter technique, float32
  precision during PPO updates, and a three-layer safety mechanism comprising reward
  whitening, importance-ratio guarding, and weight rollback." Proposes a
  capacity-headroom hypothesis: PPO performance at the SLM scale "depends on both a
  fluent supervised model (PPL<20) and a discriminative reward signal, rather than on
  the number of model parameters" (IEEE SMC 2026).
- **Applies to us?** Yes, despite the tiny scale and preference-reward setting.
  (a) *Silent LoRA parameter freezing in standard PEFT/TRL pipelines* is a plumbing
  failure that masquerades as a capacity null — worth a one-off audit that every target
  module (GatedDeltaNet + attention + MLP) actually receives gradients. (b) bfloat16
  importance-ratio overflow is a direct hazard for async GRPO — cheap to check in our
  trainer. (c) The capacity-headroom hypothesis is the small-scale restatement of the
  base-competence gate (ProRL): capacity is set by prior fluency + reward
  informativeness, not parameter count — consistent with our "information, not
  exploration" diagnosis (arXiv:2612.11854).

## Synthesis for the project

- **The 42 never-pass carrier tasks sit on the field's live fault line.** One line (arXiv:2504.13837) says verifiable-reward RL cannot install behaviors the base model never samples; the counter-line (arXiv:2505.24864, 2507.12507) says prolonged, KL-controlled, reset-anchored RL can expand boundaries, gated on base competence and training duration. Small-scale tool-use evidence (arXiv:2612.28037, 2612.11854) lands in between: tasks the model cannot already solve need *information* — answer exposure through fine-tuning in their settings, or informative reward/rollout structure in ours. Decisive cheap experiment: run a base-model pass@k probe on the never-pass tasks. Occasional high-k passes → bet on ProRL-style prolonged training with reference resets. Never passes → the deciding rules must enter through the environment (rules-in-context à la arXiv:2611.15268, prefix-replay exposure à la arXiv:2605.05112, or ECHO-style observation supervision à la arXiv:2605.24517).
- **Entropy decay and breadth collapse are multi-causal, and some causes may be self-inflicted.** Candidate mechanisms from this pass: intrinsic RLVR narrowing (2504.13837), inter-task pace mismatch across our co-training bands (2607.07178), our own reward-shaping tricks suppressing exploration (2512.16649), and adapter-geometry concentration (2611.27148). None is fixed by raising sampling entropy alone — 2612.11854 shows entropy without information moves outcomes by nothing.
- **Zero-variance groups are a solved problem in principle.** The 50% pass-rate informative regime (2605.05112) plus within-group variance collapse (2612.11854) together say: target the band quantitatively in re-banding, drop or resample degenerate groups, and use prefix replay to give impossible tasks a gradient path — all under our no-SFT constraint.
- **Restraint is trained, not default.** Expert-answer training teaches over-calling (2612.28037) and positives, not negatives, carry learning (2610.35981). Concrete implications: score correct restraint/refusal as first-class positive trajectories in our partial-credit reward, and audit the synthetic corpus for authoring artifacts (the refusal-template pitfall moved BFCL non-live accuracy 88.0 → 31.4 → 84.8) before attributing restraint failures to RL.
- **The fully-RL constraint is viable but its role is narrow.** What RL demonstrably does at this scale: sharpen sampling efficiency within the base distribution (2504.13837), make already-solvable tasks reliable (2611.15268's pass^4 gains), and improve error recovery and long-horizon resilience rather than first-turn decisions (2611.06483). Where SFT would inject new knowledge, our constraint-compatible substitutes are observation-prediction auxiliary losses (2605.24517), environment/harness-carried rules (2611.15268), and rollout-structure manipulation (2605.05112).
- **Our eval methodology gets independent support.** Pass@(K,T) (2611.06483) and pass^1/pass^4 splits (2611.15268) validate the nine-block paired protocol; both warn that turn-budget changes are confounds, so per-turn caps must be held fixed across any compared runs.
- **(Evening pass) The boundary debate now has a mechanism on the amplification side and a dial on the sharpening side.** Thinking leakage (ingested in reasoning-models-and-rl.md; arXiv:2610.14270) shows NO-THINK RL gains on Qwen3 can largely be THINK-mode reactivation — a concrete mechanism for "RLVR re-weights, rarely installs." βBPO (arXiv:2612.38168) shows the complementary failure — over-sharpening that erodes pass@k — is a controllable objective property, not a law of GRPO. The base-model pass@k probe stays decisive; its interpretation now has named mechanisms on both sides.
- **(Evening pass) Small-scale RL nulls may be plumbing before they are capacity.** The 70M-500M study (arXiv:2607.25091) documents silent LoRA parameter freezing, bfloat16 importance-ratio overflow, and reward-model-error collapse as reproducible failure modes of standard pipelines — audit all three before reading any of our null results as capacity limits. Its capacity-headroom hypothesis (fluent prior + informative reward, not parameter count) independently restates the base-competence gate from arXiv:2505.24864.

## Open questions / gaps

- **Epoch-timestamp decoding:** nothing found this pass on date/timestamp arithmetic or format-generalization failures in small models. Next pass: targeted queries on temporal reasoning, date arithmetic, and string/format generalization under RL.
- **No direct 3B-7B scale curve for tool-agent RL:** current evidence brackets us (1.5B math RL: 2512.16649; 4B tool SFT: 2610.35981; 8B+ RL: 2605.24517, 2611.27148) but no paper runs identical GRPO across 3B/4B/7B on tool-agent tasks. Worth naming explicitly in any writeup. *(Evening pass: still true — new 3B/4B points landed (Nanbeige4.2-3B; Qwen3.5-4B in arXiv:2611.26172, ingested in reasoning-models-and-rl.md) but the identical-GRPO 3B/4B/7B tool-agent curve remains absent.)*
- **Verified-but-cut candidates for a follow-up pass** (surfaced and abstract-verified today, left out for slot count): frozen-model scaffolding limits on app-style tasks (arXiv:2604.11465); eval-measurement sensitivity and rubric artifacts (arXiv:2612.16742); the reasoning-action dilemma / overthinking (arXiv:2502.08235); SLM GRPO reward design (arXiv:2509.04518); branching/tree-rollout methods aimed at breadth collapse (arXiv:2607.14171, 2605.05262); LoRA-RL failure modes at tiny scale (arXiv:2607.25091); same-base-model alternative training paths (arXiv:2612.10844); SFT/KD/RL hybrids at 0.5B (arXiv:2506.13404). *(Evening pass: 2607.25091 promoted to a full entry above — it is PPO/preference-training plumbing failures, not RLVR; 2502.08235 is already a full entry in reasoning-models-and-rl.md; the rest remain cut.)*
- **Unverified details to chase:** model sizes in ProRL (2505.24864), SeTPO student scales (2610.18459), and EPPO (2607.07178) are not stated in their abstracts — fetch full texts before citing scales.
- **Harness-rules pattern (2611.15268):** does a validated rules-in-context layer complement or violate our fully-RL constraint? Needs an explicit project decision, not just a citation.
- **Prefix replay design (2605.05112):** a spec is missing for our setting — which prefix states to snapshot, how reward is credited to continuations only, and interaction with the 25-turn budget.
- **Evening-pass leftovers (2026-12-24):** RLVR boundary expansion in vision-language models (arXiv:2511.00710) surfaced via search snippet — "extends the spatial reasoning boundary beyond the effective support of the base policy" — abstract not fetched, candidate for the next pass. ProRL (2505.24864), SeTPO (2610.18459), and EPPO (2607.07178) model sizes still unfetched from full texts.
