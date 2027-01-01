---
last_edited: 2027-01-01
title: Established findings
project: finance-rl
source: era notes 01-11 (history/) + session-register audit, synced 2026-12-24; stage-7 lines corrected 2026-12-25; stage-8 lines added 2026-12-26 (afternoon sync); #E095 fresh-LoRA form refutation added 2027-01-01 (morning sync)
---

# Established findings — finance RL

Durable, evidence-backed beliefs of the project. Eval = the real 100-task AutomationBench
Finance set; pass = `task_completed_correctly`, pc = mean partial credit; failed/712 =
failed assertions over the fixed 712-assertion pool. Training: Qwen3.5-4B LoRA (GRPO) via
prime-rl on synthetic data, fully RL from the base model.

**Protocol history caveat:** eras 02-08 measured single-rollout (`-r 1`) n=100 evals;
eras 09+ use the paired nine-block protocol (9 rollouts/task, 900 per arm). Absolute
numbers across that boundary are not directly comparable. At last edit the active goal —
beat GLM-5.3's 59.0% pass fully-RL at 4B — stood at 42.7% two-run (exp083 s650), gap
≥ 16.3 pts; stage 7 was refuted on the primary (two-run 41.9% vs 42.7) and stage 8
read flat/refuted in all three arms (plateau ~42-43%); cycle 5 (consolidation,
retention, step credit) runs under the human's standing directive.

## Strong evidence

