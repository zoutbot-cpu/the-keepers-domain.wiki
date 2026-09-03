# Multiplayer (basics)

v0.0006, "Multiplayer Basics," splits the single-player gameplay stack into **one per keeper**. This is the *systems* half of multiplayer — **there is no netcode** (it's per-keeper systems in one local process) and **no AI** drives the non-local keepers. See [[Combat]] for the netcode plan.

## Per-keeper systems (`KeeperContext`)

Each player in the loaded roster gets a full **`KeeperContext`** (`Assets/Scripts/Core/KeeperContext.cs`) — its own:

- `BuilderJobBoard` (task lists)
- `Portal` + recruit pools
- `ThroneRoom` (mana pool, seeded from `LevelPlayerData.StartingMana`)
- the nine [[room|Rooms]] managers (`TreasuryManager` holds *that keeper's* gold)
- the six creature spawners

— all layered on the **one shared `DungeonGrid`**. `GameBootstrap.BuildWorld` builds a `KeeperContext[]` (exactly one for a freshly generated map, so single-player behaves identically to before) and stores it as `KeeperContext.All`.

### Routing

- The shared grid's dig/reinforce/build/claim/room-damage events carry the acting owner; each `BuilderJobBoard` early-returns on a mismatch.
- Territory growth (`BordersClaimedTile(coord, ownerId)`), the auto-reinforce sweep, and `CanBuildRoomOn(coord, ownerId)` are all per-keeper.
- Room IDs are minted in disjoint bands (`ownerId * DungeonGrid.RoomIdOwnerStride`) so one keeper selling a room can't tear down another's tiles. `LairManager.TrySellRoom` rejects tiles that aren't its keeper's; hostile cross-owner room destruction (an unhappy creature) routes through `KeeperContext.TrySellRoomAt` to the owning keeper's manager.
- Spawner population caps (`MeetsJoinRequirements`) count only that keeper's creatures via `<Species>Agent.CountForOwner(ownerId)`.

## Creature ownership

Every live creature now carries an owner — `Creature.OwnerId`, the same int player index [[tiles|Grid-Jobs-Economy]] and reinforced walls use (0 = the implicit single player; `DungeonGrid.OwnerColors` maps it to a color). Set once from each agent's `Initialize` via `Creature.SetOwner`. Recruits, Imp summons, and [[Conversion Class|Rooms#conversion-class]] outcomes default to the acting keeper. Save/load round-trips it (`LevelCreatureData.OwnerId`).

This closes the long-standing gap noted through v0.0005 ("no live creature agent carries an owner field yet"). `DungeonGrid` gameplay actions also stamp `TileState.OwnerId` now (`ClaimTile`, `CarveRoom`/`CarveRect`, `CompleteReinforce`, `TryAssignBridgeRoom`) — before this a live-claimed tile kept `OwnerId` at its Rock default (`-1`) and never tinted.

### Health / owner ring

A flat "donut" at every creature's feet (`CreatureHealthRing`, built from primitive cubes like `DungeonGrid.BuildHolyGroundStar`) that doubles as the ownership marker and the health bar:

- **8 equal segments**, each worth `MaxHP / 8`; `ceil(HP / MaxHP × 8)` are lit.
- Dark-gray track always visible underneath; lit segments fill with the owner's color (`DungeonGrid.GetOwnerColor`).
- Not parented to the (variably-scaled) capsule — it follows the creature's X/Z at a fixed floor Y each frame so it stays flat on the ground.
- With [[combat|Combat]] now able to lower HP, the segments actually drain in a fight. The [[Throne Room|Throne-Room]] carries a scaled-up version, hidden while at full HP.

On a multi-keeper level, reinforced-wall orbs, health rings, and claimed floor all render in each player's own color (`grid.OwnerColors` from the roster palette, `TintFloorByOwner = true` when `specs.Length > 1`). A single-player game keeps the plain green `PlayerColor` with tinting off.

## Local player + debug switcher

Input (`TileInteractionController`), the grab hand (`MinionGrabController`), the HUD (`BottomMenuBar`), and the camera are built once and bound to the **local player (owner 0)** via `LocalPlayerController`. Grab and Sell are restricted to your own creatures/rooms.

On a multi-player level, `BottomMenuBar` shows a **player switcher** (P1..PN, also number keys **1–9**) — `LocalPlayerController.SetActivePlayer` aborts any in-progress gesture, repoints all four systems at that keeper's `KeeperContext`, and recenters the camera on its Throne Room. **Gameplay stays single-player; the switcher is a testing aid** so each roster can be inspected during development.

- The view opens on the **local player's Throne Room**, not the map's geometric middle.
- Pan bounds stay anchored to the map center (never the opening position), and `panMargin` scales to `max(W, H) × CellSize / 2 + 10` for a loaded level (which can be up to 256 tiles per side) instead of the fixed `22.5` a freshly generated map uses.

## Not done

- **No opponent AI** — non-local keepers' creatures act autonomously (claim a Lair, eat, train, roam) but nothing *directs* them.
- **No netcode** — real online play (host-authoritative is the intended model) is a separate track that hasn't started. See [[Combat#netcode-not-started]].
- **Structure owner retint** — reassigning a Throne Room / Portal owner in the [[Level Designer]]'s Edit mode updates saved data but doesn't retint the throne visual live.
