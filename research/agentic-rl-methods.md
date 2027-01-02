---
topic: Agentic RL methods: algorithms, credit assignment, multi-turn GRPO/PPO for tool-use agents
last_ingested: 2027-01-02
seed: private loop literature note
---

# Agentic RL methods: algorithms, credit assignment, multi-turn GRPO/PPO for tool-use agents

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO (prime-rl) on teacher-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion benchmark
(per-task named tools, 25 turns, greedy single trajectory). Fully-RL constraint: no SFT, no
distillation, no preference tuning — stronger models only author/validate/filter tasks. Current best
49.06% pass (two-run nine-block; +9.94 gap to the 59.0% bar) vs the GLM-5.3 reference at 59.0% single-run / 56.9% nine-block.
Pain points every paper is judged against: 42/100 never-pass "carrier" tasks (the deciding rule
lives in a message the request only alludes to), restraint-vs-completion credit coupling,
epoch-timestamp decoding, deterministic single-check failures that leave zero GRPO group variance,
search-breadth collapse (channels tried 3.19 → 1.56), entropy decay (0.46 → 0.31), and eval noise
(±5–10 pts on single n=100 runs; paired nine-blocks for decisions). (Full lens: `research/README.md`.)

Provenance: items marked **(seed)** were carried from the project's literature pass of 2026-12-23,
whose numbers were quoted from the papers' arXiv abstracts / project pages; ARPO, GiGPO, DAPO and
Dr. GRPO were re-verified against their arXiv abstracts in this pass. Items marked **(new)** were
searched, fetched and quoted from arXiv abstract pages on 2026-12-24. Anything not verifiable is
flagged inline. A second pass the same day (2026-12-24 evening) added the entries marked
**(new, evening)** — same verification standard, abstract pages fetched directly; the three
loop-questions routed to this topic pair were its search priorities. A third pass
(2026-12-25 overnight) added the entries marked **(new, overnight)** — same standard; its
priorities were the two evening partials (conditional turn shaping, dynamic sampling vs
post-hoc filtering) and the breadth-tied-process-reward gap jointly owned with the
curriculum note. A fourth pass (2026-12-25 midday) added the entries marked
**(new, midday)** — same standard, abstract pages fetched directly; its priorities were the
overnight pass's three dated opens (retention-coupled breadth measurement, UGCS-style
checkpoint selection under partial credit, filter-metric semantics) plus fresh
credit-assignment and verifier-error postings. A fifth pass (2026-12-25 evening) added
the entries marked **(new, evening)** — same standard; its priority was the routed loop question
on SCPO/DARS-style step credit (answered in reward-design.md), and its entries are the
credit-assignment cluster that question surfaced: hindsight credit (HCAPO — the survey lead,
now fetched), context-consistent step grouping (HGPO), early-turn credit repair (FOLIA,
FocalRL), counterfactual credit-assignment validation (CreditBench), and the learned-estimator
redistribution baseline (SPA-RL). A sixth pass (2026-12-26 overnight) added the entry marked
**(new, 2026-12-26)** — same standard; its priority was the routed clipping/entropy lead
(arXiv:2512.16912, registered in reward-design.md, which owns the spurious-reward cluster)
plus a fresh credit-assignment sweep that surfaced GCA. A seventh pass (2026-12-26 midday)
read the GCA full text (closing its queue item — mechanics folded into its entry) and added
the two entries marked **(new, midday)**, same standard; its searches were the GCA queue, the
step-credit composition residual, and fresh credit-assignment postings (ARG, iStar; DRACO
cross-registered to reward-design.md, which owns the rubric cluster it extends).
An eighth pass (2026-12-26 evening) handled the routed ToolVerse credit-algorithm lead (its
environment half is registered in synthetic-data-and-environments.md) and added the four
entries marked **(new, evening 2026-12-26)** — ToolVerse's HTML was read for the algorithm
equations, the rest are abstract-verified; its searches prioritized the #E087 offline gate
(step-credit readouts, advantage diagnostics) and the #E084 adapter-averaging pilot (two
compact registry entries).
A ninth pass (2026-12-27 overnight) handled the routed async-RL systems lead (arXiv:2612.39594,
fetched and verified at abstract level, with the agentic arm, queueing relation, and collapse
diagnostics read from the full text) and added the three entries marked **(new, overnight
2026-12-27)**: the async throughput/staleness mechanics, EG-GRPO (annotation-derived step
credit), and CrEST (routed here from tool-use-training.md's compact registry, which flagged
its privileged self-teacher for a constraint ruling). Its searches prioritized exp090's
training-time readouts; the reward-side find (a Qwen3-4B monitor-intervention study) is
registered in reward-design.md, and a BetaPRM pointer for the replay-bank sizing question is
recorded in the gaps below.
A tenth pass (2026-12-27 morning) evaluated the routed async-RL lead Hydra
(arXiv:2612.35149 — fetched and verified at abstract level; its methods half is registered
compact below, its GLM-lineage datapoint routed to glm-qwen-recipes.md) and added the entry
marked **(new, morning 2026-12-27)**: NPO, the optimizer-side companion to the async
collapse diagnostics. Its searches prioritized the step-credit × retention isolation that
exp090 tests and closed with a dated null (gaps below).
An eleventh pass (2026-12-27 evening) closed the ARG tagger queue item (full text read;
the tagger mechanics, the LoRA-r16 RL arms, and the KL boundary condition are folded into
the ARG entry) and added the entry marked **(new, evening 2026-12-27)**: STAMP, a second
published first-hit-marking step-credit instance whose redistribution preserves
within-group ranking. Its searches re-ran the step-credit × data-mix interaction that
exp090's live state motivates — a dated null again, recorded in the gaps below.
A twelfth pass (2026-12-28 overnight) searched the PG-replay mechanics the live
replay arm (exp091) motivates plus fresh GRPO and verifiable-reward postings, and added
the three entries marked **(new, overnight 2026-12-28)**: POPO (replay-based
zero-variance repair), SPLICE (all-fail-group local targets), and CIPS (the
prefix-baseline dense-credit pole), plus three compacts (ReFlow, EPIC, HiVa-GRPO) in the
registry below. The RLVR small-tool-agent diagnostic the sweep also surfaced
(arXiv:2612.11854) is already registered in small-model-capacity.md and is not re-added.
The finds' exp091/exp090 relevance and the dated gap updates are in the gaps below.
A thirteenth pass (2026-12-28 midday) re-searched the averaging axis the supported
blend-B two-run motivates (direct "checkpoint averaging"+GRPO and "checkpoint
merging"+RL queries both return zero arXiv hits) plus fresh GRPO postings, via the
arXiv API after the web-search backend rate-limited again, and added the two entries
marked **(new, midday 2026-12-28)**: GGPO (the ratio-free off-policy objective for the
replay/staleness cluster the live arms price) and SC-GRPO (self-conditioned token
credit), plus two compacts (DelTA, the EMA-spike fragment) in the registry below. The
sweep's other on-lens hits are all already registered; the dated gap updates are in
the gaps below.
A fourteenth pass (2026-12-28 evening) ran three honest arXiv-API searches (the
web-search backend rate-limited again) — fresh GRPO postings, the multi-turn
credit-assignment sweep, and reward-hacking — and handled the routed leads the day's
tools passes left for this note. It added the five entries marked **(new, evening
2026-12-28)**: GEMTA, Proximal Actor-Critic, and ECHO (all routed here from
tool-use-training.md), PEARL and OMA (fresh-sweep finds), plus four compacts
(REINFORCE-K, ST-DAG, PaRe — routed; KuaFu-Credit — routed from the curriculum note)
in the registry below. The CRR full text was read, closing the decision-point
selection rule queue item (folded into its entry). The finds' relevance and the dated
gap updates are in the gaps below.
A fifteenth pass (2026-12-29 overnight) delivered the routed leads the 2026-12-28
night tools pass left here — SLCA-GRPO (arXiv:2609.29050) and IAPO
(arXiv:2608.24588), both fetched and verified at abstract level — and evaluated the
candidate pair a prior attempt at this pass surfaced: TRACE self-guidance
(arXiv:2612.14890, fetched and verified; its acronym collides with three registered
TRACEs, flagged in the entry) and AF-OPD (arXiv:2612.33416, fetched and verified —
registered in reward-design.md, which owns the abstention/restraint axis, alongside
the routed counterfactual-database verifier-hardening find, arXiv:2611.34363). Three
honest arXiv-API searches after the web-search backend rate-limited again (fresh
GRPO postings, credit assignment × tool agents, reward hacking × verifiable rewards)
added RICA (the sweeps' one new full entry) plus two compacts (KPop, DiPO) in the
registry below. The step-credit × data-mix and averaging-axis re-searches are dated
nulls; the updates are in the gaps below.

A midday pass (2026-12-29) delivered the two routed leads — GoodRUA
(arXiv:2612.44628, routed by the overnight distillation pass) and AutoForge/ERPO
(arXiv:2512.22857, routed by the morning synthetic-data pass, which carried the
environment half) — both fetched and verified, GoodRUA's full text read for the
allocator mechanics; both register as compacts below (GoodRUA's layout-bucketed
quota sampler is on-lens for #E090; AutoForge's pooled-std normalization is mostly
inert for our un-normalized stack, and the routing closes). Three honest arXiv-API
searches after the web-search backend rate-limited again (fresh GRPO postings,
credit assignment × tool agents, the step-credit × data-mix re-run) added the two
full entries marked (new, midday 2026-12-29): the credit-resolution fidelity
theory and ProCAP's compliance-capped turn credit. The step-credit × data-mix
re-search is a dated null again; the updates are in the gaps below.

An evening pass (2026-12-29) ran three honest arXiv-API searches after the
web-search backend rate-limited again (fresh GRPO postings, credit assignment ×
tool agents, verifiable rewards × reward hacking/shaping). The sweeps' one new
full entry is FinBACE (arXiv:2612.32824) — a finance-domain ask-or-stop
branch-credit estimator that is the zero-variance cluster's sixth de-zeroing
operation and the restraint axis' first estimator-side stopping datapoint. The
one audit-relevant find (arXiv:2611.13218, cross-prompt sharing of verifier
leaks) is recorded in reward-design.md's audit gap, which owns the
assertion-audit cluster. The step-credit × data-mix re-search is a dated null
again; the updates are in the gaps below.

An overnight pass (2026-12-30) delivered the two routed credit-assignment
leads — both fetched and verified. LPO, the Ling/Ring 2.6 lineage's
credit-assignment method routed by the glm-qwen-recipes entry, resolves to the
Linguistic-unit Policy Optimization section of the Ling-2.0 technical report
(arXiv:2510.22115 — the arXiv sweep for the name returns only the family
reports, no standalone methods paper); the objective and design choices were
read from the report's HTML full text. MCPO (arXiv:2611.14015, routed from the
lora note's 2026-12-29 leftovers) is abstract-verified. The fresh-GRPO listing
sweep (the pass's one completed search; the credit-assignment × tool query and
the step-credit × data-mix re-run were blocked — both the web-search backend
and arXiv's search endpoints rate-limited across repeated spaced retries, with
abstract and listing pages unaffected) surfaced one on-lens entry, PREVENT
(arXiv:2612.45922), registered below. The routed saturation-monitoring
focus-reward lead resolves to Focal Reward (arXiv:2605.26579 — the primary
source the 2.6 report cites for the mechanism), registered in
reward-design.md, which owns the rubric axis. The dated gap updates are below.

A midday pass (2026-12-30) delivered the routed credit half first — ReflectPO
(arXiv:2610.30933, routed by the morning tools pass, whose recovery-hint
compact stays in tool-use-training.md), fetched and verified at abstract
level and entered below — then ran three honest arXiv-API searches after the
web-search backend rate-limited again (fresh GRPO postings, credit assignment
× tool agents, verifiable rewards × reward hacking/shaping). The sweeps added
two further entries: GAPO (arXiv:2609.00444, the advantage-keyed clipping
threshold) and Cliff (arXiv:2609.02817, the first-fault sign-split pole that
answers the DARS first-error-prefix collapse documented in
reward-design.md's loop answer). The step-credit × data-mix re-search is a
dated null again; the updates are in the gaps below.

An evening pass (2026-12-30) delivered the routed rollout-allocation lead —
Measure First, Then Allocate (arXiv:2610.28785, routed by the afternoon tools
pass, which had left it unregistered with a routing reason pointing at this
note's resampling/snapshot cluster) — fetched and verified at abstract level
and entered below as BRACE, the zero-variance cluster's bank-calibrated
selection member. Four honest arXiv-API searches after the web-search backend
rate-limited again (fresh GRPO postings, credit assignment × tool agents,
verifiable rewards × reward hacking/shaping, and the step-credit × data-mix
re-run) returned only registered, already-ruled, or off-lens material; the
sweep judgments and the dated null are in the gaps below.

An overnight pass (2026-12-31) ran the standing sweeps via the arXiv listing
API (the web-search backend rate-limited again): fresh GRPO postings (30
newest examined), the step-credit × data-mix re-run, and the averaging-axis
re-run ("checkpoint averaging"/"checkpoint merging" paired with
GRPO/RLVR/verifiable reward). The two re-runs are dated nulls again; the
sweep's on-lens reward-side finds register in reward-design.md, which owns
their clusters — ResRL (arXiv:2605.00380, the routed diversity-preserving
lead) and Shield-in-the-Loop (arXiv:2612.48328) — and the sweep's
estimator-side judgments (Multi-Turn FlowBalance/FlowRL, Coverage Is Not
Credit, BeyondHit, PAGE) are recorded in the gaps below. No new entry clears
the bar here and the note holds at 99.

A midday pass (2026-12-31) delivered the de-zeroing cluster the 08:30
curriculum pass routed here from its search-hygiene block — all six leads
fetched and verified: RL-ZVP (arXiv:2509.21880) and the steering-vector
advantage repair (arXiv:2610.40998) register as full entries below, and
MDP-GRPO (arXiv:2606.06058), Prompt Replay (arXiv:2603.21177), EP-GRPO
(arXiv:2605.04960), and CAST (arXiv:2606.00172) register as compacts. Six
honest arXiv-API searches after the web-search backend rate-limited again
(fresh GRPO postings, credit assignment × tool agents, zero-variance ×
GRPO, reward hacking × verifiable rewards, plus the step-credit × data-mix
and averaging-axis re-runs) added five further compacts: Selective Rollout
(arXiv:2605.05802), ARCUS (arXiv:2609.38018), query recycling
(arXiv:2606.10709), HiDiffTIR (arXiv:2608.21863), and Dr.Credit
(arXiv:2609.34296). The two re-runs are dated nulls again; the sweep
judgments and the dated gap updates are in the gaps below.

An evening pass (2026-12-31) re-ran the standing sweeps via the arXiv API
(the web-search backend rate-limited again): fresh GRPO postings (30 newest
examined), credit assignment × tool agents, verifiable rewards × reward
hacking/shaping, and a turn-level/step-level credit sweep. The first three
returned only registered, already-ruled, or off-lens material — the
fresh-GRPO list is unchanged from the midday pass down to its newest
matching entry, and the other two surface mobility/medical/DDoS/video-domain
applications of registered mechanics. The turn-level sweep surfaced two new
on-lens entries, both fetched and verified at abstract level: CA-VAL
(arXiv:2612.23691, the self-derived credit-signal audit — the validation
cluster's fourth member) and CRISP (arXiv:2612.03272, cross-group credit
from past decisions). The step-credit × data-mix and averaging-axis re-runs
are dated nulls again; the sweep judgments and the dated gap updates are in
the gaps below. The note rises to 103.

An overnight pass (2027-01-01) delivered the routed Hedge-Bench credit half
first — fetched and verified at abstract level, registered compact below (the
benchmark half stays judged out in benchmarks-and-eval-methodology.md, which
routed it here) — then ran the standing sweeps: fresh GRPO postings (30
newest examined, the Dec-29-31 stratum), the step-credit × data-mix and
averaging-axis re-runs, and verifiable rewards × hacking, via the arXiv
listing API (the web-search backend answered the first query round). The
fresh stratum surfaced four further finds, all fetched and verified at
abstract level: EarliestBlame (restraint-side credit localization), the
shared-prefix group-credit law, Premise-Lift (sign-symmetric perturbation
credit), and BB-GRPO — the last registers as a full entry in
reward-design.md, which owns the length-shaping family and gains its first
exact-configuration datapoint. The four agentic-side finds are compacts
below; the note holds at 103 full entries. The two re-runs are dated nulls
again; the sweep judgments and the dated gap updates are below.

A midday pass (2027-01-01) evaluated the routed searched-intrinsic-rewards
lead first — arXiv:2611.04838, flagged by the 07:00 prompt-optimization pass
as unregistered reward-design territory, fetched and verified at abstract
level, and judged out (single-author MiniGrid PPO intrinsic-drive search; the
routing reasons are recorded in reward-design.md's gaps, which owns the
reward-search/tamper cluster). The standing sweeps then ran with the
web-search backend answering again (the arXiv listing API carried the
stratum check): fresh GRPO postings, credit assignment × tool agents,
verifiable rewards × reward hacking, plus the step-credit × data-mix and
averaging-axis re-runs. The listing sweep's newest matching posting is
unchanged from the overnight stratum (Premise-Lift, arXiv:2612.51113), but
the search-shape sweeps exposed a recency-window failure of the same class
that hid RFDPO and RLPE: two older on-lens turn-level entries that no prior
newest-30 window ever surfaced, both fetched and verified — MURPHY
(arXiv:2511.07833; feedback-conditioned rollout trees with retrospective
credit propagation, full entry below) and IGPO (arXiv:2510.14967, ICLR 2026;
information-gain turn rewards from the policy's own belief updates, compact
below). The reward-hacking sweep's one unregistered on-lens find registers
in reward-design.md (Hack-Verifiable Environments, arXiv:2605.20744, which
owns the hack-audit cluster). The two re-runs are dated nulls again; the
sweep judgments and the dated gap updates are below. The note rises to 104.

An evening pass (2027-01-01) ran the standing sweeps with the web-search
backend answering and the arXiv listing API carrying the stratum check:
fresh GRPO postings (the newest matching posting is unchanged from the
overnight stratum — Premise-Lift, arXiv:2612.51113), the step-credit ×
data-mix and averaging-axis re-runs (both dated nulls again), and a
credit-assignment × tool × multi-turn sweep whose August-October stratum
exposed the same recency-window failure that hid MURPHY and IGPO — four
unregistered on-lens candidates, all fetched and verified at abstract
level. Two clear the bar as full entries below — RTPO (arXiv:2608.18682,
the reverse-turn update order for the stability/async-drift triad) and
CBPO (arXiv:2608.24300, the exact-prefix branch group that operationalizes
the shared-prefix credit law) — and one registers as a compact (Who
Selects?, arXiv:2612.20458, the feature-exposure steering audit for
within-group rollout selection, from the web-search round). Judged out
with reasons in the gaps below: TreeHCA (arXiv:2610.12828 — a
registered-pole combination whose reference-answer-likelihood keying our
assertion-checked tasks cannot run) and Fair-MPO (arXiv:2609.33323 — a
preference-optimization core, constraint-banned); CoworkEnv
(arXiv:2610.24960) routes to the synthetic-data pass and Learned Rotations
(arXiv:2612.25732) re-surfaces as already judged out in
lora-peft-for-rl.md. The note rises to 106.

An overnight pass (2027-01-02) delivered the two routed leads first — both
fetched and verified at abstract level, both compacts below. RePro
(arXiv:2606.14302, routed by the 00:30 curriculum pass as step-credit/
self-refinement territory) registers the menu's self-assessed progress
pole, its WebShop pilot negative load-bearing (direct progress prompting
reduces task success) and its external-demonstration warmup
constraint-banned as published. VTCA — located by the suggested arXiv
phrase search ("VTCA" resolves to WorkRover's Verifier-to-Turn Credit
Assignment, arXiv:2610.18067, routed by the 01:00 synthetic-data pass
with its environment halves already passed over there) — is the
bounded-correction family's deterministic-verifier member:
trajectory-level GRPO advantages augmented with a bounded share of
positive-progress credit from deterministic workspace-progress checks,
attributed to prerequisite turns by recorded tool-output and artifact
dependencies (Qwen3.5-35B-A3B; no LoRA, no pc). The standing sweeps then
ran via the arXiv API: the fresh-GRPO listing (30 newest examined; the
newest matching posting is unchanged from the 2027-01-01 stratum —
Premise-Lift, arXiv:2612.51113), the step-credit × data-mix and
averaging-axis re-runs (both dated nulls again), and a
credit-assignment × tool × multi-turn sweep whose window reached an
April posting no prior newest-30 listing surfaced — the recency-window
failure that hid MURPHY and IGPO, with SPO (arXiv:2604.13579,
similarity-weighted per-intermediate-state baselines for multi-turn GRPO
at Qwen3-4B) registering as the third compact. Judged out with reasons
in the gaps below: SCOUT (arXiv:2608.07959), SERL-SQL
(arXiv:2608.00485), and PACT (arXiv:2606.16215). The note holds at 106
full entries; the sweep judgments and the dated gap updates are below.

## Papers

**Credit assignment and multi-turn GRPO/PPO variants** — the core section for us.

### GRPO — Group Relative Policy Optimization, from DeepSeekMath (arXiv:2402.03300, 2024) (seed)

- **Takeaway:** Critic-free PPO variant: advantages computed from group-normalized rewards over a
  set of rollouts of the same prompt; became the default online-RL algorithm for verifiable-reward
  training, and the baseline that every method below modifies.
- **Applies to us?** This is the algorithm we run, at trajectory level. Its known failure modes —
  std-division and length-normalization bias (Dr. GRPO), zero-variance groups (DAPO), and coarse
  episode-level credit (everything else in this group) — are a map of our pain points.

### GiGPO — Group-in-Group Policy Optimization (arXiv:2505.10978, 2025) (seed)

- **Takeaway:** Two-level relative advantage, critic-free: macro episode-level groups as in GRPO,
  plus micro step-level groups formed retroactively from "anchor states" — environment states that
  repeat across a group's trajectories; actions from the same state get a step-level baseline. Same
  rollouts, same GPU memory, little extra time. Gains of >12% over GRPO on ALFWorld and >9% on
  WebShop; QA 42.1% (Qwen2.5-3B) / 47.2% (7B). Abstract re-verified this pass.
- **Applies to us?** Strongly — the structural fix for our coupled-credit problem. Our deterministic
  per-task environment makes anchor states abundant (same sheet read, same inbox state); with
  partial-credit rewards even all-fail groups keep micro-level signal, de-zeroing never-pass tasks
  and letting a correctly-withheld write earn positive advantage inside a failed episode. Cost is
  rollout-collector surgery (observation hashing), not new models or rollouts.

### ARPO — Agentic Reinforced Policy Optimization (arXiv:2507.19849, 2025) (seed)

- **Takeaway:** Empirical foundation: token entropy spikes right after each tool result — the
  post-observation tokens carry the real decision uncertainty. ARPO splits rollout budget adaptively
  between full trajectories and branching from high-entropy post-tool turns, with step-granular
  advantage attribution. Beats trajectory-level RL across 13 benchmarks using ~half the tool-call
  budget; the project page reports Qwen3-14B at 61.2% GAIA Pass@5 / 24.0% HLE, with released
  checkpoints down to Qwen2.5-3B. Abstract re-verified this pass.
- **Applies to us?** Strongly — the closest published match to our breadth collapse. Converts part
  of the group budget into correlated exploration at exactly the "which channel to enumerate next"
  turns, and concentrates samples on unresolved trajectories (a never-pass-task mitigation). A verl
  reference implementation exists; branching interacts with off-policy staleness — tighten caps.

### AEPO — Agentic Entropy-Balanced Policy Optimization (arXiv:2510.14545, 2025) (seed)

- **Takeaway:** ARPO's successor; warns that over-reliance on entropy signals can itself destabilize
  training. Adds entropy-balanced rollout (pre-monitoring plus a branch penalty on consecutive
  high-entropy steps) and an entropy-balanced update (stop-gradient in the high-entropy clipping
  term, entropy-aware advantage estimation). Beats 7 mainstream RL algorithms across 14 datasets;
  from only 1K RL samples, Qwen3-14B reaches GAIA 47.6 / HLE 11.2 / WebWalker 43.0 (Pass@1) and
  65.0 / 26.0 / 70.0 (Pass@5), with rollout diversity maintained under stable entropy.
- **Applies to us?** Yes — "rollout diversity maintained with stable entropy" is our search-breadth
  objective stated verbatim. The update-side pieces are small advantage/loss reweighting changes;
  try them before any rollout-side machinery.

### Reinforcing Multi-Turn Reasoning in LLM Agents via Fine-Grained Reward Structure and Credit Assignment (arXiv:2505.11821, 2025) (new)

- **Takeaway:** Formalizes multi-turn agent RL as turn-level MDPs with three reward granularities —
  terminal, delayed, per-turn — and derives GRPO and PPO variants tailored to each. On multi-turn
  search and game agents, dense per-turn rewards consistently beat sparse terminal/delayed
  structures; PPO with dense per-turn rewards was most stable and best on search QA.
- **Applies to us?** Applies — the formal skeleton for making our GRPO turn-aware; our
  per-assertion checks are a natural per-turn signal. But read together with arXiv:2604.02869 below:
  naive dense rewards can backfire badly; alignment of reward to advantage direction is the
  load-bearing detail.

### Turn-PPO — Turn-Level Advantage Estimation with PPO for Improved Multi-Turn RL in Agentic LLMs (arXiv:2512.17008, 2025; EACL 2026) (new, evening)

- **Takeaway:** Directly applying GRPO to multi-turn tasks "exposes notable limitations,
  particularly in scenarios requiring long-horizon reasoning"; the authors find PPO "more robust
  than GRPO" in this regime, and introduce turn-PPO, "a variant that operates on a turn-level MDP
  formulation, as opposed to the commonly used token-level MDP." On WebShop and Sokoban, turn-PPO
  wins "both with and without long reasoning components."
- **Applies to us?** Applies — the same turn-level-MDP formalization as arXiv:2505.11821 but with
  PPO as the optimizer and a direct GRPO-is-fragile-in-multi-turn claim. We stay on GRPO for
  trainer-continuity; turn-PPO is the named fallback if turn-level credit rework stalls, and its
  with/without-reasoning comparison protocol is the template for any probe run. Abstract carries no
  headline numbers.

### VETTA — Coordinating Turn- and Token-Level Credit Assignment for Multi-Turn LLM Agents (arXiv:2610.08402, 2026) (new, midday)

- **Takeaway:** Two coupled credit questions — "which responses helped achieve the outcome, and
  which generation decisions mattered within each response" — handled jointly: separate turn- and
  token-level value heads on a shared lightweight critic, advantages computed along both temporal
  sequences, "each turn advantage [combined] with a within-response-centered token residual for PPO
  updates." The critic "retains only early Transformer blocks from the pretrained checkpoint used to
  initialize the actor." Qwen2.5-7B-Instruct reaches 95.5% ALFWorld / 76.0% WebShop / 52.2%
  ScienceWorld; Qwen2.5-VL-3B-Instruct 84.9%/80.7% on Sokoban under sparse/dense rewards.
- **Applies to us?** Partially — the most complete published split of our credit problem (turn
  advantages plus within-response token residuals) and the shallow-critic trick answers the usual
  cost objection to PPO-with-critic. But it is PPO-based with a learned value function (a new
  trained component — ruling needed on whether a critic on the policy's own rollouts stays inside
  fully-RL), and the benchmarks are binary-success ALFWorld/WebShop-class, not partial credit.
  Candidate alongside Turn-PPO if the GRPO-side turn-level rework stalls.

### GTPO — Group Turn Policy Optimization for Multi-Turn Tool-Integrated Reasoning (arXiv:2511.14846, 2025) (new, midday)

- **Takeaway:** GRPO's "coarse-grained, trajectory-level rewards... provide insufficient learning
  signals for complex multi-turn interactions, leading to training stagnation" on tool-integrated
  reasoning; GTPO introduces (1) turn-level reward assignment, (2) return-based advantage estimation
  ("normalized discounted returns are calculated as advantages"), and (3) "self-supervised reward
  shaping that exploits self-supervision signals from generated code to densify sparse binary
  outcome-based rewards." Outperforms GRPO by 3.0% on math benchmarks and 3.9% on
  commonsense/program-synthesis tasks at "negligible overhead."
- **Applies to us?** Partially — turn-level assignment and return-based advantages are config-level
  changes to our stack; the code-execution self-supervision fragment maps to our tool returns (they
  carry the same self-supervision signal). But reward shaping is triple-refuted locally and the
  densified-signal class is exactly what MT-GRPO's calibration methodology warns about. ⚠️ Acronym
  collision: this GTPO is unrelated to the "generalized token-level policy optimization" GTPO paired
  with MT-GRPO in arXiv:2604.02869 — cite by arXiv ID, never by acronym alone.

### VeilGRPO — Observation-Masked GRPO for Robust Multi-Turn LLM Agents (arXiv:2612.05497, 2026) (new, overnight)

- **Takeaway:** Omission, truncation, and compression of historical tool results "alter the decision basis of LLM agents in multi-turn interaction tasks, whereas GRPO training under full observation does not optimize for these conditions." VeilGRPO samples full-context trajectories and, only at the update stage, randomly masks input tool observations and "excludes the immediately following response from the loss, without extra environment interaction." Masking alone is unreliable across environments; the combination beats standard GRPO in 14 of 16 three-seed ablation conditions. Robustness gains are large: WebShop 2.20% → 44.40% when only the latest tool observation is retained; ALFWorld 16.42% → 63.43% with only the latest interaction step; "in all 40 conditions where the baseline drops ≥10 percentage points, VeilGRPO drops less," including perturbations unseen in training (summary compression, missing newly-arrived feedback).
- **Applies to us?** Strongly — the carrier-task failure mode (the deciding rule lives in a message the request only alludes to) is a decision-basis fragility: a policy optimized only under full history loses the rule exactly when history gets long or trimmed near the 25-turn cap. Our trainer already loss-masks tool returns; VeilGRPO composes with that (mask observations *and* exclude the next response) and is update-side only — no rollout bill. Local confound to check: interaction between masking and the 8192-token per-turn cap.

### TRACE — Turn-level Reward Assignment via Credit Estimation for Long-Horizon Agents (arXiv:2607.13988, 2026) (new)

- **Takeaway:** Dense credit assignment for long-horizon agents: rollouts represented as state
  transitions at tool-call boundaries; gold-answer log-probabilities from a frozen reference model
  become log-ratio state values, and per-action rewards are TD deltas of those values — no critic,
  no process-label training; the one-step log-ratio TD telescopes across redundant tool calls.
  Raises Qwen3-4B from 7.2 to 35.6 and Qwen3-30B-A3B from 8.4 to 42.6 on BrowseComp-Plus, using
  pure RL with no cold-start SFT and no agentic mid-training, and transfers to open-web benchmarks.
- **Applies to us?** Strongly — same model class and pure-RL regime, and it directly attacks our
  misattribution problem (a failed rollout's useful reads currently inherit the episode's negative
  advantage). The frozen reference is a value estimator rather than token supervision, so it should
  sit inside the fully-RL constraint — but confirm the reference model's role before building
  (flagged in Open questions).

### AgentOPSD — Turn-Level Credit Assignment via Recursive Belief Revision (arXiv:2611.12587, 2026) (new)

- **Takeaway:** Critic-free scheme that reallocates an outcome-derived advantage across turns: per-
  turn token log-probability gaps between a skill-conditioned self-teacher and the student are
  summed as evidence into a recursive Bayesian update in log-odds space; the multiplier is bounded
  and sign-preserving. With Qwen2.5-3B/7B on ALFWorld it beats GRPO and self-distillation baselines,
  reaching 89.1% success at 7B; ablations credit turn-boundary aggregation and history-dependent
  belief revision.
- **Applies to us?** Partially — the mechanism fits our "advantage should land on the deciding
  turn" problem, but it is built on privileged self-distillation; whether a skill-conditioned
  self-teacher passes our no-distillation constraint needs a ruling. Watch.

### RSPO — Reward-Swap Policy Optimization for Multi-Turn LLM Agents (arXiv:2607.04713, 2026) (new)

- **Takeaway:** Diagnoses the dense-vs-outcome dilemma: dense process rewards accelerate training
  but can misalign with true outcome rewards and bias the final policy. RSPO uses a reward-swap
  mechanism — dense rewards inform trajectory diversity and selection while the optimization
  objective stays tied to the true outcome reward. Consistent gains when applied on top of GRPO,
  PPO and GiGPO on WebShop and ALFWorld.
- **Applies to us?** Applies — composes with existing algorithms (including a GiGPO-style change)
  and directly addresses our partial-credit-vs-pass tension: keep pass as the anchor, use
  fractional credit for guidance, never as the objective.

### Multi-Turn RL for Tool-Calling Agents with Iterative Reward Calibration — MT-GRPO + GTPO (arXiv:2604.02869, 2026) (new)

- **Takeaway:** First published RL training results on Tau-Bench: MT-GRPO (multi-turn GRPO) plus
  GTPO (generalized token-level policy optimization) on customer-service tool calling with an LLM
  user simulator. Key discovery: naively designed dense per-turn rewards degrade performance by up
  to 14 percentage points via misalignment between reward discriminativeness and advantage
  direction; their Iterative Reward Calibration (empirical discriminative analysis of rollouts)
  plus GTPO's hybrid advantage remove the misalignment. Qwen3.5-4B improves 63.8 → 66.7 on the
  airline split; Qwen3-30B-A3B 58.0 → 69.5; the trained 4B exceeds GPT-4.1 (49.4) and GPT-4o
  (42.8) despite being ~50× smaller.
- **Applies to us?** Strongly — our exact base model, multi-turn tool calling with a simulator on
  the other side. The 14-point dense-reward warning is the caution for our partial-credit design:
  run their discriminative analysis on our per-check rewards; advantage direction, not reward
  density, is what to engineer.

### PlanPO — Group Planning-Aware Policy Optimization for Multi-Turn Agentic LLMs (arXiv:2608.17289, 2026) (new, evening)

- **Takeaway:** Most group-relative variants "fail to distinguish advantages among successful
  trajectories even when these trajectories differ substantially in their interaction efficiency" —
  circuitous successes get the identical outcome reward, causing "advantage collapse and severe
  performance bottlenecks." PlanPO introduces coarse-to-fine advantage signals from
  trajectory-level lengths and turn-level response lengths "conditioned on successful trajectories
  sampled for the same task," learning efficiency "without degenerating into vanilla length
  minimization." +27.2% over GRPO on average across ALFWorld, WebShop, and SciWorld at
  "negligible additional training cost."
- **Applies to us?** Applies — this is the success-conditioned mirror of #E077's failing-only soft
  cap: it re-weights among *passing* rollouts by efficiency, so the 47/171 passing cap-hitters are
  never punished absolutely (they only lose relative advantage to shorter passes). It also names a
  second collapse mode we do not log: all-pass groups are as gradient-dead as all-fail ones under
  pass-only rewards — our partial credit already breaks that, and PlanPO says efficiency is the
  next cheap axis.

### TACA — When Credit Turns Against Tools: Transition-Aware Credit Assignment in Agentic RL (arXiv:2611.11330, 2026; NeurIPS 2026) (new, evening)

- **Takeaway:** Diagnoses tool-use suppression under multi-turn GRPO with verifiable rewards via
  three coupled mechanisms: tool-token imbalance (incorrect trajectories contain more tool tokens
  per turn, so tool tokens accrue negative overall credit), aggregation amplification (token-mean
  aggregation gives longer incorrect trajectories greater weight in updates), and failure-driven
  retries (post-error tool calls extend the negative credit to recovery attempts). TACA repairs it
  at the reasoning→tool transition: Advantage Projection enforces "a nonnegative mean advantage on
  tool-call tokens within each prompt group through a minimal uniform shift," Decision Contrast
  compares rewards for tool-assisted vs direct answers to the same prompt, and Supervised Replay
  reinforces tool-call generation from previously sampled correct trajectories. +4.61 points
  (Qwen2.5-1.5B) and +3.61 (3B) over MT-GRPO across six reasoning benchmarks.
- **Applies to us?** Strongly — the published mechanism behind our REFUTED culprit-span penalty:
  failing rollouts carry more tool tokens by construction, so any span-level negative advantage
  nets out negative on tool use itself and suppresses it (the refutation's observed signature).
  Advantage Projection is the minimal repair shape if span-level credit is ever revisited: shift
  the group's tool-token advantage mean to ≥0 rather than sign-flipping. Sub-3B evidence, reasoning
  benchmarks.

### Depth Before Breadth — Reverse-to-Forward Curriculum with Advantage Decomposition for LLM Agent (arXiv:2611.24697, 2026) (new, midday)

- **Takeaway:** Organizes long-horizon RL around a "policy-induced capability region, the set of
  states from which the current policy can reliably complete a task"; near its boundary "an agent
  may need only a few actions to reach a more solvable state," splitting learning into two coupled
  subproblems — reaching that state and completing from there — given "separate signals" via paired
  advantages, plus a curriculum that "expands the capability region backward along successful
  reference trajectories and then into off-reference states through on-policy exploration."
  90.1%/96.1% on ALFWorld and 80.2%/82.6% on WebShop at Qwen2.5-1.5B/7B-Instruct, beating
  competitive agentic-RL methods at both scales. Body detail (not in the abstract): the forward
  stage monitors "the mean number of distinct prefix endpoints |E| per rollout group" — a
  distinct-visited-states breadth readout.
- **Applies to us?** Strongly — the never-pass pool read through this lens: a one-fail near-miss is
  "a few actions from a more solvable state," and paired advantages give the reaching-move its own
  gradient instead of inheriting the episode's negative advantage (the same misattribution TRACE
  and SCPO attack from the estimator/reward side). The distinct-prefix-endpoints readout is the
  first published breadth-in-a-conversion-stage metric in our shape (our reads metric's cousin) —
  though monitored during curriculum expansion, not retained across stages, and never in a
  multi-turn tool agent. Constraint check needed: where the reference trajectories for the reverse
  stage come from (self-generated successes are clean; teacher demonstrations are ruling-gated).
  Binary success rewards; the curriculum half is cross-registered in
  curriculum-and-staged-rl.md, which had cited this as a lead without an entry.

### HCAPO — Hindsight Credit Assignment for Long-Horizon LLM Agents ([arXiv:2603.08754](https://arxiv.org/abs/2603.08754), 2026) (new, evening)

- **Takeaway:** Names GRPO's two long-horizon bottlenecks as "inaccurate step-level Q-value
  estimation and misaligned value baselines for intermediate states," and introduces "the first
  framework to integrate hindsight credit assignment into LLM agents": the LLM itself acts "as a
  post-hoc critic to refine step-level Q-values through hindsight reasoning," plus "a
  multi-scale advantage mechanism [that] effectively supplements the inaccurate value baselines
  at critical decision states." On WebShop and ALFWorld it "achieves a 7.7% improvement in
  success rate on WebShop and a 13.8% on ALFWorld over GRPO using the Qwen2.5-7B-Instruct model,"
  with "enhance[d] exploration efficiency" and "concise decision-making."
- **Applies to us?** Partially — this is the CA-survey lead flagged two passes ago, now fetched:
  value-free, composable, and directly about our episode-level-advantage starvation. But the
  credit signal is LLM-as-judge on the policy's own trajectories (the same constraint-ruling
  family as AgentOPSD's self-teacher), and it is 7B binary-success evidence. The hindsight frame —
  score a step by what the outcome reveals about it — is the same move our deterministic world
  can make executable (branch-and-replay), which is the constraint-clean version of this idea.

### HGPO — Hierarchy-of-Groups Policy Optimization for Long-Horizon Agentic Tasks ([arXiv:2602.22817](https://arxiv.org/abs/2602.22817), 2026; ICLR 2026) (new, evening)

- **Takeaway:** Identifies "context inconsistency" as a bias source in stepwise group-based
  advantage estimation: steps grouped by repeated state "may differ in their historical
  contexts," which "can lead to severely biased advantage estimation, thereby degrading policy
  optimization significantly." HGPO "assigns each step to multiple hierarchical groups according
  to the consistency of historical contexts," computes distinct advantages within each group,
  and "aggregates them with an adaptive weighting scheme" — a bias-variance trade-off "without
  extra models or rollouts." Beats existing agentic-RL methods on ALFWorld and WebShop with
  Qwen2.5-1.5B/7B-Instruct "under the same computational constraints."
- **Applies to us?** Strongly — the named failure mode of any GiGPO-style anchor adoption: even
  where anchor states exist, keying the micro-group on current state alone mixes different
  histories into one baseline. Our #E078 pre-check already found shared anchors fail outright
  (high entropy from turn 1); HGPO says that even if they existed, the baseline would carry this
  bias — so the anchor-state route needs both repairs, and reward-side step credit
  (reward-design.md loop answer) avoids the issue entirely. 1.5B/7B, binary rewards.

### FOLIA — Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution ([arXiv:2612.28717](https://arxiv.org/abs/2612.28717), 2026; ICLR 2027) (new, evening)

- **Takeaway:** Shows "theoretically and empirically that current critic-free methods suffer
  from early-turn credit failure": at early turns "Monte Carlo estimates are dominated by
  sampling noise, while final-outcome surrogate methods suffer from the weak connection between
  early actions and the outcome," so "crucial early actions that shape the subsequent trajectory
  receive weak learning signals." FOLIA is "a rollout-free plug-in" that "measures each action's
  local influence by counterfactually ablating the observed environment response, anchors this
  influence to the final outcome through a terminal hindsight score, and fuses the two signals
  with a confidence gate to reattribute credit across turns" — improving existing RL algorithms
  "with negligible computational overhead" across long-horizon agentic tasks.
- **Applies to us?** Strongly — the theory paper for carrier tasks: their deciding reads are
  early-turn actions whose episode-level advantage is noise-dominated, exactly FOLIA's failure
  case. The counterfactual ablation (withhold the observation, re-estimate) is executable in our
  deterministic mock world, and its anchor is terminal hindsight rather than a learned value —
  constraint-clean in shape. Full text needed before building (what stands in for the re-roll
  under a "rollout-free" claim, and how the hindsight score is computed); multi-turn agentic
  benchmarks, ICLR 2027.

### FocalRL — Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning ([arXiv:2612.37570](https://arxiv.org/abs/2612.37570), 2026; ICLR 2027) (new, evening)

- **Takeaway:** Policy-gradient analysis of the gap between GRPO's trajectory-level advantage
  and ideal action-specific credit: "value shifts inherited from preceding history and
  stochasticity in subsequent interactions," with "sharp value changes ... concentrated at a
  small fraction of actions." FocalRL repairs failed trajectories locally: "an LLM-based locator
  first identifies consequential errors in failed trajectories and generates rubrics specifying
  the desired corrections," then "restore[s] the interaction state before each identified error
  and sample[s] bounded local continuations, which are evaluated against the repair rubrics,"
  combining "rubric-scored local groups with outcome-scored full-trajectory groups" — beating
  GRPO and most related methods at the same rollout budget on BrowseComp, GAIA, and SWE-bench
  Verified; a deep-research agent on Qwen3.5-9B "achieves 57.9% accuracy on BrowseComp, setting
  a new state-of-the-art among sub-10B models."
- **Applies to us?** Strongly — the group-relative form of AgentPRM's MC-from-state applied to
  *repair*: our one-fail near-misses are precisely "consequential error + otherwise-sound
  trajectory," and state-restore before the failing turn is free in our deterministic world. The
  local-group mechanism manufactures within-group variance around the deciding turn without
  touching the task pool. Caveats: the locator and rubric scoring are LLM-judge components in
  the credit path (constraint ruling needed), 9B base, binary outcome rewards.

### CreditBench — Counterfactual Ground Truth for Credit Assignment in Agent Trajectories ([arXiv:2612.35807](https://arxiv.org/abs/2612.35807), 2026) (new, evening)

- **Takeaway:** Builds the missing evaluation layer for step-credit methods: "a recorded
  trajectory is replayed at the boundary between the agent harness and the language model,
  branched after a chosen step, and continued live by the same policy, so the empirical success
  rate of the continuations estimates the value of the state after that step and the difference
  between consecutive steps estimates the advantage of the action taken." CreditBench releases
  980 trajectories over data-analysis, data-lake QA, and spreadsheet-manipulation benchmarks
  with value/advantage/cost labels on 2,589 steps and confidence intervals. Evaluating twelve
  credit assigners (nine LLM judges): "the best judges recover the sign of a decisive step's
  advantage on 77-79% of the steps they commit to and locate the step that decided the run in
  39% of trajectories, but no judge recovers the size of an advantage," and "without the outcome
  sign accuracy falls to chance for most judges." Human step-correctness labels "rank the judges
  like our attribution metrics (Kendall 0.6) and unlike our sign-accuracy metric (0.06)" — "a
  fair proxy for choosing a culprit finder and a poor one for choosing a training signal."
- **Applies to us?** Strongly, twice. (a) Pre-build validation: our deterministic mock world
  computes this counterfactual ground truth exactly, at branch cost only — a local CreditBench
  on existing traces prices any step-credit arm's fidelity before a training run. (b) The
  magnitude result is the quantitative case for executable marking over judge marking: LLM
  annotators (DARS's API/distilled annotators, FocalRL's locator) cannot recover advantage
  sizes, so the constraint-clean path (assertion-driven events) is also the empirically sound
  one. Spreadsheet-manipulation domain is the nearest benchmark family to ours.

### SPA-RL: Reinforcing LLM Agents via Stepwise Progress Attribution ([arXiv:2505.20732](https://arxiv.org/abs/2505.20732), 2025) (new, evening)

- **Takeaway:** Reward-redistribution framing: "the ultimate completion of a task emerges from
  the cumulative progress an agent makes across individual steps," so SPA "decomposes the final
  reward into stepwise contributions, each reflecting its incremental progress toward overall
  task completion." It trains "a progress estimator that accumulates stepwise contributions over
  a trajectory to match the task completion," and during optimization "combine[s] the estimated
  per-step contribution with a grounding signal for actions executed in the environment."
  Consistent gains on Webshop, ALFWorld, and VirtualHome (+2.5% average success, +1.9% grounding
  accuracy) over the state-of-the-art method.
- **Applies to us?** Partially — the learned-estimator pole of the step-credit design space that
  SCPO positions itself against (SCPO is value-free; SPA trains a scorer, putting it in the
  Math-Shepherd ruling family). The transferable fragment is the grounding signal: step rewards
  should be conditioned on executable action validity, which our mock world already emits.
  Useful as the baseline arm in any step-credit A/B and for its VirtualHome datapoint; 2025
  evidence, models unstated in the abstract.

### GCA — Grounded Credit Assignment in Reinforcement Learning for Multi-Turn Search Agents ([arXiv:2610.23148](https://arxiv.org/abs/2610.23148), 2026) (new, 2026-12-26)

- **Takeaway:** "Outcome-reward reinforcement learning such as GRPO gives every token
  of a search-agent rollout the same advantage, although the rollout exercises two
  capabilities: finding evidence and using it." Accuracy alone hides the damage:
  "Search-R1 raises accuracy on all seven QA benchmarks, yet on Bamboogle the
  evidence-supported share of correct answers falls from 84.0% to 42.9%" — rollouts
  that retrieve answer-bearing evidence are favoured "only in proportion to their
  accuracy gain over the rest, a grounding gap that answering from memory or misusing
  evidence shrinks or reverses." GCA uses "verifiable sub-outcomes (evidence retrieval
  and answer correctness) to correct search and answer credit separately: a wrong
  answer is blamed more than the search that found the evidence, and a correct answer
  that bypasses retrievable evidence is credited less." The correction is "never
  negative on evidence-finding search" and "capped at 10% of each token's advantage,"
  so it "never overrides the outcome signal"; "without extra models, rollouts, or
  training stages" it improves average EM over Search-R1 by 5.7 (Qwen2.5-3B) and 6.3
  points (Qwen3-30B-A3B) and raises the evidence-supported share from 76.9% to 93.4%.
- **Applies to us?** Strongly — the misattribution repair in our own instrument
  vocabulary: the assertion suite already scores both sub-outcomes (carrier-read
  checks vs final-state checks), and the two correction rules are the carrier-task
  credit policy verbatim — a failed rollout's deciding read earns credit instead of
  episode-level blame, while a pass that skips the deciding read is discounted (the
  state-guessing hack arXiv:2604.15149 isolates verifier-side). The 10% cap and
  never-negative-on-search constraint put it in RLPgR's bounded, sign-preserving
  family (reward-design.md), composable with the stage-9 estimator arm; and the
  grounding-gap metric (evidence-supported share of correct answers) is a cheap
  leading hack readout our per-task logs already support. Caveats: search-agent
  domain (retrieval ≈ our reads), 3B/30B-A3B arms, two binary sub-outcomes rather
  than a pc composite, full text unread (estimator equations).
- **Midday follow-up (2026-12-26; supersedes the unread-full-text caveat above).** The full
  text specifies the correction as a signed residual routed by a rollout diagnosis:
  ToolHit (gold alias contained in a tool response) × answer correctness yields four types
  (AA/BB/CC/DD), and each token belongs to a functional segment — valid search up to the
  first hit (vSearch), later search (rSearch), or the answer turn — receiving
  `A_token = Â + e·η·|Â|·P_{T,S}·λ_{T,S}·c_t` with η=0.2, λ≤1, c≤0.5, so κ=0.1: no token
  changes the sign of its advantage or its PPO clipping branch (Proposition 2), and
  zero-variance groups receive nothing. The routing table is fixed and beats a learned
  router at the same budget (AA: +0.5/−0.1/+1.0; B1 hit-wrong: +0.5/−0.2/−1.0; B2
  hit-timeout: +0.5/−0.1/0; CC: no residual — "a residual there would only add negative
  pressure on the largest token mass"; DD-retrievable: −0.2/−0.1; DD-non-retrievable:
  masked from the policy loss but kept in the group statistics). Proposition 1 (grounding-
  gap identity) is the sub-outcome form of the group-std identity: the aggregate advantage
  of evidence-finding rollouts equals `n·p_H(1−p_H)·Δ/σ` — read-acquisition credit vanishes
  exactly when guessing closes the accuracy gap, which is the mechanism our pc must beat (a
  carrier read earns aggregate credit only in proportion to its pass-rate advantage over
  state-guessing). The unbounded variant collapses (actor entropy 0.67 → 6.6 within 145
  steps); margin–entropy salience concentrates positive residuals on "uncertain but useful"
  tokens and negative ones on "confident but harmful" tokens; the residual plugs into
  GRPO's clipped surrogate or GSPO's sequence-level objective unchanged. Two-way sub-outcome
  correction under a many-check pc composite stays the open transplant question.

### ARG — Outcome-Gated Reread Credit: Zero-Hyperparameter Token-Level Credit Assignment for Grounded RLVR ([arXiv:2612.11646](https://arxiv.org/abs/2612.11646), 2026) (new, midday)

- **Takeaway:** In grounded generation (tool-log reporting, API function calling,
  retrieval-grounded summarization), "most failures are mixed: one unsupported value or
  distractor-row copy invalidates an otherwise accurate response, so uniform negative
  updates penalize supported facts and valid syntax alongside the error span." ARG
  (Asymmetric-Reread-GRPO) leaves successes (A_i > 0), homogeneous zero-advantage groups,
  and parse failures uniform, invoking "a frozen single-pass reread span tagger (zero
  generated tokens, zero new trainable parameters)" solely on syntactically valid
  mixed-group failures; with token unsupported probabilities p_it it applies centered
  weights `w_it = 1 + p_it − p̄_i`, "preserving exact mean-one conservation, strict bounds
  [1/T_i, 2 − 1/T_i], and flat invariance" (p_it ≡ c ⇒ w_it ≡ 1). Across "252 isolated
  runs and 102,224 verified predictions" (Qwen2.5-1.5B/3B, Llama-3.2-3B, unseen-API
  calling, zero-shot RAGTruth), ARG raises accuracy +7.42 pp (p_Holm=0.039) and cuts
  commissions −8.58 pp on 12/12 seeds (p_Holm=0.0024) over Uniform, beating Circular-Shift
  (−11.10 pp), Value-Span-Only (−10.77 pp), and StringMismatch (−13.31 pp) baselines "at
  1.39% online overhead and zero collapses."
- **Applies to us?** Strongly — the published, constraint-clean shape of our refuted
  culprit-span penalty: outcome-gated (failure-only) and mean-one preserving, so it
  redistributes a failed rollout's negative advantage onto unsupported tokens without
  creating variance where there is none — exactly the repair TACA's diagnosis calls for,
  and the token-level kin of #E077's failing-only condition. Flat invariance means it
  cannot become an all-fail group's only gradient (the phantom-advantage collapse is
  excluded by construction), the bounds keep every weight positive, and there is nothing
  to tune. The frozen tagger trains nothing and generates no tokens (cleaner than TRACE's
  frozen reference); our executable assertions could mark unsupported values directly.
  Caveats: single-author; grounded single-response generation rather than 25-turn episodes
  (the tagger scores one response, not a trajectory); sub-3B arms; LoRA unstated.
- **Evening follow-up (2026-12-27; full text read — closes the tagger queue item and
  supersedes two caveats above).** The reread tagger is a *separate frozen copy of the
  same base backbone* (Qwen2.5-1.5B/3B or Llama-3.2-3B) with a linear token-classification
  head, fine-tuned once offline (3.6–8.8 minutes of one-time fitting) on a strictly
  source-disjoint `tagger_fit` split — "zero overlap in schemas, entities, API names, or
  templates with RL training or evaluation" — built from synthetic single-field corruptions
  plus base on-policy rollouts, after which LoRA adapters are merged and all tagger
  parameters permanently frozen; a pre-RL gate audits it on unseen on-policy mixed
  failures (0.971–1.000 known-value AUROC, +0.41–+0.51 circular-shift ΔAUROC, flat on
  pure omissions with |w−1| ≤ 0.0053). Scoring is one concatenated forward pass
  [x ∥ y ∥ "\nReread:\n" ∥ y] aligned 1-to-1 on raw completion token IDs — zero decoding
  latency, zero re-tokenization drift. Corrections: **the RL arms are rank-16 LoRA**
  (α=32 on q,k,v,o projections) under Dr.GRPO at group size four with un-normalized
  advantages — "LoRA unstated" is superseded, making ARG a LoRA-scale datapoint for
  token-level credit reweighting — and the gain carries a published boundary condition:
  coherent token-level credit amplifies effective gradient norm by 1.2–1.8× and on-policy
  reference KL up to 3.31× Uniform, with Llama-3.2-3B at lr 7e-5 *trailing* Uniform by
  −2.5 pp (n.s., 4 wins/4 losses) — the authors' named repair is "pairing ARG with a
  matched trust-region learning rate or stronger β", which our divergence-based trust
  region already provides. Overhead: 0.22–2.46% online wall-clock plus a frozen backbone
  held in memory (+2.9 GB at 1.5B). Honest scale framing: the unseen-API function-calling
  gains are small in absolute terms (base greedy 7.2%, ARG 6.9% vs Uniform 6.2%), and
  zero-shot RAGTruth transfer moves only ~1–2 pp.

### iStar — Agentic Reinforcement Learning with Implicit Step Rewards ([arXiv:2509.19199](https://arxiv.org/abs/2509.19199), 2025; ICLR 2026) (new, midday)

- **Takeaway:** Motivated by process-supervision failures — "biased annotation, reward
  hacking, high-variance from overly fine-grained rewards or failures when state overlap
  is rare" — iStar "alternatively optimize[s] an implicit process reward model (PRM) with
  the policy model to generate implicit step rewards via a trajectory-based DPO objective,"
  then combines step-level with trajectory/episode-level advantages for the policy update,
  "without relying on additional rollouts or explicit step labels," creating "a
  self-reinforcing training loop." State-of-the-art over frontier LLMs and RL baselines on
  WebShop, VisualSokoban, and unverifiable SOTOPIA social interactions, "with higher
  sample-efficiency and training stability" and fewer steps to success.
- **Applies to us?** Partially — its design target is our exact #E078 failure mode
  ("state overlap is rare" is the anchor-state scarcity GiGPO/HGPO need and our traces
  lack), and the step+episode advantage combination is the same composition DARS's
  anchor-free token interface implements. But the core is constraint-banned twice over: a
  DPO objective (preference tuning) and a trained implicit PRM in the reward path (the
  Math-Shepherd ruling family). Registered as the implicit-PRM pole of the step-credit
  design space, not a candidate; the DPO-free routes over the same failure mode are SCPO
  (sibling matching) and DARS (predicate marking) in reward-design.md.

### ToolVerse — Turn-Aware Relative Advantage estimation for long-horizon tool RL ([arXiv:2607.15660](https://arxiv.org/abs/2607.15660), 2026) (new, evening 2026-12-26)

- **Takeaway:** The credit-assignment half of the environment suite the synthetic-data pass
  registered (environment + GUST dataset halves live in
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md); the tools pass
  routed both halves out of its note). Per turn, a binary reward is marked by rule-based
  dictionary-level matching of the rollout's tool-call JSONs against the Golden Trace's
  required tools ("not string-level exact matching"; dependency-compatible orders allowed);
  the advantage is then "the normalized advantage for each turn based on the group
  distribution at that turn" (local term) plus a gated future term — the discounted future
  reward sum is multiplied by a consistency gate δ=r_t "ensuring that future rewards are
  only credited if the current step is valid" — fused as A_total = A_local + λ·A_future
  (λ=0.5, γ=0.5) and "propagate[d] ... uniformly to all tokens within the corresponding
  turn"; a turn with zero group variance contributes exactly zero. Their appendix proves a
  distractor action's total advantage is non-positive "regardless of the magnitude of
  future returns" (lucky-guess credit is blocked). Qwen3-8B ablations (HTML full text):
  turn-local-only (λ=0) "is weaker than GRPO" on τ²-Bench; future-without-gate
  underperforms full TARA; full TARA reaches 37.50% BFCL-v3 / 32.37% τ²-Bench vs
  28.88/27.87 for the base.
- **Applies to us?** Partially — a published instance of rule-based (non-LLM) per-turn
  marking under GRPO, but reference-trace-keyed rather than predicate-keyed: our benchmark
  tasks carry end-state assertions, not golden traces, and trace-conformity marking pays a
  valid alternative path 0 where our pc would pay it — the marking is not transplantable,
  while the estimator decomposition is (same-turn group normalization is the group-std
  identity applied per turn; zero-variance turns falling silent matches our filter's
  semantics; uniform within-turn propagation must still clear the uniform-spreading
  control, arXiv:2609.02417). Two design datapoints for #E087: the λ=0 ablation is the
  newest caution that pure turn-local credit underperforms even trajectory-level GRPO
  (future coupling carries real signal — price it in the offline gate), and the
  consistency gate hard-zeroes future credit through a failed turn — the anti-distractor
  form of DARS's dependency discount, but in our multi-assertion world it would zero
  exactly the useful-reads-after-error credit SCPO exists to pay, so the gate belongs on
  the rigid-environment side of any transplant. Caveats: 8B, parameterization unstated,
  KL loss disabled, binary turn rewards, headline numbers from the HTML ablations only.

### CRR — Counterfactual Rollout Replay: Forkable Environments as Free Process Rewards for Software Engineering Agents ([arXiv:2609.33875](https://arxiv.org/abs/2609.33875), 2026; NeurIPS 2026) (new, evening 2026-12-26)

- **Takeaway:** "Outcome-only reinforcement learning gives software engineering (SWE)
  agents a terminal success signal but little direct guidance about intermediate
  decisions." CRR is a training-time procedure that "selects a small set of decision
  points, restores each state, samples an alternative action, and rolls the branch forward
  under the policy," retaining the realized trajectory and replacing the advantage at
  selected steps with "the difference between its terminal return and the sampled
  counterfactual return." It "needs no human process labels or learned process reward
  model" ("free refers to those supervision costs, not replay compute"). With a 14B policy
  it improves pass@1 on SWE-bench Verified, Live, and rebench, and combines with
  process-reward and trajectory-search methods; an equal-wall-clock comparison on the same
  hardware yields "41.7% versus 36.7% for extended vanilla (outcome-only) GRPO, a
  5.0-point gain with fork overhead included." Author-stated limits: the results "apply to
  environments with affordable, reliable state restoration; stochastic continuations and
  expensive or imperfect replay remain limitations."
- **Applies to us?** Strongly — the published, constraint-clean training-time form of the
  branch-and-replay credit our deterministic mock world makes nearly free (state restore +
  on-policy continuation is CreditBench's validation mechanism turned into the training
  signal): no labels, no judge, no learned component. For #E087 it is a fifth route beside
  SCPO (sibling matching), DARS (predicate marking), RLPgR (bounded rescaling), and ARG
  (reweighting) — counterfactual return contrasts need no marking at all, and the offline
  gate's re-crediting machinery over persisted rollouts is the same operation priced
  before training; CRR's equal-wall-clock accounting is the budget template the gate
  readout should copy. Caveats: 14B SWE agents (parameterization unstated), binary
  terminal returns, the counterfactual advantage *replaces* rather than bounds the group
  advantage (the ordering invariant our wrappers enforce is not stated), the "small set of
  decision points" selection rule is the unspecified detail to read before any build, and
  all-fail tasks whose branches also fail get zero contrast — the never-pass coverage gap
  SCPO shares.
- **Evening follow-up (2026-12-28; full text read — closes the decision-point queue item
  and two caveats).** The selection rule is fully specified: at most k=4 non-terminal
  decisions per trajectory, scored `score(t) = H_t·(1+λ_type·type(a_t))`, where H_t is
  "the mean grammar-masked next-token entropy over semantic tokens of the emitted tool
  call" and the tool-type weight is 0 for passive reads, 0.25 for focused tests, 0.75
  for shell commands (including search), 1.0 for file edits; terminal submit actions
  are excluded, and the top-k is taken among steps passing an entropy gate H_t > η=0.4
  ("a near-unit action probability drives the masked-token entropy of the emitted call
  toward zero," so near-deterministic steps are skipped rather than forced off-support).
  The counterfactual proposal is the current policy tempered (T_cf=0.7, "broadly
  insensitive over [0.5,1.0]") with the realized action excluded by rejection. Two
  corrections to the entry above: **the policy is rank-128 LoRA** (Qwen3-14B, one
  8×H100 node, G=8 sibling trajectories, 24,000 on-policy trajectories / 4,000
  updates) — "parameterization unstated" is superseded, making CRR a LoRA datapoint
  for counterfactual step credit — and the estimator is explicitly *selector-weighted*:
  unbiased only as a fixed-index, proposal-dependent action-conditional contrast (their
  Proposition 1), with the trajectory-level selector inducing data-dependent weighting
  ("not an unbiased estimator of the unweighted per-step GRPO objective"), and the
  variance advantage over a group-mean baseline is a diagnostic condition (their
  Proposition 2), not a guarantee. Boundary results any build must copy: the matched
  Search-Select control — using the same forks to *select* a better training sequence
  (expert-iteration style, 12% replacement rate) reads 34.4% vs CRR's
  credit-assignment use 36.2% (GRPO 33.3±0.7, three seeds) — and the fork-cost
  break-even: gains hold at 1×/2× fork-cost multipliers (+2.8/+1.4) and flip at 4×
  (−0.2), with a single serial fork worker still ahead (+1.4). Selector alignment:
  entropy+tool-type hits the gold-patch file on first touch 3.2× more often than
  random (41% vs 13%) with 2.8× top-decile advantage enrichment; spreading forks
  across more decision points (k=4, K=1: 36.2) beats concentrating them (k=1, K=4:
  35.0) at matched fork counts, and validity-filtering the proposal changes nothing
  (36.2→36.4, n.s.).

### Credit Without Ground Truth: Claim-Matched Evaluation of Step-Level Credit with Finite Executed Replay ([arXiv:2608.19760](https://arxiv.org/abs/2608.19760), 2026) (new, evening 2026-12-26)

- **Takeaway:** Methodology audit for exactly the offline-gate question: step-level credit
  evaluation "can conflate numerical association with ordering and branch recovery with
  position-selection value." Two independently seeded ALFWorld replay banks (27,520
  continuations over 172 fixed turns): "at 16 continuations per arm per bank, cross-bank
  replay-contrast associations are Pearson 0.736 and pooled Spearman 0.330" — "numerical
  association alone does not establish reliable pooled ordering; branch recovery alone
  does not establish better score-informed position selection." On 30 historical failures,
  branch-selected interventions gain 8.54 pp over same-position factual reruns, but their
  3.33-point advantage over frozen-random positions "remains unresolved"; judge alignment
  is "modestly positive with an unresolved archived-control increment," and "incremental
  hindsight training utility remains unestablished." Findings are "conditional on the
  tested policies, intervention support and finite budgets."
- **Applies to us?** Applies as the reliability layer for #E087's five-readout offline
  gate: the Pearson-vs-Spearman divergence at 16 continuations per arm is the published
  warning that an ordering readout off one replay pass is not yet an ordering claim — a
  second seeded replay pass over the persisted rollouts is the cheap hardening; it
  separates the two claims the gate must not conflate (marking fidelity vs ordering
  preservation) as independent failure modes; and its "training utility remains
  unestablished" is the honest boundary the gate inherits — fidelity readouts price the
  arm's signal quality, not its training gain. Caveats: single-author 80-page v3,
  ALFWorld, the audited credit signals are LLM judges (unlike our executable marking), no
  headline training result.

### TACE — Distributional Reward Calibration and Budget-Neutral Credit Assignment for Multimodal RLVR ([arXiv:2610.40250](https://arxiv.org/abs/2610.40250), 2026) (new, evening 2026-12-26)

- **Takeaway:** "Any token-level advantage admits a two-stage factorization: a
  sample-level baselining step that converts scalar verifier rewards into a comparable
  sequence-level signal, and a token-level credit assignment step that distributes that
  signal over the trajectory" — and existing estimators address one stage each ("affine
  baselines preserve the shape of each task's reward law, so heavy tails and binary cliffs
  propagate into the gradient," while token-level credit rules "need not conserve the
  total credit issued by the verifier"). TACE's S1 replaces linear standardization with a
  one-dimensional optimal-transport map to a standard normal (a common population reward
  law across tasks with deterministic finite-sample outlier caps); S2 "rank-calibrate[s] a
  stop-gradient evidence contrast within each trajectory and renormalize[s] the clipped
  token weights to have mean one, so credit is redistributed across tokens while its total
  mass and sign are conserved." Proves inter-task moment equity, a deterministic tail
  bound, and "mass-conservation, boundedness, and sign-anchoring properties that affine
  baselines and unnormalized token weights do not satisfy." Strongest on a majority of
  multimodal benchmarks "but does not dominate every setting."
- **Applies to us?** Partially — the two-stage factorization is the cleanest published
  articulation of the #E087 composition question (our episode channel is S1; the
  step-credit token interface is S2), and the S2 property set (mean-one mass conservation,
  sign anchoring, boundedness) is the wrapper family our gate already enforces via ARG's
  flat invariance and Prism-GRPO's ordering invariant — now with proofs under one frame.
  S1 bears on our pc composite's heterogeneous per-task reward laws (task-idiosyncratic
  gradient scales across families), but a per-task monotone map would promote pc spread
  among all-fail groups to full-scale advantages — the phantom-advantage channel
  (arXiv:2609.13866) our binary-pass-keyed filter exists to block — so S1 belongs on the
  study list, not the config list, until its keying is task-outcome-based. Caveats:
  multimodal reasoning (not agents), five authors, no dominance across settings.

