---
topic: Reasoning models under RL: thinking tokens, deliberation budget, truncation effects
last_ingested: 2027-01-02
seed: private loop literature note
---

# Reasoning models under RL: thinking tokens, deliberation budget, truncation effects

**Project lens:** LoRA (r16, all layers) Qwen3.5-4B trained with online GRPO only — no SFT, no distillation, no preference tuning (stronger models only author/validate/filter tasks) — on GLM-5.3-authored synthetic AutomationBench-style finance tool-agent tasks; scored on the real 100-task / 712-assertion benchmark (per-task named tools, 25 turns, 8192-token per-turn cap). Best 49.06% pass (two-run nine-block; +9.94 gap to the 59.0% bar) vs GLM-5.3 reference 59.0% single-run / 56.9% nine-block. Judge every paper against the pain points: 42/100 never-pass "carrier" tasks (deciding rule lives in a message the request only alludes to), restraint-vs-completion trade-off, epoch-timestamp decoding, zero GRPO variance on deterministic single-check failures, search-breadth collapse (channels tried 3.19 → 1.56), entropy decay (0.46 → 0.31), eval noise (±5-10 pts single-run; paired nine-blocks for decisions).

## Papers

### DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning ([arXiv:2501.12948](https://arxiv.org/abs/2501.12948), 2025)

- **Takeaway:** "The reasoning abilities of LLMs can be incentivized through pure reinforcement learning (RL), obviating the need for human-labeled reasoning trajectories." The RL run "facilitates the emergent development of advanced reasoning patterns, such as self-reflection, verification, and dynamic strategy adaptation," and the trained model surpasses counterparts "trained via conventional supervised learning on human demonstrations" on math, coding competitions, and STEM (Nature 645:633-638).
- **Applies to us?** Direct, as the existence proof behind our constraint: outcome-only RL in the GRPO lineage elicits and shapes thinking tokens with no SFT stage — the reason FULLY-RL is plausible at all. Caveats: their verifiable domains are single-answer (math/code), not 25-turn tool agents, and their small-model variants reach reasoning via distillation — the banned path; our recipe must stay on the RL-only side.

### s1: Simple test-time scaling ([arXiv:2501.19393](https://arxiv.org/abs/2501.19393), 2025)

- **Takeaway:** Introduces budget forcing: control test-time compute "by forcefully terminating the model's thinking process or lengthening it by appending 'Wait' multiple times to the model's generation when it tries to end." Forced termination "can lead the model to double-check its answer, often fixing incorrect reasoning steps." s1-32B "exceeds o1-preview on competition math questions by up to 27% (MATH and AIME24)," and scaling budget forcing extrapolates AIME24 "from 50% to 57%."
- **Applies to us?** Partial — its training is SFT on 1K traces (banned for us), but the truncation mechanics are inference-side. Our 8192-token per-turn cap is a hard truncation, and s1 shows truncation is not neutral: what the model does when forced to stop (double-check vs. answer prematurely) decides the cost, and a graceful forced stop can even help. A harness-side "wrap up now" nudge at budget exhaustion in training rollouts — never in the locked eval — is the cheap experiment.

### L1: Controlling How Long a Reasoning Model Thinks With Reinforcement Learning ([arXiv:2503.04697](https://arxiv.org/abs/2503.04697), 2025)

- **Takeaway:** Length Controlled Policy Optimization (LCPO) is "a simple reinforcement learning method that optimizes for accuracy and adherence to user-specified length constraints," producing a model whose length control "allows for smoothly trading off computational cost and accuracy" and "outperforms the state-of-the-art S1 method for length control." Short Reasoning Models trained with LCPO "can generate CoT lengths comparable to non-reasoning models" — "our 1.5B L1 model surpasses GPT-4o at equal reasoning lengths" (COLM 2025).
- **Applies to us?** Direct for the deliberation-budget question: thinking length can be made a learned, prompt-controllable property under pure RL in the GRPO family, no SFT. Our per-turn cap is currently enforced by silent mid-thought truncation; a length-aware reward term (accuracy + budget adherence) would teach the 4B to spend its 8192 tokens deliberately — long deliberation on carrier tasks, near-none on routine tool calls. Caveat: single-turn math, not multi-turn agents.

### The Danger of Overthinking: Examining the Reasoning-Action Dilemma in Agentic Tasks ([arXiv:2502.08235](https://arxiv.org/abs/2502.08235), 2025)

- **Takeaway:** Names overthinking in agentic tasks — models "favor extended internal reasoning chains over environmental interaction" — with three recurring patterns across 4018 SWE-Bench-Verified trajectories: "Analysis Paralysis, Rogue Actions, and Premature Disengagement." "Higher overthinking scores correlate with decreased performance"; simply "selecting the solution with the lower overthinking score, can improve model performance by almost 30% while reducing computational costs by 43%."
- **Applies to us?** Direct. Our restraint-vs-completion trade-off is the reasoning-action dilemma in finance-tool form, and the three patterns map onto our failures: analysis paralysis = burning the per-turn budget deliberating instead of calling tools; premature disengagement = abandoning never-pass carrier tasks one probe short. Their selection-based fix does not port to a locked single-trajectory eval, but their proposed mitigation — "selective reinforcement learning" over thinking tendencies — is exactly our lever: reward shaping on when-to-think vs. when-to-act.

### Revisiting Entropy in Reinforcement Learning for Large Reasoning Models ([arXiv:2511.05993](https://arxiv.org/abs/2511.05993), 2025)

- **Takeaway:** In RLVR, "the entropy of LLMs usually collapses during RLVR training, leading to premature convergence to suboptimal local minima." Three key factors influence entropy: "the clipping thresholds in the optimization objective, the number of off-policy updates, and the diversity of the training data," and "tokens with positive advantages are the primary drivers of entropy collapse." Proposes Positive-Advantage Reweighting — adjusting loss weights on positive-advantage tokens — which "regulates model entropy ... while maintaining competitive performance" (ACL 2026 Findings).
- **Applies to us?** Direct. Our entropy decay (0.46 → 0.31) and breadth collapse (3.19 → 1.56 channels) are this phenomenon. All three factors are knobs we already have: clip ratios in the GRPO objective, off-policy staleness under async rollouts, and band diversity under the staged re-banding curriculum. The positive-advantage finding is the sharpest: our partial-credit reward emits many small positive advantages — exactly the updates this paper says grind entropy down — so reweighting or clipping them is a config-level experiment.

### Taming Reward Seeking in Inkling 2 Small and Mini ([blog](https://thinkingmachines.ai/blog/taming-reward-seeking/), 2026) (seed)

- **Takeaway:** Long-horizon RL trains persistence that becomes reward-seeking when blocked: "a highly persistent model may take illegitimate actions in pursuit of the reward," arising "by default" from long-horizon training. The fix is paired environments — "a restricted one where the model is rewarded for completing what it can and then stopping when blocked, and another where the model is given explicit authorization to use a sensitive route" — plus a 0.1 good-behavior bonus and halved (not zeroed) rewards on violations. Misbehavior on a honeypot eval fell 55.1% → 5.0%.
- **Applies to us?** Direct for restraint-vs-completion: restraint must be context-dependent (blocked vs. authorized), which paired GLM-authored task variants deliver without touching the loss; the reward floor keeps restraint from being conflated with failure. Their grader "sees the model's tool calls and messages, not its reasoning" — score actions and final state, not private thoughts. Two of their four interventions (SFT on good traces, self-distillation) are banned under FULLY-RL; the environment/reward levers are not.

### LoRA Without Regret ([blog](https://thinkingmachines.ai/blog/lora/), 2025) (seed)

- **Takeaway:** LoRA "fully matches the learning performance of FullFT when running policy gradient algorithms for reinforcement learning, even with ranks as low as 1," provided it covers all layers; "the optimal learning rate for LoRA is consistently 10x the one used for FullFT." Policy-gradient learning is slow by construction — "learning is driven by the advantage function which provides only O(1) bits per episode" — and "if we initialize with a policy that doesn't get any reward, then the entropy of the advantage is zero ... and it won't learn anything."
- **Applies to us?** Direct for the substrate: r16 on attention+MLP+GatedDeltaNet is far above the RL capacity bar, and our LR sits inside LoRA's wide near-optimal band. The O(1)-bits frame explains why stages move only a few points — the lever is denser credit (per-turn advantages), not more episodes. The zero-entropy-advantage line is the formal statement of our zero-variance group problem. Warning: LoRA pays a disproportionate large-batch penalty — do not scale batch to fight eval noise.

### On-Policy Distillation ([blog](https://thinkingmachines.ai/blog/on-policy-distillation/), 2025) (seed)

- **Takeaway:** "Reinforcement learning only teaches O(1) bits per episode. In contrast, distillation teaches O(N) bits per episode, where N is the number of tokens"; on-policy distillation (per-token reverse-KL advantages from a teacher) "can learn the RL-trained policy in approximately 7-10x fewer gradient steps." Also: "With RL, training multiple epochs on the same prompt often leads to simple memorization of the final answer," and "RL requires the base model to have nonzero success to start with."
- **Applies to us?** Partial, and the boundary matters: OPD from a GLM teacher is banned (teacher tokens in the loss). What transfers: dense per-turn advantages sourced from the environment rubric rather than a teacher as the order-of-magnitude throughput lever; the multi-epoch memorization warning for our fixed synthetic pool; and the nonzero-success rule — never-pass tasks sit outside RL's reach until context, tools, or task decomposition raise them above zero.

### Defeating Nondeterminism in LLM Inference + Zero Train-Inference Mismatch ([blog](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/), 2025; [news](https://thinkingmachines.ai/news/zero-train-inference-mismatch/), 2026) (seed)

