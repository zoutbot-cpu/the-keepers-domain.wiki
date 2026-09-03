# Warlock

The second non-Imp creature, and the first "intelligent" creature ([[Tavern|Rooms#tavern]]'s "food for intelligent creatures" line refers to this) — see [[Creatures]] for the rules every creature shares. `WarlockAgent.cs`/`WarlockSpawner.cs` (`Assets/Scripts/Monsters`).

A placeholder capsule like Gremlin's, colored dark purple, until a real model exists.

## Stats

60 HP, Movespeed 2.5, Strength 10, Attackspeed 0.6 — all placeholders, weaker/slower than [[Gremlin]]'s to read as a heavier caster-type. Every other stat sits at 0, same as Gremlin, until a system exists to consume them.

## Combat

Carries a `Combatant` like every creature (v0.0007) — fights hostile creatures per its keeper's [[stance|Combat#keeper-stances]], on the `1/Attackspeed` melee cadence. At 0 HP it faints into a draggable [[downed body|Combat#downed-bodies-and-defeat]] rather than dying. Combat only fires on a multi-keeper level. See [[Combat]].

## Joining

Joins via the Portal's pool, seeded with 10 to start. Join requirements (all must hold, on top of pool availability):
- At least 1 [[Lair]] tile placed anywhere (claimed or not — unlike Gremlin's requirement, which needs a *free* spot).
- At least one placed [[Library|Rooms#library]] that's at least 3x3.
- Fewer non-Imp creatures already in the domain (Gremlin + Warlock + Maze Rattler + Bean Counter combined) than there are [[Slime Hatchery|Rooms#slime-hatchery]] tiles.
- Fewer intelligent creatures already in the domain (only Warlock counts so far) than there are [[Tavern|Rooms#tavern]] tiles.

See `WarlockSpawner.MeetsJoinRequirements`.

## AI priority (re-evaluated every frame, highest number acts first)

Same priority-list shape as Gremlin's (Happiness gates it the same way too):

- **100** — no personal Lair claimed yet: same as [[Gremlin]]'s.
- **80** — hungry: same as Gremlin's (nearest Tavern tile with bacon).
- **40** — a Library exists: research there (+5 exp every 2 seconds) — alternates between walking to a bookcase-adjacent tile, pausing there 3–5 seconds, and moving on to a different bookcase (can't stand on a bookcase tile directly — see [[Library|Rooms#library]]).
- **30** — no Library exists: train in a Training Room instead (+20 exp every 2 seconds), if one exists — same walk-pause-move-on pattern Gremlin's training uses. If neither exists, the Warlock just idles — unlike Gremlin, it has no roam fallback.