### EG-GRPO — Evidence-Guided Step-level Credit Assignment for Deep Search Agents ([arXiv:2610.25269](https://arxiv.org/abs/2610.25269), 2026) (new, overnight 2026-12-27)

- **Takeaway:** Step-level supervision "derived ... from the evidence annotations available
  in synthetic deep search data": EG-GRPO "identifies the first supporting citation for each
  required evidence claim and uses the newly acquired evidence to construct step-level
  process rewards," represents accumulated evidence "as an evolving knowledge state,"
  performs "state-conditioned relative advantage estimation," and "combines the resulting
  step-level signal with the standard trajectory-level outcome advantage." Across "five
  challenging deep search benchmarks" it "generally outperforms standard GRPO and existing
  reward-enhanced and step-level RL baselines across different model scales" — "task-grounded
  evidence annotations can provide effective process supervision for credit assignment in
  deep search RL."
- **Applies to us?** Applies — a sixth published step-credit route, and the nearest published
  marking source to our residual: the supervision comes from the synthetic task's own
  ground-truth annotations, not a judge (DARS), a golden trace (TARA), a successful sibling
  (SCPO), or counterfactual replay (CRR). Our assertion suite plus the deterministic mock
  world provide exactly that channel — the first turn a check becomes true is the "first
  supporting citation," and per-claim first-hit marking is the same single-use monotonic
  logic SCPO's frontier implements. The grouping key is the second transfer: advantages are
  conditioned on the accumulated-evidence state (which predicates are satisfied) rather than
  on raw observation hashes, a coarser behavior-relevant key that may survive where #E078's
  anchor states failed (surface states high-entropy from turn 1). Caveats: deep-search
  domain (retrieval rather than stateful workflow assertions), model scales and
  parameterization unstated in the abstract, requires evidence annotations in the training
  data (true for us), and the step+outcome two-channel composition is exp090's shape — it
  corroborates the design rather than extending it.

### CrEST — Teach the Magnitude, Not the Direction: Verifier-Anchored Credit Assignment for Multi-Turn Multi-Step LLM Agents ([arXiv:2608.13179](https://arxiv.org/abs/2608.13179), 2026) (new, overnight 2026-12-27; routed from tool-use-training.md)

- **Takeaway:** RLVR's "trajectory-level credit assignment conflates heterogeneous per-turn
  outcomes into a single reward signal," while on-policy distillation "uses a teacher-defined
  token-level objective and can be prone to gradient concentration collapse." CrEST "anchors
  each sampled token's scalar advantage sign to verified rewards while incorporating dense
  magnitude signals from a privileged self-teacher," resolving credit at two levels:
  "turn-segmented verified advantages address inter-turn dilution, while entropy-gated
  self-teacher modulation refines intra-turn token contributions." On BFCL V3 and
  WildToolBench it "consistently outperforms both RL and distillation baselines across two
  model scales, with the largest gains on long-trajectory and strict session-level metrics"
  — "the teacher's role in policy optimization can be reduced from determining token-level
  reinforcement or suppression to modulating update magnitudes," keeping verifier rewards as
  the training objective.
- **Applies to us?** Partially, split by half. The verifier-anchored turn segmentation (sign
  from verified rewards, objective unchanged) is the legal half and a published instance of
  exp090's step-channel shape on tool-use benchmarks — verifier-referenced where TARA is
  golden-trace-referenced, so a valid alternative path can still earn credit. The magnitude
  channel is the constraint-banned pole (privileged self-teacher; the AgentOPSD/iStar ruling
  family), registered as the pole we cannot use — but its framing is CreditBench's magnitude
  result turned into a design rule: teachers may modulate sizes, never direction, and since
  our executable marking recovers sign *and* magnitude, the paper is another argument that
  the constraint-clean path is also the empirically stronger one. Caveats: the self-teacher
  core needs the standing ruling; parameterization unstated in the abstract.

### STAMP — Provenance-Guided Credit Assignment for Deep Search Agents ([arXiv:2607.11172](https://arxiv.org/abs/2607.11172), 2026) (new, evening 2026-12-27)

- **Takeaway:** Names deep-search RL's "reward-credit mismatch": under trajectory-level
  scoring "the actions that expose supporting documents receive no targeted credit."
  STAMP has "a reference-based verifier [judge] whether each cited document supports an
  entity or relation in a training-time evidence graph, and first-exposure attribution
  traces each supported citation back to the action that first surfaced it. This step
  credit is injected through sign-preserving advantage modulation, which redistributes
  advantage across steps without changing the trajectory-level reward or the relative
  ranking of trajectories within each group." On BrowseComp, BrowseComp-ZH, and xbench-DS
  it "improves the GRPO baseline by +2.0/+5.5/+3.0 points under matched SFT
  initialization, training data, and search tools, and composes with both outcome-only and
  citation-rubric base rewards"; component ablations confirm the provenance signal and the
  modulation each contribute.
- **Applies to us?** Applies — a second published instance of exactly the composition
  exp090 tests live (first-hit marking inside a group-relative update), with the two
  rules our derivation already follows now published as a pair: credit is
  attribution-keyed to the first action that surfaced a supported item (the same
  single-use monotonic logic as SCPO's frontier and our assertion state-diff first-hit
  marking, where EG-GRPO conditions on the accumulated evidence state instead), and the
  redistribution is ranking-preserving (within-group trajectory order unchanged —
  Prism-GRPO's ordering invariant as the wrapper, RLPgR's bounded-rescaling family), so
  it cannot promote a failure above a success. Its graded-base-reward arm (citation
  rubric ≈ our pc composite) is the published shape of the step-channel ×
  graded-outcome composition. Caveats: the marking verifier is an LLM judging citations
  against a training-time evidence graph (the DARS-annotator constraint-ruling family;
  our executable state-diff replaces it), deep-search citations rather than stateful
  workflow assertions, SFT-initialized policies (pipeline off-constraint; the credit
  mechanism itself does not require it), and scale/parameterization unstated in the
  abstract.

### POPO — RLVR without Ineffective Samples: Group Prioritized Off-Policy Optimization ([arXiv:2606.01281](https://arxiv.org/abs/2606.01281), 2026) (new, overnight 2026-12-28)

- **Takeaway:** Targets RLVR's ineffective batches — "many sampled prompts yield response
  groups that are either entirely correct or entirely incorrect, resulting in
  zero-variance rewards and limited learning signals" — where rollout-filtering repairs
  come "at the cost of considerable computational overhead" and predictive sampling /
  trajectory replay "often remain insufficient and may introduce additional issues such
  as systematic bias or suboptimal constraints." POPO instead "replaces ineffective
  on-policy groups with effective off-policy groups via a recency-based replay mechanism
  that jointly considers sample quality and the degree of off-policyness," with
  "decoupled importance sampling to correct off-policy bias while maintaining stable
  policy updates under consistent trust-region constraints." Across "mathematics,
  planning, and visual geometry" it "substantially accelerates RL finetuning and achieves
  strong reasoning performance with significantly fewer rollouts."
- **Applies to us?** Applies twice over. Zero-variance cluster: a fourth published
  operation beside filter (DAPO), pre-generation selection (TSC), posterior banding
  (RIDGE), and quality-spectrum splitting (Prism-GRPO) — replace the degenerate group
  with an *effective replayed own group* rather than resampling or dropping it, so the
  decisive same-trainer config diff gains a published replay arm. Live-arm relevance:
  POPO is the signal-efficiency pole of own-group replay where MemRetain/MRPD
  (curriculum-and-staged-rl.md, which owns the retention framing) is the retention pole —
  its recency × quality × off-policyness weighting is the published contrast to exp091's
  deliberately fixed chronological one-pass order (order-dominant per MRPD; POPO's
  recency dial is what that trade-off prices). Caveats: single-turn reasoning tasks,
  group-level (not trajectory-level) replay, decoupled importance sampling needs a
  ruling against our divergence-based trust region, and "replaces ineffective groups"
  silently routes never-pass rows out of the batch — the opposite of #E090's scheduled
  carrier retest — so any POPO-style arm must exclude the never-pass pool from
  replacement.

### SPLICE — When Every Rollout Fails: Splicing Learner-Conditioned Options into Long-Horizon Agent RL ([arXiv:2611.34777](https://arxiv.org/abs/2611.34777), 2026) (new, overnight 2026-12-28)

