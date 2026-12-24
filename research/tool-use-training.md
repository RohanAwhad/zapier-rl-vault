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

## Open questions / gaps

- **Nothing here rewards breadth.** No ingested paper trains agents to explore
  more tools/channels; efficiency dominates the objective-design literature.
  Next pass: search for exploration bonuses / entropy-targeted RL in agentic
  settings, and RL-mechanics papers (entropy collapse, dynamic sampling of
  zero-variance groups).
- **Carrier tasks are uncovered.** No paper in this set addresses
  information-seeking behavior — noticing that the deciding rule lives in a
  message the request only alludes to, and going to read it. τ²-bench-style
  user-interaction agent RL (referenced by IFEval-FC as arXiv:2506.07982, not
  fetched here) is the natural next query.
- **Tool-R1 (arXiv:2509.12867)** was surfaced and its abstract fetched but cut
  from this note at the 15-paper cap: its tool calls are emitted as Python code
  (off-format for our structured per-task tools), but its "dynamic sample queue"
  (caching and reusing high-quality trajectories to cut online-sampling
  overhead) is directly relevant to our zero-variance waste. Read the full text
  next pass.
- **Constrained decoding at rollout time** (grammar-forcing valid tool calls
  during RL sampling) did not surface in these searches. The trade-off — parser
  enforcement vs. letting the policy learn format and earn format reward — is
  unexplored here and matters for whether format errors can ever generate
  GRPO signal.
- **Schema-rendering ablation needed before adoption.** TSCG's numbers are
  single-author and catalog-size-driven; Notation Matters shows format swaps can
  backfire in multi-turn loops. A small controlled test on our own tasks
  (JSON-schema vs. compiled text vs. enriched natural-language descriptions)
  is the right next step.
- **Full-text reads pending:** 2606.00135 (the two efficiency techniques are
  unnamed in the abstract) and ToolMaster (how the trial phase's credit works,
  to judge whether it can be rebuilt without its SFT stage).
- **Neighbor lineages not yet ingested:** xLAM / APIGen (function-calling data
  curation) and Hammer (robustness to schema perturbation), both used as RL data
  sources by ToolRL/Tool-N1 and likely relevant to our task-authoring and
  schema-conditioning questions.
