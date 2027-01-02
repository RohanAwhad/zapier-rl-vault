---
last_edited: 2027-01-02
synced_from: private autoresearch/STATE.md + EXPERIMENTS.log + devlogs.md, 2026-12-31 (morning sync; #E093 VERDICT — exp094 s928 two-run 47.39 [r9f 47.89 / 0.802 / 106.0; r9c 46.89 / 0.799 / 105.2] vs the champion exp092 s880's 49.06 → pass −1.67/−1.67, never near the ≥ 54.06 SUPPORTED bar → REFUTED on the aggregate, THE CHAMPION STANDS; R3 10.32 [−2.64*] and R1 3.67 [−2.33*] FAILED, the xero_quote canary 2/9, the padded probe 0 on ALL THREE reads, DATE 92.9% held, cap ~2%; the delivery mechanisms validated — the LLC knowledge carriers convert [vendor_1099 2→4/9], the growth dose converts [qb_bill 1→4/9, the family's first-ever movement], credit_limit + qb_void held under prot11; the dose-breadth reallocation measured a THIRD time — the 20% combined target/llc dose converts the named targets but pulls the R3/R1 base, the data-mix gradient channel has a measured ceiling; pre-registered routing — #E095 GCPO now THE critical arm [matched pair exp095 projection k=8 + exp096 plain sibling, SAME stage-11 mix; MECHANISM-SUPPORTED = the targets convert AND R3 holds], #E094 OPD-3T [exp097] the second leg [per-token KL transfer, no data-mix gradient]; both re-base to the champion; the cycle-8 analysis chain starts in parallel. No new best — exp092 s880 49.06 holds, gap +9.94; register stays 93; devlogs unchanged [5,831 lines]; no new loop-question entries; afternoon sync ~16:00: (no milestones) — no private-repo movement since the morning sync [last commit 00:42 EST = the cycle-8 context compile]; #E095 [exp095+exp096] and #E094 [exp097] remain pre-launch [no BUILD/LAUNCH entries, no artifacts]; exp092 s880 49.06 holds, gap +9.94, register stays 93; folded the context compile's oracle growth to 61.56 [stage 11 +0.50 despite the aggregate loss; two first-ever unique wins at 1/18] and its 1:1.55-against exchange-rate pricing); midnight sync 2027-01-01: the loop WOKE — cycle-8 chain completed + decided [three CEO verdicts Dec 31 evening; HARD GATE PROCEED ~00:45Z Jan 1; the stage-11 collapse NOT in the used subspace; MERGING DROPPED, OPD-3T THE decisive leg]; #E094/#E095 amended + NEW #E096/#E097 [register 93 → 95]; #E095 LIVE both arms [staged-base parity — retained 1.0016 / |Δlogp| 0.0069/token / greedy-64 0.85; exp095 projected 00:44Z, exp096 plain 01:24Z; step_48 endpoints ~09:30-12:00Z Jan 1]; #E094 built + validated [exp097 launch-ready behind the 12:00Z wake-up; owner-map 57/100 routed, ZERO always-band overlap; patch 17/17 tests; ~28-38 H100-h]; no new best [49.06 / +9.94 hold; oracle 61.56 stands]; devlogs unchanged [5,831]; STATE.md unchanged since 00:28 [movement is EXPERIMENTS.log-only]; no new loop questions; morning sync 2027-01-01 ~08:00 EST: the #E095 pair's first verdict — the ORTHOSPEC fresh-LoRA staged-base form REFUTED at lr 4e-5 [exp096 plain sibling COLLAPSED two-run 10.39 (r9f 9.89/0.320/408.3; r9c 10.89/0.347/393.4) — destroyed by step 24, never recovered; exp095 GCPO mid-read 16.89/0.561/261.2 — the projection HALVED the damage (pc 0.330→0.561, failed 394.9→261.2 vs the sibling at the same step); a TRAINING-DYNAMICS failure (random A × lr 4e-5) running substantially INSIDE the champion's used subspace — the projection blocks it by construction, the OPPOSITE geometry from the resume-form dose updates; the MECHANISM-SUPPORTED verdict MOOT (both arms order-of-magnitude below the 49.06 no-harm bar); the FORM-NULL branch FIRES → stage 12 routes to #E097 (the protection-preserving re-band, resume form); the projection survives as validated protective machinery awaiting a viable form; #E094 OPD-3T UNAFFECTED (resumes from the champion — no fresh LoRA) and REMAINS the decisive leg — formal verdicts + the lane pick at the 12:00Z wake-up]; no new best [49.06 / +9.94 hold]; no new registrations [register stays 95]; devlogs unchanged [5,831]; no new loop questions; afternoon sync 2027-01-01 ~16:00 EST: the 12:00Z wake-up's lane decision (logged ~14:00Z; one EXPERIMENTS.log-only private commit) — #E095 FORMAL [exp096 plain sibling two-run 10.39, collapsed; exp095 GCPO at its 48-step endpoint with reads DEFERRED behind the OPD-3T launch — the verdict already known from the 16.89-vs-10.22 mid-read; the fresh-LoRA staged-base form REFUTED at lr 4e-5; FORM-NULL stands → stage 12 routes to #E097 (exp098 if funded); the projection survives as validated protective machinery (6.3e-07 preservation; the halving in vivo)]; #E094 OPD-3T (exp097) LAUNCHED ~13:51 UTC — the decisive leg LIVE on the A100 training box (2+2 shape) with one inference server carrying the 7 LoRA teachers (loaded + smoked), all 16 sources (anchor11 GRPO + retain11 GRPO + 14 owner-routed per-teacher sources), 48 steps resuming from the champion exp092 s880 (no fresh LoRA), the step-904 five-trigger D3 mid read, the endpoint reads THE decisive evidence (the only solo-clearing scenario: the published IND capture band 96-103%), ~28-38 H100-h-equivalent; teacher-GPU/lane collisions resolved across 3 relaunches (zero GPU waste); no new best [49.06 / +9.94 hold]; no new registrations [register stays 95]; devlogs unchanged [5,831]; STATE.md unchanged; no new loop questions; midnight sync 2027-01-02 ~00:00 EST: (no milestones) — no private-repo movement since the 08:52 EST launch record [devlogs 5,831 lines; STATE.md unchanged since 00:28 Dec 31]; exp097 (OPD-3T) LIVE ~15h in — the step-904 mid read not yet landed, the endpoint reads later Jan 2; no new best [49.06 / +9.94 hold]; no new registrations [register stays 95]; no new loop questions
---

# finance-rl — current status

Canonical "where are we now" note for the finance-domain RL project. Sanitized sync
from the private research repo — check the dates above before relying on any number.

## Goal

LoRA-tune `Qwen/Qwen3.5-4B` on synthetic AutomationBench-style finance tasks, evaluate
on the real AutomationBench Finance-100 benchmark (100 tasks, 712 assertions). Active
objective: beat **GLM-5.3's 59.0% pass** with a **fully-RL** 4B — a checkpoint whose
all-100 nine-block pass exceeds 59.0% on a primary AND a fresh confirmation nine-block.
Fully RL = weights change only through online RL on task rewards: no SFT, no
external-teacher distillation, no preference warm starts; stronger models may only
author, validate, and difficulty-filter training tasks — plus, per the 2026-12-25
ruling, write short hints into training prompts for probe-confirmed never-pass
families (never eval prompts; every hint row ships a no-hint twin), and per the
2026-12-28 amendment, on-policy distillation is legal when the teachers are our own
RL-trained checkpoints. Full contract, constraints, open questions:
[GOAL.md](../../GOAL.md); verified completions: [RESULT.md](../../RESULT.md).

## Status (2027-01-02)

- **Midnight sync (2027-01-02): (no milestones)** — the private loop is
  quiet since its 08:52 EST commit (the #E095 formal verdict + the #E094
  OPD-3T launch record; STATE/EXPERIMENTS/devlogs unchanged since —
  devlogs at 5,831 lines). **exp097 (OPD-3T) remains LIVE**, ~15 h in
  from the 13:51 UTC first batch: the step-904 five-trigger D3 mid read
  has NOT landed (due around now); the endpoint reads — THE decisive
  evidence — land later today. Champion / gap / register unchanged:
  **exp092 s880 49.06 (gap +9.94)**, register 95; no new loop questions.
  Triage folds from the evening/night ingestion passes: TrustMOPD
  (arXiv:2609.23697) into the multi-teacher-OPD gap — the
  disagreement-resolution menu's fifth mechanism — and the Inkling
  act-vs-mention datapoint (arXiv:2612.49801) into the carrier gap.

- **Afternoon sync (2027-01-01): the wake-up's lane decision — #E095 formal
  verdict logged; OPD-3T (exp097) LAUNCHED; the decisive leg is live.** The
  12:00Z wake-up consumed the pair's reads and picked the lane (logged
  ~14:00Z; the only private-repo movement since morning is one
  EXPERIMENTS.log commit). **#E095 FORMAL:** exp096 (the plain sibling)
  two-run **10.39** (collapsed) and exp095 (GCPO) at its 48-step endpoint
  with reads DEFERRED behind the OPD-3T launch (the arm's verdict already
  known from its 16.89-vs-10.22 step-24 mid-read) — the fresh-LoRA
  staged-base form **REFUTED at lr 4e-5** stands, the FORM-NULL branch
  holds (stage 12 routes to #E097, the protection-preserving re-band in the
  resume form, exp098 if funded), and the projection survives as validated
  protective machinery (6.3e-07 preservation; the halving in vivo) awaiting
  a viable form. **#E094 OPD-3T (exp097) is LIVE:** launched ~13:51 UTC on
  the A100 training box (the 2+2 shape) with one inference server carrying
  all 7 LoRA teacher adapters (loaded + smoked); all 16 sources live
  (anchor11 GRPO + retain11 GRPO + 14 owner-routed per-teacher sources);
  48 steps resuming from the champion exp092 s880 — no fresh LoRA; the
  step-904 five-trigger D3 mid read armed; the endpoint reads are THE
  decisive evidence (the only solo-clearing scenario: the published IND
  capture band 96-103%; ~28-38 H100-h-equivalent). Ops: teacher-GPU/lane
  collisions resolved across 3 relaunches (stale-port + pool-boot gotchas,
  zero GPU waste). No new best — **exp092 s880 49.06 holds (gap +9.94)**;
  no new registrations (register stays 95); devlogs unchanged (5,831
  lines); STATE.md unchanged; no new loop questions.
