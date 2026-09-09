# Map Generation

`MapGenerator.Generate(MapGenSettings)` (`Assets/Scripts/LevelDesigner/MapGenerator.cs`) builds a fair, **seed-reproducible** [`LevelData`](Level-Designer) — one [[Throne Room|Throne-Room]] with an attached Portal Room per player, a minimal starting domain each, a resource-wall scatter, and irregular [[water/lava pools|Terrain]] — all *equal between keepers by construction*.

It emits a `LevelData`, not a live grid, so the result rides every existing load path unchanged: `GameBootstrap.BuildWorld`'s loaded-level branch, per-owner room reconstruction (`RoomReconstruction`), the [[Level Designer]]'s own loader, and JSON [[save/load|Saving]]. New generator features (Chasms, fauna, treasure props, the other economy rooms) are just more to add to the same `LevelData`.

## What it places

**Per player:**

- A **Throne Room** (5×5, 3×3 platform) with an **attached Portal Room** (3×3) one tile east, joined by a corridor — same geometry as the hand-built starting layout.
- A minimal starting domain: a **3×3 Treasury** to the south and a **4×4 Lair** to the north, each off a one-tile corridor. Every other economy room is player-built.
- **Four starting Imps** on the Throne platform ring.
- Starting gold / mana from `MapGenerator.StartingGoldPerPlayer` / `StartingManaPerPlayer` (1500 / 200).

**Map-wide:** a **Bedrock border** all round (same as a blank Level Designer map). Rock everywhere else — including a contested centre the keepers dig toward.

## Fairness by symmetry

The whole per-player layout — kit *and* resources — is a clean grid-aligned rotation of one local template (throne centre at the local origin, +X toward the Portal):

| Players | Spawns | Rotations |
| --- | --- | --- |
| 1 | map centre | 0° |
| 2 | mirrored east / west | 0° / 180° |
| 3 | three of the four corners (4th left as rock) | 0° / 90° / 180° |
| 4 | the four corners | 0° / 90° / 180° / 270° |

## Resources — equal by construction

A bag of `GoldWallsPerPlayer` / `RegeneratingGoldWallsPerPlayer` / `ManaCrystalWallsPerPlayer` veins (default **12 / 3 / 24**) is rolled once from the seed in the *local* frame and Fisher-Yates shuffled. Each candidate cell is only committed if it is valid — in bounds, clear of the bedrock-border keepout and a Chebyshev-radius **neutral core** at the map centre, still plain rock, no collision — for **every** player's rotated transform. Then the identical vein is stamped into all of them, so every keeper receives the exact same count and geometry.

Gold-vs-mana yield is balanced by count: a `GoldWall` drops ~200 gold and a `ManaCrystalWall` ~100 mana (see [[Grid, Jobs & Economy|Grid-Jobs-Economy#resources]]), so 12 gold walls (~2400) ≈ 24 crystal walls (~2400) per player. `RegeneratingGoldWall` is a small renewable bonus on top, not part of the balance. Tune the three counts on `MapGenerator`.

This is a **separate path** from the legacy `GameBootstrap.ScatterResourceWalls` (a fixed-seed per-tile probability roll) that still runs on the truly-from-scratch single-player map.

## Water & lava pools

`WaterPoolsPerPlayer` (3) + `LavaPoolsPerPlayer` (2) bodies per player, grown as **irregular blobs**: random frontier accretion to a target size (`Water/LavaPoolMin/MaxTiles`), then a light smooth — two fill passes round out concavities (a gap with ≥ 3 blob neighbours joins), one shave pass trims the stringy tendrils the raw walk leaves — so they read as natural lakes, not rectangles.

Same fairness rule as the veins: a **whole blob** is only committed if every one of its cells is valid — in bounds, off the border keepout, clear of the kit buffer and vein shore, still plain rock, no cross-transform overlap — for **every** player, then stamped into all of them. It runs *after* the resource scatter, so:

- a pool never laps against the kit — a **2-tile buffer** around every claimed-floor tile (throne / portal / corridors / rooms);
- every vein keeps a **1-tile mineable shore**, so a lake can't seal a vein off from being dug;
- pools flow *around* veins rather than burying them.

Both Water and Lava [[gate Imp movement until bridged|Terrain]], so counts stay modest. All tunable on `MapGenerator`.

## Reachable from three places

All in `GameBootstrap`:

- **Main Menu → "Skirmish (generated)"** — offline, 2 keepers, random seed (logged to the console). No opponent AI exists yet, so the rival's creatures just run their own autonomous behaviour — combat still triggers on contact, since keepers default to Aggressive.
- **Multiplayer lobby → Procedural map** — `BuildHostGame` now generates an N-keeper map for the connected player count. Previously the Procedural option built a single-keeper `BuildWorld(null)` world. (The [[lobby|Multiplayer#online-v00080]] is still 2-player capped.)
- **[[Level Designer]] → Level Properties → "Generate Map"** — a seed field (+ Randomize) and a button that loads the generated `LevelData` straight into the editor to inspect, tweak, and save under its own name (then play it via the lobby's map picker, or export it as `level1`).

Generated map size scales with player count: **64 / 80 / 96**.

## Not generated yet

Chasms and Holy / Unholy Ground (see [[Terrain]]), the other four economy rooms, fauna, treasure props. Each is just more to add to the same `LevelData`.

Also: in the Level Designer *preview*, player 2+'s Treasury/Lair render as placeholder cubes (the editor uses one shared room-manager set owned by player 0) — a pre-existing limitation for any multi-owner level, not specific to generated maps. The data is intact; playing or re-saving the map is unaffected.

---

*Shipped 2026-09-08; water/lava pools added 2026-09-09 (offline-compile-clean; not yet Editor/MP-verified).*
