# Terrain

Tile types beyond Rock/Floor, each with its own walkability rule (`DungeonGrid.IsWalkable`/`TileType`). No real map generator exists yet, so today these are placed with a dev-only Build-menu tool (`BuildMode.PlaceWater`/`PlaceLava`/`PlaceChasm`/`PlaceHolyGround`/`PlaceBedrock`, "[Dev] Place ..." buttons) that paints a bare Rock tile directly into one of them, free of charge — a placeholder standing in for real procedural placement later. The [[Level Designer]] paints them properly (Map Design menu), and has a **Bridge** tool there too.

- **Water** — undeep: every creature can wade through it except Imps, who need a [[Bridge|Rooms#bridge]] to cross. Real animated tile (scrolling water) as of the dungeon_pack art pass.
- **Lava** — undeep in principle, but nothing in the game is fire-resistant yet, so it's impassable to everyone, Imps included, until a Bridge is built on it. Real animated tile (pulsing glow). A [[downed body|Combat#downed-bodies-and-defeat]] left at rest on Lava is killed permanently (carrying one *over* it is fine).
- **Chasm** — deep, sunk one full grid level like a [[Jail|Rooms#jail]]'s own pit, with a scatter of spikes at the bottom. Never walkable by anyone, and a Bridge can never be built across it. Also permanently kills a downed body dropped into it.
- **Holy Ground** — white, with a golden 8-pointed star at its center. Walkable by everyone, same as Floor, but can never be Claimed and territory can't grow *through* it either — it's a hole in the claimable map, not just a tile that itself refuses ownership.
- **Bedrock** — a Rock wall variant rather than a new tile type: permanently unminable (`RequestDig`/`RequestReinforce` both refuse it outright), darker than a reinforced wall.

## Pathfinding

`DungeonGrid.IsWalkable`/`GetReachableFloorDistances` and `AStarPathfinder.TryFindPath` all take an `isImp` flag (default `false`) rather than duplicating pathfinding per creature type — only Impling-specific call sites pass `isImp: true` (movement planning, the job board's worker-distance queries, spawn-location checks, and the Impling-only deposit/haul queries on Treasury/Tavern/Slime Hatchery); every other creature agent is unaffected.
