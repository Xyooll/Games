# World Codex — The First Expanse

## Canon

### Before existence
The **Unbounded** was potential without space, time, matter or distinction.

### First Differentiation
The first distinction brought five primordial principles into relation:

| Principle | Domain |
|---|---|
| Vast | Space and dimensional existence |
| Pulse | Time, change and motion |
| Pattern | Structure, geometry and physical law |
| Flame | Energy, transformation and creation |
| Echo | Memory, identity and continuity |

### The five layers
1. **Material Expanse** — tangible worlds and physical environments.
2. **Liminal** — thresholds, crossings and unstable boundaries.
3. **Resonant** — memory, impressions and events that leave echoes.
4. **Astral Reach** — distant and elevated modes of existence.
5. **Primordial Deep** — remnants closest to the first undifferentiated state.

### Cosmic ages
1. Unbounded
2. Differentiation
3. Formation
4. Awakening
5. Fracture
6. Present

### The Fracture
The Fracture disturbed the relationships among the dimensional layers. Its cause is unknown. Competing explanations may exist in-world; none is established as truth.

## Discovery model

The player learns through environmental evidence: inscriptions, ruins, observatories, artifacts, geography, entities and Resonant memories.

The journal must distinguish:
- **Confirmed** — directly supported by discovered evidence.
- **Theory** — a plausible interpretation, not yet established.
- **Contradicted** — evidence conflicts with the current interpretation.

Related discoveries should link to one another. A single source should not automatically settle a disputed historical claim.

## Current implementation mapping

The first prototype uses Echo tiles as a simple discovery signal. This is a temporary gameplay placeholder, not a complete representation of the Echo principle.

### Procedural geography

- Base geography is sampled from deterministic, multi-scale elevation, moisture and temperature fields.
- Six biome families are classified from those fields: grassland, forest, highlands, wetlands, desert and tundra.
- Terrain samples use global world coordinates so chunk partitioning does not alter the generated result.
- The current world bounds are 4096 × 4096 tiles, partitioned into 16 × 16 tile chunks.

### Deterministic weather foundation

- Local weather is derived from world seed, regional coordinates, day and dimensional layer.
- Current conditions include clear, wind, fog, rain and storm.
- Moisture and temperature influence the condition distribution; dry regions favor clear/wind and very moist regions favor rain/storm/fog.
- The current implementation displays the local condition in the expedition HUD. Fog and storms add one health point to hostile manifestations when they emerge. Weather visuals, movement effects and a time-of-day clock are not yet implemented.

### Chunk and modification architecture

- Chunk identity, local tile indexing, world bounds and a bounded 3 × 3 active-neighborhood selector are implemented as deterministic helpers.
- Resource harvesting writes both an exact world/layer/coordinate record and a chunk-local edit record in one atomic IndexedDB batch before granting the resource. Successful harvests increment the in-memory edit count.
- Existing harvest records from earlier builds are lazily copied into the chunk-local index when the player next attempts to gather at an already-harvested location.
- `chunk_tile_at` maps a row-major 16×16 slot to world coordinates and samples the same deterministic terrain function used by the non-chunk world view.
- A previously recorded resource edit prevents that resource from being harvested again in the same world and layer.
- Echo discoveries are stored independently using exact world, layer and coordinate keys.
- Hostile manifestations use stable world/layer/coordinate identities. Their defeat is written to IndexedDB before experience is awarded; revisiting the same coordinate in that world layer checks the record and does not respawn a defeated manifestation.
- Manifestation checks and defeat writes are asynchronous and block movement/world switching/save operations while the record is in flight. If storage fails, the game avoids awarding experience for an unpersisted defeat.
- The field journal can enumerate edit keys for the current world/layer using the pinned IndexedDB prefix-key API (maximum 4,096 keys per request) and display the synchronized count. This is an index/count view only; it does not yet reconstruct edited tiles into the renderer.
- The active-neighborhood selector is not yet a complete chunk cache or streaming scheduler. The pinned `blood-web` IndexedDB API exposes prefix key enumeration (`idb_keys`, capped at 4,096 results per request); chunk-local edit prefixes now make targeted edit-ledger retrieval possible, but the loader and renderer integration remain unfinished.
- Resource harvesting now writes both its original per-tile identity and a chunk-local edit key in one atomic IndexedDB batch. Chunk-local keys group edits by world, layer and 16×16 chunk, allowing future chunk loads to fetch only the relevant edit ledger.
- The renderer now overlays harvested tiles as depleted ground when their chunk's edit index is loaded. The current in-memory edit cache holds one player-centered chunk (256 tile flags, packed into four 64-bit words); it is not yet a multi-chunk cache.
- On movement, the game requests only the current chunk's edit-key prefix from IndexedDB (at most 256 entries), decodes row-major tile slots into the compact mask, and restores the depleted-ground overlay. Crossing a chunk boundary pauses movement until that chunk's edit-index request completes. A failed request leaves generated terrain available and does not fabricate edit state.
- This is an initial chunk-local edit loader and renderer overlay, not yet a 3×3 terrain cache, prefetch scheduler, or full chunk unload/reload system. Base terrain is still sampled directly from deterministic world coordinates during drawing.
- Defeated hostile manifestations now have their own persistence model. Structures, containers, NPC state, wildlife state, settlement changes and other world changes do not yet have persistence models.

These are implementation milestones, not claims that the complete open-world simulation is finished.

## Open questions — not approved canon

- The identity, origin and purpose of the player.
- The societies and civilizations that arose in each layer.
- Whether the primordial being classes (Firstborn, Shapers and Awakened) are biological, metaphysical, social or overlapping categories.
- The cause and agents of the Fracture.
- How travel between layers works and what it costs.
- Whether any layer is currently inaccessible or only difficult to reach.
