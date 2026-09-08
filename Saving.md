# Saving a game

Two `LevelData` / `LevelFileIO` slots back all persistence (JSON under `Application.persistentDataPath/Levels/`, with a build-bundled fallback under `Resources/Levels/`).

## `level1` — the starting template

Bundled in the build (`Resources/Levels/level1.json`). **"Start Game (offline)" always loads this** — a fresh run — and deletes any mid-game save first. `GameBootstrap.SaveStartingLevelAsLevel1` only ever *writes* it on a truly first-ever install with neither a bundled copy nor a save (in practice a no-op now). Edit it in the [[Level Designer]] to change what a fresh game starts from.

## `savegame` — the mid-game save (2026-09-08)

The in-game **Settings menu → "Save game"** button (`GameBootstrap.SaveGame`) snapshots the running world through `CaptureWorldToLevelData` — a throwaway `LevelDesignerSession` does the tile/creature scan (`CaptureLiveCreatures(buildVisual: false)` + `BuildLevelData`), then per keeper from the live `KeeperContext`:

- gold (`Treasury.TotalGold`), the mana pool (`Throne.MaxMana`), **bacon** (`Tavern.TotalBacon` → new `LevelPlayerData.StartingBacon`)
- the palette colour index (`LevelDesignerColors.NearestIndex(ctx.Color)`) and the Throne / Portal structure markers

Every creature's **level + exp** ride along too (new `LevelCreatureData.Level`/`Exp`, restored by `Creature.SetProgress` in `RestoreWorldCreatures` — the spawners are `void`, so it reads the just-spawned agent off its species roster).

### Resuming

- **Offline** — the Main Menu shows a **Continue** button whenever `savegame` exists (`LevelFileIO.SaveExists`); it loads the save through the ordinary `BuildWorld` path.
- **Online** — pick `savegame` (shown as "Resume saved game") in the lobby's map picker; the host rebuilds the 2-keeper world and the client rejoins as keeper 1. See [[Multiplayer#resuming-an-online-save]].
- The **[[EndScreen|Combat#the-throne-as-a-target]]** (match over) deletes `savegame` — a save of a finished run would just reload into a lost/won match.

### Not captured (resets to defaults on load)

Creature hunger / pay / happiness / current HP / task, queued dig/reinforce/build jobs, jailed prisoners, downed bodies, reserved mana (re-derived as Imps re-spawn). Deepening these — plus a single-player pause and a dedicated resume screen — is on the roadmap.

## Multiplayer pause / vote to Save & Quit

See **[[Multiplayer#pause-and-vote-to-save-and-quit]]** — either player can pause the online game (freezing the sim for both) and, from the pause overlay, vote to Save & Quit; once unanimous the host writes `savegame` and everyone returns to the menu.
