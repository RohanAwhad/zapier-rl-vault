---
last_edited: 2026-12-24
---

# Session Register — finance-rl

The project ran 509 DSH sessions in this workspace: 15 main sessions (including the
vault-keeper session itself and one empty session) plus 494 ephemeral subagent runs whose
work products landed in repo files and are covered by the era notes. This register covers
the 13 main sessions with content, in chronological order.

Each block gives the session's period, a one-line purpose, its most durable knowledge with
vault references, and its state at close. Where an audit found no vault home for an item,
the bullet points at the Coverage audit, which is the action list for the next sync.
Session ids are short forms of the full DSH session ids.

Session periods overlap where sessions were forks of a running session (the three v11-build
records and the two restraint-line records cover one arc each from different vantage points).

---

## Sessions

### 1. Project overview request (session-d897) | 2026-09-30 → 2026-10-01

Orient on the research repo while exp027 (prime-rl GRPO, from-scratch Qwen3.5-4B LoRA on the
v7.1 521-row mix) trained on the 8×H100 training node; survey cluster GPU capacity; secure
human approval for a verl 0.9.1 framework-parity run (INT-024); verify results from raw traces.

- exp027 completed 198/198 steps in 4h22m (~79 s/step) on the first 4-train/4-infer GPU split,
  ~43% faster than exp026's 6/2 split (`projects/finance-rl/history/era-07-tau3-v7-exp026-027.md:45,103`;
  `projects/finance-rl/history/era-08-verl-port-v72-loop-armed.md:34`)
- exp027 real-100 (n=100, -r 1): s66 14.0%/0.404 → s132 17.0%/0.525 → s198 17.0%/0.548 — tied
  exp026 within noise, did not beat exp07's 19.0%/0.621 (`era-07:22,45`; `experiment-register.md` #E013)
- claude-sonnet-5 frontier comparators on the real set: 30.0%/0.7133 (assertion-only run) and
  35.0%/0.739 (transcript re-run) (`era-07:100`; `projects/finance-rl/README.md:64`)
- Untrained Qwen3.5-4B baselines drift by protocol and serving path (12.3%/0.448 pooled -r 3;
  11.0%/0.387 and ~10.0%/0.358 matched -r 1) — the spread itself is the noise scale; single-eval
  point diffs are never signal (`era-07:40,85,99`; `recipes-and-gotchas.md:139-142`)
- Cluster GPU hygiene: freeness must be checked against the reservation system (holder,
  held-duration, expiry, detected processes), not GPU memory; never touch another team's
  processes (`era-08:58`)
- Launch discipline: `uv run --no-sync rl @ <config>`; git-pull the training node's own clone
  before every launch; prime-rl resolves the taskset to its vendored copy, not the repo's
  (`recipes-and-gotchas.md:17-40`; `era-07:57`)
- Vault gaps → Coverage audit: verl stock default lengths vs 14-19k-token trajectories
  (DEC-043), the framework-parity rationale, the idle-reserved-server measurement method.

**State at close:** exp027 finished with all three checkpoints evaluated (committed by a
concurrent session); exp028 human-approved and checkpointed as INT-024 with DEC-040..048,
committed and pushed; spec loop queued; hygiene open (devlog entry order, stale README, the
node clone 2 commits behind).

### 2. exp027 failure-trace analysis (session-7159) | 2026-09-30 → 2026-10-01

Recover per-assertion results for exp027 step_198's 83 failing real-100 tasks by replaying
recorded tool calls onto seed worlds, compare apples-to-apples against exp07 step_210, and
codify the replay→classify→denominator-audit method as a project skill.

- Replaying a recorded run onto its seed WorldState and re-running the upstream rubric
  reproduces the recorded partial_credit exactly (100/100 tasks, 2,264 calls) — the standing
  path for assertion-level failure analysis (`era-08:37`; `era-09:62`); the no-per-assertion-results
  premise and fidelity numbers → audit
- exp07 vs exp027 on the fixed 712-assertion pool: 230 vs 273 failed (32.3% vs 38.3%); guard-breaking
  flat (6.4% vs 6.6%) — the entire gap is unmet required effects, not restraint
  (`era-08:21,37,66`; `findings.md:166-168`)
- Turn-cap deaths quadrupled 4 → 15 between the checkpoints — discovery-budget exhaustion
  (id-guessing loops), not restraint loss (`era-08:37,66`)
- The scored denominator is behaviour-dependent (712 minus pre-satisfied assertions, which
  re-enter on breakage) — normalize cross-run comparisons to the fixed 712 pool
  (`era-07:84`; `README.md:50-52`)
- exp07's session-UUID row addressing breaks replay (98/100 exact; 2 artifacts, 230 → 228
  adjusted) while exp027's integer ids replay exactly (`era-08:37`)
- Vacuous negatives: a failing negative assertion is ambiguous between forbidden content and
  send-never-happened; resolve against the final world (`experiment-register.md:19-21`; `era-09:62`)
- Trace rows are a permutation of dataset order — join by example_id, never row order or idx
  (`era-09:69`; `recipes-and-gotchas.md:355-358`)
- Harness semantics + exp027 behavioral modes (empty-success misreads, stripped current_time,
  boundary-guarded matcher, never-opened policy sources) → audit

**State at close:** skill generalized and pushed (replay/classify/denominator scripts +
gotchas + cross-run comparison reference, 5 files); the exp027 report, 83 diagnosis essays,
and rendered transcripts left in ephemeral scratch that will not survive a reboot; the offer
to land them in the repo was unanswered.

### 3. Implement intent int-024 — verl port (session-b38d) | 2026-09-30 → 2026-10-02

Run INT-024 end-to-end: port the finance-RL LoRA recipe from prime-rl to verl 0.9.1 (exp028),
pivot to exp029 (lr 1e-5 + separate_async trainer) on user ruling, and close the verl line as
a dead end.

- exp028 (stock lr 1e-6, sync colocated, 171 s/step) trained flat: 14.0% @s65 and 11.0% @s130,
  both noise vs the matched base (`era-08:35,63`)
- exp029 (lr 1e-5, separate_async, 4 trainer + 4 rollout GPUs, 122 s/step) matched the prime-rl
  plateau at s65 (17.0%/0.4678) then collapsed to 0.0% at s130 via parser-swallowed tool calls —
  diagnose by completion-token vs content-length accounting, not rewards (`era-08:17,36,64`;
  `recipes-and-gotchas.md:180-184`)
