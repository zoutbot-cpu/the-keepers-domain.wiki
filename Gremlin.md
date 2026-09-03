# Gremlin

The first non-Imp creature — see [[Creatures]] for the rules every creature shares (stats, leveling, Hunger/Pay/Happiness). `GremlinAgent.cs`/`GremlinSpawner.cs` (`Assets/Scripts/Monsters`).

A small, thin, green-blue-ish humanoid — visual is a placeholder capsule ("a green pill") until a real model exists.

## Stats

80 HP, Movespeed 3.5, Strength 15, Attackspeed 0.8 — all placeholders (no design-brief values exist yet), just enough to make movement and the Unhappy/Angry attack behavior work. Every other stat sits at 0 — Gremlin has no crafting behavior yet to consume them.

## Combat

Carries a `Combatant` like every creature (v0.0007) — fights hostile creatures per its keeper's [[stance|Combat#keeper-stances]], on the same Strength/Attackspeed cadence that drives its Unhappy/Angry wall-attacks. At 0 HP it faints into a draggable [[downed body|Combat#downed-bodies-and-defeat]] rather than dying. Combat only fires on a multi-keeper level. See [[Combat]].

## Joining

Joins via the Portal's pool, seeded with 10 to start — recruiting spawns it at the Portal's own coord. Join requirements (all must hold, on top of pool availability):
- At least 1 free (unclaimed) [[Lair]] spot.
- Fewer non-Imp creatures already in the domain than there are [[Slime Hatchery|Rooms#slime-hatchery]] tiles (summed across every placed Hatchery — counts Warlocks, Maze Rattlers, and Bean Counters too).
- At least 9 [[Training Room|Rooms#training-room]] tiles placed (summed across every placed Training Room).

See `GremlinSpawner.MeetsJoinRequirements`.

## AI priority (re-evaluated every frame, highest number acts first)

Happiness gates all of it — Leaving overrides everything, Unhappy/Angry/Getting unhappy refuse the tiers below 80 (see [[Creatures#happiness]]):

- **100** — no personal Lair claimed yet: claim the nearest unclaimed Lair *tile* (claims are per-tile, not per-room) if one is reachable; only if none is, place a brand-new 1x1 Lair at a random reachable, buildable spot and claim that instead.
- **80** — hungry: go eat at the nearest [[Tavern|Rooms#tavern]] storage tile that has bacon.
- **40** — a Training Room exists: train there (+20 exp every 2 seconds) — alternates between walking to a training-dummy tile, pausing there 3–5 seconds, and moving on to a different dummy, for as long as it keeps training.
- **30** — no Training Room exists: roam to random reachable floor tiles ("to find combat") instead, pausing briefly at each before picking a new one.