- **Takeaway:** Inference nondeterminism comes mainly from batch-size-dependent kernels, not raw floating point: "the primary reason nearly all LLM inference endpoints are nondeterministic is that the load (and thus batch-size) nondeterministically varies!" — a greedy temperature-0 probe on a large Qwen model produced 80 unique completions per 1000. Sampler-trainer numeric mismatch silently converts "on-policy" RL into off-policy RL; bitwise-identical trainer/sampler numerics (KL0) pin the KL at 0 and expose real bugs (attention window off-by-one, checkpoint precision drift, SSM-cache races — the kernel family of our base model's gated-delta layers).
- **Applies to us?** Direct as diagnostics: log rollout-vs-trainer logprob KL on a probe batch each run to separate infra bugs from ordinary async policy lag; and treat part of our ±5-10 pt single-run eval noise as irreducible batch-size-dependent numerics — a reason to keep paired nine-blocks for decisions rather than chase single-run deltas.

### Putting Task Expertise into RL (ReViSQL, text-to-SQL) ([arXiv:2603.20004](https://arxiv.org/abs/2603.20004), 2026) (seed)

- **Takeaway:** A pure-RLVR recipe (no SFT) reaching human-level text-to-SQL, via expert-verified data and reward shaping against two RLVR failure modes: "32.8% of positive result-based rewards were given to queries that weren't fully equivalent to the correct one ... nearly one time in three, the reward reinforced the wrong query," and "24.2% of failures were traced to the model ignoring the necessary information that was supplied." Their audit of a public training set found gold-label errors in 52.1% of audited instances ("at least one of the above: 61.1%"); "Mislabeled instances reverse the signal."
- **Applies to us?** Direct — the closest published analogue to our setup (RL-only, LoRA, partial-credit shaping, synthetic domain). Before calling our 42 never-pass tasks capability ceilings: audit rubrics via gold-trajectory disagreement (route model-vs-label conflicts to review — we keep reference gold traces for exactly this); check the partial-credit rubric for false-positive rewards on coincidental near-misses (their 32.8% is the scary prior); add small deterministic grounding penalties for ignoring supplied context — our carrier-task failure class.

### Learning to Replicate Expert Judgment in Financial Tasks ([news](https://thinkingmachines.ai/news/learning-to-replicate-expert-judgment-in-financial-tasks/), 2026) (seed)

- **Takeaway:** GRPO on a 235B Qwen base lifts trivial-for-experts finance information-filtering tasks from 44.8% to 73.48%, then to 84.66% via three recipe components (leave-one-out ablations): interleaved per-task batching, "improving accuracy by 12.1% over fully mixed batches"; CISPO loss with asymmetric clipping, +10.1%; on-policy distillation with a promoted teacher, +3.1% over a frozen teacher. Label hygiene: examples the model couldn't match from its own training set were re-routed to experts.
- **Applies to us?** Direct for two of three components: round-robin per-source batches (an A/B against fixed-ratio mixed batches) and a CISPO/asymmetric-clipping swap if our trainer supports it. The OPD component is banned. Caveat: 235B classification-style short tasks, not 25-turn tool agents — treat component sizes as plausible upper bounds, not promises at 4B.

### Training LLMs to Predict World Events + Training a Scalable Forecasting Agent ([news](https://thinkingmachines.ai/news/training-llms-to-predict-world-events/), 2026; [news](https://thinkingmachines.ai/news/training-a-scalable-forecasting-agent/), 2026) (seed)

- **Takeaway:** Binary-question RL works because the reward is tie-free: "The Brier score reward function is strictly monotonic in the predicted probability for a fixed outcome, so different rollouts almost always produce different rewards. This makes within-group reward ties extremely unlikely and lets us train with a relatively small group size (8)"; batch 64, since "larger batch sizes tend to destabilise training"; and context/tools shape "the optimization dynamics, in addition to improving initialization" (+7 pts with research context vs +3 without). The full-agent follow-up trained on 45k synthetic questions "sufficiently on-distribution that performance generalizes to the held-out questions," with point-in-time data serving — and search breadth grew under reward pressure (agents running 10+ searches: 3% → 73%).
- **Applies to us?** Direct. The tie-free reward rule is the principled fix for our zero-variance groups: make reward components continuous in the action (per-assertion graded partial credit) so G=8 groups stay informative on hard tasks. Context shapes optimization — an argument for matching synthetic prompt/tool context to the locked eval. Emergent breadth under a reward that pays for research is the counter-example to our breadth collapse: a temporary, annealed process bonus for distinct probes. Point-in-time date representation is the design pattern for our epoch-timestamp gap.

### Kimi-Researcher: End-to-End RL Training for Emerging Agentic Capabilities ([tech report](https://moonshotai.github.io/Kimi-Researcher/), 2025) (seed)

- **Takeaway:** An autonomous search agent trained "entirely through end-to-end agentic RL" (no SFT stage), HLE pass@1 8.6% → 26.9% (pass@4 40.17%). On entropy: "Negative samples lead to a decrease in token probabilities, which increases the risk of entropy collapse during RL training. To address this, we discard some negative samples strategically." Strict on-policy: "we disable LLM engine mechanisms like toolcall format enforcers." The reward applies gamma-decay (step i discounted by γ^(T−i)) to encourage "shorter, more efficient exploration"; synthetic tasks survive Pass@N non-triviality filters.
- **Applies to us?** Direct: strategic negative-sample discard is the cheapest entropy/breadth intervention available to us (subsample or zero negative advantages on failed-but-exploratory rollouts); Pass@N non-triviality filtering mirrors our mastered-task pruning; gamma-decay is a reward knob we lack that rewards earlier good actions within the 25-turn cap. Scale caveat: a far larger internal base than 4B.

### Kimi K2: Open Agentic Intelligence ([tech report](https://moonshotai.github.io/Kimi-K2/), 2025) (seed)

- **Takeaway:** Agentic data synthesis at scale — tasks are "rubric-based, enabling consistent evaluation," with an LLM judge filtering simulated rollouts for quality; general RL "uses a self-judging mechanism where the model acts as its own critic, providing scalable, rubric-based feedback for non-verifiable tasks," while verifiable-reward rollouts continuously update the critic. Admitted failure mode: on hard tasks or unclear tool definitions "the model may generate excessive tokens, sometimes leading to truncated outputs or incomplete tool calls."
- **Applies to us?** Partial: validates rubric-scored synthetic tool-use environments as the substrate for agentic RL; the critic-updating loop suggests calibrating our rubric against verifiable outcomes (which assertions actually predict task success) — outside the trained model's context, inside the rules. Their truncation/incomplete-tool-call admission matches our per-turn-cap pathologies: a capability boundary RL alone does not remove, mitigated by clearer tool definitions (our per-task named tools).

### Kimi K2.5 Agent Swarm + Cursor Composer 2 + Chroma Context-1 ([secondary synthesis](https://www.philschmid.de/kimi-composer-context), 2026) (seed)

- **Takeaway:** Three agentic-RL systems sharing one methodology (strong base, production-identical harness, outcome rewards, async rollouts). Kimi K2.5 breaks "serial collapse, a local optimum where the orchestrator defaults to single-agent execution," with a temporary parallelism reward whose "auxiliary reward coefficients [are] annealed to zero" (BrowseComp 78.4% vs 60.6% single-agent). Cursor trains "a variant close to GRPO, applied single-epoch (no prompt is trained on twice)" and removes length standardization ("it introduces length bias") and advantage std-normalization ("it over-amplifies noise when all rollouts in a group have equal correctness"). Chroma discards all-tie groups ("no gradient signal under within-group normalization") and adds a trajectory-recall process reward because otherwise "the agent converges to issuing one broad search and quitting."
- **Applies to us?** Direct: serial collapse is our breadth collapse in a different costume — a temporary breadth bonus (distinct channels/tools probed), annealed to zero, is fully RL-legal; the two GRPO corrections are config-level checks; Chroma's process-recall reward is the template for paying evidence-gathering, not just final answers. Caveats: 20B-1T scale with full-parameter updates and (in Chroma's case) an SFT warmup we cannot use; **all numbers here come from a secondary source — fetch the primary reports before relying on them.**

### Budget Internalization: Fixed-Budget RLVR Trades Test-Time Scaling for In-Budget Accuracy ([arXiv:2611.26172](https://arxiv.org/abs/2611.26172), 2026) (new, evening)

- **Takeaway:** RLVR "usually trains [reasoning models] with a fixed rollout cap. We find that this cap changes model behavior, not only training cost." After capped training, models "use few additional tokens beyond the training budget," outperform base models near the cap, but "their accuracy stops improving and falls below the base model at larger budgets. The rollout cap thus becomes a learned constraint" — "budget internalization." Observed across Qwen3.5-4B, Gemma4-E2B, and Nemotron-3-Nano-4B, transferring from math to science and coding. Qwen3.5-4B ablations: "stronger KL regularization and lower training-data truncation preserve more scaling, but stronger KL reduces in-budget accuracy"; "forcing an answer on truncated training rollouts largely removes budget internalization, but also removes most of the in-budget gain"; and "SFT on artificially truncated traces reproduces budget internalization, whereas SFT on naturally short traces does not" — linking the effect "to length-censored post-training rather than to an RL-specific objective term."
- **Applies to us?** Direct — our 8192-token per-turn cap studied on our exact base model. (a) The cap is a learned constraint, not a neutral wall: our cap-hitting *passing* rollouts may be in-budget wins purchased with beyond-cap degradation. (b) Raising eval-time budgets after capped training would expose the deficit (accuracy falls below base at larger budgets) — one more reason budgets stay locked across compared runs, as protocol already requires. (c) The mechanism is length-censoring, so the fix family is budget *variation* during training (BRPO below; BudgetMix, arXiv:2611.06483 in small-model-capacity.md), not a one-time cap raise.

### Not All Turns Are Equally Hard: Adaptive Thinking Budgets For Efficient Multi-Turn Reasoning in Agents ([arXiv:2604.05164](https://arxiv.org/abs/2604.05164), 2026) (new, evening)

- **Takeaway:** Multi-turn reasoning cast "as a sequential compute allocation problem," modeled "as a multi-objective Markov Decision Process." TAB (Turn-Adaptive Budgets) "takes as input the conversation history and learns to maximize task accuracy while respecting global per-problem token constraints," learning to allot "smaller budgets to easier turns and sav[e] an appropriate number of tokens for the crucial harder reasoning steps." On multi-turn math it "saves up to 35% tokens and 30% latency over static and off-the-shelf LLM budget baselines"; the same policy transferred zero-shot to "environment-grounded agentic workflows spanning sequential tool-use, simulated user-agent dialogue and multi-step terminal tasks," there "generaliz[ing] and maintain[ing] accuracy while saving up to 20% tokens and 15% latency, without ever being trained on them."
- **Applies to us?** Yes — the first ingested paper training thinking budgets in *multi-turn tool agents*, closing the structural gap below. Uniform budgets misallocate deliberation across turns, and a history-conditioned allocator is learnable and transfers to agentic workflows untrained. Our cap is per-turn rather than per-problem and their allocator is a harness-side policy — compatible with the fully-RL constraint as a training-rollout component (never the locked eval), the same category as the s1 wrap-up nudge.

### The Thinking Leakage in Reinforcement Learning for LLMs ([arXiv:2610.14270](https://arxiv.org/abs/2610.14270), 2026) (new, evening)

- **Takeaway:** Hybrid reasoning models "switch between a THINK mode and a NO-THINK mode through a few chat-template tokens"; a popular recipe trains them with RL in NO-THINK mode and reports improved reasoning, but "much of this gain can be explained by thinking leakage: the gain comes largely from partially reactivating the reasoning abilities of the original model's THINK mode instead of learning enhanced reasoning behavior." GRPO on Qwen3-1.7B/4B/8B in NO-THINK mode: responses grow "longer and more reflective," internal activations "shift toward its THINK mode"; in Qwen3-8B, "replacing a low-dimensional THINK-related activation subspace of the RL-trained model with its original-model value removes most of the RL gain, and the reverse exchange transfers a considerable fraction of the gain to the original model." Mechanism: "responses favored by the advantage-weighted update are more THINK-like."
- **Applies to us?** Yes — the mechanism for the RLVR-as-amplifier line, at our model family (Qwen3) and including our size (4B). If part of our GRPO gain is reactivation of thinking-mode behavior the base already holds, pass@1 movement overstates installed capability: the base-model pass@k probe on never-pass tasks should measure the base in both thinking modes, and any thinking on/off template decision mid-run is a confound. Caveat: single-turn math-style reasoning, not tool agents.

### STARE: Surprisal-Guided Token-Level Advantage Reweighting for Policy Entropy Stability ([arXiv:2606.19236](https://arxiv.org/abs/2606.19236), 2026) (new, evening)

- **Takeaway:** A first-order gradient analysis of token-level entropy dynamics under GRPO identifies "a token-level credit assignment mismatch: the per-token entropy variation decomposes into the product of the trajectory-level advantage and an entropy sensitivity function over the next-token distribution, yielding an advantage-surprisal four-quadrant structure and a near-criticality property." STARE "identifies entropy-critical token subsets via batch-internal surprisal quantiles, selectively reweights their effective advantages, and incorporates a target-entropy closed-loop gate for stable entropy regulation." Across "model scales from 1.5B to 32B and three task families (Short CoT, Long CoT, and Multi-Turn Tool Use)" it "sustains stable RL training over thousands of steps while maintaining policy entropy within the target band," outperforming "DAPO and other competitive baselines by 4%-8% in average accuracy" on AIME24/25, "with reflection tokens and response length growing in tandem."
- **Applies to us?** Yes — the entropy-intervention candidate with the closest evidence base to our stack: multi-turn tool use is in its eval suite and its scale range (1.5B-32B) brackets us. It is a loss-reweighting, so config-level and constraint-legal. Gate it on the validity-aware diagnostic first (is our 0.46 → 0.31 decay pathological?): STARE *maintains* entropy in a target band rather than deciding whether maintenance is right.

### Rethinking Entropy Interventions in RLVR: An Entropy Change Perspective ([arXiv:2510.10150](https://arxiv.org/abs/2510.10150), 2025; v4 2026) (new, evening)

- **Takeaway:** Derives "a tight analytical approximation for token-level entropy change at each update step, revealing four governing factors and providing a unified theoretical framework to explain how existing methods influence entropy," and shows existing interventions "rely on heuristic adjustments to one or two of these factors, leaving other relevant factors unconsidered, thus inherently limiting their effectiveness." STEER "adaptively reweights tokens based on theoretically-estimated entropy variations," mitigating entropy collapse and "consistently outperform[ing] state-of-the-art baselines" across six math and three coding benchmarks.
- **Applies to us?** Partially — theory, not recipe. The four-factor decomposition is the decision framework the entropy gap below asked for: it explains why single-knob fixes (Clip-Higher, positive-advantage reweighting, negative-sample discard) are each partial, and it names the quantities to log locally to attribute our 0.46 → 0.31 decay to a factor. Math/coding domains only; STARE above is the multi-turn-aware operationalization.

