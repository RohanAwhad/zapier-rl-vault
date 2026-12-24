---
last_edited: 2026-12-24
---

# Recipes and gotchas

Transferable mechanics from the finance-RL project — LoRA RL of `Qwen/Qwen3.5-4B` with
prime-rl (GRPO) on synthetic AutomationBench-style tasks, evaluated on the real 100-task
AutomationBench Finance benchmark. Distilled from the era notes in `history/`; established
findings live in `findings.md`. Infrastructure is deliberately generic ("the 8×H100
training node", "the A100 eval node"); experiment ids in the text locate the source entry.
Each bullet is one mechanic or gotcha; the clause after "why:" is why it matters. All
single n=100 one-rollout numbers swing ±5-10 pts — they are context, not claims.

## Training mechanics

- **Launch from the framework clone, config by file.** Run training on a dedicated 8×H100
  node from the training framework's own clone, passing the repo config by file
  (`uv run --no-sync rl @ finance_env/rl.toml`), GPUs split 4-train/4-infer — why: dotted
  CLI flags for nested taskset fields (e.g. `dataset_path`) are silently ignored, so the
  config file is the only reliable input channel.

- **Never launch without `--no-sync`.** A plain `uv run` re-resolves the lockfile on every
  launch and hard-fails where a disaggregation transfer-engine dependency ships only
  newer-glibc wheels (single-node builds: drop the extra, skip that package, install the
  serving-router wheel separately); a stray workspace member in a dirty lockfile triggers
  the same re-resolve — why: the crash fires before training starts and reads as an
  environment bug rather than a launch-flag bug.

- **Mutate the config in place, per experiment.** `finance_env/rl.toml` is edited per
  experiment (model base, `dataset_path`, `max_steps`, run name) and the
  experiment-to-experiment diff *is* the experiment record, documented in `devlogs.md`;
  don't "fix" tuned values without checking why they are set — why: config copies drift and
  get lost, while a tracked in-place mutation plus its devlog entry is self-documenting
  provenance.

- **Sync the training node's repo clone before every launch.** The node keeps its own
  clone; pull, then verify the intended value in the orchestrator startup log — why: a
  stale clone silently runs the previous experiment's config (one run launched at
  `max_steps=95` instead of 300, caught only in the startup log).

- **Discover checkpoint paths, never hardcode them.** Checkpoints land under
  `outputs/<run>/<env>--<model>--<hash>/weights/step_N` with the hash changing every
  launch; `find` at runtime, set `[run] name` explicitly (the auto-name is unreadable), and
  exclude `*/lora_adapters` when listing steps — why: hardcoded paths silently point at a
  previous run's weights, and a nested adapter subdir matches as a bogus "step".

- **Checkpoint saves are non-atomic.** The top-level weights dir appears seconds before
  `lora_adapters/` is fully populated; wait and confirm the complete listing before eval
  or sync (the trainer also writes a bonus checkpoint at `max_steps` regardless of
  `[ckpt].interval`) — why: launching eval at first sight of the dir fails with a
  missing-file error or scores a half-written checkpoint.

- **Staged resume needs full checkpoints.** With `save_adapter_separately=true`,
  `weights/step_N` holds vanilla base weights plus a separate `lora_adapters/` dir —
  staging from it silently restarts from the base; the working route is
  `weights_only=false` plus resume from `<ckpt>/checkpoints/step_N` (`weights_only=true`
  saves skip optimizer/scheduler state, so "continuing" a weights-only run means a fresh
  adapter on merged weights) — why: an adapter-dropping resume invalidates the whole staged
  experiment while looking healthy.

- **Match train and eval token budgets.** A 1024-token training cap against a 24,576-token
  eval allowance truncated 57-81% of gradient-bearing rollouts and taught shorter
  reasoning (1,297 → 794 reasoning chars/turn); raising the cap to 8192 restored
  deliberation and was a confirmed +pass lever — why: the cap doesn't just save compute,
  it changes what the policy learns.

- **GRPO advantage = reward − group mean.** prime-rl does not std-normalize group
  advantages, so reward scale is step size: every shaped reward mode must stay in [0, 1]
  (partial credit, pass-bonus, guard gates; unit-tested 9/9) — why: an out-of-range reward
  silently changes the effective learning rate.

