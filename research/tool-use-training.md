---
topic: Tool-use / function-calling training: formats, parsers, tool-schema conditioning
last_ingested: 2026-12-24
---

# Tool-Use / Function-Calling Training: Formats, Parsers, Tool-Schema Conditioning

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion
benchmark (per-task named tools, 25 turns), best 42.7% pass vs 59.0% reference. FULLY-RL:
no SFT, no distillation, no preference tuning. Pain points: never-pass carrier tasks,
restraint-vs-completion, timestamp decoding, zero-variance rollouts, search-breadth
collapse, entropy decay, eval noise. Full lens in [README.md](README.md).

Built from scratch (no seed note), 2026-12-24. Every entry below was verified against its
arXiv abstract page on 2026-12-24; all quoted numbers come from those pages, not memory.
Verification gaps are flagged inline.

Ingestion pass 2 (same day, 2026-12-24): +12 entries marked **(new)** — constrained
decoding, schema naming and factoring, checklist and multiplicative reward decomposition,
user-interaction RL, tool-knowledge internalization, tool discovery. All new entries were
verified against their arXiv abstract pages on 2026-12-24.

## Papers

### Tool Learning with Large Language Models: A Survey (arXiv:2405.17935, 2024)

- **Takeaway:** Survey organizing tool-learning work around "why tool learning is
  beneficial and how tool learning is implemented," with a taxonomy of "four key stages
  in the tool learning workflow: task planning, tool selection, tool calling, and
  response generation," plus a benchmark/eval taxonomy mapped to those stages. Accepted
  at Frontiers of Computer Science.
- **Applies to us?** Yes, as a map, not a method. Our failures split cleanly across their
  stages: never-pass carrier tasks are task-planning failures, channel-breadth collapse
  is tool-selection, epoch-timestamp bugs are tool-calling, assertion misses are
  response-generation. Use this taxonomy to place the other 14 papers below.

### ToolACE: Winning the Points of LLM Function Calling (arXiv:2409.00920, 2024; rev. 2025)

- **Takeaway:** Automatic pipeline generating "accurate, complex, and diverse
  tool-learning data": a self-evolution process curates "a comprehensive API pool of
  26,507 diverse APIs," dialogs are generated multi-agent style, and accuracy is
  enforced by a "dual-layer verification system combining rule-based and model-based
  checks." Models trained on the data "even with only 8B parameters" rival "the latest
  GPT-4 models" on the Berkeley Function-Calling Leaderboard.
- **Applies to us?** Yes — closest published analogue to our task-authoring pipeline
  (a stronger model authors tasks; structural validation + solver-band filtering).
  Their rule-based + model-based dual verification is the same pattern as our
  structure-validate then solvability-band stages. Their data is for SFT; ours is RL
  prompts, but their coverage/accuracy argument transfers. ToolRL and Tool-N1 (below)
  both draw RL data from this lineage.

### Hammer: Robust Function-Calling for On-Device Language Models via Function Masking (arXiv:2410.04587, 2024) (new)

- **Takeaway:** Function-calling models' "performance varies significantly across
  benchmarks, often due to being misled by specific naming conventions." Hammer
  addresses this with "an augmented dataset that enhances models' sensitivity to
  irrelevant functions" plus "function masking techniques to minimize misleading";
  the resulting models "not only outperform larger models but also demonstrate
  robust generalization across diverse benchmarks, achieving sota results."
- **Applies to us?** Partially, on two axes. Naming-convention misleading is the
  failure PA-Tool later localizes to pretraining familiarity — for our synthetic
  task authoring it argues schema names should match the base model's
  pretraining conventions. Their irrelevance-detection data (distractor
  functions the agent must decline to call) is a task-authoring ingredient our
  generator could adopt; masking itself targets large catalogs, not our per-task
  tool sets. SFT-trained models, so no recipe transfer under FULLY-RL.
  Elevated from the seed pass's neighbor-lineage list.

### ToolRL: Reward is All Tool Learning Needs (arXiv:2504.13958, 2025)

- **Takeaway:** "The first comprehensive study on reward design for tool selection and
  application tasks within the RL paradigm," sweeping reward "types, scales, granularity,
  and temporal dynamics" and training with GRPO. Result: "a 17% improvement over base
  models and a 15% gain over SFT models" across benchmarks.
- **Applies to us?** Directly. Our partial-credit verifiable reward lives in exactly
  this design space; the paper's core claim — coarse answer-matching rewards are too
  sparse for tool use, fine-grained signals are needed — is the argument for our
  per-assertion partial credit. The 15% gain over SFT also supports the FULLY-RL bet.

### Acting Less is Reasoning More! Teaching Model to Act Efficiently (OTC-PO) (arXiv:2504.14870, 2025)

