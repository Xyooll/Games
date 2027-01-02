# The First Expanse

A standalone, browser-based 2D top-down open-world adventure. The game simulation is written in **Blood** and targets a freestanding WebAssembly module through the experimental `blood-web` framework.

> **Development status:** active development branch. The public Pages build remains the earlier prototype. This branch has been compiled with the pinned Blood 0.0.30 toolchain and smoke-tested in a local headless browser. It has not been released. Blood and blood-web are experimental, so the project pins its web dependency to a specific commit.

## Current playable slice

- Deterministic regional terrain with six coarse biome families and a larger coordinate range.
- Top-down tile-map exploration with eight-direction keyboard and touch controls.
- Terrain collision and chunk-scale regional identity.
- Echo discoveries, essence, journal entries and layer-crossing progression.
- Hostile encounters with health, attack and experience progression.
- Defeated hostile manifestations persist by world seed, dimensional layer and coordinate; revisiting a defeated site does not respawn that manifestation.
- Resource changes are recorded atomically in per-tile and chunk-local IndexedDB ledgers, with lazy migration of older harvest records.
- Deterministic chunk-local tile sampling reproduces the same base terrain as world-coordinate generation.
- A player-centered 3×3 chunk cache stores compact base-terrain snapshots, resource-edit, campfire and storehouse masks; it reuses six overlapping chunks during one-chunk horizontal or vertical shifts and fetches ledgers only for newly exposed chunks.
- Campfires persist at exact world/layer/tile coordinates. Duplicate placement is rejected, and materials are deducted only after the IndexedDB write succeeds.
- Sparse deterministic storehouses appear on walkable terrain. Their wood, stone and food inventories persist in IndexedDB, with transactional deposit-all and withdraw-all operations.
- Deterministic wildlife sites use biome-sensitive species identities. Field observations persist by world seed, layer and coordinate; animals now roam locally on species-paced paths driven by a saved world clock.
- Biome-derived travelers roam on deterministic local routes; conversation records remain tied to each traveler's stable home identity and three-stage dialogue persists in IndexedDB.
- Rare biome-named settlement waystations have persistent visit stages and three-stage environmental dialogue stored in IndexedDB.
- Each successful movement advances the world clock; 24 ticks advance one day, and resting advances to the next day boundary. Dawn, morning, day, dusk and night are derived from the saved tick and shown in the HUD. The clock is appended to the save format so older saves remain readable.
- The world map now receives phase-specific dawn, morning, day, dusk and night treatments, plus distinct fog, wind, rain and storm presentation classes derived from the local deterministic weather state.
- Gathering, resource inventory, camp crafting and recovery.
- Browser-local save/restore using the pinned framework's IndexedDB adapter.
- Seed-based world regeneration.
- Deterministic local weather states (clear, wind, fog, rain and storm) displayed from regional moisture, temperature, day and layer.
- Fog and storms strengthen hostile encounters.

The regional terrain model is an intermediate implementation. The current 3×3 cache stores compact base-terrain snapshots and streams persistent edit ledgers with overlap reuse; seamless terrain blending, full settlement simulation, broader wildlife ecology, full NPC simulation, full quest/content systems, comprehensive weather effects and autonomous time simulation remain in development. The current map treatments are a visual foundation, not a complete weather or lighting simulation.

## Technology

- Blood compiler: `0.0.30` (pinned in `package.blood`; minimum supported checkout pin for the current toolchain).
- Browser target: `wasm32-unknown-unknown`.
- UI/runtime: `anomalyco/blood-web`, pinned at `6584f92cfdea503d8c436a8d6c6c21040738aab4`.
- Initial presentation: responsive HTML/CSS view. The renderer and world simulation remain separate concerns as the game grows.

## Build direction

The first engineering gate is to compile the Blood island and verify the zero-import WASM/browser runtime contract. The project must not silently fall back to JavaScript game logic. Development work is isolated on `development/full-game`. GitHub Actions validates that branch on push and can also be started manually. Deployment remains a separate manual step and stays disabled unless explicitly authorized.

1. Install Blood using the official instructions: https://github.com/anomalyco/blood
2. Install/select Blood `0.0.30`; the project manifest pins this version.
3. From this directory, resolve the pinned web dependency with `blood pkg lock`.
4. Build the Blood island and static browser site:
   ```sh
   blood build game.bw_call -o target/game.wasm --emit cdylib --target wasm32-unknown-unknown --opt z
   blood run site.main -- target/site
   ```
5. Serve the generated `target/site` directory with any static HTTP server. For a quick local check:
   ```sh
   python -m http.server 8000 --directory target/site
   ```

The site builder emits the matching blood-web runtime and content-hashed assets. CI checks the Blood source, links the WebAssembly module, generates the static browser site and uploads the site as a build artifact. Browser execution still requires a separate runtime smoke test.

## Controls

- Move: arrow keys or WASD for cardinal steps; Q/R/Z/C or Home/PageUp/End/PageDown for diagonals. The on-screen pad includes all eight directions and works on touch devices.
- Attack: Space or the Attack control.
- Examine/interact: E or the Interact control.
- Gather: G or Gather.
- Journal: J or Journal.
- Save and Load: use the on-screen controls; saves are local to the current browser/device.
- Craft a camp from 3 wood and 2 stone; rest at a camp or consume food.
- Cross a layer after collecting 3 Echo essence.
- Generate another world to advance the world seed.

## Development completion gate

The current branch is not the finished game. Local verification on this branch covered `blood check`, `blood test`, `blood lint`, the WebAssembly build, static-site generation, and a headless desktop/mobile browser smoke test. Before release it still needs the remaining SYSTEMS.md gaps, including seamless terrain blending, fuller settlement and ecology simulation, broader quest/content systems, and owner-authorized release. Storehouse deposit/withdraw reload consistency, combat defeat persistence, and layer crossing were covered by automated tests and source-level write batching; they were not all re-exercised as a full browser playthrough.

## Mythology foundation

The setting begins with the Unbounded, the undifferentiated potential before existence. First Differentiation yields five principles:

- **Vast** — space and dimensional existence.
- **Pulse** — time, change and motion.
- **Pattern** — structure, geometry and physical law.
- **Flame** — energy and transformation.
- **Echo** — memory, identity and continuity.

The Fracture disrupted the relationships among the five dimensional layers. Its cause remains unknown. The player’s origin is intentionally unresolved.

See [WORLD.md](WORLD.md) for the current canon and open design questions.

## Project boundary

This is a separate game project. It does not share the Xyool RPG's characters, world, progression or architecture unless that is explicitly approved later.

## Repository guide

- `game.blood` — core game state and data contracts.
- `world.blood`, `environment.blood`, `chunks.blood`, `entities.blood`, `gameplay.blood`, `presentation.blood` — modular Blood game systems.
- `game_tests.blood` — Blood regression tests.
- `site.blood` and `styles.css` — static browser shell.
- `package.blood` — pinned toolchain and dependencies.
- `WORLD.md` — authoritative world canon and implementation mapping.
- [Documentation index](docs/README.md) — architecture, development workflow and system status.

The game logic is split across seven Blood source files sharing the `game` namespace. The package manifest keeps the existing `.` source root and `site.main` entry point. See [the architecture guide](docs/ARCHITECTURE.md) for module ownership.
