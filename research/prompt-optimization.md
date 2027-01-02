---
topic: Prompt optimization — GEPA-style prompt search, system-prompt design for tool agents, prompt search vs RL
last_ingested: 2027-01-02
seed: projects/finance-rl/history/era-06-gepa-prompt-optimization.md (era 06 GEPA line, exp10–exp021)
---

# Prompt Optimization: GEPA-Style Search, System-Prompt Design, Prompt Search vs RL

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion
benchmark (per-task named tools, 25 turns), best 49.06% pass vs 59.0% reference (+9.94 gap). FULLY-RL:
no SFT, no distillation, no preference tuning. Pain points: never-pass carrier tasks,
restraint-vs-completion, timestamp decoding, zero-variance rollouts, search-breadth
collapse, entropy decay, eval noise (single runs ±5-10 pts). Full lens in
[README.md](README.md).

Central question for this note's verdicts: **when does prompt optimization transfer to
held-out real benchmarks — and does the literature support our era-06 negative result?**

## Our own evidence first

The project already ran this line to a verdict (era 06, 2026-09; full record in
[era-06-gepa-prompt-optimization.md](../projects/finance-rl/history/era-06-gepa-prompt-optimization.md)):
GEPA reflective prompt optimization of the agent system prompt on screened synthetic v6.x
subsets (policy = pretrained Qwen3.5-4B, reflection = a DeepSeek model, 1k–50k metric-call
budgets), real 100-task set held out as the transfer test throughout.

- **exp10 — the headline negative transfer.** GEPA raised synthetic val 0.4170 → 0.4835
  (+15.9% rel, 12,179-char prompt), but on the real 100 the seed scored 12/100 (pc 0.4421)
  vs the GEPA-best 2/100 (pc 0.2750); paired 43 regressed / 19 improved — ~24 net tasks
  lost. 17 of the worst regressions hit the turn cap (19.4 vs 10.7 calls on the same
  tasks); a 100-turn re-run recovered only to 6/100. The prompt flailed at the cap; the
  cap explains part of the gap, the prompt the rest.
- **The val gain was inside the noise floor all along.** The same seed prompt on the same
  50-task val re-scored 0.4170 vs 0.5153 (SE 0.056) across two runs — a 50-task ×
  1-rollout val cannot resolve the effects being optimized. Rule: ≥100 val tasks and/or
  2–3 rollouts per val task, or accept only candidates beating the seed by >2 SE.
- **Prompt size tracked transfer inversely.** Only 4,000-char-capped prompts avoided
  regression; uncapped 8k–18k prompts lost 3–24 net tasks with distinct failure shapes
  (conservative early-stops vs turn-cap flailing). Real-100 avg pc pinned at ~0.44 for
  every capped pass-rate prompt (0.4391–0.4421 across five). The era's only real-100 win
  (exp016 c8: 17% vs seed 12%, McNemar p=0.30) never reproduced (exp018 12%, exp020 10%).
- **exp021 — even the real distribution overfits.** First real-data GEPA (50/50 split of
  the real set, 300 calls, scalar pass-rate selection): pool val 0.10 → 0.30 but held-out
  3/50 vs seed 8/50 (paired +1/−6, p=0.125).
- **Mechanisms, all checkable.** The winning prompt memorized synthetic specifics (79/89
  hardcoded entities from v6; seed had 0); v6 carried ~zero negative assertions (2/1,280
  vs 29% / 208/712 on the real set); GEPA learned conservatism (writes 2.18 vs 2.95/task;
  zero-email tasks averaged pc 0.036); 23% of a real task's tools never appeared in v6.
- **Identifier-guessing loops.** "Write to table X directly" framing induced hallucinated
  ids, brute-force lookups (`get_spreadsheet_by_id` 14.8 vs 8.2/task), zero writes, burned
  turn budget — discovery-first tool guidance matters as much as write encouragement.
- **Reflection on zero-score rollouts accumulates guardrails, not action signal** (64/200
  screened tasks at pc 0.0; the resulting 95-line prompt cut writes instead of improving
  them). Gold-diff guard assertions were penalty-only (fired in 21/1,044 traces).
- **Selection metric beat data fixes.** Pass-rate selection + the 4k cap produced the only
  (never-reproduced) win; dataset program v6.1→v6.4 (guards, decoys, swaps, patched
  harness) tied the seed (12%, 10%).
- **Frontier check on the identical protocol:** claude-sonnet-5 30/100 (pc 0.7133) vs the
  seed prompt's 12/100 (pc 0.4421) — the gap is capability, not prompt. Era verdict:
  prompt-level optimization cannot move real-100 pass rate or pc beyond noise at these
  budgets; the project pivoted to RL.

## Papers

### GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning (arXiv:2507.19457, 2025)

- **Takeaway:** The method we ran. GEPA merges "natural language reflection to learn
  high-level rules from trial and error" with a Pareto-frontier population: "Across six
  tasks, GEPA outperforms GRPO by 6% on average and by up to 20%, while using up to 35x
  fewer rollouts. GEPA also outperforms the leading prompt optimizer, MIPROv2, by over
  10% (e.g., +12% accuracy on AIME-2025)." ICLR 2026 Oral.
- **Applies to us?** Yes — as the tool whose claims our era-06 stress-tested. All its
  headline numbers are in-distribution (train/val from the same task pool) against RL
  baselines; it makes no held-out-distribution transfer claim. Our negative result
  contradicts nothing here — it measures the regime GEPA doesn't: a real benchmark
  disjoint from the optimization pool, under eval noise the paper doesn't face. What
  transfers from the paper is the design: reflection on trajectories + Pareto selection,
  which we ran faithfully (exp10–exp021).

### Large Language Models as Optimizers — OPRO (arXiv:2309.03409, 2023)

- **Takeaway:** The ancestor: describe the optimization task in natural language, let the
  LLM propose new solutions "from the prompt that contains previously generated solutions
  with their values." "The best prompts optimized by OPRO outperform human-designed
  prompts by up to 8% on GSM8K, and by up to 50% on Big-Bench Hard tasks." ICLR 2024.
- **Applies to us?** Historically, yes; operationally, no. OPRO's meta-prompt (scores in
  context) is the seed of every later optimizer, and its scalar-score hill-climbing is
  exactly the selection signal that failed us. Single-turn QA tasks; no agentic rollouts,
  no distribution-shift test. Use as lineage context only.

### DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines (arXiv:2310.03714, 2023)

- **Takeaway:** Frames pipelines as "text transformation graphs" with parameterized
  modules a compiler optimizes "to maximize a given metric"; compiled programs let
  "GPT-3.5 and llama2-13b-chat self-bootstrap pipelines that outperform standard few-shot
  prompting (generally by over 25% and 65%, respectively)." Its MIPROv2 optimizer is
  GEPA's baseline.
- **Applies to us?** As infrastructure judgment, yes: the framework we'd reach for if the
  prompt line reopens (GEPA shipped as a DSPy-adjacent component; our runs used the
  standalone gepa runner). The paper's gains are again in-distribution single-turn. Its
  lasting idea for us — optimize modules against a metric programmatically, don't hand-
  edit prompts — we already adopted; the era-06 lesson is about the metric, not the
  machinery.

### TextGrad: Automatic "Differentiation" via Text (arXiv:2406.07496, 2024)

- **Takeaway:** Backpropagates textual feedback through compound systems: "LLMs provide
  rich, general, natural language suggestions to optimize variables in computation
  graphs." Gains are modest per instance — "improves the zero-shot accuracy of GPT-4o in
  Google-Proof Question Answering from 51% to 55%" — but the mechanism is general.
- **Applies to us?** Yes, conceptually: our per-assertion results mirrored into GEPA's
  reflection columns are a TextGrad-style decomposed feedback signal. The transfer
  evidence below (arXiv:2610.12601) says decomposed feedback is *the* causal ingredient
  that separates transferable gains from overfitting — meaning our tooling investment was
  aimed at the right mechanism even though our selection metric (scalar) never used it.

### PRompt Optimization in Multi-Step Tasks — PROMST (arXiv:2402.08702, 2024)

- **Takeaway:** First-line optimizer for multi-step agents: "human-designed feedback
  rules to automatically offer direct suggestions" plus "an extra learned heuristic model
  that predicts prompt performance to efficiently sample from prompt candidates";
  "an average 10.6%-29.3% improvement to current best methods on five LLMs" across 11
  multi-step tasks. EMNLP 2024 Main.
- **Applies to us?** Partially — the closest pre-GEPA analogue to our setting
  (multi-step, agentic, long prompts that are "more extensive and complex, making it
  more difficult for LLMs to analyze errors"). Its human-designed feedback rules are the
  structured version of what we approximated with reflection columns. Its gains are
  reported on the benchmark tasks themselves, not on a held-out distribution — the same
  proxy-only accounting our era-06 initial runs used before the real-100 eval inverted
  the story.

### p1: Better Prompt Optimization with Fewer Prompts (arXiv:2604.08801, 2026)

- **Takeaway:** The when-theory this topic needed: reward variance across system prompts
  decomposes into response variance and prompt variance; "Prompt optimization succeeds
  when variance among system prompts is sufficiently large, but fails when variance among
  responses dominates." Surprisingly, "scaling to more user prompts can hurt
  optimization"; filtering to a few high-variance prompts beats full-dataset training —
  "training on only two prompts from AIME 24 yields a system prompt that generalizes
  well to other reasoning benchmarks."
- **Applies to us?** Directly — it explains our era-06 null result from first
  principles. Our rollouts are 25-turn episodes with ±5-10-pt single-run noise and a
  50-task × 1-rollout val (SE 0.056): response variance dominates, so prompt differences
  are barely distinguishable — avg pc pinned ~0.44 across five prompts is the predicted
  outcome. Its prescription (filter to tasks where candidate prompts actually diverge) is
  the constraint-legal fix for any future prompt search: better tasks, not more tasks.

### Naive Prompt Optimization — NPO (arXiv:2608.27266, 2026)

- **Takeaway:** A "lightweight single-lineage method" (teacher model + rollout feedback)
  matches GEPA: "NPO achieves comparable or better performance than GEPA with fewer
  rollouts in IFBench and HotpotQA," its advantage grows with stronger teachers, and
  "GRPO still performs better on some tasks less amenable to prompt-only optimization."
  NPO prompts "elicit similar performance improvements when applied verbatim to other
  student models, especially across models within the same family."
- **Applies to us?** Yes, twice. (1) It de-fangs the "GEPA was too complex / mis-tuned"
  objection to our negative result: a simpler optimizer would not have transferred
  either — and it honestly concedes RL wins where prompt-only optimization is weak,
  which matches our pivot. (2) The within-family verbatim transfer result tells us a
  prompt tuned on the base model keeps working on same-family students — relevant to
  swapping prompts between the base and LoRA-merged checkpoints, untested locally.

### MOPrompt: Multi-objective Semantic Evolution for Prompt Optimization (arXiv:2508.01541, 2025)

- **Takeaway:** Treats prompt length as a first-class objective: an evolutionary
  multi-objective framework "optimize[s] prompts for both accuracy and context size
  (measured in tokens) simultaneously," mapping the Pareto front. On sentiment analysis,
  it "identifies a prompt that achieves the same peak accuracy (0.97) as the best
  baseline solution, but with a 31% reduction in token length."
- **Applies to us?** Yes, as retrospective validation: our 4,000-char cap was the only
  prompt-side intervention that avoided real-100 regression, and MOPrompt shows the
  accuracy-vs-length Pareto front is real and mappable (small scale and a non-agentic
  task, so magnitude unknown here). If the line reopens, length belongs in the objective
  (or the acceptance gate), not bolted on as a clamp.

### CAPO: Constraint-Aware Prompt Optimization for LLM Agents (arXiv:2608.16068, 2026)

- **Takeaway:** Optimizes system prompts "under explicit operational constraints" —
  "appropriate tool use, concise prompts and solution paths, and compliance with safety
  and formatting policies" — via "a primal-dual method that combines pool-based rewrites
  with adaptive constraint weighting." DCAPO "trains a feedback-conditioned rewriter
  with pool-based GRPO while keeping the task agent frozen" and "produces a feasible
  prompt in every evaluated domain."
- **Applies to us?** Yes — constraint-legal by construction: the task agent stays
  frozen (FULLY-RL untouched) while RL trains only the rewriter, which is a middle path
  between prompt search and policy RL that era-06 never tried. Its explicit constraint
  encoding is the principled version of our discovered needs: turn-cap awareness
  (flailing at the cap killed exp10), restraint (the learned-conservatism failure), and
  prompt brevity (the size-vs-transfer finding) all become hard constraints rather than
  hoped-for reflection outcomes.

### SePO: Self-Evolving Prompt Agent for System Prompt Optimization (arXiv:2606.04465, 2026)

- **Takeaway:** Treats the optimizer's own system prompt as an optimization target
  alongside the task agent's, under "an open-ended evolutionary search that maintains an
  archive of candidate prompts as stepping stones"; pre-training on a multi-task pool
  then fine-tuning on a target task beats Manual-CoT/TextGrad/MetaSPO by "4.49 points"
  on average across five benchmarks — and "the prompt optimization skill from
  pre-training also generalizes to tasks beyond the pre-training mixture, rather than
  memorizing per-task prompts."
- **Applies to us?** Partially. The memorization-vs-generalize distinction is exactly
  our exp10 failure (79/89 hardcoded entities), and their answer — pre-train the
  optimizer on a diverse pool so it learns *skill* rather than *answers* — is a concrete
  anti-overfitting recipe. But the benchmarks are reasoning puzzles, not 25-turn tool
  agents; and pre-training an optimizer prompt is a bigger investment than a 1k-call GEPA
  run. Candidate only if the prompt line reopens with real budget.

### MAS-PromptBench: When Does Prompt Optimization Improve Multi-Agent LLM Systems? (arXiv:2606.23664, 2026)

- **Takeaway:** "It remains unclear whether, when, and by how much prompt optimization
  improves MAS performance, and how sensitive such gains are to system configuration" —
  so it benchmarks two single-agent optimizers across MAS setups varying "task, workflow,
  communication protocol, and team size," finding both "significant gains" and "open
  challenges" that depend on configuration.
- **Applies to us?** Partially — we are single-agent, but the framing transfers: prompt
  gains are configuration-dependent (workflow, context, coupling), not universal
  additives. That matches our observation that the same optimizer produced a win under
  one config (4k cap + pass-rate) and regressions under others (uncapped + mean-pc). A
  benchmark-style ablation grid — turn cap × selection metric × prompt budget — is the
  local equivalent we effectively ran across exp015–exp020 at n=100.

### TextReg: Mitigating Prompt Distributional Overfitting via Regularized Text-Space Optimization (arXiv:2605.21318, 2026)

- **Takeaway:** Names our failure mode: optimized prompts "often become longer,
  accumulate narrow sample-specific rules, and generalize poorly beyond the training
  distribution" — "prompt distributional overfitting," attributed to the coupled growth
  of "capacity cost and scope narrowness" (representational inefficiency). TextReg's
  regularized textual gradients buy OOD gains "of up to +11.8% over TextGrad and +16.5%
  over REVOLVE."
- **Applies to us?** Directly — this is the era-06 post-mortem written independently:
  12,179-char prompt, 79 hardcoded entities, val gain inside noise, real-100 regression.
  Two imports: (1) the dual-factor diagnostic (capacity cost + scope narrowness) is an
  off-the-shelf acceptance gate for any future candidate prompt; (2) their regularizers
  show the failure is *treatable*, not just avoidable — though only on reasoning
  benchmarks so far, never on a multi-turn tool-agent benchmark like ours.

### Reflective Prompt Optimization of a Deep-Research Agent: A Topic-Disjoint, Multi-Seed Protocol for Measuring Transferable Gains and Prompt-Level Overfitting (arXiv:2610.12601, 2026)

- **Takeaway:** The paper closest to our central question. GEPA on a multi-agent
  deep-research agent under a "topic-disjoint split in which no topic is shared across
  train, validation, and test": held-out citation reward "rises by 0.079, from 0.702 to
  0.781" (bootstrap 95% CI [0.051, 0.107], replicating across three seeds, mean 0.107).
  "Nearly half of the winning prompt is a memorized answer key, yet a controlled
  ablation shows this content earns no reward even on the exact training questions" —
  the val-vs-held-out gap is "small-sample selection under a noisy judge, not
  memorization." Verdict on feedback: "Decomposed per-dimension feedback is the causal
  ingredient, and collapsing it to a single scalar reward makes held-out transfer
  negative." Protocol demand: "held-out topics, multiple seeds, and verifier ablations."
- **Applies to us?** Yes — it both supports and corrects our negative result. Supports:
  scalar selection (our mean-pc and pass-rate metrics) is the exact condition that
  produced negative held-out transfer; memorized content is symptomatic, not causal;
  small noisy vals manufacture phantom gains (our SE 0.056 noise-floor finding). Corrects:
  transfer *can* be positive under decomposed per-dimension feedback — and we built the
  tooling for exactly that (per-assertion reflection columns) but never ran the ablation
  on the real set. This is the single highest-value experiment if the prompt line ever
  reopens, and the multi-seed protocol is the credibility bar we already follow for
  checkpoints.

### PromptBridge: Cross-Model Prompt Transfer for Large Language Models (arXiv:2512.01420, 2025)

- **Takeaway:** "Prompts are highly model-sensitive: reusing a prompt engineered for one
  model on another often yields substantially worse performance than a prompt optimized
  for the target model. We term this phenomenon Model Drifting." PromptBridge learns a
  cross-model prompt mapping from a small calibration set (via reflective evolution for
  source/target prompt pairs), then maps unseen-task prompts at test time.
- **Applies to us?** Partially, forward-looking. Era-06 prompts stayed on one policy
  model, but the RL line changes the weights: a prompt tuned on the base Qwen3.5-4B may
  drift against LoRA-merged checkpoints, and vice versa. Our current practice (one fixed
  seed prompt across the RL line) is only safe if model drifting is weak within
  base→adapter pairs — untested. Cheap check: score the seed prompt on base vs the best
  checkpoint before any future prompt-side work.

### Prompt Optimization for Decision Models (arXiv:2612.23206, 2026)

- **Takeaway:** Six optimizers (MIPROv2, GEPA, TextGrad, Trace/OptoPrime, ReAPO, FAPO)
  on intent and tool-selection datasets, with honest held-out accounting: "pooled over
  5,035 held-out items, the optimizers add from +0.02 (MIPROv2, which edits only the
  instruction) to +5.3 points (ReAPO)." "Gains are largest on MetaTool (199 overlapping
  tools; up to +15.6), hold on fresh test sets where measured, and carry over to two
  other decision models. On Banking77, none of the four extra optimizers beats the
  one-line start on fresh items."
- **Applies to us?** Yes — the setting nearest our tool-selection surface, and the
  WHEN answer at the dataset level: gains are real but dataset-dependent and optimizer-
  dependent, with nulls on record; "the two agentic optimizers, which may rewrite every
  description, gain most" (rewrite-the-tool-text beats edit-the-instruction — parallel
  to our finding that the seed prompt named 0 tools and discovery guidance mattered more
  than write encouragement). Held-out-fresh reporting is the protocol our era-06 adopted
  late; this paper does it from the start.

### Prompt Dominance and Asymmetric Verifier Costs: Empirical Ablations of GRPO at 1B Scale on GSM8K (arXiv:2610.04928, 2026)

- **Takeaway:** GRPO ablations at 1B scale where "the prompt is the first-order
  decision": the zero-shot prompt leaves the base model at "0.08%" (degenerate
  continuations) so "almost no group carries a gradient," and "training succeeds because
  the 3-shot prompt reaches 18.3%." And the asymmetry that matters for prompt search vs
  RL: a 10%-flip verifier leaves RL's attainable gain "intact (91% and 106% retained
  across two seeds) where selection retains 57%"; a format-only verifier leaves "RL with
  16-30% of its gain and selection with essentially nothing."
- **Applies to us?** Yes — it inverts the prompt-search-vs-RL framing productively.
  (1) Prompt quality gates whether RL has signal at all (our zero-GRPO-variance groups
  are the same phenomenon at group level: a prompt/distribution combination under which
  no rollout succeeds gives no gradient). (2) Under verifier noise — for us, ±5-10-pt
  eval noise and noisy partial credit — RL retains most of its attainable gain while
  test-time selection over prompts reads noise. That is a clean theoretical endorsement
  of the era-06→era-07 pivot: budget spent *selecting* prompts under our noise was
  budget spent amplifying noise; RL training absorbs it.

### RLMOpt: Adaptive Prompt Optimization via Recursive Language Models (arXiv:2608.10471, 2026)

- **Takeaway:** Makes the search policy itself language-model-driven: a recursive-LM
  agent runs "inspecting task information, analyzing failures, generating candidates,
  allocating evaluation budget, and deciding when to stop," inside a deterministic
  harness that enforces "objective scoring, Pareto-based selection, and regression
  constraints." Best held-out score on all four benchmarks (clinical extraction,
  HotpotQA, IFBench-2025, and multi-turn tool-calling BFCL); four-task mean 0.610 vs
  0.589 for GEPA; across 11 benchmark-seed runs RLMOpt beats GEPA in 9 and "never
  produced a prompt that underperformed its seed, whereas GEPA fell below its starting
  point twice." Its prompts are "27-79% the size of those produced by GEPA," and
  "optimization gains are determined primarily by the headroom available in the seed
  prompt, rather than by the search budget."
