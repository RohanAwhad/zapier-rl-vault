---
last_edited: 2026-12-24
era: 03 — Dataset hardening (v2→v4, exp03–exp06)
source: devlogs.md lines 1239-1913 (private repo), synced 2026-12-24
---

# Era 03: Dataset hardening (v2→v4, exp03–exp06)

## Era summary

- **Trigger:** exp02 had mastered its synthetic v1 training distribution (training reward saturated ~1.0, `solved_some` collapsed 60%→21%) without transfer to the real 100-task eval. Era hypothesis: training data too easy → harden it. Hardening = keep only tasks the current solver checkpoint passes 1–6 of 8 rollouts (a live GRPO advantage band), applying 9 hardening directives to 430 v1 easy-seed tasks via the `rl_dataset_gen` pipeline.
- **exp03 (v2, 103 tasks):** fresh LoRA on exp02's final checkpoint (step_300), 10 epochs. Reward climbed 0.62→0.83 without saturating (v2 tasks: ~34% mean solve-rate vs ~100% for v1), and the final checkpoint matched exp02's best real-eval pass rate (17.0%) in 130 steps instead of 210.
- **exp04 (v2.1, 104 tasks):** regenerated the hardened set with exp02's *best* checkpoint (step_210, 17.0%/0.515) as solver, removing the "band calibrated for a different checkpoint" confound. Early spike to 18.0% at step_26, then flat 10–13%; stopped early at ~step 243/260 (per user) as unproductive.
- **exp05 (v3, 1046 tasks):** ~10x scale-up via 4 parallel single-GPU solver replicas + 4 pipeline shards (~2.4x wall-clock speedup). step_255 hit a new all-time best 19.0% pass / 0.548 partial credit — landed *after* training reward saturated; run mean (12.7%) ≈ exp02's (12.5%).
- **exp06 (v4, 1049 tasks):** iterated the same loop from exp05's best checkpoint (step_255). Regressed on every metric (best 16.0%, mean 10.9%) — evidence that dataset iteration alone, without real-eval feedback, has diminishing returns; plausibly because hardening against a checkpoint that already solves the synthetic distribution drifts the accepted tasks away from the real eval's difficulty spread.
- **Established:** the training-reward-vs-real-eval disconnect is the most reliable pattern in the project (every run's reward saturates at 0.85–0.98 while pass% stays flat/noisy); avg partial_credit is the more sensitive trend signal; single-run n=100 pass% swings inside a ~10–19% noise band, so the 17→17→18→19% ceiling progression across exp02–05 is not statistically distinguishable.
- **Eval infrastructure was hardened by repeated incidents** — deleted and misread in-flight results dirs, batch scripts that orphan their serving stack on mid-run failure, non-atomic checkpoint saves racing eval launch, zombie long-lived remote sessions — each leaving a concrete rule (see gotchas).
- **Era ends** with the cross-experiment comparison (exp02–06): dataset hardening alone raised the real-eval ceiling only marginally and within noise; the bottleneck is elsewhere (task/tool diversity, eval-set difficulty, or model capacity). The async/off-policy training config is established as ~4.8x faster per step than the synchronous one.

## Experiments

All real-eval numbers: 100-task AutomationBench, single-run protocol (`-r 1`, one rollout per task, n=100) — pass% swings inside a ~10–19% noise band; see Key numbers.

| id | change / dataset | result (with caveats) | verdict |
|---|---|---|---|
| exp03 (`finance-lora-exp03-v2-103-10ep`) | v2 hardened set: 103 tasks, 1–6/8 solver band vs exp02 step_300 (~34% mean solve-rate); fresh LoRA on step_300 merged weights (weights-only ckpts make true resume impossible); 10 epochs = 130 steps, ckpt+eval every epoch | Final step_130: 17.0% / 0.500 partial credit — ties exp02's best (step_210) at 130 vs 210 steps; pass% noisy in the 12–17% band all run (n=100, single-run); partial credit climbs steadily 0.400→0.500 with the final epoch the run's best; reward 0.62→0.83 mean per epoch, never saturated (final epoch min 0.632 / max 0.972). (17.0% later surpassed: 18.0% exp04, 19.0% exp05) | Hardened data avoided exp02's reward-saturation / signal-collapse; same peak in ~40% of the steps |
| exp04 (`finance-lora-exp04-v2.1-104-20ep-step210`) | v2.1 hardened set: regenerated with step_210 as solver (572 generated → 104 accepted, 18.2%; 175 too_hard / 25 too_easy / 46 duplicate / 7 invalid / 9 gen_error; 2414 solver rollouts, 27.5 min; accept ≈ v2's 18.8% off step_300); fresh LoRA on step_210; 20 epochs planned = 260 steps | Peak step_26: 18.0% / 0.442 (all-time best at the time; later surpassed by exp05's 19.0%); otherwise flat/noisy 10–13% over the 8 evaluated epochs (n=100, single-run); reward saturating (epoch means 0.629→0.839 by epoch 4, step rewards 0.86–0.97 by ~step 220; `zero_advantage/mean` 0.225, 0.212, 0.335 over epochs 1–3). **Stopped early at ~step 243/260** — epochs 9–20 never evaluated | One early spike, no sustained trend; killed as unproductive |
| exp05 (`finance-lora-exp05-v3-1000plus-3ep-step210`) | v3 set: 1046 tasks (4 parallel single-GPU solver replicas + 4 pipeline shards, 260 target each → 1048 raw, 2 cross-shard near-dups dropped; 111 min vs ~4.4h single-replica estimate); train step_210, 3 epochs = 393 steps, ckpt every 15 steps; first run logged to the self-hosted W&B server | Best step_255: **19.0% / 0.548** — all-time best pass% and near-best partial credit (exp02 step_270: 0.559), landed in the second half of the run, well past reward saturation (0.92–0.96 by step ~190); mean over 27 ckpts 12.7% / 0.470 (exp02's 20-ckpt mean: 12.5%); final step_393 15.0% / 0.536 (final ≠ best); all n=100, single-run | Strongest single data point that more/harder data helps even after reward saturates |
| exp06 (`finance-lora-exp06-v4-1000plus-3ep-step255`) | v4 set: 1049 tasks, same 4-way parallel method with exp05 step_255 as solver (1052 raw, 3 near-dups dropped, 105.4 min); train step_255, 3 epochs = 396 steps | Best step_150: 16.0% / 0.474 (best on both metrics simultaneously); mean 10.9% / 0.415 over 27 ckpts — both below exp05; first four ckpts dipped to 11/10/6/5% before recovering; reward saturated hard (0.73→0.94); all n=100, single-run. Candidate causes: n=100 noise; band-calibration against a checkpoint that already solves the synthetic distribution (accepted "hard" tasks less representative of real-eval difficulty); diminishing returns to dataset iteration alone | Did NOT extend the exp02→05 trend; dataset iteration alone stopped paying |
| async-config comparison (retrospective; exp02-era 4096-seq vs 32768-seq runs, v1 dataset, same hardware) | Sync config: batch 256, staleness 8, oversampling off, seq_len 4096. Async config: batch 64, oversampling 4x, staleness 32, ac_offloading off, `max_num_seqs` 256, seq_len 32768; same 256-episode in-flight pool in both | Async run: ~32.8 s/step vs sync ~2.64 min/step (~4.8x faster); its best ckpt (step_210, 17.0%) landed ~44 min sooner than the sync run's best (step_60, 16.0%) despite 3.5x more steps; near-zero truncation at 32768 plus stragglers not blocking steps are the drivers, not raw compute | Async/off-policy + long context window adopted for all exp03+ runs |

## Durable learnings & gotchas

**Serving & parsers**

- `orchestrator.renderer = "auto"` cannot resolve a local checkpoint path: the renderer map is an exact-match lookup keyed by HF model-id string, and prime-rl correctly *refuses* to silently fall back to `DefaultRenderer`. Pin the renderer name explicitly whenever `[model].name` is a local directory (exp03).
- A LoRA delta is only meaningful relative to the exact base it was fit against: serving exp03's adapters (trained on exp02 step_300 merged weights) on the vanilla base silently produces nonsense. Eval scripts must take the serving base as a parameter, not hardcode it (exp03).
- RL checkpoint export writes only text-model files, but Qwen3.5 resolves to a vision-capable `Qwen3_5ForConditionalGeneration` that needs `preprocessor_config.json` / `video_preprocessor_config.json` to construct `AutoProcessor`. Copy both (`cp -L`) from the base snapshot before serving any merged checkpoint — recurred on step_300, step_210, and step_255 (exp03–exp06).
- Serving a checkpoint through prime-rl `inference` + `vllm-router`: **omit `--vllm.served-model-name`** — passing it makes the router register the name one character at a time (v2's solver ended up registered under the single-character id `"q"`). Let the name default to the weights-path string and pass that same string as `--solver-model` (exp04).
- "Continuing" training is impossible from weights-only checkpoints (no optimizer/scheduler state): a fresh LoRA adapter on top of the merged weights is the only feasible continuation (exp03).
- A 4B model fits on a single serving GPU — TP=2 is unnecessary and would halve the replica count for parallel generation (exp05).

**Dataset generation**

- Band-calibrated hard data keeps the GRPO signal alive: with the 1–6/8 solver band, exp03's reward climbed 0.62→0.83 over 130 steps with real spread preserved (final epoch min 0.632 / max 0.972), vs exp02's saturation to ~0.98 and `solved_some` collapse 60%→21% (exp03).
- The hardening pipeline's accept rate is stable across solver checkpoints (18.8% for v2 off step_300, 18.2% for v2.1 off step_210) — the 9 directives calibrate difficulty similarly for nearby checkpoints (exp04).
- Easy-seed mining generalizes across checkpoints: the 430 hardening inputs (task indices with ≥5 samples and 100% pass rate, aggregated across *all* of exp02's rollout logs, not one checkpoint) are valid hardening inputs regardless of which checkpoint does the solving (exp04).
- Parallel shard generation needs disjoint id ranges per shard (`--start-id` flag) plus a **cross-shard Jaccard dedup at merge**: each shard's `DuplicateChecker` only sees its own accepted output, and per-worker RNGs are identically seeded across shards (`random.Random(1000 + worker_id)`). Empirically the generator model's (Claude Sonnet) sampling temperature supplies enough variance — only 0.19% (v3) / 0.29% (v4) cross-shard near-duplicates by word-shingle Jaccard (n=3, threshold 0.35) (exp05, exp06).
- 4-way parallel generation scales sub-linearly (~2.4x wall-clock for 4x solver compute): the pipeline is solver-rollout-latency-bound per shard, and generation-side API concurrency is shared/rate-limited across shards (exp05).
- The AutomationBench "missing `.get()` fallback" assertion-handler bug is systemic, not isolated: 9 distinct assertion types threw across v2→v4 generation runs — KeyErrors in `wave_invoice_status_equals`, `slack_user_status_equals`, `salesforce_campaign_member_exists`, `salesforce_task_exists_with_field`, `salesforce_task_not_exists_with_field`, `gmail_draft_reply_exists`(+`_with_body_contains`), plus an `AttributeError` in `airtable_record_exists`. All non-fatal: caught and scored as failed rollouts (~1.2% of rollouts in v2.1). Rule: after every generation run, verify accepted tasks carry the well-formed shape for affected assertion types — 0 affected in v2.1 (104 tasks), v3 (48 occurrences checked), v4 (68 checked) (exp04–exp06).

**Training mechanics**

- Steps/epoch = ceil(num_tasks / (batch_size/group_size)): 64/8 = 8 tasks/step theoretical, 8.6 measured from exp02 rollout logs (exp03).
- The trainer saves a bonus checkpoint at `max_steps` regardless of `[ckpt].interval` — exp05 landed 26 interval checkpoints + step_393 = 27 eval points (exp05).
- The async/off-policy recipe (oversampling 4x, staleness 32, ac_offloading off, `max_num_seqs` matched to the in-flight pool, seq_len 32768) is ~4.8x faster per step than the synchronous recipe; stragglers (long tool-call chains, slow tasks) stop blocking steps (retrospective comparison).
- Killing a prime-rl run by its original command line matches nothing — processes are renamed at launch (`PRIME-RL::Launcher/Inference/Orchestrator/Trainer`, `torchrun`, toolset workers) and SIGTERM to the launcher PID doesn't cascade within ~8s; a broad `pkill -9 -f "PRIME-RL::"` + toolset + torchrun sweep is required (exp04).

**Eval protocol & methodology**

- Single-run evals (`-r 1`, n=100) swing inside a ~10–19% band: a handful of flipped outcomes moves any checkpoint several points, so best-checkpoint differences of 17 vs 18 vs 19% across experiments are not statistically distinguishable. Never treat single-eval point diffs as signal (exp05 cross-experiment comparison).
- The training-reward-vs-real-eval disconnect is the most reliable pattern across all four runs: reward climbs smoothly and saturates (0.85–0.98) while pass% stays flat/noisy throughout. avg partial_credit drifts up over each run's lifetime (exp02 ~0.36→0.56, exp03 ~0.40→0.50, exp05 ~0.42→0.54) even when pass% doesn't move — the more sensitive signal to optimize and watch (exp03, exp05).
- **Never delete or trust a results dir without confirming its eval process has exited.** A low `traces.jsonl` row count is ambiguous between "crashed" and "still running": deleting a live dir killed an entire `set -euo pipefail` eval batch (6 later checkpoints silently skipped, serving stack orphaned) — exp04; *reading* one mid-run reported pass=2% vs the final 12% (37/100 rows at read time) — exp06. Check `wc -l == 100` or the process table first.
- Batch eval scripts create all result dirs upfront and clean up only after the last line: any mid-run failure orphans the serving stack (server + adapter copies). Recovery: kill the orphans and re-invoke — the script auto-discovers completed steps via the `traces.jsonl` check and redoes only the missing ones (exp04, exp06).
- Checkpoint saves are non-atomic: the top-level weights dir appears seconds before `lora_adapters/` is populated, and launching eval/rsync at first sight fails with "No such file or directory". Wait ~15s and confirm the full file listing (exp06).
- Long foreground remote sessions can go zombie with no error: the remote process dies, the local wrapper hangs on a half-open connection (~45+ min silent stall; detection: remote `ps` empty while the local job still says "running"). Use remote-session keepalives (`ServerAliveInterval`/`ServerAliveCountMax`) for any batch job >30 min (exp06).
- `nohup ... & disown` inside a single non-interactive remote command still hangs the client: nohup doesn't detach stdin, so the session stays open until all inherited file descriptors close. Add `< /dev/null` up front (exp04).
- Orphaned serving processes from earlier phases silently eat GPUs and can block a full-width launch; attribute processes via `nvidia-smi --query-compute-apps` + GPU-uuid cross-reference before assuming they belong to someone else (exp03).
- Verify wall-clock claims against log timestamps, not mental elapsed-time tracking across overlapping sleep/check calls: a "35–40 min" eval turned out to be a normal 6m14s once double-checked (`date -u` against the eval's own log); the earlier truncation-rate theory was retracted (exp05).
- Retrospective W&B bulk backfill of a large pre-existing run-log backlog (~128MB per run dir, accumulated from ~15s-interval live pushes) can stall server-side (connections closed mid-transfer) even while live logging to the same server works fine — two distinct failure modes, don't conflate them (exp04).

## Key numbers

All pass% = real 100-task AutomationBench, single-run protocol (`-r 1`, one rollout/task, n=100; noise band ~10–19%, no CIs computed). The switch from three-rollout to single-run eval happened at the end of era 02 to keep eval pacing with training. (Later eras re-measured under a nine-rollout protocol with substantially higher absolute numbers — not directly comparable; see the project README.)

**Cross-experiment comparison (best checkpoint each):**

| exp | dataset | base | best pass% | best ckpt | mean pass% (ckpts) | status |
|---|---|---|---|---|---|---|
| 02 | v1, 1007 tasks | Qwen3.5-4B | 17.0% | step_210/300 | 12.5% (20) | complete |
| 03 | v2, 103 tasks | exp02 step_300 | 17.0% | step_130/130 (final) | 13.8% (10) | complete |
| 04 | v2.1, 104 tasks | exp02 step_210 | 18.0% | step_26/260 | 12.5% (8 evaluated) | stopped early |
| 05 | v3, 1046 tasks | exp02 step_210 | **19.0%** | step_255/393 | 12.7% (27) | complete |
| 06 | v4, 1049 tasks | exp05 step_255 | 16.0% | step_150/396 | 10.9% (27) | complete |

- Era-best: exp05 step_255 at **19.0% / 0.548** (exp02 step_270 holds best partial credit at 0.559). Final ≠ best in exp02 (step_300: 11.0% vs step_210: 17.0%), exp05, and exp06; exp03 is the exception (its final checkpoint was its best).
- Run means barely move across a 10x larger, harder training set: 12.7% (exp05, v3) vs 12.5% (exp02, v1); iterated hardening (exp06) regresses to 10.9%.
- avg partial_credit drift per run: exp02 ~0.36→0.56; exp03 0.400→0.500 (final epoch = run's best); exp05 ~0.42→0.54. Run means: 0.470 (exp05), 0.415 (exp06).
- exp03 reward means per epoch (10 epochs): 0.620, 0.597, 0.632, 0.716, 0.705, 0.766, 0.829, 0.774, 0.815, 0.825 — no saturation; exp04/05/06 saturate (0.86–0.97 by ~step 220; 0.92–0.96 by ~step 190; 0.73→0.94).
- Generation economics: v2.1 572→104 accepted (18.2%, 2414 solver rollouts, 27.5 min); v3 1048 raw→1046 after cross-shard dedup (111 min, ~2.4x speedup vs ~4.4h single-replica estimate); v4 1052→1049 (105.4 min). Cross-shard near-dup rate: 0.19% (v3), 0.29% (v4).
- v2 task difficulty: ~34% mean solve-rate by the step_300 solver vs ~100% for the 430 v1 easy-seeds it was hardened from.
- Async-config throughput: ~32.8 s/step (32768-seq run; 210 steps, 114.7 min to its best ckpt) vs ~2.64 min/step (4096-seq run; 60 steps, 158.6 min) — ~4.8x per-step, best ckpt ~44 min sooner despite 3.5x more steps.