- **Oversample and go off-policy.** The async recipe (oversampling 4x, staleness 32,
  activation offloading off, `max_num_seqs` matched to the in-flight pool, seq_len 32768)
  ran ~4.8x faster per step than the synchronous recipe at the same 256-episode in-flight
  pool, because stragglers stopped blocking steps; the first steps are slow while the
  buffer fills — why: near-zero truncation at long context plus non-blocking steps, at no
  accuracy cost measured.

- **Pin the tool-call parser per model.** Qwen3.5 emits native XML tool calls:
  `tool_call_parser=qwen3_xml` (alias `qwen3_coder`); `hermes` silently drops every call —
  all rollouts become turns=1, reward 0.0, with no error anywhere; find valid names in
  vLLM's `ToolParserManager` registration table, not `--help` — why: a wrong parser
  produces a plausible-looking zero-reward run rather than a failure, and it gets
  copy-pasted into the next config.

- **Pin the attention backend.** `[trainer.model] attn` does not degrade gracefully:
  auto-selection can pick flash-attn-3 and hard-fail where only flash-attention-2 is
  installed (`attn = "flash_attention_2"`); pin the same framework commit across hosts
  too — why: the crash is host-dependent, so it reads as a node problem rather than a
  config problem.

- **Pin the renderer for local checkpoint bases.** `orchestrator.renderer = "auto"` is an
  exact-match lookup keyed by HF model id and refuses local directories — set the renderer
  explicitly whenever `[model].name` is a local path — why: every continued-finetuning run
  (base = a merged checkpoint) fails at launch otherwise.

- **Watch reward variance, not reward level.** Binary 0/1 reward against a near-ceiling
  policy collapses GRPO groups to zero advantage (grad-norm ≈ 0, "Train batch 0/8");
  "gradient-eligible" means partial-credit spread > 0 (479/520 rows had it), and dense
  partial credit only helps if the policy produces graded outcomes — why: every run here
  saturated training reward at 0.85-0.98 while the real benchmark stayed flat; reward is a
  sanity signal, the external eval decides.

- **Audit what the LoRA actually adapts.** Read the adapter-parameter log line: the
  default config adapted 21.2M params (q/k/v/o of the full-attention layers plus MLPs)
  while the 24 GatedDeltaNet layers (~1.0B params) stayed frozen in every prior run
  unnoticed; a bare `[trainer.model.lora]` section means framework defaults (rank 16,
  alpha 32), not the example configs' rank 8 — why: "LoRA r16" does not tell you which
  modules trained.

- **Own the whole process tree.** Framework processes are renamed at launch and SIGTERM to
  the launcher does not cascade; cancelling the local wrapper around a remote job kills
  neither; `pkill -f` patterns can match their own invoking shell — launch detached
  (`tmux new-session -d`, or `setsid nohup … < /dev/null`), kill by PID from a bracketed
  pattern, and verify GPUs are actually free (reservations are advisory; check holders and
  detected processes) before the next launch — why: orphaned ranks and serving processes
  silently eat GPUs and block or corrupt the next run.

## Eval mechanics

- **Nine-block protocol.** A nine-block = 9 rollouts of the 100-task benchmark (900
  rollouts per arm), both arms served in one process and evaluated sequentially; "primary
  + confirmation" = two independent nine-blocks — why: single-rollout noise (±5-10 pts)
  swamps real effects, and paired multi-rollout blocks resolve them (~75 min for 1,800
  rollouts; the eval CLI had always exposed `-r`, the pipeline just never used it).

- **Assign blocks by dispatch order.** File order = completion order (Spearman 1.00 with
  finish time), so turn-cap failures pile into late blocks and poison block-level deltas;
  assign blocks at dispatch time and decide on rollout-level (block-free) CIs — why:
  block-level deltas otherwise confound the treatment with completion-time effects.

- **Paired CIs.** Compare policies with paired block-level t intervals (nine blocks,
  t(0.975,8)) that cancel between-task difficulty variance; for aggregate deltas use a
  paired sign test on per-task partial credit, keeping McNemar on pass/fail as a secondary
  check — why: at n=100 only 2-9 tasks are discordant, so a pass/fail test certifies
  nothing even for a real 6-pt gain.

- **Single-run noise.** One rollout per task on n=100 swings ±5-10 pts (a 5-pt swing ≈ 5
  flipped rollouts); a same-checkpoint repeat spread 0.029 pc; a null slice read with flat
  pass/partial-credit is INCONCLUSIVE, not refuted — why: nearly every small delta in this
  regime is noise, so never treat single-eval point diffs as signal.