- **Takeaway:** RL for tool-integrated reasoning usually optimizes correctness only,
  causing "excessive tool calling" — "cognitive offloading." OTC-PO adds a
  tool-integrated reward jointly weighing answer correctness and tool-use behavior;
  it "reduces tool calls by up to 68.3% and improves tool productivity by up to
  215.4%, while maintaining comparable answer accuracy" (instantiated as both PPO and
  GRPO variants; tool productivity = correct answers / total tool calls).
- **Applies to us?** Yes — this formalizes the restraint-vs-completion trade-off, but
  note the direction: their problem is over-calling, ours is the opposite (search
  breadth collapsed 3.19 → 1.56 channels tried). Their efficiency penalty is a
  mechanism to avoid, not adopt, while breadth is collapsed; their tool-productivity
  metric is still a useful eval-side diagnostic, and their result proves call-count
  behavior is reward-tunable in GRPO.

### Nemotron-Research-Tool-N1: Exploring Tool-Using Language Models with Reinforced Reasoning (arXiv:2505.00024, 2025)

- **Takeaway:** Rule-based RL for tool calling with "a binary RL reward that assesses
  only the format validity and functional correctness of tool invocations" — no
  supervision over distilled reasoning traces. Tool-N1-7B/14B "clearly outperform
  GPT-4o," and a systematic comparison over 5,518 distilled trajectories finds "the
  widely adopted SFT-then-RL paradigm does not necessarily outperform pure RL."
- **Applies to us?** Directly — the strongest external validation of our FULLY-RL
  constraint, and of our reward shape (format validity + functional correctness is
  our partial-credit reward in coarse form). Caveats: their eval is function-calling
  leaderboards, not 25-turn agentic tasks, and their "pure RL" still starts from an
  instruction-tuned base (as does ours).

### Agentic Reasoning and Tool Integration for LLMs via Reinforcement Learning (ARTIST) (arXiv:2505.01441, 2025)

- **Takeaway:** Outcome-based RL framework where models "autonomously decide when,
  how, and which tools to invoke within multi-turn reasoning chains," "without
  requiring step-level supervision." Reports "up to 22% absolute improvement over
  base models" on math reasoning and multi-turn function calling.
- **Applies to us?** Yes — same training shape as ours (outcome-only reward, no
  step-level supervision, multi-turn). Evidence that when-to-call restraint and
  which-tool selection can emerge from outcome reward alone, i.e. we do not need
  process rewards to target the restraint axis.

### Advancing SLM Tool-Use Capability using Reinforcement Learning (arXiv:2509.04518, 2025)

- **Takeaway:** GRPO applied to small language models for tool use, with "a
  well-defined reward system that reinforces structured JSON output, correct tool
  selection, and precise parameter usage" — a three-way decomposition of the reward
  into format, selection, and parameter components.
- **Applies to us?** Yes — same scale class and same reward decomposition as our
  partial credit. Confirms SLMs can acquire format compliance, selection, and
  parameter accuracy from RL reward alone. Verification caveat: the abstract quotes
  no numbers ("significant improvements" only), so treat this as qualitative
  support, not quantitative evidence.

### Instruction-Following Evaluation in Function Calling for Large Language Models (IFEval-FC) (arXiv:2509.18420, 2025)

- **Takeaway:** BFCL, tau^2-Bench, and ACEBench test argument correctness but not
  "adherence to format instructions embedded in parameter descriptions, such as
  enclosing values in double quotes or using ISO date formats." IFEval-FC encodes
  verifiable formats inside JSON schema descriptions across 750 fully
  algorithmically-scored test cases; "even state-of-the-art proprietary models,
  including GPT-5 and Claude 4.1 Opus, frequently fail to follow basic formatting
  rules."
- **Applies to us?** Directly. Our epoch-timestamp decoding failures are exactly
  this class: a format rule living in a parameter description, violated at
  generation time. Two actions: (a) audit the 712-assertion benchmark for
  format-instruction coverage — if the reference agent passes only by luck, our
  reward is teaching the wrong thing; (b) their design (verifiable formats in
  schema descriptions, algorithmic checking) is the same pattern as our
  assertion-based partial credit, so format adherence is reward-learnable.

### UserRL: Training Interactive User-Centric Agent via Reinforcement Learning (arXiv:2509.19736, 2025) (new)

- **Takeaway:** GRPO over "standardized gym environments paired with simulated
  users," systematically varying "turn-level reward assignment and trajectory-level
  score calculation." Three findings across Qwen3 models: "(i) SFT cold start is
  critical for unlocking initial interaction ability and enabling sustained RL
  improvements; (ii) deliberate trajectory scoring yields more efficient and
  effective multi-turn interactions; and (iii) while stronger simulated users
  (e.g., GPT-4o) facilitates training, open-source simulators (e.g., Qwen3-32B)
  remain a cost-effective and transferable option."
- **Applies to us?** Yes — the user-interaction RL lineage this note flagged as
  its carrier-task next query, and its headline finding cuts against us: SFT
  cold start, not RL alone, unlocked interaction ability. Direct counter-
  evidence on the never-pass carrier axis and a concrete falsification target
  for the FULLY-RL bet. Finding (ii) is reward-granularity evidence: how
  trajectory-level scores are computed mattered as much as model scale.

