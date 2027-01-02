---
topic: Small-model capacity under RL: what 3B-7B models can and cannot learn
last_ingested: 2027-01-02
seed: none — built from scratch in this pass
---

# Small-model capacity under RL: what 3B-7B models can and cannot learn

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion benchmark (per-task named tools, 25-turn budget). Best 49.06% pass (two-run nine-block; +9.94 gap to the 59.0% bar) vs GLM-5.3 reference 59.0% single-run / 56.9% nine-block. Fully-RL constraint: no SFT, no distillation, no preference tuning — stronger models only author/validate/filter tasks. Pain points every paper is judged against: 42/100 never-pass "carrier" tasks (deciding rule lives in a message the request only alludes to), restraint-vs-completion trade-off, epoch-timestamp decoding, deterministic single-check failures giving zero GRPO variance, search-breadth collapse (channels tried 3.19 → 1.56), entropy decay (0.46 → 0.31), eval noise (single runs ±5-10 pts; paired nine-blocks for decisions).

First pass (2026-12-24): 15 papers. Every entry verified against the arXiv abstract page or the official arXiv API the same day; all numbers below are quoted from those abstracts, not memory. Unverified details are flagged inline.

Evening architectures pass (2026-12-24): +4 papers (one promoted from the cut list in the
gaps below), same verification rule.

Morning architectures pass (2026-12-25): +3 papers (one promoted from the evening-pass
leftover below), plus ProRL's model-size flag resolved from the paper body; same
verification rule.

Midday architectures pass (2026-12-25): +3 papers (one fresh same-recipe multi-scale
sweep, one multi-model temporal-RL grid, one temporal-reward paper), same verification
rule; one paper verified from full HTML where the abstract lacked the detail (flagged).

Evening architectures pass (2026-12-25): +1 paper (the temporal-transfer diagnosis,
now a full entry here — agentic-rl-methods.md keeps its compact registration), same
verification rule; two adjacent 4B/time reports registered one-line in the gaps below.

Morning architectures pass (2026-12-26): +2 papers (a controlled GRPO null with a
positive-control design and headroom gate at 4B-8B; a harness-as-capacity-substitute
study at 0.8-4B), same verification rule; one multi-seed RLVR evaluation paper
verified and left as a one-liner in the gaps below — its load-bearing erosion
finding is already registered via the pass@k-inversion entry in
curriculum-and-staged-rl.md.

Midday architectures pass (2026-12-26): +2 papers (a budget-distribution RLVR
objective that reverses GRPO's pass@k-coverage erosion at Qwen3-4B; a
date-artifact tokenization benchmark that gives the epoch-timestamp gap its
first mechanism candidate), same verification rule; two out-of-scope leads
left as one-liners in the gaps below.

Night architectures pass (2026-12-26): null for new entries — the pass's searches
were spent on the #E084 adapter-averaging axis (four new entries in
lora-peft-for-rl.md); one stale leftover corrected in the gaps below (Datum's
primary source located and registered in glm-qwen-recipes.md), and the standing
opens re-dated.

Early-morning architectures pass (2026-12-27): +3 papers (a token-level mechanism
for the RL-as-selection line; a same-base Qwen3.5-4B tool-agent RLVR proof of
concept; a small-models-as-explorers pass@k claim with a flagged off-policy
method), same verification rule; the epoch-timestamp and scale-curve searches
re-ran null (gaps below).

Midday architectures pass (2026-12-27): null for new entries — the
epoch-timestamp and 3B-8B scale-curve re-searches came up empty again (dated
nulls in the gaps below); the pass's yield landed on the PEFT/update-geometry
and GDN-serving-precision axes (four new entries in lora-peft-for-rl.md).

Evening architectures pass (2026-12-27): null for new entries again — the
epoch-timestamp and 3B-8B scale-curve re-searches stayed empty (dated nulls in
the gaps below); the pass's yield landed on the thinking-budget cluster (three
new entries in reasoning-models-and-rl.md), and the hybrid-linear-attention
sweep's adjacent finds went to lora-peft-for-rl.md as one-liners.

Morning architectures pass (2026-12-28): null for new entries — the
epoch-timestamp and 3B-8B scale-curve re-searches came up empty again (dated
nulls in the gaps below); the pass's yield landed on the LoRA/PEFT axis (two
new entries in lora-peft-for-rl.md), and one adjacent boundary-debate lead is
registered as a one-liner in the gaps below.

Midday architectures pass (2026-12-28): null for new entries again — the
epoch-timestamp and 3B-8B scale-curve re-searches stayed empty (dated nulls in
the gaps below); the pass's yield landed on the orthogonal-subspace and
averaging axes (seven new entries plus a loop-answer section in
lora-peft-for-rl.md), and one same-band geometric-expansion lead is
registered as a one-liner in the gaps below (its mechanism detail lives in
the lora note's loop answer).

Evening architectures pass (2026-12-28): null for new entries again — the
epoch-timestamp and 3B-8B scale-curve re-searches stayed empty (dated nulls in
the gaps below); the orthogonal-subspace, LoRA × GRPO, linear-attention ×
RLVR, and tool-agent × GRPO sweeps returned only registered,
cross-registered, or off-lens entries.

Early-morning architectures pass (2026-12-29): null for new entries here —
the epoch-timestamp and 3B-8B scale-curve re-searches stayed empty again
(dated nulls in the gaps below); the pass's one registerable find is
GDN-cluster territory (fact-survival half-life arithmetic, arXiv:2612.43991,
full entry in lora-peft-for-rl.md), and the routed Clover lead
(arXiv:2611.24636) was evaluated there and judged out (leftovers in that
note).

Midday architectures pass (2026-12-29): +1 paper (the routed two-axis
post-trainability state space — the base-model pass@k probe's missing second
axis, routed from the 2026-12-29 midday methodology pass), same verification
rule; the epoch-timestamp and 3B-8B scale-curve re-searches ran null again
(dated one-liners in the gaps below).

Evening architectures pass (2026-12-29): null for new entries — the LoRA ×
GRPO, Gated DeltaNet, and temporal-reasoning sweeps re-ran empty on the
capacity axes (dated one-liners in the gaps below); the pass's yield landed on
the thinking-budget cluster (two new entries and a one-liner in
reasoning-models-and-rl.md).

Early-morning architectures pass (2026-12-30): null for new entries — the
epoch-timestamp and 3B-8B scale-curve re-searches were not re-run (the
2026-12-29 evening nulls stand, dated one-liners in the gaps below); the
pass's searches went to the #E095-relevant orthogonal-subspace /
k-truncation axis and the Gated DeltaNet and thinking-token axes, whose
yield landed in lora-peft-for-rl.md (one-liners) and
reasoning-models-and-rl.md (a dated null). One boundary-debate lead
(parameter-space-noise exploration) is registered as a one-liner in the
gaps below.

Midday architectures pass (2026-12-30): null for new entries — the web-search
backend rate-limited, so three arXiv-API sweeps carried the pass (LoRA × GRPO
and thinking tokens × RL, newest-first; the "Gated DeltaNet" phrase); the
epoch-timestamp and 3B-8B scale-curve axes were not re-run (the 2026-12-29
evening nulls stand, re-dated one-liners in the gaps below). Sweep yield: one
update-locality one-liner in lora-peft-for-rl.md, two routed/judged-out
one-liners plus a dated null in reasoning-models-and-rl.md; nothing
capacity-relevant surfaced here.

Evening architectures pass (2026-12-30): +1 one-liner (the provable-benefits
autocurriculum theory paper, surfaced by the thinking-token sweep — the boundary
debate's burn-in side, with its allocation machinery flagged for the curriculum
pass), same verification rule; the epoch-timestamp and 3B-8B scale-curve axes
were not re-run as dedicated queries (the 2026-12-29 evening nulls stand,
re-dated one-liners in the gaps below), and the LoRA × GRPO and
linear-attention × GRPO sweeps' yield landed in lora-peft-for-rl.md (one
ES-cluster one-liner).

Early-morning architectures pass (2026-12-31): null for new entries — the
web-search backend rate-limited, so four arXiv-API sweeps carried the pass
(LoRA × GRPO and the "Gated DeltaNet" phrase, newest-first; thinking tokens
× RL; timestamp/temporal-reasoning × GRPO); every hit is registered,
cross-registered, or off-lens (the two fresh GDN-phrase postings are a GGUF
speculative-decoding engine and a multimodal decision-modeling architecture
report), nothing capacity-relevant surfaced, and the standing opens re-date
below.

Midday architectures pass (2026-12-31): null for new entries — the
web-search backend rate-limited (429), so four arXiv-API sweeps carried
the pass (the #E095-relevant exact-phrase "orthogonal subspace" ×
RL/GRPO re-check; LoRA × GRPO and the "Gated DeltaNet" phrase,
newest-first; thinking tokens × RL): every hit is registered,
cross-registered, or off-lens — the orthogonal-subspace sweep's one
fresh posting is a cs.DB text-to-GQL application report whose
"Orthogonal Subspace Merging" is SVD merging of its own fine-tunes
(arXiv:2611.39540), and the LoRA × GRPO sweep's small-band hits are
already-dispositioned entries — so nothing capacity-relevant surfaced,
and the standing opens re-date below.

Evening architectures pass (2026-12-31): null for new entries — the pass's
sweeps (web-search orthogonal/LoRA/GDN queries; the arXiv API LoRA × GRPO
newest-first list; the arXiv search UI "Gated DeltaNet" phrase and thinking
tokens × RL) surfaced no capacity-relevant content: the LoRA × GRPO hits are
registered, cross-registered, or off-lens, the orthogonal-axis find (GOPO,
arXiv:2602.21269 — group policy optimization as orthogonal projection in
Hilbert function space) is an objective-family theory paper registered in
lora-peft-for-rl.md's loop-question re-search, and the one GDN-cluster
addition (Physics of Language Models Part 4.2, arXiv:2611.24963 —
pretraining-scale short-context retrieval limits of GDN-class linear models)
is registered as a one-liner in lora-peft-for-rl.md; the epoch-timestamp and
3B-8B scale-curve axes were not re-run as dedicated queries (the 2026-12-31
midday nulls stand, re-dated one-liners in the gaps below).

