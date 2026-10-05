# Fog of War

Per-tile fog of war for the **local keeper** (owner 0 offline / on the host, owner 1 on the networked client) — `Assets/Scripts/Grid/FogOfWar.cs`. Landed 2026-10-05, extended to the networked client the same day (offline-compile-clean; not yet Editor/MP-verified).

## Three tile states

- **Unseen** — never revealed. Renders as plain unmined Rock, so a dug-out area, a room, a resource vein, a terrain feature — and especially a rival keeper's whole domain — all read as solid rock. Wall decorations (gold nuggets, Chasm spikes, the Holy-Ground star) are hidden too. Half-wall mode squashes fog rock too — an Unseen tile only ever shows plain Rock and fogged creatures / props are hidden, so a half-height fog plain exposes nothing. (It used to stay full height.) **Your own queued Mine/Reinforce/Construct icons stay drawn**, so you can see what you've selected in the dark.
- **Explored** — revealed before, no live vision now. Real geometry, dimmed (`FogOfWar.ExploredDim` = 0.6). Fixed structures stay drawn; creatures don't — the "static map" state.
- **Visible** — a friendly minion has vision right now. Normal render.

## Vision sources

- **Your own live minions** — every Imp and Monster agent you own reveals tiles within `VisionRadius` (5, matching the [[aggro radius|Combat]]) that pass `DungeonGrid.HasLineOfSight`.
- **Your own claimed territory** — every Claimed tile you own, plus a one-tile ring around it, so frontier walls and the dig markers on them read as discovered. Your whole dungeon is always live; fog only covers undug rock and a rival's domain.
- The local [[Throne Room|Throne-Room]] footprint is also seeded Explored at startup as a fallback.

Recomputed at 5 Hz, and skipped on ticks where no minion moved *and* no tile changed (it listens to `DungeonGrid.TileChanged`, so a fresh dig / claim / room reveals immediately). A vision-granting spell is a later feature — the system is shaped for extra vision sources.

## Objects off the grid

`FogObscurable` (a component + static list) hides things that aren't tiles: **creature** bodies show only where Visible; **structure** props (Throne, Portal meshes) show once Explored. Creature health/owner rings are hidden through `CreatureHealthRing.IsWorldPointVisibleForRing`. Room-manager decorations (bookcases, fences, gold piles) are **not** individually hidden yet.

## Selecting into the fog

A Mine job can only be queued on a tile that really is Rock, so a job on a fogged tile is a genuine wall picked blind. When that tile comes into live view, `DungeonGrid.ClearStaleQueuedJobs` drops the job if the "wall" turned out to be something else (a rival dug it first, it's a room, …), firing the normal cancel events.

**Only your own selections are drawn** — `DungeonGrid.LocalViewerOwnerId` gates queued-job icons by `QueuedByOwnerId` (set to the local keeper; `1` on a networked client; `-1` = all, in the [[Level Designer]]). Unlike fog itself, this follows the debug player switcher.

## Scope

Created by `WorldBuilder.BuildWorld` (offline play, Skirmish, Continue, the **[[Multiplayer]] host**) and by `BuildClientWorld` for the **networked client**. Only the **[[Level Designer]]** never creates one, so it renders everything live. Fog-driven refreshes are visual-only — they never fire `TileChanged` or a network replication delta. Fog is owner-locked: the debug player switcher doesn't re-anchor it.

### On the networked client

The client runs no simulation, so its fog takes vision from its own replicated creature ghosts (`CreatureNetView.All`, filtered by owner) instead of the host-only agent rosters, plus its claimed territory as usual. Its Throne Room isn't pre-seeded (the coord replicates later; claimed territory covers it), and it never clears queued-job flags itself — those are the host's state, and the host already validates every request. Client ghosts, Throne/Portal props and health rings all hide through the same hooks as on the host.

**The client's fog is visual only:** the host still sends the whole map and every creature, so a modified client could see through it. Not sending hidden state at all (interest management) is a later netcode job.

## Inspecting

View-mode Inspect respects fog: an Unseen tile only reads "Unexplored rock", and a creature is only inspectable where a minion can see it right now.

## Toggle

A **"Fog of war"** toggle in the Settings menu (default on, shown only when fog exists) turns it off and returns the map to a live render immediately. In an **online match** it's hidden outside the Editor / a development build, since turning fog off there would be a free map hack.

## Not done

- **Client fog is visual only** — the host still replicates hidden tiles and creatures (no interest management yet).
- Room decorations aren't individually fog-hidden.
- Fog doesn't follow the debug player switcher.