### FuncBenchGen: Contamination-Free, Controllable Evaluation for Multi-step Function Calling (arXiv:2509.26553, 2025; ICLR 2026) (new)

- **Takeaway:** Contamination-free eval that "cast[s] tool use as traversal over
  a hidden function-dependency DAG," with difficulty control via "graph size,
  dependency depth, and distractor functions" while "avoiding pretraining/test-time
  leakage." Findings: "Performance declines sharply as dependency depth increases";
  "connected distractors — irrelevant functions sharing type-compatible variables
  with relevant functions — prove especially difficult"; and "strong models often
  make syntactically valid function calls but propagate incorrect or stale
  argument values across steps, revealing brittle state tracking." Their
  mitigation — restating prior variable values each step — yields "an improvement
  in success rate from 62.5% to 81.3% for GPT-5."
- **Applies to us?** Directly, three ways. (a) Stale-argument propagation is our
  carrier/parameter-derivation failure mode published elsewhere, with a
  zero-training environment fix (restate prior values per turn) that changes the
  prompt, not the policy — FULLY-RL legal, cheap ablation candidate. (b)
  Dependency depth as a difficulty axis complements our solver-band re-banding.
  (c) Their contamination-free synthetic-task design is the same discipline as
  our embedding dedup vs the real set.

### Don't Adapt Small Language Models for Tools; Adapt Tool Schemas to the Models — PA-Tool (arXiv:2510.07248, 2025; ACL 2026) (new)

- **Takeaway:** SLMs' "common failure mode is schema misalignment: models
  hallucinate plausible tool names that are absent from the provided tool schema,
  due to different naming conventions internalized during pretraining." PA-Tool is
  "a training-free method that leverages peakedness, a signal used in
  contamination detection that indicates pretraining familiarity, to rename tool
  components"; on MetaTool and RoTBench it shows "improvements of up to 17%, with
  schema misalignment errors reduced by 80%."
- **Applies to us?** Directly — naming joins rendering (TSCG) and format
  constraints (NLT) as a causal, zero-training schema lever. Our eval schemas
  are fixed by the benchmark, so no eval-side rename; but synthetic
  training-task schemas are ours to control, and peakedness is a cheap
  generator-side check: score candidate tool names for pretraining familiarity
  before emitting a task.

### Natural Language Tools: A Natural Language Approach to Tool Calling In Large Language Agents (arXiv:2510.14453, 2025)

- **Takeaway:** Replaces programmatic JSON tool calling with natural-language
  outputs; "decoupling tool selection from response generation, NLT eliminates
  task interference and format constraints that degrade tool call performance."
  Across 10 models and 6,400 trials it "improves tool calling accuracy by 18.4
  percentage points while reducing output variance by 70%"; open-weight models
  gain the most, "surpassing flagship closed-weight alternatives."
- **Applies to us?** Partially, as evidence rather than recipe. It shows format
  constraints are a first-order bottleneck for open-weight models and that format
  choice changes output variance — relevant to both our eval noise and GRPO group
  variance. We cannot switch output format (the benchmark scores structured calls
  through a fixed parser), but the schema-side lesson transfers: richer
  natural-language descriptions around a structured call beat bare JSON (see TSCG
  below, which does this deterministically).

### Teaching LLMs to Learn Tool Trialing and Execution through Environment Interaction (ToolMaster) (arXiv:2601.12762, 2026)

- **Takeaway:** Argues trajectory-imitation paradigms "memoriz[e] static solution
  paths" and fail on unseen tools. ToolMaster trains a "trial-and-execution"
  paradigm: agents first imitate teacher trajectories "containing explicit tool
  trials and self-correction," then RL "coordinate[s] the trial and execution
  phases jointly," yielding strong "generalization and robustness across unseen or
  unfamiliar tools."
- **Applies to us?** Yes in spirit — our breadth collapse (channels tried 3.19 →
  1.56) is a failure to trial, and this is the only paper here that treats probing
  calls as a trainable behavior rather than waste. Caveat: stage one is SFT on
  teacher trajectories, which we cannot copy under FULLY-RL; the transferable idea
  is giving exploratory/probing calls their own reward credit or curriculum stage
  in pure RL.

### CM2: Reinforcement Learning with Checklist Rewards for Multi-Turn and Multi-Step Agentic Tool Use (arXiv:2602.12268, 2026) (new)

- **Takeaway:** An RL framework that "replaces verifiable outcome rewards with
  checklist rewards": each turn's intended behavior is decomposed "into
  fine-grained binary criteria with explicit evidence grounding and structured
  metadata, turning open-ended judging into more stable classification-style
  decisions," with a strategy of "sparse reward assignment but dense evaluation
  criteria." Training runs "in a scalable LLM-simulated tool environment," and
  from an 8B base on an 8k-example RL dataset CM2 "improves over the SFT
  counterpart by 8 points on tau^-Bench, by 10 points on BFCL-V4, and by 12
  points on ToolSandbox."
