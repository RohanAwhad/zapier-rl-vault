---
topic: Tool-use / function-calling training: formats, parsers, tool-schema conditioning
last_ingested: 2027-01-02
---

# Tool-Use / Function-Calling Training: Formats, Parsers, Tool-Schema Conditioning

**Project lens:** LoRA-tune Qwen3.5-4B with online GRPO on GLM-5.3-authored synthetic
AutomationBench-style finance tool-agent tasks; eval on the real 100-task / 712-assertion
benchmark (per-task named tools, 25 turns), best 49.06% pass vs 59.0% reference (+9.94 gap). FULLY-RL:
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

Ingestion pass 4 (2026-12-25, morning): +7 entries marked **(new)** — LoopTool (the
pass-3 named neighbor), strategy-space exploration (SGE), an implicit-constraint
carrier benchmark (Implicit Intelligence), scenario-controlled recovery (Bench2Robust),
tool-response interruption training (TRIAL), a single-tool action-abstraction RL recipe
(RepoNavigator), and hard-negative refusal training (Tools Inside-Out). All verified
against their arXiv abstract pages on 2026-12-25; RepoNavigator's v6 full text was also
read. One compact registration (ToolSearcher) added in the gaps.

Ingestion pass 5 (2026-12-25, afternoon): +6 entries marked **(new)** — the
first explicit tool-diversity reward objective in this note (SPaRK), a VLM
tool-use-collapse study that separates usage frequency from rollout diversity
(Diversity Over Frequency), uncertainty-aligned decision rewards (TRUST),
failure-conditioned recovery RL at our exact base class (FC-SWE),
execution-grounded action-level credit with a named zero-advantage diagnosis
(AnyTool-Agent/EGPO), and the first training-side result in the implicit-rule
family (TTExplore). One compact registration (ParaManager) added in the gaps;
the recovery-vs-decision-quality decomposition surfaced by search (BudgetMix,
arXiv:2611.06483) was found already cross-registered in
[small-model-capacity.md](small-model-capacity.md) and was not re-added. All
new entries were verified against their arXiv abstract pages on 2026-12-25.

Ingestion pass 6 (2026-12-25, night): +2 entries marked **(new)** — EAPO
(difficulty-aware tool-call penalty shaping that explicitly preserves exploration
on harder queries, plus tool-free trajectories as a group-composition variance
source; v3 revised 2026-12-23) and AOVO (the call-contingent-reward critique and
its data-centric alternative: attribution-gated, policy-adaptive reallocation
under an outcome-only reward). Two observation/environment-supervision neighbors
(ActObs, EnvRL) registered compact in the gaps and routed to the architectures
pass. All new items were verified against their arXiv abstract pages on
2026-12-25.

Ingestion pass 7 (2026-12-26, morning): +1 entry marked **(new)** — Fission-GRPO
(on-policy recovery training for execution errors: failed trajectories fissioned
into new training instances carrying error-simulator diagnostics, recovery
rollouts resampled on-policy; ACL 2026). One compact format-side registration
(Guided-Structured Templates) added in the gaps; MSFC (arXiv:2612.20687) found
and left unregistered with the reason recorded in the pass-7 remainder. All new
items were verified against their arXiv abstract pages on 2026-12-26. The dated
opens — channel-breadth as an explicit objective at 4B/LoRA/partial-credit, RL
training of allusion-reading — returned nothing again; dated nulls in the gaps.

Ingestion pass 8 (2026-12-26, afternoon): +1 entry marked **(new)** — TAO-RL
(tool-aware online data curation: a tool-success filter on failing rollouts
ahead of zero-advantage query filtering, plus advantage amplification on
high-entropy tokens after successful tool calls; v1 June 2026, v2 revised
2026-12-20). One compact breadth-objective registration (Randomized
Objectives) added in the gaps and routed to the reward-design pass. The
dated opens — channel-breadth as an explicit objective at
4B/LoRA/partial-credit, RL training of pointer-following allusion-reading,
breadth-retention coupling, recovery-at-our-scale — returned nothing again;
dated nulls in the gaps.

Ingestion pass 9 (2026-12-26, night): +1 entry marked **(new)** — ToolRM
(the learned reward-model pole of tool-reward granularity: preference pairs
built by rule-based scoring, a BFCL-based RM benchmark, Qwen3-4B/8B reward
models, and inference-time Best-of-N / self-correction uses). Two compact
gap registrations — ImpRIF (training-side implicit-reasoning instruction
following, the carrier-gap neighbor) and Feedback Is Not a Free Lunch (the
exploration cost of auxiliary information, routed to the curriculum pass).
All new items were verified against their arXiv abstract pages on
2026-12-26. The dated opens — channel-breadth as an explicit objective at
4B/LoRA/partial-credit, RL training of pointer-following allusion-reading,
breadth-retention coupling, recovery-at-our-scale — returned nothing
again; dated nulls in the gaps.

Ingestion pass 10 (2026-12-27, early morning): null pass — no entries added; the
note holds at 49. Three search rounds (fresh tool-calling training postings;
breadth/diversity objectives; implicit-constraint, credit, and recovery training)
plus a last-14-days agent-paper aggregator listing (updated 2026-12-24) returned
only items already registered in this note or cross-registered elsewhere; two
off-lens finds were left unregistered with routing reasons in the gaps. The dated
opens — channel-breadth as an explicit objective at 4B/LoRA/partial-credit, RL
training of pointer-following allusion-reading, breadth-retention coupling,
recovery-at-our-scale — returned nothing again; dated nulls in the gaps.

Ingestion pass 11 (2026-12-27, afternoon): +3 entries marked **(new)** — the
routed lead ProgAgent (programmatic tool calling as a training paradigm:
verifiable long-horizon task synthesis with environment-state difficulty
scaling, a persistent-kernel PTC runtime, cold-start SFT then binary-reward
RL; 215 tasks × four scales; PTC-trained beats DTC-trained under both
evaluation interfaces), CIPR (cross-interface consistency regularization —
the interface-binding repair that generalizes beyond the training interface
distribution, evaluated inside RL post-training), and LeaveItOutBench
(absence conventions in stateful tool use — unstated omission semantics cost
26.7 points; explicit rule tables repair them without worked examples). Two
compact registrations added in the gaps — T-Lens (label-free inference-time
tool-call withholding) and STIR (state-guided trajectory repair;
teacher-diagnosis caveat). Three arXiv search rounds (recent function-calling
postings; recent tool-use RL postings; a targeted breadth/diversity sweep).
All new items were verified against their arXiv abstract pages on 2026-12-27;
ProgAgent's full text was also read. The dated opens — channel-breadth as an
explicit objective at 4B/LoRA/partial-credit, RL training of
pointer-following allusion-reading, breadth-retention coupling,
recovery-at-our-scale — returned nothing again; dated nulls and routing
reasons in the gaps.

Ingestion pass 12 (2026-12-27, night): +2 entries marked **(new)** —
StateAlign (state-contrastive RL for reliable multi-turn tool agents: five
paired task conditions, token-level contrasts comparing the same generated
reasoning and actions under state twins, tool-hallucination reduction across
three Qwen3 sizes, BFCL v4 multi-turn 45.5% → 55.2% at Qwen3-8B) and TAR
(trace-support-conditioned search penalties: a bounded Tool Credit Score
computed from the agent's own likelihood of the response with vs without its
interaction trace, penalizing only correct searches with weak support). One
compact registration added in the gaps — SPADER (diversity-aware exploration
rewards in long-horizon tool use; the step-credit half routes to the
agentic-RL pass). Three arXiv search rounds (recent tool-calling RL
listings; a breadth/diversity-objective sweep; a targeted implicit-constraint
round returning nothing on-lens). All new items were verified against their
arXiv abstract pages on 2026-12-27. The dated opens — channel-breadth as an
explicit objective at 4B/LoRA/partial-credit, RL training of
pointer-following allusion-reading, breadth-retention coupling,
recovery-at-our-scale — returned nothing again; dated nulls and routing
reasons in the gaps.

Ingestion pass 13 (2026-12-28, morning): null pass — no entries added; the
note holds at 54. Three search rounds (recent tool-calling/function-calling
RL postings; a breadth/diversity/exploration sweep; an implicit-constraint
and underspecified-request round) returned only items already registered
here or cross-registered elsewhere (When the Loop Closes, State-Verified RL,
SYNTHAGENT, DFAR, FOLIA, MORL, GEMTA, AnyTool-Agent among them); five
off-lens finds were left unregistered with routing reasons in the gaps. The
dated opens — channel-breadth as an explicit objective at
4B/LoRA/partial-credit, RL training of pointer-following allusion-reading,
breadth-retention coupling, recovery-at-our-scale — returned nothing
again; dated nulls in the gaps.

Ingestion pass 14 (2026-12-28, afternoon): null pass — no entries added; the
note holds at 54. Three search rounds over the arXiv API (the web-search
backend rate-limited again): a recent tool-calling/function-calling RL
posting sweep, a breadth/diversity sweep, and an implicit-constraint round.
Everything on-lens was already registered here or cross-registered elsewhere
(DuplexOne, GEMTA, ST-DAG, CARTER, REINFORCE-K, Closed-Book Thinking, FOLIA,
MORL, PRIOR, MedPACT, StateForge, State-Verified RL, Nanbeige4.3-3B, MSFC,
SkipStop, ALET, TIO, LeaveItOutBench, T-Lens, ARG, AnyTool-Agent among
them); six vault-relevant off-lens finds were left unregistered with routing
reasons in the gaps. The dated opens — channel-breadth as an explicit
objective at 4B/LoRA/partial-credit, RL training of pointer-following
allusion-reading, breadth-retention coupling, recovery-at-our-scale —
returned nothing again; dated nulls in the gaps.

Ingestion pass 15 (2026-12-28, night): null pass — no entries added; the
note holds at 54. Three search rounds over the arXiv API (the web-search
backend rate-limited again): a recent function-calling RL posting sweep, a
recent tool-use agent-RL sweep, and a targeted breadth/diversity round.
Everything on-lens was already registered here or cross-registered
elsewhere (InScribe, FOLIA, STIR, CreditBench, AnyTool-Agent, When the Loop
Closes, Bench2Robust, CIPR, ECHO, TRUST, CCTU, SYNTHAGENT, DFAR, CoTaP,
PaRe, SkipStop, MaxSail-withdrawn among them); ten vault-relevant finds
were left unregistered with routing reasons in the gaps. The dated opens —
channel-breadth as an explicit objective at 4B/LoRA/partial-credit, RL
training of pointer-following allusion-reading, breadth-retention
coupling, recovery-at-our-scale — returned nothing again; dated nulls in
the gaps.

Ingestion pass 16 (2026-12-29, morning): +3 entries marked **(new)** — the
routed lead MMHealAgent (silent tool drift: a generated-and-verified drift
environment, the finding that agents rarely self-correct under drift even
with explicit guidance, and drift-gated context-contrastive
self-distillation; routed here by the 2026-12-29 overnight distillation
pass), an argument-level failure diagnosis separating schema violations
from wrong values (Right Format, Wrong Value), and a history-conditioned
first-call encoding-error study with a zero-training history-normalization
repair (Old-Unit Tool Histories). The second routed lead, TIO
(arXiv:2612.35696), was re-verified against its abstract page and is
already a full entry here (pass 4) — not re-added. Four arXiv API sweeps
(recent function/tool-calling listings; tool-calling × reinforcement
learning; implicit constraints / underspecified requests; a targeted
breadth/diversity round — the web-search backend rate-limited again)
returned otherwise registered, cross-registered, or off-lens items;
routing reasons in the gaps. All new entries were verified against their
arXiv abstract pages/feeds on 2026-12-29. The dated opens —
channel-breadth as an explicit objective at 4B/LoRA/partial-credit, RL
training of pointer-following allusion-reading, breadth-retention
coupling, recovery-at-our-scale — returned nothing again; dated nulls in
the gaps. The note holds at 57.

Ingestion pass 17 (2026-12-29, afternoon): +2 entries marked **(new)** —
SecondChance (an error-recovery benchmark whose checkpoints come from agents'
own failed attempts on τ²-bench, BFCL, and AppWorld, resumed under four
assistance conditions with correction, completion, compliance, state
preservation, durability, and cost scored separately — the recovery cluster's
eval-side member) and When Local Progress Misleads (the premature-completion
mechanism: local progress and successful-but-wrong-effect actions drive early
completion claims through a steerable residual-stream direction, plus a
reachability-judgment framework for tasks the available tools cannot
complete). Three arXiv API search rounds (recent function/tool-calling
listings; a breadth/diversity sweep; an implicit-constraint/underspecified/
recovery round — the web-search backend rate-limited again) returned
otherwise registered, cross-registered, or off-lens items; routing reasons in
the gaps. Both new entries were verified against their arXiv abstract pages
on 2026-12-29. The dated opens — channel-breadth as an explicit objective at
4B/LoRA/partial-credit, RL training of pointer-following allusion-reading,
breadth-retention coupling, recovery-at-our-scale — returned nothing again
(SecondChance is eval-side, not training); dated nulls in the gaps. The note
holds at 59.

Ingestion pass 18 (2026-12-29, night): +3 entries marked **(new)** —
Lightweight Tool Probing (a zero-training frozen evidence bank of raw tool
responses probed once per toolset, retrieved as short excerpts at task time;
the observation-side complement to schema documentation, BFCL
41.75%→49.75% at 1.09× tokens), ANPO (the trajectory-penalty mechanism —
outcome-only Tool-RLVR penalizes a proper tool-call decision whenever a
later stage fails, so small agents stop calling tools — plus necessity-keyed,
stage-separated decision credit; ICLR 2027), and CORA (an independent repair
agent supervised by the paired terminal outcomes of counterfactual rollouts,
distinguishing beneficial repairs from superficial modifications — the
training-side form of SecondChance's correcting-vs-recovering split). Three
arXiv search rounds (recent function/tool-calling listings; tool use ×
reinforcement learning, date-sorted; a targeted tool-diversity sweep — the
web-search backend rate-limited and the arXiv API returned "Rate exceeded",
so the rounds ran over the arXiv search UI) returned otherwise registered,
cross-registered, or off-lens items; routing reasons in the gaps. All new
entries were verified against their arXiv abstract pages on 2026-12-29. The
dated opens — channel-breadth as an explicit objective at
4B/LoRA/partial-credit, RL training of pointer-following allusion-reading,
breadth-retention coupling — returned nothing again (ANPO is the new
mechanism-level nearest on the breadth side but trains call-rate, not
channel-breadth); recovery-at-our-scale gains CORA as a
consequence-grounded nearest but stays open (independent agent, no partial
credit, scale unstated). The note holds at 62.

Ingestion pass 19 (2026-12-30, morning): +1 entry marked **(new)** —
AgentRobustBench (the recovery cluster's sim-to-real member: 22
perturbation types for tool-use agents organized by POMDP component, each
grounded in a verified GitHub issue or documented tool-calling failure; a
sharply uneven robustness profile — observation perturbations cost <5%
while reward-relevant and transition perturbations cost ~40%/30% with
scale not closing it — and ToolRL-DR, a domain-randomization RL recipe at
a 3B backbone whose induced retry policy transfers to unseen runtime
perturbations; NeurIPS 2026 Evaluations and Datasets Track). One compact
registration added in the gaps — ReflectPO (branch-difference recovery
hints plus tree-structured action-level credit; the credit half routes to
the agentic-RL pass). Three arXiv API search rounds (recent
function/tool-calling RL listings; tool use × reinforcement learning,
date-sorted; a targeted breadth/diversity sweep — the web-search backend
rate-limited again). All new items were verified against their arXiv
abstract pages/feed on 2026-12-30. The dated opens — channel-breadth as
an explicit objective at 4B/LoRA/partial-credit, RL training of
pointer-following allusion-reading, breadth-retention coupling —
returned nothing again; recovery-at-our-scale gains AgentRobustBench as
the nearest small-scale robustness-training instance but stays open
(domain-randomized RL over function-calling-style trajectories with
binary scoring, not partial-credit multi-turn). The note holds at 63.

Ingestion pass 20 (2026-12-30, afternoon): +2 entries marked **(new)** —
the tool-result representation factorial (Human-Readable Values: stating
dates, times, and amounts in human-readable form carries +13.8 points of
decision-model reply-validation accuracy while JSON-vs-plain-lines moves
less than one; the observation-side sibling of TSCG/Notation Matters/LTP,
landing on the epoch-timestamp channel) and VERSA (world models as version
spaces: rule-posterior planning under risk constraints with explicit
value-of-information decisions — the carrier cluster's first
decision-theoretic form). Two compact registrations added in the gaps —
harness-report integrity for interrupted tool calls (Tell Only What You
Know) and relational-state shields (RelShield). Four search rounds (the
web-search backend rate-limited again, so the rounds ran over the arXiv
API): a recent function-calling RL listing sweep, a date-sorted tool-use ×
RL sweep, a targeted breadth/diversity round, and a fresh-window
tool-titled sweep that surfaced the four new items. All new items were
verified against their arXiv abstract pages on 2026-12-30. The dated
opens — channel-breadth as an explicit objective at
4B/LoRA/partial-credit, RL training of pointer-following
allusion-reading, breadth-retention coupling — returned nothing again
(VERSA is inference-side); recovery-at-our-scale gains the
harness-reporting fragment but stays open. The note holds at 65.

Ingestion pass 21 (2026-12-30, night): null pass — no entries added; the
note holds at 65. Three search rounds over the arXiv API (the web-search
backend rate-limited again): a recent function-calling × RL listing sweep,
a date-sorted tool-use × RL sweep, and a targeted tool-diversity/breadth
round. Everything on-lens was already registered here or cross-registered
elsewhere (Twinkle, the checking-evidence bound, InScribe, TRIAL, ANPO,
Bench2Robust, CreditBench, MORL, GEMTA, ECHO, CCTU, SYNTHAGENT, the
tool-cloning audit, and the pass_X@k estimator among them); four
unregistered finds were left unregistered with routing reasons in the
gaps. The dated opens — channel-breadth as an explicit objective at
4B/LoRA/partial-credit, RL training of pointer-following
allusion-reading, breadth-retention coupling, recovery-at-our-scale —
returned nothing again; dated nulls in the gaps.

Ingestion pass 22 (2026-12-31, morning): +1 entry marked **(new)** — TAP
(tail-aware post-training for safe tool use: with a single harmful tool
call "often cannot be undone," mean-reward GRPO "averages these failures
away and favors the shortcut" — leaving every evaluated agent less safe
than its untrained base on benign tool-use tasks — while a
certainty-equivalent objective with entropic-risk weighting over the
worst rollouts, "a drop-in replacement for GRPO," lowers harm below both
base and GRPO while "largely preserv[ing] task completion and general
capability"; SafeTask, its benchmark, is the eval-side safety twin of the
carrier shape — benign requests, hidden hazards). Three arXiv API search
rounds (the web-search backend rate-limited again): a function-calling ×
RL listing sweep, a date-sorted tool-use × GRPO sweep that surfaced the
new entry, and a targeted breadth/diversity round. Everything else
on-lens was already registered here or cross-registered elsewhere; the
sweep's adjacent audit pair (Coverage Is Not Credit and its method twin
BeyondHit/DC-GRPO) was already judged with reasons by the 2026-12-31
overnight RL pass — routing reasons in the gaps. The new entry was
verified against its arXiv abstract feed on 2026-12-31. The dated opens —
channel-breadth as an explicit objective at 4B/LoRA/partial-credit, RL
training of pointer-following allusion-reading, breadth-retention
coupling, recovery-at-our-scale — returned nothing again (TAP's hidden
hazards are risk-priced, not read); dated nulls in the gaps. The note
holds at 66.

Ingestion pass 23 (2026-12-31, afternoon): null pass — no entries added;
the note holds at 66. Three search rounds over the arXiv listing API (the
web-search backend rate-limited again): a function-calling × RL listing
sweep (25 newest of 60), a date-sorted tool-use × GRPO sweep (20 newest of
126), and a targeted breadth/diversity round. Everything on-lens was
already registered here or cross-registered elsewhere (TRIAL, TIO,
AnyTool-Agent, Anchored Feedback, TAR, TAP, STIR, MORL, InScribe, SkipStop,
CIPR, Bench2Robust, AgentRobustBench, ResRL, Shield-in-the-Loop, AF-OPD,
When the Loop Closes, Coverage Is Not Credit, the checking-evidence bound,
Rootstock-1B, StrucTab-R1, SLCA-GRPO, IAPO, IFFC, MADS, OPHD, PaRe, DiPO,
Thinkingbox, the multilingual post-training pair, and the
augmentation-economics study among them); one off-lens find (VisTA) was
left unregistered with routing reasons in the gaps. The dated opens —
channel-breadth as an explicit objective at 4B/LoRA/partial-credit, RL
training of pointer-following allusion-reading, breadth-retention
coupling, recovery-at-our-scale — returned nothing again; dated nulls in
the gaps.

Ingestion pass 24 (2026-12-31, night): null pass — no entries added;
the note holds at 66. Three search rounds: one web-search round (three
queries — recent tool-calling RL, tool-agent GRPO training, and a
breadth/diversity query; the backend answered, no rate-limiting) plus
two arXiv listing-API rounds (a function-calling × RL listing sweep,
25 newest of 60, and a targeted tool-diversity round, 17 results).
Everything on-lens was already registered here or cross-registered
elsewhere (TIO, Anchored Feedback, CIPR, InScribe, SkipStop,
SLCA-GRPO, IAPO, IFFC, Bench2Robust, AgentRobustBench, ResRL,
Shield-in-the-Loop, the checking-evidence bound, ToolVerse, Coverage
Is Not Credit, DIVE, CCTU, SYNTHAGENT, ECHO, TRUST, SPaRK,
TRAJECT-Bench, CRITICTOOL, VisTA, and the pass_X@k estimator among
them); three genuinely unseen finds were left unregistered with
routing reasons in the gaps. The dated opens — channel-breadth as an
explicit objective at 4B/LoRA/partial-credit, RL training of
pointer-following allusion-reading, breadth-retention coupling,
recovery-at-our-scale — returned nothing again; dated nulls in the
gaps.

Ingestion pass 25 (2027-01-01, morning): +1 entry marked **(new)** — EGPO /
Entropy-Guided Policy Optimization (arXiv:2508.05118; a second EGPO acronym
beside AnyTool-Agent's Execution-Grounded Policy Optimization, so cite by
arXiv ID: CoT entropy integrated into the GRPO advantage with a clipping
constraint, single-criteria binary reward, trained on Llama-3.2-3B and
Qwen3-4B-Instruct-2507 — BFCL Multi-Turn Overall 56.25 at 4B vs 15.75 for
the untrained base). One compact registration added in the gaps — R2IF
(composite function-calling rewards with a CoT-effectiveness component).
Three search rounds: two web-search queries (recent tool-calling RL;
tool-agent GRPO training), a GRPO × function-calling arXiv API sweep that
surfaced both finds, and a newest-stratum arXiv search-UI round after the
API rate-limited. All new items were verified against their arXiv abstract
pages on 2027-01-01. The dated opens — channel-breadth as an explicit
objective at 4B/LoRA/partial-credit, RL training of pointer-following
allusion-reading, breadth-retention coupling, recovery-at-our-scale —
returned nothing again (EGPO trains reasoning-path diversity, not
channel-breadth); dated nulls and routing reasons in the gaps. The note
holds at 67.

Ingestion pass 26 (2027-01-01, afternoon): +1 entry marked **(new)** — Two
Parsers, One Tool Call (arXiv:2612.50997; the stack-level extension of the
registered tool-call-smuggling audit: 101 argument strings in 11 classes
served from a local mock model to 14 agent stacks, frameworks accepting
between 36 and 75 and disagreeing on the executed value for 24 — 6 flipping
a reference policy's decision — with hook positions reading before schema
coercion and a JS-decode/Python-execute split allowing 9 non-allow-listed
calls through 2^53 rounding). Three search rounds (recent function-calling
RL; tool-agent GRPO training; breadth/diversity and newest-stratum
function-calling sweeps); everything else on-lens was already registered
here or cross-registered elsewhere (TACA, EigenData, Dive, and
PhantomEnvironments are full or compact entries in sibling notes). One
off-lens find (Typed Plans, Lightweight Judges [2612.17231]) was left
unregistered with routing reasons in the gaps. The new entry was verified
against its arXiv abstract page on 2027-01-01. The dated opens —
channel-breadth as an explicit objective at 4B/LoRA/partial-credit, RL
training of pointer-following allusion-reading, breadth-retention
coupling, recovery-at-our-scale — returned nothing again; dated nulls in
the gaps. The note holds at 68.

