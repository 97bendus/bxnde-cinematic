<div align="center">

# bxnde-cinematic

**A real video editor inside GTA — cameras, actors, effects, titles and sound on one timeline, edited together.**

![version](https://img.shields.io/badge/version-0.5.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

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
- bxnde-bridge 0.19.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core (or none, for the standalone parts)
- Optional: bxnde-interface (the bxnde look for notifications, menus, key hints...)

## Installation

1. **Download** `bxnde-cinematic` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-cinematic`. Keep the folder name `bxnde-cinematic`: exports and events use it.
3. **Install bxnde-bridge** 0.19.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-cinematic
   set bxnde_cinematic_elevenlabs "sk_..."   # optional: ElevenLabs API key for the AI voice, stays on the server
   ```
5. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-cinematic.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-cinematic:resetperms`.
6. **Start the server.** No SQL import: the `bxnde_cinematic_*` tables are created automatically. The console shows `[bxnde-cinematic] started (v0.4.7)`.
7. **Set it up in game**:
   - `/cinematicconfig`: settings, permissions, voice.
   - `/cinematic` opens the studio, `/cinematiclight` the simple editor.

**Updating**: download the new version, replace the `bxnde-cinematic` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Commands

| Command | Description |
|---|---|
| `/cinematicconfig` | Settings panel (name configurable) |
| `/cinematic` | Studio: project browser and editor (name configurable) |
| `/cinematiclight` | Simple editor for beginners: shots in a row, style, weather, music (name configurable) |
| `bxnde-cinematic:resetperms` | Server console: resets the panel permission |

## Permissions

Every action has its own rule on the **Permissions** page of the panel: ACE permissions, framework groups and jobs (`police` = every grade, `police:2` = grade 2 and up). A player matching any part of a rule may do the action. By default every rule allows the `command` ACE (older single rules are copied to every action on the first start).

| Action | What it allows |
|---|---|
| `config` | Open and save the settings window. |
| `voice` | Use the AI voice, set the key and narration. |
| `moderate` | Manage the projects and media of others, without limits. |

The `bxnde-cinematic.admin` ACE and the server console may always do everything. `bxnde-cinematic:resetperms` (server console) restores the defaults.

```
add_ace group.admin bxnde-cinematic.admin allow
```

## Security

Every request from a client is checked by the server before it runs (settings on the **Security** page):

- session token per player on every callback and server event
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- unknown requests, wrong tokens and actions without any permission are violations
- violations are logged to the console, fire `bxnde-cinematic:server:violation` (src, kind, detail, count) and the `OnSecurityViolation` hook, and kick the player after a number of them (default 5 in 10 minutes)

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

- `Custom.OnSecurityViolation(src, kind, detail, count)` (server): after a security violation (kind: `token`, `rate`, `payload`, `unknown`, `permission`).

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