- **Applies to us?** Directly — checklist rewards are our per-assertion partial
  credit generalized to per-turn behavior criteria, and their sparse/dense split
  is a candidate answer to our zero-variance problem: dense criteria keep the
  information while sparse assignment keeps the GRPO signal discriminative.
  Caveats: checklist judging is model-based where ours is executable; 8B base,
  not 4B; the LLM-simulated tool environment parallels our mock world.

### ToolRLA: Multiplicative Reward Decomposition for Tool-Integrated Agents (arXiv:2603.01620, 2026) (new)

- **Takeaway:** A "three-stage post-training pipeline (SFT -> GRPO -> DPO) for
  domain-specific tool agents" whose core is "a fine-grained reward function with
  multiplicative correctness decomposition spanning four dimensions — format
  validity, tool selection, parameter accuracy, and regulatory compliance — that
  encodes domain priority orderings as inductive biases in the reward landscape."
  On a financial-advisory copilot: "a 47% improvement in task completion rate
  (62%->91%)," "a 63% reduction in tool invocation errors (38%->14%)," and "a 93%
  reduction in regulatory violations (12%->0.8%)"; ablations show "the
  multiplicative reward design accounts for 7 percentage points of improvement
  over additive alternatives."
- **Applies to us?** Partially — the pipeline violates FULLY-RL (SFT + DPO) and
  the deployment numbers are single-author and unverifiable, but the ablation
  is the transferable point: how reward components *combine* is a design dial
  separate from granularity, and multiplicative compliance gating encodes
  restraint as a gate rather than a subtracted penalty — a shape our additive
  partial credit lacks. Worth a local ablation (additive vs multiplicative vs
  gated). Verification caveat: retitled across arXiv versions (v1 circulated as
  "Fine-Grained Reward Decomposition ... Domain-Specific Agents"); treat the
  numbers as provisional.

### In-Context Reinforcement Learning (ICRL) for Tool Use in Large Language Models (arXiv:2603.08068, 2026) (new)

- **Takeaway:** "an RL-only framework that eliminates the need for SFT by
  leveraging few-shot prompting during the rollout stage of RL": "in-context
  examples within the rollout prompts" teach the model how to invoke external
  tools, and "as training progresses, the number of in-context examples is
  gradually reduced, eventually reaching a zero-shot setting where the model
  learns to call tools independently." Claims "state-of-the-art performance ...
  as a scalable, data-efficient alternative to traditional SFT-based pipelines."
- **Applies to us?** Yes — the most direct constraint-legal substitute for SFT
  cold-start in the tool-calling literature: teach format via the prompt during
  RL rollouts, anneal to zero-shot. Needs a ruling first (do model-authored
  in-context demonstrations count as distillation?), and the abstract quotes no
  numbers — full text needed for effect size and the annealing schedule.

### TSCG: Deterministic Tool-Schema Compilation for Agentic LLM Deployments (arXiv:2605.04107, 2026)

- **Takeaway:** Production frameworks transmit tool schemas as JSON, "a format
  designed for machine parsing, not for interpretation by language models," and
  "for small models (4B-14B), this protocol mismatch accounts for the majority of
  tool-use failure at production catalog sizes." TSCG deterministically compiles
  JSON schemas into token-efficient structured text (no model access or
  fine-tuning): Phi-4 14B goes "from 0% to 84.4% accuracy at 20 tools (90.3% at
  50 tools)," with a ">=51%" compression bound, "52-57% token savings," and
  "+5.0 pp at about 10,500 input tokens" on heavy production schemas; a
  "format-versus-compression decomposition (R^2=0.88 -> 0.03) establishes
  representation change as the dominant mechanism."
- **Applies to us?** Directly — we are the 4B case. If part of our tool-selection
  and parameter failures trace to how schemas are rendered in context, schema
  re-rendering is a zero-training fix fully compatible with FULLY-RL (it changes
  the prompt, not the policy). Our per-task tool sets are small (not 20-50 tool
  catalogs), so the catalog-size effect may be weaker for us — worth a cheap
  ablation, not an adoption. Verification caveat: single-author paper; treat the
  numbers as provisional.

### Internalizing Tool Knowledge in Small Language Models via QLoRA Fine-Tuning (arXiv:2605.17774, 2026) (new)

- **Takeaway:** Asks whether tool knowledge can move from prompt to weights:
  8-bit QLoRA on "Gemma 4 E4B and Qwen3-4B" with "approximately 1,700 tool-use
  examples" enables "description-free inference, where the prompt omits the tool
  catalog entirely," and the fine-tuned models "outperform an informed
  unfine-tuned baseline that receives full tool descriptions, reducing input
  length by 82.6%." Best Gemma run: "an AT-F1 of 0.65 and an overall judge score
  of 3.88, compared with 0.47 and 2.88 for the informed baseline." Also: "LoRA
  rank controls a quality--retention trade-off, with r=32 maximizing planning
  quality and smaller ranks preserving more general knowledge."
