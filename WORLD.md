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

The current journal shows those three categories separately. Confirmed lines report only documented Echo counts. The Theory line remains an interpretation of Echo traces. The Contradicted line currently states that no discovered evidence conflicts with a recorded interpretation. Open canon questions stay unresolved.

Related discoveries should link to one another. A single source should not automatically settle a disputed historical claim.

## Current implementation mapping

The first prototype uses Echo tiles as a simple discovery signal. This is a temporary gameplay placeholder, not a complete representation of the Echo principle.

### Procedural geography

- Base geography is sampled from deterministic, multi-scale elevation, moisture and temperature fields. Local terrain features also use a continuous multi-scale detail field rather than independent per-tile coordinate hashing, reducing salt-and-pepper placement while preserving deterministic world-coordinate sampling across chunk boundaries.
- Six biome families are classified from those fields: grassland, forest, highlands, wetlands, desert and tundra.
- Terrain samples use global world coordinates so chunk partitioning does not alter the generated result.
- The current world bounds are 4096 × 4096 tiles, partitioned into 16 × 16 tile chunks.

### Deterministic weather foundation

- Local weather is derived from world seed, regional coordinates, day and dimensional layer.
- Current conditions include clear, wind, fog, rain and storm.
- Moisture and temperature influence the condition distribution; dry regions favor clear/wind and very moist regions favor rain/storm/fog.
- The current implementation displays the local condition in the expedition HUD. Fog and storms add one health point to hostile manifestations when they emerge. The saved movement-driven world clock also resolves dawn, morning, day, dusk and night phases in the HUD. Weather visuals remain incomplete; creature schedules are local deterministic routines, not a complete population simulation. Severe storms now make successful travel consume an additional world tick, shelter active travelers and wildlife at their home sites, and recalculate the day from the resulting saved tick total.

### Chunk and modification architecture

- Chunk identity, local tile indexing, world bounds and a bounded 3 × 3 active-neighborhood selector are implemented as deterministic helpers.
- Resource harvesting writes both an exact world/layer/coordinate record and a chunk-local edit record in one atomic IndexedDB batch before granting the resource. Successful harvests increment the in-memory edit count.
- Existing harvest records from earlier builds are lazily copied into the chunk-local index when the player next attempts to gather at an already-harvested location.
- `chunk_tile_at` maps a row-major 16×16 slot to world coordinates and samples the same deterministic terrain function used by the non-chunk world view.
- A previously recorded resource edit prevents that resource from being harvested again in the same world and layer.
- Echo discoveries are stored independently using exact world, layer and coordinate keys.
- Hostile manifestations use stable world/layer/coordinate identities. Their defeat is written to IndexedDB before experience is awarded; revisiting the same coordinate in that world layer checks the record and does not respawn a defeated manifestation.
- Manifestation checks and defeat writes are asynchronous and block movement/world switching/save operations while the record is in flight. If storage fails, the game avoids awarding experience for an unpersisted defeat.
- The field journal can enumerate edit keys for the current world/layer using the pinned IndexedDB prefix-key API and display the synchronized count. The renderer also overlays harvested tiles from the active chunk edit masks.
- The active neighborhood is implemented as a player-centered 3 × 3 chunk cache. It loads chunk edit ledgers, reuses overlapping entries during movement between chunks, and exposes cached terrain and edit masks to the renderer. Runtime performance and browser stress testing remain outstanding.
- Resource harvesting now writes both its original per-tile identity and a chunk-local edit key in one atomic IndexedDB batch. Chunk-local keys group edits by world, layer and 16×16 chunk, allowing future chunk loads to fetch only the relevant edit ledger.
- The renderer overlays harvested tiles as depleted ground across the loaded 3 × 3 neighborhood. Each chunk has 256 tile flags packed into four 64-bit words; the neighborhood holds nine such masks.
- The player-centered neighborhood loads up to nine chunk edit ledgers concurrently, each bounded to 1024 keys. Requests are clipped at the 256 × 256 chunk-world edges.
- When the player enters a different center chunk, the cache remaps and reuses every overlapping chunk mask. A one-chunk horizontal or vertical shift retains six of nine chunks and requests only the three newly exposed chunks; a diagonal shift retains four and requests five. Larger jumps reload the valid neighborhood.
- The renderer maps each visible tile to its correct neighborhood slot, including all eight surrounding chunks. Movement, saving, loading and layer/world changes are guarded while newly exposed chunk requests are pending; movement resumes when those requests settle. A failed ledger read invalidates the incomplete active-window snapshot rather than marking missing records as empty; the next movement retries the window load even if the player remains in the same center chunk. Runtime failure/recovery behavior still needs browser verification.
- Each active chunk now also carries a compact deterministic terrain snapshot. Five one-hot bitplanes (water, ground, forest, stone and Echo) encode all 256 base tiles; the renderer reads the cached category by chunk-local slot instead of recalculating terrain for every visible tile. Newly exposed chunks generate their terrain snapshot when entering the active window, while overlapping chunks retain their existing snapshots. The cache is in-memory; deterministic generation remains the source of truth after a chunk is unloaded and later regenerated.
- The 3 × 3 cache therefore holds base terrain, resource-edit masks, placed-campfire masks and storehouse-site masks. Entity simulation state is not yet cached.
- Defeated hostile manifestations now have their own persistence model. Campfires now have a coordinate-stable persistence model. Storehouse inventories, NPC conversations, wildlife observations and settlement visit stages now have coordinate-stable persistence records. Full simulation of those entities and other world changes remains outstanding.