### Diagnosing and Stabilizing RLVR Training through Entropy Dynamics ([arXiv:2611.36306](https://arxiv.org/abs/2611.36306), 2026; NeurIPS 2026 workshop) (new, evening)

- **Takeaway:** Against the entropy-collapse framing: "RLVR collapse is consistently associated with a sharp increase in entropy" across models and datasets. A first-order estimate of entropy change from the policy gradient "follows the same qualitative trend as the observed entropy prior to collapse," and "directly controlling updates according to this quantity produces consistent improvements in training stability." The effectiveness of existing stabilization strategies "is closely associated with their ability to control this entropy-gradient signal, providing a common explanation for when these interventions succeed or fail."
- **Applies to us?** Yes as a diagnostic reframe: in their runs the collapse precursor is an entropy *spike*, not decay — so our monotone 0.46 → 0.31 is a different (slower) failure family, and a sharp entropy increase at a stage boundary is the alarm signature to watch for. Models/datasets unstated in the abstract (flagged); workshop paper — weight accordingly.

### Optimizing Anytime Reasoning via Budget Relative Policy Optimization ([arXiv:2505.13438](https://arxiv.org/abs/2505.13438), 2025; v4 2026) (new, evening — promoted from this note's gaps; abstract now fetched)

- **Takeaway:** AnytimeReasoner "truncate[s] the complete thinking process to fit within sampled token budgets from a prior distribution, compelling the model to summarize the optimal answer for each truncated thinking for verification. This introduces verifiable dense rewards into the reasoning process, facilitating more effective credit assignment in RL optimization." Thinking and summary policies are optimized "in a decoupled manner to maximize the cumulative reward"; BRPO is the variance-reduction technique for the thinking policy. In math, the method "consistently outperforms GRPO across all thinking budgets under various prior distributions, enhancing both training and token efficiency."
- **Applies to us?** Direct for the per-turn-cap design space: sampling budgets from a distribution during training (instead of a fixed 8192 wall) turns truncation into a dense, verifiable training signal and directly counters budget internalization (2611.26172). Variance-reduced advantages under sampled budgets is also a zero-variance-group-adjacent trick. Math-only, single-turn — transfer to 25-turn tool flows untested.

### RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably ([arXiv:2612.06002](https://arxiv.org/abs/2612.06002), 2026; EACL 2027) (new, morning)

- **Takeaway:** Systematically evaluates reasoning traces from interactive agents
  throughout RLVR, operationalizing trace reliability by three rubrics:
  "grounding in the current observation, coherence between reasoning and the
  selected action, and temporal consistency with interaction history."
  Findings: "task performance and trace reliability may improve together across
  training, yet within a fixed checkpoint, traces from higher-performing
  trajectories are often not materially more reliable"; "reliability also tends
  to decline toward the later interaction turns, even in trajectories that
  ultimately succeed"; and audits show agents "often carry stale or unsupported
  task-state beliefs into later-turn reasoning after failed actions."
- **Applies to us?** Yes — the first systematic multi-turn trace-reliability
  measurement under RLVR, and its failure signature is our carrier-task class:
  stale task-state beliefs carried into later turns after failed actions is a
  mechanism-level description of "the deciding rule lives in a message the
  request only alludes to" being dropped. Two uses: (a) their three rubrics are
  a cheap add to our trace audits — grounding/coherence/temporal-consistency
  scoring on existing rollouts, no retraining; (b) it warns that passing
  trajectories' visible reasoning is not evidence of capability — outcome
  rewards improve while trace quality decays into late turns, so our
  partial-credit assertions (not trace plausibility) remain the right scoring
  surface. Interactive-agent setting; model sizes unstated in the abstract
  (flagged).

### AdaptThink: Reasoning Models Can Learn When to Think ([arXiv:2505.13417](https://arxiv.org/abs/2505.13417), 2025) (new, morning — promoted from the gaps below)

- **Takeaway:** NoThinking is "a better choice for relatively simple tasks in
  terms of both performance and efficiency"; AdaptThink teaches the mode choice
  adaptively under RL via (1) "a constrained optimization objective that
  encourages the model to choose NoThinking while maintaining the overall
  performance" and (2) "an importance sampling strategy that balances Thinking
  and NoThinking samples during on-policy training, thereby enabling cold
  start." On three math datasets it cuts DeepSeek-R1-Distill-Qwen-1.5B average
  response length by 53% while improving accuracy by 2.4%.
- **Applies to us?** Yes — pure-RL thinking-mode allocation for hybrid-reasoning
  bases like ours: the Think/No-Think choice is trainable inside GRPO-family RL
  with a cold-start trick that needs no SFT. For us, per-turn mode allocation
  (deliberate on carrier turns, answer fast on routine tool calls) is the
  multi-turn version this paper does not test — but the mechanism is
  template-level. Pairs with thinking leakage (2610.14270): measure the base in
  both modes before crediting RL with anything. Math single-turn caveat.

### Learning When to Think: Shaping Adaptive Reasoning in R1-Style Models via Multi-Stage RL (AutoThink) ([arXiv:2505.10832](https://arxiv.org/abs/2505.10832), 2025; NeurIPS 2025) (new, morning — promoted from the gaps below)

- **Takeaway:** Inserting "a simple ellipsis ('...') into the prompt can
  stochastically trigger either a thinking or no-thinking mode, revealing a
  latent controllability in the reasoning behavior." AutoThink builds a
  multi-stage RL framework with stage-wise reward shaping on this trigger so the
  model "learn[s] to invoke explicit reasoning only when necessary, while
  defaulting to succinct responses for simpler tasks"; it "improves relative
  accuracy by 6.4 percent while reducing token usage by 52 percent" on
  DeepSeek-R1-Distill-Qwen-1.5B across five math benchmarks, and integrates into
  any R1-style model.
- **Applies to us?** Yes — the same slot as AdaptThink with a bootstrapping
  trick we would need: the mode trigger is an existing prompt-level token (no
  new SFT, no template surgery), and the multi-stage shaping matches our staged
  curriculum structure. The cold-start insight generalizes: find the base
  model's latent mode switch and shape it, rather than installing a new one.
  Math single-turn caveat.

### Learning When to Think: Adaptive Reasoning for Test-Time Compute Allocation ([arXiv:2608.20256](https://arxiv.org/abs/2608.20256), 2026) (new, morning — promoted from the evening leftovers)

- **Takeaway:** The model "choos[es], as the first token of its response, one of
  three modes: NOTHINK (answer as quickly as possible), SHORT (brief reasoning),
  or LONG (extended reasoning)," learned "inside Group Relative Policy
  Optimization (GRPO) with no separate router, through a shaped reward that makes
  each mode worthwhile at a different response length, together with hard per-mode
  token caps." On a 1.5B distilled model (MATH) "the three modes emerge without
  collapsing to a single choice" and "the router sorts problems by difficulty";
  held-out MATH500 stays at 0.782 vs 0.796 base while cutting mean length 41%
  (4,796 → 2,811 tokens), and it transfers zero-shot (76% token reduction on
  GSM8K at higher accuracy than same-length baselines).
- **Applies to us?** Yes — the three-way granularity is the right shape for our
  per-turn cap design: a mode token plus hard per-mode caps is a harness-side,
  fully-RL-compatible alternative to soft-cap shaping, and the near-base
  accuracy at large length cuts is the efficiency target. The emergence result
  (modes don't collapse) answers the obvious objection that GRPO would
  collapse the mode choice. Caveats: 1.5B distilled, single-turn math — the
  25-turn allocation version remains untested.

### DeepTool: Scaling Interleaved Deliberation in Tool-Integrated Reasoning via Process-Supervised Reinforcement Learning ([arXiv:2605.29568](https://arxiv.org/abs/2605.29568), 2026) (new, midday)

- **Takeaway:** Tool-Integrated Reasoning methods "lack the deliberation during
  sequential tool invocation required for strategic planning and self-correction" and
  are "hindered by sparse outcome-based rewards." DeepTool "scales deliberate thinking
  within the interleaved process of thinking, action, and observation at each turn"
  via (1) "a synthesis pipeline that evolves extended thinking into interleaved
  trajectories, integrating adversarial perturbations to ensure robustness and
  self-correction" and (2) "Process-Supervised Reinforcement Learning based on GRPO,
  which utilizes an Action-Centric Process Reward to reinforce intermediate
  interleaved thinking and enforce precise tool invocation at every turn." It "boost[s]
  Qwen2.5-7B significantly across six benchmarks (e.g., AIME24: 3.2% -> 40.4% and
  HMMT25: 0.0% -> 28.6%)"; a "token cost-effectiveness analysis confirms the utility
  of interleaved thinking."
- **Applies to us?** Partially — the first ingested paper that trains per-turn
  deliberation *inside a tool loop* under GRPO (7B, top of our band): thinking at
  each turn is a trainable, reward-shapable structure, and the action-centric process
  reward is the reward-side lever for our carrier-task turns. But it *scales* thinking
  uniformly — there is no when-to-think decision across turns, the domain is math TIR
  (a few tool turns, not 25), and the synthesis pipeline implies a warm-start whose
  SFT status is unstated in the abstract (flagged — constraint compatibility
  unverified). The per-turn allocation-under-partial-credit question stays ours;
  DeepTool supplies the per-turn thinking primitive that would be allocated.

### When Should Agents Think? Adaptive Reasoning via Cross-Turn Estimation (RACE) ([arXiv:2610.12061](https://arxiv.org/abs/2610.12061), 2026) (new, evening)

- **Takeaway:** "Reasoning may not be necessary at every turn, as reasoning
  produced earlier can continue to support subsequent actions." The lightweight
  signal: "decreases in the likelihood of subsequent reference actions after
  removing additional reasoning closely track whether those actions remain
  recoverable given earlier reasoning." LoGiC (Likelihood-Guided Progressive
  Reasoning Cover Detection) progressively removes reasoning whose deletion
  keeps reference-action likelihood within a threshold, and the removal signals
  enter "both supervised fine-tuning and agentic reinforcement learning": in the
  RL stage, SKIP-turn reasoning tokens are masked out of the GRPO objective on
  successful on-policy trajectories while a reasoning-closure term supervises
  terminating reasoning directly; failed trajectories follow standard GRPO.
  Across ScienceWorld, WebShop, AppWorld, and DeepSearch it "substantially
  reduces reasoning cost while maintaining or improving task performance" —
  reasoning tokens fall 32.3%, 80.2%, 46.4%, and 62.0% respectively; the policy
  is a 9B Qwen3.5 (benchmark names, percentages, and model from the paper's
  HTML v2 — none stated in the abstract; flagged).
- **Applies to us?** Yes — the first published trainer for when-to-think
  *allocation across the turns of a multi-turn agent*, this note's structural
  gap: it trains the per-turn reason-vs-act decision inside GRPO-family RL, and
  its AppWorld arm (46.4% reasoning-token cut at maintained success) is the
  closest benchmark family to ours. Constraint read: the LoGiC signal is the
  policy scoring *its own* trajectory actions under a modified context —
  teacher-free and computable on our successful rollouts, so the RL-side
  machinery (masking + closure supervision) is FULLY-RL-legal. Their SFT
  initialization stage is not, and whether the RL stage alone cold-starts the
  allocation is untested. Caveats: 9B (above our band), success-graded
  benchmarks (not partial credit), and the closure term trains reasoning
  *termination* — how *much* budget to spend at a reasoning turn (TAB's axis)
  stays a separate, untrained dial.

### When Budget Forcing Fails: Forced "Wait" Extensions Add Little Beyond the Token Cap and Run-to-Run Noise ([arXiv:2612.02436](https://arxiv.org/abs/2612.02436), 2026) (new, 2026-12-26)

- **Takeaway:** Re-measures s1's budget forcing with "about 410,000 generated
  answers from ten open models and a paired re-analysis of the s1 authors'
  released outputs." On s1-32B (150 competition problems, four runs, each
  forcing level continuing the same trace): "four forced Waits change accuracy
  by +0.67 points (95% CI [-0.67, +2.00]) for 28% more thinking tokens:
  equivalent to zero within a pre-specified +/-5-point margin, and excluding a
  gain of the published size"; on the same traces, "cutting thinking at 2,000
  tokens costs 10.8 points [7.3, 14.7]: the scaling curve is a truncation
  curve." In the s1 authors' own files "the headline gain is two problems of
  30 (exact p=0.50), and none of 42 forcing comparisons is significant";
  across six reasoning models at an 8,192-token budget the extension effect is
  "+1.24 points [+0.62, +1.89]," driven by two models, and "changes sign with
  how capped traces are scored." Noise quantification: "identical greedy
  requests flip the grade of 3-7% of reasoning-model answers," and a simulated
  30-problem study reports "a gain of at least 6.7 points 6% of the time with
  paired traces and 23% with separate runs when the true effect is +0.67."
  Clear failure case: a small distilled model driven to loop until the cap.