Ingestion pass 27 (2027-01-01, night): +1 compact registration in the
gaps — What Expert Tasks Teach Inkling (arXiv:2612.49801; rubric-reward RL
on 3,874 expert-written professional tasks across healthcare, finance, law,
and tax, where the deciding detail lives in the task materials rather than
the request — the trained model "more often acts on the detail that should
decide a case instead of mentioning it and moving on," and "tools, time
limit, and criterion judge all differ from training"). The carrier gap's
first deployment-scale RL nearest, plus an interface-generalization
fragment; kept compact (vendor-self-reported, judge-graded rubrics, no
formats/parsers/schema content — the Dayjob benchmark half routes to the
benchmarks pass). Three search rounds (recent function-calling RL;
tool-agent GRPO training; the 2027-01-01 arXiv new-listing sweep that
surfaced the find). Everything else on-lens was already registered here or
cross-registered elsewhere (Self-Critic RL, the reliability/coverage
decomposition, BB-GRPO, TIO, MT-GRPO, the checking-evidence bound,
EigenData, and FD-ToolBench — re-listed and re-judged on the DuplexOne
ruling — among them). The new item was verified against its arXiv abstract
page on 2027-01-01. The dated opens — channel-breadth as an explicit
objective at 4B/LoRA/partial-credit, breadth-retention coupling,
recovery-at-our-scale — returned nothing again (dated nulls in the gaps);
allusion-reading training gains the Inkling study as a deployment-scale
nearest, still not pointer-following isolation. The note holds at 68.

Ingestion pass 28 (2027-01-02, morning): null pass — no entries added;
the note holds at 68. Four arXiv listing-API sweeps plus one web-search
round (the backend answered, no rate-limiting): a function-calling × RL
listing sweep (25 newest — everything on-lens already registered,
cross-registered, or routed: Rootstock-1B, StrucTab-R1, InScribe,
SkipStop, CIPR, MADS, SLCA-GRPO, IAPO, Thinkingbox, Bench2Robust,
AgentRobustBench, ResRL, DiPO among them, and the August stratum's
instruction-following decoupling study is the already-routed IFFC
[2608.22472]), a date-sorted tool × GRPO sweep (20 newest —
Shield-in-the-Loop, Coverage Is Not Credit, the checking-evidence
bound, Anchored Feedback, TIO, AF-OPD, and the cross-registered
small-models-as-operational-agents recipe among them), a targeted
tool-diversity/exploration-breadth round (SPaRK, SVRL, RC-GRPO, VisTA,
TRAJECT-Bench, Self-Guided Function Calling, and the pass_X@k estimator
— all previously judged), and an implicit-constraint × tool round
(MolDesignBench, already judged out in the pass-14 remainder; the rest
pre-2026 off-lens). One genuinely unseen find was left unregistered
with routing reasons in the gaps; the web-search round likewise
returned only registered items. The dated opens — channel-breadth as
an explicit objective at 4B/LoRA/partial-credit, RL training of
pointer-following allusion-reading, breadth-retention coupling,
recovery-at-our-scale — returned nothing again; dated nulls in the
gaps.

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

### Step-wise Policy for Rare-tool Knowledge (SPaRK): Offline RL that Drives Diverse Tool Use in LLMs (arXiv:2507.11371, 2025) (new)

- **Takeaway:** "a reinforcement learning framework that teaches large
  language models to explore diverse tool usage patterns beyond conventional
  high-temperature sampling." A "dual-objective reward system that
  simultaneously optimizes for answer quality and tool diversity" trains
  Llama-3.1 8B through offline PPO on synthetic MMLU-Pro trajectories, with
  "a rarity-first exploitation strategy where a GPT-4o judge scores candidate
  actions across eight distinct tools plus chain-of-thought reasoning, with
  the policy favoring less-frequently used but still viable tools." Result:
  "competitive performance across 14 MMLU-Pro categories while exhibiting
  significantly higher entropy in tool selection" than baseline and SFT.
- **Applies to us?** Partially — the first entry in this note that makes
  tool diversity an *explicit* reward objective, which reframes the breadth
  gap: published, but in a configuration far from ours (offline PPO,
  full-parameter 8B Llama, GPT-4o-judged action scoring, single-step
  QA-style tasks — not online GRPO, not 4B/LoRA, not multi-turn partial
  credit, not verifier-scored). Transferable fragments: the dual-objective
  shape (quality + diversity) is a constraint-legal reward add-on candidate
  for #E080's breadth re-dose, and rarity-first exploitation (favor
  rarely-used-but-viable tools) is a concrete knob our reward lacks.
  Verification caveat: the abstract carries no headline numbers, the
  diversity signal is model-judged rather than executable, and the full
  text is unread.

### Reasoning through Exploration: A Reinforcement Learning Framework for Robust Function Calling (EGPO, arXiv:2508.05118, 2025; rev. v4 2025-10) (new)

- **Takeaway:** SFT "fail[s] to instill robust reasoning, and traditional
  Reinforcement Learning (RL) struggles with inefficient exploration" in
  function calling. EGPO ("Entropy-Guided Policy Optimization" — a second
  EGPO acronym beside AnyTool-Agent's Execution-Grounded Policy Optimization
  [2612.12533]; cite by arXiv ID, the TRACE precedent) is "built upon Group
  Relative Policy Optimization (GRPO)": its core is "an entropy-enhanced
  advantage function that integrates the entropy of the model's
  Chain-of-Thought (CoT) into the policy gradient computation,"
  encouraging "the generation of diverse reasoning strategies," with the
  entropy bonus "carefully constrained by a clipping mechanism" to maintain
  optimization direction, complemented by "a strict, binary reward signal"
  (a single-criteria format+accuracy reward). Trained on Llama-3.2-3B and
  Qwen3-4B-Instruct-2507, "a 4B-parameter model trained with EGPO sets a new
  state-of-the-art among models of comparable size, surpassing a range of
  strong competitors, including GPT-4o and Gemini-2.5" on BFCL — Multi-Turn
  Overall 56.25 vs 15.75 for the untrained Qwen3-4B base (ToolACE-MT 8B:
  40.25; GPT-4o: 42.50), with the gains concentrated in the "critical
  Multi-Turn evaluation, which requires complex state tracking and error
  recovery."
- **Applies to us?** Directly on mechanism and scale, partially on setting.
  (a) The exploration lever is new to this note's breadth menu in both form
  and scale: CoT entropy enters the *advantage function* (not a reward
  bonus, not a token mask), at our exact base class (Qwen3-4B + GRPO),
  clipped to preserve the optimization direction — a config-level,
  constraint-legal candidate beside SGE's strategy-space sampling and the
  reward-side menu, aimed at the entropy-decay/breadth-collapse pair. It
  still trains reasoning-path diversity, not channel-breadth: the dated open
  at 4B/LoRA/partial-credit stands. (b) The Multi-Turn concentration is the
  interesting shape — the entropy bonus paid most where state tracking and
  error recovery were required, the regime our carrier failures occupy —
  though BFCL Multi-Turn is not a 25-turn partial-credit episode. (c) The
  single-criteria binary reward is the sparse pole our partial credit
  densifies; the uniform-spreading default and the collapse-signature guards
  govern any adoption. Caveats: LoRA-vs-full unstated; instruct base rather
  than our hybrid; BFCL-leaderboard class (the registered sensitivity
  warnings apply); vendor self-reported; the entropy term's interaction with
  group normalization is full-text material we have not read.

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

### ToolRM: Towards Agentic Tool-Use Reward Modeling (arXiv:2510.26167, 2025; rev. v2 2026-01) (new)

- **Takeaway:** Reward models "play a critical role in aligning large
  language models (LLMs) with human preferences," yet "in the domain of
  tool learning, the lack of RMs specifically designed for function-calling
  tasks has limited progress." ToolRM builds lightweight tool-use RMs via a
  pipeline that "constructs high-quality pairwise preference data using
  rule-based scoring and multidimensional sampling" (ToolPref-Pairwise-30K),
  plus "TRBench_{BFCL}, a benchmark built on the agent evaluation suite
  BFCL to evaluate RMs on tool calling tasks." Qwen3-4B/8B-series RMs reach
  "up to 17.94% higher accuracy" in pairwise reward judgments,
  "substantially outperforming frontier LLMs and RMs"; generative ToolRM
  generalizes to Best-of-N sampling and self-correction, "enabling
  inference-time scaling while reducing output token usage by over 66%" on
  ACEBench, with "support for downstream RL training."
- **Applies to us?** Partially — the pole this note's reward-granularity
  cluster was missing: ToolRL, the SLM-GRPO decomposition, CM2, and ToolRLA
  score trajectories with rules or programmatic checks, while ToolRM trains
  the judge itself, at our scale class (Qwen3-4B/8B). As a training reward
  it is banned under FULLY-RL (a preference-tuned RM is preference
  tuning), and our executable assertions already cover the outcome channel
  a learned judge would approximate. Two uses survive the constraint:
  inference-time Best-of-N selection and self-correction critique
  (test-time only, policy untouched — the same ruling class as
  ParamBench's probe-guided reranking), and TRBench_BFCL as a ready-made
  audit instrument for any future judge-based soft-assertion or restraint
  component (the VerifierBench lesson: judge self-testing hides faults).
  Caveats: downstream-RL details and venue are unstated in the abstract;
  the preference pairs are rule-scored — the RM's supervision is a scoring
  pipeline rather than human preference, a distillation-adjacent
  construction needing the usual scrutiny.

### LoopTool: Closing the Data-Training Loop for Robust LLM Tool Calls (arXiv:2511.09148, 2025) (new)

- **Takeaway:** Tool learning is "hampered by the static synthetic data pipelines where
  data generation and model training are executed as two separate, non-interactive
  processes," which "fails to adaptively focus on a model's specific weaknesses and
  allows noisy labels to persist, degrading training efficiency." LoopTool closes the
  loop through three modules: Greedy Capability Probing ("diagnoses the model's mastered
  and failed capabilities"), Judgement-Guided Label Verification (an open-source judge
  "find[s] and correct annotation errors, progressively purifying the dataset"), and
  Error-Driven Data Expansion ("generates new, challenging samples based on identified
  failures"). An 8B model trained with LoopTool "significantly surpasses its 32B data
  generator" and takes SOTA on BFCL-v3 and ACEBench at its scale.
- **Applies to us?** Partially — the pipeline trains via SFT on the evolved data (no
  recipe transfer under FULLY-RL), but the loop architecture is the published form of
  what our staged re-banding does manually between stages: probe what the current model
  fails (our solver-band / residue analysis), purify labels (JGLV ≈ our structure-
  validate gate plus the assertion audit), expand data toward errors (EDDE ≈ stepping-
  stone authoring). The 8B-beats-32B-generator result repeats the effectiveness/
  efficiency paper's multi-turn-quality lesson from the data side: loop discipline, not
  generator scale, decides. Caveat: the pass-3 pointer claimed LoopTool is the curated
  multi-turn source behind that paper's training set; that linkage is not verifiable
  from the abstract page — treat as unconfirmed.

### One Tool Is Enough: Reinforcement Learning for Repository-Level LLM Agents (RepoNavigator) (arXiv:2512.20957, 2025; rev. through v6, 2026) (new)

- **Takeaway:** Existing repo-localization agents "rely on multiple auxiliary tools,
  which often overlook code execution logic and complicate model control." RepoNavigator
  uses "a single execution-aware tool: jumping to the definition of an invoked symbol,"
  trained "end-to-end via Reinforcement Learning (RL) directly from a base pretrained
  model, without relying on closed-source distillation" (GRPO on Qwen2.5-Instruct
  7B/14B/32B, tool-call JSON grammar enforced by constrained decoding). The 7B model
  "outperform[s] 14B baselines," the 14B "surpass[es] 32B competitors," and the 32B
  "exceed[s] closed-source models such as GPT-5 on most metrics."
- **Applies to us?** Partially, on four axes. (a) Tool-surface design: replacing a
  heterogeneous tool set with one deterministic, execution-semantic primitive is
  action-space factoring taken to its limit — the v6 full text formalizes jump as a
  many-to-one action abstraction that preserves reachability while cutting the
  effective branching factor, which is what makes teacher-free RL tractable. (b) A
  pure-RL existence proof at our scale class: GRPO from the open post-trained model,
  no distillation warmup, in a long-horizon reason-act-observe loop. (c) Reward shape:
  R = λ·DICE(outcome) + (1−λ)·tool-call success with λ=0.5, reported insensitive to λ
  because tool success and outcome correlate r=0.8886 — a published hybrid
  outcome+tool-success reward in our partial credit's family. (d) A breadth
  counterpoint: "in repository-level reasoning, depth of execution-aware exploration is
  more critical than breadth of tool diversity" — the first published domain where
  losing breadth is the right trade, sharpening the validity question for our own
  3.19 → 1.56 channel collapse. Their constrained decoder never had to protect
  abstention (a final answer is always required), so it neither tests nor contradicts
  the abstention-deletion finding.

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

### Robust Tool Use via Fission-GRPO: Learning to Recover from Execution Errors (arXiv:2601.15625, 2026; rev. v2 2026-04; ACL 2026) (new)

- **Takeaway:** In multi-turn execution, "after a tool-call error, smaller
  models often fall into repetitive invalid re-invocations instead of
  interpreting the feedback and recovering," and current training never
  targets this: standard RL "collapses rich failure experience into sparse
  negative rewards," while pre-collected error-correction datasets "become
  mismatched to the policy's evolving failure modes." Fission-GRPO converts
  execution errors "into on-policy corrective supervision within the RL
  training loop": each failed trajectory is fissioned "into a new training
  instance by augmenting it with diagnostic feedback from a fine-tuned Error
  Simulator," then multiple recovery rollouts are "resampl[ed] ... on-policy,"
  so the model learns "from the precise errors it makes during exploration."
  On BFCL v4 Multi-Turn it improves Qwen3-8B error recovery by 5.7% absolute
  and overall accuracy by 4.0% (42.75% → 46.75%), generalizing to TAU-Bench
  and TAU2-Bench "with gains up to +17.4%."
- **Applies to us?** Directly on the failure mode, partially on mechanism.
  Repetitive invalid re-invocation after an unsuccessful call is our
  empty-success misread and repeat-after-failure flailing published as a
  named, trainable class — the fourth recovery-training member (TRIAL's
  injected interruptions, Bench2Robust's controlled failures, FC-SWE's
  attempt chains), with named multi-turn tool-calling numbers (BFCL v4
  Multi-Turn, TAU-Bench, TAU2-Bench) where FC-SWE's are SWE-domain. Two
  fragments transfer: (a) fissioning all-fail trajectories into standalone
  recovery instances manufactures a second chance at a mixed group from
  zero-reward failures — a group-composition repair complementary to
  FC-SWE's active sets, priced only for errors the current policy actually
  makes; (b) error diagnostics entering the recovery instance are
  context-conditioning in the same ruling class as the granted hint arm
  *if* they steer rather than supervise — the abstract's "corrective
  supervision" leaves that open — and the Error Simulator is a fine-tuned
  model either way, so its training data needs the constraint scrutiny
  ICRL's demonstrations already carry. Caveats: Qwen3-8B, not 4B/LoRA;
  execution-error recovery under binary execution checking, not
  per-assertion partial credit; full text unread — where the simulator's
  feedback enters the instance and the fission→resample rollout economics
  are abstract-level only.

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

### Implicit Intelligence — Evaluating Agents on What Users Don't Say (arXiv:2602.20424, 2026) (new)

- **Takeaway:** "Real-world requests to AI agents are fundamentally underspecified";
  existing benchmarks test explicit instruction-following but not "implicit requirements
  spanning accessibility needs, privacy boundaries, catastrophic risks, and contextual
  constraints." Implicit Intelligence tests "whether AI agents can move beyond
  prompt-following to become genuine goal-fulfillers," with Agent-as-a-World (AaW), "a
  harness where interactive worlds are defined in human-readable YAML files and
  simulated by language models." Scenarios feature "apparent simplicity in user
  requests, hidden complexity in correct solutions, and discoverability of constraints
  through environmental exploration"; across 16 models and 205 scenarios, "even the
  best-performing model achieves only 48.3% scenario pass rate."
- **Applies to us?** Directly — the first published benchmark for our carrier shape:
  requests that look simple while the deciding constraint lives elsewhere in the
  environment and must be found by exploration. The 48.3% frontier ceiling calibrates
  how hard the shape is; AaW's YAML-defined worlds with discoverable constraints are a
  cheap authoring pattern for synthetic carrier tasks in our generator. Caveats:
  eval-only (no training), two-author paper, LLM-simulated worlds inherit judge noise,
  and the implicit axes span safety/privacy as well as information pointers — the
  training question (can RL teach environment-side allusion-reading?) stays open.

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

### Expanding LLM Agent Boundaries with Strategy-Guided Exploration (SGE) (arXiv:2603.02045, 2026) (new)

- **Takeaway:** "Exploration remains a central challenge in RL for LLM agents" in
  "language-action spaces with complex observations and sparse outcome rewards." SGE
  "shift[s] exploration from low-level actions to higher-level language strategies":
  it "first generates a concise natural-language strategy that describes what to do to
  make progress toward the goal, and then generates environment actions conditioned on
  that strategy," so exploration diversity "targets different environment outcomes"
  rather than surface tokens. Mixed-temperature sampling explores strategies in
  parallel; a strategy-reflection process grounds strategy generation on the outcomes
  of previous strategies. "Across UI interaction, tool-calling, coding, and embodied
  agent environments, SGE consistently outperforms exploration-focused RL baselines,
  improving both learning efficiency and final performance," and "enables the agent to
  learn to solve tasks too difficult for the base model."
- **Applies to us?** Directly — the breadth gap's first off-the-shelf mechanism with
  tool-calling in its eval suite, and a *policy-structure* lever, orthogonal to the
  reward-side menu (DIVER/DPEPO/PSE, [reward-design.md](reward-design.md)) and to
  entropy-side token weighting: strategy-then-action generation aims diversity at
  distinct environment outcomes — the distinct-reads behavior our R3 gate measures.
  Mixed-temperature strategy sampling is a rollout-side, constraint-legal candidate for
  #E080's breadth re-dose and stage-8 design. Caveats: the abstract states neither
  model scale nor RL algorithm, and the full text is unread — the "tasks too difficult
  for the base model" claim (a q≈0 conversion datapoint) and the interplay with GRPO
  group normalization and partial-credit rewards are unverified.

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

### AgentRobustBench: A Sim-to-Real Benchmark and Domain-Randomized RL Recipe for Tool-Use Agents (arXiv:2605.11928, 2026; NeurIPS 2026 Evaluations and Datasets Track; rev. v3 2026-11) (new)

- **Takeaway:** Tool-use agents are "evaluated on benchmarks that assume
  clean inputs, unambiguous tool registries, and reliable APIs," but real
  deployments violate all three: "user typos propagate into hallucinated
  tool names, a misconfigured request timeout can stall an agent
  indefinitely, and duplicate tool names across servers can freeze an SDK."
  The paper frames this as "a sim-to-real gap in the tool-use partially
  observable Markov decision process (POMDP)," where deployment noise enters
  "through the observation, action space, reward-relevant metadata, or
  transition dynamics," and builds a benchmark of "22 perturbation types"
  over those four components, "each grounded in a verified GitHub issue or
  documented tool-calling failure." Across 21 models (1.5B-32B) "the
  robustness profile is sharply uneven: observation perturbations reduce
  accuracy by less than 5%, while reward-relevant and transition
  perturbations reduce accuracy by roughly 40% and 30%; scale alone does
  not close these gaps." ToolRL-DR, a "domain-randomization reinforcement
  learning (RL) recipe," trains on "perturbation-augmented trajectories
  spanning the three statically encodable POMDP components": on a 3B
  backbone it "retains roughly three-quarters of clean accuracy" and
  "closes approximately 27% of the Transition gap despite never seeing
  transition perturbations in training, suggesting that RL on adversarial
  static tool-use inputs induces a more persistent retry policy that
  transfers to unseen runtime failures."
- **Applies to us?** Directly — the recovery cluster's sim-to-real member,
  with three transfers. (a) The failure feed is new: Bench2Robust authors
  failure scenarios and TRIAL injects controlled interruptions, while
  AgentRobustBench grounds each perturbation in *documented* real failures —
  a generator-side discipline our mock world can copy (name our own trace
  failure classes, instantiate them as typed perturbations with known
  ground truth). (b) The robustness asymmetry is a failure-attribution
  datapoint in the Right Format, Wrong Value family: observation noise is
  nearly free (<5%) while reward-relevant-metadata and transition
  perturbations cost ~40%/30% and scale does not close it — the expensive
  classes are the ones that change what the reward scores rather than what
  the prompt shows, which is where our empty-success misread lives.
  (c) The retry-transfer finding is the recovery cluster's first
  small-scale RL datapoint with a generalization claim: training on
  statically encodable perturbations buys robustness to *unseen* runtime
  failures at ~75% clean-accuracy retention — the clean-path retention gate
  TRIAL-style designs pre-register, now with a published small-scale
  instance. Where OpenAgent (arXiv:2607.01084, compact in
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md))
  repairs the same shape via perturbation-augmented SFT (constraint-banned),
  ToolRL-DR is the RL-side repair — environment-side and constraint-legal
  in shape. Caveats: binary function-calling scoring, not partial credit;
  function-calling-style tasks, not 25-turn episodes; 3B full-parameter,
  LoRA unstated; benchmark renamed in camera-ready; full text unread.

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

### Test-Time Deep Thinking to Explore Implicit Rules (TTExplore / Exp-Thinker) (arXiv:2605.24828, 2026) (new)

- **Takeaway:** Agents "often fail in environments governed by implicit
  rules -- hidden constraints that cannot be observed directly and must be
  inferred through interaction," falling "into repetitive trial-and-error
  loops, ultimately leading to task failure." TTExplore adds "a thinker
  component [that] analyzes interaction history to infer these implicit
  rules and guide an actor," trained by "a novel and stable reinforcement
  learning pipeline" that uses "accurate task-level scores as indirect
  rewards to bypass the difficulty of evaluating intermediate reasoning"
  and retains "only a single thinking node per trajectory to alleviate
  reward sparsity." The trained 7B Exp-Thinker "improves baseline agent
  performance by an average of 14-19 points" across five text-based
  embodied tasks.
- **Applies to us?** Partially — the carrier gap's first *training-side*
  result: RL can train environment-side implicit-constraint handling when
  the reward bypasses intermediate-reasoning evaluation (task-level scores
  only, one thinking node per trajectory — the same sparsity logic as our
  executable outcome reward). But the mechanism is rule *inference from
  interaction feedback*, not pointer-following: nothing here reads a
  message the request only alludes to, so the allusion-reading shape our
  never-pass carriers need stays untrained in print. Domain caveats:
  embodied text tasks, a thinker-actor split (an extra model at
  inference), 7B full-parameter.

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

### Diversity Over Frequency: Rethinking Tool Use in Visual Chain-of-Thought Agents (arXiv:2606.00096, 2026; ICML 2026) (new)

- **Takeaway:** Identifies "a tool-use collapse phenomenon: models
  progressively stop using tools while still achieving higher task
  accuracy," plus "a clear asymmetry: (i) completely eliminating tool use
  degrades performance, whereas (ii) incentivizing tool use yields only
  marginal gains despite substantially increasing usage." The mechanism:
  "vanilla training and tool-use encouragement both reduce rollout
  diversity." Adding "an entropy regularization term to encourage diverse
  rollout exploration" achieves the best performance "despite gradually
  declining tool usage" — a training-time view of tools as scaffolding,
  where broader exploration over generation and tool invocation is the
  operative variable.
- **Applies to us?** Directly, mechanistically — the published twin of our
  3.19 → 1.56 channel collapse (tool use collapsing during training while
  headline accuracy rises), and the sharpest design warning yet for #E080:
  incentivizing *usage frequency* bought almost nothing, while restoring
  *rollout diversity* (entropy regularization) carried the gains — so a
  breadth re-dose must key on distinct reads (diversity), not call counts
  (frequency), exactly the R3-vs-traffic distinction our gate encodes.
  Entropy regularization is config-level and constraint-legal. Domain
  caveat: visual CoT agents (3D spatial reasoning, medical VQA), not
  finance tool-calling.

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

### Learning When Not to Act: Mitigating Tool Abuse in Agentic Reinforcement Learning (EAPO) (arXiv:2606.02132, 2026; rev. v3 2026-12-23) (new)

- **Takeaway:** Agentic RL "can induce tool abuse, where models overuse
  external tools even for queries solvable by internal reasoning," and
  existing fixes — "uniform tool-use penalties or hard limits" — "reduce tool
  frequency but may also suppress useful tool-assisted exploration." EAPO
  instead "introduces tool-free trajectories into each rollout group, applies
  difficulty-aware reward shaping to penalize redundant tool calls mainly on
  easier queries, and uses confidence-aware token reweighting." Across nine
  math/knowledge benchmarks at Qwen2.5-3B, Qwen2.5-7B, and Llama3.1-8B it
  "consistently improves the accuracy efficiency trade-off": vs GRPO, average
  performance +10.45%/+7.27%/+9.69% at −18.33%/−18.33%/−24.59% average tool
  calls.
- **Applies to us?** Partially, on shape rather than direction — our failure
  is the mirror image (breadth collapsed 3.19 → 1.56 channels, not tool
  abuse). Three fragments transfer. (a) The difficulty-conditioned penalty is
  the published form of the conditioning rule our designs were converging on:
  penalize redundant calls *only on easier queries* so "useful tool-assisted
  exploration" survives on hard ones — #E077's failing-only condition on the
  tool axis (ALP's per-prompt solve-rate gate, arXiv:2506.05256, is its
  cousin), and a direct warning that OTC-PO-style flat penalties are exactly
  the class that suppresses exploration. (b) Tool-free trajectories inside
  each rollout group manufacture within-group variance on the tool axis
  itself — a group-composition companion to RC-GRPO's conditioning
  (arXiv:2602.03025) and SAGE's self-hints (arXiv:2602.03143), giving GRPO a
  solve-internally vs solve-with-tools contrast on the same query. (c)
  Confidence-aware token reweighting is a policy-learning-side refinement.
  Caveats: math/knowledge reasoning, not multi-turn partial-credit agents;
  full text unread.

### Which Trajectories Should an Agent Learn From? Tool-Aware Online Data Curation for Agentic RL (TAO-RL) (arXiv:2606.03762, 2026; rev. v2 2026-12-20) (new)

