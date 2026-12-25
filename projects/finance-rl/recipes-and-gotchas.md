---
last_edited: 2026-12-25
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

- **Merge LoRA deltas in FP32 before staging from merged weights.** Merging a small RL
  LoRA delta into BF16 base weights silently loses most of it (median weight change ~1.5%
  of one rounding step; ~2/3 of the update norm), and vLLM serves the adapter unmerged, so
  eval numbers never test the merge; staged runs from merged weights need an FP32 merge
  plus a merged-vs-adapter-served parity check before launch — why: a staged run from a
  BF16 merge silently trains from a nearly-untrained base while looking like a healthy
  resume.

- **SFT export needs explicit checkpoint config.** prime-rl SFT with the default
  checkpoint config (`output_dir` unset) hangs writing the final trainer checkpoint and
  never exports the servable adapter — a silent no-op despite the log; set `output_dir`
  and `weights_only=true` — why: the run "completes" green with nothing servable on disk
  and no error to chase.

- **Match train and eval token budgets.** A 1024-token training cap against a 24,576-token
  eval allowance truncated 57-81% of gradient-bearing rollouts and taught shorter
  reasoning (1,297 → 794 reasoning chars/turn); raising the cap to 8192 restored
  deliberation and was a confirmed +pass lever — why: the cap doesn't just save compute,
  it changes what the policy learns.

- **GRPO advantage = reward − group mean.** prime-rl does not std-normalize group
  advantages, so reward scale is step size: every shaped reward mode must stay in [0, 1]
  (partial credit, pass-bonus, guard gates; unit-tested 9/9) — why: an out-of-range reward
  silently changes the effective learning rate.

- **Read the trainer's source before pre-registering a debiasing "fix".** The stage-8
  "Dr. GRPO-style debiasing" candidate (removed from the project README when stage 8
  was re-scoped) turned out to be already implemented in prime-rl: token-level global
  loss normalization, full
  loss-masking of tool-return tokens, a DPPO probability-diff trust region (not PPO clip),
  and filtering — not resampling — zero-advantage groups, on top of the un-normalized
  advantages above — why: the stage was cancelled before any spend and the earlier
  std-normalization premise, with its Dark-Room cancellation reading, was withdrawn; a
  source read is cheaper than a wasted training arm.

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
  detected processes) before the next launch; prove "reserved but idle" with forensics, not
  assertions — GPU power-band sampling (idle 116-127 W vs 400-700 W loaded), serving-counter
  deltas, request history — and the recourse is asking the holder to release, never
  reclaiming unilaterally — why: orphaned ranks and serving processes silently eat GPUs and
  block or corrupt the next run, and a wrong unilateral reclaim destroys someone else's
  live work.

## verl port traps (0.9.1) (session audit 2026-12-24)

From the framework-parity port (exp028/exp029), later closed as a dead end for this
recipe — porting traps, not standing practice.

