# AI Opponent

Every keeper flagged **AI** — Skirmish's P2, the bundled `level1`'s P2 (so **Start Game** too), any [[Level Designer]] "AI" slot — is played by a `KeeperAI` (`Assets/Scripts/AI/KeeperAI.cs`). Added 2026-10-06 (offline-compile-clean; not yet Editor-verified — every number below is a first guess).

## Plays by the player's rules

Every command goes through the same `IKeeperActions` interface the player's clicks use, so the AI digs, places rooms, summons Imps, recruits and reinforces exactly as a human could, paying the same gold and mana. It runs offline and on the [[Multiplayer]] host only — never on the networked client, and never for the client's own keeper even if the level marks that slot AI.

## What it does (every 1.5 s)

1. **Imps** — summons one when below 4–10 (grows with the dungeon) and the Throne has 20 free mana.
2. **Recruit** — any creature whose join requirements are met (see [[Creatures]]).
3. **Rooms** — a fixed build order: Slime Hatchery → Tavern → Training Room → Lair → Library → Hatchery → Lair → Jail → Hatchery → Conversion Class → Treasury → Training Room → Lair → Hatchery, then loops. For each it picks the spot near its [[Throne Room|Throne-Room]] needing the least digging that touches its own territory, digs it out, and places the room once it's claimed floor and the Treasury can pay. Skips a step it can't site; abandons one taking over 2½ minutes.
4. **Expand** — keeps 8 digs queued on its frontier: gold / mana veins first, otherwise within 11 tiles of its Throne. Never into a rival's border.
5. **Fortify** — once the core rooms are up, reinforces its outer shell a few walls at a time (which also grows [[wall torches|Terrain]]). It can't use auto-reinforce: that queues every frontier wall, and a wall queued for reinforcing can't be dug.
6. **Attack** — at **6** creatures it picks the nearest rival it's Aggressive toward. If there's no route to that rival's Throne it **digs a tunnel** (around reinforced walls where it can, re-planned every 30 s); once connected it **marches the army** to the enemy Throne Room. Creatures fight whatever they meet and siege the Throne on their own ([[Combat]]). Calls it off at **2**.

## The assault order

`MonsterAgent.OrderAssault(target)` — a march order that takes over only a creature's productive tier: Lair, hunger and mood still come first, a Leaving creature still leaves, an Unhappy one still refuses. Unreachable target → it goes back to its usual work and retries every 5 s. `null` recalls. It's the hook a player attack-command can reuse.

## Watching it

`Logs/gameplay-debug.log` logs, tagged with the AI's keeper, every room it plans / builds / gives up on, each tunnel plan, and when it attacks or retreats. Switch to its keeper with the debug player switcher (number keys) to follow its dungeon.

## Not done

- No defence logic beyond creatures' own aggro.
- Doesn't use the Grab hand, Bridges, or room selling; doesn't manage happiness or pay.
- No difficulty setting; may attack early if it reaches 6 creatures fast.