- **Takeaway:** Agentic RL "equips large language models (LLMs) with
  tool-use capabilities," but integrating tools "often destabilizes training:
  the agent learns from rollout agentic trajectories, whose quality varies
  widely." TAO-RL filters at the data level: it "discards incorrect
  trajectories without any successful tool call, since such failures
  confound reasoning errors with failed tool execution," then "removes
  queries whose remaining trajectories are all correct or all incorrect,
  since they yield zero advantage and no learning signal." At the algorithm
  level it "amplifies the advantage of high-entropy tokens after successful
  tool calls, where the agent is uncertain how to use the returned results"
  — "Filtering thus decides which trajectories to learn from, and reshaping
  decides where to learn within them." Across "11 challenging benchmarks in
  math reasoning, web search, and code generation across 3 model scales,"
  TAO-RL demonstrates "the superiority ... over existing methods." Retitled
  across versions (v1's HTML page circulated as "Tool-Aware Optimization
  with Entropy Guidance for Efficient Agentic Reinforcement Learning").
- **Applies to us?** Directly, on both halves. (a) The zero-advantage query
  filter is our zero-GRPO-variance repair with a new, tool-aware filter
  metric: drop tool-dead failures (no successful call anywhere in the
  rollout) because they confound reasoning error with execution failure,
  keeping successes contrasted against failures that received valid tool
  feedback — a refinement of the filter-metric rule (filtering must be
  online, arXiv:2606.00135; the metric is safety-critical under shaped
  rewards, arXiv:2609.13866), priced as per-rollout bookkeeping rather than
  resampling. (b) Advantage amplification at post-successful-call
  high-entropy tokens is a where-to-learn rule keyed to observation-use
  uncertainty — the published location of our empty-success misread (the
  policy is most uncertain, and most graded, immediately after a tool
  returns), and a local counterweight to entropy decay at exactly the
  decision points our carrier tasks fail at. Constraint-legal (data curation
  plus advantage reshaping inside GRPO; no teacher, no SFT). Caveats:
  math/web-search/code domains, not finance multi-turn; correctness is
  binary in the filter, partial credit unstated; model scales and
  LoRA-vs-full unstated in the abstract; full text unread — how the entropy
  amplification interacts with group normalization is abstract-level only.

### Exploring Agentic Tool-Calling Decisions via Uncertainty-Aligned Reinforcement Learning (TRUST) (arXiv:2606.06976, 2026) (new)

- **Takeaway:** Agents make "suboptimal tool-use decisions, including
  unsupported tool invocation and hallucinated direct responses," errors
  that "accumulate ... throughout multi-step interactions"; prior fixes
  (inference-time correction, outcome/checklist rewards) "leav[e] the
  uncertainty characteristics of agent decisions underexplored." Key
  observation: "decision-oriented reinforcement learning tends to weaken
  the uncertainty separation between correct and incorrect actions,
  resulting in overconfident mistakes and weaker exploration signals."
  TRUST "incorporates uncertainty quantification into reward design as a
  repulsive force for maintaining uncertainty separation," with
  "lightweight key-turn annotations" for unified multi-turn post-training;
  it "consistently enhances both decision quality and agent performance
  while maintaining more reliable uncertainty estimates."
- **Applies to us?** Partially — a mechanism link this note was missing:
  reward design that ignores decision uncertainty actively degrades the
  separation that exploration signals ride on, connecting our entropy decay
  (0.46 → 0.31) and breadth collapse in one reward-side cause. Its failure
  pair (unsupported invocation / hallucinated direct response) is also the
  restraint axis restated as a decision-uncertainty problem.
  Uncertainty-as-repulsive-force is reward-side and constraint-legal;
  key-turn annotations are lightweight labels, the same class as our
  per-assertion tags. Verification caveat: the abstract carries no numbers
  and leaves scale/algorithm unstated — qualitative support only until the
  full text is read.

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

### Bench2Robust: Scenario-Controlled Recovery for Tool-Using Agents (arXiv:2608.11977, 2026) (new)

- **Takeaway:** Agents are "typically developed and post-trained in controlled
  environments with reliable tools, but deployment exposes them to tool failures, API
  and schema drift, and third-party services outside the developer's control"; v1 names
  the failure classes — tools "can fail transiently, persistently, or silently."
  Bench2Robust converts failure-free benchmarks into "controlled stochastic
  environments with scenario-controlled solvability," where episodes explicitly require
  "retrying the original path, switching to a fallback-equivalent tool, or recognizing
  that no viable path remains," separating recovery-policy quality "from randomness in
  whether failures persist or resolve." Across 7 models and 10 task/domain slices,
  "69 of 70 model-subset pairs degrade under tool failures, by up to 46.7 percentage
  points." Two interventions: Bayesian Tool Memory (structured runtime recovery
  context, +16.8pp on held-out Retail without retraining) and RL (+6.3pp without
  inference-time BTM); combined, "a 20.7-point improvement over the base model while
  preserving clean performance." Retitled across versions (v1: "Retry, Switch, or
  Abstain? Learning Strategy-Aware Tool-Use Policies via Controlled Error Injection").
- **Applies to us?** Directly, three ways. (a) "Fail silently" names our empty-success
  misread as a first-class failure class, and scenario-controlled solvability is the
  environment primitive to copy: mock tools that fail with *known recoverability* make
  recovery a measurable, verifiable skill rather than eval noise. (b) The switch arm —
  moving to a fallback-equivalent tool when the primary path fails — is
  channel-switching breadth in recovery clothing; controlled error injection trains it
  without any breadth reward. (c) The abstain arm (no viable path remains → stop) is
  the restraint axis inside recovery. Caveats: the RL arm is "curriculum-controlled"
  with details unread; gains quantified on held-out Retail tasks; two multi-turn
  benchmark families, no partial-credit rewards.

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

### FC-SWE: Failure-Conditioned RL for Long-Horizon Software Engineering Agents (arXiv:2610.07898, 2026) (new)

- **Takeaway:** GRPO-trained SWE agents "independently sample multiple
  trajectories per issue, test the resulting patches, and compare terminal
  rewards within a fixed group," but "this training setup does not reuse
  verifier feedback from failed patches as context for subsequent
  attempts." FC-SWE restores the repository after a failed patch and
  conditions a recovery trajectory on the failed patch plus verifier
  feedback, adapting GRPO to these attempt chains via two mechanisms:
  "Trajectory-local rewards preserve each attempt's verifier outcome,
  preventing recovery success from rewarding an earlier failed patch," and
  "Active-set advantage estimation forms a comparison group from all
  initial and recovery trajectories actually executed for the same issue."
  With Qwen3.5-4B + SWE-agent on all 500 SWE-bench Verified tasks
  (verifier-assisted protocol): "41.7% Resolved@1 and 52.8% Resolved@2,
  compared with 38.9% and 48.5% for GRPO," reaching "70.7% Resolved@11" at
  an eleven-attempt test budget.
- **Applies to us?** Directly on scale, partially on domain — our exact
  base class (Qwen3.5-4B, GRPO, multi-turn tool use). Three transfers:
  (a) verifier feedback as *conditioning context* for recovery is the
  training-side version of what our empty-success misread lacks — the
  failed observation is information, and conditioning on it is trainable;
  (b) active-set advantage estimation manufactures mixed groups from
  attempt chains instead of resampling — a zero-variance repair shape that
  keeps failed attempts inside the group; (c) trajectory-local rewards are
  the credit-discipline guard any chained rollout needs (recovery success
  must not pay for the failure that triggered it). Caveats: SWE domain,
  binary verifier rewards (no partial credit), a verifier-assisted
  protocol, and chains change rollout economics (at most two attempts per
  chain in training).

### ProgAgent: Learning Tool Orchestration through Programmatic Training (arXiv:2610.14774, 2026) (new)

- **Takeaway:** Direct Tool Calling (DTC) has tool responses "accumulate in
  the model context, which can lead to context rot and orchestration
  breakdown"; Programmatic Tool Calling (PTC) "invokes tools through
  executable code and stores intermediate results in runtime variables rather
  than appending them to the context." ProgAgent is a full PTC training stack
  — a pipeline synthesizing verifiable long-horizon tasks, a persistent-kernel
  PTC runtime, and a two-stage recipe (cold-start SFT on teacher trajectories,
  then RL with binary verifier rewards). "Using only 215 tasks instantiated at
  four environment scales," ProgAgent beats comparable-size baselines on four
  benchmarks; "on LOCA-bench, ProgAgent-14B achieves a 30.7% pass rate at a
  64k-token environment state, where these baselines score zero," and
  cross-harness experiments show "PTC-trained models outperform DTC-trained
  models under both evaluation interfaces."
- **Applies to us?** Partially — the recipe is off-limits under FULLY-RL (SFT
  cold start; Qwen3-8B/14B full-parameter thinking mode, binary verifier
  rewards) and the format is off-format for our benchmark (structured calls
  through a fixed parser — the Tool-R1/NLT ruling), but four fragments
  transfer. (a) Environment-state scaling as a controllable difficulty axis:
  instruction, task logic, and tool schemas stay fixed while the environment
  state roughly doubles per level (v0-v3), with tasks retained only when a
  frontier model's pass rate stays in (0, 0.8) at *every* scale — our banded
  filter applied per-scale, and the nearest published shape for the
  profiles-per-spec axis (215 templates → 860 instances), though not a
  controlled S-vs-new-specs ablation. (b) Context rot is a named,
  interface-controlled long-horizon failure mechanism — a frontier model's
  DTC pass@8 falls 0.95 → 0.42 as the environment state scales v0→v3 while
  its PTC pass@8 stays above 0.90 — and context filtering is *learnable*:
  tool-output tokens entering context fell during RL under PTC (26.2k →
  22.5k) while staying near 30k under DTC. A diagnosis for our late-episode
  breadth loss and carrier failures (decisive observations rotting under
  accumulated output) that we can measure but not adopt, since our interface
  is fixed. (c) Action-space uniformity: PTC training beat Hybrid (PTC+DTC)
  training, and trained baselines handed the PTC interface at eval score near
  zero — interface coverage must be trained, Action-Space Shaping's rule at
  the paradigm scale. (d) Explicit error semantics are load-bearing:
  disabling the conversion of server errors into tool exceptions lowered pass
  rates — published ablation support for ToolRLA's runtime-validation layer
  and the empty-success repair (make failure legible). Full text read
  2026-12-27; single-version v1; eval suites are MCP/long-horizon benchmarks,
  not partial-credit finance.

### One Task, Many Interfaces: Simple Cross-Interface Consistency Training Improves LLM Agent Robustness (CIPR) (arXiv:2610.20576, 2026) (new)

- **Takeaway:** "Post-training binds the competence of an LLM agent to the
  interface it was trained on," and semantics-preserving perturbations such as
  "renaming an action or changing the notation" leave the task unchanged yet
  degrade the agent. Interface randomization "only broadens this dependence
  from a single interface to the training interface distribution, so
  out-of-distribution perturbations still degrade the agent." CIPR is a
  self-supervised objective that "replaces action names with uninformative
  identifiers and presents each training sample under two interfaces in which
  equivalent actions are identified by construction," penalizing the KL
  divergence between the induced action distributions. Evaluated "in both
  supervised and reinforcement-learning post-training"; "on agentic function
  calling, held-out interface perturbations reduce the accuracy of a
  post-trained agent by nearly 25%, and CIPR recovers 10.5% while leaving
  accuracy on the unchanged interface intact."
- **Applies to us?** Directly — the repair side this note's interface cluster
  lacked: Action-Space Shaping measured schema-variant sensitivity and set the
  coverage rule ("training repairs a schema variant only when that variant
  appears in the training data"); CIPR supplies the generalization mechanism —
  consistency across two constructed interfaces beats coverage-by-randomization
  on OOD perturbations, inside RL post-training, with no teacher signal
  (constraint-legal in shape). Two local hooks: the pending schema
  naming/factoring ablation gains a treatment arm (randomized coverage vs
  CIPR-style consistency), and the content-surface binding cluster
  (cross-registered in
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md))
  gains a candidate training-side complement. Caveats: the abstract leaves
  model scale and RL algorithm unstated; the headline numbers come from one
  agentic-function-calling domain; full text unread.

### StateAlign: Internalizing State-Aware Decision-Making for Reliable Multi-Turn Tool Agents via Reinforcement Learning (arXiv:2611.16304, 2026; rev. v2 2026-12-21) (new)

- **Takeaway:** RL improves tool use, but "better task performance can
  coincide with increased tool hallucination," and agents "sometimes execute
  when they should ask for information, retrieve it, or decline an
  infeasible request, even when reasoning identifies missing information."
  StateAlign combines task-state construction with state-contrastive RL:
  data "cover five task conditions and pair states with different action
  requirements," outcome rewards guide task completion, and "token-level
  contrasts compare the same generated reasoning and actions under paired
  states to train outputs that fit the current state." Across five base
  models from three families it improves BFCL v4 multi-turn, ToolSandbox,
  and When2Call; "on Qwen3-8B, StateAlign improves BFCL v4 multi-turn
  accuracy from 45.5% to 55.2%" and cuts no-tool hallucination on
  SimpleToolHalluBench "from 62.2% under outcome-only training to 56.1%,"
  with behavioral analyses showing "stronger recovery after tool errors."
- **Applies to us?** Directly — the state-conditioning mechanism this note's
  restraint cluster lacked. (a) The execute/ask/retrieve/decline split is
  restraint-vs-completion restated as a state-conditioning problem, and the
  named failure — acting even when reasoning identifies missing information
  — is our empty-success misread's decision-side sibling: the policy acts on
  a state that does not support the action. (b) The retrieve/ask arms are
  the decision layer above carrier-task allusion-reading: StateAlign trains
  *when* information must be fetched before acting, not pointer-following
  reading itself. (c) Paired states that flip the correct action under the
  same visible request are a cheap generator-side twin pattern our synthetic
  tasks lack — the paired-authorization-twin design (Shortcuts and
  Boundaries, [reward-design.md](reward-design.md)) moved from environment
  into task data. (d) The token-level contrasts run over the policy's own
  generations with targets derived from verifiable state-action requirements
  — constraint-legal in shape (no teacher), but the loss form is unread and
  needs the contrastive-objective ruling before adoption. Caveats: 8B is the
  named scale (three Qwen3 sizes in the hallucination ablation, 4B
  unstated); accuracy rewards, not partial credit; LoRA unstated.

### From Reward Engineering to Data-Centric Reinforcement Learning for Effective Agentic Visual Tool Use (AOVO) (arXiv:2611.28558, 2026) (new)

- **Takeaway:** Tool-use RL methods "often rely on call-contingent rewards to
  encourage beneficial tool use, but such reward engineering can distort the
  task objective and lead to degenerate calling behaviors." Effective
  tool-use learning instead requires "identifying not merely which questions
  are difficult, but which failures are attributable to missing visual
  evidence." AOVO goes data-centric: perception attribution "counterfactually
  probes the model's reasoning states to identify observation-sensitive
  questions, distinguishing them from reasoning-dominated ones," and
  policy-adaptive data sampling "periodically estimates category-level
  observation effects from recent policy rollouts and dynamically reallocates
  the training distribution toward questions where visual observations
  provide informative learning signals, while optimizing solely for
  final-answer correctness" — no tool-specific rewards; "consistent
  improvements" across visual-perception and multimodal-reasoning benchmarks.
- **Applies to us?** Partially — visual-tool domain (MLLM), but the design
  split transfers. (a) It publishes the critique this note's
  exploration-prior bullet was assembling: every call-contingent component
  (ICRL's absent-usage penalty, OTC-PO's call-count penalty, any #E080
  frequency incentive) is in the objective-distorting class, and AOVO's
  alternative keeps the reward outcome-only while moving tool-use targeting
  into *data selection* — the frequency-vs-diversity warning (DoF) now has a
  reward-design-free answer. (b) The attribution probe — separating
  observation-sensitive failures (correctable through tool observations) from
  reasoning-dominated ones — is the published instrument shape for the #E079
  information-bound vs optimization-bound split, applied at data-selection
  time: a candidate generator-side gate for stage-8 banding (which failures
  would environment reads fix) alongside pass-rate banding. (c) PADS is
  re-banding keyed to observation effect rather than pass rate — the same
  loop shape as our staged re-banding with a different signal. Caveats:
  abstract carries no numbers; the counterfactual probing mechanism and its
  cost are unread; scale/LoRA unstated; single-stage, no multi-turn partial
  credit.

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

### SecondChance: Benchmarking Reliable Error Recovery in AI Agents (arXiv:2611.31586, 2026) (new)

- **Takeaway:** "Existing recovery benchmarks mostly inject faults, involve no
  user and score whether the task is eventually completed, so they cannot show
  whether an agent undid its own silent error, told the user, or faced an
  error that could not be fixed." SecondChance builds "an error checkpoint
  dataset and evaluation harness" whose errors are natural — they "come from
  agents' own task attempts in τ^2-bench, BFCL and AppWorld" — and resumes
  different agents "from the same checkpoints under one of four conditions: no
  assistance, an error notice, the error location, or repair guidance,"
  measuring "error correction, task success, policy compliance, preservation
  of environment state, repair durability and cost" (12 models, 5,760
  continuations). Recovery is rare: "the best model completes only 16% of
  recoveries unaided and 27% with repair guidance," and "correcting is not
  recovering" — with repair guidance, Llama-3.3-70B "corrects 26% of τ^2
  errors but completes none," and "40 of 84 successful AppWorld continuations
  leave the error in place."
- **Applies to us?** Directly, as the recovery cluster's eval-side complement.
  (a) Natural-error checkpoints from the agents' own failed attempts are a
  third error feed beside Bench2Robust's controlled injection and
  Fission-GRPO's on-policy execution errors — and checkpoint-resume is exactly
  what our deterministic mock world runs for free, so a local
  SecondChance-style probe (resume from each failed turn, score correction,
  completion, state preservation, and durability separately) prices recovery
  behavior on existing traces without new training. (b) The
  correcting-vs-recovering split is the sharpest published framing of the
  empty-success misread: a continuation can complete the task while leaving
  the error in place, so completion-only scoring mislabels unrecovered errors
  as successes — external validation for scoring per-assertion state changes
  over terminal pass. (c) The four assistance conditions (none / notice /
  location / guidance) pre-package the dosage axis any recovery-dose or
  hint-dose design must sweep. Caveats: eval-only, no training; 12 largely
  frontier models, not a 4B RL policy; no partial-credit rewards; the
  τ²/BFCL/AppWorld error mix may not transfer to finance mock-world failures.

### Lightweight Tool Probing: Showing LLM Agents What Their Tools Return (arXiv:2611.36974, 2026) (new)

- **Takeaway:** "Tool documentation tells an agent how to call a tool, but
  only calling it shows what it returns," and multi-turn function calling
  runs on exactly that missing knowledge: "arguments must match the formats
  a tool expects, and identifiers returned by one call must feed the next."
  LTP probes a toolset once before any task in an isolated sandbox, keeps
  "the raw responses it observed in a frozen evidence bank," and during a
  task "retrieves at most three short response excerpts per step, while
  identifiers still come from the live environment" — "no gold solutions,
  no task feedback, and no parameter updates," with execution diagnostics
  that "score how much of a task's requirements an execution covers." On
  BFCL it "lifts DeepSeek-V4-Flash from 41.75% to 49.75% at 1.09 times the
  tokens of plain tool calling," outperforming baselines that "need at
  least twice the tokens"; the gain travels to GLM-5.3 and Qwen3.5-397B and
  to ACEBench, AppWorld, and WorkBench. "The tasks LTP rescues gain
  argument-constraint coverage," and "even its trajectories are better
  training data," beating plain trajectories "for all four student models,
  by up to 10.75 points."
- **Applies to us?** Directly — the zero-training repair pile's missing
  member. Schema re-rendering (TSCG) fixes how calls are described, history
  normalization (arXiv:2612.28359) fixes what prior calls look like, and LTP
  fixes what tool responses look like — the observation-side channel to the
  value-fidelity residuals Right Format, Wrong Value proved format-side
  levers cannot reach: frozen response excerpts show the shapes values take
  (date encodings, ID formats, pagination), calibrating argument
  construction through argument-constraint coverage. Our deterministic mock
  world makes the probe free and exact — probe each task's toolset once,
  freeze raw responses, retrieve excerpts at decision points —
  inference-time and constraint-legal. Two design cautions: the
  interface-coverage rule (Action-Space Shaping) says the evidence bank must
  appear in training rollouts too, or eval-only adoption shifts the trained
  interface; and the better-training-data finding is measured on SFT
  students, so for us it prices evidence-augmented rollout quality (a
  synthetic-data axis), not a recipe transfer. Caveats: single-version v1;
  the excerpt-retrieval mechanism is unread; headline gains are on models
  far above our scale class, with AppWorld the nearest agentic transfer.

### Learning to Execute Real-World Tasks Safely through Tail-Aware Post-training (TAP) (arXiv:2611.39004, 2026) (new)

- **Takeaway:** Agents "execute code and operate on file systems, where a
  single harmful tool call takes effect immediately and often cannot be
  undone," and "much of this harm arises not from malicious requests but
  while the agent carries out benign ones" — safety failures are tail
  events, and "the mean reward that post-training methods such as GRPO
  maximize averages these failures away and favors the shortcut." TAP
  instead maximizes "the certainty equivalent of the user's satisfaction
  under an exponential utility," standardizing rewards within each group
  and applying "an entropic-risk weighting that concentrates the update on
  the worst rollouts," as "a drop-in replacement for GRPO." On SafeTask —
  "benign tool-use tasks with hidden hazards" — and CAPE-Bench, "GRPO
  leaves every agent less safe than before training, while TAP lowers
  harm below both the untrained model and GRPO in every case" while
  "largely preserv[ing] task completion and general capability."
- **Applies to us?** Partially — the restraint axis's first tail-event
  objective, and a cautionary one. (a) The training-side datapoint is
  direct: standard GRPO post-training made every evaluated agent *less
  safe* than its untrained base on benign tool-use tasks — mean-reward
  aggregation itself erodes restraint, the safety-axis twin of
  ToolMaster's accuracy-reward trial suppression and ANPO's
  trajectory-penalty call suppression (reward-made, not model-made). Our
  agents make irreversible state-changing calls, so whether rare
  violation-type assertion failures are averaged away inside our
  partial-credit groups is a named, checkable risk. (b) The repair is
  constraint-legal in shape and orthogonal to the penalty menu:
  entropic-risk weighting changes *which rollouts dominate the update*
  (worst-first, within the existing group) without teacher signal or new
  reward components — a new member beside EAPO's difficulty-conditioned
  penalties and ANPO's stage separation, in the same ruling family as
  variance-aware rollout down-sampling (which "can even hurt" in
  single-turn tool calling). (c) SafeTask's
  benign-tasks-with-hidden-hazards design is the eval-side safety twin of
  our carrier shape — a request that looks benign while the environment
  hides the deciding constraint — but the mechanism is risk pricing, not
  pointer-following reads, so allusion-reading stays untrained in print.
  Caveats: the "three open models" are unnamed in the abstract, LoRA
  unstated, the utility's reward channel is benchmark-scored harm rather
  than executable assertions, no partial-credit multi-turn setting; full
  text unread.

### TAR: Tool-Attributed Regularization for Search-Efficient Multimodal Agents (arXiv:2611.40947, 2026) (new)

- **Takeaway:** "Penalizing search costs during training reduces call
  frequency, but treats equally costly correct trajectories alike,
  discouraging useful retrieval alongside redundant calls." TAR assigns
  search penalties "according to how strongly the interaction trace supports
  the final response": holding the multimodal input fixed, it "uses the
  agent itself to compare the likelihood of a completed response with and
  without its intermediate trace, yielding a bounded Tool Credit Score," and
  during RL it "penalizes only correct searches with weak trace support,"
  adding "no extra cost at inference time." On Qwen3.5-9B and
  Qwen3.5-35B-A3B across SimpleVQA, DynVQA, and MMSearch it "lowers search
  rate by nearly 20% (from over 95% to 76%-79%) relative to Vanilla GRPO
  while keeping average accuracy within 0.5%," and outperforms
  cost-penalized baselines by "1.94%-13.60%" in average accuracy.
- **Applies to us?** Partially — on the conditioning signal, not the
  direction. Our failure is the mirror of over-search (breadth collapsed
  3.19 → 1.56 channels), so the efficiency penalty itself stays a mechanism
  to avoid; but the Tool Credit Score is the cheap self-supervised form of
  AOVO's counterfactual observation-attribution probe — whether an
  observation actually moved the answer distribution, computed from the
  policy's own likelihoods with vs without its trace (no teacher, no extra
  model, training-time only — constraint-legal). Two uses survive: (a) a
  diagnosis instrument on our existing traces — score each call's trace
  support to split observation-sensitive failures from reasoning-dominated
  ones, the #E079 optimization-bound vs information-bound split at
  data-selection or analysis time; (b) a conditioning rule for any #E077
  penalty or #E080 breadth component — key cost terms to counterfactual
  trace support rather than call counts, the R3-vs-traffic distinction
  again. Caveats: a single search tool in multimodal QA, not multi-tool
  finance; efficiency-oriented; 9B/35B-A3B, LoRA unstated; full text
  unread.

### Nothing Is Harder Than Nothing, Until You Write It Down: Absence Conventions in Stateful Tool Use (LeaveItOutBench) (arXiv:2611.41768, 2026; FAST workshop, NeurIPS 2026) (new)

- **Takeaway:** "When a tool updates a record, leaving a field out can keep it
  unchanged or reset it to a default." LeaveItOutBench scores "the full state
  after the call," distinguishing "stored values from inherited defaults";
  each task pair "changes one update rule for the same request, schema and
  target state," so "when the tool description leaves the rule unstated, both
  tasks use the same prompt." Across "five pre-registered models and 120
  held-out task families, exact accuracy was 76.2% under conventional rules
  and 49.5% under reversed rules, a gap of 26.7 points" — and on the 32
  omission families, "76.9% when omission kept the field unchanged and 3.8%
  when it reset the field to a default." "Defining the operations and adding a
  rule table raised accuracy under reversed rules by 39.8 percentage points
  without worked examples."
