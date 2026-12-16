<div align="center">

# bxnde-cinematic

**A real video editor inside GTA — cameras, actors, effects, titles and sound on one timeline, edited together.**

![version](https://img.shields.io/badge/version-0.4.6-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Cinematic Studio for FiveM: a real video editor in game. Multi-track timeline, keyframed camera shots, actors with motion recording, effects, titles, weather and audio, live collaborative editing, and Rockstar Editor recording. No config file: everything is set in game and stored in the database.

## Features

- **Video editor layout**: library, program monitor (the game itself), inspector and a multi-track timeline
- **Timeline**: move clips between tracks, trim both ends, razor / split, snapping (clip edges, playhead, markers),
  zoom, markers, in / out range, loop, mute / solo / lock, undo / redo (200 steps), copy / paste / duplicate, keyboard shortcuts
- **Camera**: free fly camera, keyframes with spline or linear paths, per-key easing (smooth, linear, in, out, hold, custom bezier),
  field of view, roll, depth of field, follow an actor (car shots), look at an actor, 12 ready-made moves (orbit, crane, dolly zoom…),
  camera path drawn in the world
- **Actors**: peds, vehicles and props; animations (scrubbable), scenarios, vehicle state (lights, siren, doors, indicators),
  **motion recording** of a ped or a vehicle while the rest of the timeline plays (layered takes)
- **Effects**: 30 colour filters, fades, flash, letterbox, vignette, film grain, tint, blur, slow motion, camera shake, motion blur
- **Titles**: 6 styles with animation (zoom, rise, typewriter…)
- **World**: weather with transitions, time of day, time-lapse, rain, wind, blackout
- **Audio**: music / sound tracks (https links or a server library) with fades and volume, in sync with the playhead
- **Live collaboration**: several players edit one project at once, see each other's playhead, selection and camera
- **Output**: Rockstar Editor recording, clean full screen preview (for OBS), play the project as a cutscene for players nearby or from code
- **Tutorial**: a step-by-step guide on every open (or only the first, or off) through the browser and every part of the
  editor; task steps only move on when the player really did them, and it continues where it was left
- **Faction templates**: trailers built from the server's own data: police, sheriff, EMS, mechanic shops, restaurants and
  crime organisations (garages, vehicles, helicopters, locations), with matching music, lights and particles
- **AI voice (ElevenLabs)**: your own subscription and cloned voices: speech with subtitles, sound effects and music,
  straight onto the timeline (music ducks under the voice); daily character limit and access in the settings panel
- **Media library**: upload your own audio, images and video from your PC, share them with other editors, per-player
  and total storage limits
- **Particles and lights**: real GTA particle effects, emergency lights, spotlights and 3D screen particles
- **Sample projects**: a 60 second server trailer, a night pursuit, a street race, a dawn raid and a car commercial
  (built at the airport or in front of the player), plus location films on Del Perro Pier and Legion Square; cut on
  the beat with speed ramps, transitions, kinetic titles, their own score and sound effects
- **Built-in sounds**: 21 music tracks, 71 sound effects and 8 ambiences, all CC0 (public domain, see `SOUNDS.md`), loudness balanced, with preview
- **Help while working**: Help drawer (F1), a tip bar for the current selection, labelled tools with their keys
- **Motion graphics**: lower thirds, kickers, tags, outline and logo titles with punch / glitch / wipe / tracking
  animations; whip, glitch, light leak, strobe, scanline and viewfinder effects
- Projects stored in the database: rename, duplicate, share, export / import (JSON)
- Access: everyone, or only chosen ACEs / framework groups (settings panel)
- English and Hungarian

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge >= 0.16.0

## Installation

1. Put the `bxnde-cinematic` folder in your resources.
2. `server.cfg`:
   ```
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-cinematic
   ```
   Optional, for the AI voice: `set bxnde_cinematic_elevenlabs "sk_..."` (your ElevenLabs API key; it stays on the server).
3. In game: `/cinematicconfig` (settings), `/cinematic` (studio), `/cinematiclight` (simple editor).

No SQL import is needed, the `bxnde_cinematic_settings`, `bxnde_cinematic_projects`, `bxnde_cinematic_media`, `bxnde_cinematic_media_parts` and `bxnde_cinematic_voice_usage` tables are created automatically.

## Commands

| Command | Description |
|---|---|
| `/cinematicconfig` | Settings panel (name configurable) |
| `/cinematic` | Studio: project browser and editor (name configurable) |
| `/cinematiclight` | Simple editor for beginners: shots in a row, style, weather, music (name configurable) |
| `bxnde-cinematic:resetperms` | Server console: resets the panel permission |

## Permissions

By default anyone with the `command` ACE can open the panel; this can be changed on the panel. The `bxnde-cinematic.admin` ACE always has access.

Studio access is set on the **Access** page: everyone, or only the listed ACEs / framework groups. Panel admins always have access.

## Editor shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| ← / → (Shift) | Frame (second) step |
| ↑ / ↓ | Previous / next edit point |
| K | Keyframe from the camera at the playhead |
| S | Split at the playhead |
| C / V | Razor / select tool |
| I / O / X | In / out / clear range |
| M | Marker |
| L | Loop |
| N | Snapping |
| P | Program / free view |
| F or right mouse button | Fly the camera |
| G / H | Guides / hide interface |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+C / Ctrl+V / Ctrl+D | Copy / paste / duplicate |
| Delete | Delete the selection |

## Recording a video

- **Rockstar Editor**: Render → Rockstar Editor recording. The clip holds the game picture (the scripted camera, actors,
  weather, filters, depth of field). Titles, fades and music are UI layers: add them in the Rockstar Editor, or use the clean preview.
- **Clean preview**: Render → clean preview plays the range full screen with every effect, title and music; record it with OBS.

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

## Server exports

```lua
exports['bxnde-cinematic']:GetSettings()                    -- current settings
exports['bxnde-cinematic']:OpenSettings(source)             -- opens the panel (permission checked)
exports['bxnde-cinematic']:OpenStudio(source)               -- opens the studio (permission checked)
exports['bxnde-cinematic']:CanUseStudio(source)             -- boolean
exports['bxnde-cinematic']:GetProjects()                    -- { { id, name, owner, duration, updated } }
exports['bxnde-cinematic']:GetProject(id)                   -- project document (copy) or nil
exports['bxnde-cinematic']:PlayProject(targets, id, opts)   -- cutscene; targets = source, { sources } or -1; opts = { from?, to? }
exports['bxnde-cinematic']:StopProject(targets)             -- stops the cutscene
```

Example: an intro cutscene when a player joins.

```lua
AddEventHandler('playerJoining', function()
    local src = source
    SetTimeout(5000, function() exports['bxnde-cinematic']:PlayProject(src, 12) end)
end)
```

## Client exports

```lua
exports['bxnde-cinematic']:IsOpen()                   -- a window of this resource is open
exports['bxnde-cinematic']:Close()                    -- closes it (and the editor)
exports['bxnde-cinematic']:IsEditing()                -- a project is open in the editor
exports['bxnde-cinematic']:GetOpenProject()           -- id of the open project or nil
exports['bxnde-cinematic']:IsPlayingCutscene()        -- a cutscene plays
exports['bxnde-cinematic']:PlayDocument(doc, opts)    -- plays a project document locally
exports['bxnde-cinematic']:StopCutscene()
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-cinematic:server:settingsSaved', function(settings) end)
AddEventHandler('bxnde-cinematic:server:projectCreated', function(id, source) end)
AddEventHandler('bxnde-cinematic:server:projectDeleted', function(id, source) end)
AddEventHandler('bxnde-cinematic:server:projectOpened', function(id, source) end)
AddEventHandler('bxnde-cinematic:server:played', function(id, targets) end)
```

Server hooks (`server/custom.lua`): `CanUseStudio(src)`, `CanCreateProject(src, name)`, `CanDeleteProject(src, id)`, `CanShowNearby(src, id)`.

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-cinematic:client:menuOpened', function(view) end)
AddEventHandler('bxnde-cinematic:client:menuClosed', function(view) end)
AddEventHandler('bxnde-cinematic:client:refresh', function() end)   -- settings synced
AddEventHandler('bxnde-cinematic:client:editorOpened', function(projectId) end)
AddEventHandler('bxnde-cinematic:client:editorClosed', function() end)
AddEventHandler('bxnde-cinematic:client:cutsceneStarted', function() end)
AddEventHandler('bxnde-cinematic:client:cutsceneEnded', function() end)
AddEventHandler('bxnde-cinematic:client:rendered', function(projectId, from, to) end)   -- Rockstar Editor clip saved
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
