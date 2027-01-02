# Architecture — The First Expanse

## 1. Runtime and package model

The game is a browser-based, top-down 2D adventure. Simulation and game logic are written in Blood and exposed through the pinned `blood-web` runtime as a WebAssembly island. HTML/CSS provide the browser presentation shell.

The package remains a single Blood package with source root `.` and entry point `site.main`. The game is split across multiple Blood source files that share the `game` namespace. Blood resolves names through namespaces; it does not use import statements. Free `priv fn` helpers and private types can be referenced by unqualified short name from sibling files in the same namespace and package. They cannot be referenced through qualified paths from sibling files. A `priv fn Type.method(...)` associated method remains visible only in its declaring file. The game package keeps its callable public surface intentionally small: `game.app()` is used by the site builder, and `game.bw_call` is the explicitly exported WebAssembly host callback. Other game functions are `priv` package helpers; the test file shares the same namespace and can test those helpers without making them public.

## 2. Current Blood source modules

| File | Responsibility |
|---|---|
| `game.blood` | Core data contracts: state, messages, save data, chunk and inventory types |
| `world.blood` | Deterministic geography, noise fields, elevation, moisture, temperature, biomes, regions and terrain |
| `environment.blood` | Weather states, weather modifiers and movement-driven day phases |
| `chunks.blood` | Chunk coordinates, edit masks, terrain snapshots, cache window, IndexedDB chunk-ledger loading |
| `entities.blood` | Hostile, wildlife, traveler, settlement and Echo identities; deterministic local movement; save normalization |
| `gameplay.blood` | Initialization, state transitions, player actions, interaction and persistence orchestration |
| `presentation.blood` | Tile presentation, HUD, controls, rendering, subscriptions, Blood Web app and WebAssembly entry |
| `game_tests.blood` | Regression tests for deterministic world, chunks, persistence, entities and gameplay |
| `site.blood` | Static browser-site builder and game mount |
| `styles.css` | Responsive page and game presentation |
| `package.blood` | Pinned toolchain, package entry, dependencies and capabilities |

All seven game source files declare `namespace game`. There are no imports between them. Keep shared implementation helpers `priv` unless a caller outside the `game` namespace genuinely needs them.

## 3. Subsystem ownership

- **Core contracts:** `State`, `SaveData`, `Msg`, chunk snapshot and inventory data types.
- **World generation:** seeded multi-scale fields and biome/terrain classification.
- **Chunk system:** global-to-chunk coordinate mapping, active 3×3 cache, terrain bitplanes and persistent edit masks.
- **Persistence:** save migration and IndexedDB record contracts, coordinated by gameplay handlers and chunk/entity helpers. Gameplay decides when a write may change inventory, discoveries, or progression.
- **Entities:** stable world identities, deterministic fixtures, local movement and interaction records.
- **Gameplay:** update orchestration, player movement, combat, crafting, gathering, rest, world transitions and asynchronous persistence guards.
- **Presentation:** browser subscriptions, map/tile drawing, HUD and controls. `presentation.blood` `listen` is the browser adapter that translates IndexedDB replies into messages; it does not own persistence policy.
- **Browser build:** `site.blood` assembles the browser shell and mounts the Blood WebAssembly app.

## 4. Data flow

1. World seed, dimensional layer and global coordinates determine base geography and deterministic fixture locations.
2. The active chunk window maps visible world coordinates to cached terrain snapshots and persistent edit masks.
3. Player input produces messages handled by the game update function.
4. Persistent mutations are written through the browser storage adapter before dependent state changes are applied.
5. The renderer derives visible presentation from current game state and the active chunk window.
6. Deterministic local wildlife and traveler movement derives from the saved world tick; it does not require per-frame persistence writes.

## 5. Persistence invariants

- World records are scoped by seed and dimensional layer.
- Traveler conversation records use stable home identity, not the current encounter tile.
- A failed storage write must not grant resources, consume crafting materials, or advance a persistent conversation/visit stage.
- Existing save field order is preserved; new fields are appended and legacy data normalized on load.
- Deterministic base terrain can be regenerated from seed and coordinates. Player modifications are stored separately and must not be overwritten by regeneration.
- Pending asynchronous persistence operations guard conflicting movement, world transitions and save/load operations.

## 6. Rules for future module changes

1. Keep the package source root `.` unless the package manifest is deliberately migrated.
2. Keep game source files in the `game` namespace; use qualified names only if a future subsystem is intentionally given its own namespace.
3. Do not add import statements; Blood uses namespace-qualified names.
4. Use `pub` only for intentional external API surface. Prefer `priv` for implementation details shared within this namespace/package.
5. Keep one canonical definition of each type and function.
6. Split files by cohesive responsibility, not arbitrary line count.
7. Update this map and the relevant system documentation whenever ownership changes.
8. Do not introduce a child package unless it has a real independent dependency/capability boundary and a verified package manifest.

## 7. Verification status

The source has been partitioned into seven Blood files and all files declare the same namespace. The package source root remains `.`, so the existing package entry and test namespace are unchanged.

The multi-file package has been compiler-checked, test-run, linted, built to WebAssembly, and exercised in desktop and mobile headless-browser playthroughs with toolchain 0.0.30. On mount, the browser restores any existing save before play continues. That verification does not authorize release.
