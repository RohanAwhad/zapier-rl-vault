---
last_edited: 2026-12-24
era: 06 — GEPA prompt optimization
source: devlogs.md lines 2957-3519 (private repo), synced 2026-12-24
---

# Era 06: GEPA prompt optimization

2026-09-17 → 2026-09-21. GEPA reflective prompt optimization of the agent system prompt on
screened synthetic v6.x subsets — policy = pretrained `Qwen/Qwen3.5-4B` (instruct) served
with vLLM on a dedicated single-L40S cloud workspace, reflection LM = deepseek-flash,
self-hosted W&B for tracking, 1k–50k metric-call budgets. The real 100-task
AutomationBench Finance set stayed held out as the transfer test throughout.

## Era summary

- Attempted GEPA prompt optimization against the 696-char seed system prompt (100 train /
  50 val screened tasks), then evaluated the best candidates on the real 100 (`-r 1`, 25 turns).
- exp10 (v6 data): GEPA raised synthetic val 0.4170 → 0.4835 (+15.9% rel, 12,179-char
  prompt) and **transferred negatively**: 2/100 real pass vs seed 12/100 (still 6/100 at
  100 turns) — the era's headline result.
- Failure analysis: the optimized prompt memorized synthetic specifics (79/89 hardcoded
  entities from v6; seed had 0), v6 carried ~zero negative assertions (2/1,280 vs 29% on
  the real set), GEPA learned conservatism (fewer writes; zero-email tasks averaged pc
  0.036), and 23% of a real task's tools never appeared in v6.
- Dataset program v6.1 → v6.4 attacked the gaps: gold-diff negative guards (v6.1: 1,153
  guards / 6,031 assertions), decoy drive files + exact-value assertions (v6.2), an
  18-task swap screened at 8 rollouts (v6.3), a patched harness (v6.4).
- A reproducibility check reframed the line: the same seed prompt on the same 50-task val
  scored 0.4170 vs 0.5153 across two runs (SE 0.056) — the original v6 "gain" was inside
  the noise floor all along.
- Real-100 sweep: uncapped mean-pc-selected prompts regress (2–9%); pass-rate selection +
  a 4,000-char cap produced the only win (exp016 c8: 17% vs seed 12%, McNemar p=0.30 —
  within n=100 noise and never reproduced); v6.3/v6.4 data changes tied the seed (12%, 10%).
- exp021, the first real-data probe (50/50 split of the real set): pool-half val
  0.10 → 0.30 but held-out 3/50 vs seed 8/50 — even optimizing on the real benchmark
  overfit at a 300-call budget.
- Frontier check on the identical protocol: claude-sonnet-5 30/100 / pc 0.7133 vs the
  Qwen3.5-4B seed's 12.0% / 0.4421.
- Tooling built for the line: per-assertion results mirrored into GEPA reflection columns,
  and a rollout-analyzer SPA (paired seed-vs-best tables, per-assertion drilldown, cached
  LLM "haywire-turn" verdicts; 26 contract tests) — the diagnostic surface behind every
  analysis above.
- Era ended with prompt-level optimization judged unable to move real-100 avg pc (pinned
  ~0.44 across five prompts) or pass rate beyond noise at these budgets; the project
  pivoted to RL on a different benchmark (next era).

## Experiments

