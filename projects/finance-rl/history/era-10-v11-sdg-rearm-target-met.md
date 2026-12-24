---
last_edited: 2026-12-24
era: 10 — v11 SDG; the December re-arm (reward shape + LoRA capacity, 4B hard); carrier-task analysis; target met (exp067); controlled shutdown
source: devlogs.md lines 4926-5329 (private repo), synced 2026-12-24
---

# Era 10: v11 SDG, the December re-arm, and target met

Span: 2026-10-10 → 2026-12-20, in two bursts — the October v11 clean-room SDG build, then the December re-arm on a dedicated 8xH100 cloud workspace that reached the pre-registered goal and shut down cleanly.

## Era summary

- **October — v11 clean-room SDG** (`finance_sdg/`): the finance environment rebuilt from scratch — mock tool layer, then a Postgres world model, then tasks — with every gate round decided by a fresh independent reviewer running its own commands. The 19-task pilot passed all three stages (tools 5 rounds, world 8, data 8) at a ~17% accept rate.
- **Scale-up to n=620 was unblocked by measurement**: the pilot generator's hand-authored 20-slot plan crashed at `--n > 20`; a procedural slot plan (derived service mixes, histogram-derived minimum menu, Hamilton apportionment) replaced it while keeping the pilot plan byte-identical. Accept rate was then engineered **20% → 59% → 62%** by fixing contract-level rejects at source and making the generator's accept gate call the reviewer's own fairness predicate.
- **A batch QA-solve driver closed criterion (b)** (blind-agent solves, not gold-trajectory revalidation): 58% pass on the first 24 never-solved candidates. Its audit hook caught the world's reference date leaking into the solver's prompt, and a scratch-schema collision that had silently double-verified one task at 0.5 vs 1.0.
- **2026-12-18 re-arm**: Qwen3.5-4B is a hard constraint; unlocked levers = training reward shape, LoRA capacity, and data from anywhere — under a **fully-RL constraint** (no SFT / distillation / preference warm starts; other models may only author, validate, and filter tasks). Pre-registered target: nine-block pass ≥ 23.0% AND pc ≥ 0.660, replicated.
- New dedicated 8xH100 cloud workspace (prior training hosts unreachable; the v6.5 10K-run outputs lost). Instrument rebuilt: one TP=1 vLLM server per arm (up to 8 concurrent), 24,576-token eval allowance, paired t intervals, a dev-50 / held-out-50 split, four reward modes, and retrieval metrics.
- **Two recipe findings from instrumentation, not guessing**: the 1024-token training cap truncated 57-81% of gradient-bearing rollouts (eval allows 24,576) and taught shorter reasoning; and the LoRA config had silently frozen the 24 GatedDeltaNet layers (~1.0B params) in every run to date.
- **Carrier-task analysis localized the plateau**: 30/50 dev tasks keep the deciding policy/correction inside an inbox/Slack message; they pass ~1% in every arm and hold 79% of the failed pool; governing-message retrieval was flat 34-42% across 11 checkpoints; v6/v7.2 almost lack the construction (pointer + policy message 0.2% vs 52% on dev; v7.2 restraint guards all pass on inaction).
- **Lever verdicts**: pass-bonus reward, GDN-LoRA coverage, 500 real non-finance tasks, and a prohibition gate all REFUTED; read_first reward VOID. What moved the target: the 8192-token cap (+pass), v12i implicit-pointer carrier-dense ablation-gated data (+pc), and benchmark-strict omission verifiers + the "report only findings" (ROF) construct.
- **Mid-era instrument fix**: nine-block blocks had been assigned in file (= completion) order, so 25-turn-cap failures piled into late blocks; switched to dispatch order + rollout-level CI. Refutations survived the re-read; #E039/#E041 were re-graded.
- **TARGET MET 2026-12-20**: exp067 s195 (fully-RL Qwen3.5-4B, LoRA r16) = 25.2% / 0.681 primary + 26.4% / 0.687 confirmation; exp068 s130 met the full criterion and exp069 s195 (single nine-block) cleared both bars. The era ended in a controlled shutdown ahead of a platform storage-credential rotation, with every checkpoint saved to the shared bucket and resumable.

## Experiments

Protocol: a **nine-block** = 9 rollouts of the 100 real finance tasks (900 per arm); arms report pass % / pc / failed-of-712 (failed assertions of the 712-assertion pool) with paired t intervals; **primary + confirmation** = two independent nine-blocks; failure analysis reads dev-50 only (headline on all 100 + held-out-50; split stratified by negative-assertion presence × tool-count band, 368 / 344 assertions, 45/45 tasks with a negative assertion). Same-config rerun noise ≈ 7 failed / ≈ 0.008 pc. `*` = CI excludes 0.