- **Pinned-config traps.** Generated configs omit keys the runtime treats as mandatory
  (`rollout.name`, `log_prob_micro_batch_size_per_gpu` — stock nulls abort
  `validate_config`); `save_lora_only` needs the `+` append form to be read;
  `lora_dropout` does not exist on the FSDP+PEFT path (PEFT's default 0.0 applies); the
  stock actor lr is 1e-6 — the 1e-5 in generated configs is the critic's — why: every one
  of these fails silently or trains flat (exp028's stock-lr run sat at noise vs the
  matched base) instead of erroring at launch.

- **Budget verl checkpoint disk up front.** Full-weight checkpoints measure ~20 GB/step
  (~2.5× the plan) plus ~8.6 GB per LoRA export; a 200 GB pre-flight disk floor still held
  with ~2x margin — why: disk exhaustion kills the run after the compute is spent, and it
  surfaces steps later, unattributably.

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

## Trace & replay mechanics (session audit 2026-12-24)

- **Replay recorded tool calls for per-assertion results.** RL eval traces carry
  transcripts but no per-assertion results (`trace.info` holds partial credit only);
  replaying the recorded calls onto the seed WorldStates and re-running the upstream rubric
  reproduced the recorded partial credit exactly (100/100 tasks, 2,264 calls) — why: it is
  the standing path from an eval trace to assertion-level failure analysis without
  re-running the policy.

- **Empty success is not data.** Bogus spreadsheet ids return `success:true` with `rows:[]`
  and empty-filter finders return `found:false`; id-guessing loops burned 8-20+ turns in
  ~half of failing tasks — why: success-shaped empty responses read as progress while the
  rollout is stuck, and they inflate "tool worked" counts in failure tallies.

- **Rendered transcripts strip the simulated clock.** Transcript exports omit
  `initial_state.meta.current_time` (the simulated "today" and ground truth for every
  date-sensitive task); recover it from raw traces matched on task name — no real-set task
  prompt contains a date — why: date-dependent assertions cannot be re-scored from the
  rendered transcript alone, and the omission is invisible until it bites.

- **Replay trailing final-turn tool calls without comparing results.** Trailing calls in
  max_turns rollouts execute server-side but leave no result rows (29 calls here); skipping
  them breaks a task whose trailing send decides it — why: the recorded score depends on
  side effects the transcript never shows, so replay must execute them and only skip the
  result comparison.

- **Classify replay divergences before acting on them.** uuid/timestamp-only mismatches
  are benign (668 here); the ones that matter are MCP-layer coercion (`cells:"{}"` → `{}`)
  and pydantic `extra='ignore'` (unknown kwargs don't fail a call, so a recorded "error"
  can replay as success) — why: silent coercions shift the failure accounting between
  recorded and replayed runs.

- **The rubric's `body_contains` is boundary-guarded with comma normalization.** '3,000'
  cannot match inside '$23,000', '5.00' not inside '105.00', but '100' matches inside
  '+$100' — why: substring presence in a body misleads failure attribution, and any
  re-derived checker must reproduce the exact matcher or failures get misclassified.

## Data mechanics (synthetic data generation)

- **Gold-solve gate.** Every accepted task must be solved through the scorer's own path:
  re-gate with a cold strong-model gold solve (`partial_credit == 1.0`), exclude
  free-on-seed assertions (already passing in the initial world) from scoring, make the
  scored artifact byte-identical to the shipped one, and replay every shipped gold
  trajectory call-by-call through the real tools — the gold-replay gate caught 22 erroring
  calls (21 worksheet titles passed where ids were required) that score-level checks left
  invisible for ~20 rounds; 106/106 clean after — why: a task file pointing at the
  finished QA world with a drifted assertions file (15 vs 14) kept every check green while
  scoring the wrong thing, and erroring gold calls coexist with a passing final score.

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

## SDG pipeline engineering (session audit 2026-12-24)

- **SDG-mode design rulings.** Input is always a user-provided spec/API doc (never an
  invented tool list); Postgres is a hard requirement (schema-per-rollout on the running
  server); every gate is a fresh subagent; a 10-round reloop budget before human
  escalation — why: grounding, reviewer independence, and bounded reloop cost are design
  decisions the mode does not get for free.

- **Calibrate generator targets to the real tool space.** 5-12 tools/task (median 8), 1-4
  write tools (median 2), apps/task exactly 3-5; restore the read spine (sheets-by-id
  0.95, gmail-by-id 0.60, slack-channel-messages 0.22); the real slack_find_message grant
  rate is 2% — why: synthetic grant distributions that ignore the real ones train a
  distorted tool model.

- **The OAI tool-schema export's `required` lists ALL properties.** The real optionality
  rule is anyOf-null plus a default, resolved from the benchmark's own source — why:
  honoring the export's required list makes every parameter mandatory and silently breaks
  mock fidelity.

- **Keep the finder miss contract.** Not-found must return the benchmark's exact
  `{success:true, found:false, results:[]}` envelope; writer tools fail loudly with an
  error key and write nothing — why: making not-found an error teaches a false tool model
  at train time.

- **Apply the benchmark's model defaults on SQL NULL.** NULL ≠ ''; mock reads must apply
  the pydantic model defaults (0/18 xero invoices carry amount_paid in real seeds) — why:
  a NULL-balance refusal made real task 4057 unsolvable, so mock read semantics decide
  benchmark solvability.

- **FK validation must test what tools write, not only what seeds load.**
  slack_messages.channel_id (64 dangling rows across 40 real states) and
  quickbooks_payments.customer_id (stores a vendor id) were dropped with evidence — why:
  a seed-loadable FK still rejects tool-written rows and blocks valid task solutions.

- **Never let an embedded NUL raise out of a mock tool.** U+0000 renders into a subprocess
  argument before execution; refuse with a bare error payload (a 435-probe hostile sweep
  returned 197 byte-identical error payloads, 0 raises) — why: hostile input must degrade
  to a clean tool error, not crash the environment the policy trains in.

- **Dedup candidate-vs-candidate within a generation batch, not only vs the real set.**
  Normalize entity numbers/ids/dates/amounts out of the prompt; reject on repeated
  scenario_id or normalized-prompt similarity ≥0.92 — why: near-duplicate scenarios inside
  one batch dilute the corpus the same way cross-shard near-dups do.

- **World-model acceptance must be proven, not asserted.** Determinism =
  rebuild-and-compare content hashes (a `DEFAULT now()` world fails); refuse zero-table
  worlds as "deterministic" — why: an asserted-but-nondeterministic world silently breaks
  replay and gold-solve reproducibility.

- **Reject booleans in numeric evidence fields.** JSON evidence carrying
  `partial_credit: true` passes numeric validation (True == 1.0); validators must
  explicitly reject booleans — why: forged evidence otherwise passes the gate as a
  perfect score.

- **"All plugin names resolve" is not "the preset loads."** Plugins can declare required
  config fields with no default; validate each plugin's own config schema, nested child
  rows included — why: an unloadable preset fails at runtime with no install-time signal.

- **Band/bite-eval artifacts have no resume.** Both are rewritten whole on each
  invocation, so a mid-run crash loses the entire pass (520×8 or 688×8 rollouts) — why:
  schedule them as single reliable windows or checkpoint outside the artifact.

- **Confirm the previous writer has stopped before dispatching a fixer to the same
  files.** A concurrent builder/fixer pair corrupted the candidate ledger; deliver fixes
  from an isolated copy with a patch list — why: concurrent writers to one ledger corrupt
  it silently, and the corruption reads as reviewer disagreement.

- **spec/ node-0 intake: frozen input plus the decision record.** Schema export +
  INTAKE.md + provenance README; INTAKE carries rules and pointers only, never
  transcribed counts; port INTAKE.md by targeted diff, not rewrite — why: transcribed
  counts go stale, and a rewritten intake silently drops the decisions reviewers check
  artifacts against.

- **Fork mechanics: relocatable code, non-transferable verdicts.** Passed node code is
  relocatable (run dir resolved as parent.parent; 33/33 files sha256-matched; the
  980-line schema regen byte-identical), but node PASS verdicts do not transfer — review
  chain hashes bind to the source ledger, so a copied run starts every node at round 0;
  exclude failed-run debris (scratch dirs, solve dirs, backups, repair scripts) when
  forking — why: inherited artifacts are provenance, not review credit, and debris
  re-fails the fresh run.

- **After a forced stop, enumerate the footprint before undoing anything.** The killed
  pilot left 0 candidates, 0 accepts, an empty trial schema, and no processes — why:
  undoing more than was done (or less) corrupts the run state you are trying to preserve.

- **Reject-handling playbook.** A `--keep world,request` stage reloop, a spare-scenario
  swap, and an assertions_too_many_guards reproduction rule — why: named reject responses
  beat ad-hoc retries and keep reject reasons interpretable.

- **SDG CLI failure modes.** generate without --slot fails at argparse before any LLM
  call (no spend wasted); the scaffold refuses an existing run; knobs can be copied
  programmatically from a prior run's ledger — why: know which failures are free
  pre-flight checks and which are real defects before debugging.

- **Delegation guardrails for generation subagents.** No writes to the source run, no
  edits to inherited nodes, task ids only from the generator, plus a run log and per-task
  table (id, tools, assertions, guards, reward, turns) — why: an unconstrained writer can
  silently corrupt inherited frozen nodes and the ledger.

## Review-loop governance (session audit 2026-12-24)

- **Freeze before verify.** sha256-manifest the artifact and edit nothing while the
  verifier runs (two rounds caught the tree moving underneath them); with no builder
  report, the lead runs the full mandated suite; the freeze manifest is lead-written and
  written last — why: a verification pass against a moving tree certifies nothing.

- **Adversarial execution finds control bugs self-reported suites miss.** A dead
  human-approval path, a vacuity PASS recorded without the initial-schema flag, and
  run-cache read-modify-write races under parallel recorders — why: control code needs
  adversarial probing, not just green suites.

- **Know the honest limits of a local gate ledger.** Files are unsigned (rewriting rounds
  or cache is undetectable), verify binds to whatever it is pointed at, "fresh subagent"
  is a typed string, the budget is data — the real control is the human reading the round
  files — why: a ledger PASS attests less than it appears to, so design for what it cannot
  attest.

- **The recurring data-gate defect class: a check testing a token, a spelling, or a
  self-reported field instead of the property.** Demand-detector cues must cover all
  separator spellings (em dash, period, newline, bullets), and a VALUE check must test
  the value — why: every demonstrated reward hack traced back to exactly this
  substitution.

- **Derive each check's domain from the property; fail ineligible subjects loudly.** Nine
  consecutive rounds fixed the named instance and reintroduced the same defect one level
  up; property-derived check domains are the countermeasure that held — why:
  instance-level fixes churn without converging.

- **Guard violability and exemption proofs.** A row_absent guard with a selector needs a
  row-creating tool (19 dead guards found); exemption evidence must be re-executed and
  tied to the row's own exclusion by surface, changed value, and entity (25/25 held
  after) — why: unviolable guards and forgeable exemptions pass review while measuring
  nothing.