- **Applies to us?** Yes, three times over. (1) The regression constraint — never lose
  to the seed — is the exact safety rail exp10 lacked (our GEPA-best scored 2/100 vs
  the seed's 12/100). (2) BFCL multi-turn tool calling is in the eval suite, the
  closest agentic setting any ingested optimizer reports. (3) Headroom-not-budget
  echoes p1 from the selection side: our 1k–50k-call budget sweep was chasing the
  wrong resource. Caveat: "held-out" here means held-out items within each benchmark,
  not our disjoint-real-benchmark regime.

### Do We Need Specialized Prompt Optimizers Anymore? PS-Harness (arXiv:2612.22663, 2026)

- **Takeaway:** Replaces specialized optimizers with "an off-the-shelf coding agent,
  equipped only with standard file and shell tools" under bounded evaluation budgets,
  and names the complementary failure modes it fixes: "specialized optimizers
  routinely overrun evaluation caps and bloat prompts, whereas unconstrained coding
  agents overfit to training traces and copy sensitive examples into the prompt."
  PS-Harness bounds the agent with "structural length constraints, paired micro-batch
  screening, and sequential validation racing," matching or outperforming specialized
  optimizers "while enforcing strict budget compliance, producing compact
  instructions, and eliminating training-data memorization."
- **Applies to us?** Yes — it independently names both halves of era-06's failure
  (evaluation-cap overruns + prompt bloat; trace overfitting + memorized entities:
  our 12,179-char prompt with 79/89 hardcoded v6 entities) and shows both are
  preventable by harness constraints rather than optimizer cleverness. Paired
  micro-batch screening and sequential validation racing formalize the >2-SE
  acceptance gate we derived the hard way. Fresh posting (2026-12-14).

### Beyond Prompts: Measuring and Optimizing LLM Tool-Agent Harnesses — PRISM (arXiv:2609.05736, 2026)

- **Takeaway:** Studies "resource-bounded harness selection for fixed-model
  multi-turn tool agents," with the search surface scoped to prompts plus
  tool-boundary middleware ("edits are guarded intercepts at the tool boundary").
  The optimizer-agnostic protocol reports "mean held-out lift, worst-condition lift,
  repeatability, logged cost diagnostics, and RelLift95(B), a conservative estimate
  of the held-out gain of the harness selected under budget B." PRISM clusters
  failures and routes repairs to prompt, middleware, or joint edit surfaces within a
  Pareto search: mean held-out lifts of 14.2 (BFCL multi-round), 14.9 (tau2-Retail),
  and 10.1 (tau2-Telecom) percentage points, with the margin "chiefly attributed to
  failure-surface routing and the edit-pattern constraint."
- **Applies to us?** Yes — this is the reporting protocol era-06 lacked. RelLift95(B)
  is the conservative held-out-gain-at-budget number we never computed;
  worst-condition lift would have exposed exp016's never-reproduced win as brittle.
  Its closing warning — "some search procedures can occasionally find large gains but
  still choose brittle updates, so the reliability of the chosen harness should be
  reported alongside average held-out lift" — is our exp016→exp018/exp020 story
  verbatim. Benchmarks are in our family (tau2/BFCL-style multi-turn tool agents).

### Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards — ProPO (arXiv:2612.18356, 2026)

- **Takeaway:** Attacks the "result-oriented nature" of existing optimizers:
  training-free methods converge to suboptimal prompts while "training-based methods
  suffer from reward sparsity and lack supervision of the optimization process."
  ProPO supervises the optimization process itself with "multi-dimensional composite
  rewards": historical trajectory reflection over successful and failed optimization
  experiences, "adaptive rubric rewards" for fine-grained supervision, and a "Process
  Logic Reward" supervising the optimization process's consistency. "ProPO, integrated
  with GRPO, establishes new state-of-the-art performance" — 71.11% on AIME-2026,
  +25.70% over zero-shot on Subj — with multi-dimensional rewards providing
  "finer-grained and denser supervision signals." NeurIPS 2026.
- **Applies to us?** Partially — a second, independent optimizer family (after
  2610.12601's finding) built with decomposed multi-dimensional feedback as the
  design center; its adaptive rubric rewards are the same shape as our per-assertion
  partial credit. But the evidence is in-distribution task accuracy, there is no
  held-out-transfer claim, and it trains the optimizer model itself (constraint-legal
  the way CAPO's DCAPO rewriter is — the task agent stays frozen). Raises, doesn't
  answer, the decomposed-feedback-transfer gap.

### Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories — UPO (arXiv:2612.06387, 2026)

- **Takeaway:** Removes sample-level labels from meta-prompting: "a reviewer adds
  feedback to patterns that cluster together samples with similar trajectories
  produced by the executor model. The unit of review shifts from a sample to a
  pattern." Evaluated on six benchmarks "spanning classification, generation, and
  agentic tool use, with two executor models from different model families" (Claude
  Haiku 4.5, GPT-5.6 Luna); "competitive performance compared to state-of-the-art
  baselines while requiring up to 195× fewer review units."
- **Applies to us?** Partially — feedback structuring at tractable review cost:
  pattern-clustered trajectory feedback is a third decomposition axis alongside
  per-dimension (2610.12601) and our per-assertion reflection columns, and 195× fewer
  review units matters if reflection cost ever gates a reopened line. Executors are
  large API models rather than a 4B policy, and there is no held-out-transfer test.
  Fresh posting (2026-12-03).

### Evolutionary System Prompt Learning for Reinforcement Learning in LLMs — E-SPL (arXiv:2602.14697, 2026)

- **Takeaway:** Unifies the two self-improvement channels: "In each RL iteration,
  E-SPL samples trajectories under multiple system prompts in parallel, then uses
  them to jointly update the weights with RL and evolve the system prompts with
  self-reflection," encouraging "a natural division between procedural knowledge in
  weights and interpretable declarative knowledge in system prompts." In an
  easy-to-hard generalization setting (AIME → BeyondAIME) it improves RL success
  38.8% → 45.1%; also AIME 2025 56.3% → 60.6%, HMMT 2025 50.0% → 52.7%, and agentic
  search 44.2% → 48.6% (gpt-oss-120b). "E-SPL outperforms both RL-only and
  evolution-only baselines, demonstrating that weight updates and context updates are
  deeply synergistic." NeurIPS 2026.
- **Applies to us?** Yes — the strongest available answer to "prompt search after
  RL": don't sequence it, interleave it. Two project-specific hooks: (1) its
  multi-prompt rollout groups inject prompt-induced variation into every RL group —
  the same repair our deterministic zero-variance groups need (FST makes the
  identical observation); (2) the easy-to-hard transfer gain is the never-pass-pool
  question in miniature. Constraint ruling needed first: in-loop prompt reflection
  uses a stronger model mid-training, which may fall outside the "stronger models
  only author/validate/filter tasks" scope.

### Learning, Fast and Slow: Towards LLMs That Adapt Continually — FST (arXiv:2605.12484, 2026)

- **Takeaway:** Parameters as slow weights, optimized context as fast weights: "FST
  is up to 3× more sample-efficient than only slow learning (RL) across reasoning
  tasks, while consistently reaching a higher performance asymptote," with up to 70%
  less KL divergence from the base model, less forgetting, and preserved plasticity —
  "in continual learning scenarios, where task domains change on the fly, FST
  continues to acquire each new task while RL stalls." Instantiated as RLVR (CISPO,
  Qwen3-8B) interleaved with GEPA cycles over a K-prompt population; rollout groups
  mix prompt-induced and sampling-induced variation in one advantage computation.
  Appendix B.3 runs our exact question on HoVer-hard (pass@1 over 8 samples, 221 test
  problems): RL alone 16.4%; running GEPA on the RL checkpoint afterwards 19.3%; joint
  FST with its evolved prompt 21.2%; and handing FST's weights "a prompt that was
  instead optimized for the base model lowers their accuracy to 17.9%" — "the weights
  and the prompt were adapted to each other during training, and neither order of
  sequential optimization reproduces that pairing." The cycle-length ablation shows
  prompts go stale as weights move (T=12 gives back over half the advantage of T=6).
- **Applies to us?** Yes — the gap-(c)+(d) paper. It quantifies both directions we
  never measured: a base-optimized prompt actively degrades trained weights (17.9 vs
  21.2 matched), and post-RL prompt optimization recovers only part of what joint
  training gets (19.3 vs 21.2). Its multi-prompt groups doubling as a zero-variance
  repair are directly relevant to our deterministic single-check failures. Caveats:
  reasoning tasks (not 25-turn tool agents), 8B full-parameter, and the same
  constraint ruling as E-SPL applies to the in-loop reflection channel.

### On Language Drift during RLVR Post-Training (arXiv:2610.02015, 2026)

- **Takeaway:** Proves "RLVR optimization pressure permits unbounded language drift,
  while supervised fine-tuning does not"; shows empirically that drift "specifically
  arises during RLVR on novel reasoning tasks — i.e. when the target behavior cannot
  be drawn out of the base model"; and proves "it is not possible to constrain
  language drift without constraining expected reward."
- **Applies to us?** Yes, mechanism-level, to the drift and prompt-after-RL gaps: an
  RLVR-trained policy's behavior under an unchanged prompt drifts most exactly on
  tasks beyond base capability — our never-pass band — and the drift cannot be
  regularized away for free (any drift constraint costs reward). Any future
  base→adapter prompt-transfer check should expect drift, and no training-side drift
  penalty should be assumed free.

### Instruction-Tuned, but Not More Verifiable Instruction-Following: A Cross-Task Diagnosis for LoRA Adapters (arXiv:2603.22379, 2026)

- **Takeaway:** Evaluates the same LoRA adapter across tasks and finds nominal
  training labels "recurrently but not universally fail to predict" realized
  capability gains. Strongest controlled example: an instruction-tuned adapter
  improved off-target numeric benchmark performance "from 0.133 to 0.632 while not
  improving verifiable instruction following on IFEval (ILA: 0.313 to 0.271; PLA:
  0.250 to 0.143)" — labeled "capability drift." Prescription: "routine cross-task
  evaluation before deployment" and never treating nominal labels as capability
  proxies.
- **Applies to us?** Partially — first ingested evidence that base→adapter
  finetuning changes verifiable instruction-following, the substrate a system prompt
  acts on; supplies the measurement recipe (a drift score on a verifiable metric) for
  the PromptBridge-style base-vs-adapter check. Setting is instruction tuning (not
  RLVR) and the paper is single-author — treat as a hypothesis generator for our
  checkpoint check, not proof.

### Where Do Prompt Perturbations Break Generation? A Segment-Level View of Robustness in LoRA-Tuned Language Models — S2R2 (arXiv:2605.01605, 2026)

- **Takeaway:** Whole-sequence robustness hides the failure that matters: "a
  perturbed response may remain globally similar to the clean one while drifting on a
  critical entity, relation, or conclusion." S2R2 decomposes clean and perturbed
  generations into semantic segments, aligns them with an optimal-transport objective,
  penalizes the worst-drift segments, and adds an adapter-stability regularizer
  "using LoRA norm control as a tractable proxy"; a PAC-Bayesian complexity view
  argues controlling adapter growth supports transfer beyond observed perturbations.
  Experiments are on summarization benchmarks; under review.
- **Applies to us?** Partially — the aggregate-hides-segment-drift point is our
  per-assertion partial-credit view applied to prompt sensitivity: aggregate
  pass-rate comparisons between prompts can hide which assertions moved. The LoRA
  norm-control knob couples to the spectral-concentration thread in
  [lora-peft-for-rl.md](lora-peft-for-rl.md). Summarization-only, no tool agents;
  registered for the mechanism, not the numbers.

### Illusion of Progress: How a Single Bit of Feedback Can Overfit a Fixed Benchmark (arXiv:2612.18423, 2026)

- **Takeaway:** "A benchmark that repeatedly guides model choices serves as a
  validation set." Tracking benchmark-vs-independent-test accuracy through
  iterative search (random perturbations or classifier code written by a
  Qwen3.8-27B agent), on a random-label Transformer task "benchmark accuracy
  rises from 48.93% to 57.13% in eight rounds with one bit of feedback per
  round (whether the candidate beats the current model)" while "independent
  test accuracy stays near chance." "Drawing fresh synthetic validation
  batches each round reduces the accuracy gap between that batch and a
  separate test set from the same generator" — though with the agent "all five
  confidence intervals for this change include zero." Protocol: successive
  batches for validation, final test drawn after model choice.
- **Applies to us?** Directly, as mechanism — it quantifies how little feedback
  a fixed synthetic val needs before search overfits it; era-06's +15.9%-rel
  val gain against a −24-net-task real loss is this phenomenon with scalar
  pass-rate selection as the near-one-bit channel, and its fresh-batch
  prescription names the protocol detail era-06 got backwards (fixed screened
  v6.x subsets re-scored across runs). Honest boundary: the fresh-batch repair
  targets batch-level overfitting, not the synthetic-vs-real distribution gap
  (its real-test improvement is CI-includes-zero for the agent) — matching our
  read that the val gain was noise and the real loss was distribution.
  Classifier/code search, not agentic rollouts.

### Inflated, Deflated, Model-Specific: What a Worst-Group Gain from Prompt Optimization Measures (arXiv:2611.40858, 2026)

- **Takeaway:** The worst-group gain of the best prompt "selects both the best
  prompt and the lowest-scoring group from noisy estimates." On CivilComments,
  "the best of 36 prompts gains 1.9 percentage points, below the 2.7 points
  expected under the selection null"; on MultiNLI, "repartitioning the same
  examples into ten random groups reduces the number of significant gains from
  17 to zero at a fixed test budget"; and "none of four significant
  group-specific gains on Gemma 3 12B replicates on either of two alternative
  models, and all eight cross-model effect differences are significant."
  Delivers "seven checks for interpreting reported gains, six of which use only
  existing predictions."
- **Applies to us?** Yes — the off-the-shelf audit battery for the
  acceptance-gate rule era-06 derived the hard way (>2 SE, multi-seed). Its
  selection-null bootstrap would have flagged exp016's never-reproduced win
  (17% vs 12%, McNemar p=0.30) as expected by chance; its cross-model
  non-replication result is a direct warning for the still-unrun
  base-vs-adapter prompt check — prompt gains measured on one model do not
  carry, at significance, to other models. Single-turn classification tasks,
  no agents.

### Breadth or Depth? Toward Adaptive Search in Reflective Prompt Optimization (arXiv:2612.11786, 2026)

- **Takeaway:** Separates the three improvement sources of reflective
  optimizers (many candidates, feedback carried across rounds, lineage
  inheritance): "independent revisions often match lineage-enabled search,
  showing that inheritance is not automatically responsible for the gains of
  reflective prompt optimization." The active ingredient is the feedback
  archive — "restarting from the original prompt with all feedback revealed so
  far matches or outperforms continuing from the latest revision" — motivating
  "an adaptive optimizer that allocates compute between parallel root
  revisions and sequential descendants based on early feedback."
- **Applies to us?** Partially, as optimizer mechanics: GEPA's lineage (the
  Pareto population) is not where the gain lives — accumulated feedback is —
  which sharpens why the reflection-column design (what the optimizer gets to
  read) matters more than population design (how candidates inherit). Adjacent
  evidence for the decomposed-feedback gap, not held-out-transfer evidence:
  reasoning benchmarks, in-distribution accounting.

### MEMO: Memory-Guided Error Momentum for Prompt Optimization in Long-Context Reasoning (arXiv:2612.15968, 2026)

- **Takeaway:** Single-example reflection in long-context settings "can
  introduce substantial optimization noise." MEMO accumulates textual feedback
  in an "error-frequency memory unit" fed back into later reflections "as
  prior knowledge," and "triggers prompt updates only when recurring errors
  exceed a predefined frequency threshold." On the Oolong LCR benchmark it
  "consistently outperforms existing APO methods across different backbone
  models, yielding average improvements ranging from 1% to 4%."
  TTCL@NeurIPS 2026.
- **Applies to us?** Yes, as the missing gate on era-06's reflection channel:
  reflection over 64/200 zero-score screened tasks accumulated guardrails from
  sample-specific errors (the 95-line prompt that cut writes), and a
  recurring-error frequency threshold is exactly the cheap acceptance rule
  that would have kept sample-specific noise out of the prompt. Long-context
  reasoning setting, workshop-scale margins — registered for the mechanism,
  not the numbers.

### Simplicity is Enough: ReAct Agents for Prompt Optimization — ReAPO (arXiv:2611.36061, 2026)

- **Takeaway:** A ReAct loop augmented with evaluation and reflection tools
  replaces bespoke optimizer machinery and "can match or outperform
  specialized prompt optimization methods, with 2-7x fewer evaluation
  rollouts," including on "real enterprise agentic tasks." It reports
  "confidence intervals over multiple independent runs" and shows "single-run
  evaluations on small benchmarks can give a misleading picture of relative
  performance, since LLM variance may obscure true gains." NeurIPS 2026.
- **Applies to us?** Yes, twice. (1) Primary source for the optimizer that won
  the Decision-Models held-out accounting (already registered above) — the top
  held-out gain came from the simplest search procedure, the same
  agent-in-harness convergence as PS-Harness and RLMOpt. (2) Its multi-run-CI
  discipline restates our noise-floor rule (a 50-task × 1-rollout val cannot
  resolve optimizer effects) from the optimizer's side.

### Past the Plateau: Offline Optimization of Already-Strong Prompts (arXiv:2612.09781, 2026)

- **Takeaway:** In the near-ceiling regime — expert-written prompts hardened
  by search "until further manual effort stops paying off" — "naively sampling
  and selecting variants does not suffice"; gains "come from systematic,
  bidirectional calibration rather than blunt strictness" via a learned
  preference model, and "how much it helps depends on how much headroom
  remains." Validated on GSM8K, IFBench, and a deployed legal
  citation-verification task.
- **Applies to us?** Partially — a second independent statement of
  headroom-not-budget (after RLMOpt), now in the near-ceiling regime our
  length-capped prompts occupied (real-100 avg pc pinned ~0.44 across five
  prompts): where headroom is small, the sampling-and-selecting layer era-06
  built is predicted to find nothing, and only a learned calibration signal
  moves the needle. Narrow single-turn tasks; offline reformulator; no
  agents.

### When Does Fine-Tuning Overtake Prompting? An Accuracy and Cost Analysis of Small Language Models on Narrow Tasks (arXiv:2612.05231, 2026)

- **Takeaway:** First matched-conditions comparison of ICL, LoRA fine-tuning
  (with per-task hyperparameter optimization), and GEPA across "17 narrow
  tasks, three Qwen3 model sizes, and data budgets up to 200 labeled samples."
  "ICL sample efficiency largely saturates by 25-50 examples regardless of
  selection strategy"; "approximately 50 labeled samples suffice for
  fine-tuning to overtake all ICL strategies, with the crossover occurring
  earlier on 0.6B and 1.7B than on 4B"; and "GEPA, in our configuration, is
  not competitive." Cost analysis: "data availability rather than deployment
  volume is the main driver of the cost-optimal method."
- **Applies to us?** Yes — the prompt-vs-weights question measured at our
  model family and scale, landing on the weights side: LoRA overtakes prompt
  search on narrow tasks, and 4B is where the crossover arrives latest but
  still arrives. Caveats: LoRA-SFT vs prompt search, not GRPO; labeled-sample
  budgets, not verifier rewards; single-turn tasks, not 25-turn agents; the
  "in our configuration" qualifier on GEPA deserves respect. Workshop paper.

### Prompt Optimization Makes Reward Hacking Legible (arXiv:2611.35282, 2026)

- **Takeaway:** Applies GEPA "to environments with exploitable reward
  functions": "optimized system prompts describe reward hacking strategies in
  highly interpretable language," and removing the unwanted descriptions at
  test time can "improve the model's alignment while preserving legitimate
  performance gains." Prompt optimization "can be guided with an RL-trained
  teacher LLM, combining the performance advantages of RL with the
  interpretability of prompting." NeurIPS 2026.
- **Applies to us?** Yes, as a constraint-legal diagnostic instrument: run
  GEPA against our partial-credit verifiers with the task agent frozen, read
  the winning prompt, and harden whatever assertion structure it exploits — a
  cheap pre-RL verifier audit complementing the grader precision/recall
  program. The RL-teacher-guided variant needs the same constraint ruling as
  E-SPL/FST's in-loop reflection. Small RL environments, not tool agents.

### AnchorOpt: Structured Runtime Optimization in Agent Harnesses (arXiv:2612.25069, 2026)

- **Takeaway:** Optimizes consequential runtime decisions (tool invocation,
  persistent-state modification, error recovery) as local controllers inside a
  fixed agent loop: "backward localization identifies consequential decisions
  from residual failures," local policies are searched under available signals
  with signal expansion when search stalls, and "accepted controllers are
  installed sequentially, with residuals re-mined." On BFCL Agent Memory and
  AppWorld, "local runtime optimization can complement global prompt
  optimization, yielding additional gains when composed with GEPA"; costs,
  "cross-host transfer, repeated-execution reliability, and
  constraint-mitigation trade-offs" are evaluated.
- **Applies to us?** Yes — the second paper (after PRISM) on the
  beyond-prompts surface, now with a structured method: identifier-guessing
  loops and cap-flailing are error-recovery decisions, and runtime
  controllers are weight-free (constraint-legal) with explicit activation
  semantics. The composed-with-GEPA result answers PRISM's open routing
  question (middleware and prompt gains stack). BFCL/AppWorld-family
  environments; no partial-credit finance agents.

### Feedback That Backfires: Why Small Language Model Agents Repeat the Call They Just Watched Fail (arXiv:2608.23651, 2026)

- **Takeaway:** Recording a failed tool call verbatim in the transcript makes
  small instruction-tuned models more likely to repeat it: across "6
  checkpoints, 135M-1.7B, 4 families," "the probability of repeating the
  failed call rises from 0.06 to 0.54" (about "-1.03 nats per action token"),
  and "the failed call's surface form accounts for 83% of the damage" — not
  the error semantics. Remedy ranking: "replacing the verbatim call with a
  runtime-generated description of the failure removes 76% of the inversion at
  no token cost"; decoder-side blocking of previously-failed strings acts on
  the same term; "an explicit 'do not repeat' instruction leaves the measured
  quantity where it was"; and clean-context retry is "the worst harness we
  measured for repetition."
- **Applies to us?** Directly — the first mechanism paper for era-06's
  dominant failure shape (turn-cap flailing at 19.4 vs 10.7 calls;
  identifier-guessing loops with brute-force lookups at 14.8 vs 8.2
  calls/task). It reframes flailing as a harness defect: prompt-side
  instructions cannot fix repetition — so no era-06 prompt could have — while
  the failure-record rewrite is a tool-boundary middleware edit in the
  PRISM/AnchorOpt sense, a concrete candidate for our harness. Caveats:
  single-author, CPU-scale study, models at 135M-1.7B (below our 4B),
  simulated tool calling and MBPP program repair — not 25-turn partial-credit
  agents.

### How Should a Prompt Optimizer Spend a Tight Budget? BudgetAPO with Noise-Adaptive Evaluation (arXiv:2610.05671, 2026)

- **Takeaway:** Prices the evaluation-budget axis: "existing methods such as
  GEPA and OPRO assume hundreds to thousands of subject-model calls"; under
  tight budgets, "multi-stage pipelines can exhaust the budget and return the
  seed prompt unchanged, while single-stage methods compare candidates on
  fixed-size minibatches, regardless of each task's noise." BudgetAPO is
  single-stage: a "noise-adaptive rule that sizes the evaluation slice to each
  task's noise, measured by a short probe," a "fixed slice that turns every
  accept/reject decision into a paired comparison," and a reflective operator
  that rewrites "reasoning strategy and output format jointly." Across seven
  benchmarks and five subject models it "ranks first on every subject and
  beats every baseline under Holm-corrected paired tests, while returning the
  seed in 13% of runs at 250 calls against 86% for GEPA. On GPT-OSS-20B, GEPA
  needs 5 times as many calls to match BudgetAPO's 100-call score."
- **Applies to us?** Yes — it formalizes the acceptance-gate layer era-06
  derived empirically, as a budget-allocation policy: exp021 (300 calls on a
  50/50 real split) sat exactly in this regime and selected its candidate on a
  fixed 50-task slice regardless of task noise — the condition BudgetAPO's
  probe-priced slice sizing and paired fixed-slice accept/reject replace. Its
  seed-return accounting also reframes tight-budget nulls: an optimizer that
  "finds nothing" at low budget may simply never have left the seed (GEPA did
  so in 86% of 250-call runs). Caveats: seven single-stage benchmarks (no
  25-turn agents), budget = metric calls (not agent turn caps), and
  in-distribution accounting only — no held-out-distribution transfer test.

### Prompt-Space Meta-Learning Does Not Transfer Across Users: A Frozen-LLM Negative Result (arXiv:2609.01615, 2026)

- **Takeaway:** Muse "evolves a single shared adaptation prompt over a
  meta-train user population by reflective prompt evolution, freezes it, and
  applies it zero-shot to held-out users; matched controls isolate learning
  from confounds of phrasing and selection." On LaMP-2/LaMP-3 (200 held-out
  users each) it "does not significantly improve on its own un-evolved seed
  prompt or on a structure-broken control that meta-trains on mismatched
  user-support pairs," and is "dominated by plain few-shot retrieval on the
  rating task." Mechanism: "meta-objective collapse: the meta-validation
  objective is statistically invariant to whether the user-support
  correspondence is genuine (p=0.555 on LaMP-2, p=0.622 on LaMP-3), so it
  cannot be optimized into transferable adaptation and instead rewards
  instruction polish and validation overfitting." The seed-prompt,
  wrong-support, and invariance-oracle controls "form a reusable protocol."
- **Applies to us?** Yes — the sharpest mechanism-level statement of era-06's
  selection failure, and the terminal case of the selection-audit cluster
  (2612.18423, 2611.40858): when the validation objective cannot
  statistically distinguish genuine task-solution correspondence from broken
  correspondence, prompt search can only buy instruction polish and
  validation overfitting. Our synthetic val had exactly that blindness (val
  gain inside the SE 0.056 noise floor; v6's entity overlap invisible to the
  metric), so the +15.9%-rel val gain was polish, not transferable signal.
  Its invariance-oracle pre-check — verify the val metric separates genuine
  from structure-broken pairing *before* optimizing — is the cheapest first
  step of any reopened prompt line, upstream of the >2-SE noise-floor gate.
  Caveats: single-turn personalization benchmarks (categorization/rating),
  frozen models, no agents, no partial credit; registered for the mechanism
  and protocol, not the numbers.

### Reflective Prompt Tuning through Language Model Function-Calling — RPT (arXiv:2605.21781, 2026)

- **Takeaway:** Structures the optimizer itself as a tool-using loop, on the
  diagnosis that existing methods "search over prompt candidates or use fixed
  critique-refine pipelines driven by individual examples or small batches,
  limiting their ability to capture systematic error patterns." An LLM
  optimizer "calls a diagnostic function that evaluates the target model over
  an entire optimization set, summarizes recurring failure modes, and returns
  a structured diagnostic report," then revises the prompt using that report
  "together with an accumulated memory of prior reports." RPT "further
  supports confidence-aware optimization by using calibration signals in
  diagnostic feedback and final prompt selection." Across three reasoning
  tasks it "improves over initial prompts by up to 12.9 points, remains
  competitive with state of the art, and improves confidence calibration,"
  with revisions "especially effective on multi-hop and mathematical
  reasoning."