- **Applies to us?** Partially. The method is SFT (off-limits) and the setting is
  a fixed catalog (ours is per-task tools), but two calibration points transfer:
  our exact scale (Qwen3-4B) exhibits the LoRA rank quality-vs-retention
  trade-off in a tool-planning task — a datapoint for the rank questions in
  [lora-peft-for-rl.md](lora-peft-for-rl.md) — and the 82.6% input-length
  reduction quantifies the prompt-side schema cost small models pay, supporting
  the schema-rendering ablation already flagged.

### Notation Matters: A Benchmark Study of Token-Optimized Formats in Agentic AI Systems (arXiv:2605.29676, 2026)

- **Takeaway:** Benchmarks token-optimized notations (TOON, TRON) against JSON on
  four agentic benchmarks (BFCL, MCPToolBenchPP, MCP-Universe, StableToolBench)
  and five open-weight LLMs, decoupling input from output compression. "TRON
  reduces tokens by up to 27% with accuracy within 14pp of the JSON baseline.
  TOON achieves up to 18% reduction at a similar 9pp accuracy cost, but
  additionally cascades on multi-turn parsing failures and collapses parallel
  tool-call output for most models."
- **Applies to us?** Yes — the cautionary counterweight to TSCG. Multi-turn
  parsing-failure cascades are exactly our 25-turn risk: a format that saves
  tokens but degrades parse reliability over long horizons is a bad trade for an
  agent whose reward depends on parsed calls. Also argues for pinning one format
  + parser pair across training and eval — a mismatch there is a silent killer
  (our own parser choice already proved load-bearing: the wrong parser silently
  yields zero valid calls, i.e. zero reward signal).

### On Effectiveness and Efficiency of Agentic Tool-calling and RL Training (arXiv:2606.00135, 2026; ICML 2026)

- **Takeaway:** On effectiveness: tool-calling eval results "can be highly
  sensitive to seemingly minor, often undocumented implementation choices
  including the random seed, system prompt, multi-turn template construction, and
  how prior interaction/reasoning history is carried forward," such that "without
  rigorous standardization, leaderboard rankings are unreliable." On efficiency:
  RL tool-calling training wastes compute because "(i) during rollouts, many
  prompts produce no learning signal"; two introduced techniques give
  "substantial wall-clock speedup without degrading performance."
- **Applies to us?** Directly, on both axes. (a) External confirmation of our eval
  protocol: single-run swings on seed/prompt/template/history are exactly why we
  use paired nine-blocks for decisions — their sensitivity list is a
  standardization checklist for our eval config. (b) "Prompts that produce no
  learning signal" is our zero-GRPO-variance problem (deterministic failures give
  an all-zero group); their waste-reduction techniques are candidates for
  filtering never-pass tasks out of rollout batches. Verification caveat: the two
  techniques are not named in the abstract — full-text read needed.

### Getting the Parameters Right: A Difficulty-Graded Benchmark and Probe-Guided Training for LLM Tool Calls (arXiv:2608.03071, 2026)

- **Takeaway:** Parameter filling "has received far less attention" than tool
  selection/orchestration; in cloud-networking domains "even frontier models
  correctly complete fewer than half of tool calls." A "simple linear probe" on
  hidden states during generation "can accurately predict whether the value will
  be correct." Two uses: probe-filtered bootstrapped training (PBT, fine-tuning
  on filtered self-generated calls) and probe-guided reranking (PGR, inference-time
  candidate selection); together they raise "the average exact match from 19.7% to
  59.6%" across 5 open models. ParamBench grades difficulty by "parameter nesting
  depth, cross-parameter dependencies, and the reasoning required to derive values
  from earlier calls."
- **Applies to us?** Yes — parameter-value derivation from earlier turns is
  precisely our carrier-task and timestamp failure mode, and their difficulty
  axes mirror our solvability banding (band tasks by parameter difficulty, not
  just overall solvability). PGR is compatible with FULLY-RL (inference-time,
  no policy change); PBT is not (it is SFT on self-generated data).

### Repair, Not Improvement: Decomposing Constrained Decoding in Tool-Call Abstention (arXiv:2608.13959, 2026) (new)

- **Takeaway:** A tool-calling router "has to pick the right tool when one
  applies and decline when none does." Restricting the decoder to a grammar over
  tool names "buys a large accuracy gain" on selection, but decomposing the
  constraint (free generation / stop-at-first-line / restriction) over
  "open-weight models from 0.6B to 4B" shows abstention is what it deletes: the
  two-condition contrast "is negative on abstention accuracy in four of six
  cells with intervals excluding zero, and positive in none, costing -29.5
  points at worst" (smallest model, Korean: stop -20.0, restriction +19.5,
  together -0.5). "Of the 698 abstentions it repairs, 545 had no readable answer
  at all and 0 were correct decisions the scoring rule rejected" — "What the
  restriction gives back is readable output, not judgment."
