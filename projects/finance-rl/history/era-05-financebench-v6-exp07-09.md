---
last_edited: 2026-12-24
era: 05 — finance_bench assertion engine, v6 dataset, exp07 & exp09
source: devlogs.md lines 2510-2956 (private repo), synced 2026-12-24
---

# Era 05: finance_bench assertion engine, v6, exp07 & exp09

## Era summary

- Built **finance_bench**, a standalone training bench copied/modified from AutomationBench (MIT, attribution kept) instead of patching the vendored copy; real eval stays on the untouched upstream 100-task Finance set for cross-experiment comparability. Its flat-world `check_db_assertion` scorer (eval_one.py:134) scores all 6354 DB assertions natively — zero translation/mapping loss.
- **v6 dataset** (2026-08-24 plan): pulled_tasks grew 543 → 790 tasks (397 templates, all gold-final-state-verified through the v3 operator-intern band); exported to **620 rows** after dropping 148 all-free + 22 NL-only tasks. Reward = DB assertions only (3396 NL claims dropped from this run; the v3 judge remains the reference if NL reward returns). System prompt kept verbatim; mock tool schemas must match upstream ALL_TOOLS exactly (exporter gate).
- Pre-launch bug-hunt remediation (2026-09-02) fixed the port before any training: schema gate upgraded to full rendered-schema parity (34 drifted params across 17 tools), dict-subset `equals` KeyError, silently-skipped gates, 48 empty mock docstrings. Gates re-passed: 620/620 gold-state sweep at partial_credit=1.0.
- **exp07** (2026-09-03, from-scratch Qwen3.5-4B, v6, 234 steps = 3 epochs, trained 12:23→22:11): best mean across 16 checkpoints of any experiment — **13.6% pass / 0.520 avg_pc** — and the only run whose training reward (0.39 → ~0.6) visibly tracked real-eval gains instead of saturating decoupled. From-scratch on v6 beat the continued-finetuning lineage (exp04–06).
- Confirmation reruns (2026-09-04): step_210's 19% reproduced exactly; step_234's 21% "all-time high" was partly noise (15% on a fresh rerun; pooled 18% at n=200). Robust peak: **19% pass / ~0.60 avg_pc** — exp05-level pass% with clearly higher avg_pc (0.60 vs 0.55). Best Qwen of its time.
- **exp08** launched 2026-09-04 18:42 (base = exp07 step_234 merged weights, v6, 468 steps = 6 more epochs); no results within this slice.
- **exp09** launched 2026-09-10 03:01 on a separate 8×A100-SXM4-80GB node (the 8×H100 training node was fully occupied by another user and the reachable H100 cluster had no free capacity): from-scratch Qwen3.5-4B, v6, **3900 steps = 50 epochs**, ckpt every 78. A100 is ~3–4× slower per step than H100 (ETA 20–40 days).
- exp09 epochs 1–9 evaluated (2026-09-16, n=100, `-r 1`): avg_pc climbed 0.469 → ~0.64–0.66 while passes stayed in the 11–19 band with no trend — partial-credit gains durable, pass% inconclusive at single-run noise.
- Routing diagnosis (2026-09-17): 95.1% of step time waiting for batches; engine 0 at 95% KV / 553 cumulative preemptions vs engine 1 at 21% / 0. Cause: prime-rl's default `consistent_hash` router pins `X-data-parallel-rank`, overriding vLLM's native DP load balancing.
- Live fix without restart: a metrics-aware proxy re-picks the rank from queue gauges (score = 4×waiting + running); queues converged 205/0 → 72/76 with training advancing and zero engine errors. Canonical `finance_env/rl.toml` now sets `[inference] router = "None"`. Era ends with exp09 at ~step 762/3900; GEPA/exp10 opens the next era.

## Experiments