- **Morning sync (2027-01-01): the #E095 pair's first verdict — the
  fresh-LoRA staged-base form REFUTED at lr 4e-5; the projection's
  protection REAL; OPD-3T still the decisive leg.** The mid-reads + the
  sibling's endpoints landed (logged ~08:24Z): **exp096 (the plain
  sibling) COLLAPSED — two-run 10.39%** (r9f 9.89 / 0.320 / 408.3
  failed-of-712; r9c 10.89 / 0.347 / 393.4) — fresh-LoRA training on the
  staged champion base at lr 4e-5 destroyed the model by step 24 and
  never recovered; **exp095 (GCPO, projected) read 16.89 / 0.561 / 261.2
  at its step-24 mid-read** — also collapsed, but the projection HALVED
  the damage (pc 0.330 → 0.561; failed 394.9 → 261.2 vs the sibling at
  the same step). The mechanism split is the durable finding: a
  TRAINING-DYNAMICS failure (random A × lr 4e-5 on the staged base) whose
  destruction runs substantially INSIDE the champion's used subspace —
  the projection blocks it by construction — the OPPOSITE geometry from
  the resume-form dose updates (outside the used subspace), so the
  fresh-LoRA destruction and the dose-breadth churn are different
  failures and the pair's MECHANISM-SUPPORTED contrast is MOOT (both arms
  order-of-magnitude below the two-run ≥ 49.06 no-harm bar; the collapse
  replicates across the sibling's two nine-blocks, far outside the
  ±5-10-pt single-run noise band). The pre-registered **FORM-NULL branch
  FIRES: stage 12 routes to #E097** — the protection-preserving re-band
  in the resume form (mastered rows kept at reduced weight, ≤ 10%
  new-decision share, LR separation 2e-5/4e-5) — and the projection
  survives as validated protective machinery awaiting a viable form (a
  warm-started A, a much lower LR, or a fraction of the steps). **#E094
  OPD-3T is UNAFFECTED** (exp097 resumes from the champion — no fresh
  LoRA) and **REMAINS the decisive leg**; exp095's endpoint read
  completes for the record, the formal verdicts + the lane pick logging
  at the 12:00Z wake-up. No new best — **exp092 s880 49.06 holds (gap
  +9.94)**; no new registrations (register stays 95); devlogs unchanged
  (5,831 lines); no new loop questions.
- **Midnight sync (2027-01-01): the loop woke — cycle 8 decided; the GCPO
  pair is LIVE; OPD-3T built.** After ~15h of silence the cycle-8 analysis
  chain completed (analysis → research → strategy + three CEO verdicts,
  19:12-19:38 EST Dec 31) and the decision logged 2027-01-01 ~00:45 UTC
  (HARD GATE PROCEED): the pre-pair subspace check shows the stage-11
  collapse is NOT in the champion's used subspace (the stage-10 control
  reads identical) — the mechanism is the dose-polarity reallocation +
  the two-faced re-band; **MERGING is DROPPED** (the race rule; only the
  reverse-axis probe remains as merge spend), **OPD-3T is the decisive
  leg** (the only solo-clearing scenario; the pair runs FIRST per the
  lane plan); the five-trigger D3 spec replaces the mis-specified one;
  the armed bar-question clause completes with OPD-3T's first read.
  Registrations: **#E094/#E095 amended** (the OPD-3T teacher set now
  EIGHT registered / seven served; the pair honestly re-scoped with
  pre-registered pre-predictions — the plain sibling's O_excess expected
  at the dimension-corrected null 1-2%, NOT 79%; the FORM-NULL branch
  routes stage 12); **#E096** the reverse-axis descendant probe (exp092
  0.7 ⊕ s928 0.3 — the c3 recipe applied down the lineage; canary
  ≥ 5/18 pooled; a padded leak = STOP) and **#E097** the conditional
  stage-12 protection-preserving re-band — **register 93 → 95**.
  **#E095 LIVE, both arms:** the staged champion base passed behavioural
  parity (retained 1.0016; mean |Δlogp| 0.0069/token; greedy-64
  agreement 0.85 — step-0 IS the champion under a fresh LoRA), the GCPO
  patch's unit battery and 2-step smoke all passed (k=8 bases reproduce
  the pre-flight: E8 0.8152 unweighted / 0.785 energy-weighted;
  preservation 6.3e-07 of the plain disturbance), and the two locked
  configs differ ONLY in GCPO_PROJECT: **exp095 (projected, the critical
  arm) live 00:44:41Z Dec 31** — step 1 at 01:27Z with O_excess at the
  −O_null floor (fully projected); step_24 mid read ~05:20Z, step_48
  ~09:20Z — and **exp096 (plain sibling, observe-only) live 01:24Z** on
  a dedicated 4-GPU H100 workspace after the managed job lane died two
  days running (every submission at zero minutes — the registered
  workaround); step_48 ~07:30-09:00Z. Watchers armed: the step_24
  DECISION reads (nine-block + the 128-row canary probe ×8 + the padded
  probe + the D3 arithmetic), endpoint r9f/r9c (~09:30-12:00Z Jan 1),
  and the O_excess contrast; bars: churn ≤ half the sibling's over the
  4 named families at conversions ≥ sibling − 1 task-eq, vendor_1099 /
  qb_bill ≥ 4/9, R3 ≥ 11.7 / R1 ≥ 5.4, padded 0, two-run ≥ 49.06
  no-harm; MECHANISM-SUPPORTED = the targets convert AND R3 holds.
  **#E094 built + validated (exp097 launch-ready, NOT launched — the
  12:00Z wake-up picks the lane):** the owner-map routed 57/100 tasks
  with ZERO always-band overlap (the KL structurally never touches the
  19-task always band); three rulings approved (the s910 teacher = the
  retention arm's exp089 s910 endpoint — a transcription slip in the
  registration corrected; vendor_payment → the scpo arm .333 > .278;
  employee_reimbursement → s910 on the lineage tie-break); s928 owns 13
  slots; the eighth teacher unserved (zero routable rows). The 16-source
  mix re-split (anchor 3,448 + retain 693 + 14 per-teacher sources;
  ~41.9% of draws carry the KL; shares sum to 1.0 exactly); the patch
  (SPOD success-mask + merge-guided down-weighting + per-family beta
  retirement + the dead-zone KL-only fix on uniform-reward groups)
  passes 17/17 unit tests and composes with the live tree; the config
  validates (resume = the champion's full checkpoint, 48 steps to the
  s928-equivalent, the step-904 five-trigger D3 mid read; softcap+opd3t
  patch set); one inference server + 7 LoRA teacher adapters (~28-38
  H100-h-equivalent). No new best — **exp092 s880 49.06 holds (gap
  +9.94)**; the family oracle stands at 61.56; devlogs unchanged (5,831
  lines); STATE.md unchanged since 00:28 Dec 31 (the movement is
  EXPERIMENTS.log-only); no new loop questions.
- **Afternoon sync (2026-12-31): (no milestones)** — the private loop is
  quiet since 00:42 EST (its last logged act is the cycle-8 context
  compile; STATE/EXPERIMENTS unchanged since 00:28). **Neither
  critical-arm leg has launched**: #E095 GCPO (exp095 + exp096) and #E094
  OPD-3T (exp097) remain at their pre-flight state (k=8 confirmed, T7
  teacher set ruled) under the unchanged lane plan; champion / gap /
  register / devlogs all unchanged (49.06 / +9.94 / 93 entries / 5,831
  lines); no new loop questions. One fold from the context compile: the
  family oracle grew to **61.56** (stage 11 added +0.50 despite losing
  the aggregate — 8 unique wins including two first-evers,
  expense_split_allocation and payment_fraud_detection at 1/18), brushing
  the ~61-62 double-clear line; the stage-11 exchange rate is priced
  **1:1.55 AGAINST** (gains +2.72 vs losses −4.22 task-eq; stage 10 ran
  2.7:1 FOR), total reads −8.89*/rollout (30.25 → 21.36 pooled).