Early-morning architectures pass (2027-01-01): null for new entries — the
pass's searches went to the routed read-channel lead (Encoding Is Not
Control, arXiv:2612.50760, registered as a full entry in
lora-peft-for-rl.md) and the LoRA × GRPO, "Gated DeltaNet"-phrase,
thinking-tokens × RL, and #E095-relevant orthogonal-subspace axes, whose
hits are all registered, cross-registered, or off-lens; the epoch-timestamp
and 3B-8B scale-curve axes were not re-run as dedicated queries (the
2026-12-29 evening and 2026-12-31 evening nulls stand, re-dated one-liners
in the gaps below).

Midday architectures pass (2027-01-01): null for new entries — the pass's
searches went to the routed initAA lead and the #E095-relevant
fresh-adapter-vs-resume form round (two full entries and a one-liner in
lora-peft-for-rl.md), plus the LoRA × GRPO and "Gated DeltaNet" standing
sweeps (dated nulls there); the epoch-timestamp and 3B-8B scale-curve axes
were not re-run as dedicated queries (the 2026-12-29 evening and
2026-12-31 evening nulls stand, re-dated one-liners in the gaps below).

Evening architectures pass (2027-01-01): null for new entries — the pass's
searches went to the LoRA × GRPO, "Gated DeltaNet"-phrase, and
thinking-tokens × GRPO axes (a web-search round plus three arXiv sweeps,
with the LoRA × GRPO window run 50 deep into an August-October stratum no
prior newest-30 cut reached); every hit is registered, cross-registered,
off-lens, or carried in kind by a registered cluster (dispositions in
lora-peft-for-rl.md's evening leftovers), and the exposed stratum's
small-model hits are all registered or cross-registered (Structure Over
Scale, the GRPO-vs-RFT comparison, GRPO Training Dynamics, MinRSI). The
epoch-timestamp and 3B-8B scale-curve axes were not re-run as dedicated
queries (the standing nulls re-date below).

Early-morning architectures pass (2027-01-02): null for new entries — the
pass's three searches (the arXiv-API "Gated DeltaNet"-phrase and LoRA ×
GRPO newest-first sweeps, plus a web round on small-model GRPO scale
sweeps, thinking tokens × multi-turn RL, and LoRA rank × GRPO) returned
only registered, cross-registered, or off-lens items, with no new postings
since the 2027-01-01 evening sweeps; the epoch-timestamp and 3B-8B
scale-curve axes were not re-run as dedicated queries (the standing nulls
re-date below).

## Papers

### Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? (arXiv:2504.13837, 2025)

- **Takeaway:** Across model families, RL algorithms, and math/coding/vision benchmarks, "the current training setup does not elicit fundamentally new reasoning patterns": RLVR-trained models win at small k, but "the base models achieve a higher pass@k score when k is large." Six RLVR algorithms "perform similarly and remain far from optimal in leveraging the potential of the base model," while "distillation can introduce new reasoning patterns from a teacher and genuinely expand the model's reasoning capabilities." NeurIPS 2025 oral.
- **Applies to us?** Yes — the load-bearing negative result for our fully-RL bet. If the base 4B puts near-zero probability on carrier-task behavior, verifiable-reward GRPO receives no gradient and cannot install it; our 42/100 never-pass set is plausibly outside the base distribution. It also predicts our search-breadth collapse: RLVR "narrows the model's exploration." Mitigating caveat: the authors themselves flag dense/process rewards, curriculum, and "multi-turn agent-environment interaction" as the directions where their bound may not hold — i.e., our exact setting.

### ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models (arXiv:2505.24864, 2025)

- **Takeaway:** Direct counterpoint to the above: "prolonged RL (ProRL) training can uncover novel reasoning strategies that are inaccessible to base models, even under extensive sampling." Method: "KL divergence control, reference policy resetting, and a diverse suite of tasks." RL-trained models "consistently outperform base models across a wide range of pass@k evaluations, including scenarios where base models fail entirely," and boundary gains "correlate strongly with task competence of base model and training duration."
- **Applies to us?** Yes — the strongest published case that the base-model ceiling is conditional, not fundamental. The conditions are concrete: long training, KL control, periodic reference resets, diverse tasks, and base competence on the task family. Model sizes are not stated in the abstract — resolved 2026-12-25 from the paper body: the trained model is Nemotron-Research-Reasoning-Qwen-1.5B (full-parameter from DeepSeek-R1-Distill-Qwen-1.5B; lr 2e-6; 136K problems; ~16k GPU-hours; the authors flag 1.5B-only as their scalability limitation). The body also sharpens the boundary claim: "we identify many tasks where the base model fails to produce any correct solutions regardless of the amount of sampling, while our RL-trained model achieves 100% pass rates," and gains anti-correlate with base pass@128 ("the weaker the start, the stronger the gain"). Practically: supports leaning harder on prolonged training with reference resets before adding new mechanisms.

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

### CacheRL: Multi-Turn Tool-Calling Agents via Cached Rollouts and Hybrid Reward (arXiv:2606.14179, 2026) (new, morning)

- **Takeaway:** A system for training "small agent foundation models" that "achieves 92
  percent process accuracy on multi-step tool-calling tasks, approaching GPT-5's 94
  percent while requiring 100 times less compute," on Qwen3-4B-Thinking (validation
  reward 0.43 → 0.78 via iterative SFT then GRPO). Three components: a "hybrid thinking
  trajectory pipeline" augmenting trajectories with LLM-generated reasoning traces
  ("teach[ing] models not only what tools to call but also why"), a three-tier fuzzy
  cache replacing live tool execution, and "cache-tier-aware reward" that "dynamically
  adjusts answer-quality weights to avoid penalizing models for cache-induced
  limitations." Headline ablation: "reinforcement learning improves training stability
  but yields limited gains beyond strong supervised fine-tuning, suggesting that data
  quality and reward design play a more important role than complex optimization
  methods in building practical small agent models" (removing knowledge transfer −41%;
  cache-aware rewards +17%).
- **Applies to us?** Partially — banned pipeline (SFT-heavy, teacher traces), but three
  transfers at our exact scale and domain (4B, multi-step tool calling): (a) the
  sharpest same-scale caution for the fully-RL bet — RL's marginal contribution beyond
  strong SFT was limited, consistent with the amplification line, though their
  RL-only arm is never isolated (the SFT-pipeline-vs-RL boundary question routes to
  distillation-and-warm-start.md); (b) cache-tier-aware reward is
  environment-fault-tolerant scoring — don't charge the policy for verifier/environment
  noise, the reward-side mirror of our assertion audits; (c) the "why" traces are what
  ECHO-style observation supervision would have to produce without a teacher.

### Does RLVR Extend Reasoning Boundaries? Investigating Capability Expansion in Vision-Language Models (Ariadne) (arXiv:2511.00710, 2025; v4 2026) (new, morning — promoted from the evening-pass leftover)

- **Takeaway:** A controlled framework of synthetic maze navigation where "the reasoning
  difficulty is precisely regulated by path length and the number of turns." Applying
  RLVR "extends the spatial reasoning boundary, achieving success on problems where the
  base policy VLM consistently attains 0% accuracy despite increasing pass@k sampling
  budgets, indicating that the optimized policy successfully navigates search spaces
  that were effectively unreachable by the base distribution." Trained only on synthetic
  mazes, the model improves zero-shot on two real-world navigation benchmarks,
  "suggest[ing] genuine spatial reasoning capability expansion rather than mere sampling
  efficiency."
- **Applies to us?** Yes — with ProRL's body claim (above), this is the second
  published q≈0 → conversion family, and the cleaner of the two: the base scores 0% at
  *any* pass@k, difficulty is a controlled dial, and no hints or scaffolds are involved
  — pure RLVR. It directly counters the blanket reading of the pass@k-bound line for
  our 42 never-pass tasks. Caveats that keep it from settling our question: VLM spatial
  navigation (exploitable geometric structure finance tool flows lack), parameter count
  unstated in the abstract (flagged), single-continuation full-parameter post-training
  details not given.

### In Search of Lost Time: Temporal Competence in Large Language Models (arXiv:2611.10536, 2026) (new, morning)

- **Takeaway:** LLMs "only ever encounter time secondhand — in descriptions rather than
  experience." Across four evaluations: models "know the rules of time, which can be
  read, but struggle to predict durations, which must be lived" — 92.0-97.5% on
  theorem-derived temporal questions, while underestimating their own completion times
  "by up to 99.5%" and failing to identify which tasks will take longer; duration
  judgments shift with wording, "magnifying similar human biases by up to 1.3×"; and in
  action settings "some LLMs disregard time costs completely when answering user
  queries, ignoring a 1,200-fold increase in wait time entirely."
- **Applies to us?** Partially — the read-vs-live split matches our DATE-rung ladder
  (written dates 79-84% vs epoch-timestamp rows 3-8%): knowing time rules and computing
  over them are different competences, and wording-sensitivity of duration judgments is
  a surface-binding cousin of our paraphrase fragility. No RL, no small models, no
  epoch-timestamp decoding — the direct gap stands — but it supplies the diagnostic
  frame for the audit: separate rule knowledge from temporal computation before calling
  the 3-8% rows a capacity wall.

### Generalization of RLVR Using Causal Reasoning as a Testbed (arXiv:2512.20760, 2025; v2 2026) (new, midday)

