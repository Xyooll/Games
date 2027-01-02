# MVP Acceptance Evidence — The First Expanse

This page maps the MVP acceptance tests to automated Blood tests and local headless-browser playthroughs. It is an evidence log, not a release authorization.

Verification used Blood 0.0.30, `blood-web` `6584f92cfdea503d8c436a8d6c6c21040738aab4`, and Chromium on desktop 1280×900 and mobile 390×844 with touch.

## Build and runtime

| Acceptance test | Result | Evidence |
|---|---|---|
| Builds with the pinned toolchain | Pass | `blood check`, `blood test` (134), `blood lint` exit 0; WASM and site builds succeeded |
| WASM executes without JS fallback | Pass | Browser fetched `game.wasm`; no JS simulation path; no console errors |
| Desktop and mobile controls usable | Pass | Desktop keyboard/buttons and 390×844 touch playthroughs completed |

## World and persistence

| Acceptance test | Result | Evidence |
|---|---|---|
| Seed regeneration reproduces terrain | Pass | `terrain output is deterministic for a fixed seed`; `the same seed regenerates identical terrain at chunk edges` |
| No missing terrain or broken chunk boundaries | Pass | Chunk-edge terrain tests; browser map rendered after chunk load with `The surrounding chunks are ready.` |
| World edits survive leaving and revisiting | Pass | Harvest records remained depleted; storehouse contents survived reload |
| Gathering/storage consistent (no dup/loss) | Pass | Desktop and mobile: forage food 1, deposit, reload food 0 with storehouse food 1, withdraw, reload food 1 |
| Interrupted/failed save operations don't corrupt progress | Pass | Injected IndexedDB `put` abort produced `Save failed`; reload restored camps 1, food 1, XP 57. Reload during save also restored the same slot |
| World clock persists across reloads | Pass | Combat reload restored tick 40; camp reload restored tick 648 / day 28 |
| Weather derives consistently from saved state | Pass | `weather is stable for a saved day and layer`; browser HUD weather matched the restored day/tick |

## Play loop

| Acceptance test | Result | Evidence |
|---|---|---|
| Eight-direction movement | Pass | Desktop keyboard diagonals and mobile touch pad |
| Exploration, combat, gathering, recovery | Pass | Browser playthroughs gathered stone/wood, defeated a hostile, and rested at a campfire |
| Defeated manifestations stay defeated | Pass | Revisit message `already dispersed`; reload kept the site quiet |
| XP/levels persist | Pass | Combat XP 12 survived reload; later Echo XP and level 2 survived layer and camp reloads |
| Journal records and preserves discoveries | Pass | Journal showed Confirmed / Theory / Contradicted; 15 Echoes remained after five layer crossings and reload |
| Layer transition arrives at a valid tile | Pass | Desktop and mobile crossed Material → Liminal → Resonant → Astral Reach → Primordial Deep → Material; every arrival was walkable at 44,73 |
| Travelers and wildlife keep stable identities | Pass | Existing identity tests; browser map showed stable traveler/wildlife markers |
| Touch movement and interaction work | Pass | Mobile touch deposit, withdraw, combat, journal, layer crossing, camp rest |
| Rest/recovery at a persisted campfire | Pass | Camp placed at 198,413; rest advanced day 27 → 28; reload kept Camps 1 |

## Performance sanity

| Check | Result | Evidence |
|---|---|---|
| Sustained movement across chunk boundaries | Pass | Desktop 48 steps, avg 80 ms, max 106 ms, 198,413 → 246,413. Mobile 24 touch steps in 3.4 s. No hang or missing chunk window |

## Out of MVP scope

Terrain blending, fuller settlement/ecology simulation, broader quests/content, audio, and release/deploy remain outside this acceptance pass. Open canon questions in WORLD.md stay unresolved.
