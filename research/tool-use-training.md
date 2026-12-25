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

Ingestion pass 3 (same day, 2026-12-24 evening): queue-clearing pass. Full texts
(arXiv HTML) fetched for the five flagged entries — ICRL, CM2, ToolRLA, the
effectiveness/efficiency paper, ToolMaster — and their entries upgraded with
verified details; provisional flags removed where satisfied. Tool-R1 promoted
from the gaps list to a full entry; +3 further new entries (APIGen/xLAM lineage,
user dynamics, anchored comparative feedback), all verified against their arXiv
abstract pages on 2026-12-24.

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

### APIGen: Automated Pipeline for Generating Verifiable and Diverse Function-Calling Datasets (arXiv:2406.18518, 2024; with xLAM, arXiv:2409.03215) (new)

- **Takeaway:** Automated pipeline synthesizing function-calling data verified
  "through three hierarchical stages: format checking, actual function
  executions, and semantic verification," over "3,673 executable APIs across
  21 different categories" (60k released entries). Models trained on the
  curated data "even with only 7B parameters" achieve SOTA on the Berkeley
  Function-Calling Benchmark, "outperforming multiple GPT-4 models," and a 1B
  model "surpass[es] GPT-3.5-Turbo and Claude-3 Haiku." The xLAM model family
  (1B to 8x22B) built on this data pipeline "secur[ed] the 1st position on
  the Berkeley Function-Calling Leaderboard."
- **Applies to us?** Yes, as lineage rather than recipe — this is the data
  pipeline beneath the ToolRL / Tool-N1 RL training sets (elevated from the
  neighbor-lineage list, 2026-12-24 pass 3). Their verification hierarchy
  (structure → actual execution → semantic check) is the same discipline as
  our structure-validate + solver-band + dedupe pipeline; the transferable
  claim is that execution-verified synthetic data carries small models past
  much larger ones, and that the verification stages — not the raw
  generation — decide dataset quality. SFT-data lineage, so no recipe
  transfer under FULLY-RL.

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

### Tool-R1: Sample-Efficient Reinforcement Learning for Agentic Tool Use (arXiv:2509.12867, 2025) (new)

- **Takeaway:** RL framework for "general, compositional, and multi-step tool
  use by generating executable Python code" with variable sharing across
  steps, an outcome-based reward (LLM-judged answer correctness ∈ {1, 0.5, 0}
  plus code-parsing and execution-success rates), and "a dynamic sample queue
  to cache and reuse high-quality trajectories, reducing the overhead of
  costly online sampling." On GAIA: "about 10% gain over strong baselines,"
  with Qwen2.5-7B-Instruct at 19.39 AnsAcc vs 10.30 zero-shot.