| id | change / dataset | result (with caveats) | verdict |
|---|---|---|---|
| exp10 (GEPA v6) | Screen of 200 shuffled v6 tasks with the seed prompt: mean pc ~0.50, 45/200 solved → 155 unsolved kept (cap 150; 100 train / 50 val). GEPA, mean-pc selection, 1,000-call budget | 22 iterations, 1,032 calls (budget is checked per-iteration, so it overshoots); val 0.4170 → 0.4835 (it9, cand `38c89ea5`, 12,179-char prompt), +0.0665 abs / +15.9% rel; 216 rollouts/h, 228 s/rollout (98% model time). (Val gain later shown to be within baseline re-run noise: same seed re-scored 0.4170 vs 0.5153, SE 0.056.) | Optimized the proxy — fit val noise, not transfer |
| exp10 — real-100 eval | Seed vs GEPA-best on the real 100, `-r 1`, 25 turns, prompts injected via the taskset system-prompt override | Seed (696 ch): 12/100 (12.0%), pc 0.4421 (68 completed / 32 max_turns, 0 errors). GEPA-best (12,179 ch): 2/100 (2.0%), pc 0.2750 (59/41); paired 43 regressed / 19 improved / 38 unchanged; 24 tasks dropped >0.5 and 17 of those hit max_turns (19.4 vs 10.7 calls on the same tasks) | **Negative transfer** — the headline result |
| exp10 — 100-turn re-run | GEPA-best prompt, max_turns 25 → 100 | 6/100 (6.0%), pc 0.3693; 86 completed / 14 max_turns; 38.5 calls/task (15.4 at 25 turns) | Turn cap explains part of the gap (2% → 6%); the prompt itself remains the problem |
| GEPA v6.1 | v6.1 = 620 tasks / 6,031 assertions incl. 1,153 gold-diff guards (19.1%; row_absent 951, equals 202; gates: 620/620 gold sweep pc=1.0, 64/64 guard-bites). Guards live in the reward (257 guards over 95 tasks); same 150 tasks, same 50-task val; 1,000 rollouts | 17 candidates val-evaluated; best mutant 0.5031 (11,891 ch) vs seed 0.5153 → returned best prompt byte-identical to the seed. Guards fired rarely: 45 violations across 21/1,044 traces, 0 in the seed's 68 val rollouts | No improvement found (GEPA correctly declined); established the noise-floor finding |
| v6.1 2nd-best on real-100 | cand 15 (11,891 ch, val 0.5031), the "action-pushing" variant; real 100, 25 turns, `-r 1` | 5/100 (5.0%), pc 0.2632; 37.4 calls/task (seed 22.1), 71% max_turns (seed 32%); paired +15/−39/46, mean Δ −0.179; gmail 0.417→0.232, sheets 0.613→0.285; all 8 worst regressions (seed pc 0.88–1.00 → 0.00) made zero writes, looping on id lookups (`get_spreadsheet_by_id` 14.8/task vs 8.2; drive-discovery used on 29/100 vs 66/100) | Regression — identifier-guessing loops replace discovery |
| 50k run (v6.1, mean-pc) | Same 150 tasks, 50,000-call budget | Stopped by decision at 3,971/50,000 calls (70 candidates; ~16 days remaining at ~117 calls/h); seed 0.4736 → best c57 0.5502 (8/50 val, 17,837 ch). Real-100: c36 = 6/100 (6.0%), pc 0.3128, paired +4/−10 (p=0.18); c57 = 9/100 (9.0%), pc 0.2892, paired +7/−10 (p=0.63) | Uncapped pc-selected prompts regress; more budget would not help |
| exp015 | v6.1 + selection metric = pass_rate (mean(pc == 1.0), in-process rebind of the episode score); 1,000 calls | 1,010/1,000 calls, 16 candidates (15 of 35 iterations accepted); best cand 6 (8,008 ch, val 7/50). Real-100: 6/100 (6.0%), pc 0.2374, paired +4/−10 (p=0.18). Caveat: binary signal on a 3-task acceptance minibatch makes ties common — raise minibatch size before budget | Regression; pass-rate selection alone did not fix transfer |
| exp016 | exp015 + 4,000-char prompt cap (clamps proposals at a paragraph/line boundary + budget paragraph in the reflection template); budget later extended 1,000 → 5,000 | Best cand 8 (3,294 ch): real-100 **17/100 (17.0%)**, pc 0.4397, paired +10/−5 (McNemar p=0.30) — first candidate to beat the seed on real pass rate, at unchanged pc. Stopped at 2,424/5,000 (best unchanged for ~1,900 calls); synthetic val ended 0.1800 (9/50) | Only real-100 win of the era (never reproduced: exp018 12%, exp020 10% — within ~1.0 SE of n=100 noise) |
| exp017 | v6.2 = v6.1 screened set augmented in place: 116 tasks gain 1,027 drive decoys, 54 tasks gain 66 gold-true exact-value `contains` assertions; anti-literal placeholder guidance in the reflection template; capped pass-rate; 1,000 calls | Launched after a human gate; ran on the shared GPU alongside exp018; no results recorded in this slice | Prepared + launched; outcome outside this slice |
| exp018 | v6.3 = 150 rows (126 v6.1 retained + 18 H2 swaps + 6 retained removals); H2 candidates screened 24 × 8 rollouts, kept 18 (rule: passes ≤6/8 AND mean pc >0); capped pass-rate; 1,000 calls; ~14.5 h shared GPU | Synthetic val seed 0.0600 (3/50) → best c9 0.1600 (8/50, 3,316 ch) at call 672; 14 candidates, 13 accepted; flat over the last 328 calls. Real-100: 12/100 (12.0%), pc 0.4391, paired +7/−7 (p=1.00); mid-run cand 1 spot-check 13/100 (0.4445) | No transfer gain, no regression; the data swap added nothing over cap + pass-rate |
| exp019 | v6.4, reflection_minibatch_size 3 | ~120 calls/h measured — the 3-task minibatch serialized every iteration; only the 50-task val sweep filled the 32 server slots | Throughput baseline; no real-100 eval reported |
| exp020 | v6.4 + patched harness, minibatch 16; 1,000 calls | 1,076/1,000 calls in 6.1 h; **230 calls/h (1.9× exp019)**, concurrency mean 13.2 / max 32, two ~10.5-min no-call gaps per iteration; 10 candidates, 9 accepts, best c4 val 0.1600 (8/50, 3,264 ch) at call 506. Real-100: 10/100 (10.0%), pc 0.4415, paired +6/−8 (p=0.791); +23% turns (39.2 → 48.1 nodes), max_turns hits 32 → 39/100 | Throughput win only — longer prompts spent turns without buying passes |
| exp021 | First real-data GEPA: real-100 split 50/50 (pool seed pc 0.4541 / 4 passes vs held-out 0.4301 / 8 passes); 40 train / 10 val, minibatch 8, pass_rate, 300 calls, seeded from the 696-char seed prompt; `finance_env` patched to mirror per-assertion results into trace info | 314/300 calls, 9 candidates, 8 accepts, 4.05 h; best c4 val 0.3000 (3/10) vs seed 0.1000 (1/10), 3,886 ch. Held-out 50: 3/50 (6.0%), pc 0.4420 vs seed 8/50 (16.0%) / 0.4301, paired +1/−6 (p=0.125); 3 seed-solved tasks fell to 0.0; same truncation rate (35 completed / 15 max_turns), +3 nodes/episode, pc flat | Pool gain, held-out loss — overfits even the real distribution at this budget |
| Sonnet-5 frontier check | claude-sonnet-5, upstream env + limited_zapier toolset, same 100 tasks / seed prompt (byte-identical to the seed file, verified 100/100 rows) / 25 turns / `-r 1` | 30/100 (30.0%), pc 0.7133; 6.86 turns / 12.81 tool calls per task; 411 s wall at concurrency 20; 5/100 empty-response aborts scored 0 (effective ~30–32%); native-harness band 32–39% (different toolsets, no turn cap there) | Frontier reference — 2.5× the Qwen3.5-4B seed on identical protocol |

