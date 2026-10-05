# Terrain

Tile types beyond Rock/Floor, each with its own walkability rule (`DungeonGrid.IsWalkable`/`TileType`). The [[Map Generation|Map-Generation#water--lava-pools]] pass emits natural **water and lava pools** now (2026-09-09) — Chasm / Holy / Unholy Ground still aren't generated, and any of the five can be hand-placed with a dev-only Build-menu tool ("[Dev] Terrain" buttons — `BuildMode.PlaceWater`/`PlaceLava`/`PlaceChasm`/`PlaceHolyGround`/`PlaceUnholyGround`/`PlaceFloor`/`PlaceRock`). As of 2026-09-08 that tool (`DungeonGrid.DevPaintTerrain`) repaints **any** non-room, non-Bedrock tile freely into any of those types — including back to plain Floor or Rock — via the same unconditional `Editor*` painters the [[Level Designer]]'s Map Design menu uses (previously it only worked on bare Rock). Bedrock stays its own separate "wall" tool (`SetBedrock`). This works over the network too — the host runs `DevPaintTerrain` and the tile change replicates like any other. Since 2026-10-05 the tool is **Editor / development-build only**: the buttons are hidden in a release build, and a release host ignores the client's terrain/bedrock paint requests. The [[Level Designer]] also paints them properly, and has a **Bridge** tool there.

- **Water** — undeep: every creature can wade through it except Imps, who need a [[Bridge|Rooms#bridge]] to cross. Real animated tile (scrolling water) as of the dungeon_pack art pass.
- **Lava** — undeep in principle, but nothing in the game is fire-resistant yet, so it's impassable to everyone, Imps included, until a Bridge is built on it. Real animated tile (pulsing glow). A [[downed body|Combat#downed-bodies-and-defeat]] left at rest on Lava is killed permanently (carrying one *over* it is fine).
- **Chasm** — deep, sunk one full grid level like a [[Jail|Rooms#jail]]'s own pit, with a scatter of spikes at the bottom. Never walkable by anyone, and a Bridge can never be built across it. Also permanently kills a downed body dropped into it.
- **Holy Ground** — white, with a golden 8-pointed star at its center. Walkable by everyone, same as Floor, but can never be Claimed and territory can't grow *through* it either — it's a hole in the claimable map, not just a tile that itself refuses ownership.
- **Unholy Ground** (2026-09-08) — Holy Ground's dark counterpart: near-black tile, dull-red 8-pointed star. **Mechanically identical to Holy Ground for now** (walkable by all, unclaimable, blocks territory growth); a deliberate placeholder, its real identity (evil-creature favour, ritual ground, …) still TBD. A networked client now also rebuilds the star and Chasm spikes locally — previously those decorations only ever built host-side.
- **Bedrock** — a Rock wall variant rather than a new tile type: permanently unminable (`RequestDig`/`RequestReinforce` both refuse it outright), darker than a reinforced wall.

## Visuals (2026-10-05)

- **Water** — each tile's flat quad is swapped for a subdivided grid (`WaterWaveMesh`) whose height follows a two-wave sine sum in world space, so ripples flow across a whole pool rather than stopping at tile borders; a second, differently-scrolling shimmer layer sits on top of the scrolling base map.
- **Lava** — scrolling base map + pulsing emissive cracks, and every tile gets its own small rising-bubble particle effect (`LiquidParticles`) on a long random timer so pools don't bubble in sync.
- **Wall torches** — KayKit's `torch_lit` prop on a sparse, deterministic ~1-in-3 subset of **Reinforced** walls that border Floor — a keeper's fortified frontier (no torches on plain rock, bedrock or resource walls). Appears whether the wall is reinforced next to dug floor or floor is dug next to it, and drops with half-wall mode. Assets live in `Resources/Dungeon/Props/`.
- Fog of war can make any of this read as plain Rock until it's scouted — see [[Fog of War|Fog-of-War]].

All code-generated, offline-compile-clean, not yet checked in the Editor.

## Pathfinding

`DungeonGrid.IsWalkable`/`GetReachableFloorDistances` and `AStarPathfinder.TryFindPath` all take an `isImp` flag (default `false`) rather than duplicating pathfinding per creature type — only Impling-specific call sites pass `isImp: true` (movement planning, the job board's worker-distance queries, spawn-location checks, and the Impling-only deposit/haul queries on Treasury/Tavern/Slime Hatchery); every other creature agent is unaffected.
