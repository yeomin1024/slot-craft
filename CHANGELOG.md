# CHANGELOG

## v0.1.0 — 2026-12-17
Initial playable prototype (`index.html`, single file, no dependencies). Research/educational test build.

| Area | Function / module | Change |
|---|---|---|
| Logging | `Logger` / `L` | `[STAGE] [ISO-TIME] k=v` format, DEBUG/INFO/WARN, `?log=debug`, in-game log drawer |
| Reproducibility | `mulberry32`, `newGame` | seeded RNG (`?seed=N`), seed logged at `[INIT]` |
| Slots | `rollSlot`, `spinSlot`, `upgradeSlotRange`, `addSlot`, `unlockGas`, `toggleRes` | ore 50~100 (step 10); range +10/+20 per level; extra slots; gas unlock |
| Base | `placeBuilding`, `placeGuard`, `upgradeTower`, `sellCell` | 7x7 grid with rocks/walls/towers/guard units |
| Units | `produce`, `upgradeUnitType` | marine / raider / siege, per-type levels |
| Map / turns | `beginTurn`, `startAction`, `endTurn`, `dispatch`, `assaultBase` | maintenance → action → enemy turn; N farm nodes (default 3) |
| Decisions | `encounter`, `recallModal` | fight/retreat on contact; recall expedition units when base is invaded |
| Combat | `runBattle`, `showResult` | placeholder power comparison (±15% roll), result only |
| Expansion | `claimNode`, `convertNode` | winning at a node allows converting it to a base (+1 slot) |
| Enemy | `enemyMaintenance`, `enemyAction` | rule-based AI, thresholds logged at `[AI]` |
| Tests | `selfTest` | `?selftest` or `__game.selfTest()` (9 checks, all pass) |

Risk-related parameters (base HP 100, costs, battle variance) are defined in `CFG`, `UNITS`, `BLD` at the top of the script.
