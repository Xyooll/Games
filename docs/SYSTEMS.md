# System Status — The First Expanse

This page is an implementation inventory, not a promise that the complete game is finished. The game source is split into seven Blood files in the shared `game` namespace; see [Architecture](ARCHITECTURE.md) for module ownership.

## Implemented foundations

- **Save/load concurrency:** Save and load requests are mutually exclusive; player actions are blocked while either operation is pending, and pending state clears on success or failure.

- **Shared progression:** Echo discoveries and hostile defeats award experience through the same threshold-based level-up function; each level increases maximum health and restores health.

- **Discovery journal integrity:** The journal reports only the player's documented Echo count as confirmed evidence; pre-existing cosmological claims are no longer presented as player-confirmed facts. Its interpretation of Echo traces is explicitly labeled as theory. Confirmed, Theory, and Contradicted lines are kept separate. The Contradicted line currently records that no discovered evidence conflicts with a recorded interpretation; it does not settle open canon questions.

| System | Current implementation |
|---|---|
| World generation | Deterministic multi-scale elevation, moisture, temperature, six biome families, region and terrain classification; smooth local detail field for spatially coherent terrain features |
| World bounds | 4096 × 4096 tile coordinate space; 16 × 16 tiles per chunk |
| Chunk cache | Player-centered 3 × 3 cache, compact terrain snapshots, edit/structure/container/defeated-manifestation masks, overlap reuse; failed ledger reads invalidate the incomplete window and remain eligible for retry in the same center chunk instead of being treated as empty data |
| Resource persistence | Atomic per-tile and chunk-local records written together with the player save slot; lazy migration of older harvest records |
| Hostile persistence | Coordinate-stable defeated-manifestation records, also indexed in the owning chunk ledger so defeated sites stay hidden after reload |
| Campfires | Persistent typed structure records; duplicate prevention; write-before-deduct crafting |
| Storehouses | Deterministic walkable sites; persistent wood/stone/food inventory; transactional deposit/withdraw |
| Wildlife | Deterministic biome-sensitive sites, four provisional species, local deterministic movement, persistent observations keyed by paired resolved home coordinates, avoiding mixed identities when roaming paths overlap, and species-specific daily activity windows (day-active grazers/hares, dawn/dusk striders, nocturnal foxes) reflected in tile presentation. Wildlife shelters at its home site during severe storms. Legacy observations stored under encounter-coordinate keys remain in existing browser saves; new observations use stable identity. |
| Travelers | Deterministic biome-derived travelers, local deterministic routes, stable home identity, persistent three-stage dialogue/familiarity milestones with bounded progression, and provisional biome-specific daily schedules, deterministic daily energy/fatigue that restores after overnight rest, and visible resting states; travelers shelter at home during severe storms. Route offsets are clamped at the minimum playable X/Y boundary. Familiarity is not yet an affection, loyalty, or faction score. |
| Settlement waystations | Deterministic anchors and persistent three-stage visit progression |
| World clock | Movement-driven saved ticks, 24 ticks per day, dawn/morning/day/dusk/night HUD phase; full-day camp rest requires standing on a persisted campfire and is blocked during pending storage operations |
| Weather | Deterministic clear, wind, fog, rain and storm states; fog/storm hostile modifier; severe storms add one world tick to each successful movement step |
| Browser shell | Blood WebAssembly island, responsive HTML/CSS presentation, eight-direction keyboard and touch controls |
| Local saves | Browser-local save/restore with legacy clock migration; mount restores an existing save; inventory-changing actions write the player slot in the same IndexedDB transaction as the world record; load distinguishes a missing save from a storage error |

## Incomplete systems

| System | Remaining work |
|---|---|
| Terrain/world | Seamless blended terrain transitions; complete hybrid generation and streaming validation |
| Chunk lifecycle | Failed ledger reads now invalidate the active snapshot and are retried on subsequent movement; runtime/performance benchmarking and browser stress testing |
| Ecology | Species-specific daily activity cycles and storm sheltering govern local roaming and active/resting tile presentation; feeding, herding, breeding, hunting, territory, population lifecycle and off-screen simulation remain |
| NPC simulation | Daily schedules, storm sheltering, active/resting behavior, deterministic daily energy/fatigue, and bounded persistent familiarity milestones are implemented; hunger/thirst, defined faction behavior, branching quests, companions, and deeper settlement relationships remain |
| Settlements | Population, ownership, construction, production, faction control and evolution |
| Time and weather | Continuous or autonomous simulation and sky transitions; movement-driven day phases now tint the map and deterministic weather adds fog/rain/storm presentation treatments |
| Gameplay | Full quest/discovery content, broader crafting/equipment/abilities, balance and progression |
| Dimensional layers | Full content and distinct gameplay across all five layers; transitions now search for a nearby walkable arrival tile in the destination layer |
| Audio/accessibility | Sound, comprehensive mobile usability and full accessibility review; keyboard focus, reduced-motion and high-contrast CSS foundations are implemented |
| Quality assurance | Local check/test/lint, WASM/site build, and desktop plus 390×844 touch playthroughs cover the MVP acceptance list in [ACCEPTANCE.md](ACCEPTANCE.md). Remaining QA is limited to out-of-scope systems and release authorization |

## Scope discipline

The lists above describe current implementation and known gaps. They do not authorize new game mechanics. Unresolved mythology and design decisions remain in [the World Codex](../WORLD.md) as open questions until explicitly approved.


- NPC route movement is clamped to the playable world bounds on all four edges; regression coverage exercises the minimum and maximum boundaries.
