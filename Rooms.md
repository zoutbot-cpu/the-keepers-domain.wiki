# Rooms

Nine room types, all placed like Lair (drag a footprint) unless noted otherwise, and all sellable through the same generic Sell tool (`LairManager.TrySellRoom`, regardless of which manager actually owns the sold room) — see Selling, below.

- [[Lair]]
- [Treasury](#treasury)
- [Slime Hatchery](#slime-hatchery)
- [Tavern](#tavern)
- [Training Room](#training-room)
- [Library](#library)
- [Jail](#jail)
- [Conversion Class](#conversion-class)
- [Bridge](#bridge)

Most room types merge cleanly when a new placement, dragged directly against an existing room of the same type, would together still form a clean rectangle — the room's internal structure (shrine, bookcases, dummies, fence, ...) recenters/recomputes for the new overall shape rather than the extension just sitting there as plain floor. A drag that doesn't complete a rectangle with any single existing room of that type (an L-shape, or not touching one at all) just places its own separate room instead.

As of v0.0006 every keeper has its **own** set of the nine room managers (see [[Multiplayer]]) — a keeper can only sell its own rooms; room IDs are minted in disjoint per-owner bands so one keeper's Sell can never tear down another's tiles. A hostile creature destroying an enemy room routes through the owning keeper's manager.

## Selling

Selling refunds gold: each cleared tile pays back that room type's own cost-per-tile (e.g. selling 4 Lair tiles refunds 4×5=20 gold), deposited into the Treasury the same way spending charges it — into whatever tiles have room, no particular order. If the Treasury has nowhere to put it, the excess is simply lost rather than blocking the sale. A sold room's own *stored* contents (Treasury gold, Tavern bacon, Jail prisoners) are separately lost, not refunded — only the placement cost comes back.

## Lair

See its own page: [[Lair]].

## Treasury

Player-buildable, placed exactly like a Lair. Each tile stores up to 500 gold independently and shows the current amount as a small flat number label on the tile's own gray-fill/gold-border surface. The game starts with one already placed north of the Throne Room, off its own single-tile corridor, exactly as if the player had built it themselves.

## Slime Hatchery

Slimes are bred here in a chicken-coop-like box — food for barbaric creatures.

- Minimum size: 3x3, with the chicken coop box structure occupying the middle tile (or the square one tile in from each edge on the top-right corner, if there's no single middle tile).
- Breeds 1 slime every 2 seconds, capped at 1 slime per tile the room occupies. Slimes wander freely within the hatchery's own tiles and disappear if they ever end up off those tiles (e.g. the hatchery is sold).

## Tavern

Offer up slimes to the gods of good taste, and receive bacon instead — food for intelligent creatures. Renamed from "Bacon Beacon" in v0.0005.

- Minimum size: 4x4, with a shrine occupying the middle 2x2 — a real dungeon_pack "bacon beacon machine" prop (falls back to a primitive dais+two-tubes shape if that mesh hasn't been built locally yet).
- Implings transport slimes here to convert them to bacon: 1 slime = 4 bacon.
- **Bacon storage is one shared pool per room (the "tank" at the shrine), not a counter per tile** (reworked in v0.0005) — capacity is still `12 × (number of tiles adjacent to the shrine)`, the same total capacity the old per-tile model added up to, just tracked as one number with one label floating above the shrine instead of a number on every tile.
- Real wood floor texture on every tile; a decorative bar-counter prop ("inn bar") sits along the room's south edge, one per room — purely cosmetic, added in v0.0005.
- Same merge-on-adjacent-placement rule as Slime Hatchery — extending an existing Tavern recenters the shrine and resets the tank to empty for the new shape (any bacon stored at the time is lost, same as selling the room would lose it).

## Training Room

Where non-Imp units train to gain exp — Imps get their exp from mining instead, so this room has no effect on them.

- No minimum size. 20 gold per tile.
- Real tatami floor texture (v0.0005) and real training-dummy meshes (post/crossbar/target, falls back to a primitive stick-figure dummy if the mesh hasn't been built locally yet), arranged in a brick pattern reverse-engineered from grid examples rather than a simple formula — see `TrainingRoomManager.GetStructureCoords` for the exact row/column rule if you need the details.
- Grants +20 exp every 2 seconds to whichever non-Imp unit is training here. Dummy tiles are blocked to pathfinding — a training creature stands one tile off to the side, alternating between dummies rather than standing in one spot.

## Library

Where intelligent creatures (Warlock, so far) do research to gain exp.

- No minimum size. 20 gold per tile.
- Real parquet floor texture (v0.0005) and a real bookcase module mesh (17 individually colored book spines) placed once per bookcase-row tile, non-uniformly scaled to read as a connected run of shelving — falls back to one stretched primitive box per row if the mesh hasn't been built locally yet.
- A bookcase structure occupies every OTHER row of tiles that isn't on the room's own outer edge — the interior rows in between are left as a walkable aisle, not a third row of shelving. Bookcase tiles aren't walkable; every other Library tile is.
- Grants +5 exp every 2 seconds to whichever intelligent unit is researching here.

## Jail

Storage for defeated creatures the player wishes to keep — a pit sunk into the middle of the room, ringed by a walkable walkway with a low fence and one staircase-and-gate entrance. Attracts the [[Maze Rattler|Maze-Rattler]].

- Hard 5x5 minimum footprint. 20 gold per tile. Unlike every other room, a Jail's footprint doesn't need to be pre-dug — placing it on undug Rock digs and claims those tiles as part of placement itself.
- The pit is inset exactly 1 tile from every edge of the room's own footprint, sunk one full grid level below the surrounding ground (render-only — walkability never looks at Y position).
- **Capture** happens three ways now:
  - Dropping a carried *live* Gremlin/Warlock/Maze Rattler/Elf onto a pit tile via the Grab hand — the creature is destroyed and becomes inert `JailedPrisoner` data (kind, name, level, alignment flag, pit tile) shown as a tiny gray blob.
  - An **Imp hauling a knocked-out enemy** in (the Capture Enemy job — see [[Combat]]), or the Grab hand dropping a *[[downed body|Combat#downed-bodies-and-defeat]]* on a pit tile — here the creature's own capsule stays parked in the pit as the prisoner instead of a blob.
  - Impling and Bean Counter itself can't be jailed. A full or unreachable Jail falls through to a normal drop-in-place.
- A held prisoner **self-heals** while jailed: an instant **+10% MaxHP** on entry, then **+5% MaxHP/min**, visible on its health ring.
- The `JailedPrisoner` bookkeeping and the Jail → Conversion Class pipeline are the same regardless of which capture path was used.
- Selling a Jail that's holding prisoners loses them, same as everything else stored in a room.

## Conversion Class

Where jailed creatures get lectured out of existence — a Bean Counter periodically pulls a random prisoner out of whichever Jail is holding one and tortures it into either joining the Keeper or breaking down into something worse.

- Hard 4x5 minimum footprint (either orientation). 20 gold per tile.
- A bench structure sits on every OTHER interior column (Library's own bookcase algorithm, axis-swapped) — aisle columns between benches stay walkable. One wall board with a procedural broccoli icon sits on the room's east ring column, purely cosmetic.
- **The one room still on primitive-cube art** — every other room got real dungeon_pack meshes/textures by v0.0006. May be reworked before it gets real art.
- **Torment** (`ConversionClassManager.TryTormentRandomPrisoner`, triggered by a Bean Counter partway through a lecture session): pulls one random prisoner out of any Jail, then rolls a per-creature-kind chance to join. All placeholder, unbalanced numbers:
  - **Evil alignment** (Gremlin/Warlock/Maze Rattler/Elf — the only alignment anything can have today): Gremlin 80% join, Warlock 30% join, Maze Rattler 55% join, anything else (including Elf) 50% join. On success it rejoins the domain as a fresh instance of its own kind. On failure it transforms into an [[Elf]] instead.
  - **Good alignment**: real, correct code, but nothing in the game can produce a Good creature yet, so this branch never actually fires today. On success it would rejoin like any Evil success; on failure it "explodes into gold coins" instead (50 gold per level, deposited to the Treasury).

## Bridge

The only way across Water/Lava for creatures that can't otherwise cross them — see [[Terrain]]. Builds only on top of Water/Lava tiles.

- Placed with a line paint gesture (not a drag-a-rectangle) — locks onto whichever axis the drag first moves toward, so an unsteady drag still comes out as a clean straight line. 15 gold per tile, instant, no minimum-size concept.
- A placement must start adjacent to already-Claimed floor, and can keep extending tile-by-tile from there. Unlike every other room, each bridge tile is tracked as its own independent room (never merged into a bigger rectangle) — that's what lets a single Lava tile decay on its own.
- A bridge over Lava decays back to unbridged Lava after 5 minutes, no refund. A bridge over Water never decays.
- **Save/load**: `BridgeManager` implements `IRestorableRoomManager` like every other room manager — a saved bridge tile (a `Water`/`Lava` tile carrying a `Bridge_` roomId) rebuilds as a real plank mesh via `RoomReconstruction`, one call per tile. Gold- and adjacency-free on restore.
- The [[Level Designer]] has a **Bridge** tool (in the Map Design menu, not Rooms) — paint it over Water/Lava, single-tap or drag, no adjacency rule. `BridgeManager.EditorPaintBridgeTile` is the shared entry point for the tool and for save reconstruction.
