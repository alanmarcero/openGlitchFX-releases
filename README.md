# openGlitchFX

A 32-step beat-synced multi-effect processor that routes 15 glitch, modulation, and time-domain effects across individual steps in a 4/4 bar.

[Download latest release](https://github.com/alanmarcero/openGlitchFX-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openGlitchFX](docs/screenshots/preview.png)

## Features

The sequencer spans one 4/4 bar in 32 thirty-second-note steps with adjustable loop length (1 to 32 steps), pattern rate (`1/2x`, `1x`, `2x`), swing (0 to 100%), and step chance (0 to 100%). It follows host tempo when `Host Sync` is active or uses an internal 40 to 240 BPM clock. Each step routes any combination of the 15 effects, and adjacent steps with matching routing link into continuous spans.

| Code | Effect | Processing |
| --- | --- | --- |
| `BC` | Bitcrush | 2x oversampled bit-depth and bitrate reduction |
| `DS` | Downsample | Anti-aliased PolyBLEP sample-and-hold decimation |
| `ST` | Stutter | Dual-head crossfading beat repeat with tempo divisions, reverse, gate, pitch, and slice advance |
| `TS` | Tape Stop | Varispeed stop/start brake with smooth or stepped curves, slip, low-pass, and fade |
| `RM` | Ring Mod | Sine-carrier harmonic ring modulation |
| `RV` | Reverse | Overlapping dual-grain reverse playback |
| `CH` | Chopper | Tempo-synced rhythmic gate slicer |
| `PG` | Pitch Glitch | WSOLA dual-grain pitch and octave jumper |
| `CR` | Comb Reso | Short-delay damped feedback resonator whose tail rings past disabled steps |
| `WF` | Wavefold | Multi-stage harmonic wavefolder |
| `CO` | Chorus | Modulated stereo delay ensemble |
| `FL` | Flanger | Fractional-delay feedback sweep |
| `PH` | Phaser | 12-stage ZDF allpass sweep |
| `PP` | Ping-Pong | Band-limited tempo-synced stereo echo whose tail rings past disabled steps |
| `SA` | Saturation | Tanh drive stage with loudness guard |

Four drawable envelopes (`Volume`, `Pan`, `Filter`, `Pitch`) shape joined pad spans or loop to synced note lengths (`1/32` to `1 BAR`). Additional controls include a post-FX Low-Pass/High-Pass wet filter, `Keep Sub Bass` (24 dB/oct LR4 crossover at 95 Hz keeping dry bass intact), `Sequencer` or `MIDI` triggering (notes 60 to 74 solo individual effects), `Insert` or `Parallel` dry/wet routing, De-Click smoothing (0.5 to 25 ms), Wet Mix, Output Gain (-18.0 to +18.0 dB), and 0 samples of reported latency.

Includes 36 factory patterns (starting on `Club Stutter`), searchable user presets with favorites under `Documents/Alan Marcero/openGlitchFX/Presets`, Undo/Redo, A/B compare, right-click `Lock Param`, right-click MIDI CC (0-127) mapping on knobs and pads, UI scaling, and four themes (`Cyber Neon`, `Industrial Amber`, `Acid Matrix`, `Arctic Glitch`).

## Installation

Install with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) (recommended) to download and place plugin binaries automatically.

For manual installation on Windows x64, download the archives you need from the [latest GitHub Release](https://github.com/alanmarcero/openGlitchFX-releases/releases/latest) and extract them:

- VST3 (`openGlitchFX-VST3-Windows.zip` -> `openGlitchFX.vst3`): copy to `C:\Program Files\Common Files\VST3`
- Standalone (`openGlitchFX-Standalone-Windows.zip` -> `openGlitchFX.exe`): extract and run from any folder

If macOS release archives are published later, standard plugin folders are `/Library/Audio/Plug-Ins/VST3` and `/Library/Audio/Plug-Ins/Components` (AU). Rescan plugins in your DAW after copying files.

## Platform status

All plugins in this collection are in beta, and features or parameters may change between releases. Prebuilt GitHub releases currently target Windows x64; macOS and Linux builds are not yet kept up to date. Source code is available at [alanmarcero/openGlitchFX](https://github.com/alanmarcero/openGlitchFX).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
