---
last_edited: 2026-12-24
era: 04 — v3 SDG pipeline engineering
source: devlogs.md lines 1914-2509 (private repo), synced 2026-12-24
---

# Era 04: v3 SDG pipeline engineering

Span: 2026-08-21 → 2026-08-23, parallel to the RL training experiments. SDG = synthetic
data generation: rebuild the task generator so synthetic finance tasks and their world
state derive from **only** the 48-tool OpenAI function-calling schemas (no hand-written
specs), executed by mock tools over a relational world-model DB.

## Era summary

- **New direction (2026-08-21):** tool-schema-only task + world-state generation, backed
  by a DB world model with mock tools (pattern from a prior agentic-eval repo). An
  undocumented first pass (`rl_dataset_gen_v2/`: 32-table `finance_world` Postgres schema,
  48 mock tools across 9 services) was discovered and audited — full tool coverage, no
  entity gaps.
- **Foundation verified:** the per-task OAI schema export was proven byte-identical to
  what the benchmark env (AutomationBench) serves at rollout — same code path; the world
  was ported Postgres → SQLite and smoke-tested 58/58 across all 48 tools.
- **Generation chain established:** scenario template (placeholders + status
  role-domains) → LLM instantiation (used-value ledger, anti-default rules) → per-table
  seed generation in FK topological order → task generation (natural-language request +
  postcondition assertions) → assembly (validation + embedding dedup vs itself and the
  real 100-task set).
- **Assertions converged on a dual design:** mechanical db assertions
  (`{table, row?, field, op, value}`; absent `row` = existential) plus semantic nl claims
  on the final response, judged binary by an LLM judge (claude-sonnet-5) that caught
  contradictions substring checks cannot. Earlier gold-tool-call / gold-DAG /
  execution-derived gold-state designs were built, then scrapped in favor of this.
- **Grounding solved iteratively:** tool names → names + descriptions → writable fields
  derived mechanically from mock-tool source; then conversational retry with mechanical
  validation as backstop. Working principle: prompts are advisory; LLMs recover well
  from conversational critique.
- **Scaled 10 → 35 templates / 105 tasks** (363 db + 360 nl assertions, 0 ungrounded),
  with one schema root-cause fix en route: a spreadsheet IS a Drive file — modeling it as
  two tables had made 22/24 sheets tasks unsolvable.
- **Operator-intern solvability loop replaced gold DAGs (2026-08-22):** an intern
  (sonnet-5, tools only) attempts the task on the seed world; an operator (sonnet-5, full
  context) coaches per round or verdicts; PASS = operator verdict AND all db assertions
  on the intern's final state. The intern's final state becomes the gate's gold state.
  After four verifier/transcript bug fixes: 35/35 templates with ≥1 intern-validated task
  (53 task dirs).
- **Self-generation + unified LLM layer:** an opus-driven template generator (9 evolution
  hyper-methods, token-Jaccard dedup, conversational retry) and a single `llm.py` entry
  point (streaming, adaptive thinking, structured output without forced tool_choice). All
  dataset artifacts were deleted 2026-08-22 for regeneration under the new machinery.
- **Final architecture: a queue-based pipeline** — template churn producer → instantiate
  pool → intern pool, no round barriers — with event-driven per-template lifecycle
  (keep / trim / hard-delete), resume state, and stop conditions (accepted ≥ N, or 300 s
  no-progress → exit 1).
