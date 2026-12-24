---
topic: Prompt optimization — GEPA-style prompt search, system-prompt design for tool agents, prompt search vs RL
last_ingested: 2026-12-24
seed: projects/finance-rl/history/era-06-gepa-prompt-optimization.md (era 06 GEPA line, exp10–exp021)
---

# Prompt Optimization: GEPA-Style Search, System-Prompt Design, Prompt Search vs RL

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion
benchmark (per-task named tools, 25 turns), best 42.7% pass vs 59.0% reference. FULLY-RL:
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

## Open questions / gaps (2026-12-24)

- **Decomposed-feedback ablation on our real set never ran.** Era-06 mirrored per-
  assertion results into GEPA's reflection columns (the tooling 2610.12601 would call
  the causal ingredient) but candidate selection stayed scalar (mean-pc, then
  pass-rate). Whether decomposed per-dimension feedback flips our negative transfer is
  unknown — one paper (2610.12601, a citation-verifier research agent) says yes; nothing
  tests it on a 25-turn tool-agent benchmark.
- **No ingested paper studies prompt optimization under a hard turn cap.** Our dominant
  real-100 failure shape — flailing at the 25-turn cap with 2-3x the calls — has no
  literature counterpart; GEPA's tasks are single-turn, PROMST/CAPO don't study budget-
  capped flailing. Genuine gap; CAPO's constraint encoding is the nearest preventive.
- **Base-vs-adapter prompt drifting is untested locally and in the literature.**
  PromptBridge covers cross-model transfer; nothing covers same-model base vs
  finetuned-weights transfer, which is exactly our LoRA situation.
- **Prompt search after RL, not before.** All ingested optimizers run on frozen models;
  whether an RL-trained checkpoint has a different optimal system prompt (or responds
  to prompt search at all) is unexamined — and interacts with the entropy/breadth pain
  points.
- **Never-pass tasks are outside every paper's scope.** p1's variance theory predicts
  prompt search fails when response variance dominates — the 42/100 never-pass pool is
  the extreme case; no paper addresses prompt optimization for tasks the model has
  never solved.
- **"PASTA" unverified.** The ingestion brief named a PASTA prompt optimizer; arXiv
  search surfaces only unrelated papers under that acronym (diffusion sampling
  arXiv:2610.32390, a narrative-state dataset arXiv:2208.00329). Either misnamed or
  non-arXiv; not registered as an entry.
- Compact pointers to profile next pass: the APO survey's "underexplored frontiers in
  constrained optimization and agent-oriented prompt design" section (arXiv:2502.11560);
  the DSPy five-use-case study (arXiv:2507.03620) for its per-task variance framing.

## Verification notes

- All 16 full entries were verified against their arXiv abstract pages on 2026-12-24;
  every quoted number comes from those pages, not memory. Two compact pointers
  (arXiv:2502.11560, arXiv:2507.03620) were also abstract-verified on 2026-12-24.
- GEPA (arXiv:2507.19457) quotes are from v2 (revised 2026-02-14, ICLR 2026 Oral).
- "PASTA" could not be verified as a prompt-optimization paper — flagged above, not
  counted as an entry.
- Era-06 numbers (exp10–exp021, real-100 series, noise bands) are quoted from
  [era-06-gepa-prompt-optimization.md](../projects/finance-rl/history/era-06-gepa-prompt-optimization.md)
  (last_edited 2026-12-24), the vault's sanitized distillation of the private devlogs;
  single-run n=100 caveats apply throughout (±5-10 pts).