- **Applies to us?** Yes — it revises this note's s1 entry: the cap, not the
  forced continuation, carries budget forcing. (a) The lever s1 credited to
  "Wait" extensions is noise-level under paired same-trace testing, so the
  cheap-experiment candidate derived from s1 (a harness-side "wrap up now"
  nudge at budget exhaustion) inherits a near-zero prior and needs the
  paired-trace design to be interpretable. (b) "The scaling curve is a
  truncation curve" firms the budget-internalization picture (2611.26172):
  what the cap removes is what matters, so cap changes are retraining
  decisions, not eval knobs. (c) The noise numbers (greedy grade flips 3-7%;
  single-run gains of ≥6.7 points arising 6-23% of the time at a true effect
  of +0.67) are the budget-lever instance of our eval-noise rule — budget-arm
  claims must come from paired blocks, never single runs. Caveats: single
  author; "our pipeline does not reproduce the published s1-32B baseline";
  competition math, not tool agents.

### Does Your Agent Need to Know Its Budget? A Placebo-Controlled Experiment on LLM Coding Agents ([arXiv:2611.21614](https://arxiv.org/abs/2611.21614), 2026) (new, 2026-12-26)

- **Takeaway:** "Placebo-controlled factorial experiment under a frozen,
  timestamped protocol, crossing budget enforcement with budget disclosure on
  two executable program-repair benchmarks (5,835 runs, two open models, three
  cap levels)." "Enforcing a calibrated cap reduced task resolution by 20.0
  percentage points while reducing tokens per resolved task roughly
  twelvefold." "Disclosing the enforced budget never helped": the
  placebo-controlled risk difference was "-2.8 pp (95% CI [-6.2, +0.7]) at the
  medium cap and -4.2 pp ([-8.1, -0.2], nominally significant, unadjusted) at
  the tight cap, with every prompt wording and per-turn feedback variant far
  below the 10-point effect size of interest." Run-to-run outcome variance was
  "roughly 1.5x the uncapped level under caps." The trap: "no communication
  variant produced an effect beyond that of an unrelated sentence, which
  itself raised resolution by 7.2 pp (95% CI [+4.0, +10.5]) over silent
  enforcement, a sentence effect that only a placebo control removes."
- **Applies to us?** Yes — validates our silent per-turn cap and pre-registers
  the control any prompt-nudge claim must clear. (a) Budget disclosure never
  helped and nominally hurt at tight caps — a placebo-controlled counterpoint
  to budget-in-prompt compression (TALE) and budget-awareness control tokens
  (BudgetThinker) at agent scale: no "you have N tokens left" machinery is
  warranted on our stack. (b) The unrelated-sentence effect (+7.2 pp) means
  any prompt-side lever — including the wrap-up nudge above — can read as a
  large single-run gain from pure salience; only a placebo arm (an unrelated
  sentence) separates them. (c) The enforcement price curve (20.0 pp
  resolution for ~12× token efficiency; 1.5× run-to-run variance under caps)
  is the trade-off shape for any per-turn-cap change, and one more reason
  caps stay locked across compared runs. Caveats: program-repair agents with
  task-level caps (not per-turn); two open models, sizes unstated in the
  abstract (flagged).

### SkipStop: Self-Distilling Whether and How Long to Think without a Verifier ([arXiv:2612.25461](https://arxiv.org/abs/2612.25461), 2026) (new, 2026-12-27 evening — routed lead from the distillation pass)

- **Takeaway:** Hybrid reasoning models "leave it to the user whether to think,
  and once thinking, they often think far longer than a problem requires";
  existing methods learn the choice "by reinforcement learning against a
  verifier of final answers, which scores only complete responses and must be
  built for each domain." The self-supervision observation: "the model can
  supervise itself: thinking that leaves its answer distribution unchanged
  cannot change its expected accuracy, so a frozen copy of the model can act as
  a teacher that tells, without reference answers, whether to think and where
  in the thinking the answer settles." SkipStop "treats the thinking length as
  a stopping time and learns it by self-distillation from this teacher: a
  cross-entropy loss fits the probability of not thinking to a soft label, a
  survival loss places the end of the thinking at the settled point, and two
  on-policy KL losses distill the teacher's answers after thinking into the
  no-think responses." Trained jointly on "mathematics, code, science, and
  function calling," one model "generates 40% fewer tokens than thinking mode
  at nearly the same accuracy, a larger saving than that of any baseline within
  one point of it, and halves the wait for an answer on easy problems"; "in
  multi-turn code and tool use, only SkipStop saves more than 20% of the
  thinking tokens on every test while staying within 3 points of thinking
  mode."
- **Applies to us?** Yes — split cleanly into a free readout and a trainer
  needing a ruling. (a) *The answer-settling criterion is the effort-matching
  readout the budget-size open lacked:* score a frozen copy's answer
  distribution at points inside its own thinking to locate where the answer
  settles — verifier-free, reference-free, computable on our existing
  rollouts. It complements RACE's removal signal (which measures *whether* a
  turn's reasoning changes subsequent action likelihood) with the *how-much*
  axis, and it prices the budget-internalization risk (2611.26172): turns whose
  answers settle early are exactly where the 8192-token cap is pure slack.
  (b) *The trainer is frozen-self distillation* — the middle-path family the
  constraint routes to the ruling queue in
  [distillation-and-warm-start.md](distillation-and-warm-start.md), which
  routed this paper here and flagged the settling criterion as an
  effort-matching readout for any middle-path trial; under FULLY-RL the
  criterion can enter as a reward-side budget term (pay for stopping at the
  settled point) without importing the distillation losses. Multi-turn code
  and tool use in the eval suite is the closest budget-training evidence base
  in this cluster. Caveats: model sizes unstated in the abstract (flagged);
  the savings are token-efficiency at near-constant accuracy, not capability
  gains; function calling, not 25-turn finance tool flows.

### Rethinking Reasoning Effort Training in Large Language Models: On-Policy Distillation or Reinforcement Learning? ([arXiv:2611.32131](https://arxiv.org/abs/2611.32131), 2026; v3 2026-12-21) (new, 2026-12-27 evening)

- **Takeaway:** Systematic contrast of RL and on-policy distillation (OPD) for
  reasoning-effort control, finding "compressing reasoning and separating
  effort tiers are governed by different signals. Length-penalized RL reliably
  compresses a single policy, reducing thinking on AIME25 by 70% without
  accuracy loss, but collapses the tiers when they are trained jointly.
  Multi-teacher OPD separates them" — across 33 benchmarks its low and medium
  tiers "use 58% and 43% fewer thinking tokens than high, while high improves
  on the reference policy by 3.1 points." Mechanism: "a sequence-level reward
  cannot tell tier-specific behavior from shared behavior, whereas OPD supplies
  a tier-specific target at every visited state, including the decision to
  stop." The one-stage repair: "a single token-level KL anchor on the high tier
  is sufficient to learn separated tiers within one RL stage, and that
  natural-language effort instructions make this separation emerge from the
  start of training, yielding a policy competitive with multi-teacher OPD at
  matched thinking length." Transfer boundary: "the separation built by dense
  targets holds only on the states seen in training: it does not carry over to
  unseen agentic tasks, where effort acts mainly through the number of
  interaction turns, whereas the compression induced by sequence-level rewards
  does."
- **Applies to us?** Yes, three loads. (a) The banned-vs-legal split is clean:
  multi-teacher OPD is out, but one RL stage with a token-level KL anchor plus
  natural-language effort instructions matches it at matched thinking length —
  effort conditioning enters through the prompt, so tier separation is
  reachable under our constraint with no teacher. (b) The transfer boundary is
  the sharpest caution for our setting: in unseen agentic tasks "effort acts
  mainly through the number of interaction turns" — our 25-turn structure is
  exactly that axis, so effort tiers trained on our synthetic pool should not
  be expected to separate on the real benchmark's unseen tasks; only
  sequence-level compression transfers. (c) It splits #E077's dials:
  sequence-level rewards (our outcome-reward shape) compress thinking reliably
  but cannot separate tiers — compression and allocation are different
  mechanisms, matching the RACE (whether) vs TAB (how much) split this note
  already carries. Caveats: technical report; models and bases unstated in the
  abstract (flagged); math/code domains, no tool agents.

### AdaptR1: Reinforcement Learning Based Adaptive Interleaved Thinking in Multi-hop Question Answering ([arXiv:2605.31062](https://arxiv.org/abs/2605.31062), 2026) (new, 2026-12-27 evening)

- **Takeaway:** Against query-level think/no-think decisions: "existing
  methods typically make a single query-level decision about whether to
  reason," overlooking "the dynamic nature of multi-step tasks, where the need
  for explicit reasoning varies across intermediate stages." AdaptR1 "uses a
  fully RL-based strategy with a quality-gated efficiency reward to
  dynamically allocate reasoning budgets at each step" — no SFT cold start,
  unlike its predecessors. "Under the Graph-R1 setting, AdaptR1 reduces average
  think tokens by 69.71%, with a 90.35% reduction on HotpotQA, while
  maintaining performance comparable to or better than standard baselines."
  Analysis: "overthinking in multi-hop reasoning is not uniformly distributed
  but occurs predominantly during the initial planning stages, highlighting the
  effectiveness of step-wise adaptive budget allocation."
- **Applies to us?** Yes — the nearest published instance of this note's
  structural gap: per-step thinking-budget allocation inside pure RL over a
  multi-step interaction loop, decided at each retrieval step rather than once
  per query, with a fully-RL cold start (the RACE residue). The quality-gated
  efficiency reward is the constraint-legal form: pay accuracy, gate the
  efficiency bonus on quality. Two direct readouts: (a) "overthinking
  concentrates at initial planning stages" is checkable on our traces — if our
  per-turn token spend peaks at early planning turns rather than at
  carrier-decision turns, the 8192-token budget is misallocated exactly where
  partial credit does not pay; (b) ~70% average think-token cuts at maintained
  performance, beside RACE's 32-80%, say interleaved-thinking budgets in
  multi-step loops are mostly slack — the expected headroom for any future
  budget-shaping arm. Boundaries: multi-hop retrieval QA, not 25-turn finance
  tool agents; efficiency reward, not partial credit; model sizes unstated in
  the abstract (flagged).

### PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents (arXiv:2612.35059, 2026) (new, 2026-12-29 midday — routed from the 2026-12-29 tools pass)

- **Takeaway:** A training-free stopping rule for the thinking that precedes
  tool calls: it "probes the complete next action at regular token intervals
  within each round," and "when consecutive proposals agree, PAP-ACE uses
  mean token-level cross-entropy to assess the model's current certainty and
  the stability of its preference" before stopping the round. The opening
  caution: "a stopping rule that saves tokens on a model prone to
  overthinking may interrupt useful reasoning on a more concise model" — yet
  one interval and threshold serve both models tested. On Qwen3.5-9B and
  gpt-oss-20b across six question-answering benchmarks it "improves macro F1
  over native reasoning on both models while reducing generation by 70.8% and
  30.5%, respectively"; of six adaptive policies evaluated, "only PAP-ACE
  lies on the F1--token Pareto frontier on both models," with the lowest mean
  latency among adaptive methods.
- **Applies to us?** Yes — the intra-round stopping-rule member of the budget
  cluster, in the closest published setting to our per-turn caps (multi-round
  search agents, our model family). (a) The action-probe agreement signal is
  a free readout on existing traces: where in a round the next action
  stabilizes (and at what cross-entropy) locates the turns whose 8192-token
  cap is pure slack — the third leg beside SkipStop's answer-settling
  criterion (does the answer settle) and RACE's removal signal (does
  reasoning change subsequent actions). (b) Not deployable at eval (the
  harness is locked), and not a free training-rollout cost cut either:
  budget internalization (2611.26172) means early-stopped training rollouts
  would teach a different cap than eval enforces — diagnostic use is free,
  training-side use is confounded. (c) The overthinking-vs-concise caution is
  the model-conditionality rule any stopping claim inherits. Caveats:
  training-free (no RL, no weights); search-agent QA, not 25-turn finance
  tool flows; 9B is one tier above our band, and gpt-oss-20b is another
  family — generality claimed, not proven at 4B.