- Human ruling: verl is a dead end for this recipe; line closed, work returned to prime-rl
  (`era-08:18`; `findings.md:261-263`; `experiment-register.md` #E014)
- Cap generation in agentic evals: unset max_tokens plus a 600 s client read timeout
  masquerades as infrastructure failure (mass 504s); max_tokens 24576 + client concurrency 32
  turned a "blocked eval" into the decisive measurement (`era-08:19,46,68`; `recipes-and-gotchas.md:173-178`)
- Framework-port boundary contracts bite only at the GPU smoke (anyOf-union schema
  normalization 45/48 → 48/48; tool_calls arguments must be a mapping); twelve 2-step smokes
  each caught one deterministic defect (~2-15 GPU-minutes vs 4-5 h runs) (`era-08:50,52`)
- DEC-048 amended (human ruling): significance = paired sign test on per-task partial_credit,
  McNemar demoted to secondary (`era-08:20,47`; `findings.md:313-319`; `recipes-and-gotchas.md:133-137`)
- Trainer-mode economics are measurable: colocated 171 s/step vs separate_async 122 vs
  prime-rl's 79 on the same recipe (`era-08:35,51,64`)
- v7.1's 333 too_hard additions shifted the training mix long-horizon (mean 11.4 vs the real
  set's 7.1 assertions) — the named next lever (`era-08:24`; `era-07:43`); the 288-row v8 draft
  and the verl config/gate/checkpoint gotchas → audit

**State at close:** verl line closed, committed and pushed; exp029 s195 never real-100-evaluated;
all training-node GPUs free; the v8 corpus draft (288 rows, TVD 0.116, ~110 steps) held pending
user approval of the selection report.

### 4. Subagent EDA for finance automation tasks (session-ea5f) | 2026-10-02 → 2026-10-04

Read-only deep EDA of the real AB Finance-100 benchmark (100 tasks / 712 assertions) and its
gap vs the synthetic v1-v7.1 corpora, run through parallel subagents with every load-bearing
number independently reproduced after the user rejected the first pass.

- Real-100 census: 100 tasks / 712 assertions, 29.2% negative, 90% of tasks carry ≥1
  (`README.md`; `era-07` eval-protocol bullet; `era-06` key numbers); training and eval run
  different tasksets/verifiers since exp07 (`era-05` era summary)
- Decisiveness/truncation is the dominant 4B failure mode — 32-71% of rollouts die at the
  25-turn cap (corr(turns, pc) = −0.66) while v7.1 needs ≤14 writes → audit
- The training reward is structurally recipient-blind and string-stuffable: one junk email
  earns flat pc 0.189 (omniscient row-inserter 0.455-0.660) vs ~0.00 for the same blind policy
  on real-100 → audit
- The eval signal is delivery-heavy (61.2% of assertions require a gmail send to a specific
  recipient) and itself spray-hackable (pc 0.293) → audit
- Task 4026 is the unique fully-degenerate task; 4001 the only capped one (ceiling 99/100)
  (`era-07` exp026 failure-trace row; `findings.md` never-pass bullet)
- The train/eval shift is verifier-shaped, not leakage-shaped (max Jaccard 0.012; v1-v4 were
  WorldState-valid — the regression tracks the v6+ flat-world port) → audit
- Seeded-policy coverage was undercounted: the deciding rule lives in a seeded document or
  message in ~63/100 real tasks vs 0/521 v7.1 rows — the single biggest ingredient gap
  (`findings.md` "Carrier tasks", with later-era numbers)
- The EDA was never distilled into this vault (20 of its 25 durable items → audit); it supplies
  the mechanism behind `findings.md`'s "transfer disconnect ... never isolated".

**State at close:** read-only session, no repo files modified; synthesis delivered with a
prioritized lever ruling (decisiveness first, the SENT-bound verifier predicate last); devlog
write-up, flat-checker patch, and truncation penalty left as open offers.

### 5. RL Exp — autoresearch loop, restraint line (session-99fc) | 2026-10-02 → 2026-10-09

Consolidate repo state, quantify assertion-level failure structure, then run the pre-registered
autoresearch loop (#E016-#E036) testing whether dataset-side interventions can move a
Qwen3.5-4B GRPO/LoRA policy on the real 100-task benchmark.

- 4-way comparison over the fixed 712 pool orders with pass rate: untrained 344, exp027 273,
  exp07 228-230, claude-sonnet-5 149 failed — RL's win so far is acting, not restraint
  (`era-08:37,66`; `findings.md:165-166`)
- v7/v7.1 restraint guards were vacuous (broken by 0/14 candidates); v7.2 rebuilt them on
  excluded-item public identifiers with a solver-run bite filter, and a guard's bite is
  policy-dependent — measure under the policy you will train (`era-08:22,38`; `era-09:35-36`;
  `findings.md:84-86`; `recipes-and-gotchas.md:229-234`)
- exp030's real gain is notification coverage: paired nine-block failed/712 −38.1 per eval
  (CI [−65.4, −10.8]); P(send) +8.46 pts while P(disclose | sent) flat at ~68% (`era-09:21,33-34`;
  `findings.md:63-69`)
- Per-send restraint is capability-bound at 4B: disclose-given-send pinned 67.6-68.2% across
  five independent interventions; claude-sonnet-5 reads 48.78% on the same measure — a ~19-pt
  scale gap (`findings.md:71-78`; `era-09:24,42`)
- GRPO consumes reward variance, not full passes (479/520 rows carry partial-credit spread at
  0/8 passes); pre-register metrics against what the optimizer actually consumes (`era-09:38,66`;
  `findings.md:88-93`; `recipes-and-gotchas.md:98-103`)
- Warm-start distillation refuted end-to-end: teacher rollouts → SFT (tool-call gate 61/61) →
  warm-start RL re-converges to the from-scratch optimum, erasing the SFT initialization
  (`era-09:45-47`; `experiment-register.md` #E034-#E035; `findings.md:258-260`)
- The paired nine-block protocol (900 rollouts/arm, one serving process, ~75 min) settles what
  single evals cannot; dataset volume is not v7.2's deficit (v7.2.1 flat) (`era-09:34,48,58-59`;
  `findings.md:95-108`; `recipes-and-gotchas.md:122-148`)
- Vault gaps → Coverage audit: the sonnet-5 assertion-level negative/positive split, the SFT
  export hang, the loop's never-idle operating ruling.

**State at close:** loop terminal after four lever-families exhausted; exp030 pinned as the
reference (pooled 16.0% ±1.3 pass / 0.602 ±0.011 pc / 238.6 ±6.4 failed-of-712); v7.2
canonical; final results table pushed; the scale-vs-reward-vs-accept decision handed to the
human. (The "restraint is capability-bound" headline was later retired as recipe-specific by
the December eras — `findings.md:52-54` — while per-send restraint remains fixed.)

### 6. Synthetic Data Generator mode (session-a3f1) | 2026-10-04 → 2026-10-10

Distill the project's v3→v8 synthetic-data-generation method (code over documents) and
generalize it into an installable, domain-agnostic plugin bundle whose phases are each gated
by a fresh independent reviewer with mechanically verified acceptance.

- The v8 SDG method in one line: grounded, solver-verified, judge-free, eval-isomorphic
  world+task synthesis over a fixed, real-mirrored tool API, with acceptance decided by an
  execution rather than an LLM opinion → audit
- The substrate is tool-schema-only: the 48-tool OAI export proven byte-identical to what the
  benchmark environment serves (`era-04:66,186-187`)
- The gated-pipeline architecture (mock tools → Postgres world → data; fresh reviewer per gate
  round) is what the v11 build then ran from 2026-10-10 (`era-10:13,30-32`)
- Gate-scoring semantics: partial_credit = passed_scored/total_scored with free-on-seed
  assertions excluded; PASS requires pc == 1.0 AND scored ≥ 1 (`era-07:84`; `era-10:32,77`;
  `recipes-and-gotchas.md:202-207`)
- Dataset lineage re-verified against committed artifacts: v1 1,007; v2 103; v2.1 104; v3 1,046;
  v4 1,049; v6 620; v7 188; v7.1 521; v7.2 520 rows (`era-05:55,77-82`; `era-07:43-45`; `era-08:38,67`)
- v3 code-level corrections: the embedding dedup and weak/strong band were designed in devlogs
  but absent from v3 code; the SQLite schema is 31 tables, not 32 — `era-04` needs correcting → audit
- Verification-process rules from six adversarial verifier rounds (freeze-before-verify,
  mechanical evidence binding, the ledger's honest limits, the bool-is-int forgery hole) → audit

**State at close:** the 23-file bundle installed and green (3 suites, 179 tests) plus a worked
example domain; the preset load failure fixed with a config-schema validator; the first real
domain spec not yet chosen. The v11 clean-room build (`era-10`) began the day this session closed.

### 7. SDG for Agentic tasks Exp — paper pivot (session-beea) | 2026-10-05 → 2026-10-10

Fork of the RL Exp session: close the restraint line, then pivot to a paper on the SDG
pipeline — rebuild the generator benchmark-natively (v8/v8.1) and run the first three
controlled SOTA-SDG comparisons under identical training and eval.

- Shares the RL Exp line's restraint closure (4-way comparison, v7.2 build, exp030 nine-block,
  policy-mined guards, length standardisation) — fully distilled in `era-08`, `era-09`,
  `findings.md`, `recipes-and-gotchas.md`
- Per-send restraint closed as capability-bound at 4B; if disclosure is a fixed model property,
  the only lever is whether-to-send — inverting restraint data design (`era-09` era summary;
  `findings.md`)
- Paper ruling: the contribution is the WHOLE SDG pipeline, and v7.2's gain came from assertion
  density (7.9 → ~11.4 per task) and task distribution, not its 4 restraint rows (0.77% of
  rows) → audit
- v8 architecture correction: all October training ran a SQLite-mock taskset while eval used
  the benchmark-native one; v8/v8.1 regenerate training data on the benchmark's own
  WorldState / tool registry / rubric → audit
- Generator-model diversity is a first-class SDG axis: deepseek-flash mode-collapses on
  independent scenario generation (88% duplicates, 7% effective yield); in-context batch
  generation restored novelty and lifted effective yield to 72% — v8.1 landed 640 tasks → audit
- exp001 (AB-native ours): 15.3% ±3.1 pass / 0.569 pc at step_234 vs base 10.7% ±2.7 / 0.394 —
  the benchmark-native substrate works, ≈ on par with the mock pipeline at the same scale → audit
- exp002 (full ASTRA method: live LLM-emulated tools + LLM-judge reward) transfers negatively —
  judge reward climbed 4.3× while real-100 fell monotonically below base; deterministic
  eval-identical reward is the load-bearing design choice → audit
- exp003 (AWM-equiv, positive-only): restraint-bucket pass 0.211 vs exp001's 0.224 — ~80% of
  the restraint gain over base emerges from competent positive-task training → audit

**State at close:** all three comparison legs completed, verified, and committed on the v8
branch; v8 left at 285/620 tasks and v8.1 complete at 640; the hourly loop tick deleted by the
user; SDG sub-project logs live in the private repo's sub-project devlog — the entire
SDG-comparison line is absent from this vault and fills the `era-09` → `era-10` gap.

### 8. Create v11 finance dataset preset (1) (session-c7ac) | 2026-10-10 (single day)

Day one of the v11 clean-room SDG build: mock the 48 finance tools, design the 42-table
Postgres world, and pilot 20 tasks — every node gated by fresh blind reviewers running their
own commands.

- The 48-tool contract was derived mechanically from the benchmark's own source (48/48 tools,
  333/333 params, zero drift, param order and defaults exact) (`era-10:30`)
- World model verified state: 42 tables / 695 columns / 41 PKs / 25 FKs; deterministic at 6
  repeats; 100/100 real states seed clean; 16/16 operability checks mutation-falsified (`era-10:31`)
- Postgres world rules: money as TEXT holding the seed's exact spelling; list columns JSONB
  (TEXT[] is unseedable); quote reserved words (`to`, `current_time`); no assertion may depend
  on row order or truncated-read content (`recipes-and-gotchas.md:83`; `era-10:83`)
- The world's clock is a seeded row (meta.current_time), never the host clock (`era-10:80`;
  `recipes-and-gotchas.md:216-220`)