## Durable learnings & gotchas

**Serving / parser rules**

- Serve Qwen3.5-4B for tool-calling agents with `--tool-call-parser qwen3_xml
  --enable-auto-tool-choice --reasoning-parser qwen3`; without the tool-call flags every
  rollout dies with a ProviderError (vLLM 400 on "auto" tool choice). Skip
  `--enable-prefix-caching` on hybrid linear/full-attention models.
- Upgrading `verifiers` can leave a legacy `connect-python` distribution installed that
  breaks `verifiers.v1` imports — uninstall it and force-reinstall the sandboxes package.
- A venv can hold a `google` namespace with only protobuf in it, so the Anthropic client
  raises ModelError on every rollout (100 aborts in 2 s) until `google-auth` is installed.
  Namespace packages mask missing dependencies.

**GEPA / verifiers mechanics**

- GEPA checks the metric-call budget at the top of an iteration, so runs overshoot by up
  to one iteration (1,032 vs 1,000).
- GEPA state resumes cleanly from the run dir: a mid-run outage (network drop + host
  reboot) lost no budget and no candidates. The graceful stop mechanism also failed to
  fire within 25 min on a long iteration — SIGTERM preserved state and the resume
  confirmed it.
- gepa 0.1.0 gaps to wrap: the CLI runner has no tracking hooks (wrap
  `verifiers.v1.gepa.runner.optimize`), and there is no prompt-length knob (clamp
  `ReflectiveMutationProposer.propose_new_texts` and state the budget in the reflection
  template).