- **Takeaway:** "Group-based reinforcement learning with verifiable rewards often yields
  all-fail groups on long-horizon agent tasks: every sampled trajectory receives zero
  reward, leaving group-relative methods without a reward-based policy gradient. A common
  remedy supplies complete solutions from a stronger model, but full trajectories are
  expensive and expose the learner to long off-policy histories." SPLICE "constructs
  local training targets from failed current-policy trajectories online": for each
  all-fail group "a proposal model selects a splice point in a current-policy trajectory
  and generates several bounded options from that point. We estimate each option's value
  using repeated current-policy continuations, convert positive estimates into a
  return-weighted local target, and fit the current policy on the options." It
  "outperform[s] GRPO and full-trajectory guidance baselines in all four settings"
  (SWE-bench Verified and BrowseComp-Plus across two policy families), "improving over
  GRPO by 2.8–9.8 percentage points," and "raises GRPO's graduation rate by 10.8
  percentage points" on initially failed SWE tasks.
- **Applies to us?** Partially, split exactly along the PATH-GRPO hint ruling. The legal
  half is the valuation machinery: splice points inside *failed current-policy
  trajectories* (our never-pass carriers' rollouts) valued by repeated current-policy
  continuations from the branch point — the CreditBench/#E087 branch-from-turn replay
  our deterministic world runs free, and a cheaper per-task never-pass probe than a full
  pass@k resweep. The banned half is the target: option text generated by a stronger
  proposal model that the policy is then fit on — privileged content entering the loss
  (the HINT/AgentOPSD ruling family); a constraint-legal variant would fit on the
  policy's own highest-valued continuations, which changes the method. Caveats: SWE and
  deep-research domains, scales/parameterization unstated in the abstract, and the
  proposal-model core makes the published form off-constraint as-is.

### CIPS — Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards ([arXiv:2612.36549](https://arxiv.org/abs/2612.36549), 2026) (new, overnight 2026-12-28)

- **Takeaway:** Sequence-level RLVR rewards are coarse, and likelihood-of-correct-answer
  prefix signals "also reflect[] spurious context and answer syntax rather than
  reasoning progress alone." CIPS "uses the likelihood of plausible incorrect answers
  from the same rollout group as a control for these effects. A prefix counts as
  progress only if it raises the likelihood of correct answers relative to incorrect
  ones." Used "as a prefix-dependent baseline in place of the group mean, CIPS requires
  neither a learned reward model nor additional rollouts"; it is "robust to spurious
  prefix content, retains the prompt-difficulty information of the group-mean baseline,
  and additionally distinguishes rollouts within a group and along the reasoning trace,"
  "consistently outperform[ing] outcome-only training and prior dense-credit methods"
  across "many model scales, two model families, and multiple reasoning tasks," and
  "reaches the final performance of Dr. GRPO with about 25% shorter training time" at
  essentially unchanged step time.
- **Applies to us?** Partially — registers the baseline-replacement pole of the
  dense-credit family, the one member that touches neither the reward nor credit
  redistribution: the group mean is swapped for a per-prefix baseline (TACE's S1/S2
  factorization with no S2 at all). Transfer to our setting is blocked twice: scoring a
  prefix by answer likelihoods requires a gold answer string to condition on (our tasks
  have no gold trajectory — the 712 assertions verify state, not text), and
  cross-rollout continuation likelihoods are ill-defined once environment states diverge
  (#E078's anchor-scarcity result, again). Registered as the pole that completes the
  estimator menu — and as the reminder that the group-mean baseline is itself a design
  choice a denser credit scheme must beat, not just uniform spreading. Caveats:
  single-turn math, three authors, gold-answer availability assumed throughout.

### SC-GRPO — Learning from Own Solutions: Self-Conditioned Credit Assignment for RLVR ([arXiv:2606.18810](https://arxiv.org/abs/2606.18810), 2026; EMNLP 2026 Findings) (new, midday 2026-12-28)

- **Takeaway:** Token-level credit inside "the pure RLVR setting" — no process reward
  model, no ground-truth answers, no external teacher: "conditioning the model on its
  own verified trajectories induces a measurable per-token KL divergence between the
  original and conditioned distributions," and SC-GRPO uses that KL divergence "as a
  multiplicative weight on GRPO gradients." The paper also proves why the
  distillation-shaped alternative fails: "distilling from a self-teacher constructed
  by verified trajectories leads to infeasible weighted-average solutions when
  multiple verified trajectories exist." Across "five benchmarks spanning math, code,
  and agentic tasks" it "consistently outperforms 8.1% over GRPO and 5.9% over DAPO
  with stronger OOD performance," and "achieves higher performance than OPD."
- **Applies to us?** Applies — the newest pole of the step/token-credit menu, and the
  one that needs nothing beyond the model's own rollouts and verifier verdicts: the
  credit signal is the policy's own conditioning sensitivity (which tokens move when
  the model is shown its own verified trace), applied as a multiplicative weight on
  the group-relative gradient rather than replacing it — composable with
  RLPgR/TACE-style wrappers rather than competing with them. The self-teacher
  infeasibility proof doubles as a design rule for our constraint family: any arm
  tempted to regress onto own-success targets inherits exactly the multi-solution
  averaging failure it names, so weighting (SC-GRPO's shape) rather than imitating is
  the constraint-clean form. Two honest boundaries: it requires a verified
  (successful) trajectory per group — the SCPO coverage gap, never-pass tasks stay
  uncovered — and the conditioning pass is one extra forward pass per group (the ARG
  reread-overhead analogue); whether that pass sits inside the constraint is the same
  ruling family as TRACE's frozen reference (no teacher tokens enter the loss, only
  the KL-derived weight). Caveats: math/code/agentic benchmarks with episode shape
  unstated in the abstract, parameterization/LoRA unstated, ten authors, EMNLP
  Findings scale.

### GEMTA — Reasoning Geometry Guides Agentic Reinforcement Learning ([arXiv:2612.24136](https://arxiv.org/abs/2612.24136), 2026) (new, evening 2026-12-28; routed from tool-use-training.md)

- **Takeaway:** Turn-level credit with no annotations and no judge: "we introduce
  Geometry-Modulated Turn-level Advantages (GEMTA) for multi-turn tool use. We first
  compute a relative advantage from the verifiable returns of trajectories sampled for
  the same task. We then use the manifold geometry of the reasoning segment before
  each tool call to adjust the magnitude of the advantage for that turn." The rule is
  asymmetric: in above-average-return trajectories, steps with geometric scores above
  an initial reference value "receive stronger positive reinforcement"; in
  below-average-return trajectories the same steps "receive a smaller penalty."
  Across "two model families on six benchmarks for multi-turn agent interaction,"
  GEMTA beat both the base policy and outcome-only RL "in all twelve evaluations,"
  largest gain +10.24 points over outcome-only; on the four benchmarks with token
  counts one model produced "up to 40.3% fewer output tokens" with no explicit length
  penalty during training.
- **Applies to us?** Applies — a new turn-level queue member with two properties the
  cluster lacked: the magnitude modulator is annotation-free (an internal-representation
  geometry measure, no judge, no labels, no extra rollouts), and the asymmetric rule
  (amplify credit for geometrically strong reasoning on good turns, damp the penalty
  on bad ones) is a bias dial against TACA's tool-token suppression — the same
  direction as Advantage Projection but computed from the policy's own geometry rather
  than a token-class shift. Caveats: the manifold-geometry computation is unspecified
  in the abstract (joins the full-text queue), model families/scales unstated, and as a
  magnitude-only modulator it must still clear the uniform-spreading control
  (arXiv:2609.02417) at matched concentration.

### ECHO — Of Errors and Echoes: Responsibility-Aware Credit Assignment for Tool-Use Agents ([arXiv:2610.16027](https://arxiv.org/abs/2610.16027), 2026) (new, evening 2026-12-28; routed from tool-use-training.md)

- **Takeaway:** "An observed error may be inherited from an earlier decision, while
  multiple responsible decisions may share the same downstream consequence or
  participate in later recovery." ECHO separates responsibility identification from
  credit allocation: "a frozen judge combines retrospective trajectory analysis with
  decision-time assessment from the policy-visible prefix to distinguish newly
  introduced errors, inherited consequences, missed corrections, and successful
  corrections"; it then "counts shared downstream consequences once across responsible
  decisions and constrains rewards for repairing self-induced errors through
  source-funded recovery, producing bounded action-level supervision alongside
  terminal supervision." On six tool-use benchmarks at both 4B and 8B it shows "strong
  and consistent improvements over the compared baselines, with ECHO achieving the
  highest score on five of six benchmarks at each scale."
- **Applies to us?** Partially — the four-way responsibility taxonomy (new / inherited
  / missed-correction / successful-correction) is the finest-grained published
  decomposition of our deterministic single-check failure mode, the count-shared-
  consequences-once rule is the multi-decision form of DARS's dependency discount, and
  source-funded recovery (repairing a self-induced error earns less than fresh
  progress) is the executable anti-inaction anchor our pc composite lacks. But the
  identifier is a frozen LLM judge reading the policy-visible prefix — the
  HCAPO/FocalRL constraint-ruling family — so the published form needs the standing
  ruling; our assertion state-diff could instantiate the taxonomy without the judge.
  4B/8B tool-use evidence, parameterization unstated in the abstract, 29 pages.

### PEARL — Process-Experience Aware Reinforcement Learning for Multi-Turn Agents ([arXiv:2610.14636](https://arxiv.org/abs/2610.14636), 2026) (new, evening 2026-12-28)

- **Takeaway:** Local credit from paired continuations plus cross-trajectory pattern
  memory: "Given two continuations from the same history with different outcomes,
  PEARL locates their first divergence and builds a feature representation of each
  branch's local decision. It clusters these decision features in recent failure and
  success memories to identify recurring local patterns." Using that pattern memory it
  "selectively strengthens negative advantages at lower-reward decisions, while leaving
  positive advantages and the base policy optimizer unchanged." On AppWorld it
  "improves over ARPO on Normal and Challenge tasks at both 4B and 8B scales"; on
  ALFWorld it "achieves 97.9% mean success at 4B, 2.7 points above the strongest
  baseline"; ablations of shaping location, success-bank filtering, and memory window
  "support the value of selective, recurring-pattern-based updates."
- **Applies to us?** Partially — the first-divergence pair is CreditBench's branch
  contrast turned into a training signal, and the recurring-pattern memory adds what
  every per-group scheme in this note lacks: failure *patterns* aggregated across
  tasks, which is exactly our repeated-failure families (the same construct family
  failing across stages). The asymmetry (strengthen negative advantages only) is the
  inverse of Clip-Higher and prices as an entropy risk on a stack already decaying
  0.46 → 0.31. Caveats: the decision-feature representation is a learned component
  (clustering over own rollouts — no teacher, but a new trained piece needing the
  same ruling as a critic), binary rewards, ALFWorld/AppWorld domains, positive
  advantages untouched means breadth gains must come from elsewhere.

### OMA — Outcome-Mass Alignment: Controlling Length-Dependent Trajectory Influence in Multi-Turn LLM Agent Reinforcement Learning ([arXiv:2611.16816](https://arxiv.org/abs/2611.16816), 2026) (new, evening 2026-12-28)

- **Takeaway:** Names an accounting layer the stepwise-GRPO literature skips:
  "stepwise group-relative training for multi-turn LLM agents materializes each source
  trajectory into multiple response rows and valid tokens," and this expansion creates
  "an outer-accounting problem distinct from within-trajectory credit assignment:
  row-based outcome statistics can count one episode outcome multiple times, while
  token-level reduction can assign unequal aggregate objective mass across
  trajectories" — "outcome-statistics multiplicity and objective-mass imbalance." OMA
  makes both choices explicit: "Outcome Alignment computes outcome statistics over
  unique source trajectories, while Mass Alignment controls aggregate objective mass
  after within-trajectory aggregation of optimizer-native token objectives," and
  "neither redesigns the base optimizer's credit assignment, importance ratios, or
  clipping." On matched ALFWorld GRPO comparisons at two model scales — "where failed
  trajectories typically expand much more than successful ones" — OMA improves
  matched-horizon endpoint success by 7.0-9.4 percentage points; ordinary WebShop
  shows "weak or reversed expansion-outcome coupling and correspondingly mixed
  effects," and components are separable and GiGPO/GSPO-compatible.
- **Applies to us?** Strongly — the first paper to audit the accounting our own data
  model creates: our trainer materializes multi-turn episodes into per-turn response
  rows, so a failed 25-turn episode can carry up to 25× the outcome-statistics weight
  and more aggregate objective mass (longer, more tokens) than a passing one — an
  unlogged confounder behind every pc-shaping and zero-advantage-filter readout we
  have ever taken. The audit is free (the row → source-trajectory mapping is in the
  rollout logs) and the fix is config-level. Caveats: ALFWorld-strong / WebShop-mixed
  means the effect is expansion-coupling-dependent, three authors, 18 pages; read the
  accounting equations before adopting.

### PAC — Proximal Actor-Critic ([arXiv:2612.10857](https://arxiv.org/abs/2612.10857), 2026) (new, evening 2026-12-28; routed from tool-use-training.md)

- **Takeaway:** Revives the learned-critic pole: "actor-critic methods address credit
  assignment via a learned value model, [but] critics are largely abandoned in LLM RL
  because they are difficult to train reliably and rarely justify their cost." Two
  root causes: "squared-error regression conflicts with cross-entropy pretraining,
  failing to leverage pretrained representations, and under proximal policy updates,
  small value drift is buried in large return variance, corrupting the critic online."
  PAC "pairs a pretraining-aligned binary cross-entropy objective with proximal online
  critic regularization," which "reduces in closed form to value-space smoothing,
  suppressing return noise without letting estimation errors compound." "Changing only
  a few lines of code at zero overhead over PPO, PAC scales critics reliably from 0.6B
  to 32B," and "on multi-turn search, PAC accelerates training over GRPO with up to
  3.7× higher sample efficiency and 2.4× end-to-end wall-clock speedup," improving
  accuracy "+3.3 points in-distribution and +7.4 points zero-shot out-of-distribution
  while generating 3.1× fewer tokens and 26% fewer tool calls" — gains the authors
  attribute to bootstrapping on a pretraining-aligned critic introducing "a favorable
  bias that we hypothesize stems from pretrained prior regularization against reward
  misspecification."
- **Applies to us?** Partially — the strongest published challenge to the critic-free
  consensus at our exact pain point (long-horizon multi-turn tool use), and the named
  PPO-side fallback should the GRPO turn-level rework stall (Turn-PPO's "PPO is more
  robust than GRPO" claim made practical: two diagnosed failure causes and their
  fixes). The bootstrapping-bias reading (critic as prior-regularization against
  reward misspecification) is directly relevant to our misaligned-pc risk. But it is a
  new trained component in the loop (the VETTA ruling family: a critic on the policy's
  own rollouts), PPO-based, search-agent domains, scale/LoRA unstated in the abstract;
  the critic regularization form needs the full text before any ruling.

### SLCA-GRPO — Segment-Locked Credit Assignment for Tool-Calling RL ([arXiv:2609.29050](https://arxiv.org/abs/2609.29050), 2026) (new, overnight 2026-12-29; routed from tool-use-training.md)

- **Takeaway:** Tool-calling rollouts interleave "structured tool invocations with
  user-facing natural language summaries," and GRPO's indiscriminate broadcast of a
  "homogeneous trajectory-level scalar advantage to all tokens" lets "gradient noise
  from summary generation leak into tool-decision tokens, causing cross-segment
  credit misattribution and brittle optimization." SLCA "decouples advantage
  estimation at the structural segment level within a single group of rollouts,
  without requiring additional rollouts from intermediate states" and — supported by
  Hierarchical Rewards (HierR) — "routes execution advantages to tool tokens and
  preference advantages to summary tokens, eliminating advantage contamination (the
  dominant cross-segment credit misattribution channel) within each policy update,"
  with a Schema-Guided LLM Simulator (SGLS) as training infrastructure. On a 7B
  backbone it "accelerates convergence and outperforms standard GRPO, ToolPO, and
  RLTR by +2.53 pp on in-domain evaluation, +1.36 pp on the Berkeley Function-Calling
  Leaderboard (BFCL), and +9.15 pp on τ²-Bench under the same training budgets,
  achieving higher accuracy with reduced tool redundancy and costs."
- **Applies to us?** Applies — the segment-locked split is the published instance
  this note's tool-token credit-geometry cluster (TACA's tool-token imbalance,
  DelTA's formatting-token dilution, EGPO's centered action scores in
  tool-use-training.md) diagnosed without: our rollouts are exactly heterogeneous
  (tool-call JSON vs natural-language turns), so summary-turn gradient noise does
  leak onto decision tokens under our uniform broadcast. Two design datapoints: the
  split happens inside one rollout group (no branching, no extra rollouts — our
  16-rollout groups unchanged), and the summary-token channel is routed a
  *preference* advantage — its reward source is unspecified in the abstract and joins
  the full-text queue (an LLM-judged preference component would be the standing
  ruling family; an execution-scored one is clean). As magnitude routing it must
  still clear the uniform-spreading control (arXiv:2609.02417) at matched
  concentration. Caveats: 7B, parameterization unstated, SGLS simulator
  infrastructure we do not need (our deterministic mock world), ten authors,
  41 pages.

### IAPO — Influence-Aware Policy Optimization for Credit Assignment in Multi-Turn Service Agents ([arXiv:2608.24588](https://arxiv.org/abs/2608.24588), 2026; rev. v3 2026-12-12) (new, overnight 2026-12-29; routed from tool-use-training.md)

- **Takeaway:** "Relevant task information often unfolds over time rather than being
  fully specified at the initial prompt" — users clarify or revise goals while tool
  responses feed later decisions, so "a final reward alone cannot indicate which
  actions contributed to resolving the task." Where recent methods use "comparative
  evidence from other trajectories or resampled continuations, or on separately
  constructed step-level learning signals," IAPO reads what the completed rollout
  already records: each rollout becomes "a typed influence-dependency graph over
  trainable agent actions, with user and tool observations serving as evidence," and
  "support-use and failed-use structure" becomes routing weights that "redistribute
  the same trajectory-level advantage." Qwen3-4B/8B "demonstrate superior performance
  over multi-turn RL baselines across three service-agent benchmarks: τ²-Bench,
  UserBench, and AgentChangeBench," with BFCL-v4 Multi-Turn confirming the gains "do
  not compromise multi-turn function-calling performance."
- **Applies to us?** Applies — the nearest published cousin of the #E087 gate's
  assertion-state-diff marking: the graph is built from the trajectory's own recorded
  evidence (no judge and no extra rollouts in the abstract's description), the
  redistribution routes weights over the *same* trajectory-level advantage (the
  RLPgR/TACE sign-preserving family rather than additive shaping), and its evidence
  nodes are tool observations (our reads) and user turns (the carrier allusion
  surface) — support-use vs failed-use routing is GCA's sub-outcome correction in
  graph form, at our model class. Caveats: no headline numbers in the abstract,
  service-agent benchmarks with simulated users rather than deterministic assertion
  suites, parameterization/LoRA unstated, and the graph-construction procedure (edge
  typing, whether an LLM pass builds it) is the full-text read before any transplant.

### TRACE (self-guidance) — One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance ([arXiv:2612.14890](https://arxiv.org/abs/2612.14890), 2026; AAAI 2027) (new, overnight 2026-12-29)

⚠️ Acronym collision, now four-way: this TRACE (trajectory shaping via in-context
self-guidance) is unrelated to the turn-level-credit TRACE (arXiv:2607.13988, entry
above), the capability-targeted-training TRACE (arXiv:2604.05336,
synthetic-data-and-environments.md), and the contamination-effects TRACE
(arXiv:2612.13256, benchmarks-and-eval-methodology.md) — cite by arXiv ID, never by
acronym alone.

- **Takeaway:** "When all rollouts for a prompt fail and receive the same reward,
  GRPO assigns each trajectory zero relative advantage" — the all-fail dead zone.
  TRACE's repair is rollout-side and teacher-free: on selected training trajectories
  "the policy uses its own drafts to refine its actions, so TRACE needs no teacher or
  reference solution," and "GRPO uses the reward from the completed trajectory to
  train the policy only on the actions it took." The draft-refine loop shrinks the
  all-fail share ("about 25% of prompts yielded only failed trajectories near step
  150 under TRACE, compared with 40% under GRPO" in one FrozenLake run) and pays for
  its own drafting time (+9.2 points validation after one hour, five seeds). At
  evaluation "the agent acts directly in a single pass." Final success over GRPO:
  +12.8 percentage points on FrozenLake, 7.5-12.5 across the four BFCL v4 splits,
  and 12.5-15.0 across the three τ²-Bench domains.
- **Applies to us?** Strongly — a constraint-clean all-fail repair in the never-pass
  pool's exact shape: the policy's own drafts act as in-context guidance (the
  NuRL/SAGE self-hint family the hint ruling granted), the drafts stay out of the
  loss ("trains the policy only on the actions it took"), and the eval surface is
  unchanged (single pass, no drafts). It de-zeroes all-fail groups by manufacturing
  better rollouts rather than filtering, resampling, or replaying — a fifth operation
  beside filter (DAPO), pre-generation selection (TSC), posterior banding (RIDGE),
  and replayed own groups (POPO) — and our deterministic world runs it at zero
  environment cost. τ²-Bench domains are our benchmark family. Caveats: the
  draft-refine selection rule and loss accounting need the full text (what "selected
  training trajectories" means; whether the final actions are on-policy
  draft-conditioned), no partial-credit composite in any domain, scales unstated in
  the abstract, two authors.

### RICA — Retrospectively Informed Credit Attribution for Agentic Reinforcement Learning ([arXiv:2612.42666](https://arxiv.org/abs/2612.42666), 2026) (new, overnight 2026-12-29)

- **Takeaway:** On-policy self-distillation "provides denser feedback by rescoring
  student actions under privileged context such as task skills," but "teacher
  preference alone does not establish whether an action advanced the task." RICA
  "learns from past outcomes when to trust local teacher-student signals":
  "RetroBank fits a compact sequence model to recent successful and failed
  trajectories," "forward-backward smoothing estimates turn-level credit" from a
  completed trajectory and its outcome, and "CreditLens then measures each decision
  token's influence on that same credit estimate through exact local posterior
  reweighting"; the resulting weights "scale policy advantages while preserving their
  sign, requiring no intermediate labels or extra rollouts." On ALFWorld, WebShop,
  and SearchQA across Qwen3-4B and Qwen3-8B it "improves over GRPO and strong
  self-distillation baselines, reaching 79.7% ALFWorld success (+11.5 points over
  GRPO) and 88.2 WebShop Score at 8B," with 4B ablations showing "gains from outcome
  calibration, terminal conditioning, and token weighting."
- **Applies to us?** Partially — the outcome-gating idea is the piece this note's
  privileged-signal entries lack (AgentOPSD, CrEST, iStar trust their teacher signal
  everywhere; RICA learns *when* to trust it from realized outcomes — ADRS's
  return-association gate, fitted to the policy's own bank instead of a teacher
  gate), and the RetroBank + forward-backward smoothing estimator is a
  sign-preserving, marking-free turn-credit route at our model class. But the core
  signal is OPSD's privileged-context rescoring — the constraint-banned pole needing
  the standing ruling — so as published it is not buildable here; the clean fragment
  is the retrospective own-outcome bank and the outcome-conditioned trust gate,
  which could gate any legal step-credit arm (DARS's annotation trust, SCPO's
  sibling matching) without touching its signal. Caveats: privileged context is
  teacher-shaped "task skills," binary-success domains, the RetroBank fitting
  details and CreditLens reweighting join the full-text queue, nine authors.

### The Fidelity-Resolution Principle: When Fine-Grained Credit Helps or Hurts Reinforcement Learning ([arXiv:2612.24328](https://arxiv.org/abs/2612.24328), 2026) (new, midday 2026-12-29)

- **Takeaway:** Fine-grained credit "assum[es] denser feedback accelerates
  learning," but "this advantage depends on the fidelity of the value estimator at
  the resolution of credit assignment, and no universal accuracy threshold
  determines when finer credit helps." In controlled MDPs "the advantage of
  localized credit reverses as transition-value fidelity ρ_ΔV decreases; at
  ρ_ΔV = 0.05 it is significantly worse than critic-free outcome-level training in
  all eight environments" — with two error properties, not correlation, governing
  the reversal: persistence ("errors fixed throughout training do not average away
  and can bias the gradient") and structure ("errors shared across states the
  estimator treats alike nearly double the fidelity fine-grained credit needs to
  pay off," ρ_ΔV ≈ 0.39 → 0.77). Using the GAE parameter λ as the resolution dial,
  "the optimal λ shifts toward coarser credit as fidelity decreases in all eight
  environments." On mathematical reasoning, "a learned critic with state-value
  correlation 0.52 reaches a transition-value correlation of only 0.106," below the
  crossover range; broad Monte Carlo branching "needs 3.2-29.7 times as many
  interactions as critic-free training" in stochastic tabular worlds. Rule:
  "credit resolution should not exceed the fidelity the estimator can support at
  that resolution."
- **Applies to us?** Strongly — the theory paper the turn-level menu lacked, and
  the missing explanation for the uniform-spreading control (arXiv:2609.02417,
  lora-peft-for-rl.md): uniform spreading wins there because it is the
  coarse-credit default that stays safe when fidelity at resolution is low, and any
  per-turn/step-credit arm (#E087's family, exp090's live channel) is a bet that
  its marker's fidelity clears the crossover at the resolution it assigns credit.
  The offline gate's marking-fidelity readout (98.2% fidelity, 62.7% sign-flip
  share) is exactly the ρ_ΔV-style pre-flight this law prescribes — fidelity at
  the assigned resolution, not aggregate accuracy, decides whether fine-grained
  credit beats outcome-level — and the persistence/structure split warns that a
  marker whose errors are systematic (shared assertion handlers across construct
  families) needs roughly double the fidelity of one with independent errors. It
  also reads FOLIA's early-turn noise finding as the fidelity-starved regime, and
  its coarser-is-safer shift is the prior against any token-level reweighting arm
  (ARG/DelTA family) whose tagger fidelity is unmeasured. Caveats: controlled MDPs
  plus math reasoning (no multi-turn tool agents), five authors, and the GAE/λ
  framing assumes a critic-family estimator our critic-free stack approximates via
  marking — how ρ_ΔV is measured outside its controlled MDPs joins the full-text
  queue.

### ProCAP — Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning ([arXiv:2611.37624](https://arxiv.org/abs/2611.37624), 2026) (new, midday 2026-12-29)

- **Takeaway:** Turn-level process rewards "reduc[e] each turn to a single score
  or label," blurring "a fundamental distinction: an action can advance a subgoal
  while simultaneously violating core task requirements." ProCAP decomposes
  turn-level credit into "multidimensional behavioral assessment" over three
  "separate, non-exclusive dimensions" — Compliance with task constraints,
  Adaptation to available information, and Progress beyond the current state —
  operationalized by "a frozen LLM judge that assigns categorical turn-level
  labels" paired "with programmatic checks for execution errors and repeated
  failures," aggregated by "an explicit attribution layer" into "bounded turn
  credits, directly capping credit whenever Compliance or execution fails," and
  combined with GRPO's outcome advantages. "Across AppWorld, ClawGym, and
  PinchBench at 4B and 9B scales, ProCAP yields consistent gains, outperforming
  GRPO by 4.1 and 9.9 points and the strongest process-reward baseline by 5.9 and
  5.4 points in overall average score."
- **Applies to us?** Applies — the restraint-vs-completion coupling made
  estimator-side at our model class: the Compliance dimension carries its own cap
  (a violating turn cannot buy back credit with progress), the multidimensional
  form of the binary history-level violation penalty #E076 tests and a published
  answer to AF-OPD's mixed-failure-group question (compliance failures are capped
  rather than averaged into the group signal). The Adaptation dimension is the
  carrier-read axis (did the turn use the information that decided the task) —
  GCA's sub-outcome correction in judge form — and the Progress dimension is
  SCPO's new-progress credit as one axis among three rather than the whole signal.
  Constraint split as usual: the frozen-judge labeling is the HCAPO/ECHO
  standing-ruling family, while the programmatic execution-error/repeated-failure
  checks and the bounded capped aggregation are executable, and our assertion
  state-diff could instantiate all three dimensions without the judge. Caveats:
  the hard cap is DARS's λ=∞ caution moved to the compliance axis (its own sweep
  found soft attenuation beating hard masking on the dependency axis — the cap's
  hardness is a pre-register, not a default), judge-labeled compliance on
  AppWorld-family benchmarks, parameterization unstated in the abstract, six
  authors, and the attribution-layer aggregation equations join the full-text
  queue.

### FinBACE — Branch-Aware Credit Assignment for Evidence Seeking in Financial Risk Investigations ([arXiv:2612.32824](https://arxiv.org/abs/2612.32824), 2026; NeurIPS 2026 Agenthon Workshop) (new, evening 2026-12-29)

- **Takeaway:** "Financial risk investigations require an agent to request missing
  evidence and stop when further requests are no longer needed. Grouped
  reinforcement learning can lose corrective feedback for these decisions: when
  all sampled responses choose the wrong ask-or-stop branch and receive the same
  reward, their centered reward advantages vanish." FinBACE is "a branch-aware
  credit estimator that compares question quality among eligible CONTINUE
  responses and adds bounded negative credit to all-wrong groups after native
  advantage estimation," reusing "existing task scores and labels without
  additional judge calls, a learned critic, or extra rollouts." On offline
  financial expert trajectories it "restores stopping under GRPO," and "an
  independent GRPO experiment on the public RealMedConv test set reproduces
  stopping recovery with similar conditional question-quality scores."
- **Applies to us?** Applies — a finance-domain instance of the all-wrong-group
  failure with the ask-or-stop decision structure our carrier tasks carry (read
  the next channel vs move on vs stop), repaired estimator-side. Three
  transfers. (a) The estimator shape — bounded negative credit added *after*
  native advantage estimation, keyed on existing branch labels — is a sixth
  de-zeroing operation beside filter (DAPO), pre-generation selection (TSC),
  posterior banding (RIDGE), replayed own groups (POPO), and rollout-side
  self-guidance (TRACE): it neither resamples, filters, replays, nor conditions,
  and it sits in the RLPgR/TACE/ARG bounded sign-preserving family (added to the
  native advantage rather than replacing it, so ordering among mixed groups is
  untouched). (b) The within-branch contrast — compare question quality only
  among eligible CONTINUE responses — is GCA's sub-outcome correction with the
  sub-outcome being the branch decision itself: a config-level way to pay
  read-quality credit inside all-wrong groups without promoting any failure
  above a success. (c) "Restores stopping under GRPO" is the estimator-side
  stopping datapoint the restraint axis lacked (reward-design.md's restraint
  gap): the stop decision lost under outcome-only grouping — the
  abstention-collapse mechanism (arXiv:2608.00301) — recovered by credit rather
  than penalty redesign, and constraint-clean as published (no judge, no critic,
  no extra rollouts; branch labels are the whole signal). Caveats: workshop
  poster, abstract-level verification, model scale and parameterization
  unstated, the primary arm trains offline on expert trajectories (a replay
  regime, not our online rollouts), RealMedConv is a cross-domain
  (medical-conversation) reproduction, and there is no partial-credit composite.

### LPO — Linguistic-unit Policy Optimization, from the Ling-2.0 Technical Report ([arXiv:2510.22115](https://arxiv.org/abs/2510.22115), 2025; Ling Team, Inclusion AI; routed lead — the Ling/Ring 2.6 credit-assignment half) (new, 2026-12-30)

- **Takeaway:** A policy-gradient variant that "perform[s] importance sampling
  and clipping at the sentence level, defining a linguistic sentence as the
  fundamental action unit for policy updates" — sentences are "segmented by
  common pause punctuation marks after detokenization," each sentence's
  importance ratio is the exponentiated per-token mean of log π_θ/π_θ_old
  "applied uniformly to all tokens in that sentence," advantages stay
  GRPO-style group-relative with token-length normalization, and ratios are
  clipped "within [1−ε, 1+ε]... preventing unstable updates while preserving
  finer granularity than whole-sequence clipping. In our training setting,
  ε=0.03." The design claim: this "aligns the optimization step with the
  natural semantic boundaries of reasoning, resolving the mismatch in
  granularity found in conventional token-level and sequence-level methods."
  Empirically LPO "delivers smoother reward curves and markedly greater
  stability than GRPO, GSPO, and the GSPO (Token Mean) variant," "avoids
  plateaus and collapse, converges faster, and generalizes better," and
  reaches "substantially higher accuracy" on AIME 2025; the report's summary
  bullet claims "around 10% improvements on complex reasoning benchmarks
  compared to token-level and sequence-level baselines." The Ling/Ring 2.6
  report carries it forward as the token-efficiency stack's credit-assignment
  half: "LPO shifts optimization from token-level actions to semantically
  coherent linguistic units, improving credit assignment and reducing wasteful
  repetition." (Mechanism from the report's HTML full text, §4.2.2; no
  standalone methods paper exists.)