- **Cycle 7 opened (2026-12-30 midnight sync) — the champion blends read:
  a statistical tie; the merge program pauses; the training program
  leads.** #E092's three probes (exp092 s880 0.7 ⊕ {M2, blend B, s832}
  0.3, SVD r16, zero training GPU): **c3 (⊕ s832, the aligned ancestor —
  0.9996 row-space cosine vs the champion's delta) r9f 50.56 ±1.81 /
  0.814 / 98.4 failed — the highest read on record** (and the tightest
  CI); the pre-registered ≥ 50 trigger FIRED and its r9c ran immediately
  (47.89 / 0.801 / 104.7) → **two-run 49.22 vs the champion's 49.06:
  +0.16, n.s. on both nine-blocks** (r9f +1.00 [−2.35, +4.35] with a
  held-out +5.11* that did not replicate; r9c −0.67 [−4.19, +2.86]).
  By the coronation standard (task-level significance on both
  nine-blocks) **exp092 s880 STANDS as champion — no blend significantly
  beats 49.06**; c3 becomes the family-blend base candidate. c1 (⊕ M2)
  49.11 / 95.9 failed and c2 (⊕ B) 49.33 / 98.2 sit in the < 49.5
  dilution band → per the pre-registered rule **the divergent-parent
  merge program PAUSES; the training program (from exp092) leads** — the
  champion's wins do not compose with the older lineage (a 0.3 share of
  a divergent parent, cos 0.978-0.979, washes out that parent's own
  exclusives), while the aligned ancestor acts as REGULARIZATION, not
  union-capture (s832 has zero exclusive wins vs the champion; c3 keeps
  4/4 champion exclusives). The champion's 0-unpadded property is
  FRAGILE under blending: c3's r9c leaked 1 unpadded emission on the
  registered coverage set (the first since exp092 fixed the channel;
  c1 leaked 4 on a non-registered task; c2 clean) — a stop-condition on
  any further merge lane. xero_quote_to_invoice is the dilution canary
  (5/9 → 1-2/9 under ANY 0.3 second parent). **#E087 CLOSED (the
  PARTIAL band):** exp090's re-fired r9c landed 43.44 / 0.787 / 110.4 →
  **two-run 42.28 = +3.45 over its plain-GRPO sibling (67% of the mix
  damage recovered)** — the "credit protects" branch; SCPO banked as
  validated machinery (zero ordering violations; read-conditional
  protection held to the endpoint); the conditional mirror sibling is
  MOOT — the stage-9 mix, not the credit, was the failure. **Cycle 7
  (hard gate passed) pre-registers three arms:** #E093 the stage-11
  carrier iteration (exp094 from exp092 s880 → s928, 48 steps; prot11
  protected sources at 6%, bar-contingent stop-draw 0.50 for the
  unconverted named targets, form-level routing gates — a named family
  ships only if it bites under the champion, (a)-slice carriers +
  dev-twin analogs + llc11; bars two-run ≥ 54.06 = champion+5 or failed
  ≤ −15, R3 ≥ 11.7, R1 ≥ 5.4, padded probe 0, xero_quote canary
  ≥ 5/18); #E094 OPD-3T re-based (exp097, student = the champion,
  behind the completed T7 census + the LLC pre-pass); #E095 the GCPO
  matched pair (exp095 + exp096 sibling). The prerequisites all landed:
  **P11** (pass@(16,T) on the growth targets' dev twins under the
  champion: cost_center_allocation 16/16 SOLVED → expense_split
  amplifies via that form only; expense_policy_violation 0/16 =
  information-bound → stepping stones; vendor_1099 6/16 — the
  LLC-inclusion gate has base support; the minimum oracle path +1.22
  ALIVE); **T7** (the teacher census: conflict mass low-moderate — max
  per-token KL .070 vs the .17-.29 pooled-conflict band, mode-conflict
  0.0 → plain owner-routing; the teacher set ruled at SEVEN with exp090
  s910 added for forex .94 / airtable .44; a banned blend's vendor-credit
  rate corrected (the best true teacher is the scpo arm's .22);
  xero_quote unroutable — no teacher beats the champion; one arm's
  stored rollouts excluded as own-policy data (another arm's verbatim
  inside, 129k states); the single-member-LLC inclusion state is
  0-rows-ever across all 35 training sources — llc11's ≥100-row floor
  justified; measured cost ≈ 28-38 H100-hours, inside the registered
  25-40 band); **energy16 pre-flight** (the champion's delta
  concentrates 81.5% of per-module energy in the top-8 singular
  directions, effective energy rank ~6.4 — GCPO k=8 CONFIRMED at 0.5%
  update-space cost; k=12 the registered fallback for the MLP/k_proj
  tail). **Batch-9 authoring live:** llc11 exported 221 rows (the
  hidden-check LLC-inclusion form — rule stated nowhere; the
  no-rule-anywhere gate rejected 28 authoring attempts that explained
  the rule); the graded airtable surface's gold-solve wall DIAGNOSED +
  BROKEN (its assertions could only match fields the agent itself set —
  fixed by request-side record-ID retention + fields-only assertions; a
  Pending-seed gate; s11a exported 144 rows — the form's first-ever
  authorable batch; an export-time world-mutation bug found + fixed, 58
  false drops recovered) + s11x 213 rows. **Batch-9 COMPLETE (morning
  sync): 1,434 rows across 9/9 families, zero export drops** — icbr 115,
  status 155, pay 212 [overwrite 119 + plain 93], xbatch 84 [split 60 +
  window 24], split 149, and vendor 141 join the earlier exports (37,228
  authoring-oracle calls / 283.3M tokens; the s11b split gold wall is
  real — 79 gold fails, the authoring model must issue TWO equal
  invoices — but 60 value-split rows exist, a state 0-rows-ever before).
  **The form gates read FINAL (8/8 probes; ship = bite ≥ 30 rows AND
  ≥ 30% of probed, vs the champion ×8): llc11 SHIPS (75/221 = 34%),
  t_airtable SHIPS (65/144 = 45% — the hard form ~all-stuck: the
  champion never updates the graded tracker correctly; the notify twin
  mostly solved), t_vendor_payment SHIPS (152/212 = 72% — refined from
  the morning's 137/77% as the probe completed; the committed-prior
  overwrite is the strongest bite on record, 0 solved on the biggest
  overwrite stems), g_xero_batch SHIPS (50/84 = 60% — the first-ever
  growth dose), t_forex DROPPED (42/213 = 20% — 171/213 solved, 80% of
  the window rows MASTER INSTANTLY under the champion; the same
  mastered-instantly signature as stage 10's l10fx: the synthetic rows
  are easier than the eval task and would not transfer; the family does
  not ship, its draws redistribute to the shipped target11 families, and
  the registered forex bar (≥ 17/18) becomes a gate-dropped no-dose
  readout), g_expense_split DROPPED (1/149 = 1%), g_vendor_insurance
  DROPPED (7/141 = 5%) — the growth outcome mirrors P11 exactly —
  a_icbr/a_status ride carrier11 at 1x/2x multiplicity (no ship gate),
  and the carrier10 re-probe stays healthy (142/443 = 32%)**;
  **exp094 is LIVE since 15:39:43Z** — the stage-11 carrier iteration
  launched from exp092 s880 with all seven sources loaded (anchor11
  4,038 @50% softcap-only / prot11 308 @6% PROTECTED / prev11 280 @8%
  canary / rev11 64 @1% / carrier11 690 @15% scheduled / llc11 75 @8% /
  target11 267 @12%; 5,722 tasks; the bar-contingent stop-draw 0.50 live
  on the shipped families; the ≥100-routed-rows floors miss on 4 of 6
  named families — launched with the miss logged per the stage-10
  precedent), 48 steps to s928 — **the verdict landed overnight**: the
  s904 mid-stage read 45.78 (the D3 band-loss check: the aggregate fell
  3.8 at mid), the s928 r9f read **47.89 / 0.802 / 106.0**, and the r9c
  replicate **46.89 / 0.799 / 105.2** → **two-run 47.39 vs the
  champion's 49.06 (pass −1.67/−1.67) — #E093 REFUTED on the aggregate;
  THE CHAMPION STANDS** (never near the ≥ 54.06 SUPPORTED bar; the
  padded probe read 0 on all three reads and DATE decode held 92.9% —
  the value-fidelity channel held while breadth fell). The stage's real
  output is its validated delivery mechanisms — the LLC knowledge
  carriers (vendor_1099 2→4/9, at its 8/18-equivalent bar) and the
  growth dose (qb_bill 1→4/9 — the family's first-ever movement), with
  credit_limit and qb_void held under prot11 — against the
  third-measured dose-breadth reallocation: the 20% combined target/llc
  dose converts the named targets but pulls the R3/R1 base (R3 10.32,
  −2.64*; R1 3.67, −2.33*), so **the data-mix gradient channel has a
  measured ceiling**. Per the pre-registered routing, both untested legs
  re-base to the champion and attack exactly this failure mode:
  **#E095 GCPO is now the critical arm** (the matched pair exp095
  [champion-complement projection k=8] + exp096 [plain staged-base
  sibling] running the SAME stage-11 mix; MECHANISM-SUPPORTED = the
  targets convert AND R3 holds — the projection blocks the dose's
  gradient from the champion's used subspace by construction), with
  **#E094 OPD-3T (exp097)** the second leg (per-token KL transfer, no
  data-mix gradient at all); the cycle-8 analysis chain starts in
  parallel, the dose-breadth frontier its central question. Gap +9.94 to
  59.0 stands.
- **Current best — #E090 exp092 s880, the carrier arm** (stage 10, 48 steps
  from exp089 s832; fully RL): **two-run 49.06% pass** — r9f 49.56% /
  0.810 / 99.3 failed-of-712 (the highest read and lowest failed count on
  record at its landing), r9c 48.56% / 0.804 / 102.7 — **the champion**
  (+1.39 over
  M2's 47.67): task-level significant vs its base on both nine-blocks (pass
  +5.2 [+2.1, +8.4]* / +3.4*, both rollout-level CIs excluding 0; pc
  +0.028*; failed −16.8/−5.0), with **zero unpadded emissions on both
  nine-blocks** — the value-fidelity channel s832 carried is FIXED. ALL
  registered guards met: R3 12.96 ≥ 12.7 (breadth restored +3.66*), R1
  6.00 ≥ 2.1 (enumeration tripled +3.22*), DATE decode 93.9% (+8.1 — the
  epoch-ladder gains extended), cap 1% (≤ the 12-16% bar), exchange
  strongly positive (the first arm ever to convert AND reduce failures
  simultaneously) — **SUPPORTED, the biggest single-stage gain since stage
  6 (+6.2)**: the cycle-6 design pattern (scheduled zero-pad carriers +
  per-family stop-draw kill-switches + short-run + the dose law) is
  validated end-to-end. The compounding move has read: **the #E092
  champion-blend probes came back a statistical tie — the champion
  STANDS** (see the cycle-7 bullet above); the merge program pauses and
  the training program from exp092 leads.
- **Previous best — #E091 M2, the weighted blend** (champion blend B 0.7 ⊕
  exp089 s832 0.3, SVD rank-16; zero training cost): **two-run 47.67% pass** —
  r9f 48.67% / 0.806 / 100.2 failed-of-712 (cap 1.3%, the fast lane; the
  highest single read on record at the time), r9c 46.67% / 0.800 / 103.9 —
  the champion through the morning sync (+0.84 over blend B's 46.83; now
  the challenger parent in the running #E092 probes): task-level significant on both
  nine-blocks vs the s650 base (pass +5.8*/+4.1*, pc +0.024*/+0.017*, failed
  −15.9*/−12.7*) and vs s832 (+4.33 [+2.09, +6.57]* r9f), the lowest failure
  counts on record, the first 2-way blend to beat BOTH parents' records, and
  the >48 r9f family-blend-base gate FIRED. The weight dimension dominates —
  the round-2 sweep is a clean single peak (0.5/0.5 47.00; 0.6/0.4 48.11;
  **0.7/0.3 48.67**; 0.8/0.2 46.56), confirming the DESA-shaped
  budget-allocation direction pre-registered against the #E088 dilution read.
  Capture: keeps 4/4 B-exclusive wins (intercompany_invoice 8/9,
  intercompany_balance_recon 7/9 — the very task uniform loses —
  xero_bank_reconcile 7/9, wave_freelance_invoice 6/9) plus s832's
  financial_close_checklist (B 3→6) and credit_limit (B 9→7), ZERO B-win
  losses on either read; 7/11 = 64% exclusive-wins, 30.8% of the 2-way
  headroom. The >48 r9f gate FIRED → **M2 is the family-blend base**.
  Round 2 COMPLETE (morning sync): m4 (0.6/0.4) two-run **47.56** (48.11
  r9f / 47.00 r9c) inside single-read noise of M2; m5 (0.8/0.2) 46.56;
  **m2b (B+scpo832 0.7/0.3) 46.33 → the scpo pairing direction CLOSED**;
  m6 (the B-heavy 3-way) 47.44 — a 0.06 near-miss below the 47.5 r9c bar
  (rule applied strictly, no replicate), with the highest exclusive-wins
  capture of any blend (83%) but the smallest aggregate amplification
  (13.8% of headroom — the union frontier is additive-across-parents, not
  3-way-in-one). The weight axis is saturated at nine-block resolution;
  round 3 holds M2 and applies the 0.7/0.3 recipe to NEW parents as they
  land (exp092's s880, exp090's s910). TIES parked (M3 45.33 ±1.72); DARE
  untested.
- **Previous best — #E084-extension blend B** (uniform 0.5/0.5 SVD-rank-16 average
  of the two stage-8 sibling arms exp085 s780 + exp088 s780; zero training cost):
  **two-run 46.83% pass** — r9f 46.44% / 0.795 / 107.6 failed-of-712 (cap 4.2%),
  r9c 47.22% / 0.797 / 106.4 (cap 3.1%) — **SUPPORTED** under the pre-registered
  bands (≥46 on both nine-blocks, above either parent by ≥3): the first SUPPORTED
  averaging read, the lowest failed counts on record, and the first arm of the
  cycle task-level significant vs exp083 s650 on BOTH nine-blocks (pass
  +3.56*/+4.67*, pc +0.013*, failed −10.1*). It does NOT clear blend A's strict
  adoption bar (>45.7 task-level resampled; margin +1.72, n.s. on every pairing) —
  B held the champion slot through the cycle-6 afternoon and is the
  **family-blend base** (≥46.3) the #E091 merges build on, not a stage-recipe
  member. The mixture-not-union geometry persists at
  its broadest capture yet (keeps exp085's restraint wins + exp088's unlocks +
  intercompany_invoice 7/9 beyond both parents; loses bank_fee_analysis 5→0).
  Blend C (s650 + exp085) WEAK at 44.89 — sibling-parent pairs re-express overlap
  instead of adding wins.
- **exp089 s832 — the carrier arm's base** (best single-lineage checkpoint
  until its 48-step continuation exp092 s880 took the slot at 49.06): the
  stage-9 retention arm's
  mid-stage checkpoint, 52 steps into the stage from exp085 s780; LoRA r16,
  lr 4e-5, pc reward; fully RL): **two-run ~44.7% pass** — r9x 44.3% / 0.782 /
  116.1 failed-of-712, r9x2 45.1% — vs the base exp085 s780's 44.0 two-run
  (43.2 / 44.8): the mid-stage peak is real and **CONFIRMED**, dethroning
  exp083 s650 (stage 6, "K-v2": 42.7% / 0.787; SUPPORTED +5.9*/+5.6* vs its own
  base — the largest stage gain on record). The stage endpoint refuted (s910
  two-run 38.8, late-phase collapse), so s832 is a checkpoint selection, not a
  stage verdict. Flag: s832 carries the value-fidelity seed (2/9 unpadded
  po_email emissions on the padded-ID probe; 0/72 on pre-stage-9 arms) —
  instrumented as its own channel for #E090, and fixed there (0 unpadded
  on both of exp092 s880's nine-blocks). The #E084 pilot blend A completed
  WEAK at two-run 45.1 (45.7 / 44.6 / 0.798 / 107.4) — a composable rider with
  a significantly better failed channel, not a base.
