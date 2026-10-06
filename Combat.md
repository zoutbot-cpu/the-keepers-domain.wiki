# Combat

The first creature-vs-creature fighting system (v0.0007). It generalizes the wall/room-attacking mechanic [[Happiness|Creatures#happiness]] already uses (Strength/Attackspeed-driven hits) into fighting between live creatures, and adds everything that only matters once two creatures can hurt each other: who counts as an enemy, target acquisition, breaking off, and what happens to the loser.

**First playtested 2026-09-03** — the core fight loop holds up (both keepers engage across any claimed floor; the fight → faint → haul chain runs), but the numbers are untuned and **jailing was flagged as rough** (capture flow / prisoner handling — deferred). Every value below is still a placeholder.

Because every keeper defaults to **Aggressive** toward every other, combat only actually happens on a **multi-keeper level** — reached today via the [[debug player switcher|Multiplayer#local-player--debug-switcher]] an [[online session|Multiplayer#online-v00080]], or against the [[AI opponent|AI-Opponent]] (Skirmish / Start Game). The **Settings menu has a stance editor** now (2026-09-08 — one row per rival keeper, Aggressive/Neutral/Friendly; flip keepers with the switcher to set the other direction), so a keeper no longer has to stay hard-Aggressive.

## Keeper stances

Every keeper holds a **stance** toward every other keeper, stored in a single `StanceRegistry` (`Assets/Scripts/Core`):

- **Aggressive** (default) — every hostile creature in aggro range is a target; attack on sight.
- **Neutral** — nobody is a target until that keeper's side has actually hit them; from then on *that individual* retaliates against its attacker, and same-owner creatures within aggro range assist. Hitting a Neutral keeper's creature does **not** flip your keeper stance.
- **Friendly** — a struck creature still retaliates, but nearby allies don't assist and nothing ever auto-aggros.

Stances are **directional** (P1 can be Friendly toward P2 while P2 is Aggressive toward P1) and each creature reads *its own* keeper's stance toward the other side. Wild/unowned creatures use a pseudo-owner that's Neutral toward everyone. Changing a stance never auto-disengages fights already in progress.

## Detection and targeting

- **Aggro radius** — a new creature stat, **5 tiles** for everyone to start (`Creature.DefaultAggroRadius`). Scan is throttled to every 0.25s.
- **Line of sight** — a straight grid trace (`DungeonGrid.HasLineOfSight`, supercover), blocked only by Rock/Bedrock. A target must be in LOS *and* aggro radius to be acquired.
- **Target selection** — nearest valid hostile. One current target at a time (no threat table).
- **Drop conditions** — target released when it's downed, leaves aggro range and stays out, or LOS is broken for **3 continuous seconds**.
- **Leash** — chasing a target more than **7 tiles from where the fight started** breaks the creature off (measured from the engagement spot, so a creature dropped into an enemy base still defends itself where it stands).

## Attacking

- Melee (range 1) until skills define otherwise. Hit cadence `1 / Attackspeed` — same shape as the Imp's "Mine" and the Happiness wall-attack.
- **Damage** driven by **Strength**. **Armor** is flat reduction (`max(0, incoming − Armor)`). **Lifesteal** heals the attacker on every hit that deals damage (first use of the stat).
- Multiple attackers share a tile and stack hits against one HP pool — no surround limit.
- Windup / cooldown / projectiles / mana cost / AoE / friendly fire are all deferred to skill slots 2–6.
- **Combat exp**: +1 per point of damage dealt, +0.5 per point taken, granted on each hit (not on kill).

## The Throne as a target

The [[Throne Room|Throne-Room]] is attackable (`IAttackTarget`): **1000 HP, +10/sec regen**, so a lone wanderer can't scratch it — it takes a sustained warband. It carries a scaled-up `CreatureHealthRing` "foot-circle" that's **hidden while at full HP**. Attacking it rallies the owning keeper's nearby idle defenders.

**Reaching 0 HP is that keeper's defeat** (2026-09-08): `ThroneRoom.Defeated` fires once, regen stops, `IsAlive` goes false so attackers lose interest, and `WorldBuilder.HandleThroneDefeated` shows an `EndScreen` overlay — **DEFEAT** if it's the local player's (index 0), **VICTORY** once every rival Throne is also down — with a Main Menu button. On a networked host the outcome is pushed to the client's own `EndScreen` (`NetGame.NotifyMatchOverRpc`). The sim keeps running behind the overlay; it's a result screen, not a pause.

## Breaking off (priority)

While a creature has a target, combat overrides its whole normal priority list *unless* one of these pulls it out (checked every frame, in order):

1. **Happiness Leaving (0–10)** — walk to the Portal / "destroy the domain" still wins.
2. **HP ≤ 20%** — flee to the creature's own keeper's Throne Room (fight cornered if no path).
3. **Grabbed by the hand** — drops the target immediately; doesn't resume on release.
4. **Hunger < 30** — break off and eat.
5. **Happiness < 30** — leave the fight if a path away exists.

After combat ends: HP ≥ 80% resumes the interrupted task; otherwise rest on a claimed [[Lair]] tile (**+25% MaxHP/min**) until 80%.

## Downed bodies and defeat

A **non-Imp** creature reduced to 0 HP **faints** rather than dies — its agent is **disabled, not destroyed** (`DownedBody`, `Assets/Scripts/Creatures`), preserving kind / name / level / exp / owner for a clean stand-up. The placeholder capsule tips onto its side.

*An **Imp** at 0 HP just dies* (2026-09-08) — a mana construct isn't a rescuable creature — and its reserved upkeep mana (20) returns to the [[Throne Room|Throne-Room]] pool. See [[Imp#combat]].

- **Faint-HP pool** — **10% of MaxHP**, doesn't regen while down. Creatures drop a target on down, so depleting this is a **deliberate** re-target — see the setting below. Hitting 0 faint-HP is **permanent death**.
- **Coming to** — a body left undisturbed for **60 seconds** stands back up on its own and paths to a Lair to finish healing. Any hit resets the timer. This is the capture/finish window.
- **Recovery** — carried to one of its own keeper's Lair tiles → **+25% MaxHP/min**, then stands up with level/exp intact.
- **Capture** — carried to an enemy [[Jail|Rooms#jail]] pit → becomes that keeper's `JailedPrisoner`, feeding the existing Jail → [[Conversion Class|Rooms#conversion-class]] pipeline. The parked capsule **stands upright** as a live prisoner (2026-09-08 — it used to keep the tipped-over faint pose). A jailed prisoner self-heals: instant **+10% MaxHP** on entry, then **+5% MaxHP/min**, visible on its health ring.
- A body dropped onto **Lava or into a Chasm** dies immediately (carrying one *over* Lava/Chasm is fine — only a body left at rest on one dies).
- The player's [[Grab hand|Level-Designer]] can carry downed bodies directly.

### "Finish off enemies" setting

An Aggressive creature standing over a knocked-out enemy only beats it to death (`Combatant.TryFinishDownedEnemy`) when this is on. **Off by default** (bottom bar → Settings; reset each game) — so by default a downed creature always gets its full come-to window / a chance to be captured.

## Imp jobs and Imps in combat

- **Rescue Ally** (carry a friendly downed body to an owned Lair) and **Capture Enemy** (carry a hostile downed body to an owned Jail pit, only if a free pit exists) are **reorderable `JobKind`s** in the Impling-menu priority list (2026-09-08 — default at the top: `RescueAlly, CaptureEnemy, Dig, RepairRoom, Reinforce, Build, Claim`). The board invokes the Imp's own handlers (`TryStartRescueJob`/`TryStartCaptureJob`) at each kind's spot in the order — the work stays Imp-side because a downed body is a moving target the coord-keyed board can't track.
- Both sides' Imps race for a body; first to pick it up wins, the body drops off every other board.
- An **Imp flees all hostiles** (toward its own Throne Room) **except enemy Imps** — Imp-vs-Imp (fought with "Mine") is the one fight an Imp picks. A carrying Imp that comes within aggro of a non-Imp hostile drops the body and flees.

## Assist and alarm

- **Assist** — when a Neutral-stance creature is first hit, same-owner creatures within its aggro radius that aren't already fighting switch to the attacker.
- **Alarm** — any creature entering combat pings same-owner combat-capable creatures within **5 tiles**; idle ones path toward the fight. Imps ignore the alarm.

## Logging

`GameplayLog` is keeper-tagged now — `[P1]` / `[P2]` (`[wild]` for none). `Combatant` logs every hit (`[P1] Croak #0 hits [P2] Hexley #3 for 12 (34/80 HP)`) and every finishing blow to `Logs/gameplay-debug.log`.

## Netcode

Online connect, a lobby, client action-RPCs, and the client's read-only panels all work (v0.0008 — see [[Multiplayer]]), but **combat and the full simulation still run host-only**; networking those (host-authoritative resolution of every HP/damage/RNG/faint/capture — M3) hasn't started. The sim is thoroughly non-deterministic (`Time.deltaTime`, `UnityEngine.Random`, client-local IDs, Unity pathfinding), so lockstep isn't viable — host-authority is the model. Prerequisite refactors: **the `GridMover` extraction is mostly done** (2026-09-08 — the 5 Monster agents + the Imp share one; `Combatant` still holds its own copy and is the last piece); then a host-gated sim tick, host RNG/ID services, and splitting `GameBootstrap` into "host builds / client receives".

## Deferred

Folding `Combatant`'s own path/move copy into `GridMover`; the health-ring damage flash; ScriptableObject stat blocks; a proper stance *screen* (the Settings-menu editor is functional but bare).
