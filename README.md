# The First Expanse

A standalone, browser-based 2D top-down open-world adventure. The game simulation is written in **Blood** and targets a freestanding WebAssembly module through the experimental `blood-web` framework.

> **Prototype status:** source scaffold committed; compiler/build validation has not yet been run. Blood and blood-web are pre-alpha/experimental, so this project pins its web dependency to a specific commit.

## Current playable slice

- Deterministic, seed-based terrain around the player.
- Top-down tile-map exploration.
- Movement controls designed for touch screens and desktop.
- Terrain collision.
- Echo traces as the first collectible discovery.
- Generate another world by advancing the world seed.

The terrain generator is deliberately small. It is a proof of the game-state and rendering path, not the final hybrid region/chunk generator.

## Technology

- Blood compiler: `0.0.29` (the version pinned by the selected blood-web development snapshot).
- Browser target: `wasm32-unknown-unknown`.
- UI/runtime: `anomalyco/blood-web`, pinned at `6584f92cfdea503d8c436a8d6c6c21040738aab4`.
- Initial presentation: responsive HTML/CSS view. The renderer and world simulation remain separate concerns as the game grows.

## Build direction

The first engineering gate is to compile the Blood island and verify the zero-import WASM/browser runtime contract. The project must not silently fall back to JavaScript game logic.

1. Install Blood using the official instructions: https://github.com/anomalyco/blood
2. Confirm the compiler reports version `0.0.29`.
3. From this directory, resolve the pinned web dependency with `blood pkg lock`.
4. Build the island:
   ```sh
   blood build game.bw_call -o target/game.wasm --emit cdylib --target wasm32-unknown-unknown --opt z
   ```
5. Integrate the compiled island with the matching blood-web runtime and serve the generated browser assets.

The exact site-build wrapper will be added after the first compiler/runtime smoke test confirms the APIs and emitted artifact for this pinned toolchain.

## Controls

Use the on-screen directional pad. Movement is blocked by water, forest and stone. Echo tiles can be traversed and add to the discovery count. Generate another world to change the deterministic terrain field.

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