- **Applies to us?** Directly — the sharpest published answer to the
  constrained-decoding question this note had flagged as absent, and it lands
  on our restraint axis: a rollout-time tool-call grammar would kill format
  noise by silently killing decline-to-act. If format enforcement is ever
  needed, abstention must stay outside the constraint and the parser (not the
  decoder) should remain the only gate. Verification caveat: single-author;
  the preregistered three-condition design is worth copying for local
  ablations.

### Action-Space Shaping for LLM Agents: Measuring and Mitigating Tool-Schema Bias (arXiv:2609.34971, 2026) (new)

- **Takeaway:** "a tool schema is not the action space of an agent; it is merely
  one interface representation of it." An executable transformation framework
  rewrites native tool schemas with "nine operators, including merging and
  splitting tools, altering how a single tool is expressed, and distributing one
  action across several dependent calls," holding tasks, executable actions, and
  reachable states fixed "so any change in success is attributable to the
  interface alone." Across "eleven LLMs" on "up to 32 schema variants": "success
  rates range from complete failure to 97% depending solely on the schema," and
  "training repairs a schema variant only when that variant appears in the
  training data."
- **Applies to us?** Directly — the tool-surface-design entry this note lacked.
  Two consequences: schema bias is measured, large, and present at our scale
  class, so the pending schema ablation should vary *factoring* (merge/split)
  alongside rendering; and the training result says schema variants must appear
  in training data to be handled — our synthetic tasks should expose multiple
  equivalent schema factoring variants per task type, or RL will overfit the
  benchmark's single surface.

### GrammarRL: Effective Grammar-Constrained Decoding via Reinforcement Learning (arXiv:2609.39869, 2026) (new)

- **Takeaway:** Grammar-constrained decoding "guarantees syntactic validity, but
  can substantially degrade semantic quality when the model's preferred outputs
  are poorly aligned with the imposed grammar." GrammarRL is "a label-free
  reinforcement learning method" that optimizes "two complementary
  self-supervised rewards derived from its own likelihoods" — a direct reward
  (likelihood of the constrained output given the input) and a reverse reward
  (input reconstruction from the output) — with "a Reinforce Leave-One-Out
  (RLOO) objective over groups of grammar-constrained rollouts, augmented with
  the top-1 beam-search hypothesis and regularized towards a frozen base
  model." On Llama models "ranging from 1B to 8B": "an average improvement of
  9.8 points and gains of up to 22.8 BLEU" over constrained greedy decoding;
  "either reward alone can underperform the untrained baseline, whereas their
  combination consistently improves upon it."
- **Applies to us?** Partially — the second half of the constrained-decoding
  question: if a tool-call grammar is ever adopted at rollout, the policy can
  be *trained* into alignment with it using only its own likelihoods (no
  labels, constraint-legal in spirit) instead of passively eating the
  semantic-quality loss. Tasks are translation/classification/NER, not tool
  calling — transfer is by analogy, and the either-reward-alone-underperforms
  finding is the design warning.

### Oops!... I Parsed It Again: Tool-Call Smuggling Against LLM Agents (arXiv:2611.30624, 2026)

- **Takeaway:** The same tool-call bytes are parsed repeatedly "by the provider,
  gateways, SDKs, frameworks, the guard, and the executor," and "JSON leaves some
  choices to each parser, such as which copy of a repeated key counts."
  Differential testing over "17 pinned parser and validator configurations" finds
  "most pairs disagree on some inputs, and even two official MCP SDKs accept
  different inputs." A parse-once, schema-filter, call-ID-sealed pipeline "stops
  all 7,412 crafted inputs."
- **Applies to us?** Indirectly but pointedly. The security framing is not our
  threat model; the parser-ambiguity evidence is: parsers disagree on what a
  valid call is, so the parser that decides the RL reward must be the same one
  the environment executes — otherwise the policy optimizes one grammar while the
  executor reads another. Their parse-once-then-normalize recommendation is the
  right shape for our reward pipeline.

### Active Tool Discovery and Retrieval for LLM Agents: From Relevance to Execution (arXiv:2612.22756, 2026) (new)

- **Takeaway:** Studies tool discovery in large catalogs (MCP-style) as "an
  acquisition-control problem, separating which capability to seek (target
  selection) from how to express the retrieval query (query rendering)."
  Identifies a "Prerequisite Exposure-Selection Gap": "LLMs given discretion
  select an on-frontier capability in at most 20% of decisions," while "explicit
  instruction raises this rate to 77%." ToolDerive implements
  Execution-Grounded Capability Acquisition — "reasoning backward from the goal
  when typed execution stalls, identifying an unmet input requirement and
  retrieving a tool that can supply it" — lifting "PlanBench-XL task completion
  from 8.3% to 56.7%," and it "solves 70.7% of tasks versus 17.3% for BRIA and
  13.3% for MCP-Zero."
