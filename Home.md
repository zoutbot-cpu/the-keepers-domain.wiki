# The Keeper's Domain

Mobile dig-and-build dungeon management prototype, original IP (inspired by, not derived from, Dungeon Keeper).

- **Live dev status:** https://zoutbot-cpu.github.io/the-keepers-domain/
- **Repo:** https://github.com/zoutbot-cpu/the-keepers-domain
- **Design docs:** [project-brief.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/project-brief.md), [design-doc.md](https://github.com/zoutbot-cpu/the-keepers-domain/blob/main/Docs/design-doc.md)

## Wiki pages

Release notes (below) for what's new; these pages for the game itself, one topic each — same list as the sidebar.

**Creatures:** [Overview](Creatures) · [Imp](Imp) · [Gremlin](Gremlin) · [Warlock](Warlock) · [Maze Rattler](Maze-Rattler) · [Bean Counter](Bean-Counter) · [Elf](Elf)

**Systems:** [Combat](Combat) · [Multiplayer](Multiplayer) · [Rooms](Rooms) · [Lair](Lair) · [Throne Room](Throne-Room) · [Terrain](Terrain) · [Grid, Jobs & Economy](Grid-Jobs-Economy) · [Level Designer](Level-Designer)

---

## Latest release: "Creature Combat" — v0.0007

The first creature-vs-creature fighting pass — **first playtested 2026-09-03**: the core fight loop works (both keepers engage across any claimed floor), numbers still untuned, **jailing flagged for polish**. Full detail: **[[Combat]]**.

- **Keeper stances** — each keeper holds a directional stance toward every other: **Aggressive** (default), **Neutral**, or **Friendly** (`StanceRegistry`). Combat only actually happens on a multi-keeper level, since every keeper is hard-Aggressive to every other and there's no stance UI yet.
- **`Combatant`** — a composed component on every creature (like Hunger/Happiness): throttled aggro scan (a new 5-tile radius stat, gated by a line-of-sight grid trace), nearest single target, chase-to-a-tile-beside-and-hold, melee on the `1/Attackspeed` cadence, `Armor` as flat reduction, `Lifesteal`, combat exp (+1/dmg dealt, +0.5/taken), assist/alarm broadcast, and break-off rules (HP ≤ 20% flee to Throne, hunger, bad mood, grabbed, or chasing >7 tiles from where the fight started).
- **Downed bodies** — a creature at 0 HP **faints** rather than dies: it drops as a draggable body (10%-MaxHP "finish" buffer, comes to on its own after 60s). A friendly Imp hauls it to a Lair to recover; an enemy Imp hauls it to a Jail; the Grab hand can carry bodies too. **Permadeath** only on a deliberate finish (off-by-default "Finish off enemies" Setting) or a Lava/Chasm drop.
- **Imps** flee every hostile except enemy Imps, and run two new top-priority jobs: **Rescue Ally** and **Capture Enemy**.
- **The Throne Room is now attackable** — 1000 HP, +10/sec regen, with a health "foot-circle" that only shows when it's hurt. **No lose-condition** on it hitting 0 yet.
- Every combat hit is logged and keeper-tagged (`[P1]` / `[P2]`).

---

## Previous release: "Multiplayer Basics" — v0.0006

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

## Earlier release: "Furnished Rooms" — v0.0005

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
- Only the very first "Start Game" run auto-saves itself as `level1` — there's no in-play "save my current game" flow yet.

---

## Earlier release: "Graphical Start" — v0.0004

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
- Only the very first "Start Game" run auto-saves itself as `level1` — there's no in-play "save my current game" flow yet.

---

## Full status

For the complete, continuously-updated snapshot of what's done, in progress, and next — Phase 1 checklist, all systems implemented, known placeholder balancing values — see the **[live dev status page](https://zoutbot-cpu.github.io/the-keepers-domain/)**.