| id | change / dataset | result (with caveats) | verdict |
|---|---|---|---|
| exp07 | **From-scratch** Qwen3.5-4B on finance_bench **v6** (620 tasks, DB-assertion-only reward, schema-parity mocks), 234 steps = 3 epochs @ 78, LoRA, ckpt every 15 | 4-step smoke first: reward 0.391, 0 errored groups, realistic rollouts (mean 10.5k tokens, 12.5 turns, 70% truncated) — finance_bench verified end-to-end. Real 100-task set, n=100, `-r 1`, 16/16 ckpts on the vanilla base snapshot 851bf6e8: mean **13.6% pass / 0.520 avg_pc** (best mean of any experiment); best single-run step_234 21.0%/0.605, step_210 19.0%/0.621. Late ckpts climb (16/19/21% at 180/210/234) where every prior run plateaued/decayed. ±5–10pt single-run noise at n=100. | Best Qwen of its time; from-scratch on v6 beat continued finetuning. The 21% peak was corrected to 19% by the confirmation rerun below (later eras surpassed it entirely — see `projects/finance-rl/README.md`). |
| exp07-confirm | Fresh n=100 reruns of the two late checkpoints | step_210: 19.0%/0.592 (run1 19.0%/0.621) — reproduced exactly; pooled n=200 **19.0%** (38/200). step_234: 15.0%/0.602 (run1 21.0%/0.605); pooled **18.0%** (36/200). avg_pc ~0.60 stable across runs and checkpoints. | step_234's 21% ATH was partly noise; robust read ~18–19% pass / ~0.60 avg_pc. |
| exp08 | Continue from exp07 step_234 merged weights (preprocessor configs copied in from the HF snapshot), v6, 468 steps = 6 more epochs | Launched 2026-09-04 18:42, ETA ~20–27h; no eval results in this slice. | Pending at slice end. |
| exp09 | **From-scratch** Qwen3.5-4B, v6, **3900 steps = 50 epochs** @ 78, ckpt every 78 (50 total), seq_len 32768, batch 64, group 8, 6 train / 2 infer, on the A100 node (~3–4× slower/step than the H100 node) | Epochs 1–9 (steps 78–702), real 100-task set, n=100, `-r 1`: passes 14/19/13/18/13/19/16/11/15 — no trend; avg_pc 0.469 → 0.64–0.66 plateau (best 0.659 @ epoch 6). Epoch 9 served on a spare reservation with vLLM's native sampler (`VLLM_USE_FLASHINFER_SAMPLER=0`) — draws not bitwise comparable to epochs 1–8. Training at ~step 762/3900 at slice end. | Partial-credit gain durable through 9/50 epochs; pass% flat within single-run noise — no ceiling established, run continues. |
| exp09-routing-fix | Live serving intervention at ~step 760: metrics-aware DP proxy (`finance_env/scripts/native_dp_proxy.py --route-by-metrics`) in front of the existing backend, no restart | Header-removal-only shim was a null result: >600 requests traversed it, queues unchanged (~180 vs 0). Metrics-aware cutover 2026-09-17 15:15 UTC: queues **205/0 → 72/76**, running 58/50, KV 95%/93%; 6 consecutive 10s samples within the 20% queue-score gap; training advanced 761 → 762 with engine error counters at zero. | Restored balance, not a proven long-run throughput gain; `router = "None"` now canonical for future launches. |

## Durable learnings & gotchas