- Hand-written spec prose was the dominant gate-failure mode — six consecutive world-gate FAILs
  on text contradictions, never the artifact (`era-10:31`)
- A spreadsheet IS a Drive file (model one real entity as one table); tasks may only demand
  actions the granted tools can perform (`era-04:146-148`; `recipes-and-gotchas.md:268-273`;
  `findings.md:203-207`)
- Vault gaps → Coverage audit: the OAI optionality rule, the finder miss-contract,
  model-defaults-on-NULL, NUL guards, scorer projection bugs, the freeze-last protocol,
  within-batch dedup, stop-before-fixing.

**State at close:** freeze r7 verified 35/35; gate budgets at tools 3 / world 6 / data 0
rounds; the Node-3 fixer regenerating the pilot set in flight; the 20 → 620 scale-up pending —
`era-10` records the eventual pilot PASS at 19 tasks (tools 5 / world 8 / data 8 rounds, ~17% accept).

### 9. Create v11 finance dataset preset (mid-build fork) (session-829d) | 2026-10-13

Fork snapshot of the v11 build at data-gate round 23: the n=620 scale-up, the 736-solve
campaign, and the reward-hack fight, ending mid-verification with the push-vs-handover
question open.

- SDG accept rate is engineerable at the contract level (20% → 59% → 62%) by fixing
  contract-level reject causes at source and making the accept gate call the reviewer's own
  fairness predicate (`era-10:33-35`; `findings.md:198-202`)
- Read reject reasons, not reject counts — a worker crash and a legitimate rejection land in
  the same ledger (`era-10:76`)
- Horizontal scaling correction: the "100+ hours to 620" ceiling came from four broken run
  windows; single-process sustained ~70-77 accepts/h and 6 shards ~324/h (4.2×) — `era-10`'s
  150/h run-5 figure was a cache-inflated burst → audit