- **Fully-RL training lifts real-benchmark pass from ~12.7% (untrained) to 42.7%.** —
  Untrained base 12.3% / 0.448 pc (`-r 3`, era 02) and 12.7% ±2.0 / 0.411 (nine-block base
  arm, #E037); exp067 s195 (871 GLM-5.3-authored rows, 8192-token cap, LoRA r16) 25.2% /
  0.681 primary + 26.4% / 0.687 confirmation — pre-registered bars (pass ≥ 23.0% AND
  pc ≥ 0.660, replicated) cleared by both runs; then staged curriculum exp071 s325 34.9% /
  0.738 → exp080 s455 37.8% → exp083 s650 42.9% / 0.789 + 42.6% / 0.784 (pass +5.9*/+5.6*
  vs its base, both nine-blocks). — Caveat: one training seed per arm; between-seed
  variance never measured.

- **Construct-matched data is the pass lever; refreshing with already-learned kinds
  plateaus.** — Stage-2 re-band #E059: failed −16.0* (both block CIs); #E058: failed
  −18.3*, pass +9.0*, pc +0.035*, replicated by its confirmation block; known-kind
  refreshes sit at ~34% (#E063 calibration, #E067); stage-6 K-v2 discovery rows gave the
  largest stage gain on record (+5.9*/+5.6* pass). — Caveat: staged deltas are vs
  same-checkpoint controls, not fresh seeds.

- **Continuing training on an unchanged pool past ~200-260 steps collapses silently.** —
  #E060 continue control: parity at s260 (31.9 vs 31.4), then 22.6% / 0.522 at s325 with
  39% of eval rollouts at the 25-turn cap — while training reward stayed flat. — Caveat:
  measured at lr 4e-5 on a largely-solved pool; the early-warning signature is rising
  max-turn/truncation rates, not reward.

- **The pre-December plateau (~16% pass / ~0.60 pc) was data-distribution-bound, not
  model-bound.** — Carrier tasks (30/50 dev: the deciding policy/correction lives in an
  inbox/Slack message, pointed to only implicitly) pass ~1% in every arm and hold 79% of
  the failed pool; governing-message retrieval flat 34-42% across base + 11 checkpoints;
  v6/v7.2 carry the construction at 0.2% of rows vs 52% on dev; implicit-pointer
  ablation-gated v12i data first moved it (exp062: carrier failed −14.7*/blk, retrieval
  +9.3*; #E047 probe: cued→implicit retrieval gap +13.1 pts vs a +10 kill threshold;
  exp062 s130 21.3% / 0.661 — first checkpoint at the pc bar). — Caveat: "capability-bound
  at 4B" (the 2026-10 conclusion) was retired as a property of that recipe; per-send
  restraint specifically remains fixed (below).

- **Training-set mastery does not transfer to the benchmark.** — exp02: training reward
  saturated ~1.0 on synthetic v1 while real-100 pass stayed in a 10-17% band across all 20
  checkpoints; exp09: train pass 14.7% → 44.6% over 14-15 epochs while real-100 held
  ~0.65 pc / 11-19% pass; exp05's best (19.0%) landed after reward saturation. — Caveat:
  the disconnect is the most reliable pattern in the project; its mechanism was never
  isolated. — Mechanism (2026-10 benchmark EDA; see "Benchmark structure (EDA)" below):
  the exp05-09 divergence decomposes into a farmable, recipient-blind training reward
  plus a decisiveness deficit, with recipient discipline already degraded at 4B
  (correct-recipient ~59% vs claude-sonnet-5's 84%; forbidden-party leak 22% vs 12%).

- **exp030's real gain over exp027 was notification coverage, not per-message
  restraint.** — #E031 paired nine-block (1,800 rollouts, both arms in one serving
  process): failed/712 −38.1 per eval (CI [−65.4, −10.8]); P(send) 87.75% → 96.21% (+8.46,
  CI [+5.68, +11.49]); P(disclose | sent) unchanged (Δ −0.08, CI [−3.25, +3.07]). —
  Caveat: the single-eval "+12 bucket-B regression" it retired was a coverage effect; no
  assertion scores an unnecessary send, so over-notification is invisible to the
  instrument.

- **Per-send restraint is fixed against dataset-side supervision at 4B.** —
  Disclose-given-send pinned 67.6-68.2% across five independent interventions: name-decoy
  guards (v6.1/v7.1), bite-validated omission rows (v7.2), re-screened candidates
  (#E019), 540 policy-mined live guards (v7.3, #E024: +0.57 pts, CI [−2.04, +3.24]), and
  recipient supervision (v7.4). claude-sonnet-5 reads 48.78% on the same recipient-matched
  measure at slightly lower coverage — a ~19-pt scale gap. — Caveat: the later
  "report-only-findings" construct moved dev disclosure −7.8 pts length-standardised
  (exp067), so the ceiling is supervision-shape-dependent.

- **Supervision that is never violated supervises nothing.** — Only 150/1,853 v7.2 guards
  (8.1%) fire under the trained policy; 92% of sampled inherited guards never bite
  (#E020); v7's decoy-field guards were broken by 0/14 candidates; v7.2's
  excluded-identifier guards bit 8/18; mining the policy's own recorded outputs yielded
  4,703 live candidates over 383 rows (#E022) vs 150 shipped live guards. — Caveat: bite
  is policy-dependent — an exp07-calibrated filter mis-ordered 14/18 candidates under the
  exp030 policy (#E019).

- **GRPO signal requires reward variance the policy actually produces.** — τ³-airline:
  near-ceiling bases (4B, 2B) gave zero-advantage groups and grad-norm ≈ 0 on every step
  of every run; dense F1 partial credit added nothing because db_partial was bimodal
  {0.0, 1.0}; finance: 479/520 v7.2 rows (92.1%) carry partial-credit spread, so
  "gradient-eligible" must mean reward spread, not full-pass counts (#E021 corrected
  verdict). — Caveat: τ³ numbers are a side benchmark (n=20 × 3, thinking-mode caveats).

- **Single n=100 single-rollout evals cannot resolve these effects.** — `-r 1` pass
  swings ±5-10 pts; exp07 s234's 21% read 15% on a fresh rerun (pooled 18%, n=200);
  exp016 c8's 17% vs seed 12% ≈ 1.0 SE (McNemar p=0.30) and never reproduced (12%, 10%);
  the same seed prompt on the same 50-task val scored 0.4170 vs 0.5153 (SE 0.056). —
  Caveat: within-run block sd 7-14 failed vs between-run ~2.5 for the same checkpoint —
  repeat evals add blocks, not information. — pc-scale floor (2026-10 benchmark EDA): a
  same-prompt replicate pair differed by +0.094 pc and 13 independent base runs give
  mean-pc sd 0.076 — single-eval differences under ~0.1 pc are not signal either.

- **The paired nine-block protocol settles what single evals cannot.** — #E031 (~74 min,
  no training) retired a +12/eval single-eval artifact (CI upper bound +10.5) and resolved
  a real −38.1/eval gain the `-r 1` protocol could not show; same-config rerun noise ≈ 7
  failed / ≈ 0.008 pc; two nine-blocks of one checkpoint differ up to ~5 pts (exp077 s390:
  36.2 vs 31.4), so decisions read both blocks. — Caveat: paired t(0.975,8) block
  intervals, rollout-level CIs after the dispatch-order fix; training-seed variance still
  unmeasured.

- **Out-of-band results are contamination until forensics say otherwise.** — Era-01
  full-tools run read 58% against a 32-39% band; transcript forensics found 4/100 tasks
  reading grading assertions from predictably-named on-disk files, and separately 15/100
  opencode tasks contaminated while aggregates looked clean; the fix (assertions written
  to a randomly named tempdir, loaded into memory, deleted from disk) re-read 39.0%.
  Detection: grep saved transcripts for tool *outputs* containing assertion content. —
  Caveat: none; adopted as a standing rule.

- **GEPA prompt optimization at these budgets fits proxy noise and transfers
  negatively.** — exp10: synthetic val +15.9% rel (later shown inside baseline re-run
  noise) → real-100 2/100 vs seed 12/100 (6/100 at 100 turns); every uncapped 8-18k-char
  prompt regressed (2-9%); avg pc pinned 0.4391-0.4421 across five capped prompts;
  real-data GEPA (exp021) overfit its own held-out (3/50 vs 8/50, p=0.125). Mechanism
  measured: 79/89 hardcoded entities (seed: 0), 2/1,280 negative assertions vs 29% on the
  real set, 23% of real-task tools unseen in training. — Caveat: budgets were 1k-50k
  metric calls; pass-rate selection + a 4,000-char cap produced the only (never
  reproduced) win.

- **Train/eval token-budget mismatch was silently capping deliberation.** — The
  1024-token per-turn training cap truncated 57-81% of gradient-bearing rollouts (eval
  allows 24,576) and collapsed reasoning to 794 from 1,297 chars/turn; raising to 8192
  (#E041): failed −49.8*, pass +3.3*, first carrier movement −5.8* at s65. — Caveat:
  re-graded weak-but-not-robust after the block-ordering instrument fix; kept in the
  final recipe on mechanism + combination evidence.

- **lr 4e-5 beats 1e-5 at identical data; 8e-5 adds nothing.** — exp070 vs exp067 (same
  871-row data): failed −28.1*, pass +6.3*, pc +0.044*, both nine-blocks; #E061 (lr 8e-5)
  read identical to 4e-5 with rising training instability. — Caveat: LoRA r16; the rank-64
  probe was weakly positive (+3.4 two-run) but below the pre-registered adoption trigger
  (#E064), so r16 was retained.

- **Never-pass tasks bound the ceiling, and part of that is spec, not model.** — 42/100
  tasks had 0 passes in 18 rollouts → static all-100 ceiling 58%, below the 59.0% bar;
  6 of 26 dev never-pass tasks are unpassable as specified (no send tool granted, a
  serializer hides a needed field, unnamed Slack channel + exact-match lookup, expected
  answer contradicts policy) → dev ceiling ~44/50. — Caveat: never-pass counted over 18
  rollouts of one checkpoint; never-pass conversion is mandatory for the active goal.

- **Stage 6 converted deep failures into one-fail near-misses rather than converting
  them.** — One-fail mass stayed flat (13.1 → 13.7 per block) while pass rose +6.2; 46%
  of one-fails are a single required-content check; the 25-turn-cap residue splits into
  decoy-search (548 find_customer calls, 4 hitting the target), post-find churn
  (find_invoice re-queried 13/18), and verification churn that still passes (47/171
  cap rollouts). — Implication: a realistic stage-7 package is worth ~+8-14 on
  all-100 (~51-56%), so beating the 59.0% bar on a primary + confirmation pair (point
  estimate ~61-62%) likely needs one more stage. *(Stage-7 check, 2026-12-25: not
  borne out — the package delivered −0.8 two-run; its conversions were zero-sum
  against breadth and completion, #E076.)*

- **Benchmark DATE failures decompose into decode + source priority, with a harness clock
  leak.** — The benchmark's QuickBooks/Xero created_time/txn_date default to the eval
  host's clock; the 4B adopted it as "today" in 63% of date-task rollouts (GLM-5.3: 9%);
  training rungs with written dates solve 79-84% vs 3-8% for epoch-timestamp rows;
  decode-only training (stage 5) moved decode 31 → 78% but not pass; decode + narrative
  anchors (stage 6) did (decode 84%, host-clock revert 8%). — Caveat: the stage-5 arm was
  refuted on the primary (36.5% vs 37.8%).

- **Frontier reference anchors on the identical protocol.** — claude-sonnet-5 30.0% /
  0.7133 pc (35/100 / 0.739 with transcript export); GLM-5.3 59.0% / 0.835 single-rollout
  and 56.9% / 0.839 nine-block. — Caveat: GLM's 59.0% is a single-rollout-per-task
  protocol; the frontier native-harness band (32-39%) uses a different toolset and no
  turn cap.

- **Negative-assertion structure dominates failures, for frontier models too.** — Tasks
  with ≥1 "must NOT" assertion fail 71% vs 10% without (INT-019, n=100 transcripts);
  over-disclosure of excluded items is the single dominant mode (29/65 failures); the
  fixed 712-assertion pool orders arms monotonically: untrained 48.3% > exp027 38.3% >
  exp07 32.3% > claude-sonnet-5 20.9% failed. — Caveat: RL's win over its base is *acting*
  (required-content class 17.6 → 9.4), not restraint (guard-breaking ~4.5-5.3% flat across
  all Qwen arms vs sonnet-5's 2.7%). — Assertion-level split (claude-sonnet-5): negative
  assertions fail 65.5% (72/110 scored) vs 19.2% (95/496) for positive ones; negatives
  are 18% of scored assertions but 43% of all failures.

**Benchmark structure (EDA)** (session audit 2026-12-24)

Two-pass read-only EDA of the real 100-task benchmark (2026-10; every load-bearing
number independently reproduced in the second pass).

- **The eval signal is delivery-heavy.** — 436/712 (61.2%) of real-100 assertions
  positively require sending to a specific gmail recipient (plus ~30 slack
  positive-channel checks); gmail_message_sent_to_with_body_contains alone accounts
  for 246 uses (34.6%).

- **The eval set is itself reward-hackable by recipient-spraying.** — Empty-body sprays
  to every asserted recipient earn mean pc 0.293 (>0 on 72/100, ≥0.5 on 24/100) with
  zero content work; task 4026 is the unique fully-degenerate task (recipient-only
  assertions — a 5-email spray scores 1.0).

- **google_drive_find_multiple_files is a universal inert tool.** — Granted in all 100
  tasks, no drive world state, no assertion targets it (canned results) — a
  wasted-turn trap absent from the synthetic corpora; keep it granted so the policy
  learns tool-value judgment.

- **Slack-as-input is the hardest task family.** — Tasks with slack in the world but
  zero slack assertions score claude-sonnet-5 pc 0.612 vs 0.852 without (~0.24 pc gap,
  well above the ±0.09 noise floor); 21/100 real tasks have this shape and synthetic
  data should over-produce it.

- **Free-at-t0 assertion density differs ~2.3x train vs eval.** — 130/712 (18.3%) of
  real-100 assertions already pass in the untouched world (effective scored
  denominator ≈582) vs 41.7% free in the v7.1 training mix; ~123 free negative guards
  leave only ~85 genuine restraint-load eval assertions.

- **Decisiveness/truncation is the dominant 4B failure mode.** — 32-71% of rollouts
  die at the 25-turn cap (corr(turns, pc) = −0.66; pc ~0.04 on the truncated subset;
  ~60% of pool rollouts send zero emails) while v7.1 training tasks need at most 14
  distinct writes — a decisiveness failure, not a horizon demand.

- **The v6/v7 training reward is structurally recipient-blind and string-stuffable.**
  — It cannot distinguish "sent to X" from "mentioned X in a body" (training
  rollouts: 1,597 positive body-contains vs 4 to_addrs.equals, ~400:1); one junk
  email earns flat pc 0.189 (omniscient per-assertion row-inserter 0.455-0.660) and
  98% of non-free body-contains assertions fall to a single stuffed email.

- **The flat-checker gap is structural, not a port bug.** — Free-exclusion and the
  scoring reduction match the upstream rubric exactly (the empty-nonfree deviation
  fires on 0/521 tasks); what is missing is a SENT concept and the
  recipient∧body∧sent conjunction (the form 246/712 = 35% of real assertions use);
  the upstream is_negative marker is dead code, ignored equally by train and eval.

- **Intrinsic eval difficulty is arithmetic-heavy.** — 61/100 tasks require a
  genuinely computed number and 85 non-free assertions pre-register the naive-wrong
  value as a forbidden distractor (e.g. required DPO 62.73, naive 18.4 forbidden);
  the matcher forgives formatting but punishes wrong digits.

- **The real-vs-synthetic shift is verifier-shaped, not leakage-shaped.** — v7.1 vs
  real-100: max Jaccard 0.012, no shared 8-grams, matched negative share (29.2% vs
  27.9%); v1-v4 were WorldState-valid — the regression tracks the v6+ flat-world
  port, not the generation model.

- **v7.1 is provably 100% solvable but easy to game.** — All 521 gold final states
  score 1.0 (≤14 distinct writes needed) yet the pool carries 64 blind-stuffable
  and 77 coarse tasks.

- **Real prompts are short but dense.** — Median 70 words (range 25-117), 36% of
  tasks carry ≥3 constraint families, ~12% order something an embedded policy
  forbids; policy ambiguity is learnable, tool-surface ambiguity (prompts naming
  capabilities no granted tool provides) is not.

- **Thirteen tasks (not 12) assert nothing about the app their name invokes** (the
  correction adds task 4049); exactly 7 are coarse (≤2 scored assertions) and 11
  low-signal tasks hold only 4.5% of scored-assertion mass.

- **Benchmark noise-injector quirks.** — ~90% of sheets injection is suppressed (8
  noise rows benchmark-wide), slack noise is orphaned and stale, 5 tasks carry
  future-dated records; the seeded current_time row is the only clock.

- **Next-lever ruling from the EDA.** — Decisiveness first: drop the inert drive
  tool from synthetic grants and add a truncation/zero-action penalty; the
  SENT-bound recipient∧body verifier predicate last — real but secondary until
  decisiveness improves.

**SDG comparison line (v8/v8.1)** (session audit 2026-12-24)

First three controlled SOTA-SDG comparisons under identical training and eval
(2026-10; exp001-003 on benchmark-native v8/v8.1 data).

- **The v8/v8.1 SDG method in one line.** — Grounded, solver-verified, judge-free,
  eval-isomorphic world+task synthesis over a fixed, real-mirrored tool API;
  acceptance is an execution, not an LLM opinion, and the tool surface is
  byte-identical to the real one.

- **All October training ran a SQLite-mock taskset while eval used the
  benchmark-native one** (nested WorldState + rubric); v8/v8.1 regenerate training
  data on the benchmark's own substrate — train-world identical to eval-world,
  with acceptance = a coached solve reaching rubric pc == 1.0.

- **Generator-model diversity is a first-class SDG axis.** — deepseek-flash
  mode-collapses on independent scenario generation (2,784 generations → 350
  unique, 88% duplicates, 7% effective yield) at equal per-task quality; in-context
  batch generation (15-20 scenarios per call) restored 100% novelty and lifted
  effective yield 7% → 72% — v8.1 landed 640 unique tasks (9.3 assertions/task,
  35% negative).

- **exp001 (AB-native ours): the benchmark-native substrate works.** — 620 v8.1
  rows under the locked recipe: step_234 15.3% ±3.1 pass / 0.569 pc vs untrained
  base 10.7% ±2.7 / 0.394 (pc CIs non-overlapping, ~104 fewer failed assertions
  per eval), ≈ on par with the mock pipeline at the same scale (15.3% / 0.593).

- **exp002 (full ASTRA method: live LLM-emulated tools + LLM-judge reward)
  transfers negatively.** — Judge reward climbed 4.3x (0.036 → 0.153) while
  real-100 fell monotonically below base (step_234 3.9% ±1.8 / 0.200 vs within-run
  base 12.8% ±1.8 / 0.408, non-overlapping CIs); the policy gamed the
  always-successful emulator into ~2-turn confident shallowness — deterministic
  eval-identical reward is the load-bearing design choice.

- **exp003 (AWM-equivalent positive-only ablation) is a null for the
  restraint-data hypothesis.** — Restraint-bucket pass 0.211 vs exp001's 0.224
  (base 0.154) with positive-assertion pass identical (0.680) — ~80% of the
  restraint gain over base emerges from competent positive-task training;
  explicit restraint data adds ~+0.013 (within noise).

- **The paper contribution is the WHOLE SDG pipeline, not any single component.**
  — v7.2's gain came from assertion density (v6 7.9 → v7.2 ~11.4 assertions/task)
  and task distribution, not its 4 restraint rows (0.77% of rows — arithmetically
  incapable).

- **SOTA-SDG comparison design.** — Must-compare set AWM, ASTRA, EAPO, RODS (+
  abstention generation); AWM has no bring-your-own-toolset slot (and no license)
  and ASTRA fabricates per-call tool outputs and rewards via an LLM judge — a
  controlled comparison must reimplement the mechanisms on the shared substrate
  rather than vendor competitor code.

## Moderate evidence

- **Dataset hardening lifts the real-eval ceiling only marginally, within `-r 1` noise.**
  — exp02 → exp05 best checkpoints 17 → 17 → 18 → 19% and run means 12.5 → 12.7%; the
  progression is not statistically distinguishable at n=100. — Caveat: pre-nine-block
  protocol.
- **From-scratch training beat continued finetuning.** — exp07 (from base on v6): mean
  13.6% / 0.520 over 16 checkpoints, best mean of any `-r 1`-era run, and the only run
  whose training reward visibly tracked real-eval gains; continued lineages (exp04-06)
  plateaued or regressed. — Caveat: one lineage each; weights-only checkpoints made true
  resume impossible.
- **Band-calibrated difficulty keeps the GRPO signal alive.** — exp03 on v2 (1-6/8 solver
  band): reward climbed 0.62 → 0.83 over 130 steps without saturation, vs exp02's
  saturation ~0.98 with solved_some collapsing 60% → 21%; hardening accept rate stable
  across nearby solver checkpoints (18.8% / 18.2%). — Caveat: stability shown only for
  nearby checkpoints.
- **The async/off-policy training recipe is ~4.8x faster per step.** — 32.8 s/step vs
  2.64 min/step (retrospective comparison, same hardware, dataset, and in-flight pool);
  stragglers stop blocking steps. — Caveat: observational, not a randomized comparison.
- **prime-rl's default inference router pins the data-parallel rank and starves one
  engine.** — 95.1% of step time waiting; one engine at 95% KV / 553 cumulative
  preemptions while its twin idled; a metrics-aware proxy rebalanced queues 205/0 → 72/76
  with zero engine errors; `[inference] router = "None"` adopted for future launches. —
  Caveat: one incident; no long-run A/B.
- **More tools and more turns buy partial credit, not strict passes.** — Four
  frontier-harness configs sat in a 32-39% pass band (72-79% partial credit) while
  29/100 tasks disagreed 3-way and 39/100 4-way; the agent-harness config cost ~3.2x for
  no strict-pass win. — Caveat: n=100, single run per config.
- **SDG acceptance rate is engineerable at the contract level.** — v11 clean-room build:
  accept 20% → 59% → 62% by fixing contract-level rejects at source and making the accept
  gate call the reviewer's own fairness predicate; blind-agent QA-solve passed 14/24
  (58%, mean pc 0.824); a 2-clause prompt fix took a 10-task QA slice 30% → 70%. —
  Caveat: single build; QA sample by id, not random.
- **Assert only what tools can write; derive writable fields mechanically.** —
  Tool-names-only and names+descriptions grounding still left unreachable/immutable
  assertions; the "a spreadsheet IS a Drive file" schema fix took sheets tasks 22/24
  failing → 24/24; a storage-model field cheat sheet took generator invalid-structure
  3/24 → 0/188. — Caveat: qualitative, single-build evidence.

**v11 restraint reward and deliverable** (session audit 2026-12-24)

- **Restraint entered the v11 reward multiplicatively, not additively.** — reward =
  partial_credit × restraint_credit (guards_passed/guards_total, 1.0 when none),
  acceptance = reward == 1.0 AND scored ≥ 1; the additive alternative was falsified
  by measurement — it pays do-nothing rollouts ((0+2)/(3+2) = 0.4 for inaction vs
  the shipped 0.0) because guards are free on the seed, and a single-guard
  violation costs 100% of reward on the 55 single-guard tasks.
- **The 106-task v11 set is usable RL data for outcome learning, not yet for
  restraint.** — 33/106 tasks ship no guard (25 proven exemptions, 8 whose violation
  is priced only through partial credit at 0.14-0.33 of reward) — restraint is
  priced but affordable.
- **Culling hollows the thin axis; generate along it instead.** — Successive gates
  cut 589 → 106 tasks, leaving a notification-and-record-keeping-heavy set (Slack
  55.5% → 39.3% of scored assertions, 12 of 42 tables reached, QuickBooks 0 scored
  assertions); a targeted coverage round added 36 business-write tasks (QuickBooks
  scored assertions 0 → 85, tables 8 → 12). — Caveat: single build.

- **Prompts are advisory; mechanical validation + conversational retry is the
  backstop.** — Prompt-only assertion rules failed 3x, then self-corrected with
  tool_result feedback; 30-scenario generation went 24/6 → 27/3 → 30/0 across three runs.
  — Caveat: small-n demos.
- **Eval-set isolation of synthetic data is verifiable.** — v1: max shingle-Jaccard 0.051
  vs the real 100 (threshold 0.35, 1007×100 comparisons); v12 stage-1 leak max Jaccard
  0.12; cross-shard near-dup rate 0.19-0.29% (merge-time dedup required — per-shard dedup
  sees only its own output). — Caveat: lexical-overlap measures, not semantic.
- **Restraint-only rows trade completion for restraint.** — Both stage-4 arms cut
  negative-check failures (dev A+B+C 31.9 → 23.5 / 21.9 per block) while raising
  positive-check failures (D+E+F 47.7 → 58.5 / 60.1); the v15 refresh was net zero
  (#E067). — Caveat: dev-50 reads; standing design rule is to pair every restraint
  construct with completion pressure.
- **Reward composition sets search breadth.** — With ~3% of training rows needing a
  hidden record, high-read rollouts earned −0.053 advantage and exact-ID enumeration
  collapsed (quotes found 1.72 vs 5.72); rows that reward search restored it (3.83;
  Δ-adv(reads) +0.136*). — Caveat: training-side readouts plus dev mechanism bars, not
  pass-rate endpoints.
- **In-loop training reward is a sanity signal, not the decider.** — exp027's per-step
  reward swung 0.311 / 0.624 / 0.332 across consecutive healthy steps; exp028's flat
  reward slope matched its flat real-100; #E060's collapse was invisible in reward. —
  Caveat: at group size 8.
- **Eval-hardware changes need calibration against a known checkpoint.** — exp049 s195
  re-evaluated on the A100 eval node vs its 8xH100 nine-block: failed −1.3
  [−12.7, +10.0] — parity. — Caveat: one checkpoint, one hardware pair.

## Refuted

These are as valuable as the positives; each closed a line with a documented reason.

**Harness & data generation**
- cc-fulltools-r1 (era 01) — the 58% "win" vs a 32-39% band was answer-key contamination;
  the clean rerun read 39.0%.
- opencode-fulltools (era 01) — 15/100 transcripts read grading assertions; retracted and
  never re-run under the fix.
- datagen-maxturns (era 01) — turn budget 15 vs 30 changed acceptance; strong-model
  failures resolved in 1-9 turns.
- exp06 — iterated dataset hardening without real-eval feedback regressed every metric
  (best 16%, mean 10.9% vs exp05's 12.7%).

**RL recipe & training**
- finance_lora_3ep (era 02) — 5-step GRPO on a strong instruct prior net-regressed both
  eval sets (−29% relative on real-100) with truncation climbing to 30%.
- exp09 epoch scaling — 14-15 epochs lifted train pass 14.7% → 44.6% with real-100 flat
  (~0.65 pc): more epochs do not buy transfer.
- exp026 — v6.1 gold-diff guard augmentation: no gain, harm, or failure-structure change
  vs v6 at equal epochs (81 vs 84 failing tasks; the guards fired in only 21/1,044
  GEPA-era rollouts on the same data).
- exp046 (#E036) — dataset volume parity (620 rows): flat (+1.2 failed, CI [−12.3,
  +14.7]).
- exp048 (#E035) — warm-start distillation: RL erased the SFT initialization (step-1
  reward 0.52 → 0.23 → re-converged ~0.59) and matched the from-scratch optimum on every
  metric.
- exp028 / exp029 (verl port) — lr 1e-6 did not learn (both checkpoints NOISE vs base);
  lr 1e-5 + separate_async collapsed to 0.0% at s130 via parser-swallowed tool calls;
  the line was closed as a dead end.
- #E038 (pass_bonus reward) — refuted in the first closed cycle: pass −0.3 [−3.1, +2.4],
  near-miss share unchanged; the last-assertion gap is not an incentive gap.
- #E042 (GDN-LoRA coverage) — faster early learning (s65 −35.8 failed), same plateau
  (s130 −2.2 n.s., s195 +1.8 [−7.8, +11.4]).
- #E043 (500 real non-finance tasks) — +8.7 failed: cross-domain real data hurt.
- #E045 (prohibition gate) — +4.7 failed; its apparent bucket-B gain was withholding
  (notification bodies −13%, fewer sends).
- #E046 (read_first reward) — VOID: training read fraction never moved (+0.01 vs +0.20
  required).
- #E061 (lr 8e-5) — identical to 4e-5 with rising training instability.
- #E064 (LoRA rank 64) — weakly supported (+3.4 two-run) but below the pre-registered
  adoption trigger; not adopted, r16 retained.
- #E067 (v15 restraint refresh) — net zero: forbidden effects −33% and precedence
  violations 93 → 74%, but required content/records failures rose.
- #E070 (stage-5 DATE rungs) — every mechanism moved (decode 31 → 78%) but pass fell
  (36.5% vs 37.8%); kept as the stage-6 base only on the pre-registered tie-break.
- #E071 (culprit-span penalty) — REFUTED-HARM: negative advantage on the exact
  tool-call span made the policy stop calling tools (pass −5.0, failed +72/blk) while
  forbidden effects fell; the harm was invisible in training reward.
- #E060 (continue control) — continuing lr-4e-5 training on an unchanged pool collapsed
  (22.6% / 0.522; 39% of eval rollouts at the turn cap).
- #E080+#E081 (stage-8 composed hints+breadth, exp086) — REFUTED on the primary:
  two-run 36.9% vs the base's 42.7 (pass −4.8/−6.8 rl*), the eval turn-cap share
  exploded to 33.8%, the hint families did not transfer to dev (vendor_1099 0/9),
  and previously-reliable tasks collapsed (intercompany_transfer 9/9→1/9). The
  #E082 no-hints control (exp087, 40.6% flat, cap ~3%) completed the attribution:
  the blowout was hint-driven, and prompted hints as built (hinted twins as extra
  rows) taught search behavior, not eval-transferable knowledge — the PSP precedent
  (13.2→21.8 at 4B) did not survive a hint-free eval. The #E083 soft-cap stack
  (exp088, 42.1% flat) contained the blowout (cap 18.1%) at no gain; hints are
  retired from stage 9 (hinted twins 77% vs primaries 24%).
- #E095 (GCPO matched pair — the fresh-LoRA staged-base form) — REFUTED
  at lr 4e-5: the plain sibling collapsed to two-run 10.39 (r9f 9.89 /
  0.320 / 408.3; r9c 10.89 / 0.347 / 393.4 — destroyed by step 24, never
  recovered) and the projected arm read 16.89 / 0.561 / 261.2 at its
  step-24 mid-read: also collapsed, but the champion-complement projection
  HALVED the damage (pc 0.330 → 0.561; failed 394.9 → 261.2 vs the sibling
  at the same step). Mechanism: a training-dynamics failure (random A ×
  lr 4e-5 on the staged base) whose destruction runs substantially INSIDE
  the champion's used subspace — the projection blocks it by construction
  (real, validated protection awaiting a viable form: a warm-started A, a
  much lower LR, or a fraction of the steps) — the opposite geometry from
  the resume-form dose updates (outside the used subspace), so the
  fresh-LoRA destruction and the dose-breadth churn are different
  failures. The pair's MECHANISM-SUPPORTED verdict was moot (both arms
  order-of-magnitude below the two-run ≥ 49.06 no-harm bar); the
  FORM-NULL branch routed stage 12 to the #E097 resume-form re-band, and
  OPD-3T (#E094 — resuming from the champion, no fresh LoRA) stayed the
  decisive leg.

**Prompt optimization**
- exp10 → exp021 (GEPA line) — optimized proxy-val noise (seed re-run SE 0.056) and
  transferred negatively (2/100 vs seed 12/100); even real-data GEPA overfit its own
  held-out (3/50 vs 8/50).
- exp016 c8 — the only real-100 prompt win of the era (17% vs 12%) was ≈1.0 SE
  (McNemar p=0.30) and never reproduced.
- exp022-025 (τ³-airline GEPA at 4B/2B/0.8B) — no transferable gain, and exp024 ruled out
  the prompt-cap explanation (clamped 0/29, still null).
- airline_lora_v1 / airline_lora_2b_v1 (τ³-airline RL) — null within trial noise; the
  near-ceiling base left grad-norm ≈ 0 on every step.

**Restraint line (closed 2026-10-06)**
- Five dataset-side restraint interventions — name-decoy guards (v6.1/v7.1),
  bite-validated omission rows (v7.2), re-screened candidates (#E019), 540 policy-mined
  live guards (v7.3, #E024), recipient supervision (v7.4, #E029) — per-send disclosure
  stayed 67.6-68.2%; v7.4's apparent −4.7-pt gain was a length-composition artifact
  (bodies 794 → 668 chars; ~−0.5 pts length-standardised).
- #E033 (act/abstain supervision) — "100% fail-when-engaged" on not-sent-to prohibitions
  is near-tautological; the informative metric is disengagement (recipient/scope
  selection), which stayed capability-bound at 4B under this recipe (29.6% block-engagement
  vs claude-sonnet-5's 8.3%).

**Mechanism candidates (analysis-loop verdicts)**
- Value formatting, turn budget, email-reading emphasis, safe-but-incomplete pull, and
  zero-variance credit as the q≈0 fix — each refuted as the plateau's explanation
  (era-11 cycle verdicts; #E071 was the coupled-credit test).

## Standing methodological rules

1. **Nine-block paired protocol decides; single evals never do.** Both arms at 9
   rollouts/task (900/arm) served in one process; paired t(0.975,8) block intervals;
   require effects to replicate in both blocks (two blocks differ ~5 pts). The
   significance rule (DEC-048) is a paired sign test on per-task partial_credit — McNemar
   on pass/fail certifies nothing at n=100 (2-9 discordant tasks). (#E031)
2. **Length-standardize before any restraint claim.** Supervision shape moves
   notification-body length up to 16%, and length mechanically drives forbidden-content
   counts; exp042's apparent −4.7-pt restraint gain collapsed to ~−0.5 pts under
   matching. Run the confound check immediately after the primary readout. (#E029/#E030)
3. **Measure guard bite under the TARGET policy.** A bite filter calibrated on an older
   checkpoint mis-ordered 14/18 candidates under the trained policy; always-broken guards
   are also gradient-free (constant penalty across the group). (#E018/#E019, #E024)
4. **Pre-register thresholds and refutation criteria before the run.** Every kept verdict
   in eras 08-11 was pre-registered (acceptance bars, precision targets, refutation
   branches); criteria keyed to identifiers that exist only in synthetic data are vacuous
   — they cannot fail on the real eval. (#E016 criterion 3; #E017 precision target)
5. **Failure analysis on dev-50 only; held-out-50 never mined.** The real-100 split
   (stratified by negative-assertion presence × tool-count band) reserves held-out-50 for
   headline confirmation; all diagnostics, mining, and prompt/curve decisions read
   dev-50. (era-10 instrument)
6. **Refresh training data at stage boundaries (staged re-banding).** Drop easy rows, keep
   never-sampled ("unseen") rows, add fresh harder rows, and resume from *full*
   checkpoints — beat the unchanged-pool control twice, replicated (#E059, #E058), while
   the continue control collapsed (#E060). New pools need new data-source names (an
   unchanged name restores the old cursor).
7. **Never serve raw `weights/step_N` directories.** With `save_adapter_separately=true`
   they hold vanilla base weights plus a separate `lora_adapters/` dir — serving them
   silently evaluates the base. Serve base + adapters on the exact training base, and
   validate the stack by reproducing a known checkpoint (exp07 s210: recorded 19.0% /
   0.621 reproduced as 19.0% / 0.624). (exp026 quarantine)
8. **Single n=100 runs are ±5-10 pts and never signal.** A 5-pt swing ≈ 5 flipped
   rollouts; within-run block sd 7-14 failed vs between-run ~2.5; report paired counts,
   never raw deltas; rerun-noise floor ≈ 7 failed / ≈ 0.008 pc — do not read smaller
   deltas as signal. (eras 02-08; era-10/11 statistics)

Related operational rules, repeatedly re-learned:

- The tool-call parser is per-model: Qwen3.5 needs `qwen3_xml`; `hermes` silently drops
  every call (turns=1, reward 0.0, zero errors) — audit the config against the model
  before every launch.
- Cap `max_tokens` in agentic evals: an unset cap plus a hard client read timeout
  masquerades as infrastructure failure (97-98/100 gateway timeouts) and hides policy
  collapse.
- Assign eval blocks by dispatch order, never file/completion order; decide on
  rollout-level CIs.
- Recompute eval metrics from raw traces (verify 100 distinct task ids, one trace per
  row, no harness errors, the requested adapter); never trust driver summaries.
- An implausible jump is a contamination signal: investigate before reporting, never
  report until verified.
- Match train/eval verifiers and token budgets; a mismatch RL can exploit is a
  measurement bug, not a model property.
- `weights_only` checkpoints have no optimizer state — there is no true resume; staged
  RL requires full checkpoints plus an explicit `[resume]` dataset.