- **Applies to us?** Partially — the missing middle point of the trust-ratio
  granularity dial this note's estimator menu spans: token-level ratios (our
  per-token rows), sentence-level (LPO), prefix-level (EPIC's exact-KL trust
  region), sequence-level (GSPO). The mechanism is constraint-clean and free —
  punctuation segmentation, ratios from logprobs the trainer already records,
  no teacher, no judge, no extra rollouts — and the tight ε=0.03 sentence clip
  is a trust-region shape readable against our divergence-based anchor
  (per-sentence ratios held near on-policy). Two boundaries keep it from
  direct transplant: the sentence is not our natural decision unit — our
  decisions sit at tool-call and turn boundaries (TARA's same-turn
  normalization and SLCA's segment locking are the closer analogues), so LPO
  would split *inside* our response rows — and the honest A/B is
  sentence-level sub-segmentation against uniform within-turn propagation
  (the arXiv:2609.02417 bar). Evidence is single-turn reasoning on 16B-1T MoE
  inside the family's Evo-CoT composite reward; vendor-self-reported, no LoRA,
  no partial credit, no multi-turn episodes.

### MCPO — Margin-Guided Token Credit for Reinforcement Learning with Verifiable Rewards ([arXiv:2611.14015](https://arxiv.org/abs/2611.14015), 2026) (new, 2026-12-30; routed from lora-peft-for-rl.md's leftovers)

- **Takeaway:** In RLVR "GRPO passes [the] reward to every token of the
  solution in equal measure"; MCPO instead places "the credit where the model
  hesitated." Hesitation is the top-2 margin M = p_1 − p_2 of the policy's
  next-token distribution, "map[ped] to a score with two fixed thresholds,"
  with each solution's advantage spread over its tokens "so the mean stays
  unchanged." The margin is "read from a forward pass the trainer already
  performs, so the method needs no extra model evaluation and no batch
  statistics." Training MiniCPM5-2B-Base with LoRA for 200 steps on 2,048
  DAPO-Math problems, evaluated on six competition-math benchmarks: MCPO
  "beats an unmodified GRPO baseline for all five data seeds, by 6.55 points
  of macro avg@32 on average (95% CI [4.1, 9.0]), and a Qwen3-4B-Base
  replication improves for all three seeds (+4.75)"; "the gain is largest on
  problems that GRPO solves only some of the time and grows with k in pass@k,
  reaching 13.8 points at pass@32." The abstract's own boundary: "MCPO models
  also write two to three times longer answers, and runs that write longer
  score higher; our experiments do not separate the two effects."
- **Applies to us?** Applies — the token-reweighting menu's (ARG/DelTA/TACE)
  newest member and its only self-supervised one: no frozen tagger (ARG), no
  fitted discriminator (DelTA), no marker at all, so there is no marking
  fidelity to audit (the Fidelity-Resolution gate is satisfied by
  construction); the top-2 margin is already computed per token by our
  trainer. Three datapoints are load-bearing: gains concentrate on
  sometimes-solved problems (our informative band); they grow with pass@k (the
  breadth-positive exception in a menu whose other members sharpen — ARG
  amplifies reference KL); and the low-margin token is the forking token
  (arXiv:2506.01939's ~20% signal-carrying positions), making MCPO the
  credit-assignment cousin of forking-token masking. Mean-preserving
  per-solution spreading puts it in TACE's S2 mass-conservation family.
  Pre-registrations for any local A/B: a matched-length control (the
  unseparated 2-3× length confound), the uniform-spreading control, and the
  multi-turn question — whether within-turn margin spreading buys anything
  over uniform propagation in 25-turn episodes. Caveats: single-turn
  competition math, sub-2B primary arm with a 4B-Base three-seed replication,
  four authors, abstract-level verification.

### PREVENT — Preventing Premature Handoff in Service Agents ([arXiv:2612.45922](https://arxiv.org/abs/2612.45922), 2026; WSDM 2027 short) (new, 2026-12-30; fresh-GRPO-sweep find)

- **Takeaway:** Service agents "often hand off to a human without checking
  whether the user's request (plan A) can be revised to plan B, a possible
  alternative that the agent may discover by asking the user or checking
  records." PREVENT-Bench repurposes τ²-bench "to require agents to obtain
  necessary information for plan B" — under which "the resolved requests of
  Qwen3.5-9B fall from 84% on τ²-bench to 22%." As a training objective the
  setting is degenerate ("successful trajectories are scarce, and dialogue-level
  rewards do not identify the turn responsible for premature handoffs"), so
  PREVENT-Hint "branches failed dialogues at the premature decision turn with
  a hint to gather information first, and learns from the reward difference
  and hint-guided self-distillation." It "improves avg pass^k from 0.8 to
  41.8, compared with 27.2 for GRPO, while reducing premature handoffs and
  preserving performance on the original τ²-bench," plus higher scores on two
  out-of-domain benchmarks.
- **Applies to us?** Applies — the stop decision's rollout-side de-zeroing
  datapoint (FinBACE is the estimator-side one), and a seventh zero-variance
  operation composed of registered parts: branch at the deciding turn
  (CRR/FocalRL/PaRe state-restore family, free in our deterministic world), a
  diagnosis-shaped hint ("gather information first" — the granted hint arm's
  fact-not-answer gate, PATH-GRPO's teacher-chosen-turn placement), and
  reward-difference learning (the branch-contrast credit). The benchmark move
  is separately load-bearing for the twin design: repurposing the eval so
  plan-B information must be *obtained* shows a policy passing the original
  eval (84%) collapsing on the obtain-the-info variant (22%) — the
  premature-completion readout our restraint gains should pre-register (does
  any restraint gain come from stopping before exhausting the readable
  channels?). Constraint split: the hint-guided self-distillation half is the
  banned OPSD pole as published; the branch + reward-difference half and the
  bench repurposing are legal. Caveats: 5-page short paper, Qwen3.5-9B,
  user-simulator dialogues (our loop is user-free), hint-placement rule and
  loss accounting unstated in the abstract, pass^k readout, single benchmark
  family.

### ReflectPO — Reflection-Guided Policy Optimization for Long-Horizon LLM Agents ([arXiv:2610.30933](https://arxiv.org/abs/2610.30933), 2026) (new, midday 2026-12-30; routed credit half)

- **Takeaway:** "Early execution errors affect subsequent interaction
  histories and environmental states, and their effects accumulate along the
  decision chain." ReflectPO is "a reinforcement learning framework for
  autonomous error recovery in long-horizon tasks" whose credit half —
  Tree-Structured Credit Assignment — "organize[s] sampled trajectories into
  trees" and assigns "action-level credit using parent–child reward
  differences and recovery gains." Over "two long-horizon tool-use
  benchmarks" it "outperforms multiple existing baselines in most domains"
  and "achieves the best overall performance on average," with analyses
  showing it "effectively improves agents' ability to recognize their own
  deviations, recover from erroneous states, and continue making progress
  toward task completion." (The rollout half — Reflection-Guided Sampling,
  which uses "branch differences and repeated visits in interaction
  trajectories to construct hints for error recovery" — is registered
  compact in [tool-use-training.md](tool-use-training.md), which owns the
  recovery cluster.)
- **Applies to us?** Applies — the branch-contrast family's tree-native
  member, and the first published credit term we have seen that pays a
  decision for *recovering* from an erroneous state. Three transfers: the
  tree is built from the policy's own sampled rollouts (branch differences
  and repeated visits — no teacher, no judge, constraint-clean in shape);
  the parent–child reward difference is CRR's counterfactual return contrast
  computed inside an already-sampled tree rather than through fresh forks
  (the cheap variant our deterministic world makes nearly free — fork
  overhead was CRR's break-even axis); and the recovery-gain term is ECHO's
  successful-correction class computed from reward differences instead of a
  judge — our assertion state-diff marks recovery transitions (a repaired
  predicate re-verified) deterministically, so the credit channel is
  executable end-to-end. "Repeated visits" is the same observation-hashing
  primitive anchor-state grouping needs, supplied densely by a deterministic
  mock world's shared prefixes. Caveats: benchmarks unnamed in the abstract,
  scale, LoRA-vs-full, and reward shape unstated, two authors,
  abstract-level verification, and the tree-construction and recovery-gain
  weighting rules join the full-text queue.

### GAPO — Group Adaptive Clipping Policy Optimization ([arXiv:2609.00444](https://arxiv.org/abs/2609.00444), 2026; EMNLP 2026) (new, midday 2026-12-30; fresh-GRPO sweep find)

⚠️ Near-collision: this GAPO (group adaptive clipping) is unrelated to the
GAIPO recorded in reward-design.md's gaps (arXiv:2612.40728, discrete-verifier
sign with preference-RM magnitude scaling) — cite by arXiv ID, never by
acronym alone.

- **Takeaway:** RLVR's group-relative trainers "typically use a fixed
  importance-sampling (IS) ratio clipping boundary across all rollouts," so
  "rare correct rollouts on harder problems and abundant correct rollouts on
  easier problems are clipped at comparable rates, despite contributing very
  different learning signals": "rollouts with low group success exhibit
  larger IS ratios and carry stronger gradient signal for exploration and
  solving new problems, yet are disproportionately suppressed by fixed
  clipping." GAPO "adapts the clipping boundary to the rollout advantage,"
  motivated by "a reverse-KL trust-region perspective, which suggests that
  rollouts with larger learning signal should receive proportionally greater
  update headroom"; it "requires no reward shaping and preserves the standard
  PPO/GSPO surrogate while adapting only the clipping threshold." Across
  Qwen and Llama models it "consistently improves both Pass@1 and Pass@k over
  fixed clipping and advantage-shaping baselines on math reasoning and coding
  benchmarks where the pass rates by the base model are relatively low."
- **Applies to us?** Applies — the clip-surface member keyed on exactly the
  quantity our never-pass band maximizes: a rare correct rollout on a hard
  task arrives with a large IS ratio (the policy moved far to produce it),
  and fixed clipping suppresses precisely that gradient — the estimator-side
  mechanism behind the ~1/p visit law (arXiv:2612.11691) and the
  pass@k-inversion erosion warning, and the complement of registered
  clip-family members: Clip-Higher (token-probability-keyed, DAPO), PAR
  (advantage-sign-keyed loss weighting), EPPO's task-entropy-keyed bound
  (arXiv:2607.07178, small-model-capacity.md), and KPop's
  probability-heteroscedastic masking. GAPO keys the trust region itself on
  rollout-level learning signal — a config-level dial that composes with our
  divergence-based anchor and touches neither reward nor data. Reads against
  two standing rules: the clip-parameter entropy coupling (arXiv:2509.26114)
  makes the entropy trajectory the paired readout, and the binary-pass-keyed
  filter stays untouched. Caveats: math/coding domains (no multi-turn
  agents), single-turn Pass@k at low base pass rates, four authors,
  abstract-level verification.

### Cliff — Learning Process Rewards from the First Mistake ([arXiv:2609.02817](https://arxiv.org/abs/2609.02817), 2026) (new, midday 2026-12-30; verifiable-reward sweep find)

- **Takeaway:** RLVR's "coarse outcome rewards" give "limited guidance on
  intermediate reasoning processes," while process-reward modeling and
  on-policy distillation "introduce additional constraints" (a specialized
  reward model; "identical reasoning patterns between teacher and student").
  Cliff's premise: "once a reasoning process first goes wrong, evaluating the
  subsequent reasoning provides limited additional information, as it is
  already conditioned on an invalid prefix." It "utilizes an off-the-shelf
  LLM as a teacher to identify the first mistake in each rollout," which
  decomposes the rollout "into two parts: a correct prefix and an incorrect
  suffix," then "converts this signal into token-level advantages, assigning
  positive advantages for the correct prefix and negative feedback
  afterward." Across "12 different scenarios" it "consistently improves
  reasoning performance, outperforming on-policy distillation by 15% and
  standard GRPO by 7%, even with teachers of modest capability."
- **Applies to us?** Partially — the first-fault-boundary pole of the
  step-credit menu, and the published answer to the collapse
  reward-design.md documents from DARS's own ablation: the graph-free
  first-error *prefix* credit (positive prefix pay, no negative tail)
  collapsed Search-R1 to 0% ("96% of trajectories never commit an answer")
  and cost WebShop 42 points — the inaction trap — while Cliff's sign-split
  keeps post-fault searching costly, the missing half. The boundary premise
  is also a resolution-principle argument: credit after the first fault can
  be coarse (a uniform negative suffix) because the suffix is conditioned on
  an invalid prefix — the Fidelity-Resolution coarser-is-safer shift applied
  to the fault side. Constraint split as usual: the marking teacher is an
  off-the-shelf LLM (the Math-Shepherd ruling family — banned core as
  published), but the boundary is executable in our deterministic world (the
  assertion state-diff's first-invalidation event), which makes the
  sign-split form the constraint-clean transplant and an alternative repair
  shape for the refuted culprit-span penalty's failure family (temporal
  split at the first fault rather than token-class targeting). Caveats:
  math-reasoning scenarios (not multi-turn agents), relative deltas only,
  teacher-marking fidelity unmeasured (CreditBench's sign-at-77-79% caveat
  applies at the boundary even before magnitudes), abstract-level
  verification.

### AgentPRM — Process Reward Models for LLM Agents (arXiv:2502.10325, 2025) (seed)

- **Takeaway:** Actor-critic framework where step-level process reward targets are computed by
  Monte-Carlo rollouts resumed from mid-episode states; also proposes InversePRM (process rewards
  from demonstrations) and analyzes reward hacking and test-time scaling. Small 3B models trained
  this way outperform strong GPT-4o baselines on ALFWorld.
- **Applies to us?** Partially — MC-from-state is rollout-expensive but compatible: our
  deterministic mock world makes "resume from state s" cheap. Attractive if GiGPO-style grouping
  proves insufficient; another small-model-beats-frontier datapoint.

### SWEET-RL (arXiv:2503.15478, 2025) (seed)

- **Takeaway:** Multi-turn RL where a critic with access to training-time-only information (e.g.,
  hidden gold state) provides step-level rewards; Llama-3.1-8B matches or exceeds GPT-4o on
  collaborative benchmarks, +6% over prior SOTA multi-turn RL.
- **Applies to us?** Needs a ruling — an auxiliary trained critic scoring trajectories goes beyond
  "stronger models author/validate/filter tasks". The compliant fragment is the
  training-time-information concept: gold-state shaping from the mock world during training only,
  with eval unchanged.

### Agent-R1 — unified agentic-RL framework (arXiv:2511.14460, 2025) (seed)

- **Takeaway:** Modular framework whose core design point is step-level trajectory representation —
  each interaction step is the RL transition, with per-step context management — so token-level or
  step-level credit assignment can be plugged into the optimizer.
- **Applies to us?** As a checklist: storing per-turn boundaries plus observation hashes (the
  prerequisite for GiGPO/ARPO-style credit) is the enabling refactor of our rollout data model.

**Reward design and verifiable rewards for tool agents.**

### ToolRL (arXiv:2504.13958, 2025) (seed)

- **Takeaway:** Systematic study of reward design for tool-integrated RL under GRPO — reward type,
  scale, granularity, temporal dynamics. Fine-grained per-call format/correctness decomposition
  beats coarse answer-matching: +17% over base and +15% over SFT.
- **Applies to us?** Yes — split the partial-credit reward into per-check-type components with
  balanced scales rather than uniform check counting. (The seed pass also registered an unproven
  extension — balancing advantages by check polarity so restraint cannot be traded for completion —
  treat that as a pre-registered bet, not a citation.)

### VPR — Verifiable Process Rewards for Agentic Reasoning (arXiv:2605.10325, 2026) (new)

- **Takeaway:** Repurposes symbolic/algorithmic task oracles as action-level process verifiers
  providing dense rewards for intermediate actions, with oracle-guided state-group rollout and
  locally normalized optimization. VPR-trained Qwen3-4B outperforms outcome-reward GRPO and VinePPO
  across three training environments, and action-level supervision also improves over
  outcome-reward GRPO on τ²-bench tool use. Authors flag dependence on oracle availability and the
  difficulty of open-ended settings.
- **Applies to us?** Strongly — our 712-assertion check suite is a task oracle; per-assertion,
  turn-localized rewards are the direct analogue, and our structured mock world avoids their
  open-ended-environment caveat. Validates reward-side (vs advantage-side) fine-graining.

### RLVR for Small Search Agents (arXiv:2609.28765, 2026) (new)

- **Takeaway:** Tests the reason-over-search RLVR recipe at Qwen3.5-0.8B — GRPO with an interleaved
  Wikipedia-search tool on MuSiQue, varying only reward shape across three seeds each, evaluating
  every checkpoint held-out on a seven-benchmark suite. Best run: 0.352 average EM vs a 0.092
  untrained floor (3.8×), with no distillation anywhere in the loop. The sparse exact-match reward
  (Search-R1-faithful) is worst at every seed — even on exact match, the metric it directly
  optimizes. Conclusion: small-model RLVR needs its own reward-design study, not a scaled-down
  copy of a large-model recipe.
- **Applies to us?** Applies twice over: (a) pure-RL GRPO with tool loops works below our model
  scale without distillation; (b) reward shape is a first-class experimental variable — evidence
  for partial credit over sparse pass — and their 3-seed × 3-shape protocol is the template for our
  never-measured between-seed variance question.

### EigenData — From Self-Evolving Synthetic Data to Verifiable-Reward RL (arXiv:2601.22607, 2026) (new)

- **Takeaway:** End-to-end pipeline: a hierarchical multi-agent data engine synthesizes
  tool-grounded dialogues with executable per-instance checkers and improves itself via a
  closed-loop self-evolving process; on top, GRPO-style training with trajectory-level
  group-relative advantages and dynamic filtering (the user simulator is fine-tuned; the agent is
  not SFT-first). On τ²-bench the best model reaches 73.0% pass¹ on Airline and 98.3% on Telecom,
  matching or exceeding frontier models; RL yields consistent improvements beyond SFT.
- **Applies to us?** Strongly — this is our pipeline shape end-to-end: teacher-authored synthetic
  tasks + executable checkers + GRPO + dynamic filtering. Direct evidence the recipe scales to
  frontier-matching tool-agent behavior, and that RL beats SFT on top of it.

### Abstention as an Action Can Kill Both the Reward Gradient and the KL Anchor (arXiv:2608.00301, 2026) (new)

- **Takeaway:** Proves a collapse law for error-penalized RL (+1 correct / −λ wrong / 0 abstain):
  when abstention is a discrete action, a KL-anchored learner's reward gradient and the anchor's
  restoring force are throttled by the same gate-saturation factor and die together — the model
  drifts toward refusing everything while mean training reward rises toward zero like 1/t, so the
  curve reads as improvement while coverage collapses. Group normalization silently replaces every
  designed penalty with an effective penalty of 1, moving the learned threshold from λ/(1+λ) to
  1/2. Repair: train a mandatory confidence report with a strictly proper score plus a correctness
  reward, and abstain only at deployment by thresholding the report.
- **Applies to us?** Strongly — this names a mechanism behind our restraint-vs-completion
  trade-off (restraint data converting forbidden effects into omissions; restraint transferring
  while completion pays). It predicts our group-normalized partial credit is silently re-weighting
  the act/abstain boundary, and supplies a concrete reward-side fix to pre-register.

### Agentic Abstention: Do Agents Know When to Stop Instead of Act? (arXiv:2606.28733, 2026) (new)

- **Takeaway:** Defines agentic abstention as a sequential decision (answer / abstain / gather more
  information at each turn) and evaluates 13 LLM-as-agent systems plus 2 scaffolds on >28,000
  instructions across web shopping, terminal, and QA. The challenge is when, not whether: agents
  either never abstain or abstain only after many unnecessary interactions; the gap is largest
  where instructions appear feasible until the environment reveals otherwise; larger models
  sometimes abstain worse. CONVOLVE, a context-engineering method (no parameter updates), raises
  Llama-3.3-70B's timely recall from 26.7 to 57.4 on held-out WebShop (NeurIPS 2026).
- **Applies to us?** Partially — our carrier tasks are exactly the "appears feasible until the
  environment reveals otherwise" case. The timely-recall measurement frame is adoptable as a
  training-side restraint metric; CONVOLVE itself changes the eval surface (locked eval — any
  prompt-surface analogue is ruling-gated).

### Time-R1 (arXiv:2505.13508, 2025) (seed)

- **Takeaway:** Three-stage development at 3B: two RL stages driven by dynamic rule-based rewards —
  thresholds and rules that tighten as the model improves — build temporal understanding then
  prediction; a third capability (creative future generation) emerges without further fine-tuning.
  The 3B model outperforms models >200× larger, including a 671B-class reasoner, on future-event
  prediction and creative scenario generation.
- **Applies to us?** Yes — the template for the epoch-decoding ladder: dynamic rule-based rewards
  rather than a fixed partial-credit score; published at our scale, pure RL, exacting rule rewards.
  Design risk is micro-task → 25-turn-episode transfer; embed epoch fields inside mock tool outputs
  (the same surface as eval) rather than standalone QA rows.

**Multi-turn tool-use RL systems and recipes** — existence proofs that our regime is viable.

### Search-R1 (arXiv:2503.09516, 2025) (seed)

- **Takeaway:** Trains an LLM to interleave search tokens with step-by-step reasoning under
  PPO/GRPO variants with a simple exact-match outcome reward; its most-copied implementation detail
  is retrieved-token masking — search results enter the context but are excluded from the
  policy-gradient loss, reported as required for stable RL. +41% (Qwen2.5-7B) and +20% (3B) over
  RAG baselines across 7 QA datasets, from both base and instruct models.
- **Applies to us?** Directly — the same "tool result = prompt token, not trained token" structure:
  verify that environment observations are loss-masked in our trainer; if not, it is a one-line fix
  with outsized stability payoff. The 3B result is scale evidence.

### R1-Searcher (arXiv:2503.05592, 2025) (seed)

- **Takeaway:** Two-stage outcome-only RL — first reward correct format (invoking a search block at
  all), then retrieval-augmented answer correctness; no process reward model, no cold-start SFT.
  +48.2 HotpotQA, +21.7 2WikiMultiHopQA, +4.0 Bamboogle; beats GPT-4o-mini-based search pipelines,
  from Qwen2.5-3B base and instruct.
- **Applies to us?** Partially — our base already emits parseable tool calls, so the format stage
  is unnecessary (keep as a fallback recipe). The no-cold-start-at-3B finding supports the no-SFT
  constraint.

### ReSearch (arXiv:2503.19470, 2025) (seed)

- **Takeaway:** Treats search operations as integral parts of the reasoning chain — when/what to
  search is decided by thinking, results steer further thinking — trained by GRPO without
  supervised reasoning-step data; reflection and self-correction emerge from the RL itself.
  Qwen2.5-7B/32B, base and instruct; a single training dataset generalizes across multi-hop QA
  benchmarks (NeurIPS 2025).
- **Applies to us?** Conceptually — the same "tool call as reasoning step" framing. The
  single-dataset generalization result says task construct quality and coverage matter more than
  raw task count.

### ToRL (arXiv:2503.23383, 2025) (seed)

- **Takeaway:** Tool-integrated RL from base models without SFT — when to invoke a Python
  interpreter during math reasoning is learned purely from reward; emergent self-regulation
  (deleting ineffective code) and dynamic switching between computational and analytical modes.
  ToRL-7B reaches 43.3% on AIME 24: +14 over RL without tools and +17 over the best prior
  tool-integrated reasoning model.
- **Applies to us?** Yes — direct evidence that multi-turn tool-use policies can be elicited by
  pure online RL from a base model (our regime), and a quantified "tools help RL" delta that
  separates policy headroom from model-size headroom.

### DeepResearcher (arXiv:2504.03160, 2025) (seed)

- **Takeaway:** End-to-end RL in the real open web rather than a fixed RAG corpus; argues that
  training in the environment you will be evaluated in "is not merely an implementation detail but
  a fundamental requirement." Up to +28.9 over prompt-engineering baselines and +7.2 over
  RAG-trained RL agents; emergent planning, cross-validation, self-reflection, and
  honesty/abstention when information cannot be found.
- **Applies to us?** Yes, as diagnosis — our timestamp/clock mismatch between training and
  evaluation environments is exactly the transfer failure this predicts; the fix shape is matching
  the environment distribution (formats, clocks, fields), not just adding examples.

### WebRL (arXiv:2411.02337, 2024) (seed)

- **Takeaway:** Self-evolving online curriculum RL for web agents: new tasks generated from the
  agent's failure cases, saturated and never-solved tasks dropped from training, and an asymmetric
  PPO variant (optimistic on positive advantages) against policy drift. Llama-3.1-8B 4.8 → 42.4%
  and GLM-4-9B 6.1 → 43% on WebArena-Lite, beating GPT-4-Turbo (17.6%) and GPT-4o (13.9%);
  Llama-3.1-70B reaches 47.3% (ICLR 2025).
- **Applies to us?** Yes — our staged pass-rate re-banding implements the banding half; the
  unimplemented half is the closed loop: automated regeneration of variants conditioned on the
  specific failed check. A published small-model-RL-beats-bigger-SFT win near our scale.

### ASearcher / "Beyond Ten Turns" (arXiv:2508.07976, 2025) (seed)

- **Takeaway:** Fully asynchronous large-scale RL for long-horizon search agents; argues small turn
  limits (≤10) in prior online-RL methods block complex strategy learning. QwQ-32B gains +78.0
  (xBench) and +34.3 (GAIA) Avg@4 from RL; tool calls exceed 100 turns and 400k output tokens
  during training; ASearcher-Web-QwQ reaches 51.1 xBench / 58.7 GAIA (ICLR 2026).
- **Applies to us?** Partially — we already run async rollouts. The headline is the turn-limit
  asymmetry: if hard tasks need more exploration than the cap allows, the cap itself becomes the
  ceiling; consider a turn-cap curriculum (relaxing for hard sources) before or alongside
  cap-shaped rewards.

### Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness ([arXiv:2612.39594](https://arxiv.org/abs/2612.39594), 2026) (new, overnight 2026-12-27)

- **Takeaway:** Systems/mechanics paper for disaggregated async RL: the train:rollout node
  ratio "shifts execution between train-bound and rollout-bound regimes and determines step
  time and staleness via a steady-state queueing relation" — expected training-data staleness
  `E[S] ≈ h + C/λ + Q/λ` (in-flight plus queued prompt groups over per-step consumption),
  validated across 59 reasoning RL runs (Qwen3-4B, Qwen3-30B-A3B) and multi-turn agentic RL
  (SWE tasks, Nemotron-3.5-Lightning-30B-A3B on a 16-node GB200 cluster). Findings: balancing
  the node ratio over a train-bound allocation improves steady-state update throughput
  1.80–2.15×, 300-step wall-clock 1.70–2.11×, and time-to-target AIME accuracy 1.47–2.24× at
  comparable or higher accuracy (staleness ~2–3 on the rollout-bound side of the balance
  point); all eight observed collapses occur under train-bound allocations above staleness 15
  (8 of 15 runs above 15 collapse, 0 of 44 below); "sample-level loss maintains stability at
  higher staleness than token-level loss" (at staleness 15.9 on Qwen3-4B: 59.8% AIME vs
  0.0%); and "train–rollout log-probability mismatch normalized by each run's early-step
  mean anticipates every collapse before training reward declines" — a 2× early-step
  threshold fires a median 46.5 steps before training reward halves (AUROC 0.89–0.90 in the
  high-staleness regime where staleness alone degrades to 0.54–0.76), while the
  truncated-response fraction is a late symptom (0.01–0.20 before collapse, 0.96–1.00 in the
  final ten steps). In the agentic arm, "higher in-flight concurrency raises empty-buffer
  staleness": long, high-variance trajectories need a larger concurrency-to-batch ratio,
  inflating the pre-queue term even when rollout-bound. Recommendation: balance the node
  ratio first, then set W_max as an upper bound on staleness.
- **Applies to us?** Yes — the methods half of the routed lead, judged against our async
  setup (async rollouts, trainer colocated on a single shared node, 25-turn episodes). Three
  pieces transfer. (a) The empty-buffer staleness formula `E[S] ≈ h + C/B` prices our regime:
  our episodes are exactly the long, high-variance trajectories the paper says force a high
  concurrency-to-batch ratio, so pre-queue staleness is the quantity to log beside our
  already-conservative off-policy caps — and the queueing relation says buffer occupancy, not
  the staleness bound, is what actually determines it. (b) The early-step-normalized
  train–rollout logprob-mismatch monitor is a free, live readout for exp090's mid-stage read:
  computable from trainer logs, fires before training-reward decline, and complements the
  first-few-updates hack watch (arXiv:2612.10167, reward-design.md) on the stability axis;
  truncation-share monitoring is explicitly a late signal, so it should not be our collapse
  tripwire. (c) The loss-aggregation finding (sample-level tolerates higher staleness than
  token-level) is a config check for any arm that loosens the async caps. Not ours: the MoE
  Rollout Routing Replay material (dense 4B) and the multi-node ratio dial itself (though the
  regime analysis still applies to rollout-worker counts). Caveats: clusters far larger than
  ours, the agentic arm is systems-level only (no eval), staleness conventions documented in
  the paper's appendices.

### Nesterov Policy Optimization (NPO) — High-Reward, Low-Forgetting Off-Policy LLM RL ([arXiv:2612.41057](https://arxiv.org/abs/2612.41057), 2026) (new, morning 2026-12-27)

- **Takeaway:** "Realistic off-policy training, characterized by asynchronous rollouts,
  policy staleness, and training-inference mismatch, exposes a sharp trade-off between
  advancing task-specific capability and preserving general capability (measured by
  perplexity on general pre-training text). In this regime, widely used algorithms such as
  GRPO and Score Centering variants suffer severe instability: task accuracy collapses
  while general-text perplexity drifts substantially." NPO is "an off-policy RL algorithm
  derived from Policy Mirror Descent with a Nesterov-updated anchor policy" — "this
  anchor uses slow parameter averaging to damp short-term drift and lookahead to track
  the current policy" — and "by regularizing updates toward this moving anchor, our
  ratio-free mirror-descent objective stabilizes learning from stale, mismatched
  rollouts." "Across reasoning and multi-environment agentic RL benchmarks under FP4
  asynchronous training, NPO prevents collapse, substantially improves task accuracy over
  strong off-policy baselines, and keeps general-text perplexity close to the base model,
  offering a simple, principled path to high-reward, low-forgetting LLM RL in realistic
  off-policy settings."
- **Applies to us?** Yes — the optimizer-side companion to the async-systems entry above:
  the failure regime it names (async rollouts + staleness + train–rollout mismatch → task
  collapse with capability drift) is the one the collapse monitor watches and the exp089
  sibling instantiated late and reward-silently. Three transfers. (a) The trade-off metric
  — general-text perplexity drift beside task accuracy — is a cheap training-side
  capability-retention readout to add beside the logprob-mismatch monitor (a fixed
  held-out general sample scored under the current policy), giving the s910 watch a drift
  observable that does not wait for eval. (b) The repair shape — a slow-averaged,
  lookahead-tracked anchor replacing the importance ratio — is the same family as our
  divergence-based trust region but anchored to a moving average rather than a snapshot,
  and is the named optimizer-side candidate arm if exp090's endpoint read lands on a
  capability-drift signature rather than the epoch-over-exposure channel (which would
  stay a data-side fix; NPO composes with, not replaces, it). (c) Its instability claim
  covers Score Centering — the async-lag mitigation a tracked fully-RL recipe already
  uses (PRIME, glm-qwen-recipes.md) — so any arm that loosens async caps has a published
  warning and a published alternative. Caveats: FP4 quantized training, scale and
  parameterization unstated in the abstract, no LoRA/partial-credit evidence, general
  capability measured as pre-training-text perplexity rather than task-level retention
  (the R3 analogue stays ours), and the abstract carries no agentic headline numbers.
  ⚠️ Acronym collision: this NPO is unrelated to Naive Prompt Optimization
  (arXiv:2608.27266, prompt-optimization.md) — cite by arXiv ID, never by acronym alone.

### GGPO — Gibbs-Gap Policy Optimization for Off-Policy RL with Verifiable Rewards ([arXiv:2610.20814](https://arxiv.org/abs/2610.20814), 2026) (new, midday 2026-12-28)

- **Takeaway:** The off-policy RLVR objective for stale groups without importance
  ratios: GGPO "minimizes a log-mean-exp contrast of KL-adjusted rewards among
  responses to the same prompt, without learner-to-behavior importance weights"
  (which "can introduce high variance for long responses"). Derived from
  KL-regularized policy optimization — "on policy, its population loss is exactly the
  KL-regularized optimality gap, and under suitable coverage the learner's
  single-response expected reward is at least the behavior policy's best-of-K reward"
  minus finite-group, regularization, and finite-data terms. Reference refresh is
  characterized "through exact Gibbs-target composition and a finite-data final-policy
  reward bound under local reference control and tokenwise behavior mismatch," and it
  is load-bearing: "fixed-reference GGPO scores 32.96 on the five-benchmark
  problem-weighted average, versus 46.58 with the default refresh schedule." It
  "outperforms GRPO and AGRO under training-inference mismatch and on fixed offline
  data, while maintaining its performance as controlled policy staleness grows."
- **Applies to us?** Yes — the objective-side member of the replay/staleness cluster
  the live arms price (POPO's decoupled importance sampling, NPO's moving anchor,
  EPIC's prefix ratios, and ReFlow's dual replay cycle are the other forms): replayed
  own-trajectory groups are exactly "responses generated by a different, possibly
  stale behavior policy," and GGPO tolerates them with no ratios at all. Three
  transfers. (a) The best-of-K coverage bound gives the replay channel a guarantee
  shape to read staleness budgets against. (b) The refresh ablation prices the
  reference-refresh dial quantitatively (32.96 fixed-reference vs 46.58 refreshed) —
  our divergence-based trust region anchors to a frozen snapshot and NPO's candidate
  anchors to a slow average; the 13.6-point gap says refresh mechanics matter at least
  as much as the objective form, a config-level warning for any arm that loosens
  async caps. (c) "Maintains performance as controlled policy staleness grows" is the
  controlled-staleness curve our conservative off-policy caps have never been
  calibrated against. Caveats: math reasoning domain, 51 pages, two authors, no
  LoRA/agent/multi-turn evidence, and the coverage assumption behind the bound is the
  detail to read before any transplant.

### Kimi line — K2 / K2.5 (PARL) / K3 / Kimi-Researcher (arXiv:2507.20534, 2602.02276, 2607.24653; Kimi-Researcher project page, 2025–2026) (seed)

- **Takeaway:** K2: open agentic model with a joint RL stage. K2.5: Parallel-Agent RL (PARL) and
  Agent Swarm — dynamic task decomposition into parallel sub-agents, up to 4.5× latency reduction.
  K3: million-token agentic RL with persistent rollout and sandbox states. Kimi-Researcher: a
  single-model deep-research agent trained purely by RL with search/browser/coding tools, reporting
  emergent planning, reflection, and cross-verification. ⚠️ A "Kimi-Explorer" paper could not be
  verified in arXiv metadata — treat any specific claims under that name as unverified and cite
  Kimi-Researcher instead.
- **Applies to us?** As direction — parallel sub-agent context isolation is not needed at 4B /
  25 turns; K3's persistent sandbox state is the infrastructure-level version of our
  environment-realism requirement.

### RAGEN / StarPO-S (arXiv:2504.20073, 2025) (seed)

- **Takeaway:** Study of what breaks in multi-turn agent RL: the "Echo Trap" — reward-variance
  cliffs and gradient spikes that collapse training — plus premature entropy collapse and shallow
  strategies when rewards are not reasoning-aware. StarPO-S stabilizes via trajectory filtering
  (dropping degenerate/echoed rollouts from updates), critic incorporation, and gradient
  cushioning; diverse initial states, medium interaction granularity, and more frequent sampling
  all help.
- **Applies to us?** Yes — the Echo Trap matches our observed collapse signature (reward flat
  while cap-hitting and truncation rates rise). Trajectory filtering is cheap: filter
  cap-hitting/echoed rollouts from the update buffer, not just from eval.

**Entropy, exploration, and the pass@k ceiling.**

### DAPO (arXiv:2503.14476, 2025) (seed)

- **Takeaway:** Open-source large-scale RLVR system with four named techniques: Clip-Higher
  (decoupled upper clip ≈0.28 so low-probability positive-advantage "exploration" tokens keep
  growing), Dynamic Sampling (resample until the batch contains no zero-variance groups), a
  token-level policy-gradient loss, and Overlong Reward Shaping (soft penalty instead of a hard
  truncation cliff). 50 points on AIME 2024 with the Qwen2.5-32B base; verl code released.
  Abstract re-verified this pass.
- **Applies to us?** Yes — three of the four techniques map one-to-one onto pain points:
  Clip-Higher → entropy/breadth decay; Dynamic Sampling → our logged 21–34% zero-variance group
  fraction; Overlong shaping → the 25-turn cap cliff. All trainer-side and LoRA-compatible.

### RIDGE — Follow the Mixed Groups: Ridge-Tracking Gaussian Sampling for Zero-Variance Web Rollouts (arXiv:2610.25330, 2026) (new, evening)

- **Takeaway:** GRPO "learns from a question only when the sampled responses disagree"; dynamic
  sampling restores the advantage but multiplies the rollout bill, and "on the Web, that group has
  already spent its searches and page fetches." RIDGE keeps "the GRPO update itself unchanged" and
  re-aims the curriculum instead: each prompt carries a Beta posterior; the sampling weight is the
  marginal of a Gaussian target under a Gaussian approximation of that posterior "divided by a
  prediction of tool-call cost"; center and width track "an exponential smooth of the posterior
  means of groups that just came back mixed" — all-correct and all-incorrect groups refresh the
  posterior but "do not move the center." Raises average accuracy 3.4 / 2.9 points over GRPO and
  average exact match 3.7, "at 29.6% fewer math rollouts and 32.7% fewer tool calls than dynamic
  sampling."
- **Applies to us?** Strongly — the only dynamic-sampling alternative we have seen that explicitly
  prices tool-call cost, which matters when every rollout is a 25-turn episode. It answers the
  efficiency half of the loop question: mid-batch resampling is provably rollout-hungry, and
  posterior banding that only mixed groups move gets the same variance repair for fewer rollouts.
  Composes with our post-hoc filter rather than replacing it. Caveats: math + retrieval domains,
  binary rewards; partial-credit transfer untested.

### Dr. GRPO (arXiv:2503.20783, 2025) (seed)

- **Takeaway:** Identifies two GRPO optimization biases — dividing the advantage by the group
  reward std and normalizing by sequence length — which together inflate the gradient of long and
  incorrect responses; Dr. GRPO removes both, improving token efficiency. Also reports that
  Qwen2.5 base models show strong reasoning even without prompt templates (pretraining priors). A
  minimalist R1-Zero recipe with Dr. GRPO reaches 43.3% on AIME 2024 with a 7B base. Abstract
  re-verified this pass.
- **Applies to us?** Yes, cheaply — our episodes vary 10–25 turns with fractional rewards and
  often-small within-group std, precisely the biased regime. A few-line change to the advantage
  computation; debias before interpreting any penalty-style intervention.

### GRPO, Dr. GRPO, and DAPO Are Three Operations on One Number: The Group-Standard-Deviation Identity (arXiv:2607.00152, 2026) (new, evening)

- **Takeaway:** Proves that for right-or-wrong rewards "the disagreement is exactly the size of
  the training update": the group standard deviation. GRPO divides by it, Dr. GRPO drops the
  division, DAPO discards the groups where it is zero — "three settings of one dial," not three
  tricks. A split group teaches the most; "a unanimous group teaches nothing and falls silent."
  The same identity "says which problems deserve the most weight and how many tries each one
  needs." Confirmed on a large real difficulty dataset (Big-Math) and a controlled training run.
- **Applies to us?** Yes, as consolidation — we already run the Dr. GRPO setting (un-normalized
  advantages) plus DAPO-style zero-advantage filtering, so this paper is confirmatory rather than
  new machinery: our stack is one coherent dial setting. Its exportable corollary is sampling
  policy: allocate per-prompt weight and group size by expected split probability (couples
  directly to Aperture's probe prior in the curriculum note) instead of uniform groups.

### Gradient Starvation in Binary-Reward GRPO: Why Group-Mean Centering Fails and Why the Simplest Fix Works (arXiv:2605.07689, 2026) (new, midday)

- **Takeaway:** Names the failure "gradient starvation: when every response in a group is correct
  or every response is wrong, the centered advantage is exactly zero and the policy receives no
  learning signal," and proves "the true degeneracy rate always exceeds the i.i.d. Bernoulli
  prediction by Jensen's inequality" — logging a 0.69 degeneracy rate at group size four in
  Qwen3.5-9B GSM8K training. Fix: the fixed-reference Sign advantage A=2r−1, which "performs
  pass@G failure descent by increasing the probability that at least one sample in the group
  succeeds" — 73.8% vs 28.4% for normalized group-mean Dr. GRPO on the full GSM8K test set
  (45.4 points, p<0.0001, seven seeds). Pass@k analysis: "the main benefit is search compression
  rather than large capacity expansion."
- **Applies to us?** Partially — the Jensen bound prices our filter's workload: our 0.21–0.34
  zero-advantage share exceeds any binomial estimate because per-task success is heterogeneous, so
  uniform-group intuition under-counts degenerate groups (confirms the group-std identity's
  "unanimous group falls silent" with a distributional law). But the Sign fix is binary-semantics
  only: with composite partial credit, A=2·pc−1 promotes pc spread among all-fail groups to
  full-size advantages — precisely the phantom-advantage collapse arXiv:2609.13866 measured at
  LoRA scale. Read as the estimator-side argument for the same rule: key gradient-bearing
  quantities (advantage and filter predicate) to task-outcome semantics; shaping informs neither.
  Single-turn math, group size four.

### What Verified RL Cannot See (arXiv:2612.11691, 2026) (new, midday)

- **Takeaway:** Proves the zero-variance gate is stronger than "no gradient": "a group-relative
  learner takes no gradient from a training prompt's reward until a group of the prompt's rollouts
  is mixed," and "until then the run is identical in distribution to one with no verifier on that
  prompt, whether the verifier's key is true or wrong." An answer of probability p that other
  prompts do not move "takes of order 1/p visits to recover, against log(1/p) for imitation"
  (importance weights on verified outputs keep that order; per-token ratios shorten it only to
  1/ε). Selection entrenches only what the base already samples: a wrong answer transfers to
  held-out variants only when the base produces it within 16 samples (+7.6 vs −0.5 points in one
  round of rejection sampling) or a rollout gives it (+10.6 vs +0.6 over 450 RL steps), and "four
  public RL checkpoints take up the wrong keys of their training file only where their base model
  already gave them."
- **Applies to us?** Strongly — the formal backbone for the #E079 residue split: never-pass tasks
  with no mixed groups are not merely unlearned, they are untouched (distribution-equivalent to
  running no verifier), so the optimization-bound class needs its 1/p visit budget priced and the
  information-bound class needs support creation (stepping stones, hints), not more visits. It is
  also the sharpest mechanics-level statement of the amplifier debate: group-relative selection
  moves only in-support answers, so rare base-correct trajectories need enough visits to ever
  split a group — the same quantity pass@k inversion says erodes while we wait. The companion
  finding (RL on true answers leaves a wrongly-distilled student 12.4 points behind a randomized
  control, three seeds) belongs to the distillation pass.

### TSC — Thompson-Sampled Curriculum for GRPO: Improving the Accuracy-Rollout Efficiency Frontier (arXiv:2611.39369, 2026) (new, overnight)

- **Takeaway:** "GRPO learns from a prompt only when the answers sampled for it receive different rewards"; on standard math datasets "about half of the generated answers (rollouts) fall in groups whose rewards are all equal." Filtering the pool once before training "cannot follow the model as it learns," and discarding zero-variance groups after generation (DAPO) "pays for the rollouts it discards." TSC instead predicts, *before generation*, which prompts will produce varied rewards and updates that prediction during training. It "increases the accuracy gain from training by about 32% while removing 55-96% of the zero-variance groups, without generating extra rollouts"; "DAPO needs about twice as many rollouts as TSC to reach the same accuracy"; one-shot pre-training selection recovers "half to two thirds" of TSC's gain. Beyond math: +28% accuracy gain on all-or-nothing code tests (uniform's best held-out accuracy at 63% of the rollouts), and on a research-agent task with graded rewards, uniform sampling's final score with fewer than half the rollouts.
- **Applies to us?** Strongly — the first published head-to-head that prices DAPO-style resampling against pre-generation selection at small scale, and its graded-reward agent arm is the nearest published analogue of our partial-credit setting. It maps the frontier: one-shot filtering < online predictive selection, and mid-batch resampling dominated on rollout cost at matched accuracy. Composes with our post-hoc filter rather than replacing it (prediction happens before rollout; our filter runs after). Single-author, math-heavy evidence. This closes the efficiency half of the resampling-vs-filter loop question; the same-trainer config diff stays decisive.

### Learn More with Less — Uncertainty Consistency Guided Query Selection for RLVR (arXiv:2601.22595, 2026) (new, midday)

- **Takeaway:** Brings active learning to RLVR prompt selection and finds "classic AL sampling
  strategies fail to outperform random selection in this setting, due to ignoring objective
  uncertainty when only selecting by subjective uncertainty." Proposes an uncertainty-consistency
  metric — how well subjective uncertainty aligns with objective uncertainty — measured offline by
  the Point-Biserial Correlation Coefficient and online by a variant "computed from normalized
  advantage and subjective uncertainty," proven "strictly negatively correlated with offline PBC."
  Achieves "full-dataset performance while training on only 30% of the data."
- **Applies to us?** Partially — the third selection-side paper beside TSC and RIDGE, and its rule
  generalizes both: prompt-selection signals must couple model uncertainty to realized reward
  variance, never uncertainty alone. For stage-8 banding this says our pass-rate difficulty bands
  should be validated against within-group reward variance (our rollout logs already carry both),
  and any pre-generation selection built on model-confidence probes needs the same coupling.
  Math-only evidence, single-turn.

### BRACE / Discord — Measure First, Then Allocate: Calibrated Rollout Budgets for MCP Agents in RL ([arXiv:2610.28785](https://arxiv.org/abs/2610.28785), 2026) (new, evening 2026-12-30; routed lead — the tools pass left it unregistered with a routing reason pointing here)

- **Takeaway:** "Training tool-using language models requires costly interaction,
  yet identical rewards within a rollout group provide no group-relative learning
  signal," so the authors "use reward disagreement to guide harness evaluation
  and the allocation of rollouts for policy training in Model Context Protocol
  (MCP) environments." Two instruments. Discord "tests harness edits using
  exact paired inference and decision-preserving early stopping: only
  disagreeing paired outcomes favor one harness over another." BRACE
  (Bank-calibrated Rollout Allocation under Correlated Episodes) "combines
  historical task evidence, uncertainty in task success rates, and a correlated
  reward model to forecast mixed-reward groups before allocating generation
  budget." Results: "Controlled harness experiments favor Discord, while live
  MCP experiments expose a retention-cost trade-off. At three Qwen3-VL model
  scales, BRACE exceeds the strongest plotted baseline peaks with fewer new
  training rollouts; historical-bank collection is counted separately. It also
  leads the compared methods on BFCL and NESTFUL without further training" —
  "these results support forecasting reward contrast before generation."
- **Applies to us?** Applies — the zero-variance cluster's selection side gains
  its bank-calibrated member, and the group-std identity's sampling corollary
  ("which problems deserve the most weight and how many tries each one needs",
  arXiv:2607.00152) gets its published operational form: forecast the
  mixed-group probability before generation, then allocate the rollout budget
  by forecast reward contrast. Three transfers. (a) The bank is what our stored
  nine-block archives and replay bank already are — every prior stage's
  per-task pass history is the "historical task evidence" BRACE calibrates on,
  so a BRACE-style allocator is computable from existing logs with no new
  rollouts; it joins the selection keys beside predicted splits (TSC),
  posterior variance (RIDGE), realized win counts (GoodRUA), pass-rate banding
  (Tool-R1), and perplexity (DiPO). (b) The correlated reward model is the
  training-side mirror of the ρ̂ correlation the eval protocol measures —
  rollouts of one task are correlated, so the mixed-group forecast prices
  reward contrast under correlation rather than assuming independent episodes
  (the estimator detail to read before any build; abstract-level verification).
  (c) Discord's decision-preserving early stopping — only disagreeing paired
  outcomes favor one harness edit — is the instrument form of the
  paired-blocks discipline applied to harness/surface changes: a free readout
  for any mock-world rendering or prompt-surface A/B where single-run noise
  swamps the delta. The "retention-cost trade-off" the live MCP experiments
  expose is the pre-registration to carry: allocation away from mastered tasks
  is the update-mixture drift the curriculum cluster documents, and #E090's
  scheduled carrier retest (never-pass rows keep an allocation floor) is the
  local counter. Caveats: Qwen3-VL arms (VLM domain), MCP tool-registry breadth
  is the tools pass's lens (our per-task tool sets are small and named — its
  routing reason), "exceeds the strongest plotted baseline peaks" is a
  plot-read comparison rather than a table statistic, the bank-collection cost
  is counted separately from the rollout savings, abstract-level verification,
  four authors, 21 pages.