- Sharded generation needs disjoint id ranges and a merge-time re-dedup (first merge: 484 rows
  with only 324 unique ids, one task's gold silently overwritten per collision)
  (`recipes-and-gotchas.md:222-227`)
- Full solve campaign: 736 blind solves, 0 harness errors, 406/589 tasks shipped with a passing
  independent solve; the missed-assertion census found zero genuine task defects → audit
- Multiplicative restraint reward (user's Option 2): reward = partial_credit × restraint_credit
  — the additive alternative was falsified by measurement (it pays do-nothing rollouts because
  guards are free on seed) → audit
- The recurring gate defect class: "a check that tests a token, a spelling, or a self-reported
  field instead of the property" (em-dash and period cues hid demanded writes) → audit
- Culling hollows the thin axis (Slack 55.5% → 39.3% of scored assertions); the coverage round
  added 36 business-write tasks (QuickBooks scored assertions 0 → 85) → audit

**State at close:** tools + world PASS and frozen; data node FAIL at round 23 with 106 tasks
shipped and the round-23 fix in verification; goal active at round 27/40; the open question —
push the data gate to a PASS or hand over the artifact with residuals documented.

### 10. Create v11 finance dataset preset (session-7afe) | 2026-10-10 → 2026-10-24

The full fourteen-day v11 arc: clean-room mock tools, a Postgres world model, and
LLM-generated tasks toward a 620-task set, each node gated by fresh independent reviewers —
ending in restraint-reward redesign and per-task workflow prototyping.

- Tools PASS (5 rounds; 6,418-call differential vs the benchmark's own functions, 0 row-set
  diffs) and world PASS (8 rounds; deterministic, mutation-falsified) (`era-10:30-31,101`)
- Accept-rate engineering, blind QA-solve, the answer-leak audit hook, and scratch-schema
  namespacing rules all landed in the era note (`era-10:33-37,80-81`; `recipes-and-gotchas.md:214-220`)
- The data node never passed (~31 review rounds): 106 tasks shipped of the 620 target from
  ~1,109 generated handoffs; final verdict "not fit to ship as RL data whose objective includes
  restraint" → audit
- Reviewers repeatedly demonstrated reward hacks (unsupervised restraints, forgeable exemption
  evidence, wording-punished compliant solves); the root cause was always a token/spelling/self-
  reported check standing in for the property → audit
- Meta-defect of review loops: nine consecutive rounds fixed the named instance and
  reintroduced the defect one level up; the countermeasure that held was deriving each check's
  domain from the property and failing ineligible subjects loudly → audit
- New gates that emerged: guard violability, re-executed entity-tied exemption proofs,
  gold-replay (22 erroring gold calls had been invisible for ~20 rounds), and a falsification
  sweep replaying 181 stated constraints → audit
- Steerable per-task generate→review→solve→re-review workflow works (50-parallel accepted 30/50
  in 27m34s); measured infra limits put ~300-wide as the practical max for a 600-parallel run → audit
- Review-budget governance: a spent node budget is extendable only via the human-approved flag,
  never by editing the BUDGET constant → audit

**State at close:** tools + world frozen (35 pinned artifacts, 0 mismatches); data FAIL at r38
with round-31 repairs in place but unverified; the user took over in Q&A and pivoted to the
per-task workflow; the recommendation to gate the never-gated 620 cohort first (~380 expected
accepts) pending; goal still active.

### 11. Unfinished v11 dataset generation (session-7996) | 2026-10-23 → 2026-10-24

Recover the stalled v11 data node: reconstruct its ledger state, fork the passed tools+world
nodes into a fresh v12 run dir, and prepare it for the 620-task generation; a first 5-task
pilot was aborted and rolled back at the user's direction.

- v11's data node FAILED at 28 ledger rounds — ~60% of its output was resumed (re-run) tasks
  rather than fresh ones, so the 620-task yield never landed → audit
- User ruling: do not finish v11 in place; copy the passed tools and world into a fresh v12
  run dir and generate there (this October v12 fork is a different lineage from the vault's
  December "v12 SDG build") → audit
- The v11 tools/world code is relocatable and verified so (run dir resolved as parent.parent;
  33/33 files sha256-matched; the 980-line schema regen was byte-identical) → audit
- Node PASS verdicts do not transfer between runs — review chain hashes bind to the source
  ledger, so the copied run starts all nodes at round 0; inherited artifacts are provenance,
  not review credit → audit
- spec/ node-0 intake: the benchmark's 48-tool OAI schema export (2,658,993 bytes) + an
  INTAKE.md ported by targeted diff + a provenance README; INTAKE carries rules and pointers
  only, never transcribed counts → audit
- Failed-run debris must be excluded when forking (scratch dirs, solve dirs, backups, and
  repair scripts stayed behind); after a forced subagent stop, enumerate the footprint before
  undoing anything → audit

**State at close:** v12 contains exactly the inherited tools+world copy (20 + 13 files), a
run.json with inherited provenance, and the 3-file spec intake; all nodes at round 0; the
trial database dropped; v11 untouched; no generation started.

### 12. Dataset versions and result quality — v6.5 run (session-b3e0) | 2026-10-24 → 2026-10-29

Rank the dataset versions by real-100 results, then build v6.5: a ~10K-row scale-up of the v6
pipeline with every authoring call switched to DeepSeek-V4.1-Flash-1017 through a managed
model gateway, babysat for ~5 days at controlled concurrency.

- Version-quality map: v6/exp07 best absolute (19% / 0.621 pc, single-eval); v7.2/exp030 the
  only nine-block-proven gain and the canonical pin; v4 a regression; v6's structural flaw was
  near-zero negative assertions (4 is_false of 4,878 vs 29% on the real set)
  (`experiment-register.md` #E002-#E036; `era-05` cross-experiment table; `era-06` key numbers)
- v6 was exported, not generated: the v3 pipeline's 790 gold-verified pulled tasks → 620 rows,
  which is why it needs zero assertion translation (`era-04`; `era-05`)
- The gateway saturates at ~25-30 req/s from concurrency 256; the first 10K launch at 1,024
  in-flight was killed on user order (0 usable tasks) and rerun under a hard 50-concurrency
  semaphore verified to hold exactly 50 in-flight → audit
- Blob-assertion RCA: a validator hole (field-name check skipped whenever an assertion carried
  a row selector) plus an authoring-prompt fix, deployed mid-run without pausing; pass rate
  48% → 82% in the first post-fix window → audit
- Live ops fixes: churn-thread death (silent template-supply stop) and a lossless
  resume-restart preserving all 1,809 accepted tasks → audit
- The run ended on the platform's per-key token budget — HTTP 429 "token budget exhausted"
  after 341,813 calls / 7.45B tokens, with ~6,101 accepted tasks on disk (~47% of the target
  funnel); persistent 429 must be treated as fatal → audit

**State at close:** all processes stopped cleanly on the dedicated H100-class node; ~3.9K rows
short of target; recovery options left with the user (merge the partial corpus, wait for
quota, or finish on a different provider); all code changes uncommitted in the working tree.
The vault later records the outputs lost when the prior training hosts became unreachable
(`era-10`).

### 13. Session progress summary — autoresearch loop (session-0b6e) | 2026-10-29 → present (still active)

The long-running autoresearch loop. Re-armed 2026-12-18 after the October goal ran out, with
binding rulings; rebuild the eval/training instrument on a dedicated 8×H100 cloud workspace;
meet Goal 1 (nine-block pass ≥ 23.0% AND pc ≥ 0.660, replicated); then chase Goal 2 — beat
GLM-5.3's 59.0% single-run pass fully-RL at 4B. Canonical state lives in the private repo's
`autoresearch/` files (GOAL.md, STATE.md, EXPERIMENTS.log), mirrored here by `GOAL.md`,
`projects/finance-rl/README.md`, and the experiment register.

- Re-arm rulings (2026-12-18), locked: the Qwen3.5-4B base is a hard constraint; LoRA capacity
  and reward shape are open levers; the loop runs unattended; GLM-5.3 authors data on a managed
  model-serving platform; analysis reads a fixed dev-50 while headline results report all-100
  plus an untouched held-out-50 (`GOAL.md` constraints + goal history; `era-10:16-17,26`)
- The fully-RL constraint (2026-12-19): weights change only through online RL on task rewards —
  no SFT, no distillation, no offline preference tuning; stronger models may only author,
  validate, and difficulty-filter training tasks; it cancelled the planned SFT warm-start
  before pre-registration (`GOAL.md:31-40`; `experiment-register.md` #E044; `README.md:71-78`)
- Goal 1 met 2026-12-20: exp067 s195 (871 GLM-authored rows, 8192-token cap, LoRA r16, lr 1e-5)
  cleared the bars at 25.2%/26.4% two-run (pc 0.681/0.687), superseded within a day by exp070
  (lr 4e-5) at 31.6/32.9 (`RESULT.md:8-17`; `era-10:54,92`; `experiment-register.md` #E052-#E057)
- Headline trajectory 12.7% → 42.7% in six days, all nine-block: exp070 31.6/32.9 → exp071
  34.9 → exp080 37.8 → exp083 s650 42.7% / 0.787 pc — stage 6 (K-v2 data) was the largest stage
  gain on record (`README.md:54-69`; `era-11:47,72-75`)
- The pre-December plateau (~16-19%) was data-distribution-bound, not model-bound: 30/50 dev
  tasks are carrier tasks (the deciding rule lives in an inbox/Slack message the prompt only
  alludes to) passing ~1%; implicit-pointer data first moved them; data construction, not reward
  shape, is the lever at 4B (five reward/coverage arms refuted) (`findings.md:45-54,102-105`;
  `era-10:19,96`; `era-11:14,54-56`)
- Standing recipe levers: match train/eval token budgets (a 1024-token cap truncated 34-45% of
  rollouts; 8192 restored deliberation), lr 4e-5 beats 1e-5 and saturates above, staged
  policy-aware re-banding beats unchanged-pool continuation (replicated twice) (`findings.md:39-43,128-139`;
  `recipes-and-gotchas.md:62-66,254-260`)
- The paired nine-block protocol is the decision instrument: blocks assigned by dispatch order,
  never file order (file order equals completion order and invalidates block CIs); same-config
  rerun noise ~7 failed; eval concurrency capped at 512; hardware changes calibrated against a
  known checkpoint (`README.md:107-137`; `recipes-and-gotchas.md:122-142,186-192`)
- Ceiling analysis: 42/100 tasks had 0 passes in 18 rollouts of the best model — the static
  all-100 ceiling is 58%, below the 59.0% bar; 6 of 26 dev never-pass tasks are unpassable as
  specified; DATE failures decompose into decode + source priority, and the benchmark harness
  itself leaks a date signal (host-clock adoption in 63% of date-task rollouts at 4B vs 9% for
  GLM-5.3) (`findings.md:141-154`; `era-11:18,65`; `GOAL.md:25-27`; `recipes-and-gotchas.md:214-220`)

**Live status (still active):** best confirmed checkpoint exp083 s650 = 42.7% two-run pass /
0.787 pc vs the 59.0% bar (GLM-5.3 nine-block mean 56.9% ±2.5) — a +16.3-pt gap, and both
nine-blocks must clear, so the point estimate needs ~61-62%. Stage 7 (#E076, exp084) is
training from exp083 s650 (steps 651-780; the 635-primary-row stage-7 build plus 1,190
DB-profile instances; pre-registered +7 [+3, +11] two-run): last read step ~693/780. The
registered HARM-C anchor-cap trigger fired (~s677), forcing an eval of the s672 checkpoint on
the A100 eval node; the s715 exploratory read was due ~18:30-19:40 UTC on 2026-12-24 and the
s780 primary + confirmation reads early 2026-12-25 UTC. The #E077 soft-cap arm (exp085) is
built, validated (90/90 tests), and queued for the first free lane; #E078 (GiGPO anchor-state
credit) was killed for free by a pre-registered pre-check. Pending human rulings: the bar
(59.0% flat vs 56.9% nine-block mean), teacher-authored hints in RL prompts, adapter
averaging. Cycle 3 complete with the stage-7 design ratified; EXPERIMENTS.log (#E001-#E078),
STATE.md, GOAL.md, and devlogs committed and pushed. Honest odds: ~5% for >59% within ~4 days,
~15-25% within a week. Vault gaps → Coverage audit: the BF16-merge erasure caution, the
"Dr. GRPO already in place" trainer verification, the one-fail-mass decomposition.

---

## Coverage audit

Durable items the per-session audits marked `vault: missing` — the action list for the next
sync. The 13 audits raised 142 raw missing flags; after deduplication (the three v11-build
sessions and the two restraint-line sessions report many of the same gaps) and merging of
adjacent flags, the list below holds 109 distinct items. Source session(s) in parentheses.
Targets: `findings.md` for established quantified facts, `recipes-and-gotchas.md` for
transferable mechanics, `history/` era notes for the session record (era notes are
append-only — items that correct an existing note are flagged), `GOAL.md` for loop-contract
rulings.

### → projects/finance-rl/findings.md

1. The eval signal is delivery-heavy: 436/712 (61.2%) of real-100 assertions require a gmail
   send to a specific recipient; gmail_message_sent_to_with_body_contains alone accounts for
   246 uses (34.6%). (session-ea5f)
2. The eval set is reward-hackable by recipient-spraying: empty-body sprays to every asserted
   recipient earn mean pc 0.293; task 4026 is the unique fully-degenerate task (recipient-only
   assertions; a 5-email spray scores 1.0). (session-ea5f)
3. google_drive_find_multiple_files is a universal inert tool — granted in all 100 tasks, no
   drive world state, no assertions; keep it granted so the policy learns tool-value judgment. (session-ea5f)
4. Slack-as-input is the hardest family: tasks with slack in the world but zero slack
   assertions score sonnet pc 0.612 vs 0.852 without — synthetic data should over-produce this
   shape (21/100 real). (session-ea5f)
5. Free-at-t0 assertion density differs ~2.3× train vs eval: 18.3% on the real set vs 41.7% in
   v7.1, leaving only ~85 genuine restraint-load eval assertions. (session-ea5f)
6. Decisiveness/truncation is the dominant 4B failure mode: 32-71% of rollouts die at the
   25-turn cap (corr(turns, pc) = −0.66; pc ~0.04 on the truncated subset) while v7.1 needs
   ≤14 writes. (session-ea5f)
7. The v6/v7 training reward is structurally recipient-blind and string-stuffable: one junk
   email earns flat pc 0.189 (omniscient row-inserter 0.455-0.660); 98% of non-free
   body-contains assertions fall to a single stuffed email. (session-ea5f)
8. The flat-checker gap is structural, not a port bug: no SENT concept and no
   recipient∧body∧sent conjunction (the form 35% of real assertions use); the upstream
   is_negative marker is dead code. (session-ea5f)
9. The exp05-09 train/eval divergence (train pass 14.7 → 44.6% while real-100 pc plateaued
   ~0.65) decomposes into a farmable recipient-blind reward plus a decisiveness deficit, with
   recipient discipline already degraded (correct-recipient ~59% vs claude-sonnet-5's 84%) —
   the mechanism `findings.md` says was never isolated. (session-ea5f)
10. Intrinsic eval difficulty is arithmetic-heavy: 61/100 tasks need a genuinely computed
    number; 85 assertions pre-register the naive-wrong value as a forbidden distractor; the
    matcher forgives formatting but punishes wrong digits. (session-ea5f)
11. The real-vs-synthetic shift is verifier-shaped, not leakage-shaped: max Jaccard 0.012, no
    shared 8-grams, matched negative share; v1-v4 were WorldState-valid — the regression
    tracks the v6+ flat-world port. (session-ea5f)
12. v7.1 is provably 100% solvable (521/521 gold final states score 1.0; ≤14 distinct writes)
    but carries 64 blind-stuffable and 77 coarse tasks. (session-ea5f)
13. Real prompt structure: median 70 words, 36% of tasks carry ≥3 constraint families, ~12%
    order something an embedded policy forbids; policy ambiguity is learnable, tool-surface
    ambiguity is not. (session-ea5f)
14. 13 (not 12) tasks assert nothing about the app their name invokes; exactly 7 are coarse
    (≤2 scored assertions); 11 low-signal tasks hold 4.5% of scored mass. (session-ea5f)
15. Benchmark noise-injector quirks: ~90% of sheets injection suppressed, orphaned slack
    noise, 5 future-dated tasks; current_time is the only clock. (session-ea5f)
16. Measured Qwen real-100 noise floor: a same-prompt replicate pair differed by +0.094 pc;
    13 base runs give mean-pc sd 0.076 — single-eval differences under ~0.1 pc are not signal. (session-ea5f)
17. Next-lever ruling from the EDA: decisiveness first (drop the inert drive tool from
    synthetic grants, add a truncation/zero-action penalty), the SENT-bound verifier
    predicate last. (session-ea5f)
18. claude-sonnet-5 assertion-level split: negative assertions fail 65.5% vs 19.2% for
    positive; negatives are 18% of scored but 43% of all failures. (session-99fc)
19. The v8/v8.1 SDG method in one line: grounded, solver-verified, judge-free, eval-isomorphic
    world+task synthesis over a fixed real-mirrored tool API; acceptance is an execution, not
    an LLM opinion. (sessions-a3f1, beea)
20. Architecture correction: all October training ran a SQLite-mock taskset while eval used
    the benchmark-native one; v8/v8.1 make train-world identical to eval-world. (session-beea)
21. Generator-model diversity is a first-class SDG axis: deepseek-flash mode-collapses on
    independent scenario generation (2,784 → 350 unique, 88% duplicates); in-context batch
    generation restored 100% novelty and lifted effective yield 7% → 72%. (session-beea)
22. exp001: training on 620 benchmark-native v8.1 rows beats the untrained base (15.3% ±3.1
    pass / 0.569 pc at step_234 vs 10.7% ±2.7 / 0.394) and lands ≈ on par with the mock
    pipeline at the same scale. (session-beea)
23. exp002: the full ASTRA method (live LLM-emulated tools + multi-dimensional LLM-judge
    reward) transfers negatively — judge reward climbed 4.3× while real-100 fell monotonically
    below base; deterministic eval-identical reward is the load-bearing design choice. (session-beea)
24. exp003: the AWM-equiv positive-only ablation is a null for the restraint-data hypothesis —
    restraint-bucket pass 0.211 vs exp001's 0.224; ~80% of the restraint gain over base
    emerges from competent positive-task training. (session-beea)
25. Paper-contribution ruling: the WHOLE SDG pipeline is the contribution; v7.2's gain came
    from assertion density and task distribution, not its 4 restraint rows (0.77% of rows). (session-beea)
26. SOTA-SDG comparison design: must-compare set AWM, ASTRA, EAPO, RODS (+ abstention
    generation); AWM has no bring-your-own-toolset slot (and no license), ASTRA fabricates
    per-call tool outputs and rewards via an LLM judge — a controlled comparison must
    reimplement mechanisms on the shared substrate. (session-beea)
27. v11 restraint-reward design: multiplicative (reward = partial_credit × restraint_credit;
    acceptance reward == 1.0 AND scored ≥ 1) — the additive alternative was falsified by
    measurement (it pays do-nothing rollouts; a single-guard violation costs 100% of reward on
    the 55 single-guard tasks). (sessions-7afe, 829d)
28. v11 deliverable verdict: the 106-task set is usable RL data for outcome learning but not
    yet for restraint (33/106 tasks ship no guard; violations priced at 0.14-0.33 of reward
    where priced at all). (sessions-7afe, 829d)
29. Culling hollows the thin axis: successive gates cut 589 → 106 tasks leaving a
    notification-and-record-keeping-heavy set (Slack 55.5% → 39.3% of scored assertions; 12 of
    42 tables reached); generating along the thin axis added QuickBooks scored assertions
    0 → 85. (sessions-7afe, 829d)
30. Stage 6 converted deep failures into one-fail near-misses rather than converting them
    (one-fail mass flat at ~13/block while pass rose +6.2; 46% of one-fails are a single
    required-content check); the 25-turn-cap residue splits into decoy-search, post-find
    churn, and verification churn — a realistic stage-7 package is worth ~51-56% on all-100. (session-0b6e)

### → projects/finance-rl/recipes-and-gotchas.md

1. Idle-reserved-server forensics: prove "hosted, not utilized" with GPU power-band sampling
   (idle 116-127 W vs 400-700 W loaded), serving-counter deltas, and request history; the
   recourse is asking the holder to release, never reclaiming unilaterally. (session-d897)
2. RL eval traces carry transcripts but no per-assertion results — replay recorded tool calls
   onto seed WorldStates and re-run the upstream rubric; fidelity was 100/100 tasks / 2,264
   calls. (session-7159)
3. Empty-success misreads: bogus spreadsheet ids return success:true with rows:[] and
   empty-filter finders return found:false — id-guessing burned 8-20+ turns in ~half of
   failing tasks; empty success is not data. (session-7159)
4. Rendered transcript exports strip initial_state.meta.current_time (the simulated "today");
   recover it from raw traces matched on task name — no real-100 task prompt contains a date. (session-7159)
5. Trailing final-turn tool calls in max_turns rollouts execute server-side with no result
   rows; replay must execute them without comparing results (29 calls; skipping them breaks a
   task whose trailing send decides it). (session-7159)
6. Replay-divergence taxonomy: uuid/timestamp-only mismatches are benign; watch MCP-layer
   coercion (cells:"{}" → {}) and pydantic extra='ignore' (unknown kwargs don't fail a call). (session-7159)
7. The rubric's body_contains is boundary-guarded with comma normalization: '3,000' cannot
   match inside '$23,000', '5.00' not inside '105.00', but '100' matches inside '+$100'. (session-7159)
8. Rest failure-analysis conclusions on objective per-assertion classifications, not essay
   mode shares — the "over-disclosure improved" reading was a wash on guard-break counts. (session-7159)
9. Diagnosis-only essay protocol: six exact headers, machine-extractable mode bullets, one
   shared instruction file read by every batch. (session-7159)
10. verl 0.9.1 pinned-config traps: mandatory-but-absent keys (rollout.name,
    log_prob_micro_batch_size_per_gpu); save_lora_only needs the '+' append form; lora_dropout
    doesn't exist on the FSDP+PEFT path; the stock actor lr is 1e-6 (the 1e-5 in generated
    configs is the critic's). (session-b38d)
11. Gate and exit criteria must quote evidence strings a real producer emits — map every
    quoted log/metric string to a producer or mark it NO PRODUCER before launch. (session-b38d)
12. Gate post-completion log noise on the run's exit status, not a signature allowlist: rc==0
    is authoritative for the post-anchor region; the completion anchor is end-of-training
    evidence; count lines on \n only (universal-newline mode splits progress-bar carriage
    returns and flips verdicts). (session-b38d)
13. verl full-weight checkpoints measure ~20 GB/step (~2.5× the plan) plus ~8.6 GB per LoRA
    export; a 200 GB pre-flight disk floor still holds. (session-b38d)
14. prime-rl SFT with default checkpoint config hangs writing the final trainer checkpoint and
    never exports the servable adapter (a silent no-op despite the log); set output_dir and
    weights_only=true, and find-discover adapters because run-dir hashes change per launch. (session-99fc)
15. Generator calibration targets from the real tool space: 5-12 tools/task (median 8), 1-4
    write tools (median 2), apps/task exactly 3-5; restore the read spine (sheets-by-id 0.95,
    gmail-by-id 0.60); the real slack_find_message grant rate is 2%. (session-ea5f)
16. Recheck mechanics: independently verify every load-bearing subagent claim (the recheck
    found two real errors); run reward-hack simulations through the real tool functions (raw
    dict insertion bypasses model validation and scores 0); audit both `from` and `from_`
    field spellings. (session-ea5f)
17. The v3 band/bite-eval artifacts have no resume — both are rewritten whole on each
    invocation, so a mid-run crash loses the entire pass (520×8 or 688×8 rollouts). (session-a3f1)
18. SDG-mode design rulings: input is always a user-provided spec/API doc (never an invented
    tool list); Postgres is a hard requirement (schema-per-rollout on the running server);
    every gate is a fresh subagent; 10-round reloop budget before human escalation. (session-a3f1)
19. World-model acceptance must be proven, not asserted: determinism = rebuild-and-compare
    content hashes (a DEFAULT now() world fails); refuse zero-table worlds as "deterministic". (session-a3f1)
20. bool-is-int forgery hole: JSON evidence carrying partial_credit: true passes numeric
    validation (True == 1.0) — validators must explicitly reject booleans. (session-a3f1)
21. Adversarial execution finds control bugs that self-reported suites miss: a dead
    human-approval path, a vacuity PASS recorded without the initial-schema flag, run-cache
    read-modify-write races under parallel recorders. (session-a3f1)
22. Freeze-before-verify: sha256-manifest the artifact and edit nothing while the verifier
    runs (two rounds caught the tree moving underneath them); no builder report → the lead
    runs the full mandated suite; the freeze manifest is lead-written and written last. (sessions-a3f1, c7ac, 829d, 7afe)
23. Honest limits of a local gate ledger: unsigned files (rewriting rounds + cache is
    undetectable), verify binds to whatever it is pointed at, "fresh subagent" is a typed
    string, the budget is data — the real control is the human reading the round files. (session-a3f1)
24. Preset-config lesson: "all plugin names resolve" is not "the preset loads" — plugins can
    declare required config fields with no default; validate each plugin's own config schema
    including nested child rows. (session-a3f1)
25. The OAI tool-schema export's `required` lists ALL properties — the real optionality rule
    is anyOf-null plus a default, resolved from the benchmark's own source. (session-c7ac)
26. Finder miss contract: keep the benchmark's exact {success:true, found:false, results:[]}
    envelope (making not-found an error teaches a false tool model at train time); writer
    tools fail loudly with an error key and write nothing. (session-c7ac)
27. Mock reads must apply the benchmark's pydantic model defaults on SQL NULL (NULL ≠ ''; 0/18
    xero invoices carry amount_paid in real seeds) — a NULL-balance refusal made real task
    4057 unsolvable. (session-c7ac)
28. FK validation must test what tools write, not only what seeds load:
    slack_messages.channel_id (64 dangling rows across 40 real states) and
    quickbooks_payments.customer_id (stores a vendor id) were dropped with evidence. (sessions-c7ac, 829d)
29. Embedded NUL (U+0000) must never raise out of a mock tool: the statement renders as a
    subprocess argument before execution; refuse with a bare error payload (435-probe hostile
    sweep: 197 byte-identical error payloads, 0 raises). (sessions-c7ac, 829d)
30. Dedup must run candidate-vs-candidate within a generation batch, not only vs the real
    set: normalize entity numbers/ids/dates/amounts out of the prompt, reject on repeated
    scenario_id or normalized-prompt similarity ≥ 0.92. (session-c7ac)
31. Confirm the previous writer has stopped before dispatching a fixer to the same files (a
    concurrent builder/fixer pair corrupted the candidate ledger); deliver fixes from an
    isolated copy with a patch list. (session-c7ac)
32. Guard violability + exemption proofs: a row_absent guard with a selector needs a
    row-creating tool (19 dead guards found); exemption evidence must be re-executed and tied
    to the row's own exclusion by surface, changed value, and entity (25/25 held after). (sessions-829d, 7afe)
33. The recurring data-gate defect class: "a check that tests a token, a spelling, or a
    self-reported field instead of the property" — demand-detector cues must cover all
    separator spellings (em dash, period, newline, bullets), and a VALUE check must test the value. (sessions-829d, 7afe)
34. Gold-replay gate: replay every shipped gold trajectory through the real tools (22 erroring
    calls — 21 worksheet titles passed where ids were required — stayed invisible for ~20
    rounds; 106/106 clean after). (sessions-829d, 7afe)
35. Self-quoting guards punish compliant solves for wording: a guard whose needle is the
    prompt's own phrase scores an honest solve 0.0 while a reworded identical solve scores
    1.0 (7 shipped rows; fix: world-reading instruments or proven exemptions). (session-7afe)
36. Review-budget governance: a spent per-node budget is extendable only via the
    human-approved flag, never by editing the BUDGET constant — "the budget is a control the
    policed party could otherwise edit". (sessions-7afe, 829d)
37. The shared scorer's numeric equality carries a ±0.01 tolerance, so a forbidden write one
    cent from a pinned value fails nothing (two shipped tasks accepted it); derive probe
    values from the scorer's own tolerance. (session-7afe)
38. Review-loop meta-defect: nine consecutive rounds fixed the named instance and reintroduced
    the same defect one level up; the countermeasure that held is deriving each check's domain
    from the property and making ineligible subjects fail loudly. (session-7afe)
39. Parallel-generation infra limits: Postgres max_connections=100 puts practical width at
    ~50-60 workers; a 64 MB container shared-memory default kills parallel queries (it felled
    an earlier run at ~900 schemas); ~300-wide is the practical maximum. (session-7afe)
40. v12 fork mechanics: the v11 tools/world code is relocatable (run dir resolved as
    parent.parent; 33/33 sha256; the 980-line schema regen was byte-identical); node PASS
    verdicts do not transfer (review chain hashes bind to the source ledger; copied runs start
    at round 0); exclude failed-run debris when forking. (session-7996)
41. spec/ node-0 intake: the frozen input plus the decisions reviewers check artifacts against
    — schema export + INTAKE.md + provenance README; INTAKE carries rules and pointers only,
    never transcribed counts; port INTAKE.md by targeted diff, not rewrite. (session-7996)
42. After a forced subagent stop, enumerate the footprint before deciding what to undo (the
    killed pilot: 0 candidates, 0 accepts, an empty trial schema, no processes left). (session-7996)
43. SDG reject-handling playbook: a --keep world,request stage reloop, spare-scenario swap,
    and an assertions_too_many_guards reproduction rule. (session-7996)
44. Generation cost model: ~1-3 generate attempts at ~60-90 s plus one ~60 s solve per
    accepted task — 5 accepts ≈ 30-50 min. (session-7996)
45. Delegation guardrails for generation subagents: no writes to the source run, no edits to
    inherited nodes, task ids only from the generator, and a run log plus per-task table (id,
    tools, assertions, guards, reward, turns) required. (session-7996)
46. SDG CLI failure modes: generate without --slot fails at argparse before any LLM call (no
    spend wasted); the scaffold refuses an existing run; knobs can be copied programmatically
    from a prior run's ledger. (session-7996)
47. Provider-switch mechanics: a message/tool-call shim between API formats with retries +
    per-call metrics; per-stage model overrides via environment; a hard concurrency semaphore
    verified to hold exactly 50 in-flight (only network calls hold a slot). (session-b3e0)
48. Managed-gateway capacity mechanics: throughput plateaus ~25-30 req/s from concurrency 256
    (extra in-flight only queues); no client-side priority knobs exist (body, service-tier, and
    header variants all within noise) — prioritize by pipeline stage instead. (session-b3e0)
49. Transport-error taxonomy for generation runs: 502/503/504, ConnectError, ReadTimeout,
    RemoteProtocolError are transport-class (retry with jittered backoff, never count as failed
    tasks); 400/401/422 fail fast; 429 throttles. (session-b3e0)
50. Blob-assertion RCA pattern: a validator hole (field-name check skipped whenever an
    assertion carried a row selector, letting invented field names through) plus an
    authoring-prompt fix, deployed mid-run without pausing; pass rate 48% → 82% in the first
    post-fix window. (session-b3e0)
51. Churn-thread death: template-churn threads die silently when a batch can't hit 10/10
    near-dup-validated templates; the tell is a flat passed-count with live shards; fix with an
    adaptive batch + retry. (session-b3e0)
52. Resume-restart mechanics: skip-existing dirs preserve accepted tasks; --resume preserves
    churned template pools (re-slicing the template file would destroy them); require two
    consecutive zero-shard readings before an auto-merge fires. (session-b3e0)
53. Watcher ops: launch detached and verify survival from an independent session (a watcher
    died silently at launch while stale logs made it look alive); de-duplicate racing
    instances; monitor via scheduled checks with an explicit decision tree. (session-b3e0)
54. Treat persistent 429 "token budget exhausted" as fatal — stop the run and write a marker
    instead of retrying for hours; zero-cost response headers can mask a hard per-key budget. (session-b3e0)
55. BF16-merge erasure: merging a small RL LoRA delta into BF16 base weights silently loses
    most of it (median weight change ~1.5% of one rounding step; ~2/3 of the update norm) —
    staged runs from merged weights need an FP32 merge plus an adapter-served parity check
    before launch. (session-0b6e)
56. "Dr. GRPO already in place": prime-rl computes un-normalized advantages (reward minus
    group mean, no std normalization), token-level global loss normalization, fully
    loss-masks tool-return tokens, uses a DPPO probability-diff trust region, and filters
    zero-advantage groups — the "Dr. GRPO-style debiasing" stage-8 candidate in
    `projects/finance-rl/README.md` is already implemented; the earlier std-normalization
    premise and its Dark-Room cancellation reading were withdrawn. (session-0b6e)

### → projects/finance-rl/history/ era notes

era-08 (verl port + v7.2 window):

1. verl's stock defaults (512 prompt / 512 response / 8192 batched tokens) cannot run
   14-19k-token agentic trajectories; DEC-043 ruled "defaults = runner defaults", sequence
   lengths stay ours. (session-d897)
2. The framework-parity rationale for the verl port: whether the RL gains are a property of
   the data + reward + tool surface or an artifact of prime-rl's specific setup. (session-d897)
3. exp027 behavioral modes from the 83 essays: decisive policy/correction sources never opened
   (often outside the app the agent committed to); forbidden-content failures from
   transparency prose (the exclusion note was read, the excluded item named anyway). (session-7159)
4. exp027's 273 failed assertions decompose: required-content 91/44 tasks, required-record
   55/28, forbidden-token 43/28, forbidden-effect 38/20, absent-email 27/16, vacuous-negative
   19/7; failures are deeper than exp07's, not just more numerous (failing-task mean pc 0.455
   vs 0.532; zero-pc tasks 17 vs 7). (session-7159)
5. The failure-trace-analysis skill was generalized and shipped (replay/classify/denominator
   scripts verified to reproduce exp027's numbers exactly, gotchas, cross-run comparison
   reference; 5 files). (session-7159)
6. A concrete 288-row v8 corpus draft (re-selected from the 688-candidate banded pool,
   distribution-matched to the real assertion histogram, TVD 0.116, ~110 steps) was computed
   at verl-line close but never executed. (session-b38d)
7. v8 began as a 27-row pilot (built 2026-10-06) and was never trained; its motivation was
   v7.1's too_hard horizon mismatch. (session-b3e0)

era-04 (v3 SDG — corrections from code audits):

8. v3's embedding dedup vs the real set and the weak/strong solver band were designed in
   devlogs but never implemented in v3 code (JSONL assembly lived only in the finance_bench
   exporters) — corrects `era-04`'s "embedding dedup" claim. (session-a3f1)
9. v3 doc-drift register: the SQLite schema is 31 tables (devlogs say 32); MAX_FAILS=15 is
   dead code; the operator never actually sees the intern's transcript (the renderer emits
   only user-role messages plus a DB diff) — corrects `era-04`. (session-a3f1)

era-10 (v11 / v12 / v6.5 — the October SDG arc):

10. The SDG mode itself (23-file bundle, 179 green tests across three suites, six adversarial
    verification rounds, a worked non-finance example) — `era-10` records the v11 build it
    enabled but never the mode. (session-a3f1)
11. v11's data node FAILED at 28 ledger rounds with ~60% of output dominated by resumed tasks;
    the 620-task yield never landed. (session-7996)
12. The assessed v11 recovery path: fix blockers F2/F5/D5/D6, then gate the 1,003-task
    candidate pool through the per-task loop. (session-7996)
13. The v11→v12 fork, 5-task pilot abort, and full rollback to the tools+world-only copy (the
    trial database dropped; v11 untouched). (session-7996)
14. The v11-instrument acceptance gate is a full-solve conjunction (…==1.0 AND scored ≥ 1 AND
    reward == 1.0) — `era-10:32` states the first two conjuncts only. (session-7996)
15. v11's authoring model was claude-sonnet-4-6 (a quota exhaustion forced the switch), with 9
    task families and a tools-per-task histogram matched to the real set (5-12, mean 7.8). (sessions-7996, 829d, c7ac)
16. v11's record state was scattered at the fork: 198 uncommitted devlog lines, review rounds
    R15-R31 only in uncommitted run logs, a stale goal file. (session-7996)
17. Horizontal-scaling correction: the "100+ hours to 620" ceiling came from four broken run
    windows; single-process sustained ~70-77 accepts/h and 6 shards ~324/h (4.2×, quota-bound)
    — corrects `era-10`'s 150/h run-5 burst figure. (sessions-829d, 7afe)
18. The 736-solve blind QA campaign: 406/589 tasks shipped with a passing independent solve;
    the missed-assertion census found zero genuine task defects (87 prompt/seed-present, 14
    tool-contract constants, 2 derivable), setting 183 fair-but-unsolved tasks aside. (session-829d)
19. v11 final outcome and funnel: the data node never passed (~31 rounds); ~1,109 generated
    handoffs → 106 shipped vs the 620 target (415 gate-rejected with recorded reasons, 7
    round-culled, 620 never solved or gated). (sessions-7afe, 829d)
20. Steerable per-task workflow trials: a 12-task trial then a 50-parallel run accepting 30/50
    in 27m34s (task review passed only 16/67 generate invocations; 15 of 30 accepts carried
    0/0 guards). (session-7afe)
21. The v11 scorer/projection bug record: gmail assertions projected onto a nonexistent
    to_text column; row_absent evaluated the row selector alone, ignoring field/value;
    query-shaped tool results carry no success key. (session-c7ac)
22. The v6.5 run record: ~10K-row target on the v6 pipeline with a DeepSeek-V4.1-Flash-1017
    provider switch; gateway capability probe 10/10; the 1,024-in-flight launch killed (0
    usable tasks); concurrency-50 relaunch; throughput 95 → 287 passes/h; halted at ~6,101
    accepted tasks (~47% of the funnel target); remaining failure classes (~7%
    scenario-text-not-found, from_addr assertions, FK integrity errors in some seeds). (session-b3e0)

### → GOAL.md

1. Autoresearch loop-orchestration rulings: the Decide step is not a report-to-human
   checkpoint — never idle ("don't stop"); an hourly scheduled tick was armed as a backstop
   after watcher failures and deleted at terminal state so the loop would not invent work
   outside the locked goal; subagent-completion notifications replace sleep-polling. (sessions-99fc, beea)

### Also flagged — corrections to existing notes

- `experiment-register.md`: exp084's data mix — the register says 9 sources, the launch log
  loaded 8 (the ninth, the holdwin family, folded to 4 rows). (session-0b6e)
- `experiment-register.md`: #E075 stage-7 build — the register still shows it in-progress;
  final = 635 primary rows + 1,190 DB-profile instances (109.6M tokens), with the
  unstated-exemption pilot at 80% gold-recall. (session-0b6e)
- One stale status snapshot was dropped from this list: session-b3e0's opening review read the
  v11 data node as ESCALATEd at 11 rounds, which contradicts the 28-round FAIL recorded by the
  sessions actually working the node — trust `era-10` items 11-13 above.