- **Applies to us?** Directly — the schema-conditioning sibling of IFEval-FC:
  format rules inside parameter descriptions are violated; absence semantics
  are *convention-guessed* when unstated, and the guess follows the default
  convention rather than the task. Two actions: audit our synthetic task
  schemas for implicit omission/empty/null semantics (stateful update tools
  carry exactly this ambiguity, and a convention-guess that happens to match
  the training data would read as competence while being luck), and adopt rule
  tables in generator-side tool descriptions — the zero-training repair,
  echoing TSCG (the Qwen3-14B follow-up finds interfaces with explicit
  operations beat full documentation +5.8/+6.7, under a pre-registered
  eight-point bar). Caveats: single-turn JSON-call-as-text, two-author
  workshop paper, models write one call rather than run 25-turn episodes.

### Learning an Independent Repair Agent from Counterfactual Rollouts (CORA) (arXiv:2612.07560, 2026) (new)

- **Takeaway:** Long-horizon agents are "prone to cascading errors, where a
  single flawed decision can derail an entire trajectory"; existing methods
  "retrain the executor," "coupling task solving with error correction," or
  add critics and verifiers that "leave the actual repair to the same
  executor." CORA instead treats error correction "as an independent
  capability, handled by a dedicated maintenance agent": working "alongside
  an executor held fixed during online repair," it "locates critical states,
  directly generates replacement actions, and anticipates how its proposed
  repairs will alter downstream environmental outcomes before committing to
  them." "Supervised by paired terminal outcomes and real environmental
  consequences," it "learns to distinguish genuinely beneficial repairs from
  superficial modifications," and at deployment a "benefit- and risk-aware
  mechanism selectively applies interventions based on expected realizable
  gains and computational costs." Evaluated across "AppWorld, the Berkeley
  Function Calling Leaderboard (BFCL), WebArena, and OSWorld"; "verified
  repairs can also be distilled into the executor."
- **Applies to us?** Directly on the recovery cluster's missing pole,
  partially on mechanism. (a) Every registered recovery member trains the
  executor (Fission-GRPO's fission instances, TRIAL's joint training,
  FC-SWE's attempt chains, Bench2Robust's RL arm) or the scaffolding (STIR's
  repair slots); CORA holds the executor fixed and learns repair as a
  separate capability — the first independent-agent pole in this cluster.
  (b) Consequence-grounded supervision — paired terminal outcomes from
  counterfactual rollouts — is the training-side form of SecondChance's
  correcting-vs-recovering split: a modification that changes behavior
  without changing outcomes is exactly the "superficial modification" the
  supervision penalizes. Our deterministic mock world runs the counterfactual
  rollouts for free (branch from any turn, replay both continuations,
  compare end-state assertions) — the same branch-and-compare machinery
  SPLICE uses for continuation valuation and CRR for step credit — so a
  consequence-grounded repair probe over existing traces prices which
  failure classes are repairable before any training decision. (c)
  Selective intervention gated on "expected realizable gains and
  computational costs" is a recovery-dose conditioning rule in EAPO's
  difficulty-gating family. Constraint caveats: the
  distillation-into-executor half is banned; a second model at inference is
  the TTExplore thinker caveat; how the repair agent itself is trained, its
  scale, and LoRA-vs-full are abstract-level only; no partial-credit
  rewards; single-version v1.

### AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization (EGPO) (arXiv:2612.12533, 2026) (new)

- **Takeaway:** Names two GRPO failure modes for tool agents on unfamiliar
  APIs: "the scarcity of demonstrations ... limits the initial policy's
  ability to generate successful trajectories. Under binary outcome
  rewards, GRPO assigns zero advantages when all rollouts in a group fail,"
  and "vanilla GRPO assigns a uniform trajectory-level advantage across
  generated tokens, overlooking differences among necessary, redundant, and
  erroneous API calls." EGPO "combines reference matching, deterministic
  execution feedback, and within-group scarcity weighting of reference APIs
  to score actions without additional model inference during RL," with
  "centered action scores multiplicatively reweigh[ing] the outcome
  advantage while preserving the sum of action-level advantages within each
  trajectory." On AppWorld, EGPO improves avg@4 over vanilla GRPO by
  "2.53-6.60" points across three backbones and "3.81-7.38" on two BFCL
  multi-turn backbones, "from matched SFT initializations"; its API-guided
  synthesis covers "2.4 times as many distinct APIs as random exploration."
- **Applies to us?** Partially — the zero-advantage diagnosis is our
  deterministic-single-check failure verbatim, and EGPO is a published
  action-level credit scheme built from executable signals (execution
  feedback + reference matching), anchored against drift by preserving the
  outcome advantage's within-trajectory sum — adjacent implementation
  evidence for the open SCPO/DARS step-credit loop question (routed to the
  reward-design pass). Note the all-fail case is repaired pipeline-wide
  (synthesis + SFT cold start make all-fail groups rare), not by the
  estimator alone. Two constraint caveats: EGPO's gains are measured from
  matched *SFT* initializations (SFT-then-RL pipeline; EGPO is the RL
  stage), and reference matching scores actions against verified reference
  API sequences — a reference-based reward component needing the same
  ruling as Anchored Feedback (scored against reference outcomes, never
  trained on reference traces). Backbones and LoRA-vs-full unstated in the
  abstract.

### When Local Progress Misleads: Reachability Judgment and Premature Completion in Tool-Calling Language Models (arXiv:2612.17897, 2026) (new)

- **Takeaway:** Asks "whether models can use interaction histories and context
  to make reachability judgments when a task cannot be completed with the
  available tools," with "a controlled framework for evaluating early
  reachability judgments when required operations are missing or available
  actions do not fulfill the user's goal." Finds that "local progress in
  multi-step tool chains leads models to claim completion before the goal is
  reached, and a successful action with the wrong effect does the same." A
  completion direction estimated "in the residual stream from complete tool
  chains alone" is "an intervenable link in feature space between local
  success and early completion commitment": strengthening it "makes models
  claim completion even when a missing step is in plain view," and suppressing
  it "reduces premature claims in multi-step chains while leaving genuine
  completion intact."
- **Applies to us?** Directly, on the completion side of the restraint axis.
  (a) The named mechanism — local progress plus a successful-but-wrong-effect
  action driving premature completion claims — is the empty-success misread's
  decision-side mechanism published: the call executed, the goal is unmet, and
  the policy commits to done anyway; our per-assertion partial credit is the
  scoring-side guard against exactly this, and the paper localizes where the
  commitment forms. (b) The steering result is inference-time and training-free
  (the same ruling class as T-Lens's withholding and ParamBench's reranking),
  so a premature-completion probe over our turn-cap and early-answer traces is
  a cheap eval-side diagnostic where hidden-state access exists at serving
  time. (c) Reachability judgment — required operations missing, the task
  cannot be completed — is Bench2Robust's abstain arm restated as a mechanism
  question (detect infeasibility before acting), and its controlled framework
  is a mock-world authoring pattern for infeasible twin tasks. Caveats: model
  scale and backbone unstated in the abstract; diagnostic/steering study with
  no RL training; no partial-credit multi-turn setting; full text unread.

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

### Training LLM Agents to Recover from Tool-Response Interruptions (TRIAL) (arXiv:2612.23508, 2026; AAAI 2027) (new)

- **Takeaway:** "Even an otherwise valid tool-use trajectory can be interrupted by a
  timeout, malformed response, or inconsistent content," and existing training
  "primarily improve[s] general tool-use capabilities under reliable responses, leaving
  recovery from such interruptions underexplored." Proposes "an operational taxonomy of
  tool-response interruptions comprising runtime execution, response integrity, and
  content consistency," and TRIAL, "an interruption-aware reinforcement learning (RL)
  framework that jointly learns recovery from controlled tool-response interruptions
  and tool use from clean trajectories." Across three model scales and five
  benchmarks, TRIAL "achieves higher average performance than the corresponding base
  and GRPO baselines," "recovers more often from perturbations and incurs lower
  additional interaction costs," and retains general-task performance "across seven
  out-of-domain benchmarks."
- **Applies to us?** Directly — the empty-success misread is a response-integrity/
  content-consistency interruption: the trajectory is valid until the tool returns
  nothing (or something inconsistent) and the policy misreads it as success. TRIAL's
  design is the training-side repair our mock world lacks: inject controlled
  interruptions during rollouts so verification-after-failure becomes the rewarded
  behavior, while joint training on clean trajectories guards clean-path performance
  (their seven-OOD-benchmark retention check is the gate we would pre-register).
  GRPO-based, so the recipe composes with our optimizer. Caveat: full text unread —
  interruption rates, reward handling of interrupted rollouts, and model scales are
  abstract-level only.

### Old-Unit Tool Histories and First-Call Encoding Errors After a Contract Upgrade (arXiv:2612.28359, 2026) (new)

- **Takeaway:** "A tool can change the unit of a numeric argument without
  altering its function name or parameter fields, leaving earlier valid calls
  in context with obsolete numeric encodings." Across a frozen 240-task
  benchmark (eight unit-conversion directions, seven history conditions) where
  "every target request explicitly states its quantity in the upgraded unit
  alongside an upgrade notice," retaining three old-unit exchanges "triggers
  high rates of exact old-encoding first-attempt errors" (72.3%
  Qwen2.5-3B-Instruct, 83.3% Llama-3.1-8B-Instruct), whereas clearing history
  or substituting length-matched unrelated exchanges "eliminates these errors
  entirely (0.0%)," with error rates rising from one to three retained
  exchanges and "concentrating most severely in fine-to-coarse unit upgrades."
  Appending expiration annotations to obsolete receipts "proves unreliable";
  by contrast, "normalizing prior tool calls into schema-consistent new-unit
  views eliminates errors completely" on the 3B model and reduces them by
  nine-tenths on the 8B.
- **Applies to us?** Directly, on the value-fidelity and history axes. (a) The
  mechanism — history-carried old encodings override explicitly stated
  current-format instructions on the first call — is a controlled instance of
  the failure family behind our epoch-timestamp rows and padded-ID emissions:
  the value is structurally valid but encoded in the wrong convention, dragged
  by prior tool-call history rather than by schema misunderstanding. (b) The
  working repair is environment-side and zero-training — normalize prior tool
  calls in context into the convention the current request demands — joining
  FuncBenchGen's restate-prior-values in the FULLY-RL-legal repair pile, and
  testable in our mock world by re-rendering histories alone. (c) The negative
  result prices the cheaper fix: annotating obsolete history as expired does
  not work. Caveats: unit-conversion domain only, 240 tasks, two small models,
  first-call analysis rather than 25-turn partial-credit episodes, no RL
  training, single-author 6-page submission.

### Tools Inside-Out: Improving Post-Training of Large Language Models for Function Calling (TIO) (arXiv:2612.35696, 2026) (new)

- **Takeaway:** "A key challenge is deciding whether any available tool can fulfill the
  user request, especially when a tool looks relevant but cannot fulfill it." A
  post-training study finds "supervised fine-tuning (SFT) substantially improves
  accuracy, with limited further gains from DPO or GRPO." TIO is a two-stage framework:
  Reason-Filtered Replay ("prompt[s] the model to reason through training requests, and
  we replay only the call outputs from correct responses") and Hard-Negative Refusals
  ("replace usable tools with look-alikes that cannot fulfill the same requests and
  train the model to make no call"). On Llama-3.2-3B-Instruct, two-stage training
  "improves accuracy from 62.6% on the original model to 75.0%" on BFCL, "the highest
  score among the methods compared," under both LoRA and full-parameter fine-tuning.
- **Applies to us?** Partially, two axes. (a) Hard-negative refusals are the restraint
  axis as task authoring: emit look-alike-but-unusable tool variants that must be
  refused — a generator-side pattern our synthetic tasks can adopt without touching the
  recipe, merging Hammer's irrelevance-detection data with restraint training. (b) The
  headline is counter-evidence for the FULLY-RL bet in single-turn function calling:
  SFT carried the gains, "limited further gains from DPO or GRPO" — the same shape as
  CacheRL's caution, so the bet keeps resting on the multi-turn/agentic side of the
  split (where RL genuinely enlarges, arXiv:2604.14877). Caveats: single-author;
  single-turn BFCL only; no multi-turn or partial-credit setting.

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

### When Tools Drift: Learning Self-Recovery in Multimodal Agents (MMHealAgent) (arXiv:2612.38997, 2026) (new)

- **Takeaway:** Multimodal agents' external tools "continuously evolve after
  deployment, while how agents cope with changes in tool behavior remains
  underexplored." The paper studies "silent tool drift, where
  interface-preserving behavior changes produce misleading observations
  without explicit tool warning," introducing "an automated framework that
  generates and verifies silent drifts from composable primitives grounded in
  real-world tool conventions." Measured finding: "existing agents rarely take
  corrective actions under drift, even with explicit repair guidance."
  MMHealAgent trains recovery with drift-gated Context-Contrastive
  Self-Distillation (CCSD): "privileged context from the base agent's
  successful recovery trajectories" enables "a frozen self-teacher to provide
  recovery-oriented guidance," and CCSD "preserves the original policy's
  trajectory until recovery is needed, then amplifies the teacher's
  demonstration-induced preference for corrective actions." Across four
  datasets it "significantly improves the base model under drift while
  preserving clean-tool performance, without additional inference-time
  guidance."
- **Applies to us?** Partially, on three axes. (a) Silent drift names a
  failure class this note's recovery cluster lacked: the tool keeps working,
  its interface is unchanged, and the observation misleads — the empty-success
  misread's post-deployment cousin. The drift-generation framework
  (composable, verified drift primitives) is a mock-world authoring pattern:
  inject silent behavior changes with known ground truth so
  verification-after-misleading-observation becomes rewardable under partial
  credit. (b) The drift-gated "preserves the original policy's trajectory
  until recovery is needed" is a conditioning rule for any recovery dose —
  pay corrective credit only where drift is detected, not everywhere — the
  gating logic EAPO applies to call penalties, applied to recovery. (c) The
  training core is constraint-banned as published: a frozen self-teacher with
  privileged context and demonstration-induced preference amplification sits
  in the PATH-GRPO/SPLICE ruling family (privileged text influencing the
  loss), and the finding that even explicit repair guidance does not induce
  correction argues the environment fragment is where the transferable value
  is. Caveats: multimodal visual reasoning, not text tool calling; scale,
  LoRA, and RL algorithm unstated; four datasets unnamed in the abstract; no
  partial-credit multi-turn setting. Routed here by the distillation pass for
  the tool-drift fragment; its compact pointer there cross-references this
  entry.

### Right Format, Wrong Value: Diagnosing Argument Failures in LLM Tool Use (arXiv:2612.41743, 2026; ICAART 2027) (new)

- **Takeaway:** "A tool call can execute successfully yet fail to fulfill the
  user's request because its arguments specify the wrong values," and
  "aggregate tool-call accuracy obscures whether failures arise from schema
  violations or incorrect argument values." Across 25 models, "schema
  enforcement removes nearly all structural failures, yet substantial
  argument errors remain," and parameter-level attribution across eight models
  shows "83% of diagnosable schema-valid failures contain incorrect values."
  Case study on Llama-3.1-8B-Instruct: "Value correctness is predictable
  before generation, but this signal generalizes poorly across argument
  structures," and activation steering "improves aggregate argument accuracy,
  but type repairs account for the net gain, with no improvement in value
  failures" — incorrect values are "the dominant residual failure," so
  "argument-level attribution is needed to distinguish structural improvements
  from semantic repair."
- **Applies to us?** Directly — the published, dated diagnosis of our dominant
  residual failure class: padded-ID emissions and epoch-timestamp rows are
  schema-valid wrong values. (a) Format-side levers provably cannot reach
  them: schema enforcement removes structural failures while values persist —
  the value-side complement to the constrained-decoding decision rule (Repair,
  Not Improvement found abstention deleted; this finds values untouched), and
  a warning against reading parser/format fixes as progress on the
  value-fidelity channels. (b) The 712-assertion audit and any grader-side
  change should split schema-validity from value-correctness before reading
  RL gains — their attribution requirement is the diagnosis-side discipline
  our per-assertion partial credit already enforces at scoring time. (c)
  Pre-generation value-correctness prediction echoes ParamBench's probe, but
  its poor cross-structure generalization warns against one probe covering all
  our argument families. (d) Steering repairing types but not values says the
  residual is not an activation-level fix away: the repair frame stays
  training-side (value-fidelity doses) or environment-side (history
  normalization, arXiv:2612.28359). Caveats: diagnostic study, not a training
  method; models largely unnamed beyond the case study; single-turn-style
  argument analysis, no RL.

### Easy to Call, Hard to Use Effectively: Learning How and When to Use Visual Tools in Small MLLM Agents (ANPO) (arXiv:2612.44588, 2026; ICLR 2027) (new)

- **Takeaway:** Small MLLM agents trained with "reinforcement learning with
  verifiable rewards on tool-using trajectories (Tool-RLVR)" "struggle to
  use tools effectively": they "fail to turn tool results into correct
  answers and keep calling tools even when the question does not need them."
  Two mechanisms: "Tool-RLVR penalizes a proper tool-call decision whenever
  a later stage of the trajectory fails, so small MLLM agents decide not to
  use tools," and it "ignores whether the tool was necessary for the
  question, so the call rate moves as a whole rather than following
  necessity." ANPO "rewards the decision, execution, and answer stages
  separately and judges the tool-call decision by the necessity of the tool
  for each question rather than by the outcome of each trajectory"; across
  fifteen benchmarks it "achieves the highest accuracy among Tool-RLVR
  methods while calling tools mainly where they are necessary."
- **Applies to us?** Directly on mechanism, partially on setting. (a) The
  trajectory-penalty finding publishes the credit-assignment mechanism
  behind reward-made call suppression: an outcome-only trajectory reward
  zeros the credit of a correct exploratory call whenever the trajectory
  fails downstream, so the policy stops making such calls. ToolMaster
  documented the behavior (accuracy-only rewards suppress trials); ANPO
  names the mechanism and the repair — the published account of what our
  3.19 → 1.56 channel collapse is plausibly made of, and a design
  constraint for #E080: a breadth re-dose that leaves decision credit
  coupled to trajectory outcome re-learns the collapse it pays to undo. (b)
  Stage separation (decision/execution/answer) is a new axis for the
  reward-granularity cluster — assignment (trajectory/turn/step) and
  criteria (holistic/decomposed) were the mapped axes, and ANPO keys the
  decision stage's credit to per-question necessity rather than trajectory
  outcome, the dial OTC-PO's flat call-count penalty and ICRL's
  absent-usage penalty both lack. (c) Our synthetic tasks carry verified
  reference solutions, so per-question necessity labels are authorable
  generator-side — the oracle ANPO's datasets supply is cheap for us to
  build. Caveats: visual domain (zooming, Python tools), necessity-label
  provenance unstated in the abstract, "small MLLM" scale unstated, no
  partial-credit multi-turn setting; full text unread.

### World Models as Version Spaces: Safe Tool Use under Hidden Rules (VERSA) (arXiv:2612.45800, 2026; ICLR 2027) (new)

- **Takeaway:** World models let tool agents "anticipate action outcomes and
  plan before execution," but "identical interfaces and similar observations
  can conceal different execution rules, making a plan safe in one
  deployment and unsafe in another," and "overlooking this ambiguity can
  lead to irreversible errors that later replanning cannot undo." VERSA
  "represents a version space of execution rules that remain plausible given
  the available evidence": it "learns a joint rule posterior through
  conditional flow matching," predicts plan outcomes with "a learned
  rule-conditioned transition model," and "uses these predictions to select
  a plan under a risk constraint and decide whether further information is
  worth acquiring before execution." Theoretical results give "upper bounds
  on execution risk and the value of further information, characterizing
  conditions under which near-optimal decisions can be made without fully
  identifying the deployment rules"; empirically VERSA "achieves superior
  task performance and execution safety in hidden-rule environments."
- **Applies to us?** Directly on the decision shape, partially on mechanism —
  the carrier cluster's first decision-theoretic formalization. (a) The
  premise is our never-pass carrier family restated: the deciding rule is
  absent from the request, identical-looking observations are compatible
  with multiple rules, and acting on the wrong one is an irreversible state
  change — LeaveItOutBench's absence-convention ambiguity and StateAlign's
  paired states, now with a posterior over rules instead of a point
  estimate. (b) Its two decisions — select a plan under a risk constraint;
  decide "whether further information is worth acquiring before execution" —
  are the restraint axis and StateAlign's retrieve/ask layer given an
  explicit value-of-information objective: the first published form of the
  decide-to-read calculus our carrier tasks need. (c) What it is not: the
  rules are inferred from evidence through a posterior, not read from a
  message the request only alludes to — pointer-following allusion-reading
  stays untrained in print. Mechanism caveats: inference-time machinery with
  a separately learned world model beside the agent (the TTExplore
  thinker-actor caveat class — how the flow-matched rule posterior is
  trained is unstated in the abstract and needs the constraint ruling);
  environments, scale, and LoRA unstated; full text unread.

### Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation (arXiv:2612.46346, 2026) (new)

- **Takeaway:** Agents "draft replies from tool results, and a reply can
  state something the result does not support"; decision models — which
  "return a probability for a typed question instead of generating text" —
  can validate every reply "at a fraction of the cost and latency of an LLM
  judge," but on raw tool results are "markedly less accurate" (84.5% vs
  96.0% for an LLM judge on 200 cases). A factorial study "with a
  pre-specified analysis plan" varies "six binary properties of the tool
  result's representation (64 formats)" over "1,300 held-out cases from 25
  actions across 10 applications": one property carries the effect —
  "writing dates, times, and amounts in human-readable form has a main
  effect of +13.8 accuracy points (95% CI 11.7 to 16.0)"; "applied alone, it
  raises accuracy from 84.0% to 97.4%," while "the other five properties,
  including JSON versus plain lines and removal of noise keys, each change
  accuracy by less than one point." The ablation "attributes the gain to
  stated weekdays and local times: on raw JSON the model misses 80% of wrong
  weekdays and 77% of time-zone errors"; the effect holds on unseen
  applications (+14.8) and on other decision models (+6.1 to +9.9), and with
  the best representation the decision model reaches "97.5% against 98.5%
  for the LLM judge ... a difference that is not significant, at about one
  ninetieth of the cost." Conclusion: decision models "do not reliably
  derive facts such as weekdays and local times from structured data, and
  ... the representation should state them."
- **Applies to us?** Directly — the observation-side sibling this note's
  format cluster lacked: TSCG measures schema rendering, Notation Matters
  call formats, and LTP response excerpts; this measures the *result* side
  factorially and splits syntax from derived-fact explicitness — syntax is
  nearly free (JSON-vs-plain-lines <1 point) while stating weekdays, local
  times, and human-readable amounts is causal. Three transfers. (a) Our
  epoch-timestamp and padded-ID residuals are the derived-fact class
  exactly: the finding predicts value-fidelity failures persist through
  format/syntax repairs (consistent with Right Format, Wrong Value) and
  names the zero-training rendering that fixes validators — but our eval
  environment is fixed, so the lever lives where rendering is ours: the
  synthetic mock world and any grader/validator component. (b) A mock-world
  caution follows from the same logic: human-readable training results would
  teach the policy to expect stated weekdays/times it will not receive at
  eval, so training-side rendering should match the eval convention — with
  human-readable renderings reserved for validator inputs, not policy
  observations. (c) The decision-model form (typed questions, ~1/90 of
  LLM-judge cost, n.s. gap at the best representation) is the published
  cheap shape for any reply-validation layer our scoring might add —
  ToolRM's audit class — with representation, not judge scale, the
  load-bearing dial. Caveats: single-author; decision models, not the
  policy (no training content); 1,300-case scale; inference-time only; the
  pre-specified factorial is a design worth copying.

### Two Parsers, One Tool Call: Measuring Whether Agent Governance Layers See the Arguments the Tool Receives (arXiv:2612.50997, 2026) (new)

- **Takeaway:** A tool call's arguments "travel as JSON text and are decoded
  more than once: by the agent framework on the way to the tool, and by
  whatever governance layer checks the call against a policy. If the two
  decodes differ, the policy is evaluated over a different call from the
  one that runs." Concurrent work (the registered smuggling audit,
  arXiv:2611.30624) named the problem "at the level of individual parsers";
  this measures it "at the level of whole agent stacks and the places where
  real guards attach": 101 tool-call argument strings in 11 classes
  (duplicate keys, "integers beyond 2^53," non-finite numbers, prototype
  keys, Unicode escapes and lone surrogates, lenient JSON, type coercion,
  key variants, deep nesting) served from a local mock model to 14 agent
  stacks, in "4,242 recorded runs, with no network model calls."
  "Frameworks accept between 36 and 75 of the 101 strings and disagree on
  the executed value for 24, of which 6 change a reference policy's
  decision"; across 14 hook positions, "502 of 746 observations equal the
  executed value; the differences come from reading before schema coercion
  and from prototype keys"; and a reference policy evaluated on a
  JavaScript parse in front of a Python tool "allows 9 calls whose executed
  account is not allow-listed, because 2^54+1 rounds to 2^54." Every
  non-agreeing cell is attributed to a cause; corpus, harness, and raw
  results are released.