- `make_reflective_dataset` silently drops any reflection column absent from `trace.info`
  — mirror per-assertion results into the trace, or the reflection LM reads nothing (this
  bit the real-data run: `finance_env` originally exposed only the scalar `partial_credit`).
- The runner reads only `head(num_train + num_val)` and splits `train = rows[:100]`,
  `val = rows[100:100+num_val]` — the val split can be curated purely by reordering
  dataset rows.
- Candidate acceptance is decided on the reflection minibatch, not the val set: exp020
  accepted a candidate whose full-val score (0.0800) sat below the seed's (0.1400); val
  only feeds the frontier. Each iteration scores the minibatch twice (parent + child), so
  minibatch 16 = 32 episodes of work; minibatch 3 serialized the whole server, and
  raising it 3 → 16 bought 1.9× throughput (120 → 230 calls/h).
- Rebinding the episode-score function in-process (e.g. to select on pass rate) is safe
  next to sibling runs sharing the venv — the rebind is process-local.
- `pkill -f` with the full target command also matches the invoking shell's own cmdline —
  the stop script killed itself mid-run. Use `pgrep` plus a filter, or a narrower pattern.

**Methodological rules**

- Baseline reproducibility is the noise floor: the same seed prompt, same 50 val tasks,
  same protocol scored 0.4170 vs 0.5153 across two runs (sd 0.394, SE 0.056, diff 0.098,
  z~1.2, p~0.2). A 50-task × 1-rollout val cannot resolve the effects being optimized —
  use ≥100 val tasks and/or 2–3 rollouts per val task (SE ~0.03), or accept only
  candidates beating the seed by >2 SE.
- On n=100 `-r 1` real evals, ±5-point pass-rate diffs are noise: seed 12 vs exp016-c8 17
  ≈ 1.0 SE (McNemar p=0.30), and the +5 never reproduced (12%, 10% in later runs). Report
  paired counts, never raw deltas.
- Real-100 transfer tracked prompt size inversely: only the 4k-capped prompts avoided
  regression; uncapped 8k–18k prompts lost 3–24 net tasks, with different failure shapes
  (conservative early-stops vs turn-cap flailing).
- Proxy-distribution failure decomposes into checkable mechanisms: memorized specifics
  (79/89 hardcoded entities from the synthetic corpus; the seed had 0), missing negative
  assertions (synthetic 2/1,280 vs real 29%, 208/712), learned conservatism (fewer writes,
  2.18 vs 2.95/task; corr(emails_sent, pc) = +0.57; zero-email tasks averaged pc 0.036),
  and tool-vocabulary gaps (42 shared, 6 real-only tools; 23% of a real task's tools
  unseen; the prompt named 0 tools).
- "Write to table X directly" prompt framing induces identifier-guessing loops:
  hallucinated ids, brute-force lookups, zero writes, burned turn budget. Discovery-first
  tool guidance matters as much as write encouragement.
