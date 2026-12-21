# Changelog

## [0.5.3] - 2026-12-21

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.5.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.5.1] - 2026-12-18

### Fixed
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/*.json`

## [0.5.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-cinematic:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`, `voice`, `moderate`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/editor.lua`
- `client/modules/nui.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/main.lua`
- `server/modules/admin.lua`
- `server/modules/collab.lua`
- `server/modules/media.lua`
- `server/modules/projects.lua`
- `server/modules/settings.lua`
- `server/modules/voice.lua`
- `server/permissions.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.4.7] - 2026-12-18

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `client/modules/nui.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `web/*`

## [0.4.6] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/version.lua` (new)
- `web/*`

## [0.4.5] - 2026-12-16

### Changed
- Hungarian texts: the last English names are translated.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/*`

## [0.4.4] - 2026-12-14

### Fixed
- Opening another page in a panel now always starts at the top of the page, so you do not have to scroll back up.
- Long side menus fade out at the bottom when more items are below. The fade goes away when everything fits.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.4.3] - 2026-12-14

### Added
- AI voice panel: a list of the spoken lines already in the project (sample narration and earlier speech). You can edit a line and make it again with another voice or model, one by one or all at once. The clip stays in its place.
- Setting "The voice's own settings" in the AI voice panel: on, the voice sounds like on the ElevenLabs site; off, the sliders are used.

### Changed
- The AI voice panel starts with the narrator and model set in `/cinematicconfig`, so the studio and the sample narration use the same voice.
- Remade lines keep the tone of the lines before and after them.

### Files
- `CHANGELOG.md`
- `client/modules/nui.lua`
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `server/modules/voice.lua`
- `web/*`

## [0.4.2] - 2026-12-14

### Added
- AI music for the samples: with an ElevenLabs key (and a plan with music) every sample gets its own score, with the drop on the action. Built-in tracks stay when it is not possible. Setting: "AI music for the samples".
- Loading screen while a project opens (area, models, actors with progress), a small loader for later changes, and a loader while a template is made.
- Warning when a sample is placed "here" and the area is full of buildings (the paths would go through walls).

### Changed
- Samples have faster editing (long shots cut on the beat, every second one punched in) and more words on screen.
- The narration is read with the voice's own ElevenLabs settings (it sounds like on their site), in better quality and as one flowing read. Existing lines are made again once.
- Actors load in the background: models and animations at once, the map and the ground first, then a few actors a frame. They stay in place until the ground is there.
- Vehicles moved by a recording glide along their path (no bouncing off walls), their wheels turn and helicopter rotors spin.

### Fixed
- Slow motion, colour filters (for example the drug filter) and shakes could stay on after the editor was closed.
- The automatic narrator did not find the new narration files.

### Files
- `CHANGELOG.md`
- `client/modules/actors.lua`
- `client/modules/editor.lua`
- `client/modules/engine.lua`
- `client/modules/viewer.lua`
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `server/modules/admin.lua`
- `server/modules/narration.lua`
- `server/modules/samplemusic.lua` (new)
- `server/modules/settings.lua`
- `server/modules/voice.lua`
- `shared/defaults.lua`
- `types/cinematic.lua`
- `web/*`

## [0.4.1] - 2026-12-14

### Fixed
- AI narration files could not be saved: the `origin` column of `bxnde_cinematic_media` was too short. It is widened automatically on start.
- The narration is made three lines at a time, so it is ready about three times faster.
- Finished narration lines were counted as failed (the panel showed an error and "0 / 35").
- A failed save no longer leaves file parts behind (old leftovers are removed on start), and a failed line no longer leaves the narration stuck on "running".
- The ElevenLabs key field is a proper form now (no browser warning), and Enter saves the key.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `server/modules/database.lua`
- `server/modules/media.lua`
- `server/modules/narration.lua`
- `web/*`

## [0.4.0] - 2026-12-14

### Added
- The ElevenLabs key can be set in `/cinematicconfig` (Media library and AI voice). The server tests it and keeps it to itself; players never see it. The page explains step by step where to get the key.
- AI narration of the samples: after the key is set, every sample gets a short trailer narration once, in the server language. New sample projects open with it on their own voice track, and the music gets quieter under it. The narrator voice can be picked in the panel.
- Faction templates have a search field and type filters; two rows are shown and the rest scrolls.
- New table: `bxnde_cinematic_secrets` (created automatically).

### Changed
- Requires bxnde-bridge 0.16.0 (faction data only from the database, faction settings in `/bridgeconfig`).

### Fixed
- The settings panel tutorial no longer opens when it is turned off in bxnde-bridge.

### Files
- `CHANGELOG.md`
- `client/modules/nui.lua`
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `server/modules/admin.lua`
- `server/modules/database.lua`
- `server/modules/media.lua`
- `server/modules/narration.lua` (new)
- `server/modules/settings.lua`
- `server/modules/voice.lua`
- `shared/defaults.lua`
- `types/cinematic.lua`
- `web/*`

## [0.3.0] - 2026-12-14

### Added
- AI voice with ElevenLabs: use your own subscription and cloned voices. Make speech (with subtitles), sound effects and music right in the studio; the result lands on the timeline and music gets quieter under the voice. Set the key with `set bxnde_cinematic_elevenlabs "sk_..."`. Access, model, daily character limit and cooldown are in the settings panel.
- Media library: upload your own audio, images and video from your PC, rename, share with other editors and delete them. Size limits per file type, per player and in total.
- New built-in sound library: 21 music tracks, 71 sound effects and 8 ambiences from freesound.org, all CC0, trimmed and loudness balanced (list in `SOUNDS.md`). Calmer, more balanced trailer sound in every sample.
- Faction templates: trailers made from your server's own data (police, sheriff, EMS, fire, mechanic shops, restaurants, crime groups) with their real garages, vehicles and helicopters, matching music, emergency lights and particles.
- Real GTA particle effects, world lights (emergency strobe, spotlight) and 3D screen particles (dust, embers, snow, sparks and more).
- New step-by-step tutorial on every open (or only the first, or off: settings panel → Studio). Task steps only move on when you really did them, and it continues where you left off. The settings panel has its own tutorial too.
- New tables: `bxnde_cinematic_media`, `bxnde_cinematic_media_parts`, `bxnde_cinematic_voice_usage` (created automatically).

### Changed
- Requires bxnde-bridge 0.15.0 (faction data).
- The old self-made sounds were replaced by the new library.

### Files
- `CHANGELOG.md`
- `README.md`
- `SOUNDS.md` (new)
- `client/modules/editor.lua`
- `client/modules/engine.lua`
- `client/modules/nui.lua`
- `client/modules/studio.lua`
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `server/modules/database.lua`
- `server/modules/media.lua` (new)
- `server/modules/settings.lua`
- `server/modules/studio.lua`
- `server/modules/voice.lua` (new)
- `shared/defaults.lua`
- `shared/utils.lua`
- `tools/sound/beats.json` (new)
- `tools/sound/beats.py` (new)
- `tools/sound/credits.json` (new)
- `tools/sound/fsearch.py` (new)
- `tools/sound/gen.py` (new)
- `tools/sound/picks.txt` (new)
- `tools/sound/process.py` (new)
- `tools/sound/report.json` (new)
- `tools/sound/synth.mjs` (deleted)
- `types/cinematic.lua`
- `web/*`

## [0.2.0] - 2026-12-13

### Added
- New poster look for titles and effects: torn paper collage, paint splats, graffiti tags with the server name, brush stripes and hand drawn doodles (arrows, star, crown, lightning, tick, heart, circle) that draw themselves.
- New title styles: Promo (wide heavy main word with a brush accent), Brush (text over a brush stripe) and Torn (magenta text on a torn white paper strip).
- New effects in the library: Brush wipe (big brush strokes sweep over the picture), Doodle and Paper collage.
- New sounds: brush swish and spray hiss.

### Changed
- All seven sample projects now use the poster look: cyan / magenta / white / black colours, cuts and titles on the beat of the music, brush wipes between scenes, glitch, shake and flash on the hits, slow zoom, grain and vignette all the time.
- The graffiti tags in the samples show the server name (`sv_projectName`).
- All sound now goes through a limiter, so stacked music and effects do not distort.

### Files
- `CHANGELOG.md`
- `client/modules/nui.lua`
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `tools/sound/synth.mjs`
- `web/*`

## [0.1.1] - 2026-12-13

### Fixed
- Film grain no longer shows big flickering pixel blocks over the whole screen. It is now fine, soft and moves at film speed.

### Changed
- New projects in the simple editor start without film grain. You can turn it on with one click.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.1.0] - 2026-12-13

### Added
- Studio (`/cinematic`): project browser (create, rename, duplicate, share, export / import, delete) and a video editor in game.
- Multi-track timeline: camera, effects, titles, world, audio and actor tracks; move, trim, split, snap, zoom, markers,
  in / out range, loop, mute / solo / lock, undo / redo, copy / paste, keyboard shortcuts.
- Camera shots with keyframes, spline paths, easing curves, field of view, roll, depth of field, follow / look at an actor,
  12 ready-made camera moves, free fly camera and the camera path drawn in the world.
- Actors (peds, vehicles, props) with animations, scenarios, vehicle states and motion recording.
- Effects, titles, weather / time / time-lapse, audio tracks with fades.
- Live collaborative editing with presence (playhead, selection, camera of the other editors).
- Rockstar Editor recording, clean full screen preview, cutscene playback for players (export `PlayProject`).
- Settings panel pages: Access (everyone / ACEs / groups), Studio limits and editor defaults, Collaboration & media.
- Guided tutorial on the first open (project browser and editor), restartable with the Tutorial button.
- Seven trailer-grade sample projects: server trailer, night pursuit, street race, dawn raid and car commercial
  (built at the airport or in front of the player), plus two location films on Del Perro Pier and Legion Square.
  Up to 100 vehicles, NPCs and props, 15-33 beat-cut shots, speed ramps, transitions and kinetic titles.
- Built-in sound library: 10 music tracks (a score for every sample plus 3 free tracks) and 33 sound effects
  (whooshes, hits, risers, sirens, crowd, engine, helicopter...). All made for this script, free to use.
  Samples come with their score and sound effects on the cuts, titles and scenes.
- Help that stays open while working: Help drawer (F1) with every topic, a tip bar that tells what to do with
  the selection, labelled tool buttons with their keys, styled tooltips.
- Own dropdown lists (search, keyboard) instead of the browser ones.
- Title styles (lower third, kicker, tag, outline, logo) and animations (punch, slide, wipe, glitch, tracking,
  letter by letter, blur); effects: whip, glitch, light leak, strobe, scanlines, camera viewfinder.
- Slow motion also slows the recorded motion of the actors.
- Simple editor (`/cinematiclight`, command editable in the panel): shots in a row, one style, weather and music
  for beginners; switch to the full editor and back with one button.
- English and Hungarian.

### Files
- `CHANGELOG.md` (new)
- `README.md` (new)
- `client/*` (new)
- `fxmanifest.lua` (new)
- `locales/*` (new)
- `server/*` (new)
- `shared/*` (new)
- `tools/sound/synth.mjs` (new)
- `types/*` (new)
- `web/*`