- **Caveats:** all numbers are nine-block means on n=100 tasks (900 rollouts per run);
  two runs of one checkpoint differ up to ~5 pts pass. Gap to the goal: **+9.94 pts to
  59.0**, and both nine-blocks must clear the bar, so the point estimate must reach
  ~61-62%. 42/100 tasks have never passed in 18 rollouts (static ceiling 58% < bar), so
  the gap must close through never-pass conversion, not near-miss polishing. The
  composed continue+hints path — priced ~0.15-0.25 to clear the bar within the
  ~4-day horizon set 2026-12-22 — did not pay (stage 8 refuted); under the
  2026-12-26 standing directive the loop runs until the goal is met, with no
  deadline gate.
- **Stage 7 decided — REFUTED on the primary (2026-12-25):** #E076 (exp084 from
  exp083 s650, steps 651-780, 9-source construct mix): s736 exploratory read
  **42.6% / 0.776** — flat at ~86% of the stage; s780 primary **42.4% / 0.762 /
  128.4 failed**, confirmation **41.4% / 0.769 / 125.0** → two-run **41.9% vs the
  base's 42.7 (−0.8**; pre-registered +7 [+3, +11]; the forced s672 halfway read was
  40.6% / 0.772, no stop condition met). Mechanism: never-pass conversions
  +1.78*/blk (wave_product 0/9→8/9 — the date-coupling family worked; qb_void
  3/9→9/9; vendor_1099 0/9→2/9) fully offset by breadth recession (distinct useful
  reads 21.3 → 15.1, −6.2*), completion slips (failed +13.4*/+8.4*; held-out −2.9),
  and a doubled 25-turn-cap share (22%) — a **zero-sum reallocation**: converting
  hard tasks spends the search/turn budget that carried easy ones. Corrected record:
  2 of 3 mechanism bars met (N, T) — a reallocation, not a transfer failure.
- **The human ruled (2026-12-25 ~15:45 UTC): hint arm GRANTED** — "lets do this" =
  the composed continue+hints path. The constraint is amended: GLM-5.3 may write
  short hints into TRAINING prompts for the probe-confirmed information-bound
  families (eval prompts verbatim; every hint row ships a no-hint twin; no teacher
  tokens as targets; leak gates apply). **Stage 8 (#E080) is UNBLOCKED**, composing
  with the hint arm at ~10-15% of the mix. Adapter averaging stays default-NO
  (unruled); the serving-budget flag stays open. Composed-path odds of clearing the
  bar by Dec 28: ~0.15-0.25 (continue alone was priced ~0.02-0.05).
- **Cycle-4 residue probe (#E079**, pass@16 fresh × 7 tasks pooled with the
  nine-blocks → pass@34): **optimization-bound** — payroll_variance 33/34 (solved at
  k=16; a stage-7 faller, not a capability gap), contract_billing 22/34 —
  recoverable by #E080's breadth re-dose; **information-bound** — vendor_1099 1/34
  (the unstated exemption rule), wave_client 3/34 (search-strategy gap), xero_quote
  0/34 (bump-rule gap), weekly_expense 0/34 (surface-bound pipe-table totals),
  financial_ratio 0/34 (embargo form) — the #E081 hint candidates. Branch pricing:
  continue alone recovers the optimization-bound class (~+1.5-2 dev task-eq); hints
  target the information-bound class (~4 tasks).
- **#E077 decided (2026-12-25 evening) — the soft cap is a cost fix, not a pass
  fix.** Paired s780 read vs the stage-7 arm (both exp084-lineage, steps 651-780):
  r9f **43.2% / 0.779 / 117.6 failed** (pass +0.8 n.s., pc +0.017 rl*, failed
  −10.9 rl*), r9c **44.8% / 0.779 / 114.4** (pass +2.3 n.s., pc +0.018 rl*,
  failed −14.0 rl*) → two-run **44.0%** with the stage-7 data — at/above the
  base's 42.7 but n.s.; the freed turn budget did not convert to passes
  (cap-hitting rollouts fail on content, they just fail faster/cleaner). The cap
  goal MET: turn-cap share **2.9% / ~3% vs the paired arm's 22% (7.6x crush)**.
  Guards: the reads guard held barely (R3 0.93x ≥ 0.9x); the enumeration guard
  **breached** (R1 quotes 2.33 vs 4.50 = 0.52x — the pre-registered suppression
  warning); recipient restraint recovered (R6 51.9% vs 29.6%). **NOT adopted
  into stage 8** (the R1 suppression risks exactly the breadth stage 8 restores);
  parked as a stage-9 flank candidate once breadth is back. #E078 (GiGPO-style
  anchor-state credit) stays dead per its free pre-check.
- **Stage-8 arms read (2026-12-26 morning) — composed arm REFUTED, soft-cap
  stack FLAT, control still training.** Three arms launched 2026-12-25 ~23:15
  UTC from exp083 s650 under the human's max-parallelism +
  parallel-experiments authorization: exp086 (#E080+#E081 composed — hints 12%
  [310 rows] over the routed breadth re-dose, anchor8 40%, dedicated lane;
  adoption required breadth R3 ≥ 19.2 in both nine-blocks, predicted +3.0
  [+1, +6] two-run), exp087 (#E082 no-hints control — isolates the hint
  effect on the hint families' dev analogs), and exp088 (#E083 soft-cap stack
  — the #E077 cost fix on the two cap-heavy sources). Reads: **exp086 two-run
  36.9% vs the base's 42.7 — REFUTED on the primary** (r9f 38.1% / 0.764 /
  132.8 failed, pass −4.8 [rl −7.6, −2.0]*, failed +17.8*; r9c 35.8% / 0.763 /
  132.1, pass −6.8 [rl −9.6, −3.9]*, failed +15.6*). The eval turn-cap share
  exploded to 33.8% (304/900 in both runs) and destroyed
  previously-reliable tasks (intercompany_transfer 9/9→1/9, qb_estimate
  8/9→3/9); the hint families did NOT transfer to dev (vendor_1099 0/9,
  xero_quote 0/9, wave_client 2→1/9) — the hint rows changed search behavior
  (broad, long episodes on ambiguous tasks) without installing the specific
  facts; R1 quotes +1.67* (enumeration up), R3 −1.41*, DATE decode/revert
  held. **exp088 FLAT: r9f 42.1% / 0.786 / 115.1, all deltas n.s., with the
  cap halved to 18.1%** — budget discipline contains the blowout but installs
  no gain. **exp087 read (afternoon): r9f 41.0% / 0.794 / 111.6 (pass −1.9
  n.s.), r9c 40.2% / 0.783 / 117.4 (pass −2.3 n.s.) → two-run 40.6%, eval
  cap ~3% — FLAT**. The three-arm attribution completes: the cap blowout was
  **hint-driven** (composed 36.9% with cap 33.8% vs the control's 40.6% with
  cap ~3%; the soft-cap stack 42.1% with cap 18.1%), the hint families did
  not transfer to dev in ANY variant (vendor_1099 0/9 everywhere), and the
  breadth re-dose alone neither helped nor hurt — the routed dose (39 rows)
  was too small to restore breadth. Prompted hints as built taught search
  behavior, not eval-transferable knowledge; the PSP precedent did not
  survive a hint-free eval. Three consecutive non-paying stages (stage 7
  −0.8, stage 8 −5.9/flat/flat) close stage 8; the registered blocking gate
  stands (best 42.7 < 46) and the plateau is real at ~42-43% under the
  locked protocol.
- **Standing directive + cycle 5 (2026-12-26 evening UTC).** The human ruled
  the loop runs until the goal is met — no approval gates; the registered
  blocking/pace gates are amended to decision points the lead resolves
  autonomously. Newly authorized: validation-time observability (log
  probs/activations/gradients, reward-flow analysis), trajectory mining for
  data generation, staged domain curricula (small-scale pilots first), and
  new reward/loss mechanisms; the serving budget is unlimited; adapter
  averaging stays technically unruled. Cycle 5 opened on the plateau with
  the consolidation fork: the per-task best-checkpoint **oracle is 60.1%
  raw / 59.3% Jeffreys-shrunk — AT the 59.0% bar** — while the best single
  checkpoint reads 44.0% (the soft-cap arm's n.s. two-run), so the gap is
  discrete policy choices and retention, not conversion. Running/registered:
  **#E084** adapter-averaging consolidation pilot (uniform 0.5/0.5 average
  of exp083 s650 + exp088 s780, the most complementary pair; parity gates
  first; SUPPORTED if a nine-block ≥ 46; launched under the directive with
  the default-NO lifted and logged for veto); **#E085** eval-logprob
  arbiter nine-blocks running first (pre-registered ρ = S_fail/S_pass rule
  routes CONFIDENT-WRONG vs NEVER-COMMITS vs MIXED); **#E086** stage-9
  retention/consolidation arm from exp085 s780 (flip9 construct replay with
  per-task hold bars, previous-prompt replay, mastered-prompt review,
  scheduled doses; bar two-run ≥ +5 vs 44.0); **#E087** SCPO new-progress
  step credit behind a five-readout offline gate (rule-based sibling
  marking; binary-pass-keyed filter, ordering invariant, ALP gate, R3 ≥
  0.9x wrappers). Standing decisions: hints RETIRED from stage 9 (hinted
  twins 77% vs primaries 24%); the bar stays 59.0% flat (composite
  arithmetic: reachable at 64%); own-policy trajectory replay ruled legal
  as the stage-10 escalation. The human-prompted reward-avenue audit stands:
  dense per-assertion pc is load-bearing; the step-credit flank is now
  pre-registered as #E087.
