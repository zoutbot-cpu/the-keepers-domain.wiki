# Elf

[[Conversion Class|Rooms#conversion-class]]'s torment-failure outcome for an Evil-alignment prisoner — "weak and worthless," a deliberately gimped creature, never recruited through the Portal's pool at all. See [[Creatures]] for the rules every creature shares. `ElfAgent.cs`/`ElfSpawner.cs` (`Assets/Scripts/Monsters`).

A placeholder capsule, pale sickly green and noticeably smaller than every other creature's own, until a real model exists. `ElfSpawner.cs` has no `MeetsJoinRequirements`/pool gate — it's only ever created directly by `ConversionClassManager.TryTormentRandomPrisoner`.

## Stats

20 HP, Movespeed 3, Strength 4, Attackspeed 0.5 — well below [[Gremlin]]'s own placeholder stats in every dimension, "weak" per the brief.

## Combat

Carries a `Combatant` like every creature (v0.0007), but at 20 HP and Strength 4 it's the flimsiest fighter in the game — it faints into a draggable [[downed body|Combat#downed-bodies-and-defeat]] almost immediately. Combat only fires on a multi-keeper level. See [[Combat]].

## Joining

None — an Elf can't be recruited, only created (see [[Conversion Class|Rooms#conversion-class]]'s torment outcome table).

## AI priority (re-evaluated every frame, highest number acts first)

Same Happiness-gated shape every other creature uses, but with no preferred-room job tier — "worthless" per the brief, so there's nothing it's good at:

- **100** — no personal Lair claimed yet: same as Gremlin's.
- **80** — hungry: same as Gremlin's (nearest [[Tavern|Rooms#tavern]] tile with bacon).
- **30** — otherwise: roam to random reachable floor tiles, identical to Gremlin's own fallback — this is the only tier below Hunger an Elf has.