- **Takeaway:** Empirical study of RLVR generalization on probabilistic inference over
  causal graphical models, with two difficulty axes (query level — "associational,
  interventional, or counterfactual" — and relevant-subgraph size): "We vary both the
  model scale (3B-32B) and the query level included in training" on Qwen-2.5-Instruct,
  RLVR vs SFT. Findings: "RLVR yields stronger within-level and across-level
  generalization than SFT, but only for specific combinations of model size and training
  query level," because "RLVR's effectiveness depends on the model's initial reasoning
  competence" — with sufficient initial competence, RLVR "improves an LLM's
  marginalization strategy and reduces errors in intermediate probability calculations,
  producing substantial accuracy gains, particularly on more complex queries."
- **Applies to us?** Yes — two loads. (a) The cleanest same-recipe scale sweep yet
  (identical RLVR recipe across 3B-32B): the RLVR-vs-SFT comparison is conditional on
  model size and initial competence, which replicates the base-competence gate (ProRL,
  2505.24864) and the capacity-headroom hypothesis (2607.25091) as *scale* results in a
  third domain. (b) "Reduces errors in intermediate probability calculations" is direct
  evidence that RLVR can sharpen a *calculation subskill* when base competence suffices
  — the gate our epoch-timestamp rows (3-8%) must be tested against: is the failure
  missing competence (RL cannot help) or sloppy execution (RL can, given competence)?
  Caveats: single-turn causal-graph QA, Qwen2.5 (a pre-Qwen3 base), and the abstract
  does not state the RL algorithm or parameterization (flagged).

### What Do Verifiable Rewards Teach Video-Language Models About Time? A Controlled Multi-Model Study (arXiv:2610.03792, 2026; WACV 2027) (new, midday)

- **Takeaway:** Controlled GRPO study of temporal structure: "We fine-tune four open
  models" (Qwen3-VL-8B/4B, Qwen2.5-VL-7B, Gemma-3-12B — model list from the paper's
  HTML, not the abstract; flagged) "under three data recipes" on causal-temporal video
  QA. "The 8B ordered gain is 4.8 points (95% video-bootstrap CI [-5.6, 15.1]), while
  blind accuracy increases 10.5 points ([0.9, 20.6]). The 4B model gains an accuracy
  advantage for ordered over shuffled frames." Transfer: "the 8B synthetic-only
  checkpoint loses 26.7 and 25.2 points" on real-video sets. In a scene-disjoint
  single-gold Qwen3-VL-8B control, "SFT and GRPO each complete 1,200 updates at three
  fixed seeds. GRPO minus SFT is -3.89 points in ordered accuracy (nominal 97.5%
  video-bootstrap CI [-7.36, -0.45])."
- **Applies to us?** Partially, with a domain flag (VLM video time, not date
  arithmetic). (a) The nearest thing to an identical-GRPO curve across our band
  (4B/7B/8B/12B, same recipes, fixed seeds, CIs) — and the readout tempers capacity
  expectations: ordered-temporal gains sit within noise at 8B, and GRPO loses to SFT by
  ~4 points in the scene-disjoint control, the CacheRL caution recurring at multi-scale.
  (b) For epoch-timestamp decoding: RLVR does teach *some* temporal structure (4B
  ordered-over-shuffled advantage; blind +10.5), but synthetic-only training does not
  transfer (−26.7/−25.2) — a direct warning for our synthetic-task → real-benchmark
  boundary on any date-reasoning reward we add. The direct gap stands.

### Memory-T1: Reinforcement Learning for Temporal Reasoning in Multi-session Agents (arXiv:2512.20092, 2025) (new, midday)

- **Takeaway:** Long dialogue histories make long-context models "struggle to accurately
  identify temporally pertinent information"; Memory-T1 "learns a time-aware memory
  selection policy using reinforcement learning" — coarse-to-fine pruning into a
  candidate set, then an RL agent selecting evidence sessions, "guided by a multi-level
  reward function optimizing (i) answer accuracy, (ii) evidence grounding, and (iii)
  temporal consistency," where "the temporal consistency reward provides a dense signal
  by evaluating alignment with the query time scope at both the session-level
  (chronological proximity) and the utterance-level (chronological fidelity)." On
  Time-Dialog it "boosts a 7B model to an overall score of 67.0%," beating a 14B
  baseline by 10.2%; ablations attribute 15.0% to the grounding + temporal-consistency
  rewards jointly; robust "up to 128k tokens, where baseline models collapse."