- **Applies to us?** Directly — the parsers cluster's measurement layer, one
  level up from the smuggling entry: parser pairs were shown to disagree;
  now whole stacks and the hook positions where guards attach are shown to
  disagree, with policy decisions flipping on the difference. Three
  transfers. (a) The reward-parser/executor identity rule gains a measured
  price: our reward pipeline parses every emitted call (parser → schema
  coercion → assertions), and any layer reading arguments "before schema
  coercion" — or under a different language/runtime — scores a call that
  never executed; 6 of 24 value disagreements flipping a reference policy's
  decision quantifies the stakes for a grader-side divergence. (b) The
  divergence causes are a concrete audit checklist for our grader and any
  future validation layer: duplicate keys, integer precision beyond 2^53
  (our stack is Python-only, but "two decodes round differently" is the
  class), type coercion, and pre-coercion reads. (c) The harness design — a
  mock model serving pinned strings, no network calls, released corpus and
  raw results — is the template for a local parser-consistency probe
  between our reward parser and the mock-world executor, runnable on
  existing traces at zero training cost. Caveats: single-author cs.CR
  paper submitted 2026-12-31 (v1); the governance/guard framing is not our
  threat model; one of the four evaluated guard configurations is the
  author's own system; a harness audit with no training content — nothing
  here touches format training or reward granularity directly.

## Synthesis for the project

- **FULLY-RL is externally validated for tool calling.** Tool-N1 finds SFT-then-RL
  "does not necessarily outperform pure RL"; ToolRL reports +15% over SFT models;
  ARTIST and the SLM-GRPO work train tool use from outcome/reward signal alone.
  Our no-SFT constraint is not exotic — it is a supported operating point, and
  format validity + functional correctness (Tool-N1's binary reward) is a
  published, working reward shape that ours refines.
  *Update (pass 4, 2026-12-25):* the ledger grew in both directions — RepoNavigator
  (arXiv:2512.20957) adds a same-family existence proof (GRPO from the open
  post-trained model, no distillation warmup, long-horizon navigation, 7B outperforming
  14B baselines), while TIO (arXiv:2612.35696) finds SFT carries single-turn
  function-calling gains with "limited further gains from DPO or GRPO" (single-author,
  BFCL) — the fully-RL bet keeps resting on the multi-turn/agentic side of the split.
- **Reward granularity is the main design dial, and ours is on the right side of
  it.** ToolRL's central result is that fine-grained rewards beat coarse
  answer-matching for tool use; the SLM-GRPO paper decomposes reward into format,
  selection, and parameters. Our per-assertion partial credit is a
  granularity-first design; the open question is decomposition (should format,
  selection, and parameter errors carry separable credit?).
  *Update (pass 9):* the granularity cluster now has its learned-RM pole —
  ToolRM (arXiv:2510.26167, full entry above) trains Qwen3-4B/8B reward
  models from rule-scored preference pairs and beats frontier LLMs/RMs on
  tool-calling judgments; banned as a training reward under FULLY-RL, but
  its Best-of-N / self-correction uses are inference-time instruments, and
  its TRBench_BFCL is the audit harness for any future judge-based
  component.
- **Format and schema representation are causal variables, not plumbing.** TSCG
  shows representation change (not compression) dominates small-model tool-use
  failure; NLT shows removing format constraints gives +18.4pp and −70% variance
  on open-weight models; Notation Matters shows token-optimized formats can
  cascade parse failures in multi-turn loops; IFEval-FC shows format rules inside
  parameter descriptions are routinely violated even by frontier models. For our
  epoch-timestamp bugs the first suspicion should move from "policy can't decode
  timestamps" toward "schema/description rendering and format-instruction
  salience" — testable with a zero-training schema-rendering ablation.
  *Update (pass 11):* the format axis extends three ways — the calling
  paradigm itself is trainable (ProgAgent: PTC training beats DTC training
  under both evaluation interfaces; a uniform action space beats a hybrid
  one), absence semantics are convention-guessed when unstated
  (LeaveItOutBench: 26.7-point conventional-vs-reversed gap, rule tables
  +39.8 points without examples), and interface binding has a generalizing
  repair (CIPR: cross-interface KL consistency recovers 10.5 of ~25
  perturbation-lost points inside RL post-training).
  *Update (pass 16):* the format axis now has its value/schema split measured
  — schema enforcement removes "nearly all structural failures" while "83% of
  diagnosable schema-valid failures contain incorrect values," and steering's
  net gain is type repairs only (arXiv:2612.41743) — format-side levers
  provably cannot reach our timestamp/padded-ID residuals. History also joins
  the causal list: retained old-encoding tool calls override explicitly stated
  formats on first attempts (72.3-83.3% error rates), with history
  normalization, not expiration annotations, the working zero-training repair
  (arXiv:2612.28359).
  *Update (pass 20):* the result side now has its factorial — stating
  dates, times, and amounts in human-readable form carries +13.8 points
  (95% CI 11.7-16.0) of decision-model reply-validation accuracy while
  JSON-vs-plain-lines and noise-key removal each move <1 point, and on raw
  JSON the validator misses 80% of wrong weekdays and 77% of time-zone
  errors (arXiv:2612.46346, full entry above): derived-fact explicitness is
  causal where syntax is nearly free — "the representation should state
  them" — with the mock-world caution that training-side rendering must
  match the eval convention (the derivation the eval world demands is
  exactly what models do not reliably do), and representation, not judge
  scale, the load-bearing dial for any validator we add.
- **Restraint is reward-tunable, but the literature is biased against us.** OTC-PO
  proves call-count behavior moves with reward (−68.3% calls at unchanged
  accuracy) — but every paper in this set either ignores or penalizes exploration
  breadth. Our failure direction (breadth collapse 3.19 → 1.56) has no
  off-the-shelf fix here; ToolMaster's trial-phase idea is the nearest seed, and
  it would have to be rebuilt as pure reward shaping. Nothing here addresses
  entropy decay either — that needs the RL-mechanics literature, not the
  tool-use literature.
  *Update (pass 4, 2026-12-25):* the breadth side now has off-the-shelf arms —
  SGE (strategy-space exploration, tool-calling in its eval suite),
  Bench2Robust's controlled error injection (trains retry/switch without a breadth
  reward), and the reward-side menu in [reward-design.md](reward-design.md) —
  plus a domain counterpoint (RepoNavigator: depth beat breadth in repository
  navigation), so breadth's value for our carrier tasks must be argued, not
  assumed; see the breadth gap below.
  *Update (pass 5, 2026-12-25):* breadth now has explicit-objective
  neighbors too — SPaRK's dual quality+diversity reward (offline, 8B,
  judge-scored, rarity-first), Diversity Over Frequency's entropy
  regularization (VLM; usage incentives and diversity incentives come
  apart, and only the diversity arm pays), and ParaManager's four-objective
  RL balance (compact, gaps) — plus TRUST's mechanism link from
  decision-oriented RL to "weaker exploration signals" via weakened
  uncertainty separation. None runs at 4B/LoRA/online-GRPO/partial-credit;
  the local question stays whether #E080's re-dose keys breadth to distinct
  reads — DoF's asymmetry says it must.
  *Update (pass 12):* the restraint axis gained its state-conditioning
  mechanism — StateAlign (arXiv:2611.16304, full entry above) trains
  state-appropriate execute/ask/retrieve/decline decisions through
  token-level contrasts over paired states, cutting no-tool hallucination
  from 62.2% (outcome-only) to 56.1% on Qwen3-8B; the mirror direction (our
  breadth collapse) stays untrained in print.
  *Update (pass 17):* the completion side now has its mechanism — local
  progress and successful-but-wrong-effect actions drive premature completion
  claims through a steerable residual-stream direction (arXiv:2612.17897,
  full entry above): the empty-success misread's decision-side handle, and a
  candidate terminal mechanism for our breadth loss (the episode ends before
  other channels are tried) — untested, but probeable on existing traces.
  *Update (pass 22):* the objective side now has its safety-axis datapoint —
  mean-reward GRPO left every evaluated agent less safe than its untrained
  base on benign tool-use tasks with hidden hazards, and an entropic-risk
  objective concentrating updates on the worst rollouts lowers harm below
  both base and GRPO while preserving completion (arXiv:2611.39004, full
  entry above): restraint erosion is an objective property of the
  mean-reward aggregation itself — the same reward-made lesson the breadth
  axis learned from ToolMaster/ANPO — with a constraint-legal
  group-weighting repair that adds no penalty term.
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
  *Update (pass 5):* two more GRPO-native repair shapes — EGPO's centered
  action scores (execution feedback + reference matching + scarcity
  weighting, preserving the outcome-advantage sum) differentiate credit
  inside mixed groups without extra model inference, and FC-SWE's
  active-set advantage estimation manufactures mixed groups from attempt
  chains — both credit-side, complementary to filtering and queueing.
  *Update (pass 6):* EAPO adds a group-composition shape — tool-free
  trajectories mixed into each rollout group give the same query a
  solve-internally vs solve-with-tools contrast, manufacturing within-group
  variance on the tool axis itself; untested under partial-credit multi-turn
  rewards.
  *Update (pass 8):* TAO-RL (arXiv:2606.03762, full entry above) adds the
  filter-metric variant and a where-to-learn rule — drop failing rollouts
  with zero successful tool calls before zero-advantage query filtering
  (tool-dead failures confound reasoning with execution error), and amplify
  advantage on high-entropy tokens after successful calls, where
  observation-use uncertainty concentrates. Both constraint-legal; neither
  is priced at 4B/LoRA/partial-credit.
- **The pipeline around the policy (schemas, parsers, prompts, eval config) is as
  load-bearing as the policy.** TSCG, Notation Matters, IFEval-FC, and the
  smuggling paper all manipulate non-policy components and move results by tens
  of points. Under FULLY-RL, these are the cheapest levers we have — they change
  the environment without touching the training recipe.
  *Update (pass 26):* the smuggling audit now has its stack-level
  measurement (arXiv:2612.50997, full entry above): 14 agent stacks
  disagree on the executed value for 24 of 101 argument strings, 6
  disagreements flip a reference policy's decision, and the causes are
  pre-coercion reads and cross-runtime decodes — so any grader-side parse
  must read post-coercion executed values, the same decode the environment
  runs.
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
  Pass 16 adds the history-normalization repair: rendering prior tool calls
  in the convention the current request demands eliminates first-call
  encoding errors entirely on Qwen2.5-3B and by nine-tenths on Llama-3.1-8B
  (arXiv:2612.28359) — the environment-side candidate for the
  epoch-timestamp and padded-ID channels, testable by re-rendering mock-world
  histories alone.
  Pass 18 adds the observation-side member: Lightweight Tool Probing
  (arXiv:2611.36974, full entry above) freezes raw responses from a
  one-time toolset probe into an evidence bank and retrieves short excerpts
  at task time — BFCL 41.75%→49.75% at 1.09× tokens through
  argument-constraint coverage — the value-side channel format levers
  cannot reach, and free to build in our deterministic mock world.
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
  *Update (pass 5):* that last claim is now superseded in a far
  configuration — SPaRK optimizes tool diversity explicitly (offline PPO,
  8B, judge-scored), and DoF shows the dial matters: usage incentives and
  diversity incentives dissociate, with only the diversity arm paying.
  *Update (pass 6):* the critique is now published, not just inferred —
  AOVO (arXiv:2611.28558) names the whole call-contingent class as
  objective-distorting and relocates the dial: keep the reward outcome-only,
  target tool-use learning through data selection (attribution-gated
  reallocation toward observation-sensitive queries). EAPO
  (arXiv:2606.02132) contributes the same rule from the penalty side:
  condition call penalties on query difficulty so exploration survives where
  it pays.
  *Update (pass 12):* the conditioning axis gained a self-supervised member
  — TAR (arXiv:2611.40947, full entry above) keys search penalties to
  counterfactual trace support (the agent's own likelihood of its response
  with vs without the interaction trace), penalizing only correct searches
  the trace does not support — observation-value-keyed rather than
  count-keyed, and computable on our existing traces as a diagnosis
  instrument.
  *Update (pass 18):* the suppression mechanism itself is now published —
  outcome-only Tool-RLVR "penalizes a proper tool-call decision whenever a
  later stage of the trajectory fails, so small MLLM agents decide not to
  use tools," and call rates "move as a whole rather than following
  necessity" (ANPO, arXiv:2612.44588, full entry above) — with the repair
  shape (stage-separated rewards, decision credit keyed to per-question
  necessity). Any #E080 breadth component must decouple decision credit
  from trajectory outcome or it re-learns the collapse it pays to undo.
  *Update (pass 25):* the exploration side gained its advantage-function
  member at our scale class — EGPO (arXiv:2508.05118, full entry above)
  pays CoT entropy into the GRPO advantage with clipping (Qwen3-4B BFCL
  Multi-Turn 15.75 → 56.25), the first published
  entropy-bonus-inside-GRPO datapoint in function calling: keyed to
  reasoning-path diversity rather than channel-breadth, binary-scored and
  BFCL-leaderboard-evaluated, but a constraint-legal config-level
  candidate the breadth re-dose and the entropy-decay watch had lacked.
- **Tool-response failure is a trainable behavior class, not eval noise (pass 4).**
  TRIAL taxonomizes interruptions (runtime execution, response integrity, content
  consistency) and trains recovery jointly with clean-trajectory tool use under GRPO,
  retaining general-task performance across seven OOD benchmarks; Bench2Robust makes
  recoverability a controlled environment property (69/70 model-slice pairs degrade
  under tool failures, up to 46.7pp; RL + runtime recovery memory +20.7pp while
  preserving clean performance). For our empty-success misreads this converts an eval
  nuisance into an environment-design decision: inject controlled failures with known
  recoverability into the mock world, and verification-after-failure becomes
  rewardable under partial credit — with the switch and abstain arms doubling as
  breadth and restraint training. Unpublished at our scale: interruptions inside a
  25-turn partial-credit agent at 4B/LoRA.
  *Update (pass 5):* FC-SWE (arXiv:2610.07898) adds the group-structure arm
  at our exact base class — verifier feedback as recovery-conditioning
  context, trajectory-local rewards, active-set advantages over executed
  attempt chains (41.7% vs 38.9% Resolved@1 at Qwen3.5-4B) — and the
  recovery-vs-single-step decomposition of multi-turn RL gains (BudgetMix,
  arXiv:2611.06483, cross-registered in
  [small-model-capacity.md](small-model-capacity.md): RL's "strength
  concentrates in error recovery and long-horizon resilience") says
  recovery is where multi-turn RL pays, which is why this cluster is
  load-bearing for the never-pass pool.
  *Update (pass 7):* Fission-GRPO (arXiv:2601.15625, full entry above) adds
  the fourth member and a new failure feed — recovery trained on the policy's
  *own* on-policy execution errors, with failed trajectories fissioned into
  standalone training instances (error-simulator diagnostics attached,
  recovery rollouts resampled on-policy; +4.0 overall on BFCL v4 Multi-Turn at
  Qwen3-8B, up to +17.4 on τ-bench). Where FC-SWE chains attempts on the same
  issue, fission spawns standalone recovery instances — a second
  group-manufacturing shape for zero-reward failures. Still unpublished:
  recovery inside a 25-turn partial-credit agent at 4B/LoRA; the fine-tuned
  Error Simulator needs the ICRL-class constraint ruling.
  *Update (pass 16):* MMHealAgent (arXiv:2612.38997, full entry above) adds
  the silent-drift member — interface-preserving tool behavior changes
  producing misleading observations, with a generated-and-verified drift
  environment and the finding that agents "rarely take corrective actions
  under drift, even with explicit repair guidance." Its CCSD training core is
  constraint-banned (frozen self-teacher, privileged context), so the
  adoptable fragments are environmental: inject silent drifts with known
  ground truth, and gate any recovery credit to drift-detected turns.
  *Update (pass 17):* SecondChance (arXiv:2611.31586, full entry above) adds
  the eval-side measurement layer — natural-error checkpoints resumed under
  four assistance conditions, with correction, completion, state preservation,
  and durability scored separately ("correcting is not recovering"; 40 of 84
  successful continuations leave the error in place) — the recovery instrument
  our per-assertion traces can replicate at zero training cost.
  *Update (pass 18):* CORA (arXiv:2612.07560, full entry above) adds the
  independent-agent pole and the training-side form of the split — repair
  supervised by counterfactual rollouts' paired terminal outcomes, so
  superficial modifications (corrections that change nothing downstream)
  are distinguishable from beneficial repairs; the executor stays frozen,
  and the distillation-into-executor half is constraint-banned. The
  branch-and-compare probe it implies runs free on our existing traces.
  *Update (pass 19):* AgentRobustBench (arXiv:2605.11928, full entry
  above) adds the sim-to-real member — perturbations grounded in
  documented real tool-calling failures rather than authored scenarios,
  the robustness asymmetry (observation <5% vs reward-relevant/transition
  ~40%/30%, scale not closing it), and a 3B domain-randomization RL arm
  whose induced "more persistent retry policy" transfers to unseen
  runtime failures at ~75% clean-accuracy retention. The priced lesson for
  the mock world: the expensive failure classes are the ones that change
  what the reward scores, and retry persistence is now a published
  small-scale trained behavior, not just an eval-observed one.
  *Update (pass 20):* the harness-reporting pole — interrupted calls that
  "often keep running" unseen, harnesses overstating what they know in 144
  of 226 interruption scenarios, and a retain-every-call / report-unknown
  fix cutting side-effect repeats from 203/315 to 11/314
  (arXiv:2612.46686, compact below): the response-rendering rule for
  ambiguous outcomes — state what is known and unknown — joins
  make-failure-legible in the mock-world repair pile, and prices
  repeat-after-failure flailing as partly an observation-side artifact.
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
  **Update (2026-12-25, pass 4): partially answered.** The fix space now has three
  published arms plus a counterpoint. Policy-side: SGE (arXiv:2603.02045, full entry
  above) explores in strategy space via mixed-temperature sampling with reflection,
  beating exploration-focused RL baselines with tool-calling in its suite — a
  rollout-side candidate for #E080 that changes no reward. Recovery-side: Bench2Robust
  (arXiv:2608.11977) trains retry/switch/abstain under controlled error injection,
  i.e. channel-switching without a breadth reward. Reward-side: the breadth menu
  lives in [reward-design.md](reward-design.md) (DIVER, DPEPO, PSE, plus SCPO's
  new-progress credit). Counterpoint: RepoNavigator (arXiv:2512.20957) reports
  "depth of execution-aware exploration is more critical than breadth of tool
  diversity" in repository navigation — breadth's value is domain-dependent, so the
  validity-aware diagnosis stays the gating local step. Still unpublished:
  channel-breadth as an explicit training objective in a multi-tool partial-credit
  agent at small scale, and any breadth mechanism tied to retention across stage
  transitions.
  **Update (2026-12-25, pass 5): breadth-as-explicit-objective is now published —
  but only in configurations far from ours.** SPaRK (arXiv:2507.11371, full
  entry above) trains a dual answer-quality + tool-diversity reward (offline
  PPO, Llama-3.1 8B, GPT-4o-judged actions, rarity-first exploitation →
  higher tool-selection entropy at competitive accuracy); Diversity Over
  Frequency (arXiv:2606.00096, full entry above) documents training-time
  tool-use collapse in VLM agents and dissociates usage frequency from
  rollout diversity — incentivizing use bought "marginal gains" while
  entropy regularization restored diversity and carried performance;
  ParaManager (arXiv:2604.17009, compact below) balances diversity as one of
  four explicit RL objectives in a small-model orchestrator; TRUST
  (arXiv:2606.06976, full entry above) names the mechanism link:
  decision-oriented RL "weaken[s] the uncertainty separation between correct
  and incorrect actions," producing "overconfident mistakes and weaker
  exploration signals." Still unpublished: 4B/LoRA/online-GRPO/partial-credit
  multi-turn, and any breadth mechanism tied to retention across stage
  transitions. #E080's design constraint sharpened by DoF: key the re-dose to
  distinct reads (diversity), not call counts (frequency).
  **Update (2026-12-25, pass 6): a third lever class and a conditioning rule.**
  AOVO (arXiv:2611.28558, full entry above) extends the frequency-vs-diversity
  warning to the entire call-contingent reward class ("can distort the task
  objective and lead to degenerate calling behaviors") and replaces it with
  attribution-gated data reallocation under an outcome-only reward — targeting
  where observations pay rather than how often tools fire; constraint-legal in
  shape, but visual-domain and abstract-unnumbered. EAPO (arXiv:2606.02132,
  full entry above) supplies the conditioning rule from the restraint side:
  penalize redundant calls mainly on easier queries so "useful tool-assisted
  exploration" survives on hard ones — the constraint any #E080 breadth
  component and #E077 penalty must satisfy. Still unpublished:
  4B/LoRA/online-GRPO/partial-credit channel-breadth as an objective, and any
  breadth mechanism tied to retention across stage transitions.
  **Update (2026-12-29, pass 18): mechanism-level nearest, still no
  objective-design paper.** ANPO (arXiv:2612.44588, full entry above)
  publishes the credit-assignment mechanism — outcome-only Tool-RLVR
  "penalizes a proper tool-call decision whenever a later stage of the
  trajectory fails, so small MLLM agents decide not to use tools" — and the
  repair shape (stage-separated rewards with necessity-keyed decision
  credit). It trains call-rate, not channel-breadth, in the visual domain;
  4B/LoRA/online-GRPO/partial-credit channel-breadth as an explicit
  objective stays unpublished.
  **Update (2027-01-01, pass 25): a 4B/GRPO advantage-side member, still
  not channel-breadth.** EGPO (arXiv:2508.05118, full entry above)
  integrates CoT entropy into the GRPO advantage with clipping at
  Qwen3-4B-Instruct-2507 — exploration diversity as an advantage-function
  term in function calling, the nearest published
  entropy-bonus-inside-GRPO instance at our scale class, with the gains
  concentrated in BFCL Multi-Turn state tracking and error recovery. It
  trains reasoning-path diversity, not tool-channel breadth, under binary
  single-criteria rewards; 4B/LoRA/online-GRPO/partial-credit
  channel-breadth as an explicit objective stays unpublished.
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
  **Update (2026-12-25, pass 4):** the environment-side eval slice now exists —
  Implicit Intelligence (arXiv:2602.20424, full entry above) benchmarks "apparent
  simplicity in user requests, hidden complexity in correct solutions, and
  discoverability of constraints through environmental exploration" (best of 16
  models: 48.3% across 205 scenarios, in YAML-defined LLM-simulated worlds), and its
  AaW harness is a copyable carrier-task authoring pattern for our generator.
  Training-side remains open: no paper trains environment-side allusion-reading.
  The hidden-rule-inference family surfaced by search (Game of Hidden Rules,
  arXiv:2509.06213) is a different shape — rules inferred from environment
  feedback, not pointers read from alluded-to messages — and was left unregistered.
  **Update (2026-12-25, pass 5):** the training-side *adjacent* shape now
  exists — TTExplore (arXiv:2605.24828, full entry above) RL-trains a 7B
  thinker to infer implicit rules from interaction history (task-level
  scores as indirect rewards, one thinking node per trajectory; +14-19
  points over five embodied tasks). The mechanism stays
  feedback-inference — the Game-of-Hidden-Rules family, now with a
  training result — so pointer-following allusion-reading (the deciding
  rule lives in a message the request only alludes to) remains untrained
  in print.
  **Update (2026-12-30, pass 20):** the decision-theoretic form now exists —
  VERSA (arXiv:2612.45800, full entry above) maintains a version space of
  plausible execution rules (flow-matched posterior, rule-conditioned
  transitions), selects plans under a risk constraint, and decides "whether
  further information is worth acquiring before execution," with upper
  bounds on execution risk and the value of further information —
  StateAlign's retrieve/ask decision layer given a formal objective, in
  inference-time world-model machinery. The rules come from a posterior
  over evidence, not pointer-following reads, so environment-side
  allusion-reading stays untrained in print.
  **Update (2027-01-01, pass 27):** the deployment-scale nearest now
  exists — rubric-reward RL on expert-written professional tasks
  (arXiv:2612.49801, compact below) lifts pass rates on assignments whose
  "deciding detail" the request does not mention, with the trained model
  "more often act[ing] on the detail that should decide a case instead of
  mentioning it and moving on." The mechanism is unisolated
  (whole-assignment rubric rewards, judge-graded, vendor-self-reported),
  so pointer-following allusion-reading as a trained behavior stays
  unpublished — but the mention-vs-act gap our carrier tasks fail on now
  has a published RL-moved instance, in finance among other domains.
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
  still a local question. **Update (2026-12-25, pass 4):** RepoNavigator
  (arXiv:2512.20957) runs GRPO with a JSON-grammar-constrained decoder across a
  long-horizon reason-act-observe loop — but its task always requires a final
  answer, so there is no decline-to-act axis to delete. It neither tests nor
  contradicts the abstention-deletion finding, and it is consistent with our
  decision rule: abstention stays outside any decoder constraint.
- **Schema-rendering ablation still needed — now with a design template.**
  TSCG's numbers are single-author and catalog-size-driven; Notation Matters
  shows format swaps can backfire in multi-turn loops. Pass 2 strengthened the
  case and widened the design space: PA-Tool adds naming as a causal axis (up
  to +17%, misalignment errors -80%) and Action-Space Shaping adds factoring
  operators plus the training-coverage result. The right local test now spans
  JSON-schema vs. compiled text vs. enriched descriptions × varied naming ×
  varied factoring.
  **Update (2026-12-27, pass 11):** LeaveItOutBench (full entry above) adds
  absence semantics to the design space — explicit rule tables beat full
  prose documentation (+5.8/+6.7 on Qwen3-14B, under a pre-registered
  eight-point bar), so the description axis should span prose vs rule-table,
  and synthetic tool schemas should state omission semantics explicitly.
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
  2026-12-24); LoopTool registered (pass 4, 2026-12-25)** — APIGen now has a full
  entry, so the ToolRL/Tool-N1 data lineage is mapped end-to-end. LoopTool
  (arXiv:2511.09148), the neighbor this bullet previously named, now has a full entry
  above; its loop (capability probing → label verification → error-driven expansion)
  is the published form of our re-banding cycle. The pass-3 claim that it is the
  curated multi-turn source behind the effectiveness/efficiency paper's training set
  could not be verified from its abstract page — treat the linkage as unconfirmed.