- **Cycle-5 arm reads (2026-12-26/27, midnight sync) — all four arms moved.**
  **#E084 adapter-averaging pilot: WEAK** — the uniform 0.5/0.5 average of
  exp083 s650 + exp088 s780 read **45.7% ±2.1 / 0.791 / 113.8** (one
  nine-block; pass +2.8 [rl −0.0, +5.6] vs s650, the rollout-level CI touching
  0; dev-50 47.6 (+4.0), held-out 43.8 (+1.6); eval cap 12.6%): the **best
  single-checkpoint read on record** but inside the pre-registered WEAK band
  (43-46; the SUPPORT bar was ≥46). The blend is a mixture, not a union — it
  captures exp088's task wins (qb_customer_onboard 7/9, qb_bill 4/9,
  vendor_1099 1/9 first nonzero anywhere) while losing some of s650's
  (qb_estimate 4/9 vs 8/9, intercompany 7/9 vs 9/9), recovering ~half the
  oracle gap it could in principle (+2.8 of ~+17) — consistent with the
  ingested literature that training-based consolidation beats merging. The
  merge becomes a **composable rider** (confirmation replicate queued) and
  **#E086's adoption bar rises**: exp089 must additionally clear 45.7
  task-level resampled, or capture strictly more.
  **#E085 eval-logprob arbiter: DONE — CONFIDENT-WRONG on all three arms;
  exp085 s780 confirmed as the stage-9 base.** Three instrumented nine-blocks
  (exp085 45.9 / s650 43.1 / exp088 43.9 — all within the ±5-pt band of their
  records; per-token logprobs persisted on eval traces): the pre-registered
  ρ = S_fail/S_pass never exceeds 1.5 on any arm (exp085 5/6 segments, s650
  6/8, exp088 8/8 below it) and the fail side is at-or-above the passing
  anchor's confidence in 21/22 cells (mean P(argmax) 0.75-0.92) — **the noise
  core fails low-entropy: committed wrong priors, not never-commits**. The
  enumeration contrast read low-surprisal on exp085 → exp085 s780 is the
  stage-9 base (best single-read 44.0, restraint-cleanest, cap 2.9% in hand).
  Routing: the retention arm leads with the full enumeration doses; SCPO keeps
  its lane; the curriculum pilot stays parked; entropy management does not
  join the watch list; weekly_expense's "2,690" wrong write is a low-surprisal
  data-fix candidate (ceiling-listed).
  **#E087 offline gate: PASSED** — re-crediting the persisted 3-arm rollouts
  (10,196 branch-from-turn replays, 0 GPU) at the pinned operating point
  α 0.9 / θ 0.6 / λ 0.4, mixed-groups-only: sign-flip share 62.7% (bar 25),
  0 ordering violations (α = 1.0 rejected on 633 exact ties), re-credited
  read-step advantage +0.0073 vs the −0.185 baseline (~95% removed), phantom
  census 0% with the binary-pass wrapper load-bearing (un-gated it would admit
  98% of all-fail groups), marking fidelity 98.2%. Pinned caveats: processing
  order decides the gate (the failure-turn-order frontier destroys 55% of
  credit mass) and α's passing window is [0.9, 1.0). The patch pair is
  validated (17+9 unit tests; replay parity with the gate corpus exact to
  1e-12 over 5,701 mixed-group failures; a zero-GPU pair smoke landed credit
  on exactly the read turn's 7/16 trainable tokens) and **exp090 is staged**
  as an exact sibling of the exp089 mix plus the scpo block, watchers
  included. **#E086 build in flight:** exp089's data assembly — anchor9
  re-banded on exp085's own rollouts (3,635 rows), probe-routed flip9 doses
  (enumeration 40% survival; subject-line construct 29%; the old totals pool
  mostly solved; fresh harder-profile totals rows did NOT bite at 95% solved),
  and the supplement probe found the dev-matched depreciation form — **no-hint
  totals primaries kept 39/40 (the convention-stated-nowhere totals gap)**;
  the combined f9tot dose ~126 routed rows clears its ≥100 floor. Mix locked:
  anchor9 55% (soft cap on anchor9 only) / prev9 9% / rev9 2% / flip9 34%,
  scheduled doses. exp089 + exp090 launch as same-base siblings from
  exp085 s780.
- **Stage 9 launched; retention arm REFUTED (2026-12-27 morning).** exp089
  (#E086 retention, dedicated lane) and exp090 (#E087 SCPO, spot lane) went
  live ~05:20-05:50 UTC as same-base siblings from exp085 s780 (steps
  781-910, identical 9-source mix; exp090 adds the step-credit block at
  α 0.9 / θ 0.6 / λ 0.4 — first-steps readouts reproduce the offline gate:
  read-step advantage −0.195 → +0.002, sign-flip 65.8%, 0 ordering
  violations, 0 phantom admissions). **exp089 read: REFUTED on both
  nine-blocks** — the s832 mid-stage read was 44.3% / 0.782 / 116.1 (+1.1
  n.s., on track), sliding to s910 **two-run 38.8%** (r9f 38.6 / 0.764 /
  124.8; r9c 39.1 / 0.767 / 123.1) vs the base's 43.2 / 44.8: pass −4.7
  [rl −7.6, −1.8]* and −5.7 [rl −8.4, −2.9]*, pc −0.015*/−0.012, failed
  +7.2/+8.7; eval cap 3% — a policy regression, not budget. The mechanism is
  a **late-phase collapse** (s832 → s910 ≈ −6.3 pts over the last 78 steps;
  the second observed, after stage 4's epoch ladder): the small flip9
  families over-fit late (f9enum 60 rows ~8.7 epochs, f9wave 19 ~16) once the
  re-banded anchor's diversity could no longer hold the policy on the
  real-task distribution. Union-capture bars never approached; the adoption
  bar (≥ 49.0, clearing 45.7 task-level resampled) decisively missed — third
  consecutive failed stage (7 −0.8; 8 −4.7/flat; 9a −5.2). **exp090 is now
  the pre-registered isolation read** (same mix, credit variant: ~−5 again ⇒
  the data mix itself is harmful; less regression ⇒ step credit partially
  protects; flat+ ⇒ the credit channel dominated). **Its mid-stage s832 read
  (r9m, ~20:30 UTC): 40.9% / 0.776 / 120.6 — −2.3 n.s. vs the base's 43.2
  and BEHIND the retention arm's s832 (+1.1) on the same mix**, while the
  SCPO midread over steps 781-832 shows the mechanism working as designed
  (sign-flip 63.6% vs the gate's 62.7%; read-step advantage −0.239 → −0.040,
  ~83% of the mispricing recovered; 0 ordering violations) — credit flows,
  pass does not follow yet. A spot preemption at step 839 (resume watcher
  resubmitted from s832) slipped the s910 endpoint to ~09:00-11:00 UTC
  Dec 28; cycle 6 opens on that read. #E084's confirmation replicate stays
  queued behind the arms.
- **Cycle 6 opened early (2026-12-28 ~01:05 UTC) on the s832 confirmation.**
  The consolidation fork sharpened: the per-task oracle lives in the FAMILY —
  union estimates 54.7-56.1 with the 9-arm oracle 59.8 at/below the ~61-62%
  double-clear point — so family growth is required; stage 9a's collapse
  decomposed into a value-fidelity drop (leading zeros), a hidden
  gradient-curriculum reallocation, and decision-dose failure (all
  instrumented now). #E084 completed WEAK (see the current-best bullet).
  Three pre-registrations: **#E088** family blend (3-way s832 + scpo832 +
  exp088 s780, zero training, r9f probe first); **#E089** own-trajectory
  PG replay — **exp091 LAUNCHED 04:23 UTC Dec 28** from s832 (steps 833-880,
  one chronological variance-prioritized pass over 954 stored groups / 7,632
  own-policy rollouts from the exp085 s651-780 + exp089 s781-832 peak windows;
  PPO-clipped importance ratios from stored per-token logprobs, no KL/teacher;
  the smoke verified the no-generation path at 2.2s/step with clip-frac
  0.246/0.251 under the 0.35 stop-draw, so lr stays 4e-5); **#E090** the
  carrier arm (exp092 from s832 — funded by the 44.7 ≥ ~44 gate; 48 steps
  NOT 130; f9body removed; zero-pad carrier rows SCHEDULED at 10% so
  probe-solved rows are never dropped, failed rows at 2x multiplicity;
  per-family stop-draw kill-switch + ≤4-epoch caps). exp092 build in flight:
  anchor10 re-band on the peak window only (4,514 rows); the padded-emission
  census re-derived at 195 distinct rows and the s832 probe reads solved 104 /
  frontier 78 / stuck 13 — the value-fidelity channel was degrading AT the
  peak; batch-8 authoring live (s10c zero-pad carriers with the pad-flip
  executed gate + four late-gain target families). **exp090 (SCPO) still
  trains toward s910** — the isolation read is due ~09:00-11:00 UTC Dec 28
  (after this sync) and gates the conditional SCPO sibling exp093 (also −5 ⇒
  no sibling; less ⇒ launches same-mix; flat+ ⇒ SCPO becomes exp092's
  primary).
- **Cycle 6 morning reads (2026-12-28, ~06:30-11:15 UTC).** **#E084
  extension** — the registered reserve pairs: blend B = **46.83 two-run,
  SUPPORTED — the new best** (above); blend C WEAK (44.89). Parity: logp
  retention 0.84-0.95 vs each parent, NOT the ~0.5 sketched at registration —
  all arms share the s650 lineage, so parents' deltas correlate and a true
  midpoint reads high; the midpoint property is confirmed by the Frobenius
  reconstruction bound (within 1.9%/1.0%). **#E088 family blend** (3-way
  blend B + s832 + scpo832, uniform 1/3, SVD r16): r9f **47.22% ±2.85 /
  0.803 / 102.3 failed, cap 4.3%** — the ≥46 gate MET; lowest failed and
  highest pc on record; vs s650 +4.33* significant on every margin; union
  capture 6/9 = 67% (bar ≥50% met; bank-covered subset 4/4; the 3 losses all
  ride the 1/6-weight member's exclusives — dilution compounds the mixture
  limit; aggregate headroom capture 28% of 10.33 vs B's 44% of 7.22);
  padded-ID probe 0 unpadded on the coverage set (s832's 2/9 seed does not
  express at 1/3 weight). r9c in flight (beat-B: ≥46.44) — the two-run read
  decides the unruled averaging question. **#E089 exp091 COMPLETE** (48/48
  steps, 16.5 H100-h; clip-frac 0.246→0.07 monotone = the consolidation
  signature; no stop-draw; canaries s848/s864/s880 0.974/0.987/0.980, all
  above the 0.9565 baseline — no forgetting): but s880 r9f **42.4% / 0.773 /
  118.6 — FLAT** (−0.8 n.s. vs exp085 s780): gains (credit_limit 2→6,
  qb_void 2→5) traded against losses (vendor_1099 6→1, qb_customer_onboard
  5→1) — the stage-9 reallocation pattern; the mastered-training and
  eval-task distributions diverge at the family level (the canary probe went
  UP while task wins churned). Replay does not beat averaging at our scale.
  **#E090 exp092 LAUNCHED** (~05:35 EST, 8×H100 dedicated, 48 steps from
  s832): carrier10 10% SCHEDULED (the 195-row padded census never routed
  out; failed rows at 2x multiplicity; 120 fresh pad-flip-gated carriers;
  bite-gate 57%); anchor10 56% peak-window re-band / prev10 9% (protected
  canary) / rev10 2% / subj10 6% / l10gain 17% — the ≥100-routed floors MISS
  on all four late-gain families (s832 already masters the analog surfaces:
  void 77%, fx 82%, quote 70%, notify 69% — under-powered doses launch with
  the miss LOGGED; the ≤4-epoch caps + stop-draw govern); f9body removed;
  the stop-draw kill-switch armed (za > 0.30 / reward > 0.90 / prev10 canary
  −0.03). Mid-stage read at the first stable checkpoint in 850-875; s880
  decision reads land Dec 28 evening. **exp090 (SCPO) still trains** — the
  s910 isolation read slipped to ~13:00 UTC and gates exp093.