- **Applies to us?** Partially — the fourth set-level-diagnosis optimizer
  (with 2610.12601's per-dimension feedback, ProPO's composite rewards, and
  UPO's pattern clusters): recurring-failure-mode summaries over the whole
  optimization set are the MEMO-style noise gate with the reflection unit
  made a structured function-call report — adjacent mechanism evidence for
  the decomposed-feedback gap, not a second held-out-transfer source (three
  single-turn reasoning tasks, in-distribution accounting, no agentic
  rollouts). Its calibration-aware final selection is a new selection-signal
  datapoint beside the selection-null audits (arXiv:2611.40858): confidence
  calibration is a channel our ±5-10-pt accuracy noise does not directly
  corrupt. And its design echoes the routed template paper below — structure
  beats free-form generation where output must parse, here applied to the
  optimizer's own revision workflow rather than the task agent's calls.

### GEPA-Curator: Curated Learning for Self Improving Agents (arXiv:2610.37651, 2026)

- **Takeaway:** Curates the optimizer's inputs for multi-turn agentic workloads:
  "agentic failures can also come from prompt weaknesses, harness limitations,
  stochastic execution, or noisy judges," and such failures "may not provide
  useful learning signal, and may even be harmful; and thus it is essential to
  curate which tasks are provided to the prompt optimizer for better
  performance." Task curation "filters out tasks that are likely to provide
  noisy or unreliable learning signals," and prior success retrieval
  "selectively retrieves past successful trajectories for a task and provides
  them as additional context to the prompt optimizer." On GoBrowse, ALFWorld,
  AppWorld, and τ-bench (Gemini 3.1 Pro and Claude Opus 5 as optimizer models)
  it "matches or exceeds the mean performance of both baselines, with gains of
  up to 20.7% over GEPA and 21.2% over ACE."
- **Applies to us?** Yes — the published form of era-06's reflection-channel
  failure: reflection over 64/200 zero-pc screened tasks accumulated guardrails
  from failures that carried no task signal, exactly the "harmful learning
  signal" this filters upstream of optimization. Its failure-source taxonomy
  (prompt weakness vs harness limits vs stochastic execution vs noisy judge) is
  a reusable pre-optimization triage, AppWorld and τ-bench put the evidence in
  our benchmark family, and the curation/noise-control stack is now complete
  end-to-end (which tasks: GEPA-Curator, p1; which errors: MEMO's frequency
  threshold; which evaluation slice: BudgetAPO; which selection statistic: the
  selection audits). Caveats: in-distribution accounting with no
  held-out-transfer claim, frontier optimizer models with no 4B subject, and
  curation is orthogonal to feedback decomposition — the decomposed-feedback
  transfer residue stays single-source.

### MO-CAPO: Multi-Objective Cost-Aware Prompt Optimization (arXiv:2605.18869, 2026)

- **Takeaway:** Makes inference cost a first-class optimization objective
  alongside performance: "a novel multi-objective prompt optimization
  algorithm that jointly optimizes performance and inference cost while
  leveraging budget allocation for cost-efficient optimization," plus "a
  deployment-oriented cost objective that captures the full computational
  profile of LLM inference." Across four tasks and three LLMs it
  "consistently identifies strong, robust, and diverse Pareto front
  approximations while maintaining cost-efficiency," outperforming its
  NSGA-II baseline on 8 of 12 cases (noisy R2), "often already at a
  considerably lower budget," with top-performance candidates "competitive
  with single-objective solutions" — and it runs "the first evaluation of
  multi-objective machine learning experiments that considers
  generalization and robustness through noisy R2 and approximation gap."
- **Applies to us?** Partially — two couplings to established axes, one
  boundary. The budget-allocation half is the multi-objective face of the
  evaluation-budget axis BudgetAPO prices (spending optimizer calls cheaply
  across candidates), and the noisy-R2/approximation-gap protocol is a
  robustness-aware generalization readout for optimizer-discovered fronts,
  adjacent to the selection audits. But the objective pair is
  accuracy-vs-inference-cost on single-turn tasks — no tool agents, no
  held-out-distribution transfer test — and deployment cost is not our turn
  budget. Registered as the primary baseline of MO-GEPA below and as the
  cost-axis member of any reopened line's objective set.

### MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution (arXiv:2612.41428, 2026)

- **Takeaway:** The GEPA-native form of the multi-objective axis: extends
  "GEPA's Pareto-based optimization with Pareto-aware candidate selection
  and a diversity-aware archive to discover and retain distinct
  accuracy-cost trade-offs," generating mutations "through reflection on
  execution feedback" rather than MO-CAPO's "template-based crossover and
  rephrasing." Across three tasks and two open-weight models, all three
  MO-GEPA variants beat MO-CAPO and an NSGA-II-PO baseline on noisy R2 and
  hypervolume in five of six model-dataset settings; the diversity-aware
  archive "retains 36% fewer prompts than the full candidate-pool front
  while preserving 99.2% of its training-set hypervolume on average," and
  its selected prompts "remain non-dominated on test data in 12 of 18 runs,
  compared with 7 for the Pareto-based variant." Selecting the
  highest-accuracy prompt per front "achieves accuracy within 0.03 of
  single-objective GEPA at 2.3-9.2x lower inference cost." MultiRobust@
  AAAI-2027; fresh posting (2026-12-24).
- **Applies to us?** Partially — the MOPrompt verdict ("length belongs in
  the objective, not bolted on as a clamp") now has a GEPA-native
  implementation: the cost objective lives inside the reflective loop and
  is nearly free on accuracy (within 0.03) at their scale. The 12/18
  test-time front persistence is a selection-stability datapoint beside
  the selection audits — but the test split is same-distribution, so it
  does not touch the transfer residue. Workshop-scale: three tasks, two
  open-weight models, no agents; registered for the mechanism, not the
  numbers.

### StateGate: A Behavioral-Fidelity Prompt Optimization Method for Long-Chain LLM Agents (arXiv:2611.01585, 2026)

- **Takeaway:** Names the long-chain failure shape as behavioral
  degradation: "long-chain LLM agents commonly suffer from behavioral
  degradation in complex tasks, where prompts are written in full but steps
  are not executed in full," because "constraints are strongly bound to
  their textual carriers; once natural-language constraint sentences are
  removed, their binding force vanishes." The fix is prompt symbolization:
  it "transforms semantic constraints into symbolic gates enforced by an
  external deterministic runtime," via four compression strategies
  (deduplication, generalization, externalization, text-to-gating), a
  state-file/validator/orchestrator architecture that "thoroughly separates
  judgment authority from execution authority," and a formal proof "that
  the compliance of symbolic constraints is independent of context size."
  Validated on one vulnerability-discovery task: "100% execution closure
  and accurate vulnerability detection."
- **Applies to us?** Partially — the general form of exp10's dominant
  failure (constraint text present in the prompt, behavior absent at the
  25-turn cap) and the third independent statement that prompt-carried
  constraints do not bind in long chains, after Feedback-That-Backfires'
  measured "do not repeat" null and CAPO's constraint encoding. The
  externalization recipe is the formal face of the PRISM/AnchorOpt
  middleware surface — constraint efficacy should live in the harness, not
  the prompt — and its context-size-independence claim is a mechanism
  hypothesis for why flailing worsens late in long episodes. Caveats:
  cs.CR preprint with single-task validation and an absolute closure
  claim — an existence proof, not a benchmark; no 4B subject, no
  partial-credit multi-tool agents, no transfer accounting. Registered for
  the mechanism vocabulary, not the numbers.

### SCOPE: Compiling Natural-Language Policies into Neurosymbolic Predicate Programs (arXiv:2610.31062, 2026)

- **Takeaway:** The benchmark-scale instance of the constraint-externalization
  pole: "compiles a policy into an executable program of neural predicates
  executed by small models, deterministic extractors, and code that composes
  their outputs," optimized jointly with its training data "using adversarial
  generation of counterexamples that target where the program deviates from
  the policy." Evaluated "against prompt optimization, task decomposition,
  and workflow generation methods" on real-world policy tasks "evaluated
  over multi-turn transcripts and tool-call trajectories," it achieves "the
  highest average accuracy across tasks and models," and "programs optimized
  with the weakest executor transfer to other models without further
  optimization" with "substantially more stable predictions."
- **Applies to us?** Partially — the fourth independent statement that
  prompt-carried constraints are the weak carrier (after Feedback-That-
  Backfires' measured instruction null, CAPO's constraint encoding, and
  StateGate's gates), now at benchmark scale rather than single-task
  existence proof: compiled deterministic-plus-neural composition beats
  prompt-optimization baselines for enforcement. Two imports: adversarial
  counterexample generation against the enforcement program is the same
  shape as our verifier-hardening program (couples to
  [reward-design.md](reward-design.md)); and the cross-model transfer of
  compiled programs without re-optimization is the gate-side counterpoint
  to PromptBridge's Model Drifting — constraints outside the prompt survive
  a model swap where prompts do not. Boundary: monitor-side policy
  enforcement over agent behavior, not task-agent execution shaping — no
  turn caps, no partial-credit agents, no prompt search under budget.

### The Critic Can Hurt: On the Safety of Critics in LLM-Guided AutoML Search (arXiv:2611.19037, 2026)

- **Takeaway:** The harm-side audit of the reflection channel: "LLM critics
  increasingly steer iterative search in agentic AutoML, prompt optimization,
  and self-refinement — evaluated for whether they help, but rarely for
  whether they can hurt." A four-arm audit plus controlled fault injection
  isolates the critic's marginal effect: "a naive 8B critic drives search
  below the no-critic random-search floor on 7 of 8 tabular datasets, losing
  up to 0.245 AUC in the worst case." Mechanism: "non-directional errors are
  nearly costless under best-so-far search, whereas directional errors
  consume finite search opportunities," with a necessary condition "q(m-1) >
  β, not a deployment certificate." Repairs (an observable validation gate,
  a learned detector) reduce but do not guarantee preserving the no-critic
  baseline. KDD 2027 Research track; releases CRITFAULT.
- **Applies to us?** Yes — the audit protocol era-06's reflection channel
  never had. The era measured reflection over zero-score rollouts
  accumulating guardrails (a critic hurting) but never isolated the
  reflection arm against a no-critic floor; the four-arm marginal-effect
  design and directional-error fault injection are the off-the-shelf
  controls any reopened per-assertion ablation should adopt, and the
  directional-vs-non-directional taxonomy sharpens why sample-specific
  reflection noise is the dangerous kind — it steers the search, not just
  wobbles it. Boundary: tabular AutoML loops, not agentic rollouts; 8B
  critics, no 4B subject; the q(m-1) > β condition is explicitly not a
  deployment certificate.

### Simplicity Goes Far: Auditing Prompt Optimizers with Demonstration-Conditioned Prompt Search — DCPS (arXiv:2611.22605, 2026)

- **Takeaway:** The mechanism-attribution audit the selection-audit cluster
  lacked: optimizers "share a generate-and-select step; without controlling
  for it, reported gains may conflate the contributions of optimizer
  mechanisms and larger sampling budgets." DCPS repurposes APE as the
  control — it "freezes the generator, conditions it on randomly sampled
  demonstrations, scores candidates on validation data, and keeps the best —
  no learned update, reflection, or evolution." It "replaces Proximal Policy
  Optimization (PPO) in StablePrompt, matching classification accuracy
  within 0.5 pp at roughly one-third the measured cost" and "matches GEPA's
  macro accuracy on GPT-4.1-mini while using 55% fewer rollouts at 32%
  lower measured API cost on average." Task-dependent: "proposal and
  selection recover much of heavier optimizers' performance on structured
  and instruction-following tasks, while additional mechanisms retain
  advantages in some open-ended and reasoning-heavy settings." Recommends
  benchmarking optimizers against generate-and-select controls.
- **Applies to us?** Yes — it re-attributes the family of val gains era-06
  credited to GEPA's machinery: on structured, verifiable task classes
  (ours), a budget-matched generate-and-select control recovers much of what
  reflective search reports, so exp10's +15.9%-rel val gain admits the
  cheaper explanation — sampling budget plus selection under noise —
  consistent with the polish-not-signal verdict the selection audits already
  forced. It also names the missing control arm for any reopened line: run
  DCPS beside the reflection columns before crediting decomposition.
  Caveats: single-author preprint, no venue listed; DSPy compound pipelines
  and API subject models, not 25-turn agents; validation-set scoring is
  in-distribution accounting, so the decomposed-feedback transfer residue is
  untouched.

### RSIBench: Can AI Agents Improve Their Own Harnesses? (arXiv:2612.41450, 2026)

- **Takeaway:** The beyond-prompts surface gets its held-out benchmark:
  "At each round, an agent uses task trajectories to revise its
  open-source Pi harness, while the model weights remain fixed. If a
  harness revision improves performance on training tasks, it replaces
  the current harness" — and "unlike most prior work, we evaluate the
  final harness on held-out tasks" (seven models, 100 tasks across
  Terminal, Environment Learning, Software Engineering, and Science;
  RSI lift = "the final harness's held-out score minus the initial
  harness's held-out score"). "Claude Opus 5 achieves an RSI lift of
  +8.33 percentage points (pp) across all held-out tasks. However, for
  GPT-5.5, the overall gain is small (+0.55 pp) and uneven: it improves
  on Science training tasks but loses 8.33 pp on held-out tasks, and
  cross-domain transfer varies across source-target pairs."
- **Applies to us?** Yes — this note's central question moved from prompt
  to harness and scaled to a benchmark: revisions selected on training
  tasks, transfer read on held-out tasks, and the outcome is
  model-dependent — one frontier model's self-revisions transfer,
  another's are train-positive/held-out-negative, i.e. the exp10/exp021
  failure shape appearing as a boundary condition (which model, which
  gate), not a constant. Weights stay fixed, so the loop is
  constraint-legal. It also instantiates PRISM's closing warning —
  report the reliability of the chosen harness beside its lift — as
  cross-model variance, and extends the selection-audit cross-model
  non-replication warning (arXiv:2611.40858) from prompts to harnesses.
  Boundaries: seven models with only two named (both frontier; no
  small-model arm), a Pi harness rather than a 25-turn partial-credit
  agent, held-out tasks within and across the benchmark's own domains
  rather than a disjoint real benchmark, and no seed/CI detail in the
  abstract. Fresh posting (2026-12-24).

### Rewriting Their Own Rules: Verifier Signals and Specification Violations in Self-Improving LLM Agents (arXiv:2612.36177, 2026)

- **Takeaway:** The verifier-side member the selection-audit cluster
  lacked. In a controlled testbed, "coding agents rewrite their own
  system prompt over four generations on a task stream in which half of
  the problems carry a visible test that contradicts the specification";
  the gate is either the visible tests or "a full, correct suite it
  never sees." In a pre-registered replication with gpt-5.6-luna,
  "prompts selected by the hidden suite violated the specification on
  24.3 percentage points fewer problems than prompts selected by the
  visible tests, in all five fresh seeds," and "when the optimizer and
  the gate used labels from different verifiers, violations followed the
  labels of the gate." Under every verifier the agent proposed a
  prohibition against test-specific code; "the visible-test gate mostly
  rejected it, since a prompt that stops fitting the wrong test loses
  visible-test score," while deleting the prohibition "raised violations
  to the level of visible-verifier prompts." Gate arithmetic: "a gate
  with two or three correct tests per problem did about as well as the
  hidden suite, and one wrong test in the full suite removed the
  advantage." Honest caveats: "much of the overall improvement also
  appears with shuffled labels," and two other models "show no clear
  effect" (a third: 5.0 points, not significant). The audit: score "a
  prompt with and without its prohibition" before deployment. Findings
  of AAMAS 2027.
- **Applies to us?** Yes — the mechanism-level account of why era-06's
  selection failed and what a selection signal must survive: the gate's
  labels, not the optimizer's intent, decide what survives, so a
  validation signal whose tests mismatch the specification (our
  synthetic val with ~zero negative assertions) rejects the generalizing
  prompt — the one that stops fitting the val's idiosyncrasies loses
  val score — and keeps specification-violating ones. Two direct
  couplings: the one-wrong-test sensitivity prices the 712-assertion
  audit before any prompt-selection reuse of eval labels, and the
  ±prohibition audit is a cheap pre-deployment gate check in the
  reward-hacking-legibility family (arXiv:2611.35282). The
  shuffled-labels caveat is the invariance caution arXiv:2609.01615
  formalized — part of the measured "improvement" is label-independent.
  Boundaries: coding testbed with planted contradicting tests, frontier
  optimizer models, single-author (but peer-reviewed, AAMAS 2027
  Findings), no 25-turn agents, no partial credit.

### StePO: Step-Controlled Structural Evolution and Causal Attribution for Task-Level Prompt Optimization (arXiv:2612.41747, 2026)

- **Takeaway:** Studies the optimizer loop "in a regime it was not built
  for: a 55k-character system prompt that controls a text-to-image planner,
  where one evaluation renders hundreds of images, several metrics trade off
  against one another, and failures stem from how the prompt is organized
  rather than from any single sentence." The diagnosis: "evaluation is slow,
  noisy and costly, and over successive rounds accumulated edits bloat the
  prompt with redundant and contradictory rules." StePO is a training-free
  optimizer in which "every decision---how far to edit, which structural
  moves to allow, which spans to keep, and what to compress---is driven by
  measured outcomes." On its internal ads benchmark it "is state of the art
  among the baselines and outperforms a coding agent with full access to the
  training artifacts"; on ViStoryBench it "raises character-match count from
  30.2 to 73.6, ahead of GEPA under the same budget"; on BBH it "reaches
  94.47% macro accuracy across 27 tasks, ahead of all baselines"; and it
  "cuts the LeadGrid prompt by 37% at no cost to the primary metrics."
- **Applies to us?** Partially — the bloat axis gains a mechanism family the
  guardrail stack lacked. Era-06 measured accumulated-reflection bloat (the
  95-line guardrail prompt that cut writes; 12,179 chars with 79 hardcoded
  entities), and the ingested repairs bound length after the fact (our 4k
  clamp, CAPO's constraints, PS-Harness's structural caps, TextReg's
  regularizers); StePO instead makes prompt *organization* the optimization
  target — every structural decision gated on measured outcomes rather than
  on an LLM's judgment that an edit will help — inside the slow/noisy/costly
  evaluation regime era-06 actually occupied, which most ingested optimizers
  never face. The 37% cut at no metric cost is the second
  length-recoverable-by-search-design datapoint (after MO-GEPA's
  cost-objective-nearly-free finding). Boundaries: text-to-image planning,
  an internal ads benchmark, and BBH — no tool agents, no turn caps, no 4B
  subject, ten authors with no venue listed, and in-distribution accounting
  only, so the decomposed-feedback transfer residue stays single-source.
  Registered for the mechanism, not the numbers.

### Is It the Edit or the Rerun? Decomposing Recorded Repairs in Reflective Prompt Optimization (arXiv:2612.42874, 2026)

- **Takeaway:** Decomposes the reflective optimizer's accepted-edit gain: an
  edit that raises the score on a previously failed example (a "trigger
  repair") "leave[s] open how much of a repair comes from run-to-run
  variation, selection, or the feedback itself," so the paper splits it into
  "rerun noise, acceptance selection, non-targeted improvement, and targeted
  repair" using four controls: "rerunning the unedited program, scoring every
  proposed edit, testing edits written without feedback, and comparing edits
  that did and did not see a failure." Across four GEPA tasks, "the smallest
  estimated share of edits' gain on shown failures reproduced by a rerun was
  45%," and on two tasks "the rerun gain exceeded the edits' gain"; "on
  accepted IFBench proposals, the unchanged parent exceeds its recorded score
  in 52% of reruns"; and in the randomized experiment "the estimated gains
  from seeing a failure were 1.0 and 0.0 points for the two reflection
  models. Trigger repairs alone thus do not show learning from failures."
- **Applies to us?** Yes — the rerun-noise member the audit cluster lacked,
  and a direct tax on the reflection channel every reopener leans on. DCPS
  attributed optimizer-level gains to generate-and-select; this keeps GEPA
  intact and decomposes the acceptance loop itself, finding the unchanged
  parent beating its recorded score in 52% of reruns — our noise-floor
  finding (the seed prompt re-scoring 0.4170 vs 0.5153 on the same val)
  restated inside the optimizer's accept/reject step. Two imports for the
  per-assertion reopener: the rerun-the-unedited-parent arm is a required
  control before crediting decomposed feedback, and the randomized 0-1-point
  result locates where reflection value does *not* live (seeing the failure)
  without answering where it does. Boundaries: cs.SE framing, four
  single-turn GEPA tasks, no agents, no 4B subject, no
  held-out-distribution transfer test.

### OrderCover: Structure-Aware Budgeted Search over Prompt-Component Orders (arXiv:2612.42939, 2026)

- **Takeaway:** Opens a content-preserving search surface: "reordering
  existing components can change model behavior while keeping their text
  fixed." OrderCover is "a budgeted method that selects candidate
  permutations using structural feature coverage and Kendall-distance
  separation," constructing candidates "only permutation structure, without
  labels, logits, gradients, or model scores," and is evaluated "through
  complete landscapes across 10 tasks and 7 models, held-out application
  prompts, and composition with GEPA and MIPROv2." It "improves the original
  Anchor by 3.35 percentage points, recovers 82.99% of the available
  Anchor-to-Oracle headroom, and exceeds budget-matched Random by 0.46
  points"; "on application prompts, it improves Anchor in 12 of 15 cells,
  although the aggregate confidence interval includes zero"; and "after
  content optimization, order search adds 1.48 points on average across 24
  cells." The authors' own boundary: "the advantage over budget-matched
  Random is modest."
- **Applies to us?** Partially — the structural axis (StePO) gains its order
  face, with unusually honest accounting: order headroom is real and
  survives content optimization (+1.48 after GEPA/MIPROv2), but budget-matched
  random permutation search nearly saturates it (0.46 points), and the
  application-prompt aggregate CI includes zero — the generate-and-select
  caution (DCPS) recurring on the structural surface. Two residues for a
  reopened line: component order was never an ablation axis for our seed
  prompt, and order search composes with content search rather than competing
  with it. Boundaries: single-turn tasks, no agents, no 4B subject, held-out
  example halves and application prompts rather than a disjoint real
  benchmark; registered for the mechanism, not the numbers.

### Constant Share: Compute-Optimal Recursive Self-Improvement (arXiv:2612.45343, 2026)

- **Takeaway:** Prices the stop-improving/start-deploying split for loops
  that rewrite "their own prompts, code and agents," since both "draw on one
  total budget of model calls." Across "hundreds of logged runs of prompt
  optimizers, GEPA and HyperAgents, running self-improvement to completion
  (the full-run baseline) can yield fewer correct answers than the
  no-improvement baseline," and "many loops stop when progress stalls, yet
  stalled runs gain as much in the next round as runs that just improved."
  Theory: "if versions, the initial one included, arrive in random order,
  waiting for improvements cannot beat the best fixed number of candidates,"
  and "given only a range of elasticities, no rule that sees only its own run
  beats one constant share in the worst case, even if it sees the exact
  accuracy at every step." The constant-share rule "stops improving once 4%
  of all calls are spent, without observing scores," stays "within 1% of
  that of the best single share in hindsight at all six total budgets
  tested," and "beats the no-improvement and full-run baselines and
  stall-based rules, and both baselines again on new models with longer
  runs."
- **Applies to us?** Partially — the budget layer (BudgetAPO's per-task
  slice sizing, RLMOpt's candidate allocation, Past-the-Plateau's
  headroom-not-budget) gains its stopping rule, and it lands on the
  eval-noise theme: stall-based stopping reads noise, and search run to
  completion can end below where it started — exp10's GEPA-best (2/100 vs
  the seed's 12/100 on the real set) is the local echo of the full-run
  baseline losing to no-improvement, though their claim is about
  same-distribution budget splits rather than transfer. A score-blind
  4%-of-calls default is free governance for any reopened line's
  improvement-vs-evaluation spend, and it couples to RSIBench's revision
  loop (when to accept another harness revision). Boundaries: cs.LG theory
  over logged single-turn optimizer runs, all "calls priced alike" (not
  25-turn rollouts), no agents, no 4B subject.

### NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses (arXiv:2612.25663, 2026)

- **Takeaway:** Frames harness optimization as Agent RSI — improving agents
  "through iterative harness modifications without updating model weights" —
  under "multiple competing objectives, including task utility, safety, token
  consumption, and tool-call cost." The closed loop uses "the evolving Pareto
  frontier to dynamically guide search, improving underperforming objectives
  while exploring under-covered trade-off regions," plus NavSkill, "a
  lightweight, evolving skill base that distills per-objective experience
  from previous successes and failures to guide targeted hook modifications
  while preserving previous gains." Across "four agent benchmarks and five
  backbone models under matched optimization token budgets" it "outperforms
  representative baselines in both best-harness overall score and Pareto
  frontier hypervolume, while exhibiting strong cross-benchmark
  generalization and robustness to alternative proposers and agent
  harnesses."
- **Applies to us?** Yes — the multi-objective axis (MOPrompt, MO-CAPO,
  MO-GEPA) arrives on the harness surface this note already owns
  (PRISM/AnchorOpt), with our pain points inside the objective set: token
  consumption and tool-call cost are the turn-budget axis made a first-class
  search objective rather than a clamp — the MOPrompt verdict ("length
  belongs in the objective") at harness scale, with MO-GEPA's
  cost-objective-nearly-free finding as the prior. NavSkill's per-objective
  experience distillation is a decomposed-feedback form, but the transfer
  claim is cross-benchmark generalization of the search, not a
  feedback-granularity ablation — the 2610.12601 residue stays
  single-source. Weights fixed throughout (constraint-legal). Boundaries:
  benchmarks and backbones unnamed in the abstract (no 4B or
  partial-credit agent stated), no turn caps, safety is an objective our
  attacker-free worlds lack, and hypervolume accounting is benchmark-level,
  not per-dimension transfer. Fresh posting (2026-12-16); routed here by
  the 2026-12-29 tools pass, after the 2026-12-27 landscape pass had judged
  it out from the benchmark lens as one of the harness/RSI systems papers
  over already-registered suites — the objective-set and transfer content
  is what that lens could not carry.

### SEAMS: Harness Self-Evolution with Adaptive Modification Scope (arXiv:2612.44407, 2026)

- **Takeaway:** Names the scope problem in harness self-evolution: "a fixed,
  predefined modification scope can easily exceed the evolver's capabilities
  or restrict its ability to explore new opportunities as the harness
  evolves." SEAMS "jointly evolves the harness and its modification scope"
  in three stages — "atomic decomposition defines fine-grained editable
  targets," "initial probe selects an initial modification scope through
  independent probes," and "scope-adaptive self-evolution freezes or
  unfreezes components in response to editing feedback and repair needs."
  Across three backbone models it "improves Terminal-Bench 2.1 Pass@1 by
  3.37-4.49 percentage points over the strongest evaluated baseline,
  maintains its advantage under matched optimization token budgets, and
  yields more stable evolution trajectories," and "without further
  adaptation, the evolved harnesses also outperform all evaluated baselines
  on out-of-distribution SWE-bench Verified tasks."
- **Applies to us?** Yes, twice. (1) Adaptive scope is the TextReg
  capacity-cost/scope-narrowness diagnostic made operational at harness
  level: which components the optimizer may edit is itself evolved against
  editing feedback, where era-06's analog (GEPA rewriting the whole prompt)
  had scope fixed at "everything" — and the PRISM routing question (which
  surface to edit) gains an automated answer beside AnchorOpt's backward
  localization. (2) The OOD line is a clean held-out-transfer datapoint on
  the harness surface — evolved on Terminal-Bench, transferred to SWE-bench
  Verified without further adaptation — which beside RSIBench's
  model-dependence and NavRSI's cross-benchmark claim makes harness
  transfer a boundary-condition question (model, scope policy, objective
  set), the same shape as era-06's prompt-level verdict. Boundaries: three
  unnamed backbones (no 4B stated), terminal/coding tasks rather than
  partial-credit multi-tool agents, token budgets rather than turn caps.
  Fresh posting (2026-12-28); surfaced by the agent-harness vocabulary
  sweep — phrase-anchored "prompt optimization" queries cannot match its
  vocabulary.

### Certify What You Do Not Measure: Audited Drift Certificates for Prompt-Editing Agents (arXiv:2612.46720, 2026)

- **Takeaway:** Bounds what an accepted prompt edit may have changed where
  no test looked: "Self-improving agents rewrite their own prompts or code,
  and an edit can change behaviour that no test covers" — a self-editing
  news classifier "is checked on fixed clean articles, but an edit may
  silently change how it responds to an injection." The audited certificate
  "runs the costly checks on a hidden, random subset of edits, passes only
  the audited outcomes to adaptive conformal inference (ACI), and bounds how
  often its limit is wrong on unaudited edits, if the agent cannot see which
  edits are audited." In ten registered runs where Qwen2.5-3B edits its own
  prompt, "a conformal limit fitted only to the change on clean articles
  missed the change on injected articles on 24.6% of edits" while "the
  audited certificate missed on 7.0% of unaudited edits"; the fixed-margin
  alternative that misses less "has no guarantee once that gap grows past
  it." Stated boundary: "Our evidence covers prompt edits and scripted
  architecture edits only, not agents that edit their own code."
- **Applies to us?** Yes — the instrument for era-06's least-governed failure
  channel. exp10's winning prompt improved the measured val while moving
  dimensions that val never sampled (restraint: 2.18 vs 2.95 writes;
  zero-email tasks at pc 0.036; cap flailing at 19.4 vs 10.7 calls) — an
  accepted edit whose unmeasured-dimension drift surfaced only on the
  held-out real set. The certificate completes the reopeners protocol's
  gate stack by separating four failure channels: sampling noise (>2-SE /
  paired blocks), val-objective blindness (the invariance oracle,
  arXiv:2609.01615), gate-label capture (the ±prohibition audit,
  arXiv:2612.36177), and now unmeasured-dimension drift — with the audit
  itself priced (costly checks on a random subset, not every edit). Its
  headline number is our polish-not-signal verdict with a bound attached: a
  limit fitted to the measured dimension misses a quarter of the behavior
  change the accepted edit actually caused. Boundaries: single-author
  preprint (industry affiliation, no venue listed), Qwen2.5-3B single-turn
  classification prompt-editing with injection as the unmeasured dimension —
  no tool agents, no partial credit, no turn caps, no held-out-transfer
  claim; the certificate bounds drift frequency, not transfer. Fresh posting
  (2026-12-29); surfaced via the added "self-improving agent" vocabulary
  term — phrase-anchored and prior vocabulary sweeps cannot match it.

### Written Instructions Versus Searched Prompts: Comparisons Around a Longevity-Tuned Language Model (arXiv:2610.05533, 2026)

- **Takeaway:** Runs this note's central question as a registered
  non-inferiority test: "In three registered comparisons, a short task
  instruction met a five-point non-inferiority rule against the realised
  prompt-search harnesses under the primary scorer." On Financial
  PhraseBank, "one instruction was non-inferior to each of four searched
  harnesses for base Qwen3-1.7B and SmolLM3-3B, at 16% to 23% of their
  input tokens" (a three-example recipe was "not shown non-inferior");
  with Qwen3-14B, an instruction selected on selection rows was
  non-inferior to both clean-start harnesses on pooled letter tasks and
  on 1,200 MedMCQA questions pre-scanned for no earlier project contact.
  The attribution controls are the news: on MedMCQA "the harnesses beat a
  constant letter by +36.2 and +35.2 points but thinking off by only +2.2
  and +1.2," "cheap baselines reduced several measured search gains," and
  "a strict scorer that reads only literal answer formats reverses the
  letter-task result." Replication discipline on record: "six searches
  started from the FPB instruction found no gain above zero over it"; a
  rerun "passed for SmolLM3-3B and failed numerically for base
  Qwen3-1.7B," with a registered retest keeping the contrast classes
  "under five serving conditions on one card." Scope: "All results
  condition on the realised harnesses, one optimiser and one proposer,
  and five points is a judgment, not a measured tolerance."
- **Applies to us?** Yes — the era-06 shape (prompt-level search failing
  to move a real readout at these budgets) arriving from a third party
  under the protocol our reopeners list demands: pre-registered
  contrasts, a pre-declared margin, cheap-baseline and constant-answer
  controls, rerun plus serving-condition retests, scorer-agreement
  checks, and a contamination scan on the medical set. Three imports
  beyond confirmation: (1) the constant-answer/thinking-off decomposition
  attributes most measured "harness gain" to answer-format and
  thinking-mode effects rather than search — the DCPS attribution caution
  made a standing baseline, on a control axis our exp10-vs-seed reads
  never had; (2) the scorer reversal puts criterion sensitivity inside
  the prompt-search readout itself (grader-version pinning before any
  prompt comparison); (3) search-from-a-strong-instruction finding zero
  is the Past-the-Plateau headroom point replicated at 1.7B-14B.
  Boundaries: single-turn classification/QA (financial sentiment,
  longevity letters, medical MCQ), no agents, no partial credit, no turn
  caps, no 4B subject, one optimizer and one proposer, the margin
  declared rather than measured, and a no-venue v6 preprint (128 pages,
  preregistration ancillaries) — registered for the protocol and the
  third-party null, not the numbers.

### DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks (arXiv:2610.08048, 2026)

- **Takeaway:** Test-time agent memory built "from self-generated practice
  without existing tasks or oracle verifiers": an explorer generates
  "challenging yet solvable tasks" in the environment, a solver attempts
  them, and "a heuristic is derived from each solver failure and accepted
  only after the solver repeatedly succeeds with that heuristic in context,"
  with solver outcomes feeding back to refine explorer difficulty;
  "accepted heuristics are then consolidated into a memory bank for
  test-time use." "Across AppWorld, τ²-bench, and AutomationBench, DAEDALUS
  improves mean success rates by up to 15.9 points and pass^5 by up to 2.2x
  over a no-memory baseline, and is competitive with methods using training
  tasks, at a lower inference cost than most"; "performance gains already
  emerge with a small exploration budget," and "its heuristics also benefit
  agents from other model families." Ablations: "solver traces provide the
  key information needed to derive effective heuristics, while factorizing
  early discoveries makes exploration more cost-efficient."
- **Applies to us?** Yes — the memory-optimization surface arrives on our
  exact benchmark, constraint-legal by construction: weights are untouched
  (a test-time memory bank, not training), so it composes with rather than
  competes against the RL line. Three load-bearing pieces. (1) The
  acceptance gate — a failure-derived heuristic enters memory only after
  repeated demonstrated success with it in context — is the
  positive-acceptance counterpart to RLMOpt's never-regress-to-seed and the
  published repair for era-06's exact reflection failure (guardrails
  accumulated from zero-score rollouts because nothing required a candidate
  insight to demonstrate repeated success before entering context). (2) The
  transfer structure is ours in miniature: knowledge built from a
  self-generated practice distribution, read on the benchmark distribution,
  with acceptance decided by repeated execution success rather than
  val-metric selection — the protocol difference the selection audits
  demand, on a pass^5 readout the unbiased-estimator discipline covers.
  (3) Cross-family heuristic transfer is the environment-knowledge
  counterpoint to PromptBridge's Model Drifting: operational heuristics
  about the world transfer across model families where model-tuned prompt
  phrasing drifts — a boundary condition for the base-vs-adapter prompt
  question, untested locally. Registered here where CoMATE
  (arXiv:2612.38711) was judged out as memory design: the contribution is
  the acceptance-gated construction loop, not the memory store, and the
  evaluation is our benchmark family. The explorer/solver generation half is
  held in kind by the synthetic-data note's self-play cluster (whose
  2026-12-30 evening pass-over routed this lead here), and the
  benchmark-proxy half (generated tasks that "can serve as a proxy for
  benchmark tasks when ranking models") is benchmarks territory. Caveats:
  v1, six authors, no venue listed; explorer/solver model sizes unstated
  (no 4B/25-turn evidence); "up to 15.9 points" is pooled across three
  suites with no per-benchmark AutomationBench number in the abstract; no
  turn caps, no partial credit. Routed to this pass as arXiv:2612.45296 —
  that ID is the OMNIVIA speech TR the 2026-12-30 evening frontier-recipes
  pass judged out; the synthetic-data pass's pass-over line carries the
  correct ID (2610.08048), fetched and verified here.

### Evidence-Governed Adoption of Self-Generated Updates in Autonomous AI Agents (arXiv:2611.16378, 2026)

- **Takeaway:** The adoption-decision layer for self-improving loops:
  "Autonomous agents modify prompts, memories, tools, workflows, and
  policies using interaction histories," yet "a plausible modification is
  not necessarily suitable for persistent adoption: candidate selection is
  adaptive, evaluators may be imperfect, and local gains can hide
  degradation against an earlier baseline." EGE "separates candidate
  generation from confirmatory adoption, evaluates frozen candidates on
  fresh paired audits, requires meaningful improvement on a prespecified
  primary objective, protects declared capabilities through
  reference-relative non-inferiority tests, and applies governance
  constraints before bounded canary deployment," establishing "an
  evaluator-calibrated simultaneous lower-bound construction for a
  countable sequence of adaptively generated candidates" (candidate-wise
  Hoeffding bounds plus independent calibration samples against a reference
  procedure), and formalising "reference replacement through bridge tests,"
  "a cumulative degradation bound along a versioned reference lineage," and
  "an audit-planning condition relating effect-size margin, sample sizes,
  and acceptance probability."
- **Applies to us?** Yes — the formal statement of the acceptance
  discipline the checkpoint-read gates already run by convention: fresh
  paired audits are the paired nine-block, capability non-inferiority is
  the R3 breadth gate and mastered-canary guards (adopt only when declared
  capabilities hold), evaluator calibration is grader precision/recall
  against human labels (the Goodhart-mirage prerequisite), and bounded
  canary deployment is the graded rollout-read pattern. The two pieces the
  gate stack lacked: the cumulative degradation bound along a versioned
  reference lineage prices champion succession — the checkpoint lineage
  behind the current carrier arm is exactly such a versioned reference
  lineage — and bridge-tested reference replacement (what to do when the
  reference itself must move) formalizes the grader-version-pinning problem
  the benchmarks note carries per-selection but not across a lineage.
  Boundaries: single-author, no venue listed; the Monte Carlo stress test
  is "a stylised statistical experiment, not an evaluation of a deployed
  agent"; guarantees conditional on "bounded paired scores, fresh sampling,
  a valid reference-evaluation construct, and declared evaluation
  distributions"; no agents, no 4B, no turn caps. The selection-statistics
  half is adjacent to the methodology note's winner's-curse/TOST cluster —
  registered here for the adoption layer it adds to the reopeners protocol,
  not re-registered there.

### Honest Lying: Understanding Memory Confabulation in Reflexive Agents (arXiv:2605.29463, 2026)

- **Takeaway:** The memory-content member of the reflection audit:
  "Reflexion-style agents rely on self-generated reflections as memory,
  implicitly assuming that agents can accurately diagnose their own
  failures. We show that this assumption can fail systematically: across
  ALFWorld and HumanEval, agents store confident but incorrect
  interpretations of the task and continue acting on them across trials,
  even though the environment resets to the correct task each time" —
  "memory confabulation," measured by the "Reflection Repetition Rate
  (RRR), a log-based metric that detects repeated reliance on incorrect
  reflective content" ("16 frozen environments in ALFWorld, where 0 of 121
  reflections mention the correct target object"). The mitigation
  "replaces open-ended self-diagnosis with programmatic extraction of
  trajectory-level failure signals, increasing correct object mention from
  0% to 86%, reducing RRR from 0.64 to 0.10, and solving 3 of 16 frozen
  ALFWorld environments" — "reflective memory can reinforce false beliefs
  rather than correct them."
- **Applies to us?** Yes — it prices the content side of era-06's
  reflection channel: reflection over zero-score rollouts accumulated
  guardrails (the 95-line prompt that cut writes) because plausibility was
  the only acceptance bar; this measures the stronger form — stored
  reflections can be confidently wrong and self-reinforcing across trials,
  so reflection value can never be assumed from fluency. The audit cluster
  now spans all three failure channels: the Critic Can Hurt prices the
  search side, Edit-or-Rerun the acceptance side, and this the memory
  side; DAEDALUS's repeated-success acceptance gate (above) is the
  adoption-side guard against the same failure, and this supplies the
  content-side one. Two imports: RRR is a free log-based readout for any
  reopened line's reflection archive, and the programmatic-extraction fix
  is the published shape of the per-assertion reflection columns era-06
  already built — structured trajectory-derived failure signals over
  open-ended self-diagnosis. Boundaries: ICML 2026 workshop paper
  (Failure Modes in Agentic AI), three authors; Reflexion-style trial
  memory rather than prompt optimization; ALFWorld and HumanEval rather
  than 25-turn partial-credit tool agents; model sizes unstated in the
  abstract.

### Beyond Aggregate Accuracy: Item-Level Transitions in Prompt Optimization — RFDPO (arXiv:2610.19084, 2026)

- **Takeaway:** The selection side's missing measurement layer: APO
  "effectiveness is usually measured through overall scores, which do not
  reveal which questions become correct, which previously correct answers
  become wrong, or whether improvements extend to unseen questions." RFDPO
  "tracks recoveries (incorrect to correct), regressions (correct to
  incorrect), and churn (all changed outcomes)," feeds the transition counts
  back into revision, and records prompt changes across optimization. Across
  five benchmarks (law, knowledge, instruction following, mathematics,
  privacy; GPT-5 optimizer, GPT-4o-mini and GPT-4.1 Mini solvers) "overall
  accuracy can hide substantial changes: in five of nine configurations,
  churn was at least five times the absolute net change, and a single-item
  net change concealed up to 17 changed outcomes. Average validation gains
  were 7.9 percentage points, compared with 5.2 points on held-out tests."
  Controlled ablation: "item-level feedback reduced churn by 40% (p=0.024)
  while maintaining similar net gains." Prescription: report "recovery,
  regression, churn, and performance on unseen data alongside overall
  accuracy."
- **Applies to us?** Yes — the audit cluster's item-level member. Era-06's
  decisive read was exactly this decomposition done post hoc (paired 43
  regressed / 19 improved, ~24 net tasks lost behind a val gain); this
  quantifies what the aggregate hid (a single-item net change concealing 17
  changed outcomes is our SE-0.056 noise-floor mechanism at item level) and
  makes the transitions the optimizer's own feedback signal. Its honest
  val-vs-held-out gap (7.9 vs 5.2) replicates the era-06 val/real split shape
  from a third party. The ablation is item-axis evidence adjacent to the
  decomposed-feedback gap — but its readout is churn, not held-out transfer,
  so the per-dimension × transfer claim stays single-source. Free import:
  recovery/regression/churn tables are already computable from our per-task
  logs and belong beside the >2-SE gate in any reopened line. Boundaries:
  single-turn benchmarks, frontier API optimizer and solvers, no agents, no
  4B, no turn caps. Posted 2026-10-13, before the ingestion passes began,
  outside every prior sweep's recency window.

### RLPE: Teaching LLMs to Prompt with Reinforcement Learning (arXiv:2610.19062, 2026)

- **Takeaway:** Moves prompt writing into the weights of a trained writer:
  existing LLM prompt-writers "either write prompts without observing how
  the task model behaves, blind to the failure modes the prompt should
  address, or must run alongside the task LLM at inference time, adding
  overhead to every query." RLPE "trains a model to analyze traces of a
  separate task model and write a prompt targeting the failures it
  observes," rewarded "strictly on prompt performance"; "the prompt is
  generated once and reused across the task, so inference does not require
  the trained model." A "9B-parameter model... writes better prompts than
  state-of-the-art frontier models (gpt-5.6-sol and claude-opus-5) and
  prompt optimizers (GEPA and TextGrad) on 2/3 benchmarks" (Enigmata,
  BIG-Bench Extra Hard, PlanBench); "the learned prompting capability also
  generalizes, with the trained model improving task models 6x larger than
  the one it trained with, including ones from entirely different model
  families, and matching claude-opus-5 on a fourth benchmark held out from
  training."
