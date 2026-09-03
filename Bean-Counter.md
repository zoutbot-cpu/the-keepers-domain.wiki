# Bean Counter

The fourth non-Imp creature — [[Conversion Class|Rooms#conversion-class]]'s own staff, a fanatical clipboard-wielding zealot who lectures jailed creatures out of existence on the evils of meat. See [[Creatures]] for the rules every creature shares. `BeanCounterAgent.cs`/`BeanCounterSpawner.cs` (`Assets/Scripts/Monsters`).

A placeholder capsule like every other creature's, colored sickly yellow-green, until a real model exists.

## Stats

50 HP, Movespeed 2.2, Strength 6, Attackspeed 0.5 — a preacher, not a brawler, deliberately weaker/slower than [[Gremlin]]'s own numbers. Every other stat sits at 0 until a system exists to consume them.

## Combat

Carries a `Combatant` like every creature (v0.0007), but with a preacher's stat block it's a poor fighter — fights per its keeper's [[stance|Combat#keeper-stances]] if forced. At 0 HP it faints into a draggable [[downed body|Combat#downed-bodies-and-defeat]] rather than dying. Combat only fires on a multi-keeper level. See [[Combat]].

## Joining

Joins via the Portal's pool, seeded with 5 to start. Join requirements (all must hold, on top of pool availability):
- At least 1 free (unclaimed) [[Lair]] spot.
- Fewer Bean Counters already in the domain than 3 times the number of placed [[Conversion Class|Rooms#conversion-class]] *rooms* (not tiles — same "room count, not tile count" shape [[Maze Rattler|Maze-Rattler]]'s own Jail requirement uses).

See `BeanCounterSpawner.MeetsJoinRequirements`. Counted alongside Gremlin/Warlock/Maze Rattler in the shared Hatchery-tile population cap those three check as part of their own join requirements — a Bean Counter still eats bacon like any other non-Imp creature, even though nothing gates its own recruitment on Hatchery capacity.

## AI priority (re-evaluated every frame, highest number acts first)

Same priority-list shape as Gremlin's (Happiness gates it the same way too):

- **100** — no personal Lair claimed yet: same as Gremlin's.
- **80** — hungry: same as Gremlin's (nearest [[Tavern|Rooms#tavern]] tile with bacon).
- **40** — a Conversion Class is placed: "teach" — alternates between walking to a bench-adjacent tile, pausing there 3–5 seconds (+10 exp every 2 seconds while it keeps lecturing), and moving on to a different bench. Partway through each lecture session (once, not every frame), if any Jail is currently holding a prisoner, it processes one via `ConversionClassManager.TryTormentRandomPrisoner` — see [[Conversion Class|Rooms#conversion-class]] for the outcome table.
- **30** — no Conversion Class exists: roam to random reachable floor tiles, identical to Gremlin's own fallback.