- **Cycle 6 afternoon (2026-12-28, ~14:50-17:20 UTC) — the blend frontier is decided.**
  **#E088 verdict:** the 3-way family blend two-run **46.28%** (r9f 47.22 / 0.803 /
  102.3 — the highest single-read pass AND pc on record; r9c 45.33 / 0.799 / 105.0 —
  the lowest failed count on record): task-level significant vs s650 (pass +2.8 [rl
  +0.1, +5.4]*, pc +0.016 rl*, failed −11.6 rl*) but the beat-B condition (r9c ≥
  46.44) NOT met → **blend B (46.83) stays the champion**; dilution compounds the
  mixture limit (the 1/6-weight member's exclusives wash out; headroom capture 28%
  vs B's 44%). **#E089 verdict: the replay arm REFUTED at the endpoint** — exp091
  s880 two-run **43.0%** (r9f 42.4, r9c 43.7) vs its base's 44.0; the union-capture
  bar failed (vendor_1099 6→1, qb_customer_onboard 5→1 vs credit_limit 2→6,
  qb_void 2→5): the pass consolidated the mastered TRAINING distribution (canaries
  all above baseline, zero forgetting, 16.5 accelerator-hours) but churned the
  eval-task wins — MRPD-by-replay does not beat MRPD-by-averaging at our scale; the
  replay machinery is banked. **Directive amendment #2 (the human, ~16:45 UTC):**
  multi-teacher on-policy distillation from our own RL-trained parents is legal
  (external teachers stay banned; GLM-5.3 stays authoring-only) and
  orthogonal-subspace specialization is authorized. **Amendment #3 (~17:20 UTC): the
  portfolio race** — merging (HIGH PRIORITY, near-zero GPU), OPD-3T distillation,
  and ORTHOSPEC specialists run with split GPU allocation; the worst performer drops
  after 1-3 experiments each. **#E091 pre-registered, RUNNING FIRST** — the
  merge-exploration portfolio: M1a (B+s832, uniform), M1b (B+scpo832, uniform), M2
  (B+s832, 0.7/0.3 B-weighted), M3 (B+s832+scpo832, TIES-merge); any r9f ≥ 47.5
  advances to r9c and > 48 becomes the family-blend base; zero training GPU.
  exp090's s910 isolation read slipped to ~18:00-20:00 UTC (exp093 routing open);
  exp092 sits queued behind exp090's resume — its mid-stage + s880 decision reads
  land tonight.
- **Cycle 6 evening → midnight (2026-12-28 ~21:30 UTC → 2026-12-29 00:00 ET) — the
  weighted blend breaks through.** #E091 round 1 read all four arms: **M2 (B 0.7 ⊕
  s832 0.3) 48.67 r9f — the highest read on record — confirmed at 46.67 r9c →
  47.67 two-run, the new champion** (above); M1a (B+s832 uniform) 47.00; M1b
  (B+scpo832 uniform) 45.33 (scpo's complementarity is real — dept_expense_rollup
  + vendor_1099_prep kept plus two beyond-both-parents wins — but uniform dilutes
  the aggregate; its slow-rollout policy ran 12.7% max-turns); M3 (3-way TIES,
  density 0.5) 45.33 ±1.72 → **TIES does NOT become the default** (sign-consensus
  trims interference — failed 105.6, pc 0.799 — but trims the union too: 50%
  exclusive-wins capture vs m2's 64%; the rank-48 replication proves the 0.20
  Frobenius gap is the algorithm's shape, not a serving artifact — the ties gate is
  now energy-based, ties_energy16 ≥ 0.90, recon reported not gated). Round 2's
  weight curve: 0.5/0.5 47.00 / 0.6/0.4 48.11 / **0.7/0.3 48.67 (peak)** / 0.8/0.2
  46.56 — a clean single peak; the two-run champion stands; M2b and the B-heavy
  3-way still running. All merges CPU + eval-lane only (~5 A100 lane-hours, zero
  training GPU). exp090 (SCPO) at s892 — ~23 min/step on late-stage long episodes
  — its s910 isolation read due ~05:30 UTC Dec 29 had NOT landed at sync and still
  routes the conditional SCPO sibling (exp093); exp092 (the carrier arm) sits
  queued ~11h behind exp090 on the contended 8-GPU pool (vacation capacity gone:
  3 dedicated H100s free, another team holds lanes) — places when exp090 finishes,
  decision reads ~13:00 UTC. The cycle-7 new-directions research is designed and
  ranked: D1 OPD-3T (owner-routed multi-teacher distillation from our own RL
  parents; P(≥+5) ~0.30-0.40) and D2 ORTHOSPEC (orthogonal specialists on the
  merged base; P ~0.20-0.35) — both join the merge program in cycle 7; neither
  alone clears 59.0 twice (family growth stays required).
- **Cycle 6 morning (2026-12-29, ~05:30-06:30 UTC reads) — the sweep brackets
  the peak; scpo closes; the carrier arm moves boxes.** #E091 round 2
  complete: m4 (B+s832 0.6/0.4) 48.11 ±1.86 r9f / 0.807 / 100.0 → two-run
  **47.56** (47.00 r9c; r9f −0.56 [−4.40, +3.29] n.s. vs m2 — keeps the most
  parent wins at 70% exclusive but converts less aggregate, 23.1%); m5
  (0.8/0.2) 46.56 ±2.34 (4/4 B wins kept, zero s832 exclusives — 1.5%
  aggregate capture); m2b (B+scpo832 0.7/0.3) 46.33 ±2.90 / 0.796 / 106.7,
  cap 9.4% — **the scpo pairing direction CLOSED** (B-heavy weighting keeps
  5 B wins but zero scpo exclusives; the ramble persists; no further scpo
  pairings warranted); m6 (the B-heavy 3-way 0.55/0.275/0.175) 47.44 ±2.00 /
  0.807 / 102.6, cap 3.9% — **a 0.06 near-miss below the 47.5 r9c bar**, the
  pre-registered rule applied strictly (no replicate; a coronation would
  anyway need r9c ≥ 47.9, above every replicate on record): beats the naive
  1/3 family blend's r9f (47.44 vs 47.22) with the highest exclusive-wins
  capture of any blend (5/6 = 83%) but the smallest aggregate amplification
  (+1.00 = 13.8% of headroom) — the union frontier is
  additive-across-parents, not 3-way-in-one. Gates all PASS (m5's 0.00496
  recon the best yet); ~6 eval-lane-hours, zero training GPU. Round-3
  recommendation: HOLD M2 (champion + family-blend base); apply the 0.7/0.3
  recipe to NEW parents as they land; TIES/scpo stay parked; micro-weights
  (0.65/0.75) only on otherwise-idle lanes. **exp090 (SCPO):** s910 went
  STABLE 04:22 UTC but its armed confirmation eval fired into a busy eval
  lane (held by a round-2 blend eval) and died on engine init — re-fire
  pending (stale claim + free lane); the isolation verdict and the exp093
  conditional remain open. **exp092 (the carrier arm):** the 8-GPU training
  pool's placement broke for the workspace (20+ zero-minute placement
  failures at submission, every job shape), so the arm now trains directly
  on the A100 eval box (2 train + 2 infer GPUs, coexisting with the exp090
  evals) from exp089 s832 → s880 — live with 256 inflight rollouts and all
  six stage-10 sources loaded; ETA s880 ~11:00-15:00 UTC.
- **Cycle 6 afternoon (2026-12-29, ~12:00-17:30 UTC reads) — the carrier arm
  is the new champion.** #E090's verdict: exp092 s880 two-run **49.06**
  (49.56 r9f / 0.810 / 99.3 failed — the highest read and lowest failed on
  record; 48.56 r9c / 0.804 / 102.7) — SUPPORTED on every registered bar
  (+5.2*/+3.4* vs the s832 base, both rollout-level CIs excluding 0; zero
  unpadded emissions on both nine-blocks — the value-fidelity channel
  fixed; R3 12.96 breadth restored, R1 6.00 enumeration tripled, DATE
  decode 93.9%, cap 1%, exchange strongly positive — the first arm to
  convert AND reduce failures; the biggest single-stage gain since stage
  6, validating the cycle-6 design pattern end-to-end). **#E087 read
  PARTIAL:** exp090's s910 r9f **41.1** (−2.1 n.s. vs the base exp085
  s780; +2.5 over its plain-GRPO sibling exp089 — the credit recovered
  ~half the mix's damage; prev9 0.968 vs 0.879, credit_limit 7/9 vs 2/9;
  the read-conditional protection boundary held to the endpoint); both
  stage-9-mix arms below the base → the data was the dominant problem;
  NOT adopted — the SCPO algorithm is banked as validated machinery for a
  healthy mix (the cycle-7 arms may compose it); its re-fired r9c was
  still finishing at sync, and the two-run sets the PARTIAL band — the
  exp093 conditional still routes on it. **#E092 pre-registered and
  RUNNING** — the champion-blend probes (exp092 0.7 ⊕ M2 / blend B / s832
  0.3, SVD r16; gates all pass, c3's 0.00151 recon the best on record;
  drift diagnostics span aligned (0.9996) vs divergent (0.978-0.979)
  lineages): any r9f ≥ 50 takes the immediate replicate; a diluting read
  (< 49.5) says the champion's wins are self-contained — the merge
  program pauses and the training program from the new champion leads.
  Cycle 7 (the OPD-3T / ORTHOSPEC portfolio race) starts when the
  champion blends read. Gap +9.94 to 59.0.
- Recent era distillations: [Era 10](history/era-10-v11-sdg-rearm-target-met.md) —
  clean-room v11 SDG, the December re-arm, first target met (exp067);
  [Era 11](history/era-11-glm-chase-kv2.md) — staged re-banding, K-v2, the GLM chase.

## Headline results

Real 100-task benchmark, fixed 712-assertion pool. Nine-block means (900 rollouts per
arm) unless noted; pass shown primary / confirmation; `pc` = partial credit; `failed` =
mean failed assertions of the 712 pool per 100-task block.

| checkpoint | recipe / stage | pass | mean pc | failed / 712 |
|---|---|---|---|---|
| Qwen3.5-4B untrained | base model | 12.7% ±2.0 | 0.411 ±0.019 | 350.6 ±16.9 |
| exp049 s195 (= exp030 re-measured) | v7.2 recipe, from-scratch — Oct 2026 reference | 17.0% | 0.603 | 237.3 |
| exp067 s195 | GLM-strict + ROF data, 8192-token cap, lr 1e-5 — first target met 2026-12-20 | 25.2% / 26.4% | 0.681 / 0.687 | 181.8 / 176.1 |
| exp070 s195 | same data, lr 4e-5 | 31.6% / 32.9% | 0.725 / 0.732 | — |
| exp071 s325 | staged RL, policy-aware data refresh | 34.9% / 33.3% | 0.738 / 0.730 | 147.6 / 150.7 |
| exp080 s455 | stage 4: +K construct rows | 37.8% (37.3 / 38.3) | 0.727 | — |
| exp083 s650 | stage 6: K-v2 | 42.7% (42.9 / 42.6) | 0.787 | 115.0 / 116.6 |
| exp089 s832 | stage-9 mid-stage peak (retention arm) — best single-lineage checkpoint | ~44.7% (44.3 / 45.1) | 0.782 / — | 116.1 / — |
| exp083 s650 ⊕ exp088 s780 (0.5/0.5 avg) | cycle-5 #E084 pilot ("blend A") — WEAK (composable rider, not a base) | 45.1% (45.7 / 44.6) | 0.791 / 0.798 | 113.8 / 107.4 |
| **exp092 s880 (carrier arm)** | **#E090 — current best; stage-10 carrier arm from s832; the new blend parent** | **49.06% (49.56 / 48.56)** | 0.810 / 0.804 | 99.3 / 102.7 |
| exp092 s880 ⊕ exp089 s832 (0.7/0.3) | #E092 c3 — the aligned-ancestor blend: highest single read on record; a statistical tie with the champion (no coronation); the family-blend base candidate | 49.22% (50.56 / 47.89) | 0.814 / 0.801 | 98.4 / 104.7 |
| blend B ⊕ s832 (0.7/0.3, B-weighted) | #E091 M2 — previous best; the champion blend, now #E092's challenger parent | 47.67% (48.67 / 46.67) | 0.806 / 0.800 | 100.2 / 103.9 |
| exp085 s780 ⊕ exp088 s780 (0.5/0.5 avg) | #E084 extension ("blend B") — previous best; SUPPORTED; the base M2 builds on | 46.83% (46.44 / 47.22) | 0.795 / 0.797 | 107.6 / 106.4 |
| blend B ⊕ s832 ⊕ scpo832 (1/3 each) | #E088 3-way family blend — SUPPORTED vs s650; does NOT beat blend B | 46.28% (47.22 / 45.33) | 0.803 / 0.799 | 102.3 / 105.0 |
| GLM-5.3 | reference ceiling | 56.9% | 0.839 | 86.6 |
| claude-sonnet-5 | reference (1 rollout per task) | 30.0% | 0.713 | 149 |

