# The Keeper's Domain

Mobile dig-and-build dungeon management prototype, original IP (inspired by, not derived from, Dungeon Keeper).

- **Live dev status:** https://zoutbot-cpu.github.io/the-keepers-domain/
- **Repo:** https://github.com/zoutbot-cpu/the-keepers-domain
- **Design docs:** [project-brief.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/project-brief.md), [design-doc.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/design-doc.md)

## Wiki pages

Release notes (below) for what's new; these pages for the game itself, one topic each — same list as the sidebar.

**Creatures:** [Overview](Creatures) · [Imp](Imp) · [Gremlin](Gremlin) · [Warlock](Warlock) · [Maze Rattler](Maze-Rattler) · [Bean Counter](Bean-Counter) · [Elf](Elf)

**Systems:** [Rooms](Rooms) · [Lair](Lair) · [Throne Room](Throne-Room) · [Terrain](Terrain) · [Grid, Jobs & Economy](Grid-Jobs-Economy) · [Level Designer](Level-Designer)

---

## Latest release: "Furnished Rooms" — v0.0005

Four of the nine room types now have real dungeon_pack furniture and floor art instead of primitive-colored cubes, and two long-standing placeholder names got renamed to match: **Chaos Core → Throne Room**, **Bacon Beacon → Tavern**.

### Furnished rooms (dungeon_pack)

- **Lair** — a real 4-piece carpet autotile set (center/edge/outside-corner pieces, rotated per tile based on which side of the room's footprint it touches) replaces the old flat nested-square look; a real bed prop sits on claimed tiles instead of a flat-colored "nest" shape.
- **Training Room** — a real tatami floor texture and a real training dummy mesh (post/crossbar/target), falling back to the old primitive dummy if the mesh prop hasn't been built locally yet.
- **Library** — a real parquet floor texture and a real bookcase module (17 individually colored book spines) placed once per bookcase-row tile, non-uniformly scaled to read as a connected run of shelving instead of one stretched primitive box.
- **Tavern** (renamed from Bacon Beacon) — a real wood floor texture, a real "bacon beacon machine" prop replacing the old primitive dais+tubes shrine, and a new decorative bar-counter prop. Bacon storage was also reworked: all of a room's bacon now lives in **one shared pool at the shrine** (the "tank") instead of a separate counter per storage tile, so the floor no longer shows a number on every tile.
- All five new meshes are built from source art already in the repo via a one-time Editor step — **Tools → DungeonPack → Setup Props** — until that's run locally, each falls back gracefully (a primitive shape, or nothing extra) rather than showing broken art.
- Treasury, Slime Hatchery, Jail, Conversion Class, and Bridge are still primitive-cube placeholders, same as all six creature types.

### Renames

- **Chaos Core → Throne Room** — class, save-data structure kind, and every UI/code reference renamed. No save-format risk (structures aren't identified by string prefix).
- **Bacon Beacon → Tavern** — class, room-ID prefix (`BaconBeacon_` → `Tavern_`), and every UI/code reference renamed. A `level1.json` saved before this rename still loads its Tavern room correctly — a legacy prefix alias, not a silent data loss.

### Also this pass

- The wall-selection yellow outline now shows in Mine and Reinforce build modes too, not just Inspect/View mode.

### Known gaps / unverified guesses going into the next pass

- Several v0.0005 furniture placements were set without an in-Editor render to confirm against: the Lair carpet's rotation-per-side, the Library bookcase's non-uniform scale, the Tavern bar counter's position, and the Tavern tank label's float height. Expect to nudge at least one of these.
- No live creature agent (Impling/Gremlin/Warlock/Maze Rattler/Bean Counter/Elf) carries an owner/player field yet — ownership tracking is tile/Level-Designer-only so far, which is fine for the current single-player-only prototype but blocks real multiplayer.
- Reassigning a Structure's (Throne Room/Portal) owner in Edit mode updates the saved data but doesn't yet retint the throne visual live.
- Bridge is still the one room type excluded from the room-reconstruction path — a saved Bridge tile still loads as a flat placeholder cube.
- No "delete a room" tool in the Level Designer yet.
- Only the very first "Start Game" run auto-saves itself as `level1` — there's no in-play "save my current game" flow yet.

---

## Previous release: "Graphical Start" — v0.0004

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

- No live creature agent (Impling/Gremlin/Warlock/Maze Rattler/Bean Counter/Elf) carries an owner/player field yet — ownership tracking is tile/Level-Designer-only so far, which is fine for the current single-player-only prototype but blocks real multiplayer.
- Reassigning a Structure's (Chaos Core/Portal) owner in Edit mode updates the saved data but doesn't yet retint the throne visual live.
- Bridge is still the one room type excluded from the new room-reconstruction path — a saved Bridge tile still loads as a flat placeholder cube.
- No "delete a room" tool in the Level Designer yet.
- Only the very first "Start Game" run auto-saves itself as `level1` — there's no in-play "save my current game" flow yet.

---

## Full status

For the complete, continuously-updated snapshot of what's done, in progress, and next — Phase 1 checklist, all systems implemented, known placeholder balancing values — see the **[live dev status page](https://zoutbot-cpu.github.io/the-keepers-domain/)**.
