---
topic: Distillation and warm-start for RL: when SFT-first helps and when RL erases it
last_ingested: 2027-01-02
seed: none
---

# Distillation and warm-start for RL: when SFT-first helps and when RL erases it

**Project lens:** Fully-RL training of Qwen3.5-4B (LoRA r16, online GRPO via prime-rl) on
GLM-5.3-authored synthetic AutomationBench-style finance tool-agent tasks, evaluated on the
real 100-task / 712-assertion benchmark (per-task named tool surfaces, 25 turns). No SFT, no
distillation, no preference tuning — stronger models may only author/validate/filter tasks.
Current best 49.06% pass (two-run nine-block; +9.94 gap to the 59.0% bar) vs GLM-5.3 reference 59.0% single-run / 56.9%
nine-block. Pain points this topic speaks to: 42/100 never-pass "carrier" tasks,
restraint-vs-completion trade-off, zero GRPO variance on deterministic single-check failures,
search-breadth collapse (3.19 → 1.56 channels tried), entropy decay (0.46 → 0.31), eval noise
(±5-10 pts single-run).

*Ingestion pass 2026-12-24, built from scratch (no seed note). Quotes and numbers are from the
arXiv abstract pages fetched this pass — full text where flagged — never from memory. See
Verification notes at the end.*

*Evening pass 2026-12-24 (second same-day pass): twelve further entries appended below the
original fifteen, each marked (evening) — same verification standard, abstract pages fetched
this pass; the OPD survey entry quotes its arXiv HTML (v3) directly and closes that gap item.
Search priorities: when RL erases vs preserves warm starts, teacher-free / feedback-conditioned
distillation variants for agents, and agentic evidence on the pass@k amplification-vs-learning
debate.*

*Overnight pass 2026-12-25 (third pass on this note): nine further entries appended below the
evening set, each marked (overnight) — same verification standard, abstract pages fetched this
pass; PASS@(k,T) [2604.14877] additionally re-profiled from its full arXiv HTML, closing the
full-text gap its entry flagged. Search priorities: what the cycle-4 residue probe (#E079 —
the never-pass pool split into optimization-bound vs information-bound at pass@34) means in
this literature's terms; the constraint rulings pending with the human (hint authoring,
self-trace replay, adapter averaging); the OPSA breadth risk; and published analogs of the
exp048 erasure null.*

*Midday pass 2026-12-25 (fourth pass on this note): eleven further entries appended below the
overnight set, each marked (midday) — same verification standard, abstract pages fetched this
pass. Search priorities: the overnight pass's four dated opens (Jump-Start alignment analog;
self-trace replay; OPSA-in-agents; exp048 erasure analogs), then fresh December 2026
distillation postings. All four opens moved: DAS supplies the nearest alignment-score
instrument [2607.20465], Experience Replay splits the replay ruling [2604.08706], AEM partially
answers OPSA-in-agents [2605.00425], and the subnetwork and OOD-recovery papers bracket the
erasure null [2505.11711, 2509.12235].*

*Evening pass 2026-12-25 (fifth pass on this note): seven further entries appended below the
midday set, each marked (evening) — same verification standard, abstract pages fetched this
pass. Search priorities: the midday pass's four dated opens (teacher-free hindsight credit;
transfer unknowns; the exp048 erasure bracket; the 25-turn ablation), then fresh December
2026 distillation postings. All four opens moved: TriGRPO publishes the teacher-free
hindsight-credit pole [2611.02706] with HSL as its supervision-side cousin [2607.04235],
When Do Tools Help supplies the first replicated 4B/LoRA multi-turn SFT-vs-RL tool-benefit
ablation [2612.19153], and the linear-dynamics paper adds the erasure mechanism
[2601.04537, registered in lora-peft-for-rl.md]; fresh postings add WorldOPD's
teacher-simulated worlds [2612.33946], SCOUT-OPD's outcome-corrected teacher targets
[2612.21617], SFT/RL regime routing [2609.22194], and the OPSD primary [2601.18734].*

*Overnight pass 2026-12-26 (sixth pass on this note): two further entries appended below the
evening set, each marked (overnight) — same verification standard, abstract pages fetched this
pass; the routed lead [2606.11559] additionally profiled from its full arXiv HTML (v2). Search
priorities: the curriculum-night routed lead (multi-turn agent self-distillation with compressed
hindsight), then fresh self-distillation postings. The note's sharpest dated open moved all the
way: hindsight credit + feedback-only conditioning is now published as one package [2606.11559],
with the sign-preserving advantage-modulation form [2607.28076] beside it.*

*Midday pass 2026-12-26 (seventh pass on this note): eight further entries appended below the
overnight set, each marked (midday) — same verification standard, abstract pages fetched this
pass. Search priorities: the five queued reference-mined leads first (ReSD, OPID, Skill-SD,
SD-Zero, RLSD — all five verified real and all five land in the constraint-legal middle-path
cluster), then fresh self-distillation postings, which added three December papers: the
thinking-collapse automatisation mechanism, the self-distillation-initialization study, and
Jupiter's pattern-matched hard-band self-teacher. Guided-OPD [2606.15912] surfaced in search
but is already registered in curriculum-and-staged-rl.md — cross-referenced here, not
re-entered.*

*Evening pass 2026-12-26 (eighth pass on this note): four further entries appended below the
midday set, each marked (evening) — same verification standard, abstract pages fetched this
pass. Search priorities: the routed lead first (PROOF-Gen — per-scenario teacher-prompt
optimization recovering distillation data, routed here by the prompt-optimization note's
seventh pass), then fresh self-distillation and warm-start/erasure searches. The routed lead
lands in the teacher-side-warning cluster; the searches added the middle-path cluster's first
common-basis audit [2610.19789], the multi-turn tool-calling self-distillation form with a
diversity-preservation mechanism [2608.18524], and the form-vs-function decomposition that
gives the exp048 erasure null its mechanism-level account [2611.26756]. A third
fresh-postings search surfaced only already-registered papers.*

*Overnight pass 2026-12-27 (ninth pass on this note): three further entries appended below
the evening set, each marked (overnight) — same verification standard, abstract pages fetched
this pass. Search priorities: the evening pass's three dated opens (the 25-turn
partial-credit ablation; erasure-with-identical-re-convergence; the effort-matching
pre-registration duty), then fresh self-distillation and warm-start/erasure postings. Three
landed: the teacher-free pole's first analytic teacher (TreeOPSD — tree-branching credit
mapped to a closed-form bounded posterior), the OPSD-in-agents mechanism isolated by
counterfactual rollback probes (PIVOT — gains concentrate at the pivot step), and the
erasure bracket's first controlled init-swap (final-window pretraining — post-SFT-equivalent
inits diverge under identical post-training). The opens themselves stay open: no ablation, no
identical-re-convergence report, and the effort-matching duty extends to PIVOT's
self-trajectory context. Most remaining hits were already-registered papers.*

*Midday pass 2026-12-27 (tenth pass on this note): seven further entries appended below the
overnight set, each marked (midday) — same verification standard, abstracts fetched this pass
(arXiv API sweeps; the web-search bridge was rate-limited on both attempts). Search
priorities: the three routed leads first — FINALE (routed by the frontier-recipes pass) and
E2L (routed by the prompt-optimization pass) verified and landed, and OpenThoughts-Agent's
training half evaluated (terminal SFT at 32B, no RL arm; cross-referenced to its compact in
synthetic-data-and-environments.md rather than re-entered) — then fresh self-distillation and
warm-start/erasure postings. The sweeps were productive beyond the routed leads: the
middle-path family gained its experience-selection criterion (E2L — gradient alignment, not
test-time gain, predicts distillation utility), a trajectory-memory form (VIVID — judge-scaled
sign-preserving turn credit plus self-trajectory retrieval stripped at eval), and a published
correction to its cornerstone (CoSD — a message-independent score-shift confound in SDPO-style
feedback distillation); the warm-start side gained critique-vs-action content evidence (CAFT),
teacher-side localization confirmation at 27B-35B (FINALE), state-anchor-aligned teacher
guidance (GAPD), and a stochasticity-vs-knowledge diagnosis instrument (APEX). The ninth
pass's dated opens stay open: no 25-turn partial-credit ablation, no identical-re-convergence
 report, and the reality-check full text is blocked (no HTML, no extractable PDF text).*

*Evening pass 2026-12-27 (eleventh pass on this note): four further entries appended below
the midday set, each marked (evening) — same verification standard, abstracts fetched this
pass (the web-search bridge was rate-limited again; the searches ran as arXiv API sweeps
over self-distillation, warm-start × RL, and on-policy distillation, whose December 7-15
stratum sat below the midday sweep's evaluated horizon). One routed lead landed — the
gradient-concentration analysis [2612.40441], routed here by the tools pass — plus three
from the sweeps: the SDPO-family supervision-saturation repair (SAFER), the black-box
teacher as diagnostician with placebo-calibrated frozen-self supervision at Qwen3-4B on
the all-fail band (MinCPSD), and the continual skill-extraction OPSD+GRPO composition at
Qwen3-4B-Thinking in a long-horizon finance-agent domain (CoCo-Alpha). Two further leads
were routed onward rather than entered (SkipStop → the reasoning-budget cluster; Teaching
through Trajectories → the hint arm's internalization mechanism), and one fetched lead was
off-lens (an anti-distillation defense). The ninth pass's dated opens stay open: no
25-turn partial-credit ablation, no identical-re-convergence report, and the reality-check
full text stays blocked.*

*Overnight pass 2026-12-28 (twelfth pass on this note): two entries appended below the
evening set, each marked (overnight) — same verification standard, abstract pages fetched
this pass (the web-search bridge was rate-limited (429) again; the searches ran as arXiv
API sweeps over self-distillation, warm-start × RL, and on-policy distillation, the same
fallback as the two prior passes). The routed lead from the 2026-12-27 evening methodology
pass landed — the OPD pass@k theory [2612.33415] — plus one fresh sweep find, the
pre-commitment placement point for multi-turn OPD [2612.38783]. Seven further sweep
candidates were evaluated and flagged rather than entered (see Verification notes); the
ninth pass's dated opens stay open: no 25-turn partial-credit ablation, no
identical-re-convergence report, and the reality-check full text stays blocked.*

*Midday pass 2026-12-28 (thirteenth pass on this note): three further entries appended
below the overnight set, each marked (midday) — same verification standard, abstract pages
fetched this pass. Search priorities: the routed lead first — PreSO [2610.14001, left by
the 2026-12-28 morning curriculum pass as "OPSD self-distillation territory,
distillation-note queue"; that routing block's "pretraining-side merging" phrase belongs to
its adjacent candidates, not to this paper] — then fresh self-distillation, warm-start × RL,
and on-policy-distillation sweeps (the web-search bridge was rate-limited (429) again; arXiv
API sweeps, the same fallback as the three prior passes). All three landed: the routed lead
plus the representation-level family's agentic pole [PR-OPD 2609.36642] and the multistage
SFT→RL pipeline theory that puts the first pro-persistence datapoint into the erasure
bracket [2611.13276]. The ninth pass's dated opens stay open: no 25-turn partial-credit
ablation, no identical-re-convergence report, and the reality-check full text stays blocked
(re-fetched this pass — still no HTML for v1).*

*Evening pass 2026-12-28 (fourteenth pass on this note): nine further entries appended
below the midday set, each marked (evening) — same verification standard, abstract pages
fetched this pass; MOPD [2606.30406] additionally profiled from its full arXiv HTML (v1).
Search priorities: the live loop question first (multi-teacher on-policy distillation from
RL parents — mode preservation, per-token KL to multiple teachers, teacher-disagreement
resolution; the amended ban legalizes distillation from our own RL parents,
loop-questions.md 2026-12-28), then the routed lead OPDArena [2610.25651, left by the
2026-12-28 evening curriculum pass], then fresh self-distillation / warm-start × RL /
on-policy-distillation sweeps (the web-search bridge was rate-limited (429) again; arXiv
API sweeps, the same fallback as the four prior passes). The loop question landed a
December MOPD cluster that earlier passes had deferred as "glm-qwen-recipes territory" —
this pass claims the OPD-mechanics angle here (routing note in Verification notes) and
answers the question in a dedicated section below. All nine landed; the ninth pass's dated
opens stay open.*

*Overnight pass 2026-12-29 (fifteenth pass on this note): eight further entries appended
below the evening set, each marked (overnight) — same verification standard, abstract
pages/feeds fetched this pass. Search priorities: the three routed leads first — OPHD
[2612.08251, left by the tools pass with an explicit routing note], Sharpen-OPSD
[2612.42559], and MemDist [2612.44208] [both routed by the 2026-12-29 overnight RL pass]
— all three verified and landed; then fresh self-distillation / on-policy-distillation /
warm-start × RL sweeps (the web-search bridge was rate-limited (429) again; arXiv API
sweeps, the same fallback as the five prior passes). The December 26-28 stratum was
productive beyond the routed leads: the advantage sign-vs-magnitude decomposition
[2612.44503], the fork/lock supervision-source rule [2612.42611], the first 4B/LoRA OPSD
training-dynamics study [2612.42562], the async advantage-freshness rule [2612.42984],
and the merge-side module-composition fit [2612.44671]; the warm-start × RL sweep is a
dated null (only already-registered or off-lens hits). The ninth pass's dated opens stay
open.*

*Midday pass 2026-12-29 (sixteenth pass on this note): ten further entries appended
below the overnight set, each marked (midday) — same verification standard, abstract
pages fetched this pass. Search priorities: the four routed leads first — ReAscent
[2612.45062, routed by the midday RL pass: the own-RL-predecessor OPD form the
amended constraint legalizes], COGENT [2612.30374, routed by the morning curriculum
pass: the OPSD-channel privileged-information generator whose transfer-channel ruling
lives here], LongWoF-Bench/EvoMap [2608.23200, routed by the morning synthetic-data
pass: verified-experience Gene whose distillation-adjacent half routes here], and
Tool Marks [2612.43650, routed by the morning tools pass: distillation-audit
territory] — all four verified and landed; then fresh self-distillation /
on-policy-distillation / warm-start × RL sweeps (the web-search bridge was
rate-limited (429) again; arXiv API sweeps, this time with cs.LG/cs.AI beside cs.CL
and abs-field targeting, which surfaced an August-October stratum below the
top-25-descending horizon the prior daily sweeps evaluated). Six sweep finds landed:
the multi-teacher OPD update-mechanics study [2610.02179], Waypoint-OPD [2610.21601],
RIDE [2609.36484], ZPPO [2606.18216], SelfSCRIBE [2612.34439], and SparseOPD
[2612.45180]; the warm-start × RL sweep is a dated null again (only already-registered
or off-lens hits). The ninth pass's dated opens stay open (the reality-check full text
re-fetched this pass — still v1, no HTML).*

*Evening pass 2026-12-29 (seventeenth pass on this note): thirteen further entries
appended below the midday set, each marked (evening) — same verification standard,
abstract pages fetched this pass. Search priorities: the two routed leads first —
the marginal-value study's distillation half [2611.07639, routed by the midday
methodology pass, which registered its protocol half in
benchmarks-and-eval-methodology.md; this pass registers the SFT-vs-RL
regime-routing verdict and the systematic-residuals mechanism here, cross-referenced
not duplicated] and Agent Learning via Early Experience [2510.08558, routed by the
evening synthetic-data pass: own-interaction-data supervision] — then the
sixteenth pass's queue of eleven unfetched finds, fetched and registered in full:
the vanishing-signals study [2610.11247], RetireOPD [2609.20784], the rollout-scorer
gap paper [2610.28586], the critique-conditioned scorer [2610.13744], EDGE
[2608.21946], ICSD [2608.14945], OmniOPD [2606.01476], Direct-OPD [2607.05394],
NSD [2609.11699], the SDPO/OPSD audit [2610.18613], and the contrastive
worse-teachers paper [2612.15491] — the queue is empty. One honest arXiv API sweep
over fresh self-distillation/on-policy-distillation postings returned only
already-registered or off-lens hits (dated null; the one pass@k-adjacent find is
judged out in the gaps). The ninth pass's dated opens re-date below.*

*Overnight pass 2026-12-30 (eighteenth pass on this note): one further entry
appended below the evening set, marked (overnight) — same verification standard,
abstract page/feed fetched this pass. Search priorities: the routed lead first —
Keepace.ai 1.5 [2612.46160, left by the 2026-12-29 night prompt-optimization
pass: its prompt-vs-weights internalization split and its self-distillation
half] — fetched, judged out as evidence, and its constraint ruling recorded in
the gaps; then fresh self-distillation / on-policy-distillation / warm-start × RL
sweeps (the web-search bridge was rate-limited (429) again; arXiv API sweeps
with backoff, the same fallback the prior passes used). One find landed: the
feedback-conditioned family's first within-family scale sweep [2612.45732],
whose 8B-harm / 32B-help sign flip prices the family's small-scale risk at our
scale class. The self-distillation sweep's other on-lens hit, PREVENT
[2612.45922], was registered concurrently by the 2026-12-30 overnight RL pass
([agentic-rl-methods.md](agentic-rl-methods.md), its OPSD-half constraint split
stated there) — cross-referenced, not re-entered. The ninth pass's dated opens
stay open.*

*Midday pass 2026-12-30 (nineteenth pass on this note): two further entries
appended below the overnight set, each marked (midday) — same verification
standard, abstract pages fetched this pass; Agentic-OPD [2611.12799]
additionally profiled from its full arXiv HTML (v2). Search priorities: the two
routed leads first — Agentic-OPD [2611.12799, routed by the morning sync from
the early-morning architectures pass: checkpoint-pool OPD mining, the OPD-3T
design-menu fold] and FrontierSD [2611.40408, routed by the morning curriculum
pass: error-frontier localization with hindsight-rule self-distillation at
Qwen3-1.7B/4B] — both verified and landed; then fresh self-distillation /
on-policy-distillation / checkpoint-pool × RL / multi-teacher sweeps (the
web-search bridge was rate-limited (429) again; arXiv API sweeps, the same
fallback the prior passes used). The sweeps are dated nulls: every new hit is
already-registered, cross-registered, or off-lens (rationales in the gaps). The
ninth pass's dated opens stay open (the reality-check full text re-fetched —
still v1, no HTML).*

*Evening pass 2026-12-30 (twentieth pass on this note): three further entries
appended below the midday set, each marked (evening) — same verification
standard, abstract pages fetched this pass; Robota-PD [2612.46308] and KMed-31B
[2611.28719] additionally profiled from their full arXiv HTML (v1). Search
priorities: the two routed leads first — Robota-PD [2612.46308, left by the
midday architectures pass in reasoning-models-and-rl.md: the
privileged-advantage channel] and KMed-31B [2611.28719, left by the midday
frontier pass in glm-qwen-recipes.md: a medical MOPD² recipe] — both verified
and landed, with OPD² [2607.15161] — the delta-signal primary KMed's MOPD²
adopts, surfaced from its full text and previously unregistered — fetched,
verified, and entered alongside; then fresh self-distillation /
on-policy-distillation / multi-teacher sweeps (the web-search bridge was
rate-limited (429) again; arXiv API sweeps, the same fallback the prior passes
used). The sweeps are dated nulls: every new hit is already-registered,
cross-registered, or judged-out (rationales in the gaps). The ninth pass's
dated opens stay open (the reality-check full text re-fetched — still v1,
no HTML).*

*Overnight pass 2026-12-31 (twenty-first pass on this note): four further
entries appended below the evening set, each marked (overnight) — same
verification standard, abstract pages fetched this pass. Search priorities:
the routed lead first — MDSKILL [2611.05313, left by the 2026-12-30 night
prompt-optimization pass: OPSD internalization of skill memory; its
memory-poisoning half was judged out there and held in kind by Honest Lying,
but the OPSD-internalization half routes here] — fetched, verified, and
landed; C2W [2612.48423] arrived the same way (routed by the 2026-12-31
overnight RL pass with its OPSD half named "distillation-pass territory")
and surfaced independently in this pass's own sweep; then fresh
self-distillation / on-policy-distillation / multi-teacher / warm-start × RL
sweeps (the web-search bridge was rate-limited (429) again; arXiv API sweeps,
the same fallback the prior passes used). Two further sweep finds landed:
Pedagogical RL [2612.47284] and SM-OPD [2612.47903]. Judged out from the new
stratum with reasons in the gaps: T2I-OPSD [2612.47972], Reprise
[2612.48999], and the VLM/text-to-image hits [2612.49023, 2612.47983,
2612.48368]. The multi-teacher sweep is a dated null (all hits registered or
judged out), and the ninth pass's dated opens re-date below (the
reality-check full text re-fetched — still v1, no HTML).*

*Midday pass 2026-12-31 (twenty-second pass on this note): three further
entries appended below the overnight set, each marked (midday) — same
verification standard, abstract pages fetched this pass. Search priorities:
the routed leads first — RSTG [2608.00782] and SKALD [2608.09826] (the
de-zeroing cluster left by the 08:30 curriculum pass as "teacher-guided and
skill-anchored de-zeroing through distillation channels, distillation-note
territory"), VERPO [2609.06100, left by the midday RL pass as "the OPSD
standing-ruling family, with the acceptance/locality wrapper as the one
transferable fragment"], and daVinci-Searcher's loop-aware
trajectory-filtering fragment [2612.29038, left by the 09:00 synthetic-data
pass] — plus the RL pass's 2612.45732 pointer, which a grep of this note
resolved to the 2026-12-30 overnight critique-scale entry (already
registered; not re-entered). RSTG, SKALD, and VERPO verified and landed;
daVinci-Searcher's fragment is registered in the gaps (SFT-only recipe; one
transferable selection-time filter). Then fresh self-distillation /
on-policy-distillation / multi-teacher sweeps (the web-search bridge was
rate-limited (429) again; arXiv API sweeps, the same fallback the prior
passes used): all three dated nulls — every hit registered,
cross-registered, or previously judged out. The ninth pass's dated opens
stay open (the reality-check full text re-fetched — still v1, no HTML).*

*Evening pass 2026-12-31 (twenty-third pass on this note): one further entry
appended below the midday set, marked (evening) — same verification standard,
abstract page and full arXiv HTML fetched this pass. Search priorities: the
routed lead first — KAT-Coder-V2 [2603.27703, judged out by the 12:30
frontier pass on its recipe half: base unnamed, no AutomationBench-family
eval; its MOPD-fusion half routed here] — fetched, verified, and registered
on the MOPD half; then fresh self-distillation / on-policy-distillation /
multi-teacher sweeps (the web-search bridge was rate-limited (429) again;
arXiv API sweeps, the same fallback the prior passes used). All three sweeps
are dated nulls: every hit registered, cross-registered, previously judged
out, or off-lens. The ninth pass's dated opens re-date below (the
reality-check full text re-fetched — still v1, no HTML).*

*Overnight pass 2027-01-01 (twenty-fourth pass on this note): five further
entries appended below the evening set, each marked (overnight) — same
verification standard, abstract pages fetched this pass. Search priorities:
the three routed leads first — Overthinking Contagion Collapse [2612.49677],
When RLVR Sharpens and SFT Expands [2612.49359], and Self-Critic RL
[2612.49345] (all three left by the 2027-01-01 overnight RL pass as
distillation-pass territory) — all three verified and landed; then fresh
self-distillation / on-policy-distillation / warm-start × RL sweeps (the
web-search bridge answered this pass for the first time in several attempts;
arXiv API sweeps beside it, the same fallback the prior passes used). Two
sweep finds landed: RL Starts before RL [2609.28145, v3] and the
clipped-token suppression study [2612.50068]. The warm-start × RL sweep is a
dated null again. The ninth pass's dated opens re-date below (the
reality-check full text re-fetched — still v1, no HTML).*

*Midday pass 2027-01-01 (twenty-fifth pass on this note): two further
entries appended below the overnight set, each marked (midday) — same
verification standard, abstract pages fetched this pass. Search priorities:
the two routed leads first — Matched Supervision Is a Hard Bar [2612.43771,
flagged by the frontier pass as distillation-note territory] and SWE-Ladder
[2610.33667, routed by the tools pass as "the OPSD/PATH-GRPO ruling
family"] — both verified and landed; then fresh self-distillation /
on-policy-distillation / warm-start × RL sweeps (the web-search bridge
answered again; arXiv API sweeps beside it, the same fallback the prior
passes used). One bridge find was judged out — MAS-OPD [2609.34234,
multi-agent: off our one-policy surface] — and the three sweeps are dated
nulls beyond the routed leads. The ninth pass's dated opens re-date below
(the reality-check full text re-fetched — still v1, no HTML).*

*Evening pass 2027-01-01 (twenty-sixth pass on this note): one further
entry appended below the midday set, marked (evening) — same verification
standard, abstract page and full arXiv HTML fetched this pass. Search
priorities: the multi-teacher × distillation and warm-start × RL sweeps
plus fresh agentic-distillation postings (the web-search bridge answered;
three query sets, and both unregistered sweep candidates fetched and
judged). One sweep find landed: TrustMOPD [2609.23697], the
disagreement-resolution menu's first label-free token-level
reliability-weighting member (v5 posted 2026-12-31). ReOPD [2612.26675]
was fetched and judged out (robotics; off-lens by the standing class
rule), and ReToolSQL [2608.27796] is logged as a one-liner on the
standing ablation open rather than entered. The ninth pass's dated opens
re-date below — with the reality-check blocker advanced from the paper's
own released codebase (the ten methods and the three model sizes now
named, fetched from the official repository).*

*Overnight pass 2027-01-02 (twenty-seventh pass on this note): one further
entry appended below the evening set, marked (overnight) — same
verification standard, abstract page fetched this pass. Search priorities:
the routed lead first — Residual Advantage [2610.11519, one-lined in
lora-peft-for-rl.md by the 2027-01-01 evening architectures pass as
advantage-channel OPD territory, v1 posted 2026-10-08 and therefore outside
every sweep window this note ran] — fetched, verified, and landed; then
fresh on-policy-distillation / self-distillation / warm-start × RL /
multi-teacher sweeps (the web-search bridge answered; arXiv API sweeps
beside it, the same fallback the prior passes used). All four sweeps are
dated nulls beyond the routed lead: every hit registered, cross-registered,
previously judged out, or off-lens. The ninth pass's dated opens re-date
below (the reality-check full text re-fetched — still v1, no HTML).*

## Papers

### DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv:2501.12948, 2025)

- **Takeaway:** Pure GRPO on DeepSeek-V3-Base — "we bypass the conventional supervised
  fine-tuning (SFT) phase before RL training" — lifts AIME 2024 pass@1 "from an initial 15.6%
  to 77.9%". Two full-text findings matter more to us than the headline: 7B-dense and 16B-MoE
  bases "consistently failed to yield meaningful improvements" under pure RL ("the
  effectiveness of reinforcement learning from base models is highly dependent on the
  underlying model capacity" — their gains came from 32B upward); and RL-only Qwen2.5-32B-Zero
  scored 47.0 AIME24 vs 72.6 for a student SFT'd on 800k R1-generated samples — "smaller
  models relying on the large-scale RL mentioned in this paper require enormous computational
  power and may not even achieve the performance of distillation."
- **Applies to us?** Yes — the load-bearing citation in both directions. It is the strongest
  published warning that our FULLY-RL constraint is the expensive path at small scale, and the
  strongest evidence that distillation transfers what RL cannot create. Counterweights: their
  domain is long-CoT math/coding, not multi-turn tool use; their final R1 pipeline still
  begins with a cold-start SFT stage ("we collect thousands of cold-start data"); and their
  distilled students never got an RL stage, so the distill-vs-RL comparison is confounded.

### SFT Memorizes, RL Generalizes: A Comparative Study of Foundation Model Post-training (arXiv:2501.17161, 2025)

- **Takeaway:** On GeneralPoints (arithmetic card game) and V-IRL (navigation), RL with
  outcome rewards "generalizes across both rule-based textual and visual variants" while
  "SFT, in contrast, tends to memorize training data and struggles to generalize
  out-of-distribution scenarios." The twist: "SFT remains essential for effective RL
  training; SFT stabilizes the model's output format, enabling subsequent RL to achieve its
  performance gains."
- **Applies to us?** Yes — the cleanest articulation of the division of labor we gave up:
  SFT buys format stability, RL buys generalization. In our stack, the partial-credit
  verifiable reward must do the stabilization SFT would do. It reframes our format-adjacent
  failures (epoch-timestamp decoding, deterministic single-check misses) as candidates for
  the missing format-stabilization stage rather than pure capability gaps.

### SFT or RL? An Early Investigation into Training R1-Like Reasoning Large Vision-Language Models (arXiv:2504.11468, 2025)

- **Takeaway:** "SFT can significantly undermine subsequent RL by inducing 'pseudo reasoning
  paths' imitated from expert models" — "prolonged, hesitant, less informative steps, and
  incorrect reasoning." While "SFT helps models learn reasoning formats, it often locks
  aligned models into imitative, rigid reasoning modes that impede further learning." Their
  RL-first model (VLAA-Thinker, Qwen2.5VL 3B base) led the 4B scale on the Open LMM Reasoning
  leaderboard, "surpassing the previous state-of-the-art by 1.8%."
- **Applies to us?** Yes — the best defense of the FULLY-RL constraint in this set: teacher
  traces (ours would be GLM-5.3's) teach format but can lock in imitative modes that block
  RL. Caveats: multimodal math reasoning, not tool agents; the documented harm came from
  imperfect expert traces — which our author-validate-filter task pipeline exists to control
  on the data side.

### Advancing Multimodal Reasoning: From Optimized Cold Start to Staged Reinforcement Learning (ReVisual-R1) (arXiv:2506.04207, 2025)

- **Takeaway:** Dissecting MLLM reasoning pipelines yields three findings: "Effective cold
  start initialization is critical" — "initializing with carefully selected text data alone
  can lead to performance surpassing many recent multimodal reasoning models, even before
  multimodal RL"; "Standard GRPO applied to multimodal RL suffers from gradient stagnation,
  which degrades training stability and performance"; and a later text-only RL phase
  "further enhances multimodal reasoning" (staged training balancing the two skills).
- **Applies to us?** Partially — the domain is multimodal perception, not tool agents, but
  two claims transfer: initialization choice can dominate the RL stage's contribution (so
  measure what our base snapshot already carries before crediting GRPO), and staged RL with
  phase-specific objectives works — support for our staged re-banding curriculum. "Gradient
  stagnation" in standard GRPO is an independent warning for our entropy decay.

### Tool-Star: Empowering LLM-Brained Multi-Tool Reasoner via Reinforcement Learning (arXiv:2505.16410, 2025)

- **Takeaway:** Multi-tool collaborative RL (six tool types) built on a two-stage recipe:
  "(1) cold-start fine-tuning, which guides LLMs to explore reasoning patterns via
  tool-invocation feedback; and (2) a multi-tool self-critic RL algorithm with hierarchical
  reward design." Tool-use data is synthesized via tool-integrated prompting with hint-based
  sampling, then quality-normalized and difficulty-classified "from easy to hard"; evaluated
  on 10+ benchmarks.
- **Applies to us?** Yes — the closest published pipeline to ours (multi-tool agent RL,
  difficulty-banded synthetic data, hierarchical/partial rewards). The gap is informative:
  their recipe seeds tool-use patterns with cold-start SFT before RL; whether their RL stage
  alone would work is not ablated in the abstract. Tool-Star is the natural external
  benchmark for "what is our RL missing without stage (1)."

### Beyond Two-Stage Training: Cooperative SFT and RL for LLM Reasoning (BRIDGE) (arXiv:2509.06948, 2025)

- **Takeaway:** Coupling SFT and RLVR in a single stage "can be counterproductive because
  supervised updates are not uniformly beneficial for reward optimization." BRIDGE lets "SFT
  learn to supervise RL by selectively transferring knowledge that improves reward
  optimization," with a low-rank adapter coordinating objectives via a "cooperative-gain
  signal... defined as the reward of joint SFT-RL training over an RL-only baseline." Across
  five math benchmarks it beats "two-stage cold start, naive mixing," and other baselines by
  "over three points average absolute improvement," with "more stable training dynamics" and
  robustness under noisy rewards.
- **Applies to us?** Conceptually yes, mechanically no (it trains SFT gradients). It supplies
  the right criterion for any future constraint relaxation: a supervised component earns its
  place only if it improves reward optimization over an RL-only baseline — measurable in our
  loop as a cooperative-gain metric, not imitation loss. Their coordinator being a LoRA
  adapter matches our parameterization.

### Understanding R1-Zero-Like Training: A Critical Perspective (Dr. GRPO) (arXiv:2503.20783, 2025)

- **Takeaway:** "DeepSeek-V3-Base already exhibit 'Aha moment', while Qwen2.5 base models
  demonstrate strong reasoning capabilities even without prompt templates, suggesting
  potential pretraining biases." They identify "an optimization bias in Group Relative Policy
  Optimization (GRPO), which artificially increases response length (especially for incorrect
  outputs)," fix it with Dr. GRPO, and reach "43.3% accuracy on AIME 2024 with a 7B base
  model."
- **Applies to us?** Yes, twice. (a) Qwen-family bases carry strong latent behaviors —
  before attributing our 12.7 → 42.7 to reward learning, measure base-model pass@k on the
  real benchmark; gains may be amplification of pretraining priors. (b) GRPO's length bias
  is a concrete candidate mechanism for our per-turn 8192-token cap pressure and entropy
  decay; Dr. GRPO's unbiased estimator is a drop-in algorithm change that respects the
  constraint.

### Spurious Rewards: Rethinking Training Signals in RLVR (arXiv:2506.10947, 2025)

- **Takeaway:** "RLVR training with GRPO improves MATH-500 performance for Qwen2.5-Math-7B
  by 21.4 percentage points using randomly assigned rewards, nearly matching the 29.1-point
  gain from ground-truth rewards." Mechanism: "GRPO exhibits a clipping bias from the clip
  term, which can amplify high-prior behaviors learned during pretraining even without
  informative rewards" — one such behavior's frequency rose "from 65 percent to over 90
  percent." The effect is family-dependent: spurious rewards "often fail to produce gains for
  other model families, such as Llama3 or OLMo2."
- **Applies to us?** Yes — uncomfortable and directly on our stack (Qwen student, GRPO).
  Implications: a meaningful share of our gain could be clipping-bias amplification of
  pretrained tool-call priors, so don't over-credit reward design; amplification is
  selection, not search — consistent with our search-breadth collapse (3.19 → 1.56) being
  the same mechanism narrowing onto a high-prior channel; and the effect is Qwen-specific,
  so conclusions don't transfer freely across families.

### Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? (arXiv:2504.13837, 2025)

- **Takeaway:** Probing pass@k at large k across model families, RL algorithms, and
  math/code/visual benchmarks: "While RLVR-trained models outperform their base models at
  small k (e.g., k = 1), the base models achieve a higher pass@k score when k is large" —
  reasoning is "bounded by the base model," and "six popular RLVR algorithms perform
  similarly and remain far from optimal in leveraging the potential of the base model."
  Contrast: "distillation can introduce new reasoning patterns from the teacher and genuinely
  expand the model's reasoning capabilities." They call for "improved RL paradigms, such as
  continual scaling and multi-turn agent-environment interaction."
- **Applies to us?** Yes — the central paper for this topic. It predicts our GRPO sharpens
  pass@1 within the base model's support but does not create what the base cannot sample;
  the 42/100 carrier tasks (deciding rule in an alluded-to message) are the live test of
  that boundary. Two nuances cut our way: their evidence is single-turn math/code, and their
  own prescription — multi-turn agent-environment RL — is exactly our setting. It is also
  the sharpest argument that a GLM-5.3 teacher could add what GRPO cannot, which our
  constraint declines for now.

### The Invisible Leash: Why RLVR May or May Not Escape Its Origin (arXiv:2507.14843, 2025)

- **Takeaway:** Introduces "empirical support dynamics," matching "verified successes
  question by question" to expose changes that "aggregate accuracy can conceal." Across the
  evaluated aggregates, "the shrinkage of observed support outweighs its expansion: more
  questions lose a verified success than gain one at the stated sampling budgets. These
  losses occur alongside gains in pass@1." "Some RLVR models increase average token-level
  entropy while reducing final-answer entropy." Net: RLVR "can make existing successes more
  reliable while losing access to other verified solutions."
- **Applies to us?** Yes — the methodological mirror of our paired nine-block protocol,
  pushed one level deeper: track per-task support (pass at a fixed sampling budget) across
  checkpoints, not just aggregate pass. If our checkpoints lose previously-passed tasks
  while gaining new ones, the leash is tightening and exploration interventions should
  precede new-task pursuit. Also the cleanest frame for restraint-vs-completion: support
  shrinkage is the cost side of pass@1 gains.

### DAPO: An Open-Source LLM Reinforcement Learning System at Scale (arXiv:2503.14476, 2025)

- **Takeaway (full text):** On Qwen2.5-32B, AIME24 avg@32 ablation: naive GRPO 30 →
  +Overlong Filtering 36 → +Clip-Higher 38 → +Soft Overlong Punishment 41 → +Token-level
  Loss 42 → +Dynamic Sampling (DAPO) 50, beating DeepSeek-R1-Zero-Qwen-32B's 47 "using 50%
  training steps." Dynamic Sampling exists because same-reward groups give zero advantage
  and zero gradient ("we keep sampling until the batch is fully filled with samples whose
  accuracy is neither 0 nor 1"). Clip-Higher (εhigh = 0.28 vs εlow = 0.2) counters entropy
  collapse; overlong filtering masks truncated samples because "a sound reasoning process can
  be penalized solely due to its excessive length." They also note training-set reward
  "often exhibits little correlation with the accuracy on the validation set."
- **Applies to us?** Yes — the most directly actionable paper in this pass, and none of its
  fixes touch the constraint. Dynamic sampling is the published answer to our zero-variance
  groups (they filter all-correct/all-wrong; ours are often all-wrong deterministic
  single-check failures — filter zero-variance groups, resample to fill the batch).
  Overlong filtering/shaping maps to our 8192-token per-turn cap. Clip-Higher is the
  standard countermeasure for entropy decay 0.46 → 0.31. The training-reward/validation
  divergence is a direct warning against reading re-banding band statistics as progress.

### On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes (GKD) (arXiv:2306.13649, 2023)

- **Takeaway:** Classic distillation suffers "distribution mismatch between output sequences
  seen during training and those generated by the student during inference." GKD instead
  "trains the student on its self-generated output sequences by leveraging feedback from the
  teacher on such sequences," supports flexible student-teacher losses, and "facilitates the
  seamless integration of distillation with RL fine-tuning (RLHF)." Demonstrated on
  summarization, translation, arithmetic reasoning, and task-agnostic instruction
  distillation.
- **Applies to us?** Boundary case. It is the mechanism any future relaxation would use —
  teacher feedback on student rollouts inside the RL loop rather than as a warm start;
  denser than outcome reward, which is exactly what carrier-task credit assignment lacks.
  Under the constraint as written, a GLM-5.3 teacher signal is out; the same scaffolding
  with environment feedback instead of a teacher becomes SDPO (below).

### Distilled Reinforcement Learning for LLM Post-training (arXiv:2607.17247, 2026)

- **Takeaway:** Diagnoses both poles: "RL relies on coarse-grained outcome supervision,
  resulting in difficult credit assignment and limited capability to acquire new knowledge,"
  while on-policy distillation "unconditionally matches teacher logits... similar teachers
  provide little new knowledge, while substantially different teachers often yield
  ineffective guidance." Distilled RL "integrates teacher supervision into the RL objective"
  (reverse importance sampling with clipping, negative sample reset, sequence-level geometric
  normalization) and "substantially outperforms standard RL and OPD in terms of both pass@1
  and pass@k" in within-family and cross-family distillation settings.
- **Applies to us?** Yes as design intel, not as immediate recipe. It is the strongest
  recent claim that teacher knowledge can enter through the RL objective itself — no
  warm-start SFT, RL stays the outer loop — including cross-family teacher/student setups.
  That is the published form a constraint relaxation would most plausibly take. Its
  diagnosis of outcome-only RL ("limited capability to acquire new knowledge") names our
  carrier-task wall precisely.

### Reinforcement Learning via Self-Distillation (SDPO) (arXiv:2601.20802, 2026)

- **Takeaway:** Scalar outcome rewards create "a severe credit-assignment bottleneck," while
  "many verifiable environments actually provide rich textual feedback, such as runtime
  errors or judge evaluations, that explain why an attempt failed." SDPO "treats the current
  model conditioned on feedback as a self-teacher and distills its feedback-informed
  next-token predictions back into the policy... without any external teacher or explicit
  reward model." "Across scientific reasoning, tool use, and competitive programming on
  LiveCodeBench v6, SDPO improves sample efficiency and final accuracy over strong RLVR
  baselines"; with scalar-only feedback it uses "successful rollouts as implicit feedback
  for failed attempts," and at test time matches "best-of-k sampling or multi-turn
  conversations" with "3x fewer attempts."
- **Applies to us?** Yes — the most constraint-compatible paper here: no SFT stage, no
  external teacher, no preference tuning; it restructures the RL loop around feedback we
  already log (712 assertions' worth of per-turn failure text). It is a candidate mechanism
  for the carrier tasks: feedback-conditioned self-distillation is a legal way to expand
  support that GRPO cannot sample. Caveats: our assertion feedback must be tokenizable into
  context (it is), and its evidence is short-horizon tasks, not 25-turn agent rollouts.

### Jump Start or False Start? A Theoretical and Empirical Evaluation of LLM-initialized Bandits (arXiv:2604.02527, 2026)

- **Takeaway:** Warm-starting bandits with LLM-generated preference data helps only when
  aligned: "warm-starting remains effective up to 30% corruption, loses its advantage around
  40%, and degrades performance beyond 50%," and "when there is systematic misalignment,
  even without added noise, LLM-generated priors can lead to higher regret than a cold-start
  bandit." They derive "a sufficient condition under which LLM-based warm starts are
  provably better than a cold-start bandit" and show "estimated alignment reliably tracks
  when warm-starting improves or degrades recommendation quality."
- **Applies to us?** Yes, by analogy — the only formal treatment here of when a stronger
  model's synthetic priors help vs actively hurt. Our GLM-5.3-authored task distribution is
  a prior over the real benchmark; the 42/100 never-pass set is where misalignment would
  concentrate. Transferable discipline: estimate task-level alignment between training bands
  and the real set, and expect warm-start (and reward-signal) value to flip to harm below
  some misalignment threshold — their numbers are bandit-specific, the threshold logic is
  not.

### Does RL Expand the Capability Boundary of LLM Agents? A PASS@(k,T) Analysis (arXiv:2604.14877, 2026) (evening)

- **Takeaway:** Introduces PASS@(k,T) — jointly varying sampling budget k and interaction
  depth T — to separate capability expansion from reliability improvement in agentic tool use.
  "Contrary to the static-reasoning result, tool-use RL genuinely enlarges the capability
  boundary: the RL agent's pass-curve pulls above the base model's and the gap widens at large
  k rather than converging." Expansion is "specific to compositional, sequential information
  gathering; on simpler tasks RL behaves as prior work predicts," and "under matched training
  data, supervised fine-tuning regresses the boundary on the same compositional tasks,
  isolating self-directed exploration as the causal factor." Mechanism: "RL reweights the base
  strategy distribution toward the subset whose downstream reasoning more often yields a
  correct answer, with the improvement concentrated on how the agent integrates retrieved
  information."
- **Applies to us?** Yes — the single most consequential counter-weight this pass to the
  amplification-only reading [2504.13837, 2507.14843]: in settings shaped like ours (multi-turn
  tool use, compositional sequential information gathering — the carrier-task structure), RL
  expanded support while SFT regressed it under matched data. Imports: (a) the never-pass pool
  is not presumptively outside RL's reach on task-structure grounds — the base-model pass@k
  probe stays decisive, but the prior on its outcome just improved; (b) a PASS@(k,T) readout
  (vary rollouts and turn depth jointly) is a cheap upgrade to our eval protocol. Caveats:
  abstract states neither model scale nor reward shape, and the SFT arm's data provenance is
  unstated — fetch full text before the SFT-regression claim becomes load-bearing.
- **Full-text update (2026-12-25 overnight pass; arXiv HTML v1):** the flagged unknowns are
  resolved and the SFT-regression claim stands, with new boundary conditions. Setup: base
  Qwen2.5-7B-Instruct, a single search(query) tool (deterministic BM25 over HotPotQA
  distractors), ReAct loop; both arms LoRA — πSFT on 200 expert trajectories built from gold
  supporting-fact annotations (observation tokens masked), πRL GRPO on the same 200 problems
  with binary exact-match reward, G=8, k3 KL vs the LoRA-disabled reference, T_train=5,
  1000 steps (LoRA rank 16, matching ours). Eval: n=64 rollouts per (q,T) cell over
  k∈{1..64}, T∈{0,1,2,3,5}. Category C (bridge questions): |B_RL|=81 vs |B_base|=77 (RL
  +5/−1) while SFT contracts to 73 (−7/+3); the RL-vs-SFT asymmetry is 9:1 and significant
  under problem-level bootstrap (|B_base∖B_SFT| lower bound 7). Mechanism: RL's search
  queries stay in-distribution for the base (PPL_search 2.07 vs SFT's 2.73) — the gain
  concentrates in extracting the bridge entity between hops ("integrates retrieved
  information"), i.e. the carrier-task structure. Boundary conditions for transfer: 7B
  Qwen2.5 (not our 4B Qwen3.5), a 2-hop closed corpus (T≤5 vs our 25 turns), binary EM
  reward (not partial credit), and the SFT arm imitates gold-annotation-constructed
  trajectories — a weak "teacher," so the regression is about imitation under matched data,
  not strong-teacher distillation. The authors flag that their custom 200-problem recipe
  needs external validation against production RL pipelines (revised version pending).
  Directly importable: the budget-allocation corollary — on bridge-style tasks "deepen to
  T=2, then grow k," and at small sampling budgets base and RL are "essentially tied" (the
  expansion signature only appears at large k, the opposite of pass@1 thinking).

### When Pass@k Crossovers Are Real — and Why: Paired Inference and the Markov Kernel of RLVR (arXiv:2609.22547, 2026) (evening)

- **Takeaway:** Statistical audit of the pass@k crossover: adjacent pass@k estimates share
  generations, so "pointwise error bars cannot establish a crossover." A prompt-level
  multiplier bootstrap with simultaneous confidence bands finds that among nine public RLVR
  checkpoints "only one narrowly meets this criterion before multiplicity adjustment," and
  "asymmetric truncation can create, mask, or reverse crossovers." Certified crossovers appear
  for two 1.5B models (k≈10-60) but "two 7B models show no supported loss." Mechanism:
  conditional dispersion depresses pass@k for k≥2; "RLVR improves hard prompts on average,
  while late-k loss comes from a 2%-3% minority of base-solved prompts collapsing onto a
  repeated modal wrong answer and resisting prefix rescue up to 4,096 tokens." In controlled
  same-base runs on 3,000 problems, "all four GRPO arms fall behind near k≈200 and remain
  behind through k=4096, while SFT stays significantly ahead throughout."
- **Applies to us?** Yes, twice. (a) Methodological: the planned base-model pass@k probe must
  use paired inference (prompt-level bootstrap, simultaneous bands) or it will over-read
  noise; the paired variance decomposition ("adding prompts improves power more than deeper
  sampling") sizes the probe. (b) Substantively: the 2-3% collapse-onto-modal-wrong-answer
  minority quantifies the leash mechanism at our scale class (certified at 1.5B, absent at
  7B). The same-base controlled finding that SFT stays ahead of GRPO at large k is the
  strongest published pro-SFT datapoint in this debate and is logged against the constraint —
  with the caveat that it is single-turn competition math, not agentic.

### When RL Fails after SFT: Rejuvenating Model Plasticity for Robust SFT-to-RL Handoff (arXiv:2606.09932, 2026) (evening)

- **Takeaway:** "Checkpoints with excessive SFT often show limited improvement during RL,"
  attributed to "the loss of model plasticity: the reduced ability of an SFT-initialized
  policy to be effectively reshaped by subsequent RL" — such models "tend to produce
  over-confident token distributions and exhibit sharp parameter landscapes, which make them
  harder to optimize in the RL stage." Their fix, Rejuvenation, "restores plasticity while
  preserving useful SFT-acquired priors" via "base-anchored model fusion" plus "targeted
  neuron reset," consistently improving RL on over-trained SFT models across math and
  agentic tasks.
- **Applies to us?** Yes — the mechanism vocabulary for the erasure question exp048 (#E035)
  raised: RL erased our distillation warm start and re-converged to the from-scratch optimum,
  the benign pole of this paper's failure mode (the init was not excessive enough to trap RL).
  Imports if the constraint is ever revisited: pre-register a plasticity check on the
  initialized policy (output confidence/entropy, landscape sharpness) — this paper predicts
  warm starts fail when they make the policy over-confident — and Rejuvenation's base-anchored
  fusion is the published repair if a warm start ever gets stuck. Neither touches the current
  fully-RL path.

### Endogenous Forgetting in RL Post-Training (arXiv:2611.35529, 2026) (evening)

- **Takeaway:** Defines "endogenous forgetting" — "a model loses previously accessible
  behaviors due to non-stationarity that arises because the evolving model determines the
  effective data distribution" — as a barrier to scaling on-policy RL. Controlled isolation:
  supervised learning on an RL run's own successful traces "in temporal order leads to
  substantially more forgetting and lower solution coverage than training with a shuffled
  order." Mitigation: successful-trajectory replay "reduces forgetting and prompt-level
  performance oscillations, achieves comparable or higher final pass@1, and substantially
  improves solution coverage relative to standard RL."
- **Applies to us?** Yes — the general mechanism behind support shrinkage [2507.14843] and our
  exp048 erasure: the policy's own evolution re-determines its data distribution, so
  previously accessible behaviors drop out of visited states. Replay of the model's own
  successful rollouts is the constraint-adjacent repair (no teacher tokens; traces are
  self-generated) — but it is mechanically supervised learning on trajectories, so it needs
  the same explicit ruling the vault gave prefix replay: does self-trace replay inside the RL
  loop count as SFT under the constraint? The temporal-order confound (in-order replay forgets
  more than shuffled) is an implementation gotcha to pre-register. Abstract reports reasoning
  tasks only, no agentic evidence.

### ASTER: Agentic Scaling with Tool-integrated Extended Reasoning (arXiv:2602.01204, 2026) (evening)

- **Takeaway:** Names "interaction collapse" in tool-integrated-reasoning RL: models "fail to
  sustain multi-turn tool usage, instead degenerating into heavy internal reasoning with only
  trivial, post-hoc code verification." Systematically studies how cold-start SFT "induces an
  agentic, tool-using behavioral prior" and how "the interaction density of cold-start
  trajectories shapes exploration and downstream RL outcomes." Headline: "a small expert
  cold-start set of just 4K interaction-dense trajectories yields the strongest downstream
  performance, establishing a robust prior that enables superior exploration during extended
  RL training"; ASTER-4B reaches 90.0% on AIME 2025.
- **Applies to us?** Yes as diagnosis + data-pipeline intel, not as recipe (cold-start SFT is
  constraint-illegal). (a) Interaction collapse is the published twin of our search-breadth
  collapse (3.19 → 1.56 channels tried): degeneration into internal reasoning with trivial
  tool use is a trace-level failure signature to monitor in our rollouts. (b) The transposable
  finding is interaction *density* over volume — 4K interaction-dense trajectories beat larger
  looser sets — an actionable filter axis for synthetic task authoring (prefer tasks forcing
  genuine multi-step tool interaction per rollout) that touches no constraint. Caveats:
  math-TIR domain; parameterization and scale unstated in abstract; our 25-turn partial-credit
  setting is already interaction-dense by construction.

### Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe (arXiv:2604.13016, 2026) (evening)

- **Takeaway:** Two conditions govern OPD success: "(i) the student and teacher should share
  compatible thinking patterns; and (ii) even with consistent thinking patterns and higher
  scores, the teacher must offer genuinely new capabilities beyond what the student has seen
  during training." Via weak-to-strong reverse distillation, "same-family 1.5B and 7B teachers
  are distributionally indistinguishable from the student's perspective." Mechanism:
  successful OPD "is characterized by progressive alignment on high-probability tokens at
  student-visited states, a small shared token set that concentrates most of the probability
  mass (97%-99%)." Failing OPD is recovered by "off-policy cold start and teacher-aligned
  prompt selection." OPD's dense token-level reward "comes at a cost," and long-horizon
  distillation scaling is left open.
- **Applies to us?** Yes — the conditions paper for any future GLM-5.3 → Qwen3.5-4B
  relaxation: cross-family pairings fail condition (i) unless bridged by an off-policy cold
  start — which is exactly the SFT stage the constraint bans, so the literature and the
  constraint now agree that a casual cross-family warm start would likely fail. Condition (ii)
  formalizes Distilled RL's diagnosis [2607.17247]: a distributionally close teacher adds
  nothing. Mechanism caveat: 97-99% of probability mass in a small shared token set means OPD
  mostly sharpens what is already there — an amplification reading of distillation itself.

### Does On-Policy Distillation Really Distill? From Noisy Teacher to Self-Improvement (arXiv:2608.31046, 2026) (evening)

- **Takeaway:** Teacher supervision during OPD carries "substantial noise whose prevalence
  increases with teacher scale," yet "the student policy is insensitive to such noise."
  Learning "concentrates on low log-probability tokens, and using a single fixed negative
  advantage matches the performance of teacher-provided ones. This suggests that OPD works
  largely by suppressing low log-probability tokens, which requires no teacher." Proposes OPSA,
  "a supervision-free method using entropy-adaptive negative advantages" that suppresses tail
  tokens and redistributes mass among head tokens. On Qwen3-1.7B: +35.41 Avg@32 on AIME24 ("a
  263% relative gain"), more than doubles Pass@32 across three benchmarks, and "outperforms
  OPD by 16.77 points in Avg@32 on AIME24."
- **Applies to us?** Yes — the sharpest constraint-legal result this pass: a teacher-free,
  SFT-free, preference-free objective (entropy-adaptive negative advantages on the policy's
  own rollouts) that beats teacher-based OPD on our student's model family. It reframes two
  pain points: (a) entropy decay 0.46 → 0.31 may be partly the *useful* mechanism (tail
  suppression) rather than pure pathology — couples to the validity-aware-entropy diagnostic
  in agentic-rl-methods; (b) it predicts our GRPO gains concentrate in tail-token suppression
  — testable on our traces (token-entropy histograms of passed vs failed rollouts). Caveats:
  single-turn math at 1.7B; nothing shows support *expansion* — it suppresses noise, it does
  not create carrier-task behavior; and tail suppression is anti-exploration, so a naive
  adoption could deepen breadth collapse — pre-register a breadth readout before any trial.

### SDAR: Self-Distilled Agentic Reinforcement Learning (arXiv:2605.15155, 2026) (evening)

- **Takeaway:** On-Policy Self-Distillation "complements RL by introducing dense token-level
  guidance from a teacher branch augmented with privileged context," but transfers poorly to
  multi-turn agents: "compounding multi-turn instability destabilizes supervision, while
  skill-conditioned privileged guidance requires asymmetric treatment for negative teacher
  rejections may arise from imperfect skills retrieval or utilization." SDAR "treats OPSD as a
  gated auxiliary objective while keeping RL as the primary optimization backbone," mapping
  "detached token-level signals into a sigmoid gate, strengthening distillation on
  teacher-endorsed positive-gap tokens and softly attenuating negative teacher rejections."
  On Qwen2.5 and Qwen3 across ALFWorld, WebShop, and Search-QA: "+9.4% on ALFWorld, +7.0% on
  Search-QA, +10.2% on WebShop-Acc" over GRPO, avoiding naive-mixing instability, and
  "consistently outperforms hybrid RL–OPSD baselines across model scales."
- **Applies to us?** Yes — the published multi-turn-agent form of the "skill-conditioned
  self-teacher" constraint ruling flagged in the agentic-rl gap list. The teacher branch is a
  privileged-context view of the student's own policy (no external teacher) — SDPO's family,
  not SFT. Constraint status still hinges on what the privileged context contains: environment
  feedback (our per-assertion failure text) stays inside the constraint; ground-truth hints
  injected at training time fall under the pending hint-authoring ruling. The gated design (RL
  backbone, distillation auxiliary, negative-rejection attenuation) is the shape that would
  survive the constraint and answers a failure mode our noisy assertion feedback would hit.
  Caveats: short-horizon agent benchmarks, not 25-turn partial-credit tasks; per-experiment
  scales and LoRA compatibility unstated in the abstract.

### OPD Before RL: Warm-Starting Rubric-Based RL with On-Policy Distillation (arXiv:2610.02781, 2026) (evening)

- **Takeaway:** Two-stage framework for rubric-scored tasks: rubric-privileged on-policy
  distillation first — "a student without access to the rubric matches a rubric-aware
  teacher's next-token distributions at student-generated prefixes" — then RL on the rubric
  reward, which "improves beyond the observed distillation plateau." Across HealthBench,
  ResearchQA, and RubricHub Science the framework "achieves the highest scores among the
  methods evaluated," and "RP-OPD + RL shows limited signs of reward hacking on RubricHub
  Science, whereas the SFT + RL baseline increasingly receives high rewards for claims of
  rubric compliance without providing the required content."
- **Applies to us?** Partially — design intel for a hypothetical relaxation, plus a
  reward-hacking warning now. Our 712-assertion partial credit is a rubric in exactly their
  sense, so "SFT hacks the rubric, OPD-shaped warm starts do not" is a direct caution for any
  future warm-start experiment here (keep the extensional-verifier audits in reward-design in
  place before densifying). It also bears on RL-after-distillation: RL on top of an OPD-style
  init improved beyond its plateau rather than erasing it — the opposite pattern from exp048,
  plausibly because OPD trains at student-visited states while our refuted warm start was
  off-policy SFT. The rubric-aware teacher with logit access is teacher-token supervision:
  illegal as a recipe.

### Post-Training is About States, Not Tokens: A State Distribution View of SFT, RL, and On-Policy Distillation (arXiv:2605.22731, 2026) (evening)

- **Takeaway:** Reframes post-training methods by "the state distribution on which supervision
  is applied" ("a state is a prompt plus generated prefix"): "SFT trains on fixed dataset
  states, while RL and on-policy distillation (OPD) train on states induced by the current
  learner." Controlled study at Qwen3-0.6B-Base on GSM8K (TruthfulQA/MMLU retention): "a mild
  SFT run improves GSM8K with little forgetting, while a stress SFT run causes substantial
  retention loss"; "OPD from a degraded SFT teacher surpasses that teacher on GSM8K,
  TruthfulQA, and MMLU, despite using the teacher as its only supervision source"; "a
  lightweight on-policy RL run improves GSM8K while preserving retention." Conclusion: "the
  source and locality of training states can be as important as the form of the supervision
  signal."
- **Applies to us?** Partially — the conceptual frame for erasure-vs-preservation: what
  separates our GRPO from an SFT warm start is not the loss form but the state distribution
  (learner-visited vs fixed), which is the axis along which exp048's initialization was
  overwritten. The mild-vs-stress SFT dose-response and the OPD-from-degraded-teacher result
  anticipate 2606.09932 and 2604.13016 at smaller scale. Caveats: 0.6B, single-turn math,
  short single-author paper — vocabulary, not evidence at our scale.

### How Much Backtracking is Enough? Exploring the Interplay of SFT and RL in Enhancing LLM Reasoning (arXiv:2505.24273, 2025; v2 2026) (evening)

- **Takeaway:** Across eight reasoning tasks (Countdown, Sudoku, Arc 1D, Advanced Geometry,
  and others): "a regular SFT warm-up using self-sampled CoT sequences provides a modest boost
  to subsequent RL compared to training without any SFT warm-up; however, such gains saturate
  as tasks become more difficult." A backtracking-centric warm-up — synthetically varying
  explicit backtrack steps in the SFT data — shows "(i) longer CoTs containing backtracks
  stabilize and amplify RL, and (ii) the optimal backtrack depth scales with task difficulty:
  zero for Arc 1D, one for Countdown, and five or more for Sudoku."
- **Applies to us?** Partially — the cleanest published SFT-warm-up-vs-RL ablation set this
  pass, with two transferable lessons: warm-start gains shrink precisely where we need them
  (the hard band — consistent with exp048's null living on hard tasks), and what a warm start
  would need to contain to matter is *recovery behavior* (backtracks), not correct answers.
  Under the constraint both are moot as recipes (self-sampled SFT is still SFT), but the
  dose-response logic — warm starts pay on easy-to-medium and saturate on hard — is another
  argument that the never-pass pool would not have been rescued by the warm start we refuted.
  Puzzle-reasoning domain, single-turn.

### A Survey of On-Policy Distillation for Large Language Models (arXiv:2604.00626, 2026) (evening)

- **Takeaway (profiled from full arXiv HTML this pass, closing the "only skimmed" gap):**
  Formalizes OPD as f-divergence minimization over student-sampled trajectories and organizes
  the field along three axes (objective, signal source, stabilization). Load-bearing facts
  for us: off-policy exposure bias "has been shown to scale roughly with the square of
  sequence length" (the DAgger O(εT²) → O(εT) reduction is the on-policy payoff); G-OPD
  "formalizes an equivalence between standard OPD and dense KL-constrained reinforcement
  learning," with α>1 producing reward extrapolation where "the student discovers previously
  unseen, structurally sound reasoning paths in regions where the teacher's generation
  probability... is low but the outcome reward remains high"; adoption is industry-wide —
  "Qwen3..., DeepSeek-V4..., Gemma 2, and MiMo-V2-Flash all adopting OPD as a core training
  ingredient," with DeepSeek-V4 "replacing its mixed RL stage with pure multi-teacher OPD for
  model consolidation." Failure taxonomy: flawed prefix trap, self-play saturation, diversity
  collapse ("Pass@1 improves at the expense of Pass@k"), calibration-capability gap,
  multi-turn agentic failure modes. Agentic granularity spectrum (trajectory/turn/step/skill):
  TCOD's temporal curriculum ("up to +18 points over vanilla multi-turn OPD" on
  ALFWorld/WebShop/ScienceWorld), SOD's step-level divergence reweighting for tool-call
  cascades (Qwen3-4B teacher), MOPD's peer-conditioned success/failure rollout groups.
  Teacher-free family for the constraint: OPSD/SD-ZERO (bootstrapping "from its own
  generations by exploiting asymmetries in its output distribution across contexts"), OPSFT
  (generate-filter-train), SDFT (reverse-KL on own rollouts, "mathematically equivalent to
  trust-region RL with implicit KL regularization"), PAINT (overlap-adaptive partial-solution
  disclosure, "+2.9 over GRPO" on competition math).
- **Applies to us?** Yes — three ways. (a) It settles a semantics point for the constraint:
  OPD objectives *are* KL-constrained RL with a teacher-defined reward, so "no distillation"
  is properly read as banning teacher-derived signals, not objective shapes — anything with
  environment/feedback-derived rewards keeps the RL framing even when it looks like
  distillation (SDPO, OPSA, and the teacher-free cluster all sit inside this reading; the
  pending hint-authoring ruling still gates privileged-context variants). (b) The frontier
  uses OPD inside our student's own lineage (Qwen3), so the priors our GRPO amplifies were
  themselves distilled — the amplification question recurses one level down, strengthening
  the case for the base-model pass@k probe. (c) The rubric-based black-box corner (ROPD:
  teacher-authored rubrics score student rollouts; "Qwen3-4B student (68.75%) surpass[es] its
  GPT-5.2 teacher (67.08%)" on AIME 2025 with ~10× sample efficiency) is the nearest
  published thing to "stronger models only author/validate" — whether rubric-scoring during
  training counts as task validation (legal) or trajectory supervision (illegal) is now the
  sharpest constraint ruling on the table.

### Pass@k Metric for RLVR: A Diagnostic Tool of Exploration, But Not an Objective (arXiv:2511.16231, 2025) (overnight)

- **Takeaway:** Derives the pass@k objective's gradient and shows it "is fundamentally a
  per-example positive reweighting of the simpler pass@1 objective," providing "a vanishing
  learning signal in regimes where exploration is most critical." Under "exploration
  collapse," "as the policy concentrates probability mass, the gap between pass@k and pass@1
  diminishes" — so "pass@k is a useful diagnostic tool" but "may be an unsuitable direct
  objective."
- **Applies to us?** Yes — the theory that licenses our residue probe and disciplines its
  use: #E079's pass@34 cells are the diagnostic reading (measure support; never train
  against it), and any temptation to optimize pass@k directly would reduce to reweighted
  pass@1 exactly where the information-bound cells need new exploration mechanics instead.
  It also explains why late-stage breadth erosion is invisible to pass@1: as mass
  concentrates, the two metrics converge. Caveats: single-author theory note; single-turn
  framing with no turn-depth axis.

### Nudging the Boundaries of LLM Reasoning (NuRL) (arXiv:2509.25666, 2025; v2 2026; ICLR 2026) (overnight)

- **Takeaway:** GRPO-family RL "cannot learn from problems that are 'unsolvable' to the
  model... no rollouts yield rewards and thus no gradients are produced," so "the model's
  'upper limit' remains unchanged after RL training." NuRL injects self-generated hints —
  given a question and its gold answer, the model produces "a hint containing the core
  knowledge needed to solve the problem" — only for hard samples with a 0% pass rate, then
  regenerates; the hint "boosts pass rates (from 0% to non-zero)," and hints "are
  self-generated, avoiding distributional shift and do not rely on external models." Result:
  "NuRL can raise the model's upper limit, whereas GRPO leaves pass@1024 unchanged from the
  base model"; the best hints "are abstract and high-level, and are most beneficial when
  applied necessarily and after GRPO has converged."
- **Applies to us?** Yes — the published form of the #E081 hint arm, answering the q≈0
  scaffold loop question (loop-questions.md, 2026-12-24) from the boundary side: gate hints
  on measured zero pass rate (our information-bound cells), keep them abstract/high-level,
  apply late and only where necessary. Constraint status: hints are student-generated from
  gold answers (no teacher tokens), but they enter the training prompt — squarely inside the
  pending hint-authoring ruling, and the loop question's "without prompt leakage" phrasing is
  exactly what the ruling decides. Reframes the probe too: a 0/34 cell is a trigger
  condition, not a life sentence. Caveats: single-turn reasoning (6 benchmarks, 3 models),
  not 25-turn partial-credit tool use; gold answers exist for our synthetic tasks as well,
  so the recipe is mechanically available if ruled in.

### Good SFT Optimizes for SFT, Better SFT Prepares for Reinforcement Learning (PEAR) (arXiv:2602.01058, 2026) (overnight)

- **Takeaway:** "After identical RL training, models initialized from stronger SFT
  checkpoints can significantly underperform those initialized from weaker ones"; the cause
  is that "the distribution that generates the offline SFT data can differ substantially
  from the policy optimized during online RL, which learns from its own rollouts." PEAR
  reweights the SFT loss by importance sampling ("token, block, and sequence levels") toward
  data the RL-time policy will actually visit; on Qwen2.5/3 and DeepSeek-distilled models it
  "consistently improves post-RL performance over canonical SFT, with pass@8 gains up to
  14.6% on AIME2025."
- **Applies to us?** Yes — the state-locality axis [2605.22731] made operational: warm-start
  survival depends on SFT-data alignment with the RL policy's visited states, not on SFT
  quality, and PEAR's importance reweighting is the published knob. For exp048: our refuted
  warm start was canonical off-policy SFT, which this paper predicts should misallocate
  mass — though it predicts underperformance after RL, not our benign identical
  re-convergence. Moot as a recipe under the constraint; load-bearing as the design rule any
  future relaxation must satisfy, and as evidence that SFT-stage metrics do not predict
  post-RL value.

### Stage-1 Controls the Entropy Regime, Not the Outcome (arXiv:2606.09059, 2026) (overnight)

- **Takeaway:** Matched two-stage study (Qwen2.5-VL-7B; 72B same-modality teacher for OPD):
  three warm-starts "reach a narrow 53–54% band on Geometry3K internal validation... this
  setup provides little evidence that Stage-1 changes the in-domain endpoint." OPD "enters
  RL with substantially higher policy entropy than either SFT initialization," and at
  initialization shows "higher answer diversity and pass@16 (+2.0 to +5.2 points over SFT)"
  — but "the advantage is absent after RL (endpoint pass@16 values within 1.1 points)."
  Bounded conclusion: "Stage-1 is strongly associated with the entropy regime in this setup,
  but the downstream payoff is small, localized."
- **Applies to us?** Yes — the closest published analog to exp048's null: warm-start
  differences, including a measurable pass@16 support advantage, wash out at the RL endpoint
  while the entropy regime persists. This narrows exp048's novelty to the *identical*
  re-convergence (theirs is a narrow band, not identity) and adds a measurement discipline:
  initialization-time pass@k advantages do not survive RL in their data, so any warm-start
  hypothesis must pre-register an endpoint claim, not an init claim. The entropy-regime
  persistence also couples to our entropy decay: a different init changes the entropy
  trajectory our GRPO starts from. Caveats: single-author, VLM math, deliberately small-data
  regime.

### Learn the Ropes, Then Trust the Wins: Self-Imitation with Progressive Exploration for Agentic RL (SPEAR) (arXiv:2509.22601, 2025; v4 2026) (overnight)

- **Takeaway:** Self-imitation learning (SIL) for agentic LLMs: "a replay buffer stores good
  experience for off-policy update," with curriculum scheduling that "harmonizes intrinsic
  reward shaping and self-imitation" — exploration via frequent tool interactions early,
  exploitation of successful tactics late — while "gradually steering the policy entropy
  across stages" to avoid "either entropy collapsing or runaway divergence" (mechanical
  entropy maximization is "prone to RL instability due to the multi-turn distribution
  shifting"). On ALFWorld/WebShop SPEAR lifts GRPO/GiGPO/Dr.BoT "by up to 16.1%/5.1%/8.6%
  and 20.7%/11.8%/13.9%," at "10%-25% extra theoretical complexity."
- **Applies to us?** Yes — the agentic-LLM instantiation the endogenous-forgetting gap wanted
  for the self-trace-replay ruling: replay of the agent's own successful trajectories is
  published, effective machinery inside the RL loop (not a warm start), with entropy
  scheduling as the stabilizer. Classic-RL precedent agrees — Match-or-Replay (arXiv:2603.27515)
  uniformly replays "successful self-encountered trajectories" in sparse-reward environments —
  so SIL is an RL-family exploration mechanism; but mechanically it is still supervised
  learning on own trajectories, so the ruling question stands unchanged, now with a named
  design to rule on. Caution for us: exploitation-of-successes is the opposite pole from
  OPSA-style tail suppression, and stage-7's zero-sum suggests our stages already over-exploit
  — a SPEAR-style buffer would need the breadth readout the OPSA entry demands. Caveats:
  model scales unstated in the abstract; ALFWorld/WebShop are short-horizon vs our 25 turns;
  adds off-policy replay machinery our trainer lacks.

### EPO: Entropy-regularized Policy Optimization for LLM Agents (arXiv:2509.22576, 2025; v2 2026) (overnight)

- **Takeaway:** In sparse-reward multi-turn settings ("a single task requires 30+ turns of
  interaction within an episode"), an "exploration-exploitation cascade failure": "early-stage
  policy premature convergence, where sparse feedback causes agents to commit to flawed,
  low-entropy strategies," then "late-stage policy collapse, where conventional entropy
  regularization becomes counterproductive, promoting chaotic exploration that destabilizes
  training." EPO combines multi-turn entropy regularization, "an entropy smoothing regularizer
  that bounds policy entropy within historical averages," and "adaptive phase-based weighting";
  "up to 152% performance improvement on ScienceWorld and up to 19.8% on ALFWorld."
- **Applies to us?** Yes — the phase-structure answer to the OPSA breadth-risk gap: entropy
  control in long-horizon agents is time-dependent, and a uniform intervention applied late
  (our entropy is already 0.31) can be actively destabilizing — so an OPSA-style suppression
  and a breadth-restoring bonus both need phase-aware gating, and the
  bounded-by-historical-averages smoother is a config-level guardrail candidate for #E080's
  breadth re-dose. Its episode length (30+ turns) is the closest match to our 25-turn
  rollouts in this note. Caveats: model scales unstated in the abstract; sparse outcome
  rewards, not partial credit; adjacent to the entropy menu in agentic-rl-methods (AEPO,
  STARE) but distinct in the cascade diagnosis.

### RAGEN-2: Reasoning Collapse in Agentic RL (arXiv:2604.06268, 2026) (overnight)

- **Takeaway:** "Entropy only measures diversity within the same input, and cannot tell
  whether reasoning actually responds to different inputs"; with stable entropy, "models can
  rely on fixed templates that look diverse but are input-agnostic" — "template collapse, a
  failure mode invisible to entropy and all existing metrics." Decomposes reasoning quality
  into within-input diversity (entropy) and cross-input distinguishability (mutual
  information proxies), which "correlates with final performance much more strongly than
  entropy." Mechanism: "low reward variance weakens task gradients, letting regularization
  terms dominate and erase cross-input reasoning differences"; SNR-Aware Filtering selects
  high-signal prompts per iteration using reward variance.
- **Applies to us?** Yes, twice. (a) The breadth-readout upgrade the OPSA entry demanded:
  any tail-suppression or entropy intervention trial must pre-register a cross-input metric
  (MI proxies), because suppression could pass every within-input check (entropy, distinct
  reads per task) while flattening input-dependence across tasks. (b) The SNR mechanism ties
  our zero-variance groups to collapse directly: deterministic single-check all-fail groups
  are the "low reward variance" regime where regularization dominates the (zero) task
  gradient — the diagnosis-side mirror of the filter-metric audit in reward-design. The
  filtering method itself extends the zero-variance menu in agentic-rl-methods; this note
  keeps the diagnostic half. Caveats: parameterization and scales unstated in the abstract;
  no LoRA or partial-credit evidence.

### Sparsity Curse: Understanding RLVR Model Parameter Space from Model Merging (arXiv:2606.18521, 2026; KDD 2026) (overnight)

- **Takeaway:** RLVR induces "highly sparse and off-principal parameter updates compared to
  SFT" — and this makes merging worse, not better: "the sparse RLVR updates are spread
  farther apart in parameter space, forming near-orthogonal shortcuts that make aggregation
  inherently fragile." "Unlike SFT models that converge to shared, flat basins and merge
  naturally, RLVR models suffer severe degradation under standard merging methods."
  SAR-Merging repairs this via "Fisher Information-based sensitivity arbitration, followed by
  magnitude-aware sparsification and rescaling to preserve fragile reasoning pathways."
- **Applies to us?** Yes — direct evidence for the pending adapter-averaging ruling, and it
  cuts against the naive version: uniform averaging of RLVR-trained weights is published to
  degrade (near-orthogonal update directions), so a granted ruling should specify the
  sensitivity-aware form, and any local trial needs a paired nine-block regression gate
  against merged-model degradation. It also adds a parameter-space mechanism to this note's
  core question: RL writes sparse, scattered updates where SFT writes shared-basin ones — one
  more reason warm-start (SFT-basin) mass and RL-learned mass need not compose, and one more
  mechanism for why exp048's init was overwritten rather than built upon. Caveats: math and
  coding RLVR models; full-parameter merging of independently trained experts (and
  single-task enhancement); LoRA rank-16 adapters untested; same-run checkpoint averaging
  (our actual ask) is a different operation from cross-expert merging. Adjacent LoRA-side
  baseline: metrics-weighted checkpoint averaging beats uniform merging in PEFT but is
  SFT-domain (arXiv:2504.18580).

### Merging RLVR-Trained Experts via Policy-Shift-Guided Spectral Alignment (PSA) (arXiv:2612.03299, 2026; NeurIPS 2026) (overnight)

- **Takeaway:** "Existing merging methods fail to preserve RLVR-acquired behaviors by
  attenuating expert-base log-probability shifts at token positions where an expert diverges
  from the base model." PSA preserves those shifts: it "constructs a policy-shift-weighted
  Gram matrix using token-level log-probability differences" to guide "the low-rank
  truncation of each expert update," "polar-orthogonalizes the truncated bases across experts
  to reduce cross-expert conflict," and "rescales each retained update to the Frobenius norm
  of its original task vector before aggregation." Across "five Qwen2.5-7B and three
  Qwen3-1.7B RLVR experts, PSA outperforms existing merging techniques in macro-averaged
  performance across benchmarks, while retaining expert-induced token-level policy shifts."
- **Applies to us?** Yes — the constructive half of the adapter-averaging evidence: if
  averaging is granted, policy-shift-preserving alignment is the published recipe, and its
  diagnostic (log-prob shift attenuation at reasoning-pivotal tokens) doubles as a cheap
  check for *any* averaged adapter here — measure whether averaging attenuates the token
  positions where our adapter diverges from base, which is exactly where the rare
  information-bound successes would live. On our own model family (Qwen) at 1.7B/7B, though
  full-parameter experts; LoRA adapters, partial-credit agents, and same-run checkpoint
  averaging are all untested.

### Efficient RL Training for LLMs with Experience Replay (arXiv:2604.08706, 2026) (midday)

- **Takeaway:** "Experience Replay - the practice of storing rollouts and reusing them
  multiple times during training - ... remains largely unexplored in LLM post-training due to
  the prevailing belief that fresh, on-policy data is essential." Challenges that assumption:
  "strict on-policy sampling is suboptimal when generation is expensive," and "a well-designed
  replay buffer can drastically reduce inference compute without degrading - and in some cases
  even improving - final model performance, while preserving policy entropy." Formalizes the
  design as "a trade-off between staleness-induced variance, sample diversity and the high
  computational cost of generation."
- **Applies to us?** Yes — the third, constraint-clean form of the pending replay ruling.
  Reusing the policy's own rollouts inside the RL objective is off-policy RL, not supervised
  learning: successes and failures are stored alike, the RL loss is unchanged, and entropy is
  preserved — unlike SPEAR's self-imitation buffer [2509.22601], which is mechanically
  supervised updates on own successes. The ruling can now be split: replay-as-RL-efficiency
  (constraint-clean; generation is our cost driver too) vs replay-as-supervision (still needs
  the human). Caveats: abstract reports no agentic or partial-credit evidence; staleness
  tuning is a new failure axis our trainer has never carried.

### RL Fine-Tuning Heals OOD Forgetting in SFT (arXiv:2509.12235, 2025; v3 2026) (midday)

- **Takeaway:** Checkpoint-wise SFT→RL analysis: "OOD performance often peaks early during
  SFT and then declines despite continued improvement in ID reasoning. RL typically does not
  surpass this early SFT peak; rather, it restores OOD capability lost during later SFT, and
  only from a bounded range of SFT checkpoints." Mechanism: "this forgetting-and-recovery
  pattern correlates with rotations of singular vectors, while singular values remain largely
  stable."
- **Applies to us?** Yes — the recovery-side vocabulary for exp048's erasure null: RL behaves
  as an operator that returns the policy to a capability state rather than one that builds on
  its initialization. The "bounded range of SFT checkpoints" from which recovery works is a
  concrete pre-registration (a dose window) for any future constraint relaxation, and the
  singular-vector-rotation mechanism couples directly to the Sparsity Curse's parameter-space
  view [2606.18521]. Caveats: reasoning-domain SFT→RL pipelines; no agentic or LoRA evidence.

### Reinforcement Learning Finetunes Small Subnetworks in Large Language Models (arXiv:2505.11711, 2025; NeurIPS 2025) (midday)

- **Takeaway:** RL's gains "result from updating only a small subnetwork comprising just 5
  percent to 30 percent of the parameters, with the rest effectively unchanged" — "parameter
  update sparsity induced by RL," observed "across all 7 widely used RL algorithms (e.g., PPO,
  GRPO, DPO) and all 10 LLMs from different families." "Finetuning the subnetwork alone
  recovers the test accuracy, and, remarkably, produces a model nearly identical to the one
  obtained via full finetuning," and subnetworks "from different random seeds, training data,
  and even RL algorithms show substantially greater overlap than expected by chance." Updates
  are sparse yet "nearly full-rank," attributed "primarily ... to training on data that is
  near the policy distribution," with KL regularization and gradient clipping having "limited
  impact."
- **Applies to us?** Yes — mechanism-grade support for exp048's identical re-convergence: RL
  writes into a small, seed-stable, algorithm-stable parameter subspace determined by the
  policy's own distribution, so initialization mass outside that subspace is expected to wash
  out — identical convergence is a property of the RL update, not a quirk of our run. It is a
  published identical-convergence datapoint, but across parameterizations (subnetwork vs full),
  not initializations (warm vs cold), so exp048's exact null stays novel. Also couples to LoRA
  r16: if RL intrinsically moves 5-30% of parameters, rank-16 storage is not obviously the
  binding constraint — reinforcing the lora note's storage-vs-optimization split. Caveats:
  single-turn RLHF/reasoning settings; LoRA untested.

### Tailor: Tailored Primitive Initialization is the Secret Key to Reinforcement Learning (arXiv:2511.12429, 2025) (midday)

- **Takeaway:** RL performance has "a strong dependence on model initialization: some models
  achieve rapid improvements with minimal RL steps, while others require significant training
  data to make progress." Argued "through the lens of reasoning token coverage": initializing
  with "diverse, high-quality reasoning primitives is essential for achieving stable and
  sample-efficient RL training." Tailor "automatically discovers and curates novel reasoning
  primitives, thereby expanding the coverage of reasoning-state distributions before RL,"
  yielding "more diverse and higher-quality warm-start data, resulting in higher downstream RL
  performance."
- **Applies to us?** Partially — the warm-start design axis gets its mechanism name: what a
  warm start would contribute is coverage of reasoning-state distributions, not answers. That
  is the same quantity the base-model pass@k probe measures, and it predicts exp048-style
  erasure when the covered states are never visited by the RL policy (PEAR's state-alignment
  condition [2602.01058]) — Tailor is the construction procedure PEAR implies. Recipe is
  constraint-illegal (SFT init); math/logical reasoning only, no agentic evidence.

### AutoTool: Automatic Scaling of Tool-Use Capabilities in RL via Decoupled Entropy Constraints (arXiv:2603.13348, 2026; ICLR 2026) (midday)

- **Takeaway:** Tool-use RL faces "(a) direct RL training often struggles to scale up thinking
  length sufficiently to solve complex problems, and (b) scaled-up models tend to overthink
  simpler problems, resulting in substantial token inefficiency." AutoTool "first employs
  warm-up supervised fine-tuning to help models distinguish between simple and complex
  problems, followed by RL that enable models to automatically determine appropriate
  reasoning trajectories," with "an entropy-based long-short reasoning fusion RL strategy."
  Result: "significant 9.8% accuracy improvements while reducing computational overhead by
  ~81%."
- **Applies to us?** Partially — a new warm-start function for the taxonomy: the SFT warm-up
  buys difficulty perception (when to think long), not capability or format; RL then
  auto-scales trajectory length. That is the RL-side of our turn-cap tension (22% cap-share)
  without the SFT stage: difficulty-conditioned compute is what #E077's budget shaping and the
  reasoning-models budget-internalization line chase. The entropy-based long-short fusion is a
  config-level candidate for #E080's breadth re-dose. Constraint-illegal as recipe; the
  abstract does not ablate warm-up vs no-warm-up.

### AEM: Adaptive Entropy Modulation for Multi-Turn Agentic Reinforcement Learning (arXiv:2605.00425, 2026) (midday)

- **Takeaway:** Supervision-free credit assignment for agentic RL: "lifts entropy dynamics
  from the token level to the response level, aligning uncertainty estimation with the
  effective action granularity of LLM agents," showing "entropy drift under natural-gradient
  updates is governed by the interaction between the sampled-response advantage and its
  relative surprisal." AEM "derives a practical response-level uncertainty proxy and uses it
  to rescale advantages, leveraging the evolving balance between positive and negative samples
  to naturally transition from exploration to exploitation." Improves strong RL baselines on
  "ALFWorld, WebShop, and SWE-bench-Verified with models ranging from 1.5B to 32B," including
  "a +1.4% gain when integrated into a state-of-the-art software-engineering RL training
  framework."
- **Applies to us?** Yes — the first partial answer to the OPSA-in-agents gap: an
  entropy-adaptive, supervision-free modulation published for multi-turn agentic RL at our
  scale class, including a coding-agent benchmark. It differs from OPSA [2608.31046] in
  direction (advantage rescaling for exploration-exploitation, not tail suppression for
  denoising) and in granularity — so OPSA-style suppression in agents remains untested, but
  the granularity rule is direct: token-level entropy in agents is sampling noise, response
  level is the action granularity. A phase-free companion to EPO's phase gating [2509.22576]
  for #E080. Caveats: sparse outcome rewards, not partial credit; LoRA unstated.

### SELF: Environmental Feedback Modeling Matters in Agentic Hindsight Self-Distillation (arXiv:2610.11384, 2026) (midday)

- **Takeaway:** For hindsight self-distillation, "simply conditioning the teacher on feedback
  is insufficient." SELF "jointly optimizes environmental feedback modeling and hindsight
  self-distillation": the model "learns to predict environmental responses while distilling
  guidance from a feedback-conditioned self-teacher into the policy," with "a mutually
  reinforcing mechanism: environmental feedback modeling strengthens hindsight supervision and
  policy learning, while self-distillation enhances the model's ability to model environmental
  feedback." With Qwen3-8B, "SELF outperforms SDPO and GRPO by 6.4 and 4.1 percentage points
  in τ-bench success rate, and by 10.71 and 3.57 percentage points in AppWorld task goal
  completion."
- **Applies to us?** Yes — the strongest constraint-legal middle-path entry yet: no external
  teacher, no SFT stage, no preference tuning; the privileged context is environment feedback
  (our per-assertion failure text is exactly that), and the added feedback-modeling objective
  is a world-model-style auxiliary our pipeline could carry. It upgrades SDPO's evidence
  [2601.20802] from short-horizon tasks to agent benchmarks adjacent to our domain (τ-bench)
  and beats GRPO there — the first feedback-conditioned result to do so on our model family.
  Caveats: 8B full-parameter; binary success metrics, not partial credit; the feedback-modeling
  head adds architecture our trainer lacks.

### HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent (arXiv:2612.37194, 2026) (midday)

- **Takeaway:** OPD for long-horizon agents faces "(i) unconditional alignment with the
  teacher restricts exploration and copies redundant habits; and (ii) forward teacher
  distributions from the student's partial context can be inaccurate and propagate errors
  during on-policy training." HI-OPD "pairs standard OPD supervision as an imitation term with
  calibrated turn-level hindsight credit from the teacher based on the complete trajectory and
  outcome as a progress term," balanced by "a dynamic imitation weight" that reduces imitation
  as the student strengthens. "Across Qwen3-0.6B, 1.7B, and 4B on ALFWorld, WebShop, and
  ScienceWorld, HI-OPD outperforms reinforcement learning (RL) and OPD baselines overall and
  surpasses the 30B teacher across all three benchmarks at 4B."
- **Applies to us?** Yes, as the strongest honest counter-datapoint to the constraint at our
  exact student scale: at Qwen3-4B in agentic settings, teacher-token supervision with
  hindsight credit beat RL baselines — the fully-RL bar has a published, quantified cost. It
  also refines why PASS@(k,T)'s SFT arm regressed [2604.14877]: imitation must be
  complete-trajectory-informed and annealed, never unconditional. Recipe is constraint-illegal
  (30B teacher, token-level supervision); the transferable halves are the hindsight-credit
  shape and the dynamic imitation weight, both SDAR/SELF-compatible. Caveats: short-horizon
  benchmarks vs our 25 turns; binary outcomes; the teacher is larger than our author model.

### CD-OPD: Causally De-duplicated On-Policy Distillation (arXiv:2612.08461, 2026; AAAI 2027) (midday)

- **Takeaway:** Standard OPD "supervises every downstream disagreement, repeatedly charging
  one upstream error and wasting teacher computation." CD-OPD "measures how teacher repairs at
  individual steps change final verifier success and learns a minimum-norm linear predictor
  over student representations to locate the highest-impact step," then "applies the standard
  reverse-KL loss only at the predicted positive-effect step in the original student
  trajectory; repaired branches provide causal credit but never serve as training targets."
  With a Qwen3-1.7B student: Avg@16 "from 27.7% to 34.4% across eight mathematical reasoning
  benchmarks," code pass@1 "from 52.9% to 58.2%," at "0.49 times the teacher-processed tokens
  and 0.73 times the training FLOPs of full OPD."
- **Applies to us?** Partially — teacher-based (illegal as recipe), but the causal-step
  locator is the distillation-side answer to our turn-level credit gap: find the single step
  whose repair flips verifier success, spend all supervision there. The design splits cleanly
  under the constraint: the credit-locating half is computable from our own rollout data
  (which step decides the outcome) without teacher targets, and it would densify exactly the
  carrier-task credit GRPO lacks. Caveats: single-turn math/code; teacher repairs assumed
  available.

### What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast (EpiC) (arXiv:2612.40749, 2026) (midday)

- **Takeaway:** OPSD's privileged context ("reference solutions or environment feedback")
  "does not reliably improve reasoning and can even degrade performance." Uncovers "the
  Epistemic Contrast Law: the difference in the level of reflection between teacher and
  student, measured before training, strongly predicts the student's performance after
  training" — "reflection contrast, rather than solution content, governs the effectiveness of
  OPSD, while single-context distillation remains capped by the teacher." EpiC "contrasts a
  frozen model under deliberative and direct contexts to form a static target without
  reference solutions or verifiers," improving over standard OPSD "across 14 configurations
  spanning six models, three families, and four regimes."
- **Applies to us?** Yes, twice. (a) The mechanism-side caution for the pending hint-authoring
  ruling: NuRL-style hints [2509.25666] are privileged context, and this law says the benefit
  channel is reflection contrast, not solution content — a granted hint arm should
  pre-register a reflection-contrast readout, and hints that fail to induce reflection are
  predicted to do nothing. (b) EpiC is the most constraint-legal distillation shape yet
  published (frozen self under two contexts; no references, no verifiers, no teacher) — though
  single-turn competition math only, and it sharpens rather than answers whether
  deliberative-context conditioning counts as self-supervision under the constraint.

### DataPrep-Bench and the Distributional Alignment Score (arXiv:2607.20465, 2026) (midday)

- **Takeaway:** Benchmarks LLM-driven training-data preparation, where "quality refers to
  downstream training utility rather than surface-level textual properties"; for data-quality
  evaluation, "scoring functions are scored by Pearson correlation with downstream performance
  on a shared candidate pool." Releases "the Distributional Alignment Score (DAS), a
  distribution-based evaluator that uses MMD between a candidate dataset and a domain proxy,"
  attaining "the strongest cross-model correlation in four of six domains" and standing as
  "the only metric clearing r > 0.70 simultaneously in Math, Science, and Medical."
- **Applies to us?** By analogy — the nearest published instrument for the Jump Start
  alignment gap [2604.02527]: a distribution-alignment score between candidate training data
  and a target-domain proxy, validated against actual downstream training utility. Our import:
  score each synthetic band against the real benchmark's task distribution and test whether
  alignment predicts never-pass composition — Jump Start's threshold logic with a published
  scorer to adapt. Caveats: dataset-level, not task-level; fine-tuning data selection, not RL
  task distributions; and their "quality = downstream utility" framing is exactly what our
  re-banding band statistics violate (DAPO's decorrelation warning [2503.14476]).

### TriGRPO: Hindsight Credit Assignment over Trees for Agentic RL (arXiv:2611.02706, 2026) (evening)

- **Takeaway:** Long-horizon LLM-agent RL faces the dilemma that "successful experiences are
  essential for policy improvement, yet limited policy capabilities make such experiences
  difficult to discover," with sparse outcome rewards leaving "sampled trajectories with
  little relative feedback for learning." TriGRPO "turns scarce successes into exploration
  and learning signals through hindsight credit assignment within and across rollout trees":
  hindsight-guided branching starts a sibling branch "when an ongoing trajectory reaches a
  matched decision state" and "a successful action discovered during rollout... continues
  autonomously, enabling further exploration and parent-sibling comparisons." Three group
  types organize optimization: "root groups capture within-prompt relative returns, node
  groups assign credit from parent-sibling outcome differences, and cross groups supplement
  sparse feedback with historical performance on related tasks" — "consistent gains in task
  performance and rollout efficiency across model scales."
- **Applies to us?** Yes — the dated open this pass prioritized (teacher-free hindsight
  credit) now has its published pole: credit is derived from the policy's own scarce
  successes via tree structure — no teacher tokens, no SFT stage, constraint-clean. It is a
  rollout-policy complement to the granted hint arm for the information-bound pool:
  hindsight-guided branching manufactures within-group variance where the base rate is ~0
  (a successful action seeds a comparison), and cross groups import historical
  related-task performance — our re-banding bands carry exactly that structure. The
  feedback-conditioned combination (SELF's axis [2610.11384]) remains unpublished — the
  sharpest open design point now has published ingredients to combine. Caveats: model
  scales, benchmarks, turn depth, and LoRA compatibility all unstated in the abstract; tree
  rollouts are trainer machinery our loop lacks; adjacent to the credit-assignment cluster
  in agentic-rl-methods.md but registered here because it answers this note's open.

### Spinning Straw into Gold: Relabeling LLM Agent Trajectories in Hindsight for Successful Demonstrations (arXiv:2607.04235, 2026; ICLR 2026) (evening)

- **Takeaway:** Uses "a source of supervision overlooked in existing post-training methods:
  unintended yet successful goals embedded in agent rollouts." Hindsight Supervised Learning
  (HSL) has "an auxiliary LLM review[] each completed trajectory and relabel[] it with all
  of the natural-language goals the agent actually achieved," then pairs trajectory with
  relabeled goals for additional fine-tuning, with "irrelevant-action masking and sample
  reweighting" against suboptimality. "HSL improves both SFT and DPO, with larger gains on
  long-horizon tasks with more diverse goal spaces," and "on ALFWorld, it surpasses
  baselines trained on the full dataset while using only one quarter of the ground-truth
  demonstrations."
- **Applies to us?** Partially — the supervision-side pole of the same open: hindsight
  supervision derivable without a teacher in the target domain, but it pays in SFT/DPO
  token targets on the agent's own traces — mechanically the self-trace-replay ruling's SFT
  form, constraint-illegal as a recipe until ruled. The constraint-relevant split: the
  relabeling half (a stronger model tags which goals a rollout actually achieved) is
  author/validate/filter-adjacent and could legally steer *task selection*; using the
  (trajectory, goal) pairs as token targets is the illegal half. Also the closest published
  kin of the residue probe's logic — the pass@34 cells are "unintended yet successful
  goals" waiting to be mined from our own rollouts. Caveats: short-horizon ALFWorld-style
  tasks; the auxiliary relabeler is a stronger model in the loop (our task-authoring
  pipeline already uses one); no RL integration reported.

### WorldOPD: On-Policy Distillation for Agents in Teacher-Simulated Worlds (arXiv:2612.33946, 2026) (evening)

- **Takeaway:** In OPD "a student agent learns from a teacher's token-level feedback on its
  own actions," but "the student's next decision... depends on how the environment
  responds" — a recorded trajectory cannot supply that response, and "building an
  environment for every domain is costly." WorldOPD asks "can the same teacher generate the
  world in which the agent learns?": "the teacher generates worlds and tasks and simulates
  the consequences of student actions," and "as the world's designer, the teacher draws on
  privileged information to guide the student's decisions." Training in these worlds
  "outperforms replay on public datasets with fewer supervised tokens per epoch and yields
  better cross-environment generalization than OPD in a single real environment"; as "a
  mid-distillation paradigm, WorldOPD provides a shared initialization for rapid adaptation
  to different environments" and "mitigates cross-domain interference in mixed
  reinforcement learning, enabling a single generalist agent to achieve specialist-level
  performance across domains."
- **Applies to us?** Yes — the sharpest fresh constraint-ruling axis this pass: teacher
  knowledge enters through the *environment response channel* rather than trajectory
  targets, which lands exactly on our "stronger models only author/validate/filter tasks"
  line. Two findings bear directly: cross-environment generalization from simulated worlds
  beats OPD in a single real environment (the synthetic-worlds bet, published), and a
  world-shaped "shared initialization" is a warm-start form made of environment structure
  rather than teacher tokens — the first published middle-path variant that is
  initialization-shaped but not SFT-shaped. The privileged-guidance half ("guide the
  student's decisions") is still supervision and stays illegal as a recipe; the ruling
  question WorldOPD puts on the table is where world-authoring ends and trajectory
  supervision begins — our pipeline (teacher authors tasks; an executable environment
  responds) is the already-legal half of the same axis. Caveats: model scales, domains,
  turn depth unstated in the abstract; "fewer supervised tokens per epoch" confirms a
  supervised signal remains; no partial-credit evidence.

### Beyond Teacher Preference: Adapting On-Policy Distillation to Student Capability (SCOUT-OPD) (arXiv:2612.21617, 2026) (evening)

- **Takeaway:** "The teacher's next-token preferences are not always reliable learning
  targets, as top-ranked teacher tokens sometimes lead toward incorrect final answers" —
  empirically, "lower-ranked teacher tokens sometimes yield higher performance,
  particularly at prefixes with high student entropy and low KL divergence between student
  and teacher." SCOUT-OPD corrects this "using student continuation outcomes for
  uncertainty-aware target correction": at selected prefixes it "tilt[s] the teacher's
  target distribution toward tokens with higher estimated continuation success rates."
  With a Qwen3-8B teacher: "absolute gains of 2.95%, 4.20%, and 4.66% in macro Pass@8 over
  vanilla OPD across the 0.6B, 1.7B, and 4B Qwen3 students," correcting "only ~0.004% of
  tokens" and "reducing training cost by 2.0-7.6x compared with three outcome-corrected
  OPD baselines."
- **Applies to us?** Partially — teacher-based (illegal as recipe), but the diagnosis and
  the locator transfer. Diagnosis: teacher-token unreliability concentrates at
  high-student-entropy/low-KL prefixes — a third mechanism datapoint against casual
  cross-family warm starts (with EpiC's contrast law [2612.40749] and the noisy-teacher
  result [2608.31046]), and it prices teacher-token supervision at our student's exact
  family and scale (4B). Locator: selecting *where* dense signal pays by student
  continuation outcomes is computable from our own rollouts without a teacher — the same
  shape as CD-OPD's causal-step locator [2612.08461], now with an uncertainty criterion
  beside the causal one. Caveats: single-turn math; 8B teacher; no agentic or
  partial-credit evidence.

### When Do Tools Help? Post-Training a 4B Vision-Language Agent for Brain MRI Lesion Localisation (arXiv:2612.19153, 2026) (evening)

- **Takeaway:** "A gain measured with tools available need not come from the tools." A 4B
  VLM reads one MRI slice, "may run Python on its pixels for up to seven turns," then
  answers with boxes and confidences. "The tool benefit (AP@0.3 with minus without tools)
  rises from 2.5 points after supervised fine-tuning to 11.0 after RL in the principal
  run," and replacing tool outputs with "a fixed placeholder or digit-resampled shams
  costs the RL checkpoint 3.2 and 4.2 points more than the supervised one." But "two
  replicate RL runs raise the tool benefit less (by 0.9 and 3.2 points)... and show no
  added dependence on returned outputs; averaged over the three runs, that added
  dependence is indistinguishable from zero." Also: "answer-turn privileged
  self-distillation curtailed search and reversed the tool benefit, and crediting search
  turns by their support for the agent's own answer raised false positives and lowered AP."
- **Applies to us?** Yes, three ways — the nearest published neighbor yet to the missing
  25-turn ablation, and a caution set at our scale class (4B, LoRA per its HTML, a
  multi-turn tool loop, RL-vs-SFT with replicates). (a) Replication discipline: the
  headline RL-over-SFT gap collapsed across replicate runs, with averaged tool-output
  dependence "indistinguishable from zero" — single-run RL-vs-baseline gaps at 4B
  multi-turn are not decision-grade; the published twin of our paired nine-blocks rule.
  (b) Privileged self-distillation harm: answer-turn privileged self-distillation
  "curtailed search and reversed the tool benefit" — the first published negative
  datapoint for the OPSD/SDAR/EpiC family inside a tool-agent loop, and a direct design
  warning for the granted hint arm (hint-induced reflection must not curtail search —
  pre-register the breadth readout). (c) Own-answer credit harm: crediting search turns by
  support for the agent's own answer "raised false positives and lowered AP" — a caution
  for SDPO-family own-answer dense credit [2601.20802]. Caveats: VLM medical domain; seven
  turns; AP metrics, not partial credit; single-author; the SFT-vs-RL comparison is
  tool-benefit-focused, not capability-focused.

### A Pinch of SFT, A Dash of RL: When Reinforcement Learning Helps Long-Horizon Advertising Agents (arXiv:2609.22194, 2026; EMNLP 2026 Industry Track) (evening)

- **Takeaway:** "SFT calibrates tool syntax and teacher-supported behavior, whereas
  reinforcement learning (RL) can explore reward-supported behaviors beyond demonstrations;
  applied uniformly, however, RL can perturb already-calibrated skills." Retrospectively,
  checkpoint trajectories "separated into three regimes: Imitation, where SFT captured
  reliable teacher behavior; Lift, where both stages helped; and Discovery, where useful
  reward-observable behavior lay outside reliable teacher support." They route features
  prospectively "using teacher support and reward-observable headroom to route features to
  SFT only, SFT then RL, increased RL allocation, or further environment development," and
  "across 18 subsequent feature-specific experiments, the diagnostic predicted 15/18
  observed trajectories." On GPT-OSS-120B, targeted SFT-then-RL beat a frontier control on
  7/8 advertiser skills (largest +11.27 points; 95% CI [+9.72, +12.82]); targeted RL
  "reduces standard leakage from 11.8% to 2.9% and adversarial leakage from 22.9% to 6.8%
  relative to SFT while preserving actionability (86.2% to 85.7%)"; in a matched
  uniform-versus-targeted comparison, "targeted RL improved the seven-skill mean delta
  from +1.62 to +3.57 while using 43% less incremental RL compute."
- **Applies to us?** Partially — the SFT-vs-RL question gains a regime taxonomy at
  long-horizon enterprise tool-use scale: Imitation / Lift / Discovery, with a two-axis
  router (teacher support × reward-observable headroom). For us the taxonomy is
  diagnostic, not a recipe: the never-pass pool is predicted Discovery territory ("useful
  reward-observable behavior lay outside reliable teacher support") — where their router
  sends "increased RL allocation, or further environment development," i.e. it routes our
  residue to exactly the fully-RL + environment-side program we are running, and it gives
  a pre-registration template (classify tasks into regimes before crediting or blaming
  either stage). Caveats: 120B, not 4B; advertising domain on production-mirroring beta
  APIs; teacher-supported SFT is their baseline arm (illegal as recipe); the "pure RL
  collapses when nearly every rollout fails" claim appears in the full text, not the
  abstract — snippet-seen, flagged, not asserted here.

### Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models (OPSD) (arXiv:2601.18734, 2026; ICML 2026; v4 2026-11) (evening)

- **Takeaway:** The primary of the survey-nested OPSD [2604.00626]: "a single LLM acts as
  both teacher and student with different contexts. The teacher policy conditions on
  privileged information (e.g., verified reasoning traces) while the student policy sees
  only the question; training minimizes the per-token divergence between these
  distributions over the student's own rollouts." Motivation: OPD "typically requires a
  separate, often larger, teacher LLM and does not explicitly leverage ground-truth
  solutions available in reasoning datasets." Result: "superior token efficiency compared
  to reinforcement learning methods and better performance over off-policy distillation
  methods" on multiple mathematical reasoning benchmarks.
- **Applies to us?** Yes — upgrades the survey-reported teacher-free cluster to a
  primary-verified anchor, and sharpens the two rulings it touches. (a) The
  privileged-context axis is explicitly ground-truth-derived ("verified reasoning
  traces"), so OPSD is the exact territory of the granted hint ruling: privileged
  information lives in the teacher context and never becomes a student-side target — the
  granted arm's contract is OPSD minus the token-level loss. (b) "Superior token
  efficiency compared to reinforcement learning" quotes the constraint's cost at
  single-model scale — the cheapest a legal relaxation could plausibly be priced, from the
  primary rather than the survey. Caveats: single-turn math; the constraint question
  (does privileged-context self-teaching count as self-supervision or trajectory
  supervision?) stays with the human; SDAR [2605.15155] remains the published gated-agentic
  form.

### Multi-Turn Agent Self-Distillation with Compressed Hindsight (HINT) (arXiv:2606.11559, 2026; v2 2026-11) (overnight)

- **Takeaway:** The curriculum-night routed lead, verified. In multi-turn agent RL, on-policy
  self-distillation's "natural multi-turn variant fails: when the teacher is given a complete
  successful demonstration at every turn, training makes the agent worse than the untrained
  model" (τ-bench-Retail 27.2 → 22.5, WebShop 21.8 → 17.4 at Qwen3-4B) — "the teacher ends up
  rewarding the student for copying the demonstration, even when a copied action is not right
  in the student's context." HINT instead has a reflector — "by default the policy itself" —
  read the completed trajectory and outcome and emit short turn-level diagnoses; a self-teacher
  (EMA copy) re-scores the student's original tokens conditioned on the diagnosis, so "the
  teacher then sees what went wrong at each turn, not the actions that followed," and the
  diagnosis "is used only as privileged context for the teacher and is not directly imitated."
  "On τ-bench and WebShop, HINT matches GRPO with one-eighth as many rollouts" (4B: 34.9 vs
  33.2 τ-bench-Retail at ~half the GPU-hours) and its objective "remains defined whenever a
  turn receives a non-empty diagnosis, including failed trajectories and the single-rollout
  setting G=1," where "GRPO's advantage is identically zero" — under tight training turn
  budgets "GRPO flattens while Hint keeps improving." Supervising on the reflector's corrected
  actions instead (SFT form) loses 5.8 points; "roughly a third of self-generated hints are
  incorrect or vacuous," and a wrong hint "perturbs the supervision of one turn instead of
  becoming a target"; the share of teacher-student divergence landing on the erroneous
  decision rises "from 2.2% to 37.6%."
- **Applies to us?** Yes — this closes the note's sharpest open design point: hindsight
  credit + feedback-only conditioning is now published as one package, in agentic settings, at
  our student's exact scale (Qwen3-4B on τ-bench; reflector = the policy itself; no external
  teacher). Three imports. (a) The negative result is the constraint's argument made causal:
  demonstration-shaped privileged context actively harms (copying reward) while feedback-shaped
  helps — the same form rule as NuRL's abstract hints [2509.25666], EpiC's contrast law
  [2612.40749], and the curriculum note's HINT/Affinity meta-hints [2510.09388 — unrelated
  paper, same nickname], now with a mechanism attached; it is also a direct content warning
  for the granted hint arm (#E081): HINT's reflector prompt bans exposing "future actions or
  observations verbatim," and its SFT-on-corrected-action variant is the demonstration-shaped
  failure in miniature. (b) G=1-defined supervision is the distillation-side zero-variance
  repair SDPO promised [2601.20802] but never evidenced agentically: deterministic all-fail
  groups get a defined loss without manufactured reward contrast. (c) Constraint status sits
  in OPSD/SELF's ruling class — no external teacher and the privileged context is self-written
  hindsight over own experience, but the token-level self-teacher loss is the OPSD objective
  form, so the pending privileged-context / self-trace rulings govern it. Caveats:
  full-parameter (2×A100), binary success metrics, ~10-15-turn horizons vs our 25-turn partial
  credit; the authors flag "the 4B margin over GRPO on the two τ-bench domains is small" plus
  higher per-trajectory cost; mean@4 eval, SD baselines single-seed.

### Group-Reflective Self-Distillation for Agentic Reinforcement Learning (GRSD) (arXiv:2607.28076, 2026; v3 2026-12-24) (overnight)

- **Takeaway:** Terminal RLVR rewards leave "successful behaviors, recurring mistakes, and
  incidental choices entangled in the same outcome signal," and existing agentic
  self-distillation relies on skills "retrieved externally or extracted from a single
  trajectory by stronger models," which "may mismatch current experience, exceed the policy's
  capability, or remain path-specific." GRSD has the policy reflect on each verified rollout
  of its own GRPO group; a stop-gradient snapshot "contrasts the resulting reflections from
  successful and failed rollouts to construct group-level privileged guidance" (a DO/AVOID
  guide), and a self-teacher modulates the outcome advantage per turn, bounded so the
  modulation "cannot reverse the sign" — "preserving the verifier-determined learning
  direction" — falling back to standard GRPO on groups without both outcomes, with guidance
  "never provided at inference time." Averaged over Qwen3-1.7B / Qwen2.5-3B / 7B backbones it
  beats GRPO by "5.5% on ALFWorld and 2.7% on Search-based QA, while improving WebShop score
  and success by 4.8% and 7.2%," and leads Skill-SD/SDAR; +8.2 over GRPO on ALFWorld Unseen.
  Ablations: dropping failed-rollout reflections costs 3.9 points; turn-level modulation beats
  token- and trajectory-level; policy-native reflections beat external-model reflection
  generation while "maintain[ing] a lower magnitude of the mean teacher-student gap."
  Reflection quality is scored 0-3 by a fixed external judge (DeepSeek-V4-Flash, per the
  full text) that "provides only this scalar score and never generates or revises the
  reflection content," training a separate reflection
  objective (α=0.01).
- **Applies to us?** Yes — the least invasive published middle-path form: the GRPO objective
  is untouched except a bounded, sign-preserving turn-level rescaling of the outcome
  advantage, so it composes with our trainer without a new loss or architecture. Its critique
  of externally-extracted skills is the first published head-to-head support for policy-native
  reflection over stronger-model analysis (the ablation), a datapoint the hint arm's
  authoring ruling can cite. Two limits matter for us: the success-failure contrast requires
  mixed groups, so unmixed all-fail groups fall back to plain GRPO — it does nothing for the
  never-pass pool (HINT's G=1 property [2606.11559] is the complementary half); and the
  reflection judge is a stronger model scoring policy-generated reflections during training —
  scalar-only, but squarely the pending rubric-scoring ruling (dropping the reflection
  objective leaves the method constraint-clean, at the published cost of the α=0 arm's weaker
  late-stage gains). Caveats: 1.7B-7B full-parameter (veRL/FSDP), binary rewards, short
  horizons (≤50 steps ALFWorld, ≤15 WebShop); no LoRA, no partial-credit, no user-simulated
  interaction.

### Learning with Rare Success but Rich Feedback via Reflection-Enhanced Self-Distillation (ReSD) (arXiv:2605.12741, 2026) (midday)

- **Takeaway:** Names the exact regime the residue probe isolated: on-policy self-distillation
  methods "predominantly treat environmental feedback as a passive conditioning signal," so they
  "heavily rel[y] on successful demonstrations and struggle to learn in rare-success regimes."
  ReSD "transforms raw failure feedback into an active source of corrective supervision":
  "retrospective reflections... diagnose local errors" on failed trajectories, and "a persistent
  global playbook... preserve[s] reusable lessons across training steps," so "the self-teacher
  [can] provide actionable token-level supervision even in the absence of successful rollouts."
  Result: "substantially outperforms standard self-distillation baselines" and "achieves
  significantly faster early-stage improvement than GRPO with 8× samples using only a single
  rollout per prompt."
- **Applies to us?** Yes — the cluster's missing regime made concrete: supervision defined where
  success never arrives (our information-bound cells, 0-3/34 at pass@34; deterministic all-fail
  groups), i.e. HINT's G=1 property [2606.11559] plus the piece none of SELF/TriGRPO/HINT/GRSD
  carries — a cross-trajectory lesson memory that composes with re-banding. Its supervision is
  failure-feedback-derived and diagnosis-shaped, the content rule the granted hint arm requires.
  Constraint status sits in the OPSD/SELF ruling class (token-level self-teacher loss over own
  experience). Caveats: "work in progress"; continual-learning tasks with domains, scales, and
  who generates the reflections all unstated in the abstract; the efficiency claim is
  early-stage only; no agentic or partial-credit evidence.

### OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning (arXiv:2606.26790, 2026) (midday)

- **Takeaway:** Skill supervision "extract[ed] directly from completed on-policy trajectories" —
  no external skill memory: "episode-level skills capture global workflows or failure-avoidance
  rules, while step-level skills capture local decision knowledge at critical timesteps," routed
  "critical-first" (step-level when a critical decision is identified, episode-level otherwise).
  "The selected skill is injected into the interaction history, allowing the old policy to
  re-score the same sampled response under both original and skill-augmented contexts," and "the
  resulting log-probability shift yields a token-level self-distillation advantage, which is
  combined with the outcome advantage for policy optimization" — "OPID thus preserves RL as the
  primary training objective while introducing dense, distribution-matched hindsight
  supervision." On ALFWorld, WebShop, and Search-based QA it "generally improves agent
  performance, sample efficiency, and robustness over outcome-only RL and existing
  skill-distillation baselines."
- **Applies to us?** Yes — the skill-extraction pole of the cluster, and the arm GRSD's ablation
  beats [2607.28076]: the old-policy re-scoring construction is a teacher-free densification
  that leaves the outcome advantage's direction untouched — the same sign-preservation property
  GRSD enforces, built from the other side. Its critique of external skill memories ("costly to
  maintain and... mismatched with the state distribution induced by the current policy in
  multi-turn interaction") is GRSD's own argument stated independently. Caveats: who extracts
  the skills is unstated in the abstract (GRSD's full text reads this family as stronger-model
  extraction — flagged there, not asserted here); "generally improves" is hedged; short-horizon
  benchmarks; scales, LoRA, and reward shape unstated; per GRSD's entry, this arm loses to
  policy-native reflection.

### Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents (arXiv:2604.10674, 2026) (midday)

- **Takeaway:** Two OPSD-in-agents limits fixed: "fixed privileged information cannot capture
  the diverse valid strategies in agent tasks," and "naively combining OPSD with RL often leads
  to training collapse." Skill-SD "turns the agent's own trajectories into dynamic training-only
  supervision": completed trajectories are "summarized into compact natural language skills that
  describe successful behaviors, mistakes, and workflows," which "serve as dynamic privileged
  information conditioning only the teacher, while the student always acts under the plain task
  prompt and learns to internalize the guidance through distillation"; stabilization via "an
  importance-weighted reverse-KL loss" for "gradient-correct token-level distillation" and
  dynamic teacher synchronization with the improving student. Beats "vanilla GRPO (+14.0%/+10.9%
  on AppWorld/Sokoban) and vanilla OPD (+42.1%/+40.6%)."
- **Applies to us?** Yes — the multi-turn instantiation of the skill-conditioned family with the
  AppWorld datapoint (adjacent to our domain), and, with HINT [2606.11559], the second entry to
  name the collapse risk of naive OPSD+RL mixing; its stabilizers — training-only privileged
  context, student never conditioned on skills, importance weighting, teacher sync — are the
  published design constraints any local middle-path trial must carry. Per GRSD's ablation
  [2607.28076], this skill-extraction form loses to policy-native reflection. Caveats: who
  summarizes trajectories into skills is unstated in the abstract (the queued lead's
  stronger-model reading stays a flag); AppWorld/Sokoban are short-horizon and Sokoban is not
  an interactive-agent domain; scales, LoRA, and reward shape unstated; +42% over vanilla OPD
  signals a weak baseline, not absolute strength.

### Self-Distillation Zero: Self-Revision Turns Binary Rewards into Dense Supervision (SD-Zero) (arXiv:2604.12002, 2026) (midday)

- **Takeaway:** The survey-nested SD-ZERO [2604.00626] primary, now fetched. A single model
  plays two roles: "a Generator, which produces an initial response, and a Reviser, which
  conditions on that response and its binary reward to produce an improved response"; training
  performs "on-policy self-distillation to distill the reviser into the generator, using the
  reviser's token distributions conditioned on the generator's response and its reward as
  supervision" — "SD-Zero trains the model to transform binary rewards into dense token-level
  self-supervision," requiring "no external teacher or high-quality demonstrations." On math/code
  with Qwen3-4B-Instruct and Olmo-3-7B-Instruct it "improves performance by at least 10% over
  the base models and outperforms strong baselines, including Rejection Fine-Tuning (RFT),
  GRPO, and Self-Distillation Fine-Tuning (SDFT), under the same question set and training
  sample budget." Two ablated mechanisms: "token-level self-localization" (the reviser
  "identify[s] the key tokens that need to be revised... based on reward") and "iterative
  self-evolution" via "regular teacher synchronization."
- **Applies to us?** Yes — the cluster's cleanest primitive at our exact student scale
  (Qwen3-4B): dense supervision manufactured from a binary reward plus the model's own failed
  response — SDPO's feedback-conditioning idea [2601.20802] re-derived from self-revision, with
  HINT's turn-level self-localization [2606.11559] present at token level. Direct mapping to our
  stack: Reviser = the policy conditioned on its own trajectory plus per-assertion failure text;
  the reward channel is our environment's. Caveats: single-turn math/code — the reviser
  conditions on one response, not a 25-turn history; binary rewards; the teacher-sync copy needs
  the same ruling scrutiny as SDAR's EMA branch; the abstract reports no pass@k or breadth
  readout, and the automatisation paper below warns precisely about self-conditioned
  shortening.

### Self-Distilled RLVR (RLSD) (arXiv:2604.03128, 2026) (midday)

- **Takeaway:** The GRSD baseline, verified. Shows "learning signals solely derived from the
  privileged teacher result in severe information leakage and unstable long-term training," and
  "identif[ies] the optimal niche for self-distillation": "we leverage self-distillation to
  obtain token-level policy differences for determining fine-grained update magnitudes, while
  continuing to use RLVR to derive reliable update directions from environmental feedback
  (e.g., response correctness)." The combination "enables RLSD to simultaneously harness the
  strengths of both RLVR and OPSD, achieving a higher convergence ceiling and superior training
  stability."
- **Applies to us?** Yes — the cluster's third division-of-labor rule: GRSD bounds self-distilled
  modulation so it "cannot reverse the sign" of the verifier-determined advantage [2607.28076];
  RLSD assigns self-distillation the update magnitude only and gives RLVR the direction — the
  same conservation law from a different construction — while its leakage/unstable-training
  finding adds another mechanism datapoint against pure-OPSD training and for RL-as-backbone.
  Already the comparison baseline in EvoHint's hint-generator evaluation (registered in
  synthetic-data-and-environments.md), so this entry resolves that cross-reference. Caveats:
  "work in progress"; no numbers, domains, or scales in the abstract; privileged-information
  type unstated.

### On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models (arXiv:2612.17319, 2026) (midday)

- **Takeaway:** Mechanism paper for OPSD's reasoning collapse: OPSD "match[es] or outperform[s]
  reinforcement learning with verifiable rewards, such as GRPO, while producing much shorter
  reasoning," but "on some tasks OPSD cuts reasoning so aggressively that accuracy drops
  sharply — thinking collapse." Via usable-information analysis: "the longer and more relevant
  to the answer the privileged context is, the more the student shortens its reasoning. Yet
  this shortening turns into collapse when the privileged context is a model-generated rollout
  for the task, most strongly the model's own." Reading OPSD as practice-driven automatisation
  ("the model gains little usable information about the correct answer from its reasoning"), it
  "cuts most where the model reasoned longest before training, leading to performance
  degradation as task difficulty increases, even outside the training domain." Plus a new
  failure mode: "students inherit the teacher's trust in context, which makes them easier to
  misalign when that context is malicious."
- **Applies to us?** Yes, twice. (a) The sharpest published caution for the constraint-legal
  middle-path cluster: every self-conditioned member (SD-Zero's reviser over its own response;
  ReSD's reflections on its own failures; HINT's policy-self reflector; GRSD's policy-native
  reflections) feeds the teacher exactly the context class identified as the strongest collapse
  trigger — "a model-generated rollout for the task, most strongly the model's own" — so any
  local trial pre-registers an effort-matching readout on the hard band (collapse "cuts most
  where the model reasoned longest"). (b) Amplification debate: OPSD's GRPO-competitive gains
  are re-read as practice/automatisation — sharpening behavior already sampled, not acquiring
  new capability — the self-distillation-side mirror of the spurious-reward mechanism
  [2506.10947]. Caveats: reasoning models, single-turn; no agentic or partial-credit evidence;
  full text (40 pages) unread beyond the abstract.

### Stronger, Yet Not Better: Demystifying Self-Distillation Initialization (arXiv:2612.31820, 2026) (midday)

- **Takeaway:** "OPSD is highly sensitive to its initial checkpoint and the type of privilege
  information, which we jointly call initialization," and — across "hundreds of experiments
  across model scales, SFT checkpoints, and types of privilege information" — the paper
  "challenge[s] the common assumption that stronger students or teachers can lead to better
  distillation." Two selection proxies: "problem-level complementarity, which measures how much
  teacher outer performs the student," and per-token teacher-student divergence, whose role
  flips with stage: "within a short SFT, low divergence reflects learnable supervision, but
  once the model overfits, it instead indicates that little new to learn." Intervention:
  "Low-Divergence SFT (LD-SFT)... upweights the tokens with relatively lower student-teacher
  divergence," yielding "better OPSD than vanilla SFT, indicating that OPSD initializations
  should be chosen or shaped for downstream distillation rather than for accuracy."
- **Applies to us?** Yes — the warm-start axis gains its initialization-shaping rule: any future
  relaxation stops asking "which checkpoint is strongest" and starts asking "which
  initialization leaves learnable supervision" — PEAR's state-alignment logic [2602.01058]
  measured pre-training, and the direct anti-thesis of the stronger-start assumption behind
  exp048's warm start. The stage-flip (short-SFT low divergence = learnable; overfit low
  divergence = nothing left to learn) is the pre-registration dial for a warm-start dose.
  Caveats: single-turn reasoning; the privileged-information axis is teacher-side machinery we
  do not have; "outer performs" reproduces a typo in the fetched abstract ("outperforms"); no
  agentic or LoRA evidence.

### Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks (Jupiter) (arXiv:2612.35406, 2026) (midday)

- **Takeaway:** On hard problems — "where RLVR rarely receives positive reward... (e.g.,
  problems the model cannot get correct in 64 attempts)" — a privileged self-teacher provides
  dense supervision, "but on-policy self-distillation (on-policy SD) often fails on long
  chain-of-thought tasks": "privileged information induces a distribution gap — the teacher
  reasons very differently than the student, causing the student's reasoning to collapse," and
  prior fixes (token-level similarity rewards) "are easily reward-hacked." Jupiter uses "the
  frozen base model as a judge to reward traces that reason faithfully and match the student's
  own thinking pattern"; "students trained from Jupiter surpass GRPO" on the hard-problem band,
  "whereas on-policy SD and existing pedagogical-teacher methods cause reasoning collapse."
  Two further findings: "once the self-teacher is trained in the right way, on-policy SD is not
  required to learn from this teacher — supervised fine-tuning (SFT) on teacher traces becomes
  a strong default," and "on-policy distillation from the SFT student back into the original
  model mitigates the slight distribution shift SFT introduces and can outperform SFT alone on
  out-of-distribution benchmarks."
- **Applies to us?** Yes — the sharpest q≈0-band datapoint yet for what a (constraint-illegal)
  self-teacher would buy: on problems the model cannot solve in 64 attempts — the
  information-bound class — pattern-matched teacher traces beat GRPO where OPSD-style
  conditioning collapses. It operationalizes EpiC's Epistemic Contrast Law [2612.40749] as a
  frozen-base-model judge reward on thinking-pattern fidelity — the mechanism readout EpiC only
  predicts. Its SFT-stronger-than-OPSD finding is a boundary condition on PASS@(k,T)'s SFT
  regression [2604.14877], not a contradiction: the teacher here is pattern-matched to the
  student and the claim is hard-band-specific. Recipe is illegal (teacher traces + SFT); the
  transferable halves are the pattern-fidelity judge (computable from our own rollouts without
  teacher tokens) and the hard-band gate — the same q≈0 trigger as NuRL's [2509.25666], and
  the same 64-attempt logic as our pass@34 probe. Caveats: math reasoning; no agentic
  evidence; single-author group.

### PROOF-Gen: From Optimized Data to Better Distillation (arXiv:2608.23911, 2026) (evening)

- **Takeaway:** The routed lead (via the prompt-optimization note's seventh pass). The
  standard first stage for distilling tool-calling is "supervised fine-tuning on
  teacher-generated trajectories," built by generate-and-filter — "keep the teacher's passing
  trajectories, discard the rest" — and "each cycle leaves behind the same hard scenarios
  because failures supply no signal. On τ2-bench, 57% of teacher trials fail, two-thirds of
  them near-misses (most tool calls correct, undone by one decisive error)." PROOF-Gen
  recovers golden trajectories from these failures via per-scenario prompt optimization:
  "a reflector analyzes the execution trace and evaluation feedback, then writes corrective
  guidance that steers the teacher to a passing trajectory. The guidance is stripped before
  training, so the student learns from clean demonstrations with no task-specific scaffold."
  It "recovers 93% of failed scenarios" on τ²-bench; fine-tuned on the combined data,
  "Qwen3-4B-Instruct-2507 improves from Pass^1=0.132 to 0.529" and "Gemma 4 E4B-it gains
  +7.2pp on BFCL v4 multi-turn," with transfer to "a deployed on-device model (+1.5pp goal
  completion; +1.7 to +5.0pp across response-quality metrics)."
- **Applies to us?** Partially — teacher-token SFT stays constraint-illegal as a recipe, but
  it lands in the teacher-side-warning cluster with three imports. (a) The scenario-level
  teacher-failure taxonomy: a frontier teacher fails 57% of τ²-bench trials, two-thirds as
  one-decisive-error near-misses — the carrier-task structure measured on the teacher side,
  so hard-scenario near-misses are not a small-student artifact, and 93% recovery is what
  per-scenario signal repair buys when failures are near-misses. (b) Reflector-then-strip is
  the data-side form of this note's diagnosis-shaped guidance law: corrective guidance
  conditions the generator and never reaches the student — the same hygiene as NuRL's
  abstract hints [2509.25666], PSP's sampler-only privilege (arXiv:2609.29051,
  curriculum-and-staged-rl.md), and HINT's no-action-content rule [2606.11559] — and it
  refines HINT's demonstration harm: demonstrations damage when they enter the training
  context (copying reward), not when they serve as clean post-hoc data. (c) It prices
  recovered-teacher-data SFT at our student's exact scale and benchmark class (Qwen3-4B,
  τ²-bench) — with no RL arm in the abstract, so it prices the banned pole's data quality,
  not SFT-vs-RL. Caveats: industry single-paper claim set; recovery is on teacher-failed
  scenarios, not student-never-pass scenarios; deployed-pipeline metrics are a different
  benchmark family; no partial-credit or 25-turn evidence.

### More Methods, Better Agents? A Reality Check on Self-Distillation in Agentic Reinforcement Learning (arXiv:2610.19789, 2026) (evening)

- **Takeaway:** Common-basis audit of agentic self-distillation: existing evaluations
  "often reuse published baseline scores under differing experimental conditions, provide
  few direct comparisons among contemporaneous methods, and give limited attention to
  training stability and computational cost." So "we compare ten representative methods
  against GRPO on ALFWorld, ScienceWorld, Search-QA, and WebShop across three model sizes,"
  comprising "132 training runs totaling 12,124.4 recorded H800 GPU-hours, with repeated
  evaluations over eight rollout seeds." Three findings: "gains over GRPO remain limited in
  scope, with no method consistently outperforming it across settings"; "strong final
  performance can mask unstable training"; "additional training cost does not consistently
  translate into better performance."
- **Applies to us?** Yes — the selection-statistics discipline applied to this note's whole
  middle-path cluster: the methods registered piecewise above (SDAR, Skill-SD, OPID, GRSD
  and kin) claim GRPO-beating margins on exactly these benchmarks; under matched conditions
  with seed-repeated evaluation, none consistently beats GRPO, unstable training hides
  behind strong finals, and cost does not buy performance. Two consequences. (a) Adoption
  discipline: any middle-path citation here must clear the common-basis bar (consistent
  out-performance, stability, measured cost) rather than single-benchmark deltas — the same
  upgrade the 4B replication caution [2612.19153] gave RL-vs-SFT reads. (b) The constraint's
  cheapest published defense to date: plain GRPO is not leaving proven gains on the table at
  short-horizon agentic scale. Caveats: the ten-method list, three model sizes, and LoRA
  status are unnamed in the abstract — which entries above were re-graded requires the full
  text (queued as a gap below); short-horizon benchmarks, binary rewards, no partial credit.

### DART-SD: Diamond-topology Aware Retrieval and Tuning for Self-Distillation of Multi-Turn Tool-Calling Agents (arXiv:2608.18524, 2026) (evening)

- **Takeaway:** Diagnoses "topological collapse" in multi-turn tool-calling
  self-distillation: progress is "fundamentally limited by the reliance on full-length
  trajectory imitation," and "for tasks involving multiple order-independent sub-goals, the
  optimal solution space forms a vast combinatorial diamond lattice" — forcing "this rich
  topology into monolithic trajectories" "indiscriminately penaliz[es] valid alternative
  explorations and severely degrad[es] policy diversity." DART-SD instead models "the
  execution process as a converging Interaction-State Transition Graph (ISTG)" capturing
  successful and failed exploratory paths, identifies the "Critical Topological Breakpoint
  (CTB)," retrieves "success-supported recovery references," and trains with "the training
  loss ... calculated exclusively on the generated recovery steps while strictly protecting
  the valid reasoning prefix from destructive gradient updates." On "complex multi-turn
  tool-calling benchmarks" it "significantly outperforms traditional full-trajectory
  baselines."
- **Applies to us?** Yes, twice. (a) A breadth-collapse mechanism: whole-trajectory
  supervised losses punish valid alternative orderings — a published route by which
  full-trajectory supervision (self-imitation buffers, reviser losses, reflection targets)
  can *cause* the 3.19 → 1.56 collapse; tasks with order-independent sub-goals (our parallel
  channel probes) are the exposed class, and assertion-based partial credit is the
  reward-side immunity our GRPO already carries (assertions are order-independent). (b) The
  localization law: loss only at the critical breakpoint while protecting the valid prefix
  is the same supervision-localization rule as CD-OPD's causal-step supervision [2612.08461]
  and HINT's turn-level diagnosis [2606.11559], here in self-distillation form over the
  agent's own success/failure graph — middle-path territory, with no external teacher named.
  Caveats: no numbers in the abstract; benchmarks, scales, LoRA, and reward shape unstated;
  who builds the ISTG and retrieves references (policy vs stronger model) is unstated — the
  same flag OPID/Skill-SD carry [2606.26790, 2604.10674].

### Reinforcement Learning Restores Reasoning after Corrupted SFT (arXiv:2611.26756, 2026) (evening)

- **Takeaway:** Systematic corruption study of the SFT→RL handoff on GSM8K: "we
  systematically corrupt training trajectories across 361 configurations by injecting
  realistic error types, varying error locations, trace-answer consistency, and corruption
  ratios up to 100%." SFT-only accuracy "steadily deteriorates under corruption (dropping
  from 43.61% to 13.80%)," but "GRPO post-training consistently restores model accuracy back
  to gold-baseline levels (approximately 60%)." Crucially, "initializing RL with as few as
  N = 8 minimal, incorrect, three-line 'form-only' traces boosts post-RL performance to
  69.30%, outperforming standard gold SFT initialization (60.71%) and GRPO without SFT
  (35.00%)," and "SFT accuracy is largely uncorrelated with post-RL accuracy (r approximately
  0)" — so "SFT primarily establishes structural layout (form), while RL independently
  discovers functional reasoning (function)."
- **Applies to us?** Yes — the mechanism-level account the erasure bracket was missing. If
  post-RL accuracy is uncorrelated with SFT accuracy, warm-start *content* is discarded by
  RL and only *form* survives — which predicts exp048's exact null (a content-rich
  distillation warm start erased, re-converging to the from-scratch optimum) rather than
  merely bracketing it, and extends the recovery-operator reading [2509.12235] into a
  dose-response curve (corruption-insensitive to 100%). It also sharpens the constraint's
  price accounting: the 35.00% no-SFT arm prices what warm-starting buys a *format-less*
  base, and our post-trained Qwen3.5-4B already carries the form — exp048 paid the content
  cost for a good the base already had (the Tmax hinge's mechanism-level cousin,
  arXiv:2606.23321, glm-qwen-recipes.md). Any hypothetical relaxation inherits the design
  rule: minimal and format-shaped, never teacher-content-shaped — 2501.17161's
  format-stabilization claim with N=8 evidence. Caveats: GSM8K single-turn math; model
  family and scale unstated in the abstract; three-author paper, no venue listed; the
  form-beats-gold init gap (69.30 vs 60.71) needs the full text before becoming
  load-bearing.

### Tree-Aware Posterior Distillation for Long-Horizon Agentic Reinforcement Learning (TreeOPSD) (arXiv:2610.23181, 2026; ICLR 2027) (overnight)

- **Takeaway:** Names long-horizon agent RL's two ills — "using only terminal rewards makes
  turn-level credit assignment sparse and high-variance," and "sequential mini-batch updates
  on a fixed rollout batch introduce policy staleness" — while existing densification
  "rel[ies] on a value network, step-level annotations, or a stronger external teacher."
  TreeOPSD is "critic-free, tree-aware posterior self-distillation": "treating each
  interaction turn as a tree node," it "branches alternative continuations from shared
  prefixes and recursively backs up terminal rewards into implicit turn-level credit," then
  "maps each credit to a closed-form, bounded teacher distribution parameterized by the
  likelihood ratio relative to the frozen behavior policy" — minimizing divergence to it
  "recovers the policy-gradient direction as the tangent at the behavior policy while
  bounding updates toward a finite target across sequential mini-batches." Headline:
  "raising the average accuracy of Qwen3-30B-A3B-Thinking-2507 by 4.97 points over GRPO on
  the Deep Research setting," with gains "especially for long-horizon tasks."
- **Applies to us?** Yes — the middle-path cluster's teacher-free pole gains its first
  *analytic* teacher: the posterior is closed-form from the policy's own rollout tree and
  the environment's terminal rewards, with no learned teacher branch, no reflection
  generation, and no reflection-quality judge — removing, by construction, the two risk axes
  the cluster carries (GRSD's stronger-model judge [2607.28076]; self-generated privileged
  context as the thinking-collapse trigger [2612.17319] — this teacher is a formula, not a
  conditioned generation). Under the survey's objective-semantics ruling [2604.00626] the
  signal is self- and environment-derived, so it reads constraint-clean on the teacher axis;
  it is TriGRPO's tree hindsight credit [2611.02706] expressed as a distillation loss, and
  it *derives* the cluster's conservation law (GRSD's sign preservation [2607.28076], RLSD's
  magnitude-only division [2604.03128]) as the tangent property instead of enforcing it with
  a guard. The staleness bound is a second, free contribution our fixed-batch trainer shares.
  Caveats: 30B-A3B-Thinking scale, far above 4B; the GRPO margin is single-benchmark, so the
  reality check's common-basis bar [2610.19789] applies before any margin is load-bearing;
  no LoRA, partial-credit, or tool-agent evidence; ICLR 2027 accepted per the fetched page's
  comments field.

### PIVOT: Pivot-Aware On-Policy Self-Distillation for Multi-Turn VLM Agents (arXiv:2609.35303, 2026) (overnight)

- **Takeaway:** GRPO for multi-turn VLM agents "suffers from zero-gradient silence on
  uniform failures and coarse episode-level credit assignment"; OPD/OPSD mitigate via
  hindsight information, "yet their underlying mechanisms remain poorly understood."
  Controlled "counterfactual rollback probes across five multi-turn VLM agent benchmarks"
  show OPSD/OPD gains "are largely driven by physical state rollback at the pivot step,
  defined as the first unrecoverable action without remaining step budget" — and physical
  rollbacks are "computationally prohibitive and infeasible in real-world environments."
  PIVOT therefore "internalizes pivot localization and state restoration directly into
  token-level parameter updates": a failure Analyzer "localizes the pivot step and diagnoses
  failure modes from visual trajectory collages and action logs"; "a detached Teacher
  re-scores failed tokens under this privileged diagnostic context"; the Student "optimizes
  joint GRPO and confidence-gated OPD objectives"; both extra branches are stripped at test
  time. Qwen2.5-VL-3B reaches "0.90 overall accuracy" (+8% over SFT+GRPO, +5% over previous
  SOTA), "scal[ing] to 0.92 on Qwen3-VL-2B" (+12%).
- **Applies to us?** Yes — the first mechanism-level isolation of *why* hindsight
  self-distillation helps in multi-turn agents: the benefit concentrates at the first
  unrecoverable action, located by counterfactual rollback rather than ablation. That is the
  note's supervision-localization law (CD-OPD's causal step [2612.08461], HINT's
  turn-diagnosis concentration [2606.11559], DART-SD's critical topological breakpoint
  [2608.18524]) now with mechanism-grade evidence behind it, and it is defined on failed
  trajectories — "zero-gradient silence on uniform failures" is our deterministic all-fail
  regime verbatim, so pivot-localized supervision is a candidate for the information-bound
  cells. The internalization move (pivot localization in weights; no environment rollbacks;
  branches stripped at test) is the published answer to the rollback cost that
  tree/branching credit machinery pays [2611.02706]. Caveats: VLM domain at 2B-3B over
  embodied/puzzle benchmarks, not partial-credit tool agents; the SFT+GRPO baseline embeds
  an SFT stage; the detached Teacher's privileged context is self-trajectory diagnostics —
  OPSD's pending ruling class, and squarely the self-generated-rollout collapse-trigger
  class [2612.17319], so any derived trial inherits the effort-matching pre-registration
  duty; no venue listed on the fetched page.

### Similar Models Learn Differently: Final-Window Pretraining Shapes Post-Training Beyond SFT (arXiv:2607.25063, 2026) (overnight)

- **Takeaway:** Controlled init-swap at the pretraining level: six branches "fork from one
  partially pretrained checkpoint" differing only in the final window of pretraining ("500
  million tokens, 0.1% to 1% of the tokens that precede it"), each trained on a single data
  source (generic web, filtered web, normative discourse, safety, mathematical, or synthetic
  educational text). "SFT and post-training are then identical. After SFT the branches
  behave near-identically, within about one point on instruction following, refusal, and
  capability, yet the same post-training carries them to very different endpoints, under
  both a direct preference optimization update and a reinforcement learning update with a
  verifiable reward" — measured on refusal of harmful requests, the safety-window branch
  "refuses no more than the web text branch" when post-training begins "yet by the end it
  has lost far less of its refusal"; the effect "is selective to what the window contained,"
  "requires the safety text to arrive last," and "reproduces on a second model family."
  Conclusion: "what a model is pretrained on last shapes how it reacts to alignment," and a
  checkpoint "should not be evaluated by its post-SFT behavior alone."
- **Applies to us?** Partially — the erasure bracket gains its cleanest controlled
  experiment: post-SFT-equivalent initializations under identical post-training diverge by
  pretraining-window content, so the imprint that survives post-training is
  pretraining-grade and recency-dependent. Composed with the form-vs-function account
  [2611.26756] (RL discards SFT-stage content), it yields a hierarchy: what persists through
  RL originates upstream of the warm start — predicting exp048's erasure direction (an
  SFT-level warm start carries no pretraining-grade imprints) while qualifying the
  endpoint-insensitivity readings [2601.04537, 2606.09059]: the RL endpoint does depend on
  init content when that content is pretraining-grade. In exp048 both arms shared the
  identical base, so identical re-convergence remains the predicted case — the
  warm-start-vs-cold-start version itself stays unreported. Caveats: refusal/safety
  alignment is the measured axis (DPO + RLVR on refusal), not capability or agentic
  behavior; model scale and both families unnamed in the abstract; no LoRA, distillation, or
  agentic evidence.

### FINALE: Reconstructing Local Supervision with Terminal-Anchored Replay for End-to-End Web Agents (arXiv:2612.36579, 2026) (midday)

- **Takeaway:** Teacher-trajectory SFT for end-to-end web-development agents with the
  supervision units reconstructed rather than whole: repeated file revisions leave "multiple
  candidate endpoints, while local objectives and action boundaries remain unlabeled," so
  FINALE anchors sub-tasks to observable endpoints — ArtifactReplay "groups file histories
  contributing to shared functionality retained in the delivered project," BuildReplay
  "extracts edit phases ending in successful builds" — then, per unit, "recovers the
  repository prestate, synthesizes a local query from recorded target evidence, and uses
  endpoint-supported teacher actions as supervision," mixed with complete trajectories for
  training. Across the Web and Game subsets of ArtifactsBench and Cookie-Bench it improves
  Qwen3.5-35B-A3B-Base to an average score of 47.29, "surpassing its official post-trained
  counterpart by 17.2%," and raises Qwen3.6-27B from 40.73 to 62.22, "comparable to
  DeepSeek-V4-Pro"; "trained on the same teacher trajectories," it exceeds
  complete-trajectory training by 3.79 and 3.29 points on the two backbones "while
  surpassing intermediate replay and same-target reweighting."
- **Applies to us?** No — teacher-token SFT (constraint-banned), full-parameter 27B-35B,
  web-development agents, no RL arm. Two transferable reads. (a) The localization law's
  teacher-side confirmation: under matched teacher data, supervision localized to
  endpoint-anchored sub-trajectory units beats whole-trajectory SFT — the same
  breakpoint/locality axis as CD-OPD [2612.08461], DART-SD [2608.18524], and PIVOT
  [2609.35303], now shown from the demonstration side, so any hypothetical relaxation should
  build local units, not full demos. (b) A same-family hinge datapoint for what the banned
  pole buys: base + reconstructed teacher SFT beats the family's own official post-trained
  model on agentic benchmarks — a data-pipeline gain of the DeepSeek-V4-Flash kind
  (glm-qwen-recipes.md), at ~8× our scale. No venue listed; margins over two benchmark
  families carry the reality-check caveat [2610.19789].

### Evolve to Learn: Gradient-Aligned Experience Evolution for Model Self-Improvement (E2L) (arXiv:2611.32390, 2026) (midday)

- **Takeaway:** OPSD "largely assumes that the generated experience is worth learning"; E2L
  shows the assumption fails — "experiences that improve test-time performance may provide
  limited or even harmful training signals" — and that "gradient-based alignment is a more
  reliable indicator of downstream distillation gains than immediate test-time improvement,"
  established by systematically analyzing "diverse mutated experiences across multiple tasks
  and reflection models." E2L then "iteratively generates, evaluates, and distills
  experiences according to their estimated training utility," closing the loop between
  experience generation and parameter learning.
- **Applies to us?** Partially — self-generated experience with no stronger teacher, so it
  sits in the OPSD family's ruling-pending territory [2601.18734], not the
  legal-by-construction pole. Its transferable piece is a selection instrument this note's
  family lacked: candidate privileged context (hint- or diagnosis-shaped) should be screened
  by estimated gradient alignment with the policy's update, not by whether it helps test-time
  performance — a sibling criterion to EpiC's reflection-contrast law [2612.40749]; together
  they give any #E081-style arm a two-signal pre-screen (reflection contrast + gradient
  alignment) before spending rollouts. It also prices a new family failure mode: experience
  that helps at test time can be harmful as a training signal. The abstract states no model
  scale, benchmarks, or agentic setting, and lists no venue; margin claims inherit the
  reality-check bar [2610.19789].

### VIVID: Fine-Grained Trajectory Memory for On-Policy Agent Self-Distillation (arXiv:2612.38171, 2026; ICLR 2027) (midday)

- **Takeaway:** "An agent can make a mistake and repair it in the same rollout, yet a shared
  rollout advantage gives both actions identical credit" — and compressing the rollout into a
  skill "can also obscure the circumstances that distinguish the two decisions." VIVID
  preserves the agent's own trajectories and "uses individual turns twice during training":
  before acting, the agent "retrieves examples from successful and failed attempts in similar
  states"; after each rollout, "an offline judge labels the turns to scale their
  group-relative advantages without reversing their signs." "At evaluation, the trained
  policy acts without retrieval or a judge."
- **Applies to us?** Partially — a new middle-path member composed almost entirely of pieces
  this note already holds: the credit half is GRSD's sign-preserving modulation [2607.28076]
  at turn level under an offline judge (the stronger-model-judge ruling's territory), and the
  context half applies NuRL's gating hygiene [2509.25666] to trajectory memory — self-exemplar
  retrieval during training, stripped at eval. Retrieving from *failed* attempts in similar
  states is the residue-probe shape (our information-bound cells). Two cautions carry over:
  self-trajectory context is the strongest thinking-collapse trigger class [2612.17319], so
  the effort-matching pre-registration duty applies; and the abstract states no scale,
  benchmarks, LoRA status, or judge identity, and reports no numbers — the reality-check bar
  [2610.19789] applies to any margin.

### Contrastive Self-Distillation from User Feedback (CoSD) (arXiv:2612.35151, 2026) (midday)

- **Takeaway:** A published correction to SDPO-style feedback-conditioned self-distillation
  [2601.20802]: using the next user message as hindsight evidence works, "but we show that
  the change itself contains a systematic confound: even empty templates or unrelated
  messages induce sizable, response-dependent score shifts," and "directly distilling the
  full score change therefore writes this component into the update, which is unrelated to
  the current feedback." The component "is message-independent and enters the score
  additively," so it "cancels when scores under the real message are contrasted with those
  under randomly sampled reference messages" — CoSD distills that contrast, "requiring no
  external reward model, preference annotations, or additional generation," and improves over
  the initial model and outperforms SDPO across multiple backbones, two production
  interaction corpora, and both on- and off-policy training.
- **Applies to us?** Partially — the domain is conversational production feedback, not
  verifiable-reward tool agents, and scale/LoRA are unstated; but the confound is general and
  lands on this note's first middle-path lever: any feedback-conditioned self-distillation
  arm (per-assertion feedback as the hindsight message) must subtract a message-independent
  baseline — contrast against reference or empty feedback — or it distills response-dependent
  noise into the update. A pre-registration-grade design rule to sit beside the breadth and
  cross-input readouts already required of the family.

### Beyond Corrected Actions: Training LLM Agents on Textual Critiques (CAFT) (arXiv:2610.19367, 2026) (midday)

- **Takeaway:** Expert supervision for multi-turn agents beyond actions: for each incorrect
  student action the expert yields "both a corrected action and a textual critique explaining
  the student's mistake -- which we then use as the training target for fine-tuning." Across
  four students from the Nemotron 3 and Gemma 4 families on τ²-Bench Airline+Retail and
  WebShop, "adding critiques to action-level supervision improves performance by 8% on
  average over action-only distillation," and — the warm-start read — "CAFT checkpoints can
  also provide a better warm start for reinforcement learning than expert-trajectory
  distillation."
- **Applies to us?** No — expert supervision (constraint-banned), non-Qwen students, reward
  shapes unstated. But it is the first published warm-start-content ablation in multi-turn
  agent territory: critique-shaped targets beat action-shaped targets both standalone and as
  RL initializations — the teacher-side form of the diagnosis-not-demonstration law
  [2606.11559, 2608.23911], now with the downstream-RL warm-start quality read attached. Any
  hypothetical relaxation of the constraint should train on critiques, not demos; the
  form-vs-function reading [2611.26756] (RL keeps form, discards content) predicts the
  surviving content is the diagnosis, which is consistent.

### GAPD: Gold-Action Policy Distillation for Agentic Reinforcement Learning in Knowledge-Base QA (arXiv:2605.29584, 2026) (midday)

- **Takeaway:** Dense token-level guidance inside outcome-based RL for KBQA: gold logical
  forms are executable action sequences, but existing pipelines use them "mainly for
  warm-start data construction rather than for on-policy RL updates." GAPD aligns gold actions
  to student rollouts via mid-anchor matching — it "treats the intermediate entities reached
  during student exploration and gold execution as state anchors, and matches student states
  to gold states through these explored entity sets"; "the current policy conditioned on this
  aligned gold action serves as a stop-gradient teacher," distilled over generated
  action-token spans. "GAPD consistently surpasses the current state of the art on WebQSP,
  GrailQA, and GraphQ."
- **Applies to us?** No — gold-action teacher tokens (constraint-banned), KBQA with gold
  annotations, no partial-credit multi-turn agent. Transferable mechanism: supervision
  aligned to *student-visited states* through explored-entity anchors is the operational form
  of the state-locality discriminator this note flagged [2605.22731, 2602.01058] — the axis
  the erasure bracket says any future warm start must shift (states visited, not answer
  mass); the teacher-side counterpart of PEAR's reweighting. No venue listed; scale and LoRA
  unstated.

### APEX: Adaptively Balancing Off-Policy Guidance and On-Policy Exploration for LLM Reasoning (arXiv:2612.19853, 2026; EMNLP 2026 Findings) (midday)

- **Takeaway:** SFT-then-RL mixing gated by statistics instead of schedules: a
  "perplexity-based Student's t-test" compares "the sequence-level perplexity distributions
  of on-policy generations against candidate offline data" to "diagnose whether failures
  reflect sampling stochasticity or missing knowledge," then "adaptively gates GRPO
  optimization and modulates SFT supervision" — preferentially selecting offline samples
  "statistically consistent with the current on-policy distribution" while "filtering out
  high-shift data and verifiably incorrect samples that could destabilize training." Improves
  over SFT-then-RL by +7.10 points average pass@1 on six math benchmarks and +15.50 on three
  general reasoning benchmarks.
- **Applies to us?** Partially — the SFT+RL hybrid is banned; the instrument is not. The
  stochasticity-vs-missing-knowledge t-test is a cheap per-prompt cousin of the residue
  probe's optimization-bound vs information-bound split (#E079): a distribution-level
  diagnosis of whether failing rollouts sit inside the policy's support, computable from
  persisted logprobs without new rollouts, and a candidate pre-screen beside the base-model
  pass@k probe. Math-domain, single-turn evidence only; the mixed-objective margins do not
  transfer under the constraint.

### SAFER: Saturation-Aware Supervision Allocation for Feedback-Conditioned Self-Distillation (arXiv:2612.23791, 2026) (evening)

- **Takeaway:** The SDPO-family dense loss is a token-mean, "assigning every supervised
  position the same coefficient," and it "degrades over training because dense
  self-distillation saturates its own supervision: as the policy sharpens and solves more
  rollout groups, the budget drifts onto positions where the teacher has collapsed onto the
  token the policy already chose." Those positions "dominate the supervised support, yet a
  forced-continuation probe shows that following the teacher there yields negligible change
  in verified task outcomes" — and "this lack of continuation gain is not a property of
  certainty alone: in the small fraction where an equally collapsed teacher overrules the
  policy, the same intervention produces substantially larger outcome gains." SAFER
  "reallocates the dense budget via a response-level evidence factor and a token-level
  factor attenuating only the conjunction of teacher certainty and teacher support for the
  emitted token, mean-normalized to preserve total coefficient mass exactly," improving
  "peak and final-checkpoint performance over strong baselines — a margin unreproducible by
  rescaling the dense weight and largely erased by shuffling its allocation within the
  support."
- **Applies to us?** Yes — the feedback-conditioned middle path's third published
  correction, after CoSD's contrast [2612.35151]: where CoSD subtracts a
  message-independent score-shift confound, SAFER repairs the allocation axis it leaves
  open — supervision mass drifts onto teacher-policy-agreement positions as training
  sharpens, the token-level form of amplification (paying the policy for what it already
  samples [2504.13837]). Two imports. (a) The forced-continuation probe (follow the teacher
  at a position, measure the verified outcome change) is a residue-probe-style instrument
  computable on our own traces — it separates supervision mass that changes outcomes from
  mass that certifies existing choices, the #E079 optimization-bound/information-bound
  split at token level. (b) Pre-registration duty for any feedback-conditioned arm: report
  the agreement-position share of supervised mass, mean-normalize any reallocation, and run
  the shuffle control as the falsifier. Constraint status sits in the SDPO/SELF ruling
  class (feedback-conditioned self-teacher; no external model). Caveats: science domains,
  transfer tasks, and model scales unnamed in the abstract; no agentic, LoRA, or
  partial-credit evidence.

### MinCPSD: Contrastive On-Policy Self-Distillation for Thinking Models via Black-Box Failure Diagnosis (arXiv:2612.17933, 2026) (evening)

- **Takeaway:** Frontier reasoning models "are served as black boxes that expose neither
  token probabilities nor their chains of thought," so distilling them "usually means
  fine-tuning a student on text it did not generate"; off-policy imitation "disrupts its
  reasoning process," while OPSD "conditions on a full solution that lies far from the
  student's own failed attempt." MinCPSD "turns the black-box teacher into a
  trajectory-level diagnostician": reading a failed student chain, the teacher "locates
  where reasoning derails (the earliest wrong step for a calculation error, or the earliest
  commitment to a dead-end approach for an approach error) and writes a few sentences of
  non-spoiling guidance," and "a frozen copy of the student conditioned on this guidance,
  calibrated against a same-problem placebo note to strip prompt-induced shifts, serves as
  the self-teacher on unguided rollouts." On AIME and HMMT problems where "Qwen3-4B with
  thinking fails all four unforced runs," one round "raises pass@4 from 2 (via forced
  answering) to 13 of 41 (6 to 14 for Qwen3-8B), while SFT collapses and full-solution
  OPSD reaches 5 and 11 of 41"; further rounds reach 17 and 20 of 41, and MinCPSD "leads in
  three of four LiveCodeBench settings."
- **Applies to us?** Yes, three ways. (a) It composes this note's two newest corrections
  into one recipe at our student's exact family and scale: the teacher output obeys the
  diagnosis-not-demonstration law [2606.11559, 2509.25666, 2608.23911] (earliest-derail
  localization, non-spoiling guidance), and the frozen-self teacher is calibrated against
  a "same-problem placebo note" — CoSD's message-independent confound repair [2612.35151]
  instantiated for guidance-conditioned context. (b) The hard-band evidence: on problems
  the 4B fails in all unforced attempts — our information-bound class — guidance-shaped
  supervision converts pass@4 where SFT collapses and full-solution OPSD underperforms:
  Jupiter's q≈0 result [2612.35406] reached without trace targets. (c) Constraint status:
  the teacher contributes diagnosis text only (no solutions, no token targets), but a
  stronger model writing guidance that conditions training sits squarely in the pending
  hint-authoring/privileged-context ruling class; the placebo-calibration half transfers
  either way (any hint-conditioned arm subtracts a placebo-note baseline). Caveats:
  competition math, single-turn; the black-box teacher's identity and scale unnamed in the
  abstract; no agentic, LoRA, or partial-credit evidence.

### CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining (arXiv:2612.23219, 2026) (evening)

- **Takeaway:** Alpha mining "formulate[d] ... as a long-horizon agentic task with partially
  observable Markov decision processes," against two existing poles: frozen-proprietary-LLM
  multi-agent frameworks that accumulate "experience in external memory rather than in
  model weights," and single-agent RL "driven solely by sparse trajectory-level rewards,
  which provide only coarse credit assignment over long-horizon interactions." CoCo-Alpha
  has the agent "analyze and summarize its own agent-market interaction histories into
  genuine structural alpha-skills and, conditioned on these alpha-skills, serve as its own
  teacher that provides token-level dense supervision through on-policy self-distillation
  (OPSD)," "jointly optimized with group relative policy optimization (GRPO)"; "the policy
  and the alpha-skill researcher share parameters and thus co-evolve, while the deployed
  agent requires no alpha-skill researcher, or external memory." On unseen CSI500 test
  seeds, "CoCo-Alpha-4B, trained from Qwen3-4B-Thinking," reaches annualized excess return
  0.582 in-window and "retains an AER of 0.407 with an information ratio (IR) of 3.657 out
  of the window, where all single- and multi-agent baselines driven by frontier LLMs such
  as Kimi-K3 and DeepSeek-V4-Pro suffer negative AER and IR."
- **Applies to us?** Partially — the skill-extraction pole's [OPID 2606.26790, Skill-SD
  2604.10674] first continual, deployment-stripped, same-base instance: OPSD's dense
  supervision composed with GRPO rather than replacing it (the RL-backbone design
  [2607.28076, 2604.03128]), skills self-summarized from the agent's own interaction
  histories and absent at deployment (VIVID's eval-stripping hygiene [2612.38171]), in a
  finance-flavored long-horizon agentic domain at our student's family and scale
  (Qwen3-4B-Thinking base). The out-of-window retention read (0.582 → 0.407 AER) is a
  published continual-generalization curve of the shape our stage transitions care about.
  Constraint status sits in the OPSD ruling class (token-level self-teacher over own
  experience, self-authored skills — no external teacher named); the reward is market
  backtest performance, a verifiable-but-noisy signal unlike assertion-based partial
  credit. Caveats: alpha mining is signal-mining, not tool-agent task completion — no
  tools, no partial credit, no 25-turn loop; single market; the abstract reports no
  ablation isolating the OPSD channel from the skill channel; margins face the
  reality-check bar [2610.19789].

### Why Do So Few Tokens Suffice for On-Policy Distillation? A Gradient-Based Analysis (arXiv:2612.40441, 2026) (evening)

- **Takeaway:** OPD "provides feedback on every student-generated token, yet recent work
  shows that a small fraction can suffice." Across "mathematical reasoning, code
  generation, and function calling" with distinct teacher-student pairs, "the top 5% of
  tokens by gradient norm account for over 90% of the net projection, which holds across
  tasks and training stages." NormProxy, "a lightweight scoring method that requires no
  per-token backpropagation," selects "just 1% of tokens per batch" and "rivals full OPD's
  final performance across all three tasks"; "effective selection strategies also tend to
  favor high-norm tokens and better preserve the full OPD gradient direction, suggesting a
  shared underlying mechanism." Decomposing each method's AdamW update into components
  parallel and orthogonal to the full OPD update: "training with the parallel component
  alone preserves most or all gains, whereas the orthogonal component alone is ineffective
  or even harmful." High-norm tokens "often mark decisions that steer and structure a
  response."
- **Applies to us?** Yes — the OPD-conditions cluster's mechanism paper (routed here by
  the tools pass), extending the noisy-teacher result [2608.31046] from where learning
  concentrates (low log-probability tokens) to why few tokens suffice (gradient-norm
  concentration; the parallel component carries the gains). Two imports. (a) The
  localization law [2612.08461, 2606.11559, 2608.18524, 2609.35303] gains its token-level
  anchor with a cheap locator: high-norm tokens "mark decisions that steer and structure a
  response" — a zero-cost readout of which tokens carry update mass, computable on our own
  GRPO traces without any distillation machinery, i.e. our credit-assignment question seen
  from the update side. (b) For any middle-path trial: dense supervision budgets can be
  cut ~100× at parity (1% of tokens), weakening the cost argument against a
  privileged-context arm, and the parallel/orthogonal decomposition is the falsifier any
  supervision-allocation claim must clear (SAFER's shuffle control is its cousin).
  Function calling is in the task set — the nearest task class to ours in this cluster's
  evidence. Caveats: teacher-based OPD (design intel, not recipe); single-turn
  math/code/function-calling; scales and training stages unnamed; no agentic, LoRA, or
  partial-credit evidence.

### Theoretical Analysis of On-Policy Distillation: Generalization and Pass@k (arXiv:2612.33415, 2026) (overnight)

- **Takeaway:** The routed lead (via the 2026-12-27 evening methodology pass). Theory of
  OPD's generalization and pass@k with matching bounds: "a uniform finite-sample upper
  bound relating distillation error to empirical training loss, sample size, student
  description length, and the shift in prefix distributions between training and
  evaluation," plus a complementary lower bound that "quantifies the unavoidable error
  from unobserved prefixes" and "recovers the same dependence on sample size and
  distribution shift"; the student-teacher Pass@k gap carries upper and lower bounds that
  "match in order when KL error is small." The load-bearing result: "an exact KL proximal
  update can reduce distillation error and improve Pass@1 while lowering Pass@k," with the
  mechanism that "teacher preferences can suppress correct responses on harder prompts,
  while gains on easier prompts raise Pass@1 but contribute little at larger sampling
  budgets." Synthetic experiments verify the theory; experiments on LLMs "support the
  practical relevance."
- **Applies to us?** Yes, three ways. (a) The amplification-vs-erosion debate now has its
  distillation-side proof: the pole this note tracks as the constraint's strongest
  alternative (dense teacher supervision) is shown to trade Pass@1 against Pass@k via the
  same hard-prompt suppression the RLVR side measured [2504.13837, 2507.14843] and the
  pass@k-inversion entry names (arXiv:2607.20543, curriculum-and-staged-rl.md) — so
  erosion of rare hard-prompt successes is a property of *both* poles, and the
  middle-path family is not exempt: a self-teacher is still a teacher preference that can
  suppress the student's rare correct responses on hard prompts (our reading — the
  theory's teacher is external), and the family's small-KL regime (a conditioned copy of
  the student) is exactly where the Pass@k-gap bounds are tightest. Any
  privileged-context arm therefore inherits a hard-band pass@k readout (the #E079
  residue-probe cells are the instrument) beside the effort-matching, breadth,
  cross-input, contrast, and agreement-mass duties. (b) The prefix-distribution-shift
  term makes state-locality [2605.22731] a measured error quantity — the thing PEAR
  reweights [2602.01058] and PREACT (below) shapes at training time. (c) SAFER's
  agreement-drift [2612.23791] gains its theory-grade reading: KL proximal updates push
  supervision mass toward positions that cannot change outcomes. Caveats: theory paper
  (45 pages) with synthetic and LLM experiments; single-author group; no agentic,
  multi-turn, partial-credit, or LoRA evidence; teacher-based framing throughout.

### Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation (PREACT) (arXiv:2612.38783, 2026) (overnight)

- **Takeaway:** States multi-turn OPD's state-corruption problem — "student action errors
  can alter the environment and undermine the conditions for effective supervision at
  later turns" — and fixes it at a new placement point: "At each turn, the student
  proposes several candidate responses, and a fixed teacher selects one for execution
  before its action reaches the environment. Only the selected response is retained for
  distillation and appended to the interaction history with the resulting observation."
  So "selecting a response before execution shapes not only the current supervision
  target but also the states in which subsequent learning occurs," extending "teacher
  guidance from supervising individual responses to shaping the interactions that produce
  future training data, while keeping the student as the sole source of responses." On
  "ALFWorld, ScienceWorld, and WebShop," PREACT "can improve student task performance
  across multiple model scales and under different initialization settings" (no numbers
  in the abstract; code released).
- **Applies to us?** Partially — teacher-based OPD (illegal as recipe), but it completes
  the guidance-placement taxonomy with a fourth point: before action commitment (PREACT),
  beside in-trajectory causal steps [CD-OPD 2612.08461], teacher-chosen restart turns
  [PATH-GRPO 2612.32529, synthetic-data note], and hindsight pivots [PIVOT 2609.35303,
  HINT 2606.11559]. Two transferable reads. (a) The diagnosis is the compounding-drift
  warning [Guided-OPD 2606.15912, curriculum note] restated for distillation: a wrong
  action changes the environment's responses, so later-turn supervision lands in states
  the optimal policy would never visit — in our world a wasted channel probe or an error
  response consumes one of 25 turns and re-shapes every later context, and supervision
  placed after that point trains on the corrupted history. (b) State-shaping as a
  training-time dial operationalizes PEAR's alignment axis [2602.01058]: rather than
  reweighting fixed data, choose which student trajectories generate the future's
  training states. Constraint status: teacher selection from student candidates is
  selection-only, teacher-derived supervision (the rejection/RFT family) —
  pending-ruling territory — and its cost shape (per-turn candidate sets plus a teacher
  pass) multiplies rollout cost our loop cannot carry. Caveats: short-horizon
  ALFWorld/ScienceWorld/WebShop benchmarks; model scales, LoRA status, and reward shape
  unstated in the abstract; no numbers; no venue listed.

### PreSO: Privileged Representation Isolation for On-Policy Self-Distillation (arXiv:2610.14001, 2026) (midday)

- **Takeaway:** The routed lead, verified. OPSD's dense supervision raises "a central
  question: which privileged changes are worth distilling?" — answered with "cross-problem
  recurrence as an empirical cue for potentially reusable guidance." Comparing "the
  representation shifts induced by full solutions and compact hints," hint-induced shifts
  "are more concentrated and directionally consistent across problems, and yield more
  sustained downstream gains despite revealing less information." PreSO operationalizes both
  ends: "At the source, PreSO uses compact hints to limit the solution-specific detail
  entering the privileged shift. At the target, it estimates a leading low-rank subspace from
  shifts pooled across related problems, projects the privilege-induced correction onto this
  subspace, and adds it to the student's unprivileged representation to form the
  representation-level distillation target." On five competition-level math benchmarks it
  "consistently outperforms strong baselines across Qwen3-1.7B, 4B, and 8B, improving
  average accuracy over the base model by 6.8, 9.0, and 10.0 points," and "attains the
  highest final-checkpoint average at every model scale, with improvements that persist
  through the end of training."
- **Applies to us?** Yes — three imports. (a) The hint-vs-solution representation measurement
  gives the diagnosis-not-demonstration law [2509.25666, 2606.11559, 2612.40749, 2612.17933]
  its mechanism-level account: compact hints shift representations cross-problem-consistently
  (reusable guidance) while full-solution shifts are problem-specific — so the granted hint
  arm's content screen gains a third pre-registration signal beside EpiC's reflection contrast
  [2612.40749] and E2L's gradient alignment [2611.32390]: cross-problem directional
  consistency of the privileged shift. (b) Supervision allocation now has two published
  principles — SAFER reallocates away from teacher-policy-agreement positions [2612.23791];
  PreSO keeps only the cross-problem-recurrent component — both computable on our own traces
  before any arm is funded; its persist-through-end-of-training result is the family's first
  to sit against the over-training degradation pattern [2612.17319, 2612.23791], with the
  isolation mechanism as the (unread) candidate explanation. (c) With PR-OPD below, the
  distillation target moves from token distributions to representations — a new granularity
  axis for the middle-path family. Constraint status: OPSD's privileged-context ruling class
  (representation-level self-teacher loss); who authors the compact hints is unstated in the
  abstract (NuRL's question+gold-answer form is the family default). Caveats: single-turn
  competition math; Qwen3-4B included but no LoRA, agentic, or partial-credit evidence; no
  venue listed (v2 2026-12-23).

### PR-OPD: Privileged Representation On-policy Self-Distillation for Agentic Reinforcement Learning (arXiv:2609.36642, 2026) (midday)

- **Takeaway:** The representation-level family's agentic pole. Token-probability
  self-distillation in agents is questioned by two measured phenomena: "Invisible Advantage:
  a skill in context lifts WebShop success from 42.2% to 56.2%, yet changes the probabilities
  of fewer than a quarter of the sampled tokens," and "Much to Align: a skill changes the
  hidden states of over 80% of response tokens, in a way that linear probes can trace back to
  the specific skill." PR-OPD exploits this: "After a GRPO warm start, the policy writes a
  hindsight skill for each trajectory, re-reads its own responses with that skill as a
  stop-gradient teacher, and aligns its projected hidden states to the teacher's at every
  layer alongside the reward objective, with no external skill library, separate teacher, or
  inference overhead." On ALFWorld and WebShop with two backbones it "achieves the best
  overall results in every setting, improving over GRPO by up to 4.7 points in ALFWorld
  success and 14.0 points in WebShop accuracy."
- **Applies to us?** Yes, three ways. (a) Invisible Advantage is a published mechanism warning
  for every token-level readout in our stack: a 14-point success shift can ride on changes to
  under a quarter of sampled-token probabilities — advantage-based and token-probability
  credit (our step-credit arm #E087 included) can miss representational effects, and SAFER's
  forced-continuation probe [2612.23791] inherits the same boundary: positions that change
  outcomes need not be positions where token probabilities move. (b) The composition order is
  the reverse of OPD-before-RL [2610.02781]: GRPO first, privileged self-distillation layered
  on top — the middle path is now published in both orders — and the stop-gradient own-skill
  teacher is GRSD's policy-native-reflection axis [2607.28076] at representation level.
  (c) Together with PreSO [2610.14001], the strongest published signal that the
  privileged-context benefit channel is representational first, token-level second. Constraint
  status: OPSD's privileged-context ruling class (self-written hindsight skill; no external
  teacher). Caveats: binary rewards, short-horizon ALFWorld/WebShop; backbones, LoRA status,
  and reward composition unstated in the abstract; no venue listed; margins face the
  reality-check bar [2610.19789].

### An Analytical Model of Compute-limited Multistage Training Pipelines (arXiv:2611.13276, 2026; NeurIPS 2026) (midday)

- **Takeaway:** An "analytically tractable high-dimensional model combining unsupervised
  pretraining with a linear autoencoder, supervised fine-tuning (SFT) with noisy stepwise
  labels, and reinforcement learning (RL) with sparse episodic rewards," yielding
  "approximate low-dimensional learning dynamics that closely match simulations." Findings:
  "finite pretraining data imposes a representation-dependent performance limit" (Bayes error
  scaling "as the inverse square root of the pretraining sample ratio," the same exponent in
  asymptotic SFT and RL errors); "SFT initialization shortens the initial RL plateau induced
  by sparse rewards, an effect we also observe in OLMo-2 1B on GSM8K"; "Longer SFT warm starts
  additionally improve asymptotic RL performance"; optimal three-stage compute allocation
  "depends on supervision quality and total budget, with a non-monotonic dependence of the RL
  compute share on budget"; and "a complementary compositional model shows how RL selectively
  strengthens task-relevant pretrained skills while largely preserving unused skills."
- **Applies to us?** Yes — the erasure bracket's first pro-persistence datapoint, plus two
  transferable pieces. (a) "Longer SFT warm starts additionally improve asymptotic RL
  performance" contradicts endpoint-insensitivity [2606.09059] and the content-discarding
  account [2611.26756] inside its own regime — noisy stepwise SFT labels, sparse episodic RL
  rewards — so the erasure question now splits by supervision quality: warm-start dose may
  move the RL endpoint under weak supervision while gold-content SFT is discarded. If the
  constraint is ever revisited, the pre-registration axis is dose × supervision quality
  beside state-alignment [2602.01058]. (b) Plateau-shortening prices what a warm start would
  buy our q≈0 band: speed-to-first-signal under sparse rewards — the same plateau the
  zero-variance gate theory [2612.11691] describes as untouched-without-variance. (c) RL's
  selective strengthening ("task-relevant pretrained skills while largely preserving unused
  skills") is the compositional form of the restraint-can-track-capability reading, and the
  allocation frame (supervision quality × budget, non-monotonic RL share) is a design
  template for stage-9+ budget splits. Caveats: theory paper — linear-autoencoder model with
  a single OLMo-2 1B GSM8K check; no agentic, LoRA, partial-credit, or multi-family evidence;
  NeurIPS 2026 per the fetched page's comments field.

### MOPD: Multi-Teacher On-Policy Distillation for Capability Integration in LLM Post-Training (arXiv:2606.30406, 2026) (evening)

- **Takeaway (profiled from full arXiv HTML this pass):** The multi-teacher-from-RL-teachers
  primary. Per-domain specialised RL from a shared SFT checkpoint yields frozen domain
  teachers; the student (initialised from that same checkpoint) trains on its own rollouts,
  each trajectory "dispatched to its corresponding domain teacher according to the task's
  domain," under a per-token reverse KL to that teacher — capability integration realised
  "in policy space through per-prompt routing rather than weight-space fusion." On
  Qwen3-30B-A3B across math / instruction following / software engineering, MOPD's
  normalised score is 0.937 vs Mix-RL 0.882, Cascade RL 0.775, Off-Policy Finetune 0.824,
  Param-Merge (average) 0.328, and Param-Merge (task arithmetic) 0.857 — "inheriting nearly
  all of each teacher's capability" (per-domain closure 0.91-0.95, the smallest range of any
  method); the recipe is deployed in a frontier-scale model (MiMo-V2-Flash), matching or
  exceeding its teachers on most of seven benchmarks. Two loss forms, "comparable" under
  same-origin teachers: policy-gradient (teacher–student log-difference as a per-token
  advantage, two-side clipped at ±5, which "drops directly into existing PPO/GRPO training
  frameworks") and top-k=64 distillation with a bias-correction term. Same-origin teachers
  are load-bearing: swapping the math teacher for a stronger external model
  (Qwen3-235B-A22B) raises initial KL ~5× (~0.19 vs ~0.04) and degrades the student under
  both forms — entropy contracting 0.30 → 0.21 as "the student's policy narrows toward a
  single mode," the top-k form diverging catastrophically around step 18.
- **Applies to us?** **Direct — the OPD-3T primary.** The legalised form (own RL parents
  only, per the amended ban) is exactly this paradigm, and three design laws transfer.
  (a) Route, never pool: each state sees ONE teacher, so teachers never disagree on a state
  and each parent's mode is preserved — their Param-Merge collapse (0.328; instruction
  following falling 78.40 → 53.74 under plain averaging) is the published mirror of our
  blend-B dilution (44% headroom capture at two parents, 28% at three). (b) Same-origin
  teachers are the stability requirement, and our parents satisfy it by construction (one
  base, one LoRA budget) — the controlled-swap failure is the mechanism-level argument
  against any external-teacher substitution. (c) The PG form is GRPO-compatible with the
  advantage computation as the only change, and their MOPD stage ran N=1 without dynamic
  sampling (dense per-token signal replaces the zero-variance machinery). Residuals:
  30B-A3B full-parameter; teachers are domain specialists (continuous), not same-domain
  siblings holding discrete modes; the student initialises from the shared pre-RL SFT
  checkpoint (our analog is the base or the champion blend — see Merge-Guided MOPD
  [2612.28478] for the merge-init form); no multi-turn partial-credit agent tasks in the
  main grid. The survey's earlier characterisation of MOPD as "peer-conditioned
  success/failure rollout groups" [2604.00626] does not match the fetched primary and is
  superseded by it.

### OPDArena: Understanding Learning and Forgetting in On-Policy Distillation (arXiv:2610.25651, 2026) (evening)

- **Takeaway:** A framework comparing SFT, RLVR, and OPD "across five pretrained models and
  diverse teacher sources," jointly evaluating mathematical learning, general capability
  retention, and predictive distribution changes. Load-bearing findings: "Teacher choice
  strongly shapes retention: students of RLVR-trained teachers improve on the target task
  while retaining prior capabilities, whereas students of SFT-trained teachers incur
  greater capability loss"; out-of-domain distribution change "shows a more consistent
  positive association with forgetting than in-domain change"; and controlled teacher
  comparisons show "the task-specific preferences teachers acquire through post-training
  make student updates more concentrated in-domain."
- **Applies to us?** Direct for OPD-3T teacher provenance — our teacher set is all-RLVR,
  the retention-favourable provenance by the published split, so multi-teacher retention is
  inherited by teacher choice rather than needing a retention term. Two readouts to
  pre-register: OOD predictive-distribution change as the forgetting tracker (our paired
  nine-blocks are the behavioural version), and in-domain concentration (a multi-teacher
  student's updates concentrate where its parents' post-training preferences agree).
  Caveats: math learning + general-capability retention, single-turn; five models unnamed
  in the abstract; no LoRA, no partial-credit, no multi-turn agents.

### Recovery, Transfer and Forgetting with On-Policy Distillation (arXiv:2612.13544, 2026) (evening)

- **Takeaway:** A systematic OPD study measuring recovery of the teacher's expertise in the
  distilled domain, transfer to domains the student never sees, and forgetting of skills
  neither teacher nor data covers — "across two model families, three domains, RL and SFT
  teachers, and single and multi-teacher setups": "students recover over 95% of the
  teacher's expertise," "significantly but partially transfer their teachers' expertise in
  other domains," and "show no systematic forgetting." Dynamics: "recovery is reached early
  and is maintained as training continues, transfer grows with additional steps, and longer
  training does not cause forgetting"; the findings "hold for multi-teacher distillation,
  distillation from SFT teachers, and distilling across model sizes."
- **Applies to us?** Yes — the retention baseline OPD-3T pre-registers against: >95%
  recovery with no systematic forgetting is the published expectation for a same-family
  multi-teacher OPD run, and our paired nine-block regression gate is the local instrument
  for the negative tail. Read together with OPDArena [2610.25651]: average retention is
  high, but retention is teacher-provenance-dependent — RLVR teachers (our case) are the
  safe provenance. Caveats: reasoning-style domains, single-turn; no partial-credit
  multi-turn agents; parameterization unstated in the abstract.

### Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation (arXiv:2612.11322, 2026) (evening)

- **Takeaway:** Reframes OPD from RL teachers as a manifold-fit problem: "a teacher is
  unreachable when its output distributions lie off the student's manifold, which is the
  set of distributions the student architecture can represent." Measurements (Qwen3-1.7B
  student): its own same-architecture RL teacher is "reachable by construction" (final
  top-16 overlap 0.9816, KL 0.0016); larger same-family RL teachers plateau near 0.75
  overlap (KL 0.2907 / 0.1665 for 4B / 8B teachers); and "normalized geometric mixtures of
  pre-RL and RL output distributions remain close to the student's manifold" (overlap
  >0.94, KL <0.01 across mixture weights 0.8-1.2). The multi-teacher cell: "domain-routed
  distillation yields a closer fit to each domain's RL teacher than unrouted distillation
  from mixtures of the teachers' output distributions" — mean final overlap 0.9759, KL
  0.0036 across math and code.
- **Applies to us?** Direct — the mode-preservation-vs-averaging question gets its measured
  answer: distilling from MIXTURES of teachers' distributions fits each teacher worse than
  routing does, so a pooled per-token KL is the predicted-bad form and per-prompt routing
  the published-good one. Two further transfers: same-architecture RL teachers (our
  parents — Qwen3.5-4B LoRA siblings of one base) sit in the reachable-by-construction
  class, the favourable fit regime; and geometric mixtures of pre-RL and RL distributions
  staying near-manifold is a published footing for interpolation-style blends like our
  champion. Caveats: fit is output-distribution overlap/KL, not task success; math/code
  domains; no multi-turn; parameterization unstated.

### Beyond the Teacher: Understanding and Preserving Distillation Overshoot in Agentic On-Policy Distillation [SPOD] (arXiv:2610.25034, 2026) (evening)

- **Takeaway:** Uncovers "distillation overshoot" in multi-turn agentic OPD: "a smaller,
  initially weaker student can substantially outperform its teacher during training, only
  to regress as distillation continues." Decision- and task-level analyses trace it to "two
  competing effects of OPD: repairing weak student decisions and eroding successful student
  choices that the teacher disfavors" — repair outpaces erosion early (student surpasses
  teacher), erosion overtakes late (gains vanish). SPOD "selectively masks conflicting
  teacher supervision on successful student choices and introduces a soft probability floor
  to counteract their erosion," requiring "only binary episode success and model
  probabilities already available during OPD." Across two model families and three agentic
  benchmarks: final success up to +15.2 points, surpassing the teacher by up to 20.0, with
  final checkpoints beating ordinary OPD's best intermediate checkpoints in all six
  settings.
- **Applies to us?** Direct — the per-token-KL mode-erosion mechanism in our regime: even a
  single teacher's KL deletes student modes the teacher disfavours, precisely the failure a
  champion-blend student meets on families where it already exceeds a parent (the
  negative-advantage problem Merge-Guided MOPD [2612.28478] solves from the multi-teacher
  side). The mask + floor guard composes with our binary-pass signal constraint-clean
  (mask teacher signal on rollouts our verifier passes). Caveats: single teacher; binary
  episode success where our partial credit is richer; model scales and benchmarks unnamed
  in the abstract; multi-turn agentic but not partial-credit/LoRA.

### Multi-Teacher On-Policy Distillation via Gated Meta-Learning [GMOPD] (arXiv:2612.32062, 2026) (evening)

- **Takeaway:** Names the failure that grows with teacher strength: "current methods easily
  suffer from a teacher-strengthening paradox — stronger teachers can yield a worse merged
  student — due to increasingly specialized reasoning patterns and the resulting loss of
  student-teacher overlap across domains." GMOPD formulates each base-referenced OPD task
  "as a KL-regularized RL problem," optimises "a meta-objective that learns a shared
  initialization capable of rapidly adapting to each teacher," and trains "an adaptive rank
  gate that selectively activates teacher-relevant LoRA ranks while protecting capabilities
  required by the remaining teachers." Across six benchmarks (mathematical reasoning,
  coding, scientific reasoning, instruction following, tool use, general reasoning) and
  multiple model scales: "consistently outperforms existing merging and distillation
  methods, scales to 20 heterogeneous teachers, and composes complementary capabilities
  beyond those of individual teachers."
- **Applies to us?** Direct for the disagreement-resolution menu — the per-task gating pole:
  rank-level gating that protects the other teachers' capabilities is LoRA-native and maps
  onto our adapter-rank budget, and "composes complementary capabilities beyond those of
  individual teachers" is the mode-holding claim our weight-averaging failed to deliver.
  The paradox is the named parent-choice rule for OPD-3T: pick parents by complementarity,
  not strength. Caveats: model scales unnamed in the abstract; where the gate lives
  (student-side vs teacher-side) is abstract-level; no multi-turn partial-credit.

### A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth [Depth-MOPD] (arXiv:2612.28238, 2026) (evening)

- **Takeaway:** Output-only MOPD supervision leaves "large teacher-student gaps" at
  intermediate layers, where "RL specialists diverge most from their shared base model."
  Depth-MOPD fuses "specialists' intermediate predictions weighted by alignment with the
  student's needs" along student trajectories and dynamically selects high-loss layers
  online. Across two model families and three scales (math, coding, instruction following):
  "closes roughly 90% of the base-to-specialist gap," is "8.2-14.5 percentage points
  higher" in overall recovery than domain-routed MOPD, and "surpasses the coding specialist
  on average at every scale"; dynamic layer selection beats full-depth supervision with
  39.7% less training compute. Analysis: "intermediate layers sustain broader specialist
  fusion than final outputs, shifting from balanced early mixtures to domain-specific
  deeper ones."
- **Applies to us?** Medium-high — the per-state fusion pole of the disagreement menu (vs
  routing and gating), and representation-level in exactly the PR-OPD/PreSO sense
  [2609.36642, 2610.14001]: if our parents disagree at the token level but align
  representationally, intermediate-layer fusion preserves more than output-level routing,
  and the note's token-level readout blind spot applies to multi-teacher diagnostics too.
  Caveats: math/coding/instruction-following, single-turn; requires intermediate access to
  every teacher (infra cost grows with parent count); LoRA and multi-turn unstated.

### Merge Once, Then Distill: Rethinking When to Use Expert Weights in Multi-Teacher On-Policy Distillation (arXiv:2612.28478, 2026) (evening)

- **Takeaway:** Existing MOPD "faces the twin challenges of slow convergence from a
  supervised fine-tuning (SFT) model and incomplete recovery of expert performance";
  rethinking when to use expert weights shows "a strong initial merge lets ordinary MOPD
  outperform fully trained baselines early in training" — from a strong merge, 25 steps of
  ordinary MOPD beat the fully trained state-of-the-art Open-MOPD and IM-MOPD (8× and 4×
  step speedups). But a merged student that "matches or exceeds its teacher" breaks naive
  imitation: "direct imitation can assign negative advantages even in valid responses and
  erode those strengths." Merge-Guided MOPD initialises the student from the merge and
  reuses that merge "as an online reference so that the student learns where it lags while
  retaining existing strengths" — a domain-specific proxy teacher incorporating merged
  token preferences, stopping correction that preserves expert stopping behaviour, and
  selective down-weighting that reduces penalties on verified student responses. On
  SmolLM3-3B and Qwen3-4B: final mean recovery 102.49% and 99.96%, outperforming Open-MOPD
  and IM-MOPD by 14.31 and 11.02 percentage points.
- **Applies to us?** **Direct — the OPD-3T initialisation question answered at Qwen3-4B.**
  Our champion blend is exactly their "strong initial merge," and their negative-advantage
  finding is the first failure mode to pre-register: a student that already beats a parent
  on a family receives punitive gradients on its own winning modes there. The
  merge-as-reference guard plus down-weighting on verified (binary-pass) student responses
  composes with our verifier signal, and the 25-step result prices the compute (probe-scale
  before any full run). Caveats: domain-specialist teachers and single-turn domains; LoRA
  unstated; recovery normalised to the teacher set.

### Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation (arXiv:2612.36522, 2026) (evening)

- **Takeaway:** The common-basis benchmark the cluster lacked: "10 representative methods
  across six domains and three model sizes," 14 benchmarks, 450 checkpoint evaluations, and
  12,915.4 recorded TPU-hours, covering standard OPD baselines, single-teacher OPD methods
  applied to MOPD, and dedicated MOPD methods. Three findings: "basic MOPD with standard
  OPD objectives already approaches the teacher composite reference, leaving limited room
  to improve final accuracy"; "similar final scores mask substantial differences in
  convergence speed, training stability, and multi-teacher compute cost"; and
  "near-identical single-turn performance contrasts with sharp divergence and severe
  degradation on multi-turn agentic tasks." Code, specialist teachers, and evaluation
  pipelines are promised for release.
- **Applies to us?** Yes — two adoptions. (a) The caution datapoint: multi-teacher OPD
  instability concentrates exactly in our regime — multi-turn agentic tasks — where
  single-turn scores are published to look identical; any OPD-3T single-turn pilot read is
  therefore non-decisive by published evidence, and the paired nine-block multi-turn read
  is. (b) The common-basis bar for MOPD-cluster margin claims (the multi-teacher analog of
  the self-distillation reality check [2610.19789]). Caveats: method list / domains /
  sizes unread (release pending); no partial-credit; TPU-side infrastructure.

### OPHD: Off-Policy Hindsight Distillation (arXiv:2612.08251, 2026) (overnight)

- **Takeaway:** OPD "requires a teacher trained in a separate run and a second set of
  student rollouts, roughly doubling training cost"; OPHD instead "obtains a dense signal
  within a single GRPO run. A teacher trains with GRPO as usual, while the student
  generates no rollouts of its own and instead replays the teacher's batches in order,
  with importance weighting to correct for the off-policy data. At fixed intervals, the
  teacher checkpoint is frozen as a look-ahead teacher that has already trained on the
  batches the student replays. This teacher scores every token with a bounded, normalized
  advantage that can train the student on its own or shape the verifiable task reward
  without reversing its sign." The multi-domain extension (MOPHD) runs "one online teacher
  per domain": on Qwen3-8B across instruction following, search QA, and τ²-bench, MOPHD
  improves mean accuracy "+3.2 points (9% relative) over GRPO and +2.0 points (5%
  relative) over multi-teacher OPD, at 1.15x GRPO's training time versus 1.99x for MOPD";
  single-teacher verifier-shaped OPHD "improves τ²-bench multi-turn tool use by +8.5
  points (28% relative) over GRPO in mixed-domain training at 1.19x its cost." OPHD is "a
  drop-in replacement for GRPO that requires no pre-trained teacher to get dense rewards."
- **Applies to us?** Yes — direct for the OPD-3T design, on four axes. (a) The teacher is
  a same-run GRPO twin — an own RL parent, so the dense signal is constraint-legal by the
  amended ban with "no pre-trained teacher" anywhere in the loop. (b) The verifier-shaped
  mode composes the family's sign-preservation law [GRSD 2607.28076; RLSD 2604.03128]
  with a legal teacher signal — and it is the multi-turn arm: +8.5 τ²-bench multi-turn
  tool use at Qwen3-8B is a direct counter-datapoint to the MOPD benchmark's "severe
  degradation on multi-turn agentic tasks" warning [2612.36522], so multi-turn
  instability is form-dependent, not intrinsic to dense signals. (c) MOPHD prices the
  multi-teacher variant at 1.15x GRPO vs MOPD's 1.99x — removing the student-rollout set
  is the cost lever OPD-3T's P(~+5) pricing must beat. (d) The look-ahead teacher is a
  new mechanism in the family: distillation from a later-checkpoint own teacher that has
  already seen the data the student replays — the off-policy state-alignment axis [PEAR
  2602.01058] handled by importance weighting instead of student rollouts. Residual for
  OPD-3T: our parents are already-frozen checkpoints, so the online-teacher variant means
  training a live twin rather than reusing the parents. Caveats: Qwen3-8B with LoRA
  unstated; τ²-bench binary success, not partial credit; single paper, no venue listed;
  the compact in [tool-use-training.md](tool-use-training.md) cross-references this entry.

### A Few Advantage Signs Can Make or Break On-Policy Distillation (arXiv:2612.44503, 2026) (overnight)

- **Takeaway:** "Stronger teachers can yield worse OPD outcomes than weaker ones across
  domains and model families," traced "to a few opposite advantage signs between the
  teachers": "swapping only signs between the two teachers swaps their OPD outcomes," yet
  "in most domains, the student still improves when we flip nearly half of the effective
  teacher's signs at random." Conversely, "the student can retain nearly all of the OPD
  gain when we keep only the signs at the 20% of positions with the largest advantage
  magnitudes from effective teachers and flip the rest"; at these critical positions "the
  two teachers often assign opposite advantage signs to the same token," and "replacing
  the ineffective teacher's signs with those of the effective teacher only at critical
  positions where they disagree closes nearly 90% of the OPD performance gap. Even simply
  masking these updates with opposite signs can turn a drop in student performance into a
  substantial gain with the same teacher." The reference problem — "identifying which
  updates to mask remains difficult without a reference" — resolves via the student's own
  history: "the student's own early reinforcement learning (RL) checkpoint provides a
  useful reference, and starting OPD from it yields further gains when we mask updates
  that oppose earlier RL at critical positions. Thus, what a student learns through early
  RL can also guide how it learns from a stronger teacher in OPD."
- **Applies to us?** Direct — the OPD-3T masking rulebook, published three days before
  the design's evaluation window. (a) The sign-vs-magnitude decomposition is the
  advantage-side twin of the gradient-norm concentration [2612.40441]: gains live in sign
  decisions at high-magnitude positions, so a multi-teacher arm pre-registers a
  position-level sign-agreement read (where do the parents disagree, and at what advantage
  magnitude?) — computable from our own rollout data before any distillation run is
  funded. (b) GMOPD's teacher-strengthening paradox [2612.32062] gets its mechanism: a
  stronger teacher flips signs at critical positions, so OPD-3T parent choice is
  sign-agreement at high-magnitude positions, not strength. (c) The own-early-RL-checkpoint
  reference generalizes Merge-Guided MOPD's merge-as-reference guard [2612.28478]: start
  the student from its own RL lineage and mask teacher updates that oppose it — the
  negative-advantage erosion guard our champion-blend student needs exactly on families
  where it already beats a parent. Caveats: teacher-based OPD (design intel, not recipe);
  scales, domains, and parameterization unstated in the abstract; no agentic,
  partial-credit, or LoRA evidence; no venue listed.

### When to Use the Solution: Preserving Exploration in On-Policy Self-Distillation for Reasoning Models [FS-OPSD] (arXiv:2612.42611, 2026) (overnight)

- **Takeaway:** Solution-conditioned OPSD supervision may not be appropriate "at every
  reasoning state, particularly when model is still exploring competing continuations,"
  and "uniformly applying such supervision can degrade performance in thinking mode."
  Measurement: "solution conditioning frequently changes unprivileged self-teacher's
  leading candidate at high-entropy fork states, whereas the leading candidate is usually
  preserved at low-entropy lock states." FS-OPSD therefore "separates the decision of
  when to use privileged supervision from how to shape supervision targets": source
  selection applies "unprivileged self-teacher at forks and privileged self-teacher at
  locks," plus target reshaping "to balance weights of selected source." Across five
  thinking models and three math benchmarks: gains "in averaged avg@16 up to 8.26% over
  vanilla OPSD and up to 2.36% over corresponding base models."
- **Applies to us?** Yes — the privileged-context family's allocation axis gains its
  uncertainty-conditioned member, beside SAFER's agreement-mass reallocation [2612.23791]
  and PreSO's cross-problem recurrence [2612.14001]: privileged supervision is applied
  where the policy is already committed (low-entropy locks) and withheld where it is still
  exploring (high-entropy forks). Two consequences. (a) It confirms SCOUT-OPD's
  teacher-unreliability localization [2612.21617] from the repair side: high-entropy
  prefixes are exactly where privileged conditioning flips the leading candidate — so any
  hint- or feedback-conditioned arm (#E081 family) inherits a pre-registration readout:
  hint-induced leading-candidate flips at fork states are the exploration-inhibition
  signature to watch, and EpiC's reflection-contrast duty [2612.40749] gains its
  entropy-gated placement rule. (b) The fork/lock gate is computable from our own
  persisted logprobs before any arm is funded — the cheapest allocation instrument in the
  family. Caveats: single-turn math on thinking models; scales unstated; no agentic, LoRA,
  or partial-credit evidence; no venue listed.

### Pointwise KL Clipping and Late-Training Drift in On-Policy Self-Distillation (arXiv:2612.42562, 2026) (overnight)

- **Takeaway:** "OPSD's gains are fragile: accuracy improves for about a hundred steps
  and then falls." Training "Qwen3-1.7B and 4B with LoRA on competition math" yields two
  load-bearing properties. First, "the published loss caps every term of its per-token KL
  divergence. In our measurements the cap hits the teacher's preferred token at more than
  a third of positions, and there it reverses the training signal: the student is pushed
  away from that token. Yet replacing the cap's backward rule with one that keeps the
  signal makes the student 5 to 7 points worse, so how the cap passes gradient matters."
  Second, "as accuracy falls, the weights drift steadily in one direction instead of
  oscillating, moving past a better point. A smaller learning rate chosen on held-out
  problems largely avoids the decline and raises the final 1.7B score from 38.1 to 41.0;
  at that rate, none of the interventions we test helps." Reporting audit: "Half of the
  twelve recent papers we examined report the best checkpoint on the test set, which
  hides the decline. We recommend reporting the final checkpoint at a learning rate
  chosen on held-out data."
- **Applies to us?** Yes — the middle-path family's first training-dynamics study at our
  exact parameterization class (Qwen3-4B, LoRA, per-token KL to a conditioned
  self-teacher), with four imports. (a) The ~100-step peak-then-decline is the
  over-training degradation pattern [2612.17319, 2612.23791] now measured under LoRA —
  any local dense-signal arm pre-registers peak-checkpoint capture, and the reporting
  audit is published backing for our beats-final-checkpoint readouts [2609.36569,
  2605.18852, benchmarks note]: test-set best-checkpoint reporting hides exactly this
  decline. (b) The cap-reversal paradox is a loss-shape caution: the clipping cap
  reverses the training signal at >1/3 of positions yet "fixing" it costs 5-7 points —
  the cap is load-bearing stabilization, so loss-shape modifications need their own
  ablation rather than porting (the TRSD heavy-tail flag's neighbor [2612.08430,
  flagged not entered]). (c) The late-training drift — steady one-directional movement
  past a better point — is the low-pass-filter drift mechanism [2601.04537,
  lora-peft-for-rl.md] measured inside OPSD, with the held-out-chosen LR as the
  published avoidance; couples to our lr 4e-5 and any dense-signal arm's LR sweep.
  Caveats: single-author, single-turn competition math; no agentic, multi-turn, or
  partial-credit evidence; no venue listed.

### LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation (arXiv:2612.42984, 2026) (overnight)

- **Takeaway:** "Asynchronous on-policy distillation removes the straggler waits of
  training a student model on its own rollouts with teacher feedback, but stale rollouts
  destabilize reverse-KL learning." Across "60 math runs and 64k-context multi-turn
  agents using one teacher score per token," comparing "keeping the student probability
  live inside the advantage against rebuilding rollout KV caches after weight updates":
  "the advantage baseline, not the KV cache, governs stability. Blending the stale rollout
  baseline (α=0) with the live trainer baseline (α=1) yields an exact gradient
  decomposition: any α<1 repels the student from the sampling policy, while α>1 adds a
  stabilizing anchor toward it. Off-policy drift drops 569× across α=1 on non-thinking
  math (stabilizing by α=0.5 on thinking math), whereas stale baselines cause delayed
  oscillation and heavy length truncation. Rebuilding KV caches gives no reliable gain at
  α=1 and fails to prevent instability or truncation bloat at α=0. Retaining KV caches
  with live baselines... matches synchronous distillation while running 2.19×–2.25×
  faster on math and 6.06×–6.31× faster on 64k agents."
- **Applies to us?** Partially — the OPD-side staleness rule for the async trainer any
  local dense-signal arm would run on: keep the baseline live (α≥1) and do not pay for KV
  rebuilds — the failure signatures (delayed oscillation, truncation bloat) join the
  pre-registration stack beside the async collapse monitor [2612.39594,
  agentic-rl-methods.md], and the α>1 stabilizing anchor is a config-level dial if
  staleness ever bites. The 64k-context multi-turn agents in the eval set are the nearest
  horizons-class datapoint in the family. Caveats: infrastructure-flavored teacher-score
  mechanics; scales and model families unstated in the abstract; no partial-credit or
  25-turn evidence; single paper, no venue listed.

### ModuleFit: Preserving Module Composition in Model Merge (arXiv:2612.44671, 2026) (overnight)

- **Takeaway:** "Existing merging methods still fall well short of the experts they
  combine and remain less competitive than training-based integration such as
  multi-teacher on-policy distillation (MOPD)." The finding: "the composition of modules
  within each decoder layer is critical: resetting one projection of an expert to its
  base weights barely changes its scores, whereas resetting a whole component causes a
  huge drop." ModuleFit "merges layer by layer: it fits each linear projection in closed
  form, then the attention and feed-forward components in turn, and finally the full
  decoder block, using only a few hundred unlabeled prompts per expert. Merging six
  Qwen3.5-9B experts, Modulefit reaches 98.9% of the experts' specialist average while
  retaining 96.9% of the base model's general capability," with an open merging benchmark
  (MergeBench-VL) released alongside.
- **Applies to us?** Medium-high — the merge side of the consolidation channel gains its
  ceiling datapoint, against the MOPD cluster's collapse numbers [2606.30406: Param-Merge
  (average) 0.328 normalized] and our own dilution ladder (blend B 44% headroom capture
  at two parents, 28% at three; M2's 64% exclusive-wins): module-composition-aware fitting
  reaches 98.9% of the specialist average at Qwen3.5-9B, so the merge-vs-MOPD gap is a
  method property, not a law — and #E091's untested third algorithm (DARE) now has a
  fourth candidate beside it (the averaging cluster in
  [lora-peft-for-rl.md](lora-peft-for-rl.md) owns the recipe side; this entry
  cross-references it). The one-projection-vs-whole-component asymmetry is also a
  parity-gate upgrade: per-projection reset sensitivity is a finer instrument than the
  per-module energy pre-flight for locating which merged components carry which parent's
  wins. Caveats: SFT/specialist fine-tuned experts at 9B full-parameter, not RLVR LoRA
  adapters; merging, not same-run checkpoint averaging; no verifiable-reward or agentic
  evidence; no venue listed.

### MemDist: Memory-Guided Self-Distillation for Recursive Agentic Post-Training (arXiv:2612.44208, 2026) (overnight)

- **Takeaway:** Recursive agentic post-training that "internalizes the agent's own
  experience into its weights autonomously, selectively, and efficiently": a frozen
  parent "accumulates a memory bank and then serves as a memory-assisted teacher with
  retrieved memories"; Selection retains "only advantage trajectories, i.e., teacher
  trajectories on tasks where the teacher outperforms the parent"; Distillation removes
  "retrieved memories... from these trajectories, and a memory-free student is trained on
  them via offline supervised fine-tuning," replacing "the parent only if it passes
  validation." Theory: the selection step "favors higher returns among valid teacher
  trajectories" and clarifies "when a memory-free student can surpass its memory-assisted
  teacher in the distillation step." Result: "MemDist consistently outperforms the
  strongest baseline by 7.9-9.9 percentage points in average test success rate on
  ALFWorld, WebShop, ScienceWorld, and AutomationBench with three Qwen3.5 models (9B,
  27B, and 35B-A3B)," using "50-74% fewer total GPU-hours than GRPO and 61-76% fewer than
  SEED."
- **Applies to us?** Yes — the cluster's first AutomationBench datapoint at our model
  family: a published Qwen3.5 agentic post-training result on our benchmark family, so
  its GRPO-relative margins and cost ratios are external calibration for what the
  banned pole buys there (the recipe is offline SFT on own memory-assisted trajectories —
  HSL's form [2607.04235]; the design laws are not banned). (a) Advantage-trajectory
  selection — distil only where the memory-assisted teacher beats the parent — is SPOD's
  erosion guard [2610.25034] applied at the trajectory level, and it is the recursion-form
  answer to our negative-advantage problem: a student that already beats a parent on a
  family skips that family's trajectories entirely. (b) Memory-stripped training with
  validation-gated replacement ("replaces the parent only if it passes validation") is
  the deployment hygiene our champion-selection discipline mirrors, and the
  surpass-your-memory-assisted-teacher theory is the internalization question [2612.10449,
  flagged not entered] in recursion form. (c) The memory bank is external machinery at
  teacher time only — the training-free-recursion/weights axis our replay arm measured
  from the other side (#E089: 43.0 vs the blend's 46.83). Caveats: 9B-35B
  full-parameter (not 4B/LoRA); binary success metrics; the SFT-form step means every
  margin prices the banned pole, not the middle path, and faces the reality-check bar
  [2610.19789]; single paper, no venue listed.

### Sharpen-OPSD: Future-Mass-Guided On-Policy Self-Distillation from Sharpened Distributions (arXiv:2612.42559, 2026) (overnight)

- **Takeaway:** "Raising the probabilities of complete responses under a frozen base
  model to a power can improve reasoning without reference solutions, verifiers, or
  external teachers"; on-policy power distillation "aims to reproduce this sharpened
  distribution in a single autoregressive pass, removing the need for search at
  inference." The block-boundary difficulty: a candidate block's exact probability depends
  on "the sum of the powered probabilities of all valid continuations, which we call
  future mass," and "ignoring this term can favor locally likely prefixes that are
  difficult to extend and misweight the blocks used for distillation." The forward KL from
  the sequence-level power distribution "decomposes exactly over block boundaries";
  Sharpen-OPSD estimates the future-mass factor online "by short-horizon importance
  sampling under the frozen base model," with the same estimate guiding "ancestor
  selection and weights the student-generated blocks along surviving lineages." On 183
  problems from five mathematics competitions it "achieves the highest mean pass@1 on all
  three backbones, Qwen3-4B-Base, Qwen3-8B-Base, and Qwen2.5-Math-7B," improving "on the
  base models by 10.69 to 11.75 percentage points and outperform[ing] both
  verifier-supervised GRPO and OPPD without lookahead" (OPPD is not registered here; the
  comparison is quoted, not evaluated).
- **Applies to us?** Partially — the teacher-free pole's newest member: the teacher is
  the frozen base under power reweighting (EpiC's frozen-self class [2612.40749]; no
  references, no verifiers, no external model — constraint-clean by construction). Two
  transferable pieces. (a) Future mass is a horizon-aware valuation — "will this prefix
  extend to a valid continuation" — the same quantity SPLICE's continuation valuation and
  PIVOT's pivot-step analysis operationalize [2611.34777, 2609.35303]: inside our
  deterministic world, short-horizon continuation counts are a free branch-from-turn
  readout for the never-pass pool, and "locally likely prefixes that are difficult to
  extend" is the turn-level credit trap named at block level. (b) The amplification
  account gains its purest objective: the teacher is by construction a sharpened version
  of the base's own distribution — no new information enters — yet pass@1 rises 10.69-11.75
  and beats verifier-supervised GRPO; the pass@k readout duty [2511.16231, 2612.33415]
  applies before any sharpening-style signal is credited with learning. Caveats:
  single-turn competition math on Base checkpoints (not post-trained, not LoRA); 183
  problems; particle-parallel extension is rollout machinery our loop lacks; no agentic
  or partial-credit evidence; no venue listed.

### ReAscent: Recursive Self-Improvement Beyond Reinforcement Learning Plateaus (arXiv:2612.45062, 2026) (midday)

- **Takeaway:** Recursive self-improvement (RSI) methods "construct training signals from
  the previous generation's problem-solving experience and rely primarily on reinforcement
  learning (RL) to update the language model's weights," but "gradient interference across
  problems causes the model to forget some solutions as it learns others," and "performance
  plateaus when forgetting offsets the gains from learning new solutions." ReAscent "uses
  distillation to reduce forgetting during subsequent RL. In each round, we initialize the
  student with the weights of the original model. Through on-policy distillation (OPD), the
  student inherits its predecessor's strategies and closely matches its performance while
  returning to a learning state in which the acquisition rate exceeds the forgetting rate.
  The student then explores new solutions independently using Group Relative Policy
  Optimization (GRPO) and becomes the teacher for the next round." On mathematical
  reasoning, code generation, and question answering it "surpasses the performance plateau
  of a single RL run and yields further gains over multiple rounds without additional
  training data or a larger model."
- **Applies to us?** Yes — the own-RL-predecessor OPD form the amended ban legalizes,
  published as a plateau-breaking round structure, on three axes. (a) Provenance: the
  teacher is the model's own RL predecessor, and the student re-initializes from the
  ORIGINAL weights each round — behavior is inherited by OPD, not by weights, which
  sidesteps the warm-start erasure channel entirely (the built-upon pole [2610.02781],
  now as a repeating cycle). (b) Mechanism fit to our measured failure: forgetting
  offsetting acquisition is exactly the exp090 late-stage shape (s832 +1.1 → s910 −5.2
  with training-side signal silent), so the acquisition/forgetting reset is the
  registered response class for a collapsed round — re-init from the base, distil the
  predecessor, resume GRPO. (c) OPD-3T composition: ReAscent is the single-teacher
  recursive chain; OPD-3T's parallel parents are the multi-teacher form, and the
  round structure composes with merge-init [2612.28478]. Caveats: math/code/QA only —
  no agentic, multi-turn, partial-credit, or LoRA evidence; model family/scale unstated
  in the abstract; two authors, no venue listed; single paper, unreplicated.

### COGENT: Co-Evolving a Privileged Information Generator with Student Feedback for On-Policy Self-Distillation (arXiv:2612.30374, 2026) (midday)

- **Takeaway:** Privileged information (PI) "can improve a student model during training
  even though it is unavailable at inference time," with OPSD as the standard transfer
  mechanism — but prior methods "fix the PI source in advance and cannot adapt as the
  student improves," and "the most effective PI type depends on the reasoning domain and
  shifts as student capability grows, creating both domain mismatch and capability
  mismatch." COGENT "co-evolves a dedicated PI generator alongside the student it teaches,"
  cold-starting it "via supervised fine-tuning on diverse PI types" and refining it
  "through reinforcement learning from verifiable student outcomes," with
  "outcome-calibrated selection, a multiplicative leakage-robustness ladder, and
  reliability-gated outcome-conditioned credit" converting "noisy student rollouts into a
  reliable reward that favors transferable hints while filtering answer leakage." Across
  nine mathematical, code, and financial reasoning benchmarks it "achieves the highest
  solve rate on every dataset"; under matched student updates and rollouts it "raises the
  equal-weighted average solve rate from 56.37% to 63.82%," "+5.78 points (95% CI
  [+4.50, +7.00])" over the strongest baseline, "with zero inference-time overhead" and
  the largest gains on difficult tasks ("lifting code_contests from 21.82% to 35.00%").
- **Applies to us?** Yes for design intel, no for the mechanism as published — the OPSD
  core (the refined generator "drives OPSD on student rollouts") is the
  privileged-context token-level loss the constraint bans; four halves transfer.
  (a) The capability-mismatch law: effective PI type shifts as the student grows, so
  the granted hint arm's fixed rule-shaped hint taxonomy has a shelf life — hint
  content should be re-banded against measured student capability, not authored once.
  (b) The leakage-robustness ladder is a published filter instrument for the
  fact-not-answer gate (#E081's content rule), beside HINT's reflector ban [2606.11559].
  (c) Outcome-calibrated hint selection is the counterfactual-lift gate [2612.21469]
  with an outcome-calibration wrapper. (d) The generator's RL-from-verifiable-outcomes
  refinement is our own author/validate loop shape (the generator is task-side
  machinery, so its SFT cold start is legal for us — stronger models may author).
  Financial reasoning benchmarks are in the suite. Caveats: single-turn reasoning
  benchmarks; student and generator scales/families unstated in the abstract; no
  agentic/partial-credit/LoRA evidence; no venue listed.

### LongWoF-Bench: Evaluating EvoMap Genes for Verifiable Long-Workflow Tasks (arXiv:2608.23200, 2026) (midday)

- **Takeaway:** "Successful execution experience is typically lost after a single run,
  forcing subsequent models to rediscover strategies and failure modes from scratch."
  EvoMap externalizes it: "verifier-confirmed execution trajectories are consolidated
  into structured Gene," evaluated on LongWoF-Bench ("778 machine-verifiable tasks across
  code generation, agent-environment synthesis, mathematical reasoning, and rule
  following"). "On the 252 tasks with verifier-confirmed Opus trajectories, evolved
  EvoMap Gene outperform Skill across all seven evaluated models by 8.7-15.5 percentage
  points, with the gains extending to consumer models from different model families. In
  contrast, reference-distilled Gene do not exhibit the same advantage, indicating that
  compact representation alone is insufficient and that Gene utility is closely associated
  with verified experience provenance." For the source model, "Gene reuse also completes
  39 more tasks than Skill while reducing solve-time token consumption by 9.9%."
- **Applies to us?** Partially — the distillation-side finding is the transferable
  half: compact representations distilled from reference material do not carry
  utility, while verified-experience provenance does — the memory-side twin of the
  form-vs-function account [2611.26756], and a published price on the difference
  between distilled content and verified own experience (the #E089 ReplayBank stores
  exactly the latter). As a consolidation channel it is inference-time context (a
  harness change our verbatim eval contract forbids), so the local analog is
  training-side reuse — consolidating verified own-rollout experience into curriculum,
  hint, and task-authoring artifacts rather than eval-time Gene. The cross-family
  transfer result does not transfer to us: the Gene source is a frontier model, banned
  as a teacher under the constraint (own-parent trajectories only). Caveats: technical
  report, no venue; the Skill baseline is prompt-level skill libraries; no RL or LoRA
  content; the reuse channel is eval-side, not weights-side.

### Tool Marks: Tracing Distilled Models Through Their Tool Calls (arXiv:2612.43650, 2026) (midday)

- **Takeaway:** Allegations of illicit distillation "rely on proprietary API traffic while
  closed models hide their chains of thought," but "independent stylistic attribution is
  possible given released weights and public agentic tool calls, which stay visible and
  leave many equivalent ways to write a command." The method fine-tunes students on
  Anthropic/OpenAI teacher tool calls, "upweight[ing] characters each student predicts
  better than other students," and calls "a suspect Claude-like or GPT-like if it
  predicts that company's weighted characters better than unrelated models do" —
  identifying "the company of all 158 unseen students across four base models, flagging
  only one of 36 unrelated-model tests." Applied to open-weight models released after
  Claude Opus 4.7, "it calls 60% of those from China-based labs Claude-like (18/30),
  against 13% from other labs (2/15)."
- **Applies to us?** No training content — an audit instrument, registered for two
  uses. (a) Constraint governance: distillation provenance is externally auditable
  from tool-call style alone, so the own-parent-only rule is verifiable in principle,
  not just declared — the audit class any future OPD student's provenance claim can
  appeal to. (b) A mode-capture diagnostic for OPD-3T: the character-weighted
  attribution is a per-position teacher-influence readout (which teacher's style
  dominates which positions) — the same shape as the sign-agreement pre-read
  [2612.44503], computed from style instead of advantage. Caveats: 45-page audit
  report; no method or training content; attribution is company-level, not
  mode-level; off-lens for any design decision.

### From Gradients to Capabilities: Understanding Multi-Teacher On-Policy Distillation (arXiv:2610.02179, 2026) (midday)

- **Takeaway:** MOPD "aims to combine the strengths of RL-trained teachers in a single
  student, but how teacher signals affect parameter changes remains underexplored." The
  study trains "Qwen3-1.7B with four domain teachers trained with RL from the same
  initialization as the student, comparing gradients, optimizer updates, and task
  learning curves, with additional SmolLM3-3B diagnostics." Findings: "loss averaging
  implicitly weights responses: token averaging favors longer responses, and equalizing
  domain contributions retains this weighting within domains"; "Adam's first moment
  reduces differences in parameter updates: the cosine similarity is 0.83 between
  teachers and 0.96 between averaging rules, despite differences in raw gradients";
  "BF16 rounding hides small changes: about 97% of FP32 master weights differ from
  initialization, but only 7-11% of BF16 weights do"; and "the top-64 intersection KL
  gradient closely matches Qwen's full-vocabulary gradient, but the effect on task
  performance depends on averaging: mathematics accuracy is 2.6 points higher than with
  sampled-token policy-gradient (PG) under response averaging and 2.1 points lower
  under global token averaging."
- **Applies to us?** Yes — the OPD-3T mechanics study at our exact teacher
  configuration (same-init RL teachers; our parents are same-base LoRA siblings).
  Four imports. (a) The averaging rule flips the KL-vs-PG sign (+2.6 response-averaged
  vs −2.1 token-averaged on math) — a design decision OPD-3T must pre-register, not
  default. (b) Adam's first-moment smoothing collapses teacher differences (0.96
  cosine between averaging rules) — an optimizer-side mode-erosion mechanism for
  multi-teacher settings beside the pooled-KL interference theory [2612.40580]: even
  correct routing/gating can blur in the optimizer. (c) BF16 rounding hides 86-90% of
  changed weights — our trace-side diagnostics inherit the precision caveat (pairs
  with the storage-precision forgetting flag [2612.39602] and the bf16 serving
  pre-flight). (d) Top-64 intersection KL matches full-vocabulary KL — a compute cut
  for parent scoring passes. Caveats: 1.7B/3B scales, single-turn domains; no
  agentic/partial-credit/LoRA evidence; no venue listed; v2 (2026-12-27) read.

### Waypoint-OPD: Transferring RL-Induced Policy Shifts via Gated On-Policy Distillation (arXiv:2610.21601, 2026) (midday)

- **Takeaway:** "Policy-shift distillation reuses the difference between a teacher's log
  probabilities before and after reinforcement learning (RL) as supervision on
  student-generated trajectories. However, this endpoint policy shift cannot reveal
  whether local action preferences evolved consistently during teacher training. The
  same endpoint shift can result from early and late shifts that reinforce or partially
  cancel each other." Waypoint-OPD "uses an intermediate teacher checkpoint from the
  same RL run to compare early and late shifts in relative action preferences at
  student-visited prefixes," gating "the endpoint shift according to the directional
  agreement between the early and late shifts, suppressing it when they point in
  opposing directions" at the cost of "only one additional frozen-teacher scoring
  pass." With "RL-trained Qwen3-4B teachers" and Qwen3-8B/14B/30B-A3B students on math
  and code, "Waypoint-OPD achieves the highest domain-average score" in all six
  domain-student settings; "removing or shuffling gates reduces mathematical reasoning
  performance."
- **Applies to us?** Yes — the parent-stability gate for OPD-3T. Our parents carry
  stored step-wise checkpoints from their own runs (the s650 → s780 → s832 lineage), so
  the directional-agreement gate is computable on our own artifacts before any
  distillation run is funded: suppress parent signals at prefixes where the parent's
  own training was self-contradictory (early vs late shifts opposed) — a per-position
  complement to the student-side early-RL-reference masking [2612.44503] and a
  checkpoint-level erosion guard beside SPOD's success mask [2610.25034]. The teacher
  being an RL-trained Qwen3-4B (own-family, near-our-scale) is the closest published
  teacher configuration to our parents. Caveats: cross-scale transfer (4B teacher →
  8B-30B students; we would distil same-base 4B → 4B); single-turn math/code; no
  LoRA/partial-credit/multi-turn evidence; no venue listed.

### The Teacher Is a Direction, Not a Destination: Extrapolating RL-Induced Representation Residuals in On-Policy Distillation [RIDE] (arXiv:2609.36484, 2026) (midday)

- **Takeaway:** OPD's generalized variants "allow the student to surpass the teacher by
  extrapolating an implicit reward in output space," but "the language-model head
  attenuates this change anisotropically," and "the sampled-token log-probability ratios
  on which output-space extrapolation relies inject noise that the extrapolation
  amplifies, making training unstable." RIDE instead "extrapolates the RL-induced change
  directly in representation space: at every layer and token position, RIDE computes the
  residual between the teacher and its pre-RL checkpoint and regresses the student's
  hidden states toward targets displaced beyond the teacher along this residual" —
  equivalent to "maximizing a linear directional reward defined by the residual under a
  quadratic penalty centered at the teacher." "Across four base/RL-teacher pairs
  spanning different scales, architectures, and pre-training lineages, RIDE approaches
  or exceeds the RL-trained teacher on every pair and is the only method whose mean does
  so," while output-space extrapolation "degrades the student whenever the teacher is
  close to its base."
- **Applies to us?** Yes — the beyond-parent mechanism the OPD-3T P(≥+5) estimate
  needs: distil the parent's RL-induced DIRECTION (the residual against its own base),
  not its endpoint, with a teacher-centered quadratic trust region (the same
  trust-region discipline ARG registered for token-credit arms [2612.11646]). For us
  the residual is unusually well-posed: our parents are LoRA adapters on one shared
  base, so parent − base is a low-rank weight-space residual by construction — the
  representation space RIDE regresses in is the one the adapter writes to. The failure
  boundary is load-bearing for OPD-3T: output-space extrapolation degrades when
  teacher ≈ base, i.e. exactly the small-parent-delta regime a blended champion
  presents. Composes with the representation-level family [PR-OPD, PreSO: 2609.36642,
  2610.14001] — gains invisible at token level appear in hidden-state regression by
  construction. Caveats: math/code reasoning; hidden-state regression costs a full
  teacher forward pass per position; no agentic/partial-credit/LoRA evidence; no venue
  listed; v2 (2026-10-14) read.

### Zone of Proximal Policy Optimization: Teacher in Prompts, Not Gradients [ZPPO] (arXiv:2606.18216, 2026) (midday)

- **Takeaway:** "Questions on which every rollout fails yield zero advantage and are
  silently discarded, and injecting a stronger teacher's response into the policy
  gradient to recover them breaks the on-policy assumption and induces drift." ZPPO
  "keeps the teacher inside the prompt rather than the policy gradient": on hard
  questions (mean rollout accuracy below half) it constructs two reformulated prompts —
  a Binary Candidate-included Question (BCQ) that "pairs one correct teacher response
  with one incorrect student response as anonymized candidates the student uses as
  references," and a Negative Candidate-included Question (NCQ) that "aggregates the
  student's wrong rollouts into a single prompt to surface their shared failure modes"
  — while "a prompt replay buffer keeps each hard question eligible for re-sampling
  until it either graduates (the student's mean rollout accuracy on it reaches half or
  more) or is FIFO-evicted under finite capacity." Post-training "Qwen3.5 students at
  four scales (0.8B-9B)" with a 27B teacher, "ZPPO outperforms off/on-policy
  distillation and GRPO, with the largest gains at the smallest scale."
- **Applies to us?** Yes — the granted hint arm's legal form published end-to-end at
  our model family: teacher signal confined to the prompt (PI in the sampler, never
  the loss), zero-advantage questions recovered rather than discarded, and a
  graduation-gated withdrawal schedule (mean-rollout-accuracy-keyed — the
  withdrawal family's [2612.30147, 2604.02268, 2609.37898] first
  rollout-accuracy-keyed member; the graduation trigger is #E090's scheduled-retest
  mechanic in prompt space). Two design cautions against direct adoption: BCQ's full
  teacher-response candidates are answer-content — the demonstration-copying failure
  [2606.11559] and the fact-not-answer gate both flag it — while NCQ (aggregated
  own-wrong-rollouts surfacing shared failure modes) is the fully self-side,
  constraint-clean half that maps onto our all-fail families. Caveats: VLM
  post-training on single-turn question answering (not multi-turn agents); largest
  gains at 0.8B; v6 (2026-11-16) read; no LoRA/partial-credit evidence.

### SelfSCRIBE: Self-Distillation Policy Optimization from Verified Teacher Rollouts (arXiv:2612.34439, 2026) (midday)

- **Takeaway:** SDPO's dense signal has a discovered limitation: "the privileged
  context induces an unwanted answer style in the teacher, the student copies that
  style and carries it to unrelated tasks, and this bad-style drift contributes to the
  forgetting under SDPO. Moreover, we find that letting the teacher write the response
  gives better guidance and makes the teacher's samples verifiable, a check that SDPO
  cannot make since its teacher never writes." SelfSCRIBE makes the teacher write,
  verifies each teacher sample, and distils the student along the teacher's tokens,
  with "a hardness-adaptive rollout allocation that favours the unsolved questions"
  curbing the drift: "better learning with less forgetting." "On LiveCodeBench v6,
  SelfSCRIBE reaches 55.0 against 51.5 for SDPO with Qwen3-8B and 41.5 against 35.4
  with Qwen3-1.7B, while SDPO loses 10 IFEval points at 8B and SelfSCRIBE loses almost
  none."
- **Applies to us?** Yes — the SDPO family's third published correction and its
  style-drift mechanism. (a) A new forgetting channel for every feedback-conditioned
  arm: privileged context induces an answer STYLE the student copies across tasks —
  a drift channel none of the family's prior corrections named (CoSD's
  message-independent score-shift confound [2612.35151]; SAFER's agreement-mass
  saturation [2612.23791]) — and our per-assertion feedback conditioning inherits it;
  a cross-family style-drift readout (does the conditioned style leak into unrelated
  families?) is now pre-registrable. (b) Verify-then-distil: teacher samples are
  verified before becoming targets — the supervision-side quality gate our
  executable verifier offers for free, and the sharpest design point for the pending
  replay-as-supervision ruling (own verified rollouts as targets, not conditioned
  token predictions). (c) The hardness-adaptive allocation favoring unsolved
  questions is never-pass routing in miniature. Caveats: distilling along
  self-generated tokens is SFT-form (the self-trace-replay ruling's territory); code
  reasoning only; no LoRA/agentic/partial-credit evidence; no venue listed.

### Learn from Your Better Self: On-Policy Recovery for Sparse Language Models [SparseOPD] (arXiv:2612.45180, 2026) (midday)

- **Takeaway:** "Sparse attention reduces inference cost but can induce sparse reasoning
  drift, where early token deviations compound through autoregressive feedback,
  degrading reasoning and prolonging generation." SparseOPD "uses the original
  checkpoint's dense execution as a privileged teacher to supervise next-token
  distributions on trajectories generated by the evolving sparse student." Across
  Qwen3-4B, Qwen3-14B, and Ministral-3-14B it improves mathematical reasoning and code
  generation over cross-entropy recovery and fixed-trajectory distillation; "on AIME
  2026, it nearly restores dense accuracy on Qwen3-4B and exceeds it on Qwen3-14B,"
  while retaining "a 1.73x request-level speedup over dense inference on Qwen3-4B
  HMMT." Analyses "localize on-policy gains to later sparse states and reveal that
  recovery signals concentrate at low-probability token positions. This motivates
  LowP-40, which supervises only the lowest-probability 40% of tokens" — "comparable
  to full-token supervision while accelerating end-to-end training by 1.19x."
- **Applies to us?** Partially — two transferable findings, one boundary. (a) The
  allocation axis gains its low-probability pole: recovery signals concentrate at
  low-probability token positions, and lowest-40% supervision suffices — the mirror
  pole of the top-gradient-norm concentration [2612.40441], so allocation depends on
  the signal's source (recovery-from-drift lives where the policy is least committed;
  teacher-advantage lives at high-magnitude positions) — a pre-registration fork any
  dense-signal arm must declare. (b) On-policy gains localize to LATER states — the
  late-episode drift territory of our hybrid base [OPAL 2609.31947,
  lora-peft-for-rl.md], i.e. the carrier-task mechanism's neighborhood (deciding
  rule written early, lost late): on-policy supervision is what teaches recovery
  there. Boundary: serving-efficiency recovery for sparse-attention execution, not
  agent RL; the teacher is the model's own original dense checkpoint (an own-model
  signal — constraint-legal, and free for us as base-vs-adapter). Accepted to ICLR
  2027 per the comments field. Caveats: no multi-turn/partial-credit/LoRA evidence.

### Measuring the Marginal Value of Verifier-Based RL Beyond Supervised Fine-Tuning (arXiv:2611.07639, 2026) (evening)

- **Takeaway (distillation half; the protocol half is registered in
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md) and not
  duplicated here):** On gpu-train-debug — 1,877 deterministic diagnosis tasks
  graded by "a programmatic verifier with partial credit, and calibrated so that a
  mid-tier model scores in a 0.60 to 0.75 band" — the pre-registered marginal-value
  read is that "SFT accounted for most of the available improvement, while
  verifier-based RL produced only modest additional gains under distribution
  shift": the pilot's "1,200 gold demonstrations nearly solved the benchmark (SFT
  0.785 on the hard split), while 15 steps of GRPO from the base model did not move
  it (0.314 vs 0.311 base)"; at the pre-registered 60-step scale, "no detectable
  improvement in-distribution (+0.22 points, 95% CI [-0.06, +0.51])" beside "+0.33
  points on a held-out OOD split, CI [+0.02, +0.68]". Mechanism: "The residual
  errors SFT leaves are mostly systematic, identical across samples, which likely
  reduces the within-group learning signal available to GRPO."
- **Applies to us?** Yes — the SFT-vs-RL hinge's first same-study datapoint under a
  partial-credit programmatic verifier (our reward class), and the regime-routing
  rule it supports is demonstration-coverage: where a demonstration set nearly
  solves the domain, the SFT stage captures most of the improvement and the RL
  stage's in-distribution marginal value is null. Three imports. (a) For the
  constraint: our never-pass pool sits in the opposite regime — no legal
  demonstration set comes close to solving the carrier tasks (our own RL moved
  12.7 → 49.06 where their base GRPO did not move at all), so their null does not
  price our arm; any future constraint-relaxation argument must first show the pool
  is demonstration-coverable, which is exactly what the amplification debate says
  it is not [2504.13837]. (b) The systematic-residuals mechanism is a pre-registered
  risk for OPD-3T's distillation-to-RL handoff: any init (distillation phase, blend,
  or strong warm start) that leaves errors "identical across samples" manufactures
  the zero-within-group-variance regime for the subsequent GRPO — measure
  within-group outcome variance at the handoff, not only mean pass. (c) Their
  cold-start arm confirming the pilot at the full horizon composes with the
  protocol-half template (benchmarks note). Caveats: single-turn diagnosis tasks,
  not multi-turn tool agents; unnamed mid-tier base; GRPO at one deliberately small
  pre-registered scale, so the null is about that regime; gold demonstrations are
  teacher tokens (constraint-banned as recipe); two-author v1.

### Agent Learning via Early Experience (arXiv:2510.08558, 2025; v3 2026; ICML 2026) (evening)

- **Takeaway:** Names the middle-ground paradigm between expert-SFT and RL:
  "early experience: interaction data generated by the agent's own actions, where
  the resulting future states serve as supervision without reward signals." Two
  strategies: "implicit world modeling, which uses collected states to ground the
  policy in environment dynamics," and self-reflection, where the agent "learns from
  its suboptimal actions to improve reasoning and decision-making." Across "eight
  diverse environments and multiple model families" both "consistently improve
  effectiveness and out-of-domain generalization," and "in environments with
  verifiable rewards, our results provide promising signals that early experience
  offers a strong foundation for subsequent reinforcement learning, making it a
  practical bridge between imitation learning and fully experience-driven agents."
- **Applies to us?** Yes — the own-experience supervision paradigm registered as a
  class: no teacher tokens, no demonstrations, supervision derived from the agent's
  own action→state pairs. Three reads. (a) It is SELF's environmental-feedback
  modeling [2610.11384] without the hindsight conditioning — next-state grounding
  as the objective; the constraint ruling it needs is the self-trace-replay class
  (supervised objectives on own interaction data), not a new ruling axis. (b) The
  "strong foundation for subsequent reinforcement learning" finding is the erasure
  bracket's first *experience-derived* warm-start claim: a warm start made of the
  policy's own visited states (PEAR's alignment axis [2602.01058] made constructive)
  is predicted to persist where exp048's off-policy content warm start was erased —
  pre-registerable as the state-locality discriminator if a distillation phase ever
  enters the pipeline. (c) The OOD-generalization gains are the axis our
  synthetic→real transfer cares about. Caveats: "promising signals" is hedged;
  model families/scales and the eight environments are unnamed in the abstract;
  no partial-credit multi-turn tool-agent setting; the training is SFT-form on own
  data, so the replay-as-supervision ruling governs adoption.

### Weak-to-Strong Generalization via Direct On-Policy Distillation [Direct-OPD] (arXiv:2607.05394, 2026; v3 2026-12-27) (evening)

- **Takeaway:** Weak-to-strong alternative to re-running RL on every new model:
  "run RL on a smaller model where rollouts are cheaper, then reuse what that RL run
  learned." "Directly distilling the post-RL weak teacher is not enough, because
  the teacher's final policy mixes useful RL gains with the limitations of the
  smaller model." Direct-OPD "compares the post-RL teacher with its own pre-RL
  reference and treats their log-ratio as a dense implicit reward for the student" —
  "the checkpoint pair tells us which actions RL made the weak model more or less
  likely to take, and Direct-OPD applies that signal on the stronger student's own
  on-policy states." It "boosts Qwen3-1.7B from 49.2% to 58.2% on AIME 2024 in just
  4 hours on 8 A100 GPUs," "outperforms step-matched direct RL and enables the
  sequential composition of multiple policy shifts," showing "RL outcomes can be
  reused across model scales as implicit reward signals, not merely as final models
  to imitate."
- **Applies to us?** **Direct — the OPD-3T loss form published in its most
  constraint-legal shape.** (a) The teacher signal is the parent's own RL-induced
  shift (post-RL vs pre-RL log-ratio), which by construction excludes the parent's
  base limitations; our pre-RL reference is the shared base every parent forked
  from, so parent-vs-base log-ratio as a dense advantage on student states is the
  same object as our LoRA deltas read in output space — RIDE's representation-space
  residual [2609.36484] in log-ratio form, and Waypoint-OPD's policy-shift
  distillation [2610.21601] without the waypoint gate (composable with it). (b)
  "Sequential composition of multiple policy shifts" is multi-teacher OPD-3T in the
  shift form: shifts compose rather than interfere, the empirical counterpoint the
  pooled-KL interference theory [2612.40580] lacked — though their composition is
  sequential (one shift, then the next), not parallel-on-one-state, so the
  overlapping-state cell stays open. (c) Their direction is weak→strong; ours is
  same-scale parent→student, the reachable-by-construction case [2612.11322].
  Caveats: math reasoning; a cost argument (beats step-matched RL), not a
  capability-boundary argument; no LoRA/partial-credit/agentic evidence; v3 read.

### RetireOPD: Self-Retiring On-Policy Distillation for Agentic Reinforcement Learning (arXiv:2609.20784, 2026) (evening)

- **Takeaway:** Two findings about agentic OPD: "privileged information alone does
  not always make a teacher reliable, and the benefit of teacher supervision is
  stage-dependent." RetireOPD "first optimizes a decoupled, skill-conditioned
  teacher with environment rewards and then trains a skill-free student jointly
  with RL and OPD," with "Adaptive Retirement: the student drops the teacher on its
  own once their discrepancy stops shrinking and it reaches a target fraction of the
  teacher's success rate, after which training proceeds with RL alone." Across
  "Qwen2.5 models from 1.5B to 7B," it "improves ALFWorld success rate over RL
  baseline by 14.1% to 18.8% and WebShop accuracy by 11.8% to 19.0%, and surpasses
  its own skill-conditioned teacher in every setting."
- **Applies to us?** Yes — OPD-3T's schedule law: the distillation weight should be
  self-retiring on the student's own convergence signals (student-teacher
  discrepancy stops shrinking; student reaches a target fraction of teacher
  success), not a fixed mix. Composes with HI-OPD's dynamic imitation weight
  [2612.37194], the withdrawal-schedule family [2612.30147, 2604.02268, 2609.37898],
  and the ~100-step peak-then-decline stability result [2612.42562] — retirement is
  the schedule-side answer to overshoot/erosion [2610.25034]: past the point where
  parent signal helps, keeping it trains the student against its own winning modes.
  "Stage-dependent benefit" also warns that a fixed-weight parent signal (our
  blend-weight analog) has a use-by date in *training* space even where the merged
  weights persist. For us the parents are already-frozen checkpoints, so the
  decoupled-teacher-training half does not map; the retirement half does, per
  family: retire a parent's signal on families where the student has caught up
  (MemDist's advantage-trajectory selection [2612.44208] is the trajectory-level
  form). Caveats: Qwen2.5 full-parameter at short horizons; binary success metrics;
  no LoRA/partial-credit evidence; no venue listed.

### OmniOPD: Logit-Free On-Policy Distillation via Speculative Verification (arXiv:2606.01476, 2026) (evening)

- **Takeaway:** Standard OPD "requires direct access to the teacher's token-level
  logits," and the token-level signal "is brittle, depending on a narrow overlap of
  plausible next tokens between teacher and student, and prone to amplifying
  degenerate patterns such as repetition loops." OmniOPD replaces it with "a
  logit-free, chunk-level supervision signal": "Monte Carlo rollouts that
  approximate the teacher's local preferences through a continuous semantic
  similarity metric over multi-token chunks," concentrated "via a peak-entropy
  scheduler that audits the student only at its high-uncertainty reasoning forks,"
  with "a Dirichlet-Multinomial Bayesian prior and a base-model KL anchor" that
  "bound the variance of discrete sampling and prevent policy collapse across
  unaudited tokens." It surpasses standard OPD "by up to +28.64% on math," and with
  black-box teachers "achieves an additional +9.54% relative on math over its
  open-weight teacher counterpart, advancing the student past the performance of
  self-exploratory RL."
- **Applies to us?** Partially — the black-box-teacher half is constraint-banned
  (external teachers), and our parents expose logits anyway; three mechanics
  transfer. (a) The brittleness diagnosis localizes where any per-token parent KL
  is noise: positions with narrow teacher-student next-token overlap — our
  same-base parents maximize overlap (the reachable case [2612.11322]), so the
  warning bites hardest for exactly the cross-family teachers the constraint
  already bans. (b) The peak-entropy scheduler *contradicts* FS-OPSD's fork/lock
  rule [2612.42611]: OmniOPD audits only at high-uncertainty forks; FS-OPSD
  withholds privileged supervision at forks and applies it at locks. Both are
  published; any selective-supervision arm must pre-register which side of the fork
  it lands on — the disagreement is now a named design split, not an oversight.
  (c) The base-model KL anchor across unaudited tokens is a config-level collapse
  guard for any sparse-supervision design (pairs with LiveOPD's α>1 anchor
  [2612.42984]). Caveats: math benchmarks; Monte Carlo rollout scoring is rollout
  machinery our loop lacks; no LoRA/partial-credit/agentic evidence; no venue
  listed; v2 read.

### Capable Teacher, Myopic Scorer: Reward-Free Teacher Repair for Agentic On-Policy Distillation [R2S] (arXiv:2610.28586, 2026) (evening)

- **Takeaway:** Names the "rollout-scorer gap" in agentic OPD: "the teacher rates
  each token without seeing where the episode ends, so its scores let through the
  safe, delaying moves that outcome-based RL would punish with zero reward, a
  penalty agentic OPD lacks." Evidence: "From the states where the student departs
  most from the teacher, the teacher's own takeovers still finish the task, yet the
  student trained on its token scores keeps running out of turns." R2S repairs the
  scorer before distillation: mine high-disagreement states from the untrained
  student, run teacher takeovers from them, keep the states where "enough takeovers
  pass a reward-free check such as consensus or an LLM judge," and fine-tune the
  teacher to give its "takeover-informed scores on every assistant token from the
  divergence turn onward, without the takeover in context." Across "three
  environments, two teachers and four students," R2S wins "all twelve
  teacher-student-environment cells, by 12.8 success points on average over the
  best of them in each cell."
- **Applies to us?** Yes — the sharpest published caution for OPD-3T's per-token-KL
  loss form: parent token preferences are myopic about episode outcome, so they
  reward safe delaying moves that our 25-turn outcome verifier punishes — the
  turn-cap/soft-cap interaction (#E077) seen from the supervision side, and a
  candidate mechanism for our f9 late-stage lengthening (delay-mode survival under
  dense signal). The design fork it forces: per-token parent KL (MOPD's PG form
  [2606.30406]) carries the rollout-scorer gap; verifier-shaped advantage (OPHD
  [2612.08251]) does not, because the verifier sees the outcome — pre-register
  which signal owns late-turn low-progress trajectories. The repair is teacher-side
  fine-tuning (our parents are frozen; not adoptable directly), but the readout is:
  measure whether parent-favored tokens on turn-cap trajectories are delay-moves
  the verifier fails. Caveats: two-author v1; environments/scales unnamed; the
  repair-stage check uses an LLM judge (rubric-scoring ruling territory); no
  LoRA/partial-credit evidence; no venue listed.

### A Privileged Teacher That Only Scores Cannot Search: Critique-Conditioned On-Policy Self-Distillation for Reasoning (arXiv:2610.13744, 2026; FLLMPT workshop, NeurIPS 2026) (evening)

- **Takeaway:** Tests whether OPSD's scoring signal "actually contains corrective
  credit": using gold error spans in student rollouts, "the two signals consumed by
  self-distillation objectives, the full-distribution KL and the token log-ratio,"
  are tested "for two properties: whether they localize errors and whether they push
  probability away from erroneous student tokens. They exhibit neither of these
  properties nor can they reliably distinguish correct from incorrect rollouts
  within the same problem." The failure is structural: "locating an error in a
  reasoning trace is itself a search problem, while a scoring teacher is never
  explicitly asked to perform that search. The same model, with the same privileged
  information, localizes errors substantially better when allowed to generate a
  critique." Critique-conditioned scoring "localizes errors, is corrective within
  error spans, and shifts probability toward tokens that initiate backtracking such
  as 'Wait', 'But', and 'Actually'"; the critique is also useful "in cold-start
  GRPO, where it provides an advantage signal on prompts for which verifiable
  rewards alone provide none."
- **Applies to us?** Yes, three ways. (a) A mechanism-grade challenge to the
  scoring-form entries in the OPD-3T menu: KL/log-ratio scoring does not localize
  errors even under privileged information — scoring is not searching — so
  per-token parent KL is predicted to carry non-corrective mass (this composes with
  ICSD's measured 60.1% objective-opposed mass [2608.14945] and R2S's
  rollout-scorer gap [2610.28586] into a three-paper diagnosis of the same
  failure). (b) Critique-conditioning is HINT's diagnosis law [2606.11559] applied
  to the scorer rather than the teacher context — the granted hint arm's OPSD
  shape, and squarely the pending rubric/privileged-context ruling class (the
  critique generator is the model itself). (c) The cold-start GRPO use — a
  critique-derived advantage on prompts "for which verifiable rewards alone provide
  none" — is a published zero-variance-group repair shape for our all-fail
  families, ruling-pending like every privileged-context member. Caveats:
  single-turn reasoning; workshop paper; no numbers in the abstract; no
  agentic/LoRA/partial-credit evidence.

### Trust Is Not Enough: Influence Calibration for On-Policy Self-Distillation in Agentic RL [ICSD] (arXiv:2608.14945, 2026; AAAI 2027) (evening)

- **Takeaway:** In agentic OPSD, "existing methods allocate this supervision mainly
  by teacher trust, but trust does not reveal whether emphasizing a token supports
  the current policy objective. We call this the trust-utility mismatch." ICSD
  "measures the first-order response of its importance-weighted RL surrogate
  contribution to a teacher-directed output perturbation," with "batch-adaptive
  calibration [that] converts this non-stationary signal into a bounded relative
  score, falls back to SDAR when its direction is ambiguous, and exactly preserves
  SDAR's composite auxiliary mass within each action turn" — "detached weights
  [that] affect only the distillation loss and require no additional model pass."
  Across ALFWorld, WebShop, and Search-QA under GRPO and GiGPO, two families,
  1.5B-7B, it beats trust-only SDAR on all matched aggregate metrics ("at 7B, it
  reaches 96.1% ALFWorld success and a 93.1 WebShop score"), and frozen-batch
  analyses show it "reduces teacher-supported mass assigned to objective-opposed
  tokens from 60.1% to 37.8% and raises cosine compatibility with the RL gradient
  by 0.192."
- **Applies to us?** Yes — the allocation axis's influence-based member: SAFER
  reallocates away from teacher-policy-agreement positions [2612.23791]; E2L
  screens candidate experience by gradient alignment [2611.32390]; ICSD weights
  each supervised token by its measured first-order influence on the RL surrogate —
  the same utility criterion made per-token, detached, and free of extra model
  passes. The 60.1% number is the pre-registered readout any OPD-3T run carries:
  what share of parent-supported mass is objective-opposed, computable on our own
  traces before the run is funded. Composes with SDAR [2605.15155] as its declared
  fallback. Caveats: short-horizon benchmarks; binary success metrics; the
  influence measure assumes an RL surrogate is running beside the distillation loss
  (our configuration); no LoRA/partial-credit evidence; AAAI 2027 per the comments
  field.

### Why On-Policy Distillation Sometimes Fails: Vanishing Learning Signals (arXiv:2610.11247, 2026) (evening)

- **Takeaway:** Failure-mechanism study: "OPD with larger-scale teachers exhibits
  early loss plateaus, with an average final loss reduction of 25.1% after 200
  updates, compared with 96.2% for self-RL teachers, obtained by further
  reinforcement learning (RL) training of the initial student." Training-log
  diagnostics "associate these plateaus with an early decline in a gradient-based
  learning-signal proxy while substantial loss remains." A "local recovery
  guarantee for teachers sufficiently close to the initial student in a shared
  parameterization under regularity conditions" offers "a conditional explanation
  for the success of self-RL teachers." Across runs: "small relative parameter
  changes (0.025-0.098%) and high similarity between the student's representations
  before and after OPD (linear CKA >0.98 across layers)" — "limited representation
  adaptation may contribute to learning-signal collapse, a hypothesis that remains
  to be tested."
- **Applies to us?** Yes — the teacher-choice law with a loss-dynamics account:
  larger-scale teachers plateau (the learning signal vanishes early), self-RL
  teachers — same-init, RL-trained, exactly our parents' class — keep reducing
  loss; the recovery guarantee formalizes MOPD's same-origin stability requirement
  [2606.30406] and the manifold-fit result [2612.11322] as a condition on
  teacher-student proximity in a shared parameterization. Two diagnostics transfer
  free: watch the gradient-based learning-signal proxy early (loss plateaus lag
  behind it), and read representation movement (CKA >0.98 with tiny parameter
  change couples to PR-OPD's invisible-advantage warning [2609.36642] from the
  failure side — signal that moves nothing representational vanishes). Caveats:
  50-page single-group paper; code/math domains; idealized continuous-time
  analysis with the representation hypothesis self-flagged untested; no
  agentic/LoRA/partial-credit evidence; no venue listed.

### Does Self-Distillation Improve Reasoning? (arXiv:2610.18613, 2026) (evening)

- **Takeaway:** Audits the two canonical methods: "We revisit two representative
  methods, Self-Distillation Policy Optimization (SDPO) and On-Policy
  Self-Distillation (OPSD), across code, science, tool use, and math reasoning
  tasks. We find that their reported gains do not consistently generalize to unseen
  problems and are largely explained by overfitting or transferring existing
  reasoning behavior, rather than effectively using privileged information.
  Moreover, self-distillation gradients show weak alignment with policy gradients
  that directly optimize expected reward, questioning whether they provide an
  effective direction for policy improvement." Across Qwen3 1.7B-14B and OLMo-3-7B:
  "effectively leveraging privileged information to improve reasoning remains an
  open challenge."
- **Applies to us?** Yes — the counterweight audit for the constraint-legal
  middle-path cluster, at our model family: where the reality check [2610.19789]
  audited ten agentic self-distillation methods against GRPO on agent benchmarks,
  this audits the two named primitives the cluster builds on (SDPO [2601.20802],
  OPSD [2601.18734]) with E2L's gradient-alignment criterion [2611.32390]
  and finds the alignment weak and the gains in-distribution-heavy. Three
  consequences. (a) Any feedback-conditioned/privileged-context arm must report
  held-out-problem gains beside in-distribution gains, and a gradient-alignment
  read beside the margin. (b) The weak-alignment finding is further evidence for
  the RL-backbone designs (GRSD/RLSD sign preservation [2607.28076, 2604.03128];
  OPHD's verifier-shaped mode [2612.08251]) over pure-OPSD objectives. (c) For
  OPD-3T the audited configuration differs — their teachers are privileged
  self-copies, not RL parents — so the audit does not indict the D1 design, but its
  instrument transfers wholesale. Caveats: single-group v1, 33 pages; tool use is
  in the task set but single-turn; no LoRA/partial-credit evidence.

### EDGE: Experience-Distillation for Guided Exploration in Agentic Reinforcement Learning (arXiv:2608.21946, 2026; EMNLP 2026 Main) (evening)

- **Takeaway:** "Reusable exploration patterns embedded in interaction trajectories
  are largely discarded after a single policy update," and inference-time
  experience retrieval "appl[ies] experiences without accounting for the policy's
  evolving capability and create[s] persistent dependencies on external retrieval."
  EDGE "treats retrieved experiences as temporary training-time scaffolds and
  progressively internalizes their benefits into the parametric policy": it
  "partitions each rollout group into experience-conditioned and experience-free
  trajectories to estimate and admit only positive marginal gains without extra
  sampling, then distills the induced behavior into the base policy via a
  reverse-KL objective on its own empirical support," with "a co-evolutionary
  experience bank [that] further synthesizes guidance from emerging failure modes
  and prunes obsolete entries as the policy evolves." Across embodied, web, and
  search-QA tasks it "improves over strong RL baselines by up to 12.5 points and
  remains effective without inference-time scaffolds or a proprietary reflector."
- **Applies to us?** Yes — the experience-bank family's RL-composed internalization
  member. (a) The in-group counterfactual gate — experience-conditioned vs
  experience-free trajectories inside one GRPO group, "without extra sampling" — is
  the cheapest published form of the counterfactual-lift gate [2612.21469,
  HintTrees], transplantable to any #E081-family hint/experience arm at zero extra
  rollouts (our deterministic world makes the contrast exact). (b)
  Internalize-then-strip is VIVID's/CoCo-Alpha's eval-stripping hygiene
  [2612.38171, 2612.23219] with the distillation step made explicit — a reverse-KL
  objective on the policy's own empirical support, i.e. the OPSD ruling class. (c)
  Bank pruning as the policy evolves instantiates COGENT's capability-mismatch law
  [2612.30374] and answers the ReplayBank's obsolescence question (#E089's parked
  reuse routes). "Without... a proprietary reflector" = self-side guidance
  authoring. Caveats: embodied/web/search-QA; scales unstated; binary rewards; no
  LoRA/partial-credit evidence.

### Negative Self-Distillation: Learning to Reason by Avoiding Flaws [NSD] (arXiv:2609.11699, 2026) (evening)

- **Takeaway:** Diagnosis: OPSD "can severely degrade the performance of LLMs on
  complex reasoning tasks: By forcing the student to imitate an artificially
  confident reasoning trace conditioned on privileged information, OPSD inadvertently
  suppresses expressions of uncertainty and penalizes the exploratory, self-corrective
  behaviors required to solve challenging problems." NSD inverts the objective: "the
  model itself generate[s] a question-specific negative condition (eg, acting as a
  'careless reasoner') and pushes the student's distribution away from this
  self-generated negative teacher," with "a dynamic gating mechanism that
  automatically identifies and isolates reasoning-critical tokens, ensuring gradient
  updates target only behavioral flaws while preserving the model's linguistic
  priors" (indiscriminate penalization of flawed-reasoning tokens "risks
  catastrophically degrading the model's foundational language capabilities").
  "NSD consistently outperforms OPSD and other label-free, self-bootstrapping
  reinforcement learning (RL) baselines."
- **Applies to us?** Partially — two imports. (a) The harm channel: OPSD suppresses
  uncertainty expression and self-corrective behavior — the third named OPSD harm
  beside thinking collapse [2612.17319] and search curtailment [2612.19153]; the
  effort-matching pre-registration stack for any dense-signal arm gains an
  uncertainty-expression readout (does conditioned confidence displace hedging on
  the hard band?). (b) The negative pole: a self-generated, negatively-steered
  teacher with token-gated divergence is constraint-clean (no gold answers, no
  external model) and maps onto our all-fail families — diverge from the trace's
  own failure mode, the diagnosis-shaped law inverted into an objective. Pairs with
  the contrastive worse-teachers paper [2612.15491] as the negative-teacher family;
  the token-gating against linguistic-prior damage is the reusable guard. Caveats:
  single-turn reasoning; no numbers in the abstract; no agentic/LoRA/partial-credit
  evidence; no venue listed.

### Let's Fail Step by Step: Better Contrastive Distillation with Reliable Worse Teachers (arXiv:2612.15491, 2026) (evening)

- **Takeaway:** Contrastive distillation "trains a student policy using a reward
  defined by the log-probability gap between two teacher policies"; prior
  approaches contrast "a task-specific, RL-trained teacher with a base policy."
  This paper instead contrasts "a strong teacher with a negatively steered version
  of itself, using a natural-language description encouraging undesirable
  behaviors" — removing "the need for task-specific RL training." Findings:
  "steering the negative teacher toward incorrect or non-rigorous reasoning
  substantially improves the reward's training effectiveness, whereas positive
  steering using privileged information or behavioral descriptions yields only
  marginal gains"; "negative steering consistently achieves higher success rates
  than positive steering." The design criterion: the Steering-Success Rate ("the
  probability that a completion from the steered policy is preferred over (for
  positive steering) or dispreferred to (for negative steering) one from the base
  policy") tracks training effectiveness, and is "related to the converged student's
  win rate over its KL-regularized reference policy under certain conditions."
- **Applies to us?** Partially — design intel for the contrastive loss form. (a)
  Our legal configuration inverts theirs: our strong pole IS a task-specific RL
  teacher (the parents), so their headline move (steer the negative pole instead of
  training the positive one) solves a problem we do not have. What transfers is the
  reliability criterion: contrastive-reward effectiveness follows the negative
  pole's steering success, i.e. the worse teacher's reliability is the design dial
  (pairs with NSD's gated negative teacher [2609.11699] and EpiC's contrast
  [2612.40749]). (b) The log-prob-gap-between-two-policies reward is an
  alternative to per-token KL that is erosion-free by construction — the student is
  pushed *away from* a steered failure mode rather than *toward* any teacher's
  mode, so no parent's winning modes are eroded (the SPOD failure [2610.25034]
  cannot arise); a parent-vs-steered-self contrast is constraint-clean (own models
  only) and a candidate OPD-3T loss form. Caveats: "Work in progress" per the
  comments field; math reasoning; KL-regularized-reference theory; no
  agentic/LoRA/partial-credit evidence.

### Learning From Its Own Critique: Dynamic Rich-Feedback Alignment in Multi-Turn Dialog (arXiv:2612.45732, 2026; BiAlign workshop, NeurIPS 2026) (overnight)

- **Takeaway:** Controlled-proxy study of whether richer feedback helps or
  destabilizes policy learning: "a persona-conditioned user simulator whose
  emotional state evolves over the conversation" supplies textual critiques
  inside RLVER-EN, "an English adaptation of a multi-turn emotional-support
  environment," where the study compares "scalar-reward learning (GRPO) with
  failure-routed self-distillation across four Qwen3 scales (8B-32B)." Result:
  "critique-based self-distillation harms the 8B policy (mean gap -2.4 points)
  but helps at 32B (+1.8), where it also speeds learning," and "an offline
  critique screen matches the ordering of best-checkpoint gains across all four
  tiers." Conclusion: "richer feedback alone is insufficient for dynamic
  alignment: its benefit depends on the learner's ability to use it as the
  interaction evolves."
- **Applies to us?** Partially — the feedback-conditioned middle-path family
  (SDPO [2601.20802], SELF [2610.11384], CoSD [2612.35151]) gains its first
  within-family scale sweep, and the sign flip lands against the small end: at
  8B — the smallest tier, still 2× our student — critique-conditioned
  self-distillation was net-harmful, with benefit emerging only at 32B, so any
  #E081/SDPO-family arm at 4B inherits a published harm risk beside the
  family's domain-specific 4B positives [2604.12002, 2606.11559, 2612.17933].
  Two transfers. (a) The mechanism reading — benefit "depends on the learner's
  ability to use it" — is a capability-gated benefit hypothesis: a
  feedback-conditioned arm at our scale pre-registers a critique-use readout
  (does the student exploit the critique, or does it destabilize training?)
  before the family's headline gains are assumed. (b) The offline critique
  screen joins EpiC's reflection-contrast law [2612.40749] and E2L's gradient
  alignment [2611.32390] as the family's third pre-training screen for
  privileged-context content — the cheapest of the three to run. Caveats:
  single-seed, self-flagged ("whether this pattern generalizes across training
  runs and transfers to real human-AI interactions remains open");
  emotional-support dialog against a user simulator, not a verifiable-reward
  tool agent; no LoRA, no partial credit; 8-page workshop paper.

### Agentic-OPD: Recovering Forgotten Agent Capabilities via On-Policy Distillation for Agentic Tasks (arXiv:2611.12799, 2026) (midday)

- **Takeaway (profiled from full arXiv HTML this pass; abstract page v2):**
  "Standard practice keeps only the best-validation checkpoint and discards the
  rest. We show that this is lossy: in GRPO training of LLM agents, the
  best-validation checkpoint fails on problems that earlier checkpoints from the
  same run had already solved, and the union of problems solved across
  checkpoints far exceeds any single one" — on DeepSearch (HotpotQA,
  Qwen2.5-3B, 500 steps, checkpoint every 5 steps), "at step 500, the final
  checkpoint solves 2,808 tasks, while 4,553 tasks are solved by at least three
  checkpoints, a difference of 62%," with the gap present in every domain and
  not closing with training. The discarded checkpoints "form a teacher pool
  obtained at no additional training cost, which on-policy distillation (OPD)
  can mine": Agentic-OPD treats the best-validation checkpoint as the student
  and all saved checkpoints as frozen teacher candidates, with the HCN policy
  (Highest Coverage Next) dynamically activating the teacher with the highest
  weighted coverage of the student's unsolved problems (priority weights decay
  to zero once the student solves a problem, reset to base for the current
  teacher's unsolved coverage, incremented up to a cap otherwise; ties to the
  earlier checkpoint; consolidation stops when no candidate covers a gap) and
  the LAD module (Locality-Aware Distillation) filtering supervision at three
  levels — problems where the teacher's empirical success rate exceeds the
  student's (both-zero problems excluded), only the student's failed rollouts,
  and only student-generated positions under a top-k truncated renormalized KL,
  with DAPO-style oversampling filling the filtered batch. Across five agentic
  domains and 24 benchmarks it "improves over its initialization checkpoint by
  up to 7.4 points" (DeepSearch means over GRPO: +2.8/+7.4/+2.6 at
  Qwen2.5-3B/7B and Qwen3-4B; Qwen3-4B 47.8 → 50.4), with gains landing "after
  GRPO training has plateaued." Two load-bearing controls: OPSD
  (privileged-context self-distillation) "stays within one point of the base
  model on all three backbones... and well below GRPO, suggesting that
  privileged information for a teacher using the same model as the student is
  insufficient for effective distillation in these agentic tasks"; and the
  abstract's 4B-surpasses-frontier row is protocol-fit — the full text states
  the exact-match reference scores "reflect fit to the protocol rather than
  general capability. We include them as context and do not rank Agentic-OPD
  against them."
- **Applies to us?** **Direct — the OPD-3T checkpoint-pool primary, and the
  closest published teacher-set topology to our parents.** (a) The temporal
  capability gap is the T7 census's premise published: same-run checkpoints
  hold complementary task coverage (62% union gap at DeepSearch step 500), the
  pool costs nothing beyond checkpoint storage, and mining it is
  constraint-legal under the amended ban (own RL artifacts only). (b) HCN is
  the owner-routing rule made dynamic: the static per-family owner map is the
  init, and HCN's weighted-coverage refresh (weight → 0 on student-solved
  problems; η-increment on uncovered unsolved ones) is a re-routing schedule
  computable from the paired nine-block archive without new machinery. (c) LAD
  composes the erosion guards already stacked — the problem-level
  teacher-better filter is MemDist's advantage-trajectory selection
  [2612.44208] at problem granularity, the failed-rollout + student-position
  mask is SPOD's success mask [2610.25034] beside Merge-Guided MOPD's
  verified-response down-weighting [2612.28478], and the top-k renormalized KL
  is MOPD's loss form [2606.30406]. (d) The both-zero exclusion names the
  never-pass boundary: LAD touches a task only if some teacher solves it, so
  never-pass families stay untouched by pool mining — the pre-registered
  never-pass routing exclusion, now with a published form. (e) The OPSD-negative
  control is a third published datapoint against the privileged-context pole in
  agentic tasks (beside the SDPO/OPSD audit [2610.18613] and the reality check
  [2610.19789]), pushing the D1 loss form toward parent-signal shapes
  (Direct-OPD's shift log-ratio [2607.05394]; MOPD's PG form) over
  privileged-context self-teachers. Caveats: full-parameter (one node, 8×A800;
  LoRA unstated); binary/exact-match rewards; 4-50-turn horizons; the pool is
  single-run (our T7 set spans arms of one lineage — routing across runs stays
  first-of-kind); single paper, industry lab, no venue listed.

### Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation [FrontierSD] (arXiv:2611.40408, 2026) (midday)

- **Takeaway:** Long-horizon agents "often do well in the early steps but get
  stuck later"; outcome-based GRPO "offers little feedback about where these
  bottlenecks lie or how to overcome them," while OPD's dense feedback "does not
  specify where teaching should begin or when a rule should stop supervising."
  FrontierSD introduces "the error frontier: the position separating a mastered
  prefix, which the agent executes reliably, from an unmastered suffix, where
  progress becomes less reliable and success less likely," and turns "hindsight
  at this position into supervision for overcoming the bottleneck": "entropy
  recall and action-support comparison select the teaching position, where the
  agent extracts a hindsight rule and distills rule-guided predictions in the
  original decision context. Rule influence controls teaching strength and
  scope, alongside full-trajectory GRPO." After "initialization with externally
  labeled examples, the same agent generates fresh trajectories and rules for
  successive updates, forming a recursive self-improvement loop," evaluated
  "without guidance at test time" at Qwen3-1.7B and Qwen3-4B across four
  environments: 4B gains over the strongest reported baselines of "4.3 and 10.8
  percentage points on WebShop and ALFWorld seen" (ALFWorld unseen reaches
  91.8%), and "during training, teaching generally moves to later positions and
  guidance is triggered less often, consistent with an expanding mastered
  prefix."
- **Applies to us?** Yes — the localization law's dynamic form at our student's
  family (Qwen3-1.7B/4B), with four imports. (a) The error frontier is PIVOT's
  pivot step [2609.35303] made a moving schedule: the teaching position
  advances as the mastered prefix expands, selected by entropy recall +
  action-support comparison (selector mechanics beyond their names live in the
  full text, unread this pass) — the withdrawal family [2612.30147, 2604.02268,
  2609.37898] localized to a teaching position rather than a dose. (b) Rule
  influence controlling teaching strength and scope alongside full-trajectory
  GRPO is the RL-backbone allocation axis (ICSD's influence calibration
  [2608.14945]; SAFER's budget [2612.23791]) at rule granularity, and "when a
  rule should stop supervising" is RetireOPD's self-retirement [2609.20784]
  per-rule. (c) The mastered-prefix/unmastered-suffix decomposition is a cheap
  per-turn readout for the carrier neighborhood (deciding rule written early,
  lost late — the GDN content-interference cluster [2612.28848, 2612.25687,
  lora-peft-for-rl.md]): it splits a failed 25-turn rollout into
  still-executable prefix vs derailment point without new rollouts. (d)
  Constraint flags: the externally-labeled initialization is the banned pole,
  and the hindsight-rule conditioned distillation in the original decision
  context is OPSD's privileged-context form — the pending ruling class
  [2601.18734]; the recursive loop (own trajectories, own rules) is self-side,
  and the selectors + influence control transfer either way. Caveats:
  WebShop/ALFWorld/MiniHack short horizons with binary success; no LoRA,
  partial-credit, or 25-turn evidence; single paper, no venue listed; v2 read.

### Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation (arXiv:2612.46308, 2026) (evening)

- **Takeaway (profiled from full arXiv HTML this pass):** "Privileged
  distillation within pure RL" for robot-use VLM agents: "a student and a
  frozen teacher from the same VLM family start from the same state. The
  teacher holds a privilege, either higher reasoning effort or simulator ground
  truth, and influences the student only through rewards and advantages" —
  "the student never imitates the text of the teacher, and every gradient comes
  from its own rollouts" (no SFT, no token matching; teacher rollouts are
  masked out of the loss and serve "only as online references for scoring the
  student"). Two mechanisms compose the signal. A Trajectory reward pays dense
  shaping only when the teacher succeeds and the student fails ("the task is
  solvable from this state"), aligning the student's object motion against the
  best-aligned successful teacher rollout — "which concentrates dense shaping
  on recoverable failures." A beyond-teacher Boost fires when the student
  succeeds and every teacher rollout fails: the advantage is replaced by
  (1+β)·max(Â, a_floor) (β=0.35, a_floor=0.25), countering "group-normalization
  compression" (Â = √((G−m)/m) "drops below 1 once m > G/2") so "the teacher
  does not become a ceiling." Robota-PD-Fast (privilege = xhigh effort,
  student trained at low effort) raises low-effort success "from 13.3% to
  46.3% on LIBERO and from 17.7% to 29.3% on zero-shot RoboDojo, with
  2.5-2.7x fewer thinking tokens per turn," via a CoT reward combining a
  dead-zone length penalty with a valid-success-gated shortness bonus under
  λ_pen+λ_traj<1, so "every successful rollout then outranks every failed
  one... the student cannot trade task success for brevity." Robota-PD-Lite
  (privilege = simulator ground truth, which "enters its training only through
  the rewards") reaches 72.7% LIBERO in 4k+ GPU-hours vs 73.6% in 13k+ for the
  RL-trained PEAR; general capabilities preserved (text-reasoning average 89.0
  vs base 87.2).
- **Applies to us?** Yes — the granted hint arm's channel contract plus two
  OPD-3T menu pieces, published end-to-end. (a) The channel law: privileged
  information (an effort grade or simulator state) reaches training only
  through the reward/advantage channel, never as student-side targets — the
  granted hint arm's contract ("OPSD minus the token-level loss" [2601.18734])
  realized inside pure RL with a same-family frozen teacher, and by
  construction the escape from the three-paper scoring critique (KL/log-ratio
  signals neither localize nor correct [2610.13744]; 60.1% objective-opposed
  mass [2608.14945]; the rollout-scorer gap [2610.28586]) — OPHD's
  verifier-shaped family [2612.08251] with a new privilege axis (an effort
  grade, not look-ahead training). (b) The beyond-teacher Boost is the third
  published erosion guard, and the one that fits OPD-3T's student configuration
  exactly (a champion that already beats some parents on some families): SPOD
  masks conflicting teacher supervision on student successes [2610.25034],
  Merge-Guided MOPD down-weights penalties on verified student responses
  [2612.28478], and Robota-PD amplifies the student's own beyond-teacher
  successes against group-normalization compression — computable from our
  binary-pass signal with no teacher-side change. (c) The Trajectory reward is
  the all-fail-band dense signal our deterministic world prices cheaply: where
  a parent solves a task the student fails, the parent's successful trace
  becomes a shaping reference (object-motion alignment maps onto our
  state-diff/assertion-progression comparison — our reading), and its
  teacher-fails-too exclusion is Agentic-OPD's both-zero rule [2611.12799] from
  the advantage side. (d) The CoT reward's success-outranks-brevity ordering is
  the design law #E077-family budget shaping lacked [2606.15079's sign-gating;
  CAPS 2612.43236], and 2.5-2.7× per-turn compression at raised success is the
  effort-matching duty's [2612.17319] first published positive agent-loop
  datapoint — compression through the advantage channel rather than
  conditioned targets. Caveats: robotics VLM domain (LIBERO/RoboDojo); all
  models Qwen3.8-27B full-parameter (FSDP; stated only in the full text; LoRA
  untested); binary task reward plus object-motion shaping, not assertion
  partial credit; no 25-turn tool-agent evidence; industry paper, no venue
  listed; async staleness corrected by "score centering over the sampler's
  top-32 log-probabilities... without truncated importance sampling" — a
  config-level datapoint beside LiveOPD's α rule [2612.42984].

### KMed-31B Technical Report (arXiv:2611.28719, 2026) (evening)

- **Takeaway (profiled from full arXiv HTML this pass):** Medical
  post-training from Gemma-4-31B-IT (with Qwen3.8-27B as a second base),
  organized around a task taxonomy: "improving one kind of task can lower
  performance on another. We attribute this to differences between tasks in
  expected output and available feedback" — so medical tasks divide into four
  categories by those two properties (open-ended QA, multiple-choice QA, and
  diagnosis prediction — reference-answer/answer-matching; clinical inquiry —
  rubric-judged), and the recipe "train[s] one specialist per category with a
  reward that its feedback supports" before integrating them by
  "Multi-teacher On-policy Delta Distillation (MOPD²)": "our MOPD2 adopts the
  delta signal of on-policy delta distillation (OPD²). On the student's own
  rollouts, the specialist associated with each task category supplies a
  token-level signal based on its log-probability difference from a fixed
  reference model (the pretrained... checkpoint), so that the signal reflects
  what each specialist acquired relative to that checkpoint." The clinical
  inquiry specialist runs SFT → fixed-rubric RL → D-ROPD, regenerating each
  query's rubric during training "from fixed reference responses produced by
  several models together with the specialist's current rollouts." Relative to
  its base, HealthBench Hard rises 22.95 → 41.87 (non-thinking) / 23.80 →
  51.48 (thinking) and Professional 37.92 → 50.20 / 41.97 → 59.18, with the
  multiple-choice benchmarks "maintained or slightly improved"; the same recipe
  raises both scores on Qwen3.8-27B. Honest disclosure: length-adjusted, Hard
  falls to 25.25 vs 41.21 for the strongest proprietary comparison ("improving
  concision while preserving the gains... remains a direction for future
  work").
- **Applies to us?** Direct for OPD-3T, three ways. (a) MOPD² is the loss-form
  composition the design menu converged on, now published and deployed:
  per-task-category routing [MOPD 2606.30406] × per-teacher delta signal
  against the shared pre-RL reference [OPD² 2607.15161; Direct-OPD 2607.05394]
  — each parent contributes only what its training acquired (base limitations
  excluded by construction), and teachers never disagree on a state because
  each state sees one category's specialist. Our parents fork one shared
  lineage, so per-parent log-difference-vs-fork-point is exactly the deployed
  signal, and the LoRA-delta-as-output-space-object reading [RIDE 2609.36484]
  applies verbatim. (b) The feedback-category taxonomy is the
  zero-sum/interference answer [2612.45062] restated as a routing rule at
  task-category granularity: "a reward its feedback supports" is the design
  discipline for per-family specialist rewards (our assertion families differ
  in feedback type — deterministic single-check vs enumeration vs carrier), and
  same-domain categorical specialists are the nearest published teacher-set
  topology to our task-family modes — tightening, not closing, the loop
  question's discrete-mode residual. (c) D-ROPD's rubric regeneration from
  multi-model reference responses plus current rollouts is the granted hint
  arm's rubric-refresh shape in deployment (rubric-scoring ruling class), and
  the length-adjusted disclosure is the honest-reporting discipline any
  unadjusted-gain readout here inherits (the Hard gains ride ~2× response
  length). Caveats: 31B/27B full-parameter medical domain; rubric-judged
  clinical inquiry and answer-matching RLVR, not assertion partial credit;
  single-turn RL stages (GRPO with dynamic sampling; MOPD² at 100 steps, KL
  5e-4, truncated IS ratio 2, rollout temperature 1.2); no LoRA, no
  multi-turn partial-credit, no 25-turn evidence; technical report, no venue.

### On-Policy Delta Distillation (OPD²) (arXiv:2607.15161, 2026) (evening)

- **Takeaway:** The delta-signal primary KMed's MOPD² adopts [2611.28719].
  Instead of "directly imitating the teacher's output distribution," OPD²
  introduces "a new distillation reward, termed the delta signal... defined as
  the difference between the teacher model and its base model prior to
  instruction tuning for reasoning capability. It therefore captures the
  changes induced by reasoning tuning and provides a more direct signal for
  transferring reasoning capabilities." Across mathematics, science, and
  code-reasoning benchmarks, "OPD² consistently outperforms conventional
  on-policy distillation, enabling reasoning LLMs to achieve strong performance
  with only a short post-training period."
- **Applies to us?** Direct — the OPD-3T loss form's second independent
  primary. Direct-OPD [2607.05394] and OPD² publish the same construction
  (post-RL vs pre-RL log-difference as a dense reward on student states) from
  opposite directions — weak-to-strong transfer vs same-capability
  post-training — and agree the delta beats direct imitation, the
  convergent-evidence form a design wants before a run is funded. Framing the
  delta as a *reward* rather than a target distribution keeps the RL semantics
  ruling [2604.00626] clean: a teacher-defined dense reward inside the RL
  objective, the exact form the amended ban legalizes for own RL parents. For
  our parents the reference is one shared fork-point, so per-parent deltas are
  the LoRA adapter read in output space; the open cell is composition — do
  multiple parents' deltas compose on one state? KMed answers only under
  routing, where each state sees one teacher [2611.28719]. Caveats: single-turn
  math/science/code; model scales and families unstated in the abstract; no
  multi-teacher mechanism of its own; no agentic, LoRA, or partial-credit
  evidence; no venue listed; full text unread this pass (the KMed deployment
  reads its mechanism).

### MDSKILL: Learning to Internalize Skill Memory through Multi-View Distillation for Efficient Dynamic Agent Self-Evolution (arXiv:2611.05313, 2026) (overnight)

- **Takeaway:** The routed lead, verified. Skill memories "encode past
  experiences as textual prompts to improve reinforcement learning (RL) for
  self-evolving agents," and OPSD provides "dense, fine-grained supervision to
  internalize knowledge from skill-guided trajectories" — but "self-generated
  memories often contain noisy supervision and functionally entangled,
  redundant, or conflicting knowledge, making direct distillation difficult.
  Under limited training budgets, these issues can hinder knowledge
  internalization and even degrade performance." MDSKILL organizes skill
  memories "into three complementary functional views (state grounding, action
  planning, and execution control)," selects high-quality skills "using dynamic
  metrics to construct view-specific and integrated reasoning branches," and
  OPSD then "transfers and consolidates complementary experiential knowledge
  across these branches into a shared policy." Evaluated "against RL,
  skill-augmented, and self-distillation baselines that do not rely on stronger
  external teacher models," it "improves upon SOTA performance by up to 7.1% and
  8.1% on ALFWorld and WebShop" "without additional computational overhead."
- **Applies to us?** Partially — the skill-extraction pole's [Skill-SD
  2604.10674, OPID 2606.26790, VIVID 2612.38171, CoCo-Alpha 2612.23219] newest
  member, and both halves the routing flagged are new. (a) The memory-noise
  diagnosis is published where the cluster only implied it: self-generated
  skill memory is noisy AND "functionally entangled, redundant, or conflicting,"
  and direct distillation "can hinder knowledge internalization and even
  degrade performance" under limited budgets — beside HINT's "roughly a third of
  self-generated hints are incorrect or vacuous" [2606.11559], a published
  caution for the ReplayBank's parked reuse routes (#E089) and any future
  memory/hint arm: raw memory banks are predicted to degrade when distilled
  directly at our compute scale. (b) The three-view functional decomposition
  (state grounding / action planning / execution control) is a new
  content-organization axis for guidance authoring — a candidate taxonomy for
  the granted hint arm's content screen (guidance sorted by function, not
  trajectory position), with the dynamic metric selection joining reflection
  contrast [2612.40749], gradient alignment [2611.32390], and the offline
  critique screen [2612.45732] as the family's fourth pre-arm content filter.
  Constraint status: OPSD's privileged-context ruling class (skill-conditioned
  teacher branches, token-level loss) — pending ruling, illegal as a recipe.
  Caveats: ALFWorld/WebShop short-horizon (third benchmark unnamed); backbones,
  scales, and LoRA unstated in the abstract; no partial credit; margins face
  the reality-check bar [2610.19789]; twelve authors, no venue listed.

### Pedagogical RL: Teaching Models to Teach Themselves with Privileged Information (arXiv:2612.47284, 2026) (overnight)

- **Takeaway:** On-policy post-training algorithms are "notoriously
  sample-inefficient on tasks beyond the LLM's capabilities," and privileged
  information ("e.g., labeled final answer or execution feedback") is used only
  to "evaluate rollouts but not for finding rollouts worth learning from in the
  first place." Pedagogical RL is "a simple recipe for training LLMs to convert
  access to privileged information into self-teachable rollouts, i.e. correct
  attempts whose every step is reachable by the model without privileged
  information." It "outperforms on-policy RL and on-policy self-distillation on
  reasoning and agentic tasks that are difficult for the LLMs being trained, in
  most cases improving 3B-14B models by over 10-40% in regression, coding, and
  competition math and by over 170-200% in molecule generation and agentic
  search."
- **Applies to us?** Yes — the generation-side q≈0 conversion machinery this
  note's hardest open design point kept asking for. (a) The self-teachable
  criterion is PEAR's state-alignment axis [2602.01058] and the manifold
  reachability result [2612.11322] made operational as a rollout *generation
  filter*: PI may steer generation only where the result stays fully reachable
  without it — the discriminator the erasure bracket [2605.22731] says
  separates warm-start content that persists from content RL discards, and a
  published acceptance gate for the granted hint arm (#E081): hint-guided
  rollouts enter training only if every step survives a hint-free check (our
  deterministic world runs that as a branch-from-turn probe). (b) It beats
  OPSD on hard tasks — the privileged-context pole's hard-band weakness
  [2610.18613; Agentic-OPD's OPSD control, 2611.12799] with a generation-side
  answer: spend PI on *finding* rollouts, not scoring tokens. Constraint
  status: PI enters the rollout-generation channel — the granted hint arm's
  sampler-only contract family [PSP 2609.29051, ZPPO 2606.18216], with the loss
  form the abstract leaves unstated governing the final ruling. Caveats:
  single-turn regression/coding/math/molecule plus agentic search; 3B-14B;
  LoRA, partial credit, and the loss form unstated in the abstract; six
  authors, no venue listed.

### Can Deliberative Thinking Replace Ground-Truth Verifiers? Compiling Verification Compute into Weights for Zero-Label Self-Evolution [C2W] (arXiv:2612.48423, 2026) (overnight)

- **Takeaway:** Routed here by the 2026-12-31 overnight RL pass and surfaced
  independently by this pass's sweep. RLVR "relies on gold answers or unit-test
  sandboxes"; when label-free methods "replace them with fast-mode majority
  voting or token confidence, they reinforce wrong pluralities and shrink Pass@N
  by 1.3 to 2.7 points on Qwen3-4B and Qwen3-8B." Yet "reliable verification is
  not missing from the policy: under deliberative thinking, the same weights
  verify and repair candidate derivations 9.6 to 11.1 points more accurately
  than majority voting across Qwen3-4B and Qwen3-8B (89.1%-89.3% overall), and
  even solve up to 22.6% of prompts where all fast rollouts fail." C2W combines
  "(1) a unanimity-gated blind deliberative self-audit that skips mastered
  unanimous prompts while stripping vote counts and shuffling distinct
  candidates on ambiguous prompts, and (2) same-weight Self-LUFFY consolidation
  that rescues low-support prompts under bounded policy shaping alongside
  KL-free DAPO." Across eight math/code/PhD-science benchmarks it "outperforms
  all label-free RLIF and self-distillation baselines on Qwen3-4B and
  Qwen3-8B, adding 3.3 to 5.8 points on competition math while expanding Pass@N
  by 5.8 to 7.3 points," and "even surpasses supervised Oracle GRPO-GT by 2.2
  points on both scales."
- **Applies to us?** Partially — the zero-label motivation is not our problem
  (the 712-assertion verifiers are executable; the routing pass said as much),
  so its value is three transfers. (a) The majority-vote/token-confidence
  erosion datapoint extends the amplification-vs-erosion trade [2612.33415,
  2507.14843] with the self-consistency pole: label-free pseudo-rewards shrink
  Pass@N at our exact family and scale — a published caution for any arm
  tempted to substitute self-consistency scoring for expensive verification
  (never our design, but the fallback's price is now quoted). (b) The
  deliberative recovery — the same weights solving up to 22.6% of all-fast-fail
  prompts under deliberation — is the information-bound conversion angle via
  own compute alone (MinCPSD [2612.17933] without the black-box teacher): the
  frozen-self two-context contrast [EpiC 2612.40749] applied to verification,
  and the cheapest pre-hint readout for the information-bound five: run the
  deliberation probe before spending hint-authoring. (c) Pass@N expansion
  alongside pass@1 gains is the dense-signal family's first published
  counter-datapoint to the erosion trade — under bounded policy shaping (the
  GRSD/RLSD sign-preservation family [2607.28076, 2604.03128]). Constraint
  status: same-weight self-distillation consolidation — the OPSD
  privileged-context ruling class (deliberation context as the privileged
  view). Caveats: single-turn math/code/GPQA; the Self-LUFFY baseline is
  unregistered and its mechanics unread; four authors, no venue listed.

### SM-OPD: Style-Matched On-Policy Distillation by Steering the Teacher (arXiv:2612.47903, 2026) (overnight)

- **Takeaway:** OPD teacher scores "judge how the student writes as well as
  what it derives, so a student whose teacher writes differently takes on the
  teacher's connectives and layout and can fall below its initial accuracy,
  also under existing OPD variants." SM-OPD "steers the teacher toward the
  student's writing style with a direction estimated from content-matched
  rewrites"; "the steered teacher can be used with any OPD loss in which the
  teacher scores the student's rollouts" (Cal-OPD by default). "On two
  thinking-model pairs, the direction raises the six-benchmark mean of Cal-OPD
  by 2.69 and 3.38 points, with a gain at every training seed," and "steering
  also brings the teacher's style preferences closer to the student's, and on
  these pairs the student's overall word use stays farther from the teacher's
  than under any baseline."
- **Applies to us?** Partially — teacher-based OPD (design intel, not recipe).
  (a) The style-contamination channel is SelfSCRIBE's style-drift forgetting
  mechanism [2612.34439] measured on the teacher-scoring side: per-token scores
  carry layout/connective mass that can drop a student below its initial
  accuracy. For OPD-3T this is a degradation channel distinct from the
  outcome-sign erosion guards already stacked [SPOD 2610.25034, Merge-Guided
  MOPD 2612.28478, Robota-PD's Boost 2612.46308]: our frozen parents hold
  heterogeneous emission styles across arms (the padded-ID and value-fidelity
  behaviors differ per stage), so per-token parent scoring imports style mass
  alongside competence mass. (b) The repair is adoptable on frozen parents —
  steering is inference-time (a direction estimated from content-matched
  rewrites), so a parent-scoring pass can be style-corrected without
  retraining, and the pre-registered readout for any per-token parent-KL arm
  is: measure whether parent-favored tokens carry style-only mass the
  student's verifier-passing rollouts disfavor. Caveats: math benchmarks on
  thinking-model pairs; scales, families, and LoRA unstated in the abstract;
  seven authors, no venue listed.

### Distill Where You Fail: Recovering Learning Signals of Negative RL-Groups from Adaptive Teacher Guidance (RSTG) (arXiv:2608.00782, 2026) (midday)

- **Takeaway:** Naively combining GRPO with OPD "leads to degraded
  performance, due to three underlying causes: not all samples benefit from
  distillation; fitting too quickly to the teacher undermines the
  exploratory capacity of RL; and OPD's advantages are asymmetric,
  suppressing most tokens." RSTG "applies distillation selectively and
  precisely where it matters most": "at the sample level, OPD is restricted
  to negative zero-variance prompts with each sample weighted by the
  teacher's confidence score," while "at the token level, distillation
  targets only tokens with high student entropy or large teacher-student
  divergence," augmented by SFT on teacher-generated correct trajectories
  "injecting positive gradient signals where RL yields none." RSTG
  outperforms naive GRPO+OPD by +4.02% on math and +3.05% on code.
- **Applies to us?** Partially — teacher-based OPD with an SFT leg (design
  intel, not a recipe: external teachers banned, the SFT leg doubly so;
  legal only in the own-RL-parent channel OPD-3T opens). Three transferable
  laws. (a) The three-cause decomposition is the first published diagnosis
  of why GRPO+OPD composition degrades — OPD-3T's GRPO backbone
  pre-registers against all three (selectivity, teacher-fit pacing,
  asymmetric advantage mass). (b) The sample-level routing rule — dense
  supervision restricted to *negative zero-variance* prompts — is the
  all-fail band de-zeroing form, composing with the T7 census's routing
  (Agentic-OPD's both-zero exclusion [2611.12799]): route OPD to all-fail
  groups a parent solves, with teacher-confidence weighting as the
  per-sample dose. (c) The token-level rule (high student entropy or large
  teacher-student divergence) is the allocation axis [SAFER 2612.23791,
  gradient-norm 2612.40441] with an entropy-keyed selector — SCOUT-OPD's
  student-uncertainty-prefix correction [2612.21617] with the selector made
  explicit — and by our reading it sidesteps SM-OPD's style-mass channel
  [2612.47903] (connectives/layout are low-entropy, low-divergence
  positions). Caveats: math/code, teacher identity/scales/LoRA unstated in
  the abstract, twelve authors, no venue listed.

### Distill Skills into Weights, Not Prompts: Abstract Skills as Privileged Signals for On-Policy Self-Distillation (SKALD) (arXiv:2608.09826, 2026) (midday)

- **Takeaway:** Uniform-reward groups "account for 63.0-68.0% of groups in
  our experiments." SKALD uses "two context views of the same Qwen3-Base
  model: a question-only student and a teacher conditioned on an abstract,
  explicit-answer-filtered skill card," training the student on its own
  prefixes "without privileged input at test time," stabilized by "an
  annealed exponentially tilted objective that downweights teacher-preferred
  tokens with very low student likelihood" (converging to teacher
  cross-entropy as the tilt vanishes) and gated so "distillation [activates]
  only when verified rollouts estimate a positive teacher advantage."
  Across five held-out math benchmarks SKALD improves avg@8 over GRPO by
  +2.46/+4.85/+12.01 at 0.6B/1.7B/4B; "at 1.7B, zero-variance-only
  distillation recovers 84.7% of the full gain," stays +4.06 above
  FLOP-matched GRPO, and "exceeds contextual skill exposure by +3.77."
- **Applies to us?** Partially — OPSD's privileged-context form verbatim (a
  conditioned-copy teacher; the token-level loss the granted hint arm's
  contract omits), so it sits in the pending privileged-context ruling class
  and stays constraint-illegal as a recipe. Three transferable findings.
  (a) The zero-variance-only abstraction is the de-zeroing thesis
  quantified: 84.7% of the full gain arrives from zero-variance groups
  alone at 1.7B — the sharpest published datapoint that dense supervision
  pays exactly where group-relative rewards die, the never-pass pool's
  mechanism question. (b) The content rule — skill cards are
  *explicit-answer-filtered* abstract skills — is the fact-not-answer gate
  [2606.11559] as an authoring-time filter, and the +3.77 over contextual
  skill exposure prices abstraction over exposure. (c) The tilt-annealing is
  a published loss-form stabilization for context-induced distribution
  mismatch — a sibling of SPOD's probability floor [2610.25034] and the
  KL-cap's gradient semantics [2612.42562]: downweighting teacher-preferred
  tokens where student likelihood is very low prevents exactly the
  low-support pushes the OPD pass@k theory [2612.33415] warns suppress
  hard-prompt successes. The avg@8 readout (positive at Qwen3-Base 4B)
  joins the hard-band pass@k duty's evidence base. Caveats: mathematics
  benchmarks only, Base (not post-trained) students, LoRA unstated, four
  authors, no venue listed.

### VERPO: Verified Evidence Regularized Policy Optimization (arXiv:2609.06100, 2026) (midday)

- **Takeaway:** GRPO applies a sequence-level advantage "uniformly across
  all tokens... without identifying which local decisions to preserve,
  reinforce, or revise," while "evidence-conditioned self-distillation
  provides denser token-level supervision, yet teacher imitation can
  transfer stylistic artifacts and miscalibrated confidence that
  destabilize training when misaligned with task success." VERPO "converts
  evidence-conditioned guidance into reward-aligned token-level credit
  assignment while retaining the outcome objective": it "decomposes teacher
  guidance into an evidence-free reference term and signed, evidence-induced
  corrections at each token," with "a stopped controller [combining]
  selective acceptance, token-wise localization, and cost-aware scaling by
  balancing alignment with the local GRPO update direction against Fisher
  movement cost," plus a Fisher Evidence Contrast that "attenuates nuisance
  shifts along an estimated evidence-presence direction." Across "five
  scientific reasoning and tool-use tasks, VERPO prevents optimization
  collapse and consistently achieves the highest multi-task average across
  model backbones, yielding marked improvements particularly on smaller
  models."
- **Applies to us?** Partially — evidence-conditioned self-distillation is
  the OPSD standing-ruling family (privileged context banned as published);
  the acceptance/locality wrapper is the transferable fragment, as the
  routing pass flagged. For the OPD-3T loss form it contributes the
  acceptance rule the scoring-half diagnosis demanded [2610.13744,
  2608.14945, 2610.28586]: a parent-KL arm that *accepts* teacher tokens
  selectively — only where the signed correction aligns with the local GRPO
  update direction and Fisher movement cost admits it — is a published
  middle form between verifier-shaped advantage [2612.08251] and raw
  per-token KL, and the alignment-plus-cost readout is computable on our
  own traces as the pre-registered influence check any per-token parent-KL
  arm needs. The style-artifact/miscalibrated-confidence diagnosis
  independently corroborates SM-OPD [2612.47903] and the advantage-signs
  decomposition [2612.44503], and "prevents optimization collapse" on
  tool-use tasks at small scales is the multi-turn stability property the
  MOPD benchmark warns is missing [2612.36522]. Caveats: the five
  "scientific reasoning and tool-use" tasks, scales, families, LoRA, and
  turn structure are unstated in the abstract; eleven authors, no venue
  listed; v4 fetched.

### KAT-Coder-V2 Technical Report (arXiv:2603.27703, 2026) (evening)

- **Takeaway (profiled from full arXiv HTML this pass):** The routed lead
  (via the 2026-12-31 12:30 frontier pass, which judged out its recipe half
  — base unnamed, no AutomationBench-family eval — and routed the
  MOPD-fusion half here). A Kuaishou agentic-coding deployment of the
  Specialize-then-Unify paradigm: five orthogonal domain experts (SWE,
  WebCoding, Terminal, WebSearch, General), each built by independent data
  construction, supervised fine-tuning, and environment-feedback RL, then
  "consolidated into a single model via on-policy distillation." The
  consolidation section is the MOPD-relevant half: the unified student
  "actively generates complete trajectories across mixed-domain prompts" and
  is "jointly optimize[d]... using both a standard RL loss and an
  expert-guided OPD loss" — sparse environment rewards for grounding plus
  dynamically "select[ing] the best-performing expert for each specific task
  to act as the Teacher," which "evaluates the Student's on-policy rollouts
  and provides dense, step-level supervision via its log-probabilities,"
  avoiding "computationally expensive full-logit distillation." Honest
  disclosure: condensation "inevitably incurs a slight performance
  degradation compared to the isolated experts, primarily due to capacity
  constraints and cross-domain interference," with the joint optimization
  "effectively mitigat[ing] catastrophic forgetting." Post-consolidation:
  79.6% SWE-bench Verified, τ²-Bench Telecom 93.9, Terminal-Bench Hard 46.8.
- **Applies to us?** Partially — a fourth industry deployment row for the
  MOPD cluster (after MiMo-V2-Flash [2606.30406], Cascade-3, KMed-31B
  [2611.28719]), and the first with multi-turn agentic evals held
  post-consolidation: τ²-Bench Telecom 93.9 and Terminal-Bench Hard 46.8
  (above Claude Opus 4.6 and GPT-5.4 on the former; above Claude, GLM-5, and
  MiniMax M2.7 on the latter) is an unaudited deployment-scale datapoint
  against the MOPD benchmark's "severe degradation on multi-turn agentic
  tasks" warning [2612.36522], corroborating OPHD's published
  counter-datapoint [2612.08251] — no ablation isolates the OPD
  contribution, so it is weak evidence of the same class as the MiMo
  deployment row. Mechanism parts are held in kind: dynamic
  best-expert-per-task selection is HCN's owner-routing [2611.12799]; the
  joint RL+OPD loss is the RL-backbone composition family [SDAR 2605.15155,
  GRSD 2607.28076, OPHD 2612.08251]; log-probability-only scoring is MOPD's
  top-k form [2606.30406]. Two fragments for the OPD-3T menu: the experts'
  final stage is RL (the retention-favourable teacher provenance
  [2610.25651]), and the degradation disclosure names the consolidation cost
  — capacity constraints plus cross-domain interference — the pre-registered
  readouts must measure, the dilution/zero-sum findings [2612.28478,
  2612.45062] restated by a producer. The teacher topology is domain
  specialists, so the discrete-mode same-domain residual stays open.
  Constraint status: the per-expert SFT stage is banned as a recipe; the
  consolidation channel is the amended-ban-legal own-RL-parent form in
  deployment. Caveats: base model unnamed (continued post-training from
  KAT-Coder-V1, arXiv:2510.18779; MoE implied — MCLA is MoE-specific);
  coding-agent domain; no partial credit; 22-page technical report, no venue
  listed; KwaiEnv (the sandbox fleet) and Tree Training [2511.00413] route
  onward per the frontier pass's line — synthetic-data/infra territory, not
  registered here.

### Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation Failure and Zero-Teacher RL Recovery (arXiv:2612.49677, 2026) (overnight)

- **Takeaway:** The routed lead (via the 2027-01-01 overnight RL pass:
  "OPD-from-larger-teacher truncation-failure audit with a zero-teacher RL
  recovery"). An audit of short-horizon (<12% epoch), finite-budget
  (1k-4k-token) thinking-mode OPD on Qwen3 (0.6B-8B): distilling a verbose
  4B thinking teacher into 0.6B "cuts MATH-500@2048 by 18-22 pp across
  Reverse-KL, Forward-KL, JSD, and closure-filtered OPD," pushing "unclosed
  truncation from 55.0% to 77.2%-81.2%" — a failure that survives longer
  horizons, LR/KL damping, official sampling, forced-think, and 8B-to-1.7B
  transfer, with fixed-prefix probing showing a 3.97-4.63× pre-closing
  hesitation surge on closed base prefixes and OOD IFEval losses traced
  "primarily to truncation spillover." Conversely, "pure non-thinking
  answer-zone RKL avoids collapse, and zero-teacher length-aware RL cures
  truncation across scales": Budget-GRPO lifts 3-seed MATH@2048 +15.8pp
  (0.6B) / +23.9pp (1.7B), and its zero-verifier twin SelfSup-Budget-GRPO
  "matches Budget-GRPO (49.0% vs. 49.2%) and preserves OOD IFEval without
  teacher rollouts or ground-truth labels."
- **Applies to us?** Yes — the banned external-teacher pole priced with a
  mechanism rather than a score. The failure axis is cross-scale
  thinking-mode supervision under a finite budget: the teacher's verbosity
  transfers as pre-closing hesitation and the student truncates — so
  OPD-3T's configuration (same-scale own-RL parents, action/tool-call zones
  rather than verbose thinking) avoids the axis by construction, now with a
  named mechanism to pre-register against: a truncation/hesitation readout
  beside the 8,192-token per-turn cap (47/171 of our cap-hitting rollouts
  pass, so truncation spillover is measurable on existing traces). The
  recovery half is a fully-RL datapoint for the amplification debate's
  RL-cures column: zero-teacher length-aware RL cures what teacher
  supervision caused. Caveats: two-author paper, 0.6B-1.7B students,
  single-turn math, n=3 seeds with self-flagged limited power
  ("conservative df=2 crossed-RE checks have limited power at n=3").

### When RLVR Sharpens and SFT Expands: Reliability, Coverage, and Boundaries in Small Math Models (arXiv:2612.49359, 2026) (overnight)

- **Takeaway:** The routed lead (via the 2027-01-01 overnight RL pass: "a
  reliability-vs-coverage pass@64 decomposition of the amplifier debate").
  Splits RL's effect into "reliability... the accuracy of a single answer"
  and "coverage... the chance that at least one answer is correct" (up to 64
  samples, always the same plain prompt) on two small Qwen bases. On
  Qwen2.5-Math-1.5B, "RL on this model raises reliability by 0.7-3.1
  points, while coverage stays within 0.6 points of the base model's
  93.2%," with gains concentrated "on problems that the base model already
  solves some of the time"; SFT's effect depends on its training solutions —
  "long worked solutions from NuminaMath raise coverage by 2.4 points on
  MATH-500 and 4.8 points on OlympiadBench, whereas short solutions from
  MATH cut reliability by 14.9 points without a detected coverage gain."
  Not universal: "on Qwen3-1.7B-Base, GRPO raises coverage by 2.2 points in
  two separate runs." Protocol warnings: "the chat prompt used in training
  lowers the Qwen2.5-Math-1.5B base model from 61.5% to 34.8% on MATH-500
  and makes RL gains look 25-28 points large," and "changing only the
  random seeds or the GPU type moves accuracy by 1-2 points, about as much
  as changing the RL algorithm."
- **Applies to us?** Yes — the amplification-vs-learning debate's cleanest
  small-scale reliability/coverage decomposition, and a direct protocol
  input to the still-unrun base-model pass@k probe: report coverage beside
  reliability (a coverage-flat RL gain is the amplification signature;
  Qwen3-1.7B's +2.2 twice is the family-conditional counter-datapoint,
  exactly where our probe must decide), evaluate under a shared plain
  prompt (the chat-prompt confound is the harness-vs-weights attribution
  risk in eval-prompt form), and repeat runs (seed/GPU noise ≈ algorithm
  deltas — the paired-blocks discipline's premise, now with a published
  number). The SFT half prices the banned pole on the coverage axis our
  probe cares about: solution shape (long worked vs short answer-key)
  decides whether SFT expands coverage or cuts reliability — data quality,
  not just volume, would decide any hypothetical warm start. Caveats:
  math-only, single-turn, 1.5B/1.7B, two-author paper.

### Self-Critic Reinforcement Learning: Learning to Critique Transfers to Generation (arXiv:2612.49345, 2026) (overnight)

- **Takeaway:** The routed lead (via the 2027-01-01 overnight RL pass:
  "critic-task-only training transferring to generation without
  answer-token gradients"). A single model trains on structured rubric
  critiques of its own output, "either in critic-only mode (zero gradient
  on answers) or jointly with on-policy answer generation," and "training
  the model on the critic task alone directly translates into quality
  improvement at serving time": grading original versus automatically
  corrupted self-solutions "raises Qwen3-1.7B accuracy on AIME 2024-2026
  from 41.3% to 47.2% without reference answers or answer-token gradients,
  whereas ground-truth GRPO yields no gain," holding on held-out
  AIME/HMMT/Math-Prize problems. On MuSiQue with Qwen3-4B-Thinking-2507,
  "critic-only grading matches supervised GRPO on short contexts without
  gold labels"; full-context joint mode matches GRPO in domain and
  outperforms it out of domain, with a pooled +1.8pp win rate at 3.4-5.6%
  fewer serving tokens.
- **Applies to us?** Partially — a middle-path shape this note had no member
  of: the improvement channel is the critic task (rubric grading of own
  rollouts against programmatic corrupted-pair contrasts); it needs no
  stronger teacher, no reference answers, and no answer-token gradients —
  the transfer-not-imitation pole EpiC [2612.40749] and C2W [2612.48423]
  approach from other sides. The corrupted-self-solution contrast is
  constraint-clean (programmatic corruption of own traces), but the
  critic-task training itself sits in the pending rubric-scoring /
  privileged-context ruling family, so it is a ruling-gated candidate for
  the never-pass pool's assertion-level critiques, not an adoptable recipe.
  Evidence is single-turn math, preference dialog, and multi-hop QA — not
  multi-turn partial-credit agents; the GRPO-no-gain contrast faces the
  reality-check bar [2610.19789]; 65-page paper, no venue, LoRA unstated.

### RL Starts before RL: On Policy Distillation for Better Reinforcement Learning (arXiv:2609.28145, 2026; v3 2026-12-22) (overnight)

- **Takeaway:** A fresh-sweep find (the web-search bridge surfaced it beside
  the routed leads; grep-confirmed unregistered). Studies OPD as a
  preparation stage for RL: "students initialized with OPD reach higher
  final performance than those trained with direct RL or supervised
  fine-tuning followed by RL," an advantage that "can emerge even when OPD
  produces little immediate improvement in accuracy." Pre-RL Pass@k does
  not explain the benefit — "similar or even higher values do not
  necessarily lead to better performance after RL" — with "alignment with
  the teacher's distribution beyond top-1 agreement" the candidate
  mechanism. Objective and states: "Standard reverse-KL OPD performs
  better before RL, but forward-KL OPD overtakes it afterward. Student
  rollouts outperform teacher rollouts under both objectives before and
  after RL," so the authors "favor forward KL when OPD is followed by RL."
- **Applies to us?** Yes — a direct OPD-3T design-menu input, four laws
  deep. (a) Loss form: MOPD's per-token reverse-KL default [2606.30406] is
  the wrong divergence for a distillation stage that RL follows — exactly
  OPD-3T's composition — and the registered KL-clipping study [2612.42562]
  shows the cap's gradient behavior is load-bearing under reverse KL;
  forward KL is the published alternative for the follow-with-GRPO shape.
  (b) Supervision states: student-rollout states beating teacher-rollout
  states before and after RL is the on-policyness law OPD-3T already
  designs around, now with the before/after split. (c) Pre-RL pass@k
  non-prediction extends the pre-arm screen stack (gradient alignment
  [2611.32390], reflection contrast [2612.40749]) with
  distribution-alignment-beyond-top-1 as a third screen, and warns that a
  pass@k readout alone would mis-rank OPD-3T candidates. (d) OPD-init
  beating both direct-RL and SFT-then-RL endpoints is the erasure
  bracket's second pro-persistence OPD datapoint [beside 2610.02781],
  under shared RL settings. Caveats: the OPD teacher's provenance is
  unstated in the abstract (banned pole as a recipe — the transferable
  halves are the objective/states/mechanism laws), domains and scales
  unstated, 29-author paper.

### Turning Disagreement Into Supervision: Clipped-Token Suppression in On-Policy Self-Distillation (arXiv:2612.50068, 2026) (overnight)

- **Takeaway:** A self-distillation-sweep find from the December 31 stratum.
  OPSD without privileged references: "pointwise clipping turns
  teacher-student disagreement into supervision, outperforming forward KL
  more often under stronger initial disagreement." Decomposing clipped
  updates into clipped-token suppression and preference matching shows
  suppression carries the gains: "restoring suppression alone at otherwise
  masked positions raises Qwen3-4B-Instruct-2507 accuracy by 8.4
  percentage points, versus 0.5 for preference matching alone."
  Suppression "concentrates at high-entropy positions," "student entropy
  bounds suppression strength at each position," and — the content result —
  "across three procedural tasks, reference solutions offer no consistent
  advantage over neutral text under clipping."
- **Applies to us?** Partially — the pending privileged-context ruling's
  sharpest content datapoint yet: under pointwise clipping, the reference
  solution buys nothing consistent over neutral text, i.e. the supervision
  value is the disagreement signal, not the privileged content — the
  mechanism behind EpiC's reflection-contrast law [2612.40749] and a
  boundary condition on what a token-level hint loss should expect hints to
  contribute (contrast induction, not content transfer). It also resolves
  the registered KL-clipping study's [2612.42562] puzzle from the
  mechanism side: the cap that "reverses the training signal" at over a
  third of positions is not a defect but the suppression mechanism itself
  — removing it cost 5-7 points there, suppression-only restores 8.4 here.
  Caveats: single-turn procedural tasks plus competition math (the
  OLMo-3-7B-Think trend only "similar"), no agents, no LoRA stated, no
  venue.

### Matched Supervision Is a Hard Bar: No Detectable Gain from RL Post-Training for Small-LM Multi-Label Classification (arXiv:2612.43771, 2026) (midday)

- **Takeaway:** A routed lead (flagged by the frontier pass as
  distillation-note territory; passed over by the 2026-12-29 overnight RL
  pass as a credit/recipe item — the matched-SFT-vs-RL half is ours). A
  single-author, pre-registered, 109-page audit asking whether RL beats
  *matched* SFT — "same starting model, same prompts, at least as many
  passes" — for small-LM multi-label classification: GSPO (the GRPO
  variant selected on development data) vs matched SFT with twice GSPO's
  passes, Qwen3-1.7B on the 28-label GoEmotions corpus. The confirmatory
  contrast is undecided: "GSPO scored slightly lower in Macro-F1 on
  average, but the seeds disagreed on the sign and dominated the
  variance," with the registered sentence reading "the GSPO - matched SFT
  contrast is seed-dominated (seed share 0.62), and three seeds cannot
  support a decision; bootstrap [-0.0398, +0.0295], per-seed t-interval
  [-0.0509, +0.0364]." A registered secondary contrast averaged over this
  and two other corpora "shows no detectable gain and excludes all but
  small ones." A gradient analysis adds a variant-level caution: "by
  default in the library TRL, and for equal advantages, the gradients of
  several GRPO variants differ only in token and completion weights," so
  comparing RL variants with each other "can say little." Recommendation:
  "matched supervision as the baseline and more than three seeds."
- **Applies to us?** Partially — a protocol datapoint for the SFT-vs-RL
  hinge, not a mechanism one. (a) The matched-supervision bar is now
  published as a pre-registered design standard: any SFT-arm comparison
  must match starting model, prompts, and passes — exp048/exp030 already
  approximate this, and the bar makes it the explicit requirement for any
  future warm-start revisit. (b) Seed-domination (seed share 0.62 at three
  seeds; sign disagreement across seeds) is our single-run-vs-paired-blocks
  discipline restated as a measured variance decomposition — and "three
  seeds cannot support a decision" is the seed-count warning for every
  small-n ablation we run. (c) The TRL gradient-equivalence finding warns
  that variant-vs-variant comparisons (our advantage-shaping and
  filter-predicate ablations included) may differ only in token/completion
  weighting under equal advantages — variant-level gains need matched
  accounting before they are read as signal. (d) Off-lens caveats:
  single-turn 28-label classification, ~2,000 labelled examples, Macro-F1
  metrics, no agents, no partial credit, LoRA unstated — the null itself
  does not transfer to agentic RL; only the protocol does.

### SWE-Ladder: Learning to Localize, Reproduce, and Patch via Progressive Privileged Self-Distillation (arXiv:2610.33667, 2026; v2 2026-11-23) (midday)

- **Takeaway:** A routed lead (left by the tools pass: "stage-specific
  privileged self-distillation for SWE agents at Qwen3-4B; the OPSD/PATH-GRPO
  ruling family"). Turns the verified repair of each training instance into
  stage-specific evidence: "the changed files and lines for localization,
  the fail-to-pass tests for reproduction, and the diff for patching. A
  rule-based router assigns each step of an end-to-end rollout to a stage
  based on its tool call, a frozen teacher sees only the matching evidence,
  and the stages are distilled in repair order while GRPO optimizes the
  full trajectory." At Qwen3-4B-Instruct-2507 on SWE-bench Verified under
  the R2E-Gym scaffold, SWE-Ladder "improves pass@1 from 9.6% to 16.4%,
  compared with 10.4% for GRPO and 12.4% for OPSD with the full patch";
  under OpenHands, "it improves pass@1 from 13.0% to 17.6%." Order is
  load-bearing: "reversing the stage order under R2E-Gym reduces pass@1 to
  11.4%."
- **Applies to us?** Yes — the pending privileged-context ruling's
  strongest same-scale multi-turn agentic datapoint, with four design
  laws. (a) Content: stage-specific minimal evidence beats full-patch
  privileged exposure at the same GRPO backbone (16.4 vs 12.4, GRPO 10.4 —
  full-patch OPSD captures a third of the stage-routed gain) — the
  diagnosis-not-demonstration law [2606.11559, 2612.19153] extended from
  compressing guidance to *partitioning* it by stage. (b) Placement:
  rule-based per-step routing keyed on the tool call is PREACT's
  pre-commitment selection [2612.38783] at step level with no learned
  router — directly transposable to our per-task named tool surfaces. (c)
  Order: distilling stages in repair order (localize → reproduce → patch)
  matters — reversal costs 5 points, so any staged supervision on our
  25-turn traces must respect task-dependence order (our analog: locate
  the deciding message → reproduce the failure → act). (d) Composition:
  privileged OPSD composed with GRPO on the full trajectory is the
  RL-backbone form [SDAR, GRSD, OPHD], and its multi-turn agentic margin
  is a same-scale datapoint against the MOPD benchmark's multi-turn
  degradation warning [2612.36522]. Caveats: the teacher's
  identity/provenance is unstated in the abstract (if same-model frozen,
  it is the self-conditioned privileged family — the pending ruling class,
  and the recipe is ruling-gated either way); binary pass@1 rewards, no
  partial credit; parameterization/LoRA unstated; SWE patch-repair is
  adjacent to, not equal to, multi-tool information gathering; margins
  face the reality-check bar [2610.19789].

### TrustMOPD: Distill What You Trust — Reliability-Aware Multi-Teacher On-Policy Distillation (arXiv:2609.23697, 2026; v5 2026-12-31) (evening)

- **Takeaway (profiled from full arXiv HTML this pass):** Domain-routed MOPD
  "select one teacher per example and keep it fixed throughout the response,"
  which "both depends on domain labels that mixed training corpora often lack
  and cannot adapt teacher selection when the expertise required changes
  within a trajectory." The enabling observation: "each specialist deviates
  more from a shared reference on in-domain prompts than on out-of-domain
  prompts, on average" — reference-relative displacement as a reliability
  signal. TrustMOPD "replaces example-level teacher selection with label-free,
  token-level supervision allocation": at each student-generated prefix it
  takes the L2 norm of each teacher's vocabulary-centered log-ratio against
  the shared pre-RL reference, calibrates by the teacher's fixed offline mean
  ("independent RL runs may differ in reward scale, regularization strength,
  and update magnitude"), and power-normalizes (γ=7 default) the calibrated
  scores into per-token weights over teacher-specific reverse-KL losses
  (stop-gradient). With three same-init domain RL teachers of a SmolLM3-3B
  SFT checkpoint (math/code/instruction following; the checkpoint doubles as
  student init and reference), it "closes 91.5% and 98.0% of the
  overall-score gap between the initial student and oracle-routed teachers"
  on SingleCap/MultiCap vs "54.4% and 54.5% for the strongest label-free
  baseline," approaching label-based MOPD on SingleCap (30.04 vs 30.18
  overall). Load-bearing ablations: teacher-student divergence as the proxy
  "performs close to Uniform on SingleCap and below it on MultiCap" (−3.06);
  dropping calibration costs −1.28 on MultiCap; response-level (mean-weight)
  allocation costs −0.05 on SingleCap but −0.92 on MultiCap — within-response
  allocation pays exactly when prompts combine capabilities. Transfer to
  DeepSeek-R1-Distill-Qwen-7B with three public RL teachers (+1.40/+1.15 over
  Uniform); cost +7.3% GPU-hours over Uniform (reference scoring), 1.3
  GPU-hours one-off calibration, no inference overhead; five seeds throughout.
- **Applies to us?** Direct — the disagreement-resolution menu's fifth
  published mechanism, and the first that neither routes, gates, fuses, nor
  merge-references: per-token reliability weighting whose signal IS the
  OPD²/Direct-OPD delta [2607.15161, 2607.05394] re-read as an allocation
  proxy instead of a loss — for our parents the reference is the shared
  fork-point, so per-parent displacement-vs-base is computable on stored
  paired nine-block archives before any arm is funded. Three laws bear on the
  live exp097 read. (a) Within-trajectory adaptation is the named failure
  mode of fixed example-level routing ("cannot adapt teacher selection when
  the expertise required changes within a trajectory"): a 25-turn rollout
  crosses capability boundaries (carrier read → enumeration → action), so the
  owner map's fixed per-family form carries a published caution —
  SWE-Ladder's rule-based step router [2610.33667] and TrustMOPD's weighting
  are the two published answers, and route-never-pool stays compatible (the
  weights concentrate: E[max_k w] 0.74-0.83 at γ=7, near-one-hot soft
  routing). (b) The proxy-selection law: the obvious alternative —
  teacher-student divergence — fails (≤ Uniform on both training sets) while
  displacement-from-shared-reference works; any owner-quality diagnostic
  inherits the comparison, and the T7 census's owner routing keyed on owner
  quality is the same signal class. (c) Calibration is load-bearing because
  per-teacher displacement scales differ systematically (their code teacher's
  raw displacement exceeds the math teacher's on math prompts, 6.33 vs 4.08)
  — cross-teacher comparisons need the offline normalization. Boundary
  conditions, from their own limitations paragraph: "our current experiments
  do not establish transfer to these agent settings" (interactive agents with
  tool feedback), and the formulation "assumes a shared pre-RL reference";
  3B/7B full-parameter, single-turn math/code/IF, domain specialists; no
  LoRA, partial credit, or multi-turn. The discrete-mode same-domain residual
  stays ours, though calibrated weighting is the first published form for
  *weighting* overlapping-state teacher signals rather than picking one.
  Eleven authors (Tencent lab); margins face the reality-check bar
  [2610.19789], mitigated by five-seed reporting.

### Residual Advantage (RA): Student-Relative Teacher Guidance for RL with Verifiable Rewards (arXiv:2610.11519, 2026; v2 2026-12-31) (overnight)

- **Takeaway:** The routed lead, verified (v2 fetched this pass; v1 posted
  2026-10-08, before every sweep window this note ran). Diagnosis: RLVR
  "gives each response a single outcome label, leaving the steps inside it
  without separate credit," while OPD's "pointwise signal does not directly
  reflect the pattern of teacher–student disagreement across the
  vocabulary" and "dense, unbounded log-ratio supervision can amplify the
  teacher's influence, yet a strong solver is not necessarily a suitable
  guide when the student's solution paths depart from the teacher's."
  Residual Advantage (RA) "treats the teacher–student probability residual
  as a bounded one-step reward, subtracts the corresponding state value
  under the student policy to form a standard advantage, and centers the
  result within each response before adding it to the verifier advantage" —
  so "the guidance term has zero mean within each response," "the verifier
  advantage remains the response's mean label," and "the teacher only
  redistributes credit among the steps within it." CoRA "further updates a
  teacher LoRA with verifier advantages on the same scored student batch
  and uses the updated teacher in the next iteration's residual, adapting
  guidance to the student's attempts." With Qwen3-1.7B-Base and
  Qwen3-4B-Base students against a Qwen3-8B teacher, RA "combined with
  GRPO or REINFORCE++ improves the underlying sequence-advantage algorithm
  in all 24 comparisons on three mathematical benchmarks, raising macro
  Avg@8 by 1.7–3.6 points and Pass@8 by 3.9–6.3 points"; "both
  combinations surpass teacher-only OPD, and CoRA adds a further 1.0–1.5
  Avg@8 points."
- **Applies to us?** Yes — the advantage-channel OPD family's
  bounded/centered form (the Robota-PD/OPHD class the routing pass named),
  with three imports for the live exp097 leg and the middle-path family.
  (a) The conservation law gains its strictest published form:
  within-response mean-preservation. The teacher residual enters as a
  proper advantage (bounded one-step reward minus a state value, centered
  within the response), so the verifier outcome keeps ownership of the
  response-level mean and the dense signal can only redistribute credit
  among steps — beside GRSD's sign preservation [2607.28076], RLSD's
  magnitude-only division [2604.03128], and OPHD's verifier-shaped mode
  [2612.08251], this is the only form that structurally excludes the
  teacher importing its own outcome prior, the exact erosion channel
  [2610.25034, 2612.33415] the OPD-3T readouts pre-register against; a
  per-token parent-delta arm that centers its delta within each response
  keeps the response-level direction in the verifier's hands by
  construction. (b) It is the proper-advantage answer to the scoring-half
  critique [2610.13744, 2608.14945, 2610.28586]: the teacher signal is
  neither a pointwise log-ratio nor an unbounded dense target, and the
  boundedness prices the amplification risk MOPD manages with its ±5 clip
  [2606.30406]. (c) Pass@8 gains (+3.9–6.3) beside Avg@8 give the hard-band
  pass@k readout duty [2612.33415] a positive datapoint in the bounded form
  — on their evidence, hard-prompt erosion is a property of uncentered
  dense supervision, not of dense supervision as such. CoRA's
  verifier-advantage-updated teacher LoRA is a third teacher-side
  adaptation form beside SM-OPD's steering [2612.47903] and RetireOPD's
  retirement [2609.20784], and its "strong solver is not necessarily a
  suitable guide" diagnosis is the student-relative reading of MOPD's
  same-origin law [2606.30406] from the advantage side. Constraint status:
  the teacher is an external Qwen3-8B — banned as a recipe under the
  amended ban (own RL parents only); the mechanism transfers as the
  centering/bounding guard on any parent-signal loss form. Caveats:
  single-turn math on three benchmarks; Base (not post-trained) students;
  the cross-scale external teacher sits in the vanishing-signals plateau
  regime [2610.11247] — improving all 24 comparisons there makes the
  centering, not the teacher, the load-bearing piece; LoRA, partial credit,
  and multi-turn unstated; two authors, no venue listed.

## Synthesis for the project

- **What our GRPO gains are made of.** Four independent results — pass@k bounds
  [2504.13837], support shrinkage [2507.14843], spurious-reward gains [2506.10947],
  base-model priors [2503.20783] — converge on one claim: current RLVR mostly re-weights
  behaviors the base model already has. It improves pass@1 while narrowing support, and on
  Qwen models sizable gains appear even with meaningless rewards. Our 12.7 → 42.7 climb is
  therefore plausibly amplification of Qwen3.5-4B's latent tool-agent behavior — and the
  42/100 never-pass carrier tasks are plausibly outside the base's support, where more
  GRPO steps, more rollouts, or harder bands stop paying. The cheapest decisive experiment
  this literature implies: measure base-model pass@k on the real benchmark.
- **When SFT-first would help us.** The literature is consistent about the conditions:
  format/behavior stabilization that RL then builds on [2501.17161, 2505.16410, 2506.04207];
  transfer of knowledge the base lacks [2504.13837, 2501.12948]; and small students —
  DeepSeek's own pure-RL attempts below 32B capacity "consistently failed" [2501.12948]. All
  three conditions describe exactly what the FULLY-RL constraint declines. Honest reading:
  the constraint should cost us at the carrier tasks, not at tool syntax or output format.
- **When SFT-first would hurt us.** Just as consistent: expert-trace SFT "locks aligned
  models into imitative, rigid reasoning modes" [2504.11468]; "supervised updates are not
  uniformly beneficial for reward optimization" [2509.06948]; and misaligned synthetic
  priors are worse than no prior [2604.02527]. The constraint's benefit is real, not just
  principled — and our synthetic-task alignment risk cuts against a hypothetical warm start
  and against our reward signal equally. *(2026-12-25 midday pass, via the frontier-recipes
  note:)* the hinge is now base-strength-dependent in our own family — SFT warm-starts drop
  post-trained Qwen3.5-9B by up to 10 TB-Lite points while helping Qwen 3, "likely due to
  its already strong performance" (Tmax full text, arXiv:2606.23321, glm-qwen-recipes.md)
  — our base family sits on the SFT-hurts side of the hinge, which makes the constraint's
  benefit empirical, not just principled.
- **There is a middle path that keeps RL as the outer loop.** Dense guidance can enter
  inside RL rather than before it: GKD's teacher-on-rollout feedback [2306.13649], Distilled
  RL's teacher-supervised RL objective [2607.17247], and SDPO's self-distillation of
  environment feedback [2601.20802]. SDPO violates nothing we have committed to — no
  external teacher, no SFT stage — and targets our open wound: credit assignment on
  multi-assertion partial-credit failures. If carrier tasks are a support problem,
  feedback-conditioned self-distillation is the first constraint-legal lever to pull.
- **Our GRPO pathologies have published, constraint-legal fixes.** Zero-variance groups →
  dynamic sampling with resampling [2503.14476]; entropy decay and breadth collapse →
  Clip-Higher [2503.14476] and Dr. GRPO's unbiased estimator [2503.20783]; truncation noise
  at the 8192-token cap → overlong filtering/shaping [2503.14476]. These are
  algorithm/hyperparameter-level changes, not paradigm changes. The synthesis order should
  be: exhaust these before debating the constraint.
- **Evaluation discipline.** Support dynamics [2507.14843] validates our paired nine-block
  protocol and pushes it further — track per-task pass transitions across checkpoints and
  treat "lost a previously-passed task" as a first-class regression. DAPO's observation that
  training reward decorrelates from validation accuracy [2503.14476] warns against using
  re-banding band statistics as progress evidence.
- **On the reference gap.** The GLM-5.3 reference (59.0% single-run) is a larger, stronger
  model with its own post-training; this literature says the gap is partly a
  capability-support gap, not a tuning gap. Closing it within the constraint means changing
  what the policy samples (feedback conditioning, curriculum, exploration mechanics) — not
  just how samples are scored.
- **(2026-12-24 evening pass) The amplification-vs-learning debate now splits by task type —
  and our task type is the optimistic pole.** Static-reasoning evidence says RLVR is bounded
  by the base [2504.13837, 2507.14843]; the agentic evidence says otherwise: tool-use RL
  "genuinely enlarges the capability boundary" on compositional sequential
  information-gathering tasks, with SFT regressing that boundary under matched data
  [2604.14877]. The statistical audit [2609.22547] simultaneously deflates the crossover
  literature (most crossovers not real; certified at 1.5B, absent at 7B) and hardens one
  pro-SFT datapoint (same-base controlled runs: GRPO behind at k≈200, SFT ahead throughout) —
  in single-turn competition math. Net: the never-pass pool is not presumptively outside RL's
  reach on task-structure grounds; the base-model pass@k probe stays the decisive experiment,
  now with a published paired-inference protocol, and it should vary turn depth T, not just k
  [2604.14877].
- **(2026-12-24 evening pass) Why warm starts get erased — and why ours converged to the
  same optimum.** Three mechanisms now named: plasticity loss from excessive SFT
  (over-confident distributions, sharp landscapes) [2606.09932]; endogenous forgetting (the
  evolving policy re-determines its own data distribution; replay of own successes is the
  published repair) [2611.35529]; state-distribution mismatch (SFT trains on fixed states,
  RL on learner states) [2605.22731]. None predicts our actual exp048 result — an
  initialization erased *and* re-converged to the from-scratch optimum; the literature
  predicts stuck-or-different, not identical, so the erasure null stays locally novel. The
  nearest published counter-pattern is OPD-before-RL [2610.02781], where a
  student-visited-states init was built upon by RL rather than erased — state locality
  [2605.22731] is the discriminating variable to pre-register if the constraint is ever
  revisited.
- **(2026-12-24 evening pass) The constraint-legal dense-signal family is now crowded and
  mostly teacher-free.** SDPO's feedback-conditioned self-teacher [2601.20802] now has: a
  multi-turn agent instantiation with RL-backbone gating (SDAR [2605.15155], +7-10% over
  GRPO on ALFWorld/WebShop/Search-QA); a teacher-free entropy-shaping objective that beats
  teacher-based OPD (OPSA [2608.31046]); and the survey's teacher-free cluster (OPSD,
  SD-ZERO, OPSFT, SDFT, PAINT) [2604.00626]. Design space for the carrier-task mechanism:
  privileged context (assertion feedback vs hints — ruling pending), gating (SDAR's sigmoid
  gate handles noisy negative feedback), and granularity (trajectory/turn/step/skill). One
  caution: OPSA-style tail suppression is anti-exploration — any trial pre-registers a
  breadth readout against the 3.19 → 1.56 collapse.
- **(2026-12-24 evening pass) The base model's own priors were distilled — amplification
  recurses.** Qwen3 used OPD as a core training ingredient, and DeepSeek-V4 replaced its
  mixed-RL consolidation stage with pure multi-teacher OPD [2604.00626]. Our GRPO therefore
  amplifies priors that were themselves distilled into the lineage; the correct recursive
  reading of the 12.7 → 42.7 climb is "RLVR amplification of what distillation put there,"
  which strengthens (not weakens) the base-model pass@k probe: it measures what the lineage's
  OPD left in the 4B.
- **(2026-12-24 evening pass) Interaction density, not volume, is the cold-start lesson —
  and it is actionable inside the constraint.** ASTER's 4K interaction-dense trajectories
  beating larger sets [2602.01204], plus its interaction-collapse diagnosis, transpose to our
  pipeline as a task-filter axis (prefer tasks forcing genuine multi-step tool interaction
  per rollout) and a trace monitor (watch for internal-reasoning-with-trivial-tool-use
  degeneration) — neither touches the constraint. This is the distillation topic's most
  direct contribution to stage-8 task authoring.
- **(2026-12-25 overnight pass) The residue probe is this literature's capability-vs-efficiency
  decomposition, run on our own policy.** #E079 (7 never-pass tasks × 16 fresh rollouts pooled
  with the nine-blocks → pass@34, on the current best policy) split the residue into
  optimization-bound — payroll_variance 33/34 (a stage-7 faller: solved at k=16),
  contract_billing 22/34 — and information-bound — vendor_1099 1/34, wave_client 3/34,
  xero_quote 0/34, financial_ratio 0/34, weekly_expense 0/34. In PASS@(k,T)'s terms
  [2604.14877], the optimization-bound cells sit inside the current policy's capability
  boundary: the behavior is still sampled, so pass@1 sharpening (the #E080 breadth re-dose)
  can select it — payroll_variance is literally a "lost a verified success" task [2507.14843]
  recovered by re-sampling, the leash re-loosening rather than a capability gap. The
  information-bound cells sit at or beyond the boundary, where GRPO has nothing to select
  [2504.13837] and "no rollouts yield rewards and thus no gradients are produced" [2509.25666].
  Four disciplines before the split becomes decision-grade: (a) paired-inference caution
  [2609.22547] — 0/34 is not "never," it bounds the per-rollout rate below ≈9% at 95% (rule
  of three, 3/34 — our arithmetic), and the 1/34-vs-3/34 ordering is inside sampling noise,
  so the hint-target list needs simultaneous bands, not point cells; (b) pass@k is a
  diagnostic, not an objective [2511.16231] — the probe steers exploration design, it is
  never trained against; (c) the T axis is unmeasured — our probe varied k at fixed T=25,
  while 2604.14877's ΔT/Δk analysis says compositional tasks should be probed by deepening T
  first: a turn-depth sweep (e.g., T ∈ {25, 40, 60}) on the information-bound five would
  split turn-budget-limited (raise T; couples to the 22% cap-share and #E077) from
  information-absent (hints / stepping stones / feedback conditioning) before the ruling
  spends anything; (d) the amplification-vs-learning reading differs by class:
  optimization-bound confirms the amplification account (re-weighting suffices), while
  information-bound is where the agentic expansion claim [2604.14877, firmed this pass at
  7B/LoRA-16] and the fully-RL 4B recipes (DR Tulu 2's pure-RL win in a finance-filing
  information-gathering domain; OpenFrogNano's information-barrier task synthesis —
  glm-qwen-recipes.md) say RL can still move the boundary, provided the deciding information
  is reachable in the environment. Reachability is checkable now: the reference model solves
  ~half of the 4B's never-pass dev tasks, so any information-bound task outside that solved
  half is a verifier-soundness suspect (unsolvable-as-specified, à la AutomationBench 1.5's
  ~1% audit and OpenFrogNano's prototype edge cases) before it is a capability gap.
- **(2026-12-25 overnight pass) The warm-start erasure null is now half-anticipated.** Two
  new datapoints bracket exp048: 2606.09059 finds Stage-1 (SFT vs OPD warm-start) controls
  the entropy regime but not the in-domain endpoint — warm-start differences including a
  pass@16 advantage wash out after RL — and 2602.01058 finds stronger SFT checkpoints can
  underperform weaker ones after identical RL, with PEAR's state-alignment reweighting as the
  repair knob. Neither reports our pole — initialization erased *and* re-converged to the
  identical from-scratch optimum — so the exact null stays locally novel, but its reading
  shifts: the state-locality / design-alignment axis [2605.22731, 2602.01058] now has
  published measurements, making "RL erased our warm start because it was canonical off-policy
  SFT on states the policy never visits" the literature-supported reading rather than a
  guess — and PEAR-style reweighting, not stronger SFT data, is what any future relaxation
  would need.
- **(2026-12-25 overnight pass) The three constraint rulings pending with the human now have
  published shapes to rule on.** Hint authoring: NuRL [2509.25666] supplies the gating
  design — hint only measured-0%-pass cells, abstract/high-level, after GRPO has converged —
  so a granted ruling inherits its hygiene rules for free (and #E081's no-hint twins stay the
  honest control). Self-trace replay: SPEAR [2509.22601] is the agentic instantiation
  (own-success replay buffer + entropy scheduling, +16-21% over GRPO on ALFWorld/WebShop;
  classic-RL precedent [2603.27515]) — replay is published as exploration machinery inside
  the RL loop, but mechanically remains supervised learning on own trajectories; the ruling
  question is unchanged and now concrete. Adapter averaging: the Sparsity Curse [2606.18521]
  and PSA [2612.03299] jointly say naive averaging of RLVR updates is published to degrade
  (sparse, near-orthogonal update directions) and that sensitivity- / policy-shift-aware
  merging is the working form — a granted ruling should specify the aware form, not the plain
  mean. In all three, the LoRA-adapter and same-run-checkpoint cases remain untested.
- **(2026-12-25 midday pass) The middle path now has an agentic flagship — and the constraint's
  price is quoted at our scale.** SELF [2610.11384] is the first feedback-conditioned
  self-distillation result to beat GRPO on an agent benchmark adjacent to our domain (τ-bench,
  Qwen3-8B, +4.1 pts; AppWorld +3.57), by jointly learning to predict environmental responses
  — a world-model-style auxiliary our per-assertion feedback could feed without touching the
  constraint. HI-OPD [2612.37194] simultaneously shows what a teacher would add: at Qwen3-4B
  on agentic benchmarks, hindsight-credentialed teacher supervision beat RL and the 4B student
  surpassed its 30B teacher. Its transferable design law — imitation must be
  complete-trajectory-informed and annealed — is why PASS@(k,T)'s unconditional-SFT arm
  regressed [2604.14877], and it defines the conditions any future relaxation would have to
  meet. CD-OPD [2612.08461] adds the efficiency axis: causal-step-selective supervision at
  0.49× teacher tokens.
- **(2026-12-25 midday pass) The erasure null is now the predicted behavior of a published
  mechanism.** RL's parameter-update sparsity — 5-30% of parameters, stable across seeds,
  data, and algorithms, yet near-full-rank [2505.11711] — plus RL-as-recovery-operator
  (restores OOD capability lost during SFT, from a bounded checkpoint range [2509.12235])
  jointly explain exp048: an off-policy warm start writes mass outside the subspace that
  near-policy-distribution RL training occupies, so it is overwritten and both runs land on
  the same attractor. Identical convergence is published across parameterizations (subnetwork
  vs full), not initializations (warm vs cold) — exp048's exact null stays ours. Design
  consequence for any revisitation: a warm start must shift the states the policy visits
  (PEAR [2602.01058]; Tailor's reasoning-state coverage [2511.12429]), not add answer
  knowledge, and its dose sits inside 2509.12235's bounded checkpoint window.
- **(2026-12-25 midday pass) The hint ruling acquired a mechanism-side precondition.** EpiC's
  Epistemic Contrast Law [2612.40749] — reflection contrast between teacher and student
  contexts, measurable before training, predicts post-training gain; solution content does not
  — means a NuRL-style hint arm [2509.25666] should be validated as reflection inducers, not
  knowledge carriers: pre-register a reflection-contrast readout, or the hint arm could pass
  or fail for the wrong reason. EpiC also adds the most constraint-legal distillation shape
  yet (frozen self under deliberative vs direct contexts; no references, no verifiers, no
  teacher), single-turn math only.
- **(2026-12-25 evening pass) The four dated opens all moved — none closed.** Teacher-free
  hindsight credit is now published on both poles: TriGRPO [2611.02706] derives credit from
  the policy's own scarce successes over rollout trees (constraint-clean, a rollout-policy
  lever for the information-bound pool), and HSL [2607.04235] derives supervision from
  hindsight-relabeled self-traces (SFT-form — the self-trace-replay ruling's territory) —
  but the combination that made the open sharp (hindsight credit + feedback-only
  conditioning, SELF's axis [2610.11384]) remains unpublished, now with both ingredients
  published separately. Transfer unknowns gained their first 4B/LoRA multi-turn tool-agent
  datapoint [2612.19153] — with a replication caution (principal +11.0 tool benefit →
  replicates +0.9/+3.2, averaged dependence "indistinguishable from zero") that lands
  exactly on our single-run-vs-paired-blocks discipline, plus the first published in-agent
  harm datapoints for answer-turn privileged self-distillation (curtailed search) and
  own-answer support credit (false positives). The erasure bracket gained its dynamics-level
  mechanism [2601.04537, full entry in lora-peft-for-rl.md]: RLVR evolves along a stable
  low-dimensional linear drift (R² > 0.7, weights and teacher-forced log-probs) because
  high-variance training signals act as a low-pass filter — an init-insensitivity mechanism
  that predicts exp048's washout without explaining it away. And the 25-turn partial-credit
  SFT-vs-RL ablation stays unpublished: the nearest neighbors are now 2612.19153 (4B, seven
  turns, tool-benefit focus) and 2609.22194 (regime taxonomy at 120B) — exp048/exp030
  remains the closest evidence on the exact configuration.
- **(2026-12-25 evening pass) Teacher knowledge now has a third entry channel: the simulated
  world.** WorldOPD [2612.33946] shows the teacher can author the environment response
  instead of the trajectory — "the teacher generates worlds and tasks and simulates the
  consequences of student actions" — with cross-environment generalization beating
  single-real-environment OPD and a world-shaped shared initialization that is a warm-start
  form without teacher-token targets. For the constraint this is a new ruling axis (where
  world-authoring ends and trajectory supervision begins — our teacher-authors-tasks +
  executable-environment pipeline is the already-legal half), and for exp048 it names a
  hypothetical warm-start shape that writes *environment structure* rather than answer mass
  — the state-coverage axis PEAR [2602.01058] and Tailor [2511.12429] demand, which the
  refuted off-policy SFT start did not have. SCOUT-OPD [2612.21617] prices the hybrid pole
  at Qwen3-4B (+4.66 macro Pass@8 over vanilla OPD) while quantifying teacher-target
  unreliability at high-student-entropy prefixes — a further mechanism reason casual
  cross-family warm starts fail, beside EpiC's contrast law [2612.40749].
- **(2026-12-26 overnight pass) The middle path's sharpest open design point is closed — and
  the two new forms split exactly along our residue-probe classes.** HINT [2606.11559] is the
  missing combination itself: hindsight credit (a policy-self reflector over the completed
  trajectory) + feedback-only conditioning (diagnosis, never actions) in one package, published
  at Qwen3-4B on τ-bench, with supervision defined at G=1 — the zero-variance/no-contrast
  regime where "GRPO's advantage is identically zero." Its negative result is the strongest
  published mechanism evidence yet for both the constraint and the hint arm's content rule:
  demonstration-shaped privileged context trained the agent *below base* by rewarding
  demonstration-copying — guidance must arrive as diagnosis, not action content, the same law
  three prior papers approached from the positive side (NuRL, EpiC, curriculum HINT/Affinity).
  GRSD [2607.28076] is the advantage-modulation form: sign-preserving turn-level rescaling
  from policy-native group reflections, composable with plain GRPO but inert on unmixed
  groups. The division of labor maps onto #E079's split: optimization-bound cells (mixed
  groups, behavior still sampled) → GRSD-style credit refinement; information-bound all-fail
  cells → HINT-style no-contrast supervision from self-written diagnoses. Both put pieces of
  the pending rulings on the table (privileged-context self-teaching; GRSD's stronger-model
  reflection judge re-raising rubric-scoring), and neither is tested at
  LoRA/partial-credit/25-turn scale.
- **(2026-12-26 midday pass) The middle-path cluster is now complete enough to design against —
  and it carries one shared, published risk.** All five queued leads verified and landed inside
  the cluster: ReSD [2605.12741] supplies the rare-success regime (supervision defined with no
  successful rollouts — HINT's G=1 property plus a persistent cross-trajectory lesson memory
  that composes with re-banding), SD-Zero [2604.12002] the binary-reward → dense-supervision
  primitive at Qwen3-4B, Skill-SD [2604.10674] and OPID [2606.26790] the skill-extraction pole
  (both beaten by GRSD's policy-native reflection [2607.28076]), and RLSD [2604.03128] the
  magnitude/direction division of labor (self-distillation sets update magnitudes, RLVR keeps
  directions — GRSD's sign preservation from another construction). Jupiter [2612.35406] prices
  the illegal pole on the q≈0 band (pattern-matched teacher traces beat GRPO where OPSD
  collapses) and contributes the pattern-fidelity judge as its legal half. The shared risk,
  published in the same month: self-conditioned privileged context — "a model-generated rollout
  for the task, most strongly the model's own" — is the strongest thinking-collapse trigger
  [2612.17319], so every self-conditioned member (SD-Zero, ReSD, HINT, GRSD) inherits a
  pre-registration duty: effort must keep matching difficulty on the hard band. And the
  warm-start rules gain their initialization-shaping corollary [2612.31820]: initializations
  are chosen for downstream learnability, not accuracy — the anti-thesis of exp048's
  stronger-start assumption. None of the eight is tested at 4B/LoRA/partial-credit/25-turn;
  the local replication gap is unchanged.

- **(2026-12-26 evening pass) The middle path met its first common-basis audit — and the
  erasure null met its mechanism.** The reality check [2610.19789] runs the
  selection-statistics discipline over the whole cluster: ten self-distillation methods vs
  GRPO on this note's exact benchmark set (132 runs, 12,124.4 H800 GPU-hours, eight rollout
  seeds) — no method consistently outperforms GRPO, strong finals mask unstable training,
  and cost does not buy performance; every GRPO-margin claim in the entries above now
  carries the single-benchmark caveat until the audit's method list is read in full, and
  plain GRPO gains the cluster's strongest published defense. The form-vs-function
  decomposition [2611.26756] gives exp048's null its mechanism: post-RL accuracy is
  uncorrelated with SFT accuracy (r ≈ 0) across 361 corruption configurations, restored to
  gold-baseline at up to 100% corruption, with minimal form-only traces beating gold-SFT as
  init — RL discards warm-start content and keeps only form, which our post-trained base
  already carries. PROOF-Gen [2608.23911] completes the teacher-side warning cluster: 57% of
  frontier-teacher τ²-bench trials fail and two-thirds are one-decisive-error near-misses,
  recoverable at 93% by per-scenario reflective prompt optimization with the guidance
  stripped before training — the diagnosis-shaped guidance law on the data side, and a
  generate-and-filter blind spot our own legal authoring pipeline shares. DART-SD
  [2608.18524] names whole-trajectory supervision's diversity cost (topological collapse on
  order-independent sub-goals) and its breakpoint-localized repair — a pre-registration
  warning for every middle-path member that trains on full trajectories. None of the four is
  tested at 4B/LoRA/partial-credit/25-turn; the local replication gap is unchanged.

- **(2026-12-27 overnight pass) The teacher-free pole gained an analytic teacher, the family
  gained its mechanism probe, and the erasure bracket its controlled init-swap.** TreeOPSD
  [2610.23181] *derives* the dense teacher instead of generating it — tree-branching credit
  mapped to a closed-form bounded posterior, tangent to the policy gradient at the behavior
  policy — so both live risk axes of the self-conditioned cluster (a stronger-model judge;
  model-generated privileged context as a collapse trigger) are absent by construction, and
  the GRSD/RLSD conservation law [2607.28076, 2604.03128] becomes a derivation rather than a
  guard. PIVOT [2609.35303] isolates *why* the family works in multi-turn agents: gains
  concentrate at the first unrecoverable action, located by counterfactual rollback probes —
  the localization law [2612.08461, 2606.11559, 2608.18524] now with mechanism-grade
  evidence, defined on failed trajectories (our all-fail regime). The final-window
  pretraining study [2607.25063] is the first init-swap with post-SFT equivalence: identical
  SFT and identical post-training, yet endpoints diverge by pretraining-window content —
  persistence through RL is pretraining-grade and recency-dependent, which composes with
  form-vs-function [2611.26756] into "RL preserves what pretraining put there, discards what
  SFT adds, and keeps form" — the sharpest reading yet of exp048's
  erasure-with-identical-re-convergence (both arms shared the base). Standard caveats: none
  of the three is at 4B/LoRA/partial-credit/25-turn, and both method margins face the
  reality check's common-basis bar [2610.19789].

- **(2026-12-27 midday pass) The middle path gained its selection criterion, a
  trajectory-memory form, and a correction to its cornerstone; the banned pole gained
  warm-start content-shape evidence.** E2L [2611.32390] supplies the family's missing
  selection rule — test-time gain does not predict distillation gain, gradient alignment does
  — which pairs with EpiC's reflection-contrast law [2612.40749] into a two-signal pre-screen
  for any privileged-context arm, and prices a new failure mode (experience that helps at
  test time but harms as a training signal). VIVID [2612.38171] composes the cluster's
  existing pieces into a new form — GRSD's sign-preserving turn credit under a judge plus
  self-trajectory retrieval stripped at eval — inheriting the collapse-trigger effort-matching
  duty [2612.17319]. CoSD [2612.35151] corrects SDPO [2601.20802]: feedback-score shifts
  carry a message-independent confound cancelled only by contrastive baselines, so any
  feedback-conditioned arm must pre-register the contrast. On the teacher side, CAFT
  [2610.19367] shows critique-shaped targets beating action-shaped targets as supervision and
  as RL warm starts (multi-turn agents) — the diagnosis-not-demonstration law with its
  downstream-RL read attached; FINALE [2612.36579] shows reconstructed local-supervision
  units beating complete-trajectory SFT at 27B-35B (localization confirmed from the
  demonstration side, plus a base+teacher-SFT pipeline beating its own family's post-trained
  model); GAPD [2605.29584] operationalizes state-alignment for teacher guidance (the
  PEAR/state-locality axis); APEX [2612.19853] contributes the
  stochasticity-vs-missing-knowledge t-test as an instrument shape for the residue-probe
  classes. None of the seven is at 4B/LoRA/partial-credit/25-turn, every margin faces the
  reality-check bar [2610.19789], and the ninth pass's opens stay open.

- **(2026-12-27 evening pass) The middle path's supervision-allocation layer filled in;
  the all-fail band gained a black-box conversion form; and the family gained a same-scale
  finance-agent datapoint.** SAFER [2612.23791] finds the SDPO-form dense loss saturates —
  supervision mass drifts onto teacher-policy-agreement positions that a
  forced-continuation probe shows cannot change verified outcomes — and repairs
  allocation, not weight (mean-normalized, shuffle-falsified): the amplification account
  [2504.13837] now has a token-level budget-drift mechanism inside the constraint-legal
  family itself, and any feedback-conditioned arm inherits two pre-registered readouts
  (agreement-mass share; forced-continuation outcome delta). MinCPSD [2612.17933]
  composes the diagnosis law with CoSD's contrast at Qwen3-4B on the all-fail band: a
  black-box teacher that only localizes the earliest derail and writes non-spoiling
  guidance, a frozen-self teacher placebo-calibrated against a same-problem note, SFT
  collapsing where guidance supervision converts 2→13/41 pass@4 — Jupiter's q≈0 result
  [2612.35406] without trace targets, and the pending hint ruling's newest shape.
  CoCo-Alpha [2612.23219] is the skill-extraction pole's first continual,
  deployment-stripped, same-base instance (Qwen3-4B-Thinking; OPSD composed with GRPO;
  skills self-summarized and absent at deployment) in a long-horizon finance-agent domain
  with an out-of-window retention curve. The gradient analysis [2612.40441] prices the
  family's supervision budget: >90% of the net OPD projection in the top-5% gradient-norm
  tokens (function calling included), 1% selection at parity via NormProxy, gains carried
  by the parallel component alone — the localization law's token-level anchor, computable
  on our own traces. None of the four is at LoRA/partial-credit/25-turn; every margin
  faces the reality-check bar [2610.19789].

- **(2026-12-28 overnight pass) The erosion trade is now proven on both poles — and the
  middle path inherits it.** The OPD theory [2612.33415] proves what the RLVR side had
  only measured: an exact KL proximal update can improve Pass@1 while lowering Pass@k,
  because "teacher preferences can suppress correct responses on harder prompts" while
  easy-prompt gains "contribute little at larger sampling budgets" — hard-prompt erosion
  arriving from the dense-supervision direction, the mirror of the RLVR leash
  [2507.14843] and pass@k inversion (arXiv:2607.20543, curriculum note). Three
  consequences. (a) A dense middle-path arm is not exempt from the amplification account:
  the self-teacher family's pre-registration stack gains a hard-band pass@k readout (the
  #E079 residue-probe cells are the instrument), and its small-KL regime is where the
  theory's Pass@k-gap bounds bite hardest. (b) The prefix-shift bound makes
  state-locality a measured error term — PEAR reweights it [2602.01058], PREACT shapes
  it at commitment time [2612.38783], and any granted arm must report it. (c) The
  guidance-placement taxonomy is now complete enough to design against: pre-action,
  in-trajectory, restart-turn, hindsight — all four published, none at
  4B/LoRA/partial-credit/25-turn.

- **(2026-12-28 midday pass) The privileged-context family gained a representation level —
  and the erasure bracket a pro-persistence pole.** PR-OPD [2609.36642] and PreSO
  [2610.14001] jointly relocate where privileged context acts: a self-written skill flips 14
  points of WebShop success while changing under a quarter of sampled-token probabilities and
  over 80% of hidden states (linear-probe-traceable), and compact hints induce
  cross-problem-consistent representation shifts where full solutions do not — the benefit
  channel is representational first, token-level second, so the token-level readouts our stack
  relies on (advantages, residue-probe cells, forced-continuation probes, agreement-mass
  shares) carry a published blind spot, and the content law gains its mechanism account
  (cross-problem reusability is what makes hint-shaped context transfer). The multistage
  theory [2611.13276] puts the first pro-persistence datapoint into the erasure bracket —
  longer noisy-label SFT warm starts improve the asymptotic RL endpoint, splitting the
  erasure question by supervision quality — and prices warm-start value for the q≈0 band as
  plateau-shortening. None of the three is at 4B/LoRA/partial-credit/25-turn; every margin
  faces the reality-check bar [2610.19789].

- **(2026-12-28 evening pass) Multi-teacher on-policy distillation from RL teachers is a
  published, deployed paradigm — and its design laws are loadable into OPD-3T.** MOPD
  [2606.30406] is the primary: per-prompt routing to frozen domain RL teachers, per-token
  reverse KL on student rollouts, same-origin teachers as the stability requirement (a
  stronger external teacher degrades the student and narrows it "toward a single mode"),
  and weight-averaging collapse (0.328 vs routed 0.937) as the published mirror of our
  blend-B dilution. The December cluster prices the variants: rank gating [2612.32062],
  alignment-weighted intermediate-layer fusion [2612.28238], merge-init +
  merge-as-reference at Qwen3-4B [2612.28478] (our champion blend is the merge-init case),
  the common-basis benchmark whose warning is multi-turn agentic instability [2612.36522],
  and the routed-beats-mixture fit measurement [2612.11322]. Teacher provenance shapes
  retention — RLVR-teacher students retain where SFT-teacher students lose [2610.25651] —
  and >95% recovery with no systematic forgetting is the multi-teacher expectation
   [2612.13544]. Erosion is the live risk even single-teacher: per-token KL deletes
   successful student modes the teacher disfavours [2610.25034]. The locally-novel cells —
   discrete-mode same-domain parents, overlapping-state disagreement,
   LoRA/GRPO/partial-credit at 4B — are decomposed in the Loop question section below.

- **(2026-12-29 overnight pass) The OPD-mechanics menu filled in from the update side —
  and the OPD-3T design laws are now publishable as a set.** OPHD [2612.08251] proves the
  cost objection to dense signals is form-dependent: a same-run look-ahead RL teacher
  scoring replayed batches needs no second rollout set (MOPHD 1.15x GRPO vs MOPD's
  1.99x), and its verifier-shaped mode is the multi-turn arm (+8.5 τ²-bench at Qwen3-8B)
  — the direct counter to the MOPD benchmark's multi-turn degradation warning
  [2612.36522]. The advantage-signs decomposition [2612.44503] relocates the erosion
  problem to sign decisions at high-magnitude positions: keep those signs and flip the
  rest with near-full retention, and the student's own early-RL checkpoint is the masking
  reference — Merge-Guided MOPD's guard [2612.28478] generalized and made free. FS-OPSD
  [2612.42611] adds the when-rule (privileged supervision at low-entropy locks, withheld
  at high-entropy forks); the KL-clipping study [2612.42562] adds the stability rules
  (~100-step peak-then-decline under LoRA at Qwen3-4B; the clipping cap is load-bearing
  even where it reverses the signal; held-out-chosen LR avoids the late drift) and the
  reporting audit (test-set best-checkpoint reporting hides the decline); LiveOPD
  [2612.42984] adds the staleness rule (live baselines, α≥1; KV rebuilds do not buy
  stability). The consolidation channel's merge side raises its ceiling in the same
  window: module-composition fitting reaches 98.9% of the specialist average at
  Qwen3.5-9B [2612.44671], so the merge-vs-MOPD gap is a method property — the D1-vs-D2
  portfolio race stays open with both channels improved. MemDist [2612.44208] prices the
  banned pole on our benchmark family (AutomationBench, Qwen3.5 9B-35B, 7.9-9.9 points
  over the strongest baseline at 50-74% fewer GPU-hours than GRPO) and contributes the
  trajectory-level erosion guard: distil only where the teacher beats the parent.
  Sharpen-OPSD [2612.42559] contributes the future-mass valuation (prefix quality is
  continuation value — the branch-from-turn readout our deterministic world runs free)
  and the amplification account's purest form: a power-sharpened base teacher with no new
  information beats verifier-supervised GRPO, so the hard-band pass@k duty [2612.33415]
  gates any sharpening-style credit. None of the eight is at
  4B/LoRA/partial-credit/25-turn; every margin faces the reality-check bar [2610.19789].

- **(2026-12-29 midday pass) The OPD-3T design menu gained its update-side mechanics,
  its parent-stability gate, and its beyond-parent mechanism — and the hint arm its
  published legal form.** The mechanics set: with same-init RL teachers (our parents'
  configuration), the multi-teacher update study [2610.02179] prices decisions OPD-3T
  must pre-register — the averaging rule flips the KL-vs-PG sign (+2.6 response-averaged
  vs −2.1 token-averaged on math), Adam's first moment smooths teacher differences
  toward 0.96 cosine (optimizer-side mode erosion beside the pooled-KL theory
  [2612.40580]), and BF16 rounding hides 86-90% of changed weights (our diagnostics'
  precision caveat). Waypoint-OPD [2610.21601] adds the parent-stability gate at one
  extra scoring pass — directional agreement between the parent's own early/late
  shifts, computable on our stored step-wise checkpoints — and RIDE [2609.36484]
  relocates beyond-parent gains to representation-space extrapolation of the
  RL-induced residual (for us, the LoRA delta) under a teacher-centered trust region,
  with the teacher≈base failure boundary exactly our blended-champion regime.
  ReAscent [2612.45062] publishes the own-predecessor OPD round structure that resets
  the acquisition/forgetting balance — the registered response class for exp090-style
  late-stage collapse, and the recursive frame OPD-3T's parallel parents compose
  into. On the ruling-gated side: ZPPO [2606.18216] is the granted hint arm's legal
  form end-to-end (teacher in prompts, never gradients; graduation-gated withdrawal
  at Qwen3.5 scales) with BCQ's answer-content candidates flagged against the
  fact-not-answer gate; SelfSCRIBE [2612.34439] names the feedback-conditioned
  family's style-drift forgetting channel and its verify-then-distil repair; COGENT
  [2612.30374] adds the capability-mismatch law (effective PI type shifts as the
  student grows) and the leakage-robustness ladder for hint authoring. SparseOPD
  [2612.45180] contributes the allocation axis's low-probability pole and late-state
  localization (hybrid-base drift territory); EvoMap [2608.23200] prices
  verified-experience provenance over distilled reference content (the ReplayBank's
  content class); Tool Marks [2612.43650] registers the constraint's audit
  instrument. None of the ten is at 4B/LoRA/partial-credit/25-turn; every margin
  faces the reality-check bar [2610.19789].

- **(2026-12-29 evening pass) The scoring half of the OPD-3T menu met a three-paper
  diagnosis, the loss form gained its most legal shape, and the SFT-vs-RL hinge
  gained a partial-credit-verifier datapoint.** Three entries converge on one
  finding from different sides: the KL/log-ratio signals OPD consumes do not carry
  corrective credit — they neither localize errors nor distinguish correct from
  incorrect rollouts even under privileged information [2610.13744], 60.1% of
  teacher-supported mass is objective-opposed [2608.14945], and per-token scores
  let through the delay-moves outcome rewards would punish (the rollout-scorer gap)
  [2610.28586] — scoring is not searching, so any per-token parent-KL arm
  pre-registers an influence/alignment readout, and verifier-shaped advantage
  [2612.08251] is the form that escapes the critique. Direct-OPD [2607.05394]
  supplies the constraint-legal loss shape: the parent's own RL-shift
  (post-RL vs pre-RL log-ratio) as a dense implicit reward on student states —
  same object as our LoRA deltas in output space — with sequential shift
  composition as the multi-parent form; RetireOPD [2609.20784] adds the schedule
  law (self-retiring teacher signal), and the vanishing-signals study [2610.11247]
  the teacher-choice law with a recovery guarantee for close, same-parameterization
  teachers — our parents' class, in their favourable regime. On the hinge: the
  marginal-value study [2611.07639] prices the banned pole under our exact reward
  class (a programmatic partial-credit verifier) and routes by demonstration
  coverage — where demos nearly solve the domain, SFT wins in-distribution and RL
  adds only under shift — while its systematic-residuals mechanism warns that any
  strong init (a distillation phase included) can manufacture the
  zero-within-group-variance regime for the GRPO that follows. The counterweights:
  the SDPO/OPSD audit [2610.18613] (gains in-distribution-heavy, gradients weakly
  aligned with policy gradients at Qwen3 scale) and OmniOPD's published
  contradiction of FS-OPSD on where selective supervision belongs (forks vs locks).
  Early experience [2510.08558] names the own-interaction-state paradigm whose
  "strong foundation for subsequent RL" is the erasure bracket's first
  experience-derived persistence claim. None of the thirteen is at
  4B/LoRA/partial-credit/25-turn; every margin faces the reality-check bar
  [2610.19789].

- **(2026-12-30 overnight pass) The feedback-conditioned middle path gained its
  first scale sweep — and the small end is the harmed end.** The critique-scale
  study [2612.45732] runs the family's core comparison (scalar GRPO vs
  failure-routed, critique-conditioned self-distillation) across four Qwen3
  tiers in a dynamic multi-turn environment and finds the benefit
  capability-gated: -2.4 at 8B, +1.8 at 32B, single-seed — against the family's
  domain-specific positives at Qwen3-4B [SD-Zero 2604.12002, HINT 2606.11559,
  MinCPSD 2612.17933], a boundary-condition datapoint rather than a verdict. It
  converts into a pre-registration duty: any feedback-conditioned arm at our
  scale reports a critique-use capability readout beside the effort-matching,
  breadth, cross-input, contrast, agreement-mass, and hard-band pass@k duties
  already stacked, and the offline critique screen (matching best-checkpoint
  ordering across tiers) joins reflection contrast [2612.40749] and gradient
  alignment [2611.32390] as the cheapest pre-arm screen. The queued
  internalization lead (Keepace.ai 1.5 [2612.46160]) resolved to a ruling, not
  an entry: its guideline-internalization step is OPSD's privileged-context form
  verbatim — the token-level loss the granted hint arm's contract omits — so it
  sits in the pending privileged-context ruling class and stays illegal as a
  recipe; as evidence it is unusable (product report, no isolated ablation, no
  protocol). The OPD-3T-relevant sweeps are dated nulls; PREVENT [2612.45922]
  cross-references the overnight RL pass's entry.

**2026-12-30 midday pass.** The checkpoint pool is a published, measured OPD
teacher source — and the mining mechanics are loadable into OPD-3T. Agentic-OPD
[2611.12799] quantifies the temporal capability gap (the union of problems
solved across one GRPO run's checkpoints far exceeds the best single one; 62%
at DeepSearch step 500) and publishes the two pieces the T7 census instantiated
locally: HCN's gap-keyed dynamic teacher scheduling (owner-routing with a
refresh rule — weights decay to zero as the student solves, increment on
uncovered unsolved problems) and LAD's three-level supervision filter
(teacher-better problems only, failed student rollouts only, student-generated
positions only, top-k renormalized KL). Its OPSD-negative control —
privileged-context self-distillation within one point of base in agentic tasks
while checkpoint-pool OPD beats GRPO — is a third published datapoint against
the privileged-context pole in agents (beside the SDPO/OPSD audit [2610.18613]
and the reality check [2610.19789]) and pushes D1 toward parent-signal loss
forms (Direct-OPD's shift log-ratio [2607.05394]; MOPD's PG form [2606.30406]).
Two boundaries matter: LAD excludes problems where student and teacher both
score zero — the never-pass pool is untouched by pool mining unless a teacher
solves it (the pre-registered never-pass routing exclusion, now with a
published form); and the pool is single-run — routing across arms of one
lineage (our T7 configuration) stays first-of-kind. FrontierSD [2611.40408]
adds the localization law's frontier-schedule form (the error frontier advancing
with the mastered prefix) at Qwen3-1.7B/4B. Neither is at
LoRA/partial-credit/25-turn; every margin faces the reality-check bar
[2610.19789].

**2026-12-30 evening pass.** Both routed leads landed, and both are OPD-3T
menu pieces. Robota-PD [2612.46308] publishes the granted hint arm's channel
contract end-to-end inside pure RL — a same-family frozen teacher whose
privilege (a reasoning-effort grade or simulator ground truth) reaches the
student "only through rewards and advantages," never as token targets — with
two transferable guards: the beyond-teacher Boost (advantage-side
amplification of student successes the teacher lacks, against
group-normalization compression — the third published erosion guard beside
SPOD's success mask [2610.25034] and Merge-Guided MOPD's verified-response
down-weighting [2612.28478], and the one that fits a student already beating
some of its parents), and the CoT reward's success-outranks-brevity ordering
with 2.5-2.7× per-turn compression at raised low-effort success — the
effort-matching duty's [2612.17319] first published positive agent-loop
datapoint. KMed-31B [2611.28719] deploys MOPD² — per-task-category routing ×
per-teacher delta signal against the shared pre-RL reference — which is
exactly the loss-form composition the design menu names (Direct-OPD's shift
log-ratio [2607.05394] + MOPD's routing [2606.30406]); OPD² [2607.15161]
registers as the delta primary, independently published from Direct-OPD and
agreeing that the delta beats imitation. KMed's feedback-category specialist
taxonomy (one reward per feedback type, then consolidate) is the
gradient-interference answer [2612.45062] restated as a routing rule and the
nearest published teacher-set topology to our task-family modes. None of the
three is at 4B/LoRA/partial-credit/25-turn; every margin faces the
reality-check bar [2610.19789], and the ninth pass's three opens stay open.

**2026-12-31 overnight pass.** The middle path's binding constraint has
shifted from supervision legality to supervision *content* — and every named
contaminant now has a published filter. Four same-window entries converge on
the diagnosis from different sides: self-generated dense supervision carries
mass that degrades — noisy, "functionally entangled, redundant, or conflicting"
skill memory [MDSKILL 2611.05313], teacher style mass (connectives and layout)
that can drop a student below its initial accuracy [SM-OPD 2612.47903], and
wrong-plurality majority-vote pseudo-rewards that shrink Pass@N at
Qwen3-4B/8B [C2W 2612.48423] — and each comes with a content filter:
functional-view organization plus dynamic metric selection [2611.05313],
inference-time teacher style-steering [2612.47903], unanimity-gated blind
deliberation [2612.48423]. Pedagogical RL [2612.47284] states the positive
form: privileged information pays when it finds rollouts "whose every step is
reachable by the model without privileged information" — the self-teachable
criterion — beating both RL and OPSD on hard tasks (agentic search +170-200%).
Three consequences. (a) The granted hint arm's content screen is now a named,
multi-filter stack — reflection contrast [2612.40749], gradient alignment
[2611.32390], the offline critique screen [2612.45732], functional views
[2611.05313], self-teachability [2612.47284] — every filter computable on our
own traces before an arm is funded. (b) C2W's deliberative probe (the same
weights solving up to 22.6% of all-fast-fail prompts under deliberation) is
the cheapest next readout for the information-bound five: run the frozen-self
deliberation probe before spending hint-authoring. (c) The erosion trade
[2612.33415] gains its first published within-family counter-datapoint:
bounded-policy-shaping consolidation that expands Pass@N (+5.8-7.3)
alongside pass@1. None of the four is at 4B/LoRA/partial-credit/25-turn;
every margin faces the reality-check bar [2610.19789].

**2026-12-31 midday pass.** The de-zeroing question — where dense
supervision pays — now has a measured answer at three granularities.
SKALD [2608.09826] prices the group level: zero-variance-only distillation
recovers 84.7% of the full gain at 1.7B (uniform-reward groups are
63-68% of all groups), with the avg@8 readout positive at Qwen3-Base 4B —
the never-pass pool's mechanism question (dense signal where GRPO has
none) has its cleanest published datapoint, though on math under the
pending privileged-context ruling. RSTG [2608.00782] prices the
composition: naive GRPO+OPD degrades for three named causes (unselective
samples, teacher-fit pacing, asymmetric advantage mass), and the repairs
are gating laws — sample-level restriction to negative zero-variance
prompts, teacher-confidence weighting, token-level entropy/divergence
targeting — loadable into OPD-3T beside Agentic-OPD's LAD filter
[2611.12799] and the allocation axis [SAFER 2612.23791]. VERPO [2609.06100]
prices acceptance: teacher tokens enter only where signed corrections
align with the local GRPO update direction under Fisher movement cost —
the scoring-half diagnosis's [2610.13744, 2608.14945, 2610.28586] middle
form, and a published stability property ("prevents optimization
collapse") for the multi-turn regime the MOPD benchmark flags [2612.36522].
Together the three fill the design menu's de-zeroing cell — where to route
(zero-variance groups a parent solves), what to supervise (high-entropy,
high-divergence tokens), what to accept (GRPO-aligned, Fisher-admissible
corrections) — none at LoRA/GRPO/partial-credit 4B, and every margin faces
the reality-check bar [2610.19789].

**2026-12-31 evening pass.** The specialize-then-unify MOPD paradigm gained
its fourth industry deployment row — and this one holds the multi-turn
agentic territory the benchmark flags. KAT-Coder-V2 [2603.27703] consolidates
five SFT+RL domain experts through a joint RL+OPD loss (sparse environment
rewards plus per-task best-expert log-probability supervision — the
RL-backbone composition [SDAR 2605.15155, GRSD 2607.28076, OPHD 2612.08251]
with HCN's dynamic owner-routing [2611.12799] in deployment form) and reads
τ²-Bench Telecom 93.9 / Terminal-Bench Hard 46.8 post-consolidation — an
unaudited datapoint against the MOPD benchmark's "severe degradation on
multi-turn agentic tasks" warning [2612.36522], the same evidence class as
the MiMo-V2-Flash row [2606.30406]. Its honest disclosure — condensation
"inevitably incurs a slight performance degradation compared to the isolated
experts, primarily due to capacity constraints and cross-domain
interference" — names the consolidation cost in producer terms, the
dilution/zero-sum findings [2612.28478, 2612.45062] restated from inside a
deployment. Every mechanism piece is held in kind by the registered cluster;
the row's value is existence proof: the amended-ban-legal consolidation
channel is now deployed four times, none at LoRA/GRPO/partial-credit 4B. The
discrete-mode same-domain, overlapping-state, and multi-turn
partial-credit residuals stay ours.

**2027-01-01 overnight pass.** The amplifier debate gained its
reliability/coverage decomposition, and the OPD-before-RL bracket its
preparation-stage law set — both at small scale, both with their protocol
warnings attached. When RLVR Sharpens [2612.49359] splits the effect into
reliability and coverage: on Qwen2.5-Math-1.5B RL buys reliability
(0.7-3.1pp) with coverage inside 0.6pp of the base's 93.2% — the
amplification account measured, gains concentrated on base-sometimes-solved
problems — while on Qwen3-1.7B-Base GRPO raised coverage +2.2pp in two
separate runs, making the boundary family-conditional exactly where our
base-model pass@k probe must decide it; the SFT half prices the banned pole
on the coverage axis (long worked solutions +2.4/+4.8; short answer-key
solutions −14.9 reliability), and the chat-prompt confound (base 61.5% →
34.8% under the training prompt) imports a plain-prompt rule into the probe
design. RL Starts before RL [2609.28145] supplies OPD-3T's missing
objective law: forward-KL overtakes reverse-KL once RL follows the
distillation stage, student-rollout states beat teacher-rollout states
before and after RL, and pre-RL pass@k does not predict post-RL benefit
(distribution alignment beyond top-1 agreement does) — three
pre-registerable design reads beside the MOPD default exp097 inherits. The
banned external-teacher pole gained a failure mechanism [2612.49677]:
cross-scale thinking-mode OPD infects the student with pre-closing
hesitation and truncation (unclosed 55.0% → 77.2-81.2%), cured by
zero-teacher length-aware RL — favorable to OPD-3T's same-scale own-parent
configuration by construction, and a truncation-spillover readout our
cap-census traces already support. The OPSD family's content-vs-signal
question got its sharpest split [2612.50068]: under pointwise clipping,
reference solutions offer no consistent advantage over neutral text — the
disagreement signal, not privileged content, carries the gain, reframing
what the pending privileged-context ruling grants. And the critic channel
[2612.49345] enters the middle-path family: rubric-critique training of own
outputs transfers to generation without answer-token gradients or reference
answers, where ground-truth GRPO yields no gain — a ruling-gated
never-pass candidate. None of the five is at 4B/LoRA/partial-credit/25-turn;
every margin faces the reality-check bar [2610.19789].

**2027-01-01 midday pass.** The SFT-vs-RL hinge gained its first
pre-registered matched-supervision null, and the privileged-context cell its
strongest same-scale multi-turn datapoint. The matched-supervision study
[2612.43771] runs the comparison our exp048/exp030 approximates — same
start, same prompts, matched passes — at Qwen3-1.7B on single-turn
multi-label classification and finds no detectable RL gain over matched SFT,
with seeds dominating the variance (share 0.62 at three seeds) and a
registered recommendation of matched supervision plus more than three seeds
as the baseline bar; its TRL gradient-equivalence finding (several GRPO
variants differing only in token/completion weights under equal advantages)
additionally warns that variant-level ablation margins can be weighting
artifacts. The null does not transfer to agents — the protocol does.
SWE-Ladder [2610.33667] partitions privileged evidence by stage
(localization / reproduction / patching), routes each rollout step to its
stage by tool call, and distils stage-matched evidence to a frozen teacher
in repair order while GRPO optimizes the full trajectory at Qwen3-4B —
beating both GRPO (10.4 → 16.4) and full-patch OPSD (12.4), with
stage-order reversal costing 5 points: the content law extended from
diagnosis-not-demonstration to minimal *stage-matched* evidence in
task-dependence order, with placement computable by rule. Neither entry is
at LoRA/partial-credit/25-turn; every margin faces the reality-check bar
[2610.19789].

**2027-01-01 evening pass.** The disagreement-resolution menu gained its
first member that neither routes, gates, fuses, nor merge-references:
TrustMOPD [2609.23697] weights teacher-specific losses per token by
calibrated displacement-from-shared-reference — the OPD² delta signal
[2607.15161] re-read as a reliability proxy — approaching label-based
routing label-free (91.5% of oracle-routed closure on SingleCap; 98.0% on
mixed-capability MultiCap, where response-level allocation costs −0.92 and
fixed routing has no unique label to use). Two laws transfer to the live
exp097 read: the within-trajectory caution (fixed example-level routing
"cannot adapt teacher selection when the expertise required changes within
a trajectory" — the owner map's named failure mode on 25-turn traces that
cross carrier-read → enumeration → action boundaries), and the
proxy-selection law (teacher-student divergence fails as a reliability
signal — ≤ Uniform on both training sets — while reference-relative
displacement works, with cross-teacher calibration load-bearing). The
standing opens re-date below; the reality-check blocker advanced from the
paper's own released codebase (the ten methods and the three Qwen3.5
model sizes now named).

**2027-01-02 overnight pass.** The advantage-channel OPD family gained its
bounded/centered form — the routed Residual Advantage [2610.11519]. The
design law it adds to the OPD-3T menu: teacher guidance enters as a
within-response mean-preserving redistribution of credit (the
teacher–student residual as a bounded one-step reward, minus a state value,
centered within each response), so the verifier advantage keeps the
response's mean label and the dense signal cannot shift response-level
direction — the conservation-law family's [2607.28076, 2604.03128,
2612.08251] strictest member, the proper-advantage answer to the
scoring-half critique [2610.13744, 2608.14945, 2610.28586], and the only
form that structurally excludes the teacher importing its own outcome prior
(the erosion channel [2610.25034, 2612.33415]). Its Pass@8 gains (+3.9–6.3
beside Avg@8 +1.7–3.6 at Qwen3-1.7B/4B-Base under GRPO/REINFORCE++
backbones, all 24 comparisons) give the hard-band pass@k readout duty its
first bounded-form positive datapoint — on their evidence, hard-prompt
erosion is a property of uncentered dense supervision, not of dense
supervision as such (single-turn math; their claim). The external-teacher
recipe is banned under the amended ban; the centering/bounding guard
transfers to any parent-signal loss form. The four sweeps beyond it are
dated nulls; the standing opens re-date below.

## Loop question (2026-12-28) — multi-teacher on-policy distillation from RL parents

*From [loop-questions.md](loop-questions.md), 2026-12-28 entry, part 1: has anyone
distilled multiple RL-trained teachers into one student where each teacher holds a discrete
mode — does per-token KL to multiple teachers preserve the modes or average them away, and
what resolves teacher disagreement on the same state? Answered this pass; citations are the
entries above unless flagged.*

**Has anyone distilled multiple RL-trained teachers into one student?** Yes — the form is a
published, deployed paradigm. MOPD [2606.30406] freezes per-domain RL teachers and distils
them into one student on its own rollouts (Qwen3-30B-A3B; deployed in MiMo-V2-Flash),
closing 91-95% of per-domain headroom where weight-averaging collapses (normalised 0.328)
and joint multi-domain RL leaves a see-saw gap (0.882). ConfluxNav [2612.34907,
abstract-verified, not entered — embodied navigation] replicates the shape at 0.8B-4B: RL
specialists 76.0 mean success → MOPD generalist 75.8, +1.6 over multi-task RL. **But every
published teacher set is domain/task-family specialists — continuous specialisation. No
published instance distils same-domain RL siblings where each parent holds a discrete mode
(our parents: one lineage, one benchmark, disjoint task-family wins).** That cell stays
locally novel.

**Does per-token KL to multiple teachers preserve the modes or average them away?** No
published instance pools a per-token KL across multiple teachers on the same state — and
the evidence says don't. (a) The default form routes: each trajectory is "dispatched to its
corresponding domain teacher," so "capabilities are merged by routing each prompt to its
matching teacher, not by averaging or task arithmetic on teacher parameters" [2606.30406]
— teachers never disagree on a state. (b) Where mixing was measured it loses: unrouted
distillation from mixtures of teachers' output distributions fits each teacher worse than
domain-routed distillation (overlap 0.9759 / KL 0.0036 routed vs ~0.75 / KL 0.17-0.29
mixture) [2612.11322]. (c) Theory agrees: pooled reverse-KL gradients admit "teacher pairs
that produce identical training paths yet opposite signs of pairwise transfer," and a joint
update can increase either teacher's loss [2612.40580 — theory only, no LM training
results]. (d) Weight-space averaging — the other combination — is the published mirror of
our blend-B dilution: Param-Merge (average) 0.328 vs MOPD 0.937 [2606.30406]; our local
stakes (44% headroom capture at two parents, 28% at three) sit between those poles.
(e) The erosion mechanism is published even for a SINGLE teacher: per-token KL erodes
"successful student choices that the teacher disfavors" until beyond-teacher gains vanish
(distillation overshoot) [2610.25034] — more teachers multiply the erosion surface unless
the success-mask + probability-floor guard is applied.

**What resolves teacher disagreement on the same state?** Four published mechanisms, in
order of adoption cost. (1) **Per-prompt routing** — the default (MOPD; also the
routed-beats-mixture measurement [2612.11322]); disagreement is prevented, not resolved;
per-task-family routing is our exact analog (route each family to the parent that wins it).
(2) **LoRA-rank gating** — GMOPD's adaptive rank gate "selectively activates
teacher-relevant LoRA ranks while protecting capabilities required by the remaining
teachers" [2612.32062], scaling to 20 heterogeneous teachers and composing "complementary
capabilities beyond those of individual teachers" — the LoRA-native form. (3)
**Alignment-weighted fusion at intermediate layers** — Depth-MOPD fuses specialists'
intermediate predictions "weighted by alignment with the student's needs," beating
domain-routed MOPD by 8.2-14.5 percentage points [2612.28238] — the representation-level
pole (consistent with PR-OPD/PreSO [2609.36642, 2610.14001]: token-level diagnostics miss
representational gains). (4) **Merge-as-reference + verified-response down-weighting** —
Merge-Guided MOPD at Qwen3-4B [2612.28478]: initialise from a strong merge (blend B is
exactly that) and reuse it "as an online reference so that the student learns where it lags
while retaining existing strengths," down-weighting penalties on verified student responses
— because "direct imitation can assign negative advantages even in valid responses" once
the student matches its teacher. **Mixture-of-experts distillation (student-as-MoE over
teachers) has no published instance** — GMOPD's rank gate is the nearest form; ACLArena's
routed network of RL-specialised LoRA experts [2609.23989, curriculum note] is the nearest
deployment shape.

**What OPD-3T inherits for free, and the residual.** Favourable by construction: teacher
provenance (all-RLVR teachers retain; SFT-teacher students lose more [2610.25651]);
same-origin teachers (our parents share base and LoRA budget — the low-initial-KL stability
case [2606.30406]); >95% recovery with no systematic forgetting as the published
expectation [2612.13544]; and a GRPO-compatible loss (teacher–student log-difference as
per-token advantage [2606.30406]). Residual — locally novel cells the literature does not
cover: (a) discrete-mode same-domain parents (all published teachers are domain
specialists); (b) overlapping-state disagreement, where two parents both hold modes for one
task — routing picks one, gating protects, and no published form fuses (pooled-KL theory
predicts sign-unpredictable interference [2612.40580]); (c) LoRA-r16 / GRPO /
partial-credit / 25-turn at 4B — untouched, and the benchmark's warning is that
multi-teacher OPD shows "sharp divergence and severe degradation on multi-turn agentic
tasks" [2612.36522], so the paired nine-block (plus hard-band pass@k [2612.33415]) is the
  mandatory deciding readout; (d) the parent-choice rule — GMOPD's teacher-strengthening
  paradox says pick parents by complementarity, not strength [2612.32062].

*Addendum (2026-12-30 midday pass):* the "no published instance" line above
gained its nearest exception — Agentic-OPD [2611.12799] distils same-run
temporal checkpoints of ONE domain (same base, data, and environment), each
holding complementary task coverage rather than a domain specialty: the closest
published teacher-set topology to our parents, though single-run (not
multi-arm), binary-reward, and full-parameter. The overlapping-state and
discrete-mode residuals stay open; the multi-arm cross-run pool stays ours.

*Addendum (2026-12-30 evening pass):* KMed-31B [2611.28719] tightens the same
residual from the categorical axis — four same-domain specialists from one
shared init, split by expected output × feedback type rather than by domain,
consolidated by MOPD²'s routed delta signals — and Robota-PD [2612.46308] adds
the single-teacher advantage-channel form (teacher influence only through
rewards and advantages; the beyond-teacher Boost as the mode-preservation
guard). The discrete-mode same-domain residual — siblings holding disjoint
task-family wins on one benchmark, our T7 configuration — and
overlapping-state composition beyond routing/gating/fusion both stay open.

*Addendum (2026-12-31 overnight pass):* the menu gained one loss-form
caution and one generation-side use. SM-OPD [2612.47903] shows per-token
teacher scoring carries style mass (connectives/layout) that can drop a
student below its initial accuracy — a degradation channel the outcome-sign
erosion guards [2610.25034, 2612.28478, 2612.46308] do not cover, and
relevant to OPD-3T's frozen parents, whose emission styles differ across
arms; its inference-time steering repair applies to frozen parents without
retraining. Pedagogical RL [2612.47284] contributes the generation-side
counterpart: privileged information spent on *finding* self-teachable
rollouts (every step reachable without it) beats OPSD on hard tasks — a
candidate channel for parent/verifier information beyond scoring. The
discrete-mode same-domain and overlapping-state residuals stay open.

## Open questions / gaps

- No paper in this pass ablates SFT-warm-start vs pure RL on a multi-turn, partial-credit
  tool-agent benchmark like ours (25 turns, 712 assertions). Tool-Star [2505.16410] and SDPO
  [2601.20802] are nearest but short-horizon. Next pass: search for multi-turn agent RL
  cold-start ablations, 2025-2026. **Partially answered by the 2026-12-24 evening pass:**
  ASTER [2602.01204] ablates cold-start interaction density for tool-integrated RL at 4B
  (math-TIR, not partial-credit agents), SDAR [2605.15155] runs GRPO vs gated
  self-distillation on multi-turn agent benchmarks, and 2604.14877 ablates SFT-vs-RL under
  matched data on compositional tool-use tasks. The exact 25-turn partial-credit ablation
  remains unpublished — our exp048/exp030 pair stays the closest evidence. *One-line update
  (2026-12-25 overnight pass): 2606.09059 adds a matched warm-start-to-endpoint study at 7B
  VLM — single-domain math, not agentic — so the 25-turn partial-credit ablation stays
  unpublished and exp048/exp030 remains the closest evidence.* *One-line update (2026-12-25
  midday pass): HI-OPD [2612.37194] adds an RL-vs-OPD comparison at Qwen3-4B on agentic
  benchmarks (the OPD hybrid ahead; short-horizon, binary outcomes, 30B teacher) — the
  25-turn partial-credit SFT-vs-RL ablation remains unpublished.* *One-line update
  (2026-12-25 evening pass): two nearest-yet neighbors published — a replicated 4B/LoRA
  seven-turn tool-agent SFT-vs-RL tool-benefit ablation [2612.19153] (VLM medical domain;
  the RL-over-SFT gap shrank to noise across replicate runs) and the
  imitation/lift/discovery regime router at 120B [2609.22194] — the exact 25-turn
  partial-credit ablation stays unpublished; exp048/exp030 remains the closest evidence.*
  *One-line update (2026-12-26 evening pass): PROOF-Gen [2608.23911] adds a Qwen3-4B
  τ²-bench SFT datapoint (Pass^1 0.132 → 0.529 on per-scenario-recovered teacher data) but
  reports no RL arm, so the exact 25-turn partial-credit SFT-vs-RL ablation stays
  unpublished; exp048/exp030 remains the closest evidence.*
  *One-line update (2026-12-27 overnight pass): two nearer-setting method papers surfaced —
  TreeOPSD [2610.23181] (GRPO vs posterior self-distillation on a long-horizon Deep Research
  setting at 30B-A3B) and PIVOT [2609.35303] (multi-turn VLM agents at 2B-3B vs an SFT+GRPO
  baseline) — but neither runs the SFT-warm-start-vs-pure-RL ablation; the exact 25-turn
  partial-credit ablation stays unpublished; exp048/exp030 remains the closest evidence.*
  *One-line update (2026-12-27 midday pass): FINALE [2612.36579] and CAFT [2610.19367] add
  SFT-side agentic datapoints (web-dev at 27B-35B; τ²-Bench/WebShop students) but neither
  runs the SFT-warm-start-vs-pure-RL ablation — the exact 25-turn partial-credit ablation
  stays unpublished; exp048/exp030 remains the closest evidence.*
  *One-line update (2026-12-27 evening pass): MinCPSD [2612.17933] adds a Qwen3-4B
  hard-band comparison where SFT collapses and diagnosis-guided frozen-self supervision
  converts pass@4 2→13/41 (single-turn math, no RL warm-start arm) — the exact 25-turn
  partial-credit ablation stays unpublished; exp048/exp030 remains the closest evidence.*
  *One-line update (2026-12-28 overnight pass): PREACT [2612.38783] adds multi-turn
  teacher-guided OPD on ALFWorld/ScienceWorld/WebShop (pre-commitment selection, no RL
  arm, no warm-start ablation) — the exact 25-turn partial-credit ablation stays
  unpublished; exp048/exp030 remains the closest evidence.*
   *One-line update (2026-12-28 midday pass): the sweeps' nearest-setting hits are
   representation-level OPSD papers (PR-OPD [2609.36642] on ALFWorld/WebShop; PreSO
   [2610.14001] at Qwen3-4B math) and the multistage warm-start theory [2611.13276] —
   none runs the SFT-warm-start-vs-pure-RL ablation on a multi-turn partial-credit agent;
   the exact 25-turn ablation stays unpublished; exp048/exp030 remains the closest
   evidence.*
  *One-line update (2026-12-28 evening pass): the multi-teacher cluster adds two
   nearest-yet neighbours that still don't run the ablation — OPDArena [2610.25651]
   compares SFT, RLVR, and OPD with joint learning/retention measurement across five
   pretrained models (math + general capability, single-turn), and Merge-Guided MOPD
   [2612.28478] runs MOPD at Qwen3-4B from a merged initialisation (single-turn domain
   specialists) — the exact 25-turn partial-credit ablation stays unpublished;
   exp048/exp030 remains the closest evidence.*
   *One-line update (2026-12-29 overnight pass): OPHD [2612.08251] adds a
   dense-signal-vs-GRPO comparison on τ²-bench multi-turn tool use at Qwen3-8B (+8.5,
   verifier-shaped) and MemDist [2612.44208] adds an AutomationBench datapoint at
   Qwen3.5 9B+ (SFT-form recursion, no RL-warm-start arm) — the exact 25-turn
   partial-credit ablation stays unpublished; exp048/exp030 remains the closest
   evidence.*
   *One-line update (2026-12-29 midday pass): six nearer-setting method papers —
   ReAscent [2612.45062: OPD-round recursive self-improvement on math/code/QA],
   SelfSCRIBE [2612.34439: verified self-rollout supervision on code], ZPPO
   [2606.18216: teacher-in-prompt recovery of zero-advantage questions, single-turn],
   RIDE [2609.36484], Waypoint-OPD [2610.21601], and the multi-teacher update study
   [2610.02179] — none runs the SFT-warm-start-vs-pure-RL ablation on a multi-turn
   partial-credit agent; the exact 25-turn ablation stays unpublished;
   exp048/exp030 remains the closest evidence.*
   *One-line update (2026-12-29 evening pass): the marginal-value study [2611.07639]
   is the nearest-yet neighbor on the reward-class axis — a pre-registered
   SFT-vs-GRPO marginal-value comparison under a programmatic partial-credit
   verifier (single-turn diagnosis tasks; SFT-dominant in-distribution, RL gains
   only under shift) — but it is not multi-turn, so the exact 25-turn partial-credit
   ablation stays unpublished; exp048/exp030 remains the closest evidence.*
   *One-line update (2026-12-30 overnight pass): the sweeps' two new multi-turn
   GRPO-comparison neighbors — PREVENT [2612.45922, τ²-bench GRPO vs
   hint-branched self-distillation at Qwen3.5-9B; registered by the overnight RL
   pass in agentic-rl-methods.md] and the critique-scale study [2612.45732,
   GRPO vs critique-conditioned self-distillation at Qwen3 8B-32B] — compare
   GRPO against self-distillation variants, not SFT warm starts, so the exact
   25-turn partial-credit ablation stays unpublished; exp048/exp030 remains the
   closest evidence.*
   *One-line update (2026-12-30 midday pass): the two routed leads add
   multi-turn GRPO-comparison datapoints (Agentic-OPD's checkpoint-pool OPD
   over converged GRPO across five agentic domains; FrontierSD's rule-guided
   self-distillation alongside full-trajectory GRPO at Qwen3-1.7B/4B) but
   neither runs an SFT-warm-start-vs-pure-RL ablation — the exact 25-turn
   partial-credit ablation stays unpublished; exp048/exp030 remains the closest
   evidence.*
   *One-line update (2026-12-30 evening pass): Robota-PD [2612.46308] adds a
   pure-RL-vs-privileged-teacher comparison inside a multi-turn agent loop
   (dense reward/advantage shaping from a frozen same-family teacher vs
   RL-only PEAR at matched tasks and compute) but no SFT-warm-start arm, and
   KMed-31B's pipeline SFT-seeds only its rubric branch — the exact 25-turn
   partial-credit ablation stays unpublished; exp048/exp030 remains the closest
   evidence.*
   *One-line update (2026-12-31 overnight pass): the routed lead and the sweep
   finds add OPSD skill-memory internalization, PI-to-self-teachable-rollout
   generation, zero-label self-evolution, and style-matched OPD datapoints —
   none runs an SFT-warm-start-vs-pure-RL ablation on a multi-turn
   partial-credit agent, so the exact 25-turn ablation stays unpublished;
   exp048/exp030 remains the closest evidence.*
   *One-line update (2026-12-31 midday pass): the routed de-zeroing entries
   add GRPO-vs-dense-signal comparisons at zero-variance groups [RSTG
   2608.00782, SKALD 2608.09826, VERPO 2609.06100] but none runs an
   SFT-warm-start arm, so the exact 25-turn partial-credit ablation stays
   unpublished; exp048/exp030 remains the closest evidence.*
   *One-line update (2026-12-31 evening pass): the routed KAT-Coder-V2
   [2603.27703] adds a deployed RL+OPD joint-loss consolidation with
   multi-turn agentic evals held (τ²-Bench Telecom 93.9, Terminal-Bench Hard
   46.8) but no SFT-warm-start arm and no ablation isolating the OPD stage —
   the exact 25-turn partial-credit ablation stays unpublished;
   exp048/exp030 remains the closest evidence.*
   *One-line update (2027-01-01 overnight pass): the three routed leads and
   the two sweep finds are all single-turn evidence (math, procedural
   tasks, dialog, multi-hop QA) — none runs an SFT-warm-start-vs-pure-RL
   ablation on a multi-turn partial-credit agent, so the exact 25-turn
   ablation stays unpublished; exp048/exp030 remains the closest evidence.*
   *One-line update (2027-01-01 midday pass): the routed matched-supervision
   null [2612.43771] is the first *pre-registered* matched-SFT-vs-RL
   contrast at our scale class but single-turn multi-label classification,
   and the routed SWE-Ladder [2610.33667] adds a multi-turn
   privileged-OPSD-vs-GRPO comparison at Qwen3-4B (binary pass@1, no
   SFT-warm-start arm) — the exact 25-turn partial-credit ablation stays
   unpublished; exp048/exp030 remains the closest evidence.*
   *One-line update (2027-01-01 evening pass): ReToolSQL [2608.27796] adds
   a same-paper SFT→RFT-vs-RFT-alone comparison on multi-turn text-to-SQL
   tool trajectories at 31B (SFT on rejection-sampled traces claimed to
   "expand[] the set of solvable questions (raising pass@k coverage on the
   hardest cases)," which RFT then converts to single-pass accuracy;
   74.32 vs 73.66 EX single-run, no variance reporting) — the
   coverage-then-conversion mechanism is carried in kind by the
   solution-shape coverage law [2612.49359] and the regime-routing rule
   [2611.07639], so the exact 25-turn partial-credit ablation stays
   unpublished; exp048/exp030 remains the closest evidence.*
   *One-line update (2027-01-02 overnight pass): the routed Residual
   Advantage [2610.11519] adds an external-teacher advantage-channel arm at
   Qwen3-1.7B/4B-Base (single-turn math; RA+GRPO improves all 24
   comparisons) but no SFT-warm-start arm and no multi-turn partial-credit
   readout — the exact 25-turn partial-credit ablation stays unpublished;
   exp048/exp030 remains the closest evidence.*
- The 2026 OPD survey [arXiv:2604.00626] was verified via abstract but only skimmed; its
  interactive-agent and RL-integration sections could reshape the middle-path options.
  Profile it fully next pass. **Answered by the 2026-12-24 evening pass:** profiled from
  full HTML; now a full entry above. Its agent/RL-integration sections did reshape the
  middle paths — G-OPD's OPD ≡ KL-constrained-RL equivalence, the agentic granularity
  spectrum (TCOD / SOD / MOPD), and the teacher-free cluster (OPSD / SD-ZERO / OPSFT /
  SDFT / PAINT) all entered the synthesis.
- Qwen3's strong-to-weak distillation and long-CoT cold start (the frontier recipe for our
  own model family) is not yet ingested — high priority: it tells us whether Qwen3.5 bases
  were built expecting a warm start. *Routing note (2026-12-24 evening pass):* owned by
  [glm-qwen-recipes.md](glm-qwen-recipes.md), which registers the Qwen3 report and flags
  the strong-to-weak ablation for full-text read (README gap 6). This pass adds the
  distillation-relevant half from the survey: Qwen3 used OPD as a core training ingredient
  [2604.00626], so the base's priors were distilled before we ever trained on them.
- RL-after-distillation is unresolved in this set: DeepSeek's distilled students got no RL
  stage [2501.12948]; whether RL on a distilled small model recovers exploration or
  compounds imitation lock-in [2504.11468] is unknown from what we have read. Directly
  relevant if the constraint is ever revisited. **Partially answered by the 2026-12-24
  evening pass:** 2610.02781 shows RL improving beyond an OPD-style warm start's plateau
  (rubric tasks), 2605.22731 shows OPD from a degraded teacher surpassing it, and 2606.09932
  maps when RL-after-SFT fails (plasticity). Still missing: an exploration-recovery
  measurement on a distilled small model at our scale — exp048 observed the erasure pole on
  one task distribution, not a breadth recovery curve.
- Entropy-preserving objectives beyond DAPO's Clip-Higher (e.g., Clip-Cov/KL-Cov-style
  entropy control) were not covered this pass; candidate for the entropy-decay pain point.
  *Touched from the opposite direction (2026-12-24 evening pass):* OPSA [2608.31046] shows
  entropy-adaptive tail suppression is itself a strong training signal (beats teacher OPD),
  implying part of the 0.46 → 0.31 decay may be useful denoising — strengthens the case for
  the validity-aware-entropy diagnostic before any entropy-preserving fix. Clip-Cov/KL-Cov
  ingestion stays open.
- Nothing found on our specific failure shapes: epoch-timestamp decoding, deterministic
  single-check zero-variance in agent settings, restraint-vs-completion trade-offs. DAPO is
  the nearest proxy for zero-variance; the rest look like genuine gaps — worth a focused
  search on agent-RL failure attribution next pass. *Adjacent evidence added (2026-12-24
  evening pass):* ASTER's interaction collapse [2602.01204] names the
  internal-reasoning-degeneration failure shape in tool-integrated RL — nearest published
  kin to our breadth collapse. Epoch-timestamp decoding and deterministic single-check
  zero-variance remain unclaimed.
- Jump Start's corruption thresholds [2604.02527] are bandit-specific; we have no analogous
  alignment estimate between our synthetic bands and the real benchmark. Methodological
  import candidate: compute task-level alignment scores and check whether never-pass task
  composition correlates with them. *No progress (2026-12-25 overnight pass): targeted
  searches found no published analog of task-level alignment estimation between a synthetic
  training distribution and a real benchmark; Jump Start's threshold logic remains the only
  formal treatment, and the alignment-score import stays ours to construct.* *One-line update
  (2026-12-25 midday pass): the nearest published instrument now exists — DataPrep-Bench's
  DAS [2607.20465] scores candidate training sets by MMD against a domain proxy with r > 0.70
  downstream-utility correlation in three domains — but it is dataset-level data selection,
  not task-level synthetic↔real alignment for agent RL; the import stays ours, now with a
  scorer to adapt.*
- Distilled RL's cross-family case study (a 1.5B student from a different-family teacher,
  per its HTML surfaced in search snippets) is the closest published analog to a GLM-5.3 →
  Qwen3.5-4B teacher-student pairing; full-text read pending. *Advanced (2026-12-24 evening
  pass):* 2604.13016 supplies the conditions (thinking-pattern compatibility; teacher must
  add genuinely new capability) and the recovery recipe (off-policy cold start) for
  cross-family transfer — the full-text read of 2607.17247's case study stays pending.
- *(2026-12-24 evening pass, unresolved)* 2604.14877's abstract states neither model scale
  nor reward shape, and its SFT arm's data provenance is unstated — full text needed before
  its SFT-regression claim is load-bearing for us. **Answered by the 2026-12-25 overnight
  pass:** profiled from full arXiv HTML — see the full-text update in its entry. The
  SFT-regression claim stands (9:1 RL-vs-SFT asymmetry, bootstrap-significant) with boundary
  conditions now explicit: 7B Qwen2.5, 2-hop BM25 retrieval, binary EM reward,
  gold-annotation "teacher" for the SFT arm, LoRA rank 16 in both arms.
- *(2026-12-24 evening pass, unresolved)* Successful-trajectory replay [2611.35529] needs a
  constraint ruling (self-trace replay inside the RL loop: SFT or not?) plus an agentic
  replication at 4B/LoRA before any trial; the in-order-vs-shuffled confound must be
  pre-registered. *Update (2026-12-25 overnight pass):* the agentic replication now exists —
  SPEAR [2509.22601] runs own-success replay + entropy scheduling inside agentic RL
  (ALFWorld/WebShop, +16-21% over GRPO; classic-RL precedent [2603.27515]) — but at unstated
  model scales and short horizons; the ruling itself remains with the human, now with a named
  design to rule on, and the in-order-vs-shuffled confound stays unregistered in any agentic
  setting. *Update (2026-12-25 midday pass):* the ruling now has three separable forms —
  Experience Replay [2604.08706] reuses own rollouts inside the RL objective (off-policy
  correction, entropy-preserving, no supervised loss: constraint-clean efficiency machinery)
  vs SPEAR's SIL buffer (supervised updates on own successes) vs endogenous-forgetting's
  shuffled replay [2611.35529]; the human can rule on replay-as-RL-efficiency separately from
  replay-as-supervision. Agentic/partial-credit evidence for the RL-objective form remains
  untested.
- *(2026-12-24 evening pass, unresolved)* OPSA's entropy-adaptive suppression is single-turn
  math; its effect on multi-turn breadth (our 3.19 → 1.56 channels) is untested and could be
  negative — any trial needs a breadth readout. *Update (2026-12-25 overnight pass):* the
  trial pre-registration now has a published template — EPO [2509.22576] shows entropy
  interventions in 30+-turn agents are phase-dependent (late-stage regularization is
  counterproductive), and RAGEN-2 [2604.06268] shows within-input entropy/read readouts can
  miss input-agnostic template collapse — so an OPSA trial must be phase-gated and carry a
  cross-input (MI-style) distinguishability readout. Direct OPSA-in-agents evidence remains
  absent. *One-line update (2026-12-25 midday pass): AEM [2605.00425] publishes
  supervision-free, response-level entropy modulation for multi-turn agentic RL
  (ALFWorld/WebShop/SWE-bench-Verified, 1.5B-32B) — advantage rescaling for
  exploration-exploitation, not OPSA-style tail suppression, so the suppression-in-agents
  question stays open, now with a granularity rule: agent entropy interventions should read
  and act at response level, not token level.*
- *(2026-12-24 evening pass, unresolved)* The survey's rubric-based black-box corner (ROPD)
  and privileged-context family (OPSD / SDAR / PAINT) put two constraint rulings on the
  table: teacher-authored rubric scoring during training (task validation vs trajectory
  supervision), and privileged context = ground-truth hints vs environment feedback (the
  already-pending hint-authoring ruling). *No movement (2026-12-25 overnight pass): no new
  evidence on either ruling; both stay pending.* (The hint ruling's published shape,
  however, now exists — NuRL's gating design [2509.25666].) *One-line update (2026-12-25
  midday pass): EpiC [2612.40749] supplies the hint ruling's mechanism-side input —
  privileged context (reference solutions or environment feedback) "does not reliably improve
  reasoning," and reflection contrast, not solution content, predicts benefit; a granted hint
  arm should pre-register a reflection-contrast readout alongside NuRL's gating hygiene. The
  rubric-scoring ruling stays pending with no new evidence.* *One-line update (2026-12-26
  midday pass): Jupiter [2612.35406] supplies the rubric-scoring ruling's first self-family
  judge datapoint — a frozen base model rewarding traces for thinking-pattern fidelity during
  teacher training — but trace-level rewards during training remain trajectory supervision;
  both rulings stay pending.*
- *(2026-12-24 evening pass, unresolved)* No published analog of exp048's
  erasure-with-identical-re-convergence; the closest bracket is 2606.09932 (plasticity loss)
  + 2610.02781 (OPD init built upon, not erased). State locality [2605.22731] is the
  discriminator to pre-register if the constraint is ever revisited. *Update (2026-12-25
  overnight pass):* bracketed further, not matched — 2606.09059 (endpoint insensitivity to
  Stage-1 at 7B VLM; entropy regime persists; pass@16 init advantage erased by RL) and
  2602.01058 (stronger SFT can underperform weaker after identical RL) surround our null;
  erasure-with-identical-re-convergence remains unreported anywhere. *Update (2026-12-25
  midday pass): bracketed further and given a mechanism — 2505.11711 shows subnetwork-only RL
  fine-tunes produce "nearly identical" models to full fine-tuning (5-30% parameter update
  sparsity, stable across seeds, data, and algorithms, near-full-rank), and 2509.12235 shows
  RL restoring OOD capability lost during SFT from a bounded checkpoint range
  (singular-vector-rotation mechanism); identical convergence is now a published property of
  RL updates across parameterizations, but warm-start-vs-cold-start identical re-convergence
  remains unreported.* *One-line update (2026-12-25 evening pass): the mechanism now has a
  dynamics-level account — RLVR training evolves along a stable low-dimensional linear drift
  (R² > 0.7, weights and teacher-forced log-probs) because high-variance training signals
  act as a low-pass filter [2601.04537, full entry in lora-peft-for-rl.md], predicting
  init-insensitivity of the RL endpoint; the warm-start-vs-cold-start identical
  re-convergence itself stays unreported.*
  *One-line update (2026-12-26 evening pass): the bracket now has a content-insensitivity
  measurement — post-RL accuracy uncorrelated with SFT accuracy (r ≈ 0) across 361
  corruption configurations, GRPO restoring gold-baseline accuracy at up to 100% corruption
  and minimal form-only traces beating gold-SFT as init [2611.26756]; RL discards warm-start
  content and keeps only form, making exp048's identical re-convergence the predicted
  behavior of content-discarding RL — the warm-start-vs-cold-start identical re-convergence
  itself stays unreported anywhere.*
  *One-line update (2026-12-27 overnight pass): the bracket gains its first controlled
  init-swap — six pretraining-window branches with identical SFT and identical post-training
  end post-SFT-equivalent yet reach different post-training endpoints, with persistence
  selective to final-window content and recency-dependent [2607.25063]; persistence through
  RL is pretraining-grade, so warm-start-vs-cold-start identical re-convergence itself stays
  unreported.*
  *One-line update (2026-12-27 midday pass): the bracket's forgetting measurements gained a
  measurement caveat — storage precision alone moves forgetting by up to 16.3 points on
  average, can exceed the algorithm choice, and "can change the scientific conclusions"
  (bf16 vs fp32 storage under identical compute, full-SFT configs; arXiv:2612.39602,
  surfaced and verified this pass, flagged not entered — SFT-domain);
  warm-start-vs-cold-start identical re-convergence itself stays unreported.*
   *One-line update (2026-12-28 midday pass): the bracket gains its first pro-persistence
   analytic datapoint — in a linear-autoencoder multistage model with noisy stepwise SFT
   labels and sparse episodic RL rewards, SFT initialization shortens the initial RL plateau
   and longer SFT warm starts improve the asymptotic RL endpoint (OLMo-2 1B GSM8K check;
   arXiv:2611.13276), making endpoint-insensitivity [2606.09059] and content-discarding
   [2611.26756] regime-dependent rather than universal claims; warm-start-vs-cold-start
   identical re-convergence itself stays unreported anywhere.*
   *One-line update (2026-12-28 evening pass): the OPD side of the bracket gained its
   first systematic forgetting measurements — students recover >95% of teacher expertise
   and show "no systematic forgetting" across RL and SFT teachers and single/multi-teacher
   setups [2612.13544], while retention is teacher-provenance-dependent (RLVR-teacher
   students retain; SFT-teacher students lose more; OOD distribution change tracks
   forgetting) [2610.25651] — warm-start-vs-cold-start identical re-convergence itself
   stays unreported anywhere.*
   *One-line update (2026-12-29 midday pass): ReAscent [2612.45062] is the nearest new
   neighbour — it re-initializes the student from the original weights each round and
   re-derives behaviour by OPD (inheritance without weight warm-start) — but the
   warm-start-vs-cold-start identical re-convergence itself stays unreported anywhere.*
   *One-line update (2026-12-29 evening pass): the queue's eleven papers add no
   init-swap or re-convergence report (Direct-OPD [2607.05394] transfers shifts
   without weight warm-starts; early experience [2510.08558] claims persistence
   qualitatively), so warm-start-vs-cold-start identical re-convergence stays
   unreported anywhere.*
   *One-line update (2026-12-30 overnight pass): the sweeps add no init-swap or
   re-convergence report either, so warm-start-vs-cold-start identical
   re-convergence stays unreported anywhere.*
   *One-line update (2026-12-30 midday pass): neither routed lead reports an
   init-swap or re-convergence (Agentic-OPD's student initializes from the
   best-validation checkpoint of the same run and is trained forward only), so
   warm-start-vs-cold-start identical re-convergence stays unreported
   anywhere.*
   *One-line update (2026-12-30 evening pass): the evening's entries add no
   init-swap or re-convergence either (Robota-PD's student continues from its
   own RL checkpoint against a frozen same-init teacher; KMed's student starts
   from the same shared init as its specialists), so warm-start-vs-cold-start
   identical re-convergence stays unreported anywhere.*
   *One-line update (2026-12-31 overnight pass): the sweeps and routed leads
   add no init-swap or re-convergence report either (Pedagogical RL's
   self-teachable criterion predicts which warm-start content persists but
   runs no init-swap), so warm-start-vs-cold-start identical re-convergence
   stays unreported anywhere.*
   *One-line update (2026-12-31 midday pass): the sweeps and routed leads
   add no init-swap or re-convergence report either, so
   warm-start-vs-cold-start identical re-convergence stays unreported
   anywhere.*
   *One-line update (2026-12-31 evening pass): the sweeps and the routed
   lead add no init-swap or re-convergence report either (KAT's student
   trains forward from its own unified pipeline only), so
   warm-start-vs-cold-start identical re-convergence stays unreported
   anywhere.*
   *One-line update (2027-01-01 overnight pass): RL Starts before RL
   [2609.28145] compares OPD-init, direct-RL, and SFT-then-RL endpoints
   under shared RL settings but reports no warm-vs-cold identical
   re-convergence, and no other entry this pass reports an init-swap, so
   warm-start-vs-cold-start identical re-convergence stays unreported
   anywhere.*
   *One-line update (2027-01-01 midday pass): neither routed lead reports
   an init-swap or re-convergence (the matched-supervision study compares
   training recipes from a shared start forward; SWE-Ladder's student
   trains forward from the base under one backbone), so
   warm-start-vs-cold-start identical re-convergence stays unreported
   anywhere.*
   *One-line update (2027-01-01 evening pass): this pass's finds add no
   init-swap or re-convergence either (TrustMOPD's student trains forward
   from a shared init under fixed weighting rules; ReToolSQL compares
   SFT-init vs base-init RFT endpoints, not re-convergence), so
   warm-start-vs-cold-start identical re-convergence stays unreported
   anywhere.*
   *One-line update (2027-01-02 overnight pass): the routed lead and the
   sweeps add no init-swap or re-convergence report either, so
   warm-start-vs-cold-start identical re-convergence stays unreported
   anywhere.*
- *(2026-12-25 overnight pass, new)* The T axis of the residue probe is unmeasured: a
  turn-depth PASS@(k,T) sweep (e.g., T ∈ {25, 40, 60}) on the information-bound five
  (vendor_1099, wave_client, xero_quote, financial_ratio, weekly_expense) is the cheapest
  discriminator between turn-budget-limited and information-absent before the hint ruling
  spends anything — directly importable from 2604.14877's ΔT/Δk budget-allocation analysis,
  and coupled to the 22% cap-share reading.
- *(2026-12-25 overnight pass, new)* Transfer unknowns on this pass's entries: NuRL's hint
  hygiene is untested in agentic settings (25-turn, partial credit, environment-embedded
  rules); SPEAR's and EPO's model scales and LoRA compatibility are unstated in their
  abstracts; 2511.16231 and 2606.09059 are single-author and need replication; none of the
  four agent-RL papers (SPEAR, EPO, RAGEN-2, NuRL) touches 4B/LoRA/partial-credit scale.
- *(2026-12-25 overnight pass, new)* Adapter averaging's granted form needs a local
  decision: the published merging evidence [2606.18521, 2612.03299] covers cross-expert
  full-parameter merging of RLVR models; same-run LoRA-checkpoint averaging (our actual
  ask) is untested — the curriculum note's checkpoint interpolation datapoint [2608.29188]
  stays the nearest evidence, and the paired nine-block regression gate is the local
  safeguard either way.
- *(2026-12-25 midday pass, new)* The teacher-free reduction of hindsight credit is untested:
  HI-OPD's turn-level hindsight credit [2612.37194] and CD-OPD's causal-step locator
  [2612.08461] both derive credit from complete-trajectory/outcome information, but both pay
  with teacher tokens; combining hindsight-style credit with feedback-only conditioning
  (SELF's axis [2610.11384]) is unpublished — the sharpest open design point for a
  constraint-legal carrier-task mechanism. *One-line update (2026-12-25 evening pass): both
  halves are now published separately — TriGRPO [2611.02706] does teacher-free hindsight
  credit over rollout trees in agentic RL, and HSL [2607.04235] does hindsight supervision
  from self-traces (SFT-form, via an auxiliary relabeler) — but the feedback-conditioned
  combination stays unpublished; the sharpest open design point now has published
  ingredients.* *Update (2026-12-26 overnight pass): published — HINT [2606.11559] is the
  combination itself (policy-self reflector → turn-level diagnoses → EMA self-teacher; defined
  at G=1; Qwen3-4B on τ-bench), and GRSD [2607.28076] adds the sign-preserving
  advantage-modulation form; what stays open is the 4B/LoRA/partial-credit/25-turn replication
  and the two constraint rulings (privileged-context self-teaching; a stronger-model judge
  scoring reflections during training).*
- *(2026-12-25 midday pass, new)* Transfer unknowns on this pass's entries: SELF is 8B
  full-parameter with binary success metrics; HI-OPD's teacher is a 30B; AEM, AutoTool, and
  Tailor leave LoRA compatibility unstated; CD-OPD and EpiC are single-turn math/code;
  Experience Replay reports no agentic evidence; none of the eleven touches
  4B/LoRA/partial-credit scale. *One-line update (2026-12-25 evening pass): the first
  4B/LoRA multi-turn tool-agent datapoint now exists [2612.19153] — VLM medical domain,
  seven turns, AP metrics, single-author, with the RL-vs-SFT tool-benefit gap unstable
  across replicate runs; SCOUT-OPD [2612.21617] adds a Qwen3-4B student datapoint but
  single-turn math with an 8B teacher; 4B/LoRA/partial-credit at 25 turns remains
  measured nowhere.* *One-line update (2026-12-26 overnight pass): HINT [2606.11559] adds the
  missing Qwen3-4B multi-turn self-distillation datapoint — full-parameter, binary rewards,
  ~10-15 turns, small self-flagged GRPO margin, mean@4 eval — and GRSD [2607.28076] covers
  1.7B-7B full-parameter; 4B/LoRA/partial-credit at 25 turns remains measured nowhere.*
- *(2026-12-25 midday pass, new)* AutoTool's warm-up-vs-no-warm-up ablation is absent from
  its abstract — whether its difficulty-perception warm-up genuinely aids the RL stage or is
  removable scaffolding is unverified; flagged before any #E077/#E080 design cites it.
- *(2026-12-25 evening pass, new)* WorldOPD [2612.33946] puts a third constraint-ruling axis
  on the table beside rubric-scoring and privileged context: teacher-simulated environment
  responses (world-authoring vs trajectory supervision). Our synthetic pipeline — teacher
  authors tasks, an executable environment responds — is the already-legal half of the same
  axis; whether a teacher-as-simulator response channel could substitute for an executable
  environment at 25 turns is untested. The OPSD primary [2601.18734] is now fetched, so the
  privileged-context ruling (the granted hint arm as "OPSD minus the token-level loss") no
  longer depends on survey-reported claims.
- *(2026-12-25 evening pass, new)* The granted hint arm gained its first published in-agent
  harm datapoint: answer-turn privileged self-distillation "curtailed search and reversed
  the tool benefit" in a 4B multi-turn tool agent [2612.19153] — hint-induced reflection
  must not curtail search, so #E081's breadth readout is now literature-warned, not just
  locally prudent. *One-line update (2026-12-26 overnight pass): a second in-agent harm
  mechanism is now published — demonstration-conditioned self-teaching trained below base at
  both 4B and 30B [2606.11559] — so #E081's no-action-content rule is literature-warned from
  both sides (search curtailment [2612.19153]; demonstration copying).*
- *(2026-12-26 overnight pass, new)* Reference-mined via HINT/GRSD but unfetched, candidates
  for the next pass: ReSD [2605.12741] (reflection-enhanced self-distillation for
  rare-success-rich-feedback settings — names our never-pass shape), OPID [2606.26790]
  (on-policy skill distillation with a stronger-model hindsight analyzer — the arm GRSD's
  ablation beats), Skill-SD [2604.10674], SD-Zero [2604.12002] (self-revision turning binary
  rewards into dense supervision), RLSD [2604.03128] (self-distilled RLVR, a GRSD baseline).
  Fetch before citing. *Update (2026-12-26 midday pass): all five fetched and verified —
  registered as full entries above; the stronger-model-analyzer reading of OPID/Skill-SD
  stayed an abstract-level flag (neither abstract states who extracts the skills). The
  queued-leads queue is empty.*
- *(2026-12-26 midday pass, new)* Transfer unknowns on this pass's eight entries: ReSD and
  RLSD are "work in progress" with domains/scales unstated; SD-Zero is single-turn math/code
  at binary rewards; Skill-SD, OPID, and ReSD leave who generates reflections/skills and LoRA
  compatibility unstated; Jupiter and the initialization study are math reasoning only; none
  of the eight touches 4B/LoRA/partial-credit/25-turn — the local replication gap is
  unchanged. The thinking-collapse finding [2612.17319] converts into a pre-registration duty
  for any middle-path trial: an effort-matching readout on the hard band (collapse "cuts most
  where the model reasoned longest before training"), beside the breadth and cross-input
  readouts already registered [2604.06268, 2612.19153].

- *(2026-12-26 evening pass, new)* Transfer unknowns on this pass's four entries: the
  reality check [2610.19789] leaves its ten-method list, three model sizes, and LoRA status
  unstated in the abstract — which of this note's entries were re-graded must come from the
  full text before any GRPO-margin claim above is discounted (full-text read queued for the
  next pass); DART-SD [2608.18524] reports no numbers and leaves benchmarks, scales, LoRA,
  and reward shape unstated; PROOF-Gen [2608.23911] has no RL arm; RL-restores [2611.26756]
  is GSM8K single-turn math with model family/scale unstated. None of the four touches
  4B/LoRA/partial-credit/25-turn — the local replication gap is unchanged.
- *(2026-12-26 evening pass, new)* PROOF-Gen's legal half is authoring-side: per-scenario
  reflection on generation failures, with corrective guidance stripped before use,
  transposes to synthetic task authoring (a stronger model reflecting on why its authored
  task failed validation, then revising) — author/validate/filter territory that routes to
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md) next pass; the
  distillation-side reading registered here stays teacher-token SFT.
- *(2026-12-26 evening pass, new)* Fresh-postings search (third batch) surfaced only
  already-registered papers (WorldOPD [2612.33946], PASS@(k,T) [2604.14877]) — dated null
  for December-fresh postings beyond the four registered.

- *(2026-12-27 overnight pass, new)* Transfer unknowns on this pass's three entries:
  TreeOPSD [2610.23181] is full-parameter at 30B-A3B with a single-benchmark GRPO margin
  (the common-basis bar [2610.19789] applies); PIVOT [2609.35303] is VLM 2B-3B over
  embodied/puzzle benchmarks with an SFT+GRPO baseline, and its detached-teacher privileged
  context is self-trajectory diagnostics — the collapse-trigger class [2612.17319] — so any
  derived trial inherits the effort-matching pre-registration duty; the final-window study
  [2607.25063] measures refusal alignment with model scale unstated. None of the three
  touches 4B/LoRA/partial-credit/25-turn — the local replication gap is unchanged, and the
  reality check's [2610.19789] full-text method list stays queued.

- *(2026-12-27 midday pass, new)* The queued reality-check full-text read [2610.19789] is
  blocked, not forgotten: arXiv serves no HTML for v1 ("HTML is not available for the
  source") and the PDF yields no extractable text to this pipeline, so the ten-method list,
  model sizes, and LoRA status stay unread — every GRPO-margin claim above keeps the
  single-benchmark caveat until a readable source appears.
  *One-line update (2026-12-28 midday pass): re-fetched this pass — still no HTML for v1
  and no v2 has appeared; the ten-method list, model sizes, and LoRA status stay unread,
  and the single-benchmark caveat stands.*
  *One-line update (2026-12-29 overnight pass): re-fetched this pass — still v1 only
  with no HTML (the abstract's "all eleven trained methods" reads as the ten methods
  plus GRPO itself); the method list, model sizes, and LoRA status stay unread, and the
  single-benchmark caveat stands.*
   *One-line update (2026-12-29 midday pass): re-fetched this pass — still v1 with no
   HTML (the direct HTML route 404s); the method list, model sizes, and LoRA status stay
   unread, and the single-benchmark caveat stands.*
   *One-line update (2026-12-29 evening pass): re-fetched this pass — still v1 with
   no HTML; the abstract's "all eleven trained methods" phrasing is confirmed by the
   re-fetch, but the method list, model sizes, and LoRA status stay unread, and the
   single-benchmark caveat stands.*
   *One-line update (2026-12-30 overnight pass): re-fetched this pass — still v1
   with no HTML (the page offers PDF and TeX source only); the method list, model
   sizes, and LoRA status stay unread, and the single-benchmark caveat stands.*
   *One-line update (2026-12-30 midday pass): re-fetched this pass — still v1
   with no HTML; the method list, model sizes, and LoRA status stay unread,
   and the single-benchmark caveat stands.*
   *One-line update (2026-12-30 evening pass): re-fetched this pass — still
   v1, no HTML (PDF and TeX source only); the method list, model sizes, and
   LoRA status stay unread, and the single-benchmark caveat stands.*
   *One-line update (2026-12-31 overnight pass): re-fetched this pass —
   still v1, no HTML (PDF and TeX source only); the method list, model
   sizes, and LoRA status stay unread, and the single-benchmark caveat
   stands.*
   *One-line update (2026-12-31 midday pass): re-fetched this pass —
   still v1, no HTML (PDF and TeX source only); the method list, model
   sizes, and LoRA status stay unread, and the single-benchmark caveat
   stands.*
   *One-line update (2026-12-31 evening pass): re-fetched this pass —
   still v1, no HTML (PDF and TeX source only); the method list, model
   sizes, and LoRA status stay unread, and the single-benchmark caveat
   stands.*
   *One-line update (2027-01-01 overnight pass): re-fetched this pass —
   still v1, no HTML (PDF and TeX source only); the method list, model
   sizes, and LoRA status stay unread, and the single-benchmark caveat
   stands.*
   *One-line update (2027-01-01 midday pass): re-fetched this pass —
   still v1, no HTML (PDF and TeX source only); the method list, model
   sizes, and LoRA status stay unread, and the single-benchmark caveat
   stands.*
   *One-line update (2027-01-01 evening pass): advanced from the paper's
   own released codebase — the official repository
   (github.com/aim-uofa/Self-Distillation-AgentRL, fetched this pass; its
   citation block names eprint 2610.19789) lists the ten methods (GRPO+OPSD,
   SDAR, Skill-SD, RLSD, OCSD, OVCSD, AgentOPSD, ADRS, ICSD, PCSD against
   a GRPO baseline) and the three model sizes (Qwen3.5-2B/4B/9B) over
   ALFWorld/ScienceWorld/Search-QA/WebShop at 100 training steps and eight
   rollout seeds — so four of this note's full entries (SDAR, Skill-SD,
   RLSD, ICSD) are among the re-graded set, at our model family including
   4B; LoRA status stays unstated in the repository (full-parameter FSDP
   commands), and the arXiv text itself stays unread (still v1, no HTML),
   so the caveat is now per-method and pending the paper text.*
   *One-line update (2027-01-02 overnight pass): re-fetched this pass —
   still v1 with no HTML (PDF and TeX source only); the repository-read
   method list and model sizes logged 2027-01-01 stand, and the per-method
   single-benchmark caveat stands.*

- *(2026-12-27 midday pass, new)* The routed OpenThoughts-Agent training half
  [arXiv:2606.24855] was evaluated and is not re-entered here: its training is terminal SFT
  of Qwen3-32B on 100K curated examples (44.8% average across seven agentic benchmarks) with
  no RL stage, no warm-start-vs-RL ablation, and no init-swap — the curation findings that
  drive the gains are registered in
  [synthetic-data-and-environments.md](synthetic-data-and-environments.md) (compact,
  2026-12-27 morning pass), and the training half offers this note only a 32B full-parameter
  SFT-only calibration point. Cross-referenced, not duplicated.

- *(2026-12-27 midday pass, new)* Transfer unknowns on this pass's seven entries: E2L's
  abstract states no scale, benchmarks, or agentic setting; VIVID leaves scale, benchmarks,
  LoRA, and the judge's identity unstated and reports no numbers; CoSD is conversational
  production feedback with unnamed backbones; FINALE is full-parameter 27B-35B web-dev with
  no RL arm; CAFT's students are Nemotron 3 / Gemma 4 (not our family) with the RL warm-start
  read at unstated scale; GAPD is KBQA and APEX math, both with LoRA unstated. None of the
  seven touches 4B/LoRA/partial-credit/25-turn — the local replication gap is unchanged.

- *(2026-12-27 evening pass, new)* Transfer unknowns on this pass's four entries: SAFER's
  domains, scales, and model family are unnamed in the abstract; MinCPSD's black-box
  teacher is unnamed and the evidence is competition math read at pass@4; CoCo-Alpha is
  single-market alpha-mining with no ablation isolating the OPSD channel from the skill
  channel; the gradient analysis is teacher-based single-turn math/code/function-calling
  with scales unnamed. MinCPSD and CoCo-Alpha are Qwen3-4B full-parameter, but none of the
  four is at LoRA/partial-credit/25-turn — the local replication gap is unchanged.

- *(2026-12-27 evening pass, new)* Two swept leads routed onward rather than entered:
  SkipStop [2612.25461] is a frozen-self, verifier-free stopping-time self-distillation
  for thinking budgets — EpiC's frozen-self two-context contrast [2612.40749] applied to
  whether and how long to think ("thinking that leaves its answer distribution unchanged
  cannot change its expected accuracy"), with >20% thinking-token savings in multi-turn
  code and tool use within 3 points of thinking mode. Its application angle belongs to the
  thinking-budget cluster in [reasoning-models-and-rl.md](reasoning-models-and-rl.md)
  (beside RACE [2610.12061]); its answer-settling criterion is flagged here as an
  effort-matching readout for any middle-path trial. Teaching through Trajectories
  [2612.10449] (teacher-based OPD trajectory shaping) shows "cue-conditioned supervision
  can reinforce student behavior without the cue" — the internalization mechanism the
  granted hint arm (#E081) needs — flagged for the hint-arm design; not entered
  (teacher-based, math/visual reasoning).

- *(2026-12-28 overnight pass, new)* Transfer unknowns on this pass's two entries: the
  pass@k theory [2612.33415] is theory-plus-synthetic/LLM evidence with no agentic,
  multi-turn, partial-credit, or LoRA data, and its suppression mechanism is established
  for teacher-based OPD — whether a self-teacher (a conditioned copy) suppresses
  hard-prompt successes the same way is exactly the untested middle-path question its
  readout duty covers; PREACT [2612.38783] reports no numbers and leaves model scales,
  LoRA status, and reward shape unstated. Neither touches 4B/LoRA/partial-credit/25-turn
  — the local replication gap is unchanged, and the ninth pass's three opens stay open
  (the ablation, the identical-re-convergence report, the reality-check full text).

- *(2026-12-28 midday pass, new)* Transfer unknowns on this pass's three entries: PreSO's
  hint author is unstated in the abstract (ground-truth-derived hints are the family
  default) and its evidence is single-turn competition math at Qwen3-1.7B/4B/8B with LoRA
  unstated; PR-OPD's two backbones, LoRA status, and reward shape are unstated (binary
  success metrics) and its margins face the reality-check bar [2610.19789]; the multistage
  theory [2611.13276] is a linear-autoencoder model with a single OLMo-2 1B GSM8K check.
  None of the three touches 4B/LoRA/partial-credit/25-turn — the local replication gap is
  unchanged, and the ninth pass's three opens stay open.

- *(2026-12-28 evening pass, new)* Transfer unknowns on this pass's nine entries: MOPD
  [2606.30406] is 30B-A3B full-parameter with an SFT-initialised student and domain
  teachers (math / instruction following / SWE, single-turn); OPDArena [2610.25651] names
  five models but measures math learning + general retention, single-turn; the recovery
  study [2612.13544] is reasoning domains with parameterization unstated; the manifold
  study [2612.11322] measures output-distribution fit, not task success (math/code); GMOPD
  [2612.32062], Depth-MOPD [2612.28238], and the benchmark [2612.36522] leave scales/LoRA
  unstated in their abstracts; SPOD [2610.25034] is single-teacher with binary episode
  success; Merge-Guided MOPD [2612.28478] reaches Qwen3-4B but on single-turn domain
  specialists. None touches LoRA/partial-credit/25-turn, and the benchmark's own warning —
  "severe degradation on multi-turn agentic tasks" [2612.36522] — makes the paired
  nine-block the mandatory readout for any local adoption; the local replication gap is
  unchanged.

- *(2026-12-28 evening pass, new)* The loop question's residuals stay open beside its
  answers (full decomposition in the Loop question section): every published multi-teacher
  instance specialises teachers by domain/task family — no published instance distils
  same-domain RL siblings each holding a DISCRETE mode (our parents' configuration);
  overlapping-state disagreement (two parents both holding modes for one task) has no
  published resolution beyond routing/gating/fusion, with theory only for the pooled case
  [2612.40580, no LM training results]; and no student-as-MoE-over-teachers form exists
  (GMOPD's rank gate is the nearest). The OPD-3T design now has published components for
  every mechanism choice and stays first-of-kind on the composition.
  *One-line update (2026-12-29 midday pass): the overlapping-state residual gained its
  first measured optimizer-side mechanism — Adam's first-moment smoothing collapses
  differences between averaging rules to 0.96 cosine despite raw-gradient differences
  [2610.02179] — and the parent-stability gate [2610.21601] supplies a per-position
  suppression rule for it, but no published form fuses overlapping-state teacher
  signals (routing/gating/fusion remain the menu; pooled-KL theory [2612.40580] stays
  theory-only), and discrete-mode same-domain parents stay untested.*

- *(2026-12-28 evening pass, new)* Dated nulls: the warm-start × RL sweep surfaced only
  already-registered papers (PATH-GRPO [2612.32529], CAFT [2610.19367], OPD Before RL
  [2610.02781], GAPD [2605.29584]); the MoE × distillation × policy sweep surfaced only
  recipe reports and off-domain hits; the teacher-disagreement sweep's one on-lens find
  (SPOD [2610.25034]) was registered and the rest were off-lens or already registered.

- *(2026-12-29 overnight pass, new)* Transfer unknowns on this pass's eight entries:
  OPHD is Qwen3-8B with parameterization unstated and τ²-bench binary success; the
  advantage-signs study leaves scales, domains, and LoRA unstated; FS-OPSD is single-turn
  math on thinking models with scales unstated; the KL-clipping study is single-author
  single-turn competition math at Qwen3-1.7B/4B LoRA; LiveOPD leaves scales and families
  unstated; ModuleFit merges full-parameter SFT-style experts at 9B (not RLVR LoRA
  adapters); MemDist is 9B-35B full-parameter with binary success metrics; Sharpen-OPSD
  is single-turn math on Base checkpoints (183 problems, OPPD baseline unregistered).
  None touches 4B/LoRA/partial-credit/25-turn — the local replication gap is unchanged,
  and the ninth pass's three opens stay open (the ablation, the identical-re-convergence
  report, the reality-check full text).

- *(2026-12-29 overnight pass, new)* Dated null: the warm-start × RL sweep surfaced only
  already-registered papers (PATH-GRPO [2612.32529], CAFT [2610.19367], OPD Before RL
  [2610.02781], GAPD [2605.29584]) and off-lens hits (SIEVE [2612.39601], GenEAES
  [2612.33064], DStreamer [2612.04814], CasePlay [2610.24952], Abstract-CoT [2604.22709],
  GeoSVG-RL [2605.25447], plus pre-2025 dialogue/translation hits) — no fresh
  warm-start/erasure material in the stratum.

- *(2026-12-29 midday pass, new)* Transfer unknowns on this pass's ten entries:
  ReAscent's model family/scale is unstated and its domains are math/code/QA; COGENT's
  student/generator scales are unstated (single-turn reasoning benchmarks); EvoMap's
  Gene are eval-time context authored from a frontier-model source (both halves
  off-constraint for us); Tool Marks is audit-only; the multi-teacher update study is
  1.7B/3B single-turn; Waypoint-OPD's teachers are Qwen3-4B but its students are
  8B-30B (cross-scale, not same-base); RIDE and ZPPO leave LoRA unstated (ZPPO is
  single-turn VLM QA); SelfSCRIBE is code-only; SparseOPD is serving-efficiency
  recovery, not agent RL. None of the ten touches 4B/LoRA/partial-credit/25-turn —
  the local replication gap is unchanged, and the ninth pass's three opens stay open.

- *(2026-12-29 midday pass, new)* The broadened API sweeps surfaced an August-October
  stratum of on-lens papers below the top-25-descending horizon the prior daily sweeps
  evaluated; six were fetched and registered above, and the following remain unfetched —
  queued for the next pass, fetch before citing: "Why On-Policy Distillation Sometimes
  Fails: Vanishing Learning Signals" [2610.11247], RetireOPD [2609.20784, self-retiring
  agentic OPD], "Capable Teacher, Myopic Scorer" [2610.28586, reward-free teacher
  repair for agentic OPD], the critique-conditioned privileged scorer [2610.13744 —
  bears on the rubric-scoring ruling], EDGE [2608.21946, experience-distillation for
  guided exploration], "Trust Is Not Enough" [2608.14945, influence calibration for
  agentic OPSD], OmniOPD [2606.01476, logit-free OPD via speculative verification],
  weak-to-strong OPD [2607.05394], negative self-distillation [2609.11699], "Does
  self-distillation improve reasoning?" [2610.18613], and "Let's Fail Step by Step"
  [2612.15491, contrastive distillation with reliable worse teachers].
  *Update (2026-12-29 evening pass): all eleven fetched, verified against their
  arXiv abstract pages, and registered as full entries above — the queue is
  empty.*

- *(2026-12-29 midday pass, new)* Dated null: the warm-start × RL sweep surfaced only
  already-registered papers (PATH-GRPO [2612.32529], CAFT [2610.19367], PR-OPD
  [2609.36642], the multistage theory [2611.13276]) and off-lens hits (SIEVE
  [2612.39601], GenEAES [2612.33064], CasePlay [2610.24952], plus pre-2025 and
  non-LLM hits) — no fresh warm-start/erasure material in the stratum.

- *(2026-12-29 evening pass, new)* Transfer unknowns on this pass's thirteen
  entries: the marginal-value study [2611.07639] is single-turn diagnosis under a
  pc verifier with an unnamed mid-tier base at one pre-registered GRPO scale;
  early experience [2510.08558] leaves its eight environments, model families,
  and scales unnamed in the abstract and trains SFT-form on own data; Direct-OPD
  [2607.05394] is math-only with the direction weak→strong (not same-scale
  siblings); RetireOPD [2609.20784] is Qwen2.5 full-parameter at short horizons
  and trains its teacher with environment rewards (our parents are frozen);
  OmniOPD [2606.01476] is math with banned black-box-teacher arms and Monte Carlo
  rollout machinery; R2S [2610.28586] leaves environments/scales unnamed and
  repairs a teacher we would keep frozen; the critique-conditioned scorer
  [2610.13744] is a single-turn workshop paper; ICSD [2608.14945] is
  short-horizon binary-reward under GRPO/GiGPO; the vanishing-signals study
  [2610.11247] is a 50-page single-group code/math paper with its representation
  hypothesis self-flagged untested; the SDPO/OPSD audit [2610.18613] is
  single-turn across its four task families; EDGE [2608.21946] leaves scales
  unstated with binary rewards; NSD [2609.11699] reports no numbers; the
  contrastive worse-teachers paper [2612.15491] is "work in progress." None of
  the thirteen touches 4B/LoRA/partial-credit/25-turn — the local replication
  gap is unchanged, and the ninth pass's three opens stay open.

- *(2026-12-29 evening pass, new)* Dated null: the one honest fresh-postings sweep
  (arXiv API, self-distillation/on-policy-distillation, descending) returned only
  already-registered papers (SparseOPD, ReAscent, ModuleFit, GoodRUA, the
  advantage-signs study, MemDist, CroTab, LiveOPD, RICA, FS-OPSD, the KL-clipping
  study) and off-lens hits (video embeddings, NMR chemistry, robot world models,
  VLM hallucination, visual grounding, audiovisual generation, diffusion policies).
  Judged out from the sweep: the Speed-Accuracy-Diversity trilemma [2612.41707 —
  diffusion LMs; its "unregularized RL and entropy-penalized self-distillation
  raise single-shot Pass@1 by pruning diversity" is the amplification account's
  dLLM datapoint, off-architecture for us and carried in kind by the leash
  [2507.14843], pass@k inversion (arXiv:2607.20543), and the OPD theory
  [2612.33415]] and SVG-OPD [2612.42597 — VLM hallucination domain; its
  self-verification-as-privileged-context shape is carried in kind by EpiC/HINT/
  MinCPSD].

- *(2026-12-30 overnight pass, new)* The queued prompt-vs-weights internalization
  lead — Keepace.ai 1.5 [2612.46160, routed by the 2026-12-29 night
  prompt-optimization pass] — is fetched and judged out as evidence, with the
  constraint ruling recorded: its internalization step is OPSD's
  privileged-context form verbatim ("internalize the guidelines by on-policy
  self-distillation, in which the model reading the guidelines teaches itself to
  write without them" — teacher = guideline-conditioned self, student =
  unconditioned, guidelines stripped at eval: 74.2% QC-pass without vs 76.5%
  with), which is exactly the token-level loss the granted hint arm's contract
  omits ("OPSD minus the token-level loss" [2601.18734]) — so it falls under the
  pending privileged-context ruling, not the granted hint ruling, and stays
  constraint-illegal as a recipe. Judged out as evidence: industry product tech
  report (sports/health domain; a three-step pipeline — repair instruction
  following, strengthen capabilities, internalize — with no isolated ablation;
  production before/after on 160 real requests; no seeds, CIs, or protocol in
  the abstract). Its prompt-vs-weights split and its "domain training wears
  instruction following away" anecdote are carried in kind by the IPD
  [2612.10844] and eXTC [2605.29076] compacts and the capability-drift entries
  in [prompt-optimization.md](prompt-optimization.md). No full entry.

- *(2026-12-30 overnight pass, new)* Transfer unknowns on this pass's one entry:
  the critique-scale study [2612.45732] is a single-seed workshop paper (8 pages)
  whose authors self-flag both open questions ("whether this pattern generalizes
  across training runs and transfers to real human-AI interactions remains
  open"); its environment is emotional-support dialog against a
  persona-conditioned user simulator, not a verifiable-reward tool agent; no
  LoRA, no partial credit, and its smallest tier is 8B — 2× our student. The
  pass's entries do not touch 4B/LoRA/partial-credit/25-turn — the local
  replication gap is unchanged, and the ninth pass's three opens stay open.

- *(2026-12-30 overnight pass, new)* Dated nulls: the warm-start × RL sweep
  surfaced only already-registered papers (PATH-GRPO [2612.32529], CAFT
  [2610.19367], GAPD [2605.29584]) and off-lens or pre-2025 hits (SIEVE
  [2612.39601], GenEAES [2612.33064], DStreamer [2612.04814], CasePlay
  [2610.24952], GeoSVG-RL [2605.25447], Abstract-CoT [2604.22709]); the
  on-policy-distillation sweep's December 28-29 stratum holds no multi-teacher
  or OPD-3T-relevant material — its new hits were judged out as off-lens (CGPL
  [2612.46251 — robotics: coding agents construct programmatic teachers from
  privileged simulator states and iteratively revise them against student
  failures, the teacher-repair axis already carried in kind by R2S [2610.28586]
  and CD-OPD [2612.08461]]; Lightning Vision [2612.46155 — a VLM
  accuracy-efficiency OPD recipe; its one transferable finding, that pre/post
  post-training pairs as OPD supervision "mostly reflect changes in textual
  reasoning and often fail to improve visual performance," is a capability-axis
  caution for the Direct-OPD shift-signal family [2607.05394], flagged not
  entered]; NextUpdate [2612.45686 — cross-accelerator preemption-recovery
  scheduling, infrastructure]; Tiny Chess Networks [2612.45989]); and the
  self-distillation sweep's ReKey [2612.45908 — video-generation keyframe
  reflection training a frozen-teacher QAE-privileged-context reflection agent
  at Qwen3.5] is off-domain with its mechanism carried in kind by EpiC/MinCPSD
  [2612.40749, 2612.17933]. PREVENT [2612.45922] — the self-distillation
  sweep's other on-lens hit, a τ²-bench branch-hint self-distillation result at
  Qwen3.5-9B — was registered concurrently by the 2026-12-30 overnight RL pass
  ([agentic-rl-methods.md](agentic-rl-methods.md), which states its
  hint-guided-self-distillation half's constraint split — "the banned OPSD pole
  as published"); cross-referenced, not re-entered.

*(2026-12-30 midday pass, new)* The routed Agentic-OPD lead [2611.12799] is
delivered and its mining mechanics folded into the OPD-3T design menu (entry +
synthesis above): HCN's weighted-coverage scheduling is the owner-map refresh
rule; LAD's three-level filter composes the erosion guards; the both-zero
problem exclusion is the never-pass routing boundary to pre-register.
Residuals for OPD-3T: the published pool is same-run checkpoints (ours spans
arms/runs of one lineage), the loss is top-k KL without the verifier-shaped or
shift-log-ratio forms, and no LoRA/GRPO/partial-credit instance exists — the
design stays first-of-kind on the composition.

*(2026-12-30 midday pass, new)* The routed FrontierSD lead [2611.40408] is
delivered (entry above); its externally-labeled initialization is the banned
pole and its hindsight-rule conditioned distillation sits in the pending
privileged-context ruling class — the transferable halves are the
frontier-position selectors (entropy recall, action-support comparison) and
the rule-influence scope control, both computable on our own traces before any
arm is funded.

*(2026-12-30 midday pass, new)* Transfer unknowns on this pass's two entries:
Agentic-OPD is full-parameter (one node, 8×A800; LoRA unstated) with
binary/exact-match rewards over 4-50-turn horizons, its teacher pool is
single-run, and its frontier-reference row is protocol-fit (the authors state
they "do not rank Agentic-OPD against them"); FrontierSD is
WebShop/ALFWorld/MiniHack at binary success with single-turn-per-rule
granularity and a labeled-example cold start. Neither touches
4B/LoRA/partial-credit/25-turn — the local replication gap is unchanged, and
the ninth pass's three opens stay open.

*(2026-12-30 midday pass, new)* Dated nulls: the web-search bridge was
rate-limited (429) again; the arXiv API sweeps (on-policy distillation, all
categories; self-distillation × cs.CL; checkpoint × GRPO; multi-teacher ×
distillation) surfaced only already-registered, cross-registered, or off-lens
entries — SwitchPoint [2612.44306, agentic-rl-methods], One Model Two Verdicts
[2612.19439, benchmarks], STIR [2612.26329, tools], Gradient Eligibility
[2612.09666, curriculum], CGPL [2612.46251, judged out overnight], RPDrive and
RITE (driving / robot perception), the molecular property-prediction
distiller, AMScale-D (advertising KD report), and EvoDRL [2612.24603 —
black-box external teachers into a 0.8B recommendation student: banned
teacher class, off-lens domain; its explicit-routing-fails ablation (−1.55 pp)
is single-turn recommendation under hard pseudo-labels, not multi-teacher OPD
from RL parents, so it does not bear on MOPD's route-never-pool]. No fresh
OPD-3T, checkpoint-pool, or warm-start material in the stratum.

*(2026-12-30 evening pass, new)* The routed Robota-PD lead [2612.46308, left
by the midday architectures pass in reasoning-models-and-rl.md with the
routing note that "the load-bearing mechanism is the privileged-advantage
channel (OPHD's verifier-shaped-mode family, which needs the standing
ruling)"] is delivered (entry above): the channel law is the granted hint
arm's contract published inside pure RL, and the standing ruling it needs is
the rubric/privileged-scoring one — a frozen same-family teacher scoring
during training. Its Trajectory reward is the all-fail-band shaping form for
the teacher-solvable subset of the never-pass pool (both-fail tasks stay
excluded, Agentic-OPD's both-zero rule [2611.12799] from the advantage side),
and its Boost is the erosion guard for the champion-beats-parent cells. None
of it is adoptable without the ruling; the readouts (score-centering
staleness correction; success-outranks-brevity ordering) are config-level
either way.

*(2026-12-30 evening pass, new)* The routed KMed-31B lead [2611.28719, left
by the midday frontier pass in glm-qwen-recipes.md as "a medical MOPD² recipe
whose second base is Qwen3.8-27B; distillation-note territory if any"] is
delivered (entry above), with OPD² [2607.15161] — its delta-signal primary,
reference-mined from the fetched full text and previously unregistered —
fetched, verified, and entered alongside. MOPD²'s composition (per-category
routing × per-teacher delta) publishes the loss-form choice the OPD-3T menu
had named from parts; the open cells stay ours: LoRA, a GRPO backbone,
partial-credit multi-turn at 4B, and overlapping-state composition beyond
routing (each published state sees exactly one teacher).

*(2026-12-30 evening pass, new)* Transfer unknowns on this pass's three
entries: Robota-PD is Qwen3.8-27B full-parameter robotics with a binary task
reward plus object-motion shaping (model sizes stated only in the full text);
KMed-31B is 31B/27B full-parameter medical with rubric-judged and
answer-matching rewards, single-turn RL stages, and MOPD² at 100 steps (KL
5e-4, IS ratio 2, rollout temperature 1.2); OPD² is single-turn
math/science/code with scales unnamed in the abstract and its full text
unread. None of the three touches 4B/LoRA/partial-credit/25-turn — the local
replication gap is unchanged, and the ninth pass's three opens stay open.

*(2026-12-30 evening pass, new)* Dated nulls: the web-search bridge was
rate-limited (429) again; the arXiv API sweeps (on-policy distillation, all
categories, descending; self-distillation × cs.CL; multi-teacher ×
distillation) surfaced only already-registered, cross-registered, or
judged-out entries. The multi-teacher sweep re-surfaced Sumeru-4B [2612.22238,
v2 — registered in kind as a small-model-capacity one-liner: its
entropy-regularized-OPD repair and banned pipeline are carried there, and its
strength-matched MOPD prompt pairing is carried by MOPD's routing default
[2606.30406]] and FORTE [2612.41916 — the molecular property-prediction
distiller the midday pass judged out; its task-gradient-admissibility routing
with a null abstain route is EpiC/E2L's alignment criterion
[2612.40749, 2611.32390] at multi-teacher granularity, off-lens domain],
beside RPDrive [2612.42345], AMScale-D [2612.41739], EvoDRL [2612.24603],
FeatMode [2612.26988], CoTAG [2612.20154], CARE-OPD [2612.16783], and
WeMM-Embedding [2612.15097] (all previously excluded or off-lens); the
self-distillation sweep's one new-but-off-lens hit was Closed-Book Thinking
[2612.28085, registered off-lens by the tools pass]. No fresh warm-start or
erasure material in the stratum.

*(2026-12-31 overnight pass, new)* Transfer unknowns on this pass's four
entries: MDSKILL's backbones, scales, and LoRA status are unstated in the
abstract (ALFWorld/WebShop named, the third benchmark unnamed); Pedagogical
RL is single-turn across regression/coding/math/molecule plus agentic search
at 3B-14B with its loss form, LoRA, and reward shape unstated; C2W is
single-turn math/code/GPQA with the Self-LUFFY baseline unregistered and its
mechanics unread; SM-OPD evaluates math benchmarks on thinking-model pairs
with scales, families, and LoRA unstated. None of the four touches
4B/LoRA/partial-credit/25-turn — the local replication gap is unchanged, and
the ninth pass's three opens stay open.

*(2026-12-31 overnight pass, new)* Judged out from the sweeps' new
December 29-30 stratum, with reasons: T2I-OPSD [2612.47972 — text-to-image
OPSD; its reflection-conditioned self-teacher and reference-centered
residual interpolation are carried in kind by HINT [2606.11559], EpiC
[2612.40749], and the OPD-side reference anchors [2612.44503, 2612.42984]];
Reprise [2612.48999 — architectural conversion of post-trained models into
looped models via initial-policy distillation on own traces; the ReDAPT
ruling (2612.44397, architecture surgery with a distillation stage,
off-lens)]; Judge the Image, Not the Words [2612.49023 — VLM judge
debiasing, off-lens]; the focal-length VLM study [2612.47983 — off-lens];
and FlowMentor [2612.48368 — text-to-image generative critic, off-domain].

*(2026-12-31 overnight pass, new)* Dated nulls: the multi-teacher ×
distillation sweep returned only registered, judged-out, or off-lens entries
(FlowMentor, ModuleFit [2612.44671], RPDrive [2612.42345], FORTE
[2612.41916], AMScale-D [2612.41739], the soft-prompt interference theory
[2612.40580], Experts-Generalists [2612.36734], the MOPD benchmark
[2612.36522], ConfluxNav [2612.34907], SingVL [2612.33738], GMOPD
[2612.32062], Merge-Guided MOPD [2612.28478], Depth-MOPD [2612.28238], RITE
[2612.31749 — field-robot perception, off-lens], FeatMode [2612.26988]) — no
fresh OPD-3T material; the warm-start × RL sweep returned only
previously-excluded or registered entries (SIEVE [2612.39601], GenEAES
[2612.33064], PATH-GRPO [2612.32529], DStreamer [2612.04814], CasePlay
[2610.24952], CAFT [2610.19367], GAPD [2605.29584], GeoSVG-RL [2605.25447],
Abstract-CoT [2604.22709], plus pre-2025 hits) — no fresh warm-start or
erasure material in the stratum.

*(2026-12-31 midday pass, new)* The routed 2612.45732 lead resolved to an
already-registered entry — the critique-scale study is the 2026-12-30
overnight pass's full entry above (the midday RL pass's routing note
postdates its registration); cross-referenced, not re-entered.

*(2026-12-31 midday pass, new)* The routed daVinci-Searcher fragment
[2612.29038, left by the 2026-12-31 morning synthetic-data pass: "its
loop-aware trajectory-filtering fragment is distillation-pass territory"]
is registered here as a selection-time instrument, not a recipe: the paper
identifies "looping reasoning in teacher trajectories, where excessively
long assistant turns revisit the same hypotheses without progress," and
its "loop-aware trajectory filtering uses maximum per-turn reasoning length
as a proxy for looping and improves performance without requiring correct
final answers" — a zero-cost, correctness-orthogonal contaminant filter for
any own-trajectory supervision pool (the ReplayBank's content class; any
parent-rollout mining), joining the content-filter stack [2612.40749,
2611.32390, 2612.45732, 2611.05313, 2612.47284] as its sixth member.
Caution for our stack: the 8192-token per-turn cap makes cap-hitting turns
a false-positive risk under a max-length proxy (47/171 of our cap-hitting
rollouts pass), so the filter needs the cap-census readout beside it. The
paper itself stays passed over (SFT-only training leg; its authoring half
is registered in synthetic-data-and-environments.md).

*(2026-12-31 midday pass, new)* Transfer unknowns on this pass's three
entries: RSTG is math/code with teacher identity, scales, and LoRA
unstated and an SFT-on-teacher-trajectories leg (banned twice over);
SKALD is math-only on Qwen3-*Base* students (not post-trained) with LoRA
unstated; VERPO's five "scientific reasoning and tool-use" tasks, scales,
families, LoRA, and turn structure are unstated in the abstract. None
touches 4B/LoRA/partial-credit/25-turn — the local replication gap is
unchanged, and the ninth pass's three opens stay open (the reality-check
full text re-fetched — still v1, no HTML).

*(2026-12-31 midday pass, new)* Dated nulls: the on-policy-distillation
sweep (newest 25), the self-distillation sweep (newest 25), and the
multi-teacher × distillation sweep (newest 15) all returned registered,
cross-registered, previously-judged-out, or off-lens entries only (Reprise
[2612.48999], FlowMentor [2612.48368], Judge-the-Image [2612.49023], and
T2I-OPSD [2612.47972] re-surface as judged out; FORTE [2612.41916] and
RPDrive [2612.42345] re-surface as off-lens; Experts-Generalists
[2612.36734], ModuleFit [2612.44671], and the MOPD benchmark [2612.36522]
re-surface as registered) — the web-search bridge rate-limited (429)
again, so the sweeps ran as arXiv API queries, the same fallback the prior
passes used; no fresh warm-start or erasure material in the stratum.

*(2026-12-31 evening pass, new)* The routed KAT-Coder-V2 lead [2603.27703,
left by the 12:30 frontier pass, which judged out its recipe half — base
unnamed, no AutomationBench-family eval — and routed the MOPD-fusion half
here] is fetched (abstract + full HTML) and registered as a full entry
above: the specialize-then-unify MOPD deployment row, judged Partially on
the lens. Held in kind: dynamic best-expert-per-task selection (HCN
[2611.12799]), the joint RL+OPD loss (the RL-backbone family [2605.15155,
2607.28076, 2612.08251]), log-probability-only supervision (MOPD's top-k
form [2606.30406]). Genuinely new: the multi-turn agentic deployment
datapoint against the MOPD benchmark's degradation warning [2612.36522],
and the producer-side degradation disclosure (capacity constraints +
cross-domain interference). The teacher topology is domain specialists, so
the discrete-mode residual stays open. KwaiEnv (the sandbox fleet) and Tree
Training [2511.00413] route onward per the frontier pass's line —
synthetic-data/infra territory, not registered here.

*(2026-12-31 evening pass, new)* Dated nulls: the web-search bridge was
rate-limited (429) on the attempt; three arXiv API sweeps (on-policy
distillation, all categories, newest 25; self-distillation × cs.CL, newest
25; multi-teacher × distillation, newest 15) returned registered,
cross-registered, previously-judged-out, or off-lens entries only — Reprise
[2612.48999], FlowMentor [2612.48368], CGPL [2612.46251], Keepace.ai 1.5
[2612.46160], PREVENT [2612.45922], CroTab [2612.43552], and the MOPD
cluster [2612.36522, 2612.32062, 2612.28478, 2612.28238, 2612.40580,
2612.36734] re-surface as registered/judged-out/cross-registered; FORTE
[2612.41916], RPDrive [2612.42345], AMScale-D [2612.41739], RITE
[2612.31749], FeatMode [2612.26988], and the speech/embedding/safety/serving
hits stay off-lens. No fresh warm-start or erasure material in the stratum.

*(2027-01-01 overnight pass, new)* Transfer unknowns on this pass's five
entries: When RLVR Sharpens [2612.49359] is math-only at 1.5B/1.7B under a
plain-prompt protocol (two-author); Overthinking Contagion Collapse
[2612.49677] is 0.6B-1.7B students at n=3 seeds with self-flagged limited
power; Self-Critic RL [2612.49345] is single-turn math/dialog/multi-hop QA
with LoRA unstated (65 pages, no venue); RL Starts before RL [2609.28145]
leaves domains, scales, and its OPD teacher's provenance unstated in the
abstract; the clipped-token study [2612.50068] is single-turn
procedural/math with the OLMo-3 trend beyond one model unverified. None of
the five touches 4B/LoRA/partial-credit/25-turn — the local replication gap
is unchanged, and the ninth pass's three opens re-date above (the
reality-check full text re-fetched — still v1, no HTML).

*(2027-01-01 overnight pass, new)* Judged out from this pass's sweeps with
reasons: FlowTether [2612.50536 — flow-matching VLA online policy
distillation; robotics, off-lens domain; its causal timeout-tail truncation
of repetitive failed segments is rollout-hygiene machinery already carried
in kind by the drift/recovery entries], DriveOPD [2612.49845 — multi-teacher
OPD consolidating RL-trained driving experts into a unified flow-matching
planner; cs.RO, off-lens domain; its student-decision-state supervision is
MOPD's on-policy rule in another domain], and Tikhonov Adapters
[2612.49813 — backprop-free closed-form hidden-state adaptation via
self-distillation; serving/efficiency machinery with no RL/agent/warm-start
axis; its context-internalization benchmark is carried in kind by the OPSD
internalization entries]. SOD [2605.07725] stays survey-nested
(teacher-based, unfetched per the standing flag); Keepace.ai 1.5
[2612.46160] posted a v2 this pass — the ruling recorded 2026-12-30 stands,
not re-evaluated; Nanbeige4.3-3B [2612.22025] stays glm-qwen-recipes
territory, unregistered there.

*(2027-01-01 overnight pass, new)* Dated nulls: the warm-start × RL sweep
(18 total, newest 20) surfaced only registered or pre-2025 hits (PATH-GRPO
[2612.32529], CAFT [2610.19367], OPD Before RL [2610.02781], GAPD
[2605.29584], plus SIEVE/GenEAES/CasePlay/DStreamer/GeoSVG-RL/Abstract-CoT
and pre-2025 dialogue/translation hits) — no fresh warm-start or erasure
material in the stratum, again; the on-policy-distillation sweep's December
29-31 stratum beyond the registered/judged-out entries is robotics-domain
(FlowTether, DriveOPD); the self-distillation sweep's remaining new hits
are the registered December 26-29 set re-surfacing (FS-OPSD [2612.42611],
the KL-clipping study [2612.42562], PREVENT [2612.45922], the
critique-scale study [2612.45732], CroTab [2612.43552], ImmuneCoT
[2612.34353, previously excluded off-lens]) — the web-search bridge
answered this pass (first time in several attempts), and its returns were
the routed leads plus registered papers (WorldOPD, SDPO, SOD,
Nanbeige4.3-3B).

*(2027-01-01 midday pass, new)* Transfer unknowns on this pass's two
entries: the matched-supervision null is single-author and single-turn
(28-label classification, ~2,000 examples), the TRL-version pin behind its
gradient-equivalence claim is unstated (the library default may change),
and LoRA is unstated; SWE-Ladder's frozen teacher is unnamed in the
abstract (same-model self-conditioned vs external teacher changes its
ruling class), rewards are binary pass@1, parameterization/LoRA is
unstated, and the eval is SWE-bench Verified under two scaffolds (one
benchmark family). Neither touches 4B/LoRA/partial-credit/25-turn — the
local replication gap is unchanged, and the ninth pass's three opens
re-date above.

*(2027-01-01 midday pass, new)* Judged out from this pass's searches with
reasons: MAS-OPD [2609.34234, v2 2026-12-31 — on-policy distillation for
LLM-based multi-agent systems; multi-agent is off our one-policy surface
(the standing MultiAgent-OPD ruling [2610.23234]); its Role-Advantage
Specialization (teacher-signal difference under target vs non-target role
conditions) and Privileged Attribution for Coordination (an interaction
conflict attributed to its source and supplied to the teacher alone as
privileged information) are the single-agent privileged/contrast families
[2606.11559, 2612.35151] at multi-agent granularity — carried in kind,
off-architecture for us].

*(2027-01-01 midday pass, new)* Dated nulls: the on-policy-distillation
sweep (newest 25), the self-distillation × cs.CL sweep (newest 25), and
the warm-start × RL × cs.CL sweep (newest 20) returned registered,
previously-judged-out, or off-lens entries only — FlowTether [2612.50536],
DriveOPD [2612.49845], and Tikhonov Adapters [2612.49813] re-surface as
judged out by the overnight pass, and the December 30-31 stratum beyond
them is robotics/VLM/serving (Reprise [2612.48999], FlowMentor
[2612.48368]); the warm-start sweep's hits are the registered/excluded set
(PATH-GRPO [2612.32529], CAFT [2610.19367], GAPD [2605.29584], SIEVE
[2612.39601], GenEAES [2612.33064], DStreamer [2612.04814], CasePlay
[2610.24952], GeoSVG-RL [2605.25447], Abstract-CoT [2604.22709], plus
pre-2025 dialogue hits) — no fresh warm-start or erasure material in the
stratum; the web-search bridge answered this pass, and its returns were
the two routed leads plus registered papers (HI-OPD [2612.37194], WorldOPD
[2612.33946], Stage-1 entropy [2606.09059], the backtracking interplay
[2505.24273]).

*(2027-01-01 evening pass, new)* Transfer unknowns on this pass's one
entry: TrustMOPD [2609.23697] is 3B/7B full-parameter with
domain-specialist teachers (math/code/instruction following) and
single-turn response-generation domains; its authors state "our current
experiments do not establish transfer to these agent settings"
(interactive agents with tool feedback) and the formulation "assumes a
shared pre-RL reference"; LoRA, partial credit, and multi-turn are
untested. The T-axis analog of its MultiCap split (within-response
capability composition) is the closest published axis to our
within-trajectory shifts, but it composes inside one response, not
across tool calls.

*(2027-01-01 evening pass, new)* Judged out from this pass's sweeps with
reasons: ReOPD [2612.26675 — VLA robotic manipulation (cs.RO), off-lens
by the standing robotics class rule (DriveOPD, FlowTether, MF-OPD);
its teacher-to-environment priority shift that "retains secondary
credits only when they favor the same policy update direction as the
leading signal" is carried in kind by RetireOPD's self-retirement
[2609.20784], VERPO's GRPO-aligned acceptance [2609.06100], the
advantage-signs masking [2612.44503], and Robota-PD's
advantage-channel form [2612.46308]]. ReToolSQL [2608.27796] is
registered as a one-liner on the standing ablation open, not entered
(single-run +0.66 EX with no variance reporting; the recipe is banned
twice over — privileged-teacher rejection-sampled traces and an SFT
stage; enterprise text-to-SQL leaderboard report, no venue).

*(2027-01-01 evening pass, new)* Dated nulls: the multi-teacher ×
distillation sweep returned the registered cluster (MOPD [2606.30406],
GMOPD [2612.32062], the multi-teacher update study [2610.02179], HI-OPD
[2612.37194], RL Starts before RL [2609.28145], MAS-OPD [2609.34234,
judged out midday]) plus TrustMOPD as its one unregistered on-lens find
(entered above); the warm-start × RL / self-distillation sweeps
returned the registered set only (the reality check [2610.19789] via its
reproduction pages, SDPO [2601.20802], ASTER [2602.01204]) — no fresh
warm-start or erasure material in the stratum.

*(2027-01-02 overnight pass, new)* Transfer unknowns on this pass's one
entry: Residual Advantage [2610.11519] is single-turn math on three
benchmarks with Qwen3-*Base* students (not post-trained), an external
cross-scale Qwen3-8B teacher — the vanishing-signals plateau regime
[2610.11247], improved anyway in all 24 comparisons, making the centering
rather than the teacher the load-bearing piece — with LoRA, partial credit,
and multi-turn unstated; two authors, no venue listed; v1 (2026-10-08)
predates every sweep window this note ran, and v2 (2026-12-31) is the
version fetched. None of it touches 4B/LoRA/partial-credit/25-turn — the
local replication gap is unchanged, and the ninth pass's opens re-date
above.

*(2027-01-02 overnight pass, new)* Dated nulls: the on-policy-distillation
sweep (newest 20), the self-distillation × cs.CL sweep (newest 25), the
warm-start × RL sweep (newest 15), and the multi-teacher × distillation
sweep (newest 15) returned registered, cross-registered,
previously-judged-out, or off-lens entries only — FlowTether [2612.50536],
DriveOPD [2612.49845], Tikhonov Adapters [2612.49813], Reprise [2612.48999],
FlowMentor [2612.48368], CGPL [2612.46251], Lightning Vision [2612.46155],
Keepace.ai 1.5 [2612.46160, v2 — the ruling recorded 2026-12-30 stands],
NextUpdate [2612.45686], Tiny Chess Networks [2612.45989], ShiftMind
[2612.44685], ReDAPT [2612.44397], ForeRoute [2612.43259], OASIS
[2612.30186], ImmuneCoT [2612.34353], Closed-Book Thinking [2612.28085],
the 2KB token [2612.40502], the storage-precision paper [2612.39602],
RPDrive [2612.42345], FORTE [2612.41916], AMScale-D [2612.41739], RITE
[2612.31749], FeatMode [2612.26988], SingVL [2612.33738], plus the
warm-start sweep's pre-2025 hits; the web-search bridge answered and
returned only registered papers (WorldOPD [2612.33946], MOPD [2606.30406],
MAS-OPD [2609.34234, judged out 2027-01-01], HI-OPD [2612.37194],
Nanbeige4.3-3B [2612.22025, glm-qwen-recipes territory], the MOPD benchmark
[2612.36522]). No fresh warm-start/erasure, multi-teacher, or OPD-3T
material in the stratum beyond the routed lead.

## Verification notes

- All quotes are from arXiv pages fetched 2026-12-24: abstracts for every entry; full text
  (arXiv HTML) additionally for DeepSeek-R1 [2501.12948] (Sections 1-2; Appendices F.1, G.1)
  and DAPO [2503.14476] (Sections 1-4, Table 1).
- Search mis-hits checked and excluded: arXiv:2506.14876 (a high-energy physics paper — not
  "The Invisible Leash," which is 2507.14843); arXiv:2510.21245 (an SGLD convergence-theory
  paper — not the "SFT or RL?" paper, which is 2504.11468); arXiv:2510.20335 (an
  autonomous-parking paper — not the on-policy distillation paper, which is 2306.13649).
- Not verified, therefore not quoted: SDPO's better performance-forgetting trade-off vs
  GRPO (Table 5 of its HTML) appeared only in search snippets. Distilled RL [2607.17247],
  Tool-Star [2505.16410], and GKD [2306.13649] abstracts report no numeric results; their
  takeaways are qualitative claims from those abstracts.
- Suggested but unmeasured here: base-model pass@k on our benchmark (implied by
  2503.20783, 2506.10947, 2504.13837). We have not run it yet; it is the cheapest decisive
  experiment this pass recommends.
- Evening pass 2026-12-24: all twelve new entries verified against arXiv abstract pages
  fetched this pass (2604.14877, 2609.22547, 2606.09932, 2611.35529, 2602.01204, 2604.13016,
  2608.31046, 2605.15155, 2610.02781, 2605.22731, 2505.24273) plus the OPD survey 2604.00626
  via its arXiv HTML (v3), whose quotes are taken directly from the fetched text.
- Survey-nested numbers quoted in the survey entry (TCOD "up to +18 points", PAINT "+2.9 over
  GRPO", ROPD 68.75% vs 67.08% with ~10× sample efficiency, G-OPD reward extrapolation,
  DeepSeek-V4 consolidation practice) are quoted from the survey's HTML, not the primary
  papers — treat as survey-reported until the primaries are fetched.
- Not in abstracts, therefore flagged inline rather than asserted: 2604.14877's model
  scale/reward shape/SFT-arm provenance; SDAR's per-experiment scales and LoRA
  compatibility; ASTER's parameterization.
- Surfaced but not verified this pass, therefore not cited: arXiv:2607.04364 ("RL Forgets!"
  — abstract not fetched); arXiv:2511.18261 (recommender cold-start, off-topic) and
  arXiv:2505.22334 (multimodal cold-start RL; the note's ReVisual-R1 entry already covers
  that space) checked and excluded.
- Overnight pass 2026-12-25: all nine new entries verified against arXiv abstract pages
  fetched this pass (2511.16231, 2509.25666, 2602.01058, 2606.09059, 2509.22601, 2509.22576,
  2604.06268, 2606.18521, 2612.03299); quotes are taken directly from those pages.
  PASS@(k,T) [2604.14877] re-profiled from its full arXiv HTML (v1) fetched this pass; the
  full-text update quotes that text directly. Match-or-Replay [2603.27515] (classic-RL SIL
  precedent) and Metrics-Weighted Averaging [2504.18580] (LoRA checkpoint merging, SFT
  domain) were abstract-verified but are cited inside entries/synthesis rather than as full
  entries.
- The #E079 residue-probe numbers (pass@34 cells, task names, branch pricing) are quoted
  from the vault's synced project state (GOAL.md / projects/finance-rl, synced 2026-12-25
  midnight), not from literature; the rule-of-three bound (0/34 → below ≈9% at 95%) is our
  arithmetic.
- Cross-references, not entries: DR Tulu 2 [2612.02821] and OpenFrogNano [2612.14924] live
  in [glm-qwen-recipes.md](glm-qwen-recipes.md) (verified 2026-12-24 evening pass); the
  residue interpretation cites their findings without re-registering them.
- Surfaced but not verified this pass, therefore not cited: arXiv:2606.00674 (causal
  information-theoretic bound on reasoning shortcuts — search snippets only; a candidate for
  the information-bound class next pass); arXiv:2602.02898 (benchmark pairwise-preference
  weighting — off-topic for the alignment gap); arXiv:2603.12875 (test-time RL alignment —
  off-topic); arXiv:2411.04832 (plasticity-loss survey, classic RL — background only);
  arXiv:2609.24380 (information-time PPO — adjacent, not fetched).
- Midday pass 2026-12-25: all eleven new entries verified against arXiv abstract pages
  fetched this pass (2604.08706, 2610.11384, 2612.37194, 2612.40749, 2612.08461, 2509.12235
  v3, 2605.00425 v4, 2603.13348, 2511.12429, 2505.11711 v2, 2607.20465); quotes are taken
  directly from those pages. The Limit-of-RLVR project page (companion site of the
  already-registered 2504.13837) was fetched for its Q&A claim that a follow-up re-tested
  proRL v1/v2 and AceReason-Nemotron with "the same observations that base surpasses RL" —
  the follow-up paper itself was not located or fetched, so it is not cited in any entry.
  Surfaced but not verified, therefore not cited: arXiv:2612.13552 (LOrE — multi-agent
  exploration orchestration at 9B/27B; off-architecture for this note, candidate for
  agentic-rl-methods); arXiv:2412.07762 (WSRL — offline-to-online warm-start RL, classic-RL
  domain); arXiv:2505.10861 (LORO — LLM warm-started bandits; Jump Start [2604.02527]
  already covers the analogy); arXiv:2602.13942 (NTK early-stopping theory for non-random
  initializations — not fetched). Venue claims for 2505.11711 (NeurIPS 2025) and 2612.08461
  (AAAI 2027) are taken from the fetched pages' comments fields, not from proceedings.
- Evening pass 2026-12-25: all seven new entries verified against arXiv abstract pages
  fetched this pass (2611.02706, 2607.04235, 2612.33946, 2612.21617, 2612.19153, 2609.22194,
  2601.18734 v4); quotes are taken directly from those pages. Venue claims (ICLR 2026 for
  2607.04235; ICML 2026 for 2601.18734; EMNLP 2026 Industry Track for 2609.22194) are from
  the fetched pages' comments fields, not from proceedings. 2601.04537 (linear dynamics) is
  cited in the synthesis and gaps but registered as a full entry in
  [lora-peft-for-rl.md](lora-peft-for-rl.md), so it is cross-referenced, not re-entered. The
  rank-32 LoRA detail for 2612.19153 and the "pure RL collapses when nearly every rollout
  fails" claim for 2609.22194 appeared only in search-result snippets of their HTML —
  flagged inline, not asserted. Surfaced but not verified or registered this pass:
  arXiv:2611.33102 (RL recovered from its own rollouts — domain unclear from snippets, not
  fetched); arXiv:2606.31813 (orthonormal LoRA initialization for RLVR —
  lora-peft-for-rl territory); arXiv:2605.20061 (ReBel — long-horizon credit assignment
  with an SFT warm start, agentic-rl territory); arXiv:2605.13405 (pretraining-scale
  warmstarting via shrink-zero-perturb — off-topic). Checked and excluded as already
  registered: HCAPO [2603.08754], RESCUE [2612.22000] (agentic-rl / curriculum), EigenData
  [2601.22607], Group-Turn PO [2511.14846], PATH-GRPO [2612.32529] (agentic-rl /
  synthetic-data), and the Limit-of-RLVR project page (Q&A claim already logged in the
  midday block).
- Overnight pass 2026-12-26: both new entries verified this pass. The routed lead 2606.11559
  via its abstract page plus full arXiv HTML (v2) — all numbers quoted in its entry (the SD
  (demo) degradations, Table 1 cells, the GPU-hour split, the G=1 and tight-budget claims,
  2.2% → 37.6%, the hint-quality rubric, the corrected-action −5.8) are from that fetched
  text; 2607.28076 via its abstract page plus full arXiv HTML (v3) — the judge's scalar-only
  role, λ/Ĝ/α values, the unmixed-group fallback, and the aggregate deltas are from that
  text. Neither page lists a venue. Nickname collision checked: this HINT [2606.11559] is
  unrelated to the curriculum note's HINT/Affinity [2510.09388]; disambiguated inline.
  Surfaced via search: 2610.22236 (training-free OPD) was fetched and excluded —
  least-squares layer-wise consolidation of separately tuned math/code specialists sharing a
  base is specialist fusion, not same-run RLVR/LoRA-checkpoint averaging, so the
  adapter-averaging ask stays untested; 2611.07722 (teacher-guided OPD) was not fetched —
  the teacher-based pole this note already covers via HI-OPD/SCOUT-OPD/CD-OPD. Surfaced via
  HINT/GRSD reference lists, not fetched, therefore not cited: 2605.12741, 2606.26790,
  2604.10674, 2604.12002, 2604.03128 (see the new gap above). Checked and excluded as
  already registered or off-topic: SDAR [2605.15155] and OPSD [2601.18734] (GRSD baselines,
  full entries here), the OPD survey [2604.00626], PASS@(k,T) [2604.14877], BRIDGE
  [2509.06948], Limit-of-RLVR [2504.13837], GiGPO (agentic-rl-methods), and Agent2 RL-Bench
  [2604.10547] (agent-driven RL pipeline engineering with an incidental SFT warm-up;
  snippet-seen only, synthetic-data territory).
- Midday pass 2026-12-26: all eight new entries verified against arXiv abstract pages fetched
  this pass (2605.12741, 2606.26790, 2604.10674, 2604.12002 v2, 2604.03128 v2, 2612.17319,
  2612.31820, 2612.35406); quotes are taken directly from those pages. ReSD [2605.12741] and
  RLSD [2604.03128] carry "Work in progress" comments fields; no venue is listed for any of
  the eight; the "teacher outer performs the student" quote is reproduced from 2612.31820's
  abstract with its typo intact (it means "outperforms"). The survey-nested SD-ZERO
  [2604.00626] is now primary-verified; its teacher-free-cluster sibling SOD [2605.07725]
  surfaced in search but was not fetched (stays survey-nested; teacher-based). Guided-OPD [2606.15912] surfaced in search and was
  fetched: already registered in [curriculum-and-staged-rl.md](curriculum-and-staged-rl.md)
  with an excluded-as-recipe verdict and two transferable designs, so it is cross-referenced
  here rather than re-entered; its compounding-drift warning is the multi-turn mechanism
  behind PEAR's state-alignment axis [2602.01058]. Claims about GRSD-vs-Skill-SD/OPID and the
  stronger-model skill-extraction reading are quoted from the already-registered GRSD entry
  [2607.28076, full text fetched in the overnight pass], not from this pass's fetches. Checked
  and excluded as already registered or cross-registered: none of the eight duplicates an
  existing entry; RLSD resolves the EvoHint baseline cross-reference
  (synthetic-data-and-environments.md).
- Evening pass 2026-12-26: all four new entries verified against arXiv abstract pages
  fetched this pass (2608.23911 v1, 2610.19789 v1, 2608.18524 v1, 2611.26756 v3); quotes
  are taken directly from those pages; none lists a venue. PROOF-Gen's routing provenance is
  prompt-optimization.md's seventh-pass pointer ("distillation/curriculum territory"); its
  abstract reports τ2-bench and deployed-pipeline numbers without naming the deployment
  target. The reality check's "ten representative methods" are unnamed in its abstract — no
  entry here is re-graded until its full text is read (queued as a gap). Secondary sources
  (an on-policy-distillation paper list, a GitHub research digest, paper-directory sites)
  were used only to locate candidates; every registered quote is from the fetched arXiv
  pages. Checked and excluded as already registered: WorldOPD [2612.33946] and PASS@(k,T)
  [2604.14877] (full entries here; the only relevant hits of the third fresh-postings
  search — a dated null beyond the four registered).

- Overnight pass 2026-12-27: all three new entries verified against arXiv abstract pages
  fetched this pass (2610.23181 v2, 2609.35303 v1, 2607.25063 v1); quotes are taken directly
  from those pages. TreeOPSD's "ICLR 2027 accepted paper" is from the fetched page's
  comments field, not proceedings; PIVOT and the final-window study list no venue. Numbers
  quoted (the +4.97 Deep Research margin; PIVOT's 0.90/+8% and 0.92/+12%; the 500M-token
  window and near-identical post-SFT branches) are abstract-reported. Checked and excluded
  as already registered: Stage-1 entropy [2606.09059], GRSD [2607.28076], HINT [2606.11559],
  and PEAR [2602.01058] (full entries here); the credit-assignment survey [2604.09459],
  fine-grained reward structure [2505.11821], and the practitioner's guide [2510.01132]
  (agentic-rl-methods / reward-design / curriculum); EigenData [2601.22607] (previously
  excluded as registered). Beyond the three registered, the fresh-postings searches
  surfaced only already-registered papers.

- Midday pass 2026-12-27: all seven new entries verified against arXiv pages/feeds fetched
  this pass (2612.36579 v1, 2611.32390 v1, 2612.38171 v2, 2612.35151 v1, 2610.19367 v1,
  2605.29584 v2, 2612.19853 v1); quotes are taken directly from those pages/feeds. The three
  routed leads were fetched first: FINALE and E2L entered above; OpenThoughts-Agent
  [2606.24855] re-fetched and its training half judged off-scope for this note (see the gap
  bullet). Venue claims (ICLR 2027 for 2612.38171; EMNLP 2026 Findings for 2612.19853, via
  its journal_ref) are from the fetched pages'/feeds' metadata, not from proceedings. The
  web-search bridge was rate-limited (429) on both attempts; the searches ran as arXiv API
  sweeps (self-distillation × cs.CL; warm-start × RL × cs.CL; cold-start × GRPO), the same
  fallback the 2026-12-27 morning prompt-optimization pass used. The queued reality-check
  full text [2610.19789] could not be read: no HTML for v1, and the PDF returns no text.
  Surfaced via the sweeps and evaluated but not registered: 2612.30186 (OASIS — privileged
  user-latent-state OPSD with an SFT cold start; conversational, no verifiable rewards),
  2612.20551 (SENS — same-architecture OPD+RL self-evolution at Qwen3-4B; math-only; its
  capability-gap-driven problem synthesis is flagged for the synthetic-data pass), 2611.35651
  (repair witnesses — nearest-verified-program supervision from a self-bootstrapped bank;
  code repair; requires passing-proposal banks our information-bound pool lacks), 2612.39602
  (storage-precision forgetting confound — flagged into the erasure gap above), and
  off-lens-domain hits 2612.39601, 2612.33064, 2612.36752, 2612.36607, 2612.36593,
  2612.34548, 2612.34353 (moral-evidence gating, essay scoring, video response timing, voice
  computer-use, moderation tagging, medical world models, reasoning-safety immunity). Checked
  and excluded as already registered or cross-registered: Jupiter [2612.35406], PATH-GRPO
  [2612.32529], OPD Before RL [2610.02781].

- Evening pass 2026-12-27: all four new entries verified against arXiv abstract pages
  fetched this pass (2612.23791 v1, 2612.17933 v2, 2612.23219 v1, 2612.40441 v1); quotes
  are taken directly from those pages; none lists a venue. The web-search bridge was
  rate-limited (429) on the attempt; the searches ran as arXiv API sweeps
  (self-distillation × cs.CL; warm-start × RL × cs.CL; on-policy distillation × cs.CL),
  the same fallback as the midday pass — the December 7-15 stratum below the midday
  sweep's evaluated horizon supplied three of the four entries, and the fourth
  [2612.40441] was the routed lead from the tools pass. Surfaced via the sweeps, fetched,
  and evaluated but not registered: SkipStop [2612.25461] and Teaching through
  Trajectories [2612.10449] (routed onward, see the gap above) and Same Answer, Different
  Lesson [2612.23878] — an anti-distillation defense decoupling the teacher's prediction
  decision from the supervision signal exposed to the student (proprietary-model
  protection; off-lens for this project). Surfaced but not fetched: the multi-teacher OPD
  benchmark [2612.36522], Direction-Stratified Distillation [2612.26111], DIGE
  [2612.20878], category-wise selective OPD [2612.21381], multi-teacher dynamic-depth OPD
  [2612.28238], Nanbeige4.3-3B [2612.22025] (a compact-agent OPD recipe —
  glm-qwen-recipes territory), MiniCPM5-1B dual-track distillation [2612.33985], and the
  VLM/efficiency hits [2612.34850, 2612.38821, 2612.36528]. Checked and excluded as
  already registered or cross-registered: Jupiter [2612.35406], CoSD [2612.35151], VIVID
  [2612.38171], the automatisation paper [2612.17319], PATH-GRPO [2612.32529], OPD Before
  RL [2610.02781], GAPD [2605.29584], the storage-precision paper [2612.39602], OASIS
  [2612.30186], and the midday pass's off-lens exclusions, which re-surfaced unchanged
  (2612.39601, 2612.36752, 2612.36607, 2612.36593, 2612.34548, 2612.34353).

- Overnight pass 2026-12-28: both new entries verified against arXiv abstract pages
  fetched this pass (2612.33415 v1, 2612.38783 v1); quotes are taken directly from those
  pages; neither lists a venue. 2612.33415 was the routed lead the 2026-12-27 evening
  methodology pass left "for that pass" (benchmarks-and-eval-methodology.md). The
  web-search bridge was rate-limited (429) on the attempt; the searches ran as arXiv API
  sweeps (self-distillation × cs.CL; warm-start × RL × cs.CL; on-policy distillation, all
  categories), the same fallback as the two prior passes. Surfaced via the sweeps,
  evaluated, and not registered: TRSD [2612.08430] (trust-region-constrained SDFT for
  continual adaptation — SFT-domain, no RL arm; its heavy-tailed teacher-student
  divergence finding is flagged as a loss-shape caution for the self-teacher family),
  CS-OPD [2612.36722] (calibrated set supervision for OPD negative feedback at
  Qwen3-Base 0.6B/1.7B — teacher-based loss-shape refinement, math-only), BluePen
  [2612.17625] (privileged-critique self-distillation for multi-turn user-questioning —
  user-interaction territory, tool-use-training), ZGCM-1.5-27B [2612.09708] (open 27B
  post-training recipe whose rollout-time-skills finding touches the deployment-stripped
  skill axis — glm-qwen-recipes territory), SOFT [2612.25816] (test-time fast-weights
  self-distillation for speech — off-lens), CasePlay [2610.24952] (medical self-play RL —
  off-lens), and the soft-prompt multi-teacher OPD interference theory [2612.40580] (no
  LM training results; multi-teacher consolidation is glm-qwen-recipes territory).
  Checked and excluded as already registered or cross-registered: IPD [2612.10844]
  (prompt-optimization compact pointer; small-model-capacity cut-candidate), PACE
  [2612.23090] (curriculum full entry), PATH-GRPO [2612.32529], CAFT [2610.19367], OPD
  Before RL [2610.02781], GAPD [2605.29584], HI-OPD [2612.37194], WorldOPD [2612.33946],
  Jupiter [2612.35406], CoSD [2612.35151], the automatisation paper [2612.17319], the
  gradient analysis [2612.40441], VIVID [2612.38171], SAFER [2612.23791], MinCPSD
  [2612.17933], CoCo-Alpha [2612.23219], the storage-precision paper [2612.39602], and
  the Experts-Generalists-Distillation recipe study [2612.36734] (glm-qwen-recipes); the
  prior passes' off-lens exclusions re-surfaced unchanged (2612.39601, 2612.33064,
  2612.36752, 2612.36607, 2612.36593, 2612.34548, 2612.34353), as did their not-fetched
  flags (2612.36522, 2612.33985, 2612.34850, 2612.38821, 2612.36528) and the
  evening-pass routed leads SkipStop [2612.25461] and Teaching through Trajectories
  [2612.10449].

- Midday pass 2026-12-28: all three new entries verified against arXiv abstract pages
  fetched this pass (2610.14001 v2, 2609.36642 v1, 2611.13276 v1); quotes are taken directly
  from those pages. Neither PreSO nor PR-OPD lists a venue; 2611.13276 is "Accepted at
  NeurIPS 2026" per its comments field. The routed lead [2610.14001] was left by the
  2026-12-28 morning curriculum pass as "OPSD self-distillation territory, distillation-note
  queue"; that pass's "pretraining-side merging" phrase describes its adjacent candidates
  (MaP, ScheduleFree+), not PreSO. The web-search bridge was rate-limited (429) on the
  attempt; the searches ran as arXiv API sweeps (self-distillation × cs.CL; warm-start × RL
  × cs.CL/cs.LG; on-policy distillation, all categories), the same fallback as the three
  prior passes. The reality-check full-text re-fetch [2610.19789] is still blocked (no HTML
  for v1). Surfaced via the sweeps, evaluated, and not registered: the multi-teacher OPD
  benchmark [2612.36522] and GMOPD [2612.32062] (multi-teacher consolidation —
  glm-qwen-recipes territory per the standing routing), SingVL [2612.33738] (VLM specialist
  consolidation, same territory), MedKgSD [2612.32340] (KG-privileged OPSD for medical-MLLM
  continual learning — off-domain; its token-selective entropy calibration refines the
  allocation axis already carried by the SAFER/CS-OPD flags), MedPreceptor [2612.36143]
  (medical consultation supervisor — off-lens), AgenticDoc [2612.34107] (document parsing —
  off-lens), CueDuet [2612.36528] (speech — off-lens), MP-OPD/Raster-200k [2612.38821]
  (VLM — off-lens), MIND [2612.22303] (mental-state corpus — off-lens), the 2KB KV-cache
  token [2612.40502] and DStreamer [2612.04814] (serving/speculative-decoding systems),
  SIEVE [2612.39601] and GenEAES [2612.33064] (off-lens, previously excluded), MARL-CD
  [2612.21466] (causal discovery) and DexScale [2612.04162] (robot-learning infra) —
  off-lens, and the soft-prompt interference theory [2612.40580] (previously flagged: no LM
  training results). Checked and excluded as already registered or cross-registered: VIVID
  [2612.38171], Jupiter [2612.35406], CoSD [2612.35151], SAFER [2612.23791], MinCPSD
  [2612.17933], CoCo-Alpha [2612.23219], the automatisation paper [2612.17319], the
  gradient analysis [2612.40441], the pass@k theory [2612.33415], PREACT [2612.38783],
  HI-OPD [2612.37194], WorldOPD [2612.33946], PATH-GRPO [2612.32529], CAFT [2610.19367],
  OPD Before RL [2610.02781], the storage-precision paper [2612.39602], the
  Experts-Generalists-Distillation study [2612.36734], PACE [2612.23090], IPD [2612.10844],
  SkipStop [2612.25461], Teaching through Trajectories [2612.10449], and MiniCPM5-1B
  [2612.33985]; the prior passes' off-lens exclusions re-surfaced unchanged (2612.36752,
  2612.36607, 2612.36593, 2612.34548, 2612.34353).

- Evening pass 2026-12-28: all nine new entries verified against arXiv abstract pages
  fetched this pass (2606.30406 v1, 2610.25651 v1, 2612.13544 v2, 2612.11322 v1,
  2610.25034 v1, 2612.32062 v1, 2612.28238 v1, 2612.28478 v1, 2612.36522 v1); quotes are
  taken directly from those pages. MOPD [2606.30406] was additionally profiled from its
  full arXiv HTML (v1): the routing quote, the Table 2 cells, the same-origin
  controlled-swap numbers (initial KL ~0.04 vs ~0.19, entropy 0.30 → 0.21, the step-18
  top-k divergence), the ±5 advantage clip, top-k=64, N=1 / batch 2048, and the
  MiMo-V2-Flash deployment row are from that fetched text. The survey's [2604.00626]
  earlier characterisation of MOPD ("peer-conditioned success/failure rollout groups") does
  not match the fetched primary (per-prompt domain routing, per-token reverse KL) and is
  superseded by it. The routed lead OPDArena [2610.25651] was left unregistered by the
  2026-12-28 evening curriculum pass ("distillation-note territory and directly relevant to
  the multi-teacher design routed there"). The web-search bridge was rate-limited (429) on
  the attempt; the searches ran as arXiv API sweeps (multi-teacher × distillation; on-policy
  distillation × cs.CL; teacher disagreement; MoE × distillation × policy; warm-start × RL ×
  cs.CL; distillation × mode × reinforcement), the same fallback as the four prior passes.
  Routing note: the standing "multi-teacher consolidation → glm-qwen-recipes" routing is
  superseded for the OPD-mechanics angle by the 2026-12-28 loop question (part 1) — the
  MOPD cluster is entered here; glm-qwen-recipes keeps the recipe/consolidation-practice
  angle (DeepSeek-V4's consolidation stage; Experts-Generalists [2612.36734], already
  registered there). ConfluxNav [2612.34907] is abstract-verified this pass and cited inside
  the Loop question section rather than entered (embodied navigation; the transferable
  finding is its RL-specialists → MOPD-generalist vs multi-task-RL comparison at 0.8B-4B).
  Surfaced via the sweeps, evaluated, and not registered: DSD [2612.26111] and SCS-OPD
  [2612.21381] (single-teacher OPD token/category-selection refinements — the
  supervision-allocation axis already carried by the SAFER/CS-OPD flags), DIGE [2612.20878]
  (single-teacher granularity-decoupled privileged OPD with a teacher-free RLVR second
  stage; the privileged-decomposition axis is already carried by EpiC/PAINT), the
  soft-prompt interference theory [2612.40580] (no LM training results per its own comments
  field; theory cited in the Loop question section), AudioMixdown [2612.16135] (audio
  specialise-then-distil, off-domain), ROAM-GRPO [2611.25926] (single-policy off-mode
  approach mining — breadth-axis territory, not multi-teacher), MiniMax-M4 [2612.11484],
  LingSante-3.1-flash [2612.16318], and Turing post-training [2610.39876] (recipe/report
  territory — glm-qwen-recipes), and the remaining MoE-sweep hits (off-lens). Checked and
  excluded as already registered or cross-registered: MRPD [2611.24059] (curriculum — the
  consolidation form that beats MOPD on long-horizon agentic domains; cross-referenced in
  the Loop question section), ACLArena [2609.23989] (curriculum — multi-teacher OPD vs
  self-distilled fine-tuning vs merging, with routed LoRA experts; cross-referenced),
  Experts-Generalists [2612.36734] (glm-qwen-recipes; cross-referenced), Nanbeige4.3-3B
  [2612.22025] and MiniCPM5-1B [2612.33985] (glm-qwen-recipes territory, still unregistered
  there), PATH-GRPO [2612.32529], CAFT [2610.19367], OPD Before RL [2610.02781], GAPD
  [2605.29584], the pass@k theory [2612.33415], PACE [2612.23090], IPD [2612.10844],
  SkipStop [2612.25461], SAFER [2612.23791], MinCPSD [2612.17933], CoCo-Alpha [2612.23219],
  Jupiter [2612.35406], the automatisation paper [2612.17319], the gradient analysis
  [2612.40441], VIVID [2612.38171], PROOF-Gen [2608.23911], and the reality check
  [2610.19789] (full text still blocked as of the midday re-fetch); the prior passes'
  off-lens exclusions re-surfaced unchanged (2612.39601, 2612.36752, 2612.36607, 2612.36593,
  2612.34548, 2612.34353, CueDuet [2612.36528], MP-OPD [2612.38821], MIND [2612.22303]).

- Overnight pass 2026-12-29: all eight new entries verified against arXiv abstract
  pages/feeds fetched this pass (2612.08251 v1, 2612.44503 v1, 2612.42611 v1, 2612.42562
  v1, 2612.42984 v1, 2612.44671 v1, 2612.44208 v1, 2612.42559 v1); quotes are taken
  directly from those pages/feeds; none lists a venue. The three routed leads: OPHD was
  left by the tools pass with an explicit routing note (its compact stays in
  [tool-use-training.md](tool-use-training.md) and cross-references this entry), and
  Sharpen-OPSD [2612.42559] / MemDist [2612.44208] were routed by the 2026-12-29
  overnight RL pass ([agentic-rl-methods.md](agentic-rl-methods.md)). The web-search
  bridge was rate-limited (429) on the attempt; the searches ran as arXiv API sweeps
  (self-distillation, all categories; on-policy distillation, all categories; warm-start
  × RL × cs.CL), the same fallback as the five prior passes. The reality-check re-fetch
  [2610.19789] is still v1 with no HTML. Surfaced via the sweeps, evaluated, and not
  registered: CroTab [2612.43552, AAAI 2027 — cross-rendering self-distillation for table
  reasoning; its content-surface binding/repair reading routes to the synthetic-data pass
  (gap 3 owner; the depreciation 0/9 readout), and it is not a warm-start/RL-composition
  paper]; MMHealAgent / When Tools Drift [2612.38997 — drift-gated context-contrastive
  self-distillation for multimodal agents; tool-drift recovery routes to the tools pass];
  GoodRUA [2612.44628 — robot-use agents; its zero-variance rollout-budget allocation and
  corrective-OPD cold-start route to agentic-rl-methods]; ReDAPT [2612.44397 —
  architecture conversion to looped transformers via SFT+OPD; off-lens: architecture
  surgery with an SFT first stage]; RICA [2612.42666 — already registered by the
  2026-12-29 overnight RL pass]; d3LLM-v2 [2612.44293 — diffusion LLM, off-architecture];
  ShiftMind [2612.44685 — NMR chemistry]; TCR [2612.44457 — diffusion policies];
  Duet-OPD [2612.42664 — VLM dual-teacher]; ForeRoute [2612.43259 — visual token
  routing]; MF-OPD [2612.41128 — flow VLAs]; FlexVLMs [2612.40807 — streaming VLM];
  Driving-OPD [2612.38396 — driving VLA]; CacheFlow [2612.38695 — diffusion];
  MP-OPD/Raster-200k [2612.38821 — VLM, previously excluded]; ReferAnything [2612.42564 —
  visual grounding]; HyperPrune [2612.42791 — visual token pruning]; Mochi 2 [2612.44398 —
  robot world models]; OmniZPD [2612.36580 — omni-modal token compression]; P2C
  [2612.36752 — streaming video, previously excluded]; RAWD [2612.36909 — driving VLAs];
  Unlocking What MLLMs Already See [2612.42597 — VLM hallucination]; multi-objective
  alignment self-distillation [2612.38087 — alignment/unlearning]; Hessian
  self-distillation [2612.36853 — chemistry]; and OpenMapTrust [2612.40468 — geospatial].
  The storage-precision paper [2612.39602] re-surfaced and stays flagged in the erasure
  gap, not entered (SFT-domain). Checked and excluded as already registered or
  cross-registered: PATH-GRPO [2612.32529], CAFT [2610.19367], OPD Before RL [2610.02781],
  GAPD [2605.29584], HI-OPD [2612.37194], PREACT [2612.38783], the gradient analysis
  [2612.40441 v2], the soft-prompt interference theory [2612.40580], VIVID [2612.38171],
  and the prior passes' off-lens exclusions, which re-surfaced unchanged.

- Midday pass 2026-12-29: all ten new entries verified against arXiv abstract pages
  fetched this pass (2612.45062 v1, 2612.30374 v1, 2608.23200 v4, 2612.43650 v1,
  2610.02179 v2, 2610.21601 v1, 2609.36484 v2, 2606.18216 v6, 2612.34439 v1,
  2612.45180 v1); quotes are taken directly from those pages. Venue claims: SparseOPD
  is "Accepted to ICLR 2027" per its comments field; LongWoF-Bench/EvoMap is a
  "Technical Report" per its comments field; none of the other eight lists a venue.
  The four routed leads' provenance: ReAscent was routed by the 2026-12-29 midday RL
  pass ([agentic-rl-methods.md](agentic-rl-methods.md) midday remainder: "routes to
  the distillation pass"), COGENT by the 2026-12-29 morning curriculum pass ("a
  routed lead for the distillation pass, not an entry here"), LongWoF-Bench/EvoMap by
  the 2026-12-29 morning synthetic-data pass ("skill-memory reuse whose
  distillation-adjacent half routes to the distillation pass"), and Tool Marks by the
  2026-12-29 morning tools pass ("an audit/provenance paper for the distillation
  passes, no training content"). The web-search bridge was rate-limited (429) on the
  attempt; the searches ran as arXiv API sweeps (self-distillation ×
  cs.CL/cs.LG/cs.AI; on-policy distillation, all categories; warm-start × RL;
  distill × own × RL), the same fallback as the six prior passes — this pass's sweeps
  added cs.LG/cs.AI filters and abs-field targeting, which surfaced the
  August-October stratum below the top-25-descending horizon; the six strongest were
  fetched and registered, the rest are queued in the gaps with IDs. The
  reality-check re-fetch [2610.19789] is still v1 with no HTML (the direct HTML route
  404s). Surfaced via the sweeps, evaluated, and not registered: HILT [2612.35995 —
  hazard-informed localized teaching for safety, off-lens], MultiAgent-OPD [2610.23234
  — hierarchical multi-agent systems, off-architecture], and the December stratum's
  off-lens remainder (Mochi 2 [2612.44398], d3LLM-v2 [2612.44293], HyperPrune
  [2612.42791], OmniZPD [2612.36580], the 2KB token [2612.40502], multi-objective
  alignment self-distillation [2612.38087], Hessian self-distillation [2612.36853],
  MedRoAM [2612.34548], streaming video [2612.36752], moderation [2612.36593],
  LiveHuman-Omni [2612.42025], ShiftMind [2612.44685]). Checked and excluded as
  already registered or cross-registered: CroTab [2612.43552] and MMHealAgent
  [2612.38997] (registered by the synthetic-data and tools passes), GoodRUA
  [2612.44628] and RICA [2612.42666] (registered by the midday and overnight RL
  passes), MemDist [2612.44208], Sharpen-OPSD [2612.42559], FS-OPSD [2612.42611],
  the KL-clipping study [2612.42562], LiveOPD [2612.42984], ModuleFit [2612.44671],
  the advantage-signs study [2612.44503], EpiC [2612.40749], VIVID [2612.38171], CoSD
  [2612.35151], Jupiter [2612.35406], HI-OPD [2612.37194], PREACT [2612.38783], the
  gradient analysis [2612.40441], the pass@k theory [2612.33415], MOPD [2606.30406],
  the MOPD benchmark [2612.36522], the soft-prompt interference theory [2612.40580],
  OPDArena [2610.25651], PATH-GRPO [2612.32529], CAFT [2610.19367], PR-OPD
  [2609.36642], Skill-SD [2604.10674], PEAR [2602.01058], the multistage theory
  [2611.13276], the storage-precision paper [2612.39602], PIVOT [2609.35303], OPAL
  [2609.31947, lora-peft-for-rl.md], and OpenFrogNano [2612.14924,
  glm-qwen-recipes.md].

- Evening pass 2026-12-29: all thirteen new entries verified against arXiv
  abstract pages fetched this pass (2611.07639 v1, 2510.08558 v3, 2607.05394 v3,
  2609.20784 v2, 2606.01476 v2, 2610.28586 v1, 2610.13744 v1, 2608.14945 v2,
  2610.11247 v1, 2610.18613 v1, 2608.21946 v2, 2609.11699 v1, 2612.15491 v1);
  quotes are taken directly from those pages. Venue claims: early experience is
  "ICML 2026" per its comments field; ICSD is "Accepted at AAAI 2027" per its
  comments field; EDGE is "Accepted to EMNLP 2026 (Main Conference)" per its
  comments field; the critique-conditioned scorer is "Accepted as an oral at the
  FLLMPT workshop, NeurIPS 2026" per its comments field; the contrastive
  worse-teachers paper carries "Work in progress" in its comments field; none of
  the other eight lists a venue. Routed-lead provenance: the marginal-value
  study's distillation half was routed by the 2026-12-29 midday methodology pass
  (its protocol half is the full entry in
  [benchmarks-and-eval-methodology.md](benchmarks-and-eval-methodology.md); this
  pass fetched the same abstract independently and registers only the
  regime-routing verdict and systematic-residuals mechanism, cross-referenced);
  early experience [2510.08558] was routed by the 2026-12-29 evening
  synthetic-data pass ("distillation-pass territory; left unregistered here").
  The eleven queue entries were fetched from their arXiv pages in three batches.
  The reality-check re-fetch [2610.19789] is still v1 with no HTML. The one
  honest sweep ran against the arXiv API (self-distillation/on-policy
  distillation, descending, top-25); its judged-out items are logged in the gaps.
  Checked and excluded as already registered or cross-registered: RICA
  [2612.42666, agentic-rl-methods], GoodRUA [2612.44628, agentic-rl-methods],
  MemDist [2612.44208], Sharpen-OPSD [2612.42559], FS-OPSD [2612.42611], the
  KL-clipping study [2612.42562], LiveOPD [2612.42984], the advantage-signs
  study [2612.44503], ModuleFit [2612.44671], SparseOPD [2612.45180], ReAscent
  [2612.45062], CroTab [2612.43552, synthetic-data], SDAR [2605.15155], OPSD
  [2601.18734], SDPO [2601.20802], EpiC [2612.40749], HINT [2606.11559], and
  GRSD [2607.28076]. Nickname checked: this paper's EDGE [2608.21946] is
  unrelated to the registered EDGE acronym family in other notes; cited by arXiv
  ID where ambiguous.

- Overnight pass 2026-12-30: the one new entry verified against its arXiv page
  fetched this pass (2612.45732 v1); quotes are taken directly from that page.
  Venue claim ("Accepted at the BiAlign Workshop at NeurIPS 2026") is from the
  fetched page's comments field, not proceedings. The routed lead [2612.46160]
  was fetched from its arXiv abstract page (v1, submitted 2026-12-29; "31 pages,
  6 figures, 21 tables. Technical report" per its comments field; industry team,
  sports-and-health product) and judged out with its ruling recorded in the gaps.
  The web-search bridge was rate-limited (429) on the attempt, and arXiv's
  search endpoints throttled intermittently (the same 429s the concurrent
  overnight RL pass reports); the searches ran as backoff-spaced arXiv API
  sweeps (self-distillation, all categories; on-policy distillation, all
  categories; warm-start × RL × cs.CL), the same fallback the prior passes used.
  The reality-check re-fetch [2610.19789] is still v1 with no HTML (PDF and TeX
  source only). Checked and excluded as already registered or cross-registered:
  PREVENT [2612.45922, agentic-rl-methods — registered by the concurrent
  overnight RL pass inside this pass's window], MemDist [2612.44208], CroTab
  [2612.43552], RICA [2612.42666], FS-OPSD [2612.42611], the KL-clipping study
  [2612.42562], SparseOPD [2612.45180], ReAscent [2612.45062], ModuleFit
  [2612.44671], the advantage-signs study [2612.44503], GoodRUA [2612.44628],
  the gradient analysis [2612.40441], PREACT [2612.38783], EpiC [2612.40749],
  the soft-prompt interference theory [2612.40580], PATH-GRPO [2612.32529], CAFT
  [2610.19367], GAPD [2605.29584], and the prior passes' off-lens exclusions,
  which re-surfaced unchanged (Mochi 2 [2612.44398], d3LLM-v2 [2612.44293],
  HyperPrune [2612.42791], ReferAnything [2612.42564], the video-embeddings
  study [2612.44878], the Speed-Accuracy-Diversity trilemma [2612.41707], the
  2KB token [2612.40502], the storage-precision paper [2612.39602], MMHealAgent
  [2612.38997], streaming video [2612.36752], moderation [2612.36593], ShiftMind
  [2612.44685], Duet-OPD [2612.42664], SVG-OPD [2612.42597], MF-OPD [2612.41128],
  FlexVLMs [2612.40807], MP-OPD/Raster-200k [2612.38821], Driving-OPD
  [2612.38396], CacheFlow [2612.38695], ForeRoute [2612.43259], LiveHuman-Omni
  [2612.42025], the diffusion-policy papers [2612.44457, 2612.36909], ReDAPT
  [2612.44397], SIEVE [2612.39601], GenEAES [2612.33064], DStreamer
  [2612.04814], CasePlay [2610.24952], GeoSVG-RL [2605.25447], Abstract-CoT
  [2604.22709], plus the warm-start sweep's pre-2025 hits). Surfaced via the
  sweeps, evaluated, and not registered: ReKey [2612.45908], CGPL [2612.46251],
  Lightning Vision [2612.46155], NextUpdate [2612.45686], and Tiny Chess
  Networks [2612.45989] (rationales in the gaps).

- Midday pass 2026-12-30: both new entries verified against arXiv abstract
  pages fetched this pass (2611.12799 v2, 2611.40408 v2); quotes are taken
  directly from those pages. Agentic-OPD [2611.12799] was additionally
  profiled from its full arXiv HTML (v2): the temporal-gap arithmetic (2,808
  vs 4,553 at step 500; 62%), the HCN weight-update rule, the LAD filter
  definitions, the DAPO-style oversampling loop, the OPSD-control numbers
  (25.1/29.9/28.7 vs base 26.0/29.6/28.0), the backbone table (Qwen2.5-3B /
  Qwen2.5-7B / Qwen3-4B-Instruct-2507), the protocol-fit disclaimer for the
  frontier-reference row, and the 8×A800 single-node setup are from that
  fetched text. Neither paper lists a venue. Routed-lead provenance:
  Agentic-OPD was routed by the 2026-12-30 morning sync (triage fold from the
  early-morning architectures pass, [lora-peft-for-rl.md](lora-peft-for-rl.md));
  FrontierSD was routed by the 2026-12-30 morning curriculum pass
  ([curriculum-and-staged-rl.md](curriculum-and-staged-rl.md) search-hygiene
  line). The web-search bridge was rate-limited (429) on the attempt; the
  searches ran as arXiv API sweeps (on-policy distillation, all categories,
  descending; self-distillation × cs.CL; checkpoint × GRPO; multi-teacher ×
  distillation), the same fallback the prior passes used. The reality-check
  re-fetch [2610.19789] is still v1 with no HTML (PDF and TeX source only).
  Surfaced via Agentic-OPD's related-work section, not fetched: Temporal
  Sampling (forgotten-reasoning recovery from multi-checkpoint outputs), the
  merged-checkpoint-as-free-teacher recipe, TurnOPD, MAD-OPD, and AgentPatch —
  queued as reference-mined candidates, fetch before citing. Checked and
  excluded as already registered or cross-registered: PREVENT [2612.45922],
  Keepace.ai 1.5 [2612.46160], Lightning Vision [2612.46155], ModuleFit
  [2612.44671], ReAscent [2612.45062], SparseOPD [2612.45180], the
  advantage-signs study [2612.44503], FS-OPSD [2612.42611], the KL-clipping
  study [2612.42562], LiveOPD [2612.42984], the critique-scale study
  [2612.45732], the soft-prompt interference theory [2612.40580], ConfluxNav
  [2612.34907], the MOPD benchmark [2612.36522], Experts-Generalists
  [2612.36734], SwitchPoint [2612.44306], One Model Two Verdicts [2612.19439],
  STIR [2612.26329], Gradient Eligibility [2612.09666], and CGPL [2612.46251];
  the prior passes' off-lens exclusions re-surfaced unchanged.

- Evening pass 2026-12-30: all three new entries verified against arXiv
  abstract pages fetched this pass (2612.46308 v1, 2611.28719 v1, 2607.15161
  v1); quotes are taken directly from those pages. Robota-PD was additionally
  profiled from its full arXiv HTML (v1): the dual-branch masking rule ("the
  student never imitates the text of the teacher"), the Trajectory-reward
  gating and Boost arithmetic (β=0.35, a_floor=0.25, Â=√((G−m)/m)), the CoT
  dead-zone thresholds and the λ_pen+λ_traj<1 ordering guarantee, the
  Qwen3.8-27B base (all arms; stated only in the full text), the 64-H100 /
  16-GB200 setups, the score-centering staleness correction, and the
  general-capability table are from that fetched text. KMed-31B was
  additionally profiled from its full arXiv HTML (v1): the MOPD² mechanism
  paragraph (per-category routing × log-probability delta against a fixed
  pre-RL reference, citing OPD² [2607.15161] and MOPD [2606.30406]), the
  four-category taxonomy and per-category reward table, the D-ROPD
  rubric-regeneration loop, the MOPD² hyperparameters (100 steps, KL 5e-4,
  truncated IS ratio 2, rollout temperature 1.2, student from the shared init),
  and the length-adjusted HealthBench table are from that fetched text.
  OPD²'s abstract was fetched after KMed's full text named it as the
  delta-signal primary (previously unregistered; Direct-OPD [2607.05394] is a
  different paper by different authors carrying the same construction — both
  verified independently). Routed-lead provenance: Robota-PD was left by the
  2026-12-30 midday architectures pass
  ([reasoning-models-and-rl.md](reasoning-models-and-rl.md) midday leftovers:
  "flagged for the distillation pass"); KMed-31B by the 2026-12-30 midday
  frontier pass ([glm-qwen-recipes.md](glm-qwen-recipes.md): "distillation-note
  territory if any"). The web-search bridge was rate-limited (429) on the
  attempt; the searches ran as arXiv API sweeps (on-policy distillation, all
  categories, descending; self-distillation × cs.CL; multi-teacher ×
  distillation), the same fallback the prior passes used. The reality-check
  re-fetch [2610.19789] is still v1 with no HTML. Checked and excluded as
  already registered or cross-registered: PREVENT [2612.45922], Keepace.ai 1.5
  [2612.46160], CGPL [2612.46251], Lightning Vision [2612.46155], NextUpdate
  [2612.45686], Tiny Chess Networks [2612.45989], ShiftMind [2612.44685],
  SparseOPD [2612.45180], ReAscent [2612.45062], ModuleFit [2612.44671],
  GoodRUA [2612.44628], the advantage-signs study [2612.44503], SVG-OPD
  [2612.42597], FS-OPSD [2612.42611], the KL-clipping study [2612.42562],
  VIVID [2612.38171], SAFER [2612.23791], CoCo-Alpha [2612.23219], CroTab
  [2612.43552], the critique-scale study [2612.45732], the soft-prompt
  interference theory [2612.40580], the MOPD benchmark [2612.36522],
  Merge-Guided MOPD [2612.28478], Depth-MOPD [2612.28238], ConfluxNav
  [2612.34907], Experts-Generalists [2612.36734], SingVL [2612.33738],
  Sumeru-4B [2612.22238, small-model-capacity one-liner], SkipStop
  [2612.25461], PACE [2612.23090], OASIS [2612.30186], the storage-precision
  paper [2612.39602], PREACT [2612.38783], the gradient analysis [2612.40441],
  FORTE [2612.41916], EvoDRL [2612.24603], and the prior passes' off-lens
  exclusions, which re-surfaced unchanged (RPDrive [2612.42345], AMScale-D
  [2612.41739], FeatMode [2612.26988], CoTAG [2612.20154], CARE-OPD
  [2612.16783], WeMM-Embedding [2612.15097], LiveHuman-Omni [2612.42025],
  MF-OPD [2612.41128], FlexVLMs [2612.40807], Closed-Book Thinking
  [2612.28085], MP-OPD [2612.38821], Driving-OPD [2612.38396], CacheFlow
  [2612.38695], and the streaming-video, moderation, and speech hits).

- Overnight pass 2026-12-31: all four new entries verified against arXiv
  abstract pages fetched this pass (2611.05313 v1, 2612.47284 v1, 2612.48423
  v1, 2612.47903 v1); quotes are taken directly from those pages; none lists
  a venue. Routed-lead provenance: MDSKILL was left by the 2026-12-30 night
  prompt-optimization pass (judged out there for its memory-poisoning half,
  "held in kind by Honest Lying," with the OPSD-internalization half routed
  here); C2W was routed by the 2026-12-31 overnight RL pass
  ([reward-design.md](reward-design.md) gaps: "the OPSD privileged-context
  family, distillation-pass territory, constraint-banned here") and surfaced
  independently in this pass's self-distillation sweep. The web-search bridge
  was rate-limited (429) on the attempt; the searches ran as arXiv API sweeps
  (self-distillation, all categories, newest 30; on-policy distillation, all
  categories, newest 25; multi-teacher × distillation, newest 15; warm-start ×
  RL × cs.CL, newest 20), the same fallback the prior passes used. T2I-OPSD
  [2612.47972] and Reprise [2612.48999] were abstract-verified via the API
  feed and judged out with reasons in the gaps. The reality-check re-fetch
  [2610.19789] is still v1 with no HTML. Checked and excluded as already
  registered or cross-registered: Keepace.ai 1.5 [2612.46160], PREVENT
  [2612.45922], ReKey [2612.45908], the critique-scale study [2612.45732],
  MemDist [2612.44208], CroTab [2612.43552], RICA [2612.42666], FS-OPSD
  [2612.42611], the KL-clipping study [2612.42562], Sharpen-OPSD [2612.42559],
  SparseOPD [2612.45180], ReAscent [2612.45062], ModuleFit [2612.44671],
  GoodRUA [2612.44628], the advantage-signs study [2612.44503], LiveOPD
  [2612.42984], the gradient analysis [2612.40441], the soft-prompt
  interference theory [2612.40580], the MOPD benchmark [2612.36522],
  ConfluxNav [2612.34907], Experts-Generalists [2612.36734], CGPL
  [2612.46251], Lightning Vision [2612.46155], NextUpdate [2612.45686], Tiny
  Chess Networks [2612.45989], ShiftMind [2612.44685], SVG-OPD [2612.42597],
  and the prior passes' off-lens exclusions, which re-surfaced unchanged
  (Mochi 2 [2612.44398], d3LLM-v2 [2612.44293], HyperPrune [2612.42791],
  ReferAnything [2612.42564], the video-embeddings study [2612.44878], the
  Speed-Accuracy-Diversity trilemma [2612.41707], the 2KB token [2612.40502],
  the storage-precision paper [2612.39602], MMHealAgent [2612.38997],
  streaming video [2612.36752], moderation [2612.36593], Duet-OPD
  [2612.42664], MF-OPD [2612.41128], FlexVLMs [2612.40807], MP-OPD
  [2612.38821], Driving-OPD [2612.38396], CacheFlow [2612.38695], ForeRoute
  [2612.43259], LiveHuman-Omni [2612.42025], the diffusion-policy papers
  [2612.44457, 2612.36909], ReDAPT [2612.44397], SIEVE [2612.39601],
  GenEAES [2612.33064], DStreamer [2612.04814], CasePlay [2610.24952],
  GeoSVG-RL [2605.25447], Abstract-CoT [2604.22709], RPDrive [2612.42345],
  AMScale-D [2612.41739], FORTE [2612.41916], FeatMode [2612.26988], RITE
  [2612.31749], and the warm-start sweep's pre-2025 hits).

- Midday pass 2026-12-31: all three new entries verified against arXiv
  abstract pages fetched this pass (2608.00782 v1, 2608.09826 v1, 2609.06100
  v4); quotes are taken directly from those pages; none lists a venue.
  Routed-lead provenance: RSTG and SKALD were left by the 2026-12-31
  morning curriculum pass ("teacher-guided and skill-anchored de-zeroing
  through distillation channels, distillation-note territory"); VERPO by
  the 2026-12-31 midday RL pass ([agentic-rl-methods.md](agentic-rl-methods.md):
  "the OPSD standing-ruling family, with the acceptance/locality wrapper as
  the one transferable fragment"); the daVinci-Searcher fragment by the
  2026-12-31 morning synthetic-data pass (the paper itself passed over
  there as SFT-only). The RL pass's 2612.45732 pointer was grep-checked
  against this note before fetching: already registered (2026-12-30
  overnight), so not re-entered. The web-search bridge was rate-limited
  (429) on the attempt; the searches ran as arXiv API sweeps (on-policy
  distillation, all categories, newest 25; self-distillation, all
  categories, newest 25; multi-teacher × distillation, newest 15), the same
  fallback the prior passes used. The reality-check re-fetch [2610.19789]
  is still v1 with no HTML. Checked and excluded as already registered or
  cross-registered: Reprise [2612.48999], FlowMentor [2612.48368], SM-OPD
  [2612.47903], C2W [2612.48423], Pedagogical RL [2612.47284], Keepace.ai
  1.5 [2612.46160], PREVENT [2612.45922], ReKey [2612.45908], the
  critique-scale study [2612.45732], RICA [2612.42666], FS-OPSD
  [2612.42611], the KL-clipping study [2612.42562], Sharpen-OPSD
  [2612.42559], EpiC [2612.40749], MemDist [2612.44208], CroTab
  [2612.43552], ReAscent [2612.45062], SparseOPD [2612.45180], ModuleFit
  [2612.44671], GoodRUA [2612.44628], the advantage-signs study
  [2612.44503], LiveOPD [2612.42984], the gradient analysis [2612.40441],
  the soft-prompt interference theory [2612.40580], the MOPD benchmark
  [2612.36522], ConfluxNav [2612.34907], Experts-Generalists [2612.36734],
  SingVL [2612.33738], GMOPD [2612.32062], Merge-Guided MOPD [2612.28478],
  and Depth-MOPD [2612.28238]; the off-lens exclusions re-surfaced
  unchanged (Judge the Image [2612.49023], the focal-length VLM study
  [2612.47983], T2I-OPSD [2612.47972], CGPL [2612.46251], Lightning Vision
  [2612.46155], NextUpdate [2612.45686], Tiny Chess Networks [2612.45989],
  ShiftMind [2612.44685], SVG-OPD [2612.42597], ReferAnything [2612.42564],
  Duet-OPD [2612.42664], MF-OPD [2612.41128], FlexVLMs [2612.40807],
  MP-OPD/Raster-200k [2612.38821], ForeRoute [2612.43259], FORTE
  [2612.41916], AMScale-D [2612.41739], RPDrive [2612.42345], FeatMode
  [2612.26988], RITE [2612.31749], LiveHuman-Omni [2612.42025], the
  video-embeddings study [2612.44878], the Speed-Accuracy-Diversity
  trilemma [2612.41707], the 2KB token [2612.40502], GeoPlan [2612.41410],
  SlotFree [2612.42548], HyperPrune [2612.42791], d3LLM-v2 [2612.44293],
  Mochi 2 [2612.44398], ReDAPT [2612.44397], and the diffusion-policy
  papers [2612.44457, 2612.36909]).

- Evening pass 2026-12-31: the one new entry verified against its arXiv
  abstract page and full arXiv HTML (v1) fetched this pass (2603.27703 v1, a
  22-page technical report; no venue listed; model publicly available per
  the abstract); quotes are taken directly from those pages ("dynamically
  select the best-performing expert for each specific task", the joint-loss
  composition, the log-probability supervision line, the degradation
  disclosure, and the benchmark numbers). Routed-lead provenance: the
  2026-12-31 12:30 frontier pass ([glm-qwen-recipes.md](glm-qwen-recipes.md)),
  which judged out the recipe half (base unnamed, no AutomationBench-family
  eval) and routed the MOPD half here; a grep of this note confirmed no
  prior registration. KAT's cited OPD source (the Thinking Machines
  on-policy-distillation blog) is a registered seed in
  [reasoning-models-and-rl.md](reasoning-models-and-rl.md); Tree Training
  [2511.00413] and KAT-Coder-V1 [2510.18779] (referenced in the fetched
  text) stay unregistered — infra and predecessor-report territory off this
  note's lens. The web-search bridge was rate-limited (429) on the attempt;
  the searches ran as arXiv API sweeps (on-policy distillation, all
  categories, newest 25; self-distillation × cs.CL, newest 25; multi-teacher
  × distillation, newest 15), the same fallback the prior passes used. The
  reality-check re-fetch [2610.19789] is still v1 with no HTML. Checked and
  excluded as already registered or cross-registered: Reprise [2612.48999],
  FlowMentor [2612.48368], SM-OPD [2612.47903], Pedagogical RL [2612.47284],
  CGPL [2612.46251], Lightning Vision [2612.46155], Keepace.ai 1.5
  [2612.46160], PREVENT [2612.45922], the critique-scale study [2612.45732],
  CroTab [2612.43552], FS-OPSD [2612.42611], the KL-clipping study
  [2612.42562], SparseOPD [2612.45180], ReAscent [2612.45062], ModuleFit
  [2612.44671], the advantage-signs study [2612.44503], LiveOPD [2612.42984],
  the gradient analysis [2612.40441], the soft-prompt interference theory
  [2612.40580], the MOPD benchmark [2612.36522], ConfluxNav [2612.34907],
  Experts-Generalists [2612.36734], SingVL [2612.33738], GMOPD [2612.32062],
  Merge-Guided MOPD [2612.28478], and Depth-MOPD [2612.28238]; the off-lens
  exclusions re-surfaced unchanged (RPDrive [2612.42345], FORTE [2612.41916],
  AMScale-D [2612.41739], RITE [2612.31749], FeatMode [2612.26988], the 2KB
  token [2612.40502], the storage-precision paper [2612.39602], Duet-OPD
  [2612.42664], SVG-OPD [2612.42597], MF-OPD [2612.41128], FlexVLMs
  [2612.40807], MP-OPD/Raster-200k [2612.38821], ForeRoute [2612.43259],
  LiveHuman-Omni [2612.42025], ShiftMind [2612.44685], NextUpdate
  [2612.45686], Tiny Chess Networks [2612.45989], Closed-Book Thinking
  [2612.28085], SOFT [2612.25816], OASIS [2612.30186], and the
  speech/embedding hits).

- Overnight pass 2027-01-01: all five new entries verified against arXiv
  abstract pages fetched this pass (2612.49677 v1, 2612.49359 v1,
  2612.49345 v1, 2609.28145 v3, 2612.50068 v1); quotes are taken directly
  from those pages; none lists a venue (2612.49677's comments field carries
  a code link; 2612.49345 lists "65 pages"; 2612.49359 lists "20 pages, 13
  figures, 38 tables"). Routed-lead provenance: all three were left by the
  2027-01-01 overnight RL pass ([reward-design.md](reward-design.md) and
  [agentic-rl-methods.md](agentic-rl-methods.md) sweep-judgment blocks,
  which name them distillation-pass territory); a grep of this note
  confirmed no prior registration. RL Starts before RL [2609.28145] was
  surfaced by the web-search bridge (which answered this pass) and
  grep-checked unregistered before fetching; the clipped-token study
  [2612.50068] surfaced in the arXiv API self-distillation sweep's
  December 31 stratum. The searches: one web-search query set (distillation
  × agents × RL; RLVR sharpens / SFT expands; warm-start erasure) plus
  three arXiv API sweeps (on-policy distillation, all categories, newest
  25; self-distillation × cs.CL, newest 25; warm-start × RL × cs.CL,
  newest 20). The reality-check re-fetch [2610.19789] is still v1 with no
  HTML (PDF and TeX source only). Judged out this pass with reasons in the
  gaps: FlowTether [2612.50536], DriveOPD [2612.49845], Tikhonov Adapters
  [2612.49813]; SOD [2605.07725] stays survey-nested per the standing
  flag; Keepace.ai 1.5 [2612.46160] posted v2 — ruling unchanged. Checked
  and excluded as already registered or cross-registered: SM-OPD
  [2612.47903], CGPL [2612.46251], Lightning Vision [2612.46155],
  NextUpdate [2612.45686], SparseOPD [2612.45180], ReAscent [2612.45062],
  ModuleFit [2612.44671], the advantage-signs study [2612.44503], LiveOPD
  [2612.42984], FS-OPSD [2612.42611], the KL-clipping study [2612.42562],
  Sharpen-OPSD [2612.42559], MemDist [2612.44208], CroTab [2612.43552],
  the critique-scale study [2612.45732], PREVENT [2612.45922], Pedagogical
  RL [2612.47284], Reprise [2612.48999], FlowMentor [2612.48368],
  Keepace.ai 1.5 [2612.46160], ReDAPT [2612.44397], ImmuneCoT [2612.34353],
  WorldOPD [2612.33946], SDPO [2601.20802], PATH-GRPO [2612.32529], CAFT
  [2610.19367], OPD Before RL [2610.02781], GAPD [2605.29584], OASIS
  [2612.30186], and the prior passes' off-lens exclusions, which
  re-surfaced unchanged (SVG-OPD [2612.42597], Duet-OPD [2612.42664],
  MF-OPD [2612.41128], FlexVLMs [2612.40807], MP-OPD [2612.38821],
  ForeRoute [2612.43259], LiveHuman-Omni [2612.42025], the 2KB token
  [2612.40502], the storage-precision paper [2612.39602], SIEVE
  [2612.39601], GenEAES [2612.33064], DStreamer [2612.04814], CasePlay
  [2610.24952], GeoSVG-RL [2605.25447], Abstract-CoT [2604.22709], and the
  speech/embedding/diffusion-policy hits).

- Midday pass 2027-01-01: both new entries verified against arXiv
  abstract pages fetched this pass (2612.43771 v1, submitted 2026-12-27;
  2610.33667 v2, revised 2026-11-23); quotes are taken directly from
  those pages; neither lists a venue (2612.43771's comments field: "109
  pages, 8 figures, 30 tables," with training/analysis code promised for
  version 2; 2610.33667's: "18 pages, 11 figures" with a code link).
  Routed-lead provenance: Matched Supervision was left by the 2027-01-01
  frontier pass ([glm-qwen-recipes.md](glm-qwen-recipes.md): "not a
  frontier recipe — distillation-note territory, flagged for the next
  distillation pass"; previously passed over by the 2026-12-29 overnight
  RL pass as "single-turn classification"), and SWE-Ladder by the
  2027-01-01 tools pass ([tool-use-training.md](tool-use-training.md):
  "the OPSD/PATH-GRPO ruling family, a routed lead"); a grep of this note
  confirmed no prior registration of either. The SWE-Ladder full-text
  route was attempted and is unavailable (no HTML for v2), so the
  teacher's identity stays abstract-unstated and is flagged inline. The
  reality-check re-fetch [2610.19789] is still v1 with no HTML (PDF and
  TeX source only). The searches: one web-search query set (on-policy
  distillation × agents × RL; matched supervision RL; warm-start SFT vs
  RL erasure) plus three arXiv API sweeps (on-policy distillation, all
  categories, newest 25; self-distillation × cs.CL, newest 25;
  warm-start × RL × cs.CL, newest 20). Judged out this pass with reasons
  in the gaps: MAS-OPD [2609.34234]. Checked and excluded as already
  registered or cross-registered: FlowTether [2612.50536], DriveOPD
  [2612.49845], Tikhonov Adapters [2612.49813], Keepace.ai 1.5
  [2612.46160, v2 — the ruling recorded 2026-12-30 stands], SparseOPD
  [2612.45180], ReAscent [2612.45062], the critique-scale study
  [2612.45732], PREVENT [2612.45922], FS-OPSD [2612.42611], the
  KL-clipping study [2612.42562], Sharpen-OPSD [2612.42559], SM-OPD
  [2612.47903], Pedagogical RL [2612.47284], CroTab [2612.43552],
  ImmuneCoT [2612.34353], OASIS [2612.30186], Closed-Book Thinking
  [2612.28085], SOFT [2612.25816], SkipStop [2612.25461], CGPL
  [2612.46251], Lightning Vision [2612.46155], NextUpdate [2612.45686],
  Reprise [2612.48999], FlowMentor [2612.48368], ReDAPT [2612.44397],
  PATH-GRPO [2612.32529], CAFT [2610.19367], GAPD [2605.29584], and the
  prior passes' off-lens exclusions, which re-surfaced unchanged (SIEVE
  [2612.39601], GenEAES [2612.33064], DStreamer [2612.04814], CasePlay
  [2610.24952], GeoSVG-RL [2605.25447], Abstract-CoT [2604.22709], the
  storage-precision paper [2612.39602], the 2KB token [2612.40502], and
  the speech/embedding/VLM/serving hits).

- Evening pass 2027-01-01: the one new entry verified against its arXiv
  abstract page and full arXiv HTML fetched this pass (2609.23697 v5,
  revised 2026-12-31; eleven authors, Tencent Shanghai Innovation
  Institute; no venue listed; code link in the comments field); quotes are
  taken directly from those pages (the routing critique, the
  displacement/calibration/weighting definitions, the
  91.5%/98.0%/54.4%/54.5% closure figures, the SmolLM3-3B OpenMOPD setup
  and DeepSeek-R1-Distill-Qwen-7B transfer arm, the ablation deltas
  (−3.06/−1.28/−0.05/−0.92), the γ=7 default with E[max w] 0.74-0.83, the
  +7.3% GPU-hour and 1.3 GPU-hour calibration figures, the 6.33-vs-4.08
  displacement example, and the limitations-paragraph quotes). ReOPD
  [2612.26675 v1] was fetched from its abstract page and judged out
  (cs.RO; reasons in the gaps). ReToolSQL [2608.27796 v1] was fetched from
  its abstract page and logged as a one-liner on the standing ablation
  open (its 74.32/73.66 EX figures and the coverage/conversion claim are
  abstract-reported, single-run, no variance reporting). The
  reality-check [2610.19789] re-fetch is still v1 with no HTML (PDF and
  TeX source only); this pass additionally fetched the official codebase
  README (github.com/aim-uofa/Self-Distillation-AgentRL, whose citation
  block names eprint 2610.19789) for the method list and model sizes
  logged in the gaps — repository-read, not paper-read, and flagged as
  such. The searches: two web-search query sets (multi-teacher and
  on-policy distillation × agents × RL; warm-start/SFT-vs-RL erasure;
  self-distillation GRPO). Checked and excluded as already registered or
  cross-registered: WorldOPD [2612.33946], MOPD [2606.30406], GMOPD
  [2612.32062], the multi-teacher update study [2610.02179], HI-OPD
  [2612.37194], RL Starts before RL [2609.28145], MAS-OPD [2609.34234,
  judged out this day], the reality check [2610.19789], SDPO [2601.20802],
  ASTER [2602.01204], and this note's SDAR, Skill-SD, RLSD, and ICSD
  entries, which the fetched reality-check repository names among its
  re-graded methods.

- Overnight pass 2027-01-02: the one new entry verified against its arXiv
  abstract page fetched this pass (2610.11519 v2, revised 2026-12-31; two
  authors; no venue listed; v1 submitted 2026-10-08); quotes are taken
  directly from that page (the bounded one-step reward / state-value
  subtraction / within-response centering definitions, the zero-mean
  property and verifier-mean ownership lines, the CoRA description, the
  24-comparison / Avg@8 / Pass@8 figures, and the strong-solver diagnosis).
  Routed-lead provenance: one-lined in
  [lora-peft-for-rl.md](lora-peft-for-rl.md) by the 2027-01-01 evening
  architectures pass ("the advantage-channel OPD family (Robota-PD / OPHD
  class)... v1 posted Oct 8, before every sweep window") and routed to this
  note; a grep of this note confirmed no prior registration. The
  reality-check re-fetch [2610.19789] is still v1 with no HTML. The
  searches: one web-search query set (on-policy distillation × agents × RL;
  multi-teacher distillation from RL parents; SFT warm-start vs RL erasure)
  plus four arXiv API sweeps (on-policy distillation, newest 20;
  self-distillation × cs.CL, newest 25; warm-start × RL × cs.CL, newest 15;
  multi-teacher × distillation, newest 15). Checked and excluded as already
  registered or cross-registered: SM-OPD [2612.47903], Pedagogical RL
  [2612.47284], PREVENT [2612.45922], the critique-scale study [2612.45732],
  CroTab [2612.43552], FS-OPSD [2612.42611], the KL-clipping study
  [2612.42562], VIVID [2612.38171], Jupiter [2612.35406], CoSD [2612.35151],
  SAFER [2612.23791], SkipStop [2612.25461], ModuleFit [2612.44671], ReAscent
  [2612.45062], SparseOPD [2612.45180], the advantage-signs study
  [2612.44503], LiveOPD [2612.42984], GoodRUA [2612.44628,
  agentic-rl-methods], Overthinking Contagion Collapse [2612.49677], the
  clipped-token study [2612.50068], TrustMOPD [2609.23697], PATH-GRPO
  [2612.32529], CAFT [2610.19367], OPD Before RL [2610.02781], GAPD
  [2605.29584], the soft-prompt interference theory [2612.40580],
  Experts-Generalists [2612.36734], ConfluxNav [2612.34907], GMOPD
  [2612.32062], Merge-Guided MOPD [2612.28478], Depth-MOPD [2612.28238], and
  the MOPD benchmark [2612.36522]; the sweeps' judged-out and off-lens hits
  are logged in the gaps.
