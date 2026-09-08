# Grid, Jobs & Economy

## The four Impling tasks

- **Digging** — tapping a Rock tile in Mine mode queues a `RequestDig` job. Digging is HP-based, not a flat timer: each Rock tile has 100 HP (200 if reinforced), and an [[Imp]] deals 20 HP per hit on a 1-second cadence. Two implings sharing a tile roughly double the break speed since their hits stack against the same HP pool.
- **Claiming** — `DungeonGrid.CompleteDig` doesn't auto-claim a newly-dug tile; it fires `FloorNeedsClaim` and the job board queues that coord as a **claim job**: single-worker, no grace period (it's automatic, nothing for the player to mis-tap), resolved once an impling stands on it for a few seconds. Freshly dug floor sits Unclaimed (and un-Lair-able) until an impling gets to it. A claim job also isn't offered until it borders at least one already-Claimed tile — territory grows outward from the claimed frontier one ring at a time, not by an impling being free to claim any reachable dug-out tile regardless of how disconnected it is.
- **Reinforcing** — tapping a Rock tile in Reinforce mode queues a `RequestReinforce` job (1-second mis-tap grace period, same as digging). Sets a tile's HP to 200 instead of 100 and darkens its color; still just Rock underneath, so digging it back out takes twice the hits. Mutually exclusive with a pending dig job on the same tile.
- **Building** — the reverse of digging: tapping a Claimed, room-free Floor tile in Construct mode queues a `RequestBuild` job. Turns the tile back into ordinary full-HP Rock; ownership is untouched, so digging it back out later doesn't need a fresh claim job.

Dig, claim, reinforce, and build jobs are ranked the same way (nearest-by-travel-distance) but as four separate pools, each with its own candidate-gathering and validity rules — `BuilderJobBoard.TryClaimNearestJob` walks a **reorderable priority list** (`RescueAlly, CaptureEnemy, Dig, RepairRoom, Reinforce, Build, Claim` by default, editable in the Impling menu) and fully depletes whichever kind comes first before even looking at the next one. Digging can also be paused outright — implings already mid-dig keep going, but no new dig job gets assigned while paused.

Room-tile repair is another pool (`RepairRoom`, auto-queued, non-cancelable). And **Rescue Ally** / **Capture Enemy** (carry a friendly / hostile [[downed body|Combat#downed-bodies-and-defeat]] to an owned Lair / Jail) are `JobKind`s in the same priority list now (2026-09-08 — default at the top, reorderable), but the work still runs Imp-side (`ImplingAgent.TryStartRescueJob`/`TryStartCaptureJob`, passed to the board as delegates it invokes at each kind's spot) since a downed body is a moving target the coord-keyed board can't track.

On a multi-keeper level each keeper has its **own** job board and the shared grid's dig/claim/reinforce/build/room-damage events carry the acting owner, so a board only ever works its own keeper's jobs — see [[Multiplayer]].

### Contested claiming (2026-09-08)

Territory grows into a **rival's** claimed floor as well as into unclaimed ground. An always-on 1 s sweep (`BuilderJobBoard.ScanForEnemyClaimCandidates`) queues a claim job on every rival-owned, non-room Floor tile that borders this keeper's own claimed frontier; an Imp standing next to it for the usual claim duration flips its owner (`DungeonGrid.ReclaimTile` — plain `ClaimTile` still refuses an already-Claimed tile, this is the deliberate exception). The losing keeper's own sweep re-queues it next tick, so a contested border reads as a slow tug-of-war one tile at a time. `Claim` stays lowest priority, so own unclaimed floor and every build job always finish first. Room tiles and Holy/Unholy Ground are never targets.

## Resources

Some Rock tiles are resource veins instead of plain wall. On the from-scratch single-player map they're scattered with low, independent odds per tile; the seed-based [[Map Generation|Map-Generation]] pass instead places an equal, symmetric set per keeper. The three vein types:
- **Gold Wall** — 200 HP, gold-tinted with scattered gold-nugget decoration.
- **Regenerating Gold Wall** — 1000 HP, regenerates 15 HP after any hit that doesn't finish it off (nets only 5 HP of real progress per hit at the default 20 HP/hit — slow, not infinite, since regen only fires on a hit that leaves the wall standing).
- **Mana Crystal Wall** — 100 HP, blue-teal colored, no decoration.

Every resource wall is mined, not dug: queued and assigned exactly like a plain Rock tile (same Mine-mode gesture, same Dig job pool, same multi-worker sharing) — the only difference is what happens once an impling starts working it (enters `Mining` instead of `Digging`, and each hit's yield goes into the impling's own inventory instead of just breaking the wall).

## Economy

Each impling can carry up to 60 weight — gold and mana crystals both weigh 1 per unit. The moment it hits capacity, it abandons its current job and heads off to deposit: gold to the nearest [[Treasury|Rooms#treasury]] tile with room, mana crystals to the [[Throne Room|Throne-Room]], which has no capacity limit. Mana crystals raise Max Mana 1-for-1 (`ThroneRoom.MaxManaPerCrystal`) — a placeholder ratio, not a tuned economy.

See [[Rooms]] for Treasury/Tavern/Slime Hatchery's own storage mechanics, and [[Creatures]] for Pay (drawn from the Treasury every 10 minutes per non-Imp creature).
