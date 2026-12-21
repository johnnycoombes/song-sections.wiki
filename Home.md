# Song Sections — Standalone Windows App

![Song Sections icon](https://raw.githubusercontent.com/johnnycoombes/song-sections/main/desktop/assets/icon.png)

Song Sections is a standalone Windows x64 desktop app that finds the sections of any song. It detects cue points, separates the song into 4 stems, names the sections, finds repeating stem patterns and detects musical keys. It can then export sample-accurate WAV slices, separated stems, and DAW and DJ marker and region files. **No Ableton Live installation is required.**

It's built on the open-source (MIT) **Song Sections** engine and UI by Matt Jackson ([Surreal Machines](https://surrealmachines.com)), packaged as an independent Electron desktop app. It isn't made or supported by Ableton.

Repository: [johnnycoombes/song-sections](https://github.com/johnnycoombes/song-sections)

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Downloading the Windows installer or portable zip, and the SmartScreen note |
| [Using the App](Using-the-App) | Opening audio, Cue points and Structure modes, keys, editing, menus and shortcuts |
| [Analysis Pipeline and Models](Analysis-Pipeline-and-Models) | The cue-dsp engine, HT Demucs, allin1, patterns, keys, and the model download |
| [Exporting](Exporting) | WAV slices, stems, marker files, and the export dialog |
| [Export to Ableton Live](Export-to-Ableton-Live) | Self-contained `.als` project folders |
| [Rekordbox 7 Integration](Rekordbox-7-Integration) | Rekordbox XML, the Phrase Bar (PSSI) commit, and the library browser |
| [Settings and Cache Folder](Settings-and-Cache-Folder) | The cache and models folder and storage usage |
| [Building from Source](Building-from-Source) | Desktop build, npm scripts, project layout and CI |
| [Testing](Testing) | Vitest suites, checks and fixtures |
| [Troubleshooting](Troubleshooting) | SmartScreen, Rekordbox running, missing analysis files |
| [Licenses and Credits](Licenses-and-Credits) | MIT core, GPL-3.0 `rbox-js`, and third-party notices |

## Highlights

- **Cue points:** fast DSP novelty analysis (engine `cue-dsp-1`) that runs offline in seconds.
- **Structure:** 4-stem separation with HT Demucs, plus beats, downbeats, BPM, section boundaries and functional section names from an 8-fold allin1 ensemble.
- **Patterns:** per-stem pattern lanes (`1`, `1′`, `2`, and rests).
- **Exports:** Ableton Live Sets (`.als`), mix and stem WAV slices, full stems, Rekordbox 7 XML, CSV, JSON, Audacity, REAPER and CUE marker files, and direct Rekordbox 7 Phrase Bar writes.

## Support

If this app is useful to you, you can support its development on Ko-fi: [ko-fi.com/johnnycoombes](https://ko-fi.com/johnnycoombes) ☕