- **Self-quoting guards punish compliant solves for wording.** A guard whose needle is
  the prompt's own phrase scored an honest solve 0.0 while a reworded identical solve
  scored 1.0 (7 shipped rows; fix: world-reading instruments or proven exemptions) —
  why: the guard grades phrasing, not the property, and penalizes the compliant policy.

- **Extend a spent review budget only via the human-approved flag.** Never by editing the
  BUDGET constant — the budget is a control the policed party could otherwise edit —
  why: a budget the builder can raise is not a budget.

- **Derive probe values from the scorer's own tolerance.** The shared scorer's numeric
  equality carries a ±0.01 tolerance, so a forbidden write one cent off a pinned value
  fails nothing (billing the excluded item at 1199.99 against a pinned 1200 scored equal
  in two shipped tasks) — why: probe values outside the tolerance the scorer actually
  applies pass gates they should fail.

## Generation-run operations (session audit 2026-12-24)

- **Provider-switch mechanics.** A message/tool-call shim between API formats (retries
  with backoff, per-call metrics log) that keeps the caller's signatures identical;
  per-stage model overrides via environment; a hard concurrency semaphore verified to
  hold exactly 50 in-flight (only network calls hold a slot) — why: the pipeline survives
  a mid-run provider change without code surgery or a restart.

