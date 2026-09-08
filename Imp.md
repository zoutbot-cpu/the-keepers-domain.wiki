# Imp

The starting, digging creature — see [[Creatures]] for the rules every creature shares (stats, leveling, Hunger/Pay/Happiness). `ImplingAgent.cs`/`ImplingSpawner.cs` (`Assets/Scripts/Implings`).

- Small (1/3 tile size) — up to two can work the same tile at once. Growing into a full-size Imp after enough digging is noted for later but not implemented yet.
- **Mana-conjured, not recruited** — no Lair/Hunger/Pay/Happiness needed. `ImplingSpawner.SpawnImplingAt` summons one directly out of mana (reserved from the Throne Room's pool), rather than coming through the Portal like every other creature.
- **Skill slot 1: "Mine"** — a weak pickaxe swing, only effective against Rock walls and resource veins (and other Imps) — not a real combat attack. Strength drives its damage per hit, Attackspeed drives its hit interval (`1 / Attackspeed`); level-1 values (Strength 20, Attackspeed 1) match the original hardcoded numbers exactly.
- Movespeed drives movement. Mana, Intelligence, and Craftmanship exist on its stat block but aren't consumed yet (no mana-cost abilities, no crafting); Armor/Lifesteal now apply in [[Combat]].
- **Exp** — every landed "Mine" hit (Digging or Mining, regardless of wall type or whether that hit finishes the wall) grants 5 exp: 25 exp for a solo Rock wall (100 HP / 20 dmg = 5 hits), 50 exp for a solo Gold wall (200 HP / 20 dmg = 10 hits). Training and combat as exp sources don't exist for the Imp (it doesn't use either).

## Jobs

Digs (Mine mode), reinforces, builds, mines resource veins (Gold/Regenerating Gold/Mana Crystal — same Dig job pool, just yields resources into `ImplingInventory` instead of just breaking the wall), claims newly-dug floor, and repairs damaged room tiles — see [[Rooms]] and [[Grid, Jobs & Economy|Grid-Jobs-Economy]] for how the job board ranks and assigns all of these.

Two combat carry jobs — **Rescue Ally** (friendly downed body → owned [[Lair]]) and **Capture Enemy** (hostile downed body → owned [[Jail|Rooms#jail]] pit) — are **reorderable job-priority entries** now (2026-09-08), at the top of the Impling-menu list by default (`RescueAlly, CaptureEnemy, Dig, RepairRoom, Reinforce, Build, Claim`) but movable like any other kind. The work still runs Imp-side (a downed body is a moving target the coord-keyed board can't track) — the board just calls the Imp's handlers at each kind's spot in the order.

## Combat

An Imp **flees every hostile except another Imp**, pathing toward its own [[Throne Room|Throne-Room]]. Imp-vs-Imp — fought with "Mine" — is the one fight an Imp picks. It has no morale or hunger, so a fighting Imp only breaks off at HP ≤ 20% or when grabbed. An Imp carrying a downed body that comes within aggro of a non-Imp hostile drops the body and flees.

**An Imp that loses a fight doesn't drop a [[downed body|Combat#downed-bodies-and-defeat]]** (2026-09-08) — it's a mana construct, not a rescuable creature, so it just vanishes and its reserved upkeep mana (20) returns to the Throne Room pool. Every other creature faints instead. See [[Combat]].

Each Imp can carry up to 60 weight (`ImplingInventory.MaxWeight`) — gold and mana crystals both weigh 1 per unit. The moment it hits capacity, it abandons its current job and heads off to deposit: gold to the nearest Treasury tile with room, mana crystals to the Throne Room (no capacity limit).
