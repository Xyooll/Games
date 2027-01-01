# Architecture — The First Expanse

## 1. Current runtime shape

The project is a browser-based, top-down 2D game. Game state and simulation logic are written in Blood and exposed through the pinned `blood-web` runtime as a WebAssembly island. HTML/CSS provide the browser presentation shell.

The current implementation is intentionally still a compact prototype architecture:

| File | Responsibility |
|---|---|
| `game.blood` | Game state, messages, deterministic world rules, chunk cache, persistence commands, interactions, input subscriptions, rendering, and WebAssembly entry point |
| `game_tests.blood` | Blood regression tests for deterministic world and gameplay helpers |
| `site.blood` | Static browser-site build and game mount |
| `styles.css` | Responsive page and game presentation |
| `package.blood` | Blood toolchain, dependencies, capabilities, and package entry |
| `.github/workflows/blood-build.yml` | Manual build-and-deploy workflow |

**Important:** the logical subsystems below are not yet separate Blood modules. They currently live in `game.blood`. This document describes current ownership and a future extraction plan; it does not claim that modularization is complete.

## 2. Logical subsystem boundaries

| Subsystem | Current responsibilities |
|---|---|
| Core state and messages | `State`, `SaveData`, `Msg`, initialization, message handling |
| World generation | Seeded elevation, moisture, temperature, biome, region, terrain, and weather |
| Chunk system | World/chunk coordinate mapping, tile slots, terrain snapshots, active 3×3 cache, overlap reuse |
| Persistence | Save migration, IndexedDB keys, chunk edit ledgers, structures, containers, NPC conversations, wildlife observations, settlement visits |
| Player and interaction | Movement, collision, gathering, combat, crafting, resting, layer/world transitions |
| Entities | Hostile manifestations, wildlife, travelers, settlements, deterministic fixture identity and local movement |
| Presentation | Tile classes/symbols, status HUD, map markers, panels, controls, view rendering |
| Browser integration | `blood-web` application, IndexedDB adapter, subscriptions, WebAssembly boundary |
| Site build | Runtime assets, CSS, generated WebAssembly, static site output |

Useful source entry points and function families include:

- Chunk coordinates and cache: `chunk_x`, `chunk_y`, `chunk_window_index`, `request_chunk_edits`, `chunk_window_terrain`.
- Geography: `elevation_at`, `moisture_at`, `temperature_at`, `biome_at`, `region_at`, `terrain_at`.
- Weather and clock: `weather_at`, `world_time_name`.
- Wildlife: `wildlife_record_key`, `wildlife_position_x`, `wildlife_position_y`, `wildlife_roams_to`.
- Travelers: `npc_record_key`, `npc_position_x`, `npc_position_y`, `npc_home_x_at`, `npc_home_y_at`.
- Settlements: `settlement_record_key`, `settlement_at`, `settlement_dialogue`.
- Browser lifecycle: `init`, `on`, `listen`, `draw`, `app`, `bw_call`.

## 3. Data flow

1. The world seed, dimensional layer, and global coordinates determine base geography and deterministic fixture locations.
2. The active chunk window maps visible world coordinates to cached base-terrain snapshots and persistent edit masks.
3. Player actions produce messages handled by the Blood state update function.
4. Persistent mutations are written through the browser storage adapter before dependent state changes are applied.
5. The renderer derives visible presentation from the current game state and active chunk window.
6. Deterministic movement for local wildlife and travelers derives from the saved world tick; it does not require per-frame writes.

## 4. Persistence invariants

- World records are scoped by seed and dimensional layer.
- Coordinate-based identities remain stable when an entity moves. Traveler conversation records use the traveler's home identity, not its current encounter tile.
- A failed storage write must not grant resources, consume crafting materials, or advance a persistent conversation/visit stage.
- Existing save field order is preserved; new save fields are appended and legacy data is normalized on load.
- Deterministic base terrain can be regenerated from seed and coordinates. Player modifications are stored separately and must not be overwritten by regeneration.
- Pending asynchronous persistence operations guard conflicting movement, world transitions, and save/load operations.

## 5. Safe modularization plan

The intended direction is to extract cohesive modules only after the pinned Blood toolchain's module/import conventions have been verified with a small compileable experiment.

Proposed future layout:

```text
src/
  core/          state, messages, initialization, update orchestration
  world/         seed, regions, biomes, terrain, weather, clock
  chunks/        coordinate mapping, snapshots, cache window, edit masks
  entities/
    wildlife/    identity, movement, observations
    travelers/   identity, movement, dialogue persistence
    settlements/ anchors, visit progression
    hostiles/    manifestation identity and defeat persistence
  systems/
    persistence/ save migration, IndexedDB key contracts
    inventory/   resources and containers
    crafting/    recipes and structure placement
    combat/      attacks, health, hostile resolution
  presentation/  tile rendering, HUD, map markers, panels
  browser/       web adapter, subscriptions, WebAssembly entry
tests/
  world, chunks, persistence, entities, gameplay
site/
  site builder and static assets
```

This is a target, not the current repository layout. Do not move or split source files until all of the following are established:

1. Blood module declaration and import semantics for this pinned toolchain.
2. Visibility rules for cross-module functions and types.
3. Package source-root and test discovery behavior.
4. WebAssembly entry-point and generated-site path behavior.
5. A repeatable compile/test check that can validate each extraction.

Extract one cohesive subsystem at a time, preserve public interfaces, update package paths only when verified, and run the full available validation after each migration. Do not create placeholder modules that merely re-export the monolith.