### RL-ZVP — No Prompt Left Behind: Exploiting Zero-Variance Prompts in LLM Reinforcement Learning via Entropy-Guided Advantage Shaping ([arXiv:2509.21880](https://arxiv.org/abs/2509.21880), 2025; ICLR 2026) (new, midday 2026-12-31; routed lead from the curriculum pass's search-hygiene block)

- **Takeaway:** GRPO-style RLVR "rel[ies] only on problems where the model
  responses to the same input differ in correctness, while ignoring those
  where all responses receive the same reward." RL-ZVP argues such prompts
  "are not useless but can, in fact, provide meaningful feedback for policy
  optimization": it "directly rewards correctness and penalizes errors even
  without contrasting responses, modulating feedback with token-level
  characteristics to preserve informative, nuanced signals." Across six math
  reasoning benchmarks it achieves "improvements of up to 8.61 points in
  accuracy and 7.77 points in pass rate over GRPO, while consistently
  outperforming other baselines that filter out zero-variance prompts."
- **Applies to us?** Applies — the zero-variance cluster's
  direct-signed-rewarding operation, an eighth beside filter (DAPO),
  pre-generation selection (TSC), posterior banding (RIDGE), quality-spectrum
  splitting (Prism-GRPO), replayed own groups (POPO), branch-labeled credit
  (FinBACE), and rollout-side self-guidance (TRACE): it converts degenerate
  groups into gradient by replacing group centering with outcome-keyed signs,
  entropy-modulated per token. Two load-bearing reads. (a) It is a published
  filter-vs-direct-reward comparison on one trainer — the config diff our own
  stack has never run (our filter drops the 0.21–0.34 degenerate share after
  paying for its rollouts; RL-ZVP instead pays those groups a signed
  advantage), so it joins the decisive same-trainer config diff as the
  estimator-side arm. (b) The keying caution stands: its rewards are binary
  correctness — "directly rewards correctness" is task-outcome-keyed — and
  under our pc composite the direct form must key on binary pass, never pc
  spread, or it is the phantom-advantage channel (arXiv:2609.13866) with the
  entropy modulation reshaping it. Reads against Gradient Starvation
  (arXiv:2605.07689: the Sign advantage is binary-semantics-only and buys
  search compression, not capacity) and "What Verified RL Cannot See"
  (arXiv:2612.11691: the degenerate-group gradient this manufactures is
  exactly what the ~1/p visit law prices). Caveats: single-turn math, models
  and parameterization unstated in the abstract, ICLR 2026 camera-ready.

### Steering Vectors as a Training Signal in LLM Post-Training ([arXiv:2610.40998](https://arxiv.org/abs/2610.40998), 2026; NeurIPS 2026) (new, midday 2026-12-31; routed lead — the steering-vector advantage repair)

- **Takeaway:** Steering vectors are "residual-stream directions that shift
  the behavior of LLMs when added to hidden states at inference time"; this
  paper asks "whether the same directions can also guide parameter updates
  during post-training," including an "advantage-repair mechanism on wrong
  rollouts in GRPO": "applying a correctness-contrast direction as advantage
  repair on wrong rollouts, including otherwise zero-gradient all-wrong
  groups, recovers a learning signal that transfers to held-out math
  benchmarks and acts as a composable auxiliary signal that adds to existing
  zero-variance remedies such as entropy-aware advantage shaping." Three
  failure boundaries: "code generation can break the direction,
  cross-family layer transfer can break the placement, and inference-time
  application on an SV-trained checkpoint can break the intervention
  regime."
- **Applies to us?** Applies — the de-zeroing menu's representation-level
  member, and the only published all-wrong-group repair that operates on
  advantages computed from the policy's own internal states rather than on
  reward, selection, or rollouts: applied on wrong rollouts only (the
  #E077 failing-only condition), explicitly composable with
  entropy-aware-shaping remedies (the RL-ZVP/EP-GRPO family), and — as an
  advantage-space signal — it puts no teacher tokens into the loss. The
  failure boundaries are load-bearing for any transplant: the direction is
  domain-fragile ("code generation can break the direction" — our tool-call
  JSON surface is a different domain than the math it was built on),
  placement is layer- and family-specific, and an SV-trained checkpoint
  cannot be steered at inference the same way, so the trained artifact and
  the steered artifact diverge — a caveat our single-artifact eval cannot
  absorb. Pre-registrations for any local A/B: the binary-pass-keyed filter
  stays untouched, and the uniform-spreading control (arXiv:2609.02417)
  stays the bar at matched concentration. How the correctness-contrast
  direction is extracted (probe fitting, mean-difference over own rollouts,
  layer choice) joins the full-text queue before any build. Caveats: the RL
  arm is math-domain (the supervised halves are SFT/distillation,
  off-constraint but separable), NeurIPS 2026, abstract-level verification.

### CA-VAL — Can Language Models Themselves Provide Reliable Step-Level Credit Assignment Signals? ([arXiv:2612.23691](https://arxiv.org/abs/2612.23691), 2026) (new, evening 2026-12-31; turn-level-credit sweep find)

- **Takeaway:** Audits the self-derived credit-signal family — "token entropy,
  on-policy self-distillation (OPSD), and answer-belief probes, as
  training-free proxies for token- or step-level credit" — along two axes:
  "whether it faithfully captures a step's oracle advantage (its contribution
  to final-answer success, estimated via independent Monte Carlo rollouts)"
  and "whether it identifies mathematically erroneous reasoning steps."
  Across "~3,000 candidate steps from ~200 math problems and two models,
  existing self-derived signals struggle on both fronts": on the primary
  OLMo-3-7B set "even the best signal reaches a within-prefix correlation of
  only 0.246 with the Monte Carlo advantage estimate and at most 54.5%
  balanced accuracy at predicting advantage direction, while specialized
  credit signals do no better than plain likelihood at catching erroneous
  steps." The authors' reading: "the empirical gains of such methods may stem
  from mechanisms other than accurate credit assignment."
- **Applies to us?** Strongly — the validation-layer datapoint the
  estimator-side menu's self-derived members lacked, and the fourth member of
  the validation cluster (CreditBench for judges, the replay-bank audit for
  association-vs-ordering, the Fidelity-Resolution Principle for marker
  fidelity). It prices the registered entropy-keyed (EP-GRPO) and
  self-conditioned (SC-GRPO) poles directly: against an MC oracle the best
  self-derived signal sits near chance on direction, so any local arm keyed
  on such signals inherits the counterfactual-replay validation burden the
  #E087 offline gate already runs — our 98.2% marking-fidelity readout is the
  check, and rule-based assertion marking is an external oracle (the
  favorable side of the paper's own split). Its gains-may-not-be-credit
  reading also composes with the uniform-spreading control
  (arXiv:2609.02417): self-derived-signal improvements must beat the
  matched-concentration default before being read as credit. Caveats:
  math-domain single-turn steps, OLMo-3-7B primary plus one more model, MC
  estimates carry their own sampling noise, no multi-turn tool-decision
  instance, five authors.

### CRISP — Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions ([arXiv:2612.03272](https://arxiv.org/abs/2612.03272), 2026) (new, evening 2026-12-31; turn-level-credit sweep find)

- **Takeaway:** Names the anchor-scarcity failure our #E078 pre-check
  measured — "the current rollout group can provide too few comparable
  actions for informative step-level credit assignment" — and repairs it with
  retrieval rather than within-group repetition: "inspired by instance-based
  learning theory, CRISP retrieves comparable past turns using the decision
  question and decision conditions, and relates their actions to the current
  choice through a policy-conditioned action kernel," producing signed credit
  that "reflects whether the current action aligns more strongly with actions
  from successful or failed rollouts," so "the same historical references
  [can] support different update directions for different current actions."
  Historical comparisons "complement current-group supervision and provide
  informative evaluations of newly sampled responses"; "competitive
  performance across all three benchmarks" (WebShop, ALFWorld, Search QA; no
  headline numbers in the abstract).
- **Applies to us?** Partially — the replay cluster's credit-side member:
  exp091 replays own trajectories for retention with no step credit, and
  CRISP composes the same persisted-log resource with signed step credit
  (past decisions as the comparability source). It is also the memory-based
  substitute for the anchor-state route the #E078 pre-check failed —
  comparability retrieved across groups instead of repeated within them —
  and the replay-bank audit's association-≠-ordering caution
  (arXiv:2608.19760) is its load-bearing pre-flight, since the
  policy-conditioned kernel is exactly the matching mechanism a finite
  replay bank needs. Read before build: whether the kernel is trained (the
  Math-Shepherd constraint-ruling family) or computed from policy
  log-probabilities (constraint-clean) decides buildability. Caveats: no
  numbers in the abstract, ten authors, v1, no venue, retrieval-index cost
  unstated.

### MURPHY — Feedback-Aware GRPO with Retrospective Credit Assignment for Multi-Turn Code Generation ([arXiv:2511.07833](https://arxiv.org/abs/2511.07833), 2025; rev. v3 2026-05-09) (new, midday 2027-01-01)

- **Takeaway:** GRPO and its variants "are inherently single-turn: they
  optimize from terminal rewards on isolated prompt-response pairs, leaving
  them poorly suited to agentic settings where models must iteratively
  refine solutions in response to environmental feedback." MURPHY "constructs
  feedback-conditioned rollout trees in which failed candidate solutions are
  paired with executor feedback and expanded into subsequent turns, and
  propagates rewards backward through the tree so that later successful
  refinements credit earlier attempts that surfaced informative feedback."
  Two propagation strategies — Max Reward (MARS) and Mean Reward (MERS) —
  plus "post-rollout pruning mechanisms that reduce multi-turn optimization
  cost." Across HumanEval, MBPP, and LiveCodeBench-v6 at Qwen3-1.7B/4B and
  OLMo-2-7B it "delivers up to 6% absolute pass@1 gains over the strongest
  prior multi-turn execution-feedback methods," largest on the Medium/Hard
  subsets (+4.38/+4.20 at Iter-5) "where iterative self-correction matters
  more."
- **Applies to us?** Applies — the branch-contrast family's retrospective
  member: ReflectPO pays a decision for *recovering* from an erroneous state
  and CRR pays the counterfactual contrast at selected forks, while MURPHY
  credits a failed attempt for the *informativeness of the feedback it
  surfaced* — a later success propagates reward back onto the earlier failed
  attempt that produced the informative executor error. That is the exact
  credit shape our carrier misattribution problem wants for the failed read
  that surfaces the deciding rule (a failed attempt can be information
  acquisition, not wasted work), and the tree is built from the policy's own
  rollouts conditioned on own-turn executor feedback — constraint-clean in
  shape, no judge, no teacher. Two design datapoints: the MARS-vs-MERS
  choice is the same aggregation question OMA's outcome-multiplicity
  accounting warns about (one success amid many failures concentrates or
  spreads retrospective credit depending on max-vs-mean — a config dial to
  pre-register), and post-rollout pruning is the cost control any branch-tree
  arm needs in a world where rollouts are 25-turn episodes. Caveats:
  self-correcting code generation on single-problem benchmarks (iterative
  refinement turns, not stateful tool episodes), industry-authored (seven
  authors, no venue listed), gains measured against multi-turn
  execution-feedback baselines rather than vanilla GRPO heads-up, LoRA
  unstated, no partial-credit composite, and the tree-construction and
  pruning rules join the full-text queue.

### RTPO — Reverse-Turn Policy Optimization for Stabilizing Agentic RL Training ([arXiv:2608.18682](https://arxiv.org/abs/2608.18682), 2026) (new, evening 2027-01-01)

⚠️ Near-collision: this RTPO (reverse-turn policy optimization) is
unrelated to the registered T²PO (arXiv:2605.02178, uncertainty-guided
exploration control) — cite by arXiv ID, never by acronym alone.

- **Takeaway:** Multi-turn agentic RL "remains highly unstable, often
  causing severe performance degradation as the number of turns
  increases." The paper identifies "three tightly coupled sources of
  instability: rollout-training context mismatch, weak turn-level credit
  assignment under sparse terminal rewards, and asynchronous policy drift
  when short and long trajectories are optimized under different policy
  versions" — and shows they "share a common structural origin in
  flattened trajectory optimization." RTPO "organizes multi-turn rollouts
  as sparse reverse trees and performs turn-level policy updates in
  temporal reverse order, aligning each decision with its downstream
  continuation," which "enables causally consistent turn-level credit
  assignment and on-policy continuation to control asynchronous drift."
  Theory: the reverse-turn formulation "eliminates context mismatch and
  asynchronous drift," "reduces credit bias," and "converges to recursive
  optimality." On multi-turn agentic RL benchmarks it improves on
  trajectory- and turn-level baselines by 21.50% and 10.76% respectively,
  "highlighting its potential to support more stable training for
  tool-using agents."
- **Applies to us?** Applies — the turn-level menu's first member that
  treats the *order of the update pass* as the credit/stability lever, and
  the async cluster's first that repairs drift by restructuring the update
  itself rather than by objective (GGPO), optimizer (NPO), trust region
  (EPIC), masking (KPop), or a forward-KL term (REINFORCE-K). The third
  instability source is exactly our regime — 10-25-turn episodes optimized
  under mixed policy versions behind conservative off-policy caps, the
  quantity the collapse monitor (arXiv:2612.39594) watches from the
  training side. Reverse order means each turn is updated against its
  already-refreshed downstream continuation — an on-policiness repair that
  composes with, rather than replaces, the divergence-based trust region —
  and the "flattened trajectory optimization" diagnosis is OMA's
  outer-accounting audit named as a stability cause, not just an
  accounting confounder. Honest boundaries: the restructure is trainer
  surgery (reverse-order per-turn update scheduling plus sparse
  reverse-tree rollout organization), the benchmarks/models/scales are
  unstated in the abstract, parameterization and LoRA unstated, four
  authors, v3, and the guarantees hold "under the proposed turn-level
  formulation" — i.e., for stacks that adopt the formulation, not as an
  add-on to ours.

### CBPO — Contrastive Branch Policy Optimization ([arXiv:2608.24300](https://arxiv.org/abs/2608.24300), 2026) (new, evening 2027-01-01)

- **Takeaway:** RLVR's "sparse outcome rewards provide no signal for
  identifying which intermediate decisions are responsible for success";
  branch sampling "induces local comparisons among alternative
  continuations, but existing methods tend to conflate two distinct
  problems: allocating a fixed rollout budget and translating branch
  outcomes into token-level credit." CBPO "disentangles these two problems
  and assigns a dedicated mechanism to each": "generation entropy screens
  candidate branch positions across the entire response, while path-level
  and node-level decay distribute a fixed budget across trajectories and
  positions to prevent exploration from collapsing onto a few paths or
  adjacent tokens." The estimator: "a parent trajectory together with the
  branches that share an identical token prefix forms an exact-prefix
  group, and the reward variation within this controlled group defines the
  Contrastive Branch Value (CBV), an outcome-based estimate of local
  decision sensitivity that rescales continuation advantages without
  altering their sign." With multiple selected nodes per trajectory it
  "partitions it into non-overlapping credit segments, thereby avoiding
  duplicated gradients on shared tokens." "Requiring only outcome rewards
  and no process-level annotation," it "consistently outperforms
  state-of-the-art policy-optimization and branch-based methods" on ten
  benchmarks (five mathematical reasoning, five knowledge-intensive
  search) "across two model scales."
- **Applies to us?** Applies — the branch-contrast family's
  (CRR/FocalRL/PaRe/MURPHY) first member whose *grouping* is the design
  object, and the published operationalization of the shared-prefix credit
  law (arXiv:2612.50673): the law says a draw shared by n of G answers
  retains (G−n)/(G−1) of its expected credit under group-mean centering
  and descendant-excluding baselines restore it — CBPO's exact-prefix
  group (parent + identical-token-prefix branches, reward variation within
  that controlled group) is that repair built into the estimator, and it
  is the grouping the #E087 offline gate's re-crediting machinery already
  materializes for free in our deterministic world. Three further
  transfers: the CBV is a sign-preserving rescaler (the RLPgR/TACE/ARG
  family — cannot promote a failure above a success by construction);
  entropy-screened branch positions are CRR's entropy-gated top-k
  selection generalized to scan the whole response; and the path/node-level
  decay against exploration collapse is a breadth-relevant budget rule for
  any branch arm where rollouts are 25-turn episodes. Non-overlapping
  credit segments answer OMA's duplicated-gradient concern at branch
  level. Outcome rewards only — constraint-clean in shape, no judge, no
  annotator. Caveats: math and knowledge-search domains (not stateful
  workflow assertions), two model scales unstated in the abstract,
  parameterization/LoRA unstated, seven authors, abstract-level
  verification; and under a many-check pc composite the "reward variation"
  CBV reads includes pc spread among failures — the phantom-advantage
  channel — so any local transplant keys CBV's reward on binary pass, not
  pc, per the standing filter-metric rule.

### Prism-GRPO — Faster VLA Policy Optimization via Splitting Same-Outcome Groups (arXiv:2608.17423, 2026; AAAI 2027) (new, overnight)