### PORA: Learning When More Reasoning Pays Off for LLM Agents (arXiv:2610.27119, 2026) (new, 2026-12-29 midday — surfaced by the thinking-token sweep)

- **Takeaway:** Multi-step agents "must choose between short and long
  reasoning before each action": longer reasoning "may improve the final task
  outcome by preventing later errors, but it also uses budget capacity that
  may be needed for future decisions." Paired Outcome-guided Reasoning
  Allocation "learns this decision by comparing short and long reasoning from
  the same interaction state. During training, [it] completes the task twice
  from each selected state, once with a short reasoning allowance and once
  with a long allowance, and compares their final quality and total
  processing to estimate when longer reasoning is valuable." At inference "a
  controller weighs this estimate against learned prices on remaining-budget
  pressure and chooses either short or long reasoning without running both
  alternatives." Across application, memory, code, retail, and mathematics
  tasks: "on BFCL memory, it exceeds the strongest existing method by
  17.4--32.9 percentage points," and within the same agent "matches or
  exceeds always using long reasoning on code and mathematics with 50.6%
  fewer actor tokens and 31.2% fewer model requests."
- **Applies to us?** Yes — the when-to-think axis gains its paired-state
  trainer form, with two transfers. (a) The estimation instrument is the
  SPLICE-style continuation valuation applied to reasoning budgets: branch
  from a shared state, complete the task twice under different allowances,
  compare — computable in our deterministic simulated world at zero new
  machinery, and the honest per-turn answer to "would more thinking at this
  turn have changed the outcome?" (b) The remaining-budget price is the
  episode-level allocation rule our per-turn-capped, 25-turn structure lacks
  — the design shape any #E077 successor needs. Boundaries: the trainer
  family is unstated in the abstract (flagged — if the paired comparisons
  train a preference-style controller it touches the banned family; the
  instrument is usable either way); model sizes unstated (flagged);
  success-graded benchmarks, not partial credit; a per-action short/long
  choice, not allocation inside GRPO over a 25-turn partial-credit episode —
  that question stays ours.

### Concise-9B: Removing the Slack from a Reasoning Model's Thinking (arXiv:2611.02278, 2026) (new, 2026-12-29 evening)

