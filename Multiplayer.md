# Multiplayer

**v0.0006, "Multiplayer Basics"** split the single-player gameplay stack into **one per keeper** (the *systems* half). **v0.0008, "Multiplayer Lobby + online play"** put a real Relay connection under it — two builds now connect over the internet through a lobby, with the client running the host's real UI over a render-only replicated world. **Combat and the full simulation still run host-only** (M3, not started); there's still **no opponent AI** and the session is **2-player capped**.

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

## Online (v0.0008)

Host Game / Join Game open a **lobby** (Netcode for GameObjects 2.13.2 over a Unity **Relay** session — the join code is the room). Everyone readies up, the host picks the map, and on Start the host builds the one authoritative world (`GameBootstrap.BuildHostGame`); the client gets a **render-only world** — grid, rooms, creatures (as `CreatureNetView` ghosts), and the per-keeper HUD all stream from the host, the client simulating nothing.

- `NetGame` is the session-lifetime networked object: a one-shot tile snapshot to each joining client (throttled — a one-frame full-grid dump overflows a real Relay send window), then per-tile deltas off `DungeonGrid.TileChanged`. `KeeperNetState` mirrors each keeper's gold / mana / bacon / Throne HP + claim/repair job counts for the client HUD.
- Client **actions** round-trip as server RPCs: queue/cancel dig, summon impling, reinforce, sell, recruit, paint bridge, dev terrain, toggle dig-pause / auto-reinforce.
- `Tools > Quick Build` produces a zipped Win64 tester build; `level1` is packaged in the build so every client starts from the same 96×96 map. **Host and client must run builds from the same commit** — protocol skew shows up as a size-mismatch on join.
- The lobby's **Procedural** map option now runs the [[Map Generation|Map-Generation]] pass for the connected player count (`BuildHostGame`) — a fair, symmetric, seed-based N-keeper map. Previously it built a single-keeper `BuildWorld(null)` world.

### Client read-only panels

The client has no `KeeperContext`/`BuilderJobBoard`, so `BottomMenuBar`'s panels are rebuilt from state already on the wire:

- **View-mode inspect + Creatures roster** — from `CreatureNetView.All` + its netvars: species, owner, level, HP, and a coarse **activity bucket** (Idle / Moving / Working / Hauling / Fighting / Fleeing / Leaving / Down, mapped host-side from each agent's task enum + combat state). Names and precise task strings aren't replicated (deliberately no `NetworkVariable<FixedString>` on a per-creature object).
- **Tasks list** — the cancelable Dig / Reinforce / Build lists from a throttled scan of the replicated grid for tiles this keeper queued (`TileState.IsQueuedFor*` / `QueuedByOwnerId`); the cancel button uses the existing RPCs. Claim/repair jobs aren't tile-flagged, so only their **counts** ride across (on `KeeperNetState`).

### Pause and vote to Save and Quit

`NetGame.Paused` (either player toggles it — host directly, client by RPC) drives `Time.timeScale` on **both** sides, so the host sim and the client render freeze. The bottom bar's **Pause** button (shown only in a networked session) opens `NetPauseScreen`, a modal overlay that hides the rest of the HUD. From it: **Resume**, **Leave (no save)**, or a **Save & Quit vote** — a `NetworkList<ulong>` of voter client-ids against a `PlayerCount` netvar; once every connected player has voted, the host writes the mid-game save (`GameBootstrap.SaveGame` — see [[Saving]]) and everyone drops to the menu. Unpausing clears pending votes; a disconnect prunes that voter.

### Resuming an online save

`LobbyScreen`'s map picker already lists every file in the Levels dir, so `savegame` shows up there after a Save & Quit — labelled **"Resume saved game"**. Picking it rebuilds the 2-keeper world with the client rejoining as keeper 1. No dedicated resume flow.

## Not done

- **No opponent AI** — non-local keepers' creatures act autonomously (claim a Lair, eat, train, roam) but nothing *directs* them, so with no other human they never actually fight.
- **Combat / full-sim networking (M3)** — HP/damage/RNG/faint/capture still resolve host-only. See [[Combat#netcode]].
- **Client [[fog of war|Fog-of-War]] is visual only** — the client has its own fog now, but the host still sends the whole map and every creature, so a modified client could see through it (no interest management yet).
- **2-player cap**, and `ClientOwnerId = 1` is hardcoded downstream.
- **Structure owner retint** — reassigning a Throne Room / Portal owner in the [[Level Designer]]'s Edit mode updates saved data but doesn't retint the throne visual live.