- **Applies to us?** Marginally, as mechanism rather than setting: our per-task
  tool sets are small and named, so catalog discovery does not map. The
  transferable fragment is execution-grounded backward reasoning — when a call
  stalls on a missing input, derive what would supply it (the carrier-task
  shape: the missing rule lives in an alluded-to message) — plus another
  instruction-sensitivity datapoint (20% -> 77% from explicit instruction
  alone, echoing TSCG/PA-Tool). Inference-time and prompt-side, so
  constraint-legal if ever adopted.

## Synthesis for the project

- **FULLY-RL is externally validated for tool calling.** Tool-N1 finds SFT-then-RL
  "does not necessarily outperform pure RL"; ToolRL reports +15% over SFT models;
  ARTIST and the SLM-GRPO work train tool use from outcome/reward signal alone.
  Our no-SFT constraint is not exotic — it is a supported operating point, and
  format validity + functional correctness (Tool-N1's binary reward) is a
  published, working reward shape that ours refines.
- **Reward granularity is the main design dial, and ours is on the right side of
  it.** ToolRL's central result is that fine-grained rewards beat coarse
  answer-matching for tool use; the SLM-GRPO paper decomposes reward into format,
  selection, and parameters. Our per-assertion partial credit is a
  granularity-first design; the open question is decomposition (should format,
  selection, and parameter errors carry separable credit?).
- **Format and schema representation are causal variables, not plumbing.** TSCG
  shows representation change (not compression) dominates small-model tool-use
  failure; NLT shows removing format constraints gives +18.4pp and −70% variance
  on open-weight models; Notation Matters shows token-optimized formats can
  cascade parse failures in multi-turn loops; IFEval-FC shows format rules inside
  parameter descriptions are routinely violated even by frontier models. For our
  epoch-timestamp bugs the first suspicion should move from "policy can't decode
  timestamps" toward "schema/description rendering and format-instruction
  salience" — testable with a zero-training schema-rendering ablation.
- **Restraint is reward-tunable, but the literature is biased against us.** OTC-PO
  proves call-count behavior moves with reward (−68.3% calls at unchanged
  accuracy) — but every paper in this set either ignores or penalizes exploration
  breadth. Our failure direction (breadth collapse 3.19 → 1.56) has no
  off-the-shelf fix here; ToolMaster's trial-phase idea is the nearest seed, and
  it would have to be rebuilt as pure reward shaping. Nothing here addresses
  entropy decay either — that needs the RL-mechanics literature, not the
  tool-use literature.
- **Eval noise is a documented field-wide property.** The ICML 2026
  effectiveness/efficiency paper independently reaches our protocol conclusions:
  single runs are unreliable, and the sensitivity sources are enumerable (seed,
  system prompt, multi-turn template, history carrying). This justifies the
  paired nine-block decision rule and gives a concrete checklist for keeping our
  eval config frozen.
- **Zero-variance rollouts are recognized waste.** The same paper names "prompts
  that produce no learning signal" as a primary source of RL waste — our
  deterministic never-pass tasks are exactly that. Filtering or re-banding these
  out of rollout batches is a literature-supported move, and our staged
  re-banding curriculum is the right vehicle.
- **The pipeline around the policy (schemas, parsers, prompts, eval config) is as
  load-bearing as the policy.** TSCG, Notation Matters, IFEval-FC, and the
  smuggling paper all manipulate non-policy components and move results by tens
  of points. Under FULLY-RL, these are the cheapest levers we have — they change
  the environment without touching the training recipe.
- **Constrained decoding now has both halves of its trade-off mapped (pass 2).**
  A tool-name grammar buys format validity at abstention's expense — the
  restriction "gives back ... readable output, not judgment" (-29.5 points worst
  abstention cell; 0 of 698 repaired abstentions were correct decisions the
  scoring rule rejected) — and GrammarRL shows the alternative: train the policy
  into grammar alignment label-free, where either reward alone can underperform
  the untrained baseline. Decision rule for us: keep decline-to-act outside any
  decoder constraint, keep the parser as the only gate, revisit only if format
  noise proves to be eating GRPO signal.
- **Schema naming and factoring are as causal as rendering — and training-data
  coverage bounds schema robustness (pass 2).** PA-Tool: training-free renaming
  toward pretraining-familiar names, +17% with misalignment errors -80%.
  Action-Space Shaping: identical actions re-exposed through different schema
  factoring span complete failure to 97%; "training repairs a schema variant
  only when that variant appears in the training data." Consequence: synthetic
  task authoring should vary naming and factoring across task variants, and
  peakedness is a cheap generator-side name check.
- **How reward components combine is a design dial separate from granularity
  (pass 2).** ToolRLA's multiplicative decomposition (format × selection ×
  parameters × compliance) beat additive by 7 points in its ablation and
  encodes restraint as a gate rather than a subtracted penalty; CM2's "sparse
  reward assignment but dense evaluation criteria" is the same stabilization
  insight from the checklist side. Both provisional (single-author /
  model-judged), but they define the ablation: additive vs multiplicative vs
  gated on our own partial credit.
