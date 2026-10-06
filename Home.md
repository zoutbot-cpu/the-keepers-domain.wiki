# The Keeper's Domain

Mobile dig-and-build dungeon management prototype, original IP (inspired by, not derived from, Dungeon Keeper).

- **Live dev status:** https://zoutbot-cpu.github.io/the-keepers-domain/
- **Repo:** https://github.com/zoutbot-cpu/the-keepers-domain
- **Design docs:** [project-brief.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/project-brief.md), [design-doc.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/design-doc.md)

## Wiki pages

Release notes (below) for what's new; these pages for the game itself, one topic each — same list as the sidebar.

**Creatures:** [Overview](Creatures) · [Imp](Imp) · [Gremlin](Gremlin) · [Warlock](Warlock) · [Maze Rattler](Maze-Rattler) · [Bean Counter](Bean-Counter) · [Elf](Elf)

**Systems:** [Combat](Combat) · [Multiplayer](Multiplayer) · [Rooms](Rooms) · [Lair](Lair) · [Throne Room](Throne-Room) · [Terrain](Terrain) · [Grid, Jobs & Economy](Grid-Jobs-Economy) · [Saving a game](Saving) · [Level Designer](Level-Designer) · [Map Generation](Map-Generation) · [Fog of War](Fog-of-War) · [AI Opponent](AI-Opponent)

---

## Latest release: "Multiplayer Lobby + online play" — v0.0008

