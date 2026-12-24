---
last_edited: 2026-12-24
---

# TODO — open loops

## Research ingestion (vault-keeper)

- [ ] Continuous arXiv ingestion across the 11 `research/` topics (daily cadence —
      root `AGENTS.md` protocol)
- [ ] Prioritize topics coupled to the open goal: credit assignment for
      deterministic-failure tasks (zero GRPO variance), timestamp/date decoding via RL,
      curriculum saturation dynamics, restraint-vs-completion coupling
- [ ] Maintain the ranked gap list in `research/README.md`

## Project open questions (synced from the loop, 2026-12-24)

- [ ] Bar ruling: 59.0% flat vs GLM-5.3's nine-block mean (56.9%) — human decision
- [ ] Pending rulings: GLM-authored hints inside RL task prompts? averaging two
      RL-trained adapters? (default until ruled: no)
- [ ] Stage-7 saturation check after #E076 / #E077 readouts
- [ ] LoRA capacity probe (#E064) untested — slow run, still queued
- [ ] Between-training-seed variance: never measured, largest unquantified uncertainty

## Vault upkeep

- [ ] Sync `GOAL.md` / status / register after each major loop milestone (new best,
      cycle verdicts, new era)
- [ ] Keep the experiment register ≤ 1 line per experiment
- [ ] Re-run the public-safety sweep before every push (root `AGENTS.md` rules)