These are implementation milestones, not claims that the complete open-world simulation is finished.

## Open questions — not approved canon

- The identity, origin and purpose of the player.
- The societies and civilizations that arose in each layer.
- Whether the primordial being classes (Firstborn, Shapers and Awakened) are biological, metaphysical, social or overlapping categories.
- The cause and agents of the Fracture.
- How travel between layers works and what it costs.
- Whether any layer is currently inaccessible or only difficult to reach.


### Persistent placed structures — campfires

- Campfires are stored as typed structure records in the owning chunk edit namespace, keyed by world seed, dimensional layer and row-major tile slot.
- Placement checks the exact key before writing. Duplicate placement is rejected without spending materials.
- Materials are deducted only after IndexedDB confirms the structure write. Storage/check failures do not consume wood or stone.
- Chunk loads enumerate resource-edit and structure keys together, then decode them into separate compact bitplanes. The 3×3 cache carries campfire masks alongside terrain and resource edits; overlap reuse preserves both.
- The map renders a placed campfire with a distinct marker, including when the player occupies its tile.
- This first structure type is persistent and visible. Storehouse inventories, settlement visit records, NPC conversations and wildlife observations now have persistence foundations; full entity simulation remains unimplemented.


### Persistent storehouses

- Storehouses are sparse deterministic fixtures derived from world seed, layer and world coordinates; the same world regenerates the same locations.
- A storehouse is interactable when the player occupies its tile. Its inventory is stored in IndexedDB under the owning chunk's typed container record.
- Inventory currently tracks wood, stone and food. Opening a never-used storehouse yields an empty inventory; no record is written until a transfer occurs.
- Deposit-all and withdraw-all use a write-before-apply transaction: player and container balances update in game state only after the IndexedDB write succeeds. Failed writes leave carried and stored balances unchanged.
- Movement closes the active storehouse panel; world/layer changes and save/load are blocked while a container operation is pending.
- Container location masks are decoded in the chunk snapshot; visible storehouse sites are deterministically regenerated from the world seed.


### Wildlife field observations

