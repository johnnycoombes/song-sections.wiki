# Exporting

Open the export dialog with **Export…** (`Ctrl+E`). **Export Ableton (.als)…** (`Ctrl+Shift+A`) and **Export Markers…** (`Ctrl+Shift+M`) open the same dialog focused on Ableton or on markers.

## Audio WAVs

The full **Export** dialog offers these audio options:

| Option | What it writes |
|---|---|
| Mix section slices, or "Mix slices cut by `<stem>` patterns" when a **Slice by** stem lane is active | Sample-accurate PCM WAVs cut at your edited sections, or at the active stem pattern lane's cuts. |
| Full separated stems (drums, bass, vocals, other — 4 WAVs) | Full-length 44.1 kHz stereo `drums.wav`, `bass.wav`, `vocals.wav` and `other.wav`. Needs Structure mode. |
| Per-stem pattern slices | Each stem sliced at its own pattern lane cuts, into `slices/<stem>/`. Needs Structure mode. |

**Key in names:** *Include detected musical key in file & marker names (e.g. `02 - B - chorus - Dm.wav`)* adds sure keys to the names. The key is never appended to drums.

**Choose Folder & Export…** writes the selected items to a folder you pick.

## DAW and DJ marker and cue files

| Format | File | Contents |
|---|---|---|
| Rekordbox 7 XML | `.rekordbox.xml` | Memory Cues for all sections, coloured Hot Cues A–H, beatgrid and key. See [Rekordbox 7 Integration](Rekordbox-7-Integration). |
| CSV | `.sections.csv` | Index, label, start, end and duration in seconds and `MM:SS.mmm`, key, and hex colour. |
| JSON | `.sections.json` | Full structured metadata: BPM, beats, downbeats, keys, sections and per-stem pattern slices. |
| Audacity Labels | `.audacity.txt` | Tab-separated region labels that can be imported directly into Audacity. |
| REAPER Regions | `.reaper.csv` | Region/Marker Manager CSV with region IDs and colours. |
| CUE Sheet | `.cue` | Standard audio CUE sheet with track indices. |

In batch export, marker files go into a `markers/` folder. **Export Markers…** also offers **Export All Marker Files to Folder…**.

## Ableton Live and Rekordbox 7

- [Export to Ableton Live](Export-to-Ableton-Live): self-contained `.als` project folders.
- [Rekordbox 7 Integration](Rekordbox-7-Integration): Rekordbox XML, the Phrase Bar (PSSI) commit, and the library browser.

## Right-click exports

Right-clicking any section band or stem pattern cell offers:

- **Export this section / slice as WAV…**
- **Export all `<source>` sections / patterns as WAVs…**
- **Export full `<source>` as WAV…**
- **Export all stems & markers…**