- **Applies to us?** Directly for the training-efficiency machinery, not the
  format (Python-code tool calls are off-format for our structured per-task
  tools). Full-text details: the queue is a per-question FIFO of size G=16
  with only g=8 fresh rollouts generated per step (cached entries reused),
  and cached trajectories are filtered to a 0.2-0.8 pass-rate band and
  resampled when outside it — training time 41.5h → 22.3h at the best final
  score. Their difficulty filter is our banding exactly (10-sample pass rate
  0.2-0.8 retained), and its ablation is a warning we already act on: vanilla
  GRPO on unfiltered data *degraded* the model below its zero-shot baseline
  (9.09 vs 10.30), with filtering the single biggest lever (+6.06). The
  reward judge is a Qwen2.5-3B — outcome judgment at our scale class sufficed
  — and loss masking over tool outputs ("response-masked GRPO") matches our
  masking of environment tokens.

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
  calls as a trainable behavior rather than waste. Full-text verified
  (2026-12-24, pass 3): the trial phase gets *no separate reward* — GRPO still
  optimizes binary format + LLM-judged correctness; trial behavior is seeded by
  the SFT stage (teacher trajectories with explicit tool trials and
  self-correction) and survives RL only because trials causally improve the
  outcome. Their related-work diagnosis names our failure mechanism explicitly:
  under accuracy-only rewards, "the model performs fewer trials to maximize the
  tool-calling accuracy reward" — reward hacking as breadth suppression.
  Numbers: Qwen2.5-7B-Instruct reaches 66.37 avg on StableToolBench vs 58.39
  (FTRL), 48.57 (ToolRL), 43.43 (zero-shot), with gains holding OOD (TMDB,
  ToolHop); their three-way failure taxonomy (under-calling/scope
  insufficiency; tool-execution failure unrecovered; reasoning discontinuity)
  is a ready-made labeling scheme for our eval traces. Rebuilding trials
  without the SFT stage means giving exploratory/probing calls their own
  reward credit or a curriculum stage in pure RL — still our design work, but
  the mechanism is now named.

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
  Full-text mechanics (2026-12-24, pass 3): granularity splits into two
  orthogonal axes — *assignment* (trajectory/turn/step, where reward lands)
  and *criteria* (holistic vs decomposed, what is judged) — with the final
  model using trajectory-level assignment (group size 48, GRPO std term fixed
  to 1). Each checklist item is a binary question carrying evidence pointers,
  focus, pass/fail condition, dependency, weight (summing to 1 per turn), and
  a strictness flag that *terminates the rollout early* when a must-pass item
  fails — a rollout-waste guard directly relevant to our zero-variance
  filtering; a reward-backfilling mechanism attributes delayed item
  satisfaction to earlier dependency-satisfying steps (step-level variant
  only). Checklist labeling costs ~$0.1/trajectory. Two caveats sharpened by
  the full text: the pipeline is cold-start SFT *then* RL (the +8/+10/+12 is
  SFT+RL vs SFT, not vs pure RL), and the binary classification-style judging
  exists because continuous judge scores get amplified into unstable or
  contradictory gradients by per-batch advantage normalization — the noise
  mechanism our executable binary assertions avoid by construction. Checklist
  judging is model-based where ours is executable; 8B base, not 4B; the
  LLM-simulated tool environment (5,000 tools, hybrid replay + LLM simulation)
  parallels our mock world.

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
  partial credit lacks. Full-text verified (2026-12-24, pass 3): the four
  dimensions combine additively at the top (R = R_fmt + R_cor + R_eff + R_cpl)
  but correctness is multiplicative within — R_cor = S_name × S_comp × S_acc —
  so one hallucinated tool name vetoes correctness regardless of parameter
  quality. The veto matters because the additive ablation names the exact
  pathology it prevents: "the optimizer learns to compensate wrong tool
  selection with high parameter scores" (TIER 15%→22%, TCR 88%→80%).
  Compliance is a −10 penalty (λ=5 insufficient, λ=20 no better) that makes a
  perfect-but-violating trajectory (≈−7) score below any non-violating one
  (≥0). Two fragments transfer beyond the reward: a three-layer hallucination
  defense (prompt tool enumeration; runtime tool-name validation returning a
  structured error plus the valid-tool list; error-recovery demonstrations)
  cut hallucinated calls ~8%→<1% — the runtime-validation layer is
  inference-time and FULLY-RL legal — and their failure taxonomy is our
  profile: wrong parameter values 39% (mainly ID formatting and date parsing —
  our timestamp-decoding pain point published elsewhere), missing required
  tool calls 26%. Worth a local ablation (additive vs multiplicative vs
  gated). Verification caveat: single-author (unaffiliated); retitled across
  arXiv versions (v1 circulated as "Fine-Grained Reward Decomposition ...
  Domain-Specific Agents"); deployment and FA-Bench numbers unverifiable, but
  the ablation design and the ToolBench/API-Bank results (51.3% / 71.8%) are
  internally consistent.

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
  RL rollouts, anneal to zero-shot. Full-text verified (2026-12-24, pass 3):
  average EM 40.16 vs 31.10 for the best baseline (Search-R1) on Qwen2.5-3B
  (+8.94 as reported) and 49.12 vs 41.78 (ParallelSearch) on Qwen2.5-7B
  (+7.34); without any SFT it beats the cold-start-SFT O2-Searcher (40.16 vs
  37.26 avg EM) and matches or exceeds the SFT+RL ReTool on AIME2024/2025 at
  Qwen3-8B (64.1 vs 67.0; 51.7 vs 49.3). The annealing schedule is coarse:
  3-shot → 2-shot → 0-shot; a finer 3→2→1→0 variant is much *worse* (TriviaQA
  20.8 vs 75.4) because the extra intermediate stage encourages premature
  stopping (>80% of queries finish within two search turns) at the cost of
  answer quality. Two sharp edges for us: the few-shot demonstrations are
  authored by a stronger model, so the distillation ruling is still required;
  and their format reward *penalizes absent tool usage* ("no <search> usage"
  costs 0.1) — the mirror image of our restraint axis, and proof that the
  reward's implicit exploration stance must be chosen deliberately.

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
  an all-zero group). Full text names both techniques (2026-12-24, pass 3):
  *online pre-rollout filtering* — skip prompts whose rollouts were all-correct
  in the previous k epochs (k=1-2 suffices; ~80% of prompts are zero-variance
  during tool-calling RL and the informative set drifts as the policy evolves,
  so filtering must be online, not one-shot) — and *variance-aware rollout
  down-sampling* (adopted from Xu et al., arXiv:2504.13818) — update on a
  reward-variance-maximizing subset, attacking the update stage that costs
  3-5× rollout generation; caveat: down-sampling "can even hurt" in single-turn
  tool calling, so it is not a free win. Two more verified findings calibrate
  our pipeline: native multi-turn templates beat context-concatenation by
  ~6-8% and thinking-history retention adds ~2-5% on multi-turn BFCL; and at
  matched 0.7k budget, *multi-turn* training data degraded multi-turn BFCL
  below single-turn training (15.9 vs 20.2) — noisy multi-turn trajectories
  are worse supervision than clean single-turn, so multi-turn synthetic data
  needs the same banding discipline as everything else. Trained at our scale
  class (Qwen3-4B multi-turn).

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