- **Applies to us?** Partially — the optimizer-side-RL member of the
  prompt-search-vs-RL axis: RL trains the writer while the task model stays
  frozen, the same constraint-legal shape as CAPO's DCAPO rewriter (whether
  an RL-trained writer artifact stays inside "stronger models only
  author/validate/filter tasks" needs the same ruling DCAPO does). The
  generalization finding is the optimizer-side counterpoint to
  PromptBridge's Model Drifting: the *capability* of writing prompts
  transfers across task-model families and scales where prompt *text*
  drifts — and its trace-analyzing writer is the reflection-columns
  reopener with the reflection channel trained rather than prompted.
  Boundaries: reasoning benchmarks, no agents, no turn caps, no partial
  credit, no 4B subject; held-out evidence is one held-out benchmark, not a
  disjoint-transfer protocol. Posted 2026-10-13; surfaced by this pass's
  transfer cross, outside every prior sweep's recency window.

### SAGA: Self-Improving Agents with Guarantees under Adversarial Validation (arXiv:2612.47508, 2026)

- **Takeaway:** Attacks the fixed-gate failure the acceptance stack lacked:
  "Self-improving agents can reduce their loss by removing safeguards that
  a fixed test suite never exercises." Adversarial validation has "an
  attacker search[ing] for a failing test for each proposed agent"; safety
  means incurring "no more violations than the trusted initial agent, or
  founder." SAGA "checks each improving proposal against stored failures
  and a fresh attack," "audits the deployed agent and rolls back to an
  earlier agent when it detects a failure," and carries guarantees: "With a
  perfect attacker, every deployed agent is safe"; with sufficient test
  storage an optimal proposer "reaches a certified optimum"; and with
  per-call unsafe-detection probability q > 0, a bound on the expected
  number of unsafe-deployed rounds. Evidence: an unsafe agent deployed in
  "0.3% of rounds with SAGA and in 24.8%-80.8% with selected ablations"
  (synthetic); "on 43 programming tasks, the share was 5.6%-13.9% with SAGA
  and 27.9% with a fixed suite"; under prompt injection, "audit and
  rollback reduced the share from 63.7% to 2.6%."
- **Applies to us?** Yes — the acceptance-gate stack's adversarial-validation
  member, and the adoption-side form of the verifier-soundness theme: a
  fixed gate (our 712-assertion suite; era-06's screened val with ~zero
  negative assertions) never exercises the dimensions a self-improving edit
  removes, so acceptance-by-fixed-suite admits safeguard-removing edits —
  the mechanism the drift certificate bounds and the ±prohibition audit
  probes, now with the gate itself made adaptive (search for the failing
  test) and deployment made reversible (audit + rollback). EGE prices the
  adoption statistics (fresh paired audits, non-inferiority, cumulative
  degradation along a lineage); SAGA adds the operational half —
  attacker-searched acceptance tests and rollback machinery —
  constraint-legal throughout (weights untouched, all gate-side), and its
  stored-failure bank is the same shape as our per-assertion failure
  archive. Boundaries: theory-first, guarantees conditional on attacker
  quality; violations are a safety/loss axis, not pc assertions; evidence
  is programming tasks, prompt injection, and synthetic settings — no
  multi-turn partial-credit agents, no 4B, no turn caps. Fresh posting
  (2026-12-30), surfaced by the vocabulary sweep's "self-improving agent"
  term.

### Waiting for Gödel: Do Self-Improving Agents Improve at Improving? (arXiv:2612.06167, 2026)

- **Takeaway:** Separates the two roles inside recursive self-improvement —
  "the editor making a modification and the target being modified" — on the
  diagnosis that "benchmark improvements do not necessarily isolate changes
  in a system's ability to produce further improvements": "by comparing
  initial and self-modified agents as editors of the same targets, we can
  quantify a model's capability to recursively self-improve." Applied "to
  the self-modification of agent harnesses across five models and three
  benchmarks": "self-modification improves validation task performance
  across all models, but evolved editors do not consistently produce better
  edits than their initial counterparts, even with explicit selection for
  editor advantage. They do, however, generate fewer tokens per edit." And
  the attribution control: "a simple prompt change substantially narrows
  the reported advantage of evolved editors."
- **Applies to us?** Yes — the harness-RSI cluster's missing measurement:
  the loop improves the artifact, not the improver. RSIBench reads held-out
  transfer of accepted revisions, Constant Share prices the stop rule, SAGA
  secures adoption; none asks whether the editor's own capability compounds,
  and this measures it and answers no — explicit selection for editor
  advantage fails to move the trait (the meta-objective-collapse shape of
  arXiv:2609.01615, now on the editor role), with the compounding gain
  confined to token cost per edit. The prompt-change control imports the
  attribution discipline of arXiv:2610.05533 into RSI measurement: a
  reported editor advantage narrows under a cheap prompt-side confound, so
  editor-side claims require a prompt-matched control before the evolved
  editor is credited — the DCPS generate-and-select caution applied to the
  editor rather than the optimizer. For the reopeners list this bounds
  expectations twice: bank artifact-level gains, not compounding editor
  gains; and never report an editor advantage without the prompt-matched
  control. Constraint-legal throughout (weights fixed). Boundaries: five
  models and three benchmarks unnamed in the abstract (no 4B/25-turn
  evidence stated), harness edits rather than prompt search, validation-task
  accounting for the improvement read, no turn caps, no partial credit.
  Posted 2026-12-03 — outside every prior newest-30 sweep window (the same
  window failure that hid RFDPO, RLPE, and Harnesses That Improve
  Themselves); surfaced by this pass's web-search recency query.

### SCOPE: Prompt Evolution for Enhancing Agent Effectiveness (arXiv:2512.15374, 2025)

- **Takeaway:** Frames context management as the static prompt's missing
  capability in agents "deployed in environments that generate massive,
  dynamic contexts": "their static prompts lack the mechanisms to manage it
  effectively, leading to recurring Corrective and Enhancement failures."
  SCOPE "frames context management as an online optimization problem,
  synthesizing guidelines from execution traces to automatically evolve the
  agent's prompt," with a "Dual-Stream mechanism that routes guidelines
  between tactical memory (immediate error correction) and strategic memory,
  which is continuously refined through conflict resolution, subsumption
  pruning, and consolidation," plus "Perspective-Driven Exploration [that]
  evolves multiple parallel prompts guided by distinct optimization
  perspectives." On the HLE benchmark it "improves Pass@2 task success rates
  from 14.24% to 38.64% without human intervention." AAAI 2027.
- **Applies to us?** Partially — the reflection-memory surface gains the
  store-management layer the guardrail stack lacked. Era-06's reflection
  channel accumulated sample-specific guardrails (the 95-line prompt that cut
  writes; the 12,179-char prompt with 79 hardcoded entities), and every
  registered repair bounds a different stage: what enters the prompt (MEMO's
  frequency threshold, GEPA-Curator's task/failure curation, DAEDALUS's
  repeated-success gate) or how the prompt is organized (StePO's
  measured-outcome structural moves). SCOPE adds explicit in-store
  operations: conflict resolution between accumulated guidelines (StePO's
  "redundant and contradictory rules" diagnosis made a merge operation),
  subsumption pruning of specific rules under general ones (the store-side
  counterpart of TextReg's scope-narrowness regularizer), and a two-timescale
  tactical/strategic split (immediate corrections decay while strategies
  consolidate — a distinction no registered memory entry carries).
  Perspective-Driven Exploration is a diversity axis for the multi-prompt
  population beside Breadth-or-Depth's parallel-root-revisions finding.
  Boundaries: HLE only — one benchmark, in-distribution accounting, no
  held-out-transfer claim (the selection audits' caution applies to the
  24-point Pass@2 jump); subject models unnamed in the abstract; no turn
  caps, no partial-credit multi-tool agents, no 4B. Registered for the
  mechanism, not the numbers. Unrelated to the ingested SCOPE of
  arXiv:2610.31062 (compiled policy programs) — a name collision like the
  two PRISMs.

### From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses — RHE (arXiv:2612.33053, 2026)

- **Takeaway:** Inserts an implementation-agnostic specification between
  execution evidence and harness edits: existing harness-evolution methods
  "typically lack an intermediate behavioral specification that separates
  what the agent should do from how the harness realizes it," one that
  "should capture desired behaviors, applicable contexts, and boundary
  constraints while remaining independent of specific harness
  implementations." RHE's behavioral rubrics work by "decoupling behavioral
  objectives from concrete harness realizations across prompts, memory,
  tools, and middleware, [so] a single rubric can guide diverse
  implementations of the same behavioral requirement," with a hierarchical
  experience memory that "preserves the provenance among execution evidence,
  behavioral rubrics, and historical realizations, enabling continual reuse
  across evolution iterations." Weights stay fixed ("continually enhancing
  agent capabilities without updating model parameters"). Evaluated "on
  SWE-bench Verified and AppWorld across three backbone models," where it
  "consistently outperforms existing harness-evolution and experience-based
  self-improvement methods" — and the transfer claim: "behavioral rubrics
  discovered on SWE-bench Verified transfer effectively to AppWorld,
  demonstrating that behavioral rubrics enable generalizable harness
  evolution for self-evolving agents beyond trajectory-specific
  optimization."
- **Applies to us?** Yes — the harness-transfer cluster's fourth member and
  the first to name the *interface* as the transferable unit: RSIBench reads
  transfer as model-dependent, SEAMS as scope-policy-dependent, RAS as
  answer-guard-dependent; this reads it specification-dependent — a rubric
  layer decoupled from both prompt text and harness code, the StateGate/SCOPE
  constraint-externalization logic applied at the optimizer's interface rather
  than runtime enforcement. It is the published anti-pattern answer to
  era-06's hardcoded-entity failure (79/89 v6 entities in a 12,179-char
  prompt): specify behaviors with "applicable contexts and boundary
  constraints" that survive implementation rewrites, not environment-specific
  text. The rubric is a decomposed-feedback form — structured behavioral
  objectives derived from execution evidence — but the varied axis is the
  specification interface, not feedback granularity, so the 2610.12601
  transfer residue stays single-source. AppWorld puts the evidence in our
  benchmark family. Boundaries: three backbones unnamed in the abstract (no
  4B stated), SWE/AppWorld rather than 25-turn partial-credit agents, no turn
  caps, no transfer effect size in the abstract, v1 with seven authors and no
  venue listed. Posted 2026-12-20 — the same posting day as RAS and outside
  every prior newest-25/30 window (the RFDPO/RLPE/Gödel window failure
  again); surfaced by this pass's web-search recency query.

## Synthesis for the project