- **Applies to us?** Partially — the nearest new evidence for the temporal gap, but it
  trains *selection*, not arithmetic. The transferable piece is the reward shape: a
  dense temporal-consistency term (chronological proximity + fidelity to the query's
  time scope) is a published, trainable reward component at 7B under RL — the template
  for a date-grounding term our partial credit could carry (score answers against the
  query's time scope, not just final state). It does not touch epoch-timestamp
  decoding; the direct gap stays open. Multi-session dialogue, not tool agents.

### Keeping Time vs. Understanding Time: Neither Alone Explains Temporal Reasoning in LLMs (arXiv:2610.29507, 2026) (new, evening)

- **Takeaway:** Tests the assumed decomposition of temporal reasoning into "temporal
  arithmetic (date and time calculations)" and "temporal semantics." Fine-tuning on
  benchmark subsets labelled for each mode "yields predominantly dataset-specific
  gains (+6.8 to +23.1 percentage points), while transfer to a different dataset in
  the same mode ranges from -3.2 to +1.1 percentage points" — "little evidence of
  coherent, transferable temporal abilities." Cognitive-demand-based evaluation:
  "quantitative and logical reasoning, the assumed proxies for temporal arithmetic
  and temporal semantics, are not the primary drivers; knowledge is" — current
  benchmarks "largely reward models for remembering how time typically works."
- **Applies to us?** Yes — the sharpest interpretation frame yet for the
  epoch-timestamp gap (written dates 79-84% vs epoch rows 3-8%). If temporal-
  arithmetic gains do not transfer across datasets even within one mode, training
  on written-date arithmetic should not be expected to transfer to epoch-timestamp
  decoding: the 3-8% rows are likelier missing *knowledge* (epoch-format
  conventions) than unsharpened *computation* — which routes the repair to task
  exposure (epoch-row surfaces in synthetic data) rather than arithmetic-sharpening
  rewards, and makes 2512.20760's base-competence gate the pre-check. Caveats:
  benchmark analysis with SFT fine-tunes (no RL), model sizes unstated in the
  abstract (flagged). A compact registration already exists in
  agentic-rl-methods.md; this entry owns the capacity/temporal lens.

### A Learning-Rate-Gated Failure of GRPO in a Small Language and Vision-Language Model Web Agent: A Controlled Null and Its Mechanism (arXiv:2607.12640, 2026) (new, 2026-12-26)

- **Takeaway:** Asks whether GRPO "adds skill to a small language and
  vision-language model web agent at the 4B to 8B scale, or whether it mostly
  reshapes behavior the supervised model already has." Across "a control grid
  of 18 runs that varies learning rate, KL weight, seed, initialization, and
  clipping, no configuration credibly improves the success rate of a strong
  supervised baseline on tasks the agent has largely mastered," and on the
  text track "moderate to high learning rates make it credibly worse." The
  null "holds under paired testing, 25 evaluation seeds, 6 training seeds,
  changes to the recipe, both text and Set-of-Marks screenshot observations,
  and scaling the backbone to 8B." Positive control: running "the identical
  harness, reward, and recipe on tasks whose reward is reachable by sampling"
  raises success by 22 points "with a paired interval that excludes zero" —
  "GRPO therefore helps only when there is headroom to climb, meaning the
  sampled policy already succeeds more often than the greedy one." Mechanism:
  a middle LR degrades and a high LR collapses (double dissociation by
  grafting: degrade localizes to attention and MLP blocks; the dominant
  embedding change is causally inert); "at 4B, effective rank in the late
  layers tracks capability in both directions; at 8B the two come apart."
- **Applies to us?** Yes — the sharpest operational form of the
  base-competence gate, plus the null-design template our own nulls need.
  (a) The headroom rule (sampled > greedy success, per task) is measurable on
  our traces and turns the pending base-model pass@k probe into a per-task
  GRPO-eligibility screen for the never-pass pool: tasks where sampling never
  beats greedy are where GRPO provably cannot pay in this paper's design.
  (b) The null-with-positive-control design — same harness, same reward, same
  recipe on headroom tasks — is how to separate "no headroom" from "broken
  pipeline," the exact ambiguity this note flags for small-scale nulls
  (2612.11854, 2607.25091). (c) LR-gated harm on largely-mastered tasks
  supports mastered-band pruning in re-banding and warns the LR stays a live
  dial even when pass rates look flat. Caveats: web agent, not finance tools;
  the studied tail is "largely mastered" tasks — the opposite of our
  never-pass pool; parameterization unstated in the abstract (the
  embedding-movement finding implies full-parameter training; flagged).

### Harness Engineering as a Capacity Substitute for Small Language Models on Commodity Hardware (arXiv:2612.27703, 2026) (new, 2026-12-26)

- **Takeaway:** Against the position that hand-designed harness presets are "a
  crutch for weak models that strong models will outgrow," argues that for
  locally-run small models "the crutch is the point: harness engineering is a
  deliberate capacity substitute that moves every decision with a
  deterministic specification out of the model and into inspectable software."
  Formalizes a harness as "a context function, an action interface, a control
  policy and an acceptance function," with the model's residual role "the
  decisions that remain stochastic under the harness"; KEEL instantiates six
  layers (semantic context, typed intent compilation, deterministic temporal
  grounding, coverage contracts, budgeted control with graceful degradation,
  model-free output verification). Ablation on a synthetic warehouse, five
  open-weight models 0.8B-4B (4-bit, CPU-only): the full harness raises
  accuracy "from 17-37% to 75-85%" for 0.8-2B models while "the gain shrinks
  to 16-17 points at 3-4B," and "a harnessed 1B model is more accurate than a
  raw 4B model at about a quarter of its latency." "Deterministic temporal
  grounding alone lifts relative-date questions to 100%," "richer context by
  itself increases hallucination," and once computation is deterministic "the
  residual errors concentrate on intent selection."
- **Applies to us?** Yes, as the harness-vs-weights split made quantitative at
  our scale band — with the first direct repair-side evidence on the temporal
  gap. (a) Harness substitution pays 16-17 points at 3-4B (down from 38-58
  points at 0.8-2B): at our scale the environment buys real but shrinking
  capability — calibration for how much of the 59% bar the locked harness can
  carry versus the weights. (b) Deterministic temporal grounding reaching 100%
  on relative-date questions is the first published evidence that date
  computation is fully harness-absorbable: with 2610.29507's
  knowledge-not-computation rule, it routes the epoch-timestamp repair away
  from arithmetic-sharpening rewards and toward epoch-surface exposure in task
  data — our eval harness is locked, so the deterministic layer itself is not
  available at eval and the model must internalize what a harness could have
  done. (c) "Richer context by itself increases hallucination" is a warning
  for any context-engineering lever aimed at carriers. Caveats: single-author
  position paper with a synthetic text-to-SQL ablation; no RL, no LoRA;
  data-agent failure classes, not 25-turn tool agents.

### Budget-Distribution Reinforcement Learning (BDRL) (arXiv:2612.18022, 2026) (new, 2026-12-26 midday)

- **Takeaway:** RLVR "typically optimizes single-attempt success (pass@1) or
  likelihood-inspired objectives, yet deployed systems often draw several
  samples per prompt, and the number varies across requests." BDRL "trains for
  expected success under a specified distribution over test-time sampling
  budgets"; the policy gradient "reweights each prompt by its success
  probability: larger budgets shift learning signal toward hard prompts," and
  the objective "recovers expected-reward RL, fixed-budget pass@k optimization,
  and the truncated maximum-likelihood objective of MaxRL as special cases"
  via "an approximate plug-in implementation for existing RLVR pipelines."
  Headline: "GRPO improves pass@1 in all nine mathematics pairs but solves
  fewer problems than the starting model at the largest evaluated budget" —
  "on Qwen3-4B BeyondAIME... GRPO raises pass@1 from 4.0% to 9.4% but lowers
  pass@4096 from 65.0% to 55.0%, whereas BDRL-K8 reaches a similar pass@1
  (9.6%) while raising pass@4096 to 83.0%." On Qwen3.5-9B LiveCodeBench the
  mixture is a dial: a small-budget mixture (1/2/5) attains the highest pass@1
  (46.0%) while a larger mixture (8/16/32) "trades 4.8 points of pass@1 for
  5.3 points of pass@128." Also: "training on the evaluation budget
  distribution does not consistently maximize expected success under it, so
  the training budget distribution is best treated as a tunable design choice
  in RL post-training."
- **Applies to us?** Yes — the pass@k-erosion line gains its first published
  training-side counter, at our model class. (a) The 4B erosion numbers
  (pass@4096 65.0 → 55.0 under GRPO) replicate the inversion finding
  (arXiv:2607.20543, registered in curriculum-and-staged-rl.md) on Qwen3-4B,
  and the BDRL-K8 arm shows the erosion is objective-dependent, not a law of
  GRPO — which changes how to read the pending base-model pass@k probe: low
  coverage under a GRPO-trained policy is partly an objective choice. (b) The
  budget mixture is a constraint-legal, config-level dial for steering
  learning signal toward hard prompts — the objective-side cousin of our
  staged re-banding (which moves prompts between bands; BDRL reweights them
  inside the objective) and of rollout pass-rate control (2605.05112). (c)
  Honest boundary: it protects the *rarely-sampled* success tail, not the
  zero-success pool — tasks at 0% under every sampled budget still carry no
  signal, so it complements rather than replaces the never-pass machinery.
  Caveats: single-turn math (SmolLM2-360M, Qwen3-1.7B/4B) and code
  (Qwen3.5-9B); parameterization unstated in the abstract (flagged);
  pass@4096-scale budgets are far from our nine-block protocol; no
  multi-turn/partial-credit arm.

### What Really Controls Temporal Reasoning in Large Language Models: Tokenisation or Representation of Time? (arXiv:2603.19017, 2026) (new, 2026-12-26 midday)

- **Takeaway:** MultiTempBench spans "three tasks, date arithmetic, time zone
  conversion, and temporal relation extraction across five languages
  (English, German, Chinese, Arabic, and Hausa) and multiple calendar
  conventions (Gregorian, Hijri, and Chinese Lunar),"
  with "15,000 examples built by translating 750 curated English questions
  and expanding each into controlled date-format variants," evaluated over 20
  LLMs with a multilingual Date Fragmentation Ratio (mDFR) "calibrated with
  human severity ratings" plus geometric probing of internal temporal
  representations. Findings: "tokenisation quality of temporal artefacts is a
  resource-dependent bottleneck: in low-resource languages and rarer calendar
  formats, fragmentation disrupts Year/Month/Day separation and accuracy
  collapses, while high-resource settings are often robust to digit-level
  splitting"; and "temporal linearity is the strongest predictor of temporal
  reasoning in high-resource languages, whereas fragmentation is the stronger
  predictor in low-resource languages" (crossed mixed-effects regression).
- **Applies to us?** Yes — the first mechanism-level candidate for our
  DATE-rung ladder (written dates 79-84% vs epoch-timestamp rows 3-8%).
  (a) The controlled date-format variants are exactly our surface axis, and
  the failure mechanism — fragmentation destroying Year/Month/Day separation —
  reads the epoch rows as a token-surface failure: a Unix-epoch integer is a
  digit soup carrying no Y/M/D token structure at all, so the separation the
  model needs is absent by construction, matching a 3-8% collapse next to
  79-84% on written dates. (b) It supplies a free pre-check: an mDFR-style
  fragmentation ratio on our own epoch vs written-date surfaces, computable
  without any run, to confirm the split is tokenization-shaped before
  spending on data. (c) The repair frame is unchanged (epoch-surface exposure
  in task data) but sharpened — exposure must teach decoding of the fragmented
  artifact itself. Caveats: benchmark/probing study, no RL; 20 LLMs with sizes
  unstated in the abstract (flagged); multilingual/calendar axes are theirs,
  and no Unix-epoch format is among the tested variants — nearest evidence,
  not direct.

### Rethinking RL for LLM Reasoning: It's Sparse Policy Selection, Not Capability Learning (arXiv:2605.06241, 2026; v3 Sep 2026) (new, 2026-12-27)

- **Takeaway:** Against capability-acquisition readings of RLVR: "evidence
  increasingly suggests that RL does not teach new strategies; it redistributes
  probability mass over solutions the base model already contains." Token-level
  analysis across multiple model families and RL algorithms finds "RL's
  beneficial footprint is a sparse, predictable correction concentrated at
  high-entropy decision points where the model is uncertain which branch to
  take. Only 1-3% of token positions are affected, the promoted token always
  lies within the base model's top-5 alternatives, and targeted corrections at
  those few positions causally recover a large fraction of RL's accuracy gain,
  while random corrections fail." "The base model's own entropy identifies
  these positions without any RL-trained model, and the entire correction is
  low-dimensional, representable in a tiny fraction of model parameters."
  ReasonMaxxer operationalizes the finding: "a minimal RL-free method that
  applies contrastive loss only at entropy-gated decision points, using a few
  hundred base-model rollouts and no online generation," matching or exceeding
  full RL across "three model families, six scales, and six math reasoning
  benchmarks" at "roughly three orders of magnitude" less training cost.
- **Applies to us?** Yes — the sharpest token-level mechanism yet for the
  amplification line this note anchors (2504.13837), and it converts the
  pending base-model pass@k probe into a cheaper readout: at the turns that
  decide carrier tasks, check whether correct behavior ever appears among the
  base's top-5 alternatives at its high-entropy positions — if it never does,
  no advantage re-weighting can promote it (the information-bound reading); if
  it does, selection suffices and the headroom gate (2607.12640) predicts where
  GRPO pays. The low-dimensional-correction finding also explains why rank-1
  trajectories carry RLVR (RELEX, lora-peft-for-rl.md). ReasonMaxxer itself is
  a contrastive loss on self-rollouts — supervised-style, outside FULLY-RL
  without a ruling; the analysis transfers, the method does not. Caveats: math
  reasoning, single-turn; six scales with sizes unstated in the abstract
  (flagged).

### Beyond Next-Token Prediction: An RLVR Proof of Concept for Tool-Use Agents on Atlassian Workflows (arXiv:2607.01465, 2026) (new, 2026-12-27)

- **Takeaway:** Asks whether RLVR "applied directly in the target environment"
  closes the gap between next-token training and niche enterprise SaaS
  workflows "where success means hitting the right endpoint with the right
  nested arguments in the right order." A suite of "five synthetic environments
  emulating the Jira REST v3 and Confluence v2 APIs at schema fidelity" is
  built, with "rewards... computed entirely from the tool-call trace, with no
  live API, no learned judge, and no human label in the loop." Scoring prompted
  Qwen3-1.7B and Qwen3.5-4B "on the same checkers that drive GRPO training,"
  "on the four scenarios whose rewards are non-degenerate the RL-trained policy
  lifts average reward from a 4B-baseline range of 0.35-0.92 to 0.95-1.00, with
  the largest single gain on Confluence page creation (0.35 → 1.00)." The
  authors foreground two limits: "hand-crafting verifiable rewards does not
  scale beyond the handful of endpoints reported here," and one scenario
  (ticket-transition) "has a saturating reward shape that the prompted 4B
  already maxes out."
- **Applies to us?** Yes — a same-base (Qwen3.5-4B, plus Qwen3-1.7B) tool-agent
  RLVR datapoint with our reward family: trace-computed verifiable rewards, no
  judge, no live API, synthetic environments. The split result is a
  five-scenario instance of the two gates this note already carries: where
  rewards are non-degenerate, RL lifts the prompted base to near-ceiling
  (headroom + contrast); where the reward saturates, there is nothing to lift
  (the zero-variance rule). It is a workshop-scale proof of concept, not a
  capacity curve — the identical-GRPO 3B/4B/7B tool-agent scale readout stays
  absent. Parameterization unstated in the abstract (flagged); their
  reward-scaling limit is exactly the bottleneck our synthetic authoring
  pipeline exists to remove.

### Smaller Models are Natural Explorers for Policy-Level Diversity in GRPO (arXiv:2605.30789, 2026; v3 Jul 2026) (new, 2026-12-27)

- **Takeaway:** Identifies "a new dimension for enhancing rollout diversity in
  GRPO": prevailing strategies "primarily increase diversity by injecting more
  token-level randomness, which may introduce step-wise noise and lead to
  incoherent trajectories," whereas "smaller models within the same model
  family inherently exhibit higher policy-level diversity, indicated by their
  superior pass@k relative to larger counterparts as sample counts increase."
  This diversity "is temporally correlated, preserves logical consistency, and
  provides structured exploration signals for gradient estimation." S2L-PO
  (Small-to-Large Policy Optimization) "leverages fixed small models as
  natural explorers to train larger models," with "a progressive annealing
  strategy that transitions from offline small-model rollouts to the large
  learner's own sampling" that "avoids mid-training performance drops caused by
  the small model's capacity limits" — "+8.8% on AIME 24 using a 1.7B explorer
  to guide the 8B model while reducing rollout compute."
- **Applies to us?** Partially — calibration plus a flagged non-adoptable
  method. (a) The same-family pass@k claim says the small end of a family
  carries the richest exploration tail: our 4B base starts with more
  policy-level diversity than its larger siblings, so the breadth collapse
  (3.19 → 1.56) is training-induced narrowing of an endowment, not a capacity
  wall — consistent with the over-sharpening account (βBPO, 2612.38168) — and
  it predicts the base-model probe should find a non-trivial tail on near-miss
  never-pass tasks. (b) S2L-PO trains the learner on a smaller sibling's
  rollouts — off-policy exploration augmentation, a new category under
  FULLY-RL (not SFT/distillation/preference tuning, but not the policy's own
  sampling either); needs an explicit ruling before any use, and the annealing
  schedule (explorer → own sampling) is the transferable design piece if one
  ever comes. Caveats: math reasoning; 1.7B→8B explorer/learner pairs; not
  tool agents.

### Primitives and Paths: Predicting What Post-Training Can Do from What the Base Model Already Has (arXiv:2611.11260, 2026) (new, 2026-12-29 midday — routed from the 2026-12-29 midday methodology pass)

- **Takeaway:** Against forcing one answer to "does RL teach new capabilities
  or merely amplify ones acquired during pre-training?", the paper argues
  "this question has no answer independent of the capability state of the
  base model," and proposes a two-dimensional state space for
  post-trainability: "effective full-solution support" (whether "successful
  trajectories can be sampled under a feasible exploration budget") and
  "atomic primitive coverage" (whether "the constituent skills of a solution
  can be executed when the burden of composition is removed"). Together they
  motivate three regimes — "amplification, composition-limited, and
  acquisition-limited — each predicting a distinct empirical signature and
  calling for a distinct intervention," tested via "a prospective
  measurement protocol" on synthetic composition tasks across three small
  language models. Key result: "primitive mastery alone does not guarantee
  that RL can learn a composition. Checkpoints that execute every primitive
  reliably can fail to improve when complete solutions are never sampled
  during training, whereas modest composition supervision that establishes
  nonzero support enables substantial RL gains." The framework "reframes
  mid-training as preparation for post-training."
- **Applies to us?** Yes — the probe-design input the pending base-model
  pass@k probe was missing. (a) Measure both axes on the 42 never-pass
  tasks: full-solution support is the planned pass@k sweep; primitive
  coverage (each constituent tool call / read executable in isolation, the
  composition burden removed) is computable from existing traces and task
  decompositions. The regime split then decides the repair family before any
  run: primitives covered + zero full-solution sampling is *composition
  limited* — the carrier shape made formal, and their result says GRPO
  cannot pay there until something establishes nonzero support (the
  constraint-legal family: stepping stones, prefix replay, splice targets);
  a missing primitive is *acquisition limited* and routes to data/exposure
  instead. (b) Their "modest composition supervision" is supervision-side as
  published — banned under FULLY-RL; the ruling belongs to
  distillation-and-warm-start.md, and the registered scaffold family
  (curriculum note) is the in-constraint reading. (c) Caveats: single
  author; synthetic composition tasks, not tool agents; three small LLMs
  with sizes unstated in the abstract (flagged); no LoRA, and the RL
  algorithm is unstated.

## Synthesis for the project

- **The 42 never-pass carrier tasks sit on the field's live fault line.** One line (arXiv:2504.13837) says verifiable-reward RL cannot install behaviors the base model never samples; the counter-line (arXiv:2505.24864, 2507.12507) says prolonged, KL-controlled, reset-anchored RL can expand boundaries, gated on base competence and training duration. Small-scale tool-use evidence (arXiv:2612.28037, 2612.11854) lands in between: tasks the model cannot already solve need *information* — answer exposure through fine-tuning in their settings, or informative reward/rollout structure in ours. Decisive cheap experiment: run a base-model pass@k probe on the never-pass tasks. Occasional high-k passes → bet on ProRL-style prolonged training with reference resets. Never passes → the deciding rules must enter through the environment (rules-in-context à la arXiv:2611.15268, prefix-replay exposure à la arXiv:2605.05112, or ECHO-style observation supervision à la arXiv:2605.24517).
- **Entropy decay and breadth collapse are multi-causal, and some causes may be self-inflicted.** Candidate mechanisms from this pass: intrinsic RLVR narrowing (2504.13837), inter-task pace mismatch across our co-training bands (2607.07178), our own reward-shaping tricks suppressing exploration (2512.16649), and adapter-geometry concentration (2611.27148). None is fixed by raising sampling entropy alone — 2612.11854 shows entropy without information moves outcomes by nothing.
- **Zero-variance groups are a solved problem in principle.** The 50% pass-rate informative regime (2605.05112) plus within-group variance collapse (2612.11854) together say: target the band quantitatively in re-banding, drop or resample degenerate groups, and use prefix replay to give impossible tasks a gradient path — all under our no-SFT constraint.
- **Restraint is trained, not default.** Expert-answer training teaches over-calling (2612.28037) and positives, not negatives, carry learning (2610.35981). Concrete implications: score correct restraint/refusal as first-class positive trajectories in our partial-credit reward, and audit the synthetic corpus for authoring artifacts (the refusal-template pitfall moved BFCL non-live accuracy 88.0 → 31.4 → 84.8) before attributing restraint failures to RL.
- **The fully-RL constraint is viable but its role is narrow.** What RL demonstrably does at this scale: sharpen sampling efficiency within the base distribution (2504.13837), make already-solvable tasks reliable (2611.15268's pass^4 gains), and improve error recovery and long-horizon resilience rather than first-turn decisions (2611.06483). Where SFT would inject new knowledge, our constraint-compatible substitutes are observation-prediction auxiliary losses (2605.24517), environment/harness-carried rules (2611.15268), and rollout-structure manipulation (2605.05112).
- **Our eval methodology gets independent support.** Pass@(K,T) (2611.06483) and pass^1/pass^4 splits (2611.15268) validate the nine-block paired protocol; both warn that turn-budget changes are confounds, so per-turn caps must be held fixed across any compared runs.
- **(Evening pass) The boundary debate now has a mechanism on the amplification side and a dial on the sharpening side.** Thinking leakage (ingested in reasoning-models-and-rl.md; arXiv:2610.14270) shows NO-THINK RL gains on Qwen3 can largely be THINK-mode reactivation — a concrete mechanism for "RLVR re-weights, rarely installs." βBPO (arXiv:2612.38168) shows the complementary failure — over-sharpening that erodes pass@k — is a controllable objective property, not a law of GRPO. The base-model pass@k probe stays decisive; its interpretation now has named mechanisms on both sides.
- **(Evening pass) Small-scale RL nulls may be plumbing before they are capacity.** The 70M-500M study (arXiv:2607.25091) documents silent LoRA parameter freezing, bfloat16 importance-ratio overflow, and reward-model-error collapse as reproducible failure modes of standard pipelines — audit all three before reading any of our null results as capacity limits. Its capacity-headroom hypothesis (fluent prior + informative reward, not parameter count) independently restates the base-competence gate from arXiv:2505.24864.
- **(Morning pass) The boundary debate now has two clean q≈0 conversion proofs — and one same-scale caution.** ProRL's body (1.5B, full-parameter) reports tasks the base never solves at any sampling reaching 100% pass under prolonged KL-controlled RL, with gains anti-correlated with base competence; Ariadne converts 0%-at-any-pass@k maze tasks under pure RLVR with zero-shot transfer. Both say the never-pass pool is not provably outside RL's reach. Against that, CacheRL at our exact scale and domain reports RL adding stability but little beyond strong SFT — the capability carriage lives in the SFT arm we forbid. Net: q≈0 conversion under pure RL is published twice, but never at 4B/LoRA/multi-turn/partial-credit — the residue probe's optimization-bound vs information-bound split stays the decisive local instrument, and the LoRA arm of the conversion question is untouched by all three papers.
- **(Midday pass) The scale question gained same-recipe sweeps, and they make RLVR's edge conditional, not monotone.** The causal-reasoning testbed (arXiv:2512.20760 above; 3B-32B) makes RLVR-vs-SFT flip with model size and initial competence — the base-competence gate replicated as a scale result; the VLM-time grid (2610.03792; 4B-12B) finds ordered-temporal gains within noise at 8B and GRPO losing to SFT by ~4 points in its scene-disjoint control; Memory-T1 shows the temporal reward side trainable at 7B. Together with CacheRL, the pattern near our band is consistent: RLVR's advantage is conditional, and the conditions (base competence, verifier coverage, reward density, training-distribution match) are all measurable before spending a run.
- **(Evening pass) The temporal gap's shape is now diagnosable: knowledge, not arithmetic.** 2610.29507's within-mode transfer failure (−3.2 to +1.1 pp) plus its knowledge-driver finding predict our DATE-rung ladder is not one skill failing at two difficulty levels but two competences — written-date convention knowledge (79-84%) vs epoch-format convention knowledge (3-8%) — with gains in one not reaching the other. Under the fully-RL constraint the practical consequence: epoch-row conversion must come through environment exposure (epoch surfaces in synthetic tasks), not through arithmetic-side rewards or written-date training, and any date-reasoning reward term should pass the base-competence gate (2512.20760) before a null is read as a capacity wall.
- **(Morning pass 2026-12-26) The headroom gate is now a controlled result, and the harness side of the split is priced.** 2607.12640 gives the base-competence gate its operational form — across an 18-run grid at 4B-8B, GRPO gains (+22 pts) appeared exactly where sampled success exceeded greedy success and nowhere else — turning the pending base-model pass@k probe into a per-task GRPO-eligibility screen, and supplying the null-plus-positive-control design every local null should copy. KEEL (2612.27703) prices the harness as a capacity substitute (16-17 points at 3-4B, shrinking with scale) and shows deterministic temporal grounding absorbs relative-date questions entirely — so the epoch-row repair stays a data-design problem (exposure), not an arithmetic-reward problem. Neither studies RL on a LoRA'd 4B tool agent; that question remains ours.
- **(Midday pass 2026-12-26) Erosion is objective-dependent, and the epoch rows have their first mechanism candidate.** BDRL (2612.18022 above) shows GRPO's pass@1-vs-coverage trade is a choice, not a law: a budget-distribution objective matches the pass@1 gain while *raising* pass@4096 on Qwen3-4B (65.0% base → 55.0% under GRPO → 83.0% under BDRL-K8) — the first training-side counter to the pass@k-erosion line (2607.20543, curriculum-and-staged-rl.md), and a config-level dial for steering learning signal toward hard prompts that our re-banding could adopt objective-side. MultiTempBench (2603.19017 above) locates temporal failure in the tokenization of the date artifact — fragmentation that destroys Year/Month/Day separation collapses accuracy where it bites — which reads the 3-8% epoch rows as a token-surface failure (epoch integers carry no Y/M/D structure) and prices the repair as data-side exposure, now with a free pre-check (fragmentation ratio on our own surfaces). Neither is RL on a LoRA'd 4B tool agent; BDRL's dial and MultiTempBench's pre-check are both consumable from existing traces and configs.
- **(Early-morning pass 2026-12-27) The amplification line gained its token-level footprint — and a cheaper probe readout.** RL's beneficial effect localizes to 1-3% of token positions, high-entropy decision points where the promoted token always sits in the base's top-5 (2605.06241) — so GRPO can only re-rank near-base alternatives at the carrier-deciding turns, and the pending base-model probe gains a top-5-alternatives readout cheaper than a full pass@k sweep. The same-base Atlassian PoC (2607.01465) is the positive control: prompted Qwen3.5-4B lifts to 0.95-1.00 average reward on tool workflows exactly where rewards are non-degenerate — selection suffices when behavior is in-support and the reward carries contrast. The small-models-as-explorers claim (2605.30789) says the small end starts with the richest exploration tail, so our breadth collapse narrows an endowment rather than hitting a wall. None of the three is a 4B/LoRA/partial-credit multi-turn study; the probe stays decisive.

- **(Midday pass 2026-12-29) The never-pass pool now has a published regime
  name — and the probe a second axis.** Primitives and Paths (2611.11260
  above) splits the amplification-vs-expansion question by base-model state:
  full-solution support (the pass@k axis the probe already measures) ×
  primitive coverage (executable constituents in isolation). Its
  composition-limited regime — every primitive executed reliably, complete
  solutions never sampled, no RL improvement — is the carrier hypothesis
  made formal, and the split decides the repair family before any spend:
  nonzero-support machinery (stepping stones, prefix replay, splice targets)
  for composition-limited tasks, exposure for acquisition-limited ones.
  Their nonzero-support fix is supervision-side (banned; ruling routes to
  the distillation note); the two-axis readout is free on existing traces,
  and the probe remains unrun and decisive.

## Open questions / gaps

- **Epoch-timestamp decoding:** nothing found this pass on date/timestamp arithmetic or format-generalization failures in small models. Next pass: targeted queries on temporal reasoning, date arithmetic, and string/format generalization under RL. *(Morning pass 2026-12-25: the targeted queries ran; nearest new evidence is In Search of Lost Time (arXiv:2611.10536, full entry above) — the read-vs-live split and wording-sensitivity of temporal judgments, on frontier models, no RL. Direct epoch-timestamp-decoding-under-RL literature stays absent; Time-R1, PRIMETIME, and the temporal-benchmark diagnosis remain registered in agentic-rl-methods.md.)* *(Midday pass 2026-12-25: re-searched; the direct literature is still absent — dated null. Nearest new evidence: Memory-T1 (arXiv:2512.20092, full entry above) trains a dense temporal-consistency reward at 7B, and the VLM-time grid (arXiv:2610.03792, full entry above) shows GRPO teaching temporal-order sensitivity at 4B/8B but failing to transfer from synthetic-only training (−26.7/−25.2). Neither is date arithmetic; 2512.20760's calculation-subskill result (RLVR reduces intermediate probability-calculation errors when base competence suffices) is the new gate for interpreting the 3-8% rows.)* *(Evening pass 2026-12-25: re-searched — the direct epoch-timestamp-decoding literature is still absent (dated null). The nearest evidence strengthened decisively: 2610.29507 (full entry above) shows within-mode temporal-arithmetic transfer near zero (−3.2 to +1.1 pp), so written-date training gains should not be expected to reach epoch rows — the repair frame shifts to epoch-surface exposure in task data. Two fresh adjacent reports surfaced and left as one-liners below.)* *(Morning pass 2026-12-26: re-searched — the direct epoch-timestamp-decoding-under-RL literature is still absent (dated null). Nearest new evidence is harness-side: KEEL (2612.27703, full entry above) lifts relative-date questions to 100% with a deterministic temporal-grounding layer — date computation is fully spec-able and harness-absorbable, which alongside 2610.29507 re-reads the 3-8% rows as a computation-placement problem; since our eval harness is locked, the repair frame stays epoch-surface exposure in task data.)* *(Midday pass 2026-12-26: re-searched — the direct epoch-timestamp-decoding-under-RL literature is still absent (dated null). Nearest new evidence is mechanism-side: MultiTempBench (arXiv:2603.19017, full entry above) shows date-artifact tokenization fragmentation disrupting Year/Month/Day separation collapses date-arithmetic accuracy where it bites, while high-resource settings stay robust to digit-level splitting — the first mechanism candidate for the 3-8% rows (epoch integers carry no Y/M/D token structure at all) and a free pre-check via a fragmentation ratio on our epoch vs written-date surfaces; the repair frame stays epoch-surface exposure in task data.)* *(Night pass 2026-12-26: re-searched — dated null; nothing new on epoch-timestamp decoding under RL. The pass's searches were spent on the #E084 adapter-averaging axis (four new entries in lora-peft-for-rl.md); MultiTempBench's fragmentation pre-check and the epoch-surface exposure frame stand unchanged.)* *(Early-morning pass 2026-12-27: re-searched — dated null; the direct epoch-timestamp-decoding-under-RL literature remains absent, and the only temporal hits (Time-R1) are long-registered in agentic-rl-methods.md. MultiTempBench's fragmentation mechanism and its free pre-check stand unchanged; the repair frame stays epoch-surface exposure in task data.)* *(Midday pass 2026-12-27: re-searched — dated null; no epoch-timestamp-decoding-under-RL literature surfaced, and the pass's yield went to the PEFT/update-geometry and GDN-serving axes (lora-peft-for-rl.md). MultiTempBench's fragmentation pre-check and the epoch-surface exposure frame stand unchanged.)* *(Evening pass 2026-12-27: re-searched via an arXiv sweep on date arithmetic / temporal reasoning × RL — dated null again; every hit is video-temporal or embodied-navigation RL (e.g. arXiv:2611.40542, 2611.39100), none date or timestamp decoding in tool outputs, none small models under RL. The direct gap stands; the repair frame stays epoch-surface exposure in task data.)* *(Morning pass 2026-12-28: re-searched via the arXiv API (timestamp / date arithmetic × RL) — dated null; every hit is audio/video temporal grounding, event-driven runtime systems, or distillation-credit alignment, none date or timestamp decoding in small models under RL. MultiTempBench's fragmentation pre-check and the epoch-surface exposure frame stand unchanged.)* *(Midday pass 2026-12-28: re-searched via the arXiv API (timestamp × RL × tool) — dated null; all three hits are video spatio-temporal grounding or multimodal moderation papers, none date or timestamp decoding in tool outputs under RL. The fragmentation pre-check and the exposure frame stand unchanged.)* *(Evening pass 2026-12-28: re-searched via the arXiv API (temporal reasoning × GRPO) — dated null again; the sweep's hits are VLM-video temporal-reward papers plus a reranker reproducibility study whose temporal-query transfer null (arXiv:2612.36112) is already cross-registered in the benchmarks note. Nothing on date arithmetic or epoch-format decoding under RL; the fragmentation pre-check and the exposure frame stand unchanged.)* *(Early-morning pass 2026-12-29: re-searched via the arXiv API (temporal reasoning × GRPO) — dated null again; the sweep's hits are video-temporal grounding, TKGQA credit assignment (CREDO, arXiv:2611.01643 — the agentic-RL axis), and the already-cross-registered reranker reproducibility null (2612.36112), none date or timestamp decoding in tool outputs under RL. The fragmentation pre-check and the exposure frame stand unchanged.)* *(Midday pass 2026-12-29: re-searched via the arXiv API (timestamp × RL × tool; date-arithmetic/temporal-reasoning × RLVR) — dated null again; the sweeps return video spatio-temporal grounding and moderation papers only, none date or timestamp decoding in tool outputs under RL. The fragmentation pre-check and the exposure frame stand unchanged.)* *(Evening pass 2026-12-29: re-searched via the arXiv API (temporal reasoning × RL × cs.CL) — dated null again; the sweep returns long-registered items (Time-R1 2505.13508, Memory-T1 2512.20092, the cross-registered reranker-reproducibility null 2612.36112) and video/EKG/temporal-KG/dialogue-memory papers, none date or timestamp decoding in tool outputs under RL; the nearest new shape, a curriculum-RL dialogue-memory tree task whose branches are resolved by comparing timestamps (StateTree, arXiv:2609.38809), trains temporal-order comparison over session records, not epoch-format decoding. The fragmentation pre-check and the exposure frame stand unchanged.)* *(Early-morning pass 2026-12-30: not re-run this pass — the searches went to the orthogonal-subspace/k-truncation, Gated DeltaNet, and thinking-token axes given #E095's live k=8 pre-flight; the 2026-12-29 evening null stands, and the fragmentation pre-check and exposure frame are unchanged.)* *(Midday pass 2026-12-30: not re-run as a dedicated query — the pass's three arXiv-API sweeps went to the LoRA × GRPO, Gated DeltaNet, and thinking-token × RL axes and surfaced no date/timestamp content; the 2026-12-29 evening null stands, and the fragmentation pre-check and exposure frame are unchanged.)* *(Evening pass 2026-12-30: not re-run as a dedicated query — this pass's three arXiv-UI sweeps (LoRA × GRPO, linear-attention × GRPO, thinking tokens × RL) surfaced no date/timestamp content either; the 2026-12-29 evening null stands, and the fragmentation pre-check and exposure frame are unchanged.)* *(Early-morning pass 2026-12-31: re-searched via the arXiv API (timestamp/temporal-reasoning × GRPO) — dated null again; the ten newest hits are the cross-registered reranker-reproducibility null (2612.36112), audio-deepfake auditing, video process rewards, ASR, and TKGQA credit assignment (CREDO, arXiv:2611.01643, already routed to the agentic-RL axis), none date or timestamp decoding in tool outputs under RL. The fragmentation pre-check and the exposure frame stand unchanged.)* *(Midday pass 2026-12-31: not re-run as a dedicated query — this pass's four arXiv-API sweeps went to the #E095-relevant orthogonal-subspace, LoRA × GRPO, Gated-DeltaNet-phrase, and thinking-token axes and surfaced no date/timestamp content; the 2026-12-29 evening null stands, and the fragmentation pre-check and exposure frame are unchanged.)* *(Evening pass 2026-12-31: not re-run as a dedicated query — this pass's sweeps went to the #E095-relevant orthogonal/LoRA × GRPO, Gated-DeltaNet-phrase, and thinking-token axes and surfaced no date or timestamp content; the 2026-12-29 evening null stands, and the fragmentation pre-check and exposure frame are unchanged.)* *(Early-morning pass 2027-01-01: not re-run as a dedicated query — this pass's searches went to the routed read-channel lead and the LoRA × GRPO, "Gated DeltaNet"-phrase, thinking-tokens × RL, and orthogonal-subspace axes, which surfaced no date/timestamp content; the 2026-12-29 evening null stands, and the fragmentation pre-check and the exposure frame are unchanged.)* *(Midday pass 2027-01-01: not re-run as a dedicated query — this pass's searches went to the routed initAA lead and the fresh-adapter form round in lora-peft-for-rl.md, which surfaced no date/timestamp content; the 2026-12-29 evening null stands, and the fragmentation pre-check and the exposure frame are unchanged.)* *(Evening pass 2027-01-01: not re-run as a dedicated query — the pass's LoRA × GRPO, "Gated DeltaNet"-phrase, and thinking-tokens × GRPO sweeps surfaced no date/timestamp content; the 2026-12-29 evening null stands, and the fragmentation pre-check and the exposure frame are unchanged.)* *(Early-morning pass 2027-01-02: not re-run as a dedicated query — this pass's arXiv-API GDN-phrase and LoRA × GRPO sweeps and its small-model/thinking-token web round surfaced no date/timestamp content; the 2026-12-29 evening null stands, and the fragmentation pre-check and the exposure frame are unchanged.)*
- **No direct 3B-7B scale curve for tool-agent RL:** current evidence brackets us (1.5B math RL: 2512.16649; 4B tool SFT: 2610.35981; 8B+ RL: 2605.24517, 2611.27148) but no paper runs identical GRPO across 3B/4B/7B on tool-agent tasks. Worth naming explicitly in any writeup. *(Evening pass: still true — new 3B/4B points landed (Nanbeige4.2-3B; Qwen3.5-4B in arXiv:2611.26172, ingested in reasoning-models-and-rl.md) but the identical-GRPO 3B/4B/7B tool-agent curve remains absent.)* *(Morning pass: CacheRL (2606.14179, full entry above) adds a Qwen3-4B multi-step tool-calling datapoint but under an SFT+GRPO pipeline — the identical-GRPO scale curve stays absent.)* *(Midday pass 2026-12-25: the bracket tightened but the curve stays absent — 2512.20760 runs one RLVR recipe across Qwen2.5 3B-32B (causal reasoning, single-turn), 2610.03792 runs a four-model 4B-12B GRPO grid (video temporal), 2609.17848 (full entry in lora-peft-for-rl.md) runs six Qwen3 models 0.6B-32B in tool calling (SFT-LoRA vs GRPO), and 2609.02417 adds Qwen3 4B/8B/14B arms under identical GRPO + LoRA r16 on τ²-style tasks. An identical-GRPO 3B/4B/7B curve on multi-turn tool agents with capacity as the readout remains unpublished.)* *(Evening pass 2026-12-25: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null). Fresh 4B postings are banned-pipeline scientific reasoning (Sumeru-4B, one-liner below) or already-registered single-point recipes (2612.38017 in glm-qwen-recipes.md); none is a scale readout for tool agents.)* *(Morning pass 2026-12-26: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null). Nearest new neighbor: 2607.12640 (full entry above) runs one GRPO recipe across a 4B-8B web-agent control grid with paired testing and 6 training seeds, but its readout is a null-with-positive-control, not a capacity curve across 3B/4B/7B tool agents.)* *(Midday pass 2026-12-26: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null). BDRL (arXiv:2612.18022, full entry above) adds same-family pass@k-coverage datapoints at Qwen3-1.7B/4B and Qwen3.5-9B, but single-turn math/code under a new objective — not a tool-agent scale readout.)* *(Night pass 2026-12-26: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null). The #E084 searches surfaced one adjacent configuration — merge-vs-joint at Qwen3-8B LoRA-r16 on AppWorld (arXiv:2607.16062, full entry in lora-peft-for-rl.md) — but its readout is merge-vs-joint geometry, not a scale curve.)* *(Early-morning pass 2026-12-27: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null). The Atlassian PoC (arXiv:2607.01465, full entry above) adds a prompted-vs-RL Qwen3-1.7B/Qwen3.5-4B pair on five synthetic tool workflows — another non-degenerate single-point datapoint, not a scale curve.)* *(Midday pass 2026-12-27: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null); the nearest fresh RL postings sit outside the band or are already registered (e.g. the 120B/12B-active Nemotron 3.5 Super recipe, arXiv:2611.22161, glm-qwen-recipes.md).)* *(Evening pass 2026-12-27: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null); the pass's LoRA-RLVR and thinking-token sweeps surfaced only single-point recipes at unstated scale (e.g. the effort-tier study arXiv:2611.32131, registered in reasoning-models-and-rl.md) and already-registered items.)* *(Morning pass 2026-12-28: re-searched — the identical-GRPO 3B/4B/7B tool-agent capacity curve stays unpublished (dated null). Nearest new neighbor: a systematic GRPO study of 1.5B-7B SLMs across multiple families and math/coding/MCQ domains (arXiv:2609.39321, full entry in lora-peft-for-rl.md for its LoRA target-module findings) — a training-dynamics sweep with group-size and LoRA-config axes, not a tool-agent capacity curve.)* *(Midday pass 2026-12-28: re-searched via the arXiv API (small language models × tool use × GRPO) — dated null; the only hit is the already-cut SLM GRPO reward-design paper (arXiv:2509.04518), and no identical-GRPO 3B/4B/7B tool-agent capacity curve surfaced.)* *(Evening pass 2026-12-28: re-searched via the arXiv API (tool agents × GRPO) — dated null again; the six hits are reward/credit-assignment papers and application single-points, nearest a 4B LoRA async-GRPO table-QA system with an SFT cold-start (arXiv:2507.03018) — banned pipeline, exact-match reward, one model, not a scale curve.)* *(Early-morning pass 2026-12-29: the LoRA × GRPO arXiv-API sweep surfaced no tool-agent scale curve — its small-model hits are already-registered controlled comparisons (2610.25812 Qwen3-4B+LoRA GRPO-vs-RFT, cross-registered in the benchmarks note; 2609.39321 1.5B-7B GRPO dynamics, full entry in lora-peft-for-rl.md) plus single-point applications, so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished (dated null).)* *(Midday pass 2026-12-29: re-searched via the arXiv API (LoRA × GRPO × rank/capability) — dated null again; the sweep's hits are already-registered entries (2609.39321, 2611.27148, 2612.07676, 2612.16742) plus off-lens applications, so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Evening pass 2026-12-29: re-searched via the arXiv API (LoRA × GRPO, newest-first) — dated null again; the sweep's hits are registered entries (TIO 2612.35696 in tool-use-training.md; the small-GRPO-judge flag 2612.33182; MinRSI 2612.07676; Structure Over Scale 2611.27148; Knowledge in the Harness 2611.15268; the GRPO-vs-RFT comparison 2610.25812) plus off-lens applications, so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Early-morning pass 2026-12-30: not re-run this pass (see the epoch-timestamp line); the 2026-12-29 evening null stands — the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Midday pass 2026-12-30: not re-run as a dedicated query (same sweep allocation); the LoRA × GRPO sweep's small-model hits are registered or off-lens, so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Evening pass 2026-12-30: not re-run as a dedicated query; this pass's LoRA × GRPO sweep surfaced no scale readout — its one small-band-adjacent find (CoPES, ES-family, one-lined in [lora-peft-for-rl.md](lora-peft-for-rl.md)) is a Qwen3.5-4B/9B math-and-multi-hop-QA datapoint, not an identical-GRPO tool-agent capacity curve — so the readout stays unpublished.)* *(Early-morning pass 2026-12-31: not re-run as a dedicated query; this pass's LoRA × GRPO sweep surfaced no scale readout — its small-band hits are registered entries and off-lens applications — so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Midday pass 2026-12-31: not re-run as a dedicated query; this pass's LoRA × GRPO sweep (107 total, 25 newest examined) surfaced no scale readout — its hits are registered, cross-registered, or off-lens applications — so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Evening pass 2026-12-31: not re-run as a dedicated query; this pass's LoRA × GRPO and Gated-DeltaNet sweeps surfaced no scale readout — their hits are registered, cross-registered, off-lens, or pretraining-architecture papers — so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Early-morning pass 2027-01-01: not re-run as a dedicated query (same sweep allocation); the LoRA × GRPO newest-first sweep surfaced no scale readout — its hits are registered, cross-registered, or off-lens — so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Midday pass 2027-01-01: not re-run as a dedicated query — this pass's searches went to the routed initAA lead and the fresh-adapter form round in lora-peft-for-rl.md; the LoRA × GRPO sweep's small-model hits are registered or cross-registered (Structure Over Scale 2611.27148; the GRPO-vs-RFT comparison 2610.25812), so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Evening pass 2027-01-01: not re-run as a dedicated query — the 50-deep LoRA × GRPO window's small-model hits are likewise all registered or cross-registered (Structure Over Scale 2611.27148; GRPO Training Dynamics 2609.39321; the GRPO-vs-RFT comparison 2610.25812; MinRSI 2612.07676), so the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)* *(Early-morning pass 2027-01-02: not re-run as a dedicated query — the web round's small-model GRPO hits are all registered or cross-registered, and the LoRA × GRPO re-sweep (109 total, 30 examined) added nothing beyond the already-dispositioned 50-deep window; the identical-GRPO 3B/4B/7B tool-agent capacity readout stays unpublished.)*
- **Verified-but-cut candidates for a follow-up pass** (surfaced and abstract-verified today, left out for slot count): frozen-model scaffolding limits on app-style tasks (arXiv:2604.11465); eval-measurement sensitivity and rubric artifacts (arXiv:2612.16742); the reasoning-action dilemma / overthinking (arXiv:2502.08235); SLM GRPO reward design (arXiv:2509.04518); branching/tree-rollout methods aimed at breadth collapse (arXiv:2607.14171, 2605.05262); LoRA-RL failure modes at tiny scale (arXiv:2607.25091); same-base-model alternative training paths (arXiv:2612.10844); SFT/KD/RL hybrids at 0.5B (arXiv:2506.13404). *(Evening pass: 2607.25091 promoted to a full entry above — it is PPO/preference-training plumbing failures, not RLVR; 2502.08235 is already a full entry in reasoning-models-and-rl.md; the rest remain cut.)*
- **Unverified details to chase:** model sizes in ProRL (2505.24864), SeTPO student scales (2610.18459), and EPPO (2607.07178) are not stated in their abstracts — fetch full texts before citing scales. *(Morning pass 2026-12-25: ProRL resolved from the paper body — 1.5B full-parameter, see the entry above; SeTPO and EPPO remain unfetched. Ariadne's parameter count (2511.00710) is likewise unstated in its abstract.)*
- **Harness-rules pattern (2611.15268):** does a validated rules-in-context layer complement or violate our fully-RL constraint? Needs an explicit project decision, not just a citation.
- **Prefix replay design (2605.05112):** a spec is missing for our setting — which prefix states to snapshot, how reward is credited to continuations only, and interaction with the 25-turn budget.
- **Evening-pass leftovers (2026-12-24):** RLVR boundary expansion in vision-language models (arXiv:2511.00710) surfaced via search snippet — "extends the spatial reasoning boundary beyond the effective support of the base policy" — abstract not fetched, candidate for the next pass. ProRL (2505.24864), SeTPO (2610.18459), and EPPO (2607.07178) model sizes still unfetched from full texts. *(Morning pass 2026-12-25: 2511.00710 fetched and promoted to a full entry above; ProRL sizes resolved; SeTPO/EPPO carry over.)*
- **Morning-pass leftovers (2026-12-25):** CacheRL's SFT-vs-RL split (2606.14179) — "reinforcement learning improves training stability but yields limited gains beyond strong supervised fine-tuning" at 4B multi-turn tool calling — is the sharpest published same-scale caution for the fully-RL bet's capability claims, but its RL-only arm is never isolated; the SFT-boundary treatment routes to distillation-and-warm-start.md, and a controlled read from our side would need the pass@k probe on an SFT-free arm.
- **Midday-pass leftovers (2026-12-25):** Terminus-4B (arXiv:2605.03195; abstract fetched) — Qwen3-4B post-trained with SFT + RL and rubric-based LLM-as-judge rewards for subagent terminal execution, matching frontier subagents on SWE-Bench Pro at ~30% main-agent token savings — left out: banned pipeline, non-verifiable reward, and the arXiv comment flags a product-IP withdrawal/re-approval, so it is not a capacity datapoint to lean on. Datum-4B — primary source located and registered as a full entry in [glm-qwen-recipes.md](glm-qwen-recipes.md) (arXiv:2612.35146; corrected 2026-12-26 night pass): the fully-RL cold start at Qwen3.5-4B fails (4 successes in 1,952 attempts, "too few for a single policy update"), and the LIBERO 80.6% the secondary blog credited to online RL arrives only after an SFT cold-start (constraint-banned for us) — a capacity-boundary datapoint, not a capacity win.
- **Evening-pass leftovers (2026-12-25):** Sumeru-4B ([arXiv:2612.22238](https://arxiv.org/abs/2612.22238); abstract fetched) — a 4B scientific-reasoning report whose diagnoses matter more than its pipeline: SFT "sharply concentrates the output distribution and limits subsequent RL exploration," and entropy-regularized on-policy distillation is their repair — both confirming the low-entropy-start hazard our fully-RL constraint avoids by construction; pipeline is banned (proof-SFT → ER-OPD → domain-RL teachers → MOPD), domain is not tool agents. AsOf-θ ([arXiv:2612.31803](https://arxiv.org/abs/2612.31803); abstract fetched) — single-author study compiling a retrospective register of subjects and dates into daily weight updates (gate rows in the final feed-forward block) for point-in-time finance behaviour, concluding "scheduled suppression alone cannot establish that a financial backtest is free of future information" — weight-level date compilation, not timestamp decoding; idiosyncratic evaluation; not ingested as a full entry. VibeThinker-3B ([arXiv:2606.16140](https://arxiv.org/abs/2606.16140)) surfaced in search but its abstract was not fetched this pass.
- **Morning-pass leftovers (2026-12-26):** What Standard Evaluation Misses in Small-Model RLVR ([arXiv:2612.04560](https://arxiv.org/abs/2612.04560); abstract fetched) — 30 Countdown runs of Qwen2.5-1.5B-Instruct (ten seeds each of PPO, GRPO, and DAPO-style) quantifying what validation accuracy misses: same-method run differences up to 52 percentage points, an early-short bifurcation averaging 26 points below the rest, late entropy explosions in seven runs, strict-gain formatting artifacts (a format instruction alone produced a similar strict gain in the base model), and 22 of 30 checkpoints solving fewer MATH-500 problems within 64 attempts than the base model in any of five sampling runs. Left out: the erosion finding is already registered via the pass@k-inversion entry in curriculum-and-staged-rl.md (arXiv:2607.20543), and the run-to-run-variance and formatting-vs-correctness content routes to the benchmarks pass. Single author; its pipeline does not reproduce the published baselines it re-analyzes.
- **Midday-pass leftovers (2026-12-26):** two out-of-scope leads surfaced and left unregistered. Put the World Back ([arXiv:2611.34848](https://arxiv.org/abs/2611.34848); abstract fetched; NeurIPS 2026 workshop) — timestamps as explicit indices connecting time-series observations to world states; controlled interventions on 310 questions show "high accuracy can persist when timestamps are replaced by relative offsets or removed" and models "rarely notice incorrect timestamps," but the object is event-series alignment over numeric time series, not date decoding in tool outputs — a shortcut-diagnosis template, not the epoch gap. AHD Agent ([arXiv:2605.08756](https://arxiv.org/abs/2605.08756); search snippet only, abstract not fetched) — agentic RL for automatic heuristic design with a 4B agent matching larger models; an application-domain capacity claim, not a capacity study, and outside the finance tool-agent lens.

- **Morning-pass leftovers (2026-12-28):** MinRSI
  ([arXiv:2612.07676](https://arxiv.org/abs/2612.07676); abstract fetched,
  v2) — minimal recursive self-improvement that "learns directly from the
  base model via binary answer verification, rank-32 LoRA, and Dr. GRPO,
  without supervised warm-up, distillation, or learned reward models" on
  Qwen2.5-Math-1.5B over a fixed K12 corpus, matching a scaffolded
  self-training variant "in roughly one-tenth of its reported native
  accelerator-hours" and surpassing it after 15 generations. Left as a
  one-liner: it is the nearest LoRA-parameterized pure-RL-from-base datapoint
  for the boundary debate's untouched LoRA arm, but it measures sustained
  self-improvement on a fixed math corpus — no q≈0 pass@k conversion readout,
  no tool agents, 1.5B (inside the registered bracket) — and its extended
  lineage's failure mode ("tool invocation rises while accuracy falls in both
  inference modes") is a restraint-axis caution, not a capacity result.

- **Midday-pass leftovers (2026-12-28):** MRPO
  ([arXiv:2602.02545](https://arxiv.org/abs/2602.02545); abstract fetched) —
  "Manifold-Reshaping Policy Optimization" challenges the
  accessibility-boundary hypothesis with a geometric intervention: "Spectral
  Orthogonal Exploration (SOE) to eject the policy initialization into the
  null space of the bias manifold," plus "an Effective Rank regularization
  term into the policy optimization objective"; "our 4B-parameter method
  achieves state-of-the-art performance on mathematical tasks, significantly
  outperforming larger models (e.g., Qwen3-32B) and expanding the capability
  boundary beyond standard GRPO." Left as a one-liner: math-only, preprint
  with an anonymous repository, and its orthogonal-subspace mechanism is
  registered in [lora-peft-for-rl.md](lora-peft-for-rl.md)'s loop-answer
  section (the null-space-init variant); for this note it is a same-band 4B
  boundary-expansion claim that must clear the pass@k probe protocol
  (base-model coverage readout, both thinking modes) before the
  boundary-debate cites it.

- **Early-morning-pass leftovers (2026-12-30):** PSN-RLVR
  ([arXiv:2602.02555](https://arxiv.org/abs/2602.02555); abstract fetched,
  v3) — parameter-space exploration for RLVR: against the "exploration
  ceiling" ("it often reweights existing solution traces rather than
  discovering new strategies, limiting gains under large sampling budgets
  (e.g. pass-at-256)"), it "perturbs policy parameters before rollout
  generation to induce temporally consistent, trajectory-level exploration
  that better preserves long-horizon chain-of-thought coherence than
  action-space noise," with truncated importance sampling repairing the
  sampling-update mismatch; PSN-GRPO "consistently expands the effective
  reasoning capability boundary across multiple mathematical reasoning
  benchmarks and model families, yielding higher pass-at-k under large
  sampling budgets." Left as a one-liner: the exploration-side,
  constraint-adjacent lever for the boundary debate's erosion half —
  beside BDRL's objective-side dial (2612.18022 above) and prefix replay's
  rollout-structure dial (2605.05112 above) — but rollout generation under
  perturbed parameters is not the policy's own sampling either, so it needs
  the same explicit ruling as S2L-PO's explorer rollouts (2605.30789
  above); math-only, model sizes unstated in the abstract (flagged), no
  LoRA or partial-credit arm, and the base-model pass@k probe stays
  decisive.

- **Evening-pass leftovers (2026-12-30):** Learning to Reason with
  Curriculum I: Provable Benefits of Autocurriculum
  ([arXiv:2603.18325](https://arxiv.org/abs/2603.18325); abstract fetched, v2
  Aug 2026) — a learning-theory result for reasoning-training data selection:
  "autocurriculum, where the model uses its own performance to decide which
  problems to focus training on, provably improves upon standard training
  recipes for both supervised fine-tuning (SFT) and reinforcement learning
  (RL)," with the RL-side claim that adaptive selection "decouples the
  computational cost from the quality of the reference model, reducing the
  latter to a burn-in cost that is nearly independent of the target
  accuracy." Left as a one-liner, flagged for the curriculum pass (which owns
  the allocation machinery this paper theorizes): for this note it is a
  theory-side qualification of the base-competence gate — the dependence of
  RL's cost on initial policy quality (ProRL's gate, 2512.20760's competence
  threshold, the headroom rule 2607.12640) is provably a property of
  non-adaptive problem selection, not of RL itself, and staged re-banding is
  exactly the dial that turns. Boundaries: idealized theory (boosting-style
  guarantees), no tool agents, no partial credit, no LoRA — and nothing here
  lifts the zero-support problem: never-pass tasks still carry no signal
  until variance is manufactured, so the burn-in claim prices the cost side
  of the boundary debate, not the conversion question.