### Human-Grounded User Dynamics for Evaluating and Training Tool-Calling Agents (arXiv:2612.36176, 2026) (new)

- **Takeaway:** Tool-calling benchmarks "evaluate agents with LLM simulators
  that homogenize user behavior into uniformly cooperative dialogues," but
  "real users raise concerns, withhold approval, revise constraints, and
  request verification during dialogue," and "agents degrade sharply under
  these shifts." A six-dimensional user-interaction state plus seven
  fixed-goal user dynamics added to τ³-bench "reduces task success across
  five agents by 7.97-14.95 percentage points," and turn-level evaluation
  "exposes an illusion of task success: 71.0-91.8% of successful dynamics
  runs contain at least one local failure." Fine-tuning "solely on
  homogenized ordinary dialogues does not reliably improve dynamic
  performance and can even degrade it," while SFT on dynamics trajectories
  raises single-trial dynamics success by 6.49-8.80 points with local
  failures down 23.5-33.9% (relative); "a 4B model then surpasses a base 27B
  model."
- **Applies to us?** Directly, three ways. (a) The dynamics — withheld
  approval, revised constraints, requested verification — are the behavioral
  surface our never-pass carrier tasks live on: the deciding rule arrives in
  a user turn, not the initial request. (b) The "illusion of task success" is
  the published twin of our empty-success misread: outcome-only scoring hides
  local failures that our per-assertion partial credit is built to catch —
  external validation that assertion-level scoring is the right granularity.
  (c) The training finding warns our generator: if synthetic dialogues
  homogenize user behavior, training on them can *degrade* dynamic-task
  performance — synthetic user turns need the same diversity discipline as
  schemas (echoing Action-Space Shaping's training-coverage result). Caveat:
  their intervention is SFT, not RL; the environment-design lesson transfers
  regardless.

### Learning to Surpass: Training Tool-Using Agents with Anchored Feedback (arXiv:2612.36912, 2026; NeurIPS 2026) (new)

- **Takeaway:** When "high-quality demonstrations exist only as final outcomes
  without the intermediate tool traces that produced them," imputing traces
  and imitating is "structurally limited to matching the reference rather
  than improving upon it." Anchored comparative feedback instead "train[s]
  agents to surpass it under a comparative LLM judge while satisfying hard
  constraints"; "comparing two identically rendered plans neutralizes
  surface-level judge biases." On TripTailor, "anchored GRPO achieves 80.1%
  final success rate compared to 43.7% for imitation learning on imputed
  traces," with a "fivefold improvement on the held-out TravelPlanner
  benchmark" and gains persisting "across judge families, rubrics, and a
  held-out reward model."
- **Applies to us?** Partially. The setting is not ours (travel planning,
  preference-judged, reference outcomes available), but two mechanisms
  transfer. (a) Outcome-only supervision can beat trace-imitation by a wide
  margin — supporting the FULLY-RL premise that verifiable outcomes without
  demonstrations suffice to exceed imitation. (b) If an LLM-judged component
  is ever added (soft assertions, restraint judgment), their
  identical-rendering comparative trick is the published defense against
  judge surface bias — compare candidate against reference in the same
  rendering, never score in isolation. Constraint-legal in spirit: the agent
  is never trained on reference traces, only scored against a reference
  outcome.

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
- **Zero-variance rollouts are recognized waste — and the repairs are now named
  (pass 3).** The same paper names "prompts that produce no learning signal"
  as a primary source of RL waste — our deterministic never-pass tasks are
  exactly that. Full text quantifies it: ~80% of tool-calling RL prompts are
  zero-variance, the informative set drifts as the policy trains (filtering
  must be online, not one-shot), and the policy-update stage costs 3-5×
  rollout generation. The two published repairs: online pre-rollout filtering
  (skip prompts all-correct for k=1-2 epochs) and variance-aware rollout
  down-sampling — with the caveat that down-sampling hurt in single-turn tool
  calling. Tool-R1's dynamic sample queue (FIFO reuse + 0.2-0.8 pass-rate
  banding) cuts training time ~46% at no quality cost, and its biggest single
  lever was difficulty banding itself: unfiltered vanilla GRPO *degraded* the
  model below its zero-shot baseline. Filtering and re-banding these out of
  rollout batches is literature-supported; our staged re-banding curriculum
  is the right vehicle.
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
  gated on our own partial credit. *Update (pass 3, full texts):* the ToolRLA
  ablation now has its mechanism named — additive composition lets the
  optimizer "compensate wrong tool selection with high parameter scores"
  (TIER 15%→22%), the exact pathology the name-veto prevents; compliance as a
  −10 penalty makes a perfect-but-violating trajectory (≈−7) score below any
  non-violating one (≥0). CM2's sparse/dense split is motivated by noise
  amplification: continuous judge scores get turned into contradictory
  gradients by advantage normalization, which is why binary
  classification-style judging is stabler — the same reason our executable
  binary assertions beat judge scores.
