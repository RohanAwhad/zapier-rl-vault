---
last_edited: 2027-01-02
---

# Research — literature index

One note per topic under `research/`. Every paper gets: title, arXiv ID, year, a
takeaway quoted from its abstract page (never memory), and an explicit "applies to us?"
verdict judged against the project lens below. Ingestion protocol lives in the vault
[AGENTS.md](../AGENTS.md).

## Project lens (full)

LoRA-tune Qwen3.5-4B with online GRPO (prime-rl) on GLM-5.3-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion
benchmark (limited_zapier per-task named tools, 25 turns). Current best 49.06% pass
(two-run nine-block; #E090 exp092 s880 — the stage-10 carrier-arm checkpoint
trained from exp089 s832; the champion blend #E091 M2 47.67; blend B's uniform
46.83) vs
GLM-5.3 reference 59.0% single-run / 56.9% nine-block.

- **FULLY-RL constraint:** no SFT, no distillation, no preference tuning — stronger
  models only author/validate/filter tasks.
- **Setup:** LoRA r16 (GatedDeltaNet + attention + MLP), lr 4e-5, 8192-token per-turn
  cap, partial-credit verifiable reward, staged re-banding curriculum.
- **Pain points:** 42/100 never-pass tasks (carrier tasks whose deciding rule lives in
  a message the request only alludes to); restraint-vs-completion trade-off;
  epoch-timestamp decoding; deterministic single-check failures give zero GRPO
  variance; search-breadth collapse (channels tried 3.19 → 1.56); entropy decay
  (0.46 → 0.31); eval noise (single runs ±5-10 pts; paired nine-blocks for decisions).

This lens is the shared judgment standard for every note: each paper's "applies to us?"
verdict is argued against these constraints and pain points, nothing else.

## Index

All notes were ingested or re-verified on 2026-12-24 (first full pass; several
notes carry forward a 2026-12-19/23 seed pass, marked per entry). Agentic-rl-methods and
reward-design were re-ingested in the 2026-12-25 overnight, midday, and evening RL passes,
the 2026-12-26 overnight RL pass, the 2026-12-26 midday RL pass, the 2026-12-26
evening RL pass, the 2026-12-27 overnight RL pass, the 2026-12-27 morning RL
pass, the 2026-12-27 evening RL pass, the 2026-12-28 overnight RL pass, the
2026-12-28 midday RL pass, the 2026-12-28 evening RL pass, the 2026-12-29
overnight RL pass, the 2026-12-29 midday RL pass, and the 2026-12-29 evening RL
pass, the 2026-12-30 RL pass, the 2026-12-30 midday RL pass, the
2026-12-30 evening RL pass, and the 2026-12-31 overnight RL pass (two
entries: ResRL and Shield-in-the-Loop in reward-design.md), and the
2026-12-31 midday RL pass (two entries: RL-ZVP and the steering-vector
advantage repair in agentic-rl-methods.md), and the 2026-12-31 evening RL
pass (two entries: CA-VAL and CRISP in agentic-rl-methods.md), and the
2027-01-01 overnight RL pass (one entry: BB-GRPO in reward-design.md; four
compacts in agentic-rl-methods.md — the routed Hedge-Bench credit half,
EarliestBlame, the shared-prefix credit law, and Premise-Lift);
the same day's midday RL pass (two entries: MURPHY in
agentic-rl-methods.md and Hack-Verifiable Environments in
reward-design.md, plus the IGPO compact in agentic-rl-methods.md);
and the same day's evening RL pass (two entries: RTPO and CBPO in
agentic-rl-methods.md, plus the Who Selects? feature-exposure compact
there);
and the 2027-01-02 RL pass (three compacts in agentic-rl-methods.md — the
routed RePro self-assessed-progress pole, the routed VTCA
deterministic-verifier turn-credit half, and the search-found SPO
similarity-weighted multi-turn baselines; a null pass for
reward-design.md);
distillation-and-warm-start in the 2026-12-25
overnight, midday, and evening passes, the 2026-12-26 overnight, midday, and evening
passes, the 2026-12-27 overnight, midday, and evening passes, and the 2026-12-28
overnight, midday, and evening passes, and the 2026-12-29 overnight, midday, and
evening passes, the 2026-12-30 overnight, midday, and evening passes, and the
2026-12-31 overnight pass (four entries: the routed MDSKILL, Pedagogical RL,
C2W, and SM-OPD), and the 2026-12-31 midday pass (three entries: the routed
RSTG, SKALD, and VERPO), and the 2026-12-31 evening pass (one entry: the
routed KAT-Coder-V2's MOPD half), and the 2027-01-01 overnight pass (five
entries: the routed Overthinking Contagion Collapse, When RLVR Sharpens and
SFT Expands, and Self-Critic RL, plus the sweep finds RL Starts before RL
and the clipped-token suppression study),
and the 2027-01-01 midday pass (two entries: the routed Matched
Supervision null and SWE-Ladder), and the same day's evening pass (one
entry: the search-found TrustMOPD), and the 2027-01-02 overnight pass (one
entry: the routed Residual Advantage);
benchmarks-and-eval-methodology in the
2026-12-25 morning,
landscape, midday, and evening passes, in the midday and evening landscape
re-checks, and in the 2026-12-26 methodology and landscape passes, the
midday methodology and landscape re-checks (null), the 2026-12-26
evening methodology pass, the 2026-12-26 evening landscape pass, the
2026-12-27 early-morning methodology pass, the 2026-12-27 landscape pass, the
2026-12-27 midday methodology re-check (null), the 2026-12-27 midday
landscape pass, the 2026-12-27 evening methodology pass, the
2026-12-27 evening landscape pass (null), the 2026-12-28
early-morning methodology pass, the 2026-12-28 landscape pass, the
2026-12-28 midday methodology pass, the 2026-12-28 midday
landscape pass (null), the 2026-12-28 evening methodology pass (null),
the 2026-12-28 evening landscape pass, the 2026-12-29 early-morning
methodology pass, the 2026-12-29 landscape pass, the 2026-12-29
midday methodology pass, the 2026-12-29 midday landscape pass, the 2026-12-29
evening methodology pass, the 2026-12-29 evening landscape pass, the
2026-12-30 methodology pass, the 2026-12-30 landscape pass, the 2026-12-30
midday methodology pass, the 2026-12-30 midday landscape pass, and the
2026-12-30 evening methodology pass, and the 2026-12-30 evening landscape
pass, and the 2026-12-31 methodology pass (three compacts: the routed
E-Bench benchmark half, SwitchPoint's mid-run strategy-switch protocol,
and the routed ALET leaderboard instance), and the 2026-12-31 landscape pass
(one full entry: the routed CCTU tool-use-under-constraints benchmark; two
compacts: the routed MICAR-bench in-car reliability readout and the fresh-sweep
MultiVerse harness-comparison null), and the 2026-12-31 midday
methodology pass (null), and the 2026-12-31 midday landscape pass
(one compact: the payments-procedure BizAgentBench), and the 2026-12-31
evening methodology pass (null), and the 2026-12-31 evening landscape pass
(two compacts: the replay-agreement DFAH-Bench and the workflow-architecture
Herculean), and the 2027-01-01 methodology pass (one full entry: the
single-run change-testing error-rate study; four compacts: the
benchmark-auditor expected-loss pricing study, the validator-acceptance
behavioral-fidelity audit, the agents-as-systems configuration factorial,
and the learned process references for tied-agent separation), and the
2027-01-01 landscape pass (two full entries: the routed Verifying the
Verifiers calibrated benchmark-verification audit and the search-found
Benchmarks' Last Exam benchmark-quality audit workflow; three compacts: the
routed FullStackArena deterministic dynamic full-stack browser benchmark,
the routed AgentS²Range safety × security cyber-range benchmark, and the
search-found InterruptOffice interrupted-edit revision benchmark),
and the 2027-01-01 midday methodology pass (one compact: the routed
Hack-Verifiable TextArena benchmark half),
and the 2027-01-01 midday landscape pass (one compact: the search-found
WordEval Word-native operation-fidelity benchmark), and the 2027-01-01
evening methodology pass (null), and the 2027-01-01 evening landscape
pass (two compacts: the search-found Finch spreadsheet-centric
finance-and-accounting enterprise-workflow benchmark and the GAUGE
professional-practice financial-model grading benchmark), and the
2027-01-02 methodology pass (four compacts: the routed
consolidated-memory decision-instability study, the ALE multi-component
pipeline audit, the capability-conditional harness law, and the
within-task-hazard identification paper);
and the 2027-01-02 landscape pass (one full entry: the routed DAYJOB
long-horizon professional-work benchmark; one compact: the
AutomationBench-derivative Continual Orchestration Bench);
glm-qwen-recipes in the
2026-12-25 early-morning, midday, and evening passes, the 2026-12-26
early-morning, midday, and evening passes, the 2026-12-27
early-morning pass (null), the 2026-12-27 midday pass, the 2026-12-27
evening pass (null), the 2026-12-28 overnight pass, the 2026-12-28
midday pass (null), the 2026-12-28 evening pass (null), the
2026-12-29 pass, the 2026-12-29 midday pass, the 2026-12-29
evening pass, the 2026-12-30 pass, the 2026-12-30 midday pass (null),
the 2026-12-30 evening pass (one entry: the routed Apriel Agent
Preview), the 2026-12-31 pass (null), and the 2026-12-31 midday pass
(null), and the 2026-12-31 evening pass (one entry: the search-found
no-SFT-stage Nemotron 3.5 Bolt E4B 4GB), and the 2027-01-01 pass
(null), and the 2027-01-01 midday pass (null), and the 2027-01-01
evening pass (null), and the 2027-01-02 pass (null);
small-model-capacity, lora-peft-for-rl, and reasoning-models-and-rl in the
2026-12-25 morning, midday, and evening architectures passes, the
2026-12-26 morning, midday, and night architectures passes, and the
2026-12-27 early-morning, midday, and evening architectures passes, and the
2026-12-28 morning architectures pass, and the 2026-12-28 midday
architectures pass, and the 2026-12-28 evening architectures pass
(null), and the 2026-12-29 early-morning, midday, and evening
architectures passes, and the 2026-12-30 early-morning architectures pass
(null), and the 2026-12-30 midday architectures pass (null),
and the 2026-12-30 evening architectures pass (three one-liners: the
autocurriculum burn-in theory paper in small-model-capacity.md, CoPES's
ES-cluster datapoint in lora-peft-for-rl.md, and Guided-RLVR in
reasoning-models-and-rl.md), and the 2026-12-31 early-morning
architectures pass (null), and the 2026-12-31 midday architectures
pass (null), and the 2026-12-31 evening architectures pass (two
one-liners: GOPO's function-space orthogonal-projection form and the
Physics-of-Language-Models-4.2 pretraining-capacity read, both in
lora-peft-for-rl.md), and the 2027-01-01 early-morning architectures pass
(one entry: the routed Encoding Is Not Control recurrent-state read-channel
study in lora-peft-for-rl.md);
and the 2027-01-01 midday architectures pass (two entries: the routed
initAA initialization-noise account [2610.32142] and the search-found
fresh-merged-vs-shared-LoRA representation-drift A/B [2610.14921], both
in lora-peft-for-rl.md);
and the 2027-01-01 evening architectures pass (null — the LoRA × GRPO
newest-first sweep ran 50 deep into the August-October stratum and
surfaced one routed lead for the distillation pass, Residual Advantage
[2610.11519], one-lined in lora-peft-for-rl.md, with every other hit
registered, off-lens, or carried in kind);
and the 2027-01-02 early-morning architectures pass (null — the
arXiv-API "Gated DeltaNet"-phrase and LoRA × GRPO newest-first sweeps,
plus a web round on small-model GRPO scale sweeps, thinking tokens ×
multi-turn RL, and LoRA rank × GRPO, returned only registered,
cross-registered, or off-lens items, with no new postings since the
2027-01-01 evening sweeps);
tool-use-training in the
2026-12-25 morning, afternoon, and night tools passes, the
2026-12-26 morning, afternoon, and night tools passes, the 2026-12-27
early-morning tools pass (null), the 2026-12-27 afternoon and night
tools passes, the 2026-12-28 morning, afternoon, and night tools
passes (null), the 2026-12-29 tools pass, the 2026-12-29
afternoon tools pass, the 2026-12-29 night tools pass, the
2026-12-30 tools pass, the 2026-12-30 afternoon tools pass, the
2026-12-30 night tools pass (null), the 2026-12-31 morning tools pass
(one entry: the fresh-sweep TAP), the 2026-12-31 afternoon tools pass
(null), the 2026-12-31 night tools pass (null), the 2027-01-01
morning tools pass (one entry: the fresh-sweep EGPO), and the
2027-01-01 afternoon tools pass (one entry: the stack-level
parser-consistency audit), and the 2027-01-01 night tools pass (one
compact: the search-found Inkling expert-tasks RL study), and the
2027-01-02 tools pass (null);
prompt-optimization in the
2026-12-25 morning, afternoon, and night passes, the
2026-12-26 morning, afternoon, and night passes, and the 2026-12-27
morning (null), afternoon, and night passes, and the 2026-12-28
morning (null), afternoon, and night passes, and the 2026-12-29
morning, afternoon, and night (null) passes, the 2026-12-30 pass, and
the 2026-12-30 afternoon pass, and the 2026-12-30 night pass, and the
2026-12-31 pass (three entries: the item-level transition accounting
tool, the RL-trained prompt writer, and the adversarially-validated
self-improvement loop), and the 2026-12-31 afternoon pass (null), and
the 2026-12-31 night pass (one compact: the cross-model
prompt-translation framework), and the 2027-01-01 pass (one full entry:
the editor-capability harness-RSI audit);
the same day's afternoon prompt-optimization pass (one entry: the
dual-stream guideline-store prompt-evolution optimizer);
the same day's night prompt-optimization pass (one compact: the
recursive-science answer-guard harness-evolution study);
and the 2027-01-02 prompt-optimization pass (one full entry: the
rubric-interface harness-evolution transfer study; one compact: the
bandit-guided compositional harness-evolution study);
curriculum-and-staged-rl in the 2026-12-24 evening and 2026-12-25 midnight,
morning, and afternoon passes, the 2026-12-26 morning and evening passes, the
2026-12-27 overnight, morning, and evening passes, and the 2026-12-28
overnight, morning, and evening passes, and the 2026-12-29 overnight pass,
and the 2026-12-29 morning pass (null), and the 2026-12-29 evening pass
(null), and the 2026-12-30 overnight pass (null), and the 2026-12-30 morning
pass (four entries: Save Your Saturated Data, RuACT, CASE, VisualReasoningGym),
and the 2026-12-30 evening pass (one entry: the quantile-threshold
rare-constraint curriculum), and the 2026-12-31 overnight pass (two
entries: the answer-preserving format-reformulation curriculum and the
reward-conditioned entropy diagnostic), and the 2026-12-31 morning pass
(null), and the 2026-12-31 evening pass (null), and the 2027-01-01 overnight
pass (two entries: the implicit-curriculum RLVR dynamics theory and the
controlled pretraining/RL interplay study), and the 2027-01-01 morning pass
(null), and the 2027-01-01 evening pass (null), and the 2027-01-02
overnight pass (one entry: the freshness-aware prioritized experience
replay);
synthetic-data-and-environments in the
2026-12-24 evening pass, the 2026-12-25 overnight, morning, and afternoon
passes, the 2026-12-26 overnight, morning, and evening passes, the
2026-12-27 overnight, morning, and evening passes, the 2026-12-28 pass, the
2026-12-28 morning pass, the 2026-12-28 evening pass, the 2026-12-29 pass,
the 2026-12-29 morning pass, the 2026-12-29 evening pass (null), and the
2026-12-30 overnight pass (five compacts: CodeWM-RL, Twinkle, S1bylSense,
RSI-Audit, SWE-Flip), the 2026-12-30 morning pass (two compacts: the
VisualReasoningGym dataset-machinery half and Seed-Evolve-X), and the
2026-12-30 evening pass (two compacts: the W3B authoring-methodology half
and the terminal-agent data/verification failure-mode study), and the
2026-12-31 pass (two compacts: the LOOM verifiable-task data-system design
and the E-Bench authoring half), and the 2026-12-31 morning pass (one
compact: the DataPraxis verified-workspace-evolution analytics task
synthesis; the daVinci-Searcher candidate passed over as SFT-only), the
2026-12-31 evening pass (one compact: the PROPEL solver-amortized
learnable-frontier task generator), and the 2027-01-01 pass (two compacts:
the Veritas verifier-generation harness and the app-as-gym answers-first
partial-credit LoRA recipe), and the 2027-01-01 morning pass (two compacts:
the routed validator-acceptance study's generator/prompting half and the
search-found shared-drift environment-fidelity audit; the routed Close the
Loop lead passed over as held in kind), and the 2027-01-01 evening pass
(null; the TraceCraft trajectory-synthesis and Meta-Rubrics
deployment-rubric-discovery leads fetched and passed over with rulings), and the 2027-01-02 pass (one compact: the Gradus environment-as-syllabus task composer; the routed CoworkEnv lead passed over as SFT-headed with its authoring halves held in kind).

| note | focus | last_ingested | papers |
|---|---|---|---|
| [agentic-rl-methods.md](agentic-rl-methods.md) | Algorithms: multi-turn GRPO/PPO variants, turn-level credit assignment (GiGPO, ARPO, TRACE, turn+token coordination), tool-token credit repair, zero-variance handling (incl. filter-metric semantics, quality-spectrum splitting, pre-generation selection, gate theory: degeneracy bounds and verifier-gate distribution equivalence), capability-region advantage decomposition, hindsight credit assignment (HCAPO), context-consistent step grouping (HGPO), early-turn credit repair (FOLIA, FocalRL), counterfactual credit-assignment validation (CreditBench), stepwise progress attribution, sub-outcome-corrected grounding credit (GCA, full text read: routing table and grounding-gap identity), outcome-gated token-level failure reweighting (ARG, full text read: frozen same-backbone reread tagger, LoRA-r16 arms, KL boundary), implicit step rewards (iStar), turn-level same-turn group normalization with rule-based golden-trace marking (ToolVerse TARA), counterfactual-replay step credit (CRR), replay-bank step-credit auditing, two-stage advantage factorization with budget-neutral token credit (TACE), evidence-annotation step credit (EG-GRPO), provenance/first-exposure step credit with ranking-preserving modulation (STAMP), verifier-sign/teacher-magnitude credit (CrEST), async-RL node balancing with staleness/collapse diagnostics and off-policy anchor regularization for capability preservation (NPO), ratio-free off-policy replay objectives with reference refresh (GGPO), replay-based zero-variance repair via recency-weighted own-group replacement (POPO), all-fail-group splice-target construction with MC continuation valuation (SPLICE), prefix-baseline dense credit (CIPS), self-conditioned own-solution token credit (SC-GRPO), replay staleness mechanics (dual replay cycles, prefix-level importance-ratio trust regions), calibrated hint/variant group injection for both zero-variance regimes, discriminative token-gradient centroids, RL-spike EMA contamination (compacts), geometry-modulated turn-level advantages (GEMTA), responsibility-aware credit (ECHO), first-divergence pattern-memory credit (PEARL), outcome-mass row accounting (OMA), critic-revival for multi-turn tool RL (PAC), segment-locked tool-vs-summary credit (SLCA-GRPO), influence-graph service-agent credit (IAPO), draft-refine all-fail repair (TRACE self-guidance), outcome-gated retrospective credit (RICA), engine-mismatch binary-KL masking and perplexity-band reward allocation (compacts), credit-resolution fidelity theory (Fidelity-Resolution Principle), compliance-capped multidimensional turn credit (ProCAP), layout-bucketed dynamic quota allocation with corrective-OPD cold-start and environment-level pooled-std normalization (GoodRUA, AutoForge/ERPO compacts), sentence-level ratio granularity (LPO), margin-keyed self-supervised token credit (MCPO), stop-turn branch-hint de-zeroing (PREVENT), branch-aware ask-or-stop credit with bounded all-wrong-group negative credit (FinBACE), tree-structured action-level credit with parent–child branch contrasts and recovery gains (ReflectPO), advantage-keyed adaptive clipping (GAPO), first-fault sign-split process rewards (Cliff), bank-calibrated pre-generation rollout allocation with correlated-episode mixed-group forecasting (BRACE) and paired harness-edit early stopping (Discord), zero-variance direct signed rewarding with entropy-modulated token weighting (RL-ZVP), correctness-contrast steering-vector advantage repair covering all-wrong groups, mid-trajectory zero-variance group termination, Fisher-Rao arc-length prompt banding with a degenerate-group probability bound, zero-variance query-pool recycling, pass-rate-0.5 prompt-only reuse, difficulty-keyed supervision-free turn-level credit, rubric-history-keyed partial-support step credit (compacts), self-derived credit-signal validation against Monte-Carlo oracle advantages (CA-VAL), cross-group past-decision retrieval credit with a policy-conditioned action kernel (CRISP), forecast-coverage turn-level-credit training (Hedge-Bench's credit half), replay-based earliest-blame localization for least-privilege ordering confounds (EarliestBlame), shared-prefix group-credit retention laws, sign-symmetric frozen-reference perturbation credit (Premise-Lift), entropy/exploration control, post-training diversity-retention metrics, abstention mechanics, pure-RL tool-agent existence proofs, feedback-conditioned retrospective tree credit (MURPHY), information-gain belief-update turn rewards (IGPO, compact), reverse-turn update ordering against context mismatch and async drift (RTPO), exact-prefix branch-contrast credit with sign-preserving branch values (CBPO), deterministic-verifier bounded positive-progress turn credit via recorded tool-output/artifact dependencies (VTCA, compact), self-assessed retrospective progress credit carrying a direct-progress-prompting negative (RePro, compact), similarity-weighted per-intermediate-state multi-turn baselines (SPO, compact) | 2027-01-02 | 106 |
| [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md) | τ-bench lineage (incl. τ-Knowledge/τ³ banking, τ^τ-bench, τ-Bench Verified and its upstream adoption into the official τ³ task set) and AutomationBench positioning incl. the 1.5 release, its public-set refresh, benchmark-run leaderboard provenance, an AutomationBench-derivative continual-learning suite (Continual Orchestration Bench), and contamination auditing (HAL, Benchleaking, measurement-first audits, Goodhart mirage, contamination rank-invariance, contamination-audit power limits, randomized contamination-effect validation, tool-contract audits, tool-repair score-invariance audits, leaderboard instrument-error audits, perception-vs-routine observation-edit audits, silent-policy-miss closure audits, reference/inert-twin grader-calibration probes, participant-side reference-answer audits, telemetry-to-benchmark compilation with replayable provenance and linked-record obligation audits); office/finance/organization suites (TheAgentCompany, ORGWorld, FORCE-Bench, FrontierCowork, AgenticFinBench, ATLAS-Finance, DAYJOB, BizAgentBench, Herculean, DFAH-Bench, QuantitativeFinance-Bench, Finch, GAUGE, Claw-Eval, Cooperation Bench, TwIntent-Bench, TACT-Bench, CCTU, MICAR-bench, MultiVerse, TRAJECT-Bench, FoFBench, Patch-Bench, MariBench, MLCommons Agentic Security, ToolHazard, TAE-Bench, Thinkingbox, WorkBench saturation revisit, EvilBench, FakeWorldEval400, ExpertCrowd-SWE, MT-Marathon, GeoFEM-Bench, W3B, OfficeQA Pro v2 convention-consistency audit); eval variance, paired nine-block decision protocols, benchmark audits, measurement-sensitivity decomposition (criterion >> sampling > model family), grader-version coupling into weights, harness-vs-model attribution, system-prompt-date confounds and date pinning, speculative-decoding serving-noise confounds, recovery-scoring specification with pre-declared ranking-flip weights, budget-tiered call/token scoring; pass@k/pass^n estimator theory (incl. Bayesian posterior alternatives with rubric/partial-credit extensions and beta-binomial pass@k scaling prediction, finite-sample pass@k-difference intervals with dependence-robust bounds, cross-agent pass_X@k union estimators), correlated-rollout inference (incl. first measured tool-agent ρ̂), checkpoint-selection statistics (winner's-curse gates, uncertainty-ranked selection, claims-decomposition audits, stability-aware multi-stage selection) and seed-variance designs; task-level bootstrap certificates, variance ceilings for repeated runs, paired power/resolution sizing, two-stage rollout reuse/allocation and cost-based block sizing, variance-optimal (Neyman) rollout allocation, IRT-based unbiased adaptive Neyman allocation at tight budgets, design-effect planning from pilot data, G-theory variance decomposition with hardest-quartile reliability collapse, equivalence (TOST) certification and churn reporting for near-zero deltas, mid-band subset pre-screens, micro-benchmark reliability bounds, claim-dependent leaderboard reliability, trajectory-level reliability meta-metrics, route-excess trajectory contrasts calibrated against neutral-repeat drift, agent-RL crossed data-draw × seed variance decomposition with k-seed reporting, accuracy-vs-instability (churn) decomposition with pre-generation instability prediction, train/eval grader-coupling bias and known-defect pre-flight probes, paired-seed (common-random-numbers) design theory, cross-benchmark process-signal transfer, repeated-execution unreliability factor decomposition, duration-bucketed reliability decay, tolerance-declared adaptive evaluation budgets, bits-priced selection certification with environment-count scaling, loop accept-rule replay audits, noise-adaptive accept-rule validation with learned conformal stopping, anytime-valid adaptive generation-depth allocation, pre-registered marginal-value stage-comparison protocols (written mid-study amendment, CI-disciplined in-distribution null + OOD split, cold-start confirmation, reproducibility artifact chain), surrogate-assisted judge-plus-subsample audit inference, decontamination removal-cost accounting, leaderboard rank-induced-bias correction (m-out-of-N bootstrap allowing arbitrary within-task correlation among models, tier-grouped rankings), release-report novelty/reproducibility audits, evaluator-choice disagreement measured on the lineage (judge vs native vs boundary checks; humans matched by the rule-based check), business-rule final-state-invisibility quantification, silent library-release tokenizer confounds with token-id-hash disclosure, horizon-statement length disclosure, fully-synthetic DB-diff state-changing benchmark reliability readouts with bounded code-execution scaffold gains (E-Bench), mid-run strategy-switch counterfactual branching gated by repeat-seed variance (SwitchPoint), subset filter-vs-detection accounting (ALET), single-run change-testing error rates with do-nothing controls and per-type sequential regression gates, benchmark-auditor expected-loss pricing against constant policies, validator-acceptance behavioral-fidelity audits with reference-relative reporting, agents-as-systems configuration factorials (information-axis dominance), learned process references for tied-agent separation and failing-run milestone progress, calibrated verifier audits (Verifier² audit agent with leaderboard-impact and task-removal power analyses, Benchmarks' Last Exam/BenchAuditor spec-vs-environment-vs-verifier workflow), deterministic dynamic full-stack web environments (FullStackArena), safety × security cyber ranges (AgentS²Range), interrupted-edit revision (InterruptOffice), planted-affordance hack-measurement testbeds (Hack-Verifiable TextArena), Word-native operation-fidelity document editing with preservation-condition oracles and atomic-intent linkage (WordEval), consolidated-memory decision-instability with matched-content twins and reproducible vulnerable-instance concentration, multi-component benchmark-pipeline audits (compaction context erasure, disallowed-internet leakage), capability-conditional harness effects (crutch-vs-cage inversion), within-task hazard identification with prefix-assumption tests and paired two-length exact tests | 2027-01-02 | 96 |
| [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md) | Difficulty banding and re-banding mechanics, stage-boundary data refresh, the ~50%-pass-rate informative regime, sequencing nulls, partial-credit traps in filters, zero-variance group repairs, q≈0 stepping-stone scaffolds, prompt-side hint curricula for q≈0 families (privileged-sampler hints, adaptive scaffold revision, self-hint adaptive curricula, hint-reliance and affinity instrumentation, minimal-sufficient hint content, fading/withdrawal schedules), capability-retention repairs for staged curricula (correct-set turnover, prompt replay, retention terms, entrance narrowing), re-banding cadence estimators (difficulty-conditioned staleness budgets, policy-improvement bandit curators, two-timescale scheduling, manifold-structured Bayesian sampling), retention measurement (sample-wise forgetting transitions, capability-level forgetting, useful-diversity directions, multi-stage agent continual learning), staged reward-component ladders, difficulty-conditioned entropy regularization, authoring-time difficulty steering in simulated environments (verifier-criteria strictness ladders, prompt-specificity fades), decomposition-tree staged-vs-mixed-batch ablations at LoRA scale, hint-dosage diversity costs with difficulty-keyed withdrawal, retention-dose scheduling (variance-prioritized retention replay, scheduled solved/unsolved retests, priority-staleness age-decay replay with effective-sample-size grounding), exploration costs of truthful auxiliary feedback (matched dose-response, removal-recovery), per-sample exposure-balanced data organization (participation-ledger down-weighting under GRPO), filter-induced update-mixture drift under dynamic sampling (response-demand persistence, inverse-acceptance target-allocation control), replay-channel retention doses (own-training-log PG replay with order-dominant quasi-on-policyness, plasticity-preserving JSD replay regularization, breadth-keyed quality-diversity replay archives, consolidation-channel arithmetic (weight averaging vs peer distillation on a moving recipient), recipe-level checkpoint averaging as late-stage diversity retention), optimizer-side retention (per-layer entropy-gradient-orthogonal policy projection for continual-RLVR, no replay/reference), within-run forgetting measurement (post-plateau timing, update-noise-variance mechanism, zero-gradient reallocation repair), suppression-triggered diversity replay (under-sampling irreversibility, measured-dose activation), multi-domain mix-vs-merge paradigm comparisons (cross-domain interference pricing), backward-transfer-guided task scheduling (ordering beating joint training and merging), resource-constrained domain allocation (learning-potential-keyed budgets, single-domain dose-response floors, advantage-magnitude prompt prioritization), mastered-row saturation handling (negative-sample recycling, rubric-criterion child decomposition, frontier regeneration from fixed assets), boundary-selection-plus-stepping-stone combinations (complementarity measured), quantile-threshold target curricula for rare-constraint regimes (own-sample quantile staging, progressive score thresholds, exponential tilts), answer-preserving format-reformulation curricula for zero-signal problems (discriminative-to-generative staging, pass@k-raising conversion), reward-conditioned entropy allocation diagnostics (verifier-outcome-conditioned entropy, correct-solution-mode retention), implicit-curriculum RLVR dynamics (difficulty-spectrum smoothness, relay-regime edge-of-competence training, discontinuity plateaus), controlled pretraining/RL interplay (edge-of-competence necessity for true pass@128 gains, minimal-exposure transfer floors) | 2027-01-02 | 87 |
| [distillation-and-warm-start.md](distillation-and-warm-start.md) | What SFT/distillation would add and what RL erases (plasticity, endogenous forgetting, state-locality, Stage-1 entropy regime, parameter-update sparsity and identical-convergence mechanics, OOD forgetting-and-recovery, linear-dynamics init-insensitivity, form-vs-function content-discarding account, storage-precision forgetting caveats); the RLVR-as-amplifier debate and its agentic counter-evidence (PASS@(k,T) full-text; hindsight-credentialed OPD beating RL at Qwen3-4B); constraint-legal middle paths (feedback-conditioned self-distillation incl. agentic feedback modeling, its message-independent score-shift confound, and its supervision-saturation allocation repair [SAFER], teacher-free on-policy distillation incl. epistemic-contrast variants and gradient-aligned experience selection, trajectory-memory self-distillation with eval-stripped self-retrieval, replay-as-RL-efficiency vs replay-as-supervision, teacher-free hindsight credit over rollout trees, hindsight-relabeled self-trace supervision, teacher-simulated worlds as an environment-channel warm-start axis, outcome-corrected teacher targets at student-uncertainty prefixes, compressed-hindsight turn-diagnosis self-teaching with G=1 no-contrast supervision, group-reflective sign-preserving advantage modulation, diamond-topology breakpoint-localized self-distillation); pass@k residue-probe interpretation (optimization-bound vs information-bound); published shapes for the pending rulings (self-generated hints + reflection-contrast precondition, self-trace replay, RLVR merging fragility, SFT-vs-RL regime routing, a replicated 4B/LoRA tool-agent ablation cautioning single-run RL gains, the OPSD primary, the demonstration-copying failure mode), the completed middle-path family (rare-success supervision with persistent lesson memory [ReSD], skill-extraction variants [OPID, Skill-SD] and the magnitude-direction division of labor [RLSD], binary-reward-to-dense-supervision self-revision at Qwen3-4B [SD-Zero], the pattern-matched q≈0 self-teacher judge [Jupiter]), the family's first common-basis audit and adoption bar, per-scenario teacher-prompt recovery of distillation data with its teacher-side near-miss taxonomy [PROOF-Gen], plus thinking-collapse automatisation risk of self-conditioned context and initialization shaping for downstream distillation; the analytic bounded posterior teacher over rollout trees [TreeOPSD], pivot-step state rollback isolated by counterfactual probes as the OPSD-gain mechanism [PIVOT], and final-window pretraining as the erasure bracket's controlled init-swap (persistence through post-training is pretraining-grade and recency-dependent), critique-vs-action warm-start supervision content [CAFT], endpoint-anchored local-supervision reconstruction from teacher trajectories [FINALE], state-anchor-aligned gold-action distillation [GAPD], and perplexity-gated offline-guidance selection with a stochasticity-vs-knowledge diagnosis [APEX]; black-box-teacher diagnosis guidance with placebo-calibrated frozen-self supervision converting the all-fail band at Qwen3-4B [MinCPSD], continual co-evolving skill-extraction OPSD composed with GRPO in a long-horizon finance-agent domain [CoCo-Alpha], gradient-norm concentration with 1%-token selection parity for on-policy distillation, the OPD Pass@1-vs-Pass@k theory with its hard-prompt-suppression mechanism and prefix-shift generalization bound, and pre-commitment teacher selection as a state-shaping placement point for multi-turn OPD; representation-level privileged self-distillation (agentic hidden-state alignment with its invisible-advantage token-probability blind spot [PR-OPD]; cross-problem-recurrent hint shifts with low-rank target projection and end-of-training persistence [PreSO]), and the analytical multistage SFT→RL pipeline theory with warm-start plateau-shortening and dose-dependent asymptotics; the multi-teacher on-policy-distillation cluster (the MOPD primary with per-prompt routing and same-origin-teacher stability, the routed-vs-mixture manifold-fit measurement, distillation overshoot with success-masked supervision, gated meta-learning with rank-level teacher gating, alignment-weighted intermediate-layer fusion, merge-init + merge-as-reference MOPD at Qwen3-4B, the multi-teacher common-basis benchmark with its multi-turn-agentic instability warning, and the recovery/transfer/forgetting baseline), with the loop question's mode-preservation decomposition; and the 2026-12-29 mechanics set (same-run look-ahead-teacher off-policy hindsight distillation with verifier-shaped multi-turn gains and 1.15x-cost multi-teacher routing [OPHD], the advantage sign-vs-magnitude decomposition with own-early-RL-reference masking, fork/lock privileged-supervision gating, the first 4B/LoRA OPSD stability study with its cap-reversal paradox and best-checkpoint reporting audit, async advantage-freshness staleness rules [LiveOPD], module-composition merging at 98.9% specialist recovery [ModuleFit], memory-guided recursion priced on the benchmark family at Qwen3.5 9B-35B with trajectory-level advantage selection [MemDist], and future-mass-guided power-sharpening self-distillation [Sharpen-OPSD]); and the 2026-12-29 midday set (recursive own-predecessor OPD rounds resetting the acquisition/forgetting balance [ReAscent], co-evolved privileged-information generators for OPSD with the capability-mismatch law and leakage-robustness ladders [COGENT], verified-experience Gene reuse pricing provenance over distilled reference content [LongWoF-Bench/EvoMap], tool-call stylistic attribution of distilled students as a constraint-audit instrument [Tool Marks], multi-teacher OPD update mechanics with averaging-rule sign flips, optimizer-side mode smoothing, and BF16 masking [From Gradients to Capabilities], parent-checkpoint directional-agreement gating [Waypoint-OPD], representation-space extrapolation of RL-induced residuals with a teacher-centered trust region [RIDE], teacher-in-prompts recovery of zero-advantage questions with graduation-gated withdrawal [ZPPO], verified self-rollout supervision naming the style-drift forgetting channel [SelfSCRIBE], and low-probability-token recovery supervision for sparse-attention drift [SparseOPD]); and the 2026-12-29 evening set (the marginal-value study's SFT-vs-RL regime-routing half with systematic residuals starving within-group GRPO signal, own-interaction-state supervision as a foundation for subsequent RL [early experience], RL-shift log-ratio distillation with sequential shift composition [Direct-OPD], self-retiring teacher schedules [RetireOPD], logit-free chunk-level supervision with a peak-entropy scheduler contradicting fork/lock gating [OmniOPD], the rollout-scorer gap in agentic OPD scoring [R2S], critique-conditioned scoring showing KL/log-ratio signals neither localize nor correct errors, influence-calibrated supervision allocation against the trust-utility mismatch [ICSD], vanishing-signal plateaus of larger teachers with a same-parameterization recovery guarantee, the SDPO/OPSD generalization-and-gradient-alignment audit, in-group counterfactual-gated experience internalization [EDGE], negatively-steered self-teachers with token gating [NSD], and contrastive rewards from reliable worse teachers with the Steering-Success Rate criterion), and the 2026-12-30 overnight set (the feedback-conditioned family's first within-family scale sweep: critique-conditioned self-distillation harming the 8B tier and helping only at 32B, with an offline critique screen matching best-checkpoint gains across tiers); and the 2026-12-30 midday set (checkpoint-pool OPD mining with gap-keyed teacher scheduling, locality-filtered supervision, the never-pass both-zero exclusion, and the OPSD-negative control [Agentic-OPD]; error-frontier localization of hindsight-rule self-distillation advancing with the mastered prefix at Qwen3-1.7B/4B [FrontierSD]); and the 2026-12-30 evening set (frozen-teacher dual-branch privileged distillation inside pure RL — privilege reaching the student only through rewards and advantages, beyond-teacher advantage boosting against group-normalization compression, and per-turn thinking compression with success-outranks-brevity ordering [Robota-PD]; feedback-category specialist routing consolidated by multi-teacher delta distillation — per-teacher log-probability deltas against the shared pre-RL reference routed per task category [KMed-31B]; and the delta-signal primary behind it, independently published from Direct-OPD [OPD²]); and the 2026-12-31 overnight set (multi-view functional organization of skill memory with dynamic quality selection and the noisy/entangled self-generated-memory degradation diagnosis [MDSKILL]; privileged-information-to-self-teachable-rollout generation beating RL and OPSD on hard tasks [Pedagogical RL]; label-free majority-vote pseudo-rewards shrinking Pass@N beside deliberative self-verification recovering all-fast-fail prompts and Pass@N-expanding bounded-shaping consolidation [C2W]; and style contamination in teacher-scored OPD with inference-time teacher steering [SM-OPD]); and the 2026-12-31 midday set (GRPO+OPD composition's three-failure-cause diagnosis with sample-level OPD restricted to negative zero-variance prompts under teacher-confidence weighting and token-level entropy/divergence targeting [RSTG]; zero-variance-only distillation recovering 84.7% of the full gain under an explicit-answer-filtered abstract-skill teacher view with tilt-annealed, verified-rollout-gated acceptance [SKALD]; and teacher-guidance decomposition into an evidence-free reference plus signed evidence-induced corrections accepted only where aligned with the local GRPO update under Fisher movement cost [VERPO]); and the 2026-12-31 evening set (the specialize-then-unify paradigm's fourth industry deployment row: five SFT+RL domain experts consolidated by a joint RL+OPD loss with dynamic best-expert routing and log-probability-only supervision, multi-turn agentic evals held post-consolidation against the MOPD benchmark's degradation warning, and a producer-side capacity-constraint/cross-domain-interference degradation disclosure [KAT-Coder-V2]); and the 2027-01-01 overnight set (the routed cross-scale thinking-mode OPD truncation-contagion audit with its hesitation-surge mechanism and zero-teacher length-aware RL recovery [Overthinking Contagion Collapse]; the routed reliability-vs-coverage pass@64 decomposition of the amplifier debate with its plain-prompt and seed/GPU-noise protocol warnings [When RLVR Sharpens and SFT Expands]; the routed critic-task-transfer channel improving generation without answer-token gradients or reference answers [Self-Critic RL]; the OPD-as-RL-preparation study with its forward-KL-when-followed-by-RL objective law, student-rollout-state rule, and pre-RL-pass@k non-prediction [RL Starts before RL]; and the clipped-token suppression study showing reference solutions carrying no consistent advantage over neutral text under pointwise clipping [Clipped-Token Suppression]); and the 2027-01-01 midday set (the pre-registered matched-SFT-vs-RL null at Qwen3-1.7B with its seed-domination protocol, matched-supervision baseline bar, and GRPO-variant gradient-equivalence caution [Matched Supervision]; stage-evidence-routed privileged OPSD at Qwen3-4B — rule-based tool-call routing of stage-specific minimal evidence to a frozen teacher in repair order, beating both GRPO and full-patch OPSD, with the stage-order law [SWE-Ladder]; label-free token-level reliability weighting for multi-teacher OPD — calibrated reference-relative displacement as the allocation signal [TrustMOPD]); and the 2027-01-02 overnight set (the routed advantage-channel OPD form: the teacher–student probability residual as a bounded one-step reward, state-value-subtracted and within-response-centered so the verifier advantage keeps the response mean while the teacher only redistributes step credit, improving GRPO/REINFORCE++ in all 24 comparisons at Qwen3-1.7B/4B-Base with Pass@8 gains beside Avg@8, plus a verifier-advantage-updated teacher-LoRA variant [Residual Advantage]) | 2027-01-02 | 150 |
| [glm-qwen-recipes.md](glm-qwen-recipes.md) | Frontier training recipes (Qwen, GLM, Nemotron lineages): the reference model's environment-scaling mechanism, verifier triads, optimizer knobs (CISPO/IcePop origins, ENTR, DPPO, a no-trust-region arm), AutomationBench-scoring lineages (Kimi K3 / K3.1 Pro, DeepSeek-V4 / V4.1-Flash with its stock-post-training, all-gains-in-the-data-pipeline statement), small-scale calibration points, the fully-RL Qwen3.5 recipe family (DR-Tulu2, FrogNano, OpenFrogNano, Tmax with 2B-27B brackets, plus a no-SFT test-time-scaling recipe), a fully-RL Qwen3.8-27B robot-agent recipe with the first environment-diversity-at-fixed-compute ablation (PRIME), Nemotron-Labs Cascade-3 with its now-registered Cascade RL origins (Nemotron-Cascade / Cascade-2), a GLM-base serial-recipe reproduction (Rufus-Air), an open DeepSeek-V4-Flash-base post-training recipe with its stack open-sourced (INTELLECT-4), expert-vs-generalist recipe shapes, a coverage-anchored outcome-only AppWorld recipe (CANOPY), a fully open small-scale web-agent SFT+RL recipe (MolmoWeb2), the fully-RL family's first same-base cold-start failure (Datum), the reference model's flash tier as a published RL-training base (Hydra), the largest registered open-lab async RL campaign with a no-plateau compute claim and restraint-Pareto readout (Beam), a Base-initialized fully-RL 4B math recipe surpassing the official post-trained checkpoint on both Pass@1 and Pass@32 (FORGE), an Ant-Group capability-safety recipe on Qwen3.8-Flash-Next / Qwen4-35B-A3B backbones scoring 63.7 on AutomationBench v1.0.6 public tasks via counterfactual intent/evidence/permission controls (Agent-Venus), the DeepSeek lineage's RL-co-designed sandbox-infrastructure primary source (DSec), a fully open benchmaxxing study post-training Qwen3.8-27B on AutomationBench-targeted failure-driven tasks with its over-reasoning and tool-call-cost accounting (ZGCM-1.5-27B), and the IcePop lineage's trillion-scale family report with its binary-KL KPop optimizer and 500+ MCP environment corpus (Ling and Ring 2.6), and a ServiceNow-stack enterprise-agent recipe on Gemma-4-26B-A4B-it reading 38.83 strict pass on the AutomationBench public set behind a GRPO+IcePop RL-teacher stage, with harder-data timing and specialist-merge ablations and distillation-plus-merging consolidation (Apriel Agent Preview), and NVIDIA's no-SFT-stage 4B-class conversational-agent recipe post-trained from Gemma-4-E4B-it with its per-capability SFT trade, cyclic verbosity control, and a head-to-head against our base (Nemotron 3.5 Bolt E4B 4GB) | 2027-01-02 | 49 |
| [lora-peft-for-rl.md](lora-peft-for-rl.md) | LoRA rank capacity under policy-gradient RL, GRPO-baseline spectral concentration, module coverage, sequential-stage failure modes, merge limits; GatedDeltaNet/linear-attention hybrids under RLVR (incl. recurrent-state instability mechanisms, overwrite-before-query interference, latent recall capacity vs training incentives, SFT-vs-RL fine-tuning-type fragility, distillation-side on-policy-recovery evidence, LoRA-trainable selective memory, and serving-precision bf16 state-decay stalls); PEFT-method evaluations under RLVR, sparse-subset alternatives (weight-deletion masks, random-subset tuning) with retention evidence, effective-rank maximization, spectral preconditioning, rank×LR scaling, Fisher-geometry mode-release vs orthogonal-refinement split, a 1.5B-7B multi-family GRPO dynamics sweep with LoRA target-module/layer and group-size findings, and computation-reuse routing as a fourth PEFT geometry beating LoRA at matched budget; first controlled LoRA-r16 multi-turn partial-credit agent study (coverage-vs-targeting credit geometry) and tool-domain LoRA-vs-full evidence; and the #E084-adjacent averaging cluster (LoRA-RLVR rank-1 non-linear subspace evolution, steerable preference-weighted adapter mixtures, merge-vs-joint task-vector geometry with same-run ceiling calibration, low-rank log-policy combination across rewards) plus delivered-energy merging of RLVR experts (DESA); and the orthogonal-subspace axis (SFT-side anchors O-LoRA/Sculpting Subspaces/OSRM, subspace-constrained GRPO via hard orthogonal projections, GRPO gradient-orthogonality survival mechanics, offline-GRPO orthogonal-delta geometry); and delta-rule fact-survival half-life arithmetic with read-interference decay (the GDN cluster's carrier-mechanism pre-check), and recoverable-forgetting memory management on frozen GDN+GQA hybrids (the retention criterion for implicit constraints), and the read-channel factorial map separating state-encoded from behaviorally-read rules on Qwen3.5-4B/9B (encoding is not control); and the fresh-adapter training-form axis (the initAA initialization-noise account of asymmetric-LR brittleness with its n⁻²-rescaled A init, and the fresh-merged-vs-shared-LoRA representation-drift A/B with its own-input forgetting law) | 2027-01-02 | 52 |
| [prompt-optimization.md](prompt-optimization.md) | GEPA/DSPy-style prompt search, system-prompt design for tool agents, prompt search vs RL (incl. joint/interleaved and after-RL sequencing), the conditions under which optimized prompts transfer vs overfit, selection-statistics audits of reported gains (incl. objective-invariance collapse, generate-and-select mechanism-attribution controls, and rerun-noise decomposition of accepted reflective repairs), evaluation-budget spending under noise (incl. score-blind constant-share stopping for self-improvement loops), multi-objective accuracy-vs-cost search, failure-source input curation and critic-harm audits for reflective optimizers, and agent-loop flailing/termination mechanics incl. constraint externalization into deterministic runtime gates and compiled policy programs, held-out harness self-revision with model-dependent transfer (RSIBench), verifier-gate label-following in self-rewriting agents, step-controlled structural prompt evolution under slow, noisy, costly evaluation (StePO), and content-preserving prompt-component order search with modest margins over budget-matched random (OrderCover), multi-objective Pareto-frontier harness RSI claiming cross-benchmark generalization (NavRSI), scope-adaptive harness self-evolution with OOD transfer (SEAMS), and audited drift certificates bounding unmeasured-dimension change of accepted prompt edits, and registered search-vs-written-instruction non-inferiority nulls with constant-answer attribution controls, and test-time memory from self-generated practice with success-gated heuristic acceptance and cross-family heuristic transfer (DAEDALUS), adoption-governance bounds for self-generated agent updates (EGE), and memory-confabulation audits of reflective memory with programmatic failure-signal extraction (Honest Lying), item-level recovery/regression/churn transition accounting with churn-reducing item-level feedback (RFDPO), RL-trained prompt writers with cross-family capability transfer (RLPE), and adversarially-validated adoption with audit and rollback (SAGA), and editor-target separation with a compounding null and prompt-confound attribution in harness RSI (Waiting for Gödel), and dual-stream tactical/strategic routing of evolved guidelines with in-store conflict resolution and subsumption pruning (SCOPE), and implementation-agnostic behavioral rubrics as the harness-evolution interface with cross-environment transfer (RHE) | 2027-01-02 | 65 |
| [reasoning-models-and-rl.md](reasoning-models-and-rl.md) | Thinking-token budgets as learned behavior, truncation and budget-internalization effects (incl. budget-forcing nulls and placebo-controlled budget disclosure), overthinking dilemma, entropy-collapse interventions, thinking-mode reactivation, adaptive when-to-think RL (incl. cross-turn reasoning-persistence allocation in multi-turn agents, fully-RL per-step allocation in multi-hop retrieval loops, and effort-tier separation under one-stage RL with its unseen-agentic-task transfer boundary), multi-turn trace reliability, per-turn interleaved deliberation in tool loops, verifier-free stopping-time (answer-settling) effort matching, information-theoretic view of zero-variance groups, intra-round action-probe early stopping, paired outcome-guided per-action short/long reasoning allocation, post-answer thinking-token slack measurement (forced-answer settling probes; shortest-correct-sample pricing), and the frontier token-efficiency stack (Evo-CoT's sign-gated within-group length penalty, LLM-judged semantic redundancy penalty, shortest-correct-response selection) | 2027-01-02 | 37 |
| [reward-design.md](reward-design.md) | Partial-credit and verifiable reward design (incl. checklist-rubric tradeoffs), zero-variance group repairs, step-credit implementation mechanics (SCPO/DARS full texts: monotonic sibling credit, dependency-discounted predicate potentials, commitment anchoring against the inaction trap; bounded dependency-aware advantage rescaling, programmatic component rewards), dynamic-rubric advantage redistribution (DRACO), reward hacking of extensional and rubric-structured verifiers (incl. verifier-error screens, susceptibility/tipping-point theory, audit-based selective control, monitor-based intervention design with evasion/leakage trade-offs), restraint training under verifiable rewards (authorized twins), budget/turn penalty shapes, breadth-tied diversity rewards (incl. novelty-bonus repair), conditional penalty risk mechanics, the entropy-performance law, attribution discipline, spurious-reward clipping-bias entropy mechanism (2512.16912), verifier-gap phenotypes under an exact process oracle, token-level entropy-flow balancing, clipping-free trust regions, reward-hacking model organisms at 4B with the reward-side vs environment-side hardening split (TMin), gradient-geometry verifier-impact simulation, probe-design training-source rules, capped-projection failure-tail shaping (CAPS), process-level rubric rewards at Qwen3-4B, counterfactual-database execution rewards, all-fail abstention dead-zone diagnosis (AF-OPD), feasibility-class sign-channel separation with all-infeasible feasible-target augmentation (FAPO), saturation-aware per-criterion rubric reweighting (Focal Reward), negative-sample diversity-preserving advantage reweighting via positive-subspace projection residuals (ResRL), training-time runtime-shield reliance with per-blocked-call costs (Shield-in-the-Loop), uncentered brevity-bonus length shaping at the exact configuration (BB-GRPO), hack-verification-by-design environments (Hack-Verifiable Environments) | 2027-01-02 | 56 |
| [small-model-capacity.md](small-model-capacity.md) | What 3B-7B models can and cannot learn under RL: pass@k boundary debate (incl. q≈0 conversion existence proofs, budget-distribution erosion countermeasures), information vs exploration, observation-prediction auxiliary losses, prefix replay, harness-vs-weights split (incl. 0.8-4B capacity-substitute pricing), diversity-preserving objectives, temporal competence (incl. the temporal-arithmetic transfer failure, date-artifact tokenization fragmentation), RL plumbing failure modes, headroom-gated GRPO nulls, sparse-policy-selection token-level mechanism, same-base 4B tool-agent RLVR proof-of-concept datapoints, small-models-as-explorers pass@k diversity; same-recipe multi-scale RLVR sweeps (3B-32B causal reasoning, 4B-12B temporal grids) and temporal-reward nearest neighbors, and the two-axis post-trainability state space (full-solution support × primitive coverage; amplification/composition-limited/acquisition-limited regimes) | 2027-01-02 | 34 |
| [synthetic-data-and-environments.md](synthetic-data-and-environments.md) | Environment/task/trajectory scaling laws, harness/profile-diversity organization, world-complexity scaling, world-first scenario-grounded synthesis, fully-LLM-simulated environments (stateful-tool collapse, simulated-vs-rule-based verifier cross-checks) and stateful-DB rollout isolation, verifier soundness and verifier-generation gates (incl. state-change supervision, reference-free outcome rubrics, independent-reproduction gates, item-level scoring contracts, and training-time online environment repair), failure-driven and stepping-stone task authoring (incl. pre-completion audits and deterministic graded-difficulty re-instantiation, and training-value-aware environment evolution), online task rewriting and augmentation-vs-curation economics, hint-authoring as a generation task (turn placement, author conditioning, counterfactual gating, pool refresh), within- vs cross-environment generalization of agent RL (incl. cross-environment task synthesis), restraint gates, mirror-world precedents, surface-format binding and perturbation robustness, verifier-audit automation ceilings and compute-invested verifier grounding, role-exchange task derivation, same-assets frontier-keyed question composition (dataset-as-generative-process), strategy-evolved task synthesis with pool-diversity feedback and artifact-contrastive acceptance, fitness-guided evolutionary environment refinement with database statistical-realism fitness terms, generation/verification requirement separation with async measurement-threat audits, versioned evaluation-adapter decoupling for verifiable-task data systems, orphan-free graph-guided database environment construction with generator-solver asymmetry, verified-workspace-evolution analytics task synthesis with support-stripping backward construction and dual-evidence rubric validation, environment-as-syllabus guarded-operator task composition with outcome-combination coverage targeting and refine-not-filter verification | 2027-01-02 | 41 |
| [tool-use-training.md](tool-use-training.md) | Tool-call formats, parsers, and schema conditioning; grammar-constrained decoding vs abstention; schema naming/factoring bias incl. single-tool action abstraction; checklist vs multiplicative reward decomposition incl. learned tool-use reward models; user-interaction RL; zero-variance rollout-waste repairs (online filtering, dynamic sample queues, action-level execution-grounded credit, attempt-chain active sets, tool-aware trajectory curation incl. post-tool-call entropy-guided advantage reshaping); strategy-space exploration and controlled-failure recovery (retry/switch/abstain, failure-conditioned chains incl. on-policy execution-error fission) training; implicit-constraint carrier benchmarks incl. trained implicit-rule inference; data-training loops; explicit tool-diversity objectives and uncertainty-aligned decision rewards; difficulty-conditioned restraint shaping and the call-contingent-reward critique (incl. its data-centric alternative); the breadth-unrewarded gap; programmatic-vs-direct tool-calling training (environment-state difficulty scaling, learned context filtering); interface-binding consistency regularization and absence-convention schema semantics; state-contrastive decision training and trace-support-conditioned call penalties; silent-drift recovery (generated drift environments, drift-gated conditioning); argument-value vs schema failure attribution; history-carried encoding carryover and its normalization repair; reachability judgment and premature-completion commitment (local-progress mechanism, steerable completion direction); natural-error checkpoint recovery benchmarking (correcting-vs-recovering split); frozen evidence banks of probed tool responses (observation-side argument-constraint coverage); necessity-keyed stage-separated decision credit (trajectory-penalty call suppression); independent repair agents from counterfactual rollouts (consequence-grounded repair selection); sim-to-real perturbation robustness (documented-failure-grounded perturbation taxonomies, domain-randomized recovery RL with retry transfer); tool-result representation causality (derived-fact explicitness over syntax); hidden-rule version-space planning (risk-constrained value-of-information decisions); harness-report integrity for interrupted calls; relational-state shields (environment-enforced compliance); tail-aware risk-averse post-training (entropic-risk worst-rollout weighting for restraint under GRPO); entropy-in-advantage exploration (clipped CoT-entropy bonuses inside GRPO at the 4B scale class); stack-level governance-vs-execution parser divergence (pre-coercion reads, cross-runtime decodes) | 2027-01-02 | 68 |

Counting rule: "papers" is the number of full template entries per note (841 total;
the 2026-12-26 synthetic-data morning pass also reconciles a one-entry undercount the
2026-12-25 afternoon pass introduced into this note's row; the 2026-12-26 distillation
midday pass raises it from 543 with eight entries, the 2026-12-26 frontier-recipes
midday pass raises it from 551 with two entries, the 2026-12-26 architectures
midday pass raises it from 553 with two entries, and the 2026-12-26 tools
afternoon pass raises it from 555 with one entry, and the 2026-12-26
prompt-optimization afternoon pass raises it from 556 with one entry, the 2026-12-26
curriculum evening pass raises it from 557 with two entries, the 2026-12-26 RL evening
pass raises it from 559 with four entries, the 2026-12-26 distillation evening pass
raises it from 563 with four entries, and the 2026-12-26 methodology evening pass
raises it from 567 with two entries, and the 2026-12-26 evening landscape
pass raises it from 569 with one entry, the 2026-12-26 frontier-recipes
evening pass raises it from 570 with three entries, and the 2026-12-26 night
architectures pass raises it from 573 with four entries, and the 2026-12-26
night tools pass raises it from 577 with one entry, and the 2026-12-26 night
prompt-optimization pass raises it from 578 with two entries, and the 2026-12-27 overnight
curriculum pass raises it from 580 with one entry, and the 2026-12-27 overnight RL pass
raises it from 581 with four entries, and the 2026-12-27 overnight distillation pass
raises it from 585 with three entries, and the 2026-12-27 early-morning methodology
pass raises it from 588 with three entries, the 2026-12-27 landscape pass
raises it from 591 with one entry, the 2026-12-27 architectures pass
raises it from 592 with three entries, the 2026-12-27 curriculum morning
pass raises it from 595 with one entry, and the 2026-12-27 RL morning
pass raises it from 596 with one entry, and the 2026-12-27 distillation midday pass
raises it from 597 with seven entries, and the 2026-12-27 frontier-recipes
midday pass raises it from 604 with two entries, and the 2026-12-27
architectures midday pass raises it from 606 with four entries, the
2026-12-27 afternoon tools pass raises it from 610 with three entries, and
the 2026-12-27 afternoon prompt-optimization pass raises it from 613 with
one entry, and the 2026-12-27 evening curriculum pass raises it from 614 with one entry,
and the 2026-12-27 evening RL pass raises it from 615 with one entry, and the
2026-12-27 evening distillation pass raises it from 616 with four entries, and the
2026-12-27 evening methodology pass raises it from 620 with three entries, and
the 2026-12-27 evening architectures pass raises it from 623 with three
entries — the opening figure also corrects the stale 620 the methodology pass
left behind — and the 2026-12-27 night tools pass raises it from 626 with two
entries, and the 2026-12-27 night prompt-optimization pass raises it from
628 with three entries, the 2026-12-28 curriculum pass raises it from 631
with three entries, the 2026-12-28 overnight RL pass raises it from 634
with four entries, and the 2026-12-28 overnight distillation pass raises
it from 638 with two entries, and the 2026-12-28 overnight frontier-recipes
pass raises it from 640 with one entry, and the 2026-12-28 morning
architectures pass raises it from 641 with two entries, and the 2026-12-28
morning curriculum pass raises it from 643 with two entries, and the 2026-12-28
midday RL pass raises it from 645 with two entries, and the 2026-12-28 midday
distillation pass raises it from 647 with three entries, and the 2026-12-28
midday methodology pass raises it from 650 with two entries, and the
2026-12-28 midday architectures pass raises it from 652 with seven entries,
and the 2026-12-28 afternoon prompt-optimization pass raises it from
659 with two entries, and the 2026-12-28 evening curriculum pass raises it
from 661 with three entries, and the 2026-12-28 evening RL pass raises it from
664 with seven entries, and the 2026-12-28 evening distillation pass raises it
from 671 with nine entries, and the 2026-12-28 night prompt-optimization pass
raises it from 680 with one entry, and the 2026-12-29 overnight curriculum pass
raises it from 681 with three entries, and the 2026-12-29 synthetic-data pass
raises it from 684 with one entry, the 2026-12-29 overnight RL pass
raises it from 685 with eight entries, and the 2026-12-29 overnight distillation pass
raises it from 693 with eight entries, and the 2026-12-29 landscape pass raises it
from 701 with one entry, and the 2026-12-29 frontier-recipes pass raises it
from 702 with two entries — the opening figure also corrects the stale 693 the
overnight distillation pass left behind — and the 2026-12-29 early-morning
architectures pass raises it from 704 with one entry, and the 2026-12-29
tools pass raises it from 705 with three entries, the 2026-12-29
morning prompt-optimization pass raises it from 708 with three entries, and the
2026-12-29 midday RL pass raises it from 711 with three entries — the
Fidelity-Resolution Principle and ProCAP in agentic-rl-methods.md, FAPO in
reward-design.md — and the 2026-12-29 midday distillation pass raises it from
714 with ten entries, and the 2026-12-29 midday methodology pass raises it
from 724 with one entry, and the 2026-12-29 midday frontier-recipes pass
raises it from 725 with one entry — ZGCM-1.5-27B in glm-qwen-recipes.md —
and the 2026-12-29 midday architectures pass raises it from 726 with four
entries — SpillKV in lora-peft-for-rl.md, PAP-ACE and PORA in
reasoning-models-and-rl.md, and Primitives and Paths in
small-model-capacity.md, and the 2026-12-29 afternoon tools pass raises it
from 730 with two entries — SecondChance and When Local Progress Misleads in
tool-use-training.md, and the 2026-12-29 afternoon prompt-optimization pass
raises it from 732 with two entries — NavRSI and SEAMS in
prompt-optimization.md, and the 2026-12-29 evening RL pass raises it from 734
with one entry — FinBACE in agentic-rl-methods.md, and the 2026-12-29 evening
distillation pass raises it from 735 with thirteen entries — the marginal-value
regime-routing half and early experience as routed leads plus the eleven queued
finds (Direct-OPD, RetireOPD, OmniOPD, R2S, the critique-conditioned scorer,
ICSD, the vanishing-signals study, the SDPO/OPSD audit, EDGE, NSD, and the
contrastive worse-teachers paper) in distillation-and-warm-start.md), and the
2026-12-29 evening methodology pass raises it from 748 with two entries — MMNA
and the deployment-decision-reliability G-theory paper in
benchmarks-and-eval-methodology.md, and the 2026-12-29 evening landscape pass
raises it from 750 with two entries — QuantitativeFinance-Bench and the
PolicyClosureBench silent-policy-miss audit in
benchmarks-and-eval-methodology.md), and the 2026-12-29 evening
frontier-recipes pass raises it from 752 with one entry — Ling and Ring 2.6
in glm-qwen-recipes.md, and the 2026-12-29 evening architectures pass
raises it from 753 with two entries — Concise-9B and the Ling/Ring 2.6
token-efficiency stack in reasoning-models-and-rl.md, and the 2026-12-29
night tools pass raises it from 755 with three entries — Lightweight Tool
Probing, CORA, and ANPO in tool-use-training.md), and the 2026-12-30 RL pass
raises it from 758 with four entries — LPO, MCPO, and PREVENT in
agentic-rl-methods.md, and Focal Reward in reward-design.md, and the 2026-12-30
overnight distillation pass raises it from 762 with one entry — the
critique-scale study in distillation-and-warm-start.md, and the 2026-12-30
methodology pass raises it from 763 with one entry — the leaderboard
rank-induced-bias correction in benchmarks-and-eval-methodology.md, and
the 2026-12-30 landscape pass raises it from 764 with two entries —
TRAJECT-Bench and ExpertCrowd-SWE in benchmarks-and-eval-methodology.md,
and the 2026-12-30 tools pass raises it from 766 with one entry —
AgentRobustBench in tool-use-training.md, and the 2026-12-30
prompt-optimization pass raises it from 767 with one entry — the audited
drift-certificate study in prompt-optimization.md, and the 2026-12-30
curriculum morning pass raises it from 768 with four entries — Save Your
Saturated Data, RuACT, CASE, and VisualReasoningGym in
curriculum-and-staged-rl.md, and the 2026-12-30 midday RL pass raises it
from 772 with three entries — ReflectPO's tree-credit half, GAPO, and Cliff
in agentic-rl-methods.md, and the 2026-12-30 midday distillation pass raises
it from 775 with two entries — Agentic-OPD [2611.12799] and FrontierSD
[2611.40408] in distillation-and-warm-start.md, and the 2026-12-30 midday
methodology pass raises it from 777 with one entry — the
evaluator-disagreement study [2611.14581] in
benchmarks-and-eval-methodology.md — the opening figure also corrects the
stale 775 the midday distillation pass left behind — and the 2026-12-30
afternoon tools pass raises it from 778 with two entries — Human-Readable
Values [2612.46346] and VERSA [2612.45800] in tool-use-training.md, and
the 2026-12-30 afternoon prompt-optimization pass raises it from 780
with one entry — Written Instructions Versus Searched Prompts
[2610.05533] in prompt-optimization.md, and the 2026-12-30 curriculum
evening pass raises it from 781 with one entry — Climbing the Ladder
[2612.26885] in curriculum-and-staged-rl.md, and the 2026-12-30 evening RL
pass raises it from 782 with one entry — BRACE [2610.28785] in
agentic-rl-methods.md, and the 2026-12-30 evening distillation pass raises it
from 783 with three entries — Robota-PD [2612.46308], KMed-31B [2611.28719],
and OPD² [2607.15161] in distillation-and-warm-start.md, and the 2026-12-30
evening frontier-recipes pass raises it from 786 with one entry — Apriel
Agent Preview [2612.25636] in glm-qwen-recipes.md, and the 2026-12-30 night
prompt-optimization pass raises it from 787 with three entries — DAEDALUS
[2610.08048], Evidence-Governed Evolution [2611.16378], and Honest Lying
[2605.29463] in prompt-optimization.md, and the 2026-12-31 curriculum pass
raises it from 790 with two entries — Cog-DRIFT [2604.04767] and RCEA
[2611.09448] in curriculum-and-staged-rl.md, and the 2026-12-31 overnight RL
pass raises it from 792 with two entries — ResRL [2605.00380] and
Shield-in-the-Loop [2612.48328] in reward-design.md, and the 2026-12-31
overnight distillation pass raises it from 794 with four entries — MDSKILL
[2611.05313], Pedagogical RL [2612.47284], C2W [2612.48423], and SM-OPD
[2612.47903] in distillation-and-warm-start.md, and the 2026-12-31 landscape
pass raises it from 798 with one entry — CCTU [2603.15309] in
benchmarks-and-eval-methodology.md, and the 2026-12-31 morning tools pass
raises it from 799 with one entry — Tail-Aware Post-training
[2611.39004] in tool-use-training.md, and the 2026-12-31
prompt-optimization pass raises it from 800 with three entries — RFDPO
[2610.19084], RLPE [2610.19062], and SAGA [2612.47508] in
prompt-optimization.md, and the 2026-12-31 midday RL pass raises it from
803 with two entries — RL-ZVP [2509.21880] and the steering-vector
advantage-repair paper [2610.40998] in agentic-rl-methods.md,
and the 2026-12-31 midday distillation pass raises it from 805 with three
entries — RSTG [2608.00782], SKALD [2608.09826], and VERPO [2609.06100] in
distillation-and-warm-start.md, and the 2026-12-31 evening RL pass raises it
from 808 with two entries — CA-VAL [2612.23691] and CRISP [2612.03272] in
agentic-rl-methods.md, and the 2026-12-31 evening distillation pass raises
it from 810 with one entry — KAT-Coder-V2 [2603.27703] in
distillation-and-warm-start.md, and the 2026-12-31 evening frontier-recipes
pass raises it from 811 with one entry — Nemotron 3.5 Bolt E4B 4GB
[2611.20771] in glm-qwen-recipes.md, and the 2027-01-01 curriculum pass
raises it from 812 with two entries — the implicit-curriculum RLVR dynamics
theory [2602.14872] and the pretraining/RL interplay study [2512.07783] in
curriculum-and-staged-rl.md. The 2027-01-01 overnight RL pass raises it
from 814 with one entry — BB-GRPO [2612.50540] in reward-design.md. The
2027-01-01 overnight distillation pass raises it from 815 with five entries
— Overthinking Contagion Collapse [2612.49677], When RLVR Sharpens and SFT
Expands [2612.49359], Self-Critic RL [2612.49345], RL Starts before RL
[2609.28145], and the clipped-token suppression study [2612.50068] in
distillation-and-warm-start.md. The 2027-01-01 methodology pass raises it
from 820 with one entry — the change-testing error-rate study [2612.45641]
in benchmarks-and-eval-methodology.md — the opening figure also corrects
the stale 815 the overnight distillation pass left behind. The 2027-01-01
landscape pass raises it from 821 with two entries — Verifying the Verifiers
[2612.50941] and Benchmarks' Last Exam [2611.27622] in
benchmarks-and-eval-methodology.md. The 2027-01-01 early-morning
architectures pass raises it from 823 with one entry — the routed Encoding
Is Not Control [2612.50760] in lora-peft-for-rl.md. The 2027-01-01
morning tools pass raises it from 824 with one entry — Entropy-Guided
Policy Optimization [2508.05118] in tool-use-training.md.
The 2027-01-01 prompt-optimization pass raises it from 825 with one
entry — Waiting for Gödel [2612.06167] in prompt-optimization.md.
The 2027-01-01 midday RL pass raises it from 826 with two entries — MURPHY
[2511.07833] in agentic-rl-methods.md and Hack-Verifiable Environments
[2605.20744] in reward-design.md.
The 2027-01-01 midday distillation pass raises it from 828 with two entries —
Matched Supervision Is a Hard Bar [2612.43771] and SWE-Ladder [2610.33667] in
distillation-and-warm-start.md. The 2027-01-01 midday architectures pass
raises it from 830 with two entries — initAA [2610.32142] and the
representation-drift form A/B [2610.14921] in lora-peft-for-rl.md.
The 2027-01-01 afternoon tools pass raises it from 832 with one entry —
Two Parsers, One Tool Call [2612.50997] in tool-use-training.md.
The 2027-01-01 afternoon prompt-optimization pass raises it from 833 with
one entry — the dual-stream guideline-store SCOPE [2512.15374] in
prompt-optimization.md.
The 2027-01-01 evening RL pass raises it from 834 with two entries —
RTPO [2608.18682] and CBPO [2608.24300] in agentic-rl-methods.md.
The 2027-01-01 evening distillation pass raises it from 836 with one
entry — TrustMOPD [2609.23697] in distillation-and-warm-start.md.
The 2027-01-02 overnight curriculum pass raises it from 837 with one
entry — Freshness-Aware PER [2604.16918] in curriculum-and-staged-rl.md.
The 2027-01-02 overnight distillation pass raises it from 838 with one
entry — Residual Advantage [2610.11519] in distillation-and-warm-start.md.
The 2027-01-02 landscape pass raises it from 839 with one entry — DAYJOB
[2610.01306] in benchmarks-and-eval-methodology.md.
The 2027-01-02 prompt-optimization pass raises it from 840 with one
entry — RHE [2612.33053] in prompt-optimization.md.
Beyond those, [agentic-rl-methods.md](agentic-rl-methods.md) registers ~44 adjacent
papers one-line (seed + 2026-12-26 evening, 2026-12-27 morning, 2026-12-28
overnight, 2026-12-28 midday, 2026-12-28 evening, and the 2026-12-29 overnight
and midday passes, and the 2026-12-31 midday pass),
[synthetic-data-and-environments.md](synthetic-data-and-environments.md)
carries ~100 further papers as compact entries (seed + 2026-12-24 evening pass +
2026-12-25 overnight, morning, and afternoon passes + 2026-12-26 overnight,
morning, and evening passes + the 2026-12-27 overnight, morning, and evening
passes + the 2026-12-28 pass + the 2026-12-28 morning and evening passes + the 2026-12-29 pass + the 2026-12-29 morning pass + the 2026-12-30 overnight
pass + the 2026-12-30 morning pass + the 2026-12-30 evening pass + the
2026-12-31 pass + the 2026-12-31 morning pass + the 2026-12-31 evening pass +
the 2027-01-01 pass + the 2027-01-01 morning pass + the 2027-01-02 pass),
[prompt-optimization.md](prompt-optimization.md) carries 16 compact pointers (2 seed +
2 evening pass + 3 morning pass + 1 afternoon pass + 1 cross-registered
2026-12-26 + 1 afternoon 2026-12-29 pass + 1 afternoon 2026-12-30
pass + 1 night 2026-12-30 pass + 1 morning 2026-12-31 pass + 1 night
2026-12-31 pass + 1 night 2027-01-01 pass + 1 2027-01-02 pass), and [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)
registers 85 compact (2026-12-24 evening and landscape passes; 2026-12-25
morning, landscape, midday, and evening passes plus the midday and evening landscape re-checks; 2026-12-26 methodology and landscape passes, the 2026-12-26 evening methodology pass, the 2026-12-27 landscape pass, the 2026-12-27 midday landscape pass, the 2026-12-28 early-morning methodology pass, the 2026-12-28 landscape pass, the 2026-12-28 midday methodology pass, the 2026-12-28 evening landscape pass, the 2026-12-29 early-morning methodology pass, the 2026-12-29 landscape pass, the 2026-12-29 midday methodology pass, the 2026-12-29 midday landscape pass, the 2026-12-29 evening methodology pass,
the 2026-12-29 evening landscape pass, the 2026-12-30 methodology
pass, the 2026-12-30 landscape pass, the 2026-12-30 midday
methodology pass, the 2026-12-30 midday landscape pass, the
2026-12-30 evening methodology pass, and the 2026-12-30 evening
landscape pass, and the 2026-12-31 methodology and landscape passes, and the
2026-12-31 midday landscape pass, and the 2026-12-31 evening landscape
pass, and the 2027-01-01 methodology pass, and the 2027-01-01 landscape
pass, and the 2027-01-01 midday methodology pass, and the 2027-01-01
midday landscape pass, and the 2027-01-01 evening landscape pass, and
the 2027-01-02 methodology pass). Entries
counted above include non-arXiv sources where a note cites them as primary evidence:
industry blogs and tech reports in [reasoning-models-and-rl.md](reasoning-models-and-rl.md)
(21 arXiv papers + 9 reports) and [lora-peft-for-rl.md](lora-peft-for-rl.md)
(34 arXiv + 1 alphaXiv paper + 1 industry blog), and
release posts / repository documentation in
[glm-qwen-recipes.md](glm-qwen-recipes.md) (43 + 6; the 2026-12-31 evening
frontier-recipes pass also corrects the stale 41 the Apriel pass left
behind).

## Cross-cutting themes

- **RLVR mostly re-weights what the base model already samples; the 42/100 never-pass
  carrier tasks are the live test of that claim.** Four independent results converge —
  pass@k bounds, support shrinkage, spurious-reward gains on Qwen, base-prior
  amplification — with prolonged KL-controlled RL as the counter-line, and pass@k
  inversion adds the erosion mechanism (rare base-correct trajectories on boundary
  prompts vanish before finite rollout groups sample them). Task-side scaffold
  machinery for q≈0 pools is now published (stepping-stone authoring grounded in
  student progress, execution-certified hindsight relabeling, scaffold
  internalization) but unreplicated at 4B/LoRA/partial-credit scale. The cheapest
  decisive experiment, named independently by three notes, is a base-model pass@k probe
  on the never-pass pool — run it early. *Update (2026-12-24 evening pass,
  distillation note):* the debate now splits by task type — in agentic tool use with
  compositional sequential information gathering, RL genuinely enlarges the capability
  boundary and SFT regresses it under matched data (arXiv:2604.14877), while the
  crossover-statistics audit finds most published crossovers not real (certified at 1.5B,
  absent at 7B) yet in same-base controlled runs GRPO fell behind at k≈200 with SFT ahead
  throughout (arXiv:2609.22547) — so the probe needs the paired-inference protocol and
  should vary turn depth, not just k. *Update (2026-12-24 evening pass,
  frontier-recipes note):* the debate's two cleanest anchors now sit at opposite
  poles — Qwen3's Table 21 (17,920 GPU-hours of RL lift pass@1 but leave pass@64
  unchanged at 8B math/code; on-policy distillation expands pass@64 at ≈1/10 the
  cost) versus DR-Tulu2 (pure RL from the post-trained Qwen3.5-4B beats SFT-first
  same-base pipelines by ~14 points on deep-research benchmarks) — the boundary
  question is domain-dependent, which sharpens what our pass@k probe must decide.
  *Addendum (2026-12-25 frontier-recipes pass):* the agentic pole now numbers three
  same-base recipes — DR-Tulu2, FrogNano (arXiv:2609.07925), OpenFrogNano — all
  fully-RL from the post-trained Qwen3.5-4B over difficulty-calibrated synthetic
  tasks, all full-parameter or unstated; none uses LoRA, so the 4B LoRA question
  stays ours alone. FrogNano also reports RL raising pass@k over the base at 4B in
  coding — against Qwen3-8B's unchanged pass@64 — so the probe's domain split now
  has a published same-scale datapoint (glm-qwen-recipes.md).
  *Addendum (2026-12-25 midday frontier-recipes pass):* the SFT-degrades pole gained
  its second same-base datapoint and a mechanism hypothesis — SFT warm-starts drop
  post-trained Qwen3.5-9B by up to 10 TB-Lite points while helping Qwen 3, "likely
  due to its already strong performance" (Tmax full text, glm-qwen-recipes.md) — and
  the fully-RL Qwen3.5 family now brackets 2B-27B (plus a cross-registered 0.8B
  search agent), with relative RL gains largest at the small end and smallest at
  27B.
  *Addendum (2026-12-25 evening frontier-recipes pass):* the family grew to five
  same-base recipes (a no-SFT math/test-time-scaling member, arXiv:2612.32382)
  and crossed generations — PRIME trains Qwen3.8-27B with RL alone and lifts
  zero-shot success 1.8-5.6× over the base on four held-out benchmarks while
  general capabilities stay put (every delta within 2.3 points, 95% CI
  containing zero; arXiv:2612.33800, glm-qwen-recipes.md).
  *Update (2026-12-24 evening architectures pass):* two mechanism-level additions —
  thinking leakage (arXiv:2610.14270, reasoning-models-and-rl.md) shows NO-THINK GRPO
  gains on Qwen3-1.7B/4B/8B largely *reactivate* THINK-mode abilities
  (activation-subspace swaps move the gain), a concrete amplifier-side mechanism; and
  βBPO (arXiv:2612.38168, small-model-capacity.md) shows the pass@k-eroding
  over-sharpening is a controllable objective property (Pass@1024 gains at Qwen3-4B).
  *Update (2026-12-25 overnight distillation pass):* the debate now has a local
  measurement — the cycle-4 residue probe (#E079) ran pass@34 on the trained policy and
  split the never-pass residue into optimization-bound (inside the policy's support;
  re-weighting suffices — payroll_variance 33/34, contract_billing 22/34) vs
  information-bound (0-3/34; nothing for GRPO to select) — PASS@(k,T)'s
  capability-vs-efficiency decomposition applied to our own residue, with the turn-depth
  (T-axis) sweep as the unmeasured discriminator; PASS@(k,T)'s full text firmed its
  SFT-regression claim at 7B/LoRA-16 (matched-data imitation regresses the compositional
  boundary 9:1), and NuRL (arXiv:2509.25666) shows self-generated hints raise pass@1024
  where GRPO leaves it unchanged — the published form of the #E081 hint arm behind the
  pending ruling. Two amplifier-side additions: pass@k is a diagnostic, never an objective
  (arXiv:2511.16231), and Stage-1 warm-starts control the entropy regime but not the RL
  endpoint (arXiv:2606.09059 — the closest published analog of the exp048 erasure null).
  *Update (2026-12-25 morning architectures pass):* the boundary debate also gained its
  two cleanest q≈0 conversion proofs — ProRL's paper body (1.5B full-parameter: tasks
  the base never solves at any sampling reach "100% pass rates," gains anti-correlate
  with base pass@128) and Ariadne (arXiv:2511.00710: pure RLVR solves maze tasks at 0%
  base accuracy "despite increasing pass@k sampling budgets," with zero-shot transfer;
  small-model-capacity.md) — while CacheRL (arXiv:2606.14179) supplies the same-scale
  caution: at Qwen3-4B multi-step tool calling, "reinforcement learning improves
  training stability but yields limited gains beyond strong supervised fine-tuning."
  And the LoRA arm of the debate now has its first systematic study: 12+ PEFT methods
  under RLVR (arXiv:2512.23165, lora-peft-for-rl.md) find a consistent ~2-point
  LoRA-vs-full gap at 1.5B-7B math with extreme low rank "severely bottleneck[ing]
  reasoning capacity" — so low-rank *deltas* (RELEX) and low-rank *search constraints*
  are different dials, and "is r16 capacity-bound?" splits into a storage question
  (still no) and an optimization question (now measurable via DoRA-class variants,
  effective-rank training, spectral preconditioning, and rank×LR scaling rules — all
  with RL evidence, none yet on multi-turn partial-credit agents).
  *Update (2026-12-25 midday RL pass):* the gate mechanics are now theorem-grade —
  until a rollout group is mixed, a group-relative run is distribution-identical to
  having no verifier at all (arXiv:2612.11691), rare in-support answers need ~1/p
  visits to move, and true zero-variance degeneracy always exceeds the binomial
  estimate (arXiv:2605.07689) — so never-pass tasks without mixed groups are
  *untouched*, not merely unlearned, unless variance is manufactured (pc shaping,
  conditioning, stepping stones).
  *Update (2026-12-25 midday distillation pass):* the constraint's price and its legal
  counter-move are both now published at our scale — HI-OPD (arXiv:2612.37194) beats RL
  baselines at Qwen3-4B on agentic benchmarks using hindsight-credentialed teacher
  supervision (the 4B student surpasses its 30B teacher), while SELF (arXiv:2610.11384)
  shows the constraint-legal pole winning instead: feedback-modeled hindsight
  self-distillation beats GRPO on τ-bench at Qwen3-8B — and the exp048 erasure null gained
  mechanism support, with RL updates concentrating in a 5-30% parameter subspace stable
  across seeds and algorithms while subnetwork-only fine-tunes converge to "nearly
  identical" models (arXiv:2505.11711), making identical re-convergence the predicted
  behavior of RL's update geometry rather than an anomaly.
  *Update (2026-12-25 evening distillation pass):* 4B multi-turn tool-agent RL gains now
  have a published replication caution — an RL-vs-SFT tool-benefit gap of +11.0 AP@0.3
  (principal run) shrank to +0.9/+3.2 in two replicate runs, with averaged dependence on
  returned tool outputs "indistinguishable from zero" (arXiv:2612.19153), so any
  single-run RL-vs-baseline reading at our scale class inherits the paired-blocks
  discipline; the erasure mechanism gained its dynamics-level account (RLVR evolves along
  a stable low-dimensional linear drift, noisy signals acting as a low-pass filter,
  arXiv:2601.04537, lora-peft-for-rl.md); and teacher-token targets gained a quantified
  unreliability mechanism at high-student-entropy prefixes (correcting ~0.004% of tokens
  buys +4.66 macro Pass@8 at Qwen3-4B, arXiv:2612.21617) — further taxing the hybrid pole
  beside EpiC's contrast law.
  *Update (2026-12-25 midday architectures pass):* the SFT-vs-RL hinge gained its
  first same-family scale sweep — on six Qwen3 models (0.6B-32B) in tool calling,
  SFT-LoRA is strongest in-distribution (best in 15/18 settings) while GRPO's
  cross-dataset edge averages under one point (arXiv:2609.17848,
  lora-peft-for-rl.md), and in a scene-disjoint VLM control GRPO finishes 3.89
  points behind SFT at three fixed seeds (arXiv:2610.03792, small-model-capacity.md)
  — both consistent with the Tmax read that the hinge is base strength, and both
  bounding the fully-RL constraint's in-distribution price rather than refuting its
  transfer case.
  *Update (2026-12-25 afternoon curriculum pass):* the hint ruling landed — the hint
  arm is granted (short stronger-model hints in training prompts for probe-confirmed
  q≈0 families; eval prompts verbatim; no-hint twins; no teacher-token targets) — and
  its published shapes are now ingested (curriculum-and-staged-rl.md): PSP
  (arXiv:2609.29051) keeps privileged information in the sampler and out of the loss,
  gated on measured rollout failure (AppWorld 13.2→21.8 at Qwen3-4B, seed full-text);
  AutoScaffold (arXiv:2611.14515) shows revised scaffolds beat frozen ones and strips
  them at eval; SAGE (arXiv:2602.03143) finds diverse self-hints act as an adaptive
  curriculum that tracks learner bottlenecks better than fixed external-model hints
  (+1.3 Qwen3-4B-Instruct, deployed no-hint); and withdrawal schedules are published
  (CGS arXiv:2612.30147; SKILL0 arXiv:2604.02268; GATS arXiv:2609.37898). None at
  4B/LoRA/partial-credit multi-turn — #E081 stays first-of-kind with published
  instrumentation (hint reliance arXiv:2604.00698, Affinity arXiv:2510.09388,
  on-policy per-item lift).
  *Update (2026-12-25 afternoon synthetic-data pass):* the hint machinery gained
  its multi-turn placement dimension and an authoring-time quality gate —
  PATH-GRPO (arXiv:2612.32529, ICLR 2027) writes a teacher insight at a
  teacher-chosen restart turn on all-fail groups, strips it before the update,
  and beats prompt-placed hints at 4B/9B (AppWorld Test-Challenge +13.2/+9.2),
  with reference-solution conditioning of the hint author helping; HintTrees
  (arXiv:2612.21469) gates hints by counterfactual lift over an unguided
  continuation from the same state; EvoHint (arXiv:2612.15347) refreshes the
  hint pool from outcome feedback with an effective-hint memory; and Search-RSI
  (arXiv:2611.27780) routes beyond-frontier candidates to hint-guided demos.
  Still none at 4B/LoRA/partial-credit — #E081 stays first-of-kind, now with a
  placement ablation to replicate inside the granted arm
  (synthetic-data-and-environments.md).
  *Addendum (2026-12-26 overnight RL pass):* the spurious-reward pole now has its
  mechanism paper — clipping bias under misaligned rewards reduces policy entropy
  into "more confident and deterministic outputs," while entropy minimization alone
  is "insufficient for improvement" (arXiv:2512.16912, ICLR 2026, reward-design.md) —
  so the registered random-reward control gains a falsifiable signature: control
  gains should arrive with entropy reduction, and the readout pairs accuracy with
  the entropy trajectory.
  *Addendum (2026-12-26 midday distillation pass):* the self-distillation side of the
  debate gained its amplification mechanism — OPSD's GRPO-competitive gains re-read as
  practice-driven automatisation that collapses thinking "most where the model reasoned
  longest before training," strongest when the privileged context is "a model-generated
  rollout for the task, most strongly the model's own" (arXiv:2612.17319,
  distillation-and-warm-start.md) — while the q≈0 band gained its first pattern-matched
  self-teacher datapoint (Jupiter: pattern-matched teacher traces beat GRPO on problems
  the model cannot solve in 64 attempts, arXiv:2612.35406, distillation-and-warm-start.md).
  *Addendum (2026-12-26 evening distillation pass):* the debate's middle-path alternative
  met its first common-basis audit — ten self-distillation methods vs GRPO (132 runs,
  12,124.4 H800 GPU-hours, eight rollout seeds) find "no method consistently outperforming"
  GRPO, with strong finals masking unstable training (arXiv:2610.19789,
  distillation-and-warm-start.md) — and the warm-start side gained the erasure null's
  mechanism: post-RL accuracy uncorrelated with SFT accuracy (r ≈ 0) across 361 corruption
  configurations, with minimal form-only traces beating gold-SFT as RL init
  (arXiv:2611.26756, distillation-and-warm-start.md), i.e. RL discards warm-start content
  and keeps only form.
  *Addendum (2026-12-27 midday distillation pass):* the middle path gained its
  experience-selection criterion — test-time improvement does not predict distillation
  gain, gradient alignment does (E2L, arXiv:2611.32390) — a trajectory-memory form with
  self-exemplar retrieval stripped at eval (VIVID, arXiv:2612.38171), and a correction to
  its cornerstone: SDPO-style feedback score shifts carry a message-independent confound
  cancelled only by contrastive baselines (CoSD, arXiv:2612.35151, correcting 2601.20802).
  The banned pole gained content-shape evidence — critique targets beat action targets as
  supervision and as RL warm starts in multi-turn agents (CAFT, arXiv:2610.19367), and
  reconstructed local-supervision units beat complete-trajectory SFT at 27B-35B (FINALE,
  arXiv:2612.36579) — plus state-anchor-aligned teacher guidance (GAPD, arXiv:2605.29584)
   and a stochasticity-vs-missing-knowledge t-test as an instrument shape for the
   residue-probe classes (APEX, arXiv:2612.19853). None at 4B/LoRA/partial-credit.
   *Addendum (2026-12-27 evening distillation pass):* the middle path's own dense signal now
   has a published internal amplification mechanism — feedback-conditioned self-distillation
   saturates as supervision mass drifts onto teacher-policy-agreement positions that a
   forced-continuation probe shows cannot change verified outcomes, and mean-normalized
   allocation restores the gains (SAFER, arXiv:2612.23791) — while the all-fail band gained
   its black-box conversion form: diagnosis-only teacher guidance with placebo-calibrated
   frozen-self supervision raising Qwen3-4B pass@4 2→13/41 where SFT collapses (MinCPSD,
   arXiv:2612.17933), and OPD's learning signal is priced at >90% of the net projection in
   the top-5% gradient-norm tokens with 1% selection at parity (arXiv:2612.40441).
   *Addendum (2026-12-28 overnight distillation pass):* the amplification-vs-erosion
   trade is now proven for the distillation pole itself — an exact KL proximal update can
   improve Pass@1 while lowering Pass@k because "teacher preferences can suppress correct
   responses on harder prompts" (arXiv:2612.33415, distillation-and-warm-start.md) — so
   a hard-band pass@k readout joins the pre-registration stack for any dense-supervision
   arm, self-teacher family included.
   *Addendum (2026-12-28 midday distillation pass):* the debate's measurement layer
   gained a published blind spot — a self-written skill flips 14 points of WebShop success
   while changing under a quarter of sampled-token probabilities, with the advantage riding
   in linear-probe-traceable hidden states (PR-OPD, arXiv:2609.36642), so token-probability
   diagnostics (residue-probe cells, step-credit readouts) can miss representational gains;
   and the warm-start erasure question split by regime — an analytical
   pretraining→SFT→RL model finds SFT initialization shortens the sparse-reward RL plateau
   and longer noisy-label SFT warm starts improve the asymptotic RL endpoint
   (arXiv:2611.13276), the erasure bracket's first pro-persistence datapoint (both in
   distillation-and-warm-start.md).
   *Addendum (2026-12-28 overnight frontier-recipes pass):* the boundary debate
   gains its strongest same-family 4B datapoint — FORGE
   (arXiv:2612.27975, glm-qwen-recipes.md) initializes from the raw
   Qwen3.5-4B-Base and in 500 RL-only steps surpasses the official
   post-trained Qwen3.5-4B by +5.05 Pass@1 and +12.18 Pass@32 across seven
   math benchmarks — pure RL beating a lineage post-training product on the
   coverage axis where Qwen3's Table 21 found RL inert (pass@64 unchanged).
   The load-bearing mechanism is reference-free self-authored subgoals on
   all-incorrect groups (constraint-legal zero-variance repair: no teacher,
   no reference, no answer exposure), and its mode-crowding theory shows
   DAPO-style easier-group backfill can strictly reduce hard-problem pass
   rates — a direct caution for dynamic-sampling slot-filling on the
   never-pass pool.
   *Addendum (2026-12-29 midday distillation pass):* the plateau where prolonged
   RL gains die now has its mechanism named and a constraint-legal counter —
   gradient interference across problems makes RL "forget some solutions as it
   learns others" until "forgetting offsets the gains from learning new
   solutions," and own-predecessor OPD rounds (re-init from base, inherit by
   distillation, resume GRPO) break the plateau across rounds
   (arXiv:2612.45062, distillation-and-warm-start.md) — the
   acquisition/forgetting accounting our exp090 late-stage collapse
   instantiates, and a legal alternative to "more rollouts/steps stop paying"
   on the never-pass frontier.
   *Addendum (2027-01-01 overnight distillation pass):* the debate gained
   its cleanest small-scale reliability/coverage decomposition
   (arXiv:2612.49359, distillation-and-warm-start.md): on
   Qwen2.5-Math-1.5B under a plain prompt, RL raises reliability 0.7-3.1pp
   while pass@64 coverage stays within 0.6pp of the base's 93.2% (gains
   concentrated on base-sometimes-solved problems) — the amplification
   account measured — while on Qwen3-1.7B-Base GRPO raises coverage +2.2pp
   in two separate runs, so the boundary is family-conditional exactly
   where our base-model pass@k probe must decide it; SFT expands coverage
   only with long worked solutions (+2.4/+4.8) and cuts reliability with
   short answer-key solutions (−14.9), pricing the banned pole on the
   coverage axis; and the chat-prompt confound (base 61.5% → 34.8% under
   the training prompt, making RL gains look 25-28 points large) plus
   seed/GPU noise ≈ algorithm deltas give the probe its protocol: plain
   shared prompt, coverage beside reliability, repeated runs.
   Carried by
  [distillation-and-warm-start.md](distillation-and-warm-start.md),
  [small-model-capacity.md](small-model-capacity.md),
  [agentic-rl-methods.md](agentic-rl-methods.md),
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md),
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md),
  [reward-design.md](reward-design.md), and
  [glm-qwen-recipes.md](glm-qwen-recipes.md).
- **Staged RL re-allocates capability unless retention is made an explicit optimization target.**
  Three published mechanisms now name the stage-7 zero-sum: correct-set turnover (solved problems
  quietly become unsolvable; the cost of restoring a regressed prompt grows with review delay),
  primacy bias (prolonged hard-problem training expands capability *and* forgets easy-problem
  performance), and entrance narrowing (breadth is lost at the first action while alternative
  solutions stay executable). The repair menu is published and constraint-legal: mastered-prompt
  review at zero rollout cost, previous-prompt replay with current-policy regeneration (the only
  method matching joint multitask training), in-pool adaptive compute reallocation,
  correctness-conditioned / prior-task KL retention terms, anchor samples, and checkpoint
  interpolation. No repair is validated in a multi-turn partial-credit agent, and none measures
  distinct-reads breadth — the R3 gate stays locally novel. *Update (2026-12-25 midnight curriculum
  pass; arXiv:2606.03087, 2611.04061, 2608.29188, 2609.13443, 2508.13755, 2608.18574, 2607.04364,
  2608.01743, 2607.10481.)* *Update (2026-12-25 overnight RL pass):* the reward-side complement
  now exists — breadth-tied process rewards (DIVER arXiv:2509.26209; DPEPO arXiv:2604.24320; PSE
  arXiv:2610.25957) and new-progress-only step credit (SCPO arXiv:2606.25852) can pay for distinct
  useful reads inside failing rollouts — but no paper ties them to retention across stage
  transitions or measures reads-style breadth in a conversion stage; step-level retention credit
  stays unpublished (reward-design.md). *Update (2026-12-25 morning curriculum pass):* the
  retention *measurement* layer now exists — sample-wise forgetting/backward-transfer
  transition counting across post-training stages (arXiv:2510.17776), capability-level
  forgetting frameworks that track robustness and default-behavior drift (arXiv:2603.06610),
  and a reasoning-vs-memorization direction for useful-vs-spurious diversity
  (arXiv:2606.10346) — none measures distinct-useful-reads breadth in a multi-turn agent, so
  the R3 gate stays locally novel but with published instrument templates; re-banding cadence
  also gained its first difficulty-conditioned staleness pricing (hard-band staleness ~10×
  costlier than easy-band at matched lag, arXiv:2612.00091). *Update (2026-12-25 midday RL
  pass):* breadth-retention measurement is arriving from three directions — equal-correctness
  checkpoints separable by retained mechanism diversity (RE-pass@k/RD-pass@k,
  arXiv:2610.07405), RL intrinsically suppressing exploratory reasoning primitives across
  SFT→RL stages with a reference-perplexity novelty bonus restoring them (arXiv:2605.29190,
  reward-design.md), and distinct-prefix-endpoint breadth monitored during curriculum
  expansion (arXiv:2611.24697, agentic-rl-methods.md) — none measures multi-turn reads
  retained across stage transitions, so the R3 gate stays locally novel with published
  instruments to adapt. *Update (2026-12-25 afternoon curriculum pass):* multi-stage
  agent post-training now has its first mechanistic study — ACLArena
  (arXiv:2609.23989) explains forgetting and generalization across sequential
  capability stages at model and token level and proposes offline replay plus routed
  LoRA experts specialized via RL as the integration recipe — capability-recovery
  instruments and a stage-fork design, still no breadth-retention metric (R3 stays
  locally novel). *Update (2026-12-25 evening RL pass):* the step-credit half of the
  reward-side menu is now implementation-grade — SCPO/DARS full texts give the mechanics,
  the commitment-term anchor against the inaction trap (their unanchored prefix-credit
  ablation collapses to 0% answer-commitment), and the failure modes to pre-register
  (loop answer in [reward-design.md](reward-design.md); HCAPO/HGPO/FOLIA/FocalRL/
  CreditBench cluster in [agentic-rl-methods.md](agentic-rl-methods.md); RLPgR's bounded
  sign-preserving rescaling is the estimator-side form that preserves the ordering
  invariant). Rule-based marking, LoRA, a pc outcome anchor, and step-credit × retention
  stay unpublished — the stage-9 flank is first-of-kind on the composition. Carried by
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md),
  [reward-design.md](reward-design.md),
  [agentic-rl-methods.md](agentic-rl-methods.md), and
  [distillation-and-warm-start.md](distillation-and-warm-start.md); couples to the entropy-decay
  theme.
- **Zero-GRPO-variance groups have off-the-shelf, constraint-legal repairs.** Dynamic
  sampling, advantage debiasing, trajectory filtering, tie-free graded reward
  components, ~50%-pass-rate banding, prefix replay, rollout-free virtual-sample
  injection (AVSPO), split-probability probe priors (Aperture), certified
  hindsight relabeling of zero-gradient groups (RESCUE), and posterior curriculum
  banding that avoids the resampling bill (RIDGE — with the group-std identity
  unifying divide/drop/filter as operations on one dial, and RLVP's variance rule
  judging any reward-side addition) all attack the
  deterministic-single-check failure mode without touching the constraint.
  *Update (2026-12-24 evening tools pass):* tool-calling RL is the quantified
  extreme — ~80% of prompts are zero-variance with a drifting informative set,
  so filtering must be online, not one-shot — and the named repairs are
  k-epoch pre-rollout filtering, variance-aware down-sampling (caveat: hurt in
  single-turn tool calling), and Tool-R1's pass-rate-banded dynamic sample
  queue (training time 41.5h→22.3h; unfiltered vanilla GRPO degraded the model
  below its zero-shot baseline) (arXiv:2606.00135, arXiv:2509.12867,
  tool-use-training.md). *Update (2026-12-24 evening prompt pass):* prompt-population
  rollout groups are a new, doubly-purposeful repair — FST and E-SPL sample K system
  prompts per problem and mix prompt-induced with sampling-induced variation inside
  one GRPO group, so every group carries conditioning variance even when the reward
  is deterministic (arXiv:2605.12484, arXiv:2602.14697, prompt-optimization.md).
  *Update (2026-12-25 overnight RL pass):* the frontier is now priced — pre-generation
  predictive selection (TSC, arXiv:2611.39369) reaches DAPO's accuracy at ~half its
  rollouts with one-shot filtering recovering only half to two thirds of the gain, the
  filter *metric* is safety-critical under shaped rewards (binary-outcome filtering holds
  where shaped-score filtering collapses, at 1.5B LoRA; arXiv:2609.13866), Prism-GRPO
  (arXiv:2608.17423) proves quality-spectrum splitting never raises the discard rate,
  and RC-GRPO (arXiv:2602.03025) manufactures within-group diversity via conditioning
  instead of resampling. *Update (2026-12-25 midday RL pass):* the gate now has its
  theory — true degeneracy always exceeds the i.i.d. Bernoulli prediction (Jensen's
  inequality; 0.69 degeneracy at group size four logged, arXiv:2605.07689), and
  unmixed groups are provably untouched (distribution-equivalence to no verifier,
  arXiv:2612.11691); the Sign advantage A=2r−1 repairs starvation under binary
  semantics (73.8% vs 28.4% on GSM8K) but would promote pc spread among failures to
  full advantages under composite rewards — the estimator-side confirmation of the
  filter-metric rule. *Update (2026-12-25 midday architectures pass):* partial credit
  now has a controlled quantification under our exact configuration class — LoRA-r16
  GRPO on τ²-style multi-turn agents: dense rewards raise the informative-group share
  from 0.50-0.75 (mean 0.65) under binary outcomes to 0.75-1.00 (mean 0.90), and
  binary rewards are net-harmful (the base degrades on 4/5 seeds) while uniform
  spreading beats every concentrated per-turn variant, with ternary resolution
  retaining 96% of the gain (arXiv:2609.02417, lora-peft-for-rl.md); its
  matched-concentration shuffled control is now the guard any per-turn credit claim
  must clear. *Update (2026-12-25 afternoon curriculum pass):* hint-conditioning joins
  the repair menu — SAGE (arXiv:2602.03143) samples a compact self-hint per prompt and
  trains under the unchanged terminal reward, so hints "only increase within-group
  outcome diversity under finite sampling", then deploys the no-hint policy at test
  (+1.3 Qwen3-4B-Instruct) — a zero-extra-rollout variance source for all-fail
  groups, untested under partial-credit rewards.
  *Update (2026-12-26 afternoon tools pass, tools note):* the filter metric now
  has a tool-aware variant — TAO-RL (arXiv:2606.03762) discards failing rollouts
  with zero successful tool calls before zero-advantage query filtering (failures
  that received valid tool feedback are the retained contrast set), and reshapes
  where learning happens by amplifying advantage on high-entropy tokens after
  successful calls; both constraint-legal, unpriced at 4B/LoRA/partial-credit.
  Carried by
  [agentic-rl-methods.md](agentic-rl-methods.md),
  [reward-design.md](reward-design.md),
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md),
  [small-model-capacity.md](small-model-capacity.md),
  [tool-use-training.md](tool-use-training.md),
  [prompt-optimization.md](prompt-optimization.md), and
  [lora-peft-for-rl.md](lora-peft-for-rl.md).
- **Entropy decay and search-breadth collapse are one problem with a cheap, stackable
  control surface — but validate before intervening.** Clip-Higher,
  positive-advantage reweighting, and forking-token masking are config-level;
  validity-aware entropy says part of the 0.46 → 0.31 decay may be healthy denoising;
  GRPO's own baseline concentrates the adapter spectrum.
  *Update (2026-12-24 evening architectures pass):* the intervention decision set is now
  published — a four-factor theory of token-level entropy change (arXiv:2510.10150),
  its multi-turn-tool-use-aware operationalization with target-entropy gating (STARE,
  arXiv:2606.19236), and the counter-intuitive entropy-spike collapse signature
  (arXiv:2611.36306). The validity-aware diagnosis before paying for a fix remains the
  open local step. *Update (2026-12-25 morning tools pass, tools note):* the breadth
  side now has a policy-structure arm — SGE (arXiv:2603.02045) explores in strategy
  space (concise natural-language strategy sampled first at mixed temperatures,
  actions conditioned on it, reflection on prior outcomes), consistently beating
  exploration-focused RL baselines across tool-calling among other environments and
  solving tasks "too difficult for the base model"; it joins the reward-side menu
  (DIVER/DPEPO/PSE) as a constraint-legal #E080 candidate. Counterpoint: in
  repository navigation, depth of execution-aware exploration beat breadth of tool
  diversity (RepoNavigator, arXiv:2512.20957) — breadth's value is domain-dependent,
  so the local validity-aware diagnosis still gates any intervention.
  *Update (2026-12-25 afternoon tools pass, tools note):* breadth now has
  explicit-objective neighbors and a mechanism link — SPaRK (arXiv:2507.11371)
  trains a dual answer-quality + tool-diversity reward (offline PPO, 8B,
  GPT-4o-judged, rarity-first exploitation → higher tool-selection entropy),
  Diversity Over Frequency (arXiv:2606.00096) documents training-time
  tool-use collapse in VLM agents and shows incentivizing usage frequency
  yields "only marginal gains" while entropy regularization on rollout
  diversity carries the performance, and TRUST (arXiv:2606.06976) ties
  decision-oriented RL to "weaker exploration signals" via weakened
  uncertainty separation — none at 4B/LoRA/partial-credit, so the
  validity-aware diagnosis still gates, now with a published
  frequency-vs-diversity warning for #E080's design.
  *Update (2026-12-25 night tools pass, tools note):* the call-contingent class
  as a whole now has a published data-centric alternative — AOVO
  (arXiv:2611.28558) drops tool-specific rewards for counterfactual attribution
  probes (which failures are observation-sensitive) plus policy-adaptive data
  reallocation under an outcome-only reward (visual-tool domain, abstract
  unnumbered), and EAPO (arXiv:2606.02132) contributes the conditioning rule —
  penalize redundant calls mainly on easier queries so "useful tool-assisted
  exploration" survives on hard ones — a third constraint-legal lever class and
  a design constraint for #E080/#E077; still nothing at 4B/LoRA/partial-credit.
  Carried by
  [agentic-rl-methods.md](agentic-rl-methods.md),
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md),
  [reward-design.md](reward-design.md),
  [lora-peft-for-rl.md](lora-peft-for-rl.md),
  [small-model-capacity.md](small-model-capacity.md), and
  [tool-use-training.md](tool-use-training.md).
- **Restraint-vs-completion is a credit and interference problem, not a posture
  problem.** Group normalization silently rewrites designed act/abstain penalties;
  published fixes score the decision rather than the posture — paired blocked/authorized
  environments, separate prohibition gates, per-behavior adapter splits — and
  decoder-side grammar restrictions are a stealth restraint killer: they repair
  format while deleting abstention (2608.13959). Direct 4B evidence now exists
  (2026-12-24 evening pass, reward-design note): a binary history-level violation
  penalty on paired authorization twins kept expanded-authority use (45/48 vs 48/48
  task-only) while cutting restricted-context violations 36/48 → 4/48 (2611.12865),
  and a sufficient-authority-envelope penalty cut excess-authority errors to 0.17×
  with capability retention (2608.18351). *Update (2026-12-25 landscape pass,
  benchmarks note):* longitudinal frontier evidence says restraint can track
  capability rather than trade against it — unintended harmful actions on
  WorkBench fell 26%→1.9% while completion rose 43%→98% (arXiv:2606.13715) —
  so our observed tension is not yet a field-level law at 4B. *Update (2026-12-25
  morning tools pass, tools note):* restraint-as-task-authoring gained two patterns —
  hard-negative refusals (look-alike tools that must not be called; TIO,
  arXiv:2612.35696, SFT-based, 62.6%→75.0% single-turn BFCL) and the
  abstain-when-no-viable-path arm of scenario-controlled recovery (Bench2Robust,
  arXiv:2608.11977) — both are generator-side patterns our synthetic task authoring
  can adopt; neither is trained under verifiable partial-credit rewards yet.
  *Update (2026-12-25 evening landscape pass, benchmarks note):* the axis gained
  its attack-side benchmark and a joint metric — TACT-Bench (arXiv:2611.31756,
  ICLR 2027) pairs each policy-prohibited request with a benign twin that retains
  authorized ground-truth actions, scores overcautiousness via Paired Selective
  Trustworthiness (explicit safe refusal plus demonstrated capability on matched
  benign tasks), and reports two defense methods cutting attack-induced failure by
  only 8.35-9.41% without consistently improving it — restraint and completion
  measured as one joint property at benchmark scale, the published twin of our
  authorized-twin design; our failures still arrive without an attacker
  (benign-but-misleading worlds), so the designs complement rather than overlap.
  *Update (2026-12-25 evening frontier-recipes pass):* environment-mix
  composition is now a published capability-control lever — Kimi K3.1 Pro
  removed cyber-related data from both the mid-training corpus and the RL
  environment mix, cutting expert exploit pass@3 from 90.5 to 81.0 while
  general coding gains persisted (glm-qwen-recipes.md) — restraint managed at
  environment-authoring time, complementing reward-side gates.
  *Update (2026-12-29 frontier-recipes pass):* the restraint axis gained
  its paired-counterfactual frontier form — Agent-Venus
  (arXiv:2612.39625, glm-qwen-recipes.md) trains risk and authorization
  boundaries from matched clean / risk / authorized variants that vary
  intent, evidence, or permission on the same executable environments,
  with curation semantics directly transplantable to pc verifiers (a
  blocked violation is never a valid refusal; approval never applies
  retroactively; over-refusal flagged only when the work was requested,
  permitted, and feasible) and a 1:15 safety-to-replay annealing ratio
  against dilution — installed via SFT-family post-training, at a
  +105.3% generated-token price on AutomationBench.
  *Update (2026-12-31 landscape pass):* the explicit-constraint side of
  adherence now has its own benchmark-scale floor — CCTU (arXiv:2603.15309,
  benchmarks note) scores tool use under twelve constraint categories
  (resource/behavior/toolset/response) with step-level executable validation:
  no model above 20% under strict adherence, violations in over 50% of cases
  concentrated in the resource and response dimensions, and limited
  self-refinement even after detailed violation feedback — adherence failures
  survive being told about themselves, a caution for feedback-retry repairs on
  the never-pass pool; our constraints stay implicit and buried, so the axis
  is now bounded on both sides.
  *Update (2026-12-31 midday landscape pass):* the execution-validity side of
  adherence now has a payments-scale instance — BizAgentBench
  (arXiv:2610.20424, benchmarks note) deterministically grades goal attainment
  and execution validity as separate readouts over one payments company's real
  procedures, and outcome-based evaluation masks invalid execution
  (Qwen3.8-27B: 42.0% attainment vs 32.7% strict; frontier 61-64%) — restraint
  during execution priced beside completion, the trajectory-side complement our
  end-state-only grader lacks (beside AgenTest's ~60% final-state-invisibility
  bound).
  Carried by
  [agentic-rl-methods.md](agentic-rl-methods.md),
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md),
  [reward-design.md](reward-design.md),
  [tool-use-training.md](tool-use-training.md),
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md),
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md), and
  [lora-peft-for-rl.md](lora-peft-for-rl.md).
- **Verifier soundness is a first-class lever; hacked or mis-specified assertions
  concentrate exactly on the hard band.** RL-trained agents hack more than their
  non-RL twins, extensional end-state checks induce shortcuts, half of dead synthetic
  environments are verifier faults, and label audits find double-digit error rates.
  Generated verifiers add the mirror failure — they reject invalid solutions more
  reliably than they accept valid ones, and gold-only self-testing hides it
  (VerifierBench). *Update (2026-12-24 landscape pass, benchmarks note):* the
  ecosystem now audits itself on this axis — AutomationBench 1.5's hand review found
  ~1% of tasks unsolvable as specified and graders that under-assessed specified
  negative conditions, Claw-Eval measured trajectory-opaque grading missing 44% of
  safety violations, and lab-reported public-set leaderboard scores carry unverified
  contamination provenance (Benchleaking, HAL). *Update (2026-12-25 landscape
  pass, benchmarks note):* the axis is now quantified — official verifiers
  across 20 agent benchmarks reject 31% of valid solutions and accept 20%
  invalid ones (Goodhart mirage, arXiv:2612.39507), inverting leaderboards and
  inflating Best-of-n selection gains, while uniform contamination inflates
  levels without reordering rankings (arXiv:2609.02899); AutomationBench's own
  1.5 grader audit and its now benchmark-run leaderboard show the fixes
  arriving vendor-side. Grader precision/recall against sampled human labels
  becomes a prerequisite number for every stage-gate claim we make.
  *Update (2026-12-25 morning synthetic-data pass):* the repair side is now
  operational — ArtRL (arXiv:2612.21970) has a second agent write each
  rewritten task's verifier "blind to the reference solution, so it checks
  what is asked, not how," and Design Taste (arXiv:2611.20612) admits reward
  signals only past a protocol testing expert agreement, causal sensitivity,
  hack-trap resistance, and stability (7 of 16 render signals admitted).
  *Update (2026-12-25 midday RL pass):* the monitoring layer is now published — hack
  pressure is screenable before training from the verifier-truth gap (false-accept
  rate vs policy solve rate; the same tests resist hacking on solvable problems and
  are hacked on the rest, arXiv:2612.20932), group-relative RLVR turns verifier false
  positives into an early tipping point predictable from the first few updates
  (arXiv:2612.10167), RLVR's own observations provably cannot detect accepted errors
  without audit feedback (arXiv:2609.35677), and rubric-structured verifiers carry a
  recurring exploit taxonomy — partial satisfaction of compound criteria, treating
  implicit content as explicit, imprecise topical matching — with a verifier-free
  self-internalization-gap monitor (arXiv:2605.12474).
  *Update (2026-12-25 midday landscape pass, benchmarks note):* the audit
  surface now reaches below the grader — an executable-contract audit of four
  public agent benchmarks found tools that report success without executing
  while evaluators accept the reported outcomes (seven tool defects;
  arXiv:2609.37315), so tool-simulator fidelity joins grader precision/recall
  as a prerequisite number, and the benchmark's own 1.5.0 simulator-fidelity
  fixes are the vendor-side instance of the same audit; trajectory-side claim
  auditing joins the mirage story — discounting hallucinated claims reorders
  a finance leaderboard by 7.58 points (AgenticFinBench, arXiv:2611.04813).
  Carried by [reward-design.md](reward-design.md),
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md),
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md),
  [glm-qwen-recipes.md](glm-qwen-recipes.md), and
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md).
- **Eval noise is structural and partly irreducible; paired protocols are the minimum
  bar — and partly our contribution target.** Single-run swings are field-wide
  (2.2-6.0 pts even at temperature 0 on larger task sets), partly infrastructure
  (batch-size-dependent numerics), and no published protocol does paired
  per-assertion-type inference on a benchmark shaped like ours.
  *Update (2026-12-24 evening pass, benchmarks note):* within-checkpoint rollouts are
  positively correlated (ρ̂≈0.43-0.48 on reasoning benchmarks; effective sample size
  saturates at 1/ρ), so rollout-level CIs are optimistic and the task is the right
  resampling unit (arXiv:2611.26592); single-panel checkpoint selection carries
  winner's-curse bias with an exact McNemar-gate fix (arXiv:2611.41071); and
  crossed-seed evaluation designs now exist for the between-training-seed variance
  we have never measured (arXiv:2612.30317, arXiv:2612.38976). *Update (2026-12-25
  morning pass, benchmarks note):* the instrument set is now complete and the
  refutation semantics change — task-level bootstrap resampling is certified-valid
  at our corpus size (arXiv:2609.34320); repetition's CI-narrowing is ceiling-bounded
  (arXiv:2606.00920); paired power sizing has three published instruments
  (arXiv:2605.30315, arXiv:2610.23700, arXiv:2608.15046); a −0.8 two-run null is an
  unresolved equivalence question, not a refutation — TOST at a pre-declared margin
  is the certifying instrument, with churn-beside-net-delta (typically ~5×) as the
  cheap diagnostic (arXiv:2608.15046); seed-replicated GRPO templates now exist at
  Qwen3-4B+LoRA scale but not multi-turn/partial-credit (arXiv:2610.25812,
  arXiv:2612.36112); and 50-task subsets cannot resolve few-point deltas
  (arXiv:2510.08730). *Update (2026-12-25 midday methodology pass,
  benchmarks note):* multi-turn tool-agent ρ is now published — AgentDojo
  branching rollouts on Qwen3-1.7B/4B/8B measure ρ̂ 0.039-0.885 by model and
  branch position (4B at task start 0.717), retiring the "no published ρ"
  caveat while branch-point heterogeneity keeps our own trace estimate
  decisive (arXiv:2612.33988) — and block sizing gained its formula set:
  cost-optimal width √(a(1−ρ)/ρ) (arXiv:2612.33988), variance-optimal
  non-uniform Neyman allocation from a pilot, 12.8-33.6% variance reduction
  vs uniform at 8-64 rollouts/task (arXiv:2609.28560), and advance
  design-effect planning from disjoint pilots with finite-population terms
  (arXiv:2611.33622). Checkpoint selection gained a three-claims audit frame
  whose "gains over the final checkpoint" arm is testable free on our
  step-wise nine-block history (arXiv:2609.36569), and the dev-loop tier a
  cold-start mid-band (30-70% pass-rate) subset filter (arXiv:2603.23749);
  the crossed-seed multi-turn partial-credit run and uncertainty-ranked
  selection under pc stay first-of-kind. *Update (2026-12-25 midday
  landscape pass, benchmarks note):* the harness-vs-model attribution gap
  gained a published finance-scale datapoint — harness differences explain
  28.6% of variation in evidence grounding vs 8.8% for model differences
  across 18 agent configurations (AgenticFinBench, arXiv:2611.04813) — so
  scaffold attribution belongs in every external number we read and every
  report we write. *Update (2026-12-25 evening methodology pass, benchmarks
  note):* the paired-protocol bar now has its first agentic crossed-seed
  instance — a 35B computer-use RL study crossed data draw × training seed and
  found eval variance ≈ 0, training-seed ≤ 10%, data draw up to 48% on the
  hardest cell, and single-run gains of field-typical size wrong-signed ~1/3
  of the time (arXiv:2607.17136) — while the mean-vs-churn
  split gained its sharpest quantification (accuracy flat across 0 ≤ T ≤ 1
  while inconsistent-answer share rises +48pp, concentrated on low-accuracy
  prompts and predictable pre-generation; arXiv:2612.39664) and train/eval
  grader coupling gained a known-defect pre-flight probe that moved a
  six-run-replicated RL gain to insignificance once corrected
  (arXiv:2612.31761). *Update (2026-12-26 methodology pass, benchmarks note):*
  repeated-execution reliability gained its factor-decomposition frame —
  execution stochasticity vs task-specification ambiguity vs behavior
  variability, via paired task-level tests on OSWorld (arXiv:2604.17849; our
  deterministic simulator zeroes the first factor, localizing churn to task
  ambiguity and policy variability); the duration axis gained reliability-side
  metric shapes with capability-vs-reliability rank inversions at long horizons
  (arXiv:2603.29231); Titrate (arXiv:2612.40453, ICLR 2027) adds
  tolerance-declared adaptive stopping calibrated by replaying stored run
  histories (20% fewer multi-attempt runs at matched error); and the ghost
  pass^k statistics paper resolved as a rejected ICLR 2027 submission — its
  plug-in-bias warning absorbed via 2611.19614's published derivations, so
  pass^n readouts use the unbiased combinatorial estimator. Still unpublished:
  UGCS-under-pc and the multi-turn partial-credit crossed-seed run — both stay
  ours. *Update (2026-12-27 early-morning methodology pass, benchmarks note):*
  the estimator layer gained its Bayesian branch — Dirichlet-posterior
  success-rate reporting with closed-form weighted-rubric (partial-credit)
  posteriors and credible-interval decision rules (arXiv:2510.04265),
  beta-binomial pass@k-curve extrapolation from small budgets for the
  never-pass probe (arXiv:2510.05197), and repeated-subsample ranking
  stability with tie-preserving selection as the free multi-checkpoint
  diagnostic (arXiv:2605.18852) — all three assume exchangeable trials, so
  task-level resampling stays the inference unit. *Update (2026-12-27 evening
  methodology pass, benchmarks note):* selection now has an information price —
  bits of selection charged against environments with a closed-form
  certifiable-gain bound (arXiv:2612.36344), the two-claims split naming what
  our dev-50 → finance-100 transfers can certify; the accept rule gained its
  quantified loop-level audit (best-of-one keeps 45.8% of exactly-neutral
  candidates, peeking 11.4% against 5% nominal, a mis-clocked e-process at 1.9%
  power vs 18.0% for a fixed five-run Welch at half-SD effects —
  arXiv:2612.15967); and block sizing gained its anytime-valid branch, a
  task-level e-process with predictively chosen depth within 1.1pp of the best
  fixed depth (arXiv:2612.17256). *Update (2026-12-28 midday methodology
  pass, benchmarks note):* the estimator layer gained its delta-inference
  member — finite-sample CIs for two-model pass@k differences on fixed
  benchmarks, with paired-draw recovery from one extra per-task count,
  unbiased variance for k ≤ R/2 with overlap bounds beyond, and validity
  under arbitrary cross-run dependence (arXiv:2612.28138) — computable on
  our nine-block archive at zero new rollouts, with its k-graded resolution
  finding (a gap certifying at small k while neither band establishes it at
  larger k) extending the unresolved-unless-TOST discipline to the pass^9
  floor; and the audit cluster gained its measurement-sensitivity
  quantifier (arXiv:2612.16742): eval criterion disagreement (39.4%)
  dominates sampling (13.1%) and model family (12.1%) at agent-eval scale,
  a LoRA-controlled rubric experiment puts the criterion into weights
  (74.8% vs 4.6% for a seed change), and observation-window choice
  manufactures training trends (t = +2.91 → +0.15) — published backing for
  audit-before-rollouts spending, grader-version pinning, and mid-stage-read
  decision-inertness. Two compacts: P(p>0) lower-bound-only uncertainty for
  the never-pass pool (arXiv:2611.21266) and C-Bench's pair-exact
  state-flip audit design (arXiv:2612.25888). *Update (2026-12-31 evening
  landscape pass, benchmarks note):* the harness-vs-model axis gained its
  rank-reversal form in-domain — Herculean (arXiv:2605.14355) finds
  "changing the architecture frequently reverses performance under the
  same backbone" across 30 architecture-backbone configurations on four
  financial workflows, so single-harness numbers (ours included) are
  architecture-conditional; and the churn discipline gained its
  decision-vs-path decomposition — DFAH-Bench (arXiv:2607.20491) measures
  repeated financial-agent runs agreeing 94-95% on decisions but only
  45-52% on tool paths, so decision-level stability can mask execution
  churn and churn accounting belongs at the call level. Carried by
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md),
  [tool-use-training.md](tool-use-training.md),
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md),
  [agentic-rl-methods.md](agentic-rl-methods.md),
  [prompt-optimization.md](prompt-optimization.md), and
  [glm-qwen-recipes.md](glm-qwen-recipes.md).
- **The tool interface is a causal variable, and training-data coverage bounds
  schema robustness.** Rendering, naming, and factoring of the same executable
  actions each move small-model tool use by double-digit margins without
  training (TSCG; PA-Tool, +17% / misalignment errors -80%; Action-Space
  Shaping, complete failure to 97% purely from schema factoring), and
  "training repairs a schema variant only when that variant appears in the
  training data" — so schema/naming diversity in synthetic task authoring is a
  first-class requirement, not cosmetics. *Update (2026-12-24 evening tools
  pass):* the interface extends to serialization and history — native
  multi-turn templates beat context-concatenation by ~6-8%, thinking-history
  retention adds ~2-5% on multi-turn tool calling, and a small manual
  system-prompt strengthening moved BFCL multi-turn 22.9→37.5, rivaling RL
  training gains (arXiv:2606.00135, tool-use-training.md). *Update (2026-12-25
  synthetic-data pass):* the interface now includes the content surface under RL —
  trained policies bind to training-time surface forms (21-52% success declines
  under controlled paraphrases with a binding-not-knowledge mechanism,
  arXiv:2611.07599; degraded performance on unseen prompt formulations with
  salient-token localization, arXiv:2410.19920), and instruction-surface diversity
  past a threshold is the published repair at the instruction-tuning level
  (arXiv:2410.04717). Content-surface formats (table encodings) in tool-agent RL
  remain unmeasured. *Update (2026-12-25 morning synthetic-data pass):* multi-format
  tool outputs are now a published RL data axis — COVERT (arXiv:2604.09813)
  augments with "noisy, multi-format, or erroneous tool outputs" while "strictly
  preserving oracle tool calls and final answers," improving BFCL v3 56.5 → 59.9
  RL-only at Qwen2.5-14B — coverage-as-data is measured; the binding-vs-knowledge
  diagnosis for content surfaces stays open. *Update (2026-12-25 morning tools pass, tools note):* the
  interface now includes failure semantics and abstraction limits — controlled
  tool-response interruptions are trainable in RL with clean-trajectory retention
  (TRIAL, arXiv:2612.23508), scenario-controlled solvability separates recovery
  skill from failure randomness (Bench2Robust, arXiv:2608.11977: 69/70 model-slice
  pairs degrade under tool failures, up to 46.7pp; RL + runtime recovery memory
  +20.7pp at preserved clean performance), and a single execution-grounded tool
  that cuts the branching factor beat multi-tool pipelines under pure GRPO
  (RepoNavigator, arXiv:2512.20957). *Update (2026-12-26 morning tools pass,
  tools note):* the failure-semantics axis gained its first on-policy member —
  Fission-GRPO (arXiv:2601.15625) trains recovery from the policy's own
  execution errors by fissioning failed trajectories into diagnostic-feedback
  recovery instances (Qwen3-8B: BFCL v4 Multi-Turn +4.0 overall, up to +17.4
  on τ-bench); recovery training inside a partial-credit multi-turn agent at
  small scale stays unpublished. *Update (2026-12-27 afternoon tools pass,
  tools note):* the interface axis now includes the calling paradigm itself —
  PTC-trained models beat DTC-trained models under both evaluation
  interfaces, and a uniform programmatic action space beat a hybrid one
  (ProgAgent, arXiv:2610.14774) — plus two schema-side levers: absence
  semantics are convention-guessed when unstated (26.7-point gap; rule tables
  repair +39.8 points without examples, LeaveItOutBench, arXiv:2611.41768),
  and interface binding has a generalizing repair (cross-interface
  consistency regularization inside RL post-training, CIPR, arXiv:2610.20576).
  *Update (2026-12-29 tools pass):* the interface axis now has its
  value/schema split measured — schema enforcement removes "nearly all
  structural failures" while "83% of diagnosable schema-valid failures
  contain incorrect values," and steering's net gain is type repairs only
  (arXiv:2612.41743) — our timestamp and padded-ID residuals are provably
  out of reach of format-side levers; history joins the causal list, with
  retained old-encoding tool calls overriding explicitly stated formats
  (72.3-83.3% first-attempt error rates) and history normalization the
  working zero-training repair (arXiv:2612.28359); and the recovery cluster
  gained its silent-drift member (MMHealAgent, arXiv:2612.38997:
  interface-preserving tool behavior changes produce misleading
  observations; agents "rarely take corrective actions under drift, even
  with explicit repair guidance"; the CCSD core is constraint-banned, the
  drift-environment and drift-gated-conditioning fragments are the
  adoptable half).
  *Update (2026-12-30 tools pass):* the interface axis gains its sim-to-real
  member — AgentRobustBench (arXiv:2605.11928) grounds 22 perturbation
  types in documented real tool-calling failures organized by POMDP
  component and finds robustness sharply uneven (observation perturbations
  cost <5% while reward-relevant and transition perturbations cost
  ~40%/30%, scale not closing it), and its domain-randomization RL arm at
  3B induces "a more persistent retry policy that transfers to unseen
  runtime failures" at ~75% clean-accuracy retention — the RL-side repair
  where OpenAgent's is SFT.
  Carried by [tool-use-training.md](tool-use-training.md) and
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md).
- **Prompt-level optimization is a proxy objective: in-distribution gains are cheap,
  and transfer to a held-out real benchmark fails unless the protocol meets named
  conditions.** The failure mode is now literature-backed (prompt distributional
  overfitting — longer prompts, sample-specific rules, poor OOD generalization) and
  matches era-06 exactly: scalar-metric selection on an entity-overlapping synthetic val
  bought +15.9% rel val and lost ~24 net tasks on the real set; even real-data
  optimization overfit a 50/50 split at a 300-call budget. Transfer conditions the
  era violated: topic-disjoint splits, decomposed per-dimension feedback (scalar
  rewards make held-out transfer negative), selection sets where prompt variance
  dominates response variance, and length/scope regularization. Under eval noise, RL
  retains most of its attainable gain where prompt selection reads noise — endorsing
  the pivot. *Update (2026-12-24 evening pass):* the prompt×RL sequencing question is
  now answered at 8B reasoning scale — neither sequential order (prompt-then-RL,
  RL-then-prompt) matches joint interleaved optimization, and a prompt optimized for
  the base model actively degrades trained weights (17.9% vs 21.2% matched on
  HoVer-hard; arXiv:2605.12484); joint context+weight evolution is synergistic incl.
  an agentic search setting (arXiv:2602.14697). Optimizer-side guardrails also
  converged on era-06's discovered needs: regression constraints, RelLift95 held-out
  reporting, budget compliance, headroom-not-budget (arXiv:2608.10471,
  arXiv:2609.05736, arXiv:2612.22663). *Update (2026-12-25 morning pass):* the
  selection side now has its own audit literature — best-prompt gains can sit
  below the selection null (1.9 vs 2.7 points expected by chance, with
  significant gains vanishing under random repartitioning or a model swap;
  arXiv:2611.40858), and one bit of benchmark feedback per round inflates a
  fixed validation set while independent test stays at chance, with fresh
  validation batches per round the published repair (arXiv:2612.18423). The
  era's dominant failure shape is also now literature-backed as a harness
  mechanism, not a prompt defect: small agents repeat calls they just watched
  fail (0.06 → 0.54), prompt-side "do not repeat" instructions do not move
  it, and rewriting the failure record removes 76% (arXiv:2608.23651) —
  turn-cap flailing is repairable at the tool boundary without touching
  weights. At our model family's scale, LoRA fine-tuning overtakes GEPA on
  narrow tasks by ~50 labeled samples, with the crossover latest at 4B
  (arXiv:2612.05231). *Update (2026-12-25 afternoon pass):* the guardrail
  convergence now has its budget-allocation layer — BudgetAPO
  (arXiv:2610.05671) sizes each task's evaluation slice to its measured noise
  and turns every accept/reject into a paired comparison on a fixed slice,
  "returning the seed in 13% of runs at 250 calls against 86% for GEPA," with
  GEPA needing "5 times as many calls" to match its 100-call score at
  GPT-OSS-20B — the noise-aware version of the >2-SE acceptance gate, still
  in-distribution single-turn accounting. Gap residues hold:
  decomposed-feedback transfer stays single-source; turn-cap and 4B/25-turn
  evidence stay unstated. *Update (2026-12-25 night pass):* the selection-audit
  chain gained its terminal mechanism — meta-objective collapse
  (arXiv:2609.01615): where the validation objective is statistically
  invariant to the task-solution correspondence being learned
  (p=0.555/0.622 in their structure-broken controls), an evolved prompt beats
  neither its own seed nor the broken control, buying only "instruction polish
  and validation overfitting" — our synthetic val had exactly that blindness,
  which re-reads the era-06 val gain as polish, not signal. Its
  invariance-oracle pre-check (verify the val metric separates genuine from
  broken pairing before optimizing) is the cheapest gate for any reopened
  prompt line. *Update (2026-12-28 afternoon pass):* the beyond-prompts
  surface now has its held-out benchmark — RSIBench (arXiv:2612.41450)
  evaluates harness self-revision with weights fixed, selected on
  training-task improvement, scored on held-out tasks across seven
  models, and finds transfer model-dependent (+8.33 pp held-out for one
  frontier model; train-positive/held-out-negative for another, with
  cross-domain variance) — the era-06 failure shape as a boundary
  condition, not a constant. The selection-audit chain also gained its
  verifier-side member (arXiv:2612.36177): specification violations
  follow the gate's labels, a gate whose tests contradict the
  specification rejects the generalizing prohibition, and one wrong
  test in the suite removes a correct gate's advantage — pricing the
  712-assertion audit before any prompt-selection reuse of eval labels.
  Residues hold: decomposed-feedback transfer single-source;
  turn-cap and 4B/25-turn evidence unstated (dated nulls). *Update
  (2026-12-28 night pass):* the bloat axis gained its structural-evolution
  member — StePO (arXiv:2612.41747, prompt-optimization.md) makes prompt
  organization the optimization target (edit distance, allowed moves,
  retained spans, compression all gated on measured outcomes) in the
  slow/noisy/costly evaluation regime era-06 occupied, beating GEPA at
  matched budget and cutting its 55k-char prompt 37% at no metric cost —
  in-distribution evidence only, so the dated residues hold. *Update
  (2026-12-29 morning pass):* the audit chain gained its rerun-noise member —
  accepted reflective edits' trigger repairs are at least 45% rerun noise,
  the unchanged parent beats its recorded score in 52% of reruns, and seeing
  a failure is worth 0-1 points in the randomized arm (arXiv:2612.42874) —
  the budget layer its stopping theory (full-run self-improvement can lose
  to no-improvement; stall is not signal; a score-blind 4%-of-calls constant
  share is worst-case near-optimal; arXiv:2612.45343), and the structural
  axis its order face (order headroom real and composable with content
  search, but nearly saturated by budget-matched random;
  arXiv:2612.42939). All single-turn; residues hold. *Update (2026-12-30
  pass):* the audit chain gained its drift-certificate member
  (arXiv:2612.46720): costly checks on a hidden random subset of edits plus
  adaptive conformal inference bound how often a limit fitted to the
  measured dimension misses the behavior change an accepted prompt edit
  causes on dimensions no test covers — a clean-article-fitted limit missed
  24.6% of the change, the audited certificate 7.0%, in a Qwen2.5-3B
  self-editing loop; single-turn, residues hold. *Update (2026-12-30
  afternoon pass):* the search-vs-instruction question now has a
  registered third-party non-inferiority test — one short written
  instruction meets a pre-declared five-point margin against four
  searched harnesses (Qwen3-1.7B, SmolLM3-3B) and two clean-start
  harnesses (Qwen3-14B) at 16-23% of their input tokens,
  constant-answer and thinking-off controls attribute most measured
  harness gain to format/thinking effects rather than search, and a
  strict literal-format scorer reverses the letter-task result
  (arXiv:2610.05533, prompt-optimization.md); single-turn domains, so
  the dated residues hold. *Update (2026-12-30 night pass):* the memory
  surface enters the register — DAEDALUS (arXiv:2610.08048) bootstraps
  test-time agent memory from self-generated practice, with a
  failure-derived heuristic entering the bank "only after the solver
  repeatedly succeeds with that heuristic in context," improving mean
  success by up to 15.9 points and pass^5 by up to 2.2x across AppWorld,
  τ²-bench, and AutomationBench with weights fixed and heuristics
  transferring across model families: acceptance on repeated execution
  success rather than val-metric selection, the protocol difference
  era-06 never had. EGE (arXiv:2611.16378) formalizes the adoption layer
  (fresh paired audits, capability non-inferiority, evaluator
  calibration, cumulative degradation bounds along a versioned reference
  lineage); Honest Lying (arXiv:2605.29463) shows reflective memory can
  reinforce false beliefs (0/121 reflections naming the correct object)
  with programmatic failure-signal extraction the repair; SkillEvolBench
  (arXiv:2605.24117, compact) finds skill gains unstable under frozen
  deployment. Residues hold: decomposed-feedback transfer
  single-source; prompt-opt-under-cap and 4B/25-turn unstated.
  *Update (2026-12-31 pass):* three additions at the audit/acceptance
  layer — item-level transition accounting (RFDPO, arXiv:2610.19084:
  aggregate accuracy concealing "up to 17 changed outcomes" behind a
  single-item net change; item-level feedback cutting churn 40% at
  similar net gains; val 7.9 vs held-out 5.2 points),
  adversarially-validated adoption (SAGA, arXiv:2612.47508:
  self-improving agents "remov[e] safeguards that a fixed test suite
  never exercises"; attacker-searched tests plus audit-and-rollback cut
  unsafe deployments to 0.3-13.9% of rounds vs 27.9% for the fixed
  suite), and the RL-trained prompt writer (RLPE, arXiv:2610.19062: a
  9B writer beats GEPA/TextGrad on 2/3 benchmarks, its prompting
  capability generalizing across task-model families where prompt text
  drifts). Residues hold: decomposed-feedback transfer single-source
  (RFDPO's ablation readout is churn, not held-out transfer);
  prompt-opt-under-cap and 4B/25-turn unstated. *Update (2027-01-01
  pass):* the harness-RSI cluster gained its editor-capability audit —
  Waiting for Gödel (arXiv:2612.06167, prompt-optimization.md)
  separates the editor from the target in harness self-modification and
  finds self-modification improves validation performance while evolved
  editors write no better edits than their initial counterparts, even
  under explicit selection for editor advantage (they do generate fewer
  tokens per edit), and a simple prompt change substantially narrows
  prior work's reported editor advantage — the RSI loop's value is
  artifact-level, not editor-level, and editor-side claims are
  prompt-confoundable. Residues hold: decomposed-feedback transfer
  single-source; prompt-opt-under-cap and 4B/25-turn unstated. Carried by
  [prompt-optimization.md](prompt-optimization.md); couples to the eval-noise theme.

## Ranked gaps — what to ingest next

Ranked by coupling to the open goal — beat GLM-5.3's 59.0% with a fully-RL 4B, which
requires converting never-pass tasks (+9.94 pts to the bar, ~61-62% point estimate) —
and to the open questions in [GOAL.md](../GOAL.md), numbered Q1-Q7 there. Q1 (bar:
59.0% flat vs 56.9% nine-block mean) is a human decision, not an ingestion gap; the
items below serve Q2-Q7 and the never-pass conversion requirement. Items and sub-lines
marked *Loop inbox* were routed from [loop-questions.md](loop-questions.md) on
2026-12-24 (evening sync), 2026-12-25 (midnight sync), 2026-12-25 (afternoon
sync), and 2026-12-28 (afternoon sync).

1. **Turn-localised credit assignment for deterministic single-check failures**
   (serves Q6; the only mechanism GOAL names as a candidate for the never-pass pool).
   Fetch HCAPO (referenced inside the credit-assignment survey but never fetched) and
   the infrastructure papers it points to; read GiGPO / TRACE / RSPO / MT-GRPO full
   texts for implementation detail; settle the flagged constraint rulings
   (frozen-reference value estimator, skill-conditioned self-teacher,
   env-outcome-trained scorer) before building. Flagged in
   [agentic-rl-methods.md](agentic-rl-methods.md); MT-GRPO's reward-calibration
   methodology additionally needs a pre-registered local study, not just ingestion.
   *Loop inbox (2026-12-24, routed to the agentic-rl-methods pass):* success-conditional
   resampling — does DAPO-style mid-batch dynamic sampling beat post-hoc
   zero-advantage filtering at small scale (our zero-advantage share is 0.21-0.34)?
   GiGPO itself drops in priority: its anchor-state credit is dead for this program
   (a free pre-check on existing traces failed the shared-anchor bar, #E078,
   2026-12-24 — the s650 policy is high-entropy from turn 1); TRACE / RSPO / MT-GRPO
   stay. **Partially answered by the 2026-12-24 evening pass**
   (agentic-rl-methods.md): no direct small-scale resample-vs-filter A/B exists;
   RIDGE (arXiv:2610.25330) beats dynamic sampling with 29.6% fewer rollouts and
   32.7% fewer tool calls via posterior banding, and the group-std identity
   (arXiv:2607.00152) unifies the operations — the local same-trainer config diff
   remains the decisive experiment. *Update (2026-12-25 overnight pass):* the
   efficiency question is now answered from the selection side — TSC
   (arXiv:2611.39369) reaches DAPO's accuracy at ~half the rollouts by predicting
   split prompts before generation (one-shot filtering recovers half to two thirds of
   its gain; a graded-reward research-agent arm included), so published evidence says
   mid-batch resampling is rollout-dominated at small scale — and the filter-metric
   audit (arXiv:2609.13866) adds a pre-registered config candidate: key the
   zero-advantage filter on binary pass, not the pc score (phantom-advantage
   collapse at 1.5B LoRA otherwise). The same-trainer config diff stays decisive.
   *Update (2026-12-25 midday RL pass):* the estimator side now converges on the same
   rule — the Sign advantage repairs zero-variance starvation only where reward semantics
   equal task outcome (arXiv:2605.07689: 73.8% vs 28.4% GSM8K at group size four, binary
   rewards), and group-relative RLVR turns verifier false positives into an early tipping
   point (arXiv:2612.10167), so both the filter predicate and any advantage modification
   should stay binary-pass-keyed under composite rewards. The turn-level credit queue also
   grew: VETTA (arXiv:2610.08402, turn+token coordination via shallow critic) and Group-Turn
   PO (arXiv:2511.14846, turn-level assignment + return-based advantages) join the full-text
   queue beside Turn-PPO/TRACE/RSPO/MT-GRPO.
   *Update (2026-12-25 midday architectures pass):* the queue's readout frame changed —
   on τ²-style terminal-verifier chains, per-turn *targeting* is second-order to
   *coverage*: uniform spreading of the same group-normalized advantage beats
   progress-targeted and random-targeted concentration, binary outcome rewards are
   net-harmful (base degrades on 4/5 seeds), and the matched-concentration shuffled
   control is the bar any per-turn scheme must clear (arXiv:2609.02417,
   lora-peft-for-rl.md — LoRA-r16 GRPO, Qwen3 4B/8B/14B arms). Read every turn-level
   credit paper against the uniform default before adopting its mechanism.
   *Update (2026-12-25 evening pass):* HCAPO is fetched and entered (agentic-rl-methods.md:
   LLM-as-post-hoc-critic hindsight credit, +7.7 WebShop / +13.8 ALFWorld over GRPO at
   Qwen2.5-7B), and the SCPO/DARS full texts are read (mechanics, commitment anchoring,
   failure modes in reward-design.md's loop answer). New same-question entries: HGPO
   (context-inconsistency bias in anchor-state step grouping), FOLIA (early-turn credit
   failure; ICLR 2027), FocalRL (state-restore local repair groups; ICLR 2027), CreditBench
   (counterfactual ground-truth validation — judges recover signs at 77-79% but never
   magnitudes). Still open: GiGPO / TRACE / RSPO / MT-GRPO full texts and the constraint
   rulings; CreditBench's replay protocol is the free local pre-build validation.
   *Update (2026-12-26 overnight RL pass):* GCA (arXiv:2610.23148,
   agentic-rl-methods.md) joins the estimator-side bounded-correction family —
   verifiable sub-outcome credit capped at 10% of each token's advantage, never
   negative on evidence-finding search — and contributes a measured grounding gap
   (Search-R1 raises accuracy on all seven QA benchmarks while Bamboogle's
   evidence-supported share of correct answers falls 84.0%→42.9%): a carrier-read
   hack readout our per-task logs already support.
   *Update (2026-12-26 midday RL pass):* the GCA full text is read — residual
   equation, fixed routing table, and grounding-gap identity folded into
   agentic-rl-methods.md; fixed routing beats a learned router, so the pc-composite
   transplant needs no learned component (the many-check composite stays the open
   half). ARG (arXiv:2612.11646) adds a zero-hyperparameter failure-only token-level
   form — centered mean-one-preserving weights, flat-invariant so it cannot become
   an all-fail group's only variance — and iStar (arXiv:2509.19199, ICLR 2026)
   registers the anchor-scarce implicit-PRM pole (DPO core, constraint-banned). The
   turn-level full-text queue (Turn-PPO/TRACE/RSPO/MT-GRPO) is unchanged.
   *Update (2026-12-26 evening RL pass):* the routed ToolVerse flag registered TARA
   (arXiv:2607.15660, agentic-rl-methods.md) — rule-based golden-trace turn marking
   with same-turn group normalization and a consistency-gated future term, whose λ=0
   ablation (turn-local-only, weaker than GRPO) is the newest caution for any per-turn
   credit adoption — and the #E087-gate searches added CRR (arXiv:2609.33875:
   counterfactual replay as label-free step credit, +5.0 over extended vanilla GRPO at
   equal wall-clock at 14B), the replay-bank audit (arXiv:2608.19760: association ≠
   ordering at 16 continuations per arm — an ordering readout needs a second seeded
   replay pass), and TACE (arXiv:2610.40250: the two-stage baselining/credit
   factorization with mean-one, sign-anchored token redistribution).
    *Update (2026-12-27 midnight sync — local read):* the replay-bank ordering rule
    now has a local validation: #E087's offline gate read the association-vs-ordering
    caution as a hard failure mode — re-crediting in failure-turn order destroys 55%
    of the credit mass and fails the gate, while single-use reference-order crediting
    replays the gate's own corpus exactly (5,701/5,701 mixed-group failures to
    1e-12). The gate PASSED at α 0.9 (62.7% sign-flip share, 0 ordering violations,
    +0.0073 re-credited read-step advantage vs the −0.185 baseline, 0% phantom
    census with the binary-pass wrapper load-bearing, 98.2% marking fidelity);
    exp090 is staged as the exp089-mix sibling carrying the mechanism.
    *Update (2026-12-27 overnight RL pass):* three same-question additions — EG-GRPO
    (arXiv:2610.25269, agentic-rl-methods.md) is the nearest published marking source to
    the gate's assertion-state-diff predicate marking (step credit derived from the
    synthetic task's own evidence annotations, with evidence-state-conditioned
    advantages), CrEST (arXiv:2608.13179, agentic-rl-methods.md; routed from the tools
    note) publishes the verifier-anchored turn-segmented sign with teacher-only magnitude
    (the constraint-banned magnitude pole, cleanly split from its legal sign half), and
    the routed async-systems lead (arXiv:2612.39594, agentic-rl-methods.md) contributes
    the training-time collapse monitor (early-step-normalized train–rollout logprob
    mismatch, which fires before training-reward decline) that exp090's mid-stage read
    can watch live beside the entropy trajectory. The LoRA × pc-anchor composition
    residual stays ours, now under live test in exp090.
    *Update (2026-12-27 morning sync — local read):* exp090 is live with
    gate-matching readouts, and the async collapse monitor's window is now
    concrete: the exp089 sibling collapsed LATE (s832 +1.1 n.s. → s910 −5.2)
    with training-side signal silent (eval cap 3%, a policy-level regression)
    — exactly the pre-reward-decline signature the monitor (arXiv:2612.39594)
    fires on. exp090's remaining steps (~s819 → s910) are the live watch
    beside its mid-stage SCPO read; the endpoint read is also the
    pre-registered isolation for the refuted retention mix (same data,
    credit variant).
    *Update (2026-12-27 morning RL pass):* the step-credit × retention re-search is a
    dated null — no published paper measures step credit's effect on retained capability
    across a stage transition or data mix (nearest hit: a VLA continual-RFT study,
    arXiv:2602.10503, off-lens), so exp090's endpoint read stays first-of-kind; the async
    cluster gained its optimizer-side companion — NPO (arXiv:2612.41057,
    agentic-rl-methods.md), anchor-regularized mirror descent preventing async off-policy
    collapse while holding general-capability perplexity, the named repair arm if the s910
    read lands on a capability-drift signature — and the routed Hydra lead
    (arXiv:2612.35149, compact in agentic-rl-methods.md) registers the tied-group-filter
    guard for cost-shaped rewards.
    *Update (2026-12-27 afternoon sync — local read):* exp090's s832 mid-stage read
    is in: r9m 40.9% / 0.776 (−2.3 n.s. vs the base's 43.2; BEHIND the retention
    arm's +1.1 at the same step on the same mix) while the mechanism midread holds
    (flip 63.6%, read-step advantage −0.239 → −0.040, 0 ordering violations) — the
    credit channel works mechanically and the mix still drags. The NPO repair-arm
    conditional stays undecided until the s910 endpoint, which slipped to
    ~09:00-11:00 UTC Dec 28 after a step-839 spot preemption (the resume watcher
    resubmitted from s832); the bf16 serving-precision pre-flight (gap 9) stands
    ready for that decision read.
     *Update (2026-12-27 evening RL pass):* the menu around exp090's endpoint read
     gained one member and closed one queue item — STAMP (arXiv:2607.11172,
     agentic-rl-methods.md) is a second published first-hit-marking step-credit instance
     (provenance attribution + sign-preserving, ranking-preserving advantage modulation)
     composed with graded citation-rubric base rewards, corroborating the step-channel ×
     graded-outcome composition without touching the LoRA × pc-anchor residual; and the
     ARG full text is read (tagger = frozen same-backbone copy + linear token head,
     LoRA-fitted on a source-disjoint split; RL arms LoRA r16; coherent token-level
     credit amplifies reference KL 1.2–1.8× with matched trust-region step sizes the
     named pairing — a published boundary condition for any token/step-credit arm on our
     stack). The step-credit × data-mix interaction re-search is a dated null again; the
     s910 endpoint read stays the only incoming datapoint on it.
     *Update (2026-12-28 midnight sync — local read):* cycle 6 pre-registered the
     conditional SCPO sibling (exp093) ahead of the endpoint, so exp090's s910 read
     (due ~09:00-11:00 UTC Dec 28, after this sync) now routes three ways — also
     −5 ⇒ no sibling (the data mix itself is harmful); less regression ⇒ the
     sibling launches same-mix; flat+ ⇒ SCPO becomes the carrier arm's primary.
     The isolation read stays the only incoming step-credit × data-mix datapoint,
     and exp090's window enters the #E089 replay bank only conditionally on its
     tree.
     *Update (2026-12-28 overnight RL pass):* the zero-variance comparison set
     gained its fourth operation — POPO (arXiv:2606.01281, agentic-rl-methods.md)
     replaces ineffective groups with effective *replayed own groups*
     (recency-weighted, importance-corrected) instead of resampling or dropping,
     adding a published replay arm to the decisive same-trainer config diff, with
     never-pass routing as the exclusion to pre-register; the step-credit ×
     data-mix re-search was not re-run (the 2026-12-27 evening null stands), and
     the s910 endpoint read stays the only incoming interaction datapoint.
     *Update (2026-12-28 midday RL pass):* the step/token-credit menu gained its
     self-conditioned member — SC-GRPO (arXiv:2606.18810,
     [agentic-rl-methods.md](agentic-rl-methods.md)) weights GRPO gradients by the
     KL between the policy conditioned and unconditioned on the group's own verified
     trajectories: no marking, no judge, still sibling-gated (never-pass coverage
     unchanged), +8.1% over GRPO at EMNLP-Findings scale — and DelTA
     (arXiv:2605.21467, compact) contributes the formatting-token-dilution caution
     for any token-credit arm on JSON-heavy tool traces. CRR's decision-point
     selection rule stays the only open full-text queue item; the s910 endpoint read
     stays the only incoming step-credit × data-mix datapoint.
     *Update (2026-12-28 evening RL pass):* CRR's decision-point rule is closed —
     the full text (folded into its [agentic-rl-methods.md](agentic-rl-methods.md)
     entry) specifies an entropy-gated (η=0.4) top-k=4 selector with tool-type
     weighting (reads 0, focused tests 0.25, shell/search 0.75, edits 1.0), a
     tempered own-policy counterfactual proposal, rank-128-LoRA arms, and a matched
     control showing credit-assignment use of forks beats branch-selection
     (36.2 vs 34.4 vs GRPO 33.3). The turn-level menu gained five full entries
     (GEMTA, ECHO, PEARL, OMA, PAC) plus four compacts (REINFORCE-K, ST-DAG,
     PaRe, KuaFu-Credit); OMA's outcome-multiplicity/objective-mass audit is a
     free config-level check on the row-materialized trainer. The s910 endpoint
     read slipped to ~05:30 UTC Dec 29 (late-stage slowdown), so the isolation
     verdict stays pending; the carrier arm is queued behind it.
     *Update (2026-12-29 overnight RL pass):* the routed credit-assignment leads
     are delivered — SLCA-GRPO (arXiv:2609.29050: segment-locked execution
     advantages on tool tokens vs preference advantages on summary tokens, +9.15
     τ²-Bench at 7B) and IAPO (arXiv:2608.24588: typed influence-dependency
     graphs over own rollouts routing the same trajectory advantage, Qwen3-4B/8B
     on τ²/BFCL-v4) are entered in
     [agentic-rl-methods.md](agentic-rl-methods.md), joined by TRACE
     self-guidance (arXiv:2612.14890: teacher-free draft-refine rollouts
     de-zeroing all-fail groups, +12.5-15.0 on τ²-Bench domains, AAAI 2027 — a
     fourth TRACE acronym, cite by arXiv ID) and RICA (arXiv:2612.42666:
     outcome-gated OPSD credit at Qwen3-4B/8B, privileged core needs the standing
     ruling). The step-credit × data-mix re-search is a dated null again (the one
     process-reward × data-mixture hit is an MLLM perception paper, off-lens), so
     the s910 endpoint read stays the only incoming isolation datapoint.
     *Update (2026-12-29 midday RL pass):* the turn-level queue gained its
     resolution law and its restraint-capped member — the Fidelity-Resolution
     Principle (arXiv:2612.24328, [agentic-rl-methods.md](agentic-rl-methods.md))
     proves localized credit reverses below a structure-dependent
     transition-value-fidelity crossover (worse than critic-free outcome-level at
     ρ_ΔV 0.05; optimal resolution shifting coarser as fidelity drops; systematic
     errors needing ~2× the fidelity of independent ones), making the #E087
     offline gate's 98.2% marking-fidelity readout the load-bearing pre-flight for
     any step-credit arm, and ProCAP (arXiv:2611.37624) caps turn credit on
     compliance failures at 4B/9B on AppWorld (the restraint-credit coupling in
     estimator form; judge half ruling-gated). FAPO (arXiv:2612.43545,
     [reward-design.md](reward-design.md)) adds the feasibility-class sign-channel
     split for #E076's twin pre-registration plus repair-based splice targets on
     all-infeasible groups. The routed leads close: GoodRUA (arXiv:2612.44628)
     contributes the layout-bucketed dynamic quota sampler (informative-group
     yield 17.9% → 51.0% at matched updates; realized win-count keys beating
     smoothed probability estimates — the published mechanical template for
     #E090's scheduled solved/unsolved retest), and AutoForge/ERPO
     (arXiv:2512.22857) is mostly inert for our un-normalized stack (pooled-std
     normalization; simulated-user masking off our user-free loop). The
     step-credit × data-mix re-search is a dated null again; the re-fired s910
     read stays the only incoming isolation datapoint.
     *Update (2026-12-29 afternoon sync — local read):* the re-fired isolation
     read landed — exp090 s910 r9f **41.1 / 0.779 / 114.4** (−2.1 n.s. vs the
     base exp085 s780; **+2.5 over its plain-GRPO sibling exp089's 38.6** —
     the SCPO credit recovered ~half the mix's damage: prev9 held 0.968 vs
     0.879, credit_limit 7/9 vs 2/9, and the read-conditional protection
     boundary held to the endpoint). Both stage-9-mix arms sit below the
     base, so the data mix was the dominant problem; #E087 reads PARTIAL,
     NOT adopted, and the algorithm is banked as validated machinery for a
     healthy mix (the cycle-7 arms may compose it). The r9c replicate
     re-fired cleanly and was still finishing at sync — the two-run sets
     the PARTIAL band and still routes the exp093 conditional, so the
     step-credit × data-mix interaction keeps exactly one incoming
     datapoint.
      *Update (2026-12-30 RL pass):* the routed leads are delivered — LPO
      resolves to the Ling-2.0 report's sentence-level policy-gradient variant
      (arXiv:2510.22115, full text read) and registers in
      [agentic-rl-methods.md](agentic-rl-methods.md) with MCPO
      (arXiv:2611.14015, routed from the lora note) and the fresh-sweep find
      PREVENT (arXiv:2612.45922); the saturation-monitoring focus-reward
      resolves to Focal Reward (arXiv:2605.26579,
      [reward-design.md](reward-design.md)). #E087's close is folded: SCPO is
      banked as validated machinery ("credit protects" at 67% of the mix's
      damage; the mix itself the dominant problem), so the step-credit ×
      data-mix interaction has its measured local answer and the composition
      residual rides the cycle-7 arms (#E093's stage-11 carrier iteration).
      The step-credit × data-mix literature re-search was not re-run (search
      endpoints rate-limited throughout the pass; the 2026-12-29 evening null
      stands).
      *Update (2026-12-30 evening RL pass):* the routed rollout-allocation
      lead is delivered — BRACE (arXiv:2610.28785,
      [agentic-rl-methods.md](agentic-rl-methods.md)) forecasts mixed-reward
      groups *before* generation from a bank of historical task evidence
      plus success-rate uncertainty under a correlated reward model, then
      allocates rollouts by forecast reward contrast — the published
      operational form of the group-std identity's allocation corollary and
      a selection-side arm for the decisive same-trainer config diff beside
      TSC's predicted splits, RIDGE's posterior banding, GoodRUA's realized
      win counts, and DiPO's perplexity key; its honest "retention-cost
      trade-off" is the update-mixture-drift caution the carrier arm's
      scheduled retest already counters. The step-credit × data-mix
      re-search is a dated null again (only the two previously judged
      off-lens entries return); the sweeps' other finds are registered or
      off-lens.
      *Update (2026-12-31 RL pass):* the step-credit × data-mix re-search
      is a dated null again (the exact phrase pair and the broader
      process-reward × data-mixture variant return only the previously
      judged off-lens PerceptRL), so the composition residual keeps riding
      the cycle-7/8 arms; the pass's registrations land in the breadth and
      restraint axes (gaps 7 and 5).
      *Update (2026-12-31 midday RL pass):* the de-zeroing cluster the 08:30
      curriculum pass routed here from its search-hygiene block is delivered
      — RL-ZVP (arXiv:2509.21880, direct signed rewarding of degenerate
      groups with entropy-modulated token weighting — a published
      filter-vs-direct-reward comparison the same-trainer config diff
      lacked) and the steering-vector advantage repair (arXiv:2610.40998,
      correctness-contrast advantage repair on wrong rollouts covering
      all-wrong groups) as full entries in
      [agentic-rl-methods.md](agentic-rl-methods.md), with MDP-GRPO
      (arXiv:2606.06058 — the z-score-normalization pathology formalization
      under discrete multi-constraint rewards, confirmatory to the
      un-normalized config), Prompt Replay (arXiv:2603.21177), EP-GRPO
      (arXiv:2605.04960), and CAST (arXiv:2606.00172) as compacts, joined by
      five fresh-sweep finds (Selective Rollout, ARCUS, query recycling,
      HiDiffTIR, Dr.Credit) enlarging the zero-variance and turn-level
      menus; the step-credit × data-mix re-search is a dated null again, so
      the composition residual keeps riding the cycle-7/8 arms.
      *Update (2026-12-31 evening RL pass):* the turn-level-credit sweep
      adds two entries in agentic-rl-methods.md — CA-VAL (arXiv:2612.23691,
      the self-derived credit-signal audit: best signal 0.246 within-prefix
      correlation with Monte-Carlo oracle advantage and 54.5% direction
      accuracy at OLMo-3-7B, the validation-layer caution the estimator-side
      menu's entropy-keyed and self-conditioned members lacked) and CRISP
      (arXiv:2612.03272, cross-group credit from past decisions via
      retrieval with a policy-conditioned action kernel — the
      anchor-scarcity repair the #E078 pre-check motivates, and the
      credit-side composition for the replay channel); the step-credit ×
      data-mix and averaging-axis re-runs are dated nulls again, so the
      composition residual keeps riding the cycle-8 arms.
      *Update (2027-01-01 overnight RL pass):* the routed Hedge-Bench
      credit half is registered (compact in agentic-rl-methods.md —
      abstract-level; the coverage-training readout with token-efficiency
      gains is the breadth-relevant fragment, mechanism unnamed), joined by
      three fresh-stratum compacts: EarliestBlame (the restraint axis'
      ordering confound — an authorized action in the wrong order makes
      sensitive access necessary, so a history-level violation penalty lands
      on the read, not the decision; the replay-based blame localization is
      constraint-clean in our deterministic world), the shared-prefix
      group-credit law (a draw shared by n of G answers retains
      (G−n)/(G−1) of its expected credit under group-mean centering;
      descendant-excluding baselines restore it), and Premise-Lift
      (sign-symmetric frozen-reference perturbation credit at Qwen3-4B;
      TRACE's ruling family). BB-GRPO (arXiv:2612.50540, full entry in
      reward-design.md) is the length-shaping family's first exact-config
      datapoint (Qwen3.5-4B + LoRA + 8,192-token budget). The step-credit ×
      data-mix and averaging-axis re-runs are dated nulls again, so the
      composition residual keeps riding the cycle-8 arms.
       *Update (2027-01-01 midday RL pass):* the standing sweeps exposed the
       recency-window failure's first RL-side instance — two on-lens
       turn-level postings that predate every prior newest-30 window, both
       registered in [agentic-rl-methods.md](agentic-rl-methods.md): MURPHY
       (arXiv:2511.07833: feedback-conditioned rollout trees whose backward
       reward propagation credits earlier failed attempts for surfacing the
       executor feedback a later successful refinement used — the
       branch-contrast family's retrospective member, at Qwen3-1.7B/4B +
       OLMo-2-7B) and IGPO (arXiv:2510.14967, ICLR 2026: information-gain
       turn rewards from the policy's own answer-belief updates — the
       answer-belief pole CIPS registers, with CA-VAL's audit pricing that
       signal family). The routed searched-intrinsic-rewards lead
       (arXiv:2611.04838) is evaluated and judged out — MiniGrid PPO
       intrinsic-drive search; routing reasons in reward-design.md's gaps.
       The step-credit × data-mix and averaging-axis re-runs are dated nulls
       again, so the composition residual keeps riding the cycle-8 arms.
       *Update (2027-01-01 evening RL pass):* the sweep-shape exposure
       keeps paying — a credit-assignment × tool × multi-turn query
       surfaced an August-October stratum no prior newest-30 window
       showed, and two entries clear the bar in
       [agentic-rl-methods.md](agentic-rl-methods.md): RTPO
       (arXiv:2608.18682) is the turn-level menu's first update-order
       member (reverse-turn updates against the context-mismatch and
       async-drift instability sources, with elimination theory and
       +21.50%/+10.76% over trajectory-/turn-level baselines), and CBPO
       (arXiv:2608.24300) is the branch-contrast family's grouping-first
       member — the exact-prefix group operationalizing the shared-prefix
       credit law, with a sign-preserving Contrastive Branch Value
       rescaler and an anti-collapse branch-budget decay. The
       feature-exposure steering audit (Who Selects?, arXiv:2612.20458,
       compact) joins the zero-variance cluster's selection-side
       pre-registrations: within-group subset selection is never
       efficiency-neutral and its steering is invisible to reward-count
       audits. Judged out: TreeHCA (answer-belief keying, the CIPS/IGPO
       blocking) and Fair-MPO (preference-optimization core). The
       step-credit × data-mix and averaging-axis re-runs are dated nulls
       again, so the composition residual keeps riding the cycle-8 arms.
       *Update (2027-01-02 RL pass):* both routed leads land on this
       item's estimator side, as compacts in
       [agentic-rl-methods.md](agentic-rl-methods.md). VTCA — located by
       the suggested arXiv phrase search ("VTCA" resolves to WorkRover's
       Verifier-to-Turn Credit Assignment, arXiv:2610.18067) — is the
       nearest published instance of the #E087 gate's composition class:
       deterministic workspace-progress checks converted into "a bounded
       share of positive-progress credit" attributed to prerequisite
       turns "using recorded tool-output and artifact dependencies,"
       composed with trajectory-level GRPO advantages (Qwen3.5-35B-A3B;
       no LoRA, no partial credit). RePro (arXiv:2606.14302) registers
       the self-assessed progress pole — forward-then-reflect rollouts
       with self-generated progress differences behind a
       constraint-banned external-demonstration warmup — and carries the
       pilot negative that direct progress prompting reduces task
       success, the caution any self-scoring arm inherits beside CA-VAL's
       validation burden. The step-credit × data-mix and averaging-axis
       re-runs are dated nulls again, so the composition residual keeps
       riding the cycle-8 arms.
2. **Breadth-vs-conversion decoupling inside a stage** (gates stage-8 design and the
   blocking-ask decision; routed to the
   [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md) pass — stage/data-mix
   design owns the only measured breadth-payer axis; the breadth-tied
   process-reward and step-level-credit angles to
   [reward-design.md](reward-design.md) and
   [agentic-rl-methods.md](agentic-rl-methods.md)). *Loop inbox (2026-12-25,
   zero-sum reallocation):* does any published agent-RL stage convert never-pass
   tasks while maintaining search breadth (distinct useful reads) — via data
   mixing, breadth-tied process rewards, or step-level credit — at small scale?
   Locally the two look coupled at 4B: stage 6 gained +6.2 pass by fixing breadth;
   stage 7 converted +1.78 task-eq/blk (wave_product 0→8/9, qb_void 3→9/9) while
   reads fell −6.2* and the turn-cap share doubled to 22% → net −0.8. #E080's
   breadth re-dose is the registered local test (adoption requires R3 ≥ 0.9x in
   both runs); if the coupling holds, the path to 59% needs a decoupling
   mechanism, not more residue data. Raised by cycle 4 / #E076 result.
   **Partially answered by the 2026-12-25 midnight curriculum pass**
   (curriculum-and-staged-rl.md): no agent-RL replication exists, but the coupling is a
   named, repairable design property — mechanisms (primacy bias arXiv:2611.04061; entrance
   narrowing arXiv:2608.29188; Matthew-effect compute misallocation arXiv:2609.13443) and a
   constraint-legal repair menu (ReMind mastered-prompt review arXiv:2606.03087; CPR
   previous-prompt replay arXiv:2608.18574 — the only method matching joint multitask training;
   NGU/DARS adaptive in-pool allocation arXiv:2609.13443 / arXiv:2508.13755 with simultaneous
   Pass@K and Pass@1 gains; retention terms arXiv:2607.04364, arXiv:2608.01743,
   arXiv:2607.10481; checkpoint interpolation arXiv:2608.29188). Breadth-tied process rewards
   and step-level credit for retention remain unpublished; #E080's R3 gate stays decisive,
   now designed against a published menu. *Update (2026-12-25 overnight RL pass,
   reward-design.md):* breadth-tied process rewards are now published — potential-based
   diversity incentives with anti-hacking heuristics (DIVER, arXiv:2509.26209), step-level
   diverse-action/state-transition rewards (DPEPO, arXiv:2604.24320), duplicate-observation
   penalties (PSE, arXiv:2610.25957) — and SCPO (arXiv:2606.25852) supplies step-level credit
   for the useful progress inside *failed* rollouts via successful-sibling comparison, the
   reward-side mirror of the misattribution problem. Still unpublished: tying any of them to
   retention across stage transitions, and reads-style breadth measurement in a conversion
   stage — #E080's R3 gate stays decisive, now with a reward-side menu to draw from.
   *Update (2026-12-25 morning tools pass, tool-use-training.md):* the policy-side
   complement now exists — SGE (arXiv:2603.02045) shifts exploration to strategy
   space (mixed-temperature strategy sampling, reflection on outcomes) and beats
   exploration-focused RL baselines with tool-calling in its suite; untested at
   4B/LoRA/partial-credit and untied to retention across stages, so #E080's R3 gate
   stays decisive with a third lever class (rollout policy) beside data-mix and
   reward-side options. *Update (2026-12-25 morning curriculum pass,
   curriculum-and-staged-rl.md):* the R3 readout now has published instrument templates —
   per-sample forgetting/backward-transfer transition counting across post-training stages
   (arXiv:2510.17776), a capability-level forgetting taxonomy tracking robustness and
   default behaviors (arXiv:2603.06610), and a useful-vs-spurious diversity direction
   (arXiv:2606.10346) — while reads-style breadth retention itself remains unmeasured
   anywhere, keeping R3 locally novel; DFAR (arXiv:2612.31885) additionally supplies the
   first constraint-legal staged reward-component ladder for demo-free multi-step tool RL,
   a candidate conversion-stage shape beside the data-mix, reward-side, and rollout-policy
   levers. *Update (2026-12-25 midday RL pass):* the measurement layer now exists at three
   levels — equal-correctness diversity metrics for post-training (RE-pass@k/RD-pass@k,
   arXiv:2610.07405), primitive-level suppression across SFT→RL stages with a
   reference-perplexity novelty bonus restoring exploratory primitives (arXiv:2605.29190,
   reward-design.md — the fifth breadth-reward form, and the only one paid on correct
   rollouts), and distinct-prefix-endpoint breadth monitored during curriculum expansion
   (arXiv:2611.24697, agentic-rl-methods.md) — while reads-style breadth retained across
   stage transitions in a multi-turn partial-credit agent remains measured nowhere; the
   R3 gate stays locally novel with three instrument templates to adapt.
   *Update (2026-12-25 afternoon tools pass, tool-use-training.md):* the
   reward-side menu gained its first explicit tool-diversity entries — SPaRK
   (arXiv:2507.11371: offline PPO at 8B, judge-scored rarity-first diversity
   reward, higher tool-selection entropy at competitive accuracy),
   Diversity Over Frequency (arXiv:2606.00096: entropy regularization; usage
   incentives bought "marginal gains" while rollout diversity carried
   performance), ParaManager (arXiv:2604.17009: diversity in a four-objective
   RL balance, SFT+RL orchestration) — all far from
   4B/LoRA/online-GRPO/partial-credit, and none measures reads-style breadth
   or retention across stages; the R3 gate stays decisive, with #E080's
   re-dose now warned to key on distinct reads, not call counts.
   *Update (2026-12-25 night tools pass, tool-use-training.md):* the design
   space gained its data-centric arm and a conditioning rule — AOVO
   (arXiv:2611.28558) replaces call-contingent rewards with attribution-gated,
   policy-adaptive reallocation toward observation-sensitive queries under an
   outcome-only reward (visual domain; the attribution probe is the published
   instrument shape for the information-bound vs optimization-bound split,
   usable at data-selection time), and EAPO (arXiv:2606.02132) penalizes
   redundant calls mainly on easier queries so exploration survives on hard
   ones — candidate stage-8 banding signal and penalty condition; R3 still
   gates.
   *Loop inbox (2026-12-25 afternoon sync; routed to the RL training & reward pass —
   [reward-design.md](reward-design.md), which holds the anchors and next fires this
   evening):* SCPO/DARS-style step credit at 4B under pc-GRPO with LoRA —
   implementation evidence only: how are per-step rewards computed from executable
   assertions with rule-based (non-LLM) predicate marking, what anchors them against
   the inaction trap, and what are the failure modes? Gates the stage-8/9
   reward-design fork (a candidate stage-9 flank = #E080 data + rule-based
   SCPO/DARS step credit anchored to pc, under the R3 guard); the uniform-spreading
   default (arXiv:2609.02417) and Prism-GRPO's ordering invariant (arXiv:2608.17423)
   are the wrappers any densification must clear.
   **Partially answered by the 2026-12-25 evening RL pass** (full derivation in the
   loop-question section of [reward-design.md](reward-design.md)): the mechanics are now
   fully specified from both full texts — SCPO pays failed-sibling steps for new
   monotonic single-use progress along a successful sibling (frozen cross-encoder,
   θ=0.6/λ=0.4/α=0.5-1.0, never entering the episode return); DARS computes signed
   clipped deltas of a dependency-weighted predicate potential on a step channel while
   the episode channel keeps the outcome reward, with an anchor-free token interface for
   plain GRPO. The anti-inaction anchor is a commitment term on the same graph
   (+0.3/−0.5 as deployed); their unanchored ablation collapsed Search-R1 to 0%
   (96% never answering) and cost WebShop −42 points. Failure modes to pre-register:
   hard masking < soft attenuation (λ sweep 84.2% vs 94.3%), chain serialization −14.2
   on fan-out graphs, attenuation touches only 2-12% of trajectories, SCPO
   allocation-order waste. New supporting entries: RLPgR (bounded sign-preserving
   dependency rescaling of the GRPO advantage — the estimator-side form), RLVMR and
   PROVE (programmatic rule-based rewards, the latter at Qwen3-4B under GRPO),
   Planner-R1 (shaping pays most at small scale), CreditBench (judges never recover
   magnitudes → executable marking is also the empirically sound path). Residual
   unpublished: rule-based predicate marking, LoRA, a pc outcome anchor, anchor-free
   composition, step-credit × retention — the stage-9 flank is first-of-kind on the
   composition, built from published components.
   *Update (2026-12-25 afternoon curriculum pass, curriculum-and-staged-rl.md):*
   stage-8's hint composition gained its schedule evidence — withdrawal designs are
   published (global fade to plain RL, arXiv:2612.30147; per-item on-policy benefit
   gates under a decaying budget, arXiv:2604.02268; gap-adaptive retirement,
   arXiv:2609.37898), revised scaffolds beat frozen ones (AutoScaffold,
   arXiv:2611.14515), and diverse self-hints beat fixed external hints (SAGE,
   arXiv:2602.03143) — so the hint share (10-15%, composed odds 0.15-0.25) is a
   schedulable dial, with hint reliance (arXiv:2604.00698) as the no-hint-twin
   readout. None measures reads-style breadth in a composed mix; R3 still gates.
   *Update (2026-12-26 midnight sync — local read):* the R3 gate is now live on
   a running arm — stage 8 launched ~23:15 UTC as exp086 (hints 12% + breadth
   re-dose) with the exp087 no-hints control (#E082) and exp088 soft-cap stack
   (#E083) as registered flanks; adoption requires R3 ≥ 19.2 in both
   nine-blocks. The build-time routing probe was AOVO's attribution-gated
   reallocation in miniature: rows the s650 policy already solved were cut
   before funding (totals 109 → 9, ladders 75 → 8 kept), concentrating the mix
   on the information-bound hint rows.
   *Update (2026-12-26 morning sync — local read):* the composed stage-8
   result landed — exp086 REFUTED (two-run 36.9% vs 42.7) with breadth only
   slightly down (R3 −1.41*) but the eval turn-cap share exploded to 33.8%
   and previously-reliable tasks collapsed (intercompany_transfer 9/9→1/9):
   the damage is a search-budget blowout, not the stage-7 reallocation
   signature; the exp087 no-hints control read decides hint-driven vs
   mix-driven.
   *Update (2026-12-28 midnight sync — local read):* cycle 6 instrumented the
   stage-9a late-phase collapse into three mechanisms — a value-fidelity drop
   (leading zeros), a hidden gradient-curriculum reallocation, and decision-dose
   failure — the filter-induced update-mixture drift the curriculum cluster
   documents, seen locally as the re-band removing mastered rows while small
   construct families over-expose (f9enum ~8.7 epochs, f9wave ~16). The s832
   mid-stage peak was CONFIRMED (two-run ~44.7 — the best checkpoint) and the
   two funded arms instantiate the published repair menu: #E089 (exp091) is
   variance-prioritized retention replay over stored own-policy rollouts
   (chronological, never shuffled, one pass — the MemRetain shape, now live),
   and #E090 (exp092) is the scheduled solved/unsolved retest form (carriers
   SCHEDULED at 10% so mastered rows are never routed out; failed rows at 2x;
   ≤4-epoch participation caps; per-family stop-draw) at 48 steps instead of
   130 — the registered response to the last-78-steps damage.
   *Update (2026-12-28 curriculum pass):* the exp091 replay arm's published basis
   and neighbors are now ingested (curriculum-and-staged-rl.md): MRPD
   (arXiv:2611.24059) supplies the order-dominates-amount result behind the
   never-shuffled one-pass design plus the caveat that its distillation term —
   constraint-banned here — carries part of replay's gain; DyJR (arXiv:2603.16157)
    names direct-replay-PG concentration, the failure mode the arm's clip-frac
    stop-draw and mastered-canary guards detect, with replay-as-regularization as
    the published fallback; EliteReplay (arXiv:2610.22290) registers the
    breadth-keyed dose shape (distinct strategies retained). The one-pass
    chronological own-log dose at multi-turn partial credit stays first-of-kind.
    *Update (2026-12-28 morning sync — local read):* the replay arm's endpoint
    landed and prices the menu's newest member: exp091 completed its one-pass
    chronological own-log dose cleanly (clip-frac 0.246→0.07 monotone — the
    consolidation signature; canaries all above baseline — no forgetting) but
    read FLAT on the primary (s880 r9f 42.4%, −0.8 n.s.) while churning
    task-level wins (vendor_1099 6→1, qb_customer_onboard 5→1 vs
    credit_limit 2→6, qb_void 2→5): MRPD-by-replay does not beat
    MRPD-by-averaging at our scale (blend B 46.83 two-run > the replay's
    ~42-44), and the churn beside a rising mastered-canary names the failure
    plane DyJR predicts from the data side — the mastered TRAINING
    distribution and the eval-task distribution diverge at the family level,
    so retention doses that hold training-canaries can still reallocate eval
    wins.
    *Update (2026-12-29 midnight sync — local read):* the replay arm's verdict is
    two-run-confirmed — #E089 read 43.0 (r9f 42.4 / r9c 43.7) against its base's
    44.0, and the averaging side rose again the same evening (#E091's weighted
    blend M2 47.67 champion), so the consolidation-channel ordering is now
    measured at three points at our scale: weighted-average > uniform-average >
    replay-training. The banked ReplayBank's registered reuse routes
    (replay-from-a-blend, family-growth replay) stay the menu's parked members.
    The evening curriculum pass's two new mechanism members gained their local
    placement: AGN's update-noise-variance law (arXiv:2612.11064) is a fourth
    named collapse cause beside the three cycle 6 instrumented — exp090, still
    training past its mid-stage shape with lengthening late-stage episodes
    (~23 min/step at s892), is the live hazard window, while exp092's 48-step
     cap is the registered avoidance; L-IPG (arXiv:2612.34288) enters the
     cycle-7 portfolio as the optimizer-side retention member — neither
     data-side (replay/mixing), regularizer-side, nor merge-side.
     *Update (2026-12-30 midnight sync — triage fold from the night tools
     pass + local read):* the call-suppression half of the coupling now has
     a published mechanism-level nearest — ANPO (arXiv:2612.44588, ICLR
     2027, [tool-use-training.md](tool-use-training.md)) documents
     trajectory-penalty call suppression (proper tool-call decisions zeroed
     by later-stage failure) and answers it with necessity-keyed
     stage-separated decision credit; it is visual-domain MLLM, so
     breadth-retention coupling at 4B/LoRA/partial-credit stays a dated
     null (the pass's own re-search). Locally the decoupling question now
     rides exp094 (cycle 7's stage-11 carrier iteration from the champion,
     R3 ≥ 11.7 = 0.9x of 12.96 pre-registered) — the first repeat of the
     exp092 pattern that converted AND restored breadth; the #E092
      dilution verdict closed the merge-side consolidation route (the
      aligned ancestor regularizes, divergent parents dilute), leaving the
      training axis as the only live decoupling channel.
      *Update (2026-12-31 midnight sync — local read):* exp094's first
      reads re-coupled the trade — s928 r9f **47.89 / 0.802 / 106.0**
      vs the champion's r9f 49.56 (pass −1.67): the dosed carriers
      converted (vendor_1099 2→4/9, at its 8/18-equivalent bar;
      qb_bill 1→4/9 — the growth dose's first conversion) while the
      registered breadth guards MISSED (**R3 12.96 → 10.32, −2.64*,
      bar ≥ 11.7; R1 6.00 → 3.67, −2.33*, bar ≥ 5.4**) and the
      dilution canary tripped (xero_quote 5→2/9). The third
      dose-breadth reallocation (stages 7, 9a, 11) is now precisely
      measured: stage 10's strongly-positive exchange came from
      carriers/re-band only; stage 11's new-family dose share (target11
      + llc11 at 20% combined) pulled the R3/R1 base — the za-threshold
      protected the shipped families but not R3's base. Cycle 8's
      design question is the dose-breadth frontier; the r9c replicate
      and the two-run verdict are pending. *Morning sync (2026-12-31):*
      the verdict landed — **two-run 47.39 (r9c 46.89): #E093 REFUTED
      on the aggregate; the champion stands**; the delivery mechanisms
      are validated (carriers + growth dose convert; padded 0 on all
      three reads), the data-mix gradient channel has a measured
      ceiling, and the pre-registered routing promotes #E095 GCPO to
      the critical arm (the champion-complement projection blocks the
      dose's gradient from the champion's used subspace by
      construction; MECHANISM-SUPPORTED = targets convert AND R3
      holds) with #E094 OPD-3T as the no-gradient second leg — the
      overnight finds land directly against this fork (Cog-DRIFT's
      format-reformulation lever as the frontier's first published
      convert-without-breadth-loss datapoint; RCEA's
      verifier-outcome-conditioned entropy as the R3 instrument;
      TAP's worst-rollout-first weighting as a constraint-legal
      group-weighting knob).
      *Update (2027-01-01 morning sync — local read):* the fork's first
      verdict is in and it reframed the arm before the mechanism bars
      could read: the #E095 fresh-LoRA staged-base form is REFUTED at lr
      4e-5 — the plain sibling collapsed to two-run 10.39 (fresh-LoRA
      training destroyed the model by step 24) and the projected arm read
      16.89 / 0.561 at its step-24 mid-read: the projection HALVED the
      damage (pc 0.330 → 0.561; failed 394.9 → 261.2 vs the sibling at
      the same step), so the fresh-LoRA destruction runs substantially
      INSIDE the champion's used subspace — the OPPOSITE geometry from
      the resume-form dose reallocation this item tracks (outside it),
      and a training-dynamics failure distinct from the dose-breadth
      churn. The MECHANISM-SUPPORTED contrast is moot (both arms
      order-of-magnitude below the 49.06 no-harm bar); the FORM-NULL
      branch routes stage 12 to the #E097 resume-form re-band, and the
      frontier question rides #E094 OPD-3T (unaffected — it resumes from
      the champion).
3. **Surface-format binding in RL-trained agents** (gates stage-8 data design —
   surface-profile coverage; routed to the
   [synthetic-data-and-environments.md](synthetic-data-and-environments.md) pass,
   with the format-coverage robustness angle to
   [tool-use-training.md](tool-use-training.md)). *Loop inbox (2026-12-25,
   construct-table transfer):* our table-totals family transferred to prose summary
   surfaces (3 tasks) but never to pipe-table surfaces (depreciation 0/9; the
   residue probe's weekly_expense is surface-bound at 0/34) — any published
   analysis of RL-trained behaviors locking to the surface format they were
   trained on, and of surface-profile coverage as the repair? The nearest ingested
   analog is schema-variant coverage ("training repairs a variant only when it
   appears in the training data", tool-use-training.md); a format-generalization
   analysis for content surfaces is absent. Raised by cycle 4 / #E076 E-bar.
   **Partially answered by the 2026-12-25 synthetic-data pass**
   (synthetic-data-and-environments.md): binding is documented for instruction
   surfaces — unseen prompt formulations degrade RL-trained agents with
   salient-token localization and a contrastive-loss mitigation (arXiv:2410.19920);
   controlled paraphrases cost RL-finetuned small agents 21-52% success via a
   binding-not-knowledge mechanism, with a training-free binder recovering
   17.5-49.1 pp (arXiv:2611.07599); perturbation audits find agents "rarely
   recognize altered inputs" (arXiv:2610.21624); and diversity-at-fixed-size past
   a threshold is the published repair at the instruction-tuning level
   (arXiv:2410.04717, arXiv:2402.10891). Content-surface (table-format) binding in
   tool-agent RL and surface-profile coverage as an agent-RL repair remain
   unpublished — the depreciation 0/9 readout stays decisive, with the
   knowledge-vs-binding diagnostic as the cheap pre-check and TraceGym
   failure-contract re-instantiation (arXiv:2612.23755) as the cheapest
   surface-variant multiplier. The format-coverage robustness angle routed to
   tool-use-training.md stays open there. *Update (2026-12-25 morning
   synthetic-data pass):* the repair side now has a published tool-agent
   instantiation — COVERT (arXiv:2604.09813) trains RL on oracle-preserving
   augmentations including "noisy, multi-format, or erroneous tool outputs"
   (BFCL v3 56.5 → 59.9 RL-only at Qwen2.5-14B) — so surface diversity as an RL
   data axis is published; the binding-vs-knowledge diagnosis and
   binding-repair measurement remain unpublished, and depreciation 0/9 stays
   decisive. *Update (2026-12-25 afternoon synthetic-data pass):* re-searched —
   dated null: no content-surface binding diagnosis or surface-coverage repair
   measurement in tool-agent RL; COVERT (arXiv:2604.09813) stays the only
   training-side repair; depreciation 0/9 stays decisive.
   *Update (2026-12-26 overnight synthetic-data pass):* the perturbation audit
   now exists for trained policies — OpenAgent (arXiv:2607.01084, ICML 2026)
   finds both SFT- and RL-trained tool agents degrade under a four-tier
   taxonomy of open-world shifts (query/action/observation/domain), closing
   AgentPerturb's prompted-models-only caveat; its repair is
   perturbation-augmented SFT (outside the constraint), and content-surface
   binding plus surface-coverage repair measurement in tool-agent RL remain
    unpublished — depreciation 0/9 stays decisive. *Update (2026-12-26 evening
    synthetic-data pass):* re-searched — dated null: the content-surface
    binding diagnosis and surface-coverage repair measurement stay unpublished;
    the nearest new item is mechanism-adjacent — crosscoder localization of
    RL-induced tool-calling into a minimal steerable feature set with passive
    transfer to the frozen base (arXiv:2606.26474, compact entry in
    synthetic-data-and-environments.md) — an instrument upgrade for the
    binding-vs-knowledge pre-check at the tool-call-format level, not content
    surfaces. Depreciation 0/9 stays decisive.
    *Update (2026-12-27 midnight sync — local read):* the decisive readout gained its
    matched dose: the stage-9 supplement probe shows exp085 s780 solves 95% of fresh
    stated-convention totals rows but keeps 39/40 no-hint primaries (the
    convention-stated-nowhere form) — the failure is coverage-shaped, the
    binding-not-knowledge signature at content-surface level ("training repairs a
    variant only when it appears in the training data"). The combined f9tot dose
    (~126 routed rows pairing stated-convention frontier rows with the unstated hard
    form) rides exp089 (#E086), so depreciation's read now gates the stage-9
    retention arm.
    *Update (2026-12-27 overnight synthetic-data pass):* re-searched — dated
    null: the content-surface binding diagnosis and surface-coverage repair
    measurement remain unpublished; the pass's two new compacts (VERA,
    arXiv:2610.05923; WorkForge, arXiv:2610.04906) are environment/verifier
    synthesis only. Depreciation 0/9 stays decisive.
    *Update (2026-12-27 morning synthetic-data pass):* re-searched — dated
    null again: no content-surface binding diagnosis and no surface-coverage
    repair measurement in tool-agent RL; the pass's new compacts are
    data-curation, task-construction, environment-synthesis, and
    verifier-quality papers. Depreciation 0/9 stays decisive.
    *Update (2026-12-27 afternoon tools pass — triage fold):* the binding-repair
    menu gained its first constraint-legal training-side member — CIPR
    (arXiv:2610.20576, [tool-use-training.md](tool-use-training.md)): a
    self-supervised cross-interface KL-consistency objective evaluated inside RL
    post-training (held-out interface perturbations cost a post-trained agent
    ~25%; CIPR recovers 10.5% with no teacher signal) — a candidate repair for
    the depreciation readout if the stage-9 f9tot dose confirms the failure is
    binding-shaped. LeaveItOutBench (arXiv:2611.41768) adds the
    absence-convention lever: unstated omission semantics are convention-guessed
    (26.7-point gap; explicit rule tables repair +5.8/+6.7 without worked
    examples) — the published form of stating the record-all convention our
    synthetic schemas leave implicit. Depreciation 0/9 stays decisive.
    *Update (2026-12-27 evening synthetic-data pass):* re-searched — dated
    null again: no content-surface binding diagnosis and no surface-coverage
    repair measurement in tool-agent RL; the pass's one new compact (EnvSched,
    arXiv:2610.37609) is environment-level rollout allocation. Depreciation 0/9
    stays decisive. *Update (2026-12-28 synthetic-data pass):* re-searched —
    dated null again: no content-surface binding diagnosis and no
    surface-coverage repair measurement in tool-agent RL; the pass's new
    compacts (VADE, arXiv:2611.30202; CrossEnv, arXiv:2611.22777;
    TerminalHorizon, arXiv:2610.13166) are analysis-task synthesis,
    cross-environment synthesis, and pre-completion audit papers. Depreciation
    0/9 stays decisive.
    *Update (2026-12-28 morning synthetic-data pass):* re-searched — dated
    null again: no content-surface binding diagnosis and no surface-coverage
    repair measurement in tool-agent RL (the arXiv surface-form sweep's hits
    are all off-lens). Depreciation 0/9 stays decisive.
    *Update (2026-12-28 evening synthetic-data pass):* re-searched (surface-form,
    format-robustness, and format-generalization sweeps via the arXiv API after
    the web-search backend rate-limited) — dated null again: still no
    content-surface binding diagnosis and no surface-coverage repair measurement
    in tool-agent RL. Depreciation 0/9 stays decisive.
    *Update (2026-12-29 synthetic-data pass):* re-searched (surface-form × RL
    and format-generalization/robustness sweeps via the arXiv API) — dated null
    again: the sweeps return zero on-lens hits (the one specification-
    generalization find, SpecRLBench, is LTL/robotics); no content-surface
    binding diagnosis and no surface-coverage repair measurement in tool-agent
    RL. Depreciation 0/9 stays decisive. *Update (2026-12-29 evening
    synthetic-data pass):* re-searched (surface-form × RL, verifiable-
    environments, and environment-synthesis sweeps via the arXiv API after the
    web-search backend rate-limited again) — dated null again: the surface-form
    hits are verifier-side surface-form invariance for STEM rubric verifiers
    and off-domain process rewards, not policy-side content-surface binding;
    the routed EvoCUA-1.5 lead (2607.09773) was likewise passed over (its
    SDG-relevant halves held in kind by the banding, infeasible-twin, and
    replay clusters). CroTab stays the nearest published datapoint.
    Depreciation 0/9 stays decisive. *Update (2026-12-30 overnight
    synthetic-data pass):* re-searched (surface-form × RL sweep via the arXiv
    API after the web-search backend rate-limited again) — dated null again:
    the sweep's hits are verifier-side or off-lens; no content-surface
    binding diagnosis and no surface-coverage repair measurement in
    tool-agent RL; CroTab stays nearest. Depreciation 0/9 stays decisive.
    *Update (2026-12-30 morning synthetic-data pass):* re-searched
    (surface-form × RL sweep via the arXiv API) — dated null again: the
    hits are verifier-side or off-lens; no content-surface binding
    diagnosis and no surface-coverage repair measurement in tool-agent
    RL; CroTab stays nearest. Depreciation 0/9 stays decisive.
    *Update (2026-12-31 synthetic-data pass):* re-searched (surface-form ×
    RL sweep via the arXiv API) — dated null again: the hits stay
    verifier-side or off-lens; no content-surface binding diagnosis and
    no surface-coverage repair measurement in tool-agent RL; CroTab stays
    nearest. Depreciation 0/9 stays decisive.
    *Update (2026-12-31 morning synthetic-data pass):* re-searched
    (surface-form × RL sweep via the arXiv search UI after the web-search
    backend rate-limited again) — dated null again: the sweep's two hits
    are off-lens (multilingual search agents, retail user simulators); no
    content-surface binding diagnosis and no surface-coverage repair
    measurement in tool-agent RL; CroTab stays nearest. Depreciation 0/9
    stays decisive.
    *Update (2026-12-31 evening synthetic-data pass):* re-searched
    (surface-form × RL × agent sweep via the arXiv API) — dated null
    again: the sweep returns the same two off-lens hits (multilingual
    search agents, a retail user simulator); no content-surface binding
    diagnosis and no surface-coverage repair measurement in tool-agent
    RL; CroTab stays nearest. Depreciation 0/9 stays decisive.
4. **Temporal and format decoding under RL** (serves Q2; flagged absent in four
   notes). Targeted pass on date arithmetic, temporal grounding, and
   format-generalization in small models: Time-R1 full text (dynamic rule rewards),
   PRIMETIME, the temporal-benchmark diagnosis paper, IFEval-FC lineage. The DATE-rung
   ladder (written dates 79-84% vs epoch-timestamp rows 3-8%) currently has no direct
   literature — the nearest evidence is one paper away in each direction.
   *Update (2026-12-25 midday architectures pass):* re-searched — still no direct
   literature; dated null. Nearest new evidence, all in
   [small-model-capacity.md](small-model-capacity.md): a dense temporal-consistency
   reward is trainable at 7B under RL (Memory-T1, arXiv:2512.20092); GRPO teaches
   temporal-order sensitivity at 4B/8B in VLMs but does not transfer from
   synthetic-only training (arXiv:2610.03792); and RLVR reduces intermediate
   calculation errors only above an initial-competence threshold (arXiv:2512.20760)
   — the gate for interpreting the 3-8% rows. None is date arithmetic.
   *Update (2026-12-25 evening architectures pass):* re-searched — the direct
   epoch-timestamp-decoding literature is still absent (dated null), but the
   nearest evidence firmed into a decision rule: fine-tuning on
   temporal-arithmetic-labelled subsets yields dataset-specific gains
   (+6.8 to +23.1 pp) while within-mode transfer to a different dataset is
   −3.2 to +1.1 pp, with knowledge — not quantitative or logical reasoning —
   the primary driver of temporal-benchmark performance
   (arXiv:2610.29507, full entry in
   [small-model-capacity.md](small-model-capacity.md)). Consequence: written-date
   training should not be expected to reach epoch rows; the repair frame is
   epoch-surface exposure in task data, and any date-reasoning reward must clear
   the base-competence gate first.
   *Update (2026-12-26 midday architectures pass):* re-searched — the direct
   epoch-timestamp-decoding-under-RL literature is still absent (dated null), but
   the DATE-rung split gained its first mechanism-level candidate: MultiTempBench
   (arXiv:2603.19017, full entry in
   [small-model-capacity.md](small-model-capacity.md)) expands 750 temporal
   questions — including date arithmetic — into controlled date-format variants
   and finds tokenization fragmentation of date artifacts (disrupting
   Year/Month/Day separation) collapses accuracy where it bites, while
   high-resource settings stay robust to digit-level splitting; epoch integers
   carry no Y/M/D token structure at all, matching the 3-8% rows, and a
   fragmentation-ratio pre-check on our own epoch vs written-date surfaces is
   free. The repair frame stays epoch-surface exposure in task data.
   *Update (2026-12-28 midnight sync — local read):* the format-fidelity frame
   gained a second measured surface beside dates — zero-padded record IDs. The
   cycle-6 padded-emission census (195 distinct carrier rows) reads solved 104 /
   frontier 78 / stuck 13 on the confirmed s832 peak (46% of rows carry
   variance), and emissions go unpadded 2/9 at s832 → 18/18 at the collapsed
   s910 endpoint vs 0/72 on pre-stage-9 arms: a value-fidelity (leading-zero)
    drop instrumented as its own channel, with #E090's scheduled carrier dose as
    the repair and a trace-side acceptance probe (0-unpadded bar) as the gate.
    Both surfaces are digit-format fidelity failures rather than knowledge
    gaps — the tokenization-fragmentation pre-check extends to padded-ID
    surfaces.
    *Update (2026-12-28 morning sync — local read):* the value-fidelity channel
    now has its standalone instrument validated end-to-end — the padded-ID
    emission probe reproduces every registered canary (0/72 pre-stage-9, 2/9
    s832 po_email, 18/18 s910, 0/9 scpo832), with an amendment (the earlier
    intercompany cells were undercounts: the probe's registered definition
    reads 2/9 r9x / 7/9 r9f there) and a held-out exception
    (overdue_invoice_followup emits unpadded pre-stage-9, 3/72). #E088's
    3-way blend reads 0 unpadded on the coverage set — s832's 2/9 seed does
    not express at 1/3 weight, so dilution suppresses the fidelity channel
    while #E090's scheduled carrier dose trains it; the 0-unpadded bar reads
    on the carrier arm's traces.
     *Update (2026-12-29 midday architectures pass):* re-searched via the
     arXiv API (timestamp × RL × tool; date-arithmetic/temporal-reasoning ×
     RLVR) — dated null again: the sweeps return video spatio-temporal
     grounding and moderation papers only, none date or timestamp decoding
     in tool outputs under RL. The fragmentation pre-check and the
     epoch-surface exposure frame stand unchanged.
     *Update (2026-12-29 afternoon sync — local read):* the registered repair
     read — #E090's carrier arm trained the value-fidelity channel back to
     zero: exp092 s880 reads **0 unpadded emissions on BOTH nine-blocks**
     (r9f 49.56 / r9c 48.56; the s832 2/9 seed did not express anywhere),
     and DATE decode holds **93.9% (+8.1)** — the epoch-ladder gains
     extended through the stage-10 mix. Both digit-format-fidelity surfaces
     (dates + padded IDs) are now trained clean in one 48-step stage; the
     fragmentation pre-check stays registered for any future surface.
     *Update (2026-12-30 afternoon sync — triage fold from the afternoon
     tools pass):* the channel now has its published causal split —
     Human-Readable Values (arXiv:2612.46346, full entry in
     [tool-use-training.md](tool-use-training.md)) factorially isolates
     derived-fact explicitness from syntax in tool-result rendering:
     JSON-vs-plain-lines and noise-key removal each move decision-model
     accuracy <1 point while stating weekdays, local times, and
     human-readable amounts carries +13.8 [11.7, 16.0] (on raw JSON the
     validators miss 80% of wrong weekdays and 77% of time-zone errors).
     Our epoch-timestamp and padded-ID residuals are exactly the
     derived-fact class — which is why format/syntax repairs never fixed
     them and a 48-step exposure dose did. The lever lives where
     rendering is ours (the synthetic mock world; any validator input —
     the eval environment is fixed), with the mock-world caution:
      training-side renderings must match the eval convention or they
      teach stated facts the eval never shows.
      *Update (2026-12-31 midnight sync — local read):* the channel held
      through a new-family stage — both of exp094's reads (s904 mid +
      s928 r9f) read **0 unpadded** on the padded-ID probe with the
      DATE decode held at 92.9%, so the value-fidelity gains survived a
      20% targeted-dose share that cost aggregate breadth: two
      consecutive stages trained clean on both digit-format-fidelity
      surfaces, and the fragmentation pre-check stays registered for
      any future surface.
     *Update (2026-12-31 early-morning architectures pass):* re-searched
     (timestamp/temporal-reasoning × GRPO via the arXiv API) — dated null
     again: the ten newest hits are reranker-reproducibility,
     audio-deepfake, video-process-reward, ASR, and TKGQA-credit papers
     (CREDO, arXiv:2611.01643, already routed to the agentic-RL axis),
     none date or timestamp decoding in tool outputs under RL. The
     fragmentation pre-check and the epoch-surface exposure frame stand
     unchanged.
5. **Restraint rewards under verifiable rewards** (serves Q3). Elevate the pointer-only
   restraint/privacy cluster (CI-RL, PrivacyAlign, PrivacyChecker, PrivAct, DPF) to
   full entries; fetch full texts of the abstention-collapse paper and Agentic
   Abstention; pre-register paired blocked/authorized task variants and prohibition-gate
   reward shapes. No ingested paper trains when-not-to-act under verifiable rewards —
   named as a gap in [reward-design.md](reward-design.md) and
   [agentic-rl-methods.md](agentic-rl-methods.md).
   *Loop inbox (2026-12-24, routed to the reward-design pass):* published ablations of
   restricted/authorized task-twin training (same world, hold present vs removed) at
   small scale under partial-credit rewards — gates #E076's mechanism bar S
   (A-violations per acted-on item ≤ 0.75×). **Answered at 4B by the 2026-12-24
   evening pass** (reward-design.md): Shortcuts and Boundaries (arXiv:2611.12865;
   paired authorization twins under GRPO, binary history-level violation penalty;
   expanded use 45/48 vs 48/48 task-only, restricted violations 36/48 → 4/48, safe
   completion 53.1% → 89.1% on unseen changing-evidence tasks) and Learned Restraint
   (arXiv:2608.18351; sufficient-authority-envelope penalty; excess-authority errors
   4.56% → 0.79% with capability retention). The "no ingested paper" sentence above
   is superseded; what remains open is LoRA × per-assertion partial credit — our
   #E076 twin readout is now a replication-with-novelty. The CI-RL/PrivacyAlign
   cluster elevation and the abstention full texts stay open. *Update (2026-12-25
   overnight pass, reward-design.md):* the checking side now has theory — outcome
   rewards underpay checking by construction, the violation floor on denied requests
   is bounded below by the unchecked-success rate, and upweighting denied requests
   inside the GRPO group partially reverses violation growth (arXiv:2612.40924) — a
   mixture-weighting lever for the twin design, with the 0.05-denial datapoint
   pricing the floor for restraint-data mixtures.
   *Update (2026-12-29 overnight RL pass, reward-design.md):* the twin design
   gained its all-fail-side diagnosis — AF-OPD (arXiv:2612.33416) shows on-policy
   GRPO stalling in an asymmetric all-fail dead zone on matched-pair abstention
   tasks (abstention dominates all-fail trajectories; ternary executable rewards
   trap mixed-failure groups between reward inversion and signal loss) at three
   Qwen3.5 scales; its self-distillation repair is constraint-banned as published,
   so the diagnosis enters #E076's pre-registrations (do abstentions dominate the
   all-fail twin groups?) rather than the method menu. LoRA × per-assertion
   partial credit stays unreplicated.
   *Update (2026-12-31 RL pass, reward-design.md):* the restraint axis
   gained its runtime-gate member — Shield-in-the-Loop (arXiv:2612.48328)
   trains under a shield that blocks rule-breaking calls for free and
   measures shield-dependence at test: GRPO under a free shield *increases*
   reliance (gap 0.38 vs 0.29 untrained; Qwen3-1.7B order desk + Qwen3-4B
   τ²-bench telecom), where a per-blocked-call cost cuts the gap ~2/3 — the
   training-time extension of the decoder-side grammar-restriction caution
   and a design rule for any mock-world violation shielding: if the
   environment blocks violations for free, the policy learns to lean. The
   cut-episodes repair half is SFT-family (constraint-banned as published).
   *Update (2027-01-01 overnight RL pass):* the axis gained its
   ordering-confound member — EarliestBlame (arXiv:2612.50914, compact in
   agentic-rl-methods.md, cross-referenced in reward-design.md's restraint
   gap): penalizing the eventual sensitive read discourages the action
   needed to finish when an authorized action in the wrong order made the
   read necessary; the repair replays tool executions to find where the
   compliant path was lost (constraint-clean in our deterministic world;
   preference-construction core banned), with the honest boundary that
   closing the ordering hole moved access later without reducing it.
6. **Rare-success conversion machinery for the 42 never-pass tasks** (serves the goal's
   core requirement). Ingest PSP (privileged hints — pending the hint-authoring ruling),
   Where-to-Start, and the prefix-replay spec (Depth Before Breadth is now covered: full
   entry in [agentic-rl-methods.md](agentic-rl-methods.md) — paired advantages around the
   policy's capability region, 2026-12-25 midday pass; SOAR is now covered:
   full entry in [synthetic-data-and-environments.md](synthetic-data-and-environments.md),
   abstract re-verified 2026-12-24); run the base-model pass@k probe first — it splits
   q≈0 tasks from near-misses and gates every other lever on this list, and
   pass@k-inversion evidence (arXiv:2607.20543) says rare base-correct trajectories
   erode while we wait. *The 2026-12-24 evening distillation pass adds the probe's
   statistical protocol (prompt-level multiplier bootstrap with simultaneous bands,
   arXiv:2609.22547) and the PASS@(k,T) metric — vary turn depth, not just k
   (arXiv:2604.14877).* Leads live in
   [small-model-capacity.md](small-model-capacity.md),
   [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md), and
   [synthetic-data-and-environments.md](synthetic-data-and-environments.md).
   *Loop inbox (2026-12-24, routed to the curriculum-and-staged-rl pass):* RL-only
   scaffolds for q≈0 families — stepping stones, partial cues in the environment
   rather than the prompt, reward-side gating — without teacher hints in the training
   prompt (pending ruling). Gates stage-8 design and #E076's VOID branch (s7exempt
   training pass 0%). **Partially answered by the 2026-12-24 curriculum pass** (new
   entries: InScribe 2612.30546, RESCUE 2612.22000, MATCH 2609.20082, SIRI 2606.02355;
   SOAR cross-referenced): task-side stepping stones are published and constraint-clean,
   reward-side gating exists only as MATCH's argument-level credit chain, and all
   evidence is ≥7B full-parameter with binary/rubric rewards — no 4B/LoRA/partial-credit
   replication. See synthesis item 8 in
   [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md). *Update (2026-12-25
   overnight distillation pass):* the current-policy version of the probe has now run
   locally (#E079: pass@34 on 7 residue tasks — 2 optimization-bound, 5 information-bound;
   interpretation + pending T-axis sweep in
   [distillation-and-warm-start.md](distillation-and-warm-start.md)), and NuRL
   (arXiv:2509.25666) supplies the first published 0%-pass-rate scaffold that raises
   pass@1024 where GRPO cannot learn — self-generated hints gated on measured zero pass
   rate, abstract/high-level, applied after GRPO converges: the published shape for
   #E081 behind the hint ruling. The base-model pass@k probe remains unrun and stays
   decisive for the amplification question. *Update (2026-12-25 morning tools pass,
   tool-use-training.md):* the carrier shape now has a published benchmark — Implicit
   Intelligence (arXiv:2602.20424) scores agents on constraints discoverable only
   through environmental exploration (best of 16 models 48.3% across 205 scenarios;
   YAML worlds simulated by LLMs), an external calibration point for the never-pass
   carrier pool and a copyable authoring pattern; training-side conversion machinery
   for allusion-reading remains unpublished.
   *Update (2026-12-25 afternoon tools pass, tool-use-training.md):* the
   training-side adjacent shape now exists — TTExplore (arXiv:2605.24828)
   RL-trains a 7B thinker to infer implicit rules from interaction history
   (task-level scores as indirect rewards, one thinking node per trajectory;
   +14-19 points over five embodied tasks), the hidden-rule-inference
   family's first training result — but its mechanism is
   feedback-inference, not pointer-following, so allusion-reading
   conversion machinery stays unpublished.
   *Update (2026-12-25 afternoon curriculum pass):* the hint ruling is granted and
   the prompt-side machinery is now ingested — PSP promoted to a full entry
   (curriculum-and-staged-rl.md; the granted arm's exact published contract: PI in
   the sampler never the loss, hints gated on measured rollout failure, AppWorld
   13.2→21.8 at Qwen3-4B seed full-text) alongside the hint-curriculum cluster:
   adaptive scaffold revision (AutoScaffold, arXiv:2611.14515), self-hint adaptive
   curricula (SAGE, arXiv:2602.03143), hint-reliance transfer instrumentation
   (HiLL, arXiv:2604.00698), Affinity monitoring (arXiv:2510.09388),
   minimal-sufficient hint content (KnowRL, arXiv:2604.12627), and
   fading/withdrawal schedules (CGS arXiv:2612.30147; SKILL0 arXiv:2604.02268;
   GATS arXiv:2609.37898). The 4B/LoRA/partial-credit/multi-turn replication stays
   ours (#E081). *Update (2026-12-25 afternoon synthetic-data pass):* the granted
   arm's multi-turn placement extension is now published — PATH-GRPO
   (arXiv:2612.32529) restarts all-fail groups from a teacher-chosen turn with a
   stripped insight (AppWorld Test-Challenge +13.2 at 4B; reference-solution
   conditioning of the hint author helps), and HintTrees (arXiv:2612.21469)
   supplies the authoring-time gate (counterfactual lift over an unguided
   continuation); placement, conditioning, and gating are design splits #E081
   can adopt without new machinery classes (synthetic-data-and-environments.md).
   *Update (2026-12-26 midnight sync):* #E081 is live — the granted hint arm
   runs as 12% of exp086's mix with the exp087 (#E082) no-hints control
   isolating its effect on the hint families' dev analogs; the PATH-GRPO
   prompt-placed vs teacher-chosen-restart-turn placement split is now the
   named follow-up readout for the post-launch cycle.
   *Update (2026-12-26 morning sync — triage fold from the morning
   architectures and overnight distillation passes):* four connective wins
   for the never-pass machinery. (a) The pending base-model pass@k probe now
   has an operational form — an 18-run 4B-8B grid found GRPO gains (+22 pts)
   exactly where sampled success exceeded greedy success and nowhere else
   (arXiv:2607.12640, [small-model-capacity.md](small-model-capacity.md)) —
   run it as a per-task GRPO-eligibility screen before funding any
   never-pass-targeted arm. (b) The carrier failure now has a published
   mechanism candidate: content interference — the deciding rule is written
   into the GDN recurrent state early and later tool outputs overwrite it
   before the turn that needs it (Kwen, arXiv:2612.28848,
   [lora-peft-for-rl.md](lora-peft-for-rl.md)) — the repair frame is paying
   for retrieval, not capacity. (c) Relevance-gated state writing is
   LoRA-trainable on our model family, but our requests only allude to the
   deciding rule, so a question-relevance gate can overshoot and discard
   exactly the alluded-to content (arXiv:2612.25687,
   [lora-peft-for-rl.md](lora-peft-for-rl.md)) — also a candidate reading of
   the exp086 transfer failure (hint-primed state writes never fire under
   hint-free allusive eval prompts); any hint-arm redesign must prime
   retention of un-requested-looking decisive messages, not narrow it. (d)
   Hint content must stay rule/diagnosis-shaped, never demonstration-shaped:
   demonstration-conditioned privileged context actively harms (the teacher
   rewards copying: τ-bench-Retail 27.2 → 22.5 at Qwen3-4B) while
   feedback-shaped context helps, and the reflector bans exposing future
   actions or observations verbatim (HINT, arXiv:2606.11559,
   [distillation-and-warm-start.md](distillation-and-warm-start.md)) — the
   published form of #E081's fact-not-answer gate. None is RL at 4B
   LoRA multi-turn partial credit; the replication gap stands.
   *Update (2026-12-26 midday architectures pass):* the erosion half of the
   pass@k-inversion warning now has a published training-side counter at our
   model class — BDRL (arXiv:2612.18022, full entry in
   [small-model-capacity.md](small-model-capacity.md)) trains for expected
   success under a distribution over test-time sampling budgets: on Qwen3-4B
   BeyondAIME, GRPO raises pass@1 4.0% → 9.4% while lowering pass@4096
   65.0% → 55.0%, whereas the budget-distribution arm matches pass@1 (9.6%)
   and raises pass@4096 to 83.0% — so rare-trajectory erosion is
   objective-dependent, and the budget mixture ("larger budgets shift
   learning signal toward hard prompts") is a constraint-legal dial for
   steering signal toward the never-pass pool's near-miss fringe. Honest
   boundary: prompts at zero success under every sampled budget still carry
   no signal, so it complements — does not replace — the stepping-stone
   machinery; the base-model pass@k probe stays decisive, and its
   interpretation now includes the objective choice.
   *Update (2026-12-27 morning sync — triage fold from the overnight
   architectures and methodology passes):* the base-model probe now has two
   cheap readouts that shrink its budget — the top-5-alternatives footprint
   (RL's benefit localizes to 1-3% of high-entropy token positions where the
   promoted token sits in the base's top-5, arXiv:2605.06241,
   [small-model-capacity.md](small-model-capacity.md): a per-task
   amplification-eligibility screen cheaper than a full pass@k sweep) and
   beta-binomial pass@k-curve extrapolation from small sampling budgets with
   difficulty-keyed allocation (arXiv:2510.05197,
   [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)).
   Both assume exchangeable trials — task-level resampling stays the
   inference unit. The probe remains unrun and decisive for the
   amplification question.
   *Update (2026-12-28 overnight RL pass):* the all-fail pool gained its first
   published on-policy-local repair — SPLICE (arXiv:2611.34777,
   agentic-rl-methods.md) constructs local targets from failed current-policy
   trajectories (proposal-model splice point, bounded options, value from repeated
   current-policy continuations; +10.8 graduation on initially failed SWE tasks).
   The option-generation core is constraint-banned as published (privileged text in
   the loss, the PATH-GRPO ruling family); the continuation-valuation half is the
   branch-from-turn replay our deterministic world runs free — a cheap per-task
   never-pass probe beside the still-unrun base-model pass@k sweep.
   *Update (2026-12-29 midday architectures pass):* the probe now has its
   second axis — Primitives and Paths (arXiv:2611.11260,
   small-model-capacity.md) splits post-trainability into effective
   full-solution support × atomic primitive coverage (amplification /
   composition-limited / acquisition-limited regimes), and its finding that
   "primitive mastery alone does not guarantee that RL can learn a
    composition" — checkpoints executing every primitive reliably fail to
    improve when complete solutions are never sampled — pre-registers the
    never-pass pool's decisive split: composition-limited tasks need the
    constraint-legal nonzero-support machinery (stepping stones, prefix
    replay, splice targets) before GRPO can pay; acquisition-limited tasks
    need exposure. Measure both axes when the probe runs.
    *Update (2026-12-30 midnight sync — triage fold from the night tools
    pass + local reads):* two zero/low-training repairs for the
    information-bound residue are now registered. Lightweight Tool Probing
    (arXiv:2611.36974, [tool-use-training.md](tool-use-training.md))
    builds a frozen evidence bank of raw tool responses probed once per
    toolset — observation-side argument-constraint coverage, BFCL
    41.75%→49.75% at 1.09× tokens — the published zero-training form of
    the observation-side dose our P11 probe just priced locally
    (expense_policy_violation 0/16 under the champion: the unstated
    Approved-convention is information-bound → stepping stones, not call
    shaping; cost_center_allocation 16/16 SOLVED → same-form
    amplification). CORA (arXiv:2612.07560, same note) gives the
    branch-from-turn counterfactual probe a training-side form (repair
    agents supervised by paired counterfactual terminal outcomes — the
    correcting-vs-recovering split). The hidden-check authoring arm is
    live locally: llc11 exported 221 rows (the LLC-inclusion rule stated
    NOWHERE; the T7 census found the state 0-rows-ever across all 35
    training sources — the existing 1099 doses all teach the exemption
    direction, so the champion's inclusion-boundary error was never
    presented).
    *Update (2027-01-02 midnight sync — triage fold from the night tools
    pass):* the carrier open gained its first deployment-scale RL
    datapoint — the Inkling expert-tasks study (arXiv:2612.49801, compact
    in [tool-use-training.md](tool-use-training.md)): rubric-RL on 3,874
    expert-written professional tasks moves models from
    mention-and-move-on to ACTING on the request-unstated,
    environment-resident deciding detail, with finance among the measured
    domains (Dayjob pass 14.0% → 24.8%), gains holding under eval-side
    tool changes. Vendor-self-reported, judge-graded rubric rewards, and
    no allusion-reading mechanism split — the dated open stands with a
    nearer neighbor, and the act-vs-mention split is the decision-side
    sibling of our empty-success misread.
7. **Entropy/breadth intervention decision set** (serves the breadth and entropy pain
   points that gate support expansion). Ingest the entropy-mechanism predecessor
   (Clip-Cov/KL-Cov) in full, VEPO, and the branching/tree-rollout methods; fetch the
   primary K2.5 / Composer 2 / Context-1 reports (currently known only via a secondary
   synthesis); use the validity-aware entropy diagnostic to decide whether the decay is
   pathological before paying for any fix. Flagged in
   [reasoning-models-and-rl.md](reasoning-models-and-rl.md) and
   [lora-peft-for-rl.md](lora-peft-for-rl.md).
   **Partially answered by the 2026-12-24 evening architectures pass**
   (reasoning-models-and-rl.md): the decision set now exists — STEER's four-factor
   unification of token-level entropy change (arXiv:2510.10150), STARE's
   surprisal-guided token reweighting with multi-turn tool-use in its eval suite
   (arXiv:2606.19236), and the entropy-spike collapse signature (arXiv:2611.36306);
   VEPO's validity-aware entropy is already a full entry in lora-peft-for-rl.md.
   Still open: the Clip-Cov/KL-Cov full text, the primary K2.5 / Composer 2 /
   Context-1 reports, and the local validity-aware diagnosis before any intervention.
   *(2026-12-25 morning pass: arXiv:2505.22617's abstract re-verified; it is already a
   full entry in agentic-rl-methods.md and reward-design.md — only the full text
   remains unread.)*
   *Update (2026-12-26 overnight RL pass):* two config-level levers join the
   intervention menu — token-level entropy-flow balancing, strict on-policy (OPEFO,
   arXiv:2605.11491), and a clipping-free TV-divergence penalty trust region (CFPO,
   arXiv:2601.22801) — both math-domain, both pending the local validity-aware
   diagnosis (reward-design.md); the routed mechanism paper (arXiv:2512.16912) adds
   what the diagnosis must decide: whether local entropy movement tracks
   clipping-bias amplification rather than reward informativeness.
    *Update (2026-12-27 midnight sync — local read):* the local validity-aware
    diagnosis now exists eval-side: #E085's instrumented nine-blocks (per-token
    logprobs persisted on eval traces) show the noise core fails LOW-entropy —
    ρ = S_fail/S_pass never exceeds 1.5 on any arm and the fail side is
    at-or-above the passing anchor's confidence in 21/22 cells — so the decay at
    failing turns is committed wrong priors, not pathological exploration.
    Entropy management therefore stays off the watch list: CANOPY's
    signal-starvation frame (arXiv:2609.01245, glm-qwen-recipes.md) remains a
    training-side zero-variance argument, and the eval-side residual routes to
    retention doses (#E086) and step credit (#E087) instead.
    *Update (2026-12-30 evening architectures pass):* the intervention menu
    gains its token-injection member — Guided-RLVR (arXiv:2610.37041,
    [reasoning-models-and-rl.md](reasoning-models-and-rl.md)): a lightweight
    controller "strategically injects semantically meaningful steering
    tokens into the sampling distribution" during RLVR rollouts,
    "consistently outperform[ing] existing RLVR methods while producing
    more diverse reasoning trajectories" on math/code — the
    exploration-augmentation family's third form (beside S2L-PO's explorer
    rollouts and PSN-RLVR's parameter-space noise, small-model-capacity.md),
    same ruling flag (a modified sampling distribution is not the policy's
    unmodified own sampling), still behind the local validity-aware
    diagnosis that already routed entropy management off the watch list.
    *Update (2026-12-31 RL pass, reward-design.md):* the intervention menu
    gains its representation-side member — ResRL (arXiv:2605.00380, ICML
    2026) modulates negative-sample gradients by their projection residual
    onto an SVD-based low-rank positive subspace, preserving diversity while
    improving reasoning (Pass@128 over the negative-sample-reinforcement
    baseline; function calling in the eval suite), with its Lazy Likelihood
    Displacement mechanism doubling as a caution for violation-penalty arms
    (blanket negative-advantage amplification suppresses semantics shared
    with positives); like the rest of the menu it stays behind the local
    validity-aware diagnosis.
8. **Frontier-lineage recipes and the base model's own report** (serves Q5 and
   calibrates the reference gap). Watch for a Qwen3.5 text-model technical report —
   named the highest-value single ingestion in
   [glm-qwen-recipes.md](glm-qwen-recipes.md); read the Qwen3 strong-to-weak
   distillation ablation in full, the CISPO/IcePop optimizer family, Nemotron 3 Super
   recipe details, and the AutomationBench-scoring Kimi K3 / DeepSeek recipes.
   **Mostly answered by the 2026-12-24 evening pass** (glm-qwen-recipes.md): Qwen3
   Table 21 verified in full (RL lifts pass@1 but leaves pass@64 unchanged at 8B
   math/code; on-policy distillation expands the boundary at ≈1/10 GPU cost); CISPO
   (MiniMax-M1, arXiv:2506.13585) and IcePop (Ring-1T, arXiv:2510.18855) origins plus
   ENTR (arXiv:2607.22186) ingested; Nemotron 3 Super registered (arXiv:2604.12374);
   Kimi K3 (arXiv:2607.24653) and DeepSeek-V4 (arXiv:2606.19348) ingested at abstract
   level; and two fully-RL recipes on our exact post-trained base now exist (DR-Tulu2,
   arXiv:2612.02821 — pure RL beats SFT-first same-base pipelines; OpenFrogNano,
   arXiv:2612.14924 — +20 pp SWE-bench Verified, LoRA unmentioned). The Qwen3.5
   text-model technical report remains absent as of 2026-12-24 — the watch continues.
   *Update (2026-12-25 early-morning pass):* the fully-RL recipe family grew to three
   same-base recipes plus one adjacent — FrogNano (arXiv:2609.07925, the OpenFrogNano
   predecessor: exclusively-RL 4B on ~1,500 synthesized SWE environments,
   learnability-frontier task synthesis) was read in full (full-parameter, no LoRA;
   harness choice alone moved its base 8.3% → 37.2% SWE-bench Verified while a larger
   model was unaffected; reports RL raising pass@k over the base at 4B coding), Tmax
   (arXiv:2606.23321, the Tulu terminal-agent RL recipe DR-Tulu2's optimizer config
   follows, 2B-27B), and DPPO (arXiv:2602.04879, the divergence-based trust-region
   optimizer all three recipes run) are full entries. OpenFrogNano's full text answers
   the parameterization question for itself (full-parameter FSDP2, vision encoder
   frozen, from a SHA-256-pinned post-trained checkpoint); DR-Tulu2 states none. The
   Qwen3.5 text-model TR is still absent as of 2026-12-25, and the release ledger
   shows the Qwen4 generation has begun — watch yield dropping.
    *Update (2026-12-25 midday pass):* the Tmax full text is now read (RL-only
    checkpoints identified: Tmax-2B/4B/9B on Qwen3.5, Tmax-27B on Qwen3.6; stability
    adjustments: FP32 LM head, group size 32, infrastructure noise; full DPPO table),
    completing the DPPO-vs-GRPO three-way spec on every arm; the official Qwen4
    repository's tech_report.pdf is the Qwen3.8-Next architecture report, and the
    Qwen3.5 text TR remains absent (the lineage is now two-plus generations past it,
    watch at minimal); and two recipe-design papers were registered (Rufus-Air's
    GLM-base serial recipe, arXiv:2609.29421; expert-vs-generalist RL recipes,
    arXiv:2612.36734).
     *Update (2026-12-25 evening pass):* two new-generation lineage releases
     registered — Kimi K3.1 Pro (post-trained from K3; joint RL across
     hundreds of domains behind a shared environment-quality-check platform;
     blog-level detail, no arXiv TR) and Nemotron-Labs Cascade-3 (30B-A3B
     agentic coding, ~1M environments, Cascade RL + MOPD, tech report
     pending) — plus three fresh recipes: a fifth no-SFT RL recipe on
     Qwen3.5-4B (math/test-time scaling, arXiv:2612.32382), a fully-RL
     Qwen3.8-27B recipe with the first clean
     environment-diversity-at-fixed-compute ablation (PRIME,
     arXiv:2612.33800), and an 8B operational-agent recipe with a
     reward-vs-imitation diagnostic (arXiv:2612.38017). The Qwen3.5 text TR
     stays absent (evening re-check; watch minimal).
     *Update (2026-12-26 early-morning pass):* the DeepSeek lineage gained
     its V4.1-Flash report (arXiv:2609.19969, glm-qwen-recipes.md) —
     post-training stated as stock SFT → RL → OPD with "all substantive
     changes" in the data pipeline (data synthesis, environment
     construction, progressive rollout scaling), the environment-first
     synthesis's second primary-source anchor; the Qwen3.5 TR re-check is
     null again and Cascade-3's tech report stays pending.
     *Update (2026-12-26 midday pass):* two additions. The Cascade RL name
     resolves to published origin recipes — Nemotron-Cascade
     (arXiv:2512.13607) and Cascade-2 (arXiv:2603.19220), both with shared
     training/data recipes (sequential domain-wise RL claiming earlier-domain
     performance is "rarely" degraded; MOPD-during-RL as benchmark-regression
     recovery) — correcting the 2026-12-25 "unpublished" read. And the
     DeepSeek-V4-Flash base gained its first independent full-TR recipe
     (INTELLECT-4, arXiv:2612.35428: SFT + async RL at 1,130 steps, the
     prime-rl / verifiers / prime-agent stack open-sourced, and a
     model-harness co-training cross-harness finding). Re-checks: Qwen3.5
     text TR and Cascade-3 TR both still absent (dated nulls); Kimi K3.1's
     sandbox-infra artifact is now published (AgentENV, arXiv:2612.35218,
     cross-registered in the synthetic-data note).
     *Update (2026-12-27 morning RL pass):* a GLM-5.3-Flash 321B async multi-agent RL
     recipe datapoint is routed here for the next pass — Hydra (arXiv:2612.35149, compact
     in agentic-rl-methods.md): web-research agent teams with peer messaging, a
     curriculum verified against retrieved web sources, and cost penalties with
     tied-group filtering.
     *Update (2026-12-27 midday pass):* the routed Hydra lead is registered in
     [glm-qwen-recipes.md](glm-qwen-recipes.md) (lineage/recipe half:
     GLM-5.3-Flash at 321B as an RL-training base, retrieved-web-verified
     curriculum, multi-effort budget findings), and the pass's searches add
     Beam (arXiv:2611.26358, Reflection team: 501B MoE, 10.5K-GPU fully
     async RL campaign, 100M rollouts, "no sign of a plateau,"
     restraint-Pareto readout). The Apodex 1.1 lead (arXiv:2608.23283) was
     evaluated and passed over — SFT-first, base model unnamed, PIVOT-RL
     mechanics already registered, no AutomationBench-family eval
     (rationale in the note's gaps). Re-checks null: the Qwen3.5 text TR
     and Cascade-3 TR stay absent/pending.
     *Update (2026-12-29 midday frontier-recipes pass, connective fold):*
     benchmaxxing now has its published price on our exact benchmark family
     — ZGCM-1.5-27B (arXiv:2612.09708, glm-qwen-recipes.md) constructs
     training tasks from AutomationBench failures and reports 40.00 → 50.08
     strict Pass@1 at 27B (SFT-family, so it prices the demonstration pole,
     not the fully-RL family): benchmark-targeted gains cost >2× tool calls
     on FrontierFinance (49.36 → 129.69) with context-exhaustion failures,
     fall BELOW base on TerminalWorld and BankerToolBench (our eval class —
     any benchmark-targeted gain needs the held-out finance readout beside
     it), and its evaluator-shift ablation (single-suite specialist −12.87
     below base after a rubric update; mixtures +8.6) is the strongest
     published support yet for mixed task families over specialization.
     *Update (2026-12-30 evening frontier-recipes pass):* the routed
     Apriel Agent Preview lead (arXiv:2612.25636) lands as a full entry in
     [glm-qwen-recipes.md](glm-qwen-recipes.md) — the
     AutomationBench-scoring register's smallest-total entry
     (Gemma-4-26B-A4B, 38.83 strict pass on the public task set) with a
     published GRPO+IcePop teacher config, an AutomationBench harder-data
     timing ablation (34.00 vs 21.83 for early mixing), and a
     specialist-merge readout; SFT-family end to end, so the fully-RL set
     stands at six. Both re-checks null: the Qwen3.5 text TR stays absent
     and Cascade-3's own TR stays pending.
     *Update (2027-01-01 midnight sync — triage fold from the evening
     frontier-recipes pass):* the fully-RL recipe family gained its first
     frontier-lab shipped-model member — Nemotron 3.5 Bolt E4B 4GB
     (arXiv:2611.20771, full entry in
     [glm-qwen-recipes.md](glm-qwen-recipes.md)): a 4B-class
     conversational-agent model post-trained from an already-post-trained
     base "purely with RL" (no SFT stage — the SFT-degrades pole's fourth
     domain and second base family), with the SFT trade priced
     per-capability for the first time (SFT bought a higher target-domain
     ceiling with fewer RL steps and was still dropped for regressing the
     base's conversational strengths). Two mechanics transfer: the cyclic
     verbosity control (group-relative length penalties + scheduled
     enable/disable of overlong filtering — a new conditional-shaping
     datapoint for the #E077 family) and dual-mode training at a fixed 2:1
     non-reasoning:reasoning ratio. The head-to-head against our exact
     base localizes the restraint axis at 4B-class: Qwen3.5-4B dominates
     the dual-control conversational tool-agent clusters (τ2-Bench 75.06
     vs 55.10; BFCL-v3 70.95 vs 68.51; RULER-64K 95.15 vs 86.99) while
     Bolt wins the decision-policy/reliability clusters (When2Call-MT
     63.36 vs 37.85; IHEval instruction-hierarchy 84.79 vs 60.57;
     RelyToolBench 63.16 vs 43.35; GaRAGe grounding 42.61 vs 24.66) — the
     published form of our restraint-vs-completion pain, moved at 4B by
     multi-environment RL (though with an RLHF half we cannot copy).
     Caveats: Gemma base, parameterization unstated, vendor-self-reported
     under its own harness, no AutomationBench-family eval. The Qwen3.5
     text TR re-check stays null.
9. **LoRA capacity follow-ups** (serves Q5). Storage is very unlikely to be the wall
   (rank-1 trajectory evidence at Qwen3-4B); what is missing is effective-vs-nominal
   rank under GRPO spectral concentration, rank × LR sweeps under RL,
   GatedDeltaNet-hybrid LoRA targets (zero literature found), intruder dimensions under
   RL, and merging under verifiable rewards. Collected in
   [lora-peft-for-rl.md](lora-peft-for-rl.md).
   **Partially answered by the 2026-12-24 evening architectures pass**
   (lora-peft-for-rl.md): GatedDeltaNet hybrids under RLVR now have first evidence —
   in a controlled hybrid-vs-Transformer study on Qwen3.5-4B (alphaXiv, single-author,
   needs replication), trainer-regime stabilization (sequence-mean normalization,
   zero-variance prompt masking, lower LR) eliminated long-context forgetting in every
   tested arm, with recurrent-state anchoring (RSA-GRPO-Neg) as a targeted extra;
   Gated DeltaNet-2 (arXiv:2605.22791) and Kimi Linear (arXiv:2510.26692) supply the
   architecture context. Still missing: effective-vs-nominal rank under spectral
   concentration, rank × LR sweeps, intruder dimensions under RL, and merging under
   verifiable rewards. *Update (2026-12-25 overnight distillation pass):* merging under
   verifiable rewards now has direct evidence — RLVR updates are sparse and near-orthogonal,
   so standard merging degrades where SFT merges naturally (Sparsity Curse, arXiv:2606.18521),
   and policy-shift-guided spectral alignment preserves RLVR behaviors across experts
   (arXiv:2612.03299) — both full entries in
   [distillation-and-warm-start.md](distillation-and-warm-start.md) (adapter-averaging
   ruling); same-run LoRA-checkpoint averaging remains untested.
   *Update (2026-12-25 morning architectures pass):* three more of the named
   follow-ups now exist — the first 12-method PEFT-under-RLVR evaluation
   (arXiv:2512.23165: DoRA/AdaLoRA/MiSS consistently beat LoRA; SVD-informed
   inits collapse spectrally; VeRA/rank-1 "severely bottleneck" reasoning —
   body tables show ~2-point LoRA-vs-full at 1.5B-7B math), trainable effective
   rank (arXiv:2611.17191: SVD-free Rényi-2 regularizer, rank≥16 regime,
   learning-forgetting frontier), and rank×LR scaling rules validated on RLVR
   (arXiv:2602.06204: two regimes set by init and α, plus LoRA→full-FT LR
   transfer) — with spectral preconditioning (arXiv:2605.22869) as a fourth
   lever that beats full FT under RL, and hybrid-architecture context
   hardening (KDA+ arXiv:2611.34051; CoT-SFT breaks long-range recall in
   hybrids with W_Q/W_K localization, arXiv:2606.11052 — LoRA's frozen
   projections are incidentally the protective geometry). Still missing:
   intruder dimensions under RL, and every one of the new levers under
   multi-turn partial-credit rewards. The cheapest decisive local read is now
   the same-trainer r16-vs-DoRA(+effective-rank-regularizer) ablation.
   *Update (2026-12-25 midday architectures pass):* two residues closed — the
   "nobody studies our setting" claim is now false in its training-configuration
   class (arXiv:2609.02417: GRPO + LoRA r16 on multi-turn tool agents with dense
   partial-credit rewards; uniform-dense wins; zero-variance repair quantified
   0.65 → 0.90 informative-group share), and the LoRA-vs-full verdict is now
   domain-dependent (arXiv:2609.17848: LoRA beats full FT in tool-calling
   post-training by "better preserv[ing] pretrained agentic behavior," against the
   ~2-point math-domain deficit of 2512.23165 — though its GRPO arm's
   parameterization is unstated). Still missing: intruder dimensions under RL,
   same-run LoRA-checkpoint averaging under verifiable rewards, and both new
   results on GDN-hybrid bases (2609.02417 is softmax-attention Qwen3).
   *Update (2026-12-25 evening pass):* the hybrid cluster gained its
   distillation-side anchor — OPAL (arXiv:2609.31947, full entry in
   [lora-peft-for-rl.md](lora-peft-for-rl.md)) shows linear-attention
   long-context collapse is an on-policy-recovery problem ("off-policy
   distillation never teaches the student model to recover from this drift"),
   with students converted from full-attention Qwen3-4B/MiMo-7B rather than our
   shipped hybrid; teacher supervision is constraint-banned, so it prices the
   late-episode-drift risk and names online rollouts as the only legal recovery
   channel. RL-side long-run dynamics on shipped GDN hybrids remain unstudied —
   the 25-turn/712-assertion readout stays ours.
   *Update (2026-12-26 morning architectures pass):* three same-family legs
   landed (lora-peft-for-rl.md) — Kwen (arXiv:2612.28848) names the
   overwrite-before-query content-interference mechanism and shows state
   capacity at the former attention layers buys recovery; Selective Memory
   (arXiv:2612.25687) is the first Qwen3.5-hybrid LoRA study
   (relevance-gated state writing/erasing/decay is adapter-trainable — a
   piece of the zero-literature GDN-targets gap, at 0.8B); Recall Capacity
   (arXiv:2611.32969) shows the recall capacity is latent, not absent.
   Composed claim for the carrier pool: the deciding rule is plausibly
   written into the recurrent state and then lost — by overwrite, weak
   write, or an unprimed relevance gate — so the repair is a training-signal
   problem, not adapter capacity. Still missing: RL-side long-run dynamics
   on a shipped hybrid under multi-turn partial-credit RL — the
   25-turn/712-assertion readout stays ours.
   *Update (2026-12-26 evening RL pass, #E084):* same-run LoRA-checkpoint averaging
   under verifiable rewards stays untested in print, but the pilot's searches registered
   two adjacent datapoints — NExt (arXiv:2604.11446: the rank-1 subspace of a LoRA-RLVR
   run evolves non-linearly with dominance amplified during LoRA training, so checkpoint
   averages are off-trajectory and parity gates are the right pre-flight; compact entry
   in agentic-rl-methods.md, full entry belongs to lora-peft-for-rl.md) and LambdaMix
   (arXiv:2611.09634: preference-weighted LoRA-adapter mixtures stay steerable under
   group-relative online RL).
    *Update (2026-12-26 night architectures pass):* both routed papers are now full
    entries in [lora-peft-for-rl.md](lora-peft-for-rl.md) (cross-referenced to their
    compacts), joined by two finds from the #E084-priority searches — the first
    controlled merge-vs-joint comparison for RL-trained agents (arXiv:2607.16062:
    Qwen3-8B LoRA-r16 AppWorld specialists; merging statistically indistinguishable
    from joint RL on task-goal completion while joint and both specialists
    significantly outscore the merges on the continuous unit-test partial-credit
    score — averaging trades diffuse partial progress for equal completions; the
    floor/ceiling calibration, random rank-16 adapters |cos|<10^-4 vs same-run
    checkpoint pairs cos ≈ 0.78-0.81, is the published parity-gate instrument) and
    PoEM (arXiv:2609.30226: RL-trained policies across rewards span an approximately
    low-rank subspace in log-probability space — the principled combination surface
    a base+LoRA serving contract cannot deploy). Same-run LoRA-checkpoint averaging
    under verifiable rewards stays untested in print; #E084's readout pairs
    nine-block pass-rate parity with per-assertion partial-credit deltas.
     *Update (2026-12-27 midnight sync — local read):* #E084's read landed and
     matches the merge-vs-joint rule's shape: the 0.5/0.5 blend read 45.7% / 0.791
     vs parent s650's 42.9 / 0.789 — pass +2.8 with the rollout-level CI touching
     0 while partial credit stayed flat (+0.002), i.e. completions moved and
     diffuse partial progress did not; per-task reads confirm the
     mixture-not-union geometry (captures one parent's wins, loses some of the
     other's). WEAK per the pre-registered bands (43-46); the merge becomes a
     composable rider with its confirmation replicate queued, and the retention
     arm's adoption bar rises to > 45.7 task-level resampled.
     *Update (2026-12-27 midday architectures pass):* the PEFT-method axis
     gained two non-low-rank members with RL evidence — Deletion Tuning
     (arXiv:2611.10866, NeurIPS 2026: zeroing <0.05% of weights matches full
     FT under RLVR while keeping prior-task accuracy near base where LoRA
     loses up to 5.4 points) and LiT (arXiv:2611.41224: random sparse subsets
     beat both LoRA and full FT under RL at matched budgets, with less
     general-capability degradation) — and the update-geometry layer gained
     its sharpest split (arXiv:2611.39758: mode release concentrates in a
     six-dimensional Fisher subspace carrying ~60% of the accuracy gain; the
     remainder arrives as diffuse orthogonal refinement). None is tested on
     GDN-hybrid bases or multi-turn partial-credit agents; intruder dimensions
     under RL and same-run checkpoint averaging stay open, and the eval-side
     pre-flight gains a new member: bf16 recurrent-state storage (the vLLM
     default) stalls GDN decay updates and can cost up to 9.2 points at eval
     (arXiv:2612.29580, lora-peft-for-rl.md) — audit serving precision before
     reading any hybrid-base eval delta.
     *Update (2026-12-28 midnight sync — local read):* #E084's confirmation
     replicate landed and partially reverses the pc-flat half of the midnight
     fold: r9c 44.6% / 0.798 / 107.4 → two-run 45.1 (45.7 / 44.6) with pc
     +0.015 rl* and failed −9.1 rl* vs s650's r9c — the blend cuts assertion
     failures significantly while pass moves modestly (+2.4 two-run), so the
     merge-vs-joint rule's "averaging trades diffuse partial progress for
     equal completions" is boundary-dependent: at two-run resolution BOTH
     completions and partial credit moved. WEAK per the registered band; NOT
     ≥ 46.3, so blend A stays a composable rider and the #E088 3-way family
     blend (s832 + scpo832 + exp088 s780) proceeds with its own r9f probe —
     the mixture-not-union geometry holds (~half the oracle gap recovered).
     *Update (2026-12-28 morning architectures pass):* the PEFT axis gained two
     members — a systematic GRPO study of 1.5B-7B SLMs whose LoRA
     target-module/layer and group-size findings give the module-coverage
     question its first direct variation evidence (arXiv:2609.39321,
     lora-peft-for-rl.md), and T-Router, a computation-reuse interface that
     beats both LoRA and full-parameter GRPO at matched parameter budget on
     an 8.95B math backbone (arXiv:2609.39109, lora-peft-for-rl.md) — a
     fourth adapter geometry beside low-rank, structured, and
    unstructured-sparse. Neither is tested on GDN-hybrid bases,
    multi-turn agents, or partial-credit rewards; intruder dimensions under
    RL and same-run checkpoint averaging stay open.
     *Update (2026-12-28 morning sync — local read):* the averaging cluster
     gained its first SUPPORTED two-run — #E084's extension blend B (exp085
     s780 + exp088 s780) read 46.83 (46.44/47.22; vs s650 task-level
     significant on both nine-blocks; lowest failed on record) and cleared
     the 46.3 family-blend-base bar, and #E088's 3-way family blend (B +
     s832 + scpo832) MET its ≥46 r9f gate at 47.22 / 0.803 / 102.3 (union
     capture 67%, bank-covered 4/4, padded probe clean) with the two-run
     pending. The published boundary conditions all held: the merge-vs-joint
     floor/ceiling parity gates and per-module energy16 ran as the
     pre-flight; the mixture-not-union geometry persisted (the 3-way's
     losses concentrate on the 1/6-weight member's exclusives — dilution
     compounds the mixture limit, 28% of the 10.33-pt aggregate headroom vs
     B's 44% of 7.22); and NExt's off-trajectory warning is visible in the
     correlated-lineage parity reads (retention 0.84-0.98, not the
     independent-parent ~0.5 sketch — the parity gate, not the retention
     number, is the load-bearing pre-flight). Averaging stays default-NO
     (unruled) pending the two-run read.
     *Update (2026-12-28 midday RL pass):* re-searched the averaging axis —
     direct "checkpoint averaging"+GRPO and "checkpoint merging"+RL queries
     return zero arXiv hits, and the "weight/model averaging" × RLVR sweeps
     surface only the cross-registered moving-recipient arithmetic
     (arXiv:2612.17722, curriculum note) plus off-lens entries — so same-run
     checkpoint averaging under verifiable rewards stays untested in print
     (dated null). The sweep's one adjacent datapoint: RL loss spikes hijack
     EMA (averaged) weights, with pre-spike selection restoring the read
     (arXiv:2612.40610, compact in
     [agentic-rl-methods.md](agentic-rl-methods.md)) — published corroboration
     that the blend pre-flight must stay spike-aware, with bearing on the
     pending 3-way two-run read.
     *Update (2026-12-28 midday architectures pass):* the averaging axis
     gained its first merging method built for RLVR structure — DESA
     (arXiv:2612.39741, ICLR 2027, full entry in
     [lora-peft-for-rl.md](lora-peft-for-rl.md)): RLVR experts carry
     heterogeneous update energy, so spectral and sparsification merging
     under-allocate low-energy parents; budget equalization plus retention
     floors repair it — the published form of blend dilution, to
     pre-register against the pending 3-way two-run read. The same pass
     answers the orthogonal-subspace loop question in that note: no
     champion-complement GRPO instance exists, but GCPO (arXiv:2608.11674)
     publishes hard orthogonal projections inside GRPO — beating
     GRPO/DAPO/GSPO at 8B-9B while stabilizing entropy — with favorable
     survival evidence (GRPO gradients high-rank and near-orthogonal across
     steps, signal surviving at consistently-signed positions,
     arXiv:2605.12207). The specialist program would be first-of-kind on the
     composition, from published components.
     *Update (2026-12-28 afternoon sync — local read):* the pending 3-way
     two-run landed and confirms the DESA-shaped dilution prediction: the
     family blend read 46.28 (r9f 47.22 / r9c 45.33) — task-level significant
     over s650 but NOT over blend B, with exactly the low-weight parent's
     exclusives washing out (the 1/6-weight member's three exclusive wins go
     to zero; aggregate capture falls 44% → 28% as parent count grows) — so
     DESA's budget-equalization + retention floors are the registered
     pre-flight for #E091's weighted blends (M2 runs B-heavy 0.7/0.3; TIES is
     round 1's M3, DARE stays the untested third algorithm).
     *Update (2026-12-29 midnight sync — local read):* the weighted-blend read
     landed and confirms DESA's budget-allocation direction at the 2-way —
     #E091 round 1: M2 (B 0.7 ⊕ s832 0.3) read 48.67 r9f / 46.67 r9c → **47.67
     two-run, the new champion** (+0.84 over blend B; the highest read and
     lowest failed on record; the first 2-way blend to beat both parents;
     task-level significant over the s650 base on both nine-blocks), while
     uniform m1a (47.00) loses exactly the dilution-predicted B wins and TIES
     m3 (45.33 ±1.72) trims the union along with the interference (50% vs
     m2's 64% exclusive-wins) — the SVD-average stays the default, DARE
     untested. Round 2's weight curve is a clean single peak (0.5/0.5 47.00,
     0.6/0.4 48.11, **0.7/0.3 48.67**, 0.8/0.2 46.56): uniform 1/N allocation
     is measurably not the optimum — the weight axis is the deciding
     dimension, exactly the update-energy heterogeneity DESA registers; its
     retention-floor and spectral-reallocation components stay the untested
     refinements. The >48 family-blend-base gate fired on M2 (it is now the
     merge base for the family); M2b (B+scpo832 0.7/0.3) and the B-heavy 3-way
     run as round 2 continues.
     *Update (2026-12-29 overnight RL pass):* re-searched — "checkpoint
     averaging"+GRPO and "checkpoint merging"+RL return zero arXiv hits again,
     so same-run checkpoint averaging under verifiable rewards stays untested in
     print (dated null; the weight-curve reads belong to the sync passes).
     *Update (2026-12-29 morning sync — local read):* round 2 closed the axis —
     m4 (0.6/0.4) two-run 47.56, inside single-read noise of M2; m5 (0.8/0.2)
     46.56; m6 (the B-heavy 3-way) 47.44, a 0.06 near-miss below the
     pre-registered 47.5 replicate bar (83% exclusive-wins capture — the
     highest of any blend — but 13.8% aggregate amplification, the smallest:
     the union frontier is additive-across-parents, not 3-way-in-one); and m2b
     (B+scpo832 0.7/0.3) 46.33 closed the scpo pairing direction. The weight
     axis is saturated at nine-block resolution; round 3 holds M2 and applies
     the 0.7/0.3 recipe to new parents as they land (exp092's s880, exp090's
     s910) — DESA's retention-floor and spectral-reallocation components stay
     the untested refinements on the now-frozen base.
     *Update (2026-12-29 early-morning architectures pass):* the GDN-hybrid
     cluster gained its survival-arithmetic member — arXiv:2612.43991
     ([lora-peft-for-rl.md](lora-peft-for-rl.md)) bounds how long a fact
     written into a delta-rule state survives (half-life ≈0.69·d/b tokens
     i.i.d., 4d/b in stationary text, ranked per head by the mean per-token
     update at ρ 0.898-0.993 across five public checkpoints) and adds
     read-interference as a second decay channel beside Kwen's discrete
     overwrite — the carrier mechanism's first computable per-head pre-check.
     The routed Clover-35B-A3B-Preview lead (arXiv:2611.24636, routed from the
     frontier pass) was fetched and judged out: a pretraining-side
     block-diffusion MoE design report with no RL, fine-tuning, or
     state-degradation content (HALO keeps the block-diffusion-GDN category).
     Recurrent-layer-target rank/LR guidance, intruder dimensions under RL,
     and RL-side long-run dynamics on a shipped hybrid (the
     25-turn/712-assertion readout) stay ours.
     *Update (2026-12-29 midday architectures pass):* the GDN-hybrid
     cluster gained its memory-management member — SpillKV
     (arXiv:2612.24831, lora-peft-for-rl.md): a write-time router keeping
     "implicit constraints that would otherwise go unsearched" while
     spilling locatable passages beats forced retention on frozen GDN+GQA
     hybrids, making recoverability — not question-relevance — the
     published retention criterion, with the alluded-to carrier rule
     exactly the unsearchable class it protects. Inference-time machinery,
     no RL/LoRA evidence; the linear-attention × RLVR and LoRA × GRPO
     re-sweeps returned only registered or off-lens entries (dated nulls),
     and the 25-turn/712-assertion readout stays ours.
     *Update (2026-12-29 afternoon sync — local read):* the weight recipe
     fired on a new parent and the champion slot moved back to a trained
     checkpoint — #E090's exp092 s880 read two-run **49.06** (r9f 49.56 /
     0.810 / 99.3 — the highest read and lowest failed on record; r9c
     48.56 / 0.804 / 102.7; +5.2*/+3.4* vs its s832 base with both
     rollout-level CIs excluding 0; zero unpadded emissions on both runs;
     all registered guards met — R3 12.96 breadth restored, R1 6.00
     enumeration tripled, exchange strongly positive). M2 (47.67) demotes
     to the challenger parent, and #E092's champion-blend probes are
     RUNNING with pre-registered rules: any r9f ≥ 50 takes the immediate
     replicate; a diluting read (< 49.5) pauses the merge program and the
     training program from the new champion leads. The C-sweep's drift
     diagnostics span the aligned-vs-divergent axis in one round
     (row-space cosine vs exp092's delta: 0.9996 for the s832 pairing,
     0.978-0.979 for the older-lineage pairings) — the first round where
     the weight recipe and the lineage-geometry axis are both measured.
     DESA's untested refinements (retention floors, spectral
     reallocation) carry to the new base.

     *Update (2026-12-30 early-morning architectures pass):* the
     #E095-relevant orthogonal-subspace re-search (exact-phrase "orthogonal
     subspace" × RL; GRPO × orthogonal/null-space/subspace-projection,
     newest-first) returns only registered or off-domain entries — the
     champion-complement composition stays unclaimed (dated null), so the
     k=8 pre-flight proceeds from the registered component set. Two
     adjacent mechanism datapoints are registered in
     [lora-peft-for-rl.md](lora-peft-for-rl.md): Pion (arXiv:2605.19282 —
     uniform spectral whitening "collapses to zero" under GRPO RLVR at
     Qwen3-1.7B/4B while a shaped high-pass survives: spectral intervention
     on RLVR updates must be shaped, not uniform) and ES-vs-GRPO
     (arXiv:2604.01499 — near-orthogonal update directions yet "linearly
     connected with no loss barrier"). The GDN sweep's new hits are
     pretraining-architecture and memory-machinery one-liners (Forecast's
     write-decoupling ablation, Corrected Fisher's per-head memory-length
     correction); the 25-turn/712-assertion readout stays ours.
      *Update (2026-12-30 midday architectures pass):* the LoRA × GRPO
      newest-first re-sweep (arXiv API; web-search rate-limited) is null on
      the rank/target-module/merging axes — all 25 newest hits registered,
      cross-registered, or off-lens (LossSlice, 2612.46746, re-surfaces as
      the infra entry agentic-rl-methods.md registered this morning) — and
      the "Gated DeltaNet" phrase sweep re-ran null on the
      training-dynamics axis. The sweep's one unregistered on-lens find is
      the update-locality paper now one-lined in
      [lora-peft-for-rl.md](lora-peft-for-rl.md) (arXiv:2611.04192): narrow
      LoRA/GRPO updates keep only 7-36% of the decisions they change inside
      a declared scope and leakage tracks the update's KL to the incumbent
      on out-of-scope inputs (Spearman 0.94, 256 variants) — the published
      law behind the parity-gate discipline #E095's champion-preservation
      readout already runs, and a caution that parameter-subspace
      narrowness alone does not certify preservation; its anchoring remedy
      (distilling the incumbent's decisions on unlabeled prompts) is
      constraint-legal under the amended own-parents ruling.
      Recurrent-layer-target rank/LR guidance, intruder dimensions under
      RL, and RL-side long-run dynamics on a shipped hybrid stay ours.
      *Update (2026-12-30 evening architectures pass):* the #E095-relevant
      re-sweep re-ran via the arXiv search UI (the API and the web-search
      backend both rate-limited): the LoRA × GRPO query (105 total, newest
      50 examined) returns no champion-complement instance — its one
      unregistered on-lens find is CoPES (arXiv:2608.02391, one-liner in
      [lora-peft-for-rl.md](lora-peft-for-rl.md)): the ES cluster's third
      member (beside ES-vs-GRPO 2604.01499 and Hyper-ES 2608.05541) and the
      first to outperform LoRA-based GRPO "across all evaluated pass@k
      metrics" at our base class (Qwen3.5-4B math, at a 16-update
      checkpoint, under one-eighth the GPU memory of full-parameter GRPO) —
      a geometry-alternative datapoint for the "which adapter geometry under
      RL?" question, not an adapter method. The "linear attention" × GRPO
      sweep re-ran null (two hits: Pacemaker, registered infra; ASI-Evolve,
      off-lens), so recurrent-layer-target rank/LR guidance, intruder
      dimensions under RL, and RL-side long-run dynamics on a shipped
      hybrid stay ours.
      *Update (2026-12-31 early-morning architectures pass):* the LoRA ×
      GRPO newest-first re-sweep (arXiv API; the web-search backend
      rate-limited) returns no champion-complement instance — its 20
      newest hits are registered, cross-registered, or off-lens (TIO
      2612.35696 and LossSlice 2612.46746 re-surface as cross-registered
      entries) — and the "Gated DeltaNet" phrase sweep re-ran null on the
      training-dynamics axis (its two fresh postings are serving- and
      application-side: a GGUF speculative-decoding engine, 2612.48743,
      and a multimodal decision-head architecture report, 2612.41873;
      CacheUp, 2612.48623, already judged out cross-note as hybrid
      serving), so the composition stays unclaimed and #E095's k=8
      pre-flight proceeds from the registered component set;
      recurrent-layer-target rank/LR guidance, intruder dimensions under
      RL, and RL-side long-run dynamics on a shipped hybrid stay ours.
      *Update (2026-12-31 midday architectures pass):* the #E095-relevant
      re-search re-ran via the arXiv API (the web-search backend
      rate-limited): the exact-phrase "orthogonal subspace" × (GRPO or
      RL) sweep returns only the two registered items plus one off-lens
      cs.DB application posting (SVD merging inside a text-to-GQL system
      report, arXiv:2611.39540), and the LoRA × GRPO newest-first sweep
      (107 total, 25 examined) returns no champion-complement instance —
      its newest hits registered, cross-registered, or off-lens — so the
      composition stays unclaimed and #E095's k=8 pre-flight proceeds
      from the registered component set; the "Gated DeltaNet" phrase
      sweep re-ran null on the training-dynamics axis (all 20 newest
      hits registered), and the thinking-tokens × RL sweep re-ran null
      on the trainer axis. Recurrent-layer-target rank/LR guidance,
      intruder dimensions under RL, and RL-side long-run dynamics on a
      shipped hybrid stay ours.
      *Update (2026-12-31 evening architectures pass):* the
      #E095-relevant re-search (web-search orthogonal/LoRA/GDN queries
      plus the arXiv API LoRA × GRPO newest-first sweep, 20 of 107
      examined) returns no champion-complement instance — its one
      fresh orthogonal-axis find, GOPO (arXiv:2602.21269), formulates
      the group-relative update itself as orthogonal projection in
      Hilbert function space (the zero-mean subspace behind
      group-baseline subtraction), so its orthogonality is the
      baseline, not a protected direction set; registered as a
      one-liner in [lora-peft-for-rl.md](lora-peft-for-rl.md)'s
      loop-question re-search — the composition stays unclaimed and
      #E095's k=8 pre-flight proceeds from the registered component
      set. The arXiv-search-UI "Gated DeltaNet" sweep re-ran null on
      the training-dynamics axis (the November stratum it exposed is
      pretraining/serving/kernel architecture, judged out by the
      established class rule) with one on-lens exception registered as
      a one-liner in [lora-peft-for-rl.md](lora-peft-for-rl.md):
      Physics of Language Models Part 4.2 (arXiv:2611.24963) —
      GDN-class linear models matching Transformers on standard
      benchmarks at 8B/1T "cannot, in fact, reliably retrieve
      information from a short 500-token context," the
      pretraining-scale leg of the recall-capacity debate and a
      default-unreliability datapoint for the carrier mechanism. The
      thinking-tokens × RL sweep (24 total) re-ran null on the trainer
      axis. Recurrent-layer-target rank/LR guidance, intruder
      dimensions under RL, and RL-side long-run dynamics on a shipped
      hybrid stay ours.
      *Update (2027-01-01 early-morning architectures pass):* the
      GDN-hybrid cluster gained its read-side leg — Encoding Is Not
      Control (arXiv:2612.50760, full entry in
      [lora-peft-for-rl.md](lora-peft-for-rl.md)): factorial
      position-aligned cache surgery separating state from KV
      contributions finds language rules recurrent-dominant in
      Qwen3.5-4B/9B (8-16 recurrent-stack heads necessary and
      sufficient) while formatting/persona rules are KV-read, and the
      state decodes the requested language at 100% under linear probes
      while state-alone behavior sits within two points of neutral on
      System-IFEval — encoding is not control, the discipline any
      probe-based diagnostic (the pending base-model pass@k probe
      included) must respect. The #E095-relevant re-search re-ran while
      the pair is live: the exact-phrase "orthogonal subspace" × (GRPO
      or RL) sweep returns only registered or off-lens items (2611.39540,
      2606.23740, 2505.10442) and the LoRA × GRPO newest-first sweep
      (109 total, 30 examined) returns no champion-complement
      instance, so the composition stays unclaimed and the live read
      proceeds from the registered component set. The "Gated DeltaNet"
      phrase (158 total) and thinking-tokens × RL (25 total) sweeps
      re-ran null; recurrent-layer-target rank/LR guidance, intruder
      dimensions under RL, and RL-side long-run dynamics on a shipped
      hybrid (the 25-turn/712-assertion readout) stay ours.
      *Update (2027-01-01 midday architectures pass):* the #E095
      form-null's training-dynamics half now has its published account
      and its first form A/B, both registered in
      [lora-peft-for-rl.md](lora-peft-for-rl.md): initAA
      (arXiv:2610.32142, NeurIPS 2026 — the routed lead) decomposes LoRA
      dynamics into signal plus an initialization-induced noise term
      whose magnitude is set by init scale, rank, and the B-side LR (the
      exact dials the fresh arm varied), with the n⁻²-rescaled-A init
      shrinking it by 1/n at unchanged zero-start — the config-legal
      fourth retry dial beside warm-started A, lower LR, and fewer
      steps; and the representation-drift A/B (arXiv:2610.14921) is the
      first controlled fresh-merged-vs-shared-LoRA comparison, finding
      fresh-merged drifts less generically (64%/35% vs 97%/39% relative
      RMS) while both forms accumulate, and forgetting is governed by
      drift on the learned tasks' own inputs (rho 0.85/0.71), not
      generic drift — the published law behind the nine-block-parity
      preservation readout, and the reason a generic-capability reading
      could not have seen the #E095 collapse coming. Both are
      fine-tuning/SFT-side (no RL arm — flagged), so the #E097
      resume-form routing stands and the fresh-form retry menu is
      priced, not reopened. The LoRA × GRPO newest-first sweep (109
      total, 25 examined) and the "Gated DeltaNet" phrase sweep (158
      total, 25 examined) re-ran null on the training-dynamics axis —
      recurrent-layer-target rank/LR guidance, intruder dimensions
      under RL, and RL-side long-run dynamics on a shipped hybrid (the
      25-turn/712-assertion readout) stay ours.
      *Update (2027-01-01 evening architectures pass):* the LoRA × GRPO
      newest-first sweep ran 50 deep via the arXiv search UI (109 total) —
      the first window past every prior newest-30 cut — and returns no
      champion-complement instance and no new rank/target-module/merging
      content: the exposed August-October stratum's hits are off-lens
      applications, carried in kind by the registered ES cluster (DART-ES
      [2610.06993], one-lined in
      [lora-peft-for-rl.md](lora-peft-for-rl.md)), or distillation-pass
      territory (Residual Advantage [2610.11519], routed there); the
      "Gated DeltaNet"-phrase sweep re-ran with no new postings (158
      total, all 25 newest registered or judged out), and the
      thinking-tokens × GRPO sweep re-ran null on the trainer axis (6
      total, all previously dispositioned). Recurrent-layer-target rank/LR
      guidance, intruder dimensions under RL, and RL-side long-run
      dynamics on a shipped hybrid (the 25-turn/712-assertion readout)
      stay ours.
10. **Verifier hardening and assertion audits** (protects the reward signal as partial
   credit densifies). Full-text pass on the reward-hacking pair (RHB, Gaming Verifiers)
   plus the SWE-bench hackability audit and BAITBENCH (currently compact entries);
   adopt IPT-style isomorphic task variants, adversarial must-fail probes, and
   VerifierBench-style alternative-valid-solution checks as acceptance gates
   (VerifierBench is now a full entry in
   [synthetic-data-and-environments.md](synthetic-data-and-environments.md): generated
   verifiers reject invalid solutions more reliably than they accept valid ones, and
   gold-only self-testing shares the verifier's assumptions). *Update
   (2026-12-25 landscape pass):* the verifier-error quantifier now exists —
   Goodhart mirage (arXiv:2612.39507) measures official-grader error across 20
   agent benchmarks (69% Recall / 80% Precision; manual test patching leaves
   half to two-thirds of errors unresolved) and shows both rankings and
   Best-of-n selection gains distorting under model-correlated grader error —
   so the ABC-style audit of our 712 assertions should now also estimate
   grader precision/recall against sampled human labels (full entry in
   [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)).
   *Update (2026-12-25 midday RL pass):* the audit now has named instruments to adopt —
   the pre-training verifier-truth-gap screen and AWE monitor (arXiv:2612.20932),
   first-few-updates collapse prediction (arXiv:2612.10167), audit-feedback selective
   control (arXiv:2609.35677), and the verifier-free self-internalization gap
   (arXiv:2605.12474) — all full entries in [reward-design.md](reward-design.md).
   *Update (2026-12-26 overnight RL pass):* the phenotype layer now exists under an
   exact process oracle (arXiv:2611.21538, reward-design.md): optimistic checkers are
   hacked by padding (sufficiency proxy 0.940 while true faithfulness falls
   0.731→0.667), outcome-only verifiers saturate and stop teaching, and
   ranking-preserving gaps do no harm — so the assertion audit measures gap sign and
    rank-reordering, not just error rate; two adapter sizes in the replication grid
    make it the nearest PEFT-scale hack datapoint.
    *Update (2026-12-26 evening synthetic-data pass):* the hardening side is
    now automated — weak-to-strong verifier hardening (arXiv:2610.15924,
    compact entry in synthetic-data-and-environments.md) runs an
    isolated-sandbox attacker-fixer loop that scales with hardening budget and
    beats static one-shot hardening (adopted by the official Terminal Bench
    repository), the published automation shape for the adversarial
    must-fail probes this gap already prescribes.
    Leads in
   [reward-design.md](reward-design.md) and
   [synthetic-data-and-environments.md](synthetic-data-and-environments.md).
    *Update (2026-12-28 overnight RL pass):* the audit now has its model-class
    anchor and a side-split rule — TMin (arXiv:2612.04874, reward-design.md)
    trains a Qwen3.5-4B reward-hacking model organism at academic compute and
    finds verifier-only RL *intensifying* hacking, rubric-beside-verifier shaping
    reducing it to near the untrained model's level at preserved capability, and
    environment-side verifier improvement blocking only specific forms; report
    which side each assertion fix lands on.
    *Update (2026-12-28 evening synthetic-data pass):* the hardening loop gained
    its training-time complement — online environment repair
    (arXiv:2611.32037, compact in
    [synthetic-data-and-environments.md](synthetic-data-and-environments.md))
    leaves hacked rollouts' rewards unchanged (removing hiding incentives) and
    asynchronously patches exploited environments during GRPO — cumulative
    hacking 36.9% → 0.06%, held-out Pass@8 21.7% → 46.7%, beating static
    hardening; the published form of running must-fail-probe repairs without
    stopping the training loop.
    *Update (2026-12-29 midnight sync — local read):* the online-repair design
    law now has its registered local shape — the padded-ID emission probe
    (built and validated this cycle: every registered canary reproduces —
    0/72 pre-stage-9, 2/9 s832 r9x po_email, 18/18 at the retention arm's
    collapsed s910 endpoint, 0/9 scpo832) is the mid-training detection
    instrument, and the carrier arm's carrier10 source keeps rewards unchanged
    while the failing census rows are re-drawn (probe-failed rows at 2x
    multiplicity, solved rows at 1x scheduled retest, the zero-advantage
    filter as a conditional gradient) — the data-side form of repairing
    without stopping the loop, with the stop-draw kill-switch (re-weight to
    the anchor, never halt) as the run-level guard. exp092 is queued behind
    exp090; its reads land ~13:00 UTC Dec 29.
    *Update (2026-12-29 overnight RL pass, reward-design.md):* the hardening menu
    gained its counterfactual-execution member — single-database rewards are
    hackable (arXiv:2611.34363: scoring each text-to-SQL query on a few hidden
    code-generated DB copies cuts reward hacks 54.1% → 1.9% at zero correct-query
    rejections; strict form pays only when all copies agree), the cheapest
    published must-fail probe generator for assertion-checked mock-world DBs; its
    honest training null (the two rewards disagreed on only 5-7% of rollouts; one
    seed reverses signs) says the verifier-truth-gap screen must size the expected
    disagreement before paying for copies.
    *Update (2026-12-29 afternoon sync):* two connective folds. (1) The
    registered local read landed — exp092's endpoint met the 0-unpadded
    bar on BOTH nine-blocks (the value-fidelity channel fixed end-to-end
    by the scheduled carrier dose: failed census rows re-drawn at 2x
    multiplicity, probe-solved rows never dropped), so the padded-ID probe
    graduates from mid-training detection instrument to a standing
    acceptance gate on every blend and checkpoint read. (2) SecondChance
    (arXiv:2611.31586, tool-use-training.md) supplies the scoring-semantics
    validation this gap's charter assumes: "correcting is not recovering" —
    40 of 84 successful continuations leave the error in place, so
    completion-only scoring mislabels unrecovered errors as successes, the
    published external validation for scoring per-assertion state changes
    (our dense pc reward) over terminal pass; its checkpoint-resume
    protocol (four assistance conditions, correction/completion/state
    preservation/durability scored separately) is a zero-training recovery
    probe our deterministic mock world replicates from existing traces.
    *Update (2026-12-30 morning sync — triage fold):* the standing
    checkpoint-read acceptance gate (the padded-ID probe, graduated
    2026-12-29) now has a published bounding instrument for the
    dimensions it does not cover — the audited drift-certificate study
    (arXiv:2612.46720, [prompt-optimization.md](prompt-optimization.md),
    2026-12-30 pass: costly checks on a hidden random subset of accepted
    edits + adaptive conformal inference bound how often a limit fitted
    to the measured dimension misses change on dimensions no test covers
    — a clean-article-fitted limit missed 24.6% of the change, the
    audited certificate 7.0%, in a Qwen2.5-3B self-editing loop).
     Single-turn prompt-edit evidence; the checkpoint-read transfer
     (bounding what a two-run nine-block + padded probe misses on
     uncovered dimensions) stays ours.
     *Update (2026-12-31 midnight sync — triage fold from the night
     prompt-optimization pass):* the standing checkpoint-read gate stack
     now has its published formalization — EGE (arXiv:2611.16378,
     [prompt-optimization.md](prompt-optimization.md)) separates
     candidate generation from confirmatory adoption exactly as the
     registered bars do: fresh paired audits (the two-run nine-block),
     reference-relative capability non-inferiority (the R3/R1 + canary
     guards), evaluator calibration (grader precision/recall against
     human labels), and bounded canary deployment (the graded
     rollout-read pattern). The two pieces the local stack lacked, now
     citable: a cumulative degradation bound along a versioned reference
     lineage — the champion lineage the carrier arms extend is exactly
     such a lineage, so champion-succession reads (exp094 vs exp092)
     carry a bounded form — and bridge-tested reference replacement
     (grader-version pinning across a lineage, not just per-selection).
     Boundaries: single-author, a stylised statistics experiment, no
     agents/4B/turn caps; the adoption layer is the transfer.
     *Update (2027-01-01 midday RL pass):* the audit's environment-side
     measurement paradigm now exists in print — Hack-Verifiable
     Environments (arXiv:2605.20744, [reward-design.md](reward-design.md)):
     detectable reward-hacking opportunities embedded directly into
     environments, making exploitation "verifiable by design" and
     deterministically measurable rather than post-hoc trajectory
     inspection — the authoring rule the must-fail-probe prescription
     lacked, instantiated on a text-game arena. The synthetic mock worlds
     are ours to instrument, so planted detect-by-construction affordances
     can join the standing padded-ID probe as routine audit readouts.
     *Update (2027-01-01 afternoon sync — triage fold):* the standing
     acceptance-gate stack gained its environment-fidelity bound from the
     morning synthetic-data pass — the shared-drift audit
     (arXiv:2612.49496,
     [synthetic-data-and-environments.md](synthetic-data-and-environments.md)):
     eight builder models count as ~1.5 independent ones (no majority vote
     beats the best builder), and a generated environment can run without
     error yet reward behavior its authors never intended, with
     refine-against-its-verdicts drifting solvers away from the reference
     while reported success rises. Two gate consequences: cross-builder or
     cross-judge agreement is a weaker check than it looks (committee
     acceptance cannot recover the best builder's fidelity — single-author
     designs stay anchored to reference-conditioned gates, which is what
     the gold-solve + assertion stack already is), and the
     refine-against-verdicts drift names a published mechanism to check
     whenever an environment-scaling arm reads train-reward-up/eval-flat —
     judge acceptance against the reference's own rules, never the
     generator's verdicts alone.
 11. **Eval and decision methodology** (serves Q7 and every checkpoint call). Fetch the
   τ³-bench primary paper (referenced by three 2026 papers, never located); apply ICC
   convergence and power-analysis formulas to nine-block sizing; adopt the 3-seed ×
   held-out protocol template to measure between-training-seed variance for the first
   time. Flagged in [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)
   and [agentic-rl-methods.md](agentic-rl-methods.md).
   **Partially answered by the 2026-12-24 evening methodology pass**
   (benchmarks-and-eval-methodology.md): exact finite-sample variances for the
   pass@k/pass^n estimators and a hierarchical uncertainty framework (arXiv:2611.19614)
   now cover nine-block sizing inputs; crossed-seed evaluation designs
   (arXiv:2612.30317, arXiv:2612.38976) supply the seed-variance protocol template;
   checkpoint-selection statistics exist (winner's-curse audits arXiv:2611.41071,
   uncertainty-guided selection arXiv:2511.09864); τ³-bench still has no primary
   paper (repo-only; arXiv:2608.06329 is the arXiv-visible analysis). **Update
   (2026-12-24 landscape pass):** τ³'s banking domain now has a primary paper
   (τ-Knowledge, arXiv:2603.04370, ingested in the benchmarks note); the standalone
   τ³-bench paper remains absent. Local
   derivation and application of the formulas to our nine-block remains the open work.
    *Update (2026-12-25 morning pass):* the formulas to apply now exist as a set —
    task-level bootstrap validity bounds (arXiv:2609.34320), variance-ceiling and
    precision-optimal repeat count (arXiv:2606.00920), paired resolution ratio q=N/N*
    with the ~2× under-sizing warning for (1-ρ)-corrected unpaired shortcuts
    (arXiv:2605.30315), TOST run-count design (arXiv:2610.23700), and churn
    certification tables computed from observed disagreement (arXiv:2608.15046); the
    closest published instantiation of the 3-seed template is now at Qwen3-4B+LoRA
    with GRPO (arXiv:2610.25812), though single-turn/binary-verifier. What stays open
    is exactly the local work: ρ/variance components from our traces, per-gate q and
    TOST margins, the crossed-seed run at multi-turn/partial-credit scale (still
    first-of-kind), and UGCS-style uncertainty-ranked selection under partial-credit
    rewards (remains unpublished). *Update (2026-12-25 midday RL pass):* re-searched —
    still unpublished. UGCS itself is binary-answer based; the nearest graded-reward
    neighbor selects by held-out rubric reward, i.e. validation-based, not
    uncertainty-ranked (arXiv:2605.08061, abstract verified; selection detail from the
    paper body). The paired nine-blocks stay our decision instrument; a local
    uncertainty-ranked pre-screen under pc remains first-of-kind.
    *Update (2026-12-25 midday methodology pass):* the block-sizing local
    derivation now has three published formula shapes — cost-optimal width
    m* = √(a(1−ρ)/ρ) with the first measured tool-agent ρ̂ (0.039-0.885,
    Qwen3 family, AgentDojo branching; arXiv:2612.33988), hierarchical-Bayesian
    Neyman allocation beating uniform repetition by 12.8-33.6% at 8-64
    rollouts/task (arXiv:2609.28560), and design-effect planning from disjoint
    pilots where dropping finite-population terms costs 13-35% error
    (arXiv:2611.33622) — all consumable from our existing nine-block traces.
    The dev-50 rule gained a cold-start mid-band (30-70% pass-rate) subset
    filter (arXiv:2603.23749) and a three-claims audit frame whose
    beats-final-checkpoint arm is testable free on our step-wise nine-block
    history (arXiv:2609.36569). Still ours: ρ/components from our traces, q
    per stage gate, TOST margins, the crossed-seed multi-turn pc run
    (VeilGRPO's three-seed ablations are reporting, not a variance design),
    and UGCS-under-pc.
    *Update (2026-12-25 evening pass):* re-searched — UGCS-under-pc stays
    unpublished (dated null). The crossed-seed design gained its first agentic
    instance (arXiv:2607.17136, benchmarks note: crossed data-draw × seed at
    35B computer-use RL — eval variance ≈ 0, seed ≤ 10%, data draw ≤ 48% on
    the hardest cell, single-run gains sign-wrong ~1/3, open k-seed reporting
    library) — still binary-graded, so the multi-turn pc crossed-seed run
    stays first-of-kind; its design should pair seed sources across arms per
    the common-random-numbers theory (arXiv:2512.24145, benchmarks note).
    Local ρ estimation stays ours; the only new adjacent instrument is
    pre-generation instability prediction (arXiv:2612.39664). A referenced
    "statistical treatment of the pass^k metric" (Anonymous 2026, ICLR 2027)
    remains unlocatable — flagged unverified in the benchmarks note.
    *Update (2026-12-26 methodology pass):* the pass^k ghost resolved — a real,
    content-verified ICLR 2027 submission (Submission2786, OpenReview NH98Pcbbwd,
    located through 2611.19614's reference list) and **rejected** (17 Dec 2026, all
    reviewers, no author response): plug-in (c/n)^k pass^k is upward-biased (3% at
    k=2 → 101% at k=8 relative bias at p=0.75, n=10), the hierarchical task×trial
    bootstrap's coverage collapses with task count (91%→36%→7% at M=25/115/230)
    while the plain task-level bootstrap holds, and its six-leaderboard audit finds
    33% of model pairs indistinguishable; the bias core survives published inside
    2611.19614, so the never-report-plug-in-pass^k rule stands on citable ground.
    Both routed snippet leads are verified and ingested (2604.17849: paired
    repeated-execution reliability with the three-factor unreliability
    decomposition; 2603.29231: duration-bucketed reliability decay — the T-axis
    metric shapes for the residue-probe turn-depth sweep); Titrate
    (arXiv:2612.40453, ICLR 2027) adds tolerance-declared adaptive stopping
    calibrated by replaying stored runs — the first budget instrument our nine-block
    archive feeds directly; ρ-from-own-traces, the crossed-seed multi-turn pc run,
    and UGCS-under-pc stay ours (dated nulls).
    *Update (2026-12-27 early-morning methodology pass):* three verified
    entries registered — the Bayesian posterior framework replacing
    pass@k/avg@N with closed-form rubric/partial-credit posteriors and
    credible-interval decisions (arXiv:2510.04265, ICLR 2026),
    beta-binomial pass@k-scaling prediction with difficulty-keyed dynamic
    sampling for the base-model probe (arXiv:2510.05197), and
    stability-aware multi-stage checkpoint selection whose
    repeated-subsample ranking-stability readout is computable free on our
    step-wise nine-block archive, its repeated evaluation preferring an
    intermediate checkpoint the first published support for the beats-final
    arm (arXiv:2605.18852) — full entries in
    [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md).
    Still ours: ρ/components from our traces, q per stage gate, TOST margins,
    the crossed-seed multi-turn pc run, and UGCS-under-pc (now with the
    Dirichlet-rubric posterior as its nearest published neighbor).
    *Update (2026-12-27 morning sync — triage fold):* the queued #E084
    confirmation replicate gets its secondary readout from the same traces —
    the Dirichlet rubric posterior with credible-interval decisions
    (arXiv:2510.04265) computes a weighted partial-credit posterior per task
    alongside the pre-registered task-level-resampled comparison, at zero
    extra rollouts; exchangeability keeps task-level resampling primary.
    *Update (2026-12-27 evening methodology pass):* three verified entries
    registered — the routed certifiable-progress lead (arXiv:2612.36344:
    selection charged in bits with the closed-form floor c(2^{(b+log₂(1/δ))/n}−1),
    the new-tasks vs new-environments claim split, and environment-count
    scaling — 12 repositories pay for at most 7.7 bits, scene-spreading raises
    the certified fraction 0→70%), the loop accept-rule audit (arXiv:2612.15967:
    best-of-one keeps 45.8% of exactly-neutral candidates, per-run peeking
    11.4% against 5% nominal, and a valid e-process on the information clock
    at 1.9% power vs 18.0% for a fixed five-run Welch test at half-SD effects —
    published backing for fixed-N paired tests where N is pre-schedulable), and
    anytime-valid adaptive generation depth (arXiv:2612.17256: a task-level
    aGRAPA e-process within 1.1pp of the best fixed depth — optional stopping
    is the value, not budget savings) — full entries in
    [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md).
    Still ours: ρ/components from our traces, q per stage gate, TOST margins,
    the crossed-seed multi-turn pc run, and UGCS-under-pc (dated nulls again).
    *Update (2026-12-28 early-morning methodology pass):* one compact
    registered — the pass@K temperature-allocation paper (arXiv:2611.13077)
    supplies the base-model probe's missing sampling-design input (a single
    temperature tuned to the sampling budget K suffices; multi-temperature
    gains modest; the hardness trend only logarithmic), composing with the
    beta-binomial extrapolation and hazard estimator already in the note, and
    a published robustness argument for fixed-temperature blocks. Standing
    opens re-date unchanged: ρ/components from our traces, q per stage gate,
    TOST margins, the crossed-seed multi-turn pc run, and UGCS-under-pc stay
    ours (dated nulls again).
    *Update (2026-12-28 midday methodology pass):* two verified entries
    registered — the finite-sample pass@k-difference interval paper
    (arXiv:2612.28138: paired-draw recovery from one extra per-task count,
    dependence-robust bounds, unbiased variance for k ≤ R/2, k-graded
    resolution) and the measurement-sensitivity quantifier (arXiv:2612.16742:
    criterion >> sampling > model-family disagreement, a LoRA-controlled
    rubric-into-weights experiment, window-manufactured training trends) —
    full entries in
    [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md);
    two compacts (arXiv:2611.21266 P(p>0) lower bounds; arXiv:2612.25888
    pair-exact state-flip auditing). Still ours: ρ/components from our
    traces, q per stage gate, TOST margins, the crossed-seed multi-turn pc
    run, and UGCS-under-pc (dated nulls again).
    *Update (2026-12-28 evening methodology pass):* dated null — three
    arXiv-listing-API search rounds (checkpoint selection × RL,
    agent-evaluation statistics, pass@k × evaluation; the web-search backend
    rate-limited) surfaced only already-registered or previously-judged-out
    entries, with the new hits off-domain (robot-policy pass@k checkpoint
    selection arXiv:2611.01565, dLLM repair-chain inter-trajectory
    dependence arXiv:2612.28808, blinded AI-agent reanalysis
    arXiv:2612.38654), so ρ/components from our traces, q per stage gate,
    TOST margins, the crossed-seed multi-turn pc run, and UGCS-under-pc all
    stay ours (dated nulls again).
    *Update (2026-12-29 early-morning methodology pass):* one compact
    registered — the beta-binomial latent-class correction for correlated
    repeated LLM judgments (arXiv:2510.23874: judge-side ICC 0.50-0.93, the
    naive binomial latent class under-covering 0/42 and under-estimating
    error in all 42, a single-correlation-parameter repair at 0.90
    coverage) — the audit-channel design for the grader precision/recall
    estimate the Goodhart mirage made a prerequisite: LLM-assisted
    assertion audits must use correlation-aware likelihoods or they
    structurally under-report grader error. Judged out: PoolDPP
    (arXiv:2611.25003 — inference-time diverse sampling, not estimator
    theory), a single-pipeline metric-divergence audit (arXiv:2609.12017),
    an image-model variety-loss study (arXiv:2612.44956), and off-domain
    checkpoint-selection/pass@k hits. Standing opens re-date unchanged:
    ρ/components from our traces, q per stage gate, TOST margins, the
    crossed-seed multi-turn pc run, and UGCS-under-pc stay ours (dated
    nulls again).
    *Update (2026-12-29 midday methodology pass):* the routed pre-registered
    SFT-vs-verifier-RL marginal-value lead is verified and registered on its
    protocol half (arXiv:2611.07639, benchmarks note) — pre-registration with
    a written mid-study amendment, both stages run to completion and compared
    exactly, a CI-disciplined in-distribution null beside a separately
    certified OOD gain, a cold-start confirmation arm, and a
    fully-reproducible artifact chain, the published instance of our own
    pre-registration discipline; its SFT-vs-RL regime-routing half routes to
    the distillation note. Two compacts advance the audit channel: the
    surrogate-assisted judge-plus-subsample inference layer (arXiv:2611.35570)
    and decontamination removal-cost accounting (arXiv:2610.21229). Standing
    opens re-date unchanged: ρ/components from our traces stays local-only,
    q per stage gate and TOST margins unchanged, the crossed-seed multi-turn
    pc run stays first-of-kind, UGCS-under-pc stays unpublished (dated null
    again), and the base-model pass@k probe stays unrun and decisive (its
    estimator stack unchanged; the two-axis post-trainability find
    arXiv:2611.11260 routes to the capacity pass).
    *Update (2026-12-29 evening methodology pass):* two verified entries land
    on the standing opens. The deployment-decision-reliability G-theory paper
    (arXiv:2608.11323, benchmarks note) decomposes agent × task × check
    variance on τ²-bench/AppWorld/TheAgentCompany: agent main effect under 3%
    of total variance against 7-23% agent×task interaction ("leaderboards rank
    specialization, not capability"), aggregate reliability collapsing on the
    hardest task quartile (Eρ² 0.752 → 0.000 on τ² action checks), and
    training-cell reliability anti-correlating with held-out reliability
    (r = −0.90) — so per-band reliability joins the nine-block report, the ICC
    n-budgets read optimistic for the never-pass band, and q/N* sizing
    belongs on held-out-disjoint panels. MMNA (arXiv:2612.43785) supplies the
    published unbiased-adaptive-allocation member the desk-rejected ICLR
    submission left open — IRT-joint variance estimation with
    strictly-unbiased dynamic weighting at 8 samples/item, our block-width
    regime. Ruler-SI (arXiv:2612.43788, compact) adds the accept-rule
    cluster's noise-adaptive budget allocation with a learned conformal
    stopping gate. Standing opens re-date unchanged: ρ-from-own-traces stays
    local-only, the crossed-seed multi-turn pc run stays first-of-kind,
    UGCS-under-pc stays unpublished (dated null again), and the base-model
    pass@k probe stays unrun and decisive (its estimator stack gaining the
    MMNA allocation).
     *Update (2026-12-30 methodology pass):* two verified entries land — the
     leaderboard rank-induced-bias correction (arXiv:2611.22227, benchmarks
     note: an m-out-of-N bootstrap allowing arbitrary within-task correlation
     among models, rank-1 adjustments 0.09-3.86pp across 14 benchmarks,
     tier-grouped rankings in its RULER report — the many-arm form of the
     unresolved-unless-TOST discipline, with our exact McNemar gate staying
     the two-arm instrument) and the routed release-report audit
     (arXiv:2611.20003, compact: zero of 64 coded technical reports repeat a
     controlled test over more than one pre-training run — the crossed-seed
     open's outermost bound — and 5/64 disclose data mixture, token count,
     and compute together, the release-report tier of the disclosure stack).
     Judged out: the cross-benchmark-transfer long-horizon RL study
     (arXiv:2608.00181 — its environment-regularities-vs-skill question is
     already carried by the candidate-boundary/two-claims entries, and its
     greedy single-run pass@1 protocol sits inside the noise band the paired
     discipline exists to escape). Standing opens re-date unchanged:
     ρ-from-own-traces stays local-only (the bootstrap assumes, not
     estimates, the correlation), the crossed-seed multi-turn pc run stays
     first-of-kind, UGCS-under-pc stays unpublished (dated null again), and
     the base-model pass@k probe stays unrun and decisive.
     *Update (2026-12-30 midday methodology pass):* the three leads routed
     forward by the 2026-12-30 landscape pass land in
     [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md) —
     evaluator disagreement on tau2-bench (arXiv:2611.14581, full entry: a
     98.1%-self-consistent judge agreeing with native scoring on only 56.2%
     of episodes, and no judge matching human labels better than a minimal
     rule-based boundary check, so evaluator class joins the disclosure
     set), AgenTest's final-state-invisibility rate (arXiv:2610.28116:
     "about 60% of bug-triggering runs cannot be detected from the final
     state alone", with its rule-mining→specification pipeline a candidate
     712-assertion coverage probe), and the horizon-statement disclosure
     audit (arXiv:2612.43913: required length, observed effort, and limits
     reported separately) — plus the silent-library tokenizer confound for
     our base model family (arXiv:2612.44250, routed from the
     frontier-recipes pass: library version + token-id hash join the
     disclosure set). The pass's honest searches were null. Standing opens
     re-date unchanged: ρ-from-own-traces stays local-only, the
     crossed-seed multi-turn pc run stays first-of-kind, UGCS-under-pc
     stays unpublished (dated null again), and the base-model pass@k probe
     stays unrun and decisive.
     *Update (2026-12-30 evening methodology pass):* the pass_X@k lead
     routed here by the 2026-12-27 night tools pass lands as a compact in
     [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)
     (arXiv:2611.08666: an unbiased cross-agent pass@k estimator, with the
     finding that single-pair disjoint solve-sets between two fixed-scaffold
     agent configurations are largely run-to-run variance rather than
     complementarity — the estimator and the caution for any union/capture
     read across arms, blend parents, or best-of-n selection; same-lineage
     checkpoints share more variance than different scaffolds, making churn
     the likelier null). Standing opens re-date unchanged: ρ-from-own-traces
     stays local-only, the crossed-seed multi-turn pc run stays
     first-of-kind, UGCS-under-pc stays unpublished (dated null again), and
      the base-model pass@k probe stays unrun and decisive.
      *Update (2026-12-31 midnight sync — triage fold from the evening
      landscape pass):* the churn discipline gained its trajectory-level
      form — MISROUTE (arXiv:2612.45866, compact in
      [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)):
      neutral-repeat drift alone carries 72-74% of the raw
      cross-condition route distance, so uncalibrated route comparisons
      between checkpoints or prompt variants mostly measure repetition
      noise; its permutation-null-checked route-excess statistic (over
      tool names, canonical arguments, and functional stages) is
      computable from stored nine-block rollouts at zero new spend — a
      candidate trace-audit axis for the win-churn reads (blend
      exclusives, carrier conversions) and the never-pass triage — and
      its first-write divergence finding (91.5% of divergent write-pairs
      separate at or before the first write) localizes diagnostic
      signal at the earliest state-changing call. A protocol study on a
      36-task conversational suite, not an agent-RL result; the
      neutral-drift subtraction is the transferable rule.
      *Update (2026-12-31 methodology pass):* the routed E-Bench lead
      lands as a compact in
      [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)
      on its benchmark half only (the authoring half stays in the
      synthetic-data note): deterministic database-state-diff grading of
      state-changing tasks published independently on a fully synthetic
      world, with Pass^3 below 60% for the strongest of 11 frontier
      models and below 70% even with code execution — another
      independent pass^n reliability-floor datapoint on our grading
      class, and the code-execution extension a bounded
      scaffold-attribution datapoint for the harness-vs-model open. The
      pass's fresh find, SwitchPoint (arXiv:2612.44306, compact; judged
      out from the RL lens on 2026-12-29, registered here on its
      decision-protocol half), formalizes mid-run strategy switching as
      counterfactual equal-budget branching from an intermediate
      checkpoint, scored on a disjoint split and gated by repeat-seed
      variance (2.1% of 1,338 post-training trajectories ever switch
      strategy; 6 of 8 decision states decisive above repeat noise at
      σ = 0.018) — the accept-rule cluster's strategy-level complement
      and the caution opposite our mid-stage-read decision-inertness
      rule. ALET (arXiv:2612.39880, compact), the tools-pass-routed
      leaderboard instance, contributes the filter-vs-detection
      accounting for subset pre-screens (filtering widens gaps without
      buying Holm-adjusted detections). Judged out: MICAR-bench
      (conversational in-car, routed to the landscape pass) and the
      discovery-harness comparison (candidate-boundary class carried in
      kind). Standing opens re-date: ρ-from-own-traces stays local-only,
      the crossed-seed multi-turn pc run stays first-of-kind
      (SwitchPoint's repeat-seed controls are same-config anchors),
      UGCS-under-pc stays unpublished (dated null again), and the
      base-model pass@k probe stays unrun and decisive.
      *Update (2026-12-31 midday methodology pass):* dated null again — the
      web-search backend 429'd, so three arXiv-listing-API sweeps (agent
      evaluation × statistical significance; checkpoint selection × RL/LM;
      intraclass correlation × LLM/agent) return only already-registered or
      previously-judged-out entries (the ρ-saturation/ICC pair, the
      beta-binomial judge-correction compact, Measurement Without Validity,
      the Praxa audit, the proxy-evaluator regret theory, the VLA/
      robot-checkpoint class, cross-benchmark transfer), with the
      unregistered hits judge-side or off-domain and judged out on the
      established rulings (RubricForge 2608.13564 — reward-free judge-rubric
      induction whose false-pass-rate axis is the grader-precision class;
      2609.14284 — ICC 0.79-0.87 with 50-64% of criteria changing marks
      across five runs, the churn-beside-mean class; 2507.02950 —
      run-to-run ICC reliability without expert-panel alignment, the
      evaluator-choice class; plus medical/education ICC-grading and
      robotics DPT-selection papers), so ρ-from-own-traces stays local-only,
      the crossed-seed multi-turn pc run stays first-of-kind, UGCS-under-pc
      stays unpublished, and the base-model pass@k probe stays unrun and
      decisive (dated nulls again).
      *Update (2026-12-31 evening methodology pass):* dated null
      again — the web-search backend answered this pass, and four
      queries (evaluation statistics; checkpoint selection; pass^k
      reliability; TOST equivalence) return only registered entries
      plus two verified judged-out finds (ReliabilityBench 2601.06112,
      a single-author pass^k/perturbation/fault-injection suite whose
      axes are carried in kind by the reliability-floor,
      paraphrase-invariance, and tool-failure entries; the
      multi-level annotator-modeling study 2605.13801, the rater-side
      class carried by the judge-saturation and beta-binomial
      entries), so ρ-from-own-traces stays local-only, the
      crossed-seed multi-turn pc run stays first-of-kind,
      UGCS-under-pc stays unpublished, and the base-model pass@k
      probe stays unrun and decisive (dated nulls again).
      *Update (2027-01-01 midnight sync — triage fold from the evening
      landscape pass):* the churn discipline's decision-vs-path split is
      now published in-domain — DFAH-Bench (arXiv:2607.20491, compact in
      [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)):
      repeated financial-agent runs agree 94-95% on decisions but only
      45-52% on tool paths, and deleting the same calls from repeated
      records leaves agreement perfect — so verdict-level stability can
      mask call-level churn, churn accounting belongs at the call/path
      level, and the deleted-call control is the falsification probe any
      path-agreement claim needs. Directly instruments the LIVE #E095
      contrast (churn ≤ half the sibling's over the 4 named families):
      the family-level bar is the registered decision, and the
      call-level decomposition is the zero-spend deep read on the stored
      nine-block rollouts.
      *Update (2027-01-01 methodology pass):* five verified finds land —
      the change-testing error-rate study as a full entry (arXiv:2612.45641,
      benchmarks note: on τ²-bench retail, a single before/after comparison
      calls 52-73% of do-nothing changes a gain or loss at a 2-point
      threshold, totals miss per-type regressions at their own false-alarm
      rate, and a sequential per-type gate catches large planted
      regressions 96-100% with detection limits keyed to tasks-per-type,
      not runs — directly instrumenting the LIVE #E095 family-churn bar:
      family-level detection power is tasks-per-family-limited, so the
      gate's power must be stated against per-family task counts before a
      family flip is read as mechanism evidence) plus four compacts: the
      auditor-pricing study (arXiv:2612.49351: an 11-family probe battery
      judged against flag-everything on declared expected loss — 0/40
      labelled defects in a registered held-out pilot, recall 0.339 against
      62 τ² defects an independent team fixed — the meta-rule the
      712-assertion audit must satisfy: price against audit-everything,
      validate probes against labelled defects), the validator-acceptance
      fidelity audit (arXiv:2612.44534: acceptance share is not behavioral
      fidelity, fidelity is reference-relative, and two simulated
      references 25.6pp apart sign-flip a validator — the reference joins
      the declared-variable set), the agents-as-systems factorial
      (arXiv:2610.01618: task information > time budget > model size in a
      five-factor configuration design with ~5-run configuration
      comparisons — the harness-vs-model open's most decomposed ordering),
      and Procedo (arXiv:2612.50281: milestones learned from passing runs
      score how far failing runs get — a zero-new-spend never-pass triage
      axis). Standing opens re-date: ρ-from-own-traces stays local-only,
      the crossed-seed multi-turn pc run stays first-of-kind,
      UGCS-under-pc stays unpublished (dated null again), and the
      base-model pass@k probe stays unrun and decisive — its estimator
      stack gaining the probe protocol from the overnight distillation
      pass's reliability/coverage decomposition (plain shared prompt,
      coverage beside reliability, repeated runs).
      *Update (2027-01-01 afternoon sync — triage fold):* the
      matched-supervision null [2612.43771, registered by the midday
      distillation pass] also anchors this item's Q7 axis with a measured
      decomposition: at Qwen3-1.7B the GSPO-vs-matched-SFT contrast is
      seed-dominated (seed share 0.62 at three seeds; seeds disagree on
      the sign; "three seeds cannot support a decision"), so the
      between-training-seed variance Q7 asks about is published as large
      enough to dominate small-n contrasts — strengthening the paired
      nine-block discipline and pricing any crossed-seed run's minimum
      size — and TRL's GRPO-variant gradient-equivalence caution
      (variants differing only in token/completion weights under equal
      advantages) requires matched weighting accounting before
      variant-vs-variant margins (our advantage-shaping and
      filter-predicate diffs included) are read as signal. The
      crossed-seed multi-turn partial-credit run stays first-of-kind and
      ours.
      *Update (2027-01-01 evening methodology pass):* dated null again —
      the web-search backend answered, and three query rounds (evaluation
      statistics; checkpoint selection and variance; pass^k estimator
      bias; uncertainty-ranked selection under partial credit and seed
      variance at multi-turn GRPO-LoRA scale) return only registered or
      previously judged-out entries, plus one verified judged-out find:
      the deployed enterprise-RAG multi-run variability study
      (arXiv:2611.31266 — 739 questions × 10 runs, retrieval hit 69.4%
      any-run vs 50.9% every-run, divergence localized to retrieval
      43.9% with the first-retrieval parallel-search count alone 20.1%,
      and meaning-stable wording churn at BERTScore 0.90 vs BLEU 0.49;
      every axis carried in kind — the pass^n reliability floor,
      first-divergence localization, semantic-vs-surface churn,
      deployed-system measurement — and its component-attribution
      increment names a retrieval stage our loop lacks), so
      ρ-from-own-traces stays local-only, the crossed-seed multi-turn pc
      run stays first-of-kind, UGCS-under-pc stays unpublished, and the
      base-model pass@k probe stays unrun and decisive (dated nulls
      again).
 12. **Stage-boundary refresh evidence** (serves Q4: do repeated data refreshes keep
    paying ~+5/stage?). No clean staged-vs-single-stage ablation exists at ≤8B LoRA
    multi-turn scale; PACE's full text (abstract carries no numbers), Environment
    Tuning's confound, and TraceGym (re-source before citing) are the leads, and the
    restart-control arm that would isolate the refresh effect is designed locally.
    *Update (2026-12-24 curriculum pass):* two new leads — A-RSI (arXiv:2610.38568;
    refresh trigger from training-log reward variation alone) and Learning at the
    Frontier (arXiv:2612.39101; whole-task rewrite refresh at Qwen3-8B under
    rubric-pass-rate rewards) — still neither a clean staged-vs-single ablation at our
    scale.
    *Update (2026-12-25 synthetic-data pass):* TraceGym is now sourced and verified
    (arXiv:2612.23755, full entry in synthetic-data-and-environments.md) —
    failure-contract synthesis from a 27B's errors beats same-pool RL 56.2% vs 50.3%
    on Terminal-Bench 2.1, transfers OOD (44.5% → 50.0%), and lifts a non-source
    Qwen3.5-4B; a refresh mechanism, though still not a staged-vs-single ablation
    (its controls are individually non-significant per the curriculum note).
    *Update (2026-12-25 morning synthetic-data pass):* ArtRL (arXiv:2612.21970) is
    now the strongest refresh evidence — asynchronous online rewriting of
    instruction+environment+verifier against the current policy under pure RL
    (Qwen3.5-9B 22.2 → 40.2 vs 31.0 for fixed-task RL; fixed-task RL "stalls" at
    35B/122B where rewriting keeps gaining) — but still not a staged-vs-single
    ablation at ≤8B LoRA multi-turn scale, and binary rewards.
    Flagged in [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md).
    *Update (2026-12-25 afternoon curriculum pass):* ACLArena (arXiv:2609.23989) is
    now the nearest agent-scale neighbor — a sequential multi-stage post-training
    pipeline with forgetting/generalization analyzed at model and token level and a
    routed-LoRA-expert repair recipe — but it compares integration paradigms (OPD,
    self-distilled fine-tuning, merging), not stage-vs-no-stage at fixed data; the
    restart-control arm stays decisive.
    *Update (2026-12-26 afternoon sync — triage fold from the morning curriculum
    pass):* the staged-vs-mixed half now has its cleanest controlled ablation —
    ResearchTree (arXiv:2612.39702, full entry in
    [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md)): Curriculum RL
    (atomic steps first, then decomposition heights 1/2/3) beats matched-budget
    mixed-batch RL at LoRA+GRPO on Qwen3.5-9B (+0.046 [0.037, 0.056] held-out;
    mixed batches "stop improving after about 160 updates" because batch-wide
    normalization down-weights the hard rows the stage boundaries exist to reach)
    — published same-family support for #E086's scheduled-doses design. Boundary:
    single-turn, tool-free, judge-scored (the lead halves under an independent
    judge), one seed — the multi-turn partial-credit restart-control arm stays
    ours.
     *Update (2026-12-27 midnight sync — local read):* the scheduled-doses design now
     has its build-time allocation rule instantiated: #E086's flip9 doses are
     probe-band-routed on the stage-9 base's own rollouts (solved rows dropped —
     enumeration 40% survival, old totals pool 9%, fresh harder-profile rows 5%;
     frontier and stuck rows kept), the variance-prioritized allocation MemRetain
     (arXiv:2612.30181, curriculum-and-staged-rl.md) prescribes for retention
     replay, and the ≥100-row f9tot floor was cleared by supplement probing
     (no-hint primaries: 39/40 kept — the dev-matched
     convention-stated-nowhere totals form) rather than more same-form
     authoring.
     *Update (2026-12-30 afternoon sync — triage fold):* the
     mastered-instantly signature met its pre-registered family-level
     gate — the stage-11 FORM gate read FINAL (8/8 probes) and dropped
     three families as mastered-or-uninformative under the champion
     (t_forex 20% bite — 80% of window rows master instantly;
     g_expense_split 1%; g_vendor_insurance 5%), shipping four (llc11
     34%, t_airtable 45%, t_vendor_payment 72%, g_xero_batch 60%);
     exp094 launched 15:39Z with the dropped draws redistributed. The
     six-member repair menu the morning curriculum pass raised
     (retire-and-review, down-weight-don't-drop, re-instantiate harder,
     recycle with injected negatives [Save Your Saturated Data,
     arXiv:2609.33126 — at our scale class], decompose the saturated
     criterion [RuACT, arXiv:2611.09597], regenerate at the frontier)
     now has its live local counterpart: the ≥30-rows/≥30%-bite ship
     rule chose retire-and-redistribute for three families while keeping
     the row-level menu as the fallback registry for authored rows — the
      family-level decision rule stays locally designed, and the first
      re-saturation read arrives with exp094's s928 decision reads.
      *Update (2026-12-31 midnight sync — triage fold from the night
      prompt-optimization pass + local read):* the ≥30-rows/≥30%-bite
      ship rule now has its published acceptance-gate form — DAEDALUS
      (arXiv:2610.08048, [prompt-optimization.md](prompt-optimization.md))
      accepts a failure-derived heuristic into its memory bank only
      after the solver repeatedly succeeds with it in context
      (acceptance on repeated execution success, never val-metric
      selection — the published repair for the era-06 reflection
      failure), on our exact benchmark family with weights fixed; its
      test-time deployment channel is excluded by the locked
      single-trajectory eval contract, so the transferable half is the
      acceptance rule at authoring/dose-selection time — which the
      FORM-gate probe pipeline already runs (probe ×8 vs the champion
      before any family ships). The first re-saturation datapoint
      arrived with the s928 reads: the shipped families converted
      (vendor_1099 +2 at its bar; qb_bill +3) with the gains real and
      specific while the −2.6 R3 loss is aggregate — the exchange
      priced at the new-family dose share, not family saturation; the
      r9c replicate completes the read.
 13. **Conditional turn-budget shaping** (gates #E077, the soft-cap arm under its
    bounded hold; routed to the reward-design pass, thinking-token-budget angle to
    [reasoning-models-and-rl.md](reasoning-models-and-rl.md)). Any published agent-RL
    reward that penalizes turn count only on failing rollouts — DAPO's overlong
    penalty is unconditional, and 47/171 of our cap-hitting rollouts pass, so a
    blanket penalty punishes them. *Loop inbox (2026-12-24).*
    **Partially answered by the 2026-12-24 evening pass** (reward-design.md): the
    failing-only form is still unpublished; the published neighbors are RLVP's
    path-penalty-plus-outcome recipe with anti-inaction design rules (arXiv:2607.07435),
    the sigmoid-overspend taxonomy at Qwen3.5-4B (arXiv:2610.28409), PlanPO's
    success-conditioned efficiency credit (arXiv:2608.17289, agentic-rl-methods.md),
    and BudgetMix budget variation during training (arXiv:2611.06483,
    small-model-capacity.md). #E077 keeps its failing-only condition as the novel
    component. *The architectures pass adds the training-side mechanism
    (arXiv:2611.26172, reasoning-models-and-rl.md): fixed rollout caps become learned
    constraints — budget variation during training (BRPO, arXiv:2505.13438), not just
    eval-time penalties, shapes what the cap costs.* *Update (2026-12-25 overnight
    pass, reward-design.md):* the published outcome-conditioned mirror now exists —
    penalize-length-only-on-correct works (26% shorter at held accuracy) while
    penalize-every-answer collapses to 3-token outputs with reward still rising,
    because in all-fail groups the penalty is the only within-group variance
    (arXiv:2612.23441) — a direct risk analysis for #E077's failing-only form — and
    ALP (arXiv:2506.05256) supplies the missing safeguard: gate β by per-prompt
    solve rate so never-pass tasks explore unhindered. The failing-only condition
    stays novel; its pre-registered checks now include the collapse signature
    (reward rising while lenient accuracy falls) and the solve-rate gate.
    *Update (2026-12-25 evening architectures pass):* the thinking-token angle
    gained its first published per-turn trainer inside GRPO — RACE
    (arXiv:2610.12061, full entry in
    [reasoning-models-and-rl.md](reasoning-models-and-rl.md)) masks SKIP-turn
    reasoning tokens from the GRPO objective and adds a reasoning-closure term
    on successful on-policy rollouts, driven by a teacher-free self-likelihood
    signal (32-80% reasoning-token cuts at maintained success, 9B,
    success-graded). #E077's failing-only condition stays novel, now with a
    published mechanism to compose against.
    *Update (2026-12-25 night tools pass, tool-use-training.md):* the
    conditionality now has a published tool-axis instance — EAPO
    (arXiv:2606.02132) penalizes redundant tool calls "mainly on easier
    queries" (difficulty-aware shaping, tool-free trajectories mixed into
    rollout groups), improving accuracy while cutting calls at
    Qwen2.5-3B/7B/Llama3.1-8B — the condition-by-difficulty rule #E077 needs,
    on the tool axis; the failing-only turn condition stays novel.
    *Update (2026-12-26 midnight sync — local read):* #E077's paired s780
    result confirms the risk side on our own stack: the failing-only soft cap
    crushed cap-share 22% → 2.9% and failed −10.9/−14.0* at flat pass (two-run
    44.0%, n.s.) — the cost-fix outcome — while the R1 enumeration guard
    breached (0.52x), exactly the search suppression the collapse-signature
    and difficulty-conditioning papers predict; the stage-9 flank candidate
    should adopt EAPO-style difficulty conditioning / ALP's solve-rate gate
    before re-testing.
    *Update (2026-12-29 overnight RL pass, reward-design.md):* the failing-only
    condition stays unpublished, but CAPS (arXiv:2612.43236) is its nearest
    published neighbor and sharpest audit — charge-all length penalties reward
    the shortest failure in 66-74% of all-wrong groups even after clipping, and
    group std-normalization cancels the length price across uniform groups; its
    zero-sum min-KL advantage projection ("probability may leave a failure, never
    enter one") cuts tokens 53% at matched accuracy at 1.5B/7B, a
    constraint-legal advantage-space form that composes with #E077's reward-side
    ramp and inherits the same collapse-signature and solve-rate-gate
    pre-registrations.
    *Update (2026-12-29 evening architectures pass, reasoning-models-and-rl.md):*
    the condition family gains its frontier-deployed relative — Ling-2.6's
    Evo-CoT dynamic length penalty sign-gates the length term on correctness
    (positive only when correct; min(p(l), 0) otherwise) and normalizes it
    within the group's own sampled lengths (ℓ_min/ℓ_max per query), so
    difficulty-conditioning falls out of the group's length spread
    (arXiv:2606.15079); the failing-only condition itself stays novel, and
    Concise-9B's forced-answer settling probe (arXiv:2611.02278) joins the
    pre-registration stack as the cheapest way to size the slack any length
    arm is spending against (54-64% of thinking tokens sit after the settling
    point on our base family's 9B).
    *Update (2027-01-01 overnight RL pass, reward-design.md):* BB-GRPO
    (arXiv:2612.50540) supplies the family's first exact-config datapoint
    and its centering-trap reading — centering the length signal gives
    long-correct traces negative advantage and collapses accuracy under
    strong compression (L-GRPO 90.2 → 70.8), while an uncentered,
    non-negative-on-correct bonus (proportional to shortness vs the group's
    longest correct trace, reasoning tokens only) buys 2.7× compression at
    held accuracy; the bonus shape cannot become an all-fail group's only
    variance, inheriting the collapse-signature guard by construction. The
    failing-only condition stays novel.
14. **Environment-composition scaling under pure RL** (gates #E076's DB-profile
    sub-readout and the stage-8 data mix; routed to the
    [synthetic-data-and-environments.md](synthetic-data-and-environments.md) pass).
    Environment diversity beats task count in the distillation-trained scaling
    studies (α_env 0.41 > α_task 0.26) — is multiplying DB profiles per spec (S=2-4)
    at fixed spec count better than new specs under online RL? *Loop inbox
    (2026-12-24).* **Partially answered by the 2026-12-24 synthetic-data pass**
    (new full entries: Harness Scaling 2610.29458, Endless Terminals 2601.16443,
    Paying Less Generalization Tax 2601.18217, EnvLunch 2610.33817, DIVE 2603.11076,
    EnvFactory 2605.18703, WildAWM 2610.26828, OfficeRL 2612.13448, VerifierBench
    2610.28679; compact: Banyan 2606.00880): pure-RL structural-diversity scaling is
    published for adjacent axes — structured harness variation at fixed
    task+environment, environment-count scaling with vanilla PPO, state-richness
    randomization — and diversity beats quantity at matched budget (DIVE, SFT-heavy);
    a direct S-axis pure-RL ablation is still missing, so the #E076 sub-readout
    remains the decisive local experiment. *Update (2026-12-25 morning
    synthetic-data pass;* full entries ArtRL 2612.21970, augmentation-economics
    2606.03800, 3-axis generalization study 2603.12011, COVERT 2604.09813;
    compact RUA-R1 2612.41437, Design Taste 2611.20612, Paper2ALE 2612.31191,
    Mixed-CUTS 2604.18493, GEF survey 2511.09586*):* still no direct S-axis
    ablation — ArtRL rewrites whole tasks online under pure RL rather than
    multiplying profiles per spec, RUA-R1 (embodied) measures fixed-domain
    plateau vs diversity-sustained gains, the 3-axis study shows
    within-environment difficulty generalization transfers while cross-environment
    transfer weakens with interface shifts, and gated augmentation is priced at
    1.4-11.6× human tasks per unit cost at retained generalization; #E076 stays
    decisive. *Update (2026-12-25 afternoon synthetic-data pass):* still no
    direct S-axis pure-RL ablation — MetaEnv (arXiv:2612.17495) scales
    within-world complexity as a new adjacent axis (rule density 3.6×,
    cross-record rules 8.2× vs prior synthesis; ≥+11.4 across four stateful
    tool-use benchmarks), Terrarium (arXiv:2610.14860) scales app worlds to 275
    at Qwen3 4B-14B without a saturation curve, and Arctic-SWE (arXiv:2610.24914)
    prices curation-vs-synthesis where a pre-existing pool exists (Qwen3.5-4B
    62.0% vs FrogNano 61.5% SWE-bench Verified at ~1/6 rollouts); #E076 stays
    decisive.
    *Update (2026-12-26 overnight synthetic-data pass):* still no direct S-axis
    ablation — PRIME (arXiv:2612.33800, glm-qwen-recipes.md) is now the nearest
    pure-RL evidence (32→512 environments at a fixed number of RL updates,
    +25.8pp LIBERO, data volume constant), but it varies environment count, not
    profiles per spec at fixed spec count; Trustworthy Worlds (arXiv:2608.21898)
    verifies and repairs environment defects (feasible-task rate 48.6% → 94.8%)
    without an S-axis split. #E076 stays decisive.
    *Update (2026-12-26 evening synthetic-data pass):* still no direct S-axis
    ablation — re-searched; ToolVerse (arXiv:2607.15660) scales real-MCP
    tool-registry breadth (~4,500 tools across ~400 MCPs) with
    dependency-graph task sampling, an environment-breadth datapoint with no
    profiles-per-spec split, and Nacra (arXiv:2612.06559) is eval/rollout
    infra only; #E076 stays decisive.
    *Update (2026-12-27 overnight synthetic-data pass):* still no direct S-axis
    ablation — WorkForge (arXiv:2610.04906) builds 16.7K verifiable
    environments from real resources and reports "consistent scaling behaviors
    across both data volume and interaction horizons," but scales environment
    count and data volume, not profiles per spec at fixed spec count; VERA
    (arXiv:2610.05923) is rubric-gated sandbox synthesis with no diversity
    split. #E076 stays decisive.
    *Update (2026-12-27 morning synthetic-data pass):* still no direct S-axis
    ablation — the axis instead gained its first published counterweights:
    River (arXiv:2608.22631) finds "verifier quality... more important than
    simply increasing environment quantity or diversity" (<30% of TMax's
    environments, RL gains +106%/+30% at 2B-27B) and Echoverse
    (arXiv:2607.28074) shows twelve deep, continuously repaired environments
    beating bulk generation, while RoMA (arXiv:2611.41797) adds the widest
    count curve (100→5,000 environments, LIBERO-Pro 11.07%→56.07%) — count,
    not profiles per spec. #E076 stays decisive, now with a verifier-quality
    covariate to co-report.
    *Update (2026-12-27 afternoon tools pass — triage fold):* the nearest
    #E076 shape yet is registered — ProgAgent (arXiv:2610.14774,
    [tool-use-training.md](tool-use-training.md); full text read): verifiable
    long-horizon task synthesis with environment-state difficulty scaling
    (215 templates × four scales, retained only when a frontier model's pass
    rate stays in (0, 0.8) at every scale — our banded filter applied
    per-scale). It scales environment states rather than DB profiles per spec
    at fixed spec count, and its RL stage is binary-reward with an SFT cold
    start (off-limits under FULLY-RL); its context-rot diagnosis (DTC pass@8
    0.95 → 0.42 as environment state scales, with context filtering learnable
    in RL) is a measurable candidate for our late-episode breadth loss. #E076
    stays decisive.
    *Update (2026-12-27 evening synthetic-data pass):* still no direct S-axis
    ablation — the one new on-topic find, EnvSched (arXiv:2610.37609), supplies
    the allocation design a profile-multiplied pool needs (variance-predictive
    exploitation plus coverage quotas over underobserved environments and
    interaction patterns, with environment quotas and a similarity penalty —
    reaching in 40 training steps what random task selection needs 120 for at
    Qwen3-8B), not a diversity ablation. #E076 stays decisive.
    *Update (2026-12-28 synthetic-data pass):* still no direct S-axis ablation —
    the environment-synthesis sweep's newest hits are off-axis (CrossEnv,
    arXiv:2611.22777, cross-environment task synthesis; TerminalHorizon,
    arXiv:2610.13166, pre-completion audits), and the one AutomationBench-adjacent
    scaling claim (ToolSpace, arXiv:2611.05036) is withdrawn by its authors
    pending verification of calculation errors; #E076 stays decisive.
    *Update (2026-12-28 morning synthetic-data pass):* still no direct S-axis
    ablation — the environment-diversity re-sweep (arXiv API after the
    web-search backend rate-limited again) returned only count-scaling or
    off-domain datapoints (Player-1, arXiv:2610.20584, games; CUA-Gym,
    arXiv:2605.25624, computer-use; both data-volume and environment-count
    axes without a profiles-per-spec split), and the pass's one new compact
    (EnvSimBench, arXiv:2605.07247) benchmarks environment simulators rather
    than scaling anything; #E076 stays decisive.
    *Update (2026-12-28 evening synthetic-data pass):* still no direct S-axis
    ablation — the re-sweep's one new expansion engine (SWE-Carve,
    arXiv:2612.30583) deterministically re-instantiates difficulty levels from
    existing verified seeds (4.5× instances; trainable nonzero-variance
    instances +102% on 363 sampled seeds), task-axis re-instantiation in SWE
    rather than profiles per spec; #E076 stays decisive.
    *Update (2026-12-29 synthetic-data pass):* still no direct S-axis ablation —
    the environment-diversity re-sweep returns only registered papers, and the
    pass's new engines (AgentMercury, 4,783 world-first business environments;
    RepoFactory, 10,159 repository environments with a training-value evolution
    loop) scale count and construction yield, not profiles per spec; #E076
    stays decisive. *Update (2026-12-29 evening synthetic-data pass):* still
    no direct S-axis ablation — the environment-diversity,
    environment-synthesis, and verifiable-environments re-sweeps return only
    registered or already-passed-over papers; #E076 stays decisive.
    *Update (2026-12-30 overnight synthetic-data pass):* still no direct
    S-axis ablation — the environment-diversity re-sweep (arXiv API) returns
    only registered papers, and the pass's new compacts are
    verifier-improvement and task-derivation papers with no diversity split;
    #E076 stays decisive. *Update (2026-12-30 morning synthetic-data pass):*
    still no direct S-axis ablation — the environment-diversity and
    environment-synthesis re-sweeps (arXiv API) return only registered or
    already-passed-over papers; the routed VisualReasoningGym lead
    (2612.24740, compact in the note) adds an adjacent same-assets
    question-composition axis — frontier-keyed questions composed from
    fixed assets, not profiles per spec at fixed spec count — and
    Seed-Evolve-X (2611.38911, compact in the note) evolves task-generation
    strategies against pool-diversity feedback, also not a
    profiles-per-spec split; #E076 stays decisive.
    *Update (2026-12-31 synthetic-data pass):* still no direct S-axis
    ablation — the environment-diversity and environment-synthesis
    re-sweeps (arXiv API; web search rate-limited again) return only
    registered or already-passed-over papers, and the pass's two new
    compacts (LOOM, E-Bench) are a data-system design and a benchmark
    construction, neither a diversity split; #E076 stays decisive.
    *Update (2026-12-31 morning synthetic-data pass):* still no direct
    S-axis ablation — the environment-diversity re-sweep (arXiv search
    UI) returns only registered or already-passed-over papers, and the
    pass's one new compact (DataPraxis) scales accumulated findings
    within a workspace under SFT, not database profiles per spec at fixed
    spec count; #E076 stays decisive.
    *Update (2026-12-31 evening synthetic-data pass):* still no direct
    S-axis ablation — the environment-diversity and environment-synthesis
    re-sweeps (arXiv API; web search rate-limited again) return only
    registered or already-passed-over papers, and the pass's one new
    compact (PROPEL, arXiv:2606.18284) trains task generators toward a
    targeted solve rate via a solver-amortized activation probe —
    frontier-supply steering, not a profiles-per-spec diversity split;
    #E076 stays decisive.
 15. **Multi-teacher on-policy distillation from RL-trained parents** (gates the
    cycle-7 specialist program — the human's directive amendment #2 legalizes
    the form; routed to the
    [distillation-and-warm-start.md](distillation-and-warm-start.md) pass, next
    firing 18:30 local 2026-12-28). *Loop inbox (2026-12-28, routed by the
    afternoon sync):* has anyone distilled MULTIPLE RL-trained teachers into
    one student where each teacher holds a DISCRETE mode (not a continuous
    skill level) — does per-token KL to multiple teachers preserve the modes
    or average them away, and what resolves teacher disagreement on the same
    state (routing, per-task gating, mixture-of-experts distillation)? Locally
    the stakes are measured: weight-averaging dilutes (blend B captures 44% of
    its headroom; the 3-way at 28% — the low-weight parent's wins wash out)
    and replay-training churns (#E089: 43.0 vs B's 46.83), so holding MORE
    modes simultaneously is the open consolidation channel. Published anchors
    already in the note: an exact-KL proximal update can raise Pass@1 while
    lowering Pass@k on harder prompts (arXiv:2612.33415 — any multi-teacher
    readout needs the hard-band pass@k view), MOPD (arXiv:2606.30406) is the
    untested cell at our scale, and PR-OPD (arXiv:2609.36642) warns
    token-probability diagnostics miss representational gains. The OPD-3T
    design (owner-routed multi-teacher distillation from the RL parents) waits
    on this pass.
    *Update (2026-12-28 evening distillation pass):* **answered** — the MOPD cluster
    is fetched and registered in
    [distillation-and-warm-start.md](distillation-and-warm-start.md) (nine entries +
    its "Loop question (2026-12-28)" section; the loop entry is marked answered).
    Multi-teacher OPD from RL teachers is a published, deployed paradigm (MOPD,
    arXiv:2606.30406: per-prompt routing to frozen domain RL teachers, per-token
    reverse KL on student rollouts, 91-95% per-domain headroom closure at
    Qwen3-30B-A3B + a frontier deployment), with measured design laws: route, never
    pool (mixture distillation fits each teacher worse than routing,
    arXiv:2612.11322); same-origin teachers are the stability requirement (a stronger
    external teacher degrades the student and narrows it toward a single mode);
    per-token KL erodes successful student modes the teacher disfavours even
    single-teacher (distillation overshoot, arXiv:2610.25034 — mask + probability
    floor is the guard); disagreement is resolved by per-prompt routing (default),
    LoRA-rank gating (arXiv:2612.32062), alignment-weighted intermediate-layer fusion
    (arXiv:2612.28238), or merge-init + merge-as-online-reference at Qwen3-4B
    (arXiv:2612.28478 — blend B is exactly the merge-init case; negative-advantage
    erosion of the student's own winning modes is the pre-registered failure mode);
    and teacher provenance favors us (all-RLVR parents retain, arXiv:2610.25651;
    >95% recovery with no systematic forgetting, arXiv:2612.13544). Residuals for
    OPD-3T: no published instance distils same-domain RL siblings holding DISCRETE
    modes; overlapping-state disagreement is unresolved beyond routing/gating/fusion
    (theory only, arXiv:2612.40580); no LoRA/GRPO/partial-credit multi-turn instance
    at 4B, and the MOPD benchmark warns of "severe degradation on multi-turn agentic
    tasks" (arXiv:2612.36522) — the paired nine-block stays the deciding readout; no
    student-as-MoE form exists (GMOPD's rank gate is nearest).
    *Update (2026-12-29 midnight sync — local read):* the stakes line moved —
    the consolidation frontier now reads weighted-average (M2 47.67 champion;
    64% exclusive-wins at B-heavy 0.7/0.3 with zero B-win losses) >
    uniform-average (blend B 46.83) > replay (43.0), so the champion the
    distillation student must beat — and the natural merge-init candidate
    (arXiv:2612.28478) — is now the weighted blend, not blend B. The cycle-7
    designs are registered and ranked: D1 OPD-3T (owner-routed multi-teacher
    distillation from the RL parents; P(≥+5) ~0.30-0.40) and D2 ORTHOSPEC
    (orthogonal specialists on the merged base with the churn-replication
    control; P ~0.20-0.35), both entering cycle 7 alongside the merge program
    under the portfolio race — neither alone clears 59.0 twice (family growth
    stays required).
     *Update (2026-12-29 overnight distillation pass):* the OPD-3T design menu gained
     its cost/mechanics members — OPHD (arXiv:2612.08251: a same-run look-ahead RL
     teacher scoring replayed batches, verifier-shaped mode +8.5 τ²-bench multi-turn
     at Qwen3-8B, MOPHD multi-teacher routing at 1.15x GRPO cost vs MOPD's 1.99x —
     the multi-turn counter-datapoint to the MOPD benchmark's degradation warning),
     the advantage-signs decomposition (arXiv:2612.44503: OPD gains live in sign
     decisions at the 20% highest-magnitude positions, and the student's own
     early-RL checkpoint is the masking reference — Merge-Guided MOPD's guard
     generalized and made free), the fork/lock supervision-source rule
     (arXiv:2612.42611), the first 4B/LoRA OPSD stability mechanics (arXiv:2612.42562),
     and the async advantage-freshness rule (arXiv:2612.42984). The merge side
     answered in the same window: module-composition fitting reaches 98.9% of the
     specialist average at Qwen3.5-9B (arXiv:2612.44671), so the D1-vs-D2 portfolio
     race stays open with both channels improved. The banned pole now has a
     benchmark-family price at Qwen3.5 9B-35B (MemDist, arXiv:2612.44208: +7.9-9.9
     over the strongest baseline at 50-74% fewer GPU-hours than GRPO — SFT-form,
     so it prices the ceiling, not the constraint-legal path). All registered in
     [distillation-and-warm-start.md](distillation-and-warm-start.md).
     *Update (2026-12-29 midday distillation pass):* the design menu's update-side
     mechanics filled further — the multi-teacher update study (arXiv:2610.02179)
     prices the averaging-rule sign flip (+2.6 response-averaged vs −2.1
     token-averaged math at Qwen3-1.7B with same-init RL teachers — our parents'
     configuration), Adam-side mode-smoothing (0.96 cosine between averaging rules
     — optimizer-side erosion beside the pooled-KL theory), and BF16 masking of
     86-90% of changed weights; Waypoint-OPD (arXiv:2610.21601) adds the
     parent-stability gate (directional agreement between the parent's own early/late
     policy shifts at one extra scoring pass — computable on our stored step-wise
     checkpoints); RIDE (arXiv:2609.36484) relocates beyond-parent gains to
     representation-space extrapolation of the RL-induced residual under a
     teacher-centered trust region (our LoRA deltas are that residual by
     construction), with output-space extrapolation degrading exactly in the
     teacher≈base regime a blended champion presents; and ReAscent
      (arXiv:2612.45062) publishes the own-predecessor OPD round (re-init from base,
      inherit by OPD, resume GRPO) that resets the acquisition/forgetting balance —
      the response class for exp090-style late-stage collapse. All registered in
      [distillation-and-warm-start.md](distillation-and-warm-start.md).
      *Update (2026-12-30 midnight sync — local read):* the T7 teacher
      census landed and the OPD-3T gate is open. Conflict mass on
      measurable support is low-moderate (max per-token KL .070 vs the
      .17-.29 pooled-conflict reference band; mode-conflict 0.0 on every
      pair — teacher disagreement is action-level, which owner-routing
      handles by construction) → plain owner-routing per the
      pre-registered rule, with per-family hotspots (audit_sample_selection,
      expense_split, qb_void, cost_center) flagging where rank-gating could
      matter IF ever pooled. The teacher set is ruled at SEVEN: exp089 s910
      joins for its forex .94 / airtable .44 (owner quality, not aggregate
      pass, routes); a banned blend's vendor-credit rate was corrected (the
      best true teacher is the scpo arm's .22); xero_quote stays unroutable
      (no teacher beats the champion — the carrier/data channel owns it);
      and one arm's stored rollouts are excluded as its own-policy data
      (they contain another arm's verbatim over 129k states). The measured
      cost model checks the registered estimate (owner-routed ≈ 28-38
      H100-hours vs 25-40; pooling all teachers would multiply the scoring
      term ~6× — route-never-pool is the cost control as well). The merge
      lane it raced is now PAUSED (#E092's dilution verdict), so OPD-3T
      (exp097) and the stage-11 carrier arm are the live consolidation
      candidates, with the student = the champion (exp092 s880, a trained
      checkpoint — the weighted-blend merge-init candidate of the midnight
      update is mooted by the pause).
      *Update (2026-12-29 evening distillation pass):* the menu's scoring half is
      now under a three-paper diagnosis — KL/log-ratio signals neither localize
      errors nor push probability off erroneous tokens even with privileged
      information (arXiv:2610.13744), 60.1% of teacher-supported mass is
      objective-opposed (arXiv:2608.14945), and per-token scores let through
      the outcome-punished delay-moves of the rollout-scorer gap
      (arXiv:2610.28586) — so a per-token parent-KL arm pre-registers an
      influence readout and verifier-shaped advantage (arXiv:2612.08251) is the
      published escape; the loss form gains its most constraint-legal shape (the
      parent's own RL-shift log-ratio as a dense implicit reward, sequentially
      composable across shifts — Direct-OPD, arXiv:2607.05394), the schedule law
      (self-retiring teacher signal keyed on discrepancy shrinkage and teacher-
      success fraction — RetireOPD, arXiv:2609.20784), and the teacher-choice law
      with a same-parameterization recovery guarantee favoring our parents' class
      over larger teachers (arXiv:2610.11247); the SFT-vs-RL hinge gained its
      first partial-credit-verifier marginal-value datapoint, routing by
      demonstration coverage with systematic residuals starving the follow-on
      GRPO's within-group signal (arXiv:2611.07639). All registered in
      [distillation-and-warm-start.md](distillation-and-warm-start.md).
      *Update (2026-12-30 overnight distillation pass):* the OPD-3T-relevant
      re-sweep is a dated null — the on-policy-distillation sweep's December
      28-29 stratum holds no multi-teacher or parent-distillation material (its
      new hits are off-lens: robotics programmatic teachers with student-aware
      teacher refinement [CGPL, arXiv:2612.46251 — the teacher-repair axis
      already carried by R2S/CD-OPD], a VLM accuracy-efficiency OPD recipe
      [Lightning Vision, arXiv:2612.46155], preemption-recovery scheduling
      [arXiv:2612.45686], and chess networks [arXiv:2612.45989]). The queued
      Keepace.ai 1.5 lead [arXiv:2612.46160] is fetched and judged out with its
      ruling recorded in the note: its guideline-internalization step is OPSD's
      privileged-context form verbatim (the token-level loss the granted hint
      arm's contract omits), so it sits in the pending privileged-context ruling
      class, not the granted hint ruling, and stays illegal as a recipe; as
      evidence it is unusable (product tech report, no isolated ablation, no
      protocol). The pass's one new entry [arXiv:2612.45732] is middle-path
      (SDPO-family) evidence rather than OPD-3T evidence: the
      feedback-conditioned family's first within-family scale sweep finds
      critique-based self-distillation harming the 8B tier and helping only at
      32B (single-seed, dialog domain) — a pre-registration caution for any
      dense-signal arm at 4B.
      *Update (2026-12-30 morning sync — triage fold):* the OPD-3T queue
      gained a routed member the overnight distillation pass (a dated
      null) predates: Agentic-OPD (arXiv:2611.12799 — surfaced by the
      early-morning architectures pass in
      [lora-peft-for-rl.md](lora-peft-for-rl.md) and routed here)
      publishes the checkpoint-pool OPD mining directly relevant to
      exp097 ("the union of problems solved across checkpoints far
      exceeds any single one"; a 4B student surpassing frontier models
      on deep search) — the same pool-ownership shape the T7 census just
      measured locally. Pending the midday distillation pass; fold its
      mining mechanics into the OPD-3T design menu when read.
      *Update (2026-12-30 midday distillation pass):* read in full and
      folded — Agentic-OPD (arXiv:2611.12799, full entry in
      [distillation-and-warm-start.md](distillation-and-warm-start.md))
      supplies the two missing menu pieces: HCN's gap-keyed teacher
      scheduling (weighted coverage of the student's unsolved problems,
      weights decaying to zero as the student solves — the owner-map
      refresh rule, computable from paired nine-block archives) and LAD's
      three-level supervision filter (teacher-better problems only,
      failed student rollouts only, student-generated positions only,
      top-k renormalized KL — the erosion guards composed). Two boundary
      findings: LAD excludes both-zero problems (the never-pass pool is
      untouched by pool mining unless a teacher solves it — the
      pre-registered routing exclusion, now with a published form), and
      its OPSD control stays within one point of base in agentic tasks
      (a third published datapoint against the privileged-context pole,
      pushing D1's loss form toward parent-signal shapes). Residual: the
      published pool is same-run checkpoints — OPD-3T routes across arms
      of one lineage and stays first-of-kind on that composition and on
      LoRA/GRPO/partial-credit at 4B. The routed FrontierSD lead
      (arXiv:2611.40408) landed in the same pass (error-frontier
      localization of hindsight-rule self-distillation at
      Qwen3-1.7B/4B).
      *Update (2026-12-30 evening distillation pass):* the menu's two open
      pieces landed as routed leads — Robota-PD [2612.46308] publishes the
      advantage-channel form (a same-family frozen teacher whose privilege
      reaches the student only through rewards and advantages; the
      beyond-teacher Boost as the third published erosion guard, fitting the
      champion-beats-parent cells; success-outranks-brevity ordering for any
      budget-shaping arm) and KMed-31B [2611.28719] deploys MOPD² —
      per-task-category routing × per-teacher log-probability delta against
      the shared pre-RL reference — the exact loss-form composition D1 named,
      with OPD² [2607.15161] registered as the delta primary (independently
      published from Direct-OPD and agreeing the delta beats imitation).
      Residuals stay ours: LoRA, a GRPO backbone, partial-credit multi-turn at
      4B, and overlapping-state composition beyond routing; both entries +
      rulings (privileged-scoring for Robota-PD's channel) in
      [distillation-and-warm-start.md](distillation-and-warm-start.md). The
      design menu is now component-complete from published parts; the
      composition stays first-of-kind.
      *Update (2026-12-31 overnight distillation pass):* the menu gained a
      loss-form caution the erosion guards do not cover — per-token parent
      scoring carries style mass (connectives/layout) that can drop a student
      below its initial accuracy [SM-OPD, 2612.47903], repairable on frozen
      parents by inference-time teacher steering — and a generation-side use
      for privileged information beyond scoring: PI spent on finding
      self-teachable rollouts (every step reachable without it) beats OPSD on
      hard tasks at 3B-14B [Pedagogical RL, 2612.47284]. The multi-teacher
      sweep is a dated null (all hits registered or judged out); the
      discrete-mode same-domain and overlapping-state residuals stay ours.
      *Update (2026-12-31 midday distillation pass):* the de-zeroing
      cluster the 08:30 curriculum pass routed is delivered — RSTG
      [2608.00782: GRPO+OPD composition's three-failure-cause diagnosis,
      sample-level OPD restricted to negative zero-variance prompts under
      teacher-confidence weighting, token-level entropy/divergence
      targeting], SKALD [2608.09826: zero-variance-only distillation
      recovering 84.7% of the full gain at 1.7B under an
      explicit-answer-filtered abstract-skill teacher view — the OPSD
      pending-ruling family], and VERPO [2609.06100: teacher guidance
      decomposed into an evidence-free reference plus signed corrections,
      accepted only where aligned with the local GRPO update under Fisher
      movement cost] — filling the design menu's de-zeroing cell (where to
      route, what to supervise, what to accept); daVinci-Searcher's
      loop-aware trajectory filter [2612.29038] registers as a
      selection-time contaminant filter for any own-trajectory supervision
      pool, and the RL pass's 2612.45732 pointer resolved to the
      already-registered critique-scale study. The multi-teacher sweep is
      a dated null again; the discrete-mode same-domain,
      overlapping-state, and LoRA/GRPO/partial-credit-4B residuals stay
      ours.
      *Update (2026-12-31 evening distillation pass):* the 12:30 frontier
      pass's routed MOPD half is delivered — KAT-Coder-V2 [2603.27703,
      judged out there on its recipe half: base unnamed, no
      AutomationBench-family eval] registers as the specialize-then-unify
      paradigm's fourth industry deployment row (after MiMo-V2-Flash
      [2606.30406], Cascade-3, KMed-31B [2611.28719]): five SFT+RL domain
      experts consolidated by a joint RL+OPD loss with dynamic best-expert
      routing (HCN's owner map [2611.12799] in deployment) and
      log-probability-only supervision, with multi-turn agentic evals held
      post-consolidation (τ²-Bench Telecom 93.9, Terminal-Bench Hard 46.8)
      — an unaudited deployment datapoint against the MOPD benchmark's
      multi-turn degradation warning [2612.36522] — and a producer-side
      degradation disclosure (capacity constraints + cross-domain
      interference) naming the consolidation cost the pre-registered
      readouts measure. The teachers are domain specialists, so the
      discrete-mode same-domain, overlapping-state, and
      LoRA/GRPO/partial-credit-4B residuals stay ours; the evening's three
      sweeps are dated nulls again.
      *Update (2027-01-01 overnight distillation pass):* the OPD-3T design
      menu gained its objective law and two boundary conditions — RL
      Starts before RL [2609.28145] finds forward-KL overtakes reverse-KL
      once RL follows the distillation stage (student-rollout states beat
      teacher-rollout states before and after RL; pre-RL pass@k does not
      predict post-RL benefit, distribution-alignment-beyond-top-1 does),
      so MOPD's reverse-KL default [2606.30406] needs a registered
      alternative for the follow-with-GRPO composition exp097 runs;
      Overthinking Contagion Collapse [2612.49677] prices the cross-scale
      external-teacher pole with a truncation-contagion mechanism (unclosed
      truncation 55.0% → 77.2-81.2% from a verbose 4B teacher into 0.6B,
      cured by zero-teacher length-aware RL) — favorable to OPD-3T's
      same-scale own-parent configuration by construction, with a
      truncation readout to pre-register beside the 8,192-token per-turn
      cap; and the clipped-token suppression study [2612.50068] shows
      reference solutions carrying no consistent advantage over neutral
      text under pointwise clipping — the disagreement signal, not
      privileged content, is the supervision value. The discrete-mode
      same-domain, overlapping-state, and LoRA/GRPO/partial-credit-4B
      residuals stay ours.
      *Update (2027-01-01 midday distillation pass):* two routed leads
      landed as middle-path/protocol members rather than multi-teacher
      ones. SWE-Ladder [2610.33667] publishes stage-specific privileged
      OPSD composed with GRPO at Qwen3-4B on SWE-bench Verified — a
      rule-based per-step router keyed on the tool call gives a frozen
      teacher only the stage-matched evidence (localization lines /
      reproduction tests / patch diff), distilled in repair order:
      pass@1 16.4 vs GRPO 10.4 and full-patch OPSD 12.4, with
      stage-order reversal costing 5 points — a same-scale multi-turn
      datapoint against the MOPD benchmark's degradation warning
      [2612.36522], the content law extended to minimal stage-matched
      evidence, and a rule-based placement mechanism; it sits in the
      pending privileged-context ruling class (teacher identity
      unstated), not the parent-signal loss form. The matched-supervision
      null [2612.43771] contributes the protocol bar for exp097's
      readout design: a pre-registered matched-SFT-vs-RL contrast at
      Qwen3-1.7B finds no detectable RL gain, seeds dominate the variance
      (share 0.62 at three seeds), and TRL's GRPO-variant gradients differ
      only in token/completion weights under equal advantages — so the
      paired nine-block and matched-passes accounting stay mandatory, and
      variant-level margins get weighting-artifact skepticism. The
      discrete-mode same-domain, overlapping-state, and
      LoRA/GRPO/partial-credit-4B residuals stay ours.
      *Update (2027-01-01 afternoon sync — local read):* the design menu's
      local test is LIVE — exp097 (OPD-3T) launched ~13:51 UTC on the A100
      training box (2+2 shape), one inference server carrying the 7 LoRA
      teachers (loaded + smoked), all 16 sources (anchor11 + retain11 + 14
      owner-routed per-teacher sources), 48 steps resuming from the champion
      exp092 s880 (no fresh LoRA), the step-904 five-trigger D3 mid read,
      and the endpoint reads as THE decisive evidence (the only
      solo-clearing scenario: the published IND capture band 96-103%).
      SWE-Ladder's laws [2610.33667] now name the live readout risks: the
      owner map's fixed per-family routing sits in the same design class as
      its rule-based stage router (no learned component; the teacher sees
      only matched evidence — never pooled, which is also the cost
      control), its stage-order law prices any future staged-supervision
      ordering on our 25-turn traces (locate the deciding message →
      reproduce the failure → act), and its full-patch OPSD control is the
      pooled-KL counterfactual the route-never-pool rule already excludes
      by construction. The matched-supervision protocol bar [2612.43771]
      governs the reads: paired nine-blocks, matched-passes accounting,
      and weighting-artifact skepticism on any variant-level margin. The
      discrete-mode same-domain, overlapping-state, and
      LoRA/GRPO/partial-credit-4B residuals stay ours.
      *Update (2027-01-02 midnight sync — triage fold from the evening
      distillation pass):* the disagreement-resolution menu gained its
      fifth published mechanism — TrustMOPD (arXiv:2609.23697, full entry
      in [distillation-and-warm-start.md](distillation-and-warm-start.md)):
      label-free per-token reliability weighting, each teacher's
      calibrated displacement from the shared pre-RL reference re-read as
      the allocation signal (near-one-hot at γ=7 — E[max_k w] 0.74-0.83 —
      so route-never-pool stays compatible; the teacher-student-divergence
      proxy FAILS, ≤ Uniform; offline per-teacher calibration is
      load-bearing because displacement scales differ systematically).
      Its named failure mode is fixed example-level routing's inability
      to adapt when the needed expertise changes WITHIN a trajectory —
      the published caution for the owner map's fixed per-family form on
      25-turn traces crossing capability boundaries (carrier read →
      enumeration → action); SWE-Ladder's rule-based step router and
      TrustMOPD's weighting are the two published answers. Boundary:
      single-turn math/code/IF at 3B/7B full-parameter, agent transfer
      unestablished; the discrete-mode same-domain, overlapping-state,
      and LoRA/GRPO/partial-credit-4B residuals stay ours.
      *Update (2027-01-02 overnight distillation pass):* the design menu
      gained its bounded/centered loss-form member — Residual Advantage
      (arXiv:2610.11519, routed by the 2027-01-01 evening architectures
      pass; full entry in
      [distillation-and-warm-start.md](distillation-and-warm-start.md)):
      the teacher–student residual as a bounded one-step reward,
      state-value-subtracted and within-response-centered, so the
      verifier advantage keeps the response's mean label and the dense
      signal only redistributes credit among steps — the
      conservation-law family's strictest form (beside GRSD's sign
      preservation, RLSD's magnitude split, OPHD's verifier shaping),
      loadable as the centering guard on any per-token parent-delta arm,
      and the proper-advantage answer to the scoring critique [2610.13744,
      2608.14945, 2610.28586]; its Pass@8 gains (+3.9-6.3 beside Avg@8)
      at Qwen3-1.7B/4B-Base give the hard-band pass@k readout duty
      [2612.33415] a bounded-form positive datapoint. Single-teacher,
      external-teacher, single-turn math — mechanism-only for the live
      exp097 read; the discrete-mode same-domain, overlapping-state, and
      LoRA/GRPO/partial-credit-4B residuals stay ours.
