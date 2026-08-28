# The Keeper's Domain

Mobile dig-and-build dungeon management prototype, original IP (inspired by, not derived from, Dungeon Keeper).

- **Live dev status:** https://zoutbot-cpu.github.io/the-keepers-domain/
- **Repo:** https://github.com/zoutbot-cpu/the-keepers-domain
- **Design docs:** [project-brief.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/project-brief.md), [design-doc.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/design-doc.md)

---

## Latest release: "Graphical Start" — v0.0004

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
