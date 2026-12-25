---
last_edited: 2026-12-25
---

# TODO — open loops

## Research ingestion (vault-keeper)

- [ ] Continuous arXiv ingestion: 10 topic schedules + a sync & triage pass, each
      firing every 8 hours staggered (see root `AGENTS.md` cadence map)
- [ ] Prioritize topics coupled to the open goal: credit assignment for
      deterministic-failure tasks (zero GRPO variance), timestamp/date decoding via RL,
      curriculum saturation dynamics, restraint-vs-completion coupling
- [ ] Maintain the ranked gap list in `research/README.md`

## Project open questions (synced from the loop, 2026-12-25)

- [ ] Blocking-gate decision (continue / grant hints / grant adapter averaging /
      stop) — stage 8 (#E080) and the #E081 hint arm wait on it
- [ ] Bar ruling: 59.0% flat vs GLM-5.3's nine-block mean (56.9%) — human decision
- [ ] Pending rulings: GLM-authored hints inside RL task prompts? averaging two
      RL-trained adapters? (default until ruled: no)
- [ ] #E077 soft-cap readout under the bounded hold (launches on the human's answer
      or ~03:00 UTC Dec 26 under silence); #E076 readout done — REFUTED on the
      primary (blocking gate fired)
- [ ] LoRA capacity probe (#E064) untested — slow run, still queued
- [ ] Between-training-seed variance: never measured, largest unquantified uncertainty

## Vault upkeep

- [ ] Sync `GOAL.md` / status / register after each major loop milestone (new best,
      cycle verdicts, new era)
- [ ] Keep the experiment register ≤ 1 line per experiment
- [ ] Re-run the public-safety sweep before every push (root `AGENTS.md` rules)
