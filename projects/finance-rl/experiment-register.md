---
last_edited: 2027-01-02
synced_from: private autoresearch/EXPERIMENTS.log (append-only register), 2026-12-31 (morning sync; #E093 VERDICT — exp094 s928 two-run 47.39 [r9f 47.89 / 0.802 / 106.0; r9c 46.89 / 0.799 / 105.2] vs the champion exp092 s880's 49.06 → pass −1.67/−1.67, never near the ≥ 54.06 SUPPORTED bar → REFUTED on the aggregate, THE CHAMPION STANDS; R3 10.32 [−2.64*] and R1 3.67 [−2.33*] FAILED, the xero_quote canary 2/9, the padded probe 0 on all three reads, DATE 92.9% held, cap ~2%; the delivery mechanisms validated — vendor_1099 2→4/9 [the LLC knowledge carriers], qb_bill 1→4/9 [the growth dose's first conversion], credit_limit + qb_void held under prot11; the dose-breadth reallocation measured a third time — the data-mix gradient channel has a measured ceiling; pre-registered routing — #E095 GCPO the critical arm [exp095 + exp096, same stage-11 mix; MECHANISM-SUPPORTED = the targets convert AND R3 holds], #E094 OPD-3T [exp097] the second leg; the cycle-8 analysis chain starts in parallel. No new best [exp092 s880 49.06 holds, gap +9.94] and no new #E entries — count stays 93; devlogs unchanged at 5,831 lines; afternoon sync ~16:00: (no milestones) — no movement since the morning sync [last private commit 00:42 EST = the cycle-8 context compile]; #E095/#E094 remain pre-launch; count stays 93; folded the context compile's pooled-18 refinements [vendor_1099 4→8/18 at its bar; qb_bill 1→6/18; vendor_payment 2→5/18] and the oracle growth to 61.56); midnight sync 2027-01-01: the loop WOKE — cycle-8 chain completed + decided [HARD GATE PROCEED ~00:45Z Jan 1; the stage-11 collapse NOT in the used subspace; MERGING DROPPED, OPD-3T THE decisive leg]; #E094/#E095 amended re-registrations + NEW #E096 [reverse-axis descendant probe] + #E097 [conditional stage-12 re-band] — count 93 → 95; #E095 LIVE both arms [staged-base parity 1.0016 / 0.0069 |Δlogp|/token / greedy-64 0.85; exp095 projected 00:44Z, exp096 plain 01:24Z; endpoints ~09:30-12:00Z Jan 1]; #E094 built + validated [exp097 launch-ready behind the 12:00Z wake-up; owner-map 57/100, ZERO always-band overlap; patch 17/17 tests]; no new best [49.06 / +9.94 hold]; devlogs unchanged [5,831]; no new loop questions; morning sync 2027-01-01 ~08:00 EST: #E095's first verdict — the ORTHOSPEC fresh-LoRA staged-base form REFUTED at lr 4e-5 [exp096 plain sibling COLLAPSED two-run 10.39 (r9f 9.89/0.320/408.3; r9c 10.89/0.347/393.4) — destroyed by step 24, never recovered; exp095 GCPO mid-read 16.89/0.561/261.2 — the projection HALVED the damage (pc 0.330→0.561, failed 394.9→261.2 vs the sibling at the same step); the destruction is a training-dynamics failure substantially INSIDE the champion's used subspace (the projection blocks it by construction) — the opposite geometry from the resume-form dose updates; the pair's MECHANISM-SUPPORTED verdict MOOT (both arms order-of-magnitude below the two-run ≥ 49.06 no-harm bar); the FORM-NULL branch FIRES → stage 12 routes to #E097 (the protection-preserving re-band, resume form); the projection survives as validated protective machinery awaiting a viable form (warm-started A / much lower LR / fewer steps); #E094 OPD-3T UNAFFECTED (resumes from the champion — no fresh LoRA) and REMAINS the decisive leg — formal verdicts + the lane pick at the 12:00Z wake-up]; no new #E entries [count stays 95]; no new best [49.06 holds, gap +9.94]; devlogs unchanged [5,831]; no new loop questions; afternoon sync 2027-01-01 ~16:00 EST: the 12:00Z wake-up's lane decision (logged ~14:00Z; one EXPERIMENTS.log-only private commit) — #E095 FORMAL [exp096 plain sibling two-run 10.39, collapsed; exp095 GCPO at its 48-step endpoint with reads DEFERRED behind the OPD-3T launch — the verdict already known from the 16.89-vs-10.22 mid-read; the fresh-LoRA staged-base form REFUTED at lr 4e-5; FORM-NULL stands → stage 12 routes to #E097 (exp098 if funded); the projection survives as validated protective machinery (6.3e-07 preservation; the halving in vivo)]; #E094 OPD-3T (exp097) LAUNCHED ~13:51 UTC — the decisive leg on the A100 training box (2+2 shape), one inference server with the 7 LoRA teachers loaded + smoked, all 16 sources (anchor11 + retain11 + 14 owner-routed per-teacher sources), 48 steps resuming from the champion exp092 s880 (no fresh LoRA), the step-904 five-trigger D3 mid read, the endpoint reads THE decisive evidence (the only solo-clearing scenario: the published IND capture band 96-103%); teacher-GPU/lane collisions resolved across 3 relaunches; no new #E entries [count stays 95]; no new best [49.06 / +9.94 hold]; devlogs unchanged [5,831]; no new loop questions; midnight sync 2027-01-02 ~00:00 EST: (no milestones) — no movement since the 08:52 EST launch record [devlogs 5,831 lines]; exp097 (OPD-3T) LIVE, the step-904 mid read pending, the endpoint reads later Jan 2; no new #E entries [count stays 95]; no new best [49.06 / +9.94 hold]; no new loop questions
---

# finance-rl — experiment register

Compact, sanitized register of every experiment in the finance-rl project, condensed
from the private append-only register. Ids #E001–#E097 span 2026-10-03 → 2027-01-01
(ongoing); #E044 was cancelled before registration and #E055 was never issued, so
there are 95 recorded entries. Run ids (exp002–exp097) are the training/eval arms;
the entry id (#Ennn) is the canonical key.

Two protocol eras, never compared directly: **October** numbers are single-run
evals on the real 100-task benchmark (n=100, ±5-10 pts noise); **December** numbers
are nine-block means — 9 rollouts × 100 tasks = 900 rollouts per arm — with paired
confidence intervals. `pass` = full-task pass rate; `pc` = mean partial credit;
`failed` = mean failed assertions of the fixed 712-assertion pool per 100-task
block. Failure buckets A-F name the assertion taxonomy: A forbidden effect,
B forbidden token sent, C vacuous negative, D required email absent,
E required content, F required record. Eval protocol and decision rules:
[README.md](README.md).

## Verdict vocabulary

- **Status** — `[PLANNED]` → `[RUNNING]` → `[DONE] | [KILLED]`. `[KILLED]` covers
  arms stopped before their registered read: VOID (instrument condition failed,
  not refuted), HARM (pre-registered stop rule fired), superseded, or not funded.
- **Verdict** — the pre-registered hypothesis outcome. **SUPPORTED**: primary bar
  met (December era: ≥15 fewer failed/712 vs the comparator arm, paired CI
  excluding 0; earlier entries used their own registered gates). **WEAKLY
  SUPPORTED**: 10-15 fewer failed, or pass +3-5 pts, CI excluding 0.
  **INCONCLUSIVE**: inside noise. **REFUTED**: below the bar; **REFUTED-HARM**:
  the harm rule fired and the arm was stopped.
- **KEEP / REVERT** — whether the intervention stays in the standing recipe or is
  backed out.
- Data builds are judged **ACCEPTED / NOT ACCEPTED** (quota + decisiveness gates);
  reference measurements carry their predicted band. "—" = no hypothesis verdict
  (build, reference, cancelled, or pending).

## Register (one line per experiment)

| id | run | status | description | verdict |
|---|---|---|---|---|
| #E001 | exp02 | DONE | First LoRA run: v1 synthetic set (1,007 tasks) on Qwen3.5-4B; first real-100 read — best 17.0% pass (`-r 3`), transfer confirmed | SUPPORTED; KEEP |
| #E002 | exp03 | DONE | v2 (103 curated tasks) continued from exp02 step_300; parity at 17.0%, no decisive gain | INCONCLUSIVE; KEEP |
| #E003 | exp04 | DONE | v2.1 (104 tasks) from exp02 step_210; 18.0% best, stopped early on budget | INCONCLUSIVE; KEEP |
| #E004 | exp05 | DONE | v3 (1,046 tasks; flat world + generic db checker) from exp02 step_210; 19.0% best, marginal | WEAKLY SUPPORTED; KEEP |
| #E005 | exp06 | DONE | v4 (1,049 tasks) continued from exp05 step_255; 16.0% — regression; repeated continuation drifts from the base distribution | REFUTED; REVERT to from-scratch |
| #E006 | exp07 | DONE | v6 (620 db-only tasks, tool-schema parity, verbatim prompt) from scratch: 19.0% / 0.621 pc — best Qwen checkpoint of the October line | SUPPORTED; KEEP |
| #E007 | exp08 | DONE | exp07 + 6 more epochs on v6: pc plateau ~0.647, pass flat — saturation after ~3 epochs | REFUTED (more epochs); KEEP ckpt series |
| #E008 | exp09 | DONE | v6, 50 epochs from scratch: pc ceiling ~0.66 while pass stuck 11-19% and train pass rose 14.7→44.6% — synthetic fit decouples from real transfer | REFUTED; REVERT (no epoch scaling) |
| #E009 | exp015-018 | DONE | GEPA prompt optimization on screened synthetic sets (v6-v6.3): validation gains were noise-fitting; no candidate beat the seed on real-100 | REFUTED; REVERT (line closed) |
| #E010 | exp019-020 | DONE | Harness parity (`by_id` exposure, v6.4) + GEPA minibatch 16 → 1.9x throughput; no real-100 gain | INCONCLUSIVE; KEEP v6.4 as better-specified data |
| #E011 | exp021-025 | DONE | Real-50 GEPA selection (exp021) + tau2/tau3 airline/retail ports (exp022-025): no improvement over seeds anywhere | INCONCLUSIVE/REFUTED; side-line closed |
| #E012 | exp026 | DONE | v6.1 (v6 + 1,153 gold-diff negative guards) from scratch: 12.0% vs 11.0% matched baseline, same failure structure — guards were name-decoy pins | REFUTED (as built); KEEP the finding |
| #E013 | exp027 | DONE | v7.1 mix (521 rows, 31% guards): 17% / 0.548 ≈ exp026 within noise; restraint guards bit 0/112 rollouts | REFUTED (richer mix as built); KEEP mining machinery |
| #E014 | exp028-029 | DONE | verl 0.9.1 port (GRPO sync lr 1e-6 / async lr 1e-5): flat, collapse at step 130 — no gain over prime-rl | REFUTED; REVERT (dead end) |
| #E015 | v7.2 build | DONE | Identifier-first temptation guards + bite-rate filter: 8/18 candidates bit (v7 baseline 0/14); 4 rows kept → v7.2 (520 rows) | SUPPORTED (dataset mechanism); KEEP |
| #E016 | exp030 | DONE | Train v7.2 from scratch (3 epochs): non-inferiority met at all checkpoints (17% / 0.58-0.61 pc); restraint gate split (A met, B failed) | WEAKLY SUPPORTED at one eval/ckpt, revised to SUPPORTED by #E017; KEEP |
| #E017 | exp031 | DONE | Paired nine-block (900 rollouts/arm) of exp027 s198 vs exp030 s195: the B-regression was sampling noise, the C-collapse a coverage artifact; total −5.35 pts* | SUPPORTED; KEEP v7.2/exp030 (instrument resolves ≥5-assertion effects) |
| #E018 | exp032 | DONE | Scan of exp030's training rollouts: the restraint family delivered live contrast (73/96 rollouts effective, 9/12 groups varied) but the delivered dose was 3 of 4 rows | SUPPORTED (delivery real); bite rates are policy-dependent |
| #E019 | exp033 | DONE | Re-screened all 18 restraint candidates under the exp030 policy: 5 survivors (2 recovered from the old filter's rejects); dose 3→5 rows (~1%) | SUPPORTED (small effect) |
| #E020 | exp034 | DONE | Bite-tested a 40-row sample of the inherited guard mass: only 12% of rows live, ~92% of guards never fire — rows too hard (65% at 0/8 passes) or already mastered | REFUTED (inherited mass inert); dose framing void |
| #E021 | exp035 | DONE | Full 520-row band audit: the pre-registered full-pass metric was mis-specified — corrected, ~92% of rows carry reward variance; guards 8.1% live, contrast set 22 rows | INCONCLUSIVE (instrument wrong, verdict withdrawn); guard liveness is the bottleneck |
| #E022 | exp036 | DONE | Mined guards from the policy's own recorded outputs: 392/502 rows carry some-but-not-all candidates; 4,703 survive the locked filter | SUPPORTED |
| #E023 | exp037 | DONE | Identifier-shape gate on the mined candidates: 512 measured-live guards over 146 rows — a v7.3 restraint mix is buildable from recorded data alone | EXPLORATORY; supply confirmed |
| #E024 | exp036 | DONE | Train v7.3 (v7.2 + 540 verified-live mined guards): disclosure 67.6→68.2% (CI incl. 0) with a clean intervention check — dataset-side restraint line closed | REFUTED (restraint capability-bound at 4B); v7.3 KEPT on non-inferiority |
| #E025 | exp038 | DONE | Re-measured the 540 injected guards inside exp036's own training rollouts: mean bite rate rose to 135% of pre-training — not suppressed even in-distribution | REFUTED (capacity gap, not distribution gap) |
| #E026 | exp039 | DONE | Rigorous claude-sonnet-5 disclose-given-sent from its own transcripts: 48.78% vs the 4B's ~68% at higher coverage → ~19-pt scale headroom | SUPPORTED (exploratory) |
| #E027 | exp040 | DONE | Decomposed bucket E (683 failed assertions): 33% recipient-coverage failures (no email / wrong party), 64% content-completeness failures | SUPPORTED (decomposition); recipient half is the actionable one |
| #E028 | exp041 | DONE | Mined recipient requirements from the policy's own sends: 350/482 rows carry candidates vs 3 positive requirements in v7.2 (against 850 prohibitions) → v7.4 built | SUPPORTED (stage 1) |
| #E029 | exp042 | DONE | Train v7.4 (+216 recipient requirements): recipient coverage flat (+1.1 n.s.); the apparent A/B/disclosure gain dissolved under length standardisation (~−0.5 pts; bodies 794→668 chars) | REFUTED; restraint capability-bound stands (5th null) |
| #E030 | exp043 | DONE | Retroactive length standardisation of the E017/E024/E029 disclosure comparisons: no restraint difference survives; instrument resolution ±3-5 pts | EXPLORATORY; all three nulls hold |
| #E031 | exp044 | DONE | Teacher-rollout spike — claude-sonnet-5 on 5 v7.2 tasks through the exact RL prompt/tool surface: 4/5 pass, short trajectories (median 6 turns) | SUPPORTED (spike); KEEP |
| #E032 | exp045 | DONE | Teacher set at scale — 1,560 rollouts over v7.2, 488 accepted trajectories over 191/520 rows (37%); median ~4.3k tokens | SUPPORTED |
| #E033 | exp046 | DONE | Forbidden-ACTION census (assertion classes no analysis had opened): 100% fail-when-engaged for both models; the 4B disengages ~3.6x less often than claude-sonnet-5 | EXPLORATORY; disengagement is the real axis |
| #E034 | exp047 | DONE | Warm-start SFT (1 epoch, 488 claude-sonnet-5 trajectories): qwen3_xml tool-call gate passed (61/61 parseable); SFT-only pc ~0.52 (base ~0.44, RL ~0.60) | SUPPORTED (gate); KEEP |
| #E035 | exp048 | DONE | RL (3 epochs) from the merged SFT warm start: lands at the from-scratch optimum (total +6.4 n.s., disclosure flat) — RL erases the initialization advantage | REFUTED; capability-bound confirmed from the strongest lever |
| #E036 | exp046 | DONE | v7.2.1 (v7.2 + 100 restored v6 rows = 620) vs exp030: total flat (+1.2 n.s.), bucket D worse — row count is not v7.2's deficit | REFUTED; KEEP v7.2 (520) canonical |
| #E037 | exp049 | DONE | exp030 recipe re-trained from a fresh seed on a dedicated 8xH100 cloud workspace: matched exp030 (Δ 2.1 failed/712) — instrument parity; single-seed + nine-block CI adopted as the decision instrument | SUPPORTED; KEEP exp049 as the reference |
| #E038 | exp051 | DONE | Reward shape (pc + pass)/2 pass bonus: pass −0.3, failed +11.8 (rollout-level CI excl. 0) — near-misses not converted, mild cost | REFUTED; REVERT to pc reward |
| #E039 | exp052 | DONE | lr 4e-5 at rank 16 (rank-128 arm amended out on literature prior); read at s130 after a preemption: failed −10.4*, pc +0.019*, second-largest carrier signal | WEAKLY SUPPORTED (upgraded after the instrument fix); lr 4e-5 = COMBINE candidate |
| #E040 | exp056 | DONE | v12 cued carrier data (GLM-5.3-authored, benchmark-native, gold-solve-gated): primary flat vs exp053 (−2.9 n.s.) but dev retrieval +15.6 pts*; beats real cross-domain data (−11.6* vs exp054) | REFUTED on primary; KEEP v12 family — reading moves, application binds |
| #E041 | exp050 | DONE | max_completion_tokens 1024→8192 (train/eval mismatch; 34-45% of gradient-bearing rollouts truncated): failed −10.3*, pc +0.015*; truncation 47%→16% | WEAKLY SUPPORTED; KEEP the 8192 cap |
| #E042 | exp053 | DONE | GatedDeltaNet LoRA coverage (adapt the 24 linear-attention layers, +1.0B params): ~2x faster to the plateau, same endpoint (+1.8 n.s.) | REFUTED (coverage not binding); KEEP for speed |
| #E043 | exp054 | DONE | 500 real non-finance AutomationBench tasks in the benchmark-native env: failed +8.7* vs exp053 — finance content matters more than construction at this size | REFUTED; DROP nonfin500 from mixtures |
| #E044 | — | KILLED | Planned GLM-5.3 SFT warm start — cancelled 2026-12-19 under the FULLY-RL constraint, before pre-registration | — |
| #E045 | exp055 | DONE | Prohibition-gate reward (a violation can never beat inaction): bucket A flat; the B gain is withholding (bodies 13% shorter, coverage −4.5 pts) | REFUTED; REVERT to pc |
| #E046 | exp057 | KILLED (VOID) | Read-before-write reward bonus: read_frac_before_write rose +0.01 vs the +0.20 instrument bar — the term never changed the behavior it paid for | VOID (not refuted) |
| #E047 | exp058 | DONE | v12i — implicit-pointer, carrier-ablation-gated v12 rewrite (stage-0 probe PASS: reading pays +0.31 pc): beats cued v12 by −26.7* failed, carrier −9.7* | SUPPORTED (2 of 3 registered bars); v12i becomes the data base |
| #E048 | exp059 | KILLED (superseded) | COMBINE toward the goal as originally designed — superseded by #E054's staged COMBINE; never run | — |
| #E049 | exp060-062 | DONE | 8192-cap × carrier data: exp061 (cued) −25.8* failed vs exp056 (SUPPORTED); exp062/062b (implicit) WEAKLY SUPPORTED — first pc over 0.66; exp060 comparator arm stopped (GDN neutral) | SUPPORTED (b) / WEAKLY SUPPORTED (c); COMBINE base → v12i |
| #E050 | exp063 | DONE | lr 4e-5 × 8192 × v12 cued: registered failed-primary not met (−5.9 n.s.) but pass +6.1* (26.6% — first checkpoint over the 23% bar) | REFUTED on primary; strong PASS effect recorded as secondary |
| #E051 | exp064/065 | KILLED (arms stopped) | Strict training verifiers alone (cued arm cancelled s~45; implicit arm stopped s~100 to free a lane) — the question was folded into #E052 | — (tested jointly in #E052) |
| #E052 | exp067 | DONE | "Report-only-findings" omission construct (+351 rows) on strict v12i at lr 1e-5: 25.2%/26.4% pass, 0.681/0.687 pc — both goal bars (≥23.0% pass, ≥0.660 pc) cleared and confirmed | SUPPORTED; GOAL MET (2026-12-20) |
| #E053 | exp066 | DONE (exploratory only) | Breadth at equal compute (1,449 vs 520 worlds, ~1 epoch): +2.8 n.s. at s130; 23.0% / 0.674 at s195 | INCONCLUSIVE (no registered read) |
| #E054 | exp068 | DONE | GOAL COMBINE (strict implicit s600∪s2k + report-only-findings rows, lr 4e-5), launched ahead of its gate under a compute deadline: s130 two-run 26.9/25.0% — criterion met | Criterion MET at s130 |
| #E055 | — | — | (number never issued — no entry in the source register) | — |
| #E056 | exp069 | DONE | Goal attempt — v12i 520 × lr 4e-5 from base: 26.3%/0.712 + confirmation 27.8%/0.709, both bars met; became stage 1 of the best lineage | Criterion MET, confirmed |
| #E057 | exp070 | DONE | Goal attempt 2 — exp067's data × lr 4e-5: 31.6%/0.725 + 32.9%/0.732 (+6.4 pass over exp067 from the lr change alone) | Criterion MET, confirmed; best of its day |
| #E058 | exp071/072 | DONE | Stage-2 refresh from exp069 s195 (re-banded pool + 1,616 fresh GLM rows) vs unchanged-pool control: −18.3* failed, +9.0* pass, replicated by the confirmation run | SUPPORTED |
| #E059 | exp073 | DONE | Same refresh from exp068 s130: −16.0* failed vs the same-checkpoint continue control; carrier −7.6*, retrieval +10.7 pts* | SUPPORTED |
| #E060 | exp074/075 | DONE | Stage-2 refresh from exp070 s195: the control collapsed (22.6%/0.522, 39% of eval rollouts at the 25-turn cap) while the refreshed arm held 34.2%; no gain at the pre-collapse step (s260 +4.8 n.s.) | SUPPORTED (as protection against over-training collapse) |
| #E061 | exp076 | DONE | lr 8e-5 (2x the recipe) vs exp070: flat at s195 (−2.0 n.s.) with rising mid-run instability — the lr lever is saturated | REFUTED; lr 4e-5 stays |
| #E062 | GLM-5.3 ref | DONE | GLM-5.3 under the identical nine-block protocol: 56.9% ±2.5 / 0.839 pc (its 59.0% headline is a single-run high draw); 10 of the 4B's 26 dev never-pass tasks GLM-reliable | SUPPORTED (measurement, inside the predicted band); the bar stays 59.0% |
| #E063 | exp077 | KILLED (HARM) | Stage-3 refresh from exp071 s325: the pre-registered collapse signature fired (~step 355) → stopped, hypothesis untested; the s390 calibration read showed a real but non-fatal warning | KILLED-HARM (not tested) |
| #E064 | exp078 | DONE | LoRA rank 64 vs rank 16 (exp069 recipe): pass +4.2*/+2.6 (two-run +3.4), failed −9.8* — the first positive capacity signal, below its adoption trigger | WEAKLY SUPPORTED; r16 stays (parked) |
| #E065 | v15 build | DONE (below quota) | v15 construct build (side-effect restraint, hard variants, carrier): 515 of ≥1,200 rows when stopped by strategy; rows consumed by #E067/#E068 | Build NOT accepted at quota |
| #E066 | K build (v16k) | DONE | K construct build — DATE-leak, precedence, omission record-all twins, evidence forms: 2,132 rows, every family ≥100% of quota, all decisiveness gates pass | Build ACCEPTED |
| #E067 | exp079 | DONE | Stage-4 v15 refresh from exp071 s325: restraint transfers (bucket A −6.5/blk, excluded writes 0.69x) but pays in completion (E/F up) — net zero | REFUTED; v15 rows not adopted as-is |
| #E068 | exp080 | DONE | Stage-4 K-construct package (probe-routed K rows + metadata strip) vs #E067 same-checkpoint control: pass +3.0* in both nine-blocks (two-run 37.8%); only precedence transferred of 4 families | WEAKLY SUPPORTED (primary); mechanism bar not met |
| #E069 | exp081→082 | DONE (as #E071) | Culprit-span penalty (negative credit on tool-call spans implicated in violations) — registered here, executed as #E071 | REFUTED-HARM |
| #E070 | exp081 | DONE | Stage 5 — K batch-2 + DATE ladder rungs + re-banded pool from exp080 s455: endpoint s520 two-run 36.5% vs 37.8% start — pass flat; DATE decode 31→78%, breadth restored | REFUTED on primary; mechanisms carried into stage 6 |
| #E071 | exp082 | KILLED (HARM) | Culprit-span penalty arm on the stage-5 base/data: pass −5.0*, pc −0.137*, required actions collapse (suppression) — stopped at s520 | REFUTED-HARM; grpo_culprit dropped |
| #E072 | K-v2 build | DONE | K-v2 build — K6 discovery rows (search must pay), epoch-decode ladder E0-E3 with a revert gate, never-pass forms: 1,143 primaries + 569 visible twins, all gates pass | Build ACCEPTED |
| #E073 | exp083 | DONE | Stage 6 on the K-v2 mix from exp081 s520: pass +5.9*/+5.6*, failed −32.8*/−31.2* → two-run 42.7% / 0.787 — largest stage gain on record; 2 of 3 mechanism bars met | SUPPORTED; KEEP (current best) |
| #E074 | — | KILLED (not funded) | Visible-twin attribution arm (hidden facts named in the prompt; planned exp084) — the share-rule probe read negative, so it was not funded | — |
| #E075 | s7 build | RUNNING | Stage-7 construct build — table-totals, unstated exemptions, authorized twins + date-scope, search-quality, date-window holds; B5 folded (GLM itself solves 1-day-boundary lapsed holds at ~5%) | — (build in progress) |
| #E076 | exp084 | RUNNING | Stage 7 from exp083 s650 (9-source mix, 130 steps; pre-registered +7 [+3, +11] two-run): HARM-C cap-share trigger fired ~s677 → forced s672 eval in flight; decision reads at s780 | — (pending) |
| #E077 | exp085 | DONE | Soft-cap shaping (pc − β·ramp(turns) on failing rollouts only; eval untouched), paired vs #E076: r9f 43.2% / 0.779 / 117.6, r9c 44.8% / 0.779 / 114.4 → two-run 44.0%; cap 22% → 2.9%/~3% (7.6x), failed −10.9/−14.0 rl*, pc +0.017/+0.018 rl*, pass flat (+0.8/+2.3 n.s.); R1 enumeration guard breached (0.52x) — a cost fix, not a pass fix | Cap goal MET; NOT adopted into stage 8 — stage-9 flank candidate |
| #E078 | exp086 | KILLED (not funded) | GiGPO anchor-state credit: a free pre-check on existing traces failed the shared-anchor bar (the policy is high-entropy from turn 1) — not funded, recorded dead | — (killed by pre-check) |
| #E079 | s650 probe | DONE | pass@k residue probe (7 tasks × 16 fresh rollouts, pooled with the nine-blocks → pass@34): optimization-bound — payroll_variance 33/34 (solved at k=16), contract_billing 22/34; information-bound — vendor_1099 1/34, wave_client 3/34, xero_quote 0/34, weekly_expense 0/34, financial_ratio 0/34 | EXPLORATORY (measurement; the pre-registered mapping is the verdict) |
| #E080 | exp086 | RUNNING (composed with #E081) | Stage-8 breadth re-dose from exp083 s650 (launched ~23:15 UTC under the human's authorization): hints 12% + discovery/anchor/twin/replay mix (anchor8 40%), steps 651-780, dedicated lane; probe routing kept totals 9 / ladders 8 rows; prediction +3.0 [+1, +6]; adoption requires breadth R3 ≥ 19.2 (0.9x) in BOTH runs | — (pending) |
| #E081 | exp086 | RUNNING (composed with #E080) | Hint-bearing training-prompt variants for the probe-confirmed information-bound residue — GRANTED 2026-12-25: 310 hint rows at 12% of the stage-8 mix (71 frontier + 84 stuck primaries + 155 hinted twins); every hint row ships a no-hint twin; leak gates; hint-lift gold 0.96-1.00; isolated by the #E082 no-hints control | — (pending) |
| #E082 | exp087 | RUNNING | No-hints control (exp086 minus the hints source; hint share → anchor8), spot lane — any exp086 − exp087 gap on the hint families' dev analogs is the hint effect; registered at launch per the parallel-experiments authorization | — (pending) |
| #E083 | exp088 | RUNNING | Stage-8 + soft-cap stack (exp086 + the #E077 pc soft-cap on the two cap-heavy sources, θ 0.65 / β 0.12) — tests whether the cost fix stacks with the breadth re-dose without the R1 suppression; registered at launch | — (pending) |
| #E084 | s650+s780 merge | RUNNING | Adapter-averaging consolidation pilot — the per-task best-checkpoint oracle reads 60.1% raw / 59.3% Jeffreys-shrunk (AT the 59.0% bar) vs the best single checkpoint's 44.0%, so the gap is consolidation/retention, not conversion: uniform 0.5/0.5 average of the two most complementary adapters (exp083 s650 + exp088 s780 — the latter unlocks 10 tasks s650 never passes while keeping DATE + restraint), parity gates first (logprob retention ~0.5, serving parity, correct base); SUPPORTED if a nine-block ≥ 46, WEAK 43-46, REFUTED if ≤ max(parent)+2; launched under the 2026-12-26 standing directive with the default-NO lifted and logged for veto | — (pending) |
| #E085 | measurement | RUNNING (first) | Eval-logprob arbiter nine-blocks (exp085 s780 + exp083 s650 + exp088 s780; the stage-9 base decision is on the critical path): serving-side logprobs + a small trace patch, three primary nine-blocks; pre-registered rule ρ = S_fail/S_pass on named dev segments — ρ < 1.5 on ≥ 2/3 segments → CONFIDENT-WRONG (retention arm leads), ρ > 2.5 → NEVER-COMMITS (step-credit arm leads), else MIXED (both arms launch, per-family routing) | — (measurement) |
| #E086 | exp089 | PLANNED | Stage-9 retention/consolidation arm (from exp085 s780, steps 781-910; conditional on #E084's read): flip9 construct replay 25-35% with per-task hold bars, previous-prompt replay 8-10%, mastered-prompt review ~2%, anchor9 50-60% with the soft cap on anchor9 only, scheduled doses (order matters); bars: two-run ≥ +5 vs exp085's 44.0 (or failed ≤ −15), noise-core ≥ +2 dev task-eq; guards R3 ≥ 12.7, R1 ≥ 2.1 floor, cap ≤ 12-16% | — (pending) |
| #E087 | exp090 | PLANNED (behind offline gate) | SCPO-style new-progress step credit (same base/mix/steps as #E086): bounded additive credit on FAILED rollouts' per-token streams, rule-based sibling marking (no LLM in the reward path), episode channel stays pc; offline pre-crediting gate over the persisted 3-arm rollouts first (five readouts: sign-flip share ≥ 25%, zero ordering violations, re-credited read-step advantage ≥ 0, phantom census ≤ 5%, marking fidelity ≥ 90%); wrappers: binary-pass-keyed filter, ordering invariant, uniform-spread control, ALP solve-rate gate, R3 ≥ 0.9x | — (pending) |
| #E088 | blend (3-way) | PLANNED | Family-blend consolidation, zero training — uniform 3-way average of exp089 s832 + exp090 s832 (scpo832) + exp088 s780 (the N-way averaging extension or the stacked-exact r'=48 form registered; the pairwise-round 2/3-1/3 fallback compounds truncation); bars: capture ≥ 50% of the 54.7-union's bank-covered exclusive wins, < 1/3 re-parks averaging default-NO; r9f probe first, r9c on ≥ 46; blend A's 44.6 replicate (< 46.3) means it does NOT become the blend base | — (pending) |
| #E089 | exp091 | RUNNING | MRPD PG-only own-trajectory replay from exp089 s832 (steps 833-880, 48 steps): one chronological, never-shuffled, variance-prioritized pass over STORED own-policy rollouts (exp085 s651-780 + exp089 s781-832 PEAK WINDOW only; s833-910 excluded per registration; exp090's window conditional on its s910 tree; 954 groups / 7,632 rollouts, uniform 8-trace chunks), PPO clip 0.2 on stored-vs-current per-token logprob ratios, GRPO advantages recomputed from stored rewards, NO KL/teacher — ruled legal (own-policy logs); bars: two-run vs best confirmed at launch (SUPPORTED ≥ +5 or failed ≤ −15; rl-CI decides), union capture ≥ 50%, clear 45.7 task-level resampled; guards: per-window clip-frac stop-draw > 0.35, prev-canary (fixed 128-row mastered sample) fire at −0.03, mid-stage nine-block at 50% | — (launched 2026-12-28 04:23 UTC; smoke passed — no generation, 2.2s/step, clip-frac 0.246/0.251, bank matches the dry run exactly) |
| #E090 | exp092 | RUNNING (build) | The carrier arm from exp089 s832 (steps 833-880, 40-60 steps NOT 130 — the registered response to the last-78-steps damage; funded by the s832 confirm 44.7 ≥ ~44): zero-pad carrier rows SCHEDULED at ~10% so probe-solved rows are never dropped (the stage-9 failure mode was the re-band removing mastered rows), probe-failed rows at 2x multiplicity, f9body REMOVED, one at-bar surface construct at 6%, four late-gain target families at 17% (≥ 100 rows each); per-family stop-draw kill-switch (za > 0.30 OR reward > 0.90 from step 1), ≤ 4-epoch participation caps, prev10 canary; bars: two-run ≥ 44.7, exchange rate ≥ 1:1 (≥ +2 dev task-eq conversions, ≤ 1 pt band loss), padded-ID probe 0, late-gain holds, HARM-W; the SCPO sibling (exp093) gates on exp090's s910 tree (also −5 ⇒ no sibling; less ⇒ launches same-mix; flat+ ⇒ SCPO becomes primary) | — (build in flight: re-band done, batch-8 authoring + probe waves live, mix locked, stop-draw patch validated) |
| #E091 | merges (M1a/M1b/M2/M3) | RUNNING | Merge-exploration portfolio (the GPU-free direction, pre-registered under directive #3 as the high-priority race lane): round-1 r9f probes on champion blend B — M1a B+s832 uniform 0.5/0.5, M1b B+scpo832 uniform 0.5/0.5, M2 B+s832 B-weighted 0.7/0.3, M3 B+s832+scpo832 TIES-merge (sign-consensus + magnitude trim, a new mode in the averaging script); unexplored dimensions: weighted blends, 2-way pairings, merge ALGORITHM (naive SVD-average vs TIES vs DARE); any r9f ≥ 47.5 advances to r9c, > 48 triggers immediate r9c and becomes the family-blend base; ~4 CPU merges + 4 eval-lane hours, ZERO training GPU | — (round-1 probes in flight) |
| #E092 | merges (C1/C2/C3) | RUNNING | Champion-blend probes — the #E091 round-3 compounding move applied to the new champion: exp092 s880 (0.7, the heavy parent) ⊕ {M2, blend B, exp089 s832} (0.3), all SVD rank-16; the drift diagnostics span the aligned-vs-divergent axis in one round (row-space cosine vs exp092's delta: 0.9996 for C3, nearly collinear, vs 0.978-0.979 for C1/C2, divergent lineages); gates all PASS and better than the #E091 family's (C3's 0.00151 recon the best on record); decision rules pre-registered: any blend r9f ≥ 50 → IMMEDIATE r9c (the >48 trigger extended against the 49.06 two-run champion), best blend becomes the family-blend base candidate; a diluting read (r9f < 49.5) says the champion's wins are self-contained — the merge program PAUSES and the training program (from the new champion) leads; CPU merges + sequential eval-lane nine-blocks, ZERO training GPU; padded-ID probe per blend (the champion's 0-unpadded property must survive) | — (probes in flight) |
| #E093 | exp094 | RUNNING (build) | Stage-11 carrier iteration from exp092 s880 (steps 881-928, 48-60 steps; the cycle-7 H1 and the only significant frontier left open after the #E092 dilution verdict): prot11 (the 4 regressed surfaces as protected sources, reduced-weight) + prev11/rev11 protected canaries; the bar-contingent stop-draw 0.30→0.50 for the unconverted named target families; FORM-level routing gates (a named family ships only if frontier+stuck ≥ 30 rows AND ≥ 30% of probed — same-form rows that master instantly do not ship); (a)-slice carriers (intercompany-exclusion rows, verbatim status tokens) + dev-twin analogs + llc11 (the hidden-check LLC-inclusion knowledge carriers, doubling as the OPD state-coverage fix); bars: two-run ≥ 54.06 (champion+5) or failed ≤ −15; the named per-task bars; R3 ≥ 11.7, R1 ≥ 5.4; padded probe 0; xero_quote canary ≥ 5/18; cap ≤ 12-16%; HARM-W | — (build in flight: anchor11 re-band done on the champion's own rollouts, protscan 308 rows, stop-draw patch v2, config locked at 7 sources with the s904 mid-stage decision read; batch-9 authoring + form-gate probes live) |
| #E094 | exp097 | PLANNED (behind T7 + the LLC pre-pass) | OPD-3T re-based (the cycle-7 H2; student = the champion): owner-routed multi-teacher on-policy distillation from the 7-teacher census set (exp090 s910 added — it owns forex .94 / airtable .44; a banned blend's vendor-credit rate corrected to the scpo arm's .22; xero_quote unroutable — the carrier channel owns it; one arm's stored rollouts excluded as own-policy data — they contain another arm's verbatim); native per-source OPD machinery + a ~150-250 LoC hybrid patch at the SCPO locus; success-masking + merge-guided down-weighting + a self-retiring teacher schedule; bars: ≥ +5 two-run / failed ≤ −15; union capture ≥ 50% of the 14-arm union; the knowledge members close ≥ 50% of champion→owner gaps; CAPTURE-REFUTED branch registered | — (T7 census done; the LLC pre-pass in flight; measured cost ≈ 28-38 H100-hours, inside the registered 25-40 band) |
| #E095 | exp095 + exp096 | PLANNED (pre-flight PASS) | The GCPO matched pair (the cycle-7 H3, the orthogonal-specialist arm): staged-base from exp092 s880 + fresh LoRA r16 with the champion-complement projection (delta-SVD top-k=8) vs a plain staged-base sibling; O_excess per-step on both arms; MECHANISM-SUPPORTED = churn ≤ half the sibling's at conversions ≥ sibling −1 task-eq; GUARD-FAIL hard stop (unrelated-family drop > 2 tasks); the energy16 pre-flight confirmed k=8 (the champion's delta concentrates 81.5% of per-module energy in the top-8 singular directions, effective energy rank ~6.4, at 0.5% update-space cost; k=12 the registered fallback for the MLP/k_proj tail) | — (pre-flight confirmed; falls back to 2 arms first if the sibling lane is contended, confound-flagged) |
| #E096 | merges (probe) | PLANNED | The reverse-axis descendant probe — the #E092 c3 recipe applied DOWN the lineage: exp092 s880 0.7 ⊕ exp094 s928 0.3 (SVD rank-16, zero training GPU; the small-ratio form, arXiv:2607.18026); rides one idle lane; bars: the xero_quote dilution canary ≥ 5/18 pooled; any padded-ID leak = STOP (the champion's 0-unpadded property is a stop-condition on merge lanes) | — (registered; the only remaining merge spend — merging dropped elsewhere per the cycle-8 race rule) |
| #E097 | exp098 (if funded) | PLANNED (conditional) | The stage-12 protection-preserving re-band — the #E093 successor design, conditional on the pair's FORM-NULL branch or the OPD-3T read: mastered rows KEPT at reduced weight (easy-out re-band), frontier enrichment retained, ≤ 10% new-decision share, LR separation 2e-5/4e-5, the protected enumeration/verification source, the M29 composition audit standing | — (conditional registration) |

## Experiment families

- **Dataset hardening v1→v4 and the first lineage (#E001–#E005,
  [era 03](history/era-03-dataset-hardening-exp03-06.md))** — LoRA on synthetic
  finance tasks transfers to the real benchmark at all (17-19% pass vs ~11-13%
  untrained), but curated continuation runs plateau and the v4 continuation
  regressed, so from-scratch training became the default.
- **v6 era and epoch scaling (#E006–#E008, #E012,
  [era 05](history/era-05-financebench-v6-exp07-09.md))** — v6 from scratch
  (19.0% / 0.621) stayed the best Qwen checkpoint of the October line; 6→50
  epochs saturate at pc ~0.66 with pass flat, and gold-diff guard augmentation
  changed nothing — the ceiling was neither training length nor assertion volume.
- **GEPA prompt optimization (#E009–#E010,
  [era 06](history/era-06-gepa-prompt-optimization.md))** — prompt-level search on
  synthetic validation overfits: every candidate lost to the seed on the real-100;
  the line was closed.
- **tau2/tau3 airline-retail side line (#E011,
  [era 07](history/era-07-tau3-v7-exp026-027.md))** — cross-domain ports and
  real-50 selection produced no improvement over seeds; closed as a dead end.
- **v7 restraint line (#E013, #E015–#E025, #E029–#E030,
  [era 09](history/era-09-restraint-line-closure.md))** — five independent
  dataset-side restraint interventions (name-decoy guards, bite-validated
  omission rows, policy-re-screened candidates, 540 policy-mined verified-live
  guards, recipient requirements) all left per-notification disclosure at
  ~68-70%: restraint at 4B is capability-bound, not data-limited;
  claude-sonnet-5 (~49%) and GLM-5.3 (~23%) locate the ceiling in model scale,
  not the benchmark.
- **Measurement discipline (#E017, #E021, #E030, #E033)** — the paired nine-block
  protocol, the reward-variance (not full-pass) gradient metric, mandatory length
  standardisation, and the forbidden-action census: the instrument resolves
  ~5-assertion effects, and every restraint claim smaller than that is noise.
- **Warm-start distillation (#E031–#E035)** — rejection-sampled claude-sonnet-5
  teacher trajectories (488 passing over 191 rows) passed the SFT gate
  (pc ~0.52), but RL from the warm start re-converged to the from-scratch
  optimum: initialization does not move the capacity ceiling; closed (and later
  barred by the FULLY-RL constraint).
- **December re-arm — single-factor levers (#E037–#E050,
  [era 10](history/era-10-v11-sdg-rearm-target-met.md))** — the instrument
  reproduced on a dedicated 8xH100 cloud workspace, then one-factor tests
  isolated the winning levers — carrier-dense GLM-5.3-authored data
  (v12 cued → v12i implicit, ablation-gated), the 8192-token per-turn cap
  (a train/eval mismatch fix), and lr 4e-5 (the pass lever) — while reward
  reshaping (pass bonus, prohibition gate, read-first bonus), GatedDeltaNet
  coverage (speed only), and 500 real cross-domain tasks were all refuted;
  combining the winners met the first target (≥23.0% pass / ≥0.660 pc) at
  exp067 and pushed to 31.6/32.9% at exp070.
- **Staged, policy-aware re-banding (#E054, #E058–#E060, #E063, #E067, #E070)** —
  resuming a checkpoint on a re-banded pool (solved rows dropped, frontier kept,
  fresh rows added) beat continuing on the unchanged pool twice and prevented a
  collapse the third time (the control fell to 22.6% with 39% of rollouts at the
  turn cap); restraint-only stage data trades completion for restraint at net
  zero.
- **K / K-v2 constructs and the GLM chase (#E062–#E078,
  [era 11](history/era-11-glm-chase-kv2.md))** — gold-solve-gated,
  decisiveness-gated GLM-5.3-authored construct rows (DATE-decode ladder,
  precedence, omission twins, discovery/search-must-pay) became the standing
  lever: stage 4 +3.0 pass, stage 6 +5.9/+5.6 (two-run 42.7% — current best);
  the active goal is beating GLM-5.3's 59.0% single-run pass (its nine-block
  mean is 56.9%), with stage 7 (#E076) refuted on the primary (a zero-sum
  reallocation: never-pass gains offset by breadth/completion costs), stage 8
  (#E080+#E081) running as three parallel arms with its flanks (#E082 no-hints
  control, #E083 soft-cap stack), soft-cap shaping (#E077) decided as a cost
  fix (stage-9 flank candidate), and GiGPO credit (#E078) killed by a free
  pre-check.

## Notes

- Statuses and verdicts reflect the latest recorded state in the source register;
  a few source header tags lag their appended results (#E019, #E020, #E064 are
  shown here as DONE).
- Run ids are chronological within eras but were amended (#E038 exp050→exp051;
  #E039 rank-128→lr-4e-5 before running) and occasionally shared (#E022/#E024
  under exp036; #E033/#E036 under exp046); the entry id is canonical. The #E083
  entry id (exp088, the stage-8 soft-cap stack) collides with the exp083 run id
  (the stage-6 best checkpoint) — the entry id is canonical here too. The
  cycle-5 ids #E084–#E087 likewise reuse exp-series run names from stages 7-8
  (their runs are exp089/exp090 and measurement merges) — the entry id stays
  canonical.
  The cycle-6 conditional SCPO sibling was pre-registered under run id exp093
  but mooted by #E087's closure before running; the #E093 ENTRY id is the
  cycle-7 stage-11 carrier iteration (run exp094) — the entry id is canonical
  here too.
- October-era single-run numbers and December-era nine-block means are not
  comparable: the same checkpoint (exp07 s210) moved pc 0.621 → 0.592 between
  single runs, and two nine-blocks of one checkpoint differ up to ~5 pts pass.
- Detail per experiment (pre-registrations, thresholds, deviations, CIs) lives
  in the private register; era distillations in [history/](history/), current
  state and headline table in [README.md](README.md), active objective in
  [GOAL.md](../../GOAL.md).

## Corrections (session audit 2026-12-24)

- **#E076 / exp084's data mix** is listed above as a 9-source mix; the launch log
  loaded 8 sources — the ninth (the holdwin family) folded to 4 rows.
- **#E075 stage-7 build** is shown above as RUNNING; it completed at 635 primary
  rows + 1,190 DB-profile instances (109.6M tokens), with the unstated-exemption
  pilot at 80% gold-recall.
- **2026-12-24 (evening):** #E076's forced s672 eval completed — 40.6% / 0.772 /
  121.7 failed (single nine-block), eval turn-cap share 8.6% (< the 10% stop bar) and
  pass −2.3 [−5.0, +0.3] vs stage start (the ≤ −3 stop bar not met) → NO STOP; the
  training-side cap rise (18-21%) is data length, not looping collapse. Read-plan
  correction: checkpoint interval 32 means there is no s715 — checkpoints are
  s672/s704/s736/s768/s780, so s672 was the halfway read; the s736 exploratory read
  is armed, then s780 r9f + r9c. A platform-wide restart briefly stopped all
  workspaces; training survived (~step 732), evals re-armed on the primary cluster.
- **2026-12-25 (midnight):** #E076's s736 exploratory read landed — 42.6% / 0.776 /
  121.8 failed (single nine-block) vs the stage start's 42.9 — flat at ~86% of the
  stage; eval turn-cap share 13.7% and rising. The s780 decision reads followed.
- **2026-12-25 (midnight):** #E076 decided — **REFUTED on the primary**: s780 r9f
  42.4% / 0.762 / 128.4 failed (+13.4*), r9c 41.4% / 0.769 / 125.0 (+8.4*), two-run
  **41.9% vs the base's 42.7 (−0.8**; predicted +7 [+3, +11]). Verdict correction per
  the registered np3 arithmetic: the N and T bars WERE met (never-pass +1.78*/blk;
  decode 90.4%) — a zero-sum reallocation (distinct reads −6.2*, held-out −2.9, cap
  share 22%), not a transfer failure. The registered **blocking gate fired** (best
  two-run 42.7 < 46%): stage 8 awaits the human's decision.
- **2026-12-25 (midnight):** #E077 held under a bounded-courtesy ruling — launches at
  the earlier of a non-stop human answer or ~03:00 UTC Dec 26 under silence, guards
  verbatim (reads/R1 ≥ 0.9x, cap ≤ 12% both runs, random-reward control); #E080's
  candidate-pool routing measurement runs as 0-token prep (measurement class, not
  funding). Stage 8 stays blocked either way.
- **2026-12-25 (morning):** verified — no status changes since midnight: the blocking
  ask is still unanswered (#E080 blocked, #E081 dormant), and #E077 holds under its
  bounded courtesy toward ~03:00 UTC Dec 26. Folded from the 2026-12-25
  eval-methodology pass: a −0.8 two-run pass null is an unresolved equivalence
  question — TOST at a pre-declared margin certifies, churn-beside-net-delta is the
  cheap diagnostic — so #E076's refutation rests on its failed-count and breadth
  bars (failed +13.4*/+8.4*, distinct reads −6.2*), not the pass delta alone.
- **2026-12-25 (afternoon):** the human's rulings landed (~15:45 UTC): **hint arm
  GRANTED** ("lets do this" = the composed continue+hints path) — GLM-5.3 may write
  short hints into training prompts for the probe-confirmed information-bound
  families (eval prompts verbatim; every hint row ships a no-hint twin; no teacher
  tokens as targets); adapter averaging stays default-NO (unruled). **#E080 is
  UNBLOCKED** and composes with #E081 at ~10-15% of the mix. Rows above are stale:
  #E077 **LAUNCHED** ~15:50 UTC per the bounded-hold ruling's release clause
  (exp085 = the stage-7 design + pc soft-cap on failing rollouts only, θ 0.65 /
  β 0.12, steps 651-780) — early training signal at step 710: turn-cap share 0.0%
  over 15 steps (the stage-7 arm: 18-21%), turns 10.5 vs 16-19, reward 0.90; the
  paired s780 read decides (guards: reads/R1 ≥ 0.9x, cap ≤ 12% both runs).
  #E080+#E081 **build complete** (~20:50 UTC): 739 rows — 426 hint-pair (213 pairs:
  exemption 39 / search 43 / bump-rule 42 / embargo 49 / totals 40; hint-lift gold
  0.96-1.00 all pass; fact-not-answer gate) + 313 breadth (discovery enum_ids 129,
  pipe-table computed-aggregate 109, fragment ladders 75); 135.8M generated tokens;
  147/147 build tests; leak-gate maxima 0.45/0.18; a routing probe of the pooled
  rows on exp083 s650 is running (measurement class). A human-prompted reward-avenue
  audit (~18:45 UTC) confirmed the dense per-assertion pc reward as load-bearing and
  named a not-yet-registered stage-9/flank candidate: #E080 data + rule-based
  SCPO/DARS step credit anchored to pc, under the R3 guard (implementation evidence
  requested from the vault's literature, 2026-12-25).
- **2026-12-26 (midnight):** #E077 decided on its paired s780 read — cap goal MET
  (turn-cap share 2.9% r9f / ~3% r9c vs the stage-7 arm's 22%, a 7.6x crush;
  failed −10.9/−14.0 rl*; pc +0.017/+0.018 rl*), pass flat (+0.8/+2.3 n.s.;
  two-run 44.0% / r9f 43.2 / r9c 44.8 — at/above the base s650's 42.7 with the
  stage-7 data): a cost fix, not a pass fix. The reads guard held barely (R3 0.93x)
  and the enumeration guard BREACHED (R1 quotes 2.33 vs 4.50 = 0.52x — the
  pre-registered suppression warning); recipient restraint recovered (R6 51.9% vs
  29.6%). NOT adopted into stage 8; parked as a stage-9 flank candidate.
- **2026-12-26 (midnight):** run-id corrections at launch — #E080's
  pre-registration named exp087; the launched composed arm is **exp086** (hints
  12% + breadth re-dose, dedicated lane, ~23:15 UTC, steps 651-780 from exp083
  s650), **exp087** became the #E082 no-hints control, and **exp088** the #E083
  soft-cap stack; all three registered at launch per the human's
  parallel-experiments authorization. Probe routing cut the stage-8 totals/ladder
  doses (109 → 9 and 75 → 8 rows kept — mostly already solved by s650), leaving
  hints as the main new-information lever. The vault's evening RL pass answered
  the SCPO/DARS loop question (mechanics implementation-grade); the loop logged
  the stage-9 candidate — stage-8 winner + SCPO new-progress step credit +
  expanded hint pairs — for cycle-5 strategy. Entry count 79 → 81 (#E082, #E083);
  run ids now exp002–exp088.
- **2026-12-26 (morning):** stage-8 partial reads — exp086 (#E080+#E081
  composed) REFUTED on the primary: two-run 36.9% vs the base's 42.7 (r9f
  38.1 / 0.764 / 132.8, pass −4.8 [rl −7.6, −2.0]*, failed +17.8*; r9c 35.8 /
  0.763 / 132.1, pass −6.8 [rl −9.6, −3.9]*, failed +15.6*); eval turn-cap
  share 33.8% (304/900 both runs); the hint families did not transfer to dev
  (vendor_1099 0/9, xero_quote 0/9, wave_client 2→1/9) and the blowout
  destroyed previously-reliable tasks (intercompany_transfer 9/9→1/9,
  qb_estimate 8/9→3/9); R1 quotes +1.67*, R3 −1.41*, DATE decode/revert held.
  exp088 (#E083 soft-cap stack) FLAT (r9f 42.1 / 0.786 / 115.1, all n.s.; cap
  halved to 18.1%). exp087 (#E082 no-hints control) still training (~s710,
  slower lane); rows above stay pending until its read completes the
  hint-vs-mix attribution and the re-triggered blocking gate (stage 7 −0.8,
  stage 8 −5.9/flat) is decided. Entry count stays 81; devlogs unchanged.
- **2026-12-26 (afternoon):** #E082 read — the no-hints control exp087 s780 is
  FLAT: r9f 41.0% / 0.794 / 111.6 (pass −1.9 n.s., pc +0.006, failed −3.4
  n.s.), r9c 40.2% / 0.783 / 117.4 (pass −2.3 n.s., pc −0.001) → two-run
  40.6%, eval turn-cap ~3%. The three-arm attribution completes: the stage-8
  blowout was HINT-DRIVEN (hints 36.9% with cap 33.8%; no-hints 40.6% with cap
  ~3%; hints+soft-cap 42.1% with cap 18.1%), the hint families did not transfer
  to dev in ANY variant (vendor_1099 0/9 everywhere), and the breadth re-dose
  alone neither helped nor hurt (39 routed rows). Rows above resolve: #E080+#E081
  (exp086) REFUTED on the primary; #E082 (exp087) flat; #E083 (exp088) flat.
  Three consecutive non-paying stages (7: −0.8; 8: −5.9/flat/flat); the
  registered blocking gate stands (best 42.7 < 46) — the plateau is real at
  ~42-43% under the locked protocol.
- **2026-12-26 (afternoon):** the human issued a standing directive (~18:05 UTC):
  the loop runs until the goal is met — no approval gates; blocking/pace gates
  amended to decision points resolved autonomously by the lead; observability,
  trajectory mining, curriculum pilots, and new reward/loss mechanisms
  authorized; serving budget unlimited; adapter averaging technically unruled.
  Cycle 5 opened: entry count 81 → 85 (#E084 adapter-averaging pilot RUNNING —
  default-NO lifted under the directive, logged for veto; #E085 eval-logprob
  arbiter; #E086 stage-9 retention arm; #E087 SCPO step credit). Standing
  decisions: hints RETIRED from stage 9 (hinted twins 77% vs primaries 24%);
  the bar stays 59.0% flat (composite arithmetic: reachable at 64%); own-policy
  trajectory replay ruled legal as the stage-10 escalation if #E086 is refuted;
  the dev-ceiling membership list is verified correct (note-text + held-out list
  updates pending). Run ids now exp002–exp090.
- **2026-12-27 (midnight):** #E084 read — **WEAK**: the 0.5/0.5 adapter average
  (exp083 s650 + exp088 s780) read **45.7% ±2.1 / 0.791 / 113.8** (3/900 errored
  — startup burst, 0.3% << the 2% re-run bar) vs parent exp083 s650's 42.9 /
  0.789: pass +2.8 [rl −0.0, +5.6], the rollout-level CI touching 0; dev 47.6
  (+4.0), held-out 43.8 (+1.6); eval cap 113/900 = 12.6%. Best single-checkpoint
  read on record; lands in the pre-registered WEAK band (43-46). The blend
  CAPTURES exp088's wins (qb_customer_onboard 7/9, qb_void 5/9, credit_limit 5/9,
  qb_bill 4/9, vendor_1099 1/9 — first nonzero anywhere) and LOSES some of
  s650's (qb_estimate 4/9 vs 8/9, wave_client 0/9 vs 2/9, intercompany 7/9 vs
  9/9): a MIXTURE, not a union — averaging recovered ~half the oracle gap it
  could in principle (+2.8 of ~+17). The confirmation replicate is NOT run
  (routing: WEAK ≥45 → the retention bar rises); the merge becomes a COMPOSABLE
  RIDER and #E086's adoption bar rises: exp089 must additionally clear 45.7
  task-level resampled, or capture strictly more.
- **2026-12-27 (midnight):** #E085 read — the arbiter completes: **CONFIDENT-WRONG
  on all three arms; exp085 s780 CONFIRMED as the stage-9 base.** Three
  instrumented nine-blocks (serialized exp085 → s650 → exp088; 0 errored; 0
  training tokens): pass 45.9 / 43.1 / 43.9 — all within the ±5-pt band of their
  records, so the logprob instrument reads through. ρ = S_fail/S_pass per the
  pre-registered segments: exp085 5/6 measured < 1.5, s650 6/8, exp088 8/8 — NO
  segment on ANY arm > 1.5. Mode-share concurs: fail-side mean P(argmax)
  0.75-0.92, ≥ the passing anchor in 21/22 cells (only weekly_expense@exp085
  MIXED, gap 0.054 vs the 0.05 materiality threshold). The noise core fails at
  its own passing-turn surprisal (failing-rollout compose steps 57-74% below the
  arm's own passing-turn mean; ≤1% above 2x) — committed wrong priors, not
  never-commits. Enumeration contrast LOW-surprisal on exp085 (ρ 0.90 vs s650's
  0.93) → the collapsed-entry branch did NOT fire. Routing: #E086 retention
  leads with the FULL enumeration doses; #E087 SCPO keeps its lane (low-entropy
  residual = efficient gradient target); curriculum pilot stays PARKED; entropy
  management does NOT join the watch list; weekly_expense "2,690" flagged as a
  data-fix candidate (ceiling-listed); bad_debt legal@ read as a committed
  omission.
- **2026-12-27 (midnight):** #E087 gate read + implementation — **the offline
  pre-crediting gate PASSES; exp090 gets a lane.** Operating point: single-use
  REFERENCE-ORDER monotonic crediting, α 0.9 (the only point passing all five
  readouts with strict ordering; α 1.0 REJECTED on 633 exact ties), θ 0.6, λ 0.4,
  credit GATED ON MIXED GROUPS (the binary-pass-keyed wrapper). Readouts (10,196
  branch-from-turn replays over the persisted 3-arm rollouts; 0 GPU / 0 tokens):
  sign-flip share 62.7% of the eligible target mass (bar 25%; flips concentrate
  in near-misses pc~0.8 at 81%; the never-pass band 72.7% — SCPO-eligible);
  0 ordering violations; re-credited read-step mean advantage +0.0073
  token-weighted (baseline −0.185; ~95% removed); phantom census 0% GATED (the
  un-gated counterfactual admits 98% of all-fail groups — the wrapper is
  LOAD-BEARING); marking fidelity 98.2% vs assertion-verified state diffs.
  CAVEATS PINNED: processing order decides the gate (the failure-turn-order
  frontier DESTROYS 55% of credit mass and FAILS — reference-order single-use is
  the faithful transplant) and α's passing window is [0.9, 1.0). Implementation
  validated: 17 + 9 unit tests green (ordering × 8 seeds, all-fail zero-stream,
  single-use monotonicity, replay parity vs the gate harness, config bounds,
  span movement, fallbacks; turn enumeration / LCS alignment / end-to-end);
  **real-data parity 5,701/5,701 mixed-group failures (exp086/087/088) match the
  gate's r_singleuse AND r_pure to 1e-12**; zero-GPU pair smoke through the real
  toolset → finalize → algorithm (r = 1/6 case: δ = 0.125 on exactly the read
  turn's 7/16 trainable tokens); full config resolution through the real loader.
  exp090 staged as an EXACT sibling of the exp089 mix (base exp085 s780, steps
  781-910, soft cap anchor9-only) + the scpo block; watchers staged (mid-stage
  read ~s832 + an exploratory nine-block; s910 final readout + primary +
  confirmation). Launch waits on the stage-9 data build.
- **2026-12-27 (midnight):** #E086 build in flight — exp089 data assembly:
  anchor9 re-band DONE (exp085's own s651-780 rollouts; 3,635-row pool = frontier
  476 + unseen 3,065 + replay 95 + stuck-share 48; mastered rows OUT, the easy
  band reserved as the mastered-review queue). Probe bands routed the flip9
  doses: k6e enumeration 52 kept (40% survival), s8l ladder 8, the OLD s8t
  totals pool 10 kept of 109 (9% — exp085 solves them at 91%), fresh
  harder-profile s9t rows did NOT bite (174/183 solved = 95%; 9 kept), s9s
  subject-line 34 kept (29% — the construct bites), supplement probe: s7totals
  raws 58 kept + **no-hint h8t primaries kept 39/40 (97.5% — exp085 almost never
  solves the convention-stated-NOWHERE totals form: the dev-matched depreciation
  gap)**. Combined f9tot ~126 routed rows — the ≥100 floor CLEARED with a
  construct-honest mix (stated-convention frontier rows + the unstated hard
  form). Mix LOCKED: anchor9 55% (pc_softcap-only) / prev9 9% / rev9 2% / flip9
  34% across six named sources; flip9/prev9/rev9 UNSHAPED (plain pc) so the soft
  cap cannot suppress the enumeration being reinstalled. Entry count stays 85;
  rows above resolve: #E084 WEAK (composable rider), #E085 DONE (measurement —
  verdict CONFIDENT-WRONG), #E086 building, #E087 gate PASSED (implementation
  staged).
- **2026-12-27 (morning):** stage 9 LAUNCHED (~05:20-05:50 UTC) as same-base
  siblings from exp085 s780, steps 781-910, on the identical 9-source mix:
  **exp089** (#E086 retention, dedicated lane) and **exp090** (#E087 SCPO,
  spot lane; the four-patch in-job sequence at the gate's pinned α 0.9 /
  θ 0.6 / λ 0.4). exp090's first-steps readouts reproduce the offline gate
  (read-step advantage −0.195 → +0.002; sign-flip 65.8% vs the gate's 62.7%;
  0 ordering violations; 0 phantom admissions — the binary-pass wrapper
  load-bearing live; 0 missing/span).
- **2026-12-27 (morning):** #E086 read — **REFUTED (both nine-blocks)**:
  exp089 s910 two-run **38.8%** (r9f 38.6 / 0.764 / 124.8; r9c 39.1 / 0.767 /
  123.1) vs base exp085 s780 (r9f 43.2 / 0.779 / 117.6; r9c 44.8 / 0.779 /
  114.4): pass −4.7 [rl −7.6, −1.8]* and −5.7 [rl −8.4, −2.9]*; pc
  −0.015*/−0.012; failed +7.2/+8.7 (rl CI + on the r9c); eval cap 3% both
  runs — a POLICY regression, not budget. The mid-stage r9x (s832) read
  44.3% / 0.782 / 116.1 (+1.1 n.s. — on track at mid-training), so the
  endpoint is a **LATE-PHASE COLLAPSE**: s832 +1.1 → s910 −5.2 (~6.3 pts over
  the last 78 steps; the second observed late-collapse after stage 4's epoch
  ladder). Mechanism hypothesis: small flip9 families over-fit late (f9enum
  60 rows at ~8.7 epochs, f9wave 19 at ~16). Union-capture bars never
  approached; the adoption bar (≥ 49.0, additionally clearing #E084's 45.7
  task-level resampled) decisively missed. Third consecutive failed stage
  (7 −0.8; 8 −4.7/flat; 9a −5.2).
- **2026-12-27 (morning):** #E087 running — exp090 at ~s819 (slowed spot
  lane; s910 read ~20:30 UTC). Its read is the pre-registered isolation
  (same mix as exp089 — does step-credit mitigate the collapse?): ~−5 again
  ⇒ the data mix itself is harmful; less regression ⇒ the credit partially
  protects; flat+ ⇒ the credit channel dominated. #E084's confirmation
  replicate stays queued behind the arms. Entry count stays 85; rows above
  resolve: #E086 DONE (REFUTED), #E087 RUNNING.
- **2026-12-27 (afternoon):** #E087 mid-stage read — exp090 s832 r9m
  **40.9% / 0.776 / 120.6** (single nine-block; pass −2.3 n.s. vs base
  exp085 s780's 43.2; behind the retention arm's s832 +1.1 on the same
  mix). The SCPO mechanism midread (steps 781-832): sign-flip share 63.6%
  (gate 62.7%), read-step advantage −0.239 → −0.040 (~83% of the mispricing
  recovered; offline predicted +0.007 — the live gap is the creditable-mass
  share), 0 ordering violations — the credit works mechanically; it is not
  converting to pass yet. Ops: exp090 was preempted at step 839 (spot lane);
  the resume watcher resubmitted from s832 (~78 steps at ~10 min/step), so
  the **s910 isolation read slips to ~09:00-11:00 UTC Dec 28**; cycle 6
  opens then. #E084's r9c replicate stays queued. Entry count stays 85;
  rows above: #E087 RUNNING (mid-stage read in, endpoint pending).
- **2026-12-28 (midnight):** cycle 6 opened early (~01:05 UTC) on the s832
  confirmation rather than waiting for exp090's slipped endpoint. exp089's
  mid-stage checkpoint s832 CONFIRMED: r9x2 **45.1%** → two-run **~44.7**
  (44.3 / 45.1) — the best confirmed two-run (dethrones exp083 s650's 42.7);
  #E086's REFUTED endpoint verdict stands (the s910 two-run 38.8 missed the
  ≥ 49.0 adoption bar decisively), but its mid-stage peak is now the standing
  checkpoint and the base for #E089/#E090. The fork sharpened: the per-task
  oracle lives in the FAMILY (union estimates 54.7-56.1; the 9-arm oracle 59.8
  sits at/below the ~61-62% double-clear point) — family growth required;
  stage 9a's collapse decomposed into a value-fidelity drop (leading zeros),
  a hidden gradient-curriculum reallocation, and decision-dose failure, all
  instrumented. Entry count 85 → 88 (#E088 family blend, #E089 replay, #E090
  carrier arm); run ids now exp002–exp093 (exp093 = the conditional SCPO
  sibling, gated on exp090's s910 tree).
- **2026-12-28 (midnight):** #E084 complete — blend A's confirmation replicate
  read r9c **44.6% / 0.798 / 107.4** (pass +2.0 n.s. vs s650 r9c; pc +0.015
  [rl +0.002, +0.027]*; failed −9.1 [rl −16.3, −1.9]*) → two-run **45.1** vs
  s650's 42.7 (+2.4): **WEAK** (the pre-registered 43-46 band); NOT ≥ 46.3 →
  blend A does NOT become the family-blend base — but the blend cuts assertion
  failures significantly while pass moves modestly (the composite captures
  partial credit where full-task pass doesn't flip yet). Standing two-runs:
  blend A 45.1 (45.7 / 44.6), s832 ~44.7 (44.3 / 45.1), exp085 s780 44.0
  (43.2 / 44.8), s650 42.7.
- **2026-12-28 (midnight):** #E089 smoke PASSED + LAUNCHED — exp091 live
  (04:23 UTC, dedicated 8xH100 lane, resumed from exp089 s832, steps 833-880):
  the replay bank assembles to exactly the dry-run numbers (954 groups /
  7,632 rollouts; 0 unusable — the stored logprobs cover every sampled token
  in both windows); NO generation (2.2s/step vs ~5-10 min on-policy — the
  teacher-forced forward pass is the whole step cost; steps 833-834 ship
  exactly 20 bank groups each, chronological from the exp085 window);
  clip-frac 0.246/0.251 and mismatch KL ~0.10 — BELOW the 0.35 stop-draw, so
  lr stays 4e-5 (the clip is the control); clean exit + full checkpoint at
  the smoke's end. Watchers armed: per-window clip-frac stop-draw, the
  prev-canary chain (fixed 128-row mastered sample, baseline probe first),
  mid-stage nine-block at s864, s880 decision reads r9f + r9c.
- **2026-12-28 (midnight):** #E090 build in flight — exp092 (the carrier arm):
  anchor10 re-band DONE on exp089's own s781-832 peak-window rollouts
  (s833-910 excluded per registration; 4,514 rows: frontier 220 + unseen +
  replay 44 + stuck 15, mastered OUT); the padded-emission census
  re-derived at assembly = **195 DISTINCT rows** (the research's 360 counted
  per-source attribution; f9body's 14 excluded with the family); the
  padded-ID emission probe BUILT + VALIDATED (reproduces every registered
  canary: 0/72 pre-stage-9 arms, 2/9 s832 po_email, 18/18 s910, 0/9 scpo832;
  amendment logged — the research's intercompany cells used a narrower scan
  than its own stated methodology; the probe's registered definition reads
  2/9 r9x and 7/9 r9f there, the extra hits genuine). Probe wave A: the
  195-row census on the s832 router reads solved 104 / frontier 78 / stuck
  13 — the s832 policy does NOT pass the padded census (46% carry variance;
  mean pc 0.81 frontier / 0.52 stuck) — the value-fidelity channel was
  degrading AT the peak; subj10 (120 rows) → 68 routed (the at-bar construct
  NOT mastered at s832, ~2.7 epochs at the 6% dose — inside the cap); batch-8
  authoring live (s10c carriers 186 rows / 240 specs with the PAD-FLIP
  executed gate — the gold run with every padded id replaced by its unpadded
  variant must fail ≥ 1 scored check; s10v 90 rows at 45% yield — the void
  construct's gold solve is genuinely hard; s10a/s10q re-running with
  authoring-gate fixes; s10f healthy); the s10c probe reads solved 151 /
  frontier 33 / stuck 2 — combined bite-gate 57% of carrier draws land on
  variance-carrying rows (> 50%: the registered scheduled-retest form runs;
  the variance-manufactured fallback NOT triggered). Mix LOCKED (6 sources,
  ratios verified to sum 1.0: anchor10 56% with the soft cap / prev10 9%
  protected / rev10 2% / carrier10 10% scheduled / subj10 6% / l10gain 17%);
  the stop-draw kill-switch patch validated (10/10 dry-run battery + the
  pytest subset at the pristine baseline; MUTUALLY EXCLUSIVE with the replay
  patch at the same insertion points — exp092 runs stop-draw + softcap only).
- **2026-12-28 (midnight) — status note:** #E087 (exp090) unchanged since the
  afternoon sync: still training on the spot lane toward s910, the isolation
  read due ~09:00-11:00 UTC Dec 28 (AFTER this sync); its tree gates exp093
  and the replay bank's conditional exp090 window. devlogs.md unchanged since
  the afternoon sync (5,652 lines).
- **2026-12-28 (morning):** #E084 extension — the registered reserve partners
  through the same pipeline (uniform 0.5/0.5 SVD rank-16; parents sha-verified
  identical across boxes): **blend B (exp085 s780 + exp088 s780) = 46.83%
  two-run** (r9f 46.44 ±2.96 / 0.795 / 107.6, cap 4.2%; r9c 47.22 ±2.36 /
  0.797 / 106.4, cap 3.1%) — **SUPPORTED** per the pre-registered bands (≥46
  both nine-blocks, either parent +3): the first SUPPORTED averaging read and
  the best checkpoint on record; vs s650, pass +3.56 [rl +0.83, +6.28]* /
  +4.67 [rl +1.90, +7.43]*, pc +0.013*, failed −10.1 [rl −17.5, −2.7]* —
  task-level significant on BOTH nine-blocks, the lowest failed counts on
  record. The strict adoption bar vs blend A (>45.7 task-level resampled) is
  NOT met (+1.72 two-run, n.s. on all three pairings) — B does not displace
  the stage recipe but DOES clear the 46.3 family-blend-base threshold →
  B is the base/parent for #E088. Capture broadest yet (keeps exp085's
  project_profitability 9/9, qb_estimate_conversion 8/9, qb_recurring_journal
  7/9 + exp088's qb_sales_receipt_batch 7/9, invoice_reconciliation 6/9 +
  beyond-both intercompany_invoice 7/9; only parent-win loss
  bank_fee_analysis 5→0). **Blend C (s650 + exp085) WEAK at 44.89** (r9f
  only; thinnest capture — exp085 descends from s650, so the pair
  re-expresses overlap; exp087 stays unprobed as the least-promising
  reserve). Parity correction: logp retention 0.84-0.95 per parent, NOT the
  ~0.5 sketched at registration — correlated s650 lineage; the midpoint
  property is confirmed by the reconstruction bound (served delta within
  1.9%/1.0% Frobenius of the exact average). Standings: B 46.83 > blend A
  45.11 > s832 44.7 > exp085 44.0 > s650 42.7; averaging captures ~+4.1 of
  the ~17-pt oracle headroom.
- **2026-12-28 (morning):** #E088 executed — the 3-way family blend (blend B +
  exp089 s832 + scpo832; uniform 1/3 ≈ the 4-way 1/6 exp085 + 1/6 exp088 +
  1/3 s832 + 1/3 scpo832; ONE SVD rank-16 truncation of the exact per-module
  average; merge gates energy16 0.99996, reconstruction 0.63%): r9f **47.22%
  ±2.85 / pc 0.803 ±0.009 / failed 102.3 ±4.0, cap 4.3%** — the registered
  ≥46 gate MET → r9c armed (chains behind exp091's r9c; beat-B condition
  r9c ≥ 46.44 → two-run ≥ 46.83). Lowest failed and highest pc on record.
  vs s650 +4.33 [+1.21, +7.46]* significant on every margin (stronger than
  B's own r9f-vs-s650); vs blend B +0.78 n.s. Union capture 6/9 = 67% of the
  54.7 union (bar ≥50% MET; the <1/3 re-park NOT triggered); bank-covered
  subset 4/4 = 100%; the 3 losses are all e88-exclusives (bank_fee_analysis
  5→0, invoice_reconciliation 6→2, travel_advance_settlement 5→1) — dilution
  at 1/6 weight compounds the mixture limit (aggregate capture 28% of 10.33;
  B's 2-way was 44% of 7.22). Padded-ID probe: 0 unpadded on the coverage
  set (s832's 2/9 po_email seed did NOT express at 1/3 weight); the known
  held-out pre-stage-9 exception unchanged. Averaging stays default-NO
  (unruled) — the two-run read decides.
- **2026-12-28 (morning):** #E089 RUN COMPLETE — exp091 finished 48/48 steps
  (one chronological pass over the 954-group/7,632-rollout bank; 16.5
  accelerator-hours, inside the registered 16-30 band; clean exit; s880
  STABLE). The registered consolidation signature held end-to-end: clip-frac
  0.246→0.083 (window A, staler) / 0.080→0.070 (window B, fresher — the
  staleness ordering exactly as registered); final |log ratio| 0.047; NO
  stop-draw; canaries s848 0.9736 / s864 0.987 / s880 0.980 all ABOVE the
  0.9565 baseline (no forgetting). First decision read (s880 r9f): **42.4% /
  0.773 / 118.6 — FLAT** (pass −0.8 n.s. vs exp085 s780's 43.2; cap 1%):
  per-task, gains credit_limit 2→6, qb_void 2→5, qb_estimate 3→4,
  intercompany_transfer 6→7 vs losses vendor_1099 6→1, qb_customer_onboard
  5→1, wave_product 4→1, capex 3→1 — the stage-9 REALLOCATION pattern, not
  consolidation; the mastered-TRAINING distribution and the eval-task
  distribution diverge at the family level (the 128-row mastered canary went
  UP while task-level wins churned). Preliminary verdict trajectory: FLAT on
  the primary; the union-capture bar reads on the r9c two-run (churn suggests
  PARTIAL at best). The MRPD-by-replay form does not beat MRPD-by-averaging
  (blend B 46.83 > the replay's ~42-44) at our scale. r9c + the mid-stage
  nine-block queued on the saturated platform; the watcher stack owns them.
- **2026-12-28 (morning):** #E090 LAUNCHED — exp092 live (8×H100 dedicated,
  submitted ~05:35 EST; resume exp089 s832 → steps 833-880, 48 steps):
  carrier10 is a DEDICATED 10% source where the 195-row padded-emission
  census is NEVER routed out (probe-FAILED rows at 2x multiplicity =
  prioritized re-draws; solved rows at 1x = scheduled retest) plus 120 fresh
  pad-flip-gated s10c carriers; the GRPO zero-advantage filter is the
  conditional gradient (gradient only on regression); bite-gate 57% > 50% —
  the registered scheduled-retest form runs (the variance-manufactured
  fallback NOT triggered). Mix: anchor10 56% (the s781-832 peak-window
  re-band; pc_softcap only here) / prev10 9% (mastered replay queue, 82
  variance carriers at 2x — the protected canary source) / rev10 2% /
  carrier10 10% / subj10 6% (68 of 120 kept) / l10gain 17% (129 rows: void
  21 / sync 55 / quote 24 / fx 29). The ≥100-routed-rows floors MISS on all
  four l10 families — s832 already masters the analog surfaces (void 77%,
  fx 82%, quote 70%, notify 69%) — launched under the registered fallback
  with the miss LOGGED (the s9t precedent); the ≤4-epoch caps + stop-draw
  govern the small families. f9body REMOVED. Kill-switch patch live
  (per-family rolling-10 za > 0.30 OR reward > 0.90 → stop-draw re-weighted
  to the anchor; prev10 canary −0.03; PROTECTED {anchor10, prev10, rev10};
  trips persist across preemption resumes; mutually exclusive with the
  replay patch). Batch-8 authoring complete: s10c 186/240, s10v 90/200,
  s10a-notify 178/200 (the graded-surface pivot — the airtable gold solve is
  unreachable for the authoring solver; logged limitation), s10q 79/200,
  s10f 160/200. Mid-stage decision read at the first stable checkpoint in
  850-875; s880 two-run decision reads land Dec 28 evening. Registered bars
  unchanged (two-run ≥ 44.7; exchange ≥1:1; padded-ID probe 0 unpadded,
  blip-qualified; late-gain holds; R3 ≥ 12.7, R1 ≥ 2.1; cap ≤ 12-16%).
- **2026-12-28 (morning) — status note:** #E087 (exp090, SCPO) UNCHANGED in
  verdict: still training toward s910 (at s861 as of ~06:30 UTC) — the
  isolation read slipped again to ~13:00 UTC Dec 28 and gates exp093 (also
  −5 ⇒ no sibling; less ⇒ launches same-mix; flat+ ⇒ SCPO becomes exp092's
  primary) and the replay bank's conditional exp090 window. devlogs.md
  5,652 → 5,730 lines (the #E084-extension and #E090 build/launch entries).
  Entry count stays 88; no new #E registrations; rows above resolve:
  #E088 r9f gate MET (two-run pending), #E089 DONE (first read FLAT; r9c
  pending), #E090 RUNNING (launched).
- **2026-12-28 (afternoon):** #E089 VERDICT — the replay arm REFUTED at the
  endpoint: exp091 s880 two-run **43.0%** (r9f 42.4 / 0.773 / 118.6; r9c 43.7 /
  0.779) vs its base exp085 s780's 44.0 — pass −0.8/−1.1 n.s., never approaching
  the ≥ +5 SUPPORTED bar; the union-capture bar FAILS (vendor_1099 6→1,
  qb_customer_onboard 5→1 vs credit_limit 2→6, qb_void 2→5 — the stage-9
  reallocation pattern, not consolidation). What survives: the ReplayBank +
  PG-replay machinery (one full pass in 16.5 accelerator-hours; clip-frac
  0.246→0.07 monotone; canaries s848/s864/s880 all above the 0.9565 baseline —
  zero forgetting); the failure is transfer — the mastered TRAINING distribution
  and the eval-task distribution diverge at the family level. MRPD-by-replay
  does not beat MRPD-by-averaging at our scale (blend B 46.83 >> 43.0); the
  machinery is banked (replay-from-a-blend, family-growth replay).
- **2026-12-28 (afternoon):** #E088 VERDICT — the 3-way family blend two-run
  **46.28%** (r9f 47.22 / 0.803 / 102.3 — the highest single-read pass AND pc on
  record; r9c 45.33 / 0.799 / 105.0 — the lowest failed count on record): vs
  s650 r9c, pass +2.8 [rl +0.1, +5.4]*, pc +0.016 rl*, failed −11.6 rl* —
  task-level significant; the beat-B condition (r9c ≥ 46.44 for two-run ≥ 46.83)
  NOT MET at 45.33 → **blend B (46.83) remains the champion.** Dilution is real:
  the 1/6-weight member's exclusives wash out (bank_fee_analysis 5→0,
  invoice_reconciliation 6→2, travel_advance_settlement 5→1); aggregate headroom
  capture 28% vs B's 44%. The frontier's verdicts: averaging is the best
  consolidation route at our scale; the capture is a mixture with real limits;
  both leading blends are task-level significant over the base; weighted blends
  are the untested next step.
- **2026-12-28 (afternoon):** standing directive amendments (the human) — **#2
  (~16:45 UTC):** the distillation ban is AMENDED for OWN RL-trained parents
  (multi-teacher on-policy distillation legal; external teachers stay banned;
  GLM-5.3 stays authoring/validation-only); orthogonal-subspace specialization
  authorized; citation correction banked (MRPD = arXiv:2611.24059, refuted at 43.0
  by #E089; MOPD = arXiv:2606.30406, the untested multi-teacher cell at our scale
  — the cycle-7 designs name them OPD-3T and ORTHOSPEC). **#3 (~17:20 UTC): the
  PORTFOLIO RACE** — merging (HIGH PRIORITY, near-zero GPU), OPD-3T, and
  ORTHOSPEC run with split GPU allocation; the worst performer drops after 1-3
  experiments each. **#E091 pre-registered and RUNNING FIRST** (the
  merge-exploration portfolio; row above). Entry count 88 → 89.
- **2026-12-28 (afternoon) — status note:** #E087 (exp090, SCPO) still trains
  toward s910 — the isolation read slipped again (exp090 at s870 as of ~14:50
  UTC; s910 due ~18:00-20:00 UTC), so the exp093 conditional (also −5 ⇒ no
  sibling; less ⇒ launches same-mix; flat+ ⇒ SCPO becomes exp092's primary)
  stays open. #E090 (exp092, carrier) QUEUED behind exp090's resume (the 8-GPU
  lane holder; waiting ~3h at ~14:50 UTC) — the mid-stage + s880 decision reads
  land tonight. devlogs.md unchanged (5,730 lines).
- **2026-12-28 (evening):** #E091 round 1 COMPLETE — the WEIGHTED blend breaks
  through. Four registered merge probes (CPU merges + A100 DP-4 nine-blocks, two
  lanes, zero training GPU): **M2 B(+)s832 0.7/0.3 = 48.67 r9f / 0.806 / 100.2 →
  r9c 46.67 / 0.800 / 103.9 → 47.67 two-run — the NEW CHAMPION** (beats blend
  B's 46.83 by +0.84; the highest single read on record; failed 100.2/103.9 the
  lowest; cap 1.3% the fast lane; task-level significant on both nine-blocks:
  +5.8*/+4.1* vs the s650 base, pc +0.024*/+0.017*, failed −15.9*/−12.7*; vs
  s832 r9f +4.33 [+2.09, +6.57]*; vs B +2.22 n.s. — the first 2-way blend to
  beat BOTH parents' records). M1a (B(+)s832 uniform) 47.00 / 0.804 / 102.8;
  M1b (B(+)scpo832 uniform) 45.33 / 0.788 / 112.4 (scpo's complementarity real —
  dept_expense_rollup + vendor_1099_prep kept + two beyond-both-parents wins
  (financial_close_checklist 5/9, xero_bill_entry 5/9) — but uniform dilutes the
  aggregate; cap 12.7%); M3 (3-way TIES, density 0.5, r16) **45.33 ±1.72 /
  0.799 / 105.6 → TIES does NOT become the default** (sign-consensus trims
  interference AND union: 50% exclusive-wins capture vs m2's 64%, 9.7% aggregate
  headroom; cap 4.0%). GATE AMENDMENT (logged): the svd-mode gate pair is
  structurally inapplicable to TIES (element-wise trim+election makes the delta
  intrinsically high-rank); the rank-48 replication (m3r48, merged + banked, NOT
  evaluated) keeps energy 0.9612 at 3x rank vs 0.9588 at r16 — the 0.20
  Frobenius gap is the algorithm's shape, so the amended ties gate is
  energy-based (ties_energy16 ≥ 0.90 hard block, recon reported not gated; m3
  passed at 0.9588; the original gate had auto-blocked its eval ~5 min).
  Dilution measured at the 2-way: m2 keeps 4/4 B-exclusive wins
  (intercompany_invoice 8/9, intercompany_balance_recon 7/9,
  xero_bank_reconcile 7/9, wave_freelance_invoice 6/9) + s832's
  financial_close_checklist (B 3→6) and credit_limit (B 9→7) with ZERO B-win
  losses on either read; uniform m1a loses B's qb_void +
  intercompany_balance_recon; s832 exclusives lost only vendor_1099_prep +
  forex_gain_loss. Union arithmetic (3-parent union 53.67, best parent B 46.44,
  headroom 7.22): m2 +2.22 = 30.8%; m1a +0.56 = 7.7%; m1b −1.11 = −15.4%;
  exclusive-wins m2 7/11 = 64%, m1b 7/11 = 64%, m1a 5/12 = 42%. Round-2 weight
  curve (B+s832): 0.5/0.5 47.00 / 0.6/0.4 48.11 / **0.7/0.3 48.67 (the peak)** /
  0.8/0.2 46.56 — clean single peak; the two-run champion stands; TIES PARKED;
  DARE untested; m2b (B(+)scpo832 0.7/0.3) + m6 (the B-heavy 3-way) still
  running. Ops: ~4.6 + 0.5 A100 lane-hours; merges CPU-only; recon on all four
  svd arms (0.0065-0.0075) better than blend B's own 0.0189.
- **2026-12-29 (midnight) — status note:** exp090 (#E087, SCPO) still trains
  toward s910 — s892 at ~22:30 UTC Dec 28, slowed to ~23 min/step on late-stage
  long episodes; the s910 isolation read (due ~05:30 UTC Dec 29) had NOT landed
  at sync and still routes the conditional SCPO sibling exp093 (also −5 ⇒ no
  sibling; less ⇒ same-mix; flat+ ⇒ SCPO becomes exp092's primary) and the
  replay bank's exp090 window. exp092 (#E090, carrier) QUEUED ~11h behind
  exp090 on the contended 8-GPU pool (vacation capacity gone: only 3 dedicated
  H100s free, another team holds lanes) — places when exp090 finishes; decision
  reads ~13:00 UTC Dec 29. The cycle-7 new-directions research is designed and
  ranked: D1 OPD-3T (owner-routed multi-teacher distillation from our RL
  parents; P(≥+5) ~0.30-0.40) + D2 ORTHOSPEC (orthogonal specialists on the
  merged base with the churn-replication control; P ~0.20-0.35) — both enter
  cycle 7 alongside the merge program; neither alone clears 59.0 twice. devlogs.md
  5,730 → 5,749 lines (the #E091 round-1 evening entry). Entry count stays 89;
  no new #E registrations.
- **2026-12-29 (morning) — #E091 round 2 COMPLETE; status note:** the weight
  sweep brackets the peak — m4 (B+s832 0.6/0.4) 48.11 ±1.86 r9f / 0.807 /
  100.0 → two-run **47.56** (47.00 r9c; r9f −0.56 [−4.40, +3.29] n.s. vs m2;
  keeps the most parent wins, 70% exclusive, converts less aggregate,
  23.1%); m5 (0.8/0.2) 46.56 ±2.34 (4/4 B wins kept, zero s832 exclusives —
  1.5% aggregate capture); m2b (B+scpo832 0.7/0.3) 46.33 ±2.90 / 0.796 /
  106.7, cap 9.4% — **the scpo pairing direction CLOSED** (zero scpo
  exclusives kept; the ramble persists; no further scpo pairings warranted);
  m6 (the B-heavy 3-way 0.55/0.275/0.175) 47.44 ±2.00 / 0.807 / 102.6, cap
  3.9% — a 0.06 near-miss below the 47.5 r9c bar, the pre-registered rule
  applied strictly (no replicate; a coronation would need r9c ≥ 47.9, above
  every replicate on record): beats the naive 1/3 family blend's r9f (47.44
  vs 47.22) with the highest exclusive-wins capture of any blend (5/6 = 83%)
  but the smallest aggregate amplification (+1.00 = 13.8% of headroom) — the
  union frontier is additive-across-parents, not 3-way-in-one. Gates all
  PASS (m4 0.99994/0.00729, m5 0.99997/0.00496 — best recon yet, m2b
  0.99996/0.00625, m6 0.99995/0.00673); ~6 eval-lane-hours, zero training
  GPU. **M2 (47.67) STANDS as champion + family-blend base; the weight axis
  is saturated at nine-block resolution.** Round-3 recommendation: hold M2;
  apply the 0.7/0.3 recipe to new parents as they land (exp092's s880,
  exp090's s910); TIES/scpo stay parked; micro-weights only on otherwise-idle
  lanes. Ops: exp090's s910 went STABLE 04:22 UTC and its armed r9c eval
  fired into a busy eval lane (held by the m6 read) and died on engine init —
  re-fire needs the stale claim cleared + a free lane, so the isolation
  verdict did NOT land and exp093 routing stays open. exp092 unblocked by
  moving boxes: the 8-GPU training pool's placement broke for the workspace
  (20+ zero-minute placement failures at submission), so the carrier arm
  trains directly on the A100 eval box (2 train + 2 infer GPUs, coexisting
  with the exp090 evals) from exp089 s832 → s880 — live with 256 inflight
  rollouts and all six stage-10 sources loaded, ETA ~11:00-15:00 UTC.
  devlogs.md 5,749 → 5,764 lines. Entry count stays 89; no new #E
  registrations.
- **2026-12-29 (afternoon) — #E090 VERDICT: the carrier arm SUPPORTED on every
  registered bar; exp092 s880 = THE NEW CHAMPION at 49.06 two-run.** r9f
  49.56/0.810/99.3 failed (the highest read and lowest failed count on
  record) + r9c 48.56/0.804/102.7; pass +5.2 [+2.1, +8.4]* / +3.4* vs the
  base exp089 s832 (both rollout-level CIs exclude 0); pc +0.028*; failed
  −16.8/−5.0. **Zero unpadded emissions on BOTH nine-blocks** — the
  value-fidelity channel fixed; the registered guards: R3 12.96 ≥ 12.7
  (breadth restored +3.66* vs the base's 9.29), R1 6.00 ≥ 2.1 (enumeration
  tripled +3.22*), DATE decode 93.9% (+8.1), cap 1% (≤ 12-16%), exchange
  strongly positive (the first arm to convert AND reduce failures) — the
  biggest single-stage gain since stage 6; the cycle-6 design pattern
  (scheduled carriers + kill-switches + short-run + the dose law) validated
  end-to-end. The compounding move fires: exp092 s880 is the new blend
  parent (0.7 champion / 0.3 challenger). **#E087 (SCPO) PARTIAL:** exp090
  s910 r9f 41.1/0.779/114.4 — −2.1 n.s. vs the base exp085 s780 but +2.5
  over its plain-GRPO sibling exp089 (38.6): the credit recovered ~half the
  mix's damage (prev9 0.968 vs 0.879; credit_limit 7/9 vs 2/9; the
  read-conditional protection boundary held to the endpoint); both
  stage-9-mix arms below the base → the data was the dominant problem; NOT
  adopted; the SCPO algorithm banked as validated machinery for a HEALTHY
  mix (the cycle-7 OPD-3T / ORTHOSPEC arms may compose it). The r9c
  replicate re-fired cleanly and was still finishing at sync — the two-run
  sets the PARTIAL band and still routes the exp093 conditional (also −5 ⇒
  no sibling; less ⇒ same-mix; flat+ ⇒ SCPO becomes primary). **#E092
  pre-registered + RUNNING** (the champion blends: exp092 0.7 ⊕ M2 / blend
  B / s832 0.3; ≥ 50 r9f takes the immediate replicate; < 49.5 dilution
  read pauses the merge program). Standings: exp092 s880 49.06 > M2 47.67 >
  B 46.83 > family 46.28 > s832 44.7 > exp085 44.0 > s650 42.7; oracle
  59.8; **gap +9.94**. Cycle 7 (the portfolio race) starts when the
  champion blends read. devlogs.md unchanged (5,764 lines). Entry count
  89 → 90 (#E092).
- **2026-12-30 (midnight) — #E092 VERDICT: a statistical tie; the champion
  stands; the merge program pauses. #E087 CLOSED; cycle 7 opens on three
  pre-registrations.** The champion-blend probes read: c3 (exp092 0.7 ⊕
  s832 0.3, the aligned ancestor at 0.9996 row-space cosine) r9f **50.56
  ±1.81 / 0.814 / 98.4 failed — the highest read on record** (tightest CI
  too); the pre-registered ≥ 50 trigger fired and its r9c ran immediately
  (47.89 / 0.801 / 104.7) → **two-run 49.22 vs the champion's 49.06:
  +0.16, n.s. on both nine-blocks** (r9f +1.00 [−2.35, +4.35] with a
  held-out +5.11* that did not replicate; r9c −0.67 [−4.19, +2.86]) — by
  the coronation standard (task-level significance on both nine-blocks)
  **exp092 s880 STANDS**; c3 becomes the family-blend base candidate.
  c1 (⊕ M2) 49.11 / 95.9 failed and c2 (⊕ B) 49.33 / 98.2 sit in the
  < 49.5 dilution band → **the divergent-parent merge program PAUSES; the
  training program (from exp092) leads** — a 0.3 share of a divergent
  parent (cos 0.978-0.979) washes out that parent's own exclusives
  (c1 loses M2's intercompany_balance_recon 7→2 + wave_freelance 6→2; c2
  loses B's invoice_recon 6→2 + wave_freelance 5→2) while the aligned
  ancestor acts as REGULARIZATION, not union-capture (s832: zero exclusive
  wins vs the champion; c3 keeps 4/4 champion exclusives; each divergent
  blend still posts ONE beyond-both win — c1 vendor_1099_prep 6/9, c2
  inventory_valuation 6/9 — real complementarity worth ~+1 task). The
  padded probe: the champion's 0-unpadded property is FRAGILE under
  blending — c3's r9c posted 1 unpadded emission on the registered set
  (the first registered-coverage violation since the channel was fixed);
  c1 leaked 4 on a non-registered task; c2 clean — a stop-condition on any
  further merge lane. xero_quote_to_invoice is the dilution canary (5/9 →
  1-2/9 under ANY 0.3 second parent). Ops: 3 CPU merges (~8 min) + 4
  sequential nine-blocks (~5.5 lane-hours), zero training GPU, zero
  errors, cap ≤ 1.4% everywhere. **#E087 CLOSED (~23:55 UTC):** exp090
  s910 r9c 43.44 / 0.787 / 110.4 → **two-run 42.28 = +3.45 over its
  plain-GRPO sibling (67% of the mix damage recovered)** — the "credit
  protects" branch; zero ordering violations, read-conditional protection
  held to the endpoint; the SCPO algorithm is banked as validated
  machinery for a healthy mix and the conditional mirror sibling (run-id
  exp093) is MOOT — the stage-9 mix, not the credit, was the failure.
  **Cycle 7 (hard gate passed, ~00:30 UTC Dec 30):** the gap +9.94 = 12
  GLM-gap tasks (knowledge 5.4 / carrier 2.1 / search 1.6); consolidation
  maxes at 51.9 — new learning mandatory; the oracle 60.1-60.9 sits below
  the ~61-62 double-clear line — family growth mandatory; merge PAUSED;
  the bar-question clause ARMED (an oracle ≤ ~61 after stage 11 + OPD-3T's
  first read is a logged decision point). Pre-registered: **#E093** the
  stage-11 carrier iteration (exp094 from exp092 s880 → s928, 48 steps;
  bars two-run ≥ 54.06 or failed ≤ −15), **#E094** OPD-3T re-based (exp097,
  student = the champion, behind T7 + the LLC pre-pass), **#E095** the
  GCPO matched pair (exp095 + exp096). Prerequisites landed: **P11**
  pass@(16,T) on the growth targets' dev twins under the champion
  (cost_center_allocation 16/16 SOLVED → expense_split amplifies via that
  form only; expense_policy_violation 0/16 information-bound → stepping
  stones; vendor_1099 6/16 — the LLC-inclusion gate has base support;
  qb_void 12/16, qb_customer_onboard 12/16, icbr 7/16, qb_bill 3/16,
  xero_quote 3/16, wave_client 3/16, vendor_credit 1/16; the minimum
  oracle path +1.22 ALIVE; the growth rows GO at 150 specs each); **T7**
  the teacher census (conflict mass low-moderate — max per-token KL .070
  vs the .17-.29 pooled-conflict band, mode-conflict 0.0 on every pair →
  plain owner-routing per the pre-registered rule, per-family hotspots
  flagging where rank-gating could matter if ever pooled; the teacher set
  ruled at SEVEN with exp090 s910 added for its forex .94 / airtable .44;
  a banned blend's vendor-credit rate corrected — the best true teacher is
  the scpo arm's .22; xero_quote unroutable — no teacher beats the
  champion; one arm's stored rollouts excluded as own-policy data — they
  contain another arm's verbatim over 129k states; the single-member-LLC
  inclusion state is 0-rows-ever across all 35 training sources (the 1099
  doses all teach the exemption direction) — llc11's ≥100-row floor
  justified; measured cost ≈ 28-38 H100-hours, inside the registered
  25-40 band — pooling all teachers would multiply the scoring term ~6×);
  **#E095 pre-flight** (the champion's delta concentrates 81.5% of
  per-module energy in the top-8 singular directions, effective energy
  rank ~6.4; k=8 blocks only 0.5% of the update space — CONFIRMED, k=12
  the registered fallback for the MLP/k_proj tail). **#E093 build in
  flight:** anchor11 re-band done on the champion's own s833-880 rollouts
  (pool 4,926 → 4,679 rows: frontier 142 / easy 269 / stuck 4 / unseen
  4,511 — the champion solved more than stage 10's re-band: frontier −78,
  stuck −11); protscan 308 protected-candidate rows (4 surfaces, cap
  80 each); the bar-contingent stop-draw patch v2 (PROTECTED =
  anchor11/prot11/prev11/rev11; canary prev11; trips persist across
  preemption resumes); config locked (7 sources: anchor11 50% with the
  pc softcap / prot11 6% / prev11 8% / rev11 1% / carrier11 15% / llc11
  8% / target11 12%; lr 4e-5, 8192 cap, GDN LoRA r16; resume s880 → s928,
  ckpt interval 8 with the s904 mid-stage decision read); watchers staged
  (resume loop, stop-draw ledger, mid-stage + s928 reads, prot11
  draw-presence). **Batch-9 authoring live:** llc11 exported 221 rows (260
  specs → 232 packaged → 222 oracle-accepted (85%) → 221, zero drops; the
  no-rule-anywhere gate rejected 28 authoring attempts that explained the
  LLC rule — the hidden-check discipline working; 11 gold-solve rejects);
  the graded airtable surface's gold-solve wall DIAGNOSED + BROKEN (its
  assertions matched only fields the agent itself set — rowId-keyed
  updates never carried the record ID, the exact mechanism that shipped
  zero rows in batch 8; fixed by request-side record-ID retention +
  fields-only assertions + a Pending-seed gate; s11a exported 144 rows —
  the form's FIRST authorable batch; an export-time world-mutation bug
  found + fixed, 58 false drops recovered); s11x exported 213 rows (0
  drops); s11p mid-wave; carrier/llc form-gate probes running. Standings:
  **exp092 s880 49.06 (CHAMPION)** ≈ c3 49.22 two-run (family-blend base)
  > c2 49.33 r9f > c1 49.11 r9f > M2 47.67 > B 46.83 > family 46.28 >
  s832 44.7; oracle 59.8; **gap +9.94**. devlogs.md 5,764 → 5,793 lines.
  Entry count 90 → 93 (#E093, #E094, #E095).
- **2026-12-30 (morning) — #E093 build: batch-9 COMPLETE (1,434 rows,
  9/9 families); the form gates make their first ship/drop decisions.**
  The authoring program finished at 1,434 exported rows with zero
  export drops (llc 221 / icbr 115 / status 155 / airtable 144 [hard 59
  + notify 85] / fx 213 [window 137 + totals 76] / pay 212 [overwrite
  119 + plain 93] / xbatch 84 [split 60 + window 24] / split 149 /
  vendor 141; 37,228 authoring-oracle calls / 283.3M tokens; the llc11
  id blocks stay reserved for top-ups). Two structural machinery finds
  banked: the s11b split gold wall is real (79 gold fails — the
  authoring model must issue TWO equal invoices) but 60 value-split rows
  exist (a state 0-rows-ever before), and an export-time
  world-mutation bug was fixed (the gold solve mutates the
  oracle-cached task's nested records in place — the s11a family-gate
  re-run was scoring the post-solve world; export gates now run on the
  pre-solve packaged task; 58 falsely-dropped rows recovered). The
  pre-registered FORM gates read on 5/8 probes (ship = bite ≥ 30 rows
  AND ≥ 30% of probed, vs the champion ×8): **llc11 SHIPS (75/221 =
  34%), t_airtable SHIPS (65/144 = 45% — the hard form ~all-stuck: the
  champion never updates the graded tracker correctly; the notify twin
  mostly solved), t_vendor_payment SHIPS (137/212 = 77% — the
  committed-prior overwrite bites nearly 100%; 0 solved on the biggest
  overwrite stems), t_forex DROPPED (42/213 = 20% — 171/213 solved, 80%
  of the window rows MASTER INSTANTLY; the same mastered-instantly
  signature as stage 10's l10fx: the synthetic rows are easier than the
  eval task and would not transfer; per the registration the family does
  not ship, its draws redistribute to the shipped target11 families, and
  the registered forex bar (≥ 17/18) becomes a gate-dropped no-dose
  readout — the FORMGATE falsification branch's forex datapoint),
  a_icbr rides carrier11 at 1x/2x (7/115 = 6%; no ship gate — the
  convention-stated-once form is READ by the champion), carrier10
  re-probe healthy (142/443 = 32% — the scheduled channel's
  multiplicity input)**; the status probe was still running and the g_*
  growth probes queued at sync (all-probes-done ~14:00Z) → assemble →
  exp094 launches on the A100 lane; the s904 mid-stage decision read and
  the s928 + two-run reads land Dec 31 early UTC. No new best — exp092
  s880 49.06 (CHAMPION) holds; gap +9.94; #E094/#E095 stay pre-launch
  (T7 teacher set + energy16 k=8 pre-flight done). No new #E entries —
  register stays 93. devlogs.md 5,793 → 5,805 lines.
- **2026-12-30 (afternoon) — #E093 ASSEMBLY + LAUNCH: exp094 LIVE
  15:39:43Z; the form gates read FINAL (8/8).** The last three probes
  landed and the verdicts finalized (ship = bite ≥ 30 rows AND ≥ 30% of
  probed, vs the champion ×8): t_vendor_payment refined to **152/212 =
  72% SHIPS** (the morning's 137/77% was a partial probe; the
  committed-prior overwrite is the strongest bite on record — 0 solved
  on the biggest overwrite stems), **g_xero_batch 50/84 = 60% SHIPS**
  (the first-ever growth dose), **g_expense_split 1/149 = 1%
  DROPPED** (predicted), **g_vendor_insurance 7/141 = 5% DROPPED** (the
  stepping-stone caveat materialized) — beside the morning's llc11
  (75/221 = 34% SHIPS), t_airtable (65/144 = 45% SHIPS), and t_forex
  (42/213 = 20% DROPPED — the M20 mastered-instantly signature). The
  growth outcome mirrors P11 exactly; the three dropped bars become
  gate-dropped no-dose readouts on the REFUTED-FORMGATE branch.
  exp094 launched from exp092 s880 → steps 881-928 (48 steps; ckpt
  interval 8) with all seven sources loaded (anchor11 4,038 @50%
  softcap-only / prot11 308 @6% PROTECTED / prev11 280 @8% canary /
  rev11 64 @1% / carrier11 690 @15% scheduled / llc11 75 @8% / target11
  267 @12% = t_airtable 65 + t_vendor_payment 152 + g_xero_batch 50;
  5,722 tasks; the bar-contingent stop-draw 0.50 live on the shipped
  families). The ≥100-routed-rows floors MISS on 4 of 6 named families —
  launched with the miss LOGGED per the stage-10 precedent. Two
  fail-fast launch incidents, both caught before any GPU time was
  wasted (an assemble-flag bug — repeated flags overwrite; a contingency
  edit that mangled the training config to 6 sources — killed, wiped,
  pristine 7-source config restored, relaunched clean). Watchers armed:
  the s904 mid-stage DECISION read (band loss > 1 pt vs the champion's
  49.56 r9f or any padded emission → the registered stop decision),
  s928 STABLE ~23:40Z, and the s928 decision reads (r9f + r9c + the
  padded probe on both + the prot11 draw-presence thirds) land
  ~02:00-03:00Z Dec 31 — none landed at this sync (~21:00Z). The
  registered bars stand: two-run ≥ 54.06 or failed ≤ −15; vendor_1099
  ≥ 8/18; cash_sweep / employee_reimbursement / invoice_recon ≥ 12/18
  recovered; airtable ≥ 8/18; vendor_payment ≥ 4/18; xero_quote ≥ 5/18
  (the dilution canary); R3 ≥ 11.7; R1 ≥ 5.4; padded 0; cap ≤ 12-16%;
  HARM-W. #E094 (OPD-3T) and #E095 (the GCPO pair) stay pre-launch —
  they launch behind exp094's read per the lane plan. No new best —
  exp092 s880 49.06 (CHAMPION) holds; gap +9.94. No new #E entries —
  register stays 93. devlogs.md 5,805 → 5,831 lines.
- **2026-12-31 (midnight) — #E093 FIRST READS: the targeted carriers
  work; the breadth guards missed; the two-run verdict pending.**
  exp094 s928 r9f read **47.89 / 0.802 / 106.0 failed** vs the champion
  exp092 s880's r9f 49.56 / 0.810 / 99.3 (pass −1.67 on the primary
  read); the mid-stage s904 read was 45.78 (the D3 band-loss check: the
  aggregate fell 3.8 at mid). The dosed mechanisms delivered exactly as
  designed: **vendor_1099 2→4/9 (+2, AT its 8/18-equivalent bar — the
  LLC knowledge carriers worked)**; **qb_bill 1→4/9 (+3 — the growth
  dose's first conversion)**; credit_limit held 8/9; **the padded probe
  read 0 unpadded on BOTH reads** (value-fidelity held through the
  stage); DATE decode held 92.9%. The breadth guards FAILED: **R3
  12.96 → 10.32 (−2.64*; bar ≥ 11.7)**, **R1 6.00 → 3.67 (−2.33*; bar
  ≥ 5.4)**, and the xero_quote dilution canary tripped (**5→2/9**; bar
  ≥ 5/18). The dose-breadth reallocation is now measured for the third
  time (stages 7, 9a, 11): every stage that doses NEW families trades
  breadth for conversions — stage 10's strongly-positive exchange came
  from carriers/re-band only; stage 11's target11/llc11 doses at 20%
  combined pulled the R3/R1 base. The +2/+3 gains are real and
  specific; the −2.6 R3 loss is aggregate. Verdict trajectory:
  WEAK-at-best (below the champion on the aggregate) with a clean
  mechanism readout — the knowledge carriers and the growth dose are
  validated delivery mechanisms, but the 20% combined dose share was
  too high; cycle 8's design question is the dose-breadth frontier (the
  za-threshold protected the shipped families but did not protect R3's
  base). The r9c replicate was running at sync (~2h out) — the two-run
  verdict vs the registered bars (SUPPORTED ≥ 54.06 or failed ≤ −15;
  REFUTED if two-run < 49.06) follows its landing; #E094 (OPD-3T) and
  #E095 (the GCPO pair) still launch behind exp094's read per the lane
  plan. No new best — exp092 s880 49.06 (CHAMPION) holds; gap +9.94.
  No new #E entries — register stays 93. devlogs.md unchanged (5,831
  lines).
- **2026-12-31 (morning) — #E093 VERDICT: stage 11 REFUTED on the
  aggregate; the delivery mechanisms validated; the champion stands.**
  exp094 s928 two-run **47.39%** (r9f 47.89 / 0.802 / 106.0; r9c 46.89 /
  0.799 / 105.2) vs the champion exp092 s880's 49.06 — pass
  −1.67/−1.67, never near the ≥ 54.06 SUPPORTED bar; the REFUTED
  < 49.06 branch fired. Guards final: R3 10.32 (−2.64*; bar ≥ 11.7)
  FAILED; R1 3.67 (−2.33*; bar ≥ 5.4) FAILED; the xero_quote canary
  tripped (2/9; bar ≥ 5/18); the padded probe 0 on ALL THREE reads
  (value-fidelity held); DATE decode 92.9% held; cap ~2%. Validated
  delivery mechanisms: the LLC knowledge carriers convert (**vendor_1099
  2→4/9** — the never-before-seen state dosed at 75 rows); the growth
  dose converts (**qb_bill 1→4/9** — the family's first-ever movement);
  credit_limit and qb_void held under prot11. The dose-breadth
  reallocation is measured for the third time (stages 7, 9a, 11): a 20%
  combined target/llc dose converts the named targets but pulls the
  R3/R1 base — stage 10's strongly-positive exchange (carriers-only at
  10%) goes negative at the stage-11 dose profile; **the data-mix
  gradient channel has a measured ceiling**. Pre-registered routing,
  both legs re-based to the champion: **#E095 GCPO is now the critical
  arm** (matched pair exp095 [champion-complement projection k=8] +
  exp096 [plain staged-base sibling] on the SAME stage-11 mix;
  MECHANISM-SUPPORTED = the targets convert AND R3 holds) with **#E094
  OPD-3T (exp097)** the second leg (per-token KL transfer, no data-mix
  gradient; the T7 teacher set ruled). The cycle-8 analysis chain starts
  in parallel — the dose-breadth frontier its central question. No new
  best — exp092 s880 49.06 (CHAMPION) holds; gap +9.94 (standings:
  49.06 > M2 47.67 > stage-11 47.39 > B 46.83). No new #E entries —
  register stays 93. devlogs.md unchanged (5,831 lines).
- **2026-12-31 (afternoon) — status note: (no milestones).** The private
  loop is quiet since its last commit at 00:42 EST (the cycle-8 context
  compile; STATE.md/EXPERIMENTS.log unchanged since 00:28; devlogs.md
  unchanged at 5,831 lines). No BUILD/LAUNCH entries and no build
  artifacts for #E095 (exp095+exp096) or #E094 (exp097) — both remain at
  their pre-flight state (energy16 k=8 confirmed; T7 teacher set ruled),
  launching behind exp094's read per the lane plan. No new best — exp092
  s880 49.06 (CHAMPION) holds; gap +9.94. No new #E entries — register
  stays 93. Fold from the cycle-8 context compile (pooled 18-rollout
  refinements of #E093's per-task bars): vendor_1099 4→8/18 (AT its
  ≥8/18 bar; llc11 mastered at step 887), qb_bill_payment_batch 1→6/18
  (g_xero_batch mastered at step 892), vendor_payment 2→5/18 (≥ its
  ≥4/18 bar), total reads −8.89*/rollout (30.25 → 21.36 pooled); the
  family oracle grew to 61.56 (stage 11 +0.50 despite the aggregate loss
  — two first-ever unique wins at 1/18), brushing the ~61-62 double-clear
  line.
- **2027-01-01 (midnight) — the loop woke: cycle 8 decided (HARD GATE
  passed); the #E095 GCPO pair LIVE; #E094's OPD-3T machinery built
  (launch-ready).** The cycle-8 analysis chain completed Dec 31 evening
  (analysis → research → strategy + three CEO verdicts, 19:12-19:38 EST)
  and the decision logged 2027-01-01 ~00:45 UTC: the stage-11 collapse
  is NOT in the champion's used subspace (the stage-10 control
  identical; mechanism = the dose-polarity reallocation + the two-faced
  re-band); MERGING DROPPED (the race rule); OPD-3T the decisive leg
  (the only solo-clearing scenario); the five-trigger D3 spec replaces
  the mis-specified one; the bar-question surfacing completes with
  OPD-3T's first read. Entry count 93 → 95: **#E094/#E095 amended
  re-registrations** (the OPD-3T teacher set now EIGHT registered /
  seven served; the pair honestly re-scoped with pre-registered
  pre-predictions — the plain sibling's O_excess expected at the
  dimension-corrected null 1-2%, NOT 79%; the FORM-NULL branch routes
  stage 12), **#E096** the reverse-axis descendant probe (exp092 0.7 ⊕
  s928 0.3; canary ≥ 5/18 pooled; a padded leak = STOP) and **#E097**
  the conditional stage-12 protection-preserving re-band (exp098 if
  funded). **#E095 LAUNCHED**: the staged champion base built +
  parity-validated (retained 1.0016, |Δlogp| 0.0069/token, greedy-64
  agreement 0.85 — step-0 IS the champion under a fresh LoRA); the GCPO
  k=8 bases reproduce the pre-flight exactly (E8 0.8152 unweighted /
  0.785 energy-weighted; k=12 the fallback); unit battery + 2-step smoke
  ALL PASS (preservation 6.3e-07); **exp095 (projected, the critical
  arm) live 00:44:41Z Dec 31** (step 1 at 01:27Z; step-1 O_excess at the
  −O_null floor = fully projected; step_24 mid read ~05:20Z / step_48
  ~09:20Z) and **exp096 (plain sibling, observe-only) live 01:24:11Z**
  on a dedicated 4-GPU H100 workspace after the managed job lane's
  two-day zero-minute death (the registered workaround); endpoint reads
  r9f/r9c land ~09:30-12:00Z Jan 1 with the MECHANISM-SUPPORTED contrast
  (churn ≤ half the sibling's over the 4 named families at conversions
  ≥ sibling − 1 task-eq; the targets convert AND R3 ≥ 11.7). **#E094
  BUILT + VALIDATED, NOT launched** (the 12:00Z wake-up picks the lane):
  owner-map 57/100 tasks routed with ZERO always-band overlap (the KL
  structurally never touches the 19-task always band); three rulings
  APPROVED (the s910 teacher = the retention arm's exp089 s910 endpoint
  — the registration's "exp090 s910" a transcription slip;
  vendor_payment → the scpo arm .333 > .278; employee_reimbursement →
  s910 by the lineage tie-break); s928 owns 13 slots; the eighth teacher
  unserved (zero routable rows); the 16-source mix re-split (anchor11
  3,448 + retain11 693 + 14 per-teacher sources; ~41.9% KL draws;
  shares = 1.0 exactly); the patch (SPOD success-mask + merge-guided
  down-weighting + per-family beta retirement + the dead-zone KL-only
  fix) 17/17 unit tests, composes with the live tree; the config
  validates (resume = the champion's full checkpoint; 48 steps to the
  s928-equivalent; the step-904 five-trigger D3 mid read; softcap+opd3t
  patch set); one teacher server + 7 LoRA adapters; ~28-38
  H100-h-equivalent. No new best — exp092 s880 49.06 (CHAMPION) holds;
  gap +9.94 (the family oracle stands at 61.56). devlogs.md unchanged
  (5,831 lines); STATE.md unchanged since 00:28 Dec 31 (the movement is
  EXPERIMENTS.log-only); no new loop questions.
- **2027-01-01 (morning):** #E095's first verdict (logged ~08:24Z): the
  ORTHOSPEC staged-base fresh-LoRA form **REFUTED at lr 4e-5** — exp096
  (the plain sibling) collapsed to two-run **10.39** (r9f 9.89 / 0.320 /
  408.3; r9c 10.89 / 0.347 / 393.4; destroyed by step 24, never recovered)
  and exp095 (GCPO, projected) read **16.89 / 0.561 / 261.2** at its
  step-24 mid-read — the projection HALVED the damage (pc 0.330 → 0.561;
  failed 394.9 → 261.2 vs the sibling at the same step). The destruction
  is a training-dynamics failure (random A × lr 4e-5) running
  substantially INSIDE the champion's used subspace — the projection
  blocks it by construction, the opposite geometry from the resume-form
  dose updates (outside it) — so the pair's MECHANISM-SUPPORTED verdict is
  MOOT (both arms order-of-magnitude below the two-run ≥ 49.06 no-harm
  bar; the collapse replicates across the sibling's two nine-blocks, far
  outside the ±5-10-pt single-run noise band). **The FORM-NULL branch
  FIRES: stage 12 routes to #E097** (the protection-preserving re-band in
  the resume form); the projection survives as validated protective
  machinery awaiting a viable form (a warm-started A, a much lower LR, or
  a fraction of the steps). **#E094 OPD-3T is unaffected (it resumes from
  the champion — no fresh LoRA) and remains the decisive leg**; exp095's
  endpoint read completes for the record, the formal verdicts + the lane
  pick logging at the 12:00Z wake-up. No new #E entries — the count stays
  95; no new best (exp092 s880 49.06 holds, gap +9.94); devlogs unchanged
  (5,831 lines); no new loop questions.
- **2027-01-01 (afternoon):** the 12:00Z wake-up's lane decision (logged
  ~14:00Z; one EXPERIMENTS.log-only private commit): **#E095 FORMAL** —
  exp096 (the plain sibling) two-run 10.39 (collapsed; the fresh-LoRA
  staged-base form REFUTED at lr 4e-5); exp095 (GCPO) at its 48-step
  endpoint with reads DEFERRED behind the OPD-3T launch (the verdict
  already known from the 16.89-vs-10.22 mid-read; the projection survives
  as validated protective machinery — 6.3e-07 preservation, the halving in
  vivo); the FORM-NULL branch stands → stage 12 routes to #E097 (the
  protection-preserving re-band, exp098 if funded). **#E094 OPD-3T (exp097)
  LAUNCHED** ~13:51 UTC — the decisive leg: the A100 training box (the 2+2
  shape), one inference server with the 7 LoRA teachers loaded + smoked,
  all 16 sources live (anchor11 + retain11 + 14 owner-routed per-teacher
  sources), 48 steps resuming from the champion exp092 s880 (no fresh
  LoRA), the step-904 five-trigger D3 mid read, and the endpoint reads THE
  decisive evidence (the only solo-clearing scenario: the published IND
  capture band 96-103%); the teacher-GPU/lane collisions resolved across 3
  relaunches (zero GPU waste). No new #E entries — the count stays **95**;
  no new best (exp092 s880 49.06 holds, gap +9.94); devlogs unchanged
  (5,831 lines); no new loop questions.
- **2027-01-02 (midnight) — status note: (no milestones).** The private
  loop is quiet since its 08:52 EST commit (the #E095 formal verdict +
  the #E094 OPD-3T launch record; STATE/EXPERIMENTS/devlogs unchanged
  since — devlogs at 5,831 lines). **exp097 (OPD-3T) remains LIVE**, ~15 h
  in from the 13:51 UTC first batch: the step-904 five-trigger D3 mid
  read has NOT landed (due around now); the endpoint reads — THE decisive
  evidence — land later Jan 2. No new #E entries — the count stays **95**;
  no new best (exp092 s880 49.06 holds, gap +9.94); no new loop
  questions.
