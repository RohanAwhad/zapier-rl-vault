---
last_edited: 2026-12-24
era: 02 — RL pivot: prime-rl bring-up and the first Qwen3.5-4B LoRA lineages
source: devlogs.md lines 579-1238 (private repo), synced 2026-12-24
---

# Era 02: RL pivot — prime-rl bring-up and the first Qwen3.5-4B LoRA lineages

## Era summary

- Pivot from dataset generation to RL: LoRA-train `Qwen/Qwen3.5-4B` with prime-rl (GRPO) on the synthetic finance tasks, `limited_zapier`-style per-task named tools for both train and eval, judged on the real AutomationBench Finance Domain (100 native tasks). Training on the 8xH100 training node; checkpoint eval on a second shared GPU node while training ran.
- Built `finance_env` v1 — a real `verifiers.v1` Task/Taskset/Toolset wrapping AutomationBench (the orchestrator speaks only v1; no legacy bridge exists). Verified against the actual tool/rubric code: a live `xero_create_payment` call drove `partial_credit` 0.0 → 1.0. The real 100-task set exports to the same JSONL row schema with zero code changes (48 unique `zapier_tools`, all present in the 549-tool registry).
- Bring-up was dominated by integration traps: glibc-incompatible disagg dependencies, `uv run` re-sync, port coupling between inference server and orchestrator client, flash-attn auto-selection — and the most dangerous, a silent-zero tool-call parser mismatch (`hermes` vs Qwen3.5's native XML format).
- Established the framing baselines (untrained model, 3 rollouts/task): 50-task synthetic sample 0.8878 avg `partial_credit` / 80.7% pass; real 100-task benchmark 0.4481 / 12.3%. That gap defines the era: the synthetic set is Goldilocks-filtered solvable, the native tasks deliberately adversarial.
- First lineage (`finance_lora_3ep`, 5 steps on the 50-task sample) regressed on both eval sets (-29% relative on the real benchmark) while training truncation climbed to 30% — short-budget GRPO on a strong instruct prior can net-hurt.
- Scaled to the full 1007-task set: a 95-step / 7-checkpoint run, then a 300-step plain GRPO run (I-SDPO explored — paper plus a reproduction analyzed, reflector-based adaptation designed — but dropped before implementation), then the 32768-context run completing 300 steps with 20 checkpoints evaluated (later referenced as lineage exp02).
- Consistent result across lineages: training reward rises — saturating near 1.0 on the synthetic tasks in the 32768 run — but real-benchmark pass rate never escapes a 10-17% band; avg `partial_credit` drifts up (~0.36-0.46 → ~0.48-0.56) without crossing the full-pass threshold. Best checkpoints: 17.0% (step_45 of the 95-step run, step_210 of the 32768 run) ≈ 1.2-1.4x relative over the 12.3% baseline.
- Eval protocol hardened under throughput pressure: `-r 3` → `-r 1` from step_45 of the 95-step run onward (~3x cheaper; at n=100 a 5pp swing is ~5 flipped rollouts).
- Era ends on the generalization-gap reading — in-distribution gains don't reliably transfer to the adversarial native set at this budget — motivating the v2 hardened-set retrain (exp03) that opens the next era.

## Experiments

| id | change / dataset | result (with caveats) | verdict |
|---|---|---|---|
| baseline-50 (hermes) | untrained Qwen3.5-4B, 50-task sample, `tool_call_parser=hermes` | All 150 rollouts: turns=1, reward 0.0, zero errors — the model emitted real tool calls in Qwen3.5's native XML format; the JSON-based parser silently dropped them as plain text | Invalid measurement; parser must be `qwen3_xml` |
| baseline-50 | untrained Qwen3.5-4B, 50-task sample, `qwen3_xml`, `-r 3` (150 episodes) | avg `partial_credit` 0.8878, pass 80.7% (121/150); 35/50 tasks perfect on all 3 rollouts, 0/50 zero; 150/150 episodes ok | Strong out-of-box baseline; limited headroom on the training distribution |
| baseline-ab100 | untrained Qwen3.5-4B, real 100-task AutomationBench Finance Domain, `-r 3` (300 episodes) | avg `partial_credit` 0.4481, pass 12.3% (37/300); 300/300 ok | The informative baseline: the real benchmark is far harder than the synthetic sample |
| finance_lora_3ep | LoRA default recipe (r=16, alpha=32.0, dropout=0.0), GRPO, 50-task sample, batch 256 / group 8 (32 tasks/step), `max_steps=5` = 3.2 epochs (1,280 trajectories) | 50-task: 0.8609 / 79.3% (119/150); 100-task: 0.3174 / 9.0% (27/300); both `-r 3`; -3% / -29% relative vs baseline; 900/900 eval episodes ok; training truncation 1.2% → 30.1% | Slight regression on both sets; 5 gradient steps is too few to net-improve an 80.7% prior |
| finance_lora_1000_3ep | full 1007-task set, 3 epochs → `max_steps=95`, checkpoint every 15 (7 checkpoints) | Real 100-task: best step_45 17.0% / 0.463, final step_95 15.0% / 0.433 vs baseline 12.3% / 0.448; `-r 3` for baseline/step_15/step_30, `-r 1` after; 95 steps at 0% errors; 50-task sample pass climbed 80.7 → 83.3 → 82.7 → 84.0% (through step_60) | ~1.2-1.4x relative gain over baseline, non-monotonic; individual `-r 1` deltas within noise |
| finance_lora_1000_300steps | plain GRPO extended to `max_steps=300` (~9.5 epochs), fresh run (weights-only checkpoints are not resumable); I-SDPO dropped pre-implementation | Real 100-task, `-r 1`, steps 15/30/45/60/75/105: 11.0 / 12.0 / 14.0 / 16.0 / 13.0 / 13.0% pass; peak step_60 16.0% / 0.464; training healthier than the 95-step run (truncation 0-9.4%, reward 0.75-0.90) | No monotonic real-benchmark trend (superseded: stopped at step_109 in favor of the 32768-context run) |
| finance_lora_1000_32768 (exp02) | seq_len 4096 → 32768, batch 64 (8 tasks x 8 rollouts), oversampling_factor=4 (256 in-flight episodes), max_off_policy_steps=32, ac_offloading off, vLLM max_num_seqs=256; 300 steps, 20 checkpoints | Real 100-task, `-r 1`: pass stuck in a 10-17% band at every checkpoint; best step_210 17.0% / 0.515, final step_300 11.0% / 0.465; avg `partial_credit` drifted ~0.36-0.46 → ~0.48-0.56; training reward saturated near 1.0 on the synthetic tasks; steps ~25-45s (~3x faster than the 4096 config) | Mastered the synthetic distribution without transfer to full passes (next era's exp03 trains a fresh adapter from its step_300 on the v2 hardened 103-task set) |

## Durable learnings & gotchas

**Tool-call parsing:**

- Qwen3.5 emits tool calls in a native XML-tag format (same renderer family as GLM/MiniMax). vLLM's `tool_call_parser` must be `qwen3_xml` (alias `qwen3_coder`); `hermes` silently drops the calls — every rollout becomes plain text with turns=1, reward 0.0, and no error anywhere. Parser choice is per-model; never copy it from a reference config. Find valid names in vLLM's `ToolParserManager` registration table (`tool_parsers/__init__.py`), not via `--help`.
- The same wrong parser was later copy-pasted into the training config; caught only because the eval failure was remembered. Audit every config against the actual model before launch.

**Serving trained checkpoints:**

- Qwen3.5 resolves to `Qwen3_5ForConditionalGeneration` (vision-capable); prime-rl's checkpoint export writes only text-model files, so vLLM's `AutoProcessor` fails on a merged checkpoint ("Can't load image processor"). Fix: copy `preprocessor_config.json` / `video_preprocessor_config.json` from the base snapshot, resolving symlinks. Serving-time only — unrelated to the weights.
- prime-rl's `inference` + vllm-router combo mis-registers `--served-model-name` one character at a time; don't set it — the served name defaults to the model-path string, and eval's `-m` must match that. Plain `vllm serve` handles the flag fine.
- Multi-LoRA serving: `--lora-modules` takes one space-separated flag; repeated flags silently keep only the last adapter.
- A merged RL checkpoint is a static HF-format dir — eval serving needs only vLLM (pinned to prime-rl's version, 0.26.0), not the training stack.

**prime-rl protocol:**

- `verifiers.v1` and `verifiers.legacy` are fully independent trees with no bridge; prime-rl's orchestrator speaks only v1. Porting a legacy `vf.StatefulToolEnv` environment means writing a real v1 Task/Taskset/Toolset: register only each task's own named tools, hide environment-only kwargs from the model-visible signature (`inspect.Signature.replace` + a stamped `__signature__`), inject the live per-rollout state at call time, and re-run the rubric after every call so a training reward of 1.0 means exactly what an eval pass means.
- The taskset `id` string must equal the importable module name exactly (the loader does `import <normalized-id>`).
- There is no "epochs" field — only `max_steps`. A finite taskset is materialized once and cycled with seed=epoch reshuffles; unique prompts/step = batch_size/group_size, so `max_steps = ceil(epochs x tasks / unique_per_step)`.
- A bare `[trainer.model.lora]` section means the framework `LoRAConfig` defaults apply (rank=16, alpha=32.0, dropout=0, targets q/k/v/o, gate/up/down, experts, fc1/fc2_latent_proj) — not the rank=8 of the shipped example configs, which are per-example tuned.
- `max_turns` lives on the generic agent config, not on the taskset.
- `[trainer.model] attn` does not degrade gracefully: it can auto-select flash-attn-3 and hard-fail when only FA2 is installed. Set `attn = "flash_attention_2"` explicitly.
- Inference-server port and the orchestrator client's `base_url` must be set to match — the mismatch fails fast with a loud error (good). Custom nested taskset fields (e.g. `dataset_path`) reach config only via `@ file.toml`; dotted CLI flags are silently ignored, and one example README's `--args` flag does not exist in this build.
- `weights_only=true` checkpoint saves skip optimizer/scheduler state — there is nothing to `--resume` from; extending a run means a fresh run from the base.
- Checkpoint paths embed a per-launch hash (`outputs/<run>/<env>--<model>--<hash>/weights/stepN`); the hash changes every invocation — discover with `find`, never hardcode.
- `uv run` without `--no-sync` re-resolves dependencies on every launch. The `disagg` extra pulls `mooncake-transfer-engine` (manylinux_2_35+ wheels only), which fails on older glibc; for single-node, drop the extra, pass `--no-install-package mooncake-transfer-engine`, and install the standalone vllm-router wheel separately. A stray workspace member in a dirty lockfile triggers the same re-resolve.

**Operations & measurement:**

- Cancelling the local wrapper around a remote long-running command does not kill the remote process tree — vLLM servers and trainer ranks survive. Verify from a fresh remote check (`pgrep` / `nvidia-smi`) before assuming GPUs are free; SIGTERM to the top-level launcher does not tear down spawned ranks.
- A training node with its own repo clone silently runs stale config — pull before every launch and verify the intended value in the orchestrator startup log (once ran `max_steps=95` instead of 300).
- A remote 504 that looks like a proxy timeout can be a network-level block: the server's own access log showed zero incoming requests. Diagnose from the server side, not the client error.
- Eval output dirs hash the client base-url into their name — changing how the server is reached creates a new results subdir, and the old one gets misread as stale (once looked like `ok: 0/150` for several confusing minutes).
- `-r 1` (one rollout/task, n=100): a 5pp pass-rate swing is ~5 flipped rollouts — never treat single-eval point diffs as signal. `-r 3` (300 rollouts) cost 20-30+ min per checkpoint on a single GPU replica and became the pacing bottleneck vs training's ~35-40 min/checkpoint cadence; the cut to `-r 1` trades ~3x cost for precision.
- `num_infer_gpus=2` with `tensor_parallel_size=1` yields two independent data-parallel inference replicas — for a 4B model that fits on one GPU, replicas beat TP, which only adds communication overhead.
- Memorable nulls: (a) 5-step GRPO on a strong instruct prior net-regressed both eval sets while truncation climbed to 30%; (b) the 32768 run saturated training reward near 1.0 on the synthetic set yet real-benchmark pass rate never left the 10-17% band — in-distribution mastery does not imply benchmark transfer.

## Key numbers

- Untrained baselines (`-r 3`, `qwen3_xml`, `max_turns=25`, per-task named tools):
  - 50-task synthetic sample: avg `partial_credit` 0.8878; pass 80.7% (121/150); 35/50 tasks perfect on all 3 rollouts; 0/50 zero; 150/150 episodes ok.
  - Real 100-task AutomationBench Finance Domain: avg `partial_credit` 0.4481; pass 12.3% (37/300); 300/300 ok.
  - The 80.7% vs 12.3% pass gap between sample and real set is the era's central measurement fact.
- `finance_lora_3ep` (5 steps) vs baseline, both `-r 3`: sample 0.8609 / 79.3% (119/150) vs 0.8878 / 80.7%; real 0.3174 / 9.0% (27/300) vs 0.4481 / 12.3%. Training: reward 0.68-0.82, truncation 1.2% → 30.1%, 0% errors; final merged checkpoint ~8.6GB, LoRA adapters 82MB.
- `finance_lora_1000_3ep` (95 steps, 1007 tasks, 7 checkpoints), real 100-task benchmark (training: reward settled 0.6-0.75/step, 0% errors across all 95 steps):

| checkpoint | pass% | avg partial_credit | rollouts/task |
|---|---|---|---|
| untrained | 12.3% | 0.448 | 3 |
| step_15 | 13.3% | 0.402 | 3 |
| step_30 | 13.0% | 0.419 | 3 |
| step_45 | 17.0% | 0.463 | 1 |
| step_60 | 12.0% | 0.412 | 1 |
| step_75 | 11.0% | 0.384 | 1 |
| step_90 | 12.0% | 0.433 | 1 |
| step_95 (final) | 15.0% | 0.433 | 1 |

  50-task sample pass through step_60: 80.7% → 83.3% → 82.7% → 84.0% → 78.0% (step_45/step_60 at `-r 1`); sample evals dropped after step_60.

- `finance_lora_1000_300steps` (4096 ctx, stopped at step_109; steps 15-105 evaluated), real 100-task, `-r 1`:

| checkpoint | pass% | avg partial_credit |
|---|---|---|
| step_15 | 11.0% | 0.407 |
| step_30 | 12.0% | 0.413 |
| step_45 | 14.0% | 0.451 |
| step_60 | 16.0% | 0.464 |
| step_75 | 13.0% | 0.408 |
| step_105 | 13.0% | 0.403 |

  Training health: truncation 0-9.4% through step ~82, reward 0.75-0.90.

- `finance_lora_1000_32768` (exp02; seq_len 32768, batch 64 = 8 tasks x 8 rollouts, oversampling_factor=4 → 256 in-flight episodes, max_off_policy_steps=32; ~25-45s/step ≈ 3x the 4096 config), real 100-task, `-r 1`, all 20 checkpoints:

| checkpoint | pass% | avg partial_credit |
|---|---|---|
| untrained | 12.3% | 0.448 |
| step_15 | 13.0% | 0.427 |
| step_30 | 13.0% | 0.429 |
| step_45 | 10.0% | 0.358 |
| step_60 | 11.0% | 0.379 |
| step_75 | 12.0% | 0.456 |
| step_90 | 13.0% | 0.461 |
| step_105 | 11.0% | 0.430 |
| step_120 | 12.0% | 0.444 |
| step_135 | 14.0% | 0.493 |
| step_150 | 11.0% | 0.505 |
| step_165 | 14.0% | 0.525 |
| step_180 | 15.0% | 0.510 |
| step_195 | 11.0% | 0.492 |
| step_210 | 17.0% | 0.515 |
| step_225 | 10.0% | 0.521 |
| step_240 | 14.0% | 0.512 |
| step_255 | 15.0% | 0.530 |
| step_270 | 11.0% | 0.559 |
| step_285 | 12.0% | 0.483 |
| step_300 (final) | 11.0% | 0.465 |

  Pass rate never leaves the 10-17% band (best step_210 17.0%; final step_300 11.0%) while avg `partial_credit` drifts from ~0.36-0.46 (steps ≤120) to ~0.48-0.56 (step 135+) and training reward saturates near 1.0 on the synthetic tasks. Evaluated via the multi-LoRA flow: one vLLM server (TP=2 over two GPUs) serving the base model plus all checkpoints as adapters.

- Measurement caveats applying to every number above: `-r 1` = one rollout per task (n=100), so a 5pp swing ≈ 5 flipped rollouts — checkpoint-to-checkpoint deltas of a few points are not signal; the `-r 3` numbers (both baselines; step_15/step_30 of the 95-step run) are the more precise ones. All evals: `max_turns=25`, per-task named tools, zero infra errors verified via traces.