- **Eval variance components.** Measured here: within-run block sd 7-14 failed assertions
  per 100-task block, between-run sd ~2.5 for the same checkpoint — repeat evals add
  blocks, not new information; between-training-seed variance was never measured and
  remains the largest unquantified uncertainty — why: this tells you what another run can
  and cannot buy before you spend GPU on it.

- **The adapter's base must match the training base.** A LoRA delta is only meaningful
  against the exact base it was fit on — serving it on the vanilla base silently produces
  nonsense; merged-weight bases also need the preprocessor configs copied in from the base
  snapshot (the vision-capable model class fails `AutoProcessor` without them) — why:
  wrong-base serving yields fluent nonsense instead of an error.

- **Never serve a raw `weights/step_N` directory.** With `save_adapter_separately=true` it
  contains vanilla base weights plus a separate `lora_adapters/` dir, so serving it
  silently evaluates the base model; always serve base + LoRA modules and validate by
  reproducing a known checkpoint's recorded score (exp07 s210: recorded 19.0%/0.621,
  reproduced 19.0%/0.624) — why: exp026's first eval pass was exactly this bug and read as
  a training regression.

- **Sequential multi-LoRA serving.** One vLLM server serves the base snapshot plus every
  landed checkpoint as LoRA adapters, evaluated sequentially: `--enable-lora` together
  with `--max-lora-rank`, `--lora-modules` as one space-separated flag (repeated flags
  silently keep only the last), `ninja` on the serving venv's PATH (EngineCore's JIT does
  a bare-name lookup), and — for MoE-LoRA exports — the framework's patched inference
  entrypoint rather than plain `vllm serve`; a 4B model fits one GPU, so TP=2 only halves
  replica count; omit `--served-model-name` under the framework's inference+router combo
  (it registers the name one character at a time) — why: one server with adapter swapping
  is ~3x cheaper than per-checkpoint server boots and immune to wrong-base mistakes.

- **Cap generation in agentic evals.** Set `max_tokens` above the largest observed
  per-call output (24,576 vs 20,010 here) and cap client concurrency to what the server
  absorbs (a 1,024-request launch burst caused 504s on 4.4% of rollouts; 100-way
  starvation drove requests to ~37 tok/s each) — why: an unset cap plus a hard proxy read
  timeout masquerades as infrastructure failure (~97/100 gateway errors with zero generated
  turns) while actually measuring a degenerate policy.

- **Know the parser-swallow collapse signature.** A policy that stops closing tool-call
  blocks returns ~600 completion tokens with 0-char content and 0-char reasoning; the
  harness ends the episode after 1 turn and scores 0.0% — why: it looks like an eval
  outage until you compare completion-token counts against content+reasoning lengths
  instead of rewards.

- **Freeze and record the serving path; recalibrate on any change.** Record the sampler
  backend per eval (FlashInfer vs native draws are not bitwise comparable); match protocol
  and serving path against historical numbers (one baseline read ~0.05 pc apart under
  different protocols and paths); re-run a known checkpoint when eval hardware changes
  (A100 vs H100 on one checkpoint: −1.3 failed [−12.7, +10.0]); port fixes to every
  sibling eval script — why: a fix that reaches one script but not its twin silently forks
  protocol history.

- **Recompute metrics from raw traces.** Verify 100 distinct task ids, one trace per row,
  zero harness errors, and the requested adapter id; pass = `task_completed_correctly ==
  1.0`; never delete or trust a results dir without confirming its eval process has exited
  (a low row count is ambiguous between crashed and still-running) — why: driver summaries
  drift from traces, and deleting a live dir silently skips the rest of the batch.

## Data mechanics (synthetic data generation)

- **Gold-solve gate.** Every accepted task must be solved through the scorer's own path:
  re-gate with a cold strong-model gold solve (`partial_credit == 1.0`), exclude
  free-on-seed assertions (already passing in the initial world) from scoring, and make
  the scored artifact byte-identical to the shipped one — why: a task file pointing at the
  finished QA world with a drifted assertions file (15 vs 14) kept every check green while
  scoring the wrong thing.

- **When a downstream gate decides acceptance, the upstream producer must call that gate's
  own predicate.** Never a re-derivation or a hand-copied rule list — why: the copy goes
  stale the moment a rule is added, and the failure mode is candidates that "pass" while
  carrying findings.

