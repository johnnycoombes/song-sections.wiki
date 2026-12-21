# Building from Source

## Standalone desktop app (Windows)

Building the standalone desktop app needs **Node.js 22+**. It uses only open-source dependencies, and the Ableton Extensions SDK isn't required.

```powershell
cd desktop
npm install
npm run typecheck
npm test
npm run dist:win
```

The output goes to `desktop/release/`:

- `Song-Sections-Setup-1.0.7-win-x64.exe` (NSIS installer)
- `Song Sections-1.0.7-win.zip` (portable unpacked archive)

To run it locally in development:

```powershell
cd desktop
npm install
npm start
```

### Desktop npm scripts

| Script | What it does |
|---|---|
| `npm run build` | Production build (`tsx build.ts --production`). |
| `npm run build:dev` | Development build. |
| `npm run build:win` | Production build targeting `win32-x64` ONNX Runtime. |
| `npm run typecheck` | `tsc --noEmit`. |
| `npm test` | Desktop Vitest suite. |
| `npm start` | Development build, then `electron .`. |
| `npm run dist:win` | `build:win`, then `electron-builder --win --x64` (NSIS and zip). |

The packaged app bundles the `models/` graphs, ONNX Runtime and `rbox-js` (under `native/`), `ffmpeg.exe` (under `bin/`), and the `licenses/` notices.

## Continuous integration

[`.github/workflows/build-windows.yml`](https://github.com/johnnycoombes/song-sections/blob/main/.github/workflows/build-windows.yml), *Build Standalone Windows App*, runs on pushes to `main` and `standalone-windows-app`, on `v*` tags, on pull requests to `main`, and manually (`workflow_dispatch`). On `windows-latest` with Node.js 22, it:

1. checks out the repository and installs the desktop dependencies with `npm install`
2. type-checks the desktop app and shared core
3. runs the desktop unit tests
4. builds and packages the Windows x64 Electron app (`npm run dist:win`)
5. checks that the packaged resources are present: `Song Sections.exe`, the model graphs, the ONNX Runtime binding and DLL, `rbox-js` and its Windows native module, and `ffmpeg.exe`. It also checks that ONNX Runtime and `rbox-js` load.
6. uploads the installer and portable zip as artifacts

See [Installation](Installation) for downloading the artifacts.

## Root npm scripts (extension and shared core)

The root `package.json` holds the original Ableton Live extension and the shared core.

| Script | What it does |
|---|---|
| `npm run build` | Type-check, then production build (`tsx build.ts --production`). |
| `npm run build:dev` | Type-check, then development build. |
| `npm run dialog:preview` | Production build, then `scripts/dialog-preview.ts`. |
| `npm start` | Development build, then runs the extension with `extensions-cli run`. |
| `npm run package` | Build, then `extensions-cli package -i native -i licenses -i models`. |
| `npm run check` | `svelte-check` over `src/dialog`. |
| `npm test` | Vitest (`src/**/*.test.ts`). |
| `npm run test:perf` | Vitest with the opt-in wall-clock performance checks (`SONG_SECTIONS_PERF=1`). |
| `npm run fixtures` | Regenerates the committed golden fixtures (`tools/golden/make_all.sh`). |
| `npm run models:dev` | `scripts/models-dev.ts`. |
| `npm run patterns:score` / `patterns:report` | Pattern scoring and reporting scripts. |

The extension's SDK and CLI tarballs belong in `vendor/`. They're Ableton's, under Ableton's own licence, and aren't part of this repository (`vendor/README.md`). The root `package.json` requires Node `>=24.15.0`.

## Project layout

- `desktop/`: the standalone Electron Windows app.
  - `desktop/src/main/`: Electron main process, session manager, FFmpeg and Web Audio decoder, local media server, and recent files store.
  - `desktop/src/preload/`: `contextIsolation` preload IPC bridge.
  - `desktop/src/renderer/`: Svelte 5 desktop shell (`DesktopApp.svelte`) and the export, settings and Rekordbox browser dialogs.
  - `desktop/src/export/`: WAV slice and stem exporter, Ableton `.als` writer, DAW marker formatters, Rekordbox XML, ANLZ and `rbox` bridge, Windows-safe naming, and the Vitest suite.
  - `desktop/build.ts`: 3-pass esbuild bundler (Svelte renderer, main and preload, and staging of CPU-only ONNX Runtime and FFmpeg).
- `src/`: shared Song Sections DSP, ONNX Structure engine, pattern detector, key detector, and Svelte 5 timeline and stem-lane components.
- `models/`: weightless ONNX model graphs and `weightmap.json`.
- `licenses/`: third-party notices.
- `.github/workflows/build-windows.yml`: the Windows CI build.
