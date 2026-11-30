<div align="center">

# 🎛 - 2: Vocal Pitch Workflow Booster for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://a7m9d-beeb.github.io/antares-auto-key-2/)

[![system](https://img.shields.io/badge/System-Win_10%2F11-2f81f7?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-Installer-54aeff?style=plastic&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Released-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

Antares - 2 turns the studio into a visual canvas where every sung note becomes a draggable shape on a pitch grid, snapping stray takes into with a single gesture. Producers watch detection light up in real time as audio streams through the plugin, then reshape vibrato, glide, and scale lock at the region level without ever leaving the DAW timeline. This README maps the plugin's engine modes, settings paths, shortcut palette, and Windows-specific fixes so engineers can wire tuning directly into tracking and mixing sessions. Think of it as the paint-by-numbers kit for vocals, where the numbers are scale degrees and the brushstrokes are yours.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Who It's For

This is for the tracking engineer with a vocalist in the booth and a session clock running, the mix engineer who wants every note seated in the scale without flattening the performance, and the songwriter sketching harmonies late at night who needs a take to land on pitch before the idea evaporates. Antares - 2 fits where the voice meets the timeline: comping sessions in Pro Tools, Studio One, Cubase, and Reaper, where each detected note becomes a movable region and the scale grid stays visible over the arrangement. It's built for producers who tune surgically rather than globally, who reach for vibrato depth and retune speed the way a painter reaches for a different brush, and who want the pitch engine to follow the clip boundaries the host already draws. If your workflow treats the vocal as a living performance that deserves editing per phrase, per syllable, per breath, this tool belongs in the chain.

## Key Capabilities

**Automatic Detection** — listen to any take and - 2 reads the tonal center for you, sketching the scale across the arrangement so the first note always lands on solid ground.

**Real-Time Pitch Editing** — ride the pitch of a live vocal in the moment, nudging stray notes back into the fold while the performance keeps its breath and movement.

**Scale Snapping** — draw a scale once and every note clicks into its nearest degree, painting a clean harmonic grid under the whole session.

**Vibrato Control** — sculpt the natural shimmer of a held note, tightening a wobble into a steady glow or loosening a flat line into a living, breathing tail.

**Formant-Aware Shifting** — move pitch without turning the singer into a cartoon; the body of the voice stays anchored while the note travels.

**Per-Note Editing** — every detected note appears as its own region on the timeline, ready to be dragged, muted, or reseated, so the tuning pass feels like arranging rather than surgery.

**Flexible Workflow Modes** — flit between a fast tracking pass and a patient render pass, choosing how much of the session's CPU to spend chasing perfection.

**Preset Library** — genre-tuned starting points for pop, gospel, rap, and electronic vocals let a session open already in the right and character.

**Configurable Session Memory** — scale choices, retune curves, and UI state are remembered per user and per session, so the tool picks up exactly where the last mix left off.

## Engine and Workflow Modes

2 gives you three ways to work, each with a distinct feel under the fingers. Pick the one that matches the moment, not the other way around.

**Live Mode** is the performance stage. Detection runs lean and fast, reporting pitch, MIDI note, and confidence in roughly six milliseconds at a 128-sample buffer, so the tuning you hear is the tuning the vocalist hears in their headphones. Perfect for tracking sessions where the artist wants to hear the correction as they sing, and where a hard snap or a slow glide can be dialed in on the fly with the retune slider. CPU stays polite, leaving headroom for the rest of the session.

**Balanced Mode** is the mixing desk. Detection runs a touch deeper, trading a handful of milliseconds for noticeably cleaner note mapping, and the engine settles into a stable middle ground that suits comped takes and mid-size arrangements. Most users will leave - 2 here once the take is in the can and the work shifts from performance to polish.

**Offline Mode** is the darkroom. The full take is analyzed end to end at the highest accuracy the engine offers, catching the stubborn pitch drift and quiet vibrato wobble that real-time passes can skim past. Render a finished vocal print here before committing to the mix, or let it run in the background while you work on the next track.

Alongside the three engine modes, **ARA region sync** reads the clip boundaries straight from your DAW, aligning every note edit with the arrangement timeline so grid overlays and note regions line up exactly where you see them. And the **standalone helper** offers a quick listening check outside the session, handy for auditioning a scale before you commit to it in the mix.

Switching modes is instant, non-destructive, and safe to do mid-session, so you can track in Live, audition in Balanced, and print in Offline without leaving the arrangement. The engine remembers your last choice per project, so each session picks up where you left it.

## Configuration and Shortcuts

Shape the workspace before you tune a single note. 2 keeps its behavior in a handful of human-readable files, and once you know where they live, the plug-in starts to feel less like a black box and more like a rack unit you patched yourself.

**Where things live**

- `%LOCALAPPDATA%\Antares\AutoKey2\config.json` — your per-user engine settings, scale library, and window layout. This is the first file to open when something feels off.
- `%APPDATA%\Antares\AutoKey2\presets\` — saved tuning chains, one file per preset, easy to copy between machines.
- `%PROGRAMDATA%\Antares\AutoKey2\scales\` — shared scale definitions every account on the machine can read.
- `%LOCALAPPDATA%\Antares\AutoKey2\logs\engine.log` — the running story of pitch detection and host handshakes.
- `%PROGRAMDATA%\Antares\AutoKey2\installation.json` — plug-in format registration and the ARA shim manifest.
- `%APPDATA%\Antares\AutoKey2\autokey-cli.toml` — default arguments for the helper CLI.

**Dialing in the defaults**

| Setting | Default | What it changes |
|-|-|-|
| `engine_mode` | `balanced` | Choose `live`, `balanced`, or `offline`; offline trades speed for precision. |
| `retune_speed` | `55` | Integer 0–100; lower values glide, higher values snap. |
| `formant_preserve` | `true` | Turn off and the vocal thins out fast. |
| `scale_lock` | `chromatic` | The lookup scale used before a session scale is picked. |
| `update_channel` | `stable` | Switch to `beta` for early engine builds. |
| `log_level` | `info` | `error`, `warn`, `info`, `debug`, or `trace`. |
| `telemetry_enabled` | `false` | Anonymous usage metrics, off unless you opt in. |
| `ara_region_sync` | `true` | Keep on unless the host complains about the ARA handshake. |

**Hands on the keyboard**

- `Ctrl + B` — bypass the selected instance, instant A/B against the dry take.
- `Ctrl + Shift + S` — open the scale selector.
- `Ctrl + Shift + N` — snap selected notes to the nearest scale degree.
- `M` — mute a selected note region.
- `Up` / `Down` — nudge retune speed by one; hold `Shift` for ten.
- `Ctrl + R` — reset a note back to its detected pitch.
- `Ctrl + G` — show or hide the note grid overlay.
- `Ctrl + C` / `Ctrl + V` — carry note edits from one region to the next.

**A workflow rhythm that works**

Start `live` while the artist is tracking so they hear the tuning in their headphones. Once the take is comped, flip the instance to `balanced` and walk the notes with the grid overlay on. For the final print, switch to `offline` and let the engine take its time — the result lands within a cent of what you heard in the ARA editor.

## Troubleshooting

### The Plug-In Vanishes From the Rack

Your host launches, the session opens, but 2 is nowhere on the insert list.

- Close the DAW entirely, then reopen it — most hosts only register new binaries on a clean launch.
- Run the host as administrator once so it can read the plug-in registry under `%PROGRAMDATA%\Antares\AutoKey2\installation.json`.
- Kick off a manual rescan from the host's plug-in manager; a partially completed scan will silently skip the VST3 folder.
- Confirm the ARA bridge is enabled in the host's audio preferences if you plan to edit inside the arrangement view.
- If the rack still comes up empty, rerun the setup and tick each format you actually use — VST3, AAX, ARA — one by one.

### Detection Wanders Off Pitch Mid-Take

The note grid starts aligned and then slowly slides, like a camera losing focus on a long pan.

- Drop `engine_mode` to `offline` for the final pass; live detection trades precision for immediacy.
- Trim the buffer to 128 samples and re-run the detector calibration from the settings helper.
- Flatten any clip-gain automation across the region — gain ramps blur the frame-by-frame analysis.
- Right-click inside the ARA editor and choose "Reanalyze Region" to rebuild the note map from scratch.
- Open `engine.log` and look for dropped-frame warnings; they usually point at the exact bar where things drifted.

### Notes Snap to the Wrong Scale Degree

You picked a, but the tuning lands a step away from where the singer actually sits.

- Pop open the scale selector and double-check the root and mode against the session.
- Look for a per-region scale override — it quietly outranks the session scale and is easy to forget.
- Refresh the shared scale library if a file under `%PROGRAMDATA%\Antares\AutoKey2\scales\` was edited by hand.
- Clear the cached scale entry in `config.json`, restart the host, and re-select the from a clean slate.

### The Session Stutters Under Multiple Instances

Five vocal stacks, five 2 windows, and the playhead starts to skip.

- Once a take is committed, flip idle instances to `balanced` or `offline` so they stop working in real time.
- Freeze or bounce the background vocal instances to hand CPU back to the mix.
- Keep `formant_preserve` on for the lead only — doubles and harmonies rarely need it.
- Nudge the host buffer up while editing, then bring it back down before mixdown.

### Tuning Sounds Thin or Robotic

The pitch is right, but the vocal lost its body.

- Re-enable `formant_preserve`; raw pitch shifting thins the tone noticeably.
- Ease `retune_speed` upward in small steps — hard snaps are dramatic, not musical.
- Solo the region and compare against the untouched take; if the character only disappears under correction, back off the scale lock strength.

### Settings Do Not Stick Between Sessions

You set a scale, closed the project, and the next launch forgot everything.

- Confirm `config.json` sits in the per-user path and is writable — a read-only profile silently discards changes.
- Avoid keeping two host windows open on the same user account; the last writer wins and can clobber the other's state.
- Save the current chain as a named preset so the scale, speed, and formant settings travel together.

## License

2 ships as an open canvas for your vocal chain: the license grants you room to install it on every Windows 10/11 workstation in your studio, wire it into as many sessions as your CPU can carry, and shape presets that match your own workflow. Think of it as a studio pass rather than a single-seat ticket, the kind of permission that lets a tracking room and a mix room run the same tuning language without friction.

You are welcome to adapt scale libraries, build custom preset chains, and fold the plug-in into your template sessions. What the license asks in return is simple: keep the tool's identity intact, avoid reselling or repackaging the plug-in as your own product, and treat shared scale files under the shared program data folder as communal studio assets rather than private inventory. Credit is appreciated when you publish a preset pack built around 2, though it is never demanded.

For teams, the license scales with your room count rather than your headcount, so an engineer moving between tracking and mixing desks does not need a second grant. Educational studios and post-production suites can extend the same terms to students and assistants working under a single roof, provided the plug-in itself is not redistributed outside that roof.

The license is offered as-is, with no warranty on tuning outcomes for any specific voice, genre, or host version. Pitch is personal, and the final call on how much correction a take wants belongs to the engineer holding the fader.