- **The FULLY-RL bet has its first published counter-evidence on the interaction
  axis (pass 2).** UserRL: SFT cold start "critical for unlocking initial
  interaction ability" — never-pass carrier-task territory. ICRL is the
  constraint-legal rejoinder (in-context examples annealed to zero-shot during
  RL rollouts), pending a distillation ruling on model-authored demonstrations.
  This sharpens the already-named base-model pass@k probe: separate
  interaction-dependent tasks from the rest before reading it.
- **Zero-training environment repairs keep accumulating (pass 2).**
  FuncBenchGen's state-tracking fix — restating prior variable values each turn
  — moves GPT-5 "from 62.5% to 81.3%" on multi-step function calling;
  stale-argument propagation is our carrier/parameter-derivation failure mode
  published elsewhere. Like schema re-rendering, it changes the environment,
  not the policy.

## Open questions / gaps

- **Nothing here rewards breadth — still open after pass 2 (2026-12-24).** No
  paper in either pass trains agents to explore more tools/channels; efficiency
  still dominates the objective-design literature, and the new entries add
  inference-side seeking (ToolDerive) but no reward design. Next pass: search
  for exploration bonuses / entropy-targeted RL in agentic settings, and
  RL-mechanics papers (entropy collapse, dynamic sampling of zero-variance
  groups).
- **Carrier tasks: partially covered (2026-12-24, pass 2).** UserRL fills the
  user-interaction RL slot this gap named (the τ²-bench benchmark itself,
  arXiv:2506.07982, is already a full entry in
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)),
  and its finding cuts against pure RL: SFT cold start is "critical for
  unlocking initial interaction ability." Still uncovered: environment-side
  information-seeking — noticing that the deciding rule lives in a message the
  request only alludes to, and going to read it. FuncBenchGen's
  restate-prior-values mitigation covers the adjacent state-tracking slice;
  the constraint ruling on ICRL-style in-context examples is now the gating
  question for a legal cold-start substitute.
- **Tool-R1 (arXiv:2509.12867)** was surfaced and its abstract fetched but cut
  from this note at the seed pass's 15-paper cap: its tool calls are emitted as
  Python code
  (off-format for our structured per-task tools), but its "dynamic sample queue"
  (caching and reusing high-quality trajectories to cut online-sampling
  overhead) is directly relevant to our zero-variance waste. Read the full text
  next pass.
- **Constrained decoding: answered (2026-12-24, pass 2); residuals remain.**
  Two new entries map the trade-off this gap flagged as absent: Repair, Not
  Improvement shows a tool-name grammar repairs format while deleting
  abstention (-29.5 points worst cell), and GrammarRL shows the policy can be
  trained into grammar alignment label-free (self-supervised likelihood
  rewards; either alone can underperform). Open remainder: neither tests a
  25-turn agentic setting or the interplay with GRPO format rewards — whether
  format errors can ever generate GRPO signal under a constrained decoder is
  still a local question.
- **Schema-rendering ablation still needed — now with a design template.**
  TSCG's numbers are single-author and catalog-size-driven; Notation Matters
  shows format swaps can backfire in multi-turn loops. Pass 2 strengthened the
  case and widened the design space: PA-Tool adds naming as a causal axis (up
  to +17%, misalignment errors -80%) and Action-Space Shaping adds factoring
  operators plus the training-coverage result. The right local test now spans
  JSON-schema vs. compiled text vs. enriched descriptions × varied naming ×
  varied factoring.
- **Full-text reads pending:** 2606.00135 (the two efficiency techniques are
  unnamed in the abstract) and ToolMaster (how the trial phase's credit works,
  to judge whether it can be rebuilt without its SFT stage). Added 2026-12-24:
  ICRL (no numbers in the abstract; annealing schedule and effect size), CM2
  (checklist-judging mechanics and the sparse/dense split), and ToolRLA
  (multiplicative-gating implementation; deployment numbers single-author).
- **Neighbor lineages: Hammer elevated to a full entry (2026-12-24, pass 2)** —
  its irrelevance-detection data and naming-convention findings are the
  relevant fragments. Still not ingested: xLAM / APIGen (function-calling data
  curation), used as RL data sources by ToolRL/Tool-N1 and likely relevant to
  our task-authoring and schema-conditioning questions.
- **Credit-assignment neighbor registered (2026-12-24), routed to the
  agentic-RL pass:** CrEST (arXiv:2608.13179, 2026) "anchors each sampled
  token's scalar advantage sign to verified rewards while incorporating dense
  magnitude signals from a privileged self-teacher," resolving credit via
  "turn-segmented verified advantages" and "entropy-gated self-teacher
  modulation"; on BFCL V3 and WildToolBench it "consistently outperforms both
  RL and distillation baselines." The privileged self-teacher needs a
  constraint ruling; the paper belongs with the credit-assignment cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md), not this note.
