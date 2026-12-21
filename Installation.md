# Installation (Windows x64)

Prebuilt Windows x64 binaries are built automatically by GitHub Actions.

1. Open [Actions → Build Standalone Windows App](https://github.com/johnnycoombes/song-sections/actions/workflows/build-windows.yml) and click the latest passing run.
2. Scroll to **Artifacts** at the bottom of the page and download either:
   - **`Song-Sections-Windows-x64-Installer`**: contains `Song-Sections-Setup-1.0.7-win-x64.exe`, an NSIS installer with Start Menu and Desktop shortcuts and audio file associations.
   - **`Song-Sections-Windows-x64-Portable-Zip`**: a portable `.zip` archive. Extract it anywhere and run `Song Sections.exe`.

> **Windows SmartScreen note:** the `.exe` is unsigned, so Windows may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to start the app.

## First run

- **Cue points** works immediately, offline.
- **Structure** mode (stems, named sections, patterns) needs the AI model weights. Nothing is downloaded until you agree. See [Analysis Pipeline and Models](Analysis-Pipeline-and-Models).

## File associations

The installer registers Song Sections for `wav`, `aif`, `aiff`, `mp3`, `flac`, `ogg` and `m4a`, so you can open those files directly with `Song Sections.exe`.

## Original Ableton Live extension

This repository is forked from [SurrealMachines/song-sections](https://github.com/SurrealMachines/song-sections), and the original Ableton Live 12 extension code is still in `src/` and the root `package.json`. If you want the `.ablx` Ableton Live extension instead of the standalone Windows app, download it from [surrealmachines.com/song-sections](https://www.surrealmachines.com/song-sections/) or [upstream Releases](https://github.com/SurrealMachines/song-sections/releases).

To build the app yourself, see [Building from Source](Building-from-Source).
