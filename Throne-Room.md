# Throne Room

The dungeon's central landmark — this project's original-IP stand-in for the genre's usual "heart" room (no EA names/assets, per the brief). Renamed from "Chaos Core" in v0.0005. `ThroneRoom.cs` (`Assets/Scripts/Rooms`).

- A fixed 5x5 room at the grid center, pre-carved and claimed the moment the game starts — not a player-buildable room like the other nine (see [[Rooms]]).
- A raised 3x3 platform in the room's middle, topped with a real dungeon_pack throne prop (falls back to a primitive platform+color-orb if that mesh hasn't been built locally yet).
- Holds a **Max Mana** pool: mana crystals mined from Mana Crystal Wall tiles raise it 1-for-1 (`ThroneRoom.MaxManaPerCrystal` — placeholder ratio, not a tuned economy) — see [[Grid, Jobs & Economy|Grid-Jobs-Economy]]. A label above the platform shows the current total.
- The game starts with **4 implings** already spawned, one on each corner of the platform, each mana-conjured directly from the Throne Room's own pool — see [[Imp]].

Paired with the **Portal** (`Portal.cs`) — a fixed 3x3 room to its east, the way every non-Imp creature joins the domain (see [[Creatures#joining-the-domain]]) and the way a creature that hits 0 Happiness leaves through.
