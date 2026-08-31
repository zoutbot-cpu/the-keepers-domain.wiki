# Lair

Where a creature rests once it's claimed a spot — the very first room type in the game, and the one every recruitable creature needs at least a free tile of before it can join or do anything else (see [[Creatures]]). See [[Rooms]] for the other eight room types.

- Placed by dragging out a footprint of any size — a plain tap places the common 1x1 case, a drag places whatever bigger footprint a larger monster will need. 5 gold per tile.
- A placed Lair doesn't spawn or hold anything by itself; it just sits there "unclaimed" until something claims it as a resting spot. Claims are per-tile, not per-room — a multi-tile Lair can house one creature per tile, each independently claiming/releasing its own square.

## Real art (v0.0005)

- **Floor**: a real 4-piece carpet autotile set (`carpet_center`/`carpet_side`/`carpet_outside_corner`) instead of the old flat nested-square colors — each tile picks the piece matching which side(s) of the room's own footprint it touches, rotated to face the right way (an outside-corner piece for an actual rectangle corner, a side piece for a plain edge, the center piece for anything fully interior).
- **Claimed tiles**: a real bed prop ("nest bed") sits on top of the carpet once a tile is claimed by a resting creature, instead of the old flat-colored "nest" shape.
- Both fall back gracefully if the mesh/texture hasn't been built locally yet (**Tools → DungeonPack → Setup Props**) — the carpet always renders (it's a plain texture, no build step needed), the bed prop just doesn't appear until the Editor step has been run.

## Claiming

- `TryClaimLairTile`/`ReleaseLairTile` — claims/releases a single tile, swapping its visual between unclaimed (bare carpet) and claimed (carpet + bed prop).
- [[Gremlin]]/[[Warlock]]/[[Maze Rattler|Maze-Rattler]]/[[Bean Counter|Bean-Counter]]/[[Elf]] all check for an existing unclaimed Lair tile first before ever placing a brand-new 1x1 Lair of their own (see each creature's own AI priority list) — a domain naturally grows extra Lairs only once every existing one is full.