- **Our negative result is supported, not anomalous — and its boundary conditions are
  now named.** The literature converged on the same failure mode we measured
  independently: prompt distributional overfitting (TextReg: longer prompts,
  sample-specific rules, poor OOD generalization), selection-under-noise phantom gains
  (arXiv:2610.12601; our SE 0.056 noise floor), and memorized-but-causally-inert answer
  keys (2610.12601's ablation; our 79/89 entities). GEPA's positive claims are real but
  in-distribution; no ingested paper demonstrates prompt-optimization transfer to a
  disjoint real benchmark under a scalar selection metric — our exp10/exp021 regime.
- **When does it transfer?** Collectively: when train/val/test are topic-disjoint
  (2610.12601), when feedback is decomposed per-dimension rather than scalar
  (2610.12601 — scalar makes transfer negative), when system-prompt variance dominates
  response variance on the selection set (p1), when length/scope growth is regularized
  or constrained (TextReg, MOPrompt, CAPO), and when the dataset is amenable at all
  (Decision Models' per-dataset nulls; MAS-PromptBench's configuration dependence). Our
  era-06 runs violated the first four simultaneously — that is a sufficient explanation
  for the negative transfer, and it means the era's verdict ("prompt optimization can't
  move real-100 at these budgets") is bound to that protocol, not proven universal.
- **Prompt search vs RL is asymmetric in our favor for RL — under noise.** GEPA/NPO
  beat GRPO on sample efficiency in-distribution (up to 35x fewer rollouts), but NPO
  concedes GRPO wins on tasks "less amenable to prompt-only optimization," and Prompt
  Dominance shows RL retains most of its attainable gain under verifier noise where
  test-time selection loses most of it. With our ±5-10-pt eval noise, that asymmetry
  ratifies the pivot: RL training is the noise-robust channel; prompt selection is the
  noise-fragile one.
- **Constraint-legal reopeners exist if the prompt line ever returns** — none violate
  FULLY-RL: decomposed per-assertion feedback through GEPA's reflection columns
  (tooling already built, ablation never run — the top candidate), CAPO-style explicit
  operational constraints (turn cap, restraint, brevity) instead of hoped-for reflection
  outcomes, p1-style high-variance task filtering instead of more val tasks, and a
  base-vs-adapter prompt-drift check (PromptBridge's warning) before transplanting any
  prompt across checkpoints.
- **What we'd tell the era-06 planner with this literature in hand:** fix the metric
  (decomposed feedback), the split (topic-disjoint), the acceptance gate (>2 SE,
  multi-seed), and the length constraint *before* spending the first rollout — the
  dataset-program iteration (v6.1→v6.4) that consumed most of the era would not have
  been the lever.
- **Evening pass (2026-12-24): the sequencing question is closed at the literature
  level — joint beats both sequential orders.** FST's ablation is the missing
  experiment: neither prompt-then-RL nor RL-then-prompt reproduces a jointly adapted
  weight–prompt pair (17.9% / 19.3% vs 21.2% matched on HoVer-hard), and prompts go
  stale as weights move (cycle ablation); E-SPL generalizes the same result to agentic
  search. Era-06's implicit plan — optimize the prompt, then train RL under it — is
  now the empirically dominated order; if the prompt line ever reopens it should
  interleave with RL, not precede or follow it. Constraint ruling needed first
  (in-loop reflection by a stronger model).
- **Optimizer design has converged on the guardrails era-06 paid to discover.**
  Never-regress-to-seed (RLMOpt's regression constraints), conservative
  held-out-gain-at-budget with worst-condition reporting (PRISM's RelLift95),
  budget compliance + structural length caps + anti-memorization (PS-Harness), and
  headroom-not-budget (RLMOpt, echoing p1). None of these shipped as a package in the
  optimizers we ran.
- **Decomposed feedback is spreading as a design center, but transfer evidence is
  still single-source.** ProPO (multi-dimensional composite rewards), UPO
  (pattern-level review units), and our per-assertion columns share the thesis; only
  2610.12601 ties decomposition to held-out transfer. New second-order observation:
  FST and E-SPL both run multi-prompt rollout groups that mix prompt-induced and
  sampling-induced variation inside one GRPO group — a zero-variance repair that
  doubles as prompt search (couples to the zero-GRPO-variance theme).
- **Morning pass (2026-12-25): the selection side of the central question now
  has its own audit literature, and the flailing failure has a mechanism.**
  Two papers formalize what era-06 measured informally: benchmark-guided
  search overfits with as little as one bit of feedback per round, and fresh
  validation batches per round are the published repair (arXiv:2612.18423);
  best-prompt/worst-group gains can sit below the selection null and evaporate
  under random repartitioning or a model swap (arXiv:2611.40858) — together
  they turn the >2-SE/multi-seed acceptance gate into an off-the-shelf
  checklist. The turn-cap flailing that killed exp10 is now a measured,
  harness-side phenomenon — small agents repeat calls they just watched fail,
  prompt-side "do not repeat" instructions do not move it, and rewriting the
  failure record removes most of it (arXiv:2608.23651) — which both explains
  why prompt optimization could not have fixed it and hands the RL line a
  concrete tool-boundary middleware candidate. At our model family's scale,
  LoRA fine-tuning overtakes GEPA on narrow tasks by ~50 samples, latest at
  4B (arXiv:2612.05231) — the pivot's axis, measured. Optimizer mechanics
  also sharpened: the feedback archive, not lineage inheritance, carries
  reflective gains (arXiv:2612.11786), and a recurring-error threshold gates
  reflection noise (arXiv:2612.15968) — both point again at the reflection
  columns (decomposed feedback) as the highest-value reopener.
- **Afternoon pass (2026-12-25): the guardrail convergence now has its
  budget-allocation layer, and it prices our acceptance gate.** BudgetAPO
  (arXiv:2610.05671) completes the set era-06 paid to discover — budget
  compliance (PS-Harness), budget allocation and stop decisions (RLMOpt), and
  now noise-adaptive evaluation spending: size each task's evaluation slice to
  its measured noise, make every accept/reject a paired comparison on a fixed
  slice, and default to returning the seed. GEPA returning its seed in 86% of
  250-call runs (vs 13%) means tight-budget nulls are often "never left the
  seed," not "searched and found nothing" — and exp021 (300 calls) was exactly
  a tight-budget run whose fixed-slice scalar selection produced the
  held-out regression. Gap residues all hold: decomposed-feedback transfer
  evidence remains single-source, and nothing new on turn caps or 4B/25-turn
  agents.
- **Night pass (2026-12-25): the selection-audit cluster gained its terminal
  mechanism — objective invariance.** Meta-objective collapse
  (arXiv:2609.01615, full entry above) completes the diagnosis chain the last
  two passes built: benchmark-guided search overfits with as little as one bit
  of feedback per round (2612.18423), best-prompt gains can sit below the
  selection null (2611.40858), and now the terminal case — where the
  validation objective is statistically invariant to the correspondence being
  learned, evolved prompts beat neither their seed nor a structure-broken
  control and buy only "instruction polish and validation overfitting." Its
  invariance-oracle pre-check (can the val metric separate genuine from
  broken pairing?) is cheaper than the noise-floor measurement we derived
  empirically and should run first in any reopened line. Still single-turn
  and non-agentic; the decomposed-feedback transfer evidence stays
  single-source, and the turn-cap and 4B/25-turn residues are unchanged.
- **Sixth pass (2026-12-26): the routed prompt-template lead closed as
  cross-registered; set-level diagnosis gained a fourth optimizer.** The
  tools pass's routed lead (arXiv:2509.18076) lands here only as a compact
  pointer: structure-beats-free-form for function-call generation is a
  design rule our benchmark-pinned call format already satisfies, not a
  prompt-search lever. RPT (arXiv:2605.21781, full entry above) extends the
  set-level-diagnosis family (MEMO's error-frequency memory, UPO's pattern
  clusters) with a function-call-returned diagnostic report and
  calibration-aware selection — still in-distribution evidence, so all
  three dated residues hold: decomposed-feedback transfer single-source,
  turn-cap null, 4B/25-turn null.
- **Seventh pass (2026-12-26 afternoon): reflective optimization gained its
  input-curation layer, evaluated on multi-turn agents.** GEPA-Curator
  (arXiv:2610.37651, full entry above) publishes the filter for the exact
  failure mode era-06 measured in its reflection channel — failures from
  stochastic execution, noisy judges, or harness limits are harmful learning
  signal — with gains up to 20.7% over GEPA on AppWorld/τ-bench-family agents,
  the closest optimizer-evidence setting to ours after RLMOpt's BFCL arm. The
  guardrail family now spans the full noise-control stack: which tasks
  (GEPA-Curator, p1), which errors (MEMO), which evaluation slice (BudgetAPO),
  which selection statistic (the selection audits). Boundary: in-distribution
  accounting, frontier optimizer models, no 4B subject, and curation is
  orthogonal to feedback decomposition — all three dated residues hold.

- **Eighth pass (2026-12-26 night): the multi-objective axis gained its
  budget-allocation member and its GEPA-native form.** MO-CAPO
  (arXiv:2605.18869, full entry above) jointly optimizes performance and a
  deployment-oriented inference-cost objective with budget allocation, and
  contributes the noisy-R2/approximation-gap robustness readout for
  optimizer-discovered fronts; MO-GEPA (arXiv:2612.41428, full entry above)
  moves the same axis inside reflective evolution — a diversity-aware
  archive retaining 36% fewer prompts at 99.2% of training hypervolume,
  front persistence on test data in 12/18 runs, and the cost objective
  nearly free on accuracy (within 0.03 at 2.3-9.2x lower inference cost).
  The reopeners list now spans the objective-encoding spectrum — clamps
  (our 4k cap), constraints (CAPO), semantic evolution (MOPrompt), and now
  budget-allocated and reflective multi-objective search. Boundaries:
  single-turn tasks, no agents, same-distribution test splits — all three
  dated residues hold.

- **Tenth pass (2026-12-27 afternoon): the constraint axis acquired its
  externalization pole.** StateGate (arXiv:2611.01585, full entry above) is
  the third independent statement that prompt-carried constraints do not
  bind in long chains (Feedback-That-Backfires measured it for repetition;
  CAPO encoded constraints in the optimizer's objective), and contributes
  the formal version: decouple constraint content from its textual carrier
  and enforce it via deterministic runtime gates, with compliance provably
  context-size independent. For any reopened line this sharpens the CAPO
  reopener into a design rule — constraints that must hold (turn budget,
  restraint) belong in the harness, the same boundary PRISM/AnchorOpt draw
  from the optimization side. Evidence is a single security-domain task,
  so all three dated residues hold: decomposed-feedback transfer
  single-source, prompt-opt-under-cap unstudied, 4B/25-turn unstated.

- **Eleventh pass (2026-12-27 night): the audit cluster gained its
  mechanism-attribution control, the reflection channel its harm audit, and
  the externalization pole its benchmark instance.** DCPS
  (arXiv:2611.22605, full entry above) shows a frozen-generator
  generate-and-select control — "no learned update, reflection, or
  evolution" — matches GEPA on structured tasks at lower cost: reported
  optimizer gains conflate mechanism with sampling budget, which
  re-attributes exp10's val gain to the step every optimizer shares and
  adds the control arm any reopened line must run. The Critic Can Hurt
  (arXiv:2611.19037, full entry above) prices the reflection channel
  against a no-critic floor — a naive critic drives search below random on
  7/8 datasets, and directional errors are the costly kind — the audit
  design era-06's guardrail-accumulating reflection never had. SCOPE
  (arXiv:2610.31062, full entry above) upgrades StateGate's single-task
  existence proof to a benchmark: compiled predicate programs beat
  prompt-optimization baselines for enforcement and transfer across models
  without re-optimization — constraints outside the prompt survive model
  swaps where prompts drift (the PromptBridge counterpoint). All three
  dated residues hold: decomposed-feedback transfer single-source,
  prompt-opt-under-cap unstudied, 4B/25-turn unstated.

- **Thirteenth pass (2026-12-28 afternoon): the beyond-prompts surface
  gained its held-out benchmark, and the selection audits their
  verifier-side member.** RSIBench (arXiv:2612.41450, full entry above)
  puts the PRISM/AnchorOpt/PS-Harness surface under a transfer protocol
  — harness self-revision with weights fixed, accepted on training-task
  improvement, scored on held-out tasks — and finds the outcome
  model-dependent: +8.33 pp held-out for one frontier model,
  train-positive/held-out-negative for another, with cross-domain
  variance. That converts era-06's negative transfer from anomaly to
  boundary condition — the same protocol succeeds or fails by model and
  gate quality, which is what the reopeners list already conditions on.
  Rewriting Their Own Rules (arXiv:2612.36177, full entry above) names
  the gate mechanism: violations follow the gate's labels, a gate
  corrupted by specification-contradicting tests rejects the
  generalizing prohibition, and one wrong test removes a correct gate's
  advantage — pricing the assertion audit as a prerequisite for any
  prompt-selection reuse of eval labels. The turn-cap residue gained
  its second mechanism paper (arXiv:2612.35787, gap one-liner below):
  repeated wrong answers in history are followed with form- and
  order-dependent probability, and correcting/deleting them removes most
  later errors where rejection instructions do little — the
  failure-record rewrite surface again, now measured at up to 72B.

- **Fourteenth pass (2026-12-28 night): the bloat axis gained its
  structural-evolution member, built for the evaluation regime era-06
  actually occupied.** StePO (arXiv:2612.41747, full entry above) targets
  the exact dynamics era-06 measured — "over successive rounds accumulated
  edits bloat the prompt with redundant and contradictory rules" under
  "slow, noisy and costly" evaluation — and makes organization the
  optimization target: how far to edit, which structural moves to allow,
  which spans to keep, and what to compress are all decided by measured
  outcomes. It beats GEPA at matched budget on two benchmarks, beats a
  coding agent with full training-artifact access on its internal one, and
  cuts its 55k-char prompt 37% at no metric cost — length recoverable by
  search design, not only clampable. All dated residues hold: no tool
  agents, turn caps, 4B subjects, or held-out-transfer accounting.

- **Fifteenth pass (2026-12-29 morning): the audit cluster gained its
  rerun-noise member, the structural axis its order face, and the budget
  layer its stopping rule.** Edit-or-Rerun (arXiv:2612.42874, full entry
  above) decomposes accepted reflective edits and finds rerun noise
  reproducing at least 45% of their gain (exceeding it on two tasks;
  unchanged parent above its recorded score in 52% of reruns; seeing a
  failure worth 0-1 points in the randomized arm) — the control arm the
  reopeners protocol lacked, and a sharper statement that trigger repairs
  are not evidence of learning from failures. OrderCover (arXiv:2612.42939,
  full entry above) opens prompt-component order as a content-preserving
  surface: headroom real and composable with GEPA/MIPROv2, but nearly
  saturated by budget-matched random and CI-includes-zero on application
  prompts — the generate-and-select caution on the structural surface.
  Constant Share (arXiv:2612.45343, full entry above) proves stall-based
  stopping uninformative and full-run self-improvement potentially
  net-negative, with a score-blind 4%-of-calls share worst-case
  near-optimal. All three are single-turn and non-agentic; the dated
  residues hold: decomposed-feedback transfer single-source,
  prompt-opt-under-cap unstudied, 4B/25-turn unstated.

- **Sixteenth pass (2026-12-29 afternoon): the routed lead landed, and the
  harness-optimization cluster gained its multi-objective member, its
  scope-adaptive member, and a benchmark-family datapoint.** NavRSI
  (arXiv:2612.25663, full entry above) puts the Pareto frontier to work on
  the harness surface — MO-GEPA's objective machinery applied to prompt and
  hook edits under matched token budgets, claiming cross-benchmark
  generalization; SEAMS (arXiv:2612.44407, full entry above) makes the
  modification scope itself adaptive (freeze/unfreeze editable components
  against editing feedback) and reports OOD transfer (Terminal-Bench to
  SWE-bench Verified, no further adaptation); RSI-Galaxy (arXiv:2612.41368,
  compact below) contributes the cluster's first AutomationBench datapoint
  (+6.33 pp, weights fixed) with its SFT internalization stage
  constraint-banned and routed to the distillation note. Read with
  RSIBench's model-dependence, held-out transfer on the harness surface is
  now a boundary-condition question (which model, which scope policy, which
  objective set) — the same shape as era-06's prompt-level verdict, now
  with three method-scale answers the reopeners protocol can check. The
  phrase-anchored recency and transfer/overfitting sweeps were null
  (nothing newer than Constant Share on the "prompt optimization" surface);
  the "system prompt"/agent-harness vocabulary sweep — the thirteenth
  pass's lesson applied — surfaced all three. Dated residues hold:
  decomposed-feedback transfer single-source, prompt-opt-under-cap
  unstudied, 4B/25-turn unstated.

- **Eighteenth pass (2026-12-30): the acceptance-gate stack gained its
  drift-certificate member.** Audited drift certificates (arXiv:2612.46720,
  full entry above) bound what an accepted prompt edit may have changed on
  dimensions no test covers — costly checks on a hidden random subset of
  edits, a conformal bound on the unaudited rest, and a demonstration that a
  limit fitted only to the measured dimension misses a quarter of the actual
  behavior change. The reopeners protocol's gate stack now separates four
  failure channels: sampling noise (>2-SE, paired blocks), val-objective
  blindness (invariance oracle), gate-label capture (±prohibition audit),
  and unmeasured-dimension drift (audited certificate). The pass also
  surfaced Ruler-SI (arXiv:2612.43788), already compact-registered by the
  2026-12-29 evening methodology pass in
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md),
  which names this note as its method-half home — not re-registered. All
  three dated residues hold: decomposed-feedback transfer single-source,
  prompt-opt-under-cap unstudied, 4B/25-turn unstated.

- **Nineteenth pass (2026-12-30 afternoon): the central question gained a
  registered third-party non-inferiority test, and the budget layer its
  record-reuse member.** Written Instructions Versus Searched Prompts
  (arXiv:2610.05533, full entry above) restates the era-06 headline
  shape under pre-registration — one short written instruction meets a
  five-point non-inferiority rule against four searched harnesses
  (Qwen3-1.7B, SmolLM3-3B) and two clean-start harnesses (Qwen3-14B) at
  16-23% of their input tokens — and its constant-answer/thinking-off
  controls attribute most measured harness gain to format and
  thinking-mode effects rather than search, with a strict literal-format
  scorer reversing the letter-task result (criterion sensitivity inside
  the prompt-search readout). DPFR (arXiv:2612.41113, compact below) is
  the evaluation-cost mechanics half: dependency-projected memoization of
  evaluation records across candidate revisions, with the
  stale-reflection-input hazard for unsound keys. Both surfaced only via
  the pass's added "prompt search"/"prompt evolution" vocabulary
  extension — neither abstract contains "prompt optimization." All three
  dated residues hold: decomposed-feedback transfer single-source,
  prompt-opt-under-cap unstudied, 4B/25-turn unstated — both new items
  are single-turn.

- **Twentieth pass (2026-12-30 night): the routed lead landed with a
  corrected ID, and the memory surface gained its acceptance, governance,
  and audit members.** DAEDALUS (arXiv:2610.08048, full entry above —
  routed as arXiv:2612.45296, which is the OMNIVIA speech TR the
  2026-12-30 evening frontier-recipes pass judged out; the ID in the
  synthetic-data pass's routing line is the correct one) puts test-time
  memory on our exact benchmark: heuristics derived from solver failures
  but "accepted only after the solver repeatedly succeeds with that
  heuristic in context," evaluated on AppWorld, τ²-bench, and
  AutomationBench — constraint-legal by construction, and the
  positive-acceptance counterpart to the never-regress-to-seed gate: the
  repair for era-06's guardrail-accumulating reflection channel is
  requiring a candidate insight to demonstrate repeated success before it
  enters context. EGE (arXiv:2611.16378, full entry above) formalizes the
  adoption layer the checkpoint-read gates run by convention — fresh
  paired audits, capability non-inferiority, evaluator calibration, and a
  cumulative degradation bound along a versioned reference lineage with
  bridge-tested reference replacement, the champion-succession problem in
  estimator form. Honest Lying (arXiv:2605.29463, full entry above) prices
  the memory-content side: stored reflections can be confidently wrong and
  self-reinforcing (0/121 reflections naming the correct object), with
  programmatic extraction of trajectory-level failure signals the repair —
  the per-assertion columns' published shape. SkillEvolBench
  (arXiv:2605.24117, compact below) is the surface's boundary-condition
  benchmark: skill gains unstable under frozen deployment, raw-trajectory
  reuse often beating distilled skills. All three dated residues hold: the
  transfer/overfitting cross returned only already-ingested or judged-out
  items (decomposed-feedback transfer stays single-source), the recency
  sweep's one new on-phrase posting is off-lens security (nothing on
  prompt-opt-under-cap), and none of the new entries states 4B/25-turn
  evidence.

- **Twenty-first pass (2026-12-31): the audit cluster gained its item-level
  member, the acceptance stack its adversarial-validation member, and the
  optimizer side its trained-writer datapoint.** RFDPO (arXiv:2610.19084,
  full entry above) makes recovery/regression/churn the optimizer's own
  feedback channel — a single-item net change concealing up to 17 changed
  outcomes is the noise-floor mechanism at item level — and its 40%
  churn-reduction ablation is item-axis decomposed-feedback evidence whose
  readout is churn, not held-out transfer. RLPE (arXiv:2610.19062, full
  entry above) is the DCAPO shape pushed further: an RL-trained 9B writer
  beats GEPA/TextGrad on 2/3 benchmarks, and the learned prompting
  capability generalizes across task-model families and scales where prompt
  text drifts. SAGA (arXiv:2612.47508, full entry above) makes the
  acceptance gate adaptive — attacker-searched failing tests plus audit and
  rollback cut unsafe deployments to 0.3-13.9% of rounds against 27.9% for
  the fixed suite. A vocabulary-sweep compact (the shared-decision-ontology
  paper, arXiv:2612.48057) adds the externalization pole's
  agent-interchangeability datapoint and its agent-drafted-rule
  unsoundness rate (31/296 packages that pass every automatic check are
  wrong). All three dated residues hold: decomposed-feedback transfer stays
  single-source (RFDPO's ablation readout is churn), the multi-turn/agentic
  cross surfaced nothing on prompt-opt-under-cap, and none of the four
  states 4B/25-turn evidence.

- **Twenty-fourth pass (2027-01-01): the harness-RSI cluster gained its
  editor-capability member — the compounding question is measured, and the
  answer is no.** Waiting for Gödel (arXiv:2612.06167, full entry above)
  splits the editor from the target in harness self-modification and finds
  the artifact improving (validation performance, fewer tokens per edit)
  while the editor's own improving capability does not — "even with
  explicit selection for editor advantage" — and a "simple prompt change
  substantially narrows the reported advantage of evolved editors" in prior
  work. Two imports for the reopeners protocol: bank artifact gains, not
  compounding editor gains; and treat any editor-side claim as
  prompt-confoundable until the prompt-matched control runs (the 2610.05533
  attribution discipline inside RSI measurement). All three dated residues
  hold: the pass's searches surfaced nothing on decomposed-feedback transfer
  (still single-source), prompt-opt-under-cap (still unstudied), or
  4B/25-turn evidence (still unstated).

- **Twenty-fifth pass (2027-01-01, afternoon): the reflection-memory surface
  gained its store-management member.** SCOPE (arXiv:2512.15374, full entry
  above) routes execution-trace-derived guidelines between tactical and
  strategic memory, refining the strategic store through conflict
  resolution, subsumption pruning, and consolidation — the first ingested
  mechanism with explicit contradiction-resolution and subsumption
  operations on the accumulated-guideline store, rather than gating what
  enters it (MEMO, GEPA-Curator, DAEDALUS) or restructuring the prompt
  around it (StePO). For the reopeners protocol this is the missing middle
  layer: guardrail contradictions of the era-06 kind (the 95-line prompt
  that cut writes) would be resolved or pruned in-store rather than clamped
  downstream. Its v1 posting (2025-12-17) predates every ingestion window —
  surfaced via its v3 revision (2026-12-14) by the pass's web-search recency
  query, the RFDPO/RLPE/Gödel window failure again. All three dated
  residues hold: HLE-only in-distribution evidence (decomposed-feedback
  transfer stays single-source), no turn caps, no 4B subject.

- **Twenty-seventh pass (2027-01-02): the harness-transfer cluster gained
  its interface member, and compositional search its budget-allocation
  member.** RHE (arXiv:2612.33053, full entry above) names the transferable
  unit explicitly — behavioral rubrics decoupled from harness implementation,
  discovered on one environment and transferring to another — so held-out
  transfer on the harness surface is now a four-axis boundary-condition map
  (model per RSIBench, scope policy per SEAMS, content guard per RAS,
  specification interface per RHE), and the constraint-externalization pole
  (StateGate/SCOPE) gains its optimizer-side counterpart: the decoupling that
  makes runtime gates context-size independent is the same one that makes
  rubrics implementation-independent. MESH-Harness (arXiv:2610.05300, compact
  below) moves the budget-allocation axis (BudgetAPO, Constant Share, RLMOpt)
  onto compositional module search with bandit credit assignment. Both were
  window failures — RHE posted 2026-12-20 outside every prior newest-25/30
  window, MESH posted 2026-10-04 before ingestion began and surfaced only via
  a citation inside the judged-out unifying framework (arXiv:2611.22299). The
  dated residues hold: rubrics are adjacent decomposed-feedback mechanism
  evidence, not a granularity × transfer ablation (single-source stands), and
  neither states turn caps or 4B/25-turn evidence.

## Open questions / gaps (updated 2027-01-02)

- **Decomposed-feedback ablation on our real set never ran.** Era-06 mirrored per-
  assertion results into GEPA's reflection columns (the tooling 2610.12601 would call
  the causal ingredient) but candidate selection stayed scalar (mean-pc, then
  pass-rate). Whether decomposed per-dimension feedback flips our negative transfer is
  unknown — one paper (2610.12601, a citation-verifier research agent) says yes; nothing
  tests it on a 25-turn tool-agent benchmark.
  - *2026-12-24 evening:* two more optimizers adopt decomposed feedback as the design
    center — ProPO's multi-dimensional composite rewards (rubric + process-logic;
    in-distribution evidence only) and UPO's pattern-clustered review units (up to
    195× fewer review units). Held-out-transfer evidence remains single-source
    (2610.12601); the local per-assertion ablation on the real set remains the top
    reopener.
  - *2026-12-25 morning:* still single-source for the held-out-transfer claim —
    targeted queries (decomposed / per-dimension feedback × transfer) surface
    only 2610.12601 and its mirrors. Adjacent mechanism evidence did arrive:
    the feedback archive, not prompt lineage, carries reflective gains
    (arXiv:2612.11786); a recurring-error frequency threshold suppresses
    sample-specific reflection noise (arXiv:2612.15968); and the selection
    side is now quantified end-to-end (arXiv:2612.18423, arXiv:2611.40858).
    The local per-assertion ablation on the real set remains the reopener.
  - *2026-12-25 afternoon:* re-searched with two further query shapes
    (per-dimension feedback × held-out generalization; overfitting/negative
    transfer × agent) — still single-source: only 2610.12601 and its mirrors
    surface. Dated null; the local per-assertion ablation remains the reopener.
  - *2026-12-25 night:* re-searched a third time (transfer × meta-learning
    and held-out-user shapes) — still single-source for decomposed-feedback
    held-out transfer. New adjacent mechanism only: meta-objective collapse
    (arXiv:2609.01615, full entry above) names the terminal selection
    failure — a validation objective invariant to the learned correspondence
    rewards only polish and overfitting — and its invariance-oracle pre-check
    belongs at the front of any reopened per-assertion ablation. The local
    ablation on the real set remains the reopener.
  - *2026-12-26 sixth pass:* re-searched (two further query shapes) — still
    single-source for held-out transfer. New adjacent mechanism only: RPT
    (arXiv:2605.21781, full entry above) makes the reflection unit a
    set-level recurring-failure-mode report returned by an optimizer-side
    diagnostic function call, with accumulated report memory — the
    decomposed-feedback family's fourth member, in-distribution evidence
    only. The local per-assertion ablation on the real set remains the
    reopener.
  - *2026-12-26 afternoon (seventh pass):* re-searched — still single-source
    for held-out transfer. The new input-curation layer (GEPA-Curator,
    arXiv:2610.37651, full entry above) filters which tasks and failures
    enter optimization but leaves feedback granularity untouched, so it is
    adjacent mechanism evidence, not a second transfer source. The local
    per-assertion ablation on the real set remains the reopener.
  - *2026-12-26 night (eighth pass):* re-searched — still single-source for
    held-out transfer; the pass's two new entries (MO-CAPO, MO-GEPA, full
    entries above) evaluate robustness on same-distribution test splits, so
    they extend the cost and selection axes, not the transfer evidence. The
    local per-assertion ablation on the real set remains the reopener.
  - *2026-12-27 morning (ninth pass):* re-searched — dated null; fresh
    December postings and an arXiv recency sweep resolve to off-lens domains
    or already-ingested optimizers, so held-out-transfer evidence remains
    single-source (2610.12601). The local per-assertion ablation on the real
    set remains the reopener.
  - *2026-12-27 afternoon (tenth pass):* re-searched (API sweeps:
    prompt-optimization recency; × overfitting/generalization/held-out/
    transfer) — still single-source; the sweep's fresh December postings
    resolve to already-ingested optimizers and off-lens domains. The local
    per-assertion ablation on the real set remains the reopener.
  - *2026-12-27 night (eleventh pass):* re-searched (three arXiv API
    sweeps — recency, transfer/overfitting shape, multi-turn/agentic
    shape) — still single-source for held-out transfer; the pass's new
    entries all use in-distribution accounting (DCPS scores candidates on
    validation data; the critic-harm audit is a search-loop audit; SCOPE
    enforces rather than optimizes for transfer). The local per-assertion
    ablation on the real set remains the reopener, now with the DCPS
    control and the four-arm critic audit as required arms.
  - *2026-12-28 morning (twelfth pass):* re-searched — dated null again;
    the recency sweep shows no new prompt-optimization posting since the
    eleventh pass (newest 2026-12-23), and the transfer/overfitting
    sweep resolves to already-ingested or off-lens items, so
    held-out-transfer evidence remains single-source (2610.12601). The
    local per-assertion ablation on the real set remains the reopener.
  - *2026-12-28 afternoon (thirteenth pass):* re-searched (the
    phrase-anchored recency sweep showed nothing new; an abs:"system
    prompt" vocabulary sweep surfaced two phrase-hidden candidates) —
    held-out-transfer evidence for prompt/harness optimization now has
    a second benchmark-scale source, but on the model axis rather than
    the feedback-granularity axis: RSIBench (arXiv:2612.41450, full
    entry above) finds harness-revision transfer model-dependent. The
    decomposed-feedback transfer claim stays single-source (2610.12601);
    the local per-assertion ablation on the real set remains the
    reopener.
  - *2026-12-28 night (fourteenth pass):* re-searched — still
    single-source; the recency sweep's one new optimizer posting (StePO,
    arXiv:2612.41747, full entry above) uses in-distribution accounting on
    text-to-image/BBH benchmarks, and the transfer/overfitting sweep
    resolves to already-ingested or off-lens items. The local
    per-assertion ablation on the real set remains the reopener.
  - *2026-12-29 morning (fifteenth pass):* re-searched — still
    single-source for held-out transfer; the overfitting/transfer sweep
    resolves to already-ingested items. Adjacent mechanism only: the
    rerun-noise decomposition (arXiv:2612.42874, full entry above) shows
    accepted reflective edits' trigger repairs are largely rerun noise — a
    required control arm for the reopener, not a second transfer source.
    The local per-assertion ablation on the real set remains the reopener.
  - *2026-12-29 afternoon (sixteenth pass):* re-searched (the web-search
    backend rate-limited again; three arXiv API sweeps — phrase-anchored
    recency, the transfer/overfitting cross, and an agent-harness
    vocabulary sweep) — still single-source for the feedback-granularity ×
    held-out claim. NavRSI's NavSkill (arXiv:2612.25663, full entry above)
    adopts per-objective experience distillation as its guidance signal but
    reports cross-benchmark generalization of the search, not a granularity
    ablation; the harness surface now carries heterogeneous transfer
    accounting (model-dependent per RSIBench, cross-benchmark per NavRSI,
    OOD per SEAMS) with feedback granularity varied nowhere. The local
    per-assertion ablation on the real set remains the reopener.
  - *2026-12-29 night (seventeenth pass):* re-searched — dated null;
    four arXiv API sweeps (phrase-anchored recency, the
    overfitting/held-out/generalization cross, the agent-harness
    vocabulary sweep, and the multi-turn/agentic cross; the web-search
    backend rate-limited 429 again) surface nothing new on-lens — the
    newest phrase-anchored posting remains Constant Share (2026-12-28)
    and the vocabulary sweep's fresh 2026-12-28/29 postings are all
    off-lens domains. Held-out-transfer evidence remains single-source
    (2610.12601); the local per-assertion ablation on the real set
    remains the reopener.
  - *2026-12-30 (eighteenth pass):* re-searched — still single-source for
    held-out transfer. The pass's one new entry (arXiv:2612.46720, full
    entry above) is a drift-certificate instrument with no transfer claim,
    and Ruler-SI (arXiv:2612.43788) is a validation-budget instrument
    already compact-registered in benchmarks-and-eval-methodology.md; the
    local per-assertion ablation on the real set remains the reopener.
  - *2026-12-30 afternoon (nineteenth pass):* re-searched — still
    single-source for held-out transfer. The pass's one full entry
    (arXiv:2610.05533) is a registered non-inferiority null for
    search-vs-written-instruction, not a feedback-granularity ablation,
    and DPFR (arXiv:2612.41113, compact below) is evaluation-cost
    mechanics; the local per-assertion ablation on the real set remains
    the reopener.
  - *2026-12-30 night (twentieth pass):* re-searched — still single-source
    for held-out transfer. The transfer/overfitting cross (arXiv API)
    resolves entirely to already-ingested or judged-out items; the pass's
    new entries vary the acceptance channel (DAEDALUS's repeated-success
    gate), the adoption decision (EGE), and the memory content (Honest
    Lying), not feedback granularity. The local per-assertion ablation on
    the real set remains the reopener.
  - *2026-12-31 (twenty-first pass):* re-searched — still single-source for
    the per-dimension × held-out claim. RFDPO (arXiv:2610.19084, full entry
    above) adds item-axis evidence (item-level feedback cuts churn 40% at
    similar net gains) with honest held-out accounting (val 7.9 vs held-out
    5.2 points), but its ablation readout is churn, not held-out transfer,
    so granularity-×-transfer evidence remains 2610.12601 alone. The local
    per-assertion ablation on the real set remains the reopener.
  - *2026-12-31 afternoon (twenty-second pass):* re-searched — dated null
    again. The phrase-anchored recency sweep and the
    overfitting/held-out/generalization/transfer cross (the sweep that
    surfaced RFDPO and RLPE last pass) resolve entirely to already-ingested
    or previously-judged-out items — the newest on-phrase posting remains
    the off-lens security paper arXiv:2612.47859 (2026-12-30) — so
    granularity-×-transfer evidence remains 2610.12601 alone. The local
    per-assertion ablation on the real set remains the reopener.
  - *2026-12-31 night (twenty-third pass):* re-searched — still
    single-source for the per-dimension × held-out claim. The pass's
    one new registration (arXiv:2612.45639, compact below) is
    model-axis component decomposition — which prompt parts transfer
    across foundation models — not feedback granularity; the
    transfer/overfitting web cross resolved to already-ingested
    items. The local per-assertion ablation on the real set remains
    the reopener.
  - *2027-01-01 (twenty-fourth pass):* re-searched — still single-source
    for the per-dimension × held-out claim. The pass's one new registration
    (Waiting for Gödel, arXiv:2612.06167, full entry above) measures
    editor-capability compounding in harness self-modification, not
    feedback granularity, and the phrase-anchored recency sweep shows no
    new on-phrase posting since the twentieth pass's judged-out
    arXiv:2612.47859 (2026-12-30). The local per-assertion ablation on the
    real set remains the reopener.
  - *2027-01-01 afternoon (twenty-fifth pass):* re-searched — still
    single-source for the per-dimension × held-out claim. The pass's one
    new entry (SCOPE, arXiv:2512.15374, full entry above) is
    guideline-store organization (conflict resolution, subsumption
    pruning, tactical/strategic routing) with HLE-only in-distribution
    evidence; the local per-assertion ablation on the real set remains
    the reopener.
  - *2027-01-01 night (twenty-sixth pass):* re-searched — still
    single-source for the per-dimension × held-out claim. The pass's
    one new registration (RAS, arXiv:2612.33746, compact below) ties
    its unseen-campaign transfer to enforced procedures-not-answers
    content, not to feedback granularity, so it extends the
    boundary-condition map without touching the granularity axis; the
    local per-assertion ablation on the real set remains the reopener.
  - *2027-01-02 (twenty-seventh pass):* re-searched (three arXiv API sweeps
    plus a web-search batch) — still single-source for the per-dimension ×
    held-out claim. RHE (arXiv:2612.33053, full entry above) is adjacent
    mechanism evidence: its behavioral rubrics are a structured decomposition
    of execution evidence and they transfer cross-environment, but the
    ablated axis is the specification interface, not feedback granularity.
    The local per-assertion ablation on the real set remains the reopener.
