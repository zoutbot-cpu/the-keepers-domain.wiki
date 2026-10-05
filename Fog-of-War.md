# Fog of War

Per-tile fog of war for the **local keeper (owner 0)** — `Assets/Scripts/Grid/FogOfWar.cs`. Landed 2026-10-05 (offline-compile-clean; not yet Editor/MP-verified).

## Three tile states

- **Unseen** — never revealed. Renders as plain unmined Rock, so a dug-out area, a room, a resource vein, a terrain feature — and especially a rival keeper's whole domain — all read as solid rock. Wall decorations (gold nuggets, Chasm spikes, the Holy-Ground star) are hidden too. Fog rock stays **full height even with "Half wall" on**, so squashing your own walls doesn't let you see over the fog. **Your own queued Mine/Reinforce/Construct icons stay drawn**, so you can see what you've selected in the dark.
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

Created by `GameBootstrap.BuildWorld`: offline play, Skirmish, Continue, and the **[[Multiplayer]] host**. The networked **client** and the **[[Level Designer]]** never create one, so they render everything live. Fog-driven refreshes are visual-only — they never fire `TileChanged` or a network replication delta. Fog is owner-0-locked: the debug player switcher doesn't re-anchor it.

A **"Fog of war"** toggle in the Settings menu (default on, shown only when fog exists) turns it off and returns the map to a live render immediately.

## Not done

- **No fog on the networked client** — the client sees the whole map, including the host's domain.
- Room decorations aren't individually fog-hidden.
- Fog doesn't follow the debug player switcher.
