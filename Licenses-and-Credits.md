# Licenses and Credits

## Song Sections core: MIT

The core Song Sections codebase is forked from [SurrealMachines/song-sections](https://github.com/SurrealMachines/song-sections) by Matt Jackson (Surreal Machines), and it's MIT-licensed. See [LICENSE](https://github.com/johnnycoombes/song-sections/blob/main/LICENSE): *Copyright (c) 2026 Matt Jackson - Surreal Machines*. The root `package.json` declares `"license": "MIT"`, and the extension `manifest.json` says *MIT License*.

## Standalone desktop builds: GPL-3.0-only

The standalone Windows desktop build in `desktop/` bundles [`rbox-js`](https://github.com/dylanljones/rbox), which is `GPL-3.0-only`. See [licenses/rbox-GPL-3.0.txt](https://github.com/johnnycoombes/song-sections/blob/main/licenses/rbox-GPL-3.0.txt). So distributed standalone builds that include `rbox-js` are licensed under **GPL-3.0-only**. `desktop/package.json` declares `"license": "GPL-3.0-only"`.

## Third-party notices

The notices are in [`licenses/`](https://github.com/johnnycoombes/song-sections/tree/main/licenses) and ship in the packaged app.

| Component | Notice | Licence as stated in the notice |
|---|---|---|
| allin1 (Taejun Kim) | `allin1.txt` | MIT. The weights are downloaded from `taejunkim/allinone` (model card licence: MIT). |
| HT Demucs (Meta, Alexandre Défossez) | `demucs.txt` | MIT code. The `adefossez/HTDemucs` model card states no licence. |
| madmom 0.16.1 | `madmom.txt` | Code ported to TypeScript. madmom's data and model files are CC BY-NC-SA 4.0, and none of them are used. |
| Dialog UI (Svelte 5.57.3, clsx 2.1.1 and others) | `dialog-ui.txt` | MIT |
| Meyda 5.6.3 | `meyda.txt` | MIT |
| fft.js | `fft.js.txt` | MIT |
| ONNX Runtime (`onnxruntime-node` 1.31.1) | `onnxruntime.txt`, `onnxruntime-ThirdPartyNotices.txt` | MIT |
| rbox-js | `rbox-GPL-3.0.txt` | GPL-3.0 |
| FFmpeg via `ffmpeg-static` (Windows x64: gyan.dev 6.1.1 essentials build) | `ffmpeg-static.txt` | GPL v3 (`ffmpeg-static` package: GPL-3.0-or-later) |

The README also lists Electron among the components the desktop build builds on. The packaged Windows app's copyright line reads: *Copyright (c) 2026 Matt Jackson - Surreal Machines. Standalone Windows builds licensed under GPL-3.0-only.*

The Ableton Extensions SDK and CLI in `vendor/` are Ableton's, under Ableton's own licence, and aren't part of this repository.

Model weights aren't included in this repository. They're downloaded from Hugging Face, with your consent, under their own licences.

Song Sections isn't made or supported by Ableton.
