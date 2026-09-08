# Maze Rattler

The third non-Imp creature — a ratman-ish humanoid, per the [[Jail|Rooms#jail]] room's own brief ("attracts the Maze Rattler"). See [[Creatures]] for the rules every creature shares. `MazeRattlerAgent.cs`/`MazeRattlerSpawner.cs` (`Assets/Scripts/Monsters`).

A placeholder capsule (Gremlin's shape, colored brown) until a real model exists. No prisoner/capture mechanic exists yet for it to actually interact with — this is the creature and its idle wandering only; the actual capture mechanic is driven by the Grab hand and [[Conversion Class|Rooms#conversion-class]], not by Maze Rattler.

## Stats

Its own placeholder block now (2026-09-08 — was a verbatim Gremlin copy): a **fast, fragile skirmisher** — **60 HP** (vs Gremlin's 80), **Movespeed 4.2**, **Strength 14**, **Attackspeed 1.1**, with per-level growth that trades HP scaling for the quickest Movespeed/Attackspeed growth of any creature. Still untuned, just no longer borrowed. See [[Creatures#core-stats]] on per-creature growth.

## Combat

Carries a `Combatant` like every creature (v0.0007) — fights hostile creatures per its keeper's [[stance|Combat#keeper-stances]], on the `1/Attackspeed` melee cadence. At 0 HP it faints into a draggable [[downed body|Combat#downed-bodies-and-defeat]] rather than dying. Combat only fires on a multi-keeper level. See [[Combat]].

## Joining

Joins via the Portal's pool, seeded with 5 to start. Join requirements (all must hold, on top of pool availability):
- At least 1 free (unclaimed) [[Lair]] spot (same universal requirement every recruitable creature has).
- Fewer Maze Rattlers already in the domain than 5 times the number of placed [[Jail|Rooms#jail]] *rooms* (not tiles — a Jail's much bigger minimum footprint makes a per-tile ratio meaningless here, unlike the Hatchery/Tavern tile-based caps Gremlin/Warlock use).

See `MazeRattlerSpawner.MeetsJoinRequirements`. This is a separate cap from — not instead of — the shared Hatchery-tile population cap [[Gremlin]]/[[Warlock]] check: a Maze Rattler still counts toward their own Hatchery requirement even though its own recruitment isn't gated on Hatchery capacity at all, and it still eats bacon like any other non-Imp creature.

## AI priority (re-evaluated every frame, highest number acts first)

Same priority-list shape as Gremlin's (Happiness gates it the same way too):

- **100** — no personal Lair claimed yet: same as Gremlin's.
- **80** — hungry: same as Gremlin's (nearest [[Tavern|Rooms#tavern]] tile with bacon).
- **40** — a Training Room exists: train there, identical to Gremlin's own training behavior.
- **35** — no Training Room, but a Jail is placed: "haunt the prisoners" — walks to a random reachable pit tile of any placed Jail and pauses there a few seconds, then drifts to a different pit tile, same walk-pause-repeat shape Gremlin's roam uses. Grants no exp; purely flavor movement.
- **30** — neither a Training Room nor a Jail exists: roam to random reachable floor tiles, identical to Gremlin's own fallback.
