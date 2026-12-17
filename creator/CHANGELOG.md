# Creator (Planet Forge) CHANGELOG

Separate from the root `CHANGELOG.md` (Slot Craft). Research/educational game prototype — the "science" is a game model.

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