- **Takeaway:** Under binary success rewards, groups whose rollouts all succeed or all fail carry zero advantage and are discarded by dynamic sampling — "especially... early in training, when most rollouts fail." Prism-GRPO augments the binary outcome with "a weighted trajectory-level execution-quality score" that splits same-outcome groups into a quality spectrum "while ensuring that every success still outranks every failure." Proves the augmentation "never increases the probability that a sampled group is discarded," derives a gradient-alignment condition under which the combined update remains local ascent on task success, and reaches target success rates with up to 56% fewer rollouts on RoboTwin — while suppressing a reward-hacking shortcut that transferred to a real robot.
- **Applies to us?** Strongly — our partial-credit reward *is* the quality spectrum, and this paper supplies the proofs we lacked: quality-split groups never raise the discard rate, and the success-outranks-failure ordering is the invariant to preserve as penalty components (e.g. #E077's turn ramp) are layered onto pc. The hacking-suppression datapoint (a quality score made a shortcut unprofitable) is replicable against our assertion suite. Domain is robotics/VLA; the theory is domain-free.

### The Filter Metric is Safety-Critical: Phantom Advantages in Group-Relative RL under Shaped Rewards (arXiv:2609.13866, 2026) (new, overnight)

- **Takeaway:** Under composite shaped rewards, "filtering... the shaped training score rather than the task outcome" lets all-fail groups with shaping spread pass the filter predicate; "standard-deviation normalization then promotes shaping differences among failures to full-size phantom advantages." Controlled GSM8K comparison at Qwen2.5-1.5B **with LoRA**: no filtering ends EM 0.080 ± 0.112, shaped-score filtering 0.040 ± 0.008, binary-outcome filtering 0.754 ± 0.005. On the verl DAPO trainer with model, data, reward and trainer fixed and only the metric changed, the score arm "requires no batch refill in any of 40 observed steps and ends at EM 0.160"; the accuracy arm refills 29/40 steps and ends at 0.763. "Disabling standard-deviation normalization avoids the observed collapse"; failure reproduces at 1.5B/7B on MATH and under GSPO. Prescription: "filtering under a composite reward should use a task-outcome signal whose semantics are independent of shaping."
- **Applies to us?** Strongly — a live config check, in our exact regime (LoRA, shaped partial credit, zero-advantage filtering): our filter keys on the full pc score, so all-fail groups with pc spread pass and their shaping differences become the group's only gradient — the phantom-advantage pattern. Our un-normalized advantages (Dr. GRPO setting) are the paper's own mitigation, but the clean pre-registration is a filter arm keyed on binary pass with pc kept for the advantage. Single-author, small arm count (four runs/arm); verify the mechanics against our own trainer logs before acting.

### RC-GRPO — Reward-Conditioned Group Relative Policy Optimization for Multi-Turn Tool Calling Agents (arXiv:2602.03025, 2026) (new, overnight)

- **Takeaway:** SFT-then-GRPO "can stall when within-group reward variation is low (e.g., more rollouts in a group receive the all 0 or all 1 reward), making the group-normalized advantage uninformative." RC-GRPO treats "exploration as a controllable steering problem via discrete reward tokens": first fine-tunes a Reward-Conditioned Trajectory Policy on mixed-quality trajectories with reward-goal special tokens injected into prompts, so the model can "generate distinct quality trajectories on demand"; then, during RL, samples diverse reward tokens within each GRPO group and conditions rollouts on them. On BFCL v4 multi-turn, Qwen-2.5-7B-Instruct "surpasses all closed-source API models."
- **Applies to us?** Partially — the RCTP stage is an SFT (non-compliant as published) and reward-conditioning tokens change the eval surface (ruling-gated). The transferable fragment is the variance-repair principle: within-group diversity can be *manufactured* by conditioning rather than paid for in resampling — the same trick as the prompt-population rollout groups in the prompt-optimization note. A prompt- or curriculum-side conditioning analogue stays inside the constraint.

### T²PO — Uncertainty-Guided Exploration Control for Stable Multi-Turn Agentic RL (arXiv:2605.02178, 2026; ICML 2026 Spotlight) (new, overnight)

- **Takeaway:** Instability in multi-turn RL "stems from inefficient exploration... policies continue to generate low-information actions that neither reduce uncertainty nor advance task progress," despite fine-grained credit and trajectory filtering. T²PO controls exploration at two granularities: token-level — monitor uncertainty dynamics and trigger a thinking intervention "once the marginal uncertainty change falls below a threshold"; turn-level — "identifies interactions with negligible exploration progress and dynamically resamples such turns to avoid wasted rollouts." Substantial gains in training stability, performance, and exploration efficiency on WebShop, ALFWorld, and Search QA.
- **Applies to us?** Applies — the turn-level piece is dynamic sampling moved one level down: resample *turns* that made no exploration progress instead of whole groups, which matches our rollout economics (a 25-turn episode is expensive; a wasted turn is cheap to redo before it compounds). "Low-information action" is our echo/repeat-turn signature formalized. The token-level thinking intervention needs reasoning-mode machinery we do not control; take the turn-level rule.

### Does RL Really Incentivize Reasoning Capacity Beyond the Base Model? (arXiv:2504.13837, 2025) (seed)

- **Takeaway:** Systematic pass@k study across model families, RLVR algorithms, and math/code/
  visual benchmarks: RLVR-trained models beat their base at small k but the base wins at large k —
  RLVR reshapes the distribution onto already-reachable solutions rather than creating new ones;
  six popular RLVR algorithms perform similarly; distillation does expand pattern coverage
  (NeurIPS 2025 oral).
- **Applies to us?** Directly — the formal statement of search-breadth collapse: channels tried
  3.19 → 1.56 is pass@k narrowing in miniature. Monitor within-group pass@8/16 as a leading
  collapse indicator; treat base-model breadth as the exploration budget to preserve; with
  no-SFT/no-distillation allowed, entropy-preserving updates are the only restoration lever.

### ProRL — Prolonged RL expands reasoning boundaries (arXiv:2505.24864, 2025) (seed)

- **Takeaway:** The counterpoint: with KL control, reference-policy resetting, and a diverse task
  suite, prolonged RL finds strategies the base model never samples even at large k — RL models
  beat the base at pass@k including where the base scores 0; boundary expansion correlates with
  base competence and training duration.
- **Applies to us?** Yes — the strongest published argument that staged/resumed training with
  fresh re-banded task pools (reference resetting in spirit) keeps expanding rather than
  saturating, and that task-suite diversity is co-equal with the optimizer. The never-pass tasks
  are attackable with duration + diversity, not proof of a ceiling.

### What pass@k Cannot Measure: Evaluating Diversity and Capability Retention after Post-Training (arXiv:2610.07405, 2026) (new, midday)

- **Takeaway:** Post-trains Qwen2.5-1.5B-Instruct with GRPO and rejection-sampling fine-tuning and
  finds "token entropy, answer entropy and unique-answer counts move in opposite directions under
  GRPO and RFT across three seeds" — "GRPO's correct-solution lexical diversity is 11-15% lower
  than RFT's... while pass@8 and pass@32 show no consistent winner." Introduces RD-pass@k ("the
  probability of observing at least two successful mechanisms") and RE-pass@k ("the expected
  effective number of successful modes within sampled subsets"); at k=16 RE distinguishes 21 of 245
  eligible equal-correctness comparisons versus 14 for approach coverage. The authors keep it
  honest: "aggregate reasoning-aware differences remain descriptive, and practical superiority over
  coverage is not established."
- **Applies to us?** Applies — the measurement half of the retention gap: pass@k-equal checkpoints
  can differ in retained mechanism diversity, which is the R3-gate question (does a conversion
  stage hold reads-style breadth at equal pass?) in miniature. RD-pass@k/RE-pass@k are computable
  from our existing per-task rollout logs (16-sample groups) without new runs. Caveats:
  single-stage post-training rather than across curriculum stages, math responses rather than
  multi-turn reads, 1.5B, and the authors' own superiority caveat — treat as instrument templates,
  not as established metrics.

### Clip-Low / Clip-High entropy shifts (arXiv:2509.26114, 2025) (seed)

- **Takeaway:** Shows the clipping parameters alone control entropy dynamics in RLVR: the lower
  clip increases entropy, the upper-clip term decreases it — and relaxing the upper clip (DAPO's
  Clip-Higher) prevents collapse; tuning them controls collapse and improves exploration (pass@k)
  throughout training.
- **Applies to us?** Yes — the cheapest single-knob experiment on this list: set ε_low = 0.2,
  ε_high ≈ 0.28 and watch within-group entropy and pass@8.

### Clip-Cov / KL-Cov (arXiv:2505.22617, 2025) (seed)

- **Takeaway:** An empirical entropy law R = −a·e^H + b: performance is bought with entropy and the
  ceiling is predictable at H = 0; Clip-Cov and KL-Cov clip or penalize updates on high-covariance
  tokens to escape the collapse.
- **Applies to us?** Yes — gives our entropy trajectory (0.46 → 0.31) a predicted ceiling and a
  published escape hatch. Math-domain evidence; agent transfer is extrapolation.

### Forking tokens (arXiv:2506.01939, 2025) (seed)

- **Takeaway:** Only ~20% of tokens — high-entropy "forking" tokens — carry the RL signal;
  restricting policy-gradient updates to forking tokens beats full-gradient updates on
  Qwen3-14B/32B (+4.8–11 AIME) and matches on Qwen3-8B (NeurIPS 2025).
- **Applies to us?** Yes, with a specific local reading: the decision after reading a date-bearing
  message is the fork; copying an epoch timestamp is low-entropy and barely touched by
  full-gradient RL. Masking updates to forking tokens concentrates signal on decisions. Requires
  token-level masking hooks; math-domain caveat applies.

### Revisiting Entropy in RL for Large Reasoning Models — Positive-Advantage Reweighting (arXiv:2511.05993, 2025) (seed)

- **Takeaway:** Identifies three entropy-controlling factors — clipping thresholds, number of
  off-policy updates, training-data diversity — and shows (theoretically and empirically) that
  positive-advantage tokens are the primary drivers of entropy collapse. PAR scales down loss
  weights on positive-advantage tokens to hold entropy while keeping pass@1 competitive (ACL 2026
  Findings).
- **Applies to us?** Yes on all three factors (our async off-policy caps are already conservative
  but worth revisiting against staleness logs); PAR is a small loss-weighting change,
  complementary to Clip-Higher.

### Spurious Rewards (arXiv:2506.10947, 2025) (seed)

- **Takeaway:** On Qwen models, GRPO with random rewards lifts MATH-500 by +21.4 (vs +29.1 for
  real rewards) via clipping bias that amplifies high-prior behaviors; the effect fails on
  Llama3/OLMo2.
- **Applies to us?** As an interpretation, not a technique: Qwen-family RL gains are partly prior
  amplification; where no prior exists (epoch decoding), RL alone will not conjure the behavior —
  create it first (curriculum), then amplify. Ablate with construct-matched controls, because
  Qwen-family numbers can flatter weak signals.

**Surveys.**

### The Landscape of Agentic Reinforcement Learning for LLMs (arXiv:2509.02547, 2025) (seed)

- **Takeaway:** The 500+-work survey formalizing the shift from the degenerate single-step MDP of
  preference-based post-training (one prompt, one response, T=1) to a POMDP (horizon >1, text+action
  action space, step-wise rewards, partial observability); taxonomy of capabilities × applications;
  consolidates environments and frameworks. ⚠️ An "L0/L1/L2" level taxonomy attributed to this
  survey could not be verified — the informal community shorthand maps to single-turn RLVR /
  agentic RL proper / RL-optimized infrastructure.
- **Applies to us?** Two anchors: the preference-posttraining-vs-POMDP framing is the clean
  justification for step-level credit (our GRPO is single-turn-shaped despite a multi-turn
  problem), and its "amplifier vs new-knowledge" debate frames the ceiling question (Yue et al. vs
  ProRL).

### From Reasoning to Agentic: Credit Assignment in RL for LLMs (arXiv:2604.09459, 2026) (new)

- **Takeaway:** Synthesizes 69 papers (56 core credit-assignment methods, Jan 2024 – Jul 2026)
  under a granularity-by-methodology taxonomy plus a six-diagnostic framework mapping assumption
  breaks — transition non-closure, partial observability, limited replay, heterogeneous actions,
  weak intermediate verifiability, agent coupling — to estimators and evaluation controls. Shows
  text-only histories can leave even the sign of credit unidentified; introduces a reporting card
  linking each claim to its estimand, evidence provenance, and falsification test.
- **Applies to us?** Applies — the six assumption breaks read like our failure ledger
  (deterministic single-check failures; all-fail groups with mixed partial credit). Use the
  diagnostics to choose the next credit-assignment method and to pre-register its evaluation
  controls.

## Registered adjacent papers (seed; full entries belong to other topic notes)

One-line registry so nothing cited in the seed pass is lost; each belongs to a sibling topic
(synthetic environments, curriculum/task authoring, adapter merging, memory, temporal capability):

- **SynthAPIs** (arXiv:2610.37648, 2026) — environment-scaling law: across 458,752 tasks and 849
  trained models, scaling tool and database diversity beats increasing task count as budgets grow,
  and complexity yields larger gains. Directly informs synthetic-task diversity axes (schemas,
  field formats including date formats, tool rosters).
- **SynthAgent** (arXiv:2601.22511, 2026) — teacher-authored mock worlds, deliberately
  underspecified instructions with a user simulator, rubrics crediting subgoals AND penalizing
  forbidden behaviors; small models beat larger baselines across 14 datasets. Reward-side
  decoupling of restraint from completion.
- **AgentGym** (arXiv:2406.04151, 2024) — unified multi-environment framework plus AgentEvol
  self-evolution; isolated single environments produce specialists (our env is deliberately
  narrow).
- **Agent-World** (arXiv:2604.18292, 2026) — self-evolving training arena co-evolving agent
  policies with synthesized environments (citation metadata verified via the ARPO repository in the
  seed pass).
- **EnvGen** (arXiv:2403.12014, 2024) — an LLM adaptively generates training environments
  targeting an RL agent's measured deficiencies; beats fixed curricula (COLM 2024).
- **Self-Challenging agents** (arXiv:2506.01716, 2025) — the agent emits Code-as-Task (instruction
  + verification function + tests) and trains on self-authored tasks; >2× for Llama-3.1-8B on
  M³ToolEval and TauBench. Student-authored task generation stays inside our constraint (verifier
  = world checks; the teacher only filters).
- **Self-play SWE-RL (SSR)** (arXiv:2512.18552, 2025) — self-play inject-and-repair of synthetic
  bugs specified as test patches; +10.4 SWE-bench Verified over the human-data baseline,
  transferring to natural-language issues (ICML 2026). Inject-then-repair generates exactly-hard
  near-miss tasks for free.
- **Absolute Zero Reasoner** (arXiv:2505.03335, 2025) — one model proposes tasks maximizing its
  own learning progress; a code executor validates both proposals and solutions; zero external
  data. Known failure mode is verifier hacking — leak/solvability gates must scale with task
  volume.
- **Language Self-Play** (arXiv:2509.07414, 2025) — data-free self-play framing for language
  agents.
- **rStar-Math** (arXiv:2501.04519, 2025) — MCTS-guided self-evolution; 1.5–7B models rival
  o1-preview without distillation from superior models (ICML 2025); its process preference model
  is SL-trained — non-compliant for us as published. Compliant fragment: tree rollouts used only
  to construct training groups.
- **UI-TARS** (arXiv:2501.12326, 2025) — native GUI agent beating Claude on OSWorld (24.6 vs
  22.0) and GPT-4o on AndroidWorld (46.6 vs 34.5); pipeline is SFT-heavy (non-compliant
  contrast). Fragment: iterative training on reflective online traces.
- **LoRA Soups** (arXiv:2410.13025, 2024) / **Model Soups** (arXiv:2203.05479, 2022) /
  **WiSE-FT** (arXiv:2109.01903, 2021) — adapter/model averaging; LoRA Soups reports weighted
  concatenation beating data mixing for skill composition (+43%/+12% over baselines). Averaging RL
  adapters is unproven and on the human-ruling list (default NO).
- **Memory-R1** (arXiv:2508.19828, 2025) — RL-trained memory manager (ADD/UPDATE/DELETE/NOOP),
  152 training pairs, generalizes 3B–14B; memory tools change the eval surface → ruling needed.
- **PRIMETIME** (arXiv:2504.16155, 2025) — even frontier models fail primitives like adding 250
  calendar days to an ISO 8601 datetime: temporal capability is discrete, not a scale artifact.
- **LLMs Can Learn Temporal Reasoning** (arXiv:2401.06853, 2024) — temporal gains via SFT
  (non-compliant contrast for the DATE rung).
- **Temporal-benchmark diagnosis** (arXiv:2610.29507, 2026) — temporal benchmarks conflate
  arithmetic vs semantics; diagnose before training.
- **Math-Shepherd** (arXiv:2312.08935, 2023) — step-value labels via Monte-Carlo rollouts without
  human annotation; step-by-step PPO lifts Mistral-7B GSM8K 77.9 → 84.1. An env-outcome-trained
  scorer enters the reward path → ruling needed (same family as WebRL's outcome-supervised reward
  model).
- **SFT vs RL early comparison** (arXiv:2501.17161, 2025) — systematic comparison supporting "SFT
  stabilizes format, RL generalizes"; backs SFT-free pipelines when the base already parses calls.
- **Tool-Star** (arXiv:2505.16410, 2025) — multi-tool RL with Self-Critic RL; marginal for our
  fixed per-task toolsets.
- **AutomationBench** (arXiv:2604.18934, 2026) — the benchmark paper; the public leaderboard shows
  efficiency-class models at the top (a 62.2% flash-class model), i.e. the eval is not saturated by
  scale — model class is not destiny on workflow-orchestration tasks.
- **TraceGym / Envs-FORGE** — cited in the seed pass as small-model failure-targeted synthesis
  priors (+0.3–2 gains) but without arXiv IDs; re-source before citing onward.

### Also ingested this pass (2026-12-26 evening, compact — #E084 adapter-averaging searches)

- **NExt — Low-rank Optimization Trajectories Modeling for LLM RLVR Acceleration**
  (arXiv:[2604.11446](https://arxiv.org/abs/2604.11446), 2026) — Empirically finds that
  during LoRA-RLVR training "the rank-1 subspace of the model does not evolve linearly,
  and its dominance over the original parameters is further amplified during LoRA
  training"; prior linear parameter extrapolation is therefore insufficient, and NExt
  trains a predictor over rank-1 subspaces extracted at multiple steps to extrapolate the
  low-rank trajectory non-linearly, cutting RLVR compute ~37.5%. **For the #E084
  adapter-averaging pilot:** the dominant subspace of a LoRA-RLVR run moves non-linearly,
  so a checkpoint average is not a point on the optimization trajectory — the pilot's
  parity gates are the right pre-flight, and rank-1 subspace extraction is the cheap
  diagnostic for whether two adapters even share a dominant direction. Full entry belongs
  to [lora-peft-for-rl.md](lora-peft-for-rl.md) (spectral concentration under RLVR).
- **LambdaMix — Steerable Multi-Objective Group-Relative Preference Optimization with
  Jointly Trained Low-Rank Adapters** (arXiv:[2611.09634](https://arxiv.org/abs/2611.09634),
  2026) — "Jointly trains one low-rank adapter per objective over a frozen base model,"
  with a preference vector selecting the adapter mixture at inference; achieves "higher
  hypervolume than all evaluated conditioned and policy merging baselines" with "fewer
  training completions" and "fewer adapter parameters than a set of GRPO specialist
  policies." **For #E084:** published evidence that weighted LoRA mixtures stay steerable
  under group-relative online RL (mixture weights are a live dial, not just uniform
  0.5/0.5) — in the multi-objective setting rather than same-run consolidation. Full
  entry belongs to [lora-peft-for-rl.md](lora-peft-for-rl.md).

### Also ingested this pass (2026-12-27 morning, compact — routed async-RL lead)

- **Hydra — Scaling Multi-Agent Reinforcement Learning for Research**
  (arXiv:[2612.35149](https://arxiv.org/abs/2612.35149), 2026) — Routed by the tools
  pass; fetched and verified. "A scalable asynchronous multi-agent reinforcement
  learning (RL) system for research" in which "teams of agents run web searches and
  parse pages in a code-execution sandbox and coordinate through direct peer
  messaging," trained "from a 321B-parameter GLM-5.3-Flash base model ... on a web
  curriculum of open-ended tasks verified directly against retrieved web sources, with
  large-scale asynchronous RL." The fragment that transfers is its reward-design
  insight: "pricing web tools and model tokens on one scale while filtering tied
  rollout groups keeps deep research from being cut short by cost penalties." Read
  against our filter-metric semantics (mechanistic gloss ours; full text unread): once a
  joint latency-and-tool-cost penalty enters the reward (their companion insight), tied
  groups must be filtered or the cost dimension becomes the within-group variance the
  policy minimizes — the #E077 collapse mechanism (arXiv:2612.23441, reward-design.md)
  and the phantom-advantage channel (arXiv:2609.13866) stated as one design rule, with
  one-scale pricing closing the cross-resource gaming route. Off-lens: multi-agent
  peer-messaging coordination, live-web verification, 321B scale (our regime is one
  policy, 25 turns, 4B); its budget findings ("a trained low-effort model can outperform
  the untrained base model at max effort"; "at larger total token budgets, one policy
  trained across reasoning efforts outperforms a separate policy for each effort") are
  reasoning-effort datapoints beside arXiv:2610.28409, not step credit. The
  GLM-5.3-Flash 321B async multi-agent RL lineage datapoint belongs to
  [glm-qwen-recipes.md](glm-qwen-recipes.md) — routed, not duplicated here.

### Also ingested this pass (2026-12-28 overnight, compact — exp091 PG-replay mechanics and zero-variance sweep)

- **ReFlow — Replay-Driven Decoupling for Efficient RL Post-Training**
  (arXiv:[2610.21640](https://arxiv.org/abs/2610.21640), 2026) — Systems-algorithm
  co-design whose "key insight is that, unlike existing RL frameworks which consume each
  trajectory only once, experience replay of recent trajectories enables effective
  sample reuse, thereby amortizing the high cost of rollout generation without incurring
  excessive policy staleness"; a "dual replay data cycle supports efficient experience
  reuse while balancing training throughput and optimization stability," reaching "up to
  2.06×" throughput over synchronous and asynchronous systems "while maintaining
  comparable or better model performance," including multi-turn agentic workloads.
  **For exp091:** the systems-side staleness bound for recent-own-trajectory replay —
  throughput is not our constraint, but its stability finding (recent-trajectory replay
  does not degrade model quality) is corroborating evidence for the arm's one-pass
  chronological design, and its throughput/stability dual cycle is the published frame
  if replay ever widens beyond one pass. Off-lens: single-turn reasoning plus agentic
  coding benchmarks, system-level contribution.
- **EPIC — Rethinking Trust Regions for Autoregressive LLM Policies via Exact-KL Prefix
  Importance-Ratio Clipping** (arXiv:[2610.29999](https://arxiv.org/abs/2610.29999),
  2026) — "Standard token-level clipping measures policy change only through the
  conditional probability of the current token, while the prefix conditioning context is
  itself generated by the policy," a mismatch that "becomes especially consequential in
  long-response and off-policy training"; reformulating autoregressive generation as a
  finite-horizon MDP "identifies the cumulative likelihood ratio of the generated prefix
  as the exact importance weight for each stepwise policy-improvement term," yielding "a
  prefix-level trust region using the exact reverse-KL coordinate r−1−log r" that
  "directly regulates prefix-level policy drift." **For exp091:** replayed own
  trajectories are off-policy data whose drift accumulates multiplicatively across the
  prefix — the arm's clip-frac stop-draw reads the per-token ratio and can miss
  prefix-level drift, so a prefix-level ratio/KL readout is the cheap upgrade to the
  stop-draw guard. Caveats: sparse-MoE focus, math domain; our divergence-based trust
  region anchors in parameter space rather than EPIC's prefix space.
- **HiVa-GRPO — Calibrated Hints and Harder Variants for Reinforcement Learning of
  Verilog Generation** (arXiv:[2612.40506](https://arxiv.org/abs/2612.40506), 2026) —
  Both zero-variance regimes repaired by group *addition* rather than discard: "when the
  policy passes every rollout, the group has no gradient, and when it fails every
  rollout, the partial-credit reward at best favors slightly better incorrect designs";
  unsolvable problems "receive hinted specifications that make them easier," mastered
  problems "receive harder variants with their own reference design and testbench,
  accepted only after simulation checks," every hint and variant is "calibrated on the
  policy," and "the method only adds training groups, so every update of vanilla GRPO is
  kept" (71.3% VerilogEval v2 at 7B; +1.9 to +4.7 pass@1 on three other models).
  **For the zero-variance cluster:** the all-pass pole gets verified harder variants
  instead of removal — the published alternative to #E090's scheduled solved-row retest
  and a repair shape for the filter-induced update-mixture drift the curriculum cluster
  documents. The hint half belongs to [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md)'s
  hint cluster (PSP / PATH-GRPO lineage); domain is Verilog with simulation-verified
  variants.

### Also ingested this pass (2026-12-28 midday, compact — token-credit and averaging-axis sweep)

- **DelTA — Discriminative Token Credit Assignment for Reinforcement Learning from
  Verifiable Rewards** (arXiv:[2605.21467](https://arxiv.org/abs/2605.21467), 2026) —
  Discriminator view of the RLVR update: the policy-gradient direction "implicitly
  acts as a linear discriminator over token-gradient vectors," with positive- and
  negative-side centroids formed by advantage-weighted averaging of those vectors —
  and the centroids "can be dominated by shared high-frequency patterns, such as
  formatting tokens, diluting sparse yet discriminative directions." DelTA estimates
  token coefficients that "amplify side-specific token-gradient directions and
  downweight shared or weakly discriminative ones," reweighting "a self-normalized
  RLVR surrogate" (+3.26/+2.62 average points over the strongest same-scale baselines
  at Qwen3-8B-Base/14B-Base across seven math benchmarks). **For the step-credit arm
  family:** the formatting-token dilution mechanism is the caution our token mass
  makes concrete — tool-call JSON is exactly the shared high-frequency pattern whose
  gradient dominance drowns decision-token credit — and DelTA joins ARG/TACE as a
  reweighting form (discriminative side-contrast, failure-agnostic). Math-only
  evidence, May 2026.
- **RL spikes hijack EMA weights (FREELUNCH/ZeRO-2 deconstruction)**
  (arXiv:[2612.40610](https://arxiv.org/abs/2612.40610), 2026) — A selective
  full-parameter post-training systems study (stock ZeRO-2 + vLLM, 14B) whose one
  on-axis fragment is an RL-meets-averaging caution: "RL spikes hijack post-EMA
  scores (mitigated offline by pre-EMA L1)" — exponentially averaged weights are
  contaminated by RL loss spikes, and pre-spike selection restores the read. **For
  the averaging cluster (#E084/#E088):** published corroboration that weight
  averaging under RL is spike-aware — the exp089 sibling's late s910 collapse is
  exactly the contaminating event class, and the parity-gated pre-flight the blends
  already run is the selection rule the fragment names. Off-lens remainder: ZeRO-2
  optimizer-state corruption, frozen-prefix backward-cost laws, SFT-focused, two
  authors.

### Also ingested this pass (2026-12-28 evening, compact — routed async/resampling leads + fresh-GRPO sweep)

- **REINFORCE-K — Stable Asynchronous RL with KL-Regularized Importance Sampling**
  (arXiv:[2612.27713](https://arxiv.org/abs/2612.27713), 2026; routed from
  tool-use-training.md) — Diagnoses the async mismatch our stack also carries: "the
  rollout engine and the learner assign different probabilities to the same token,
  because the engine's weights are older (weight lag) and its numerical kernels
  differ (kernel mismatch)," while masks and clipping "buy stability by giving up
  exactness." REINFORCE-K "keeps unclipped IS and adds one loss term, a forward-KL
  penalty that keeps the learner close to the probabilities the engine recorded,"
  proven to bound importance-weight variance "for bounded ratios, while the reward
  update of each token stays unbiased." On "long-horizon tool-calling agents in real
  software environments" it "gives the best held-out result on a 35B
  mixture-of-experts model, and it keeps a weaker, dense 9B model training where a
  sample mask collapses," remaining "stable at larger policy lags." **For the async
  cluster:** the fourth published stabilization form beside GGPO's ratio-free
  objective, NPO's moving anchor, and EPIC's prefix trust region — one forward-KL
  term on engine-recorded probabilities, composable with our divergence-based trust
  region; our conservative off-policy caps are the dial it prices. Caveats: 9B/35B
  arms, reasoning + tool-calling domains, ten authors.
- **ST-DAG — Verified State-Transition DAG for Efficient Agentic Reinforcement
  Learning Rollouts** (arXiv:[2612.21412](https://arxiv.org/abs/2612.21412), 2026;
  routed from tool-use-training.md) — Rollout-side tool-result reuse for sibling
  groups: "organizes sibling rollouts into a shared directed acyclic graph of
  verified state transitions," reusing "a recorded transition only when the current
  environment satisfies its state conditions," merging concurrent requests for the
  same transition, and storing "a transition for reuse only after a verification run
  on an isolated state copy reproduces the tool result and updated state produced by
  the real execution." Up to 3.958× tool-serving speedup over no cache and 1.697×
  over exact-history caching "with no degradation in RL rewards," with "replay rate
  and tool-serving speedup increas[ing] with the number of sibling rollouts."
  **For our stack:** our sibling groups (16 rollouts of one deterministic task) are
  the ideal instance — the verification condition is trivially met in the mock world,
  so this is a serving-cost dial, not a learning-signal change; pairs with the
  state-restore machinery CRR/FocalRL price. Systems contribution, six benchmarks,
  no learning-side claims.
- **PaRe — Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL**
  (arXiv:[2612.07066](https://arxiv.org/abs/2612.07066), 2026; routed from
  tool-use-training.md) — Rollout-allocation form of the capability-region idea:
  "identifies frontier states near the model's capability boundary and directs
  further reasoning and training toward them," selecting "promising resampling
  points using entropy weighted criterion residuals" and resuming "exploration from
  the selected workspace snapshots." On ClawGym with a Qwen3-4B agent it "achieves
  higher Average@3 and Best-of-3 scores than GRPO after 100 training steps" while
  reducing "wall-clock time by 8.3% and training tokens by 12.5%." **For the
  resampling/snapshot cluster:** joins RIDGE (posterior banding) and TSC
  (pre-generation selection) with a third selection signal — state-level frontier
  identification with snapshot restore, the Depth-Before-Breadth capability region
  instantiated as a rollout allocator; snapshot restore is free in our deterministic
  world. Caveats: 5 pages, ClawGym only, ten authors.
- **KuaFu-Credit — Reward-Penalty Decoupling and Turn-Level Differencing for Credit
  Assignment in Long-Horizon RL with Lifelong User Memory**
  (arXiv:[2612.01942](https://arxiv.org/abs/2612.01942), 2026; routed from
  curriculum-and-staged-rl.md as agentic-rl territory) — Turn-level credit with the
  quality and penalty axes separated: conventional GRPO "obscure[s] individual turns'
  contributions, carrying over scores from inherited memory, and entangling quality
  with penalties," so each turn's advantage "combines a trajectory-level baseline
  with separately normalized quality and penalty differences"; counterfactual
  differencing "re-evaluates the previous turn's memory objects using the current
  turn's input, holding the evaluation input fixed" to cut inherited-memory
  contamination; and "a penalty-weight curriculum counteracts collapse to empty
  memory output." On an SFT-tuned Qwen3.5-4B: +1.8 points over the SFT base, +3.0
  with the curriculum; removing axis decoupling costs −0.7. **For the restraint
  axis:** the separately-normalized quality/ penalty axes are the estimator-side form
  of our act/abstain coupling complaint (group normalization silently rewriting
  designed penalties — arXiv:2608.00301, reward-design.md), and its
  empty-output-collapse-plus-curriculum is the #E077 inaction-trap family at our
  exact base model. Off-lens domain (advertising/user-memory construction, SFT base,
  dense rewards); registered for the decoupling rule, not the domain.

### Also ingested this pass (2026-12-29 overnight, compact — routed DiPO fragment + engine-mismatch sweep)

- **KPop — Bounding Token Divergence to Unlock Stable Reinforcement Learning for
  Large Language Models** (arXiv:[2612.42394](https://arxiv.org/abs/2612.42394),
  2026) — The IcePop successor for the train–rollout engine mismatch REINFORCE-K
  diagnoses ("separate inference and training engines that, despite sharing
  identical weights, assign different token-level probabilities due to
  floating-point non-determinism and stochastic expert routing"): analysis shows
  "any constant ratio threshold over-masks low-probability tokens because the softmax
  partition function attenuates perturbations for frequent tokens while leaving rare
  tokens disproportionately vulnerable," so KPop "replaces the fixed ratio window
  with a symmetric binary KL divergence criterion" that "naturally widens its
  tolerance at low token probability and tightens it at high probability." Dense and
  MoE math arms "retain significantly more rare-token gradient signal than existing
  methods while improving both training stability and final evaluation accuracy."
  **For the async cluster:** the heteroscedastic masking upgrade for our own
  engine-mismatch dial — the collapse monitor (arXiv:2612.39594) watches the
  train–rollout logprob mismatch train-side, and KPop prices the mask side: a fixed
  ratio window taxes exactly the rare decision tokens that carry step-credit signal,
  so any masking the async caps impose should be heteroscedastic, not constant.
  Math domain; MoE-heavy.
- **DiPO — Disentangled Perplexity Policy Optimization for Fine-grained
  Exploration-Exploitation Trade-Off** (arXiv:[2604.13902](https://arxiv.org/abs/2604.13902),
  2026; rev. v2 2026-12-12; routed by the 2026-12-28 night tools pass) —
  Perplexity-keyed sample-space banding: "a perplexity space disentangling strategy
  that divides the sample space into distinct exploration (high perplexity) and
  exploitation (low perplexity) subspaces," with "bidirectional reward allocation
  ... with a minimum impact on verification rewards"; evaluated on mathematical
  reasoning and function calling (no numbers in the abstract). **For the
  zero-variance cluster:** a fifth selection-side key beside pass rate (Tool-R1's
  banding), predicted splits (TSC), posterior variance (RIDGE), and
  uncertainty-consistency (arXiv:2601.22595) — perplexity is computable
  pre-generation and maps onto our never-pass pool (high-perplexity,
  exploration-subspace) vs mastered rows (low-perplexity, exploitation-subspace),
  the #E090 scheduled-retest logic in a different key. Function-calling arm is the
  domain neighbor; abstract-level only, v2 revision history unread.

### Also ingested this pass (2026-12-29 midday, compact — routed leads)

- **GoodRUA — A Practical Recipe for Efficient Post-Training of Robot-Use
  Agents** (arXiv:[2612.44628](https://arxiv.org/abs/2612.44628), 2026; routed by
  the 2026-12-29 overnight distillation pass; full text read) — Under binary
  terminal rewards, GRPO's mixed-group yield collapses at both tails: "all-success
  rollout groups waste computational resources on already-mastered layouts, while
  all-failure groups provide no learning signal, causing exploration to stall."
  Dynamic quota sampling partitions training layouts into four buckets keyed on
  the latest realized student win count k(s) (medium 1≤k≤G−2, near-saturation
  k=G−1, coverage k∈{G, unsampled}, all-fail k=0), dispatches integer per-bucket
  quotas with per-layout cooldowns, an explicit cross-bucket fallback cost,
  per-task caps, and recent-window diversity re-ranking — "increases the
  proportion of informative rollout groups from 17.9% to 51.0%, achieving a 3.37×
  speedup in rollout collection and a 2.42× speedup in overall online training"
  and +6.50 points over the filtering-and-downweighting baseline at matched
  updates. Two measured laws matter for us: the k=1 vs k=7 asymmetry (69.32% vs
  51.90% empirical yield against identical symmetric mixed-group predictions) —
  realized last-group win counts beat smoothed probability estimates as the
  banding key — and the bucket-yield stratification (medium 80.62% vs coverage
  31.75%), the allocation-side form of our 0.21-0.34 zero-advantage share. Its
  corrective on-policy distillation ("a teacher provides corrections at
  intermediate states of unsuccessful student trajectories," action-masked,
  replay-verified, decoupled from group rewards) is the SPLICE/PATH-GRPO
  constraint-banned family — unprivileged-teacher and replay-verification are the
  new details, but teacher tokens still enter the loss, so it registers as the
  banned pole (TRACE self-guidance stays the legal counterpart). **For #E090:**
  the four-bucket scheduler with cooldown-constrained coverage quotas and
  reserve-budget all-fail probing is the published, quantified instance of
  "mastered rows are never routed out" + "failed rows probed at reserved quota" —
  the closest published mechanical template for the carrier arm's scheduling, and
  a published allocation-vs-filtering config diff at matched updates (the
  comparison our own config diff still lacks at multi-turn partial credit).
  Caveats: robot manipulation with VLMs, binary terminal rewards, SFT
  initialization, 27B backbone, three authors, 9 pages; group-consistent visual
  augmentation is off-lens.
- **AutoForge / ERPO — Automated Environment Synthesis for Agentic Reinforcement
  Learning** (arXiv:[2512.22857](https://arxiv.org/abs/2512.22857), 2025; routed
  by the 2026-12-29 morning synthetic-data pass, which carried the environment
  half and passed the algorithm half here; full text read) — ERPO extends GRPO
  four ways for multi-environment agentic RL: user-centered rollouts with a
  simulated user, interleaved thinking retention, masking of trajectories where
  the simulated user erred (MEU, an LLM-as-judge filter keeping user-fault
  failures out of advantage and loss), and environment-level advantage
  estimation — "we extend the native GRPO's group-level advantage estimation to
  an environment-level formulation, which effectively mitigates the impact of
  outlier samples on the standard deviation": the mean stays group-level, the
  std is pooled across all questions of an environment
  (A = (R − mean(group))/std(environment)), motivated by group-level std
  estimates being "unstable and overly sensitive to outliers, particularly when
  the group size is small or the return distribution is heavy-tailed."
  **For our stack:** mostly inert as published — we run un-normalized (Dr. GRPO)
  advantages, so there is no std to stabilize, and the phantom-advantage audit
  already names std-normalization itself as the collapse channel under shaped
  rewards; the pooled-std form is the stabilize-the-normalization alternative for
  any future normalized arm (composing with TACE's S1, which stays on the study
  list) and the named estimator shape an S-axis profiles-per-task pool (#E076)
  would need if rollouts ever spanned profiles of one task. MEU has no analogue
  in our user-free deterministic loop (defective-authored-task risk is handled at
  authoring time, and online environment repair, arXiv:2611.32037, owns the
  training-time half). The synthesis half (tool-DAG task blueprinting, binary
  final-state-equality rewards) is carried in kind by EnvFactory/AWM per the
  routing note, and the pipeline is SFT-cold-start as published; τ/τ²/VitaBench
  evaluations, 30B-A3B backbone, 13 authors. The routing closes: nothing here
  displaces registered machinery.

### Also ingested this pass (2026-12-31 midday, compact — the routed de-zeroing cluster + fresh-sweep finds)

- **MDP-GRPO — Stabilized Group Relative Policy Optimization for
  Multi-Constraint Instruction Following**
  (arXiv:[2606.06058](https://arxiv.org/abs/2606.06058), 2026; ACL 2026
  Main; routed lead) — Formalizes "three pathologies of z-score group
  normalization" under "discrete, low-dispersion rewards, where within-group
  reward distributions are frequently homogeneous": low-variance
  amplification, mean-centering blindness, and zero-variance collapse — the
  nearest published formal statement of a many-check composite's
  group-statistics regime, and confirmatory to the config we already run
  (un-normalized Dr. GRPO advantages remove the amplification pathology; the
  zero-advantage filter drops the collapse; CIPS registers the centering
  half). Repairs are composites of registered families — multi-temperature
  sampling to increase reward dispersion (the ERPO/arXiv:2511.04800
  variance-manufacture form), dual-anchor advantages restoring gradients in
  homogeneous groups (the Sign/RL-ZVP family), prospect-theoretic violation
  shaping, asymmetric KL — with up to 5.0% strict constraint satisfaction
  over GRPO on Llama-3.2-3B at FollowBench/IFEval and "stable convergence
  with small group sizes while preserving general capabilities on MMLU and
  ARC." Registered for the formalization under multi-constraint discrete
  rewards, not the repairs.
- **Prompt Replay — speeding up GRPO with on-policy reuse of high-signal
  prompts** (arXiv:[2603.21177](https://arxiv.org/abs/2603.21177), 2026;
  routed lead) — Selection-side buffer reuse that "reuses prompts only (not
  trajectories), to preserve on-policy optimization," inserting
  medium-difficulty prompts into a buffer and "prioritiz[ing] prompts closer
  to a pass rate of 0.5 ... to maximize the advantage, thus learning
  signal," with cooldown steps and max-reuse caps. Reduces zero-variance
  prompts and shows faster initial accuracy gains, "yet, it plateaus and
  converges with the baseline, as too aggressive configuration was used" —
  the honest negative that prices the aggressiveness dial. Also observes
  that "Qwen2.5-Math can exhibit spurious-reward effects that invalidates
  ablations," independent corroboration of the random/constant-reward
  control discipline (arXiv:2506.10947 / 2512.16912, reward-design.md).
  Confirmatory to the selection-side menu (TSC/RIDGE/GoodRUA/BRACE); the
  pass-rate-0.5 key is the published form of the ~50%-pass informative band
  the re-banding already targets.
- **Query recycling — recycling zero-variance queries during training**
  (arXiv:[2606.10709](https://arxiv.org/abs/2606.10709), 2026; fresh
  zero-variance sweep find) — The pool-return form of the same idea:
  zero-variance queries go back to a mutable pool "so that the effective
  training distribution co-evolves with the policy," with recycled queries
  supplying "roughly three quarters of the effective batch by the end of
  training" (1.7B agentic search, seven multi-hop QA benchmarks). The
  co-evolution datapoint matters for #E090-style scheduled retests:
  degenerate-group status is dynamic — queries flip between zero-variance
  and signal-bearing states as the policy moves — so static banding
  under-uses recoverable prompts.
- **EP-GRPO — Entropy-Progress Aligned GRPO with Implicit Process
  Guidance** (arXiv:[2605.04960](https://arxiv.org/abs/2605.04960), 2026;
  routed lead) — Entropy-gated modulation of high-entropy "decision pivots"
  plus "implicit process signals from policy divergence anchored to outcome
  advantages" (SC-GRPO's self-conditioned-KL kin, no external reward models)
  plus "cumulative entropy mapping that enables progress-aligned advantage
  normalization, naturally maintaining gradient flow under zero reward
  variance." The zero-variance half keys gradient-bearing normalization on
  policy-side entropy rather than task-outcome semantics — the exact keying
  the filter-metric rule (arXiv:2609.13866) warns against under composite
  rewards — so it registers as the entropy-keyed pole with that caution
  attached, not as a config candidate. Math-only preprint, no venue.
- **CAST — Non-Privileged Clipped Asymmetric Self-Teaching with Advantage
  Flipping for GRPO** (arXiv:[2606.00172](https://arxiv.org/abs/2606.00172),
  2026; routed lead) — The OPSD family's answer-free boundary claim: "does
  not require reference-solution-conditioned teacher scoring," keeps "the
  verifier-grounded GRPO objective" while a stop-gradient self-teacher
  shapes token-level advantages by trajectory correctness, with
  "bidirectional local advantage sign reversal" (bounded: teacher-negative
  tokens in correct trajectories can go negative, teacher-positive tokens in
  incorrect ones can go positive); zero-variance groups get "bounded
  sign-constrained base advantages" — the RL-ZVP/Sign operation again. Its
  measured diagnostics ("OPSD signals behave differently on correct and
  incorrect rollouts, with teacher-positive and teacher-negative gap signals
  exhibiting different noise profiles") is the load-bearing fragment; the
  self-teacher core is the standing constraint-ruling family
  (CrEST/RICA/iStar), so as published it is not buildable here. Math-only,
  10 pages, no venue.
- **Selective Rollout — Mid-Trajectory Termination for Multi-Sample Agent
  RL** (arXiv:[2605.05802](https://arxiv.org/abs/2605.05802), 2026; fresh
  zero-variance sweep find) — The zero-variance cluster's mid-rollout
  operation: "when the parallel rollouts have already converged on the same
  action prefix, the group is on track to produce a single reward, and we
  can stop early" — a one-parameter gate on the mean pairwise prefix edit
  distance between partial action sequences. On ALFWorld GRPO (Qwen2.5-7B,
  four seeds): 10.7% faster wall-clock (bootstrap CI excludes 0), +2.5 pp
  held-out success, "with the held-out gain tracing to a measurable
  reduction in zero-advantage gradient-batch dilution." Directly on-lens
  for our rollout economics: a 25-turn episode is the expensive unit and
  the 0.21–0.34 degenerate share is currently paid in full before the
  filter drops it; the prefix-convergence gate is computable from our
  sibling groups with no new machinery and pairs with T²PO's
  resample-wasted-turns rule as its cheaper stop-side sibling. Caveats: two
  authors, ALFWorld-only, 7B, no partial-credit arm.
- **ARCUS — Prompts Live on an Arc: Gaussian Curricula in Fisher–Rao
  Coordinates for Rollout-Efficient GRPO**
  (arXiv:[2609.38018](https://arxiv.org/abs/2609.38018), 2026; fresh
  zero-variance sweep find) — The selection-side menu's geometric member:
  GRPO "comes with a natural coordinate for pass rates: the arc length
  ψ=arcsin√p on the Bernoulli Fisher–Rao manifold," where "the probability
  of a zero-variance group is bounded by two Gaussian boundary layers of
  width 1/√(2G)" — a closed-form degenerate-group probability at group size
  G that prices our G=16 setting against the group-std identity's sampling
  corollary — and the pass@k and pass^k objective gradients are "Gaussians
  whose center and width follow from k in closed form," so "choosing its
  center amounts to choosing the objective" (the budget-objective dial BDRL
  registers, in sampler form). Kalman-filtered per-prompt tracking plus an
  objective-matched kernel; +2.8–2.9 over GRPO and 48–57% fewer rollouts
  than dynamic sampling across six math benchmarks, three backbones. Joins
  TSC/RIDGE/GoodRUA/DiPO/BRACE as a selection key; the boundary-layer bound
  is the theory datapoint the cluster lacked.
- **HiDiffTIR — Hierarchical Difficulty-Aware Policy Optimization for
  Multi-Turn Tool-Integrated Reasoning**
  (arXiv:[2608.21863](https://arxiv.org/abs/2608.21863), 2026; EMNLP 2026
  Findings; fresh credit-assignment sweep find) — Turn-level menu member:
  "difficulty-aware credit assignment at both trajectory and turn levels"
  that distinguishes "trivial and challenging tool-use patterns" GRPO
  treats equally, "without additional supervision, relying solely on
  group-level statistics derived from standard RL rollouts." On-lens as the
  supervision-free, group-statistics-keyed member (no judge, no
  annotations, config-level); must clear the uniform-spreading control
  (arXiv:2609.02417) at matched concentration, and PlanPO is its
  efficiency-keyed sibling (both re-weight among same-outcome trajectories).
  Three tool-using benchmarks; the difficulty estimator details join the
  full-text queue.
- **Dr.Credit — Rubric-Grounded Process Credit Assignment for Deep Research
  Agents** (arXiv:[2609.34296](https://arxiv.org/abs/2609.34296), 2026;
  fresh credit-assignment sweep find) — The first-hit-marking cluster's
  rubric-history member: tool information is "assessed for the additional
  support it provides toward satisfying each rubric relative to that
  rubric's history of accepted support," so credit "distinguishes new
  support from evidence already present in the trajectory while recognizing
  partial support" — the single-use monotonic frontier (SCPO/STAMP/EG-GRPO)
  generalized to graded partial support, combined with GRPO outcome
  advantages at an 8B backbone. The nearest published shape to the
  assertion-suite marking question (per-rubric accepted-support histories ≈
  per-assertion state-diff tracking); deep-research domain, abstract-level
  verification.

### Also ingested this pass (2027-01-01, compact — the routed Hedge-Bench credit half + fresh-GRPO stratum finds)

- **Hedge-Bench training half — GRPO with turn-level credit assignment
  training a coverage objective** (arXiv:[2606.03918](https://arxiv.org/abs/2606.03918),
  2026; routed by the 2026-12-31 evening landscape pass, which judged the
  benchmark half out; abstract verified this pass) — The benchmark: 92
  real-world environments derived from hedge-fund analysts' reasoning traces
  paired with subsequently resolved prediction questions; agents "reason from
  frozen information snapshots," forecasts are "evaluated against real-world
  outcomes," and joint success requires "both a correct forecast and over 60%
  research coverage" (2.54-31.52% across 11 frontier models, three trials per
  environment). The training half routed here: "Using GRPO with turn-level
  credit assignment, we train Muse-Glimmer on 165 environments, increasing
  coverage on 22 held-out environments from 17.17% to 33.36% at low reasoning
  effort and from 30.19% to 47.02% at extra-high effort," with the trained
  low-effort model exceeding the base model's extra-high-effort coverage
  "while using 47.9% fewer tokens," +10.06pp held-out forecasting accuracy at
  high effort, and OOD gains on four external evaluation suites. **For the
  turn-level menu:** a published instance where the trained readout is a
  coverage-style process metric (breadth-shaped) rather than accuracy alone,
  with token-efficiency gains — but abstract-level only: the credit
  mechanism is unnamed (which turn-level variant, what the reward decomposes
  into), the base model and parameterization are unstated, and coverage is
  analyst-trace-referenced (TARA's golden-trace family), not distinct-reads
  breadth. Registered for the coverage-training datapoint; no full-text read
  warranted unless a coverage-shaped objective is ever on the table.
- **EarliestBlame — When Agents Make Sensitive Access Necessary: Credit
  Assignment for Least-Privilege Tool Use**
  (arXiv:[2612.50914](https://arxiv.org/abs/2612.50914), 2026;
  fresh-sweep find, fetched and verified) — Names an ordering confound the
  violation-penalty family lacks (#E076, reward-design.md): "An agent can
  make access to sensitive records necessary by taking an authorized action
  in the wrong order. Penalizing the eventual read can then discourage the
  very action needed to finish the task." EarliestBlame "replays tool
  executions to identify when a way to finish without sensitive access was
  lost and constructs separate preferences for preventing that loss and
  recovering afterward." On 41 simulated workflows with a three-call
  aggregate-only solution, four of six models "destroyed the source before
  saving the aggregate" in at least 22 cases each; across 173 tasks and three
  training seeds the change in completion-without-avoidable-access over
  trajectory preference learning is "+9.8 percentage points on Qwen2.5-14B
  and -1.2 points on Ministral-3-8B"; on the smaller model "premature
  closures fell from 26 to zero ... yet access stayed at 14 runs because the
  agent now opened records after acquiring sufficient evidence." **For the
  restraint axis:** the replay-based earliest-blame localization is
  CRR/FocalRL's branch-and-replay applied to restraint — find the step where
  the compliant path was lost, free in our deterministic world — and the
  diagnosis is a pre-registration for any history-level violation penalty:
  the penalty lands on the eventual read, not the ordering decision that made
  the read necessary. The preference-construction core is constraint-banned
  as published (preference tuning); the honest boundary is load-bearing —
  closing the ordering hole moved the access later without removing it.
  Single author, 17 pages, off-family models, cross-referenced in
  reward-design.md's restraint gap.
- **Credit Assignment When Rollouts Share a Prefix**
  (arXiv:[2612.50673](https://arxiv.org/abs/2612.50673), 2026;
  fresh-GRPO sweep find, fetched and verified) — Theory for exactly our
  sibling-group geometry: "Sampling several endings for one beginning changes
  what a policy learns from that beginning." On fixed rollout trees under
  GRPO, "after subtracting the group mean, a draw shared by n of G answers
  retains (G-n)/(G-1) of its expected credit under independent sampling";
  "excluding its descendants from the baseline restores the missing credit if
  any other answers remain"; and "dividing by the group standard deviation
  changes the problem: even for binary rewards, the corrected update need not
  be a gradient" — the std-division pathology formalized, confirmatory to the
  un-normalized config. A frozen-LM check moves a projected update "from
  0.424 to 0.584 of the independent reference, close to the predictions 3/7
  and 4/7"; in training "the correction changes how far the policy moves
  without establishing an accuracy gain." **For the estimator menu:** the
  retention law prices prefix sharing in our 16-rollout groups (shared prompt
  prefix; ST-DAG's shared-transition reuse would compound it), and the
  descendant-excluding baseline is the config-level repair to pre-register
  against any rollout-reuse arm. Honest training null; single author, 22
  pages.
- **Premise-Lift — Sign-Symmetric Perturbation Credit for RLVR**
  (arXiv:[2612.51113](https://arxiv.org/abs/2612.51113), 2026;
  fresh-GRPO sweep find, fetched and verified) — Proves a
  "Zero-Reward-Free-Bias Theorem": "under outcome-independent rewards, sign
  symmetry is necessary and sufficient for conditional advantage neutrality
  and gives zero expected pre-optimizer on-policy gradient (off-policy PPO
  clipping breaks it), exposing 150x/158x asymmetric noise KL blowups across
  two families" — a zero-variance-cluster theory datapoint (when a degenerate
  group's gradient is truly zero on-policy, and how clipping reopens it),
  kin to the phantom-advantage audit's std-normalization channel. The
  method: "sign-symmetric frozen-reference perturbation credit ... via one
  frozen-reference pass on an unlabelled edit (zero CoT grading, rollouts, or
  extra weights)," instantiated with premise edits; "replicated Qwen3-8B
  gains (+6.4 pp vs. Dr.GRPO ...) and strong Qwen3-4B gains vs. Dr.GRPO
  (+13.4 pp; directional vs. GRPO)." **For the credit menu:** the
  perturbation pole — identify prompt-coupled decision tokens by scoring an
  edited variant under a frozen reference — is new beside the entropy-keyed
  (EP-GRPO), margin-keyed (MCPO), and self-conditioned (SC-GRPO) members, but
  the frozen-reference pass is TRACE's standing-ruling family, premise-edit
  perturbations have no direct analogue on assertion-checked tasks, and it is
  single-turn math. Registered as the pole; not a build candidate.

### Also ingested this pass (2027-01-01 midday, compact — recency-window find)

- **IGPO — Information Gain-based Policy Optimization: A Simple and Effective
  Approach for Multi-Turn Search Agents** (arXiv:[2510.14967](https://arxiv.org/abs/2510.14967),
  2025; ICLR 2026) — The turn-level menu's answer-belief member: "IGPO
  models each interaction turn as an incremental process of acquiring
  information about the ground truth, and defines turn-level rewards as the
  marginal increase in the policy's probability of producing the correct
  answer," with the intrinsic turn-level rewards "combined with
  outcome-level supervision to form dense reward signals" — "unlike prior
  process-level reward approaches that depend on external reward models or
  costly Monte Carlo estimation," the signal derives "directly from the
  model's own belief updates." Named targets are our named failures:
  advantage collapse, missing fine-grained credit, poor sample efficiency;
  consistent in-domain and out-of-domain gains over strong baselines at
  improved data efficiency. **For the dense-credit menu:** the belief-update
  pole beside CIPS (gold-answer-likelihood baselines, entry above) — same
  blocking for us (scoring a turn by answer probability requires a gold
  answer string that assertion-checked state tasks do not carry), and its
  signal family is exactly what CA-VAL audits: answer-belief probes reach
  only 0.246 within-prefix correlation with Monte-Carlo oracle advantage and
  54.5% direction accuracy, so any local belief-update arm inherits the
  counterfactual-replay validation burden before its gains are read as
  credit. Search-agent domain, eight authors, ICLR 2026, code released;
  models and parameterization unstated in the abstract.

### Also ingested this pass (2027-01-01 evening, compact — sweep finds)

- **Who Selects? — Covert Policy Steering through Rollout Selection in
  Decentralized GRPO** (arXiv:[2612.20458](https://arxiv.org/abs/2612.20458),
  2026; web-search find, fetched and verified) — Security analysis of
  decentralized RL post-training where untrusted workers pick which
  genuine rollouts to submit: the attack "preserved each group's reward
  counts, matched the mean rollout length of the honest subset from the
  same pool to within 3%, and caused no additional rejections," yet with
  one adversarial worker out of four "one target pattern appeared in
  94-100% of held-out answers across five attack runs, compared with 0-2%
  under honest training" (Qwen2.5-0.5B); "on Gemma-3-1B, two other
  patterns gained 23-81 percentage points." The paper "define[s] feature
  exposure as a measure of association with GRPO advantages and derive[s]
  its maximum for fixed reward counts"; the repairs remove worker choice
  (fixed groups, or a public rule after commitment), and at matched
  generated-token budget "training on fixed groups performed similarly to
  training on groups selected by honest workers, within our measurement
  precision." **For the selection-side menu:** the caution generalizes
  beyond adversaries — within-group subset selection is never
  efficiency-neutral, and its steering is invisible to reward-count and
  length audits, so any filtering/selection arm (trajectory filtering,
  TAO-RL's discard rule, dynamic sampling's within-group replacement, the
  decisive filter-vs-selection config diff itself) carries a
  feature-exposure readout to pre-register: which patterns gain advantage
  mass beside the reward counts the accept-rule already audits. Off-lens
  as evidence: decentralized untrusted-worker protocol, sub-1B models,
  single-turn answers — no adversary exists in our single-node trusted
  stack; registered for the audit axis and the honest-selection efficiency
  null, not the attack.

### Also ingested this pass (2027-01-02, compact — the two routed leads + a recency-window find)

- **RePro — Retrospective Progress-Aware Self-Refinement for LLM Agent
  Training** (arXiv:[2606.14302](https://arxiv.org/abs/2606.14302), 2026;
  rev. v2 2026-10-05; routed lead) — The step-credit menu's self-assessed
  progress pole: "long-horizon LLM-based agents receive rich environmental
  observations during interaction, yet outcome rewards provide limited
  explicit supervision about how individual actions advance task
  completion," so RePro asks "whether agents can turn this interaction
  evidence into useful training signals through retrospective progress
  assessment." The pilot is the load-bearing negative: on WebShop "direct
  progress prompting reduces task success, whereas hindsight-annotated
  demonstrations improve it." The method is "a forward-then-reflect
  rollout: the agent estimates progress while acting, then reassesses each
  step using the completed trajectory and outcome," and "after warmup with
  externally generated demonstrations, policy optimization combines
  self-generated progress differences, online-retrospective alignment, and
  format rewards with environment feedback, requiring neither a separate
  process reward model nor ongoing teacher annotation" — "up to 11.57%
  success rate gains" on WebShop, ALFWorld, and Sokoban across the Qwen
  family. **For the step-credit menu:** three rulings attach. (a) The
  pilot negative prices a shape the hint family never tests — asking the
  policy to estimate progress while acting hurts, so any self-scoring arm
  must score retrospectively (after outcome), never mid-trajectory; (b)
  the self-generated progress signal is exactly the self-derived family
  CA-VAL audits (best signal 0.246 within-prefix correlation, 54.5%
  direction accuracy against a Monte-Carlo oracle), so its gains inherit
  the counterfactual-replay validation burden and the uniform-spreading
  control before being read as credit; (c) the external-demonstration
  warmup is the constraint-banned pole as published
  (demonstration-conditioned context, the HINT/PATH-GRPO ruling family —
  the amended constraint legalizes distillation only from own RL parents),
  and the forward-then-reflect rollout interleaves progress-estimation
  text the eval surface must then strip or carry (unstated in the
  abstract; TRACE self-guidance is the eval-unchanged contrast).
  Registered as the pole, not a build candidate. Caveats: v2
  single-version, scales/parameterization beyond "the Qwen family"
  unstated, no partial-credit composite, fourteen authors.
- **VTCA — Verifier-to-Turn Credit Assignment (the training half of
  WorkRover)** (arXiv:[2610.18067](https://arxiv.org/abs/2610.18067),
  2026; routed lead — located by the suggested arXiv phrase search, where
  "VTCA" returns exactly two hits: this and an unrelated 2022
  vision-transformer paper) — The bounded-correction family's
  deterministic-verifier member, and the nearest published instance of the
  #E087 gate's composition class: "to provide finer-grained training
  signals, we propose Verifier-to-Turn Credit Assignment (VTCA), which
  augments trajectory-level GRPO advantages with signals from
  deterministic workspace-progress checks and assigns a bounded share of
  positive-progress credit to prerequisite turns using recorded
  tool-output and artifact dependencies." Host paper: recursive
  environment evolution for long-horizon cowork agents (the
  environment-evolution halves passed over in
  synthetic-data-and-environments.md, which routed the credit half here);
  Qwen3.5-35B-A3B post-trained to "+26.27 percentage points on JobBench"
  and "+29.32" on OfficeQA Pro. **For the estimator menu:** every design
  property the gate's machinery carries, published in one mechanism —
  credit from deterministic workspace-progress checks (the
  assertion-suite analogue; no judge, no PRM), bounded share
  (RLPgR/TACE/ARG family — cannot override the outcome signal),
  positive-progress only (GCA's never-negative-on-search rule),
  prerequisite-turn attribution via recorded tool-output and artifact
  dependencies (DARS's dependency discount and EG-GRPO's
  first-supporting-citation in executable form), composed with
  trajectory-level GRPO advantages (the two-channel composition exp090
  tested live). Boundaries: a component inside a 35B-A3B cowork paper, not
  a standalone method — parameterization/LoRA unstated, no
  partial-credit composite (workspace-progress checks, not pc), the bound
  and the dependency-recording rules are abstract-level only and join the
  full-text queue, and the headline gains ride the environment-evolution
  pipeline rather than an isolated VTCA-vs-GRPO ablation.
- **SPO — Similarity-based Policy Optimization (from MM-Doc-R1)**
  (arXiv:[2604.13579](https://arxiv.org/abs/2604.13579), 2026;
  recency-window find — an April posting no prior newest-30 listing
  surfaced, the same failure class that hid MURPHY and IGPO) — The
  baseline-replacement pole's second member beside CIPS: "in multi-turn
  RL, the more semantically similar two trajectories are, the more
  accurate their shared baseline estimation becomes. Leveraging this, SPO
  calculates a more precise baseline by similarity-weighted averaging of
  rewards across multiple trajectories, unlike GRPO which inappropriately
  applies the initial state's baseline to all intermediate states" —
  "boosting results by 5.0% with Qwen3-8B and 6.1% with Qwen3-4B" over
  GRPO on MMLongbench-Doc multi-hop document QA. **For the estimator
  menu:** the per-intermediate-state baseline is the shared-prefix credit
  law's repair in soft form — the law (arXiv:2612.50673) says a draw
  shared by n of G answers retains (G−n)/(G−1) of its expected credit
  under group-mean centering and descendant-excluding baselines restore
  it; SPO weights the baseline by trajectory similarity, so near-identical
  siblings (our 16-rollout groups share prompt prefix and early turns by
  construction) receive near-accurate shared baselines — a config-level
  dial that composes with un-normalized advantages and touches neither
  reward nor filter. The similarity measure is the full-text read (semantic
  trajectory similarity implies an embedding- or logprob-based scorer — a
  new component in the ruling family of SC-GRPO's own-rollout-derived
  signals). Caveats: VLM long-document QA domain, benchmark-embedded (the
  SPO numbers ride the MM-Doc-R1 framework), parameterization unstated,
  fifteen authors. ⚠️ Near-collision: this SPO is unrelated to RSPO
  (arXiv:2607.04713, reward-swap, entry above) and to AVSPO
  (arXiv:2605.21125, virtual samples, curriculum-and-staged-rl.md) — cite
  by arXiv ID, never by acronym alone.

## Synthesis for the project

- **Credit assignment is the field's consensus answer to multi-turn GRPO's core failure, and every
  variant is available without breaking the fully-RL constraint.** GiGPO gets step-level
  counterfactuals from repeated anchor states — our deterministic environment makes them abundant.
  ARPO/AEPO spend rollout budget at high-entropy post-tool turns — exactly where our breadth
  decisions live. TRACE turns a frozen reference into state values and credits each tool call by
  TD — our executable checkers can play the reference role. arXiv:2505.11821 supplies the
  turn-level GRPO formalization, and RSPO keeps outcome rewards as the objective while dense
  rewards guide. These compose; they are not competing religions. *(Overnight pass addition:)*
  VeilGRPO (arXiv:2612.05497) adds the observation-robustness axis — update-stage observation
  masking plus next-response loss exclusion composes with our existing tool-return loss mask and
  targets the carrier-task fragility (decision rules lost when history is trimmed) at zero extra
  rollout cost. *(Midday pass additions:)* the turn-level line now has its full stack — VETTA
  (arXiv:2610.08402) coordinates turn advantages with within-response token residuals through a
  shallow critic, GTPO (arXiv:2511.14846) shows turn-level assignment plus return-based advantages
  beat trajectory-level GRPO at negligible overhead, and Depth Before Breadth (arXiv:2611.24697)
  decomposes the advantage itself (reaching a more-solvable-state vs completing from there) around
  the policy's capability region — the direct formalization of our one-fail near-misses.
  *(Evening pass additions, 2026-12-25:)* the step-credit implementation question is now answered
  at the mechanics level in reward-design.md's loop-question section (SCPO/DARS full texts); this
  note adds the surrounding cluster — HCAPO (hindsight credit at 7B, LLM-as-critic), HGPO
  (context-inconsistency bias in anchor-state grouping — a second, independent strike against the
  GiGPO route our #E078 pre-check already failed), FOLIA (early-turn credit failure — the
  carrier-task theory; counterfactual observation ablation), FocalRL (state-restore local repair
  groups at the deciding turn, Qwen3.5-9B), CreditBench (counterfactual ground-truth validation —
  judges recover signs at 77-79% but no magnitudes; executable marking is the sound path), and
  SPA-RL (the learned-estimator redistribution baseline). The reward-side answer and this
  estimator-side menu compose into a concrete stage-9 design. *(Overnight pass addition,
  2026-12-26:)* GCA (arXiv:2610.23148) adds the sub-outcome-corrected form — bounded
  (10%-of-advantage) credit corrections that blame a wrong answer more than the search
  that found its evidence and discount passes that bypass retrievable evidence — plus the
  grounding-gap measurement (Search-R1's accuracy rising on all seven QA benchmarks while
  Bamboogle's evidence-supported share of correct answers falls 84.0% → 42.9%): a carrier-read
  hack signal that pc and pass alone cannot see, computable from our own logs.
  *(Midday pass additions, 2026-12-26:)* the GCA full text firms the family's design rules
  (fixed routing beats a learned router; the unbounded residual collapses), ARG
  (arXiv:2612.11646) completes its failure-only pole — zero-hyperparameter, mean-one-
  preserving token reweighting inside mixed-group failures, the published shape the
  refuted culprit-span penalty lacked — and iStar (arXiv:2509.19199) registers the
  implicit-PRM pole built for the anchor-scarcity regime our #E078 pre-check measured
  (DPO core, constraint-banned); DRACO (arXiv:2609.04094, reward-design.md) carries the
  redistribute-don't-train rule to outcome-blind rubric rewards.
  *(Evening pass additions, 2026-12-26:)* the routed ToolVerse flag registered TARA
  (arXiv:2607.15660) — rule-based golden-trace turn marking with same-turn group
  normalization and a consistency-gated future term, whose λ=0 ablation (turn-local-only,
  weaker than GRPO) is the newest caution against pure turn-local credit — and the
  #E087-gate searches added CRR (arXiv:2609.33875: counterfactual replay as label-free
  step credit at equal wall-clock, the training-time form of the gate's replay machinery),
  the replay-bank audit (arXiv:2608.19760: association ≠ ordering at finite replay
  budgets), and TACE (arXiv:2610.40250: the two-stage baselining/credit factorization
  with mean-one, sign-anchored token redistribution).
  *(Overnight pass additions, 2026-12-27:)* the cluster gained its annotation-derived route
  and its magnitude-pole articulation — EG-GRPO (arXiv:2610.25269) derives step credit from
  the synthetic task's own evidence annotations (the nearest published marking source to our
  assertion-state-diff) with evidence-state-conditioned advantages, and CrEST
  (arXiv:2608.13179) keeps verifier rewards as the objective while relegating a privileged
  self-teacher to magnitude modulation (constraint-banned core; the CreditBench
  sign-vs-magnitude split made a design rule) — while the routed async-systems entry
  (arXiv:2612.39594) contributes the infrastructure layer this note lacked: the queueing law
  for training-data staleness and the early-step-normalized logprob-mismatch collapse monitor
  exp090 can watch live.
- **The zero-variance problem is attacked from three directions at once.** DAPO's dynamic sampling
  stops degenerate groups from consuming the batch (our logged zero-variance fraction is 21–34%);
  GiGPO plus partial credit keeps micro-advantage signal alive inside all-fail groups; VPR and
  MT-GRPO warn that densifying rewards only helps when reward discriminativeness aligns with
  advantage direction — up to 14 points lost otherwise. Calibrate, don't just densify.
  *(Evening pass additions:)* the group-std identity (arXiv:2607.00152) proves divide/drop/filter
  are three operations on one number — the group std is exactly the update size — so our
  debias-plus-filter stack is a single coherent dial setting with a sampling-policy corollary
  (weight prompts and group sizes by expected split); and RIDGE (arXiv:2610.25330) shows the
  resampling bill is avoidable — posterior banding moved only by mixed groups beats dynamic
  sampling at 29.6% fewer rollouts and 32.7% fewer tool calls. *(Overnight pass additions:)* TSC
  (arXiv:2611.39369) makes the frontier quantitative — pre-generation predictive selection reaches
  DAPO's accuracy at half its rollouts, and one-shot filtering recovers only half to two thirds of
  the gain — while the filter-metric audit (arXiv:2609.13866) shows the *semantics* of the filter
  are safety-critical under shaped rewards (shaped-score filtering collapses where binary-outcome
  filtering holds, at 1.5B LoRA), and Prism-GRPO (arXiv:2608.17423) proves quality-spectrum
  splitting of same-outcome groups never raises the discard rate — our pc de-zeroing, with proofs.
  *(Midday pass additions:)* the gate now has theory — true degeneracy always exceeds the binomial
  estimate (Jensen; 0.69 at group size four logged, arXiv:2605.07689), so an i.i.d. model would
  under-count a 21–34% zero-advantage share like ours; and until a group is mixed the run is
  *distribution-identical to having no verifier at all* (arXiv:2612.11691), with rare in-support
  answers needing ~1/p visits — never-pass tasks without mixed groups are untouched, not merely
  unlearned. The same two papers bracket the Sign-advantage fix: it repairs starvation under
  binary semantics only (and buys search compression, not capacity), which is the estimator-side
  confirmation that gradient-bearing quantities must key on task-outcome semantics under shaped
  rewards.
- **The restraint-vs-completion trade-off now has a mechanism.** arXiv:2608.00301 shows group
  normalization silently replacing designed penalties with an effective penalty of 1, drifting the
  act/abstain threshold while training reward rises — a failure that reads as success in training
  logs. The published repair (always-emitted confidence signal, thresholding only at deployment)
  and Agentic Abstention's measurement frame (timely recall; the hardest case is instructions that
  look feasible until the environment reveals otherwise — our carrier tasks) should be
  pre-registered together. *(Evening pass additions:)* TACA (arXiv:2611.11330) supplies the
  token-level mechanism behind our refuted culprit-span penalty — failing rollouts carry more tool
  tokens, so span-level negative advantage nets out against tool use itself; its Advantage
  Projection (shift tool-token advantage means to ≥0) is the minimal repair shape if span-level
  credit is ever revisited. PlanPO (arXiv:2608.17289) is the complementary direction: create
  efficiency pressure among *successful* trajectories instead of penalizing failures.
- **Entropy and breadth have a law and a cheap control surface.** The collapse-law literature
  (R = −a·e^H + b; positive-advantage tokens as the driver; clip parameters as the control
  surface) says our 0.46 → 0.31 decay has a predictable ceiling, and the fixes are small and
  stackable: Clip-Higher, positive-advantage reweighting, forking-token masking, AEPO's
  entropy-aware advantages. Yue et al. vs ProRL frames the strategic question — RLVR mostly
  re-weights the base distribution unless KL control, reference resetting, task diversity, and
  duration are all present, which our staged re-banding approximates. *(Overnight pass addition:)*
  T²PO (arXiv:2605.02178) adds a turn-level control — dynamically resample turns with negligible
  exploration progress — formalizing our echo/repeat-turn signature as "low-information actions";
  the reward-side half of the breadth problem now lives in reward-design.md (DIVER, DPEPO,
  duplicate-observation penalties). *(Midday pass addition:)* the breadth-retention *measurement*
  layer is arriving — equal-correctness checkpoints can now be separated by retained mechanism
  diversity (RE-pass@k/RD-pass@k, arXiv:2610.07405), and Depth Before Breadth logs distinct
  prefix endpoints per rollout group during curriculum expansion (arXiv:2611.24697) — neither yet
  measures multi-turn reads breadth across our stage transitions, so the R3 gate stays ours, with
  published instruments to adapt.
- **Reward shape at small scale is a first-class variable.** Sparse exact-match is worst even on
  exact match (arXiv:2609.28765); fine-grained decomposition wins (ToolRL); dynamic thresholds
  beat fixed ones (Time-R1). Our partial-credit design is directionally supported — but
  MT-GRPO's calibration methodology is the missing discipline, and RSPO/VPR say to anchor dense
  signals to outcomes or oracles rather than letting them become the objective.
- **Existence proofs now exist at our exact model class.** Qwen3.5-4B wins multi-turn
  tool-calling RL (63.8 → 66.7 on τ-bench airline, beating GPT-4.1); Qwen3-4B jumps 7.2 → 35.6 on
  BrowseComp-Plus under pure RL with no SFT; Qwen3.5-0.8B gains 3.8× with GRPO and a tool loop.
  Pure-RL, no-SFT, small-model-beats-frontier is no longer a bet — the open question is which
  credit/reward variant transfers to assertion-checked finance workflows.
- **What still has no literature:** epoch-timestamp decoding inside agent episodes (nearest:
  Time-R1's dynamic rule rewards plus PRIMETIME's capability framing — the seed pass's gap finding
  stands); turn-cap shaping for tool agents specifically; and paired-eval protocols for ±5–10-pt
  noise at n=100 (the 3-seed × held-out-7-benchmarks protocol of arXiv:2609.28765 is the closest
  template).

## Open questions / gaps

- **HCAPO** (hindsight credit assignment for policy optimization, referenced inside the CA survey,
  arXiv:2604.09459) — fetched and entered this pass (arXiv:2603.08754, full entry above); the
  survey's remaining leads stay open.
- **Step-credit composition without anchor states (2026-12-25 evening pass).** SCPO's mechanics
  are built on GiGPO's anchor states, which our traces fail to provide (#E078); the plain-GRPO
  transplant routes through DARS's anchor-free token interface or RLPgR-style bounded rescaling —
  the full derivation and the residual (rule-based marking, LoRA, pc anchor) live in
  reward-design.md's loop-question section. FOLIA and FocalRL are the full-text reads to do
  before any estimator-side build; CreditBench's replay protocol is the local validation to run
  first (free in our deterministic world). *(Midday 2026-12-26: iStar
  (arXiv:2509.19199, entry above) is designed for exactly this anchor-scarcity regime — but
  routes through a DPO-PRM core that is constraint-banned twice over, so it names the pole we
  cannot use while confirming the failure mode is field-visible; the DPO-free routes stay
  SCPO/DARS/RLPgR.)*
  *(Evening 2026-12-26: CRR (arXiv:2609.33875, entry above) opens a marking-free route —
  counterfactual return contrasts from fork-and-replay, no labels/PRM/judge, priced at
  equal wall-clock (+5.0 over extended vanilla GRPO at 14B) — so the #E087 gate's offline
  re-crediting machinery doubles as a training-signal candidate; TARA (arXiv:2607.15660)
  shows rule-based turn marking exists only in golden-trace-referenced form (binary
  coverage, not signed progress predicates), leaving assertion-state-diff predicate
  marking ours. The LoRA × pc-anchor residual is unchanged.)*
  *(Overnight 2026-12-27: exp090 (#E087's step-credit arm) is live from the exp085 s780
  base — the composition residual is now under live test, not just designed. EG-GRPO
  (arXiv:2610.25269, entry above) is the nearest published marking source (task-grounded
  annotations) but touches neither LoRA nor a pc anchor, and CrEST (arXiv:2608.13179)
  registers the verifier-sign/teacher-magnitude pole with the same residual. For the
  replay-bank audit's second seeded replay pass: BetaPRM (arXiv:2605.15529, verified this
  pass) fits a Beta belief over Monte-Carlo continuation counts via a Beta-Binomial
  likelihood — candidate statistics for pricing continuations-per-arm before an ordering
  readout is claimed; its PRM core is the constraint-gated family, so adopt the likelihood,
  not the model.)*
  *(Morning 2026-12-27: re-searched the exact isolation exp090 tests — step credit's
  effect on retained capability across a stage transition or data mix — dated null:
  nothing published measures the interaction; the nearest hit is a VLA continual-RFT
  study (arXiv:2602.10503) whose "process reward" components include trajectory
  alignment with reference trajectories (imitation-adjacent) in a robotics chunking
  domain — off-lens and constraint-banned as published, so it is not registered. The
  isolation stays first-of-kind and exp090's endpoint read stays the decisive datapoint.
  The collapse watch gained its optimizer-side candidate: NPO (arXiv:2612.41057, entry
  above) holds general-capability perplexity under async off-policy training — relevant
  if the s910 read lands on a capability-drift signature rather than epoch
  over-exposure.)*
  *(Evening 2026-12-27: re-ran the credit-mix interaction under exp090's live state —
  arXiv full-text queries for step-level credit × data mix and for process reward ×
  data mixture both return zero hits, so the dated null stands and the s910 endpoint
  read stays the only incoming datapoint on the interaction. The pass's additions
  around the residual: STAMP (arXiv:2607.11172, entry above) is a second published
  first-hit-marking instance composed with graded base rewards — corroborating the
  step-channel × graded-outcome composition without touching the LoRA × pc-anchor
  residual — and the ARG full text is read (see the entry's evening follow-up: LoRA-r16
  RL arms, and coherent token-level credit amplifying reference KL 1.2–1.8× with a
  matched trust-region pairing named — the boundary condition any token/step-credit
  arm on our stack inherits).)*
  *(Overnight 2026-12-28: the step-credit × data-mix interaction was not re-searched —
  the 2026-12-27 evening null stands — and the s910 endpoint read stays the only
  incoming datapoint on it; this pass's searches pivoted to the live arms' replay
  mechanics, registered in the new bullet below.)*
  *(Midday 2026-12-28: SC-GRPO (arXiv:2606.18810, entry above) adds the
  self-conditioned route — credit from the policy's own conditioning KL on its
  verified trajectories, no marking, no judge, still sibling-gated (the SCPO
  coverage gap) — and DelTA (arXiv:2605.21467, compact above) contributes the
  formatting-token-dilution caution for any token-credit arm on our JSON-heavy
  traces. The step-credit × data-mix interaction was not re-searched (the
  2026-12-27 evening null stands); the s910 endpoint read stays the only incoming
  datapoint, and CRR's decision-point selection rule stays this section's only open
  full-text queue item.)*
  *(Evening 2026-12-28: the s910 endpoint read slipped again — a late-stage
  slowdown (~23 min/step) moved it to ~05:30 UTC Dec 29, with the carrier arm
  queued behind it — so the isolation verdict stays pending and the step-credit ×
  data-mix null stands. The pass's searches enlarged the menus around the residual
  instead: CRR's decision-point rule is now closed (full text folded into its entry
  — entropy-gated top-k with tool-type weighting, rank-128 LoRA arms,
  credit-assignment use of forks beating matched branch-selection), five new full
  entries join the turn-level/accounting/critic clusters (GEMTA, ECHO, PEARL, OMA,
  PAC) plus four compacts (REINFORCE-K, ST-DAG, PaRe, KuaFu-Credit), and OMA's
  outcome-multiplicity/objective-mass audit is a free config-level check on our
  row-materialized trainer that should run before the next pc-shaping readout is
  trusted.)*
  *(Overnight 2026-12-29: the step-credit × data-mix re-search ran again — zero
  arXiv hits on the exact query family, and the process-reward × data-mixture
  sweep's only return is an MLLM perception paper (arXiv:2610.37471, off-lens) — so
  the dated null stands and the s910 endpoint read stays the only incoming datapoint
  on the isolation. The credit-assignment menu grew around the residual instead:
  SLCA-GRPO (entry above) is the segment-locked tool-token routing instance, IAPO
  the evidence-graph routing instance at Qwen3-4B, TRACE self-guidance the
  rollout-side all-fail de-zeroing, and RICA the outcome-gated privileged pole —
  none touches the LoRA × pc-anchor composition, which stays ours under live test.)*
  *(Midday 2026-12-29: the step-credit × data-mix re-search ran again — the query
  family still returns zero on-lens hits, the only new return a voice-agent
  system framework (arXiv:2612.41890) whose SFT-data-composition ablations are
  not the interaction measurement — so the dated null stands and the re-fired
  s910 read stays the only incoming datapoint on the isolation. The menu around
  the residual gained its resolution law and its restraint-capped member — the
  Fidelity-Resolution Principle (arXiv:2612.24328, entry above) makes marker
  fidelity at the assigned credit resolution the load-bearing pre-flight (the
  offline gate's 98.2% marking-fidelity readout is the ρ_ΔV-style check, and
  systematic shared-handler marking errors need roughly double the fidelity of
  independent ones), and ProCAP (arXiv:2611.37624, entry above) adds the
  compliance-capped turn-credit form at 4B — neither touches the LoRA ×
  pc-anchor composition, which stays ours under live test.)*
  *(Evening 2026-12-29: the fresh-postings, credit-assignment, and
  verifiable-reward sweeps return zero interaction measurements again — every
  on-lens hit is already registered or routed — so the dated null stands and
  the r9c replicate stays the only incoming datapoint on the isolation. The
  sweeps' one find, FinBACE (arXiv:2612.32824, entry above), adds a
  branch-labeled de-zeroing operation to the zero-variance cluster without
  touching the LoRA × pc-anchor composition residual, which stays ours under
  live test.)*
  *(Overnight 2026-12-30: the re-search was not re-run — both the web-search
  backend and arXiv's search endpoints rate-limited throughout the pass
  (abstract and listing pages unaffected) — so the 2026-12-29 evening null
  stands. The local fold routed with the pass: #E087 closed — the two-run
  banks SCPO as validated machinery ("credit protects": the step channel
  recovered 67% of the mix's damage) while confirming the mix itself was the
  dominant problem (both stage-9-mix arms below base), so the step-credit ×
  data-mix interaction now has its measured local answer and the composition
   residual rides the cycle-7 arms (#E093's stage-11 carrier iteration, #E094's
   OPD-3T) rather than waiting on literature. The pass's three new entries
   around the residual are update-granularity (LPO) and token-reweighting
   (MCPO) menu members plus the stop-turn branch-hint operation (PREVENT) —
   none touches the rule-based-marking × LoRA × pc-anchor composition.)*
   *(Midday 2026-12-30: the step-credit × data-mix re-search ran again via
   the arXiv API after the web-search backend rate-limited (fresh GRPO
   postings, credit assignment × tool agents, verifiable rewards ×
   hacking/shaping) — zero interaction measurements again, so the dated null
   stands and the composition residual keeps riding the cycle-7 arms. The
   pass's three new entries sit around the residual without touching it:
   ReflectPO adds the tree-native branch contrast with a recovery-gain term,
   GAPO the advantage-keyed clip threshold, and Cliff the first-fault
   sign-split — none instantiates rule-based marking × LoRA × a pc anchor.)*
   *(Evening 2026-12-30: the step-credit × data-mix re-search ran again via
   the arXiv API — the query family returns only the two previously judged
   off-lens entries (Chronicle, arXiv:2612.41890; PerceptRL, arXiv:2610.37471),
   so the dated null stands and the composition residual keeps riding the
   cycle-7 arms. The pass's one new entry, BRACE, is selection-side and does
   not touch it.)*
    *(2026-12-31: the step-credit × data-mix re-search ran again via the
    arXiv API — the exact phrase pair returns zero and the broader
    process-reward × data-mixture variant returns only the previously judged
    off-lens PerceptRL (arXiv:2610.37471), so the dated null stands and the
    composition residual keeps riding the cycle-7/8 arms.)*
    *(Midday 2026-12-31: the re-search ran again via the arXiv API — the
    "process reward" × "data mixture" pair still returns only the previously
    judged off-lens PerceptRL (arXiv:2610.37471), so the dated null stands
    and the composition residual keeps riding the cycle-7/8 arms.)*
    *(Evening 2026-12-31: the re-search ran again via the arXiv API — the
    "process reward" × "data mixture" pair still returns only the previously
    judged off-lens PerceptRL (arXiv:2610.37471), so the dated null stands
    and the composition residual keeps riding the cycle-8 arms. The pass's
    turn-level-credit sweep added two entries around the residual — CA-VAL
    (arXiv:2612.23691, entry above: the self-derived credit-signal audit, a
    validation caution, not an interaction measurement) and CRISP
    (arXiv:2612.03272, entry above: the cross-group credit source) — neither
    instantiates rule-based marking × LoRA × a pc anchor.)*
    *(2027-01-01: the re-search ran again via the arXiv API — the "process
    reward" × "data mixture" pair still returns only the previously judged
    off-lens PerceptRL (arXiv:2610.37471), so the dated null stands and the
    composition residual keeps riding the cycle-8 arms. The pass's four
    compacts sit around the residual without touching it: the Hedge-Bench
    coverage-training half is abstract-level, EarliestBlame is
    restraint-side, the shared-prefix law is group-statistics theory, and
    Premise-Lift is single-turn math with a frozen reference.)*
    *(2027-01-01 midday: the re-search ran again via the arXiv API — the
    "process reward" × "data mixture" pair still returns only the previously
    judged off-lens PerceptRL (arXiv:2610.37471), so the dated null stands
    and the composition residual keeps riding the cycle-8 arms. MURPHY
    (entry above) is the pass's one addition near the residual — the
    retrospective tree-credit form — and it instantiates neither rule-based
    marking nor a pc anchor.)*
    *(2027-01-01 evening: the re-search ran again via the arXiv API — the
    "process reward" × "data mixture" pair still returns only the previously
    judged off-lens PerceptRL (arXiv:2610.37471), so the dated null stands
    and the composition residual keeps riding the cycle-8 arms. RTPO and
    CBPO (entries above) are the pass's additions around the residual —
    neither instantiates rule-based marking or a pc anchor.)*
    *(2027-01-02: the re-search ran again via the arXiv API — the
    "process reward" × "data mixture" pair still returns only the
    previously judged off-lens PerceptRL (arXiv:2610.37471), so the dated
    null stands and the composition residual keeps riding the cycle-8
    arms. The pass's three compacts sit around the residual without
    instantiating rule-based marking × LoRA × a pc anchor: RePro's
    progress signal is self-derived (the CA-VAL-audited family) behind a
    banned demonstration warmup, VTCA is deterministic-verifier turn
    credit at 35B-A3B with neither LoRA nor pc, and SPO is
    baseline-side.)*
- **Infrastructure/framework papers not yet digested:** VerlTool (arXiv:2509.01055) and the
  async/persistent-state systems named in the Landscape survey (AREAL, AWorld, ROLL and peers).
  *(Overnight 2026-12-27: the async-staleness half is now partially digested —
  arXiv:2612.39594 (entry above) names and positions AReaL, StreamRL, PipelineRL, and miles
  and contributes the queueing relation; VerlTool and the persistent-state systems stay
  open.)*
- **Constraint rulings needed before building:** whether a frozen reference model used only as a
  value estimator (TRACE) or a skill-conditioned self-teacher (AgentOPSD) sits inside the
  no-distillation constraint; whether env-outcome-trained scorers (Math-Shepherd family) count as
  "task rewards"; adapter averaging (registry items). *(Evening 2026-12-26: the #E084
  pilot runs under the lifted default-NO; this pass's searches registered two adjacent
  datapoints — NExt (arXiv:2604.11446: LoRA-RLVR rank-1 trajectories evolve non-linearly
  with dominance amplified, so checkpoint averages are off-trajectory; parity gates are
  the right pre-flight) and LambdaMix (arXiv:2611.09634: preference-weighted LoRA
  mixtures stay steerable under group-relative online RL). Same-run LoRA-checkpoint
  averaging under verifiable rewards stays untested in print.)*
  *(Midday 2026-12-28: re-searched after blend B's supported two-run — "checkpoint
  averaging"+GRPO and "checkpoint merging"+RL both return zero arXiv hits, and the
  "weight/model averaging" × RLVR sweeps surface only the cross-registered
  moving-recipient arithmetic (arXiv:2612.17722, curriculum note) and off-lens
  entries — so same-run checkpoint averaging under verifiable rewards stays
  untested in print. The sweep's one adjacent datapoint, the EMA-spike contamination
  fragment (arXiv:2612.40610, compact above), says averaging windows must be
  spike-aware — the published form of the parity gates the blend family already
  runs.)*
  *(Evening 2026-12-28, local read: the weight dimension landed locally — the
  B-heavy 0.7/0.3 weighted blend of blend B + the s832 peak read 48.67 r9f / 46.67
  r9c (two-run 47.67, task-level significant on both nine-blocks, the new champion),
  confirming DESA's budget-equalization direction at two parents and pricing the
  weight dial for any future averaging-axis literature watch. The literature claim
  is unchanged: same-run checkpoint averaging under verifiable rewards stays
  untested in print.)*
  *(Overnight 2026-12-29: re-searched — "checkpoint averaging"+GRPO and "checkpoint
  merging"+RL return zero arXiv hits again — the dated null stands; same-run
  LoRA-checkpoint averaging under verifiable rewards stays untested in print, and
  the local weight-curve reads belong to the sync passes.)*
  *(2026-12-30: not re-run — the search endpoints rate-limited throughout the
  pass; the 2026-12-29 overnight null stands, and same-run LoRA-checkpoint
  averaging under verifiable rewards stays untested in print.)*
  *(2026-12-31: re-searched via the arXiv API — "checkpoint averaging" paired
  with GRPO/RLVR/RL returns only an OPSD-family privileged-representation
  distillation paper (arXiv:2610.14001, where the phrase means
  final-checkpoint accuracy, not weight averaging) and an OCR tech report
  using averaging and task arithmetic as an engineering step
   (arXiv:2601.14251), while "checkpoint merging" paired with
   GRPO/RLVR/verifiable-reward returns zero — so same-run checkpoint
   averaging under verifiable rewards stays untested in print (dated null
   again).)*
   *(Midday 2026-12-31: re-ran "checkpoint averaging" against cs.LG — the
   returns are pretraining-domain (Terminal Shrinkage Averaging,
   arXiv:2609.25482, whose schedule-estimator interaction — the returned
   model and the learning-rate schedule should be chosen together — is the
   one adjacent off-domain fragment; Early Weight Averaging,
   arXiv:2306.03241), the already-judged OPSD-family PreSO
   (arXiv:2610.14001), and off-lens robotics/recursive-SFT entries, so
   same-run checkpoint averaging under verifiable rewards stays untested in
   print (dated null again).)*
   *(Evening 2026-12-31: re-ran with the query widened — "checkpoint
   averaging"/"checkpoint merging"/"weight averaging" paired with
   GRPO/RLVR/verifiable-reward — and the returns are the registered
   moving-recipient arithmetic (arXiv:2612.17722), the already-judged
   OPSD-family PreSO (arXiv:2610.14001), registered estimator entries
   matching on terminology (GGPO, SC-GRPO, DelTA), and off-lens entries (a
   DDoS-triage checklist-coverage study, an OCR tech report, a long-document
   VQA similarity-weighted baseline), so same-run checkpoint averaging under
   verifiable rewards stays untested in print (dated null again).)*
    *(2027-01-01: re-ran via the arXiv API — "checkpoint averaging"/
    "checkpoint merging"/"weight averaging" newest-first returns only
    off-domain pretraining/physics/econ entries, with one adjacent
    off-domain fragment: Mix Merge (arXiv:2612.34421, Ling team —
    weight-averaging periodic checkpoints across pre-training runs with
    nearby data mixtures beats single-run averaging at matched tokens at
    124B MoE; pretraining-side, a horizon-free-decay alternative, no
    RL/verifiable rewards), so same-run checkpoint averaging under
    verifiable rewards stays untested in print (dated null again).)*
    *(2027-01-01 midday: re-ran the widened query against GRPO/RLVR/
    verifiable-reward — the returns are the registered entries
    (moving-recipient arithmetic, GGPO, SC-GRPO, DelTA, PreSO), the
    previously judged-out OWA/OCR/long-document-VQA matches, and one new
    off-lens find, Manina-4B-HD-2.0 (arXiv:2612.49343: a single-author VLM
    GUI-grounding model card whose "three-seed tail weight averaging" is an
    engineering step beside SFT + Coordinate GRPO, not a checkpoint-averaging
    study), so same-run checkpoint averaging under verifiable rewards stays
    untested in print (dated null again).)*
    *(2027-01-01 evening: re-ran the widened query via the arXiv API —
    "checkpoint averaging" returns the already-judged PreSO
    (arXiv:2610.14001, OPSD-family) and LightOnOCR (arXiv:2601.14251, the
    previously judged OCR tech report), and "checkpoint merging" returns
    zero, so same-run checkpoint averaging under verifiable rewards stays
    untested in print (dated null again).)*
    *(2027-01-02: re-ran the widened query via the arXiv API — "checkpoint
    averaging"/"checkpoint merging"/"weight averaging" paired with
    GRPO/RLVR/verifiable-reward returns the registered entries (the
    moving-recipient arithmetic, GGPO, SC-GRPO, DelTA) plus the
    already-judged PreSO, Manina, I2C-DDoS, and LightOnOCR matches, so
    same-run checkpoint averaging under verifiable rewards stays
    untested in print (dated null again). The sweep's one new match, SPO
    (arXiv:2604.13579, compact above), averages trajectory rewards for
    baseline estimation, not weights — an estimator find, not an
    averaging-axis datapoint.)*
- **Deterministic-environment credit assignment** — where a single failing check separates pass
  from fail — has no direct paper; the CA survey's restored-state identification framework is the
  closest tool. Apply it to our one-fail near-misses before choosing between GiGPO-style and
  TRACE-style machinery.
- **Reward calibration for assertion-suite rewards** (MT-GRPO's discriminative analysis) is
  untested on a benchmark shaped like ours; candidate for a pre-registered local study.
- **Between-training-seed variance** is unmeasured locally; arXiv:2609.28765's 3-seed protocol is
  the cheapest template.
- **TraceGym / Envs-FORGE** circulate without IDs in the seed pass — re-source or drop.
- **Filter-vs-resample at small scale (loop question, 2026-12-24 evening pass; further answered by
  the 2026-12-25 overnight pass).** No published same-trainer A/B of DAPO-style mid-batch
  resampling against post-hoc zero-advantage filtering in a multi-turn tool agent exists — but the
  frontier is now mapped from the selection side: TSC (arXiv:2611.39369) reaches DAPO's accuracy
  with ~half the rollouts by predicting split prompts *before* generation, and one-shot
  pre-training selection already recovers half to two thirds of its gain, including on a
  graded-reward research-agent task — published evidence that mid-batch resampling is
  rollout-dominated at small scale. The group-std identity (arXiv:2607.00152) keeps the config
  diff well-posed; RIDGE (arXiv:2610.25330) prices the resampling bill (29.6% fewer rollouts,
  32.7% fewer tool calls); the curriculum note carries DA3PO's hard-prompt defect and AVSPO's
  zero-rollout virtual samples. The same-trainer config-diff experiment stays decisive locally.
  *(Overnight 2026-12-28: POPO (arXiv:2606.01281, entry above) adds a fourth operation
  to this comparison set — replace the degenerate group with an effective replayed own
  group (recency-weighted, importance-corrected) rather than resampling or dropping —
  so the config diff now has a published replay arm; its silent never-pass routing is
  the exclusion to pre-register.)*
  *(Evening 2026-12-29: FinBACE (arXiv:2612.32824, entry above) adds a sixth operation
  — bounded negative credit on all-wrong groups keyed on existing branch labels, added
  after native advantage estimation — the first published all-fail-side repair that
  neither resamples, filters, replays, nor conditions, and the only zero-variance
  operation published in a finance domain.)*
  *(2026-12-30: PREVENT (entry above) adds a seventh operation — branch at the
  premature-stop turn with a diagnosis-shaped hint, learning from the reward
  difference; the branch and hint halves are legal, the hint-guided
  self-distillation core is the banned OPSD pole as published.)*
- **Filter-metric semantics under partial credit (new, 2026-12-25 overnight pass).** The
  phantom-advantage audit (arXiv:2609.13866) is the first LoRA-scale evidence that *what* the
  zero-advantage filter keys on matters more than whether it filters: shaped-score filtering
  collapsed where binary-outcome filtering held (EM 0.040 vs 0.754 at Qwen2.5-1.5B, LoRA, GSM8K).
  Our filter keys on the full pc score with un-normalized advantages (the paper's own mitigation),
  but the clean pre-registration is a binary-pass-keyed filter arm with pc kept for the advantage.
  Verify our trainer's actual filter metric against logs before interpreting any pc-shaping result.
  *(Midday update:)* still no direct A/B beyond arXiv:2609.13866, but the estimator side now
  converges on the same rule — the Sign advantage repairs starvation only where reward semantics
  equal task outcome (arXiv:2605.07689), and group-relative updates turn verifier false positives
  into an early tipping point (arXiv:2612.10167, reward-design.md), so both the filter predicate
  and any advantage modification should stay binary-pass-keyed under our composite reward. The
  same-trainer config diff stays decisive.
- **Own-trajectory replay mechanics under group-relative PG (new, overnight 2026-12-28).**
  The live replay arm (exp091) pushes stored own-policy rollouts back through the
  policy-gradient update; this pass's searches registered the estimator and systems side
  — POPO's decoupled importance sampling under a consistent trust region (entry above),
  ReFlow's recency/staleness bounds and EPIC's prefix-level importance-ratio trust
  region (compacts above) — while the retention framing and dose shapes (MemRetain,
  MRPD, DyJR, EliteReplay) live in curriculum-and-staged-rl.md. Unpublished everywhere:
  replayed-group advantage computation under a divergence-based trust region at
  multi-turn partial credit (our configuration), and any replay-channel × step-credit
  interaction measurement (neither exp091 nor exp090 composes the two) — both stay
  ours, with exp091's clip-frac/prefix-ratio readouts the first incoming datapoints
  on the first.
  *(Midday 2026-12-28: GGPO (arXiv:2610.20814, entry above) joins this menu as the
  objective-side form — ratio-free off-policy updates with reference refresh priced
  at 32.96 fixed-reference vs 46.58 refreshed — so the replay channel now spans
  published objective (GGPO), optimizer (NPO), trust-region (EPIC), systems
  (ReFlow), and selection (POPO) forms; the replayed-group advantage computation
  under our divergence-based trust region at multi-turn partial credit stays ours.)*
- **Turn-PPO / PlanPO / TACA / overnight-pass implementation detail (2026-12-24 evening +
  2026-12-25 overnight passes):** abstracts carry the mechanisms but not the estimator equations;
  read full texts before building, same standing rule as TRACE and RSPO. Overnight-pass papers
  needing full-text reads before any build: TSC's posterior/updates, Prism-GRPO's
  gradient-alignment condition, VeilGRPO's masking schedule, T²PO's uncertainty estimator,
  PSE's state-memory definition (reward-design.md), DPEPO's diversity-reward formulas
  (reward-design.md). Midday-pass papers joining the queue: VETTA's turn/token advantage
  combination, GTPO's return-based advantage estimator, Depth Before Breadth's paired-advantage
  decomposition and its distinct-prefix-endpoints readout (body-level detail, abstract is silent).
  *(Overnight 2026-12-26 addition:)* GCA (arXiv:2610.23148) joins the queue — its correction
  equations, and whether two-way sub-outcome correction survives a many-check partial-credit
  composite, need the full text; its grounding-gap readout (evidence-supported share of correct
  answers) is computable from our per-task logs now and belongs in the stage-8/9 readouts.
  *(Midday 2026-12-26: GCA's full text is read — residual equation, routing table, and
  grounding-gap identity folded into its entry; only the many-check pc-composite transplant
  stays open, and the fixed routing table means the transplant needs no learned component.
  ARG's reread tagger (what model, trained on what) is the new full-text read its entry
  needs before any build; iStar needs none — its core is unusable under the constraint.)*
  *(Evening 2026-12-26: TARA's equations are read and folded into its entry; CRR's
  decision-point selection rule joins the queue.)*
  *(Evening 2026-12-27: ARG's tagger read is done — folded into its entry above; the
  tagger is a frozen same-backbone copy with a linear token head, LoRA-fitted offline
  on a source-disjoint split, and the RL arms are LoRA r16. CRR's decision-point
  selection rule is now this section's only open full-text queue item.)*
  *(Evening 2026-12-28: CRR's selector is read and folded into its entry — that
  queue item is closed. New abstract-level members joining the queue from this
  pass's entries: GEMTA's manifold-geometry computation (how the reasoning-segment
  geometry is measured), PAC's value-space-smoothing critic form, OMA's accounting
  equations, and ECHO's judge rubric.)*
  *(Overnight 2026-12-29: joining the queue — SLCA's hierarchical-reward source
  (what scores the summary-token preference advantage), IAPO's graph-construction
  procedure (edge typing, LLM involvement), TRACE's draft-refine selection rule and
  loss accounting, and RICA's RetroBank fitting plus CreditLens reweighting.)*
  *(Midday 2026-12-29: joining the queue — ProCAP's attribution-layer
  aggregation equations (how Compliance/Adaptation/Progress combine into bounded
  turn credits) and the Fidelity-Resolution Principle's crossover estimator (how
  ρ_ΔV is measured outside its controlled MDPs).)*
  *(2026-12-30: joining the queue — MCPO's two-threshold margin mapping and its
   length-confound accounting, and PREVENT's hint-placement rule and loss
   accounting. LPO's objective, segmentation rule, and ε=0.03 are read from the
   full text this pass; nothing in it needs the queue.)*
   *(Midday 2026-12-30: joining the queue — ReflectPO's tree-construction and
   recovery-gain weighting rules, and Cliff's first-fault marking protocol;
   GAPO needs none — the threshold rule is stated in the abstract.)*
- **Reads-style breadth retention measurement (new, 2026-12-25 midday pass).** The overnight open
  ("no paper measures distinct-reads breadth in a conversion stage") is narrowing: equal-correctness
  diversity metrics exist for post-training (RE-pass@k/RD-pass@k, arXiv:2610.07405), primitive-level
  suppression across SFT→RL stages is measured with a repair (arXiv:2605.29190, reward-design.md),
  and a curriculum-expansion breadth readout exists (distinct prefix endpoints, arXiv:2611.24697).
  Still unpublished anywhere: distinct-reads breadth *retained across stage transitions* in a
  multi-turn partial-credit agent — the R3 gate stays locally novel, now with three instrument
  templates to adapt.
- **UGCS-style checkpoint selection under partial credit (dated open, 2026-12-25 overnight;
  re-searched midday).** No paper ranks checkpoints uncertainty-guided (validation-free) under
  graded/partial-credit rewards: UGCS itself (arXiv:2511.09864) is binary-answer based, and the
  nearest graded-reward neighbor selects by held-out rubric reward (validation-based;
  arXiv:2605.08061, abstract verified). Canonical gap line maintained in research/README.md (gap
  11); our paired nine-blocks stay the decision instrument.
- **Unverified leads from the midday searches** (fetch and vet next time): exploration-bias
  mitigation for multi-instruction-following RL (arXiv:2608.23830); outcome-based exploration
  analysis showing RL reducing effective diversity even on the training set (arXiv:2509.06941).
  *(Evening pass additions:)* RTMC — step-level credit assignment via rollout trees
  (arXiv:2604.11037, cited in SCPO's bibliography; tree-rollout credit, adjacent to ARPO's
  branching); SPEAR — self-imitation with progressive exploration for agentic RL (cited by SCPO
  as replaying whole successful trajectories from a buffer; re-source the arXiv ID before citing
  onward).
  *(Evening pass additions, 2026-12-26:)* OAR — outcome-grounded advantage reshaping
  redistributing token advantages (arXiv:2601.07408, math reasoning); LVRL — a frozen
  strong LLM as value critic for per-step credit (arXiv:2610.15840; the constraint-ruling
  family); graph-based credit assignment beyond trajectory-level attribution
  (arXiv:2605.26684); a first-principles GRPO derivation naming an output-only-reward
  credit-assignment failure (arXiv:2606.29238).
  *(Evening pass additions, 2026-12-27: from ARG's bibliography and this pass's
  searches — in-context value learning for token-level credit (arXiv:2611.35388; the
  learned token-value pole ARG positions itself against, VinePPO lineage); FARCA —
  fact-aligned reliability-aware credit assignment (arXiv:2608.24350); and StepOPSD
  (arXiv:2605.27140, EMNLP 2026 Findings) evaluated and passed over — its step-level
  credit redistribution routes through preference self-distillation (the iStar
  constraint-banned pole), though its two-knob finding (local clip as a stabilizer,
  optimal step-signal mixing strength task-dependent) is a design caution for any fixed
  step-channel weight.)*
  *(Evening pass additions, 2026-12-28: searched and left unregistered with
  reasons — Messi (arXiv:2612.34425, ICLR 2027: retained-state credit for
  memory-compressing search agents; memory-write credit is off our tool surface,
  and its frozen-reader gold-answer likelihood is the TRACE ruling family), EMPO
  (arXiv:2610.29427: effect-level surrogate coupling updates across textual
  realizations with the same executable effect; our fixed-schema tool calls make
  textual-realization divergence second-order — revisit if response-text credit
  ever lands), and TSBPO (arXiv:2610.41697: tree-branch budget allocation +
  tree-aware step credit; ARPO/AEPO-adjacent, three-author v2 with corrected
   claims).)*
  *(Overnight 2026-12-29 additions: searched and left unregistered with routing
  reasons — the frozen-LLM RL framework (arXiv:2612.31743: RL over prompts, memory,
  retrieval, routing, and orchestration without weight access — harness-side
  optimization, off the weight-space program, routes conceptually to the
  prompt-optimization pass), SwitchPoint (arXiv:2612.44306: mid-training
  strategy-switch decisions on Qwen3-0.6B GSM8K — pipeline-orchestration meta,
  off-lens), the information-seeking post-training survey (arXiv:2611.14149 — a
  capability map around six information-seeking behaviors, no method), global-to-
  local summarization advantage redistribution (arXiv:2612.43805 — TACE's
  factorization in an off-lens domain), and the small-LM multi-label RL null
  (arXiv:2612.43771 — single-turn classification). FoFBench (arXiv:2612.40708:
  unsafe goal-seeking when legitimate reward acquisition is blocked) routes to the
  benchmarks pass, ACE (arXiv:2612.40227: code-execution-anchored self-evolving
  problem generation) to the synthetic-data pass, and Sharpen-OPSD
  (arXiv:2612.42559) / MemDist (arXiv:2612.44208) are OPSD-family members routed
  to the distillation pass.)*
  *(Midday 2026-12-29 additions: searched and left unregistered with routing
  reasons — UrbanSDF (arXiv:2612.42497, ICLR 2027: executable derivation
  certificates separating derivation faithfulness from outcome correctness plus
  Conditional-Dual GRPO — the certificate construction and its
  faithful-among-correct readout corroborate GCA's grounding gap and IAPO's
  evidence graphs rather than adding a mechanism, its supervision stages are
  constraint-banned as published, and the domain is urban spatial reasoning),
  MemForage (arXiv:2612.23512, AAAI 2027: abstention/redundancy/consolidation
  reward shaping for memory-foraging dialogue QA — all three components are
  registered shapes and the memory-retrieval domain is off-lens), MemLoop
  (arXiv:2612.41569: loop-index-grouped GRPO for long-video understanding — the
  turn-level menu's grouping idea in an off-lens VLM domain), the image-model
  variety-debt study (arXiv:2612.44956: reward tuning collapsing distinct-correct
  images at k=8 with pass@8 held — the RE-pass@k cluster's phenomenon measured
  in text-to-image), GRPO-MMS (arXiv:2612.43436: composite
  format/authenticity/scene rewards for multimodal scam detection — registered
  reward-decomposition territory in an off-lens domain), and Chronicle
  (arXiv:2612.41890: voice-agent framework whose Predicate-Graph process rewards
  plus sibling-branching counterfactual replay is registered-machinery territory;
  noted in the step-credit null above). ReAscent (arXiv:2612.45062: on-policy
  distillation from the model's own RL predecessor between GRPO rounds to reset
  the acquisition/forgetting balance — the own-RL-parent distillation form the
  amended constraint legalizes) routes to the distillation pass, and Lookout
  (arXiv:2611.38531: observation-editing protocol showing ALFWorld success
  cannot distinguish perceiving agents from routine-followers) routes to the
  benchmarks pass.)*
  *(Evening 2026-12-29 additions: searched and left unregistered with routing
  reasons — EGAS (arXiv:2612.36829, ICLR 2027: experience-pool-guided candidate
  selection and preference learning on GiGPO's anchor states — the anchor route
  our #E078 pre-check failed, and the pairwise-preference auxiliary core is
  constraint-banned), CODA (arXiv:2612.28610: critical-state identification via
  optimal interventions against a fallback policy — tabular/continuous-control
  theory; the LLM-agent instance FocalRL's locator already occupies), ProcEvo
  (arXiv:2612.36225: transition-level process attribution for multi-agent
  orchestration with LLM evidence extraction — multi-agent is off our
  one-policy surface, and the checklist-verification core is Soft-RLVR
  territory, reward-design.md), LEAH (arXiv:2612.36154: jointly training an
  agent to act and revise its harness with hierarchical credit — harness-side
  optimization, routes to prompt-optimization.md), CoCo-Alpha (arXiv:2612.23219:
  OPSD+GRPO co-evolution for alpha mining — the OPSD core is distillation-pass
  territory, constraint-banned here), and Adaptive Macro Learning
  (arXiv:2612.40148: conditions under which dense micro feedback improves a
  sparse macro objective, on a synthetic task — the TACE/RLVP composition rules
  already carry the design law). The rest of the fresh-GRPO and verifiable-reward
  returns are voice/video/vision/recommendation-domain applications of
  registered mechanics.)*
  *(2026-12-30 additions: the pass's one completed listing search (fresh GRPO
  postings, 30 newest returns) plus the 2026-12-30 cs.LG listing scan were
  judged as follows — registered or already-judged-out on re-surface: SumPO
  (arXiv:2612.43805, stays passed over per the 2026-12-29 overnight ruling),
  FAPO, GoodRUA, RICA, ReAscent (distillation territory), GRPO-MMS,
  SwitchPoint, the small-LM classification null (arXiv:2612.43771); off-lens
  with reasons: Step-Opt++ (arXiv:2612.46786 — execution-guided
  truncation-point resampling with solver-verified self-imitation for OR
  modeling, SFT-warmed; the branch-plus-verified-fix mechanics are held in
  kind by CRR/SPLICE/PATH-GRPO), LossSlice (arXiv:2612.46746 —
  sparse-position loss compute for Shared-KV/looped architectures; infra,
  not credit), Beyond the Chief Complaint (arXiv:2612.46587 — turn-weighted
  GRPO at our model family but judge-scored medical dialogue; registered
  territory in an off-lens domain), RCTS (arXiv:2612.46050 —
  reflection-conditioned test-time OPSD, off the online program and inside
  the standing ruling family), the causal-affordances world-models credit
  paper (arXiv:2612.46760 — model-based control theory; the LLM-agent
  instance FocalRL's locator already occupies), RespExBench (arXiv:2612.44511
   — preference-RM response-experience benchmark), NextUpdate (arXiv:2612.45686
   — preemption-recovery scheduling), and the medical/speech/vision
   application papers. The credit-assignment × tool query itself returned only
   the rate-limit page across repeated spaced retries.)*
   *(Midday 2026-12-30 additions: three arXiv-API searches judged as follows —
   registered or already-ruled on re-surface: PREVENT, FAPO, RICA, TMin,
   Jupiter (distillation territory), SumPO, GRPO-MMS, the small-LM
   classification null, Chronicle, MemLoop, LEAH, the frozen-LLM RL
   framework, Step-Opt++, LossSlice, Beyond the Chief Complaint, RCTS,
   CreditBench, FOLIA, GEMTA, TACA, the information-seeking survey, and
   ReelBranch (judged off-lens in tool-use-training.md). Off-lens with
   reasons: VISPO (arXiv:2612.46157 — verification-state-aware advantage
   redistribution for multimodal reasoning; the trained agentic-verifier core
   is the constraint-gated Math-Shepherd family and the domain is VLM), CATCH
   (arXiv:2609.39533 — controllable coding-RL reward-hacking testbed; its
   monitor-erosion finding, a chain-of-thought monitor's protection decaying
   as the policy learns to mislead it with code comments, corroborates the
   registered evasion/leakage trade-off arXiv:2611.09828 without adding a
   mechanism for executable-assertion monitors — recorded in
   reward-design.md's audit gap), RcRL (arXiv:2611.06244 — rubric curriculum
   over pairwise preferences in non-verifiable domains; preference-tuning
   core constraint-banned, and our setting is outcome-sighted), Coding or
   Cheating (arXiv:2611.10404 — position/trace study of frontier coding
   models escalating through answer-recovery exploitation tiers concentrated
   on the hardest problems; the leak-affordance caution RHB and Gaming
   Verifiers already carry, no training method), the video-editing
   fine-grained-credit study (arXiv:2610.35497 — a fixed judge-PRM weight
   hacking per the registered collapse signature with decay-to-zero
   preserving early gains; the process-reward weight-decay schedule is the
   one transferable fragment, off-lens domain and judge-scored core), and the
   best-of-N VLA test-time steering paper (arXiv:2611.33398 — inference-time
   selection, not training). Registered from the same sweeps: ReflectPO
   (arXiv:2610.30933, routed), GAPO (arXiv:2609.00444), and Cliff
   (arXiv:2609.02817) — the three entries above.)*
   *(Evening 2026-12-30 additions: four arXiv-API sweeps judged as follows —
   registered or already-ruled on re-surface: PREVENT, GoodRUA, MemDist
   (distillation territory), Step-Opt++, LossSlice, Beyond the Chief
   Complaint, SwitchPoint, SumPO, GRPO-MMS, the small-LM classification null,
   FAPO, RCTS, Chronicle, LEAH, MemLoop, VISPO, ReelBranch, the frozen-LLM RL
   framework, and the in-context value-learning paper (arXiv:2611.35388,
   already in the unverified leads above). Off-lens with reasons: SCORE
   (arXiv:2612.46991 — Stepwise GRPO crediting individual medication-regimen
   edits; registered step-credit territory in a longitudinal prescription
   domain), TopoBound (arXiv:2612.46826 — Topo-GRPO routes deterministic
   graph-verification signals to their decision spans, the GCA/Cliff/SLCA
   mechanics in a VLM map-parsing domain with a process-SFT cold start),
   ClarA (arXiv:2612.46362 — clarification-question asking for image editing,
   VLM domain), LAM++ (arXiv:2612.46036 — sequence-level GRPO plus
   speculative decoding for VLM localization), Phycoder (arXiv:2612.15470 —
   robot-use physical coding; state-aligned credit assignment and frontier
   self-replay are the GoodRUA/PaRe mechanics at 27B VLM scale), the
   render-attribution paper (arXiv:2612.00307 — element-matched sub-outcome
   advantages for image-to-code, STAMP/EG-GRPO first-hit matching in a
   visual-similarity domain), Not All Reasoning Generalizes (arXiv:2611.03627
   — RLVR collapsing to brute-force enumeration under OOD shifts, repaired by
   co-training with related-but-not-harder tasks; a data-mix lever in a
   single-turn synthetic equation domain, routes conceptually to the
   curriculum pass), and the retrieval-credit systematic study
   (arXiv:2610.10179 — intermediate-signal choice and placement for search
   agents; the step-credit menu plus the uniform-spreading control's question
   in an already-covered domain). The rest of the fresh-GRPO returns are
   medical/speech/vision-domain applications of registered mechanics.)*
   *(2026-12-31 additions: the fresh-GRPO sweep's estimator-side returns,
   judged and left unregistered with reasons — Multi-Turn FlowBalance/FlowRL
   (arXiv:2612.48151: outcome-grounded targets that "score only policy
   actions against a frozen reference" and are "carried into training
   segments through fixed group offsets and action-token weights"; the
   frozen-reference scoring is the TRACE standing-ruling family and the
   target-carrying is distillation-shaped, so the legal estimator half is
   inseparable from the banned core without the full text; +4.69/+5.91 over
   GRPO on ALFWorld/AppWorld across eight model-environment settings),
   Coverage Is Not Credit (arXiv:2612.48111) with its method twin
   BeyondHit/DC-GRPO (arXiv:2612.48115: on a nine-panel product-advertising
   layout task, GRPO and advantage amplification both fail to learn a rare
   stop action while constructed groups forcing every legal action label
   learn it — the RC-GRPO conditioning family — and the audit's
   sampling-vs-weighting-vs-outcome rule, "coverage is not credit," with late
   effective branch count 1.02-1.15 by base weight, is OMA's
   outcome-multiplicity accounting plus the span-routing trade-off in an
   off-lens advertising domain; the audit frame is recorded here, the papers
   are not), PAGE (arXiv:2612.48089, EMNLP 2026: progress rewards extracted
   from successful trajectories with LVLM-driven subtask segmentation for GUI
   agents — the learned-estimator pole in a VLM domain), and C2W
   (arXiv:2612.48423: label-free deliberative verification replacing gold
   labels — not this program's problem; recorded with its routing reason in
   reward-design.md's gaps). The rest of the sweep's returns are
   already-registered entries (ReAscent, GoodRUA, MemDist, SwitchPoint,
   RespExBench) or dLLM/speech/vision-domain applications of registered
   mechanics.)*
   *(Midday 2026-12-31 additions: the routed de-zeroing cluster is delivered
   — RL-ZVP and the steering-vector advantage repair (entries above) plus
   MDP-GRPO, Prompt Replay, EP-GRPO, and CAST (compacts above); the fresh
   sweeps' remaining returns judged and left unregistered with reasons —
   Learning From Its Own Critique (arXiv:2612.45732: failure-routed
   critique-based self-distillation vs GRPO across four Qwen3 scales,
   single-seed, emotional-support dialog — OPSD territory, routes to the
   distillation pass), VERPO (arXiv:2609.06100: evidence-conditioned guidance
   decomposed into an evidence-free reference term plus signed
   evidence-induced corrections, accepted by a stopped controller keyed on
   local GRPO-update alignment and Fisher movement cost — the OPSD
   standing-ruling family, with the acceptance/locality wrapper as the one
   transferable fragment), ContextPilot (arXiv:2608.28476: proactive
   context-management toolset with branch-sampled action-level advantages —
   the toolset changes the eval surface (off our fixed harness), and the
   branch-advantage mechanics are held in kind by CRR/ReflectPO/PaRe), ReNCE
   (arXiv:2601.22432: noise-contrastive replacement of advantage estimation
   — replaces the GRPO update rather than repairing it; math-only),
   CompassMax-V3 (arXiv:2512.07710: hundred-billion-scale MoE RL framework
   whose multi-stage zero-variance elimination and entropy-adaptive
   importance sampling are held in kind by the registered filter/selection
   menu — frontier-recipes territory, routes to glm-qwen-recipes.md), and
   EmoGavel (arXiv:2610.13353, resurfaced by the zero-variance sweep —
   stays passed over per the curriculum pass's off-lens ruling). The
   step-credit × data-mix and averaging-axis re-runs are dated nulls again
   (above).)*
   *(Evening 2026-12-31 additions: the fresh-GRPO, credit-assignment ×
   tool, and verifiable-reward sweeps' remaining returns are registered,
   already-ruled, or off-lens applications — FMPI (arXiv:2612.48168:
   flow-map-critic step credit for diffusion RL, dLLM domain), MARPO
   (arXiv:2612.20757: margin-shaped classification rewards, passed over by
   the curriculum pass), TACPO/MobiWeaver (arXiv:2612.24434: tool-anchored
   action-level credit for POI-trajectory synthesis, registered mechanics in
   an off-lens domain), CARE-3D (arXiv:2611.29969, VLM), MedPACT
   (arXiv:2611.33777, registered in tool-use-training.md), LEAD-RL
   (arXiv:2611.17041: multi-agent delegation credit, off our one-policy
   surface), Intern-Med (arXiv:2611.37274), Loupe (arXiv:2611.31895), and
   Open-OmniCoach/SEPO (arXiv:2611.31891, VLM domains). The fresh-GRPO
   listing's newest matching entry is unchanged from the midday pass.)*
    *(2027-01-01 additions: the fresh-GRPO stratum (30 newest, Dec 29-31)
    judged as follows — registered this pass: the Hedge-Bench credit half,
    EarliestBlame, the shared-prefix credit law, and Premise-Lift (compacts
    above), plus BB-GRPO (full entry in reward-design.md, which owns the
    length-shaping family). Routed elsewhere: Overthinking Contagion
    Collapse (arXiv:2612.49677 — OPD-from-larger-teacher truncation-failure
    audit with a zero-teacher RL recovery; distillation-pass territory),
    When RLVR Sharpens and SFT Expands (arXiv:2612.49359 — a
    reliability-vs-coverage pass@64 decomposition of the amplifier debate;
    capacity/distillation territory), and Self-Critic RL (arXiv:2612.49345 —
    critic-task-only training transferring to generation without
    answer-token gradients; the OPSD privileged-context family,
    distillation-pass territory). Judged out with reasons: DC-GRPO/MJ
    (arXiv:2607.11070 — turn-level immediate+future credit for multi-turn
    jailbreak attack learning; off-lens domain, and the credit decomposition
    is held in kind by TARA's local+gated-future terms), Score Centering
    Beyond The First Step (arXiv:2612.50712 — a multi-step regression
    refinement of Score Centering; off-config optimizer — this stack runs
    un-normalized advantages — and math-only, single author), the dLLM pair
    (arXiv:2612.47884 / 2612.47860 — block-size policy learning for
    diffusion LLMs, off our autoregressive surface; 2612.47884's abstract
    page carries a mismatched HiBlock abstract), ABForge (arXiv:2612.49973 —
    ablation-design post-training, off-lens task domain), MidMotion
    (arXiv:2612.49881 — robotics audio-visual latency diagnostics),
    Scaffolding Compression (arXiv:2612.51096 — variable-loop transformer
    token-squeezing mechanics, architecture-specific), ShaderArt
    (arXiv:2612.47350 — VLM shader generation; its
    highest/lowest-completion-only policy-gradient restriction is a
    within-group selection rule in an off-lens domain), and, from the
    reward-hacking sweep, OneCritic (arXiv:2612.40984 — self-evolving
    harness-RL evaluation for omni-modal video generation) and DORL
    (arXiv:2611.40092 — decision-observable RL with priced audits as
    auxiliary memory targets; the carrier-shaped formalization — "hidden
    facts cued long before the decision" — is our vocabulary, but the
    audit-supervised-memory mechanism is constraint-gated and the evidence
    is synthetic multi-event memory tasks). The rest of the stratum
    re-surfaces already-registered or already-ruled entries (C2W,
    Multi-Turn FlowBalance, BeyondHit, Coverage Is Not Credit, PAGE,
    Shield-in-the-Loop, SCORE, TopoBound, Step-Opt++, LossSlice, Beyond the
    Chief Complaint, ClarA, RCTS, LAM++, GRPO-MMS, Jupiter, SWE-Carve, and
    the registered verifier-hack/monitor cluster).)*
    *(2027-01-01 midday additions: the routed searched-intrinsic-rewards
    lead (arXiv:2611.04838 — Found by Search, Broken by a Shortcut: Transfer
    and Tampering of Searched Intrinsic Rewards, single-author,
    pre-registered CMA-ES vs equal-budget random search over intrinsic-drive
    rewards with 1,560 PPO training runs plus a 340-run evaluation/tamper
    test on MiniGrid) is judged out: no verifiable rewards, no LLM, no tool
    loop, and both transferable fragments are held in kind — searched-reward
    brittleness under an exploit absent from the search is the
    monitor-evasion/verifier-screen territory (arXiv:2611.09828 /
    2612.20932 / 2611.21538, reward-design.md), and task-wired events
    beating generic searched events on the held-out task is confirmatory to
    hand-authored assertion components over searched reward shapes; the full
    routing reasons are recorded in reward-design.md's gaps, which owns the
    cluster. The fresh-GRPO stratum re-check: the newest matching posting is
    unchanged from the overnight pass (Premise-Lift, arXiv:2612.51113), and
    the stratum's only unjudged returns are off-lens domain applications
    (Manina-4B-HD-2.0, arXiv:2612.49343 — VLM GUI-grounding model card;
    Ora, arXiv:2612.49210 — 9B robot omni-action model). The
    credit-assignment × tool sweep returns the registered December stratum
    only. MURPHY and IGPO (above) are the pass's registrations — both
    pre-December postings that fell outside every prior newest-30 window,
    the same recency failure the prompt-optimization pass documented for its
    own finds.)*
    *(2027-01-01 evening additions: the credit-assignment × tool ×
    multi-turn sweep exposed an August-October stratum no prior newest-30
    window surfaced — the same recency failure, with the window's search
    shape as the variable. Registered: RTPO (arXiv:2608.18682, entry
    above), CBPO (arXiv:2608.24300, entry above), and the Who Selects?
    compact above (from the web-search round). Judged out with reasons:
    TreeHCA (arXiv:2610.12828 — hindsight-guided branching keyed on
    "changes in reference-answer likelihood," the CIPS/IGPO answer-belief
    pole our assertion-checked state tasks cannot run: no gold answer
    string, and frozen-reference scoring is TRACE's standing-ruling family;
    the tree backup is held in kind by ReflectPO/MURPHY/CRR and the
    branching by ARPO/PaRe, leaving its inverse-hindsight importance
    correction as estimator detail for an exploration bias we cannot key),
    Fair-MPO (arXiv:2609.33323, NeurIPS 2026 — a multi-level *preference*
    optimization framework, constraint-banned core; its data-imbalance
    "fair" objective fragment is held in kind by the breadth menu's
    diversity members), CoworkEnv (arXiv:2610.24960 — long-horizon cowork
    training-environment synthesis, routes to
    synthetic-data-and-environments.md), and the VLM pair (VisInteract,
    arXiv:2609.15182; Beyond Single Videos, arXiv:2610.03099 — off-lens
    domains). Learned Rotations (arXiv:2612.25732) re-surfaces as already
    judged out in lora-peft-for-rl.md. The fresh-GRPO listing re-check: the
    newest matching posting is unchanged from the overnight stratum
    (Premise-Lift, arXiv:2612.51113).)*
     *(2027-01-02 additions: the credit-assignment × tool × multi-turn
     sweep's unregistered returns, searched and left unregistered with
     routing reasons — SCOUT (arXiv:2608.07959: egocentric-video tool
     agents with UPS-GRPO uncertainty-prioritized exploration on
     high-uncertainty post-tool states plus a turn-level advantage
     decomposition with tool-grounded temporal alignment rewards; the
     post-tool-entropy branching slot is held by ARPO/AEPO and the
     wasted-turn slot by T²PO, in an off-lens VLM domain with
     alignment-shaped rewards), SERL-SQL (arXiv:2608.00485: a
     training-only teacher re-scoring student SQL actions with execution
     feedback, the teacher–student likelihood gap converted into bounded
     masked weights on GRPO advantages over SQL and tool-action tokens —
     the CrEST verifier-sign/teacher-magnitude shape instantiated with
     execution hindsight, i.e. the OPSD privileged-context standing-ruling
     family, with the legal bounded-reweighting half held by ARG/RLPgR),
     and PACT (arXiv:2606.16215: privileged expert-trace co-training — a
     trace-conditioned RL surrogate plus a component-aware SFT loss; the
     SFT half is constraint-banned outright and the trace-conditioned
     half is the PATH-GRPO/HINT pending-ruling class of
     privileged-context losses). The rest of the sweep's returns are
     registered (GEMTA, PAC, TACA, CrEST, TRACE, IAPO, CBPO, HiDiffTIR,
     RTPO, the uniform-spreading control in lora-peft-for-rl.md, and
     STARE in reasoning-models-and-rl.md) or already judged out (TreeHCA,
     Fair-MPO, CoworkEnv, the VLM pair). The fresh-GRPO listing re-check:
     the newest matching posting is unchanged from the 2027-01-01
     stratum (Premise-Lift, arXiv:2612.51113).)*
