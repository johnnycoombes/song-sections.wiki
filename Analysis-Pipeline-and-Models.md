# Analysis Pipeline and Models

The standalone app uses the shared Song Sections analysis code in `src/`.

## Cue points (`cue-dsp-1`)

Cue points is DSP novelty analysis (`src/analysis/`). It works out block features, builds a novelty curve and picks peaks as boundaries. The default granularity is 0.5. It needs no models and works offline.

## Structure

The structure engine (`src/structure/engine.ts`) runs these stages:

1. **Decode** the audio for Demucs.
2. **Demucs:** separate it into 4 stems (`drums`, `bass`, `vocals`, `other`) with the HT Demucs core (`models/htdemucs_core.onnx`, exported from demucs 4.1.0), run on CPU ONNX Runtime.
3. **allin1 features:** build the per-stem features allin1 expects.
4. **8 folds:** run the 8 allin1 harmonix folds (`models/allin1_harmonix_fold0.onnx` to `fold7.onnx`, exported from allin1 1.1.0).
5. **Post-processing:** allin1's post-processing, ported to TypeScript (`src/structure/allin1/`). This gives section boundaries, functional section names, tempo, and beats and downbeats.

Beat and downbeat tracking uses madmom's DBN code, ported to TypeScript in `src/structure/allin1/dbn/`. Only code is ported. None of madmom's data or model files are used.

Structure works on songs up to 30 minutes (`STRUCTURE_MAX_SEC`). For longer recordings, use Cue points. A warning threshold at 476 s (`STRUCTURE_WARN_SEC`) marks the length whose estimated analysis time is 3 minutes.

## Patterns

The pattern engine (`src/patterns/`) compares slices of each stem and names repeating patterns per stem, for example `1`, `1′` and `2`. Stretches where a stem is silent or only bleed are shown as rests. The **Patterns** slider changes the level without recomputing the split. Pattern lanes feed the "slice by" stem pattern cuts in [Exporting](Exporting).

## Keys

Key detection (`src/key/`) builds a harmonic chroma time series: from the stems without drums in Structure mode when kept stems are available, otherwise from the mix. Each section's key is the best match of 24 major and minor key profiles, based on Krumhansl–Kessler (1982) with overtones added (Gómez 2006). Because of this, a section can be re-keyed straight away when it's renamed, nudged, added or removed.

## Models

Nothing is downloaded until you agree. Clicking **Structure**, or **Download AI Models** on the welcome screen or top bar, does the following:

1. Downloads the authors' original open-source checkpoints from Hugging Face at pinned revisions (about 95 MB in total).
2. Checks every file's size and SHA-256, resuming interrupted downloads.
3. Builds the ONNX model store (about 190 MB on disk) in `<Cache Folder>\models\allin1-htdemucs-hf-v1\`. The default cache folder is `%APPDATA%\Song Sections\`.
4. Deletes the temporary downloads.

| Model | Author | Source |
|---|---|---|
| allin1 | Taejun Kim (MIT) | the 8 `harmonix-fold*.pth` checkpoints of `taejunkim/allinone` |
| HT Demucs | Meta (Alexandre Défossez) | `955717e8.safetensors` of `adefossez/HTDemucs` |

The app ships only the weightless ONNX graphs and `weightmap.json`, in `models/`. The model weights aren't in this repository. They're downloaded from Hugging Face, with your consent, under their own licences.

The cache folder can be moved. See [Settings and Cache Folder](Settings-and-Cache-Folder).
