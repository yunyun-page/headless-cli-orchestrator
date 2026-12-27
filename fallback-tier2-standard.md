# Headless CLI Orchestrator — Tier 2 Fallback (Standard / Untagged Models)

> **Trigger**: Read **only** when 0 Tier 1 free-tagged models in `SKILL.md` remain usable (startup or mid-run). **Do not pause to ask the user.**

1. **Standard Model IDs**: Reuse the local CLI model catalog from Tier 1 (refresh only if needed) and select **standard/untagged** IDs for the same 5 designated models in `SKILL.md` Section 3 (`Hy4.1 Flash`, `Kimi 3.2 Flash`, `DeepSeek 4.1 Flash (1214)`, `Muse Ember 1.1`, `Mistral 5 Nano`). Omit `--max-price 0` on `vibe` in Tier 2.
2. **Inherit All Rules**: Strictly obey all `SKILL.md` rules (exclusions, role separation, no host self-delegation, auto-approve/reasoning, guardrails, PID/log hang cut, failover, verification). Note Tier 2 fallback briefly in the final report.
3. **Next-Tier Escalation**: If ≥1 Tier 2 model finishes the work, stop here and **NEVER** read `fallback-tier3-pareto.md`. If all 5 fail, immediately read `fallback-tier3-pareto.md` without pausing.
