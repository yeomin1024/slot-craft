# Creator (Planet Forge) CHANGELOG

Separate from the root `CHANGELOG.md` (Slot Craft). Research/educational game prototype — the "science" is a game model.

## v0.2.0 — 2026-12-17
Starting version: v0.1.2 → v0.2.0 (minor bump: new gameplay structure). Big Bang → … → life is now one chain; each layer's result constrains the next.

| Layer | Function / module | What it does | Carried to next layer |
|---|---|---|---|
| 0 Big Bang | `DEFS.bang`, `buildBang` | 3 dials (gravity, dark matter, expansion) → *structure* index; GPU point-burst | structure (locks cluster options), dark-matter stock |
| 1 Cluster | `DEFS.cluster`, `buildCluster` | dense / filament / void; dense & filament are **locked** if structure too low | star-formation rate, metallicity, radiation |
| 2 Galaxy | `DEFS.galaxy`, `buildGalaxy` | spiral / elliptical / irregular (16k-point procedural galaxy) | metallicity M, star rate |
| 3 Nebula | `DEFS.nebula`, `buildNebula` | 4 ingredient slots (H, He, C dust, O, organics) | **stock** of rock/metal/water/ice/gas/organic (rock & metal scale with M), gas mass |
| 4 Star | `DEFS.star`, `mkStarMesh` | red/orange/yellow/blue; blue giant **locked** unless gas mass ≥ 2.0; blue gives heavy-element stock | life span in epochs (4–12), radiation multiplier |
| 5 System | `DEFS.system`, `buildSystem` | orbit (habitable-zone relative) + companion (none / gas-giant shield / moon / asteroid belt) | base temperature, base radiation, meteor weight, final stock |
| 6 Planet | `DEFS.planet`, `computeEnv`, `boardSuggest` | v0.1.x slot/synergy board, now **stock-limited**; star element removed (orbit supplies temperature) | environment |
| 7 Life | `simulate(opts)` | `opts.epochs` (star life), `opts.meteorW` (companion), `opts.chainQ` | final score = life score × Π layer multipliers |

Other changes
- `computeChain(sel)` — pure, deterministic chain computation; `invalidateAfter()` clears downstream selections when an upstream layer changes (logged as `[LAYER] lvl=WARN reset_downstream`).
- Zoom transition (`startTransition`, `frame`): outgoing scene scales up and fades while the next scales in; ~1.3 s.
- Removed element `star` and synergies `star+water`, `ice+star`, `gas+star`; added `water+gas`, `ice+water`, `gas+gas` (negative). Earth-like result is unchanged (32 ℃ at the habitable zone).
- Bug found during verification: `refresh()` reset green land / city lights after an evolution run → now keeps the last epoch's visual (`epochVisual`).
- Logging: stage tags `L0_BANG`…`L6_PLANET` printed on layer entry with the upstream values carried in (`ctx_in`).

**Balance / risk parameters (flagged):** structure thresholds (1.0 dense, 0.7 filament), `minGas` per star (0 / 0.8 / 1.2 / 2.0), star life (1.0 / 1.0 / 0.85 / 0.35 → epochs), per-choice multipliers (e.g. blue giant ×1.8, extreme orbits ×1.25), `GATE_ORGANIC = 8`.

Verification: `?selftest` → 19/19 PASS (chain determinism, L0→L1 lock, L2→L3 rock+metal, L3→L4 star lock, L4→L7 no intelligence in 4 epochs, L5 orbit temperature, stock enforcement, upstream reset, sim invariants); 200 sims ≈ 37 ms. Headless browser walk-through of all 7 layers + evolution: no console/page errors.

## v0.1.2 — 2026-12-17
Starting version: v0.1.1 → v0.1.2. Header/meta only: added `<meta name="claude:search">` for artifact publishing (`index.html` `<head>`); no logic change.

## v0.1.1 — 2026-12-17
Starting version: v0.1.0 → v0.1.1. Found by the first `?selftest` run (10/11 → 11/11).

| Function / module | Change | Why / measured effect |
|---|---|---|
| `envFit` | Fitness = exp(−½·(0.5·mean z² + 0.5·max z²)) instead of mean z² only | A single lethal factor (e.g. −38 ℃) was averaged away: desert beetles colonised a frozen planet. Now frozen/`dark` test planets host no hot-climate species |
| `ARCH.sapient`, `ARCH.raptor`, colonisation gate (`prevBio[3]`≥3) | Wider niches, lower predator-biomass gate | Earth-like layout: tier-3 predators 31→70 /200 seeds, intelligence 9→33 /200 seeds (balance change, flagged) |
| Default demo slots + selftest `earth` | `gas,rock,water,organic,star` | Old default put gas next to star → "온실 폭주" (+25 ℃ → 57 ℃), intelligence 0/200 |
| `resize` | Camera distance 3.6 → 4.1 | Planet no longer crowds the viewport |

Verification: `?selftest` → 11/11 PASS; 200 simulations ≈ 40 ms (0.20 ms/run).

## v0.1.0 — 2026-12-17
Initial prototype (starting version: none → v0.1.0).

| Area | Function / module | Change |
|---|---|---|
| Rendering | `initScene`, `PLANET_FRAG`, `CLOUD_FRAG`, `ATMO_FRAG`, `frame` | Procedural 3D planet (Three.js r187, vendored in `vendor/`): fBm terrain, sea level, polar ice, desert/lava, vegetation, clouds, atmosphere rim, night-side city lights; uniforms ease toward targets so the planet visibly morphs |
| Environment | `computeEnv`, `liquidWater`, `SYNERGIES` | 8 elements in 5 ordered slots; adjacent-slot synergies (7 rules incl. one negative); frozen/boiling water and thin atmosphere reduce *liquid* water |
| Simulation | `simulate`, `envFit`, `EVENTS` | Seeded, deterministic 12-epoch life sim: Gaussian niche fitness × 3-tier food chain, logistic cap, 5 random events, mutation variants, score |
| UI | `renderSlots`, `renderEnv`, `evolve`, `showSummary` | Slot swap/remove, env bars, timeline, population bars, skip, daily seed |
| Logging | `log` | `[STAGE] [HH:MM:SS.mmm] key=value`; stages DATA / INPUT / ENV / SYNERGY / SIM / RESULT / RENDER / EXEC / TEST; level via `?log=debug`; no per-frame logging |
| Tests | `runSelfTest` | `?selftest` — 11 checks (determinism, invariants, synergy adjacency, survival rate, perf) |

Risk/balance parameters (explicit): `GATE_ORGANIC = 8` (min organics for life), `EPOCHS = 12`, base temp −60 ℃.