- **Credit-assignment neighbor registered (2026-12-24), routed to the
  agentic-RL pass:** CrEST (arXiv:2608.13179, 2026) "anchors each sampled
  token's scalar advantage sign to verified rewards while incorporating dense
  magnitude signals from a privileged self-teacher," resolving credit via
  "turn-segmented verified advantages" and "entropy-gated self-teacher
  modulation"; on BFCL V3 and WildToolBench it "consistently outperforms both
  RL and distillation baselines." The privileged self-teacher needs a
  constraint ruling; the paper belongs with the credit-assignment cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md), not this note.
- **ToolSearcher registered compact (2026-12-25, pass 4):** RL for large-scale tool
  selection (arXiv:2609.30906, NeurIPS 2026) — "category-constrained tool
  discrimination," "event-level search modeling," and "trajectory-aligned credit
  allocation to provide fine-grained reward signals for different stages of the
  search-selection process." Marginal for our per-task named tools (catalog-scale
  search, ToolDerive's setting); the credit-allocation fragment routes to the
  credit-assignment cluster in [agentic-rl-methods.md](agentic-rl-methods.md).
- **ParaManager registered compact (2026-12-25, pass 5):** Agent-as-Tool
  orchestration (arXiv:2604.17009, 2026) — a "lightweight orchestrator" over a
  unified, protocol-normalized action space for agents and tools, trained
  SFT-then-RL to "an optimal balance among task success, protocol compliance,
  diversity, and reasoning efficiency." Diversity is a named RL objective —
  the third datapoint (with SPaRK and Diversity Over Frequency) that
  breadth/diversity is entering recipe objectives — but the setting
  (multi-agent orchestration, parallel subtask decomposition) and the SFT
  warm start do not transfer under FULLY-RL.
- **Observation/environment-supervision neighbors registered compact (2026-12-25,
  pass 6), routed to the architectures pass:** ActObs (arXiv:2609.20715, 2026)
  supervises the observation tokens already present in trajectories at
  initialization; after similar SFT, GRPO from ActObs "achieves higher pass@k
  at every evaluated sampling budget" than its action-only counterpart on
  Terminal-Bench 2.0 at Qwen3-4B, "retains more entropy during RL while
  requiring less policy movement," because action-only training "leaves a
  large residual observation gradient and degrades environment prediction
  below the base model" — SFT-stage, so no recipe transfer under FULLY-RL,
  but it is the mechanism evidence behind the observation-prediction
  auxiliary-loss substitute already registered in
  [small-model-capacity.md](small-model-capacity.md) (ECHO, arXiv:2605.24517).
  EnvRL (arXiv:2606.17680, 2026) is the RL-time member of the family —
  state-prediction and inverse-dynamics auxiliary objectives jointly
  optimized with GRPO from the agent's own interaction experience,
  "lifting Qwen-2.5-1.5B-Instruct from 72.8% to 77.4% on ALFWorld, and from
  56.8% to 67.0% on WebShop" — constraint-legal by construction (no teacher,
  no SFT). Both belong with the auxiliary-loss cluster there, not this note.
- **Guided-Structured Templates registered compact (2026-12-26, pass 7):**
  Structured reasoning templates for function-call generation (arXiv:2509.18076,
  2025; EMNLP 2025 Main) — analysis finding "free-form CoT is insufficient and
  sometimes counterproductive for structured function-calling tasks," plus
  curriculum-inspired structured templates guiding step-by-step call generation
  for "3-12% relative improvements" in tool-use error reduction across model
  series, with interpretability gains. A generation-side datapoint for the
  format cluster (TSCG/NLT/Notation Matters): structure beats free-form
  reasoning where output must parse, reinforcing the parser/format-pinning
  rule rather than adding a lever (our call format is fixed by the benchmark;
  zero-training, so constraint-legal if ever ablated). The prompt-template
  authoring angle routes to [prompt-optimization.md](prompt-optimization.md)'s
  system-prompt cluster.
- **Randomized Objectives registered compact (2026-12-26, pass 8), routed to
  the reward-design pass:** Using Reward Uncertainty to Induce Diverse
  Behaviour in Reinforcement Learning (arXiv:2606.03962, 2026; v2 2026-09) —
  diversity as "the rational response to uncertainty in the reward": replace
  the scalar reward with "a distribution over reward functions" under a
  non-linear objective over sets of actions, and "calibrated behavioural
  diversity emerges naturally, remains controllable through the reward
  function distribution, and is obtained without sacrificing expected
  reward"; entropy regularization and diversity bonuses are the named
  fragile alternatives ("heuristic metrics that can misalign policy
  rankings" — SPaRK's judge-scored rarity bonus sits in exactly that class).
  Instantiated in the "contextual bandit setting as commonly used in large
  language model (LLM) post-training" with LLM-reasoning experiments; no
  multi-turn, no tools, no partial credit. It is the objective-side theory
  for #E080-style breadth — diversity from reward uncertainty rather than a
  bolted-on bonus — so it belongs with the breadth-tied process-reward
  cluster in [reward-design.md](reward-design.md), not here.
- **ImpRIF registered compact (2026-12-26, pass 9):** Stronger Implicit
  Reasoning Leads to Better Complex Instruction Following
  (arXiv:2602.21228, 2026; ACL 2026 Main) — complex instructions with
  "implicit reasoning, intricate logical relations, and multi-constraint
  dependencies" are formalized as "verifiable reasoning graphs, enabling
  programmatic verification and graph-driven chain-of-thought reasoning";
  large-scale single- and multi-turn data is synthesized, fine-tuning uses
  graph reasoning, and RL is applied "to explicitly train models to reason
  along the graph," substantially outperforming base models on five
  complex-instruction benchmarks. A second training-side neighbor for the
  carrier gap (with TTExplore): implicit structure is trainable in print —
  but the implicitness is instruction-internal, "the latent reasoning
  structure embedded between the lines" of the request itself, not
  environment-side pointer-following, and there are no tools. Transferable
  fragment for carrier-task authoring: verifiable constraint graphs as the
  authoring formalism; the SFT stage does not transfer under FULLY-RL.
- **Feedback Is Not a Free Lunch registered compact (2026-12-26, pass 9),
  routed to the curriculum pass:** The Exploration Cost of Auxiliary
  Information in Agentic Algorithm Discovery (arXiv:2612.36306, 2026) — in
  a matched study of 15 algorithmic and engineering tasks, truthful
  auxiliary feedback beyond a score "improves the best-found score on some
  tasks but lowers it on others"; across five models on a data-center
  control task, the best sustained-feedback run "earns a lower score and
  tries fewer new ways of using information" than the best no-feedback
  run, and removing guidance "allows exploration to resume." An
  exploration cost of auxiliary information — the mechanism-level warning
  for the granted hint arm's dosage/withdrawal design (#E081) and its
  coupling with the breadth re-dose (#E080: sustained diagnostics may
  suppress exactly the alternative-seeking the re-dose pays for). Domain
  is program-writing agents with no tools or partial credit; belongs with
  the hint-dosage cluster in
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md), not here.
- **T-Lens registered compact (2026-12-27, pass 11):** Explainable Tool-Call
  Withholding Beyond Uncertainty (arXiv:2611.41747, 2026) — "uncertainty
  alone is insufficient to prevent many inappropriate calls"; T-Lens reads
  applicability (necessity/compatibility) and U-Space uncertainty from hidden
  states plus output entropy and "withholds inappropriate tool calls before
  they run," label- and training-free: it "stops 52% of inappropriate calls at
  a 5% false positive rate" on BFCL (vs "at most 37%" for label-free
  baselines), transferring to RelyToolBench and MetaTool. The inference-time
  restraint instrument beside ParamBench's probe-guided reranking —
  constraint-legal, no training change; kept compact here because the
  training-side restraint cluster lives in [reward-design.md](reward-design.md).
- **STIR registered compact (2026-12-27, pass 11), recovery cluster:**
  State-Guided Trajectory Intervention and Repair (arXiv:2612.26329, 2026) —
  in agentic RL, "all-failure groups provide no binary reward contrast and
  sparse-success groups offer few positive examples"; STIR uses structured
  execution evidence for "teacher diagnosis, checked sandbox reentry, and
  student-generated correction," replaces failed slots in sparse-success
  groups (sparse-only variant), and adds "shared-hint groups for all-zero
  groups" — a composition also relevant to the granted hint arm. Qwen3-14B
  reaches 20.4% SWE-bench Verified vs 17.0% for GRPO. The fifth
  recovery-family member (with TRIAL/Bench2Robust/FC-SWE/Fission-GRPO), but
  the diagnosis comes from a teacher model (ICRL-class constraint ruling) and
  it is 14B/SWE/binary-reward — recovery inside a 25-turn partial-credit
  agent at small scale stays unpublished.

- **SPADER registered compact (2026-12-27, pass 12):** Step-wise Peer
  Advantage with Diversity-Aware Exploration Rewards for Multi-Answer QA
  (arXiv:2606.00593, 2026; rev. v3 2026-10) — RL for long-horizon tool use
  where the task is discovering a comprehensive answer set: Step-wise Peer
  Advantage ("a critic-free step-level credit assignment mechanism that
  aligns parallel trajectories by decision step and estimates advantages
  from peer returns") plus "a diversity-aware exploration reward that
  promotes long-tail entity discovery by upweighting rare findings and
  downweighting redundant ones" (QAMPARI/Mintaka/WebQSP/QUEST: recall and F1
  over prompting, outcome-supervised RL, and step-level baselines). A new
  nearest for the breadth open — an on-policy reward-side breadth objective
  inside tool-use RL, SPaRK's rarity-first rule without the offline judge —
  but multi-answer search QA, not channel-breadth at
  4B/LoRA/partial-credit, and the step-credit half belongs with the
  peer-return cluster in [agentic-rl-methods.md](agentic-rl-methods.md),
  not here.

- **ReflectPO registered compact (2026-12-30, pass 19):** Reflection-Guided
  Policy Optimization for Long-Horizon LLM Agents (arXiv:2610.30933, 2026) —
  RL "for autonomous error recovery in long-horizon tasks" with two
  constraint-legal-in-shape mechanisms: Reflection-Guided Sampling "use[s]
  branch differences and repeated visits in interaction trajectories to
  construct hints for error recovery" (SPLICE-family continuation
  valuation over the policy's own rollouts — no teacher), and
  Tree-Structured Credit Assignment, which "organize[s] sampled
  trajectories into trees" and assigns "action-level credit using
  parent-child reward differences and recovery gains" (FC-SWE's active-set
  logic with an explicit recovery term), across "two long-horizon tool-use
  benchmarks." A new recovery-family member (with
  TRIAL/Bench2Robust/FC-SWE/Fission-GRPO/STIR/MMHealAgent), kept compact
  here because the tree-credit half belongs with the continuation-valuation
  and active-set clusters in
  [agentic-rl-methods.md](agentic-rl-methods.md); model scale,
  LoRA-vs-full, and reward shape are unstated in the abstract, and the full
  text is unread.

- **Tell Only What You Know registered compact (2026-12-30, pass 20),
  recovery cluster:** An Empirical Study of How Coding-Agent Harnesses
  Report Interrupted Tool Calls (arXiv:2612.46686, 2026) — when "a stop,
  crash, or timeout interrupts a call" with side effects, "the resumed
  model initially sees only what the execution harness recorded," and
  "what happened, what the harness knows, and what it reports can diverge";
  a harness that "drops the call or asserts failure without evidence"
  steers the model to "repeat the action or mislead the user." The
  principle: "a harness should retain every started call in history and
  report what it knows, no more and no less." An automated interruption
  testbed finds "15 coding harnesses (16 versions) violate this principle
  in 144 of 226 tested scenarios, most often overstating what they know" —
  interrupted commands "often keep running, yet harnesses discard started
  calls during recovery or emit generic failure or cancellation errors
  without checking state." A minimal fix — "preserves call records through
  recovery and replaces unsupported errors with stop and crash messages
  that report unknown outcomes and advise checking state" — "cuts repeats
  from 203/315 to 11/314" across five harnesses and five model families.
  Kept compact because it is harness/observation-side with no training
  content and a coding-agent domain: the fragment is the response-rendering
  rule for the empty-success misread family — after ambiguous outcomes,
  state what is known and unknown (the make-failure-legible rule already
  registered via ToolRLA's runtime validation and ProgAgent's explicit
  error semantics) — which prices our repeat-after-failure flailing as
  partly an observation-side artifact and gives the mock world a concrete
  rule for interrupted-call responses; the training-side recovery cluster
  (TRIAL, Fission-GRPO) is unchanged.

- **RelShield registered compact (2026-12-30, pass 20),
  restraint/environment cluster:** Maximally Permissive Shields for
  Tool-Using Agents over Relational Data (arXiv:2612.45692, 2026; ICLR
  2027) — tool agents "must still satisfy standing requirements over the
  data they modify," and guardrails enforcing specs "over simplified views
  of application state ... can cause guardrails to permit unsafe calls or
  unnecessarily block safe ones." RelShield synthesizes restrictions from
  "a first-order safety requirement over the underlying relational
  application state, together with tool specifications, legal initial
  states, and uncontrollable environment actions": shield synthesis is
  "undecidable in this relational setting," with "a general sound symbolic
  synthesis procedure" and a sound-and-complete method for instances
  "whose reachable safe states have bounded size"; under a fixed budget it
  "successfully synthesizes the maximally permissive shield for 97.6% of
  instances," and "for 40.0% of solved instances, RelShield proves that no
  additional shield restrictions are needed, certifying that the
  environment itself enforces compliance." An LLM baseline's shields "fail
  to match those produced by RelShield on more than a quarter of
  instances." Kept compact because it is inference-time formal methods
  with no training content and our eval interface is fixed: the
  transferable fragment is tool-surface-design — where a constraint should
  live (relational environment vs policy behavior; the 40%
  environment-enforced-compliance result is the environment-side pole of
  our restraint axis, the mock-world form of designing update semantics so
  the wrong call cannot silently succeed), plus the maximally-permissive
  principle (block only what the requirement forbids — the environment-side
  twin of the decoder-side abstention-preservation ruling).

- **R2IF registered compact (2027-01-01, pass 25):** Aligning Reasoning with
  Decisions via Composite Rewards for Interpretable LLM Function Calling
  (arXiv:2604.20316, 2026; v2 2026-06) — a composite reward integrating
  "format/correctness constraints, Chain-of-Thought Effectiveness Reward
  (CER), and Specification-Modification-Value (SMV) reward, optimized via
  GRPO," reporting up to +34.62% over baselines (Llama3.2-3B on BFCL) with
  "positive Average CoT Effectiveness (0.05)." Kept compact because the
  granularity cluster already maps the decomposition space (ToolRL's
  type/scale/granularity sweep, ToolRLA's multiplicative ablation, CM2's
  assignment/criteria axes): the new fragments are the reasoning-alignment
  components — CER scores the CoT's effectiveness and SMV prices
  specification-following state modification — but the abstract leaves both
  components' computation unstated (model-judged vs executable is
  undecidable from the page), the eval is single-turn BFCL/ACEBench, and
  the full text is unread. A candidate datapoint for the
  additive-vs-multiplicative-vs-gated ablation only if the components
  verify executable.

- **What Expert Tasks Teach Inkling registered compact (2027-01-01, pass
  27), carrier cluster:** What Expert Tasks Teach Inkling: Reinforcement
  Learning for Professional Work (arXiv:2612.49801, 2026) — "professional
  work often turns on a detail that the request does not mention, such as
  a line in a patient's chart that makes a routine discharge unsafe"; an
  open-weight model (Inkling 2 Small, scale unstated) is post-trained with
  RL on 3,874 expert-written tasks — one model each for healthcare,
  finance, and law and one for tax and accounting — "with the reward
  computed from each task's expert rubric." On Dayjob, a benchmark of long
  workplace assignments where an attempt passes at ≥95% of its task's
  criteria, pass rates rise from 10.1% to 37.2% (healthcare), 14.0% to
  24.8% (finance), 2.0% to 11.0% (law), and 1.2% to 6.4% (tax); "tools,
  time limit, and criterion judge all differ from training"; and in both
  healthcare and finance "the trained model also more often acts on the
  detail that should decide a case instead of mentioning it and moving
  on." Kept compact for three reasons: vendor-self-reported on the
  authors' own model family and benchmark (the evidence-class caveat the
  app-as-gym Inkling entry already carries in
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md)),
  judge-graded rubric rewards rather than executable assertions, and no
  formats/parsers/schema-conditioning content — the Dayjob benchmark half
  routes to the benchmarks pass. Two fragments are on-lens. (a) The
  act-on-the-detail finding is the carrier gap's first deployment-scale RL
  datapoint: the decisive detail is environment-resident and
  request-unstated, and mention-and-move-on versus act-and-decide is the
  decision-side sibling of our empty-success misread — moved by training,
  with finance among the measured domains. It is not pointer-following
  isolation (whole-assignment rubric rewards, no allusion-reading
  mechanism split), so the dated open stands with a nearer neighbor.
  (b) Gains holding while "tools ... differ from training" is an
  interface-generalization datapoint for the schema-coverage cluster:
  Action-Space Shaping's rule says training repairs a variant only when it
  appears in training data — this is the complementary direction,
  rubric-RL gains surviving an eval-side tool change.

- **Pass-4 remainder (2026-12-25) — searched, not found:** any RL training of
  environment-side allusion-reading; any breadth/exploration reward specific to
  tool-channel diversity in agentic RL (the reward-design menu is step/state-level
  and domain-generic); any interruption-recovery study inside a partial-credit
  multi-turn agent at small scale; fresh December 2026 tool-calling training
  postings beyond TRIAL (2612.23508) and TIO (2612.35696).
