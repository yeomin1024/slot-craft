# CHANGELOG

## v0.2.1 — 2026-12-17
- `waveBudget()`: added quadratic term so late waves outgrow a maxed-out army (turn 10 budget ≈ 3.7× → 6.9× of turn 1 on normal).
- Base grid cells 40px → 36px so the HQ row is not clipped.

## v0.2.0 — 2026-12-17
| Area | Function / module | Change |
|---|---|---|
| Economy | `CFG`, `newSide` | start money 100; money slot 100~200 (range up = +20/+40 per level); gas kept as optional 2nd resource |
| Barracks | `spinBarracks`, `rollKind`, `gradeWeights` | barracks building (50) is a unit slot; each pull costs 10; grade odds rise with barracks level |
| Units | `KINDS`, `unitSvg` | 10 units, grades F–B, melee/ranged, drawn as SVG (team-colour ring + grade badge) so they stand out from terrain; units persist until killed |
| Towers | `BLD`, `mkBuilding` | tower 40, wall 10, upgrades |
| Items | `ITEMS`, `genShop`, `buyItem`, `useItem` | shop (4/turn, reroll 15), 9 relics (passive) + 6 consumables (slot / upgrade / battle helpers) |
| Enemy | `waveBudget`, `makeForce` | no slots; wave size/grade from difficulty and turn; attacks the base **every** turn; wave shown in advance |
| Rewards | `killReward`, `rollLoot` | gold per kill + loot chance (items / gas) |
| Battle | `bStart`, `bStep`, `unitAI`, `towerAI`, `buildFlow`, `bDraw` | real-time canvas defense; HQ bottom-center; enemies attack units, buildings, HQ; units are chosen and placed *during* battle |
| Expedition | `dispatch`, `autoBattle`, `waveEncounterModal`, `recallModal` | map, lanes, node capture/conversion kept; expedition fights stay result-only |
| Tests | `selfTest` | 15 checks incl. headless battle (`?selftest`) |

## v0.1.0 — 2026-12-17
Initial prototype.