- **Era ended (2026-08-23)** with two production fixes: the used-values ledger capped at
  400 entries (root cause of deterministic instantiate 400s — the full ledger, ~700+
  entries, blew the gateway's per-request size limit) and a durable dead-letter queue
  (3-strike templates, 2-strike instances). The regenerated output feeds the next era's
  v6 dataset build and from-scratch training run.

## Experiments

| id | change / dataset | result (with caveats) | verdict |
|---|---|---|---|
| 0821-v2-audit | Coverage audit of the undocumented v2 draft (32-table Postgres `finance_world`, 48 mock tools, seed data) | All 48 tools / 9 services (gmail, sheets, drive, slack, airtable, salesforce, quickbooks, xero, wave) have backing tables; no entity gaps. Caveat: naive `grep -c "def "` overcounts at 56 (underscore-prefixed helpers); true public-tool count is 48, matching the schema union. | Adopt as v3 foundation |
| 0821-oai-export | Per-task OAI tool-schema export for the real AutomationBench 100-task set | Byte-identical to what the benchmark env serves at rollout (same filter + convert code path); 0 unknown tool names across real and synthetic v1/v4 datasets. n = full 100-task set. | Airtight schema fidelity |
| 0821-sqlite-port | Postgres → SQLite port of the 32-table schema + 48 mock tools (Python 3.13) | play.py smoke: 58/58 passed — every tool, happy-path reads + writes + 6 error paths, seeded in-memory DB. Single pass; no fuzz/stress. | Port correct |
| 0821-open-world | Per-rollout `open_world()` lifecycle + service-scoped seeding | All 9 tool→service mappings correct; gmail-only scope seeds exactly 1 gmail row (0 elsewhere); unscoped seeds all 21 rows. n = 9 mappings, spot checks. | Works; task-scoped seeds viable |
| 0821-seed-demo | First end-to-end seed-gen demo (ar_collections; 5 gateway calls, claude-opus-4-6) | Statuses varied (SUBMITTED/AUTHORISED/PAID/DRAFT), placeholder values reused consistently across tables, credit_amount < min(invoice totals) held. Glitches: `allocated_to` written as "[]", one fake URL, contacts↔organizations consistency held only via LLM reuse (no FK). n=1, qualitative. | Concept proven; needs column hints |
| 0821-seed-fixes | Column hints + `additionalProperties: False` in row schemas (Brindlewood) | allocated_to ∈ {'', 'INV-7734'} (invoice numbers only); DRAFT url ''; INV-7734 AUTHORISED 3876.4 due 2026-07-25 (27 d overdue vs TODAY 2026-08-21); CN 1342.15 fully unallocated; TXN SPEND 920.00; 4/4 mock-tool checks. Also retracted a false "dropped columns" alarm (line_description/line_amount are real schema columns). n=1. | Hints fix LLM output; verify before calling it a bug |
| 0821-taskgen-grounding | Assertion-author grounding over 3 iterations | Tool names only → unreachable states (bank-txn line_description; no tool modifies it); + descriptions → immutable fields (xero_invoices.total after credit allocation; RECONCILED status); + mechanically derived writable fields + rowless existential form → all assertions reachable. n = few authored tasks, qualitative. (The validator's static writability check was later removed on 2026-08-22; numeric equals gained ±0.01 tolerance and JSON-blob `contains` was banned.) | Writable-field derivation is load-bearing |
| 0821-assertion-retry | Conversational retry for assertion validation | Prompt-only rules failed 3× (author asserted ungrounded tables); mechanical validate + tool_result feedback, ≤3 attempts → model self-corrected, re-expressed the outcome in-world, and dropped a trivially-true guard assertion. n=1 task. | Conversational critique > prompt rules |
| 0821-meridian-demo | Channel-declared templates + flat-seed `open_world` fix | Meridian task fully grounded + achievable (computed balance 2,772.55 = 3184.92 − 412.37; slack channel declared in the template). Surfaced a real integration bug: the old `open_world` silently inserted 0 rows on flat seeds. Fact: mock xero toolset == real benchmark xero toolset (14 tools, byte-identical). n=1. | Template-level grounding right; blanket channel-assertion ban was wrong |
| 0821-judge-check | LLM judge for nl claims (claude-sonnet-5, forced `submit_verdicts`, sees final response only) | Good response → 4/4 PASS; bad response → 4/4 FAIL, including a caught contradiction ("credit note still unapplied"). Final Meridian form: 7 assertions = 3 db + 4 nl claims. n=1 task × 2 responses; qualitative. | Judge > substring checks; adopted |
| 0821-gen-30 | `generate_all` over 30 scenarios @ V3_MAX_WORKERS=50 (~390 model calls) | Run 1: 24/6 ok; run 2 (retry): 27/3; run 3: 30/0. Every failure was one pattern — 158 rows returned for a 1-row insert (the model API does not enforce minItems/maxItems) — recovered by a conversational count retry. | Retry recovers; assembly viable |
| 0821-ds-30 | First assembled dataset (30 tasks) | 55 db + 95 nl assertions; 0 empty answers; all 30 seeds loadable; avg assertions/task 2.0 (procurement) … 9.0 (ar_collections); 10 categories × 3 instances. (Deleted 2026-08-22 for regeneration under the intern-gated pipeline.) | End-to-end assembly works |
| 0821-tpl-35 | Templates 10 → 35 (25 new, written by 5 sequential subagents) | 105 instances; 0 duplicate premises (per-agent check + final hash dedup); new ledger constraint forms accepted (money(distinct), str(distinct), email_1:str). | Template authoring scales |
| 0821-gen-105 | `generate_all` over all 105 scenarios (~900 calls @ 50 workers) | 105 ok / 0 failed in ~40 min; 105 tasks, 363 db + 360 nl assertions, 0 ungrounded, 0 empty worlds. Caveat: re-instantiation changed placeholder values → new hashes → the first 30 output dirs orphaned and removed. (Deleted 2026-08-22 for fresh regeneration; never trained on.) | Generation scales; checkpoints must key on tags, not hashes |
| 0821-sheets-refactor | Schema root-cause fix: drop `sheets_spreadsheets` (a spreadsheet IS a Drive file); worksheets FK → drive_files, fuzzy title resolution | Pre-fix re-gate of 24 sheets tasks: 22/24 still failing (drive find worked but sheets tools couldn't be driven — file id vs spreadsheet id, exact-title-only lookups); post-fix: 24 sheets worlds regenerated, 105/105 loadable. | Schema-level fix beats prompt patching |
| 0822-intern-loop | Operator-intern solvability gate replaces gold DAGs (TURN_BUDGET=10 iters/round, MAX_TURNS=6, forced final verdict) | 35/35 templates with ≥1 intern-validated task; 53 task dirs; all 10 templates discarded in the first full run recovered after 4 fixes (transcript role inversion — the biggest false-FAIL source; `contains` not searching JSON lists-of-dicts; `equals` never matching JSON-string-stored dicts; case-sensitive string equals). (The 53 dirs were deleted in the 2026-08-22 cleanup; regeneration followed.) | Loop validates solvability; verifier bugs dominate |
| 0822-tpl-gen | Opus-driven template generator (`templates.py`: 9 evolution hyper-methods, ~50% evolve probability, token-Jaccard ≤ 0.55 vs existing, ≤5-turn conversational retry → 3 one-shot retries → abort after 15 consecutive) | 3 smoke-tested blocks appended → 38 blocks / 114 instances. Known quirk: tags often use tool names, not domains (harmless). | Generator works |
| 0822-queue-run | Queue-based pipeline: churn producer → Q1 → instantiate pool → Q2 → intern pool (no round barriers) | First run: 20 accepted vs target 3 (overshoot by design) but the supervisor never exited — wedge fixed by adding drained + churn-dead/no-progress conditions to the break (timeout default 300 s → exit 1). | Architecture works; exit conditions needed a fix |
| 0823-ledger-cap | Cap used-values ledger at the 400 most-recent entries | Root cause of deterministic instantiate 400s: `rebuild_ledger` returned the full scenarios.txt (~700+ entries) → prompt exceeded the gateway's per-request size limit → BadRequest on every call (repro passed at 722 ledger entries, failed once past it). Stable post-fix. | Root cause found and fixed |
| 0823-dlq | Dead-letter queue: templates 3-strike (instantiate) or all-instances-failed; instances 2 attempts | Durable entries with full content + failure history under `output/dead/`; live files cleaned while the discard-log line is kept. No requeue path yet — manual. | Failure isolation made durable |

## Durable learnings & gotchas

All traceable to the source slice; the experiment ids above locate each in the devlog.

**Model-API protocol (Anthropic-compatible API + managed gateway):**

- After a `tool_use`, the next message must carry a `tool_result` block — plain user text
  400s. Conversational feedback must ride inside the tool_result content.
- The managed gateway rejects a user message mixing text + tool_result blocks (400) —
  fold the recovery nudge into the tool_result string itself.
- Forced `tool_choice` + adaptive thinking → 400. For structured output, keep thinking on
  and nudge "call <tool>" + retry (≤3) instead of forcing.
- The sonnet-5 alias rejects `thinking.type.enabled`; use `thinking.type.adaptive` +
  `output_config.effort`.
- Explicitly passing `tool_choice=None` → 400 — omit None-valued kwargs entirely.
- `minItems`/`maxItems` are NOT enforced on nested tool-call arguments: a model returned
  158 rows for a 1-row insert. Enforce counts conversationally.
- Unbounded accumulated context (a full used-values ledger, ~700+ entries)
  deterministically exceeds the gateway's per-request size limit — 400 on every call. Cap
  context (400 most-recent entries).
- Thinking blocks can consume the token budget and yield empty text responses — raise
  max_tokens (2000 → 6000) and retry on empty.

**SQLite mechanics (Python 3.13):**

- `sqlite3.Cursor` is not a context manager in 3.13 (`with cur:` removed after the 3.12
  deprecation). Wrap it in a `@contextlib.contextmanager` that yields a row_factory
  cursor, rolls back on exception (keeps a failed tool call atomic), and closes on exit;
  keep explicit `commit()` (implicit txn on first DML).
- `sqlite3.Row` has no `.items()` — `dict(r)` first.
- UPDATE rowcount counts *matched* rows, so `rowcount == 0 → not found` checks port
  unchanged from Postgres.
- sqlite3 rejects Python lists as bind params: `json.dumps` on write; on read,
  `json.loads` only for strings starting with `{`/`[` (double-encoded seed JSON otherwise
  silently yields the inner string).
- `PRAGMA foreign_keys = ON` is per-connection (default off), and only bites where a
  `REFERENCES` clause exists — scope columns inherited as plain TEXT have no FK.
- PG→SQLite recipes: `%s = ANY(col)` → `EXISTS (SELECT 1 FROM json_each(col) je WHERE
  je.value = ?)`; `fields->>%s` → `json_extract(fields, '$."' || ? || '"')` (parameterized
  path works); dynamic `ORDER BY` → whitelisted ASC/DESC; INTEGER 0/1 booleans normalized
  to true/false at output sites.

**SDG methodology:**

- Prompts are advisory — LLMs self-correct well from conversational critique. Use
  mechanical validation + tool_result feedback retry before programmatically mutilating
  output; keep the mechanical filter as the final backstop only.
- Assert only what tools can write: derive writable fields mechanically from tool source
  (regex-scan UPDATE/INSERT). Tool names, and names + descriptions, still leave
  unreachable/immutable assertions. Some tasks are impossible by design — no tool (mock
  or real) updates an existing wave invoice, so a `wave_invoices.price` db assertion must
  be rejected at generation.
- Ground communication outcomes at the template level: templates whose resolution
  includes report/flag/notify must declare the channel; the seed then contains it and
  assertions stay grounded. A blanket ban on channel assertions was wrong — the message
  WAS the business outcome.
- DB is ground truth: worlds must be internally consistent and must not pre-resolve the
  scenario (pre-action-state rule); never assert fabricated transactions (phantom payment
  rows recording a credit allocation as cash) — if no clean recordable action exists,
  assert an nl claim instead.
- Model one real entity as one table: a spreadsheet IS a Drive file. Duplicate-table
  modeling made 22/24 sheets tasks unsolvable; the schema root-cause fix beat prompt
  patching.
- Vary literal values via placeholder role-domains (statuses drawn from
  {SUBMITTED, AUTHORISED}) so the solving model cannot pattern-match a crutch value; keep
  an exact literal only where the role requires exactly that value.
- Split assertions by what they check: db (world state) mechanical and deterministic; nl
  (final response) semantic via a strict binary LLM judge — the judge catches
  contradictions substring checks cannot.
- Task prompts should vary in form (question / request / instruction / complaint) so the
  policy does not overfit question-shaped prompts; the agent sees all 48 tools and
  chooses — world scoping via the seed is enough.
- Per-scenario in-memory SQLite DBs give structural isolation → 50-way parallel
  generation with no DB-name juggling.
- Seed generation must run in FK topological order, with soft parents for undeclared
  references (payments→invoices, org/contact ids) — sparse declared FKs make plain Kahn
  order insufficient, and consistency across undeclared links holds only via LLM reuse.

**Pipeline ops:**

- Verify generated tool schemas byte-identically against the env's actual serving code
  path, not just the name union; count public tool functions against the schema union
  (naive `grep -c "def "` counts underscore-prefixed helpers — 56 vs the true 48).
- Verifier bugs are the dominant false-FAIL source. Biggest single cause: transcript
  rendering printed operator coaching as intern speech, so the operator judged its own
  text. Assertion checkers must recurse into JSON lists-of-dicts, match JSON-string-stored
  dicts, be case-aware ('sent' vs 'SENT'), and use ±0.01 numeric tolerance.
- Key checkpoints on stable tags, not content hashes — re-instantiation changes
  placeholder values → new hashes → orphaned output dirs (30 dirs lost this way).
- Queue-based stages (producer → pool → pool) hide instantiation latency behind intern
  work, but need an event-driven lifecycle (keep passing instances / trim failures /
  hard-delete 0-PASS templates), resume state (pending.json), and a no-progress timeout —
  the first run hit its target and then never exited.
- Long background runs: write full logs to a file — piping through tail/tee loses the
  failure lines.
- Parse template/scenario files on `# [tag]` headers, not blank lines — naive `\n\n`
  splitting produced 20 "templates" from 10.

## Key numbers

- **48 tools / 9 services / 32 tables** — full-coverage finance world model; exported OAI
  schemas byte-identical to the env-served schemas (n = full real 100-task set).
- **58/58** mock-tool smoke tests passed (all 48 tools: happy-path reads + writes + 6
  error paths; single pass on a seeded in-memory DB — no fuzz/stress).
- **30-scenario generation: 24/6 → 27/3 → 30/0** across three runs (~390 model calls @ 50
  workers); every failure was one minItems-style bug, recovered by conversational retry.
- **First dataset: 30 tasks, 55 db + 95 nl assertions**, 0 empty answers, 0 unloadable
  seeds; avg assertions/task 2.0 (procurement) … 9.0 (ar_collections). Superseded —
  deleted 2026-08-22 for regeneration.
- **105-scenario generation: 105/105 ok** (~900 calls @ 50 workers, ~40 min) — 105 tasks,
  **363 db + 360 nl assertions**, 0 ungrounded, 0 empty worlds. Superseded — deleted
  2026-08-22 for fresh regeneration; never trained on.
- **Intern gate: 35/35 templates** with ≥1 intern-validated task, 53 validated task dirs;
  all 10 templates discarded in the first full run recovered after verifier bug fixes
  (artifacts deleted in the 2026-08-22 cleanup).
- **Sheets re-gate: 22/24 failing** before the schema root-cause fix → 24/24 sheets worlds
  regenerated, 105/105 loadable after.
- **LLM judge: 4/4 PASS (good response) / 4/4 FAIL (bad response)** on the Meridian task
  — n=1 task × 2 responses; qualitative validation only.
- **Ledger limit: deterministic 400s** once the used-values ledger passed ~722 entries
  (repro passed at 722); fixed with a 400-entry cap.
- **Queue pipeline first run: 20 accepted vs target 3** (overshoot by design); exit wedge
  fixed with drained + no-progress conditions (300 s default timeout).
- **Design target: ~95% usable / ~5% noisy tasks** — noise tolerated for RL training; the
  real 100-task benchmark is the arbiter.
- No benchmark eval scores exist in this era — every number above is a dataset-assembly
  or pipeline stat (n = scenarios/tasks; single-run; demos n=1).

## Session-audit addenda (2026-12-24)

Corrections from later code audits of the v3 pipeline: on both points below the
devlog-era claim this note repeated was mistaken. The era text above is preserved
unchanged (history notes are append-only). Session ids refer to
`projects/finance-rl/session-register.md`.

- **The v3 embedding dedup (vs the real set) and the weak/strong solver band were
  designed in devlogs but never implemented in the v3 code** — JSONL assembly lived
  only in the finance_bench exporters. This corrects the generation-chain step
  "assembly (validation + embedding dedup vs itself and the real 100-task set)".
  (session-a3f1)
- **v3 doc-drift register:** the SQLite schema is **31 tables, not 32** (the devlogs
  say 32; the Key numbers above carry that figure); `MAX_FAILS=15` is dead code; and
  the operator never actually saw the intern's transcript — the renderer emits only
  user-role messages plus a DB diff. (session-a3f1)
