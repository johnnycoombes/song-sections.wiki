# Using the App

## Opening audio

- Drag and drop an audio file onto the window.
- Click **Open Audio File…** (`Ctrl+O`).
- Pick a file from **Recent Files**.
- Open a file directly with `Song Sections.exe` through the Windows file associations.

**Supported formats:** `WAV`, `AIF`, `AIFF` and `AIFC` are read natively. `MP3`, `FLAC`, `OGG`, `Opus`, `M4A`, `AAC`, `WMA`, `WebM` and `MP4` are decoded in the app by the bundled FFmpeg, with a Web Audio API fallback.

You can also open a local track from the [Rekordbox 7 library browser](Rekordbox-7-Integration) (`Ctrl+L`).

## Two analysis modes

### Cue points

Cue points is fast DSP novelty analysis (engine `cue-dsp-1`) that runs offline in seconds. You can:

- adjust the **Granularity** slider for fewer or more sections
- drag, nudge, add or delete boundaries
- colour sections
- audition playback straight away

### Structure

Structure combines AI stem separation, named sections, beat and downbeat tracking, and repeating patterns.

- It separates the song into 4 stems (`drums`, `bass`, `vocals`, `other`) with **HT Demucs**, using CPU ONNX Runtime (`win32-x64`).
- It finds beats, downbeats, BPM, section boundaries and functional section names (for example `A′ - chorus` or `B - verse`) with an 8-fold **allin1** ensemble.
- It builds interactive per-stem **Pattern lanes** (`1`, `1′`, `2`, and rests), with auditioning of individual stem cells and a **Patterns** slider.
- Once the models are installed, it starts automatically in the background while you review Cue points, as long as the track is 476 seconds (7:56) or shorter. Longer tracks, up to 30 minutes, can still run Structure on demand. It caches all analyses, keys, patterns and kept stems in `%APPDATA%\Song Sections\`, so reopening a song is instant.

See [Analysis Pipeline and Models](Analysis-Pipeline-and-Models) for how this works.

## Musical key detection

- The app detects the overall musical key of the song and the key of every section. In Structure mode it uses the harmonic `bass + other + vocals` stems when they're available. In Cue mode it uses the mix.
- Keys it's unsure of are marked with `?` in the UI and left out of exported filenames.
- Turn on **Key in names** in the right-click menu or the Export dialog to add sure keys to exported audio and marker names, for example `02 - B - chorus - Dm.wav`. The key is never appended to drums.

## Interactive editing

| Task | How |
|---|---|
| Play or audition | Click a section band to play the mix, or click any stem lane cell to solo-audition that stem slice. |
| Drag a boundary | Drag a handle. Hold `Ctrl` to bypass snapping. |
| Nudge a boundary | Click a handle and press `←` / `→`. Hold `Shift` to nudge by a bar. |
| Add a cut | Double-click the waveform. |
| Remove a boundary | Double-click a handle, or press `Delete`. |
| Rename | Double-click a band, or right-click a band or pattern cell and click its title. |
| Colour | Pick a custom colour swatch, or **Auto**, from the right-click menu. |
| Zoom | `Ctrl`-scroll or pinch. |
| Reset a slider | Double-click any slider to reset it to its default. |

## Menus and shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open Audio File… |
| `Ctrl+L` | Browse Rekordbox 7 Library… |
| `Ctrl+E` | Export Slices / Stems / Markers… |
| `Ctrl+Shift+A` | Export Ableton Live Set (.als)… |
| `Ctrl+Shift+M` | Export Markers… |
| `Ctrl+,` | Settings… |

The **Tools** menu also has **Settings (Cache Folder)…** and **Open Cache Folder**. The **Help** menu links to the Song Sections website and the GitHub repository.

Right-clicking any section band or stem pattern cell offers one-click exports:

- **Export this section / slice as WAV…**
- **Export all `<source>` sections / patterns as WAVs…**
- **Export full `<source>` as WAV…**
- **Export all stems & markers…**

Next: [Exporting](Exporting)