- **Pass-5 remainder (2026-12-25, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest now SPaRK: 8B offline, judge-scored; DoF: VLM,
  entropy-regularized); RL training of pointer-following allusion-reading
  (nearest now TTExplore: feedback-inference); any breadth mechanism tied
  to retention across stage transitions; interruption-recovery inside a
  partial-credit multi-turn agent at small scale (FC-SWE is binary-reward
  SWE; TRIAL's model scales still unread). EGPO (2612.12533) and FC-SWE
  (2610.07898) supply adjacent implementation evidence for the open
  SCPO/DARS step-credit loop question — routed to the reward-design pass.
  Searched and left unregistered: SINKFLEX-RL (arXiv:2608.10357 —
  training-systems/attention-kernel paper, off-lens for formats, parsers,
  and reward design).
- **Pass-6 remainder (2026-12-25, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (nearest
  now AOVO: data-centric, visual domain; SPaRK/DoF stay the reward-side
  nearest); RL training of pointer-following allusion-reading (TTExplore
  remains nearest — feedback-inference, not pointer-following); any breadth
  mechanism tied to retention across stage transitions; interruption-recovery
  inside a partial-credit multi-turn agent at small scale (TRIAL's model
  scales still unread).
- **Pass-7 remainder (2026-12-26, morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (nearest
  unchanged from pass 6: AOVO/SPaRK/DoF); RL training of pointer-following
  allusion-reading (TTExplore remains nearest); any breadth mechanism tied to
  retention across stage transitions; interruption- or execution-error
  recovery inside a partial-credit multi-turn agent at small scale —
  Fission-GRPO (arXiv:2601.15625, full entry above) is now the nearest
  published instance (Qwen3-8B, BFCL v4 Multi-Turn / τ-bench, execution
  errors, binary checking), and TRIAL's model scales remain unread. Searched
  and left unregistered: MSFC (arXiv:2612.20687 — inference-time
  utility-aware reranking of retrieved in-context demonstrations for
  single-turn function calling; no demonstration-retrieval component exists
  in our pipeline, and its utility-vs-similarity selection fragment is noted
  for ICRL's pending demonstration ruling rather than adopted). MT-GRPO
  (arXiv:2604.02869) and the outcome-reward checking theory (arXiv:2612.40924)
  surfaced again in search and are already cross-registered in
  [agentic-rl-methods.md](agentic-rl-methods.md) and
  [reward-design.md](reward-design.md) — not re-added.
- **Pass-8 remainder (2026-12-26, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 7: AOVO/SPaRK/DoF; TAO-RL's post-tool-call
  entropy amplification is token-level credit shaping, not a breadth
  objective; Randomized Objectives, compact above, is the objective-side
  theory but bandit/reasoning-only); RL training of pointer-following
  allusion-reading (TTExplore remains nearest — feedback-inference, not
  pointer-following); any breadth mechanism tied to retention across stage
  transitions; interruption- or execution-error recovery inside a
  partial-credit multi-turn agent at small scale (Fission-GRPO remains the
  nearest published instance; TRIAL's model scales still unread). Searched
  and left unregistered: ToolVerse (arXiv:2607.15660 — ~4,500-tool
  environment suite built from ~400 real-world MCPs, a graph-unlocking
  long-horizon task sampler, and a turn-aware relative-advantage credit
  algorithm; the environment suite routes to the synthetic-data pass and
  the credit algorithm to the agentic-rl pass — neither is a
  formats/parsers/schema/reward-granularity item for this note).
- **Pass-9 remainder (2026-12-26, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 8: AOVO/SPaRK/DoF; Randomized Objectives
  remains bandit/reasoning-only); RL training of pointer-following
  allusion-reading (ImpRIF, compact above, is the new nearest —
  instruction-internal, not pointer-following; TTExplore stays the
  environment-side nearest); any breadth mechanism tied to retention
  across stage transitions; interruption- or execution-error recovery
  inside a partial-credit multi-turn agent at small scale (Fission-GRPO
  remains the nearest published instance; TRIAL's model scales still
  unread). Searched and left unregistered: the agentic-RL landscape survey
  (arXiv:2509.02547) and the credit-assignment survey (arXiv:2604.09459)
  surfaced again and are already cross-registered in
  [agentic-rl-methods.md](agentic-rl-methods.md); an in-context-RL
  generalization study (arXiv:2612.32402) and a world-model-reading
  paper (arXiv:2611.34656) are off-lens for formats, parsers, schema
  conditioning, and reward granularity.
- **Pass-10 remainder (2026-12-27, early morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (nearest
  unchanged from pass 9: AOVO/SPaRK/DoF; Randomized Objectives remains
  bandit/reasoning-only); RL training of pointer-following allusion-reading
  (ImpRIF remains nearest — instruction-internal, not pointer-following;
  TTExplore stays the environment-side nearest); any breadth mechanism tied
  to retention across stage transitions; interruption- or execution-error
  recovery inside a partial-credit multi-turn agent at small scale
  (Fission-GRPO remains the nearest published instance; TRIAL's model scales
  still unread). Searched and left unregistered (both abstract pages fetched
  2026-12-27): Reward as An Agent (arXiv:2606.19990, 2026 —
  embodied-world-model RL; its DynDiff-GRPO "explicitly expands action-space
  exploration" with reward hacking held at bay by an agentic verifier, a
  breadth-objective datapoint for the diversification menu in
  [reward-design.md](reward-design.md), but no tools/formats/schema content)
  and Hydra (arXiv:2612.35149, 2026 — asynchronous multi-agent RL systems
  for web-research agents from a 321B GLM-5.3-Flash base; the
  tied-rollout-group filtering fragment routes to the async-RL cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md) and the GLM-lineage recipe
  datapoint to [glm-qwen-recipes.md](glm-qwen-recipes.md) — systems scale,
  nothing here for formats/parsers/schemas/reward granularity).
- **Pass-11 remainder (2026-12-27, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  targeted diversity sweep of recent arXiv listings for "tool
  diversity"/"diverse tool use" surfaced no new objective-design paper;
  nearest unchanged from pass 10: AOVO/SPaRK/DoF; Randomized Objectives
  stays bandit/reasoning-only); RL training of pointer-following
  allusion-reading (ImpRIF/TTExplore remain nearest); any breadth mechanism
  tied to retention across stage transitions; interruption- or
  execution-error recovery inside a partial-credit multi-turn agent at small
  scale (STIR, compact above, is the new nearest but teacher-diagnosis-based;
  Fission-GRPO stays the nearest RL-native instance; TRIAL's model scales
  still unread). Searched and left unregistered with routing reasons: GEMTA
  (arXiv:2612.24136 — manifold-geometry-modulated turn-level advantages for
  multi-turn tool use; belongs with the credit-assignment cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md)), ECHO (arXiv:2610.16027 —
  responsibility-aware credit assignment at 4B/8B tool-use scale with a
  frozen judge; same cluster, same constraint ruling), MORL
  (arXiv:2612.24687 — multi-orchestration RL over per-orchestration GRPO
  groups with D-UCB selection; harness/orchestration diversity routes to the
  synthetic-data pass), the on-policy-distillation gradient-concentration
  analysis (arXiv:2612.40441 — top 5% of tokens by gradient norm carry over
  90% of the net projection; routes to the distillation pass), ALET
  (arXiv:2612.39880 — Turkish function-calling eval built on paired
  uncertainty and repeat variability; routes to the benchmarks pass), the
  cross-agent pass_X@k estimator (arXiv:2611.08666 — debugger-vs-bash SWE
  agents; its unbiased cross-agent pass@k routes to the benchmarks pass),
  CCTU (arXiv:2603.15309 — tool use under twelve explicit constraint
  categories with step-level validation, no model above 20% under strict
  adherence; a benchmarks-pass item), and SchemaShield-Lite
  (arXiv:2610.23342 — training-free validation-and-repair for interface
  drift; our eval interface is fixed, and the runtime-validation fragment is
  already registered via ToolRLA). The on-the-job tool-use learning
  measurement (arXiv:2612.28037) surfaced again and is already
  cross-registered in [small-model-capacity.md](small-model-capacity.md) —
  not re-added; likewise TRIAL, TIO, TRUST, ARG, CreditBench, FOLIA, DFAR,
  and InScribe.

- **Pass-12 remainder (2026-12-27, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (SPADER, compact above, is the new nearest — on-policy reward-side breadth
  in tool-use RL, multi-answer search QA; AOVO/SPaRK/DoF stay the
  conditioning/reward-side nearest); RL training of pointer-following
  allusion-reading (ImpRIF/TTExplore remain nearest; StateAlign trains the
  state-conditioned execute/ask/retrieve/decline decision layer above the
  reading, not the reading itself); any breadth mechanism tied to retention
  across stage transitions; interruption- or execution-error recovery inside
  a partial-credit multi-turn agent at small scale (Fission-GRPO stays the
  nearest RL-native instance; StateAlign's post-tool-error recovery is a
  behavioral analysis at accuracy-reward scale; TRIAL's model scales still
  unread). Searched and left unregistered with routing reasons: DuplexOne
  (arXiv:2612.40869 — 9.5B full-duplex speech+GUI unification, SFT-first; no
  formats/parsers/schema/reward-granularity content), Help Is Not Always a
  Cost (arXiv:2612.01473 — difficulty-conditioned expert-delegation shaping
  with online own-solve-rate difficulty; the EAPO/ALP conditioning rule
  re-instantiated on the delegation axis at single-turn reasoning scale,
  nothing new for this note's clusters), ReAgent (arXiv:2612.02795 —
  teacher-corrected QLoRA self-healing for open-weight tool-calling agents;
  the repair is SFT-based and the failure taxonomy is already registered via
  ToolMaster/ToolRLA), PRIOR (arXiv:2611.33648 — pre-call-reasoning
  properties of SFT data and tool-use retention under RL; premise requires
  an SFT stage FULLY-RL does not have), ST-DAG (arXiv:2612.21412 — verified
  state-transition DAG caching for agentic RL rollouts; rollout infra,
  routes to the async-RL cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md)), Proximal Actor-Critic
  (arXiv:2612.10857 — critic-based fine-grained credit assignment for
  multi-turn tool use; same cluster), CoTaP (arXiv:2612.09415 — tool-library
  and policy co-evolution inside one RL run, medical VLM; the
  environment-evolution half routes to
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md)
  beside ArtRL), and MaxSail (arXiv:2612.12367 — withdrawn by arXiv for
  unverifiable authorship; excluded on that basis). StateForge
  (arXiv:2611.38108), GEMTA (arXiv:2612.24136), InScribe (arXiv:2612.30546),
  DFAR (arXiv:2612.31885), MORL (arXiv:2612.24687), Harness Scaling
  (arXiv:2610.29458), TRUST (arXiv:2606.06976), and AnyTool-Agent
  (arXiv:2612.12533) surfaced again and are already registered here or
  cross-registered elsewhere — not re-added.

- **Pass-13 remainder (2026-12-28, morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 12: SPADER on the reward side in tool-use
  RL; AOVO/SPaRK/DoF stay the conditioning/reward-side nearest); RL
  training of pointer-following allusion-reading (ImpRIF/TTExplore remain
  nearest; StateAlign's decision layer stays above the reading); any
  breadth mechanism tied to retention across stage transitions;
  interruption- or execution-error recovery inside a partial-credit
  multi-turn agent at small scale (Fission-GRPO remains the nearest
  RL-native instance; TRIAL's model scales still unread). Searched and
  left unregistered with routing reasons: CARTER (arXiv:2612.16930, 2026 —
  capability-aware tool-efficiency RL for visual reasoning: the
  pre-generation hidden-state tool-necessity probe is ParamBench/T-Lens
  re-instantiated as training-time guidance allocation, and its
  correctness-conditioned adherence and lowest-observed-cost reference
  advantages sit in the EAPO/OTC-PO efficiency-penalty family — the mirror
  direction of our breadth collapse; the training-side restraint cluster
  lives in [reward-design.md](reward-design.md)), PaRe (arXiv:2612.07066,
  2026 — Pareto-frontier snapshot resampling for agent RL at Qwen3-4B;
  rollout allocation and state-restore credit, the resampling/snapshot
  cluster in [agentic-rl-methods.md](agentic-rl-methods.md)), Tool-to-Self
  (arXiv:2611.28564, 2026 — visual tools internalized as annealable RL
  scaffolds via privileged on-policy self-distillation from tool
  observations; the constraint-relevant half routes to the OPSD family in
  [distillation-and-warm-start.md](distillation-and-warm-start.md)),
  REINFORCE-K (arXiv:2612.27713, 2026 — KL-regularized importance sampling
  for stable asynchronous RL on long-horizon tool-calling agents; async-RL
  cluster in [agentic-rl-methods.md](agentic-rl-methods.md)), and SkipStop
  (arXiv:2612.25461, 2026 — self-distilled when-to-think stopping times
  trained partly on function calling; the when-to-think cluster in
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md)). Further
  off-lens finds (Closed-Book Thinking KV-read protocol arXiv:2612.28085,
  Learned Safety Games runtime enforcement arXiv:2612.23339, MedPACT
  observation credit arXiv:2611.33777, PBPT population-based post-training
  arXiv:2611.29014, RISE structured-environment scaling arXiv:2611.19871,
  and the robot/GUI/EDA-domain systems papers) stay off-lens for formats,
  parsers, schema conditioning, and reward granularity. When the Loop
  Closes (arXiv:2612.11854), State-Verified RL (arXiv:2611.30559),
  SYNTHAGENT (arXiv:2601.22511), MORL (arXiv:2612.24687), DFAR
  (arXiv:2612.31885), FOLIA (arXiv:2612.28717), GEMTA
  (arXiv:2612.24136), InScribe (arXiv:2612.30546), AnyTool-Agent
  (arXiv:2612.12533), DuplexOne (arXiv:2612.40869), ReAgent
  (arXiv:2612.02795), PRIOR (arXiv:2611.33648), ST-DAG
  (arXiv:2612.21412), Proximal Actor-Critic (arXiv:2612.10857), and
  MaxSail (arXiv:2612.12367, withdrawn) surfaced again and are already
  registered, cross-registered, or routed with reasons in earlier pass
  remainders — not re-added.

- **Pass-14 remainder (2026-12-28, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 13: SPADER on the reward side in tool-use
  RL; AOVO/SPaRK/DoF stay the conditioning/reward-side nearest); RL
  training of pointer-following allusion-reading (ImpRIF/TTExplore remain
  nearest; two fresh eval-side carrier benchmarks in other domains —
  VibeLifeBench, arXiv:2608.10875, and MolDesignBench, arXiv:2609.27349 —
  score the shape without training it); any breadth mechanism tied to
  retention across stage transitions; interruption- or execution-error
  recovery inside a partial-credit multi-turn agent at small scale
  (Fission-GRPO remains the nearest RL-native instance; TRIAL's model
  scales still unread). Searched and left unregistered with routing
  reasons: Agent-Reflex (arXiv:2610.17953, 2026 — reflection-and-recovery
  training under noisy tool feedback: grounded tool-feedback perturbations
  injected into environment scaling, success-failure pair mining, then
  ReSFT plus ORPO (agentic RL with reflection-guided on-policy
  distillation) at Qwen3-8B; a sixth recovery-family neighbor, but its
  core stages are SFT + distillation — the constraint-banned halves — and
  its fragments duplicate the TRIAL/Fission-GRPO/STIR family already
  registered), TaoLive HAT (arXiv:2608.15763, 2026 — harness-aware
  training for a deployed compact digital-avatar agent: compact models
  "overfit to fixed Harness configurations", and harness-state
  augmentation applies task-preserving transformations to tool schemas,
  skills, and prompts, with HSA-RL improving robustness to changing
  harnesses; the schema-transform half is the interface cluster's
  randomization arm beside CIPR's consistency objective, but the recipe is
  SFT + on-policy distillation in an industry tech report), SVRL
  (arXiv:2609.08025, 2026; ECCV 2026 — RL-only multimodal
  self-verification with a search-aware penalty and a query-diversity
  reward at Qwen-2.5-VL-7B; a breadth-objective datapoint in
  search-query space, visual domain — the breadth menu lives in
  [reward-design.md](reward-design.md) and the channel-breadth nearest is
  unchanged), AgentMercury (arXiv:2608.20634, 2026 — world-first
  synthesis of 4,783 executable business-scenario environments with
  cross-service invariants, lifting Qwen3.5-4B on enterprise workflows;
  the world-first authoring axis routes to the synthetic-data pass),
  DELVE (arXiv:2612.23555, 2026 — medical model-tool arbitration with
  Keep/Refine/Override/Abstain decisions; the abstain fragment routes to
  the restraint cluster in [reward-design.md](reward-design.md)), and
  VibeLifeBench (arXiv:2608.10875, 2026 — 200 multi-week life-assistant
  tasks over 22 mock services where "many constraints are never stated
  outright" and world changes are silent; a second implicit-constraint
  carrier benchmark, eval-only — routes to the benchmarks pass). Further
  off-lens finds stay unregistered: TOUMAII (arXiv:2611.26722 — 4.5M-pair
  tool-calling preference dataset for DPO, the constraint-banned
  preference-tuning pole), DM-Call (arXiv:2611.10977 — inference-time
  decision-model verification with cumulative feedback; the
  runtime-validation fragment is already registered via ToolRLA),
  ReelBranch (arXiv:2612.29305), TurboRUA (arXiv:2612.21840), Revisit
  with Evidence (arXiv:2611.37026), RoboHarness-RL (arXiv:2611.32016),
  MedUIGym (arXiv:2611.30983), SiliconGym (arXiv:2611.25658), ZeroVLN
  (arXiv:2611.26414), Mosaic (arXiv:2609.39363), MIRA
  (arXiv:2608.10827), MAI-Gym (arXiv:2610.20939), AgentSafeEvo
  (arXiv:2610.19422), the depth-pruning capability-damage study
  (arXiv:2611.00877), and the robot/video/GUI/EDA/memory systems papers
  — off-lens for formats, parsers, schema conditioning, and reward
  granularity. DuplexOne (arXiv:2612.40869), Closed-Book Thinking
  (arXiv:2612.28085), REINFORCE-K (arXiv:2612.27713), GEMTA
  (arXiv:2612.24136), Learned Safety Games (arXiv:2612.23339), ST-DAG
  (arXiv:2612.21412), CARTER (arXiv:2612.16930), MaxSail
  (arXiv:2612.12367, withdrawn), Proximal Actor-Critic
  (arXiv:2612.10857), FOLIA (arXiv:2612.28717), MORL (arXiv:2612.24687),
  Nanbeige4.3-3B (arXiv:2612.22025), PRIOR (arXiv:2611.33648), MedPACT
  (arXiv:2611.33777), StateForge (arXiv:2611.38108), State-Verified RL
  (arXiv:2611.30559), MSFC (arXiv:2612.20687), SkipStop
  (arXiv:2612.25461), ALET (arXiv:2612.39880), TIO (arXiv:2612.35696),
  LeaveItOutBench (arXiv:2611.41768), T-Lens (arXiv:2611.41747), ARG
  (arXiv:2612.11646), the OPD gradient analysis (arXiv:2612.40441), and
  the on-the-job learning measurement (arXiv:2612.28037) surfaced again
  and are already registered, cross-registered, or routed with reasons in
  earlier pass remainders — not re-added.

- **Pass-15 remainder (2026-12-28, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 14: SPADER on the reward side in tool-use
  RL; AOVO/SPaRK/DoF stay the conditioning/reward-side nearest); RL
  training of pointer-following allusion-reading (ImpRIF/TTExplore remain
  nearest); any breadth mechanism tied to retention across stage
  transitions; interruption- or execution-error recovery inside a
  partial-credit multi-turn agent at small scale (Fission-GRPO remains the
  nearest RL-native instance; TRIAL's model scales still unread).
  Searched and left unregistered with routing reasons: SLCA-GRPO
  (arXiv:2609.29050, 2026 — segment-locked credit assignment for
  tool-calling RL: GRPO's homogeneous trajectory-level advantage lets
  "gradient noise from summary generation leak into tool-decision tokens,"
  so SLCA decouples advantage estimation at the structural segment level
  within one rollout group and routes "execution advantages to tool tokens
  and preference advantages to summary tokens," with a Schema-Guided LLM
  Simulator as training infra; on a 7B backbone +2.53 in-domain, +1.36
  BFCL, +9.15 τ²-Bench over GRPO/ToolPO/RLTR at matched budgets with
  reduced tool redundancy; the tool-token credit-geometry fragment belongs
  with the credit-assignment cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md), beside EGPO's centered
  action scores — full entry there, not here), IAPO (arXiv:2608.24588,
  2026; rev. v3 2026-12-12 — influence-aware credit for multi-turn
  service agents: each rollout becomes "a typed influence-dependency graph
  over trainable agent actions, with user and tool observations serving as
  evidence," and support-use/failed-use structure becomes routing weights
  that redistribute the same trajectory-level advantage; Qwen3-4B/8B
  across τ²-Bench, UserBench, AgentChangeBench, and BFCL-v4 Multi-Turn —
  same cluster, same routing; its unfolding-goal/user-clarification
  framing touches the carrier gap's user side without training
  allusion-reading), Thinkingbox (arXiv:2608.19741, 2026; rev. v5 —
  sandbox and benchmark for agents in stateful business workflows: 507
  policy-conditioned tasks scored by "task-specific executable checks"
  over "terminal backend state," with steep pass@1→pass^20 reliability
  drops (Claude Opus 5 66.50→47.53; Kimi-K3 57.37→17.60) and failed
  trials often "terminate cleanly after valid state-changing actions," so
  response- or tool-call-level signals poorly proxy end-to-end completion;
  the nearest published benchmark twin of our finance-workflow shape and
  a reliability datapoint for the paired-blocks discipline — routes to the
  benchmarks pass, with its released RL-framework integration noted for
  the environment cluster), MADS (arXiv:2610.12757, 2026 — multi-agent
  dialog simulation injecting adversarial, failure-prone conversation
  trajectories for function calling, 1,095 conversations ~66%
  failure-prone, trained SFT+RLVR; the non-cooperative-user slice is
  already mapped here via UserRL and the user-dynamics entry, and the
  pipeline is SFT-first), IFFC (arXiv:2608.22472, 2026 — decouples
  function-calling logic from the primary LLM into a dedicated smaller
  instruction-following model, outperforming native and prompt-based
  function calling; an inference-time format-decoupling datapoint beside
  NLT, but our call format and parser are fixed by the benchmark), DiPO
  (arXiv:2604.13902, 2026; rev. v2 2026-12-11 — perplexity-disentangled
  exploration/exploitation subspaces with bidirectional reward allocation,
  evaluated on math and function calling; a sample-space banding variant
  for the zero-variance cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md), not a breadth
  objective), AutoPyVerifier (arXiv:2604.22937, 2026 — LLM-synthesized
  compact executable verifier sets refined by DAG search, improving
  target-objective prediction by up to 55.0 F1 over initial
  LLM-generated verifier sets; verifier synthesis routes to the verifier
  cluster in
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md)),
  OPHD (arXiv:2612.08251, 2026 — off-policy hindsight distillation inside
  a single GRPO run: the student replays the teacher's batches with
  importance weighting while a frozen look-ahead teacher scores every
  token, +8.5 τ²-bench multi-turn tool use over GRPO at Qwen3-8B in
  mixed-domain training; a dense-signal family member the distillation
  passes have not registered — routed lead for
  [distillation-and-warm-start.md](distillation-and-warm-start.md), whose
  constraint ruling it needs), Decision-Process Cards (arXiv:2612.27947,
  2026 — a tiered reporting standard for RL claims: state/belief, action
  granularity, reward and cost source, support assumptions; reporting
  methodology, routes to the benchmarks pass), and the adversarial
  function-call augmentation study (arXiv:2601.19122, 2026 — an RL-trained
  query model generates adversarial queries against a function-call model
  in an alternating zero-sum game; weakness-targeted task authoring routes
  to the synthetic-data pass). Further off-lens finds stay unregistered:
  PyRUA-Coder (arXiv:2612.17172 — code-as-action representation for robot
  use, 27B), Agent-Guided RL for robot policies (arXiv:2612.38679),
  WholeSight (arXiv:2612.24837), LingSante-3.1-flash (arXiv:2612.16318),
  EviPilot (arXiv:2612.05163), VAI-1.3 (arXiv:2612.05507), REDSearcher
  (arXiv:2602.14234), GraphDancer (arXiv:2602.02518), MAS-Orchestra
  (arXiv:2601.14652), PaperGuide (arXiv:2601.12988), Apriel-Reasoner
  (arXiv:2604.02007 — multi-domain RL recipe with function calling in the
  mix; a frontier-recipes-adjacent datapoint), the tool-cloning ecosystem
  audit (arXiv:2605.09817), and When Actions Teach You to Think
  (arXiv:2512.11277) — off-lens for formats, parsers, schema conditioning,
  and reward granularity. InScribe (arXiv:2612.30546), SkipStop
  (arXiv:2612.25461), FOLIA (arXiv:2612.28717), STIR (arXiv:2612.26329),
  AnyTool-Agent (arXiv:2612.12533), When the Loop Closes
  (arXiv:2612.11854), CoTaP (arXiv:2612.09415), PaRe (arXiv:2612.07066),
  the checking-evidence bound (arXiv:2612.40924), CreditBench
  (arXiv:2612.35807), ReelBranch (arXiv:2612.29305), MaxSail
  (arXiv:2612.12367, withdrawn), Bench2Robust (arXiv:2608.11977), CIPR
  (arXiv:2610.20576), ECHO (arXiv:2610.16027), TRUST (arXiv:2606.06976),
  CCTU (arXiv:2603.15309), SYNTHAGENT (arXiv:2601.22511), and the
  cross-agent pass_X@k estimator (arXiv:2611.08666) surfaced again and are
  already registered, cross-registered, or routed with reasons in earlier
  pass remainders — not re-added.

- **Pass-16 remainder (2026-12-29, morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (a targeted breadth/diversity sweep returned only registered or off-lens
  items; nearest unchanged from pass 15: SPADER on the reward side in
  tool-use RL; AOVO/SPaRK/DoF stay the conditioning/reward-side nearest);
  RL training of pointer-following allusion-reading (ImpRIF/TTExplore remain
  nearest; Strategy of Inquiry, arXiv:2612.10285, trains the user-side
  ask-clarification half on tax-filing conversations via SFT — the
  environment-side reading gap stands); any breadth mechanism tied to
  retention across stage transitions; interruption- or execution-error
  recovery inside a partial-credit multi-turn agent at small scale
  (Fission-GRPO remains the nearest RL-native instance; MMHealAgent, now
  registered above, is multimodal self-distillation; TRIAL's model scales
  still unread). Searched and left unregistered with routing reasons: Tool
  Marks (arXiv:2612.43650 — stylistic attribution of distilled students
  through their tool-call style; an audit/provenance paper for the
  distillation passes, no training content), ALSW (arXiv:2612.38889 —
  resource-allocation benchmark scoring correct answers against tiered
  call/token budgets, finding no model's tool use beats its own tool-free
  answers under the default penalty; the when-to-call eval axis ParamBench
  and T-Lens already carry — routes to the benchmarks pass), Same Agent,
  Different Conclusion (arXiv:2612.34839 — recovery-method rankings flip on
  whether retry calls count against exact-match scoring; our assertion-based
  partial credit does not count calls — routes to the benchmarks pass),
  BRIT (arXiv:2612.32892 — post-hoc filtering provably lightens the
  complexity tail of generated tool-calling data, a caution for our
  solver-band filtering — routes to the synthetic-data pass), SpillKV
  (arXiv:2612.24831 — write-time recoverable forgetting that keeps
  "implicit constraints that would otherwise go unsearched" on GDN+GQA
  hybrids; routes to the architectures pass's GDN cluster), StrucTab-R1
  (arXiv:2612.44086 — multi-table schema-graph reasoning, SFT+RL,
  off-lens), PAP-ACE (arXiv:2612.35059 — training-free intra-round early
  stopping for search agents; the thinking-budget axis in
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md)), Branch where
  it Matters (arXiv:2612.30423 — adaptive beam search over agentic
  trajectories; inference-time scaling, off-lens), Web2LongTraj
  (arXiv:2612.29491 — mined long-horizon trajectory corpus for
  mid-training; routes to the synthetic-data pass), HyperCLOVA X Omni
  (arXiv:2612.43893 — multimodal agent tech report, off-lineage), and the
  3D program-repair evaluator-leakage study (arXiv:2612.36324 — verifier
  isolation and abstention fragility under GRPO; the verifier cluster in
  [reward-design.md](reward-design.md)). Already registered or
  cross-registered and not re-added: the checking-evidence bound
  (2612.40924), the OPD gradient analysis (2612.40441), ALET (2612.39880),
  the user-dynamics paper (2612.36176), DuplexOne (2612.40869), TRIAL
  (2612.23508), CreditBench (2612.35807), DFAR (2612.31885), InScribe
  (2612.30546), FOLIA (2612.28717), ECHO (2610.16027), MORL (2612.24687),
  GEMTA (2612.24136), STIR (2612.26329), ReelBranch (2612.29305),
  Nanbeige4.3-3B (2612.22025), ST-DAG (2612.21412), SkipStop (2612.25461),
  REINFORCE-K (2612.27713), AnyTool-Agent (2612.12533), Closed-Book
  Thinking (2612.28085), the on-the-job learning measurement (2612.28037),
  MSFC (2612.20687), Learned Safety Games (2612.23339), Decision-Process
  Cards (2612.27947), the cross-agent pass_X@k estimator (2611.08666), and
  TIO (2612.35696 — re-verified against its abstract page this pass; the
  routing from the architectures pass was redundant).

- **Pass-17 remainder (2026-12-29, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (nearest
  unchanged from pass 16: SPADER on the reward side in tool-use RL;
  AOVO/SPaRK/DoF stay the conditioning/reward-side nearest); RL training of
  pointer-following allusion-reading (ImpRIF/TTExplore remain nearest; Flag
  or Proceed, arXiv:2612.18640, studies the escalation route an agent uses to
  reach a human — harness design, not environment-side reading, and our loop
  has no operator channel); any breadth mechanism tied to retention across
  stage transitions; training-side interruption- or execution-error recovery
  inside a partial-credit multi-turn agent at small scale (SecondChance,
  arXiv:2611.31586, now a full entry above, is the new eval-side nearest —
  natural-error checkpoints, correcting-vs-recovering split; Fission-GRPO
  stays the nearest RL-native instance; TRIAL's model scales still unread).
  Searched and left unregistered with routing reasons: MCP-Web
  (arXiv:2612.19621 — JSON-vs-code and one-tool-vs-many interface comparison
  at 42k-385k-token schema scale; our per-task schemas are small and fixed,
  and Action-Space Shaping already registers the factoring-causality
  result), State-Grouped Task Memory (arXiv:2612.16239 — checklist
  state-grouping cuts rereads after history clearing; our episodes retain
  history, and the repeat-after-failure repair cluster lives in
  [prompt-optimization.md](prompt-optimization.md)), jina-decision-v1
  (arXiv:2612.23866 — a closed-decision head model for guardrail and
  tool-permission choices; the inference-time decoupling family is already
  registered via IFFC and DM-Call in the pass-14/15 remainders), Healthcare
  AI GYM (arXiv:2605.02943 — medical agentic RL documenting tool-use erosion
  alongside length explosion, with a constraint-banned self-distillation
  repair; the training-time tool-collapse datapoint is already carried by
  Diversity Over Frequency), KV-Cheese (arXiv:2612.22802 — learned KV
  eviction for long-horizon tool agents; the SpillKV class, architectures
  pass), Less Is More (arXiv:2612.24511 — agent-runtime engineering
  retrospective; off-lens), NavRSI (arXiv:2612.25663 — multi-objective
  Pareto-frontier harness RSI; routes to the harness-optimization cluster in
  [prompt-optimization.md](prompt-optimization.md) beside the registered
  AnchorOpt), and Learning to Program Retrievals (arXiv:2610.24854 —
  programmatic search-primitive composition with distillation-based program
  mutation; retrieval-domain PTC, already covered at the paradigm level by
  ProgAgent). Tool Marks (2612.43650), ALET (2612.39880), ALSW (2612.38889),
  Same Agent, Different Conclusion (2612.34839), BRIT (2612.32892), Strategy
  of Inquiry (2612.10285), Cooperation Bench (2612.15271), RUA-R1
  (2612.41437), SpillKV (2612.24831), AnchorOpt (2612.25069), Locked at the
  Entrance (2608.29188), BudgetMix (2611.06483), ECHO (2610.16027),
  SYNTHAGENT (2601.22511), TRUST (2606.06976), Randomized Objectives
  (2606.03962), and Depth Before Breadth (2611.24697) surfaced again and are
  already registered, cross-registered, or routed with reasons in earlier
  pass remainders — not re-added.

- **Pass-18 remainder (2026-12-29, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  targeted tool-diversity sweep returned only registered or off-lens items;
  ANPO, now a full entry above, is the new mechanism-level nearest but
  trains call-rate, not channel-breadth; SPADER stays the reward-side
  nearest in tool-use RL); RL training of pointer-following
  allusion-reading (ImpRIF/TTExplore remain nearest); any breadth mechanism
  tied to retention across stage transitions; training-side recovery inside
  a partial-credit multi-turn agent at small scale (CORA, now a full entry
  above, is the new consequence-grounded nearest — independent repair
  agent, AppWorld/BFCL evals, executor held fixed — but adds a second model
  at inference with scale and training details unstated; Fission-GRPO stays
  the nearest RL-native executor-side instance; TRIAL's model scales still
  unread). Searched and left unregistered with routing reasons: SHARK
  (arXiv:2612.05225 — an executor-grounded planner head for evolving
  toolkits with replay-free tool additions; teacher-proposed routes are
  constraint-ruled supervision, our per-task tool sets are fixed, and the
  planner-executor split has no slot in our loop), the personal-agent RSI
  framework Twinkle (arXiv:2612.46397 — data-free self-play RSI with
  coverage-oriented curriculum initialization against topic-collapse; its
  breadth-flavored fragment is task-space coverage, not channel-breadth,
  and routes to the curriculum and synthetic-data passes), ToolAssist
  (arXiv:2612.27281 — edge/cloud function-calling runtime orchestration,
  systems), FACT (arXiv:2612.09790 — GPU-accelerated constrained decoding
  for function-call serving; serving systems, not the format/abstention
  trade-off), the enterprise MCP-boundary study (arXiv:2612.15536 —
  catalog-scale architecture empirics; our per-task schemas are small and
  fixed, the MCP-Web ruling), TRAJECT-Bench (arXiv:2510.04550 —
  trajectory-aware tool-use benchmark; routes to the benchmarks pass), and
  Self-Guided Function Calling (arXiv:2508.15214 — inference-time stepwise
  experience recall; retrieval varies per task where LTP's frozen bank is
  interface-stable, and our pipeline pins one format). Already registered,
  cross-registered, or routed in earlier remainders and not re-added: What
  Agent Benchmark Scores Miss When Tools Are Repaired (2612.44186 — compact
  in benchmarks-and-eval-methodology.md), StrucTab-R1 (2612.44086), ALET
  (2612.39880), TIO (2612.35696), InScribe (2612.30546), the on-the-job
  tool-use measurement (2612.28037), SkipStop (2612.25461), MSFC
  (2612.20687), ARG (2612.11646), LeaveItOutBench (2611.41768), T-Lens
  (2611.41747), SPaRK (2507.11371), and the tool-cloning ecosystem audit
  (2605.09817).

- **Pass-19 remainder (2026-12-30, morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  targeted breadth/diversity sweep returned only registered or off-lens
  items; nearest unchanged from pass 18: ANPO at the mechanism level,
  SPADER on the reward side in tool-use RL); RL training of
  pointer-following allusion-reading (ImpRIF/TTExplore remain nearest);
  any breadth mechanism tied to retention across stage transitions;
  recovery inside a partial-credit multi-turn agent at small scale
  (AgentRobustBench, now a full entry above, is the new nearest
  small-scale instance — 3B, domain-randomization RL, retry transfer to
  unseen runtime perturbations — but trains on function-calling-style
  perturbation-augmented trajectories with binary scoring; Fission-GRPO
  stays the nearest RL-native executor-side instance; TRIAL's model scales
  still unread). Searched and left unregistered with routing reasons:
  Rootstock-1B (arXiv:2612.45579 — a from-scratch 1B training project on
  one consumer GPU; function calling appears only as an eval slice, and
  nothing in it touches formats, parsers, schemas, or reward granularity),
  Bathys (arXiv:2611.32660 — deep-search agent recipe; search-agent
  territory, off-lens), AlphaPilot (arXiv:2610.15488 — multi-turn
  tool-using RL for formulaic alpha mining; a domain application with no
  transferable format/schema/reward content), EVAN (arXiv:2610.39237 —
  evidence-ablated negatives for multimodal RLVR; reward-side negative
  construction in the visual domain, off-lens), ICE (arXiv:2608.02087 —
  instruction-conditioned exploration with self-distillation into an
  unconditioned policy at Qwen3-1.7B math; the distillation half is
  constraint-banned and the exploration axis is single-turn math, not
  tool-channel breadth), FLARE (arXiv:2608.02919 — GEPA-class prompt
  optimizer with tool calling in its eval suite; the prompt-search cluster
  in [prompt-optimization.md](prompt-optimization.md)), FSPO
  (arXiv:2610.19687 — function-space temporal self-distillation for
  policy optimization; routes to
  [distillation-and-warm-start.md](distillation-and-warm-start.md)),
  Self-Evolution Reasoner (arXiv:2610.34137 — policy-intrinsic exploration
  with a self-teacher over label-elicited reasoning; the
  privileged-supervision family, distillation pass), SimRec
  (arXiv:2611.15426 — simulated search/ask/recommend interaction RL;
  recommendation domain, off-lens), and the RL post-training primer
  (arXiv:2608.24949 — survey/primer, off-lens). Agent-Reflex
  (arXiv:2610.17953), routed with reasons in the pass-14 remainder, now
  carries an author withdrawal request on v2 ("certain calculation errors
  require further verification") — the routing is moot and the paper stays
  unregistered. Already registered, cross-registered, or routed in earlier
  remainders and not re-added: TRIAL (2612.23508), SkipStop (2612.25461),
  Nanbeige4.3-3B (2612.22025), StrucTab-R1 (2612.44086), When the Loop
  Closes (2612.11854), Proximal Actor-Critic (2612.10857), TAR
  (2611.40947), Tool-to-Self (2611.28564), AOVO (2611.28558), Harness
  Scaling (2610.29458), EnvSched (2610.37609), AgentMercury (2608.20634),
  TaoLive HAT (2608.15763), ToolSearcher (2609.30906), SVRL (2609.08025),
  PBPT (2611.29014), InScribe (2612.30546), MADS (2610.12757), SLCA-GRPO
  (2609.29050), IAPO (2608.24588), IFFC (2608.22472), ECHO (2610.16027),
  Apriel-Reasoner (2604.02007), DiPO (2604.13902), AutoPyVerifier
  (2604.22937), the data-scaling study (2610.23946), Agent-R2
  (2611.08219), the Nemotron-3.5-Super expert-tasks study (2611.22161),
  Knowledge in the Harness (2611.15268), MAS-Orchestra (2601.14652),
  GraphDancer (2602.02518), REDSearcher (2602.14234), the adversarial
  function-call augmentation study (2601.19122), and the SDPO/OPSD audit
  (2610.18613).

- **Pass-20 remainder (2026-12-30, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  fresh-window tool-titled sweep of the December 28-29 listings returned no
  objective-design paper; nearest unchanged from pass 19: ANPO at the
  mechanism level, SPADER on the reward side in tool-use RL); RL training
  of pointer-following allusion-reading (VERSA, now a full entry above, is
  the new inference-side nearest — rule-posterior planning with
  value-of-information decisions, not reading an alluded-to message;
  ImpRIF/TTExplore stay nearest); any breadth mechanism tied to retention
  across stage transitions; training-side recovery inside a partial-credit
  multi-turn agent at small scale (the harness-reporting compact above adds
  the observation-side fragment; Fission-GRPO stays the nearest RL-native
  executor-side instance; TRIAL's model scales still unread). Searched and
  left unregistered with routing reasons: MISROUTE (arXiv:2612.45866, 2026
  — calibrated route-excess evaluation of user-conditioned tool-use
  trajectories: TOST reward equivalence plus permutation-null-checked route
  separation on τ²-Bench, with neutral-repeat drift accounting for 72-74%
  of raw cross-condition distance; eval methodology — routes to the
  benchmarks pass, and its route-instability finding is a
  noise-decomposition datapoint for the paired-blocks discipline), the
  deterministic/probabilistic call-separation architecture
  (arXiv:2612.45209, 2026 — D/E/P call classes with a taint-tracking
  gateway for model-risk-regulated deployments; the
  constraint-externalization fragment is already registered via
  [prompt-optimization.md](prompt-optimization.md)'s
  deterministic-runtime-gates cluster, the classification is deployment
  governance, and the evidence is a single-author exploratory synthetic
  study), Measure First, Then Allocate (arXiv:2610.28785, 2026 — calibrated
  rollout budgets for MCP agents in RL; rollout allocation belongs with
  the resampling/snapshot cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md), and our per-task tool
  sets are small and named), Online-Optimized RAG for Tool Use
  (arXiv:2509.20415, 2025 — inference-time experience recall; the
  Self-Guided Function Calling ruling applies — retrieval varies per task
  where our pipeline pins one format), Recursive Semantic Divergence
  (arXiv:2610.33012, 2026 — agent-consistency metric, off-lens), the
  multilingual tool-use post-training pair (arXiv:2608.11715,
  arXiv:2606.31648 — our benchmark is English-only), CRITICTOOL
  (arXiv:2506.13977, 2025 — tool-calling error-scenario self-critique
  eval; routes to the benchmarks pass, the recovery-eval slice already
  carried by SecondChance), PATH (arXiv:2612.46021 — audio-grounded tool
  use, off-lens), Realtime-Venus-Omni-1.5 (arXiv:2612.45903 — full-duplex
  speech tech report, the DuplexOne ruling), RightCall (arXiv:2612.43463 —
  visual agent routing by track record, visual domain), and MIST
  (arXiv:2612.45526 — REST-API testing, off-lens). SeTPO (arXiv:2610.18459)
  surfaced again and is already cross-registered in
  [small-model-capacity.md](small-model-capacity.md) — not re-added; the
  same for Don't Just Fine-tune the Agent, Tune the Environment
  (arXiv:2510.10197), already in
  [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md) and
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md).

- **Pass-21 remainder (2026-12-30, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  targeted tool-diversity/breadth sweep returned only registered or
  off-lens items; nearest unchanged from pass 20: ANPO at the mechanism
  level, SPADER on the reward side in tool-use RL); RL training of
  pointer-following allusion-reading (ImpRIF/TTExplore remain nearest);
  any breadth mechanism tied to retention across stage transitions;
  training-side recovery inside a partial-credit multi-turn agent at
  small scale (Fission-GRPO stays the nearest RL-native executor-side
  instance; TRIAL's model scales still unread). Searched and left
  unregistered with routing reasons: ResRL (arXiv:2605.00380, 2026; ICML
  2026 — negative-sample projection residual RL that decouples negative
  from positive semantic distributions to preserve generation diversity
  under RLVR, function calling among its four eval domains; optimizer-side
  advantage/gradient reweighting, so it belongs with the
  diversity-preserving menu in [reward-design.md](reward-design.md), not
  with formats/parsers/schemas), Video-GRASP (arXiv:2612.17699, 2026 —
  compositional tool-query RL for video understanding whose reward
  measures improvement over tool-free answering plus the answer's
  sensitivity to measured evidence; visual domain, and the
  counterfactual observation-value family is already registered via
  TAR/AOVO), ThinkMorph-MiHa (arXiv:2612.27115, 2026 — one model learning
  visual-imagination and visual-tool routes with failure-switching
  trajectories, SFT+RL; visual domain, the route-switching fragment
  already carried by Bench2Robust's switch arm and Diversity Over
  Frequency), and CA2 (arXiv:2605.13918, 2026 — code-aware agent for
  game testing, off-lens). The robot-manipulation papers (Grasp2Use
  arXiv:2612.36388, REUSE arXiv:2612.16579, PER-DDP arXiv:2610.08532) and
  the RSI/systems finds (Gödel Forest arXiv:2609.36675; WholeSight
  arXiv:2612.24837 — already judged off-lens in the pass-15 remainder)
  stay off-lens. Twinkle (arXiv:2612.46397), the checking-evidence bound
  (arXiv:2612.40924), the tool-cloning audit (arXiv:2605.09817), and the
  pass_X@k estimator (arXiv:2611.08666) surfaced again and are already
  registered, cross-registered, or routed with reasons in earlier pass
  remainders — not re-added.

- **Pass-22 remainder (2026-12-31, morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  targeted breadth/diversity sweep returned only registered or off-lens
  items; nearest unchanged from pass 21: ANPO at the mechanism level,
  SPADER on the reward side in tool-use RL); RL training of
  pointer-following allusion-reading (TAP, now a full entry above, is the
  safety-axis nearest — hidden hazards in benign requests, priced by a
  risk-averse utility rather than read from alluded-to messages;
  ImpRIF/TTExplore remain nearest); any breadth mechanism tied to
  retention across stage transitions; training-side recovery inside a
  partial-credit multi-turn agent at small scale (Fission-GRPO stays the
  nearest RL-native executor-side instance; TRIAL's model scales still
  unread). Searched and left unregistered with routing reasons: Coverage
  Is Not Credit (arXiv:2612.48111) and its method twin BeyondHit/DC-GRPO
  (arXiv:2612.48115) — the audit's sampling-vs-weighting-vs-outcome rule
  and the constructed-group stop-action result are already registered
  with reasons in [agentic-rl-methods.md](agentic-rl-methods.md), whose
  credit-assignment cluster owns them; SONATINE (arXiv:2612.10637 —
  spatial-audio tool-integrated reasoning, off-lens); GenViC
  (arXiv:2612.01798 — audio-visual generation with commit-verify
  mechanics, off-lens); and QS-Graph (arXiv:2612.04768 — large-scale tool
  retrieval; ToolSearcher's catalog-scale ruling applies: our per-task
  tool sets are small and named). Rootstock-1B (2612.45579), StrucTab-R1
  (2612.44086), When Do Agents Go Wrong (2612.10794), Nanbeige4.3-3B
  (2612.22025), Branch where it Matters (2612.30423), Seed-Evolve-X
  (2611.38911), SLCA-GRPO (2609.29050), IAPO (2608.24588), IFFC
  (2608.22472), the multilingual tool-use pair (2608.11715, 2606.31648),
  and MADS (2610.12757) surfaced again and are already registered,
  cross-registered, or routed with reasons in earlier pass remainders —
  not re-added.

- **Pass-23 remainder (2026-12-31, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  targeted breadth/diversity round over the arXiv listing API returned only
  registered, cross-registered, or off-lens items; nearest unchanged from
  pass 22: ANPO at the mechanism level, SPADER on the reward side in
  tool-use RL); RL training of pointer-following allusion-reading
  (ImpRIF/TTExplore remain nearest); any breadth mechanism tied to
  retention across stage transitions; training-side recovery inside a
  partial-credit multi-turn agent at small scale (Fission-GRPO stays the
  nearest RL-native executor-side instance; TRIAL's model scales still
  unread). Searched and left unregistered with routing reasons: VisTA
  (arXiv:2505.20289, 2025 — end-to-end GRPO teaching a visual agent to
  "dynamically explore, select, and combine tools from a diverse library"
  with "task outcomes as feedback signals" on chart/geometry QA;
  visual-domain tool-selection RL, the CARTER/SVRL/RightCall class already
  routed to the breadth/restraint menu in
  [reward-design.md](reward-design.md), with ToolSearcher's catalog-scale
  marginality applying to our per-task named tools, no
  formats/parsers/schema-conditioning/reward-granularity content, and a
  May 2025 posting predating the 18-month priority window). SPaRK, the
  pass_X@k estimator, the tool-cloning audit, TRAJECT-Bench, and
  Self-Guided Function Calling surfaced again in the breadth round and are
  already registered, cross-registered, or routed with reasons in earlier
  pass remainders — not re-added.

- **Pass-24 remainder (2026-12-31, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 23: ANPO at the mechanism level, SPADER on
  the reward side in tool-use RL); RL training of pointer-following
  allusion-reading (ImpRIF/TTExplore remain nearest); any breadth
  mechanism tied to retention across stage transitions; training-side
  recovery inside a partial-credit multi-turn agent at small scale
  (Fission-GRPO stays the nearest RL-native executor-side instance;
  TRIAL's model scales still unread). Searched and left unregistered
  with routing reasons: How Many Tools Should an LLM Agent See
  (arXiv:2605.24660, 2026 — Bits-over-Random, a chance-corrected metric
  for the depth of the tool shortlist a retrieval system shows an agent,
  plus a deliberately simple RL agent that "nearly matches the coverage
  of showing 50 tools (90.3% vs 90.8%) while presenting only 7 on
  average" on BFCL's 370-tool registry, with registries of 20 to 3,251
  tools; the evaluated object — retrieval shortlist depth — is
  catalog-scale infrastructure our pipeline does not have, so the
  ToolSearcher/QS-Graph marginality ruling applies (our per-task tool
  sets are small, named, and always shown), and its downstream fragment
  — shorter adaptive lists improve the LLM's own tool selection, 93.1%
  vs 87.1% — is a presentation-size datapoint our fixed benchmark
  surface cannot act on), MSARL (arXiv:2508.08882, 2025 — decoupling
  reasoning from tool use across a reasoning agent plus per-tool
  specialist agents trained by imitation learning then RL on math with
  code execution; the ParaManager/MAS-Orchestra orchestration ruling —
  no slot in our single-policy loop, SFT-based tool-agent training, and
  no formats/parsers/schema/reward-granularity content), and WebDS
  (arXiv:2508.01222, 2025 — an 870-task web data-science benchmark with
  tool-based operations; eval-only and web-agent domain, so
  benchmarks-pass territory rather than this note).

- **Pass-25 remainder (2027-01-01, morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (EGPO,
  now a full entry above, is the new advantage-side nearest at our scale
  class but trains reasoning-path diversity, not channel-breadth; ANPO
  stays the mechanism-level nearest, SPADER the reward-side in tool-use
  RL); RL training of pointer-following allusion-reading (ImpRIF/TTExplore
  remain nearest); any breadth mechanism tied to retention across stage
  transitions; training-side recovery inside a partial-credit multi-turn
  agent at small scale (Fission-GRPO stays the nearest RL-native
  executor-side instance; TRIAL's model scales still unread). Searched and
  left unregistered with routing reasons: Close the Loop (arXiv:2512.23611 —
  multi-agent role-play synthesis of tool-use data; routes to the
  data-synthesis cluster in
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md),
  where the APIGen/LoopTool lineage already lives), the production-traffic
  post-training study (arXiv:2609.01572 — building a self-hosted LLM to
  cover a corporate request mix; a domain-deployment application with no
  formats/parsers/schema/reward-granularity content), AgentTune
  (arXiv:2610.13335 — a source-available training-lifecycle library for
  tool-using agents; the Nacra infra ruling), ObsSpec (arXiv:2610.15246 — a
  0.6B world model speculatively predicts tool outputs during RL rollouts,
  retaining speculative work only on exact matches; rollout-serving infra,
  the ST-DAG class, routes to the async-RL cluster in
  [agentic-rl-methods.md](agentic-rl-methods.md)), LLMON (arXiv:2610.38120
  — instruction/data separation via a structured notation with
  distractor-infused tool-calling data, SFT+RL; the prompt-injection axis is
  off our benchmark and the supervision is SFT-heavy), Caddie
  (arXiv:2610.09858 — an outcome-trained natural-language advisor/critic
  with the base model frozen; the second-model-at-inference caveat class
  beside TTExplore's thinker, its credit/critic fragments route to
  [agentic-rl-methods.md](agentic-rl-methods.md) and
  [distillation-and-warm-start.md](distillation-and-warm-start.md)),
  SWE-Ladder (arXiv:2610.33667 — stage-specific privileged
  self-distillation for SWE agents at Qwen3-4B; the OPSD/PATH-GRPO ruling
  family, a routed lead for
  [distillation-and-warm-start.md](distillation-and-warm-start.md)), and
  the domain applications Zephyrus-R1 (arXiv:2610.25625, weather reporting)
  and TIR-EC (arXiv:2610.21449, emergency-care prediction — both
  Qwen3.5-4B tool-calling recipes in off-lens domains). CIGO
  (arXiv:2612.48290) re-surfaced in the newest stratum and stays judged out
  cross-note by the 2027-01-01 frontier-recipes pass; Ora (arXiv:2612.49210)
  is robot foundation-model territory, off-lens.

- **Pass-26 remainder (2027-01-01, afternoon) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 25: EGPO at the advantage side, ANPO at the
  mechanism level, SPADER on the reward side in tool-use RL); RL training
  of pointer-following allusion-reading (ImpRIF/TTExplore remain nearest);
  any breadth mechanism tied to retention across stage transitions;
  training-side recovery inside a partial-credit multi-turn agent at small
  scale (Fission-GRPO stays the nearest RL-native executor-side instance;
  TRIAL's model scales still unread). Searched and left unregistered with
  routing reasons: Typed Plans, Lightweight Judges (arXiv:2612.17231, 2026
  — a Qwen3-4B planner emitting a typed intermediate representation with
  explicit data references, return types, and a safe/danger tag, screened
  by a decision-only verifier at a fixed threshold with a 27B editor/judge
  invoked only on flags, matching a GPT-4o + o3-mini reviewer system on
  BFCL Non-Live at 9.5x fewer reviewer calls; the typed-plan
  representation is held in kind by ProgAgent's PTC and the IFFC/NLT
  fixed-interface ruling applies — our call format and parser are pinned
  by the benchmark — while the decision-model-verifier fragment is already
  registered via the Human-Readable Values entry; inference-time
  architecture with a second model at escalation and no training content),
  FD-ToolBench (arXiv:2612.50110 — a full-duplex voice-agent tool-calling
  benchmark with asynchronous result delivery; the DuplexOne off-lens
  ruling applies, and a benchmarks-pass item at most), and the Materials
  Scientist Agent (arXiv:2612.50434 — a domain application, the
  AlphaPilot/Zephyrus-R1 ruling). TACA (2611.11330), EigenData
  (2601.22607), Dive (2603.11076), PhantomEnvironments (2609.40221), EGPO
  (2508.05118), ToolRM, EnvRL, and the checking-evidence bound (2612.40924)
  surfaced again and are already registered or cross-registered — not
  re-added.

- **Pass-27 remainder (2027-01-01, night) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit
  (nearest unchanged from pass 26: EGPO at the advantage side, ANPO at the
  mechanism level, SPADER on the reward side in tool-use RL); any breadth
  mechanism tied to retention across stage transitions; training-side
  recovery inside a partial-credit multi-turn agent at small scale
  (Fission-GRPO stays the nearest RL-native executor-side instance;
  TRIAL's model scales still unread). Allusion-reading training gains the
  Inkling study (compact above) as the deployment-scale nearest — not
  pointer-following isolation. Searched and left unregistered with routing
  reasons: To Wait or Not to Wait (arXiv:2612.50894 — wait-vs-delay timing
  audits for interactive agents gated by reply invariance, user repair,
  and scoring granularity; dialogue stopping games with no tool-call
  formats/schemas and no human-in-the-loop wait decision in our loop —
  benchmarks-pass methodology at most), the private-notes tag-format study
  (arXiv:2612.50702 — chat-software tag choice governing whether models
  use their own scratchpad notes, with a KV-cache mechanism and a
  parser-confusion aside; prompt/surface-format territory, not tool-call
  formats), the consolidated-memory decision-instability study
  (arXiv:2612.49782, ICLR 2027 — retrieval preservation without decision
  preservation; the churn/decision-vs-path family in
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md)),
  MiniMe (arXiv:2612.49894 — step-0 personalization for mobile GUI agents
  via hindsight relabeling; GUI domain, the RESCUE hindsight family
  already registered), and the world-models survey (arXiv:2612.51004 —
  survey class, VERSA's inference-side cluster). FD-ToolBench (2612.50110)
  re-listed in the listing sweep and stays judged out on the DuplexOne
  ruling (pass-26 remainder). Already registered or cross-registered and
  not re-added: Self-Critic RL (2612.49345), the reliability/coverage
  decomposition (2612.49359), BB-GRPO (2612.50540), Overthinking Contagion
  Collapse (2612.49677), BudgetMix (2611.06483), TIO (2612.35696),
  MT-GRPO (2604.02869), the checking-evidence bound (2612.40924), the
  rubric process-supervision paper (2612.41847), FullStackArena, EigenData
  (2601.22607), and the Materials Scientist Agent (2612.50434, the
  AlphaPilot/Zephyrus-R1 domain ruling).

- **Pass-28 remainder (2027-01-02, morning) — searched, not found:**
  channel-breadth as an explicit objective at 4B/LoRA/partial-credit (a
  targeted tool-diversity/exploration-breadth round over the arXiv
  listing API returned only registered or previously judged items;
  nearest unchanged from pass 27: EGPO at the advantage side, ANPO at
  the mechanism level, SPADER on the reward side in tool-use RL); RL
  training of pointer-following allusion-reading (the Inkling study,
  compact above, stays the deployment-scale nearest; the
  implicit-constraint × tool round returned only the already-judged
  MolDesignBench); any breadth mechanism tied to retention across
  stage transitions; training-side recovery inside a partial-credit
  multi-turn agent at small scale (Fission-GRPO stays the nearest
  RL-native executor-side instance; TRIAL's model scales still
  unread). Searched and left unregistered with routing reasons: the
  medical AgentTool RL decoupling study (arXiv:2612.27998 — static
  medical QA decomposed into knowledge/recall/inference with
  parametric recall made an on-demand tool running in an isolated
  context, separate group-wise objectives for reasoning and recall
  trajectories, +3.0/+2.4 five-benchmark averages over GRPO at
  Qwen3-8B/Qwen3.5-9B; medical-QA domain application — the
  MedPACT/AlphaPilot domain ruling — and a decoupled second-model
  architecture — the IFFC/NLT fixed-interface ruling — with no
  multi-turn tool-agent formats/parsers/schema-conditioning/
  reward-granularity content).