- **Deep-compare rendered tool schemas, not param names.** A gate checking only names + required/optional missed 34 drifted params across 17 tools (type/nullability drift, missing sort enums, str-vs-bool flags, default mismatches). Fix pattern: render BOTH sides through FastMCP `Tool.from_function` (strip hidden context params, resolve string annotations first) and diff the full JSON parameter schemas, exit 1 on any diff. Mock *defaults* matter too — created-row training semantics must match the eval-side real tools.
- **`from __future__ import annotations` breaks FastMCP registration of wrapped tools** — string `Literal`/`Any` annotations eval against the wrapper's namespace and NameError. Resolve via `typing.get_type_hints` in the wrapping layer.
- **Subset-`equals` assertions must not index the stored dict.** `{k: parsed[k] for k in value}` KeyErrors mid-rollout when a stored JSON dict lacks a key (55 dict-valued equals assertions in v6). Compare over keys present; a missing key is a non-match, not a crash.
- **Mocks need the real tools' docstrings.** 48 empty mock descriptions vs rich eval-side ones; injected each counterpart's `__doc__` byte-identically and verified zero empty/mismatched rendered descriptions over the 42-tool union.
- **Validation gates must fail loudly** — a gate that prints SKIPPED and exits 0 is a silent coverage hole; exit 1 unless `--allow-skip`.
- **Flat checkpoint layouts break naive step discovery.** `outputs/<run>/weights/step_*` plus `find -maxdepth 3` matches each `step_*/lora_adapters` subdir as a "step" (a nested layout had hidden this). Exclude `*/lora_adapters` or pass explicit step lists. Set `[run] name` in the RL config — the auto-name `<env>--<model>--<hash>` makes results unreadable.
- **Single n=100 `-r 1` evals swing ±5–10pt.** exp07's final-checkpoint record read 15% on a fresh rerun; step_210's 19% reproduced exactly. Confirmation-rerun peak checkpoints before calling a record real; a final-checkpoint peak is suspicious-but-encouraging (noise tail vs genuine continued learning).
- **Recompute eval metrics from raw traces**: verify 100 distinct task IDs, one trace per row, no harness errors, and the requested adapter model id; pass = `task_completed_correctly == 1.0`, avg_pc = mean `rewards.partial_credit.score`. Don't trust driver summaries.
- **Serve LoRA adapters on their exact training base.** Merged-weights bases need the preprocessor configs copied in from the HF snapshot plus base/served-name overrides; from-scratch runs (exp07, exp09) used the vanilla Qwen3.5-4B snapshot 851bf6e8 throughout.
- **prime-rl's default inference router overrides vLLM's native DP balancing.** `consistent_hash` over `x-session-id` injects `X-data-parallel-rank`, bypassing vLLM's engine selection (`DPLBAsyncMPClient`, score = 4×waiting + running, ~100ms coordinator updates). Symptom: one engine at 95% KV / hundreds queued / all preemptions while its twin idles. **Absence of preemption log lines ≠ zero preemptions** — read the cumulative counters.
- **Live router repair without restart.** The supervised router's watchdog SIGTERMs inference on exit and `weights_only` checkpoints preclude true resume, so fixes must preserve process identity: a forwarding proxy that rewrites the rank header while requests drain. Header *removal* alone did not rebalance; re-picking the rank from live queue gauges (cached snapshot + local reservations/tie rotation against burst herding) did. Cold-start fix for future launches: `[inference] router = "None"`.
- **Token growth dominates long-run step time.** Output tokens/attempt grew 5.1k → 12.4k and trajectory tokens 11.9k → 31.6k over ~700 steps; late steps averaged 23.89 min with 95.1% batch-wait (67.9s fwd/bwd). Capacity-plan for trajectory growth, not just step count.
- **Record the sampler backend per eval.** Epoch 9 was served with vLLM's native sampler where epochs 1–8 used FlashInfer — draws are not bitwise comparable across the switch.
- **Environment bring-up gotchas.** Newer glibc (2.39) removes the mooncake-wheel `uv sync` failure seen on the older H100 image; plain `uv sync` omits flash-attn (`--extra flash-attn`) and the `vllm-router` binary (lives in the `disagg` optional extra — installing the router wheel alone avoids the heavy deep-ep/nixl build; prime-rl's inference always spawns it, so its absence is a hard crash). Pin the same prime-rl commit across hosts (d8f3d01, v0.8.1.dev33). Git submodules using authenticated (git@-style) remote URLs fail on keyless hosts — rewrite to https via `insteadOf`.
- **Long-run ops.** Adapter-only broadcasts are ~82M/step (rolling) vs ~8.6G merged checkpoints (50 epochs ≈ 430G) — the trainer's checkpoint `output_dir` override exists to route heavy checkpoints to a separate volume; `weights_only=true` ⇒ no true train-resume. Launch long runs via a detached script (inline backgrounding silently failed to start one). First steps are slow while the oversampling buffer fills (smoke: step 1 20m49s → step 4 2m20s), and "inference not reached" warnings in the first ~5 min are benign cudagraph-capture boot.
- **Data-level residue.** 7 un-disambiguated `is_true`/`is_false` assertions in v6 (no row disambiguator; e.g. an `emailed` check against a 14-invoice seed) are satisfiable against the wrong entity — weak credit assignment inherited from the generator; exporter-side repair/drop if it bites.

## Key numbers

All real-eval numbers: upstream AutomationBench Finance 100-task set, n=100, `-r 1` (one rollout per task) unless noted; pass = `task_completed_correctly == 1.0`, avg_pc = mean partial credit. Single-run swing ±5–10pt.

- **v6 dataset**: 790 pulled tasks (397 templates) → 620 rows (148 all-free + 22 NL-only dropped); 6354 DB assertions (equals/contains/is_true/is_false), 3396 NL claims (dropped from reward); 42-tool union across 9 apps (xero/sheets/slack/qb/drive/wave/airtable/gmail/salesforce).
- **Untrained baseline** (vanilla Qwen3.5-4B): 12.3% pass / 0.448 avg_pc (300 episodes).
- **exp07**: mean over 16 ckpts **13.6% pass / 0.520 avg_pc** — best mean of any experiment. Robust peak **19% / ~0.60 avg_pc** (step_210, pooled 38/200); the single-run 21% (step_234) was not confirmed. Training reward 0.391 (step-4 smoke) → 0.598 @ step 153 → ~0.6+ at end.
- exp07 checkpoint sweep (n=100, `-r 1`):

| ckpt | pass% | avg_pc | ckpt | pass% | avg_pc |
|---|---|---|---|---|---|
| 15 | 7.0 | 0.389 | 135 | 10.0 | 0.524 |
| 30 | 14.0 | 0.429 | 150 | 16.0 | 0.553 |
| 45 | 12.0 | 0.401 | 165 | 12.0 | 0.558 |
| 60 | 10.0 | 0.438 | 180 | 16.0 | 0.594 |
| 75 | 15.0 | 0.460 | 195 | 13.0 | 0.592 |
| 90 | 12.0 | 0.465 | 210 | 19.0 | 0.621 |
| 105 | 16.0 | 0.560 | 225 | 14.0 | 0.589 |
| 120 | 11.0 | 0.536 | 234 | 21.0* | 0.605 |

\* step_234's 21% read 15% on a fresh rerun (pooled 18%, n=200); the confirmed peak is 19% (step_210). Later eras surpassed this peak entirely.

- Cross-experiment context (best checkpoint each, same protocol; mean over that run's evaluated checkpoints):

| exp | dataset | base | best pass% | mean pass% | mean avg_pc |
|---|---|---|---|---|---|
| 02 | v1, 1007 tasks | Qwen3.5-4B | 17.0 (step_210/300) | 12.5 | ~0.47 |
| 03 | v2, 103 tasks | exp02 step_300 | 17.0 (step_130) | 13.8 | ~0.5 |
| 04 | v2.1, 104 tasks | exp02 step_210 | 18.0 (step_26/260) | 12.5 | — (stopped early) |
| 05 | v3, 1046 tasks | exp02 step_210 | 19.0 (step_255/393) | 12.7 | 0.470 |
| 06 | v4, 1049 tasks | exp05 step_255 | 16.0 (step_150/396) | 10.9 | 0.415 |
| **07** | **v6, 620 tasks** | **Qwen3.5-4B (scratch)** | **21.0 → robust 19.0** | **13.6** | **0.520** |

- **exp09** epochs 1–9 (78-step checkpoint intervals ≈ one dataset pass each, approximate):

| epoch | step | passes/100 | avg_pc |
|---|---|---|---|
| 1 | 78 | 14 | 0.469 |
| 2 | 156 | 19 | 0.583 |
| 3 | 234 | 13 | 0.594 |
| 4 | 312 | 18 | 0.627 |
| 5 | 390 | 13 | 0.635 |
| 6 | 468 | 19 | 0.659 |
| 7 | 546 | 16 | 0.644 |
| 8 | 624 | 11 | 0.646 |
| 9 | 702 | 15* | 0.655 |

\* Epoch 9 served with vLLM's native sampler (epochs 1–8: FlashInfer) — not bitwise comparable. Pass% 11–19 with no trend; the avg_pc rise (0.469 → ~0.65) is the durable signal.

- **exp09 routing**: 23.89 min/step late-run, 95.1% waiting for a batch (67.9s fwd/bwd); before the fix engine 0 ran 182 queued / 95% KV / 553 cumulative preemptions vs engine 1 at <1 / 21% / 0; after the metrics-aware cutover: queues 72/76, running 58/50, KV 95%/93%.
- **exp09 scale**: 3900 steps = 50 epochs @ 78; A100 ~2–11 min/step (avg ~7), ETA 20–40 days vs the H100 node's ~3–4× faster steps. exp07 smoke rollouts: mean 10.5k tokens, 12.5 turns, 70% truncated — expect heavy truncation early in training.