- Wildlife sites are generated deterministically from world seed, layer, coordinates and biome.
- Four provisional species names are assigned deterministically: Mossback grazer, Glasswing hare, Ashwood strider and Lumen fox.
- Interacting on a wildlife site checks an IndexedDB record keyed by seed, layer and exact coordinates. New observations store the species identifier; revisiting an observed site does not create a duplicate.
- The initial observation/discovery system has been extended with deterministic local roaming. Herds, feeding, breeding, territory, hunting and off-screen population simulation remain future systems.


### Persistent NPC encounters

- Deterministic traveler home sites are derived from world seed, dimensional layer and coordinates; their archetype/title is selected from the home biome.
- Travelers follow a compact five-position local route on species-like coordinate-derived cadence. Movement is deterministic from world tick and does not require per-frame persistence.
- The current encounter position is resolved back to one paired stable home coordinate before the conversation key is read or written. X and Y are selected from the same matching traveler, preventing an overlap from combining two different home identities. Conversation progress therefore follows the traveler rather than the tile currently occupied.
- Each traveler has a home-coordinate-stable IndexedDB record. First interaction creates conversation stage one; subsequent interactions advance through three authored dialogue stages, then remain at the final stage.
- Conversation progress is committed before the dialogue stage is applied to game state. A failed storage write does not advance the conversation.
- This is a persistent encounter/dialogue and local-movement foundation, not yet a complete NPC simulation. Provisional biome schedules, daily energy, and storm sheltering are implemented. Faction relationships, settlement ownership, branching quests and companion behavior remain unimplemented.


### Persistent settlement waystations

- Rare settlement waystations are deterministic, biome-named anchors placed only on walkable terrain and kept separate from the existing storehouse, wildlife and traveler fixture coordinates.
- Each anchor has a stable world-seed, dimensional-layer and coordinate identity. Its visit stage is stored in IndexedDB and committed before the corresponding dialogue is shown.
- Three short visit stages establish a persistent settlement-discovery interaction. This is not yet a full settlement simulation: population, ownership, construction, production, faction control, quests and settlement evolution remain unimplemented.


### Local wildlife movement and world clock

- Deterministic wildlife home sites now produce nearby roaming positions on a compact five-position loop. Species have different movement cadence, and animals do not cross impassable terrain.
- The simulation is movement-driven rather than real-time: each successful player step advances one world tick, while severe storms add one additional tick; the day is recalculated from the resulting saved tick total. Rest advances to the next day boundary.
- The world tick is included in save data. Older saves without this appended field load with tick zero.
- Wildlife movement is derived from seed, layer, home coordinate, species and world tick, so it requires no per-frame writes and reproduces after reload. During severe storms, active wildlife shelters at its home site.
- This is a lightweight local behavior foundation, not full ecology: feeding, herding, breeding, hunting, territory and off-screen population simulation remain unimplemented.


### Local traveler movement

- Traveler fixtures now move around their deterministic home sites on a five-position route. Their cadence varies by home coordinate, world seed and dimensional layer. Biome schedules govern their active hours; a deterministic energy need declines during the daily routine, reaches a rest threshold, and resets after overnight rest. Severe storms also keep travelers at home.
- Each candidate position is checked against walkable terrain; a blocked step returns the traveler to its home coordinate.
- The renderer and interaction system resolve travelers at their current world-tick position.
- Encounter lookup resolves the moving position back to the stable home coordinate, so IndexedDB conversation identity and biome-derived title do not change as the traveler moves.
- This is local deterministic movement with provisional schedules and storm sheltering. Needs, faction relationships, settlement ownership, branching quests, companions and off-screen simulation remain unimplemented.


### Movement-driven day phases

- The saved 24-tick world day is divided into five deterministic phases: dawn, morning, day, dusk and night.
- The current phase is derived directly from the persisted world tick and displayed in the expedition status panel. It therefore survives save/load without a separate phase record.
- Rest advances to the next day boundary, returning the phase to dawn. This is a textual time-of-day indicator; lighting, sky transitions and phase-specific creature schedules are not implemented.