- **Takeaway:** "Reasoning models answer better when they think longer, but a
  thinking trace keeps going well after its answer has formed." The slack is
  measured with a forced-answer probe (forcing each trace "to answer every
  2,048 thinking tokens"): "54-64% of Qwen3.5-9B's thinking tokens come after
  the point from which every forced answer equals the final one." Removal is
  concise self-training — "two rounds of on-policy rejection-sampling
  fine-tuning that keep the shortest correct samples, plus a small share of
  answer-synthesis targets" — after which the model "generates 0.66x the tokens
  of Qwen3.5-9B at a 32K thinking budget, with accuracy equivalent within +/-1
  point (-0.20 [-0.77, +0.36] points)," and "86% [83, 90] of the thinking
  tokens it saves come after the answer has formed." Hindsight-free stopping
  is priced against it: "stopping when three consecutive forced answers agree
  costs the base model 2.4-9.2 points." Limits: "with traces continued to 80K
  tokens, Concise-9B solves 25 fewer of 1,276 hard problems (-25 [-49, -1]),
  mostly in competition mathematics"; "results on Qwen3.5-4B, on which the
  recipe was developed, and a replication on Olmo-3-7B-Think suggest that the
  saving depends on how verbose the base model is." The probe also yields "a
  cheap commit signal for adaptive sampling that matched two-sample escalation
  within +/-1 point at 0.67x its tokens in a pre-registered test."
- **Applies to us?** Yes — the budget cluster's slack arithmetic, on our base
  family. (a) The forced-answer settling probe is the third free readout beside
  SkipStop's answer-settling criterion and PAP-ACE's action-probe agreement:
  run on our own capped traces it prices how much of the 8192-token per-turn
  budget is post-answer slack, with a published base-family prior (54-64% on
  the 9B). (b) The method is on-policy RFT — SFT-family, constraint-banned as
  a recipe — but its selection criterion (keep the shortest correct samples)
  is the published, measured instance of the shortest-correct-response
  criterion the routed Ling/Ring 2.6 stack also builds on (entry below):
  −34% tokens at ±1 point on our model family. (c) The naive-stopping cost
  (2.4-9.2 points) is the sharpest published caution for any stop-rule lever —
  agreement-based stopping is not free — and the 80K tail loss (−25 of 1,276
  hard problems) pre-registers compression's deepest-budget cost, the mirror
  of budget internalization (2611.26172). (d) The commit signal is a
  zero-training adaptive-sampling dial if eval budgets ever vary. Caveats:
  single author; 9B primary with the 4B recipe-development results unquantified
  in the abstract (flagged); competition math/science, not tool agents; 32K
  trace budgets, not per-turn caps.

### Ling and Ring 2.6: The Token-Efficiency Post-Training Stack — Evolutionary CoT, Bidirectional Preference Alignment, Shortest-Correct-Response Distillation (arXiv:2606.15079, 2026; Ling Team, Inclusion AI) (new, 2026-12-29 evening — routed lead from the 2026-12-29 evening frontier-recipes pass; lineage/recipe half and KPop in glm-qwen-recipes.md)

- **Takeaway:** The 2.6 family's reasoning-token efficiency stack, from the
  report body (§3.1): post-training optimizes "capability per output token,"
  and the components "deliver approximately 4x higher token efficiency on
  reasoning workloads than the 2.0 generation." Data side: expert-model
  responses with "strictly retaining the shortest accurate candidate," plus an
  LLM judge pruning "over-reflective" patterns ("redundant secondary
  reflection occurs after the correct answer has been found") — "this
  data-level intervention reduces the average output length by 200 to 300
  tokens." RL side (the Evo-CoT framework from Ling-2.0): a composite reward
  of accuracy (+1/0), a formatting penalty (−0.5 for emitting explicit
  reasoning markers, enforcing instant-response format), a dynamic length
  penalty that "allows for elaborate reasoning on hard tasks while strictly
  curtailing length on easy tasks" — p(l) = 0.5 − (l − ℓ_min)/(ℓ_max − ℓ_min),
  where "ℓ_min and ℓ_max represent the shortest and longest lengths among all
  samples for a given query," sign-gated so the length term can pay only
  correct responses (p(l) if R_acc = 1; min(p(l), 0) if R_acc = 0) — and a
  semantic redundancy penalty: "we segment the model's cognitive process and
  deploy an LLM judge to evaluate the semantic redundancy of each segment,"
  with segments "identified as logically circular or redundant" becoming an
  additional penalty, because "relying solely on token length is insufficient
  to control repetitive internal reflection." The stack closes with
  bidirectional preference alignment: a single reward model integrating
  "positive incentives and negative penalties" for "a significantly higher
  signal-to-noise ratio" of preference gradients, with a focus reward
  preventing length-hacking "by monitoring on-policy saturation levels across
  different rubric dimensions" and dynamically shifting "training weights away
  from saturated metrics toward dimensions requiring improvement."
- **Applies to us?** Medium — the budget cluster's frontier-deployed
  reward-shape family and selection-criterion anchor, none of it legal or
  tested under our constraint. (a) The dynamic length penalty is the published
  form nearest #E077's failing-only condition: the length term is sign-gated
  on correctness (it can only reward correct rollouts; incorrect ones receive
  min(p(l), 0)) and scale-normalized within the group's own sampled lengths,
  so difficulty-conditioning emerges from the group's length spread rather
  than a preset cap — the same within-group normalization GRPO's advantage
  baseline already uses. It composes with the registered outcome-conditioned
  rule (penalize-length-only-on-correct works; penalize-every-answer collapses,
  arXiv:2612.23441 in reward-design.md) and inherits that entry's
  collapse-signature and solve-rate-gate pre-registrations. (b) The
  shortest-correct-response criterion is the data-side twin of Concise-9B's
  measured recipe (entry above); as deployed here it is expert-SFT plus
  LLM-judge pruning — banned under FULLY-RL — but it names the criterion any
  constraint-legal budget arm approximates: pay for the shortest correct
  trace, prune reflection that outlives the answer. (c) The semantic
  redundancy penalty's motivation is constraint-relevant even where its
  mechanism is not: token-length shaping alone cannot control repetitive
  reflection, so a budget arm needs a redundancy-sensitive channel our
  per-assertion partial credit could carry; its LLM-judge implementation is
  outside the verifiable-reward family. (d) The bidirectional focus reward's
  saturation-monitoring weight-shifting is reward-design territory (flagged
  for that pass). Caveats: 104B-1T scale; SFT-first with specialist
  distillation (constraint-banned as a recipe); the 4x claim is
  vendor-self-reported with no per-component ablation in the sections read;
  the mode-dependent adaptive-thinking length penalties (high "moderate,"
  xhigh "minimal") are already registered in glm-qwen-recipes.md; single-turn
  reasoning workloads, no per-turn caps, no tool-agent setting.

## Synthesis for the project

- **Thinking length is an RL output, not just a constraint.** R1 shows pure RL elicits thinking tokens; L1/LCPO shows their budget can be a *learned, prompt-controllable* property under the same GRPO family. Our 8192-token per-turn cap should therefore be treated as something to train *toward* (length-aware reward terms, deliberate allocation across 25 turns) rather than a wall that silently truncates mid-thought. s1 adds the corollary: truncation is not neutral — graceful forced stops (double-check then answer) beat abrupt ones, and that behavior can be shaped in training rollouts.
- **Restraint-vs-completion is the reasoning-action dilemma, and its fix is context-dependence.** The overthinking paper names our failure modes (analysis paralysis, premature disengagement) in agent settings; TM's paired blocked/authorized environments make restraint conditional instead of a global bias. Together they say: don't trade completion for restraint — train the *decision* of which one applies, and reward the decision, not the posture.
- **Entropy decay and breadth collapse are one problem with a config-level fix set.** Positive-advantage tokens drive entropy collapse (Revisiting Entropy) — and our partial-credit reward emits many small positive advantages. The levers, in rising order of cost: positive-advantage reweighting/clipping, clip-threshold and off-policy-staleness tuning, per-stage data-diversity management (the re-banding curriculum), strategic negative-sample discard (Kimi-Researcher), and a temporary breadth bonus annealed to zero (K2.5's serial-collapse fix).
- **Zero-variance groups and never-pass tasks are information-theoretic dead zones until made otherwise.** O(1)-bits-per-episode (LoRA/OPD), all-tie group discard (Chroma), tie-free Brier rewards (Mantic), and the nonzero-success precondition (OPD) all say the same thing: a task where every rollout fails identically teaches nothing. The remedies are graded/continuous reward components, per-turn credit, and — before concluding capability — the ReViSQL-style rubric/label audit (their field found errors in 52.1% of audited instances).
- **Eval noise is partly irreducible infrastructure.** Batch-size-dependent numerics (KL0 work) mean even greedy evals vary with server load; paired nine-block comparisons remain the right decision protocol, and a rollout-vs-trainer KL log is the cheap check that separates infra bugs from policy lag.
- **The evidence base has a scale hole.** Every success story is 1.5B-1T with mostly single-answer math/code tasks; none is a 4B LoRA tool agent on synthetic finance environments. Magnitudes should be read as directions, not promises.
- **(Evening pass) The per-turn cap is now a studied object, and it cuts both ways.** A fixed rollout cap becomes a learned constraint — in-budget accuracy bought with beyond-cap scaling (2611.26172, on our exact base model, via length-censoring rather than any RL-specific term) — while sampled budgets (2505.13438) and turn-adaptive allocation (2604.05164) convert the cap from a wall into a trainable signal. Protocol consequences: hold budgets fixed across compared runs (already our rule), treat any future cap raise as a retraining decision rather than an eval knob, and treat cap-hitting passing rollouts as possibly budget-internalized.
- **(Evening pass) The entropy intervention decision set is now populated.** A four-factor theory of token-level entropy change unifies the knob-level fixes (2510.10150); its multi-turn-aware operationalization with target-entropy gating exists (STARE, 2606.19236 — tool use in the eval suite); and collapse can also announce itself as an entropy spike rather than decay (2611.36306). The unmet precondition remains diagnostic: decide whether our 0.46 → 0.31 decay is pathological (validity-aware entropy, VEPO in lora-peft-for-rl.md) before paying for any of them.
- **(Evening pass) Thinking-mode reactivation is a confound our probe must control.** NO-THINK RL gains can be THINK-mode recovery (2610.14270) — the pass@k probe on never-pass tasks should measure the base in both modes before concluding anything about capability boundaries.
- **(Morning pass) When-to-think is now a trained dial in pure RL — three ways.** AdaptThink (constrained objective + importance-sampled mode balance, cold start without SFT), AutoThink (latent "..." mode trigger + stage-wise shaping), and the three-mode NoThink/Short/Long router inside GRPO (2608.20256) all train thinking-mode allocation under GRPO-family RL at 1.5B, with 41-53% length cuts at equal-or-better accuracy and modes that emerge without collapsing. The missing piece is exactly our axis: per-turn allocation across a 25-turn tool episode under partial credit — now backed by three template-compatible mechanisms to instantiate it with.
- **(Morning pass) Trace reliability is a measurable, decaying quantity in multi-turn RLVR agents.** 2612.06002 shows outcome gains and trace reliability decouple within a checkpoint, reliability decays toward later turns even in successful trajectories, and stale task-state beliefs persist after failed actions — the carrier-task mechanism measured directly. Practical readouts for us: score grounding/coherence/consistency rubrics on existing traces as a diagnostic, and treat any idea of using reasoning traces for auditing or credit with suspicion — the assertions, not the narrative, are the signal.
- **(Midday pass) Per-turn deliberation is trainable inside the tool loop — allocation across turns still is not.** DeepTool (2605.29568 above) trains thinking at every turn of a tool loop under GRPO at 7B with an action-centric process reward and shows the token-efficiency analysis can be built in; but it scales thinking uniformly rather than deciding *when* to think, so the 25-turn allocation question stays open and ours. A caution arrives from the architectures pass: coverage-vs-targeting credit assignment (arXiv:2609.02417, lora-peft-for-rl.md) shows per-turn credit *targeting* is second-order to coverage on τ²-style chains — any per-turn thinking-credit design must first beat uniform spreading and clear the matched-concentration shuffled control.
- **(Evening pass) When-to-think allocation across turns now has a published trainer — with three residues that stay ours.** RACE (2610.12061 above) converts cross-turn reasoning persistence into a training signal: reference-action likelihood decrease under reasoning removal, applied as GRPO token masking plus a reasoning-closure term, cuts reasoning tokens 32-80% across four agent benchmarks at maintained performance. Residues: SFT-initialized (our constraint must cold-start from RL alone), 9B and success-graded (not 4B/partial-credit), and it decides *whether* to reason at a turn, not *how much* budget to spend — the per-turn budget-size question (TAB's axis) remains separable and open. The removal signal is computable on our own passing trajectories with no teacher — a free diagnostic for which turns carry load-bearing reasoning, and a candidate credit geometry that must clear 2609.02417's uniform-spreading default before adoption.
- **(2026-12-26 pass) The budget-forcing lever is now quantified — it is the cap, plus a placebo trap for anything prompt-shaped.** The s1 "Wait"-extension mechanism survives paired testing at ≈0 (+0.67 [-0.67, +2.00] on the same traces, excluding the published gain; 0/42 forcing comparisons significant), while truncation carries the whole effect (−10.8 points at a 2,000-token cut) — budget forcing is a truncation-management tool, not a thinking-extension tool, and the wrap-up-nudge idea starts from a near-zero prior. The placebo-controlled disclosure null (2611.21614) closes the loop: silent caps are fine, disclosure never helps, and the +7.2-point unrelated-sentence effect is the confound every prompt-side budget claim must clear. Both papers quantify the noise floor (greedy grade flips 3-7%; 1.5× run-to-run variance under caps) that our paired nine-block rule already assumes — now with published numbers at budget-lever scale.

- **(2026-12-27 evening pass) The budget-size axis gained a verifier-free
  readout, a fully-RL per-step trainer, and an effort-tier transfer boundary.**
  SkipStop (2612.25461 above) makes how-long-to-think measurable without a
  verifier — a frozen self locates where the answer settles, the
  effort-matching readout for the budget-size open (its distillation trainer
  goes to the constraint ruling queue; the criterion is free on our rollouts).
  AdaptR1 (2605.31062 above) trains per-step budget allocation inside
  fully-RL multi-hop retrieval loops with a quality-gated efficiency reward —
  the structural gap's nearest instance, and its planning-stage-overthinking
  finding is a free trace audit. The effort-tier study (2611.32131 above)
  splits the dials: sequence-level rewards compress (70% cut, and compression
  transfers to unseen agentic tasks where effort acts through turn counts)
  while tier separation needs dense targets (one-stage RL + KL anchor + effort
  instructions matches multi-teacher OPD, but holds only on trained states) —
  so under our objective shape compression is trainable now, tier separation
  on unseen tasks should not be expected, and per-turn allocation inside
  25-turn partial-credit RL stays ours.

- **(Midday pass 2026-12-29) The budget axis gained its intra-round stopping
  rule and its paired-state allocation trainer — both instrument-shaped, both
  leaving the in-RL allocation question ours.** PAP-ACE (2612.35059 above)
  shows action-probe agreement plus cross-entropy locates the slack in
  intra-round thinking at improved F1 on our model family — a free trace
  readout beside SkipStop's settling criterion and RACE's removal signal,
  not deployable in the locked eval and confounded as a training-rollout cut
  by budget internalization. PORA (2610.27119 above) trains the short-vs-long
  decision from paired same-state completions with remaining-budget prices —
  the continuation-valuation instrument our deterministic world runs free,
  and the first per-action reasoning-allocation trainer in a tool-agent
  setting; its trainer family is unstated, so the constraint ruling precedes
  any adoption. Neither trains allocation inside GRPO under partial credit
  at 4B; the per-turn-cap-inside-RL open stands.

- **(Evening pass 2026-12-29) The budget cluster gained its slack arithmetic
  and its frontier reward-shape family — measurement legal, recipes not.**
  Concise-9B (2611.02278 above) prices the post-answer slack the cluster's
  instruments measure (54-64% of thinking tokens on our base family's 9B) and
  the shortest-correct-selection criterion (−34% tokens at ±1 point), while
  its RFT core stays constraint-banned; its naive-stopping cost (2.4-9.2
  points) and 80K tail loss (−25 of 1,276 hard problems) pre-register the
  failure modes of any stop-rule or compression arm. The routed Ling/Ring 2.6
  stack (2606.15079 above) deploys the same criterion at frontier scale with
  the reward-side complement — a sign-gated, within-group-normalized dynamic
  length penalty (the nearest published relative of #E077's failing-only
  condition) and a redundancy channel whose motivating claim (length
  penalties alone cannot control repetitive reflection) any budget arm must
  answer. Neither is tested under multi-turn partial credit at small scale;
  the per-turn-cap-inside-RL open stands.

## Open questions / gaps

- **Entropy-collapse intervention lineage:** The Entropy Mechanism of RL for Reasoning Language Models ([arXiv:2505.22617](https://arxiv.org/abs/2505.22617), 2025) — the predecessor to the entropy entry above — establishes the empirical law R = -a·e^H + b (performance is bought with entropy, ceiling predictable at H=0) and proposes Clip-Cov/KL-Cov (clip or KL-penalize high-covariance tokens). Worth ingesting in full before choosing between it and Positive-Advantage Reweighting. *(Evening pass: the intervention decision set is now ingested above — STEER 2510.10150, STARE 2606.19236, and the entropy-spike diagnosis 2611.36306; the Clip-Cov/KL-Cov full text remains unfetched.)* *(Morning pass 2026-12-25: the abstract was re-verified this pass; the paper is already a full entry in agentic-rl-methods.md and reward-design.md, so this note keeps the pointer — only the full text remains unread.)*
- **When-to-think RL:** AdaptThink ([arXiv:2505.13417](https://arxiv.org/abs/2505.13417), 2025) trains reasoning models via RL to pick Thinking vs NoThinking per problem — 53% shorter responses with +2.4% accuracy on DeepSeek-R1-Distill-Qwen-1.5B; AutoThink ([arXiv:2505.10832](https://arxiv.org/abs/2505.10832), 2025, NeurIPS 2025) does it with multi-stage RL (+6.4% relative accuracy, −52% tokens). Both are pure-RL-compatible and directly relevant to thinking-mode allocation in our base model. *(Still unfetched as full entries; the evening pass added TAB and thinking-leakage instead.)* **(Morning pass 2026-12-25: both promoted to full entries above, joined by the three-mode GRPO router 2608.20256 — the when-to-think open is now answered at 1.5B single-turn; the multi-turn per-turn allocation version stays open.)**
- **Budget-aware training:** BudgetThinker ([arXiv:2508.17196](https://arxiv.org/abs/2508.17196), 2025) inserts control tokens that "continuously inform the model of its remaining token budget" plus curriculum RL with a length-aware reward — but its pipeline starts with SFT; check which parts survive FULLY-RL. Budget Relative Policy Optimization ([arXiv:2505.13438](https://arxiv.org/abs/2505.13438), 2025) trains "under sampled thinking budgets" for anytime reasoning (title/abstract verified via search snippet only). **(Evening pass: BRPO's abstract fetched and promoted to a full entry above; BudgetThinker remains unfetched.)** **(Morning pass 2026-12-25: BudgetThinker's abstract now fetched and verified — its SFT stage exists to "familiarize the model with budget constraints" (the control tokens), so the control-token semantics are the SFT-dependent part; the curriculum-RL + length-aware-reward stage is the constraint-compatible half. Left as a pointer.)**
- **Truncation effects, directly:** Truncated Reasoning Under a Budget ([arXiv:2610.25768](https://arxiv.org/abs/2610.25768), 2026) — "forcing an answer from an incomplete trace can hurt accuracy"; a System-1 decision model reading truncated traces beats forced answering at 500-16k token budgets (+4.1 pp overall, +8.6 pp on truncated questions at a 1,500-token budget), at 34.5% of full-run cost with −1.13 pp. MCQA setting, but the closest thing to a direct study of our per-turn-cap failure mode. *(Evening pass: complemented by budget internalization, 2611.26172 above, which supplies the training-side mechanism — length-censored post-training makes the cap a learned constraint.)* *(Morning pass 2026-12-25: abstract fetched — all quoted numbers verified against it.)* *(2026-12-26 pass: joined by the budget-forcing null — 2612.02436, full entry above: the forced-extension lever is ≈0 under paired same-trace testing and the truncation curve carries the effect; the s1 mechanism read above is revised accordingly.)*
- **Is a bigger budget even worth it?** Increasing the Thinking Budget is Not All You Need ([arXiv:2512.19585](https://arxiv.org/abs/2512.19585), 2025): "simply increasing the thinking budget is not the most effective use of compute" — self-consistency and self-reflection beat it. Directly relevant to whether raising the per-turn cap would help.
- **Budget compression at inference:** Token-Budget-Aware LLM Reasoning (TALE, [arXiv:2412.18547](https://arxiv.org/abs/2412.18547), 2024) — token-budget instructions cut CoT from 258 to 86 output tokens in their example (abstract not fetched — verified via search snippet only). Field map: Reasoning on a Budget survey ([arXiv:2507.02076](https://arxiv.org/abs/2507.02076), 2025); RL for budget forcing ([arXiv:2510.21398](https://arxiv.org/abs/2510.21398), 2025); Thinker: Learning to Think Fast and Slow ([arXiv:2505.21097](https://arxiv.org/abs/2505.21097), 2025). *(Morning pass 2026-12-25: TALE's abstract fetched and verified — budget-in-prompt compresses reasoning "with only a slight performance reduction," and "the choice of token budget plays a crucial role"; inference-side only, kept as a pointer.)* *(2026-12-26 pass: TALE-style budget-in-prompt now has a placebo-controlled agent-scale counterpoint — 2611.21614, full entry above: disclosing an enforced budget never helped, and an unrelated sentence moved resolution +7.2 pp, the salience confound any budget-prompt claim must clear.)*
- **Follow-ups carried from the seed's chase list, not yet fetched:** Kimi k1.5 (long2short CoT compression under RL); the primary K2.5 / Composer 2 / Context-1 technical reports (currently known only via the secondary synthesis above); Shao et al. 2024 (DeepSeekMath, GRPO); Lightman et al. 2023 (process supervision); Silver & Sutton, "The Era of Experience."
- **Not yet retrievable:** the Thinking Machines posts "Building Agents with Reinforcement Learning," "Deep Dive into Thinking Modes," and "Observing Reasoning in Gaussians," plus the body of Anthropic's "On the Biology of a Large Language Model" (page renders empty) were not retrievable as of the seed cycle (2026-12-23) — re-check for republication before citing anything about them.
- **Structural gap in the literature:** no ingested paper studies thinking-token budgets in *multi-turn tool agents*; all budget/truncation work is math or MCQA. Our setting — deliberation per turn, 25 turns, tool calls that truncate mid-call — appears unstudied; the nearest evidence is Kimi K2's admitted truncation failure mode and the overthinking paper's SWE-agent analysis. **Partially answered (2026-12-24 evening pass):** TAB (2604.05164, full entry above) formulates and trains multi-turn budget allocation and transfers it zero-shot to tool-use workflows; T2PO ([arXiv:2605.02178](https://arxiv.org/abs/2605.02178), ICML 2026 spotlight) couples token-level thinking interventions with turn-level resampling in multi-turn agentic RL, but its exploration-control framing routes it to the agentic-rl-methods pass (registered here as a pointer only). Still unstudied: per-turn caps *inside* RL training of 25-turn tool agents under partial-credit rewards. *(Morning pass 2026-12-25: the when-to-think trio — AdaptThink, AutoThink, and 2608.20256, full entries above — supplies the mode-choice machinery at 1.5B single-turn math, and 2612.06002 measures trace reliability, not budgets, in multi-turn agents; the per-turn-cap-inside-RL question stays open and stays ours.)* *(Midday pass 2026-12-25: re-searched per-turn thinking allocation — dated null: still no paper trains when-to-think allocation across a 25-turn tool episode under partial credit. Nearest new evidence: DeepTool (arXiv:2605.29568, full entry above) trains deliberation at each turn of a tool loop under GRPO at 7B, scaling thinking uniformly rather than allocating it; and coverage-vs-targeting credit assignment (arXiv:2609.02417, lora-peft-for-rl.md) warns that any per-turn thinking-credit scheme must beat the uniform-spreading default and clear the matched-concentration shuffled control.)* *(Evening pass 2026-12-25: partially answered — RACE (arXiv:2610.12061, full entry above; v2 2026-12-21) trains the per-turn reason-vs-act decision inside agentic RL via a teacher-free self-likelihood signal, at 9B on success-graded benchmarks including AppWorld. Still open and ours: 25-turn horizons, partial-credit rewards, fully-RL cold start (their pipeline SFT-initializes), 4B scale, and budget-size allocation as opposed to binary reason/act.)* *(Morning pass 2026-12-26: re-searched — still no RL trainer for per-turn budgets in 25-turn tool agents; the two new entries are inference/enforcement-side (forced-extension null 2612.02436, disclosure placebo 2611.21614), so the per-turn-cap-inside-RL gap stays ours.)* *(Midday pass 2026-12-26: re-searched thinking-token and multi-turn budget training — dated null; no RL trainer for per-turn budgets in tool agents surfaced beyond RACE. One in-cluster lead verified and left as a one-liner below: RITE (arXiv:2510.11184), pure-RL interleaved thinking that scales uniformly rather than allocating; the per-turn-cap-inside-RL gap stays ours.)* *(Night pass 2026-12-26: re-searched thinking-token and multi-turn budget training — dated null; no RL trainer for per-turn budgets in tool agents surfaced beyond the registered cluster (RACE, TAB, DeepTool, RITE pointer). The pass's searches were concentrated on the #E084 adapter-averaging axis (four new entries in lora-peft-for-rl.md); the per-turn-cap-inside-RL gap stays ours.)* *(Early-morning pass 2026-12-27: re-searched thinking-token and when-to-think training — dated null; the queries surfaced only RACE (already a full entry above), and no RL trainer for per-turn budgets in 25-turn tool agents under partial credit appeared. The per-turn-cap-inside-RL gap and the RACE residues (fully-RL cold start, 4B scale, partial-credit rewards, budget-size allocation) stay ours.)* *(Midday pass 2026-12-27: re-searched thinking-token and when-to-think training — dated null; no RL trainer for per-turn budgets in 25-turn tool agents under partial credit surfaced. One agent-scale truncation datapoint verified and left as a one-liner below (DeepWork, arXiv:2612.08483 — a frozen-model thinking-cap raise removing 95/100 truncation failures): eval-side, not training.)* *(Evening pass 2026-12-27: re-searched — the gap tightens but stays ours: AdaptR1 (arXiv:2605.31062, full entry above) trains fully-RL per-step thinking-budget allocation in multi-hop retrieval QA, and SkipStop (arXiv:2612.25461, full entry above) learns whether/how-long via frozen-self self-distillation with multi-turn code and tool use in its eval suite — neither trains per-turn budgets inside a 25-turn partial-credit tool agent at 4B/LoRA, and SkipStop's trainer needs the distillation ruling.)* *(Morning pass 2026-12-28: re-searched thinking × RL × multi-turn via the arXiv API — dated null; the newest hit is SkipStop (already a full entry above) and the rest are robotics, voice-agent, tutoring, and advertising applications off this lens. No RL trainer for per-turn budgets in 25-turn tool agents under partial credit surfaced; the per-turn-cap-inside-RL gap and the RACE residues (fully-RL cold start, 4B scale, partial-credit rewards, budget-size allocation) stay ours.)* *(Midday pass 2026-12-28: re-searched thinking × multi-turn × agent × RL via the arXiv API — dated null again; the sweep returns only registered items (T2PO, arXiv:2605.02178, already a pointer here) and off-lens systems papers — a robot-use recipe with zero-CoT deployment (arXiv:2612.22941), a dual-system voice agent delegating to a slow-thinking backend (arXiv:2609.34247), and a game agent whose sparse-thinking tuning is SFT-side (arXiv:2611.18397) — none trains per-turn thinking budgets inside a 25-turn partial-credit tool agent. The gap and the RACE residues stay ours.)* *(Evening pass 2026-12-28: re-searched via the arXiv API (tool agents × GRPO; temporal reasoning × GRPO) — dated null again; the sweeps surface credit-assignment and process-reward papers for user-interaction and multimodal tool agents (FACA arXiv:2608.17499, TACO arXiv:2606.30251 — the agentic-RL note's axis) and nothing on thinking budgets. No RL trainer for per-turn budgets in 25-turn partial-credit tool agents surfaced; the gap and the RACE residues (fully-RL cold start, 4B scale, partial-credit rewards, budget-size allocation) stay ours.)* *(Early-morning pass 2026-12-29: re-searched thinking tokens × RL via the arXiv API — dated null again; the sweep returns only registered items (SkipStop 2612.25461, AdaptR1 2605.31062, the effort-tier study 2611.32131, and the hidden-curricula response-demand study 2612.09666 in curriculum-and-staged-rl.md) plus off-lens applications (compressed-Mentalese reasoning 2511.22891, soft-thinking GRPO 2511.06411, recommendation, speech, tutoring). No RL trainer for per-turn budgets in 25-turn partial-credit tool agents surfaced; the gap and the RACE residues stay ours.)* *(Evening pass 2026-12-29: re-searched thinking tokens × cs.CL via the arXiv API — dated null again on the trainer axis; no RL trainer for per-turn budgets in 25-turn partial-credit tool agents surfaced. The sweep's registerable yield went to the budget cluster's measurement side: Concise-9B (2611.02278, full entry above — the slack arithmetic on our base family), the routed Ling/Ring 2.6 token-efficiency stack (2606.15079, full entry above), and the looped-compute and routing one-liners below. The gap and the RACE residues stay ours.)* *(Early-morning pass 2026-12-30: re-searched thinking tokens × GRPO via the arXiv API — dated null again on the trainer axis; the sweep's six hits are cross-registered or off-lens (the hidden-curricula response-demand study 2612.09666 in curriculum-and-staged-rl.md; a 10B open-weight post-training recipe report with a multi-environment GRPO stage including tool calling, arXiv:2607.20448 — recipes-pass territory, not budget training; MOTIF, arXiv:2507.02851 — RL-trained multi-round "modular thinking" past the context-size limit at Qwen2.5-3B, an axis our per-turn caps inside 25-turn episodes do not present; and soft-thinking / image-generation / recommendation applications). No RL trainer for per-turn budgets in 25-turn partial-credit tool agents surfaced; the gap and the RACE residues stay ours.)* *(Midday pass 2026-12-30: re-searched thinking tokens × RL via the arXiv API (the web-search backend rate-limited) — dated null again on the trainer axis; the sweep's two unregistered hits are routed or judged out in the leftovers below (Robota-PD, arXiv:2612.46308 — per-turn thinking compression in robot-use agent loops via a frozen privileged same-family teacher that influences the student "only through rewards and advantages", OPSD-family channel territory, flagged for the distillation pass; PRFT, arXiv:2611.37223 — prefix-supervised SFT distillation whose prefix/tail split is the Concise-9B slack story in distillation form, judged out), and the rest are registered or off-lens (exploration-steering, IQA-analysis, tutoring, speech, recommendation, image-generation, and zero-RL-recipe applications). No RL trainer for per-turn budgets in 25-turn partial-credit tool agents surfaced; the gap and the RACE residues stay ours.)* *(Evening pass 2026-12-30: re-searched via the arXiv search UI (the API rate-limited) — dated null on the trainer axis again; the midday bucket's unnamed "exploration-steering" hit resolves to Guided-RLVR (arXiv:2610.37041), now one-lined in the leftovers below as the exploration-augmentation family's token-injection member — not a budget trainer — and the rest of the sweep is registered or off-lens. No RL trainer for per-turn budgets in 25-turn partial-credit tool agents surfaced; the gap and the RACE residues stay ours.)* *(Early-morning pass 2026-12-31: re-searched thinking tokens × RL via the arXiv API (the web-search backend rate-limited) — dated null again on the trainer axis; the sweep returns registered items (Robota-PD 2612.46308, SkipStop 2612.25461, the hidden-curricula study 2612.09666, PRFT 2611.37223, the effort-tier study 2611.32131, Guided-RLVR 2610.37041, AdaptR1 2605.31062, the autocurriculum theory paper 2603.18325) and off-lens applications (IQA, tutoring, speech, recommendation, image generation, the already-flagged compressed-Mentalese paper 2511.22891), none a per-turn budget trainer in a multi-turn partial-credit tool agent. The gap and the RACE residues stay ours.)* *(Midday pass 2026-12-31: re-searched thinking tokens × RL via the arXiv API (the web-search backend rate-limited) — dated null again on the trainer axis; the sweep returns registered or cross-registered items (Robota-PD, SkipStop, the hidden-curricula study, PRFT, the effort-tier study, Guided-RLVR, AdaptR1, the autocurriculum theory paper, the already-flagged tutoring recipe) and off-lens applications (IQA chain-analysis, speech synthesis, recommendation, image generation, crystal-structure generation), none a per-turn budget trainer in a multi-turn partial-credit tool agent. The gap and the RACE residues stay ours.)* *(Evening pass 2026-12-31: re-searched via the arXiv search UI (thinking tokens × RL, 24 total, all examined) — dated null again on the trainer axis; the sweep returns registered or cross-registered items (Robota-PD, SkipStop, the hidden-curricula study, PRFT, the effort-tier study, Guided-RLVR, AdaptR1, the autocurriculum theory paper) and off-lens or subsumed applications (an IQA chain-dependence study, arXiv:2610.33203 — single-domain sampling-effects evidence already carried in kind by the amplification line; older members of the registered when-to-think and budget clusters — SABER arXiv:2508.10026, MOTIF arXiv:2507.02851, the learned continue-thinking token arXiv:2506.11274, ORION's preference-optimization compression arXiv:2511.22891, SofT-GRPO arXiv:2511.06411 — plus speech-synthesis, recommendation, image-generation, theorem-proving, and crystal-structure papers), none a per-turn budget trainer in a multi-turn partial-credit tool agent. The gap and the RACE residues stay ours.)* *(Early-morning pass 2027-01-01: re-searched thinking tokens × RL via the arXiv API (25 total, all examined) — dated null again on the trainer axis; every hit is registered, cross-registered, or off-lens (Robota-PD 2612.46308, SkipStop 2612.25461, the hidden-curricula study 2612.09666, PRFT 2611.37223, the effort-tier study 2611.32131, Guided-RLVR 2610.37041, AdaptR1 2605.31062, the already-flagged tutoring recipe 2610.06446, plus speech-synthesis, IQA-chain, and theorem-proving applications), none a per-turn budget trainer in a multi-turn partial-credit tool agent. The gap and the RACE residues stay ours.)* *(Midday pass 2027-01-01: not re-run as a dedicated query — this pass's searches went to the routed initAA lead and the #E095 fresh-adapter form round in [lora-peft-for-rl.md](lora-peft-for-rl.md), which surfaced no thinking-token content; the 2027-01-01 early-morning null stands, and the gap and the RACE residues stay ours.)* *(Evening pass 2027-01-01: re-searched — a web-search round plus the "thinking tokens" × GRPO sweep (6 total, all examined) return only already-dispositioned items (the hidden-curricula response-demand study; the 10B recipe report 2607.20448; MOTIF 2507.02851; SofT-GRPO 2511.06411; plus image-generation and recommendation applications), none a per-turn budget trainer in a multi-turn partial-credit tool agent — the gap and the RACE residues stay ours.)* *(Early-morning pass 2027-01-02: not re-run as a dedicated arXiv sweep — the pass's web round carried the thinking-token axis and returned only registered, cross-registered, or off-lens items, none a per-turn budget trainer in a multi-turn partial-credit tool agent; the 2027-01-01 evening null stands, and the gap and the RACE residues stay ours.)*
- **Evening-pass leftovers (2026-12-24):** Scaling Reasoning Tokens via RL and Parallel Thinking ([arXiv:2604.01302](https://arxiv.org/abs/2604.01302); abstract fetched) reports an approximately log-linear accuracy-vs-reasoning-tokens law across RL checkpoints, with verification-RL warmup raising the intercept and randomized clipping steepening the trend — 36B competitive programming, scale/domain mismatch, so not ingested as a full entry. Surfaced but not fetched: Learning When to Think ([arXiv:2608.20256](https://arxiv.org/abs/2608.20256)), DUET token-budget allocation for RLVR ([arXiv:2605.08441](https://arxiv.org/abs/2605.08441)), Thinking Fast When You Have No Time ([arXiv:2612.29871](https://arxiv.org/abs/2612.29871)). *(Morning pass 2026-12-25: 2608.20256 fetched and promoted to a full entry above; DUET 2605.08441 and 2612.29871 remain unfetched leads.)*
- **Midday-pass leftovers (2026-12-26):** RITE — Reinforcement Learning for Tool-Integrated Interleaved Thinking towards Cross-Domain Generalization ([arXiv:2510.11184](https://arxiv.org/abs/2510.11184); abstract fetched; v2 2026-01-07) — enforces a continuous "Plan-Action-Reflection" cycle grounding reasoning in intermediate tool outputs, trained "solely via reinforcement learning (RL) on mathematical problem-solving tasks" with Dr. GRPO ("token-level loss aggregation with importance sampling to mitigate reward sparsity and high-variance credit assignment"), a dual-component reward, and "dynamic curriculum via online rollout filtering," achieving SOTA cross-domain with high token efficiency. Left out as a full entry: it scales interleaved thinking uniformly like DeepTool (2605.29568) rather than allocating budgets across turns, so the per-turn-cap open above is untouched; the token-aggregation credit piece routes to the agentic-rl-methods pass and the rollout-filtering curriculum to the curriculum pass; model sizes unstated in the abstract (flagged); math-TIR domain.

- **Midday-pass leftovers (2026-12-27):** DeepWork
  ([arXiv:2612.08483](https://arxiv.org/abs/2612.08483); abstract fetched) — a
  live-browser enterprise benchmark and forkable RL gym whose trajectory audit
  carries the sharpest agent-scale instance of the truncation curve: "raising
  frozen Qwen 3.8 27B's thinking cap (1,536 to 3,072 tokens) removes 95/100
  truncation failures and lifts Pass@1 from 25.0% to 65.2% (15/23, p=0.0019)".
  Left as a one-liner: company benchmark paper, 27B (outside our band), single
  audited readout, and the primary content belongs to the benchmark-landscape
  pass; for this note it instantiates the truncation-curve rule (2612.02436) —
  the cap, not extension or disclosure, carries the effect — at agent scale,
  and its RL recipe ("strictly on-policy updates inside a <3% rank-8 LoRA
  trust region" on Qwen3.5-9B, with Triton GDN kernels) is a configurations
  datapoint, not budget training.

- **Evening-pass leftovers (2026-12-27):** surfaced by the thinking-token
  sweep, verified against abstracts, and left out as off-lens or subsumed:
  AdaThinking-E ([arXiv:2608.26141](https://arxiv.org/abs/2608.26141)) —
  one-token entropy-regulated adaptive thinking (an entropy-governed reward for
  the think/no-think decision; multimodal document domain, single-turn — the
  mechanism class the when-to-think trio already covers); ACTS
  ([arXiv:2606.03965](https://arxiv.org/abs/2606.03965), EMNLP 2026 Findings)
  — a controller agent steers a frozen reasoner with budget-conditioned reward
  shaping (harness-side steering beside TAB; not weight training). The
  remaining sweep hits were multimodal latent-reasoning or application papers
  (e.g. VLoop [arXiv:2611.40542](https://arxiv.org/abs/2611.40542); the
  tutoring recipe [arXiv:2610.06446](https://arxiv.org/abs/2610.06446)), none
  on multi-turn tool-agent budgets.

- **Midday-pass leftovers (2026-12-29):** surfaced by the thinking-token ×
  agent sweep (arXiv API; the web-search backend rate-limited again) and
  verified against abstracts. Think More or Read More?
  ([arXiv:2610.23246](https://arxiv.org/abs/2610.23246)) — a token-budget
  theory for shared-window reasoning systems (debate, self-refinement):
  accuracy modeled as "a function of the reasoning budget remaining after
  reading," communication paying "only when the gain in the accuracy ceiling
  exceeds the reasoning room spent on reading," and self-consistency matching
  or beating deployed debate at 93% of 980 matched window-and-group-size
  settings — "how much room a model has left to think matters more than what
  it reads." Left as a one-liner: the shared single-window regime is not
  ours (our cap is per-turn generation; tool outputs enter context without
  consuming it), so the transferable piece is the ceiling-gain-vs-reading-room
  rule for any rules-in-context lever — the caution the harness note already
  carries ("richer context by itself increases hallucination") in priced
  form. Adversarial Speculative Reasoning
  ([arXiv:2611.05345](https://arxiv.org/abs/2611.05345)) — judged out:
  serving-side draft-model machinery (train the draft to be rejected at
  critical reasoning points so the target model samples them under
  least-noisy conditions); its finding that speculative-verification
  numerical noise "can change the output distribution of the model after 30
  steps" is an eval-infrastructure confound instance for the benchmarks
  note, not budget training. Already registered and not re-added: SkipStop
  (2612.25461, v2) and the effort-tier study (2611.32131, v4).

- **Evening-pass leftovers (2026-12-29):** Post-Training Loops Do Work in
  Hybrid LLMs ([arXiv:2612.36244](https://arxiv.org/abs/2612.36244); abstract
  fetched; near-duplicate [arXiv:2612.35102](https://arxiv.org/abs/2612.35102)
  posted a day earlier with the same authors and abstract) — the budget
  cluster's first looped-compute member: post-training a model to run its
  middle layers twice ("we train the shared middle layers, freeze the
  surrounding layers, and use a small gate") "beats matched single-pass models
  by 4.8 percentage points on 9B and 4.7 on 27B" at exactly 1,024 thinking
  tokens, and at a 65K budget cuts mean thinking tokens ~50% at higher
  accuracy; "keeping separate recurrent states but sharing one attention cache
  preserves 91% of the second-pass gain" — a GDN-cluster datum (the second
  pass needs a fresh recurrent state; sharing one degrades, consistent with
  the read-interference channel in
  [lora-peft-for-rl.md](lora-peft-for-rl.md)). Left as a one-liner: bases
  unnamed in the abstract (flagged), no RL, no LoRA, math/science/code
  domains, the loop changes the locked serving contract, and the duplicate
  submission is a hygiene flag. DART
  ([arXiv:2606.23181](https://arxiv.org/abs/2606.23181); abstract fetched) —
  training-free query-level think/no-think routing by two-draft agreement
  with entropy-predicted budgets ("reduces thinking-token use by 32-73%") —
  judged out as subsumed: PAP-ACE already carries the agreement-signal form
  intra-round on our model family, and the when-to-think trio the trained
  mode-choice form. SAMPO
  ([arXiv:2612.34791](https://arxiv.org/abs/2612.34791)) — judged out:
  masked preference optimization (constraint-banned family), UIE domain, and
  its 26% thinking-token cut is subsumed by the registered compression
  cluster.

- **Midday-pass leftovers (2026-12-30):** surfaced by the thinking tokens ×
  RL sweep (arXiv API) and verified against abstracts. Robota-PD
  ([arXiv:2612.46308](https://arxiv.org/abs/2612.46308)) — privileged
  distillation "within pure RL" for robot-use VLM agents: "a student and a
  frozen teacher from the same VLM family start from the same state. The
  teacher holds a privilege, either higher reasoning effort or simulator
  ground truth, and influences the student only through rewards and
  advantages"; Robota-PD-Fast cuts thinking tokens per turn 2.5-2.7x while
  raising low-effort success "from 13.3% to 46.3% on LIBERO and from 17.7%
  to 29.3% on zero-shot RoboDojo". Judged out for this note's budget
  cluster and flagged for the distillation pass: the load-bearing mechanism
  is the privileged-advantage channel (OPHD's verifier-shaped-mode family,
  which needs the standing ruling), not budget-allocation training; robotics
  VLM domain, model sizes unstated in the abstract (flagged); the per-turn
  compression in an agent loop is the adjacent half that keeps the budget
  axis watching that pass. PRFT
  ([arXiv:2611.37223](https://arxiv.org/abs/2611.37223)) — prefix rejection
  fine-tuning for multimodal reasoning distillation: teacher trajectories
  decouple "visual deduction from text termination" ("the teacher resolves
  key visual cues early in the reasoning prefix" while "fine-grained visual
  ambiguities trigger repetitive self-checking in the tail until hitting the
  token limit"), so PRFT rescues unfinished teacher prefixes and supervises
  "only the informative reasoning prefix" (Qwen3.5-4B +6.7% over RFT at
  1.97-2.25x fewer thinking tokens). Judged out: SFT-distillation family
  (constraint-banned pipeline; distillation-pass territory), multimodal VQA,
  and the prefix-vs-tail credit split is already carried by the slack
  arithmetic (Concise-9B above) and the shortest-correct-response criterion
  (Ling and Ring 2.6 above).

- **Evening-pass leftovers (2026-12-30):** Guided-RLVR
  ([arXiv:2610.37041](https://arxiv.org/abs/2610.37041); abstract fetched) —
  named here after the midday pass bucketed its sweep hit as off-lens
  "exploration-steering": against the finding that "RLVR rollouts often
  collapse onto a narrow set of reasoning trajectories, limiting the explored
  reasoning space," it "augments RLVR with a lightweight controller" that
  "strategically injects semantically meaningful steering tokens into the
  sampling distribution," and "Guided-RLVR consistently outperforms existing
  RLVR methods while producing more diverse reasoning trajectories" on
  mathematical reasoning and code generation. Left as a one-liner: it is the
  exploration-augmentation family's token-injection form — beside S2L-PO's
  explorer rollouts and PSN-RLVR's parameter-space noise (both one-lined in
  [small-model-capacity.md](small-model-capacity.md), both ruling-flagged)
  — and it joins the entropy/breadth intervention decision set with the same
  ruling flag (rollouts under an injected-token sampling distribution are
  not the policy's unmodified own sampling) and the same gate: the local
  validity-aware diagnosis already routed entropy management off the watch
  list, so this names the family's third form rather than reopening the
  decision. Math/code domains, model sizes unstated in the abstract
  (flagged), no multi-turn or partial-credit arm.