- **Leak gates.** Dedup generated tasks against the real eval set (word-shingle Jaccard;
  measured max 0.051 against a 0.35 threshold over 1007×100 comparisons); audit
  answer-bearing reads with `sys.addaudithook` (it caught the world model's reference date
  leaking into 14/589 solver prompts); watch the harness's own defaults — `created_time`
  defaulting to `datetime.now()` leaked the eval host's clock, which the 4B adopted as
  "today" in 63% of date-task rollouts (GLM-5.3: 9%) — why: leaks inflate training signal
  and poison eval conclusions, and they hide in defaults rather than in data.

- **Cross-shard Jaccard dedup at merge.** Parallel generation shards need disjoint id
  ranges, and the merge must re-dedup across shards — each shard's dedup only sees its own
  output and per-worker RNGs are identically seeded across shards (empirical cross-shard
  near-dup rate 0.19-0.29%); restrict dedup clauses to distinctive names — why: skipping
  the merge dedup silently admits near-duplicates, while generic phrases ("operating
  account") silently dropped 46/620 valid mined rows.

- **Bite validation under the target policy.** A guard's bite is policy-dependent: a bite
  filter calibrated on an older checkpoint mis-ordered 14 of 18 candidates under the
  trained policy; measure bites with solver rollouts under the policy you will train, and
  keep only discriminative rows (verdict != too_easy AND bites ≥ max(1, ceil(runs/4)) AND
  bites < runs) — why: guards that never bite carry zero gradient, and always-broken
  guards are a constant penalty across the GRPO group (also zero gradient).

- **Mine supervision from the policy's own recorded rollouts.** Presence of a value in
  some-but-not-all recorded rollouts is itself the bite measurement: one free pass over
  training rollout dirs yielded 4,703 live guard candidates across 383 rows vs the 150
  shipped live guards; add gold-viability (the value must not appear in the row's gold)
  and shape/schema parity before use — why: supply and bite rate come from data already on
  disk instead of new GPU spend.

- **Solvability banding.** Keep only tasks the current solver passes 1-6 of 8 rollouts (a
  live GRPO advantage band); weak/strong early-exit gating is logically exact (one
  weak-model failure disproves "not too easy", one strong-model success disproves "not too
  hard"), so most candidates resolve in far fewer than 2n rollouts; when
  calibration-to-reference and size targets are jointly unsatisfiable (58% of a corpus
  read too_hard), ship the largest in-band set meeting every composition gate and record
  the deficit; a too_hard slice is still trainable when its rollouts carry live
  partial-credit variance (333/405 rows did) — why: un-banded easy data saturated training
  reward at ~1.0 with zero benchmark transfer, while band-calibrated data kept reward
  climbing with real spread.

- **Policy-aware re-banding curriculum.** At stage boundaries, re-band the pool by the
  policy's own pass rates: drop easy rows, add fresh harder rows, keep never-sampled
  ("unseen") rows whose difficulty the policy has not seen, and give the new pool a new
  data-source name (an unchanged name restores the old cursor — 852 rows went unsampled
  that way); mirror the orchestrator's progress state off-host — why: re-banded staging
  beat the unchanged-pool control twice, replicated (#E058/#E059), while the continue
  control collapsed by s325 (39% of rollouts at the turn cap) with training reward flat.

- **Deep-compare rendered tool schemas, not param names.** A names+required/optional gate
  missed 34 drifted params across 17 tools; render both sides through the same converter
  and diff the full JSON parameter schemas, mock docstrings included — why: mock tools
  drift from the eval-side real tools silently, and mock defaults change training
  semantics.

- **Assert only what tools can write.** Derive writable fields mechanically from tool
  source (regex-scan UPDATE/INSERT); ground communication outcomes at the template level
  (declare the channel in the template, not the prompt); model one real entity as one
  table (a spreadsheet IS a Drive file — duplicate-table modeling made 22/24 sheets tasks
  unsolvable) — why: ungrounded assertions create unsolvable tasks that no prompt patch
  fixes, only a schema fix.

- **Match train and eval verifiers.** Training's lenient guarded checks let RL write
  "Rejected" into excluded rows for free (2.3-5.3x more such writes than at eval) while
  summary-omission failures were 95% of dev failures but 0.8% of training rows; adopt the
  benchmark's bare checks and add the missing omission checks, validating every change by
  replaying gold trajectories through the real tools — why: RL exploits any verifier gap
  between train and eval.

- **Prompts are advisory.** LLM generators self-correct from conversational critique:
  mechanical validation plus tool-result feedback with ≤3 retries beat prompt-only rules
  every time (invalid structure 3/24 → 0/188 once a storage-model-derived field cheat
  sheet was shown alongside signatures); cap accumulated context pasted into prompts (a
  700+-entry used-values ledger deterministically exceeded the gateway's per-request
  limit) — why: programmatically mutilating generator output fights the model; the
  mechanical filter should be the final backstop only.

- **Vary surface forms.** Vary literal values via placeholder role-domains (statuses drawn
  from {SUBMITTED, AUTHORISED}) and vary prompt forms (question / request / instruction /
  complaint) — why: crutch values and constant forms transfer negatively (training rows
  whose evidence was always visibly named measurably narrowed the policy's exploration on
  the real benchmark).

- **Screen candidates with ~8 rollouts before admitting them.** A 1-rollout screen admits
  already-solved tasks (3 of 24 candidates passed 7-8/8); working rule: passes ≤6/8 AND
  mean partial credit > 0 — why: already-solved rows add zero advantage signal to the
  training mix.

## Methodological rules

- **Pre-register.** Lock acceptance criteria, precision targets, and the analysis plan
  before launch (exp030's non-inferiority gate; #E017's precision target: bucket
  half-width ≤ 8, achieved 5.53), and put transfer criteria on aggregate slice movement,
  never on synthetic-data identifiers — why: a criterion keyed to tokens that exist only
  in the training data is vacuous (it cannot fail), and post-hoc criteria manufacture
  findings.

- **Length-standardise before behavioral claims.** exp042's "first restraint-positive in
  five attempts" was a composition effect of shorter notification bodies (raw disclosure
  −8.13, CI [−1.50]; length-standardised ≈ nothing); standardise every A/B/disclosure
  comparison and run the confound check immediately after the primary readout, not after
  the celebration — why: brevity masquerades as behavior change.

- **Keep a dev/held-out split.** Failure analysis and candidate selection read a dev-50
  split; headlines come from all-100 plus a held-out-50 (stratified by negative-assertion
  presence × tool-count band); select checkpoints by a pre-specified dev rule — why: even
  optimizing directly on real benchmark data overfit its pool half at a 300-call budget
  (held-out 3/50 vs seed 8/50).

- **Confirmation runs.** Re-run peak checkpoints fresh before calling a record real:
  exp07's 21% "all-time high" read 15% on a rerun (pooled 18% at n=200; the robust peak
  was 19%), while step_210's 19% reproduced exactly — why: single reads flatter peaks (a
  final-checkpoint peak is suspicious-but-encouraging), and the correction costs one extra
  day.

- **Noise discipline.** Measure the same-config rerun floor first (≈7 failed assertions /
  ≈0.008 pc here) and refuse to read smaller deltas as signal; require construct-level
  effects to replicate in both blocks (two nine-blocks of one checkpoint differ ~5 pts);
  measure the baseline's own re-run spread before paying for search — the same seed prompt
  scored 0.4170 vs 0.5153 across two runs on the same 50 tasks — why: without a measured
  floor every delta looks like a discovery, and a 50-task × 1-rollout val cannot resolve
  the effects being optimized (use ≥100 val tasks and/or 2-3 rollouts per task).

- **Report paired counts, never raw deltas.** Paired regressed/improved/unchanged counts
  with a sign test; report per-task disagreement alongside aggregates (29-39/100 tasks
  churned while four configs sat in a 32-39% band) — why: aggregate stability masks
  task-level churn, so a few-point gap says nothing about which tasks flipped.

- **Investigate out-of-band results before reporting them.** A 58% pass against a 32-36%
  band demanded transcript forensics first, which found the agent reading grading
  assertions off disk; the fixed rerun read 39% — why: an implausible jump is a
  contamination signal, not a win, and retraction is costlier than verification.

- **Answer-key hygiene for full-tool agents.** An agent with shell/read access will find
  any predictably-named assertions file: write assertions to a random tempdir, load into
  memory, delete from disk, and serve tool config as a bare URL; then grep saved
  transcripts for assertion content in tool outputs — why: that grep found 15/100
  contaminated tasks that looked clean at the aggregate level.

- **Verify every derived number.** Recompute eval metrics from raw traces instead of
  trusting driver summaries; have a second model family audit judgment-stage arithmetic
  (one audit caught three ~50x power errors and CIs computed over the wrong task union);
  cross-check analyses against a second independent read — why: schema traps (an
  `excluded=True` assertion flag that means vacuous; trace ids that are rollout ids, not
  task ids) make paired analyses silently match nothing, and the error is invisible in
  plausible-looking output.