Two builds now **connect over the internet**. Full detail: **[[Multiplayer#online-v00080]]**.

- Host Game / Join Game open a **lobby** (Netcode for GameObjects 2.13.2 over a Unity **Relay** session — the join code is the room): ready up, host picks the map, host starts.
- The **client runs the host's real gameplay UI** over a **render-only** world — grid, rooms, creatures (as replicated ghosts), per-keeper HUD all stream from the host, which runs the one authoritative simulation.
- Client actions round-trip as server RPCs: queue/cancel dig, summon impling, reinforce, sell, recruit, paint bridge.
- `Tools > Quick Build` drops a zipped Win64 tester build; `level1` is packaged so all clients share the same 96×96 map.
- **Combat and the full simulation are still host-only** — that's a later milestone (M3).

---

## 2026-10-06 — AI opponent

Rival keepers flagged AI — **Skirmish's P2 and Start Game's P2** — are now actually played. Full detail: **[[AI Opponent|AI-Opponent]]**.

- Summons Imps, recruits, works through a room build order (picks a site near its Throne, digs it out, builds when it can pay), expands toward gold / mana veins, and reinforces its outer shell.
- At 6 creatures it **digs a tunnel to your Throne and marches its army in**; creatures fight on the way and siege the Throne. Retreats at 2.
- Plays through the same command interface as the player — no cheats. New `MonsterAgent.OrderAssault` march order (reusable for a player attack-command).

*(offline-compile-clean; not yet Editor-verified — all tuning first guesses)*

---

## 2026-10-05 (later) — view defaults & torches

- **Half wall** and **Square select** now default **on**. Half wall lowers *every* wall, unexplored fog rock included (it used to keep fog rock full height), and every keeper's Jail rather than just the active one's.
- **Wall torches** now stand only on **Reinforced** walls bordering floor, and drop with half-wall mode. [[Terrain]]

*(offline-compile-clean; not yet Editor-verified)*

---

## 2026-10-05 — fog of war, liquid & torch visuals, code-review fixes

- **[[Fog of War|Fog-of-War]]** — per-tile Unseen / Explored / Visible for the local keeper. Vision comes from your own minions (5-tile radius, line of sight) plus your claimed territory; undug rock and a rival's whole domain read as solid rock until scouted. Off-grid creatures and the Throne/Portal props hide with it. Settings-menu toggle (default on; hidden in online matches outside dev builds). Offline, Skirmish, Continue, the multiplayer host **and the networked client** (client-side vision from its creature ghosts — visual only, the host still sends everything). Inspect no longer reveals what the fog hides.
- **Liquids** — water tiles ripple as one continuous surface (`WaterWaveMesh`) with a second scrolling shimmer layer; lava tiles get rising glowing bubbles (`LiquidParticles`) and pulsing cracks. [[Terrain]]
- **Wall torches** — KayKit `torch_lit` props on roughly 1 in 3 wall faces bordering floor (plain Rock at first; Reinforced walls only since the later update above). [[Terrain]]
- **Under the hood** — A* pathfinding rewritten (~85× faster on a 96×96 map, no per-call allocations); the five monster agents now share one `MonsterAgent` base and the room managers one `RoomPlacement` helper (~4,000 duplicated lines removed, behavior unchanged). `GameBootstrap` is split into `GameBootstrap` (entry + menus), `WorldBuilder`, `ClientWorldBuilder`, `LevelDesignerBootstrap`, `GameSave` and `SceneSetup`, and `DungeonGrid` into partial-class files by concern (`.Jobs`, `.Painting`, `.Visuals`, `.QueuedIcons`, `.Decorations`) — pure moves.
- **Code-review fixes** — no error spam when a combat target leaves via the Portal; the unhappy-fighter "can I get home?" pathfind is throttled instead of running every frame; the gameplay log can no longer throw into gameplay (and writes to `persistentDataPath` in builds); saves are written atomically and a corrupt save fails cleanly; the **`[Dev] Terrain` tools are Editor / development-build only** now (a release host ignores the client's paint requests).

*(offline-compile-clean; not yet Editor/MP-verified — the torch placement and liquid effects are the least visually verified)*

---

## 2026-09-08/09 — seed-based map generator

A **fair, seed-reproducible map generator** — `MapGenerator.Generate(MapGenSettings)` builds a `LevelData` (so it rides the existing loaded-level path). Full detail: **[[Map Generation|Map-Generation]]**.

- **Per player:** a [[Throne Room|Throne-Room]] with an attached Portal Room, plus a minimal domain (3×3 Treasury, 4×4 Lair, 4 Imps).
- **Layout is a grid-aligned rotation of one local template** — 2 players mirror east/west, 3–4 take the map corners.
- **Resources equal by construction** — a seeded vein bag is rolled once in the local frame and only committed where valid for *every* player's transform, so gold/mana yields match exactly (balanced ~2400 gold ≈ ~2400 mana per player).
- **Natural water & lava pools** (2026-09-09) — irregular blobs grown by random accretion + a light smooth, same per-transform fairness check as the veins; a pool never touches the kit and always leaves a mineable shore around a vein. [[Terrain]]
- Reachable from **Main Menu → "Skirmish (generated)"**, the **multiplayer lobby's Procedural map** (now an N-keeper map, was single-keeper), and the **[[Level Designer]]'s "Generate Map" button** (seed + Randomize).
- Not generated yet: Chasms, Holy/Unholy Ground, the other four economy rooms, fauna, props.

*(offline-compile-clean; not yet Editor/MP-verified)*

---

## 2026-09-08 — feature + fix batch

A grab-bag pushed in one day (offline-compile-clean; not yet Editor/MP-verified):

- **Lose-condition** — a [[Throne Room|Throne-Room]] beaten to 0 HP ends the match with a **VICTORY / DEFEAT** screen (`EndScreen`). [[Combat#the-throne-as-a-target]]
- **Stance editor** — a Settings-menu panel to set each rival keeper's stance, instead of everyone being hard-Aggressive. [[Combat#keeper-stances]]
- **[[Unholy Ground|Terrain]]** — a new terrain tile (Holy Ground's dark twin, mechanically identical for now); the `[Dev] Terrain` tool now repaints **any** non-room tile freely (+ Place Floor / Place Rock).
- **[[Maze Rattler|Maze-Rattler]]** got its own stat block — a fast, fragile skirmisher — instead of a Gremlin copy; and every creature's [[per-level growth|Creatures#core-stats]] is hand-differentiated now, not one shared ratio.
- **`GridMover`** — the ~1500 lines of byte-identical path/move code across the six creature agents pulled into one shared composed component (`Combatant` still has its own copy). [[Creatures#combat]]
- **Playtest bugs** — jailed prisoners stand upright; a defeated **[[Imp]]** vanishes and refunds its mana instead of dropping a rescuable body; **Rescue Ally / Capture Enemy** became reorderable [[job-priority entries|Grid-Jobs-Economy#the-four-impling-tasks]]; a **[[Jail|Rooms#jail]]** must be placed on pre-dug floor now (it used to auto-dig rock and delete dungeon walls); Imps now **[[contest a rival's border tiles|Grid-Jobs-Economy#contested-claiming-2026-09-08]]**.
- **Client panels** — the networked client's [[Creatures roster and Tasks list|Multiplayer#client-read-only-panels]] populate now (from creature ghosts + queued-tile flags), and View mode can inspect creatures.
- **[[Mid-game save|Saving]]** — a Settings-menu "Save game" button + a Main-Menu **Continue** button; online, either player can **pause** and **vote to Save & Quit**, resumable from the lobby's map list.

---

## Release: "Creature Combat" — v0.0007

The first creature-vs-creature fighting pass — **first playtested 2026-09-03**: the core fight loop works (both keepers engage across any claimed floor), numbers still untuned, **jailing flagged for polish**. Full detail: **[[Combat]]**.

- **Keeper stances** — each keeper holds a directional stance toward every other: **Aggressive** (default), **Neutral**, or **Friendly** (`StanceRegistry`). Combat only actually happens on a multi-keeper level, since every keeper is hard-Aggressive to every other and there's no stance UI yet.
- **`Combatant`** — a composed component on every creature (like Hunger/Happiness): throttled aggro scan (a new 5-tile radius stat, gated by a line-of-sight grid trace), nearest single target, chase-to-a-tile-beside-and-hold, melee on the `1/Attackspeed` cadence, `Armor` as flat reduction, `Lifesteal`, combat exp (+1/dmg dealt, +0.5/taken), assist/alarm broadcast, and break-off rules (HP ≤ 20% flee to Throne, hunger, bad mood, grabbed, or chasing >7 tiles from where the fight started).
- **Downed bodies** — a creature at 0 HP **faints** rather than dies: it drops as a draggable body (10%-MaxHP "finish" buffer, comes to on its own after 60s). A friendly Imp hauls it to a Lair to recover; an enemy Imp hauls it to a Jail; the Grab hand can carry bodies too. **Permadeath** only on a deliberate finish (off-by-default "Finish off enemies" Setting) or a Lava/Chasm drop.
- **Imps** flee every hostile except enemy Imps, and run two new top-priority jobs: **Rescue Ally** and **Capture Enemy**.
- **The Throne Room is now attackable** — 1000 HP, +10/sec regen, with a health "foot-circle" that only shows when it's hurt. **No lose-condition** on it hitting 0 yet.
- Every combat hit is logged and keeper-tagged (`[P1]` / `[P2]`).

---

## Release: "Multiplayer Basics" — v0.0006

Splits the single-player gameplay stack into **one per keeper**. This is the *systems* half of multiplayer — **no netcode**, **no opponent AI**. Full detail: **[[Multiplayer]]**.

- Every player in a loaded roster gets its own **`KeeperContext`**: job board, Portal + recruit pools, Throne Room mana pool, nine room managers (Treasury holds that keeper's gold), and six creature spawners — all on the one shared grid.
- **Every live creature carries an owner now** (`Creature.OwnerId`), not just tiles and walls — closing the gap flagged through v0.0005. Recruits/summons/conversions default to the acting keeper; save/load round-trips it.
- A new **health / owner ring** at every creature's feet: 8 segments (each `MaxHP / 8`), dark-gray track, lit segments filled in the owner's color. Doubles as the ownership marker and (now that combat exists) a live health bar.
- On a multi-keeper level each roster's reinforced-wall orbs, health rings, and claimed floor render in that player's own color.
- A **debug player switcher** (bottom bar, or number keys 1–9) repoints input, the grab hand, the HUD, and the camera at any keeper's stack; the view opens on the local player's Throne Room. Gameplay stays single-player — the switcher is a testing aid.
- Per-keeper territory growth, auto-reinforce sweep, room-placement eligibility, and population caps; room IDs minted in disjoint per-owner bands so one keeper selling a room can't tear down another's tiles.
- Also quietly shipped: **real dungeon_pack art for Treasury, Slime Hatchery, Jail, and Bridge** (floor textures + prop meshes), leaving [[Conversion Class|Rooms#conversion-class]] the only room still on primitive cubes.
- The [[Level Designer]] gained a **Remove mode** — delete any placed tile/wall/room/structure/creature.

---

## Release: "Furnished Rooms" — v0.0005

Four of the nine room types now have real dungeon_pack furniture and floor art instead of primitive-colored cubes, and two long-standing placeholder names got renamed to match: **Chaos Core → Throne Room**, **Bacon Beacon → Tavern**.

### Furnished rooms (dungeon_pack)

- **Lair** — a real 4-piece carpet autotile set (center/edge/outside-corner pieces, rotated per tile based on which side of the room's footprint it touches) replaces the old flat nested-square look; a real bed prop sits on claimed tiles instead of a flat-colored "nest" shape.
- **Training Room** — a real tatami floor texture and a real training dummy mesh (post/crossbar/target), falling back to the old primitive dummy if the mesh prop hasn't been built locally yet.
- **Library** — a real parquet floor texture and a real bookcase module (17 individually colored book spines) placed once per bookcase-row tile, non-uniformly scaled to read as a connected run of shelving instead of one stretched primitive box.
- **Tavern** (renamed from Bacon Beacon) — a real wood floor texture, a real "bacon beacon machine" prop replacing the old primitive dais+tubes shrine, and a new decorative bar-counter prop. Bacon storage was also reworked: all of a room's bacon now lives in **one shared pool at the shrine** (the "tank") instead of a separate counter per storage tile, so the floor no longer shows a number on every tile.
- All five new meshes are built from source art already in the repo via a one-time Editor step — **Tools → DungeonPack → Setup Props** — until that's run locally, each falls back gracefully (a primitive shape, or nothing extra) rather than showing broken art.
- Treasury, Slime Hatchery, Jail, Conversion Class, and Bridge were still primitive-cube placeholders at this point (all but Conversion Class got real art in v0.0006 — see above), same as all six creature types.

### Renames

- **Chaos Core → Throne Room** — class, save-data structure kind, and every UI/code reference renamed. No save-format risk (structures aren't identified by string prefix).
- **Bacon Beacon → Tavern** — class, room-ID prefix (`BaconBeacon_` → `Tavern_`), and every UI/code reference renamed. A `level1.json` saved before this rename still loads its Tavern room correctly — a legacy prefix alias, not a silent data loss.

### Also this pass

- The wall-selection yellow outline now shows in Mine and Reinforce build modes too, not just Inspect/View mode.

### Known gaps / unverified guesses going into the next pass

- Several v0.0005 furniture placements were set without an in-Editor render to confirm against: the Lair carpet's rotation-per-side, the Library bookcase's non-uniform scale, the Tavern bar counter's position, and the Tavern tank label's float height. Expect to nudge at least one of these.
- ~~No live creature agent carries an owner/player field yet — ownership tracking is tile/Level-Designer-only so far.~~ **Done in v0.0006** — every live creature carries `Creature.OwnerId` now (see [[Multiplayer]]).
- Reassigning a Structure's (Throne Room/Portal) owner in Edit mode updates the saved data but doesn't yet retint the throne visual live.
- ~~Bridge is still the one room type excluded from the room-reconstruction path — a saved Bridge tile still loads as a flat placeholder cube.~~ **Reconstruction added later** — `BridgeManager` implements `IRestorableRoomManager` now; a saved bridge tile rebuilds as a real plank mesh. (Still no Bridge authoring tool in the [[Level Designer]].)
- No "delete a room" tool in the Level Designer yet.
- ~~No in-play "save my current game" flow.~~ **Added 2026-09-08** — see [[Saving]].

---

## Release: "Graphical Start" — v0.0004

The biggest single jump the project has had: most of the dungeon is no longer flat-colored primitive cubes, and the game now plays on a persistent, editable map instead of a fresh random one every launch.

### Real art (dungeon_pack)

A purpose-bought "dungeon_pack" asset set replaces placeholder cubes across most of the dungeon. (An earlier attempt with a different pack, KayKit, was tried, found unworkable — missing vertex normals, backface culling issues, no flat-ambient lighting support — and fully reverted before dungeon_pack was adopted instead.)

- **Walls** — a real mesh per wall type: Stone, Gold, Regenerating Gold, Mana Crystal, Bedrock, Reinforced. Full tile width, no gaps between neighboring wall tiles.
- **Reinforced walls** are a multi-material mesh (brick body + stone cap + a glowing orb). The orb is now tinted **per owner** — a dedicated material clone swapped in per player, instead of one color shared by the entire map, so different players' walls can show different colors at once.
- **Floors** — real Claimed/Unclaimed textures (4 tile variants for Claimed, hashed per-coordinate so neighboring tiles don't look identical). Claimed floor is additionally tinted toward its owner's color wherever ownership tracking applies.
- **Chaos Core & Portal** — both now use real dungeon_pack props (a throne centerpiece, a portal/stairway prop) in place of the old primitive platform/staircase (kept as a code fallback if the prefab ever fails to load).
- **Water & Lava** — real animated tiles: scrolling water, pulsing lava glow.
- **Wall selection & queued-action icons** — tapping a wall shows a yellow inverted-hull outline. Queued dig/reinforce/build state now shows as a floating pickaxe/shield/hammer+frame icon instead of a color tint, freeing that color channel up for ownership tinting.

### Level Designer — from "authors data nothing uses" to a real tool

- Placing a room in the Level Designer (interactively, or loading a save) now builds the **exact same real room decoration** gameplay's own room managers build — carpet, nest, bookcases, dummies, coop, shrine, bench, pit/fence — instead of a flat placeholder-colored cube. New `IRestorableRoomManager`/`RestoreRoom` path, implemented by all 8 non-Bridge room managers, wired into the Level Designer with gold costs disabled and background simulation (Slime breeding, auto-reinforce scanning) turned off, so editing a level never silently runs gameplay behavior in the background.
- Per-tile ownership now covers Reinforced walls too, not just Claimed floor, with a live color refresh the instant a player's color is changed (previously needed a reload to take effect).
- New **Edit mode**: tap an already-placed tile, wall, room, structure, or creature, and reassign which player it belongs to.
- Fixed a save/load bug where the Chaos Core/Portal Room's own tiles kept reverting to Unclaimed on every load.
- Creatures alive on the map are now actually captured into saved level data (previously the saved `Creatures` list was always empty, even when Implings existed on the map at save time).

### The headline change: gameplay now starts from a persistent, editable level

**"Start Game" no longer regenerates a fresh random map every time.** It now loads a saved level named `level1` if one exists, and only falls back to the original from-scratch procedural generator on a truly fresh install (which then auto-saves its own output as `level1`). Real gameplay systems — room managers, the job board, creature spawners — reconstruct the saved map, including creatures as actual live agents (not the Level Designer's inert placement markers).

In practice: open the Level Designer, edit the starting dungeon (or `level1` specifically), save — and that's what "Start Game" plays from then on.

### Known gaps going into the next pass

- ~~No live creature agent carries an owner/player field yet — ownership tracking is tile/Level-Designer-only so far.~~ **Done in v0.0006** — every live creature carries `Creature.OwnerId` now (see [[Multiplayer]]).
- Reassigning a Structure's (Chaos Core/Portal) owner in Edit mode updates the saved data but doesn't yet retint the throne visual live.
- ~~Bridge is still the one room type excluded from the new room-reconstruction path — a saved Bridge tile still loads as a flat placeholder cube.~~ **Reconstruction added later** (see above).
- No "delete a room" tool in the Level Designer yet.
- ~~No in-play "save my current game" flow.~~ **Added 2026-09-08** — see [[Saving]].

---

## Full status

For the complete, continuously-updated snapshot of what's done, in progress, and next — Phase 1 checklist, all systems implemented, known placeholder balancing values — see the **[live dev status page](https://zoutbot-cpu.github.io/the-keepers-domain/)**.