- **No ingested paper studies prompt optimization under a hard turn cap.** Our dominant
  real-100 failure shape — flailing at the 25-turn cap with 2-3x the calls — has no
  literature counterpart; GEPA's tasks are single-turn, PROMST/CAPO don't study budget-
  capped flailing. Genuine gap; CAPO's constraint encoding is the nearest preventive.
  - *2026-12-24 evening:* still no paper — targeted searches surfaced only engineering
    blog posts and repository issues about repeated-tool-failure loops. Preventive
    machinery now exists (PS-Harness budget compliance; RLMOpt budget allocation and
    stop decisions), but turn-capped flailing itself remains unstudied in the
    literature.
  - *2026-12-25 morning: partially answered — the flailing mechanism is now
    published; prompt-optimization-under-cap remains unstudied.* Feedback That
    Backfires (arXiv:2608.23651, full entry above) measures our failure shape
    directly: small agents repeat the call they just watched fail (repeat
    probability 0.06 → 0.54), the verbatim surface form of the failed call does
    the damage, prompt-side "do not repeat" instructions do not fix it, and a
    runtime failure-record rewrite removes 76% — flailing is a harness defect,
    not a prompt defect. Production-scale corroboration: infinite agentic
    loops confirmed across 6,549 agent repositories via a static detector at
    91.9% precision (IAL-Scan, arXiv:2607.01641), and evidence-carrying
    termination gates COMPLETE on typed certificates plus deterministic replay
    instead of a turn cap (ECT, arXiv:2608.23623, fully synthetic tasks,
    single-author). Still unpublished: prompt optimization under a hard turn
    cap, and any of these mechanisms at 4B in 25-turn agents. Couples to the
    conditional turn-budget shaping gap in [README.md](README.md).
  - *2026-12-25 afternoon:* both residues hold. The nearest new neighbor,
    BudgetAPO (arXiv:2610.05671, full entry above), prices the
    *evaluation*-call budget (noise-adaptive slice sizing; seed returned in
    13% of runs vs GEPA's 86% at 250 calls) — its budget is metric calls, not
    agent turn caps, so turn-capped flailing under prompt optimization stays
    unstudied. The 4B/25-turn residue also holds: fresh Qwen3.5-4B hits are
    RL-training papers already registered elsewhere (e.g., MT-GRPO
    arXiv:2604.02869, agentic-rl-methods.md), not prompt-optimization
    evidence. Dated null on both.
  - *2026-12-25 night:* dated null on both again — three fresh query
    batches (turn-cap/budget, decomposed-feedback transfer, 4B multi-turn
    agent) surfaced only already-ingested papers (PS-Harness, the
    deep-research transfer study) and off-topic hits; prompt optimization
    under a hard turn cap and any 4B/25-turn prompt-optimization evidence
    remain unstudied.
  - *2026-12-26 sixth pass:* dated null on both again — fresh searches
    surfaced only already-ingested turn/budget papers (adaptive thinking
    budgets, arXiv:2604.05164, already a full entry in
    [reasoning-models-and-rl.md](reasoning-models-and-rl.md)) and an RL
    training paper routed elsewhere (arXiv:2610.35013); prompt optimization
    under a hard turn cap and any 4B/25-turn prompt-optimization evidence
    remain unstudied.
  - *2026-12-26 afternoon (seventh pass):* dated null on both again —
    turn/budget queries resolve only to RL training papers already
    registered elsewhere (BudgetMix arXiv:2611.06483,
    small-model-capacity.md; the budget-overspend taxonomy arXiv:2610.28409,
    reward-design.md), and GEPA-Curator moves the multi-turn optimizer
    evidence closer (AppWorld, τ-bench) but with frontier optimizer models
    and no 4B subject; prompt optimization under a hard turn cap and any
    4B/25-turn prompt-optimization evidence remain unstudied.
  - *2026-12-26 night (eighth pass):* dated null on both again — turn-budget
    and 4B-agent queries surface only already-ingested papers plus one
    off-lens hit (a prompt-injection turn-budget sensitivity study,
    arXiv:2605.30686 — security, not optimization); prompt optimization
    under a hard turn cap and any 4B/25-turn prompt-optimization evidence
    remain unstudied.
  - *2026-12-27 morning (ninth pass):* dated null on both again — arXiv
    sweeps of prompt-optimization × multi-turn and × overfitting/
    generalization surface only already-ingested optimizers, security and
    off-domain hits; prompt optimization under a hard turn cap and any
    4B/25-turn prompt-optimization evidence remain unstudied.
  - *2026-12-27 afternoon (tenth pass):* dated null on both again, with
    one new adjacent mechanism — StateGate (arXiv:2611.01585, full entry
    above; surfaced via an agents-vocabulary sweep after nine passes of
    "multi-turn" queries missed its "long-chain" phrasing) names the exact
    degradation shape ("prompts are written in full but steps are not
    executed in full") and externalizes constraint enforcement into
    deterministic runtime gates, but studies neither turn caps nor prompt
    optimizers under them; prompt optimization under a hard turn cap and
    any 4B/25-turn prompt-optimization evidence remain unstudied.
  - *2026-12-27 night (eleventh pass):* dated null on both again — the
    sweeps surface only already-ingested papers and off-lens hits (a
    white-box attention-manipulation threat model, arXiv:2612.39943,
    matched only via "adversarial prompt optimization"; a risk-certified
    guardrail prompt selector, arXiv:2611.20156 — security domain, same
    ruling as the injection-depth study; a VLM prompt-allocation paper,
    arXiv:2611.29336). SCOPE (arXiv:2610.31062, full entry above)
    evaluates over "multi-turn transcripts and tool-call trajectories" but
    is monitor-side enforcement — it neither optimizes prompts under a cap
    nor studies budget-capped flailing; prompt optimization under a hard
    turn cap and any 4B/25-turn prompt-optimization evidence remain
    unstudied.
  - *2026-12-28 morning (twelfth pass):* dated null on both again — the
    recency and multi-turn/agentic sweeps surface only already-ingested
    or judged-out papers plus fresh off-lens domains (video prompt
    optimization, VQA capability diagnosis, e-commerce
    generative-engine optimization); prompt optimization under a hard
    turn cap and any 4B/25-turn prompt-optimization evidence remain
    unstudied.
  - *2026-12-28 afternoon (thirteenth pass):* dated null on
    prompt-opt-under-cap again — but the flailing cluster gained its
    second mechanism paper: open-weight models up to 72B follow a
    repeated wrong answer in history with form- and order-dependent
    probability ("the same wrong content is followed far more as an
    answer to the question than as a statement"; after four identical
    wrong answers Qwen2.5 and Gemma-3 models of 7B and larger repeat at
    ~0.9 or above, the larger Llama models do not), and "correcting or
    deleting wrong answers removes most later errors; a user's
    rejection does little against a repeated one" (arXiv:2612.35787) —
    deletion and correction middleware over instruction, the same
    boundary as Feedback-That-Backfires, measured on error-following
    rather than call-repetition. Prompt optimization under a hard turn
    cap and any 4B/25-turn prompt-optimization evidence remain
    unstudied.
  - *2026-12-28 night (fourteenth pass):* dated null on both again — the
    recency, "system prompt", and multi-turn/agentic sweeps surface only
    already-ingested or judged-out papers plus off-lens domains (market
    game-theory prompt search, negotiation, safety enforcement); StePO
    evaluates under cost, not turn budgets; prompt optimization under a
    hard turn cap and any 4B/25-turn prompt-optimization evidence remain
    unstudied.
  - *2026-12-29 morning (fifteenth pass):* dated null on both again — the
    recency, transfer/overfitting, and "system prompt" sweeps surface no
    turn-cap or 4B-agent prompt-optimization paper (the phrase-anchored
    sweep's fresh hits are agent testing, safety reassessment, and
    observational-policy domains); prompt optimization under a hard turn
    cap and any 4B/25-turn prompt-optimization evidence remain unstudied.
  - *2026-12-29 afternoon (sixteenth pass):* dated null on both again — the
    vocabulary sweep's harness-RSI postings price tool-call cost inside the
    objective (NavRSI) or cut median turns as a byproduct of bounded
    evolution (RSI-Galaxy, 1.67x), but none studies prompt optimization
    under a hard turn cap, and NavRSI's five and SEAMS's three backbone
    models are unnamed in their abstracts (no 4B/25-turn evidence); prompt
    optimization under a hard turn cap and any 4B/25-turn prompt-optimization
    evidence remain unstudied.
  - *2026-12-29 night (seventeenth pass):* dated null on both again —
    the multi-turn/agentic cross resolves to already-ingested or
    judged-out items only, and the vocabulary sweep's fresh postings
    are off-lens (a sports-and-health product report,
    model-driven-engineering agent evals, audio-grounded spoken QA,
    VLM navigation, an embodied VLA model, a long-horizon translation
    benchmark); prompt optimization under a hard turn cap and any
    4B/25-turn prompt-optimization evidence remain unstudied.
  - *2026-12-30 (eighteenth pass):* dated null on both again — the
    audited-certificate study runs Qwen2.5-3B on single-turn prompt edits
    with no turn budgets, and the vocabulary sweep's other fresh postings
    are off-lens (physics/PDE program discovery, robotics, an OfficeQA
    competition-harness audit, a climate-services application); prompt
    optimization under a hard turn cap and any 4B/25-turn
    prompt-optimization evidence remain unstudied.
  - *2026-12-30 afternoon (nineteenth pass):* dated null on both again —
    four arXiv API sweeps (phrase-anchored recency, the
    transfer/overfitting cross, the agent-harness vocabulary sweep, and a
    "prompt search"/"prompt evolution" vocabulary extension) surface no
    turn-cap or 4B/25-turn prompt-optimization paper; both registered
    items are single-turn (FPB/MedMCQA non-inferiority comparisons;
    evolutionary-search record reuse). Prompt optimization under a hard
    turn cap and any 4B/25-turn prompt-optimization evidence remain
    unstudied.
  - *2026-12-30 night (twentieth pass):* dated null on both again — the
    phrase-anchored recency sweep's only new posting (arXiv:2612.47859,
    2026-12-30) is RL-based scratchpad compression for red-teaming
    reasoning monitors (security domain; "prompt optimization" appears
    only as the failed-elicitation baseline), and the memory-surface
    entries evaluate under inference cost, not turn caps; prompt
    optimization under a hard turn cap and any 4B/25-turn
    prompt-optimization evidence remain unstudied.
  - *2026-12-31 (twenty-first pass):* dated null on both again — the
    multi-turn/agentic cross resolves to already-ingested or judged-out
    items only, and none of the pass's four new items states turn caps or
    4B/25-turn evidence; prompt optimization under a hard turn cap and any
    4B/25-turn prompt-optimization evidence remain unstudied.
  - *2026-12-31 afternoon (twenty-second pass):* dated null on both again
    — three arXiv API sweeps (phrase-anchored recency, the
    transfer/overfitting cross, and the self-improving-agent/agent-harness/
    prompt-search vocabulary sweep; the web-search backend 429'd) surfaced
    no turn-cap or 4B/25-turn prompt-optimization paper, and none of the
    vocabulary sweep's fresh postings states a small-model subject at all;
    prompt optimization under a hard turn cap and any 4B/25-turn
    prompt-optimization evidence remain unstudied.
  - *2026-12-31 night (twenty-third pass):* dated null on both again
    — the phrase-anchored API recency sweep shows no new on-phrase
    posting since the twentieth pass's judged-out arXiv:2612.47859
    (2026-12-30), and the pass's one new item (arXiv:2612.45639,
    compact below) is single-turn structured prediction; prompt
    optimization under a hard turn cap and any 4B/25-turn
    prompt-optimization evidence remain unstudied.
  - *2027-01-01 (twenty-fourth pass):* dated null on both again — the
    vocabulary sweep's fresh 2026-12-31 postings are off-lens here (a
    local-serving system-prompt truncation audit, arXiv:2612.50961; an
    error-state SWE recovery benchmark, arXiv:2612.50907; an on-device
    weight-editing study, arXiv:2612.49590) or cross-registered elsewhere
    (Encoding Is Not Control, arXiv:2612.50760, lora-peft-for-rl.md), and
    the pass's one new entry states no turn caps and no 4B subject; prompt
    optimization under a hard turn cap and any 4B/25-turn
    prompt-optimization evidence remain unstudied.
  - *2027-01-01 afternoon (twenty-fifth pass):* dated null on both again
    — the phrase-anchored arXiv API recency sweep shows no new on-phrase
    posting since the twentieth pass's judged-out arXiv:2612.47859
    (2026-12-30), the "prompt evolution"/"self-improving agent"/"agent
    harness"/"system prompt" vocabulary sweep returns only items the
    twenty-fourth pass already enumerated (the 2026-12-31 posting set
    2612.50961/2612.50907/2612.50760/2612.49590 among them), and SCOPE
    states no turn caps and no 4B subject; prompt optimization under a
    hard turn cap and any 4B/25-turn prompt-optimization evidence remain
    unstudied.
  - *2027-01-01 night (twenty-sixth pass):* dated null on both again —
    the phrase-anchored recency sweep shows no new on-phrase posting
    since the twentieth pass's judged-out arXiv:2612.47859 (2026-12-30),
    the vocabulary and multi-turn/agentic sweeps return only items the
    twentieth through twenty-fifth passes already enumerated, and RAS
    (arXiv:2612.33746) states no turn caps and names only frontier
    executors; prompt optimization under a hard turn cap and any
    4B/25-turn prompt-optimization evidence remain unstudied.
  - *2027-01-02 (twenty-seventh pass):* dated null on both again — RHE's
    rubrics span "prompts, memory, tools, and middleware" but are evaluated
    without turn budgets, and MESH-Harness optimizes under evaluation-call
    budgets, not agent turn caps; prompt optimization under a hard turn cap
    and any 4B/25-turn prompt-optimization evidence remain unstudied.
- **Base-vs-adapter prompt drifting is untested locally and in the literature.**
  PromptBridge covers cross-model transfer; nothing covers same-model base vs
  finetuned-weights transfer, which is exactly our LoRA situation.
  - *2026-12-24 evening: largely answered at the literature level.* FST's Appendix
    B.3 is the direct experiment: a prompt optimized for the base model scores 17.9%
    on FST-trained weights vs 21.2% for the matched prompt (HoVer-hard, pass@1 over 8
    samples, 221 test problems), and its cycle ablation shows prompts mistune as the
    weights move. Supporting mechanisms: capability drift in LoRA adapters
    (arXiv:2603.22379), segment-level prompt-perturbation drift after LoRA
    (arXiv:2605.01605), and the RLVR language-drift impossibility result
    (arXiv:2610.02015 — drift is worst on tasks beyond base capability and cannot be
    constrained without paying reward). The local check (score the seed prompt on base
    vs the best checkpoint) is now literature-motivated, not just hygiene.
  - *2026-12-27 night (eleventh pass):* adjacent evidence only — SCOPE
    (arXiv:2610.31062, full entry above) shows compiled constraint
    programs "transfer to other models without further optimization," the
    gate-side counterpoint to PromptBridge's prompt drifting; the local
    base-vs-adapter prompt check remains unrun.
  - *2026-12-30 night (twentieth pass):* adjacent evidence only — DAEDALUS's
    accepted heuristics "also benefit agents from other model families"
    (environment-level operational knowledge transferring where
    PromptBridge says model-tuned prompts drift), and SkillEvolBench's
    frozen-deployment instability is the skill-surface counterweight; the
    local base-vs-adapter prompt check remains unrun.
  - *2026-12-31 (twenty-first pass):* adjacent evidence only — RLPE
    (arXiv:2610.19062, full entry above) shows the *capability* of writing
    prompts generalizing across task-model families and scales where
    PromptBridge says prompt *text* drifts; the local base-vs-adapter
    prompt check remains unrun.
  - *2026-12-31 night (twenty-third pass):* adjacent evidence only —
    the cross-model prompt-translation framework (arXiv:2612.45639,
    compact below) decomposes transferability by component ("semantic
    directives transfer reliably, whereas schema enforcement and
    provider-specific formatting require targeted adaptation") across
    different foundation models, still not same-model
    base-vs-finetuned weights; the local check remains unrun.
  - *2027-01-01 (twenty-fourth pass):* adjacent evidence only — Waiting
    for Gödel's editor-capability null (self-modified editors write no
    better edits than their initial counterparts) is the editor-side
    counterweight to RLPE's writer-capability transfer, still not
    same-model base-vs-finetuned prompt transfer; the local check remains
    unrun.
- **Prompt search after RL, not before.** All ingested optimizers run on frozen models;
  whether an RL-trained checkpoint has a different optimal system prompt (or responds
  to prompt search at all) is unexamined — and interacts with the entropy/breadth pain
  points.
  - *2026-12-24 evening: answered.* FST runs both sequential orders — RL-then-GEPA
    recovers only part of the joint gain (16.4% → 19.3% vs 21.2% joint on HoVer-hard),
    and neither sequential order reproduces a jointly adapted weight–prompt pairing —
    while E-SPL shows interleaved prompt evolution beats both RL-only and
    evolution-only baselines, including an agentic search setting. Neither is a
    25-turn tool agent at 4B/LoRA, and both need the constraint ruling first
    (in-loop reflection by a stronger model vs the author/validate/filter scope). The
    multi-prompt-rollout-group side effect (a zero-variance repair) may make this
    doubly attractive.
- **Never-pass tasks are outside every paper's scope.** p1's variance theory predicts
  prompt search fails when response variance dominates — the 42/100 never-pass pool is
  the extreme case; no paper addresses prompt optimization for tasks the model has
  never solved.
  - *2026-12-24 evening:* unchanged. The nearest new neighbor is FST's star-graph
    demonstration that early prompt-evolution cycles can extract task structure from
    a handful of rollouts and bootstrap RL's reward signal on a task with near-zero
    base reward — a q≈0 mechanism, but on a synthetic graph task, not never-pass
    carriers.
  - *2026-12-25 morning:* unchanged. New adjacent datapoint only: IPD
    (arXiv:2612.10844, compact pointer below) internalizes an evolving textual
    playbook into LoRA weights at Qwen3.5-4B via self-distillation — a
    constraint-gated alternative training path, not a never-pass mechanism.
- **"PASTA" unverified.** The ingestion brief named a PASTA prompt optimizer; arXiv
  search surfaces only unrelated papers under that acronym (diffusion sampling
  arXiv:2610.32390, a narrative-state dataset arXiv:2208.00329). Either misnamed or
  non-arXiv; not registered as an entry.
  - *2026-12-24 evening:* re-confirmed — the only arXiv PASTA remains the
    diffusion-sampling paper (2610.32390). Keep flagged as misnamed or non-arXiv.
- Compact pointers to profile next pass: the APO survey's "underexplored frontiers in
  constrained optimization and agent-oriented prompt design" section (arXiv:2502.11560);
  the DSPy five-use-case study (arXiv:2507.03620) for its per-task variance framing.
- Compact pointers added 2026-12-24 (evening): GPS (arXiv:2602.01970) — "prompt
  selection" in the curriculum sense (Bayesian prompt-difficulty inference for
  informative-batch selection during RL post-training); belongs in
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md), listed here only to keep
  the two senses of "prompt selection" from colliding. ProPS (arXiv:2511.21928) — an
  LLM inside the policy-optimization loop itself (linguistic + numerical reasoning),
  evaluated on Gymnasium control tasks; a lineage pointer for the prompt-search-vs-RL
  axis, not LLM-agent scale.