- **The FULLY-RL bet has its first published counter-evidence on the interaction
  axis (pass 2).** UserRL: SFT cold start "critical for unlocking initial
  interaction ability" — never-pass carrier-task territory. ICRL is the
  constraint-legal rejoinder (in-context examples annealed to zero-shot during
  RL rollouts), pending a distillation ruling on model-authored demonstrations.
  This sharpens the already-named base-model pass@k probe: separate
  interaction-dependent tasks from the rest before reading it.
  *Update (pass 3):* ICRL verified in full — +8.94/+7.34 avg EM over the best
  baselines at Qwen2.5-3B/7B, beating the cold-start-SFT O2-Searcher without
  any SFT (40.16 vs 37.26) and matching SFT+RL ReTool on AIME; the anneal is
  coarse (3→2→0-shot; the finer 3→2→1→0 schedule was much worse — premature
  stopping), and the demonstrations are stronger-model-authored, so the
  ruling request stands.
- **Zero-training environment repairs keep accumulating (pass 2).**
  FuncBenchGen's state-tracking fix — restating prior variable values each turn
  — moves GPT-5 "from 62.5% to 81.3%" on multi-step function calling;
  stale-argument propagation is our carrier/parameter-derivation failure mode
  published elsewhere. Like schema re-rendering, it changes the environment,
  not the policy. Pass 3 adds ToolRLA's runtime tool-name validation
  (structured error + valid-tool list returned to the agent; hallucinated
  calls ~8%→<1%) and the effectiveness/efficiency paper's serialization
  findings (native multi-turn template +6-8% over context-concatenation;
  thinking-history retention +2-5%) to the inference-side repair pile — all
  FULLY-RL legal.
