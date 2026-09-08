# Level Designer

A separate menu bar for authoring multiplayer-aware levels — player slots/colors, map painting, room/creature placement, JSON save/load (`Assets/Scripts/LevelDesigner/`, `LevelDesignerMenuBar.cs`) — reachable from the Main Menu, which now gates entry into the game (Start Game / Level Designer).

## Real room decoration, not placeholder cubes

Placing a room in the Level Designer (interactively, or loading a save) builds the **exact same real room decoration** gameplay's own room managers build — carpet, nest, bookcases, dummies, coop, shrine, bench, pit/fence, see [[Rooms]] — instead of a flat placeholder-colored cube. A shared `IRestorableRoomManager`/`RestoreRoom` path, implemented by all nine room managers (Bridge included), is wired into the Level Designer with gold costs disabled and background simulation (Slime breeding, auto-reinforce scanning, Lava-bridge decay) turned off, so editing a level never silently runs gameplay behavior in the background.

The Rooms menu drags out a rectangle for the eight rectangular room types. **Bridge** isn't a rectangle, so it's a Map Design menu tool instead (`MapDesignTool.Bridge`): paint it — single-tap or drag — over any Water/Lava tile and that tile becomes a real bridge tile (plank mesh, owned by the owner selector's pick), no line-lock or adjacency rule since you're authoring finished state. It round-trips through save/load like every other room.

## Ownership

Per-tile ownership covers Reinforced walls too, not just Claimed floor, with a live color refresh the moment a player's color is changed (previously required a reload). An **Edit mode** lets you tap an already-placed tile, wall, room, structure, or creature and reassign which player it belongs to.

As of v0.0006, live creature agents carry an owner too (`Creature.OwnerId`) — the Level Designer's saved creature markers already carried `OwnerId`, and it now round-trips into the live agent on load (see [[Multiplayer#creature-ownership]]). Known gap that remains: reassigning a Structure's ([[Throne Room|Throne-Room]]/Portal) owner in Edit mode updates the saved data but doesn't yet retint the throne visual live.

## Remove mode

A sixth tool category alongside Edit mode: tap any already-placed wall, terrain tile, floor, room, structure, or creature to **delete** it (`SetRemoveMode` / `RemoveAt`). A room or structure takes its whole footprint back to plain Rock — regardless of which player owns it (deleting is an authoring action, so it isn't blocked by the gameplay "can't sell a rival's room" guard); a lone tile just resets. Not mirrored, no undo — same as every other destructive editor action.

## Generate Map

The Level Properties screen (player count / map size, shown before the editor opens) has a **seed field** (with a Randomize button) and a **"Generate Map"** button. It runs the [[Map Generation|Map-Generation]] pass at the chosen size and player count and loads the result straight into the editor — Throne + Portal + a minimal domain per player, a symmetric layout, and a fair resource scatter — ready to inspect, tweak, and save under its own name (then played via the lobby's map picker, or exported as `level1`).

## The persistent starting level

**"Start Game" loads the bundled `level1` template** — real gameplay room managers, job board, and creature spawners reconstruct it, including creatures as actual live agents (not the Level Designer's inert placement markers). Procedural generation still runs on a truly first-ever install with no bundled map (auto-saving its output as `level1`), but otherwise the Level Designer is how you shape what "Start Game" plays: edit the starting dungeon (or `level1` specifically), save, and that's what it plays from then on.

`level1` is one of **two** `LevelData` slots. The other is `savegame` — a **mid-game save** written by the in-game Settings menu (see **[[Saving]]**), resumable from the Main Menu's Continue button or, online, from the lobby's map picker. The `LevelData` format gained `StartingBacon` per player and `Level`/`Exp` per creature (2026-09-08) so a mid-game save round-trips a keeper's bacon and its creatures' progress.