- Reflecting on zero-score rollouts accumulates guardrails, not action signal: 64/200
  screened tasks scored 0.0 and the resulting 95-line prompt cut writes instead of
  improving them.
- Screen candidate tasks with ~8 rollouts before admitting them — a 1-rollout screen
  admits already-solved tasks (3 of 24 v6.3 candidates passed 7–8/8). Working admission
  rule: passes ≤6/8 AND mean pc >0.
- Gold-diff-derived guard assertions are penalty-only (free on the seed, excluded when
  held): they restore anti-over-action fidelity but add no action signal — they fired in
  only 21/1,044 traces.
- Agent rollouts on a single mid-range GPU server are decode-bound: mean 19.0 s per
  generation roundtrip (0.29 s TTFT + 18.7 s decode; ~370 output tokens/call; 13.4k mean
  prompt tokens; 562 gen tok/s aggregate). Raising client concurrency beyond ~14
  effective bought nothing (216 rollouts/h at max_concurrent=32).
- Build the trace viewer before the tenth post-hoc grep: a paired seed-vs-best analyzer
  over eval traces (per-assertion drilldown, turn-by-turn execution with latency/tokens,
  cached LLM haywire-turn verdicts, prompts read from `nodes[0]` so no prompt-file mapping
  is needed) is what made every failure analysis in this era possible.

## Key numbers

- Baseline (real 100, `-r 1`, 25 turns, 696-char seed prompt, Qwen3.5-4B instruct):
  **12/100 (12.0%) pass, avg pc 0.4421** (68 completed / 32 max_turns, 0 errors). All
  real-100 numbers here are single n=100 `-r 1` runs — ±5–10 pt swings; sub-5-pt diffs are
  noise.
- GEPA v6 best on real-100: **2/100 (2.0%), pc 0.2750** at 25 turns; **6/100 (6.0%),
  pc 0.3693** at 100 turns (38.5 calls/task).
- Real-100 series (pass % / avg pc; 25 turns, `-r 1`): seed 12.0 / 0.4421 · exp016 c8
  17.0 / 0.4397 · exp018 c9 12.0 / 0.4391 · exp020 c4 10.0 / 0.4415 · 50k c57 9.0 / 0.2892 ·
  exp015 c6 6.0 / 0.2374 · 50k c36 6.0 / 0.3128 · v6 best 2.0 / 0.2750. Avg pc pinned at
  ~0.44 for every capped pass-rate prompt (0.4391–0.4421 across five).
- exp021 held-out (n=50): best 3/50 (6.0%) vs seed 8/50 (16.0%); pc 0.4420 vs 0.4301;
  paired +1/−6, p=0.125.
- Noise bands: synthetic 50-task × 1-rollout val SE ≈ 0.056 (seed re-run delta 0.098,
  p~0.2); real-100 12% vs 17% ≈ 1.0 SE (McNemar p=0.30).
- Frontier on identical protocol: claude-sonnet-5 **30/100 (30.0%), pc 0.7133** — 5
  empty-response aborts scored 0 (effective ~30–32%); native-harness band 32–39% under a
  different toolset with no turn cap.
- GEPA v6 run shape: 22 iterations / 1,032 metric calls (budget 1,000); val 0.4170 →
  0.4835 (+0.0665 abs, +15.9% rel) — later shown to be within baseline re-run noise.
- Datasets: v6.1 = 620 tasks, 6,031 assertions, 1,153 guards (19.1%); v6.2 adds 1,027
  decoys + 66 exact-value assertions; v6.3 = 150 rows (126 + 18 + 6). Real set: 29%
  negative assertions (208/712), 90% of tasks carry ≥1 — v6 had 4 `is_false` / 4,878 and
  had dropped all 2,650 `nl` claims at export.
- Throughput: 216 rollouts/h (v6 run; effective concurrency ~14 of 32); 120 calls/h at
  minibatch 3 → 230 calls/h at minibatch 16 (exp020); decode-bound (18.7 s of a 19.0 s
  roundtrip).