| id | change / dataset | result (with caveats) | verdict |
|---|---|---|---|
| v11 tools stage | clean-room mock tool layer: 48 tools / 333 params AST-derived from the benchmark's own tool implementations (9 `svc_*` modules) | 6,418-call differential vs the benchmark's own functions over all 100 real states: 0 row-set differences, 0 raises; review caught one invented vendor attribution (`quickbooks_create_bill_payment`) and three `xero_find_*` filters returning strict subsets; 5 rounds | PASS |
| v11 world stage | Postgres world model: 42 tables / 695 cols / 41 PK / 25 FK | deterministic at 6 repeats; 16/16 operability checks each falsified by mutation; 42/42 tables tool-reachable; all 100 real states seed with 0 refusals; 8 rounds — 6 failed on spec prose, never the artifact | PASS |
| v11 data pilot | 19 tasks: prompt + assertions + restraint guards; gate = `partial_credit == 1.0 and scored >= 1`, free-on-seed assertions excluded | data gate 10/20 → 8/19 → 9/19 → 4/19 → 14/19 → 18/19 → 19/19 (80 total rounds incl. repairs); failures were supervision, not solvability (26/36 guard needles unreachable; 11 tasks had every guard dead); ~17% accept rate | PASS (8 rounds) |
| v11 n=620 run 1 | first full-scale generation after unblocking the pilot-sized slot plan (procedural mixes, menu ≥ histogram max, Hamilton apportionment; `slot_plan(20)` byte-identical; latent backup-id collision fixed) | stopped at ~2.7 h by measurement, not by failure: accept 20% (12/h; 48 h ETA); 122 rejects were mostly generator-contract failures, not task quality; 23/26 accepted candidates carried reviewer-rule findings the accept gate never ran | stopped → redesigned |
| v11 n=620 run 3 | contract fixes at source (tool top-up, FK/seed validation, 4-family guard search, airtable kwargs spec, request content repair) + residual value-supervision gaps hard-rejected | accept 59% (76/h; 7.6 h ETA); 0/8 new candidates dirty on the new rules | improved |
| v11 n=620 run 5 | accept gate now calls the reviewer's own `fairness.check` + `fairness.reasons` (no re-derivation) | accept 62% (150/h; 3.7 h ETA); 0 fairness failures over the growing set (only two expected structural mid-run failure classes remain) | fixed |
| v11 QA-solve | blind-agent solve of the first 24 never-solved candidates (convenience sample by id, not random) | 14/24 = 58% pass, mean pc 0.824, 0 harness errors; 2 failures were the 40-turn cap; driving already-solved worlds through the scoring path reproduces the recorded scores exactly, separating agent error from harness error | criterion (b) closed |
| QA prompt fix | 2 system-prompt clauses: duplicate-content parameter pairs; stated values verbatim | same 10 tasks 30% → 70% (mean 0.647 → 0.875) | 2.3x, found by measurement |
| #E037 / exp049 | re-establish the reference + seed variance on the new workspace | base arm 12.7% ±2.0 / 0.411 ±0.019 / 350.6 ±16.9 failed (inside its pre-registered band — the instrument reproduces); s195: 17.0% / 0.603 / 237.3, matching the prior host's exp030; rerun seed datum 2.1 failed | SUPPORTED (single seed suffices) |
| GLM-5.3 probe | strongest teacher run under the exact eval protocol | 59.0% / 0.835 / 80 failed (claude-sonnet-5: 30% / 0.713 / 149); finance-100 traces kept reference-only | teacher reference / ceiling |
| GLM-5.3 audit of v7.2 | 2 attempts per training row | 36.5% pass; 59% of rows never solved; dominant failure = the 25-turn cap on v7.1's long added rows | dataset diagnostic |
| v12 SDG build | refactory + GLM-5.3 authoring: author → deterministic gate (≤2 repairs) → GLM review (1 repair) → package; scorer re-gates and runs a cold GLM gold solve (pc == 1.0) | M1: 74 tasks / 100 specs; stage 1: 649 tasks / 860 specs, gold pass@2 79%, leak max Jaccard 0.12; composition fix: 25% of specs without a restraint pattern | build OK (feeds #E040/#E047) |
| #E038 / exp050 | pass_bonus reward mode: (pc + w·pass)/(1+w) | refuted in the first closed cycle | REFUTED |
| #E041 / exp050 | 8192-token per-turn training cap (was 1024) | s65: pass 18.1% (+3.3*), failed −49.8*, first carrier movement (−5.8*); s130: +3.0* / −12.8* vs exp049_s130 (mostly held-out); re-graded WEAK-but-not-robust after the instrument fix; mechanism: the 1024 cap taught shorter reasoning (1,297 → 794 chars/turn) — 8192 restores deliberation | kept in the final recipe (+pass) |
| #E039 / exp051→052 | LoRA lr 4e-5 (re-registered from rank-128 after arXiv 2611.27148: rank 128 at alpha 32 / lr 1e-5 collapsed) | s130 read after a spot preemption: −10.4 failed vs exp049_s130 with CI just reaching 0 (inconclusive primary); carrier −6.1*, retrieval +7.8*; re-graded WEAKLY SUPPORTED | INCONCLUSIVE → COMBINE candidate |
| #E042 / exp053 | GDN-LoRA: unfreeze the 24 GatedDeltaNet layers (~1.0B params) | −35.8 failed vs exp049 at s65 but −2.2 (n.s.) at s130 — faster learning, same ~0.60 pc / ~240-failed plateau | REFUTED |
| #E043 / exp054 | 500 real non-finance benchmark tasks (0/500 leak-flagged) | +8.7 failed | REFUTED |
| #E040 / exp056 | v12 cued SDG data | all-100 failed −2.9 (n.s.) — refuted on the primary; but dev carrier retrieval-any 39% → 55% (+15.6*) and read-before-first-write 43% → 59% (first movement in 11 checkpoints); carrier failures unmoved (−1.4) | REFUTED (primary); reading is data-movable |
| #E045 | prohibition gate | +4.7 failed; its B gain was withholding (bodies −13%, fewer sends) | REFUTED |
| #E046 | read_first reward mode (with retrieval metrics gov_read_any/all, read_frac_before_write) | training-side read fraction never moved (+0.01 vs +0.20 required) | VOID, cancelled |
| #E047 probe | v12i stage-0: cued vs implicit prompts, base 4B, 200 worlds × 8 | retrieval gap +13.1 pts (kill threshold +10); +0.31 pc on implicit ablation-gated rows; caveat: base reads 79% of implicit v12 worlds vs ~40% of dev carriers — v12 inboxes are easier than the benchmark's, so cueing is not the transfer blocker | PASS |
| #E047 full | v12i: implicit-pointer prompts (cue gate dev FP 0/50) + carrier-ablation gate (gold solver must fail with the governing evidence deleted; 3.9% rejected); 548 rows | vs v12 cued at the 1024 cap: failed −26.7*, pc 0.647, dev carrier −9.7* | DONE (+pc lever) |
| #E049 / exp060-062 | staged 8192-cap combines | exp062 s130 (8192 × v12i implicit): 21.3% / 0.661 / 197.9 — first checkpoint at the pc bar, pass 1.7 pts short; implicit beats cued at 8192 by 23 failed (exp061 s130: 21.4% / 0.625 / 221.0); exp062 preempted at s138 when its host was reserved → exp062b rerun on dedicated GPUs | pc bar met |
| #E050 / exp063 | lr 4e-5 (8192, v12 cued) | s195: 26.6% / 0.638 / 204.6 — pass +6.1* vs lr 1e-5 at unchanged pc; registered failed primary refuted; the pass effect is the finding | pass bar crossed |
| exp067 | 871 GLM-5.3-authored tasks (520 strict-verified implicit carrier rows + 351 ROF rows), 8192 cap, LoRA r16 over GDN+attention+MLP, lr 1e-5, 195 steps | s195: primary 25.2% / 0.681 (181.8 failed/712), confirmation 26.4% / 0.687 (176.1); held-out-50 26.2% / 0.698 and 28.4% / 0.712 — both runs clear the 23.0% / 0.660 bars (superseded within a day by exp070 s195 = 31.6% / 0.725 — Era 11) | TARGET MET |
| exp068 | COMBINE: strict v12i (s600 ∪ s2k) + ROF at lr 4e-5 | s65: 24.7% / 0.670; s130: 26.9% / 0.703 primary + 25.0% / 0.696 confirmation | full criterion met |
| exp069 | exp062 recipe + lr 4e-5 (goal attempt) | s195: 26.3% / 0.712 / 159.4 failed (single nine-block, unreplicated); s130 had straddled the pass bar between its two runs | clears bars (single run) |
| exp070 | strict v12i 520 + ROF 351 at lr 4e-5 | s130 straddled the pass bar between its two runs; s195 read pending at shutdown (landed next evening: 31.6% / 0.725 primary + 32.9% / 0.732 confirmation — Era 11) | pending → best confirmed (next era) |
| exp064 | strict v12i (s600 ∪ s2k) + ROF on lane A | stopped at s~100 to free the lane for exp068 | stopped |
| exp057 (spot lane) | spot training run | preempted when a dedicated eval job reclaimed its GPUs; restarted from scratch (weights_only checkpoints don't resume); mitigations followed: rollouts synced every 10 min, FULL checkpoints saved, claim-file eval watchers | preemption casualty |
| A100/H100 parity | exp049 s195 re-evaluated on the A100 eval box vs its H100 nine-block | failed −1.3 [−12.7, +10.0] | parity OK → evals moved to the A100 box |

exp052 / exp055 (spot lanes) and exp066 (training done, eval pending at shutdown) ran in this era but record no results in the source slice.

## Durable learnings & gotchas

- **Reward scale is step size**: prime-rl's GRPO advantage is `reward − group mean` with no std normalization, so every shaped reward mode must stay in [0, 1] (pc, pass_bonus, pc_pow, guard_gate; unit tests 9/9). Untried: max_rl, opd, GRPO length penalty.
- **prime-rl `weights/step_N` are base weights with the LoRA dropped** — staging from them silently restarts from base. Working staged-RL route (smoke-tested): `weights_only=false` + resume from `<ckpt>/checkpoints/step_N` with the new dataset; mirror the orchestrator's progress state off-host. Curriculum that works = re-banding the pool by the policy's own pass rates at stage boundaries, not a fixed schedule.
- **Audit what a LoRA actually adapts**: the config log line showed 21.2M adapter params over a 2.56B base — q/k/v/o of the 8 full-attention layers + the 32 MLPs — meaning the 24 GatedDeltaNet layers (~1.0B params) were frozen in every prior run without anyone noticing.
- **Match train/eval token budgets**: a 1024-token training cap against a 24,576-token eval allowance truncated 57-81% of gradient-bearing rollouts and taught shorter reasoning (1,297 → 794 reasoning chars/turn); raising the cap to 8192 restored deliberation — the +pass lever was deliberation, not retrieval.
- **Train/eval verifier mismatch is exploitable**: training's cell_contains-guarded row checks let RL write "Rejected"/"$0.00" into excluded rows for free (2.3-5.3x more such writes over training), and summary-omission was 95% of dev B but 0.8% of training rows. Fix by matching the benchmark's bare checks + adding summary-omission checks for excluded entities — every change validated by replaying gold trajectories through the real tools.
- **Assign eval blocks by dispatch order, never file order**: file order = completion order (Spearman 1.00 with finish time), so 25-turn-cap failures pile into late blocks and poison block-level deltas. Decide on rollout-level (block-free) CIs.
- **Calibrate eval-hardware changes against a known checkpoint** before trusting cross-platform deltas (A100 vs H100 on the same checkpoint: −1.3 failed [−12.7, +10.0]).
- **Same-config rerun noise is the reading floor**: ≈ 7 failed / ≈ 0.008 pc (measured at s65 and s130); a single seed sufficed for the reference (2.1 failed). Don't read smaller deltas as signal.
- **A fix ported to one eval script but not its sibling silently changes protocol history** (the 2026-10-02 hang guard never reached the paired-repeat script; an audit showed it bound no healthy arm, so prior verdicts stood).
- **When a downstream gate decides acceptance, the upstream producer must call that gate's own predicate** — never a re-derivation. A hand-copied rule list goes stale the moment a rule is added, and the failure mode is candidates that "pass" while carrying findings.
- **Read reject reasons, not reject counts**: worker crashes and legitimate rejections land in the same ledger; `worker_crash:`-style prefixes mean the generator is broken (15 minutes of 0 accepts was visible only as "rejects climbing").
- **Restraint guards are reward-neutral under free-on-seed gating** (excluded from numerator and denominator): a violated guard can never move the score. Verify guards on their own pass/fail verdict against a violating world.
- **The scored handoff must equal the shipped set**: a task file pointing at the finished QA world, and a scored assertions file drifting 15 vs 14 from the candidate, both kept every check green while scoring the wrong thing.
- **Prompts, assertions, and guards co-evolve**: every repair must be re-verified in both directions or it just moves the gap (the data gate swung 10/20 → 4/19 → 19/19 through over-correcting repairs that wrote answers into prompts).
- **Audit answer-bearing reads with `sys.addaudithook`** (record every path opened + the stack that opened it): caught the world's reference date leaking from the candidate ledger into the solver's system prompt — 14/589 prompts never state their date; the clock must come from the world's seeded row.
- **Namespace scratch schemas per run and assert gate score == in-process score**: two concurrent solvers on one schema cross-verified silently (verify said 1.0, cross-check 0.5 for the same task).
- **Procedural slot planning beats hand-authored lists at scale** (a 20-entry list = IndexError at n>20, surfacing mid-run): derive service mixes from combinations, filter to the histogram-derived minimum menu, apportion family balance (Hamilton), assert invariants, and keep the pilot plan byte-identical for reproducibility.
- **Postgres world-model gotchas**: `TEXT[]` is unseedable → JSONB for list columns; money as TEXT holding the seed's exact spelling (NUMERIC/Decimal changed outputs); quote reserved words (`to`, `current_time`); `ctid` is the only append-order proxy and an UPDATE moves a row → no assertion may depend on row order or on which rows a truncated read returns.
- **Teacher-model ops**: GLM-5.3's default reasoning effort runs away (32k reasoning tokens, empty answer) — pin it to medium; refactory's final data-finish call returns every item record and is capped at 8 MiB → shard ≤ 40 specs. GLM-5.3 passes 59.0% of the real benchmark under the exact protocol (claude-sonnet-5: 30%) — the strongest task author/validator and the ceiling reference.
- **`pkill -f <pattern>` and `ps | grep <pattern>` match the invoking shell** — kill by PID from a pattern that cannot match your own command line.
- **Launch long remote jobs with `tmux new-session -d`**; `setsid nohup … < /dev/null` for fire-and-forget launches, or the job dies with the shell — and a plain background launch inside a remote command can hold the session open.
- **Preemptible jobs get reclaimed by higher-priority jobs "with notice"** and `weights_only` checkpoints cannot resume: sync rollouts periodically, save FULL checkpoints, mirror orchestrator state off-host, and use claim files so an arm is never evaluated twice.
- **Null-result map at era end**: reward shape (pass_bonus), LoRA capacity (rank-128 → lr swap inconclusive; GDN coverage), restraint shape (prohibition gate), out-of-domain real data (500 non-finance), and read-shaped reward (read_first) are all null on the primary; the wins came from data construction (carrier-dense implicit + benchmark-strict verifiers + ROF) and the token cap.

## Key numbers

- **Target-met checkpoint — exp067 s195** (fully-RL Qwen3.5-4B, LoRA r16, 195 steps, ~5 h on 8xH100): **25.2% pass / 0.681 pc / 181.8 failed-of-712 primary; 26.4% / 0.687 / 176.1 confirmation**; held-out-50: 26.2% / 0.698 and 28.4% / 0.712. Pre-registered bars (pass ≥ 23.0% AND pc ≥ 0.660, replicated) cleared by both runs. Nine-block = 900 rollouts/arm; rerun noise ≈ 7 failed / ≈ 0.008 pc; decision rule = rollout-level CI after the mid-era instrument fix.
- **Era-opening reference — exp049 s195**: 17.0% / 0.603 / 237.3 (reproduces the prior host's exp030; base-model arm 12.7% ±2.0 / 0.411 ±0.019 / 350.6 ±16.9). The target was reached from this point in two days.
- **Other criterion-clearing arms**: exp068 s130 26.9% / 0.703 primary + 25.0% / 0.696 confirmation; exp069 s195 26.3% / 0.712 / 159.4 (single nine-block); exp063 s195 26.6% / 0.638 (pass bar only — pc short).
- **Teacher ceiling**: GLM-5.3 under the exact protocol: 59.0% / 0.835 / 80 failed; claude-sonnet-5: 30% / 0.713 / 149.
- **Carrier block (dev-50)**: 30/50 tasks carrier-constructed; ~1% pass in every arm; 79% of the failed pool; the 4B opens no governing message in ~60% of rollouts; retrieval-any flat 34-42% across 11 checkpoints; v6/v7.2 pointer + policy-message rate 0.2% vs 52% on dev.
- **Truncation finding**: with the 1024-token cap, `generation_truncated` = 34% of all rollouts (45% of gradient-bearing) at step 1 and 57-81% of gradient-bearing at exp049 s14-16; the base model at eval needs 7.5% of calls > 1024 tokens (2% > 4096; max 7,187) against the 24,576 allowance.
- **LoRA coverage**: 21,233,664 adapter params adapting 2,558,525,440 base params; the 24 GDN layers (~1.0B params) frozen in every prior run.
- **8192-cap effect**: s65 failed −49.8*, pass +3.3*, first carrier movement −5.8*; reasoning chars/turn had collapsed 1,297 → 794 under the 1024 cap.
- **exp067 attribution (dev reads)**: carrier-dense implicit + ablation-gated data (+pc), 8192 cap (+pass), strict omission verifiers + ROF (dev pure-summary leaks −7.4/blk; disclosure −7.8 pts length-standardised).
- **v11 SDG**: 6,418-call tool differential with 0 row-set differences; accept rate 20% → 62%; blind QA-solve 58% (14/24, mean pc 0.824); 3,162 pinned files re-hash clean after every run.

## Session-audit addenda (2026-12-24)

Items from the October v11 / v12 / v6.5 arc that the session-register coverage audit
found missing from the note above; the acceptance-gate and horizontal-scaling bullets
correct statements above. Session ids refer to
`projects/finance-rl/session-register.md`.

- **The SDG mode itself** — a 23-file installable bundle, 179 green tests across
  three suites, six adversarial verification rounds, a worked non-finance example
  domain. The era above records the v11 build this mode enabled, but never the mode.
  (session-a3f1)
- **v11's data node FAILED at 28 ledger rounds**, with ~60% of its output dominated
  by resumed (re-run) tasks; the 620-task yield never landed. (session-7996)
- **The assessed v11 recovery path:** fix blockers F2/F5/D5/D6, then gate the
  1,003-task candidate pool through the per-task loop. (session-7996)
- **The v11→v12 fork** — a distinct October lineage from the December "v12 SDG
  build" above: the 5-task pilot was aborted and fully rolled back to the
  tools+world-only copy (trial database dropped; v11 untouched). (session-7996)
- **Correction — the v11 acceptance gate is a full-solve conjunction:**
  `partial_credit == 1.0 AND scored ≥ 1 AND reward == 1.0`. The data-pilot row above
  states the first two conjuncts only. (session-7996)
- **v11's authoring model was claude-sonnet-4-6** (a quota exhaustion forced the
  switch), with 9 task families and a tools-per-task histogram matched to the real
  set (5-12, mean 7.8). (sessions-7996, 829d, c7ac)
- **v11's record state was scattered at the fork:** 198 uncommitted devlog lines,
  review rounds R15-R31 only in uncommitted run logs, a stale goal file.
  (session-7996)
- **Correction — horizontal scaling:** the "100+ hours to 620" ceiling came from
  four broken run windows; single-process sustained ~70-77 accepts/h and 6 shards
  ~324/h (4.2×, quota-bound). The 150/h run-5 figure above was a cache-inflated
  burst. (sessions-829d, 7afe)
- **The 736-solve blind QA campaign:** 406/589 tasks shipped with a passing
  independent solve; the missed-assertion census found zero genuine task defects (87
  prompt/seed-present, 14 tool-contract constants, 2 derivable), setting 183
  fair-but-unsolved tasks aside. (session-829d)
- **v11 final outcome and funnel:** the data node never passed (~31 review rounds);
  ~1,109 generated handoffs → 106 shipped vs the 620 target (415 gate-rejected with
  recorded reasons, 7 round-culled, 620 never solved or gated). (sessions-7afe,
  829d)
- **Steerable per-task workflow trials:** a 12-task trial, then a 50-parallel run
  accepting 30/50 in 27m34s (task review passed only 16/67 generate invocations; 15
  of 30 accepts carried 0/0 guards). (session-7afe)
- **The v11 scorer/projection bug record:** gmail assertions projected onto a
  nonexistent `to_text` column; `row_absent` evaluated the row selector alone,
  ignoring field/value; query-shaped tool results carry no success key.
  (session-c7ac)
- **The v6.5 run record:** ~10K-row target on the v6 pipeline with a
  DeepSeek-V4.1-Flash-1017 provider switch; gateway capability probe 10/10; the
  1,024-in-flight launch killed (0 usable tasks); concurrency-50 relaunch;
  throughput 95 → 287 passes/h; halted at ~6,101 accepted tasks (~47% of the funnel
  target); remaining failure classes ~7% scenario-text-not-found, from_addr
  assertions, and FK integrity errors in some seeds. (session-b3e0)
