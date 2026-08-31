# Creatures

Shared rules every creature in the game is built on, before getting into any individual creature's own numbers. See the sidebar for each creature's own page.

- [[Imp]] — the starting creature, mana-conjured, mines for exp
- [[Gremlin]] — first recruited creature, trains
- [[Warlock]] — first "intelligent" creature, researches
- [[Maze Rattler|Maze-Rattler]] — haunts a Jail's pit
- [[Bean Counter|Bean-Counter]] — Conversion Class's lecturer
- [[Elf]] — Conversion Class's torment-failure outcome, never recruited

---

## Core stats

Every creature has HP, HP regen, Mana, mana regen, Strength, Movespeed, Attackspeed, Intelligence, Craftmanship, Armor, and Lifesteal. All of these scale up with level. The exact per-level scaling curve is TBD per stat (likely differs by creature — e.g. an Imp scales Strength/Craftmanship more than Intelligence).

## Leveling

- Levels run 1–10.
- Every minion starts at level 1 the moment it comes through the Portal.
- Exp is earned from completing tasks, training, and combat.
- Exp-per-level curve is per creature type, not shared: exp needed to go from Level to Level+1 is `Level * ExpPerLevelStep`, where `ExpPerLevelStep` is set per creature (see `Creature`'s constructor). A rare/strong unit can be given a higher step to level up slower than a common one, independent of how fast any given exp source grants exp.

## Joining the domain

Every non-Imp creature has to "join" the domain by coming down the Portal's stairway — it can't be placed/spawned freely the way an Imp can (Imps are mana-conjured, see [[Imp]]).

Each Portal owns a pool of available creatures to recruit, depending on the map being played (`Portal.SeedPool`/`GetPoolCount`/`TryTakeFromPool`, keyed by creature kind). Per-map pool data doesn't exist yet — `GameBootstrap` just seeds the pool directly for the one map that exists so far. There are also per-race requirements to join, beyond pool availability — see each creature's own page for its requirements.

## Naming

Every creature (Imps included) gets a random name at spawn, kept for its whole life — see `Assets/Scripts/Creatures/CreatureNames.cs`. Each race has its own pool of 50 names, picked once in `Awake` and never re-rolled: Imp names lean short and goblin-ish, Gremlin names lean short and sneaky/feral, Warlock names lean long and mystical (one of the 50 Warlock names is "Tim," mixed in among the grandiose ones, per request). Displayed as `"{name} #{Id}"` (e.g. "Snig #3") so two creatures rolling the same name still read as distinct.

## Inspecting a creature

View mode's tap-to-inspect (`TileInteractionController.Inspect`) shows every stat/property a creature has: name, current task/state, position, full stat block (`Creature.DescribeStats()`), and creature-specific extras — carried Gold/Mana Crystals/Slimes for an Imp; Hunger/Pay/Happiness for anything else.

## Hunger

Non-Imp minions only — Imps don't get hungry. See `Assets/Scripts/Creatures/Hunger.cs`.

- Starts at 100, decays linearly down to 50 over 10 minutes, then keeps decaying at the same rate below 50 (no starvation consequence exists yet — that's just unbuilt, not a deliberate design cap).
- At 50 or below, the creature is "hungry" and prioritizes eating.
- Eating (1 bacon, from a Tavern storage tile with any on it) fully restores hunger to 100. The 1-bacon-per-meal amount is a placeholder.

## Pay

Non-Imp minions only. See `Assets/Scripts/Creatures/Pay.cs`.

- Wage is 5 gold per level: base 5 at level 1, +5 per level gained.
- Payday happens every 10 minutes per creature, drawn straight from the Treasury — no walking/task involved, unlike eating.
- If the Treasury can't afford the payment, the creature goes "unhappy" instead (tracked, shown in the Creatures menu) — no desertion/morale consequence exists yet beyond the Happiness hit (see below).

## Happiness

Non-Imp minions only. See `Assets/Scripts/Creatures/Happiness.cs`.

0–100, starts at 60. Driven by Hunger, Pay, and productive work: decays 5 per minute while hungry, recovers 20 over 10 minutes while not (capped at the 60 starting value), takes a flat -15 hit every payday it goes unpaid, gains a flat +5 every payday it's actually paid, and trickles up +1 per minute further (capped at 85) while doing a job in its preferred room. All placeholder tuning, not balanced.

Bands, highest first:
- **90–100 Ecstatic**, **75–90 Enjoying themselves**, **50–75 Happy** — no behavioral difference between these three yet, just mood flavor. 60 (the starting value) is inside Happy.
- **40–50 Getting unhappy** — refuses to do tasks (training/research/roaming — not eating or claiming a Lair).
- **25–40 Unhappy** — refuses tasks, and occasionally attacks a room or wall instead.
- **10–25 Angry** — refuses tasks, attacks rooms/walls often (same mechanic as Unhappy, higher roll rate).
- **0–10 Leaving** — overrides everything, even hunger/Lair-seeking: paths to the Portal and despawns on arrival, releasing any claimed Lair tile. If no path to the Portal exists, it "begins destroying the domain" instead — unconditional room/wall-attacking for as long as it stays stuck.

Attacking a wall chips its HP via the same dig-damage path a Mine job uses; attacking a room chips that tile's own 50 HP the same way — once depleted, the *whole* room is torn down (no true per-tile room removal exists yet).

## Room tile repair

Implings automatically repair damaged room tiles (`BuilderJobBoard`'s `RepairRoom` job kind, `ImplingAgent`'s `RepairingRoom` state) — queued automatically whenever a room tile survives a hit, same "no player tap needed" way Claim jobs are queued. Defaults to just below Mining in job priority. An impling stands on the damaged tile itself and jumps in place — each landed jump restores 5 HP, at a jump rate driven by its own Movespeed — until the tile's back to full HP.

## Skill slots

Every creature has 6 skill slots; not all need to be filled. Slot 1 is always the creature's basic attack, and it's creature-specific (see each creature's own page). Slots 2–6 are open-ended, filled in as each creature's kit is designed.