- **Managed-gateway capacity is a plateau, not a knob.** Throughput saturates at ~25-30
  req/s from concurrency 256 (extra in-flight only queues; max useful concurrency ~512);
  no client-side priority knobs exist (body, service-tier, and header variants all within
  noise) — prioritize by pipeline stage instead — why: past the knee, concurrency buys
  queue depth, not throughput, so stage ordering is the only real lever.

- **Classify transport errors before counting them.** 502/503/504, ConnectError,
  ReadTimeout, and RemoteProtocolError are transport-class — retry with jittered backoff,
  never count them as failed tasks; 400/401/422 fail fast; 429 throttles — why: counting
  transport blips as task failures poisons accept-rate and reject-cause signals mid-run.

- **Deploy validator and prompt fixes mid-run.** Blob-assertion RCA: a validator hole
  (field-name check skipped whenever an assertion carried a row selector, letting
  invented field names through) plus an authoring-prompt fix, deployed via a lossless
  resume-restart; pass rate 48% → 82% in the first post-fix window — why: a run's accept
  rate is engineerable live; abandoning the run is rarely required.

- **Watch for churn-thread death.** Template-churn threads die silently when a batch
  can't hit 10/10 near-dup-validated templates; the tell is a flat passed-count with live
  shards; fix with an adaptive batch + retry — why: the run looks healthy while one stage
  has quietly stopped producing.