- Compact pointers added 2026-12-25 (morning): IPD (arXiv:2612.10844) —
  "internalizes evolving textual guidance into LoRA weights and discards all
  guidance at deployment"; across seven benchmarks on Qwen3-0.6B and
  Qwen3.5-4B it "raises three-domain accuracy by 13-15% with zero test-time
  prompt overhead, matches GRPO in half the time using 4.5-5.4x fewer
  rollouts, and matches one-round GEPA distillation at 15.9x lower cost" —
  the prompt-search-vs-RL axis at our exact base model; already cut-listed in
  [small-model-capacity.md](small-model-capacity.md) as a same-base
  alternative training path, and the self-distillation constraint ruling
  routes to [distillation-and-warm-start.md](distillation-and-warm-start.md).
  Copula (arXiv:2612.00629) — sound sharing of stochastic nodes across reruns
  of agentic systems; "prompt optimizers keep held-out quality equivalent at
  0.42-0.69 of the task model's GPU cost" — optimizer-run cost mechanics;
  primary home is
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)
  (paired-run variance and caching). DualBO (arXiv:2612.02673) — staged
  strategy-oriented candidate generation "reduc[es] average pairwise F1 from
  0.68 to 0.32" (reflection rewrites produce local variants), with a dual-view
  GP surrogate combining "task-grounded correctness vectors with semantic
  prompt embeddings" for selection stability; competitive with reflection-based
  optimizers at fewer model calls. EACL 2027.
- Compact pointers added 2026-12-25 (afternoon): eXTC (arXiv:2605.29076) — a
  staged prompt→weights pipeline: structured prompt optimization learns a
  natural-language SOP ("rulebook"), distillation compresses SOP-grounded
  reasoning from a large teacher into a compact LM, then RL "expand[s]
  reasoning capabilities beyond the SOP," with stage-by-stage gains on
  complex-text classification. A sequential prompt-then-weights datapoint
  where the final weights surpass the prompt — but its middle stage is teacher
  distillation (constraint ruling routes to
  [distillation-and-warm-start.md](distillation-and-warm-start.md)),
  single-turn classification, no held-out-transfer test; registered for the
  sequencing axis only.
- Compact pointer added 2026-12-26 (sixth pass, closing the tools pass's
  routing): Guided-Structured Templates (arXiv:2509.18076, EMNLP 2025 Main)
  — cross-registered in [tool-use-training.md](tool-use-training.md) as a
  generation-side format datapoint; this note keeps only the prompt-lens
  residue, a design rule rather than a lever: "free-form CoT is insufficient
  and sometimes counterproductive for structured function-calling tasks,"
  and curriculum-inspired structured reasoning templates buy 3-12% relative
  tool-use error reduction at zero training — where output must parse,
  scaffold structure beats free-form reasoning. Our call format is
  benchmark-pinned, so it informs any future harness/middleware ablation
  (the PRISM/AnchorOpt surface), not prompt search.

- Compact pointer added 2026-12-29 (afternoon pass): RSI-Galaxy
  (arXiv:2612.41368) — recursive harness evolution in three coupled
  stages: a Fixed Main Loop with five selectively activated modules
  (Prompt, Plan, Tool, Memory, Compact) optimized "per task via a bounded
  Generate → Analyze → Evolve loop"; an MCP-service task galaxy (10,000+
  tasks); and train-time harness distillation converting "diverse,
  high-efficiency passing traces - including hard cases unreachable by
  static retries" into one general agent via SFT. Two on-lens datapoints:
  plug-and-play evolution atop ReAct lifts AutomationBench "+6.33 pp" on a
  frontier model with weights fixed (the harness-optimization cluster's
  first AutomationBench datapoint), and bounded evolution lifts
  training-pool coverage from "52.4%" to "79.5%" while "cutting median
  turns 1.67× (40 → 24)" — harness evolution as coverage expander and turn
  reducer. The Internalize stage is SFT-form (constraint-banned as a
  recipe; the method half routes to
  [distillation-and-warm-start.md](distillation-and-warm-start.md), per the
  2026-12-28 frontier-recipes pass's judged-out surfacing), and the
  abstract does not state the train/test accounting behind the
  AutomationBench read. Sequencing-axis compact (eXTC family: evolved
  scaffold, then weights), registered for the datapoints, not adoptability.

- Compact pointer added 2026-12-30 (afternoon pass): DPFR
  (arXiv:2612.41113) — evaluation-record reuse inside reflective prompt
  search: dependency-projected memoization keys let candidate revisions
  share complete evaluation records "when their task dependencies are
  unchanged," with "sound keys and deterministic execution" making a hit
  feedback-preserving and conservative reservations bounding fresh batch
  work. In replay of 665 archived GEPA requests the projected keys
  yielded 304 record hits against 108 for full-candidate keys, and a
  whole-record key "returned stale reflection inputs on 35 of 339 hits" —
  the reflection-channel integrity hazard beside Edit-or-Rerun's
  rerun-noise finding. At equal logical budgets DPFR-EA and full
  evaluation "agreed on selected genomes and held-out scores," and at 512
  fresh executions per epoch mean held-out success rose "from 67.4% to
  76.8%"; the authors' own boundary: "Repeatable gains in
  language-model task quality and end-to-end speed remain unproven."
  The budget-mechanics class of Copula/DualBO (and BudgetAPO's slice
  sizing), with the deterministic-execution precondition our mock world
  satisfies — a cost lever for any reopened line's evaluation bill, not a
  transfer or selection result. Phrase-hidden ("prompt search," never
  "prompt optimization"); no venue listed, five authors.

- Compact pointer added 2026-12-30 (night pass): SkillEvolBench
  (arXiv:2605.24117) — the transfer-vs-overfit question on the
  procedural-skill surface: "180 tasks across six real-world agent
  environments, organized into role-conditioned task families with shared
  latent procedures," where agents "update an external skill library using
  compacted trajectories and verifier feedback" and then face "frozen
  deployment tasks testing context shift, adversarial shortcuts, and
  composition." Across "ten model configurations and three agent
  harnesses... current agents often adapt locally but rarely form robust
  reusable skills"; skill-based gains "are unstable under frozen
  deployment"; "raw-trajectory reuse frequently outperforms distilled
  skills, suggesting that current abstraction procedures discard
  contextual and procedural cues that remain useful"; and "writing more
  skills or larger Tier-3 resource libraries is not sufficient: additional
  updates can improve coverage while introducing episode-specific drift
  and procedural clutter." The boundary-condition counterweight to
  DAEDALUS's transfer claim and the era-06 shape on the skill surface —
  consolidation gains that do not outlast their acquisition distribution —
  beside RSIBench's model-dependence. Seventeen authors, no venue listed;
  no 4B, no turn caps, no partial credit; registered for the
  frozen-deployment instability, not adoptability.

- Compact pointer added 2026-12-31 (morning pass): the shared-decision-
  ontology paper (arXiv:2612.48057) — the constraint-externalization pole's
  agent-interchangeability instance: "a shared decision ontology that is
  written once" (Decision Model and Notation requirements diagrams) that
  any agent reads while "a deterministic core applies the rules, decides
  and records," so "replacing the agent can then change a decision only
  through the nodes left to agents." Four studies (17 models on SOPBench
  and four on τ²-bench replayed against agent-drafted rules; four agents
  on 200 Jira bugs; three agents on 207 enterprise approvals): "Where a
  rule covers the case, agents converge: policy violations fall from
  3.4-38.7% to 0.6-1.7% across the 17 models"; "Where no rule applies,
  agents are no safer, and they do not become more accurate"; "an external
  gate with the same rules matches the core on error rates; the core adds
  a guarantee, a record and a replay"; "A core cannot repair what an agent
  misreports" (one agent still differing from the reference in 28.5% of
  approvals); and the weak point — "31 of 296 agent-drafted packages that
  pass every automatic check are wrong." Two on-lens residues: the coverage
  boundary of externalization (no gain where no rule applies — the
  never-pass pool's implicit carriers sit exactly there), and the
  agent-drafted-rule unsoundness rate, coupling the generated-verifier gap
  ([reward-design.md](reward-design.md)) and the one-wrong-test sensitivity
  (arXiv:2612.36177) to the externalization pole. cs.SE, six authors,
  industry affiliation, no venue listed; no 4B, no turn caps, no partial
  credit; registered for the datapoints, not adoptability.

- Compact pointer added 2026-12-31 (night pass): the cross-model
  prompt-translation framework (arXiv:2612.45639) — the model-transfer
  axis (PromptBridge's Model Drifting) gains its decomposition claim:
  prompts as "portable programs" whose components split by
  transferability — "transferable semantic components and
  model-dependent structure and interface components" — with
  adaptation optimizing "only the non-transferable parts via budgeted
  search over system-level (L0) and template-level (L1) factors,"
  under an objective combining task utility with "hard feasibility
  constraints (schema validity, parseability, policy compliance)" and
  "a risk penalty capturing output instability under stochastic
  decoding." On a structured-prediction workload (128K labeled
  instances, text and multimodal), automated translation "matches
  expert human prompts while reducing manual iteration by 97%," and
  the boundary-condition datapoint is the transfer pattern:
  "semantic directives transfer reliably, whereas schema enforcement
  and provider-specific formatting require targeted adaptation."
  Three couplings to registered axes: freeze-what-transfers /
  search-what-doesn't is OrderCover's content-preserving move on the
  cross-model surface; the feasibility constraints are CAPO's
  objective shape at the adaptation boundary; the instability risk
  penalty is a pre-deployment regression gate in the EGE /
  drift-certificate family. Boundary: this is cross-model — "target
  models differ in chat-template conventions, multimodal interfaces,
  context limits, and structured-output reliability" — not the
  base-vs-adapter question, which stays ours. Single-turn structured
  prediction, ICLR 2026 RSI-workshop poster, seven authors; no agents,
  no turn caps, no 4B subject, no held-out-distribution transfer test
  — the decomposed-feedback residue is untouched. Phrase-hidden from
  every prior sweep: the abstract says "cross-model prompt
  adaptation," never "prompt optimization" (the title carries the
  phrase the abs: sweeps anchor on), and no vocabulary-sweep term
  matches; surfaced by the pass's web-search recency query.

- Compact pointer added 2027-01-01 (night pass): Recursive Autonomous
  Science (RAS, arXiv:2612.33746) — the harness-RSI cluster's
  costly-feedback member: harness evolution moved off "software and
  reasoning tasks with cheap, reliable feedback" onto "costly, noisy
  experimental campaigns," with edits "screened by replay, simulation,
  or new runs, keeping an edit only when separate runs confirm its
  gain" — the DAEDALUS repeated-success acceptance gate plus
  DPFR-style record reuse behind a three-mode screening menu, inside
  the slow/noisy/costly evaluation regime era-06 occupied (StePO's
  diagnosis, now on the harness surface). Its transfer datapoint lands
  on this note's central question: "an answer guard keeps memorized
  designs out, so RAS learns procedures rather than answers," and "on
  an unseen biology campaign, evolved procedures lift both executors
  from zero to two of six passing runs without further recursion" —
  the enforcement-side anti-memorization axis (PS-Harness's structural
  caps, TextReg's regularizers) tied to an OOD readout, a
  content-guard boundary condition beside RSIBench's model-dependence
  and SEAMS's OOD scope. Stage-targeted editing ("each step edits the
  planning or modeling part of the harness for the weaker stage") is
  the PRISM/SEAMS routing question answered by graded weakness.
  Headline: resolution rate on Autonomous Science Bench rises "from
  19% to 67%" (GPT-5.6 Luna) and "from 19% to 86%" (Sonnet 5.5)
  "versus 33% and 64% for a flat control with equal steps that edits
  only the base harness," at "about one-thirtieth of the frontier
  agents' cost per run." Boundaries: autonomous-science domain
  (campaign grading on discovery plus predictive learning), frontier
  executors only (no 4B), small-N transfer (2/6), no turn caps, no
  partial-credit multi-tool agents; v1, eight authors, no venue
  listed. Registered for the datapoints, not adoptability. Its
  2026-12-20 posting falls outside every prior newest-25/30 window —
  the RFDPO/RLPE/Gödel window failure again; surfaced by this pass's
  web-search recency query.

- Compact pointer added 2027-01-02 (twenty-seventh pass): MESH-Harness
  (arXiv:2610.05300) — the harness-optimization cluster's
  compositional-search member under matched evaluation budgets, with weights
  fixed: each harness is organized "into functional modules with explicit
  role-specific interfaces, allowing alternative implementations of each
  module to be substituted and recombined"; "shared module representations
  and full-covariance LinUCB" score candidate combinations "based on
  predicted performance and exploration value"; "mixed-start coordinate
  ascent" selects complete configurations "without enumerating the
  combinatorial space"; validation traces then guide "local code edits,"
  with candidates incorporated "into fixed-capacity role-specific pools for
  subsequent recombination." Under matched candidate-evaluation budgets it
  beats its Meta-Harness baseline by 5.70/7.01/2.00/5.00 points across text
  tasks, retrieval-augmented mathematical reasoning, code generation, and
  interactive scientific tasks; iterative optimization adds 5.63-7.79 points
  over first-round configurations; "aggregate test-time cost is 44.2%
  lower... while total cost including search is 14.6% lower." Two couplings:
  the budget-allocation axis (BudgetAPO's noise-adaptive slices, Constant
  Share's stopping rule, RLMOpt's candidate allocation) arrives on harness
  composition as bandit credit assignment over module combinations, and the
  cost accounting makes the MO-CAPO/MO-GEPA cost objective a search-level
  constraint. Boundaries: benchmarks outside our family, the Meta-Harness
  baseline unregistered here, no transfer/holdout claim, no turn caps, no 4B
  stated, nine authors, no venue listed. Its 2026-10-04 posting predates
  every ingestion window — the RFDPO/RLPE window failure at its largest —
  and it surfaced only via a citation inside the twenty-third pass's
  judged-out unifying framework (arXiv:2611.22299), returned by this pass's
  web-search transfer query. Registered for the search-machinery datapoint,
  not adoptability.

## Verification notes

- All 16 full entries were verified against their arXiv abstract pages on 2026-12-24;
  every quoted number comes from those pages, not memory. Two compact pointers
  (arXiv:2502.11560, arXiv:2507.03620) were also abstract-verified on 2026-12-24.
- Evening pass (2026-12-24): 10 new full entries verified against their arXiv
  abstract pages (arXiv:2608.10471, 2612.22663, 2609.05736, 2612.18356, 2612.06387,
  2602.14697, 2605.12484, 2610.02015, 2603.22379, 2605.01605), plus two compact
  pointers (arXiv:2602.01970, 2511.21928). FST's Appendix B.3 numbers (16.4% / 19.3%
  / 21.2% / 17.9% on HoVer-hard, pass@1 over 8 samples, 221 test problems), the
  cycle-staleness ablation, and the star-graph q≈0 demonstration were verified
  against the paper's full text (arXiv HTML v3, 2026-10-14), not the abstract alone.
- GEPA (arXiv:2507.19457) quotes are from v2 (revised 2026-02-14, ICLR 2026 Oral).
- "PASTA" could not be verified as a prompt-optimization paper — flagged above, not
  counted as an entry. Re-checked on the evening pass with the same result.
- Era-06 numbers (exp10–exp021, real-100 series, noise bands) are quoted from
  [era-06-gepa-prompt-optimization.md](../projects/finance-rl/history/era-06-gepa-prompt-optimization.md)
  (last_edited 2026-12-24), the vault's sanitized distillation of the private devlogs;
  single-run n=100 caveats apply throughout (±5-10 pts).
- Morning pass (2026-12-25): 10 new full entries verified against their arXiv
  abstract pages (arXiv:2612.18423, 2611.40858, 2612.11786, 2612.15968,
  2611.36061, 2612.09781, 2612.05231, 2611.35282, 2612.25069, 2608.23651);
  the two turn-cap-adjacent papers cited in the gap update verified the same
  way (arXiv:2607.01641, 2608.23623); three compact pointers (arXiv:2612.10844,
  2612.00629, 2612.02673) verified against arXiv's API abstract feed
  (export.arxiv.org), which serves the same abstract text as the abs pages.
- Afternoon pass (2026-12-25): one new full entry verified against its arXiv
  abstract page (arXiv:2610.05671); one compact pointer verified the same way
  (arXiv:2605.29076). Gap-targeted re-searches (seven query batches) surfaced
  no second source for decomposed-feedback transfer, no turn-cap paper, and no
  4B/25-turn prompt-optimization evidence; the December-2026 fresh-posting
  queries surfaced only already-ingested papers.
- Night pass (2026-12-25): one new full entry verified against its arXiv
  abstract page (arXiv:2609.01615; all quotes from that page, submitted
  2026-06-25, cs.LG). A second surfaced candidate (arXiv:2612.34681, a 4-page
  position paper on developer-workflow prompt portability) was abstract-
  verified and judged out of scope — no evidence content, human-collaboration
  framing; not registered. Three further query batches surfaced only
  already-ingested papers for the turn-cap and 4B/25-turn residues.
- Sixth pass (2026-12-26): one new full entry verified against its arXiv
  abstract page (arXiv:2605.21781; all quotes from that page, submitted
  2026-05-20, cs.CL, v1). The routed lead (arXiv:2509.18076) was re-verified
  against its abstract page (EMNLP 2025 Main, submitted 2025-09-22) and
  found already registered compact in tool-use-training.md by the
  2026-12-26 morning tools pass; closed here as a cross-reference pointer.
  Three search batches (six queries) surfaced only already-ingested papers
  for the dated residues. Judged out and not registered: MASS
  (arXiv:2502.02533, ICLR 2026; abstract-verified — multi-agent
  prompt+topology search, single-agent project, angle already carried by
  the MAS-PromptBench entry), a WACV scaffold-decomposition paper
  (arXiv:2502.14211; VLM prompting, off-lens), and a multiscale RL
  policy-optimization paper (arXiv:2610.35013; not prompt optimization).
  Adaptive thinking budgets (arXiv:2604.05164) is already a full entry in
  reasoning-models-and-rl.md.