- **Every reward component is also an implicit exploration prior (pass 3).**
  ICRL's format reward penalizes *absent* tool usage; ToolMaster documents
  accuracy-only rewards suppressing trials ("the model performs fewer trials
  to maximize the tool-calling accuracy reward"); ToolRLA's efficiency
  component penalizes steps beyond an annotated optimum; OTC-PO penalizes
  call counts outright. The literature sets this dial implicitly everywhere —
  for our breadth collapse (3.19 → 1.56 channels tried) the design question
  is whether any component of our partial credit implicitly punishes trying
  another channel, and no paper here yet trains breadth as an explicit
  objective.
- **Multi-turn supervision is a quality problem before it is a quantity
  problem (pass 3).** The effectiveness/efficiency paper's controlled
  experiment: at matched budget, multi-turn training data *degraded*
  multi-turn BFCL below single-turn training (15.9 vs 20.2) — errors and
  ambiguities accumulate over steps, and early-turn "correct" labels encode
  suboptimal decisions that derail later turns. Our synthetic multi-turn
  trajectories need the same banding/filtering discipline as everything else
  in the pipeline, which is one more argument for the solver-band gate.

## Open questions / gaps

- **Nothing here rewards breadth — still open after pass 3 (2026-12-24).** No
  paper in any pass trains agents to explore more tools/channels; efficiency
  still dominates the objective-design literature, and the new entries add
  inference-side seeking (ToolDerive) but no reward design. Pass 3 named the
  *mechanism* from two directions: ToolMaster documents accuracy-only rewards
  inducing trial-suppressing reward hacking, and ICRL's format reward
  explicitly *penalizes* absent tool use (the anti-restraint mirror) — so the
  suppression is reward-made, not model-made. Next pass: search for
  exploration bonuses / entropy-targeted RL in agentic settings, and
  RL-mechanics papers (entropy collapse, dynamic sampling of zero-variance
  groups); the fix's likely home is [agentic-rl-methods.md](agentic-rl-methods.md).
- **Carrier tasks: partially covered (2026-12-24, pass 2; extended pass 3).**
  UserRL fills the user-interaction RL slot this gap named (the τ²-bench
  benchmark itself, arXiv:2506.07982, is already a full entry in
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)),
  and its finding cuts against pure RL: SFT cold start is "critical for
  unlocking initial interaction ability." Pass 3 adds the user-dynamics slice
  (arXiv:2612.36176): non-cooperative user turns — concerns, withheld
  approval, revised constraints, requested verification — degrade five agents
  by 7.97-14.95pp, and training only on homogenized dialogues can worsen
  dynamic-task performance; the user side of the carrier problem is now
  mapped. Still uncovered: environment-side information-seeking — noticing
  that the deciding rule lives in a message the request only alludes to, and
  going to read it. FuncBenchGen's restate-prior-values mitigation covers the
  adjacent state-tracking slice; the constraint ruling on ICRL-style
  in-context examples is now the gating question for a legal cold-start
  substitute.
- **Tool-R1 (arXiv:2509.12867) elevated to a full entry (2026-12-24, pass 3)** —
  full text read: the dynamic sample queue (FIFO reuse, 0.2-0.8 pass-rate
  banding, 41.5h → 22.3h) and the difficulty-filtering ablation (vanilla GRPO
  below zero-shot baseline without it) are now verified details in its entry;
  the code-emission format keeps it machinery-only for us.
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
- **Full-text queue: cleared (2026-12-24, pass 3).** All five pending reads are
  done — 2606.00135 (techniques named: online pre-rollout filtering,
  variance-aware down-sampling), ToolMaster (trial credit: no separate reward,
  SFT-seeded, survives RL causally), ICRL (numbers and annealing schedule
  verified), CM2 (assignment/criteria granularity axes, strictness early-exit,
  backfilling), ToolRLA (veto composition, λ=10 compliance gate, ablation
  mechanism). Residual unverifiables stay as inline caveats, not queue items:
  ToolRLA's deployment and FA-Bench numbers (single-author), CM2's
  judge-stability claims (model-judged).
- **Neighbor lineages: Hammer elevated (pass 2), xLAM/APIGen ingested (pass 3,
  2026-12-24)** — APIGen now has a full entry, so the ToolRL/Tool-N1 data
  lineage is mapped end-to-end. Next neighbor worth a compact entry: LoopTool
  (arXiv:2511.09148) — "closing the data-training loop for robust LLM tool
  calls"; it is the curated multi-turn source behind the effectiveness/
  efficiency paper's multi-turn training set, and that paper's
  multi-turn-quality finding makes its loop design relevant to our generator.
- **Credit-assignment neighbor registered (2026-12-24), routed to the
  agentic-RL pass:** CrEST (arXiv:2608.13179, 2026) "anchors each sampled
  token's scalar advantage sign to verified rewards while incorporating dense
  magnitude signals from a privileged self-teacher," resolving credit via
  "turn-segmented verified advantages" and "entropy-gated self-teacher
  modulation"; on BFCL V3 and WildToolBench it "consistently outperforms both
  RL and distillation baselines." The privileged self-teacher needs a
  constraint ruling; the paper belongs with the credit-assignment cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md), not this note.
