# Throne Room

The dungeon's central landmark — this project's original-IP stand-in for the genre's usual "heart" room (no EA names/assets, per the brief). Renamed from "Chaos Core" in v0.0005. `ThroneRoom.cs` (`Assets/Scripts/Rooms`).

- A fixed 5x5 room at the grid center, pre-carved and claimed the moment the game starts — not a player-buildable room like the other nine (see [[Rooms]]).
- A raised 3x3 platform in the room's middle, topped with a real dungeon_pack throne prop (falls back to a primitive platform+color-orb if that mesh hasn't been built locally yet).
- Holds a **Max Mana** pool: mana crystals mined from Mana Crystal Wall tiles raise it 1-for-1 (`ThroneRoom.MaxManaPerCrystal` — placeholder ratio, not a tuned economy) — see [[Grid, Jobs & Economy|Grid-Jobs-Economy]]. A label above the platform shows the current total.
- The game starts with **4 implings** already spawned, one on each corner of the platform, each mana-conjured directly from the Throne Room's own pool — see [[Imp]].
- **Attackable** as of v0.0007 (`IAttackTarget`): a hostile creature with no creature to fight walks up to an enemy Throne and hits it. **1000 HP, +10/sec regen** — a lone wanderer can't scratch it, it takes a sustained warband. Carries a scaled-up `CreatureHealthRing` "foot-circle" that's **hidden while at full HP**, and rallies the owning keeper's nearby idle defenders when hit.
- **Reaching 0 HP is that keeper's defeat** (2026-09-08): `ThroneRoom.Defeated` fires once, regen stops, and an `EndScreen` overlay shows **VICTORY** (once every rival Throne is down) or **DEFEAT** (yours fell) with a Main Menu button. On a networked host the result is pushed to the client too. The sim keeps running behind the overlay — it's a result screen, not a pause. See [[Combat#the-throne-as-a-target]].
- On a multi-keeper level each keeper gets their own Throne Room + Portal (see [[Multiplayer]]); the camera opens on the local player's.

Paired with the **Portal** (`Portal.cs`) — a fixed 3x3 room to its east, the way every non-Imp creature joins the domain (see [[Creatures#joining-the-domain]]) and the way a creature that hits 0 Happiness leaves through.