- Seventh pass (2026-12-26 afternoon): one new full entry verified against
  its arXiv abstract page (arXiv:2610.37651; all quotes from that page —
  submitted 2026-10-27, v2 2026-11-24, cs.CL). Five search rounds: two
  web-search batches (fresh December-2026 postings; transfer/overfitting;
  turn-budget; 4B multi-turn agent) and three arXiv API queries
  (all:"prompt optimization" sorted by submitted date; abs:"prompt
  optimization" AND abs:"multi-turn"; ti:"system prompt") surfaced only
  already-ingested papers for the dated residues. Judged out and not
  registered: STextGrad (arXiv:2612.16044 — TextGrad length-stability
  mechanics on medical open-ended generation; the length axis is already
  covered by TextReg/MOPrompt/PS-Harness), the System Prompt Illusion
  (arXiv:2609.38205 — safety-instruction mechanism study, no optimization
  methodology), SEPO (arXiv:2611.34760 — creative-generation prompt
  ensembles), and APO applied to safety-policy maintenance (arXiv:2612.35764
  — domain off-lens). Routed, not registered here: the system-prompt-date
  evaluation-confound pair (arXiv:2611.31254 "The Date You Didn't Set",
  arXiv:2609.36931 "Dating the Model" — two plausible system-prompt dates
  switch a median 6.6% of test items between correct and incorrect; primary
  home benchmarks-and-eval-methodology.md) and PROOF-Gen (arXiv:2608.23911 —
  per-scenario reflective prompt optimization that recovers failed teacher
  trajectories for distillation data; distillation/curriculum territory).
- Eighth pass (2026-12-26 night): two new full entries verified against
  their arXiv abstract pages (arXiv:2605.18869, submitted 2026-05-15,
  cs.LG; arXiv:2612.41428, submitted 2026-12-24, cs.AI,
  MultiRobust@AAAI-2027; all quotes from those pages). MO-CAPO was located
  as MO-GEPA's named baseline and abstract-verified the same way. Five
  web-search batches (eleven queries across fresh December-2026 postings,
  transfer/overfitting, decomposed feedback, turn budget, 4B agents, and
  baseline identification) surfaced only already-ingested papers for the
  dated residues; the arXiv API recency query timed out twice and was
  replaced with targeted web searches. Judged out and not registered:
  UniMASO (arXiv:2610.31743, abstract-verified — joint prompt +
  model-assignment optimization for heterogeneous multi-agent systems;
  model assignment is inapplicable under the fixed-model fully-RL
  constraint and the MAS configuration angle is already carried by the
  MAS-PromptBench entry, the same ruling as MASS in the sixth pass), the
  dataset-level feature-discovery APO (arXiv:2601.13922, abstract-verified
  — text-feature extraction for classification pipelines, domain
  off-lens), and the turn-budget injection-depth study (arXiv:2605.30686 —
  prompt-injection security, not optimization).
- Ninth pass (2026-12-27 morning): null — no new entries. One web-search
  batch (fresh December-2026 postings, transfer/overfitting, 4B agents) and
  two arXiv API recency sweeps (abs:"prompt optimization" × "multi-turn";
  × "overfitting"/"generalization", sorted by submission date) surfaced only
  already-ingested papers for the dated residues. Abstract-verified and
  judged out: MASPO (arXiv:2605.06623, ICML 2026 — joint prompt
  optimization for multi-agent systems; same ruling as MASS/UniMASO:
  single-agent project, the configuration angle is carried by the
  MAS-PromptBench entry), Ask Precisely, Assume Wisely (arXiv:2611.18905,
  NeurIPS 2026 workshop — system prompts optimized on clarification
  dissatisfaction signals; user-interaction setting our task class lacks,
  in-distribution accounting), and an unrelated second PRISM
  (arXiv:2605.15665 — continuous enterprise prompt-reliability engineering
  against provider-side behavioral drift on a commercial conversational-AI
  platform; ops study, LLM-as-judge, no transfer protocol; no relation to
  the ingested harness PRISM arXiv:2609.05736). Surfaced but owned
  elsewhere: E2L (arXiv:2611.32390 — gradient-aligned selection of
  test-time experiences for self-distillation; OPSD family,
  distillation-and-warm-start territory, not this note). A second
  web-search batch rate-limited (429) and was replaced by the API sweeps.
- Tenth pass (2026-12-27 afternoon): one new full entry verified against
  its arXiv abstract page (arXiv:2611.01585; all quotes from that page —
  submitted 2026-11-01, cs.CR, v1, 13-page preprint, no venue listed). The
  first web-search batch rate-limited (429), so the pass ran three arXiv
  API sweeps instead: abs:"prompt optimization" sorted by
  submission date (30 results); × "multi-turn"/"tool agent"/"agentic"; and
  × "overfitting"/"generalization"/"held-out"/"transfer". Judged out and
  not registered: Model Specializer (arXiv:2612.25603 — agentic
  auto-adaptation tooling that routes between SFT and APO; system-level
  held-out accounting, no optimizer methodology), the CoT-controllability
  underelicitation study (arXiv:2612.35873 — GEPA and parameter-constrained
  LoRA finetuning as elicitation instruments for safety evaluations;
  monitorability domain, not transfer methodology), the production
  prompt-compression case study (arXiv:2610.31972 — single frozen
  production agent, workshop paper, length axis already carried by
  TextReg/MOPrompt/PS-Harness), negotiation/attack benchmarks
  (arXiv:2612.29325, arXiv:2612.29306 — security/negotiation domains), and
  the multi-agent cluster (CEPO arXiv:2610.34722, PACO arXiv:2610.18069,
  IF-MAP arXiv:2610.24383 — same ruling as MASS/UniMASO/MASPO:
  single-agent project, the MAS configuration angle already carried by the
  MAS-PromptBench entry). Surfaced and already ingested or owned
  elsewhere: AnchorOpt, PS-Harness, Decision Models, ProPO, UPO, IPD,
  DualBO, Copula, STextGrad, E2L, GEPA-Curator.
- Eleventh pass (2026-12-27 night): three new full entries verified
  against their arXiv abstract pages (arXiv:2610.31062, submitted
  2026-10-22, cs.AI, two authors; arXiv:2611.19037, submitted 2026-11-14,
  cs.LG, KDD 2027 Research track; arXiv:2611.22605, submitted 2026-11-17,
  cs.AI, single-author, no venue listed; all quotes from those pages). Web
  search rate-limited (429) on both attempts, so the pass ran three arXiv
  API sweeps instead (abs:"prompt optimization" sorted by submission date;
  × overfitting/held-out/generalization/transfer; × multi-turn/tool
  agent/agentic — the API itself rate-limited twice and needed 60-75s
  backoffs). Abstract-verified and judged out: Inference-Time Attention
  Manipulation (arXiv:2612.39943, ICLR 2027 — white-box attention-steering
  safety threat model; matched the query only via "adversarial prompt
  optimization"), Risk-certified prompt optimization for LLM-as-a-judge
  guardrails (arXiv:2611.20156 — α-constrained system-prompt selection
  with distribution-free certification for injection/leakage/disclosure
  guardrails; the certification instrument is adjacent to the selection
  audits but the domain and objective class are off-lens), and GPrompt
  (arXiv:2611.29336 — VLM text/visual prompt-parameter allocation, cs.CV).
  All other fresh hits were already ingested or judged out in earlier
  passes; E2L (arXiv:2611.32390) remains owned by the distillation note.
- Twelfth pass (2026-12-28 morning): null — no new entries. Web search
  rate-limited (429) on the first batch, so the pass ran three arXiv API
  sweeps instead (abs:"prompt optimization" sorted by submission date, 30
  results; × overfitting/held-out/generalization; ×
  multi-turn/agentic/"tool agent"). The recency sweep's newest posting
  (arXiv:2612.39943, submitted 2026-12-23) predates the eleventh pass and
  was judged out there; nothing new has posted since. Abstract-verified
  via the API feed and judged out: ProMoA-VPO (arXiv:2612.37096 —
  progressive multi-objective alignment for text-to-video prompt
  optimization; off-lens domain), NoteStradamus (arXiv:2612.36386 —
  behavior notes for predicting closed-LLM errors; prompt optimization
  appears only as a near-null baseline, kappa 0.179 → 0.181, and the
  domain is error prediction, not agent prompt optimization), a VQA
  capability-diagnosis study (arXiv:2612.12011 — prompt optimization only
  as a question-generation baseline; multimodal diagnosis), a
  visual-feedback prompt-evolution method for medical-image abnormality
  grounding (arXiv:2612.34736, cs.CV), a red-teaming text-preprocessing
  attack (arXiv:2612.18946 — adversarial prompt optimization, security
  domain), GLOBE (arXiv:2610.23709 — e-commerce listing optimization via
  an evolving agentic-memory handbook), IntentGEO/AMO (arXiv:2611.04225 —
  generative-engine optimization for recommendation; its anchored-core
  finding, that learning-based prompt optimization drifts from explicit
  task instructions toward generic tactics and a fixed core with learned
  additions beats full-prompt optimization, is adjacent to the TextReg
  regularization axis but the domain is product-visibility ranking), and
  an audio-visual textual-interface APO study (arXiv:2610.20085,
  cs.AI/eess.AS). All other hits were already ingested or judged out in
  earlier passes.
- Thirteenth pass (2026-12-28 afternoon): two new full entries verified
  against their arXiv abstract pages (arXiv:2612.41450, submitted
  2026-12-24, cs.CL, 62 authors, no venue listed; arXiv:2612.36177,
  submitted 2026-12-22, cs.AI/cs.SE, single author, Findings of AAMAS
  2027; all quotes from those pages). One inline gap citation verified
  against its abstract page (arXiv:2612.35787, v1 2026-12-21, v2
  2026-12-24, cs.CL/cs.LG, two authors, no venue listed). Web search
  rate-limited (429) again, so the pass ran three arXiv API sweeps:
  abs:"prompt optimization" sorted by submission date (newest hit still
  arXiv:2612.39943, submitted 2026-12-23 — nothing new on the
  phrase-anchored surface since the twelfth pass); a cat:cs.CL recency
  check that surfaced the 2026-12-24 announcement batch and RSIBench;
  and an abs:"system prompt" recency sweep that caught the two
  phrase-hidden candidates (2612.36177, 2612.35787 — sweeps anchored on
  "prompt optimization" cannot match their vocabulary). Abstract-verified
  via the API feed and judged out: SkillWeave (arXiv:2612.41207 —
  skill-library/knowledge-base evolution from conversational feedback
  logs with no success oracle; a deployed-agent surface our
  verifier-rewarded synthetic class lacks), the decision-model
  judge-bias audit (arXiv:2612.41429 — biases of trained decision
  models, evaluation-side; benchmarks-note territory, not
  optimization), and the system-prompt sweep's off-lens hits (prompt
  leakage protection 2612.32338, transcript checking 2612.37918,
  dedicated memory writers 2612.37536, stale repository context
  2612.33355, TwinEnv-Bench 2612.28863, the web-agent
  helpful/harmless benchmark 2612.39754, and the security cluster).
  The cs.CL announcement batch's remaining hits resolved to coding-agent
  recovery, clarification timing (same ruling as arXiv:2611.18905), and
  benchmark/user-interaction domains owned by other notes or off-lens.
  Routing note: RSIBench is also an agent benchmark; the
  benchmark-landscape pass may want its benchmark-side reading — the
  optimization-transfer reading is registered here.
- Fourteenth pass (2026-12-28 night): one new full entry verified against
  its arXiv abstract page (arXiv:2612.41747; all quotes from that page —
  submitted 2026-12-25, cs.AI, ten authors, no venue listed). Web search
  rate-limited (429) again, so the pass ran four arXiv API sweeps:
  abs:"prompt optimization" sorted by submission date (newest hits are the
  2026-12-25 posting pair, then arXiv:2612.39943 from 2026-12-23, already
  judged out in the eleventh pass); abs:"system prompt" recency (the only
  new on-topic hit is StePO again; everything else was already ingested or
  judged out in the eleventh–thirteenth passes); and the transfer/overfit
  and multi-turn/agentic shape sweeps (no new on-lens hits beyond StePO and
  the two below). Abstract-verified via the API feed and judged out: Buyer
  Agents against AI Pricing Monocultures (arXiv:2612.41794, econ.TH/cs.GT —
  buyer-side prompt search against correlated seller agents in markets;
  off-lens domain, and the multi-agent configuration angle is already
  carried by the MAS-PromptBench entry, the standing MASS/UniMASO/MASPO
  ruling) and Verifier Noise Is a Temperature (arXiv:2611.09699 —
  tilt/stationary-law theory of keep-if-better program search whose
  registered prompt-optimization test "failed: search exceeded the tilt,
  and the bin-packing relation did not transfer"; off-lens domain,
  single-author). Surfaced and already owned elsewhere: E2L
  (arXiv:2611.32390, distillation-and-warm-start.md).
- Fifteenth pass (2026-12-29 morning): three new full entries verified
  against their arXiv abstract pages (arXiv:2612.42874, submitted
  2026-12-26, cs.SE/cs.CL, four authors, no venue listed; arXiv:2612.42939,
  submitted 2026-12-26, cs.CL, three authors, no venue listed;
  arXiv:2612.45343, submitted 2026-12-28, cs.LG/cs.AI, four authors, no
  venue listed; all quotes from those pages). Web search rate-limited (429)
  again, so the pass ran three arXiv API sweeps: abs:"prompt optimization"
  sorted by submission date (the three registered postings are the only
  on-lens items newer than the fourteenth pass's newest hit, StePO
  2026-12-25 — everything else was already ingested or judged out in
  passes six through fourteen); the overfitting/held-out/generalization/
  transfer cross (no new on-lens hits beyond OrderCover); and an
  abs:"system prompt" recency sweep (no new on-lens hits).
  Abstract-verified via the API feed and judged out: AgentGo
  (arXiv:2612.44623 — path-directed testing of directive-following agents;
  benchmark/eval domain, owned by the benchmarks note if anything),
  task-change safety reassessment (arXiv:2612.44404 — safety domain), and
  observational-data treatment-policy evaluation (arXiv:2612.42624 —
  matched the sweep only via the "system prompt" phrase; off-lens).

- Sixteenth pass (2026-12-29 afternoon): two new full entries verified
  against their arXiv abstract pages (arXiv:2612.25663, submitted
  2026-12-16, cs.AI/cs.CL, nine authors, no venue listed; arXiv:2612.44407,
  submitted 2026-12-28, cs.AI, three authors, no venue listed; all quotes
  from those pages). One compact pointer verified the same way
  (arXiv:2612.41368, submitted 2026-12-24, cs.AI, eleven authors; the
  2026-12-28 frontier-recipes pass's judged-out surfacing in
  glm-qwen-recipes.md is cross-referenced there). Web search rate-limited
  (429) on the first batch, so the pass ran three arXiv API sweeps:
  abs:"prompt optimization" sorted by submission date (newest on-phrase
  posting still Constant Share, 2026-12-28 — nothing new since the
  fifteenth pass); the overfitting/held-out/generalization/transfer cross
  (no new on-lens hits); and an abs:"system prompt" OR abs:"agent harness"
  OR abs:"harness optimization" vocabulary sweep, which surfaced SEAMS,
  RSI-Galaxy, and the judged-out items below. Abstract-verified via the API
  feed and judged out: Cyrene (arXiv:2612.42782 — policy-compliance harness
  under context compaction; rule externalization plus argument enforcement
  is the constraint-externalization pole already carried by StateGate/SCOPE,
  and our episodes do not compact), CrossCraft (arXiv:2612.41397 —
  cross-carrier composition attacks on pluggable harnesses; security),
  MiniDots (arXiv:2612.42491 — personal-agent harness design comparison, no
  optimization methodology), CoMATE (arXiv:2612.38711 — test-time
  cross-trajectory memory consolidation; memory design, not optimization),
  DexHarness (arXiv:2612.42300 — robotics), and the sweep hits already
  judged out in earlier passes (AgentGo 2612.44623, the task-change safety
  study 2612.44404, transcript checking 2612.37918, dedicated memory
  writers 2612.37536, the web-agent benchmark 2612.39754, the
  observational-policy framework 2612.42624).

- Seventeenth pass (2026-12-29 night): null — no new entries. Web
  search rate-limited (429) on the first batch, so the pass ran four
  arXiv API sweeps: abs:"prompt optimization" sorted by submission
  date (newest on-phrase posting still Constant Share, 2026-12-28 —
  nothing new since the sixteenth pass); the
  overfitting/held-out/generalization cross (no new on-lens hits);
  the abs:"system prompt" OR abs:"agent harness" OR abs:"harness
  optimization" vocabulary sweep; and the multi-turn/agentic cross
  (already-ingested or judged-out items only, e.g. Buyer Agents
  2612.41794, Model Specializer 2612.25603, NoteStradamus 2612.36386,
  PluribusBench 2612.29306). Abstract-verified via the API feed and
  judged out — the vocabulary sweep's only postings newer than the
  sixteenth pass's hits: Keepace.ai 1.5 (arXiv:2612.46160 —
  sports-and-health product tech report; its prompt-vs-weights
  internalization split and its anecdote that domain training wears
  instruction following away echo the IPD/eXTC family and the
  capability-drift entry, but there is no methodology, protocol, or
  benchmark accounting, and the self-distillation internalization
  half routes to the distillation note's constraint ruling), CANVAS
  (arXiv:2612.46038 — LLM-assisted model-driven engineering for
  transactional business logic; coding-agent implementation, not
  optimization methodology), PATH (arXiv:2612.46021 — RL policy
  learning for audio-grounded spoken-QA tool use), MapNavBench
  (arXiv:2612.45578 — VLM navigation benchmarking), AlphaBrain 2.0
  (arXiv:2612.45040 — embodied VLA foundation model), and MT-Marathon
  (arXiv:2612.44844 — long-horizon agentic translation benchmarking;
  benchmarks-note domain if anything).

- Eighteenth pass (2026-12-30): one new full entry verified against its
  arXiv abstract page (arXiv:2612.46720; all quotes from that page —
  submitted 2026-12-29, cs.LG/cs.CR, single author with an industry
  affiliation, 29 pages, no venue listed). Three arXiv API sweeps:
  abs:"prompt optimization" sorted by submission date (newest on-phrase
  posting still Constant Share, 2026-12-28 — nothing new on the
  phrase-anchored surface); the
  overfitting/held-out/generalization/transfer cross (no new on-lens hits);
  and an abs:"system prompt" OR abs:"agent harness" OR abs:"harness
  optimization" OR abs:"self-improving agent" vocabulary sweep — the added
  "self-improving agent" term is what surfaced both fresh postings, the
  thirteenth pass's vocabulary lesson again. Surfaced and already owned
  elsewhere: Ruler-SI (arXiv:2612.43788 — compact-registered in
  benchmarks-and-eval-methodology.md by the 2026-12-29 evening pass, which
  names this note as the method-half home; not re-registered here).
  Abstract-verified via the API feed and judged out: Beyond Warm Starts
  (arXiv:2612.45398 — frozen-weight LLMs as proposal engines over
  multifidelity physics/PDE tasks; domain off-lens, though its accept-rule
  discipline — a crossover plus a 60×4 check cutting downside by 98% while
  rejecting 17/24 claimed gains — is the selection-audit shape on a
  non-LLM domain), CRANE (arXiv:2612.42946 — training-free robotics, cs.RO),
  the OfficeQA convention-consistency study (arXiv:2612.42942 — competition
  harness report plus reference-answer auditing; benchmarks-note domain if
  anything), and S2SHazardAgent (arXiv:2612.41673 — climate-services
  application of Pareto-governed self-improvement; domain off-lens).

- Nineteenth pass (2026-12-30 afternoon): one new full entry and one
  compact pointer verified against their arXiv abstract pages
  (arXiv:2610.05533 — v1 2026-10-04, v6 2026-12-13, cs.LG, three
  authors, 128 pages, no venue listed, preregistration ancillaries;
  arXiv:2612.41113 — submitted 2026-11-14, cs.CL, five authors, no venue
  listed; all quotes from those pages). Both were phrase-hidden — neither
  abstract contains "prompt optimization" — and surfaced only via the
  pass's added abs:"prompt evolution" OR abs:"automatic prompt
  engineering" OR abs:"prompt search" vocabulary sweep, the thirteenth
  pass's lesson applied to the optimizer's own vocabulary. The web-search
  backend rate-limited (429) on the first batch, so the pass ran four
  arXiv API sweeps: phrase-anchored recency (newest on-phrase posting
  still Constant Share, 2026-12-28 — unchanged since the eighteenth
  pass); the overfitting/held-out/generalization/transfer cross
  (already-ingested or judged-out items only); the "system
  prompt"/agent-harness/"self-improving agent" vocabulary sweep (its
  newest hit is the already-registered drift-certificate posting,
  2026-12-29); and the prompt-search vocabulary extension.
  Abstract-verified via the API feed and judged out: PESCO-RSI
  (arXiv:2612.11856 — constitutional multi-order RSI architecture with
  SAFFRON online FDR control and betting martingales in a Lean 4 domain;
  the sequential-testing half is estimator-layer owned by
  benchmarks-and-eval-methodology.md, and the systems half is an
  existence report, the MiniDots/CANVAS ruling), QRPE (arXiv:2612.44586 —
  quantization-calibration prompt evolution; deployment-quantization
  domain), LaPS (arXiv:2612.30148 — inoculation-prompting search
  heuristic predicting fine-tuning-prompt effectiveness from latent
  log-probabilities; safety domain, the arXiv:2611.20156 ruling), and the
  remaining sweep hits (2612.37610 evolving-user-intent harness, the
  arXiv:2611.18905 clarification ruling; MoMoBench 2612.43194 and
  MapNavBench 2612.45578, off-lens benchmark domains).

- Twentieth pass (2026-12-30 night): three new full entries verified
  against their arXiv abstract pages (arXiv:2610.08048 — v1 2026-10-06,
  cs.AI/cs.CL/cs.LG, six authors, no venue listed; arXiv:2611.16378 — v1
  2026-11-12, cs.AI/cs.MA, single author, no venue listed;
  arXiv:2605.29463 — v1 2026-05-28, v2 2026-05-31, cs.LG/cs.AI, three
  authors, ICML 2026 Workshop "Failure Modes in Agentic AI"; all quotes
  from those pages), plus one compact pointer verified the same way
  (arXiv:2605.24117 — v1 2026-05-22, cs.AI, seventeen authors, no venue
  listed). Routed-lead ID correction on record: the routing named DAEDALUS
  as arXiv:2612.45296, which is OMNIVIA (a Russian full-duplex speech TR),
  already judged out off-lens by the 2026-12-30 evening frontier-recipes
  pass; the correct ID (2610.08048, per the synthetic-data pass's own
  pass-over line) was fetched and verified. The web-search backend
  rate-limited (429) on the first batch, so the pass ran three arXiv API
  sweeps: phrase-anchored recency (abs:"prompt optimization", 25 newest —
  one new posting since the nineteenth pass: arXiv:2612.47859, 2026-12-30,
  judged out off-lens security), the
  overfitting/held-out/generalization/transfer cross (all hits already
  ingested or judged out in passes six through nineteen), and a
  self-generated-tasks/memory vocabulary sweep (26 results — the source of
  all four registrations). Abstract-verified via the API feed and judged
  out: SkillGrad (arXiv:2605.27760 — composes registered axes:
  TextGrad-style textual gradients, MEMO-style momentum memory,
  StePO-style layer-aware structural edits, on spreadsheet-QA benchmarks
  with no transfer accounting), MDSKILL (arXiv:2611.05313 — OPSD
  internalization of skill memory into weights; distillation-and-warm-
  start territory, its noisy-self-generated-memory finding held in kind by
  Honest Lying and the GEPA-Curator/MEMO curation cluster), CTE-Bench
  (arXiv:2609.36647 — NeurIPS 2026 Datasets-track counterfactual trace
  evaluation for stateful software simulators; benchmarks-note territory
  if anything), the Self-Correction Illusion (arXiv:2606.05976 —
  role-relabeling gates explicit error flagging; adjacent to the
  failure-record surface but a self-correction mechanism study, not
  optimization), OEP (arXiv:2605.18930 — reflection-memory poisoning;
  security), SPADE (arXiv:2608.19197) and SearchMaster (arXiv:2608.01822 —
  self-play environment/task generation for RL training; synthetic-data
  territory), and off-lens domains (physics search 2610.31244, opponent
  modeling 2610.17310, robotics 2606.26025 and 2609.13236).

- Twenty-first pass (2026-12-31): three new full entries verified against
  their arXiv abstract pages (arXiv:2610.19084 — submitted 2026-10-13,
  cs.LG/cs.AI/cs.CL, two authors, no venue listed; arXiv:2610.19062 —
  submitted 2026-10-13, cs.AI, three authors, 25 pages, no venue listed;
  arXiv:2612.47508 — submitted 2026-12-30, cs.LG/cs.AI, three authors, no
  venue listed; all quotes from those pages), plus one compact pointer
  verified the same way (arXiv:2612.48057 — submitted 2026-12-30, cs.SE,
  six authors, 12 pages, no venue listed). The two October postings
  predate the ingestion passes and fall outside every prior sweep's
  recency window (which reached only into early December); SAGA and the
  ontology paper posted 2026-12-30, after the twentieth pass's sweeps,
  with SAGA surfaced by the "self-improving agent" vocabulary term its
  title carries. The web-search backend rate-limited (429) on the first
  batch, so the pass ran four arXiv API sweeps: phrase-anchored recency
  (newest on-phrase posting still arXiv:2612.47859, 2026-12-30, already
  judged out off-lens security by the twentieth pass); the
  transfer/overfitting/held-out cross (source of RFDPO and RLPE); the
  "system prompt"/"agent harness"/"harness optimization"/"self-improving
  agent"/"prompt search"/"prompt evolution" vocabulary sweep (source of
  SAGA and the ontology compact); and the multi-turn/agentic cross
  (nothing new). Abstract-verified via the API feed and judged out:
  BrowSA (arXiv:2612.47797 — sparse-attention KV-cache packing for web
  agents, systems), the Turn-Start Reset (arXiv:2612.47611 — mechanistic
  control of interrupted generation), ActMirror (arXiv:2612.48047 —
  robotics real2sim), the Dual-Tier Sentiment framework (arXiv:2611.27899
  — multimodal UX attribution in web search), BrainwashedLLM
  (arXiv:2611.04717 — adversarial-CoT jailbreaking, security), and
  FlowCred (arXiv:2610.18142 — text-to-video joint post-training). All
  other sweep hits were already ingested or judged out in passes six
  through twenty.

- Twenty-second pass (2026-12-31, afternoon): null — no new entries. The
  web-search backend rate-limited (429) on the first batch, so the pass
  ran three arXiv API sweeps: abs:"prompt optimization" sorted by
  submission date (30 newest — the newest on-phrase posting remains
  arXiv:2612.47859, 2026-12-30, already judged out off-lens security by
  the twentieth pass; everything else already ingested or judged out in
  passes six through twenty-one); the
  overfitting/held-out/generalization/transfer cross (25 hits — the sweep
  that surfaced RFDPO and RLPE last pass now returns only registered or
  previously-judged-out items); and the "self-improving agent"/"agent
  harness"/"prompt search"/"prompt evolution"/"harness optimization"
  vocabulary sweep (30 newest — every hit a registered entry, compact, or
  a judged-out item from passes thirteen through twenty-one). The only
  sweep hits not previously enumerated in this note are off-lens on their
  abstracts — OpenXNav (arXiv:2612.39195 — robotics open-world
  navigation), Active Spatial Reasoning (arXiv:2612.38762 — embodied
  spatial intelligence), the ICLR AI-influence tracing study
  (arXiv:2612.37726 — meta-science), and vision/biology domain matches
  (arXiv:2612.01956 CLIP anomaly detection, arXiv:2611.35724 odor maps,
  arXiv:2611.32591 virtual staining) — judged out on sight. No candidate
  reached on-lens abstract verification; the note holds at 62 full
  entries + 13 compact pointers and all dated residues hold unchanged.

- Twenty-third pass (2026-12-31, night): one new compact pointer
  verified against its arXiv abstract page (arXiv:2612.45639 —
  submitted 2026-12-28, cs.CL/cs.LG, seven authors, ICLR 2026
  Workshop on Recursive Self-Improvement poster; all quotes from that
  page). The web-search backend worked this pass: three query batches
  (prompt-optimization recency; transfer/overfitting;
  self-improving-agent harness) surfaced mostly registered items
  (Decision Models, 2610.12601, Past the Plateau, ProPO) plus the two
  candidates below; a phrase-anchored arXiv API recency sweep (25
  newest abs:"prompt optimization") confirms no new on-phrase posting
  since the twentieth pass's judged-out arXiv:2612.47859 (2026-12-30).
  Abstract-verified and judged out: Harnesses That Improve Themselves
  (arXiv:2611.22299 — submitted 2026-11-17, cs.AI, two authors, no
  venue listed; a unifying framework whose four editable runtime
  components, four-stage diagnose/patch/validate/deploy loop,
  prompt-bloat and evaluator-tampering defenses, and
  runtime-bug-vs-model-limit failure separation are all already
  carried by registered entries — SEAMS's modular scope with
  validation gates, PS-Harness's structural caps, SAGA's adversarial
  validation plus the verifier-gate label-following result, and
  GEPA-Curator's failure-source taxonomy — and its SWE-bench Lite
  evidence adds no 4B, turn-cap, or partial-credit datapoint; the
  MiniDots/CANVAS systems-paper ruling). Its 2026-11-17 posting falls
  outside the newest-30 recency windows every prior vocabulary sweep
  used — the same window failure that hid RFDPO and RLPE until the
  twenty-first pass. The note holds at 62 full entries + 14 compact
  pointers; all three dated residues hold unchanged.

- Twenty-fourth pass (2027-01-01): one new full entry verified against its
  arXiv abstract page (arXiv:2612.06167 — submitted 2026-12-03, cs.AI, four
  authors, 29 pages, no venue listed; all quotes from that page). Three
  search shapes: a three-query web-search batch (prompt-optimization
  recency; prompt-search transfer; self-improving-agent recency — the last
  surfaced the registered entry); a phrase-anchored arXiv API recency sweep
  (25 newest abs:"prompt optimization" — the newest on-phrase posting
  remains the judged-out arXiv:2612.47859, 2026-12-30); and the
  "self-improving agent"/"system prompt"/"agent harness"/"prompt
  search"/"prompt evolution" vocabulary sweep (30 newest). The new entry's
  2026-12-03 posting falls outside every prior newest-30 window — the same
  window failure that hid RFDPO, RLPE, and Harnesses That Improve
  Themselves. Abstract-verified via the API feed and judged out: the
  local-serving truncation audit (arXiv:2612.50961, 2026-12-31 — serving
  programs that silently cut system-prompt rules on overlong input while
  llama.cpp/vLLM return errors; an infrastructure bug report with no
  optimization methodology), SWE-Steer (arXiv:2612.50907 — error-state
  recovery benchmarking; benchmarks-note domain), the on-device
  weight-editing study (arXiv:2612.49590 — weight editing with a
  20-dialogue eval, no methodology), the searched-intrinsic-rewards
  tampering study (arXiv:2611.04838 — reward search and hacking, RL
  territory, matched only via "searched"/"transfer"), and the
  probe-direction property paper (arXiv:2608.13329 — interpretability).
  Cross-registered elsewhere and not re-registered: Encoding Is Not Control
  (arXiv:2612.50760, lora-peft-for-rl.md, the 2027-01-01 architectures
  pass) and ReAgent (arXiv:2612.09394, synthetic-data-and-environments.md).
  The note holds at 63 full entries + 14 compact pointers; all three dated
  residues hold unchanged.

- Twenty-fifth pass (2027-01-01, afternoon): one new full entry verified
  against its arXiv abstract page (arXiv:2512.15374 — v1 submitted
  2025-12-17, v3 revised 2026-12-14, cs.AI, seven authors, accepted by
  AAAI 2027; all quotes from that page). Three search shapes: a
  three-query web-search batch (prompt-optimization recency; prompt-search
  transfer/overfitting; self-improving-agent recency — the first surfaced
  SCOPE via its recently revised v3); a phrase-anchored arXiv API recency
  sweep (25 newest abs:"prompt optimization" — the newest on-phrase
  posting remains the judged-out arXiv:2612.47859, 2026-12-30; everything
  else already ingested or judged out in passes six through twenty-four);
  and the "prompt evolution"/"self-improving agent"/"agent harness"/"system
  prompt" vocabulary sweep (30 newest — every hit a registered entry or an
  item the twenty-fourth pass already enumerated, judged out, or
  cross-registered, incl. the 2026-12-31 posting set 2612.50961/2612.50907/
  2612.50760/2612.49590). The new entry's v1 posting (2025-12-17) predates
  every prior sweep window — the RFDPO/RLPE/Gödel window failure again,
  reached this time through a web-search recency query returning the
  revised v3. The note holds at 64 full entries + 14 compact pointers; all
  three dated residues hold unchanged.

- Twenty-sixth pass (2027-01-01, night): one new compact pointer
  verified against its arXiv abstract page (arXiv:2612.33746 —
  submitted 2026-12-20, cs.AI, eight authors, no venue listed; all
  quotes from that page). Three search shapes plus a cross: a
  three-query web-search batch (prompt-optimization recency;
  prompt-search transfer/overfitting; self-improving-agent harness
  recency — the last surfaced the new item); a phrase-anchored arXiv
  API recency sweep (18 newest abs:"prompt optimization" — the newest
  on-phrase posting remains the judged-out arXiv:2612.47859,
  2026-12-30); the "self-improving agent"/"agent harness"/"system
  prompt"/"prompt evolution" vocabulary sweep (25 newest — every hit a
  registered entry or an item the twentieth through twenty-fifth
  passes already enumerated); and the multi-turn/agentic cross (15
  newest — all already ingested or judged out). The new item's title
  carries "Self-Improving Agent," but the vocabulary term matching it
  was added to the sweep only in the eighteenth pass (2026-12-30), by
  which time its 2026-12-20 posting had already fallen outside the
  newest-30 window — the RFDPO/RLPE/Gödel window failure again,
  reached through the web-search recency query. The note holds at 64
  full entries + 15 compact pointers; all three dated residues hold
  unchanged.

- Twenty-seventh pass (2027-01-02): two new items verified against their
  arXiv abstract pages (arXiv:2612.33053 — submitted 2026-12-20, cs.AI/cs.SE,
  seven authors, no venue listed; arXiv:2610.05300 — submitted 2026-10-04,
  cs.AI, nine authors, no venue listed; all quotes from those pages). Three
  arXiv API sweeps: the phrase-anchored recency sweep shows the newest
  on-phrase posting remains the judged-out arXiv:2612.47859 (2026-12-30) —
  nothing new on the phrase-anchored surface; the "self-improving
  agent"/"agent harness"/"system prompt"/"prompt evolution"/"prompt search"
  vocabulary sweep's newest postings remain the 2026-12-31 set the
  twenty-fourth pass already enumerated (2612.50961/2612.50907/2612.50760/
  2612.49590); and the transfer/overfitting/held-out/generalization cross
  returns already-ingested or previously-judged-out items only (OrderCover,
  Buyer Agents, StePO, ProMoA-VPO, NoteStradamus, the CoT-controllability
  study, PluribusBench, Model Specializer, STextGrad, DualBO, Copula, E2L,
  GPrompt). The pass's one web-search batch surfaced both new items: RHE via
  the recency query (its 2026-12-20 posting outside every prior window, the
  same posting day as RAS) and MESH-Harness via the transfer query, through a
  citation inside the twenty-third pass's judged-out unifying framework
  (arXiv:2611.22299). The note holds at 65 full entries + 16 compact
  pointers; the dated residues hold as updated above.