Two nine-blocks of one checkpoint differ up to ~5 pts; single n=100 runs swing ±5-10
pts and are never treated as signal. GLM-5.3's 59.0% headline is a
single-rollout-per-task run, not nine-block-comparable (its nine-block mean is 56.9% /
0.839). The merge rows carry their nine-blocks: blend A WEAK (45.7/44.6 → 45.1, a
composable rider); blend B SUPPORTED (46.44/47.22 → 46.83); the #E088 3-way's
two-run landed at 46.28 (47.22/45.33) — task-level significant over s650 but
not over blend B; #E091's weighted blend M2 took the champion slot at 47.67
(48.67/46.67); and #E090's carrier arm took it at 49.06 (49.56/48.56;
task-level significant over its s832 base on both nine-blocks). #E092's
champion-blend probes then read a statistical tie — c3's r9f 50.56 is the
highest single read on record, but its two-run 49.22 is +0.16 over the
champion, n.s. on both nine-blocks: no coronation, the champion stands, and
the divergent-parent merge program pauses. The 12.7% → 49.06% arc spans
2026-12-18 → 12-29: staged RL to ~44.7, adapter averaging of fully-RL arms
(uniform, then B-weighted) to 47.67, then a 48-step carrier-arm stage back
above every blend.

## Established findings

Per-experiment evidence and detail: [findings.md](findings.md).

- **Fully-RL works at 4B, and data construction is the lever.** 12.7% → 44.7%
  single-lineage (47.67 by averaging fully-RL arms — uniform, then B-weighted)
  with zero
  teacher tokens in training. What moved it: carrier-dense implicit-pointer data (+pc),
  benchmark-strict omission verifiers + "report-only-findings" tasks (+pass), staged
  re-banding, and matched train/eval token budgets.
- **Staged re-banding is a reliable stage lever.** Resuming a checkpoint on a
  re-banded pool (easy rows dropped, unseen rows kept, fresh hard rows added) beat
  continuing on the unchanged pool twice, replicated (#E059, #E058). The
  continue-control collapsed — 22.6% / 0.522 with 39% of eval rollouts at the 25-turn
  cap — while training reward stayed flat: eval, not reward, catches collapse.
- **Match train/eval token budgets.** A 1024-token per-turn training cap truncated
  57-81% of gradient-bearing rollouts (eval allows 24,576) and taught shorter reasoning
  (1,297 → 794 chars/turn); raising it to 8192 restored deliberation and produced the
  first carrier-task movement.
- **lr 4e-5 ≫ 1e-5 at 4B** (+6 pass on identical data, replicated twice); 8e-5 matched
  4e-5 with rising instability. Reward scale is step size: the GRPO advantage is
  un-normalized, so every shaped reward must stay in [0, 1].
- **Restraint data has a completion cost.** Restraint-only rows cut forbidden effects
  (−33%) but converted them into omissions (required-content failures up; net zero).
  Restraint must ship with completion pressure — never as token-level penalties on
  tool-call spans (#E071: the policy stopped calling tools, pass −5.0; REFUTED-HARM).
- **Never-pass tasks bound the ceiling.** 42/100 tasks at 0 passes over 18 rollouts →
  static all-100 ceiling 58% < the 59.0% bar; 6 of 26 dev never-pass tasks are
  unpassable as specified (no send tool granted, serializer hides a needed field,
  unnamed channel + exact-match lookup) — dev ceiling ~44/50.
- **Turn-cap waste is a cost problem, not a capability lever.** The #E077
  failing-only soft cap crushed cap-share 7.6x (22% → ~3%) and failed-counts
  (−10.9/−14.0 rl*) at flat pass (two-run 44.0%, n.s.): freed turn budget does
  not convert to passes — cap-hitters fail on content, faster. The ride-along
  cost is search suppression (enumeration 0.52x), so adoption needs
  difficulty-aware conditioning.
- **DATE failures are decode + source priority.** Written-date rungs solve 79-84% vs
  3-8% for epoch-timestamp rows; fixing decode alone moved no pass — decode + narrative
  anchors did (decode 31% → 84%; host-clock reverts 26% → 8%).
- **Refuted / null (do not retry without a new mechanism):** reward shaping
  (pass_bonus, read_first), LoRA rank-128 and GatedDeltaNet coverage, 500 real
  non-finance tasks, prohibition gate, distillation/SFT warm-start (≡ from-scratch
  under the prior goal), lr 8e-5, culprit-span penalty.

## Eval protocol and decision rules

- **Benchmark contract (locked):** upstream real-100 tasks, `limited_zapier` per-task
  named tools, verbatim system prompt, 25-turn cap, one trajectory per rollout, no
  test-time ensembling or retries. Real-100 tasks and reference traces never enter
  training data; every synthetic row passes a leak gate.
- **Nine-block:** one arm = 9 rollouts of all 100 tasks (900 rollouts). A headline
  result is a **primary + fresh confirmation** nine-block of the same checkpoint; both
  must clear a bar for the bar to count as met.
- **Dispatch-order blocks, paired CIs:** blocks are assigned by dispatch order, never
  file (= completion) order — completion order piles turn-cap failures into late blocks
  and poisons block deltas. Decisions use rollout-level CIs; paired block-level t
  intervals cancel between-task difficulty variance.
- **Noise floor:** same-config rerun noise ≈ 7 failed / ≈ 0.008 pc; two nine-blocks of
  one checkpoint differ up to ~5 pts pass; single n=100 runs swing ±5-10 pts and are
  never treated as signal.
- **Dev-50 / held-out-50 split:** failure analysis and checkpoint selection read the
  dev-50 half only (split stratified by negative-assertion presence × tool-count band);
  held-out-50 is never mined; headline numbers are all-100.
- **Pre-registration:** decision thresholds are registered before each run —
  failed/712 vs the control arm: ≥15 fewer = SUPPORTED, 10-15 = WEAKLY SUPPORTED,
  <10 = REFUTED; actively harmful arms are stopped early (REFUTED-HARM).
  Mechanism/construct effects must replicate in both blocks; solved-task regressions
  are classed on an independent nine-block.
- **Checkpoint selection rule (fixed before confirmation):** lowest mean dev-50 failed
  among checkpoints whose two nine-blocks clear the active bar.
- **Length standardization:** notification length moves restraint metrics at exactly
  the scale of every restraint claim, so every restraint/disclosure comparison is
  length-standardized before it is called restraint.
- **Hardware calibration:** any eval-hardware change is validated by re-running a known
  checkpoint first (A100-vs-H100 parity measured at −1.3 failed [−12.7, +10.0]).

## Source of truth

Live state lives in the **private research repo** (a sibling of this vault on the
workstation; not public). This note is a sanitized sync, not the ledger:

- `autoresearch/GOAL.md` — active goal, constraints, verifiers → synced to
  [GOAL.md](../../GOAL.md)
- `autoresearch/STATE.md` — the loop's live belief state (current best, running arms,
  verdicts, next-cycle designs); the source for the Status section above
- `autoresearch/EXPERIMENTS.log` — one line per experiment ever run
- `devlogs.md` — full history, every gotcha and results table (the `history/` era
  notes distill it)
- `reports/finance_rl_4b_report.md` — the published "12.7% → 34.9%" write-up

The live loop never waits on this vault. When numbers disagree, the private repo wins;
check `last_edited` / `synced_from` dates before relying on anything here.

## Next steps

- **Stage 8 closed (2026-12-26):** exp086 (#E080+#E081) REFUTED (two-run
  36.9% vs 42.7; cap 33.8%; hints did not transfer to dev), exp087 (#E082
  no-hints control) FLAT (40.6%; cap ~3%), exp088 (#E083 soft-cap stack)
  FLAT (42.1 / 115.1 r9f; cap 18.1%). Attribution: the blowout was
  hint-driven; the breadth re-dose was too small (39 routed rows) to
  restore R3. Three consecutive non-paying stages; the plateau is real at
  ~42-43%.
- **Cycle 5 (under the standing directive): all four arms read.** #E084 WEAK
  at 45.7% (the merge is a composable rider; #E086's adoption bar rises to
  > 45.7 task-level resampled); #E085 arbiter CONFIDENT-WRONG (exp085 s780 =
  the stage-9 base; retention leads with full enumeration doses, SCPO keeps
  its lane, entropy management stays off the watch list); #E087 gate PASSED
  with exp090 staged; #E086 build in flight (f9tot floor cleared ~126 rows;
  the no-hint totals primaries supply the dev-matched depreciation form).
  Stage 9 then launched: exp089 (retention) REFUTED at 38.8% two-run
  (late-phase collapse; third consecutive failed stage) and exp090 (SCPO)
  training — its mid-stage s832 read is in (40.9%, −2.3 n.s.; mechanism
  working, mix dragging) and its s910 isolation read (does step credit
  mitigate the harmful mix?) slipped to ~09:00-11:00 UTC Dec 28 after a
  spot preemption at step 839; it opens cycle 6. The per-task oracle
  (60.1% / 59.3% shrunk) sits at the bar — the consolidation fork now
  rides the credit variant and the queued #E084 replicate.
- **Cycle 6 (2026-12-28, morning sync): a new best, the family blend gated
  through, the replay arm read flat.** #E084's extension made blend B the new
  best (46.83 two-run, SUPPORTED) and the family-blend base; #E088's 3-way
  family blend MET its ≥46 r9f gate (47.22 / 0.803 / 102.3 — lowest failed,
  highest pc on record; union capture 67%, bank-covered 4/4; padded probe
  clean) with the r9c two-run in flight — it decides the unruled averaging
  question at zero training cost. #E089 exp091 completed cleanly but read
  FLAT (42.4 r9f): the replay arm churns wins instead of stacking them, so
  MRPD-by-replay loses to MRPD-by-averaging at our scale. #E090 exp092 is
  LIVE from s832 (scheduled carriers, stop-draw armed; late-gain floors
  miss — logged) with decision reads due Dec 28 evening; exp090's s910
  isolation read (still pending ~13:00 UTC) gates exp093. Gap +12.2 to 59.0.
