# Match Coach Backlog

## Parked (Revisit Later)

- Build a log replay -> DecisionTrace export harness for strategic sims.
  Verify by replaying `test-tools/game.log` into `DecisionTraceService.exportJSON()` output, then analyze via:
  `npx tsx tools/match-coach-sim-runner.ts --input <export>.json --runs 1 --report <report>.json`

- Secret database coverage drift (update `SecretDatabaseService` to cover current formats/sets).

- Reduce English-regex dependence where possible:
  - `EffectSimulatorService.parseCardText()` fallbacks
  - Any remaining targeting heuristics not based on playRequirements

- Improve strategic sim runner beyond smoke test:
  - Use real replay logs (`test-tools/*.log`) instead of synthetic traces
  - Generate multi-turn metrics (overdraw, premium removal misuse, AoE disrespect)

- Tooling: ESLint/Nx lint currently not runnable in this workspace without additional Nx ESLint plugin dependencies / npm auth.