- **Resume-restart must preserve churn state.** Skip-existing dirs preserve accepted
  tasks (1,809 survived a restart unchanged); --resume preserves churned template pools
  (re-slicing the template file would destroy them); require two consecutive zero-shard
  readings before an auto-merge fires — why: a naive restart discards churned pools, and
  a transient zero can trigger a premature merge.

- **Launch watchers detached and verify survival from an independent session.** A watcher
  died silently at launch while stale logs made it look alive; de-duplicate racing
  instances; monitor via scheduled checks with an explicit decision tree — why: stale
  logs are indistinguishable from live ones until you look from outside.

- **Treat persistent 429 "token budget exhausted" as fatal.** Stop the run and write a
  marker instead of retrying for hours; zero-cost response headers can mask a hard
  per-key token budget — why: one run ended there after 341,813 calls / 7.45B tokens
  with ~6,101 accepted tasks on disk; hours of retrying bought nothing.

- **Parallel-generation infra limits.** Postgres max_connections=100 puts practical width
  at ~50-60 workers; a 64 MB container shared-memory default kills parallel queries (it
  felled an earlier run at ~900 schemas); ~300-wide is the practical maximum for a
  600-parallel run (600-wide needs a container restart and more RAM) — why: width plans
  above these limits fail late, mid-run.

- **Generation cost model.** ~1-3 generate attempts at ~60-90 s plus one ~60 s solve per
  accepted task — 5 accepts ≈ 30-50 min — why: size run windows and quota from measured
  per-accept cost, not raw task counts.

## Methodological rules

- **Pre-register.** Lock acceptance criteria, precision targets, and the analysis plan
  before launch (exp030's non-inferiority gate; #E017's precision target: bucket
  half-width ≤ 8, achieved 5.53), and put transfer criteria on aggregate slice movement,
  never on synthetic-data identifiers — why: a criterion keyed to tokens that exist only
  in the training data is vacuous (it cannot fail), and post-hoc criteria manufacture
  findings.

- **Gate criteria must quote evidence a real producer emits.** Map every quoted
  log/metric string in gate and exit criteria to a producer, or mark it NO PRODUCER,
  before launch — why: a gate watching a string nothing emits is vacuous the same way —
  it cannot fail, so its PASS certifies nothing.

- **Judge post-completion log noise on the run's exit status, not a signature allowlist.**
  rc==0 is authoritative for the post-anchor region; the completion anchor is
  end-of-training evidence; count log lines on `\n` only (universal-newline mode splits
  progress-bar carriage returns and flips verdicts) — why: log-signature gates return
  wrong verdicts on real runs, and the wrong verdict is silent.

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

- **Recheck load-bearing delegated claims.** Independently verify every load-bearing
  subagent claim (one recheck found two real errors); run reward-hack simulations through
  the real tool functions (raw dict insertion bypasses model validation and scores 0);
  audit both `from` and `from_` field spellings — why: plausible-sounding delegated
  analysis fails the same silent ways derived numbers do.

- **Rest failure-analysis conclusions on objective per-assertion classifications, not
  essay mode shares.** The "over-disclosure improved" reading was a wash on guard-break
  counts — why: mode shares are subjective summaries; the assertion-level classification
  is the measurement.

- **Run diagnosis essays under a fixed protocol.** Diagnosis-only (no fixes or
  recommendations), six exact headers in order, machine-extractable mode bullets, one
  shared instruction file read by every batch — why: essays across many batches stay
  comparable and machine-parseable only under a shared, fixed format.