- **Cycle 6 (2026-12-28, afternoon sync): the averaging question answered, the race
  opened.** #E088's two-run landed at **46.28** (47.22 / 45.33): task-level
  significant over s650 but NOT over blend B — the champion holds and remains the
  family-blend base; the 3-way's dilution (28% headroom capture vs B's 44%; exactly
  the low-weight parent's exclusives lost) is the DESA-shaped under-allocation the
  midday architectures pass pre-registered against this read. #E089's verdict:
  **REFUTED at 43.0 two-run** — replay machinery clean (zero forgetting) but
  transfer fails (win-churn); averaging > replay at our scale, and the bank is
  banked. The human's amendments open cycle 7: **#2** legalizes multi-teacher
  on-policy distillation from our own RL parents + orthogonal-subspace specialists;
  **#3** sets the portfolio race (merging HIGH PRIORITY at near-zero GPU). **#E091**
  (four merge probes — weighted blends and TIES) runs first. exp090's s910
  isolation read slipped to ~18:00-20:00 UTC — exp093's conditional still routes on
  it; exp092's decision reads land tonight. Gap +12.2 to 59.0.
- **Cycle 6 (2026-12-29, midnight sync): the weighted blend is the champion.**
  #E091's M2 (blend B 0.7 ⊕ s832 0.3) read **47.67 two-run** (48.67/46.67 — the
  highest read and lowest failed on record; task-level significant over the s650
  base on both nine-blocks; the >48 family-blend-base gate fired) and round 2's
  weight curve confirms 0.7/0.3 as the peak (47.00/48.11/48.67/46.56 across the
  0.5→0.8 B-weight sweep); TIES parked at 45.33 (the energy-based ties gate
  amended in; DARE untested); M2b and the B-heavy 3-way still running. exp090's
  s910 isolation read (due ~05:30 UTC Dec 29) had not landed at sync — the
  exp093 conditional still routes on it; exp092 (carrier) queued ~11h behind it
  on the contended pool, reads ~13:00 UTC. Cycle 7 runs the portfolio race with
  the designed D1 OPD-3T and D2 ORTHOSPEC alongside the merge program. Gap
  +11.3 to 59.0.
- **Cycle 6 (2026-12-29, morning sync): the weight axis is saturated.** #E091
  round 2 complete — the sweep brackets M2's peak (m4 47.56 two-run, inside
  single-read noise; m5 46.56; m6 47.44 near-miss below the 47.5 replicate
  bar; m2b 46.33 closes the scpo pairing direction); round 3 holds M2 as
  champion + family-blend base and applies the 0.7/0.3 recipe to new parents
  as they land. exp090's s910 confirmation eval died on an eval-lane
  collision (re-fire pending on a cleared claim + free lane) — the exp093
  conditional still routes on it; exp092 trains live on the A100 eval box
  (the training pool's placement broke for the workspace), ETA s880
  ~11:00-15:00 UTC — its decision reads land Dec 29 evening. Gap +11.3 to
  59.0.
- **Cycle 6 (2026-12-29, afternoon sync): the carrier arm is the new
  champion.** #E090's verdict: exp092 s880 two-run **49.06** (49.56 r9f /
  0.810 / 99.3 failed — the highest read and lowest failed on record;
  48.56 r9c / 0.804 / 102.7) — SUPPORTED on every registered bar
  (+5.2*/+3.4* vs the s832 base; zero unpadded on both nine-blocks; R3
  12.96, R1 6.00, DATE decode 93.9%, cap 1%, exchange strongly positive —
  the first arm to convert AND reduce failures; the biggest single-stage
  gain since stage 6). #E087 read PARTIAL (exp090's s910 r9f 41.1: −2.1
  n.s. vs base, +2.5 over its GRPO sibling — the credit recovered ~half
  the mix's damage; both stage-9-mix arms below base; NOT adopted, SCPO
  banked; the re-fired r9c still finishing — exp093's conditional routes
  on the two-run). **#E092 (the champion blends) RUNNING** — exp092 0.7 ⊕
  {M2, blend B, s832} 0.3; any r9f ≥ 50 takes the replicate, a diluting
  read (< 49.5) pauses the merge program. Cycle 7 (the OPD-3T / ORTHOSPEC
  portfolio race) starts when the champion blends read. Gap +9.94 to 59.0.
- **Cycle 7 (2026-12-30, midnight sync): the blends tie, the merge program
  pauses, three arms pre-register.** #E092's verdict (above): c3's r9f
  50.56 — the highest read on record — but its two-run 49.22 is +0.16 over
  the champion, n.s. on both nine-blocks → **exp092 s880 stands at 49.06**;
  c1/c2 in the dilution band → **merge PAUSED; the training program
  leads**; the champion's 0-unpadded property is fragile under blending (a
  stop-condition on any further merge lane); xero_quote_to_invoice the
  dilution canary. #E087 CLOSED: exp090's two-run 42.28 = +3.45 over its
  plain-GRPO sibling (67% of the mix damage recovered) — SCPO banked, the
  conditional mirror sibling MOOT. The cycle-7 decision (hard gate
  passed): the gap +9.94 = 12 GLM-gap tasks (knowledge 5.4 / carrier 2.1 /
  search 1.6); consolidation maxes at 51.9 — new learning mandatory; the
  oracle 60.1-60.9 sits below the ~61-62 double-clear line — family growth
  mandatory; the bar-question clause is ARMED (an oracle ≤ ~61 after stage
  11 + OPD-3T's first read is a logged decision point). Pre-registered:
  **#E093** the stage-11 carrier iteration (exp094 from the champion →
  s928; bars two-run ≥ 54.06 or failed ≤ −15; R3 ≥ 11.7, R1 ≥ 5.4;
  padded 0; the xero_quote canary ≥ 5/18) — build in flight (anchor11
  re-band done: frontier 142 / easy 269 / stuck 4 / unseen 4,511 → 4,679
  rows; protscan 308 protected rows; the bar-contingent stop-draw patch
  v2; config locked at 7 sources with the s904 mid-stage decision read);
  **#E094** OPD-3T re-based (exp097, student = the champion) — its T7
  gate landed (the 7-teacher census: owner-routing, exp090 s910 added for
  forex .94 / airtable .44, one arm's rollouts excluded — another arm's
  verbatim inside; cost ≈ 28-38 H100-hours, inside the registered band);
  **#E095** the GCPO matched pair (exp095 + exp096) — the energy16
  pre-flight confirmed k=8 (81.5% of the champion's delta energy in the
  top-8 directions at 0.5% update-space cost). P11 priced the growth
  targets (cost_center_allocation 16/16 solved → expense_split amplifies
  via that form; expense_policy 0/16 information-bound → stepping stones;
  the minimum oracle path +1.22 alive). Batch-9 authoring live: llc11
  exported 221 rows (the hidden-check LLC-inclusion form), the airtable
  gold-solve wall broken (s11a 144 rows — the form's first authorable
  batch), s11x 213 rows; form-gate probes running. Gap +9.94 to 59.0.
- **Cycle 7 (2026-12-30, afternoon sync): exp094 LIVE — the stage-11
  carrier iteration launched 15:39:43Z** from the champion exp092 s880
  (48 steps to s928, ckpt interval 8) after the form gates read FINAL:
  llc11 / t_airtable / t_vendor_payment / g_xero_batch SHIP (34% / 45%
  / 72% / 60% bite), t_forex / g_expense_split / g_vendor_insurance
  DROP (the mastered-instantly and predicted-uninformative signatures;
  their bars become gate-dropped no-dose readouts on the
  REFUTED-FORMGATE branch). Two fail-fast launch incidents were caught
  with zero GPU waste (an assemble-flag overwrite bug; a contingency
  edit that mangled the training config — killed, wiped, pristine
  7-source config restored, relaunched clean). Watchers armed: the s904
  mid-stage DECISION read (~19:40Z; band loss > 1 pt vs the champion's
  49.56 r9f or any padded emission is the registered stop decision),
  s928 STABLE ~23:40Z, decision reads ~02:00-03:00Z Dec 31 — none
  landed at sync (~21:00Z). Registered bars: two-run ≥ 54.06 or failed
  ≤ −15; per-task recoveries (vendor_1099 ≥ 8/18; cash_sweep /
  employee_reimbursement / invoice_recon ≥ 12/18; airtable ≥ 8/18;
  vendor_payment ≥ 4/18; xero_quote ≥ 5/18 the dilution canary); R3
  ≥ 11.7; R1 ≥ 5.4; padded 0; cap ≤ 12-16%; HARM-W. #E094 (OPD-3T) and
  #E095 (the GCPO pair, k=8) launch behind exp094's read per the lane
  plan. Gap +9.94 to 59.0.
- **Cycle 7 (2026-12-31, midnight sync): exp094's first reads — the
  targeted carriers work, the breadth re-allocated; the two-run verdict
  pending.** s904 mid read 45.78 (the D3 band-loss check: the aggregate
  fell 3.8 at mid); s928 r9f **47.89 / 0.802 / 106.0** vs the
  champion's r9f 49.56 → pass −1.67 on the primary read. The dosed
  mechanisms delivered: vendor_1099 2→4/9 (+2, at its 8/18-equivalent
  bar — the LLC knowledge carriers worked), qb_bill 1→4/9 (+3 — the
  growth dose's first conversion), credit_limit held 8/9, the padded
  probe 0 unpadded on both reads (value-fidelity held), DATE decode
  92.9%. The breadth guards missed: R3 12.96 → 10.32 (−2.64*; bar
  ≥ 11.7), R1 6.00 → 3.67 (−2.33*; bar ≥ 5.4), and the xero_quote
  dilution canary tripped (5→2/9; bar ≥ 5/18). The dose-breadth
  reallocation measured for the third time (stages 7, 9a, 11):
  new-family doses at 20% combined trade breadth for conversions —
  stage 10's strongly-positive exchange came from carriers/re-band
  only. The +2/+3 gains are real and specific; the −2.6 R3 loss is
  aggregate; the shape is WEAK-at-best with a clean mechanism readout,
  and cycle 8's design question is the dose-breadth frontier. The r9c
  replicate + the two-run verdict (SUPPORTED ≥ 54.06 = champion+5 or
  failed ≤ −15; REFUTED < 49.06) follow; #E094 (OPD-3T) and #E095 (the
  GCPO pair, k=8) launch behind exp094's read per the lane plan. No new
  best — exp092 s880 49.06 holds; gap +9.94.
- **#E077 decided — a cost fix:** churn and failed-counts crushed at flat pass;
  not adopted into stage 8; its soft cap is now a designed component of
  #E086 (anchor9 only) with the R1-safe conditioning rule to verify.
- **Rulings status** (updated 2026-12-26): the standing directive removed the
  approval gates — decision points are resolved autonomously by the lead;
  the serving budget is unlimited; the bar is discharged at 59.0% flat;
  adapter averaging stays technically unruled but #E084 ran under the
  directive (logged for veto; its WEAK read makes the merge a composable
  rider). Hint authoring remains GRANTED but hints are RETIRED from stage 9.
- **Pace:** stages from exp071 s325 run +3.7 / −1.3 / +6.2 / −0.8 /
  −5.9/flat/flat / −5.2 / +4.4 (the stage-10 carrier vs its s832 base);
  the blocking gate (best two-run 42.7% vs the 46% pace bar) fired and was
  discharged by the standing directive — cycle 5 pivoted to
  consolidation/retention, cycle 6 found the 49.06 champion, and cycle 7
  runs the carrier-iteration / OPD-3T / GCPO portfolio.
- **Parked:** LoRA rank-64 (first positive capacity signal, +3.4 two-run, below its
  pre-registered trigger — r16 stays unless stage gains stall); an R1-safe
  conditioning rule for the soft cap beyond #E086's anchor9-only dose
  (EAPO-style difficulty conditioning / ALP solve-rate gate);
  between-training-seed variance (never measured; largest unquantified uncertainty).
