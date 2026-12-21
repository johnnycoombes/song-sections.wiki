# Rekordbox 7 Integration

Song Sections can export Rekordbox XML, write the Rekordbox 7 Phrase Bar (Song Structure, `PSSI`) directly, and browse your Rekordbox library. The library access uses [`rbox-js`](https://github.com/dylanljones/rbox), which is GPL-3.0-only. See [Licenses and Credits](Licenses-and-Credits).

## Rekordbox 7 XML

The **Rekordbox 7 XML** marker export (`.rekordbox.xml`) contains:

- Memory Cues for all sections
- coloured Hot Cues A–H for the first 8 sections
- the beatgrid (`TEMPO`)
- the musical key (`Tonality`)
- a `Song Sections` playlist

Import it through Rekordbox's `rekordbox xml` sidebar.

## Direct Rekordbox 7 Song Structure (Phrase Bar · PSSI)

The **Rekordbox 7 Song Structure (Phrase Bar · PSSI)** panel appears in the Export and Export Markers dialogs.

1. It inspects your local Rekordbox 6/7 `master.db` **strictly read-only** through `rbox-js`. If there's no `master.db`, it falls back to `USBANLZ` for standalone USB exports.
2. It finds the track's `ANLZ0000.EXT` and its `PQTZ` beatgrid. If there's no companion `.DAT` grid, it uses the beats Song Sections detected.
3. It previews the existing phrases against the planned phrases. Choose a **Phrase Mood**:
   - **Mid** (Intro / Verse 1–6 / Bridge / Chorus / Outro)
   - **High / Club** (Intro / Up / Down / Chorus / Outro)
4. It won't write while Rekordbox is open. The panel warns *Rekordbox 7 is currently running*, and the commit is refused with *"Rekordbox 7 is currently running. Close Rekordbox 7 first, then click Refresh and commit again."*
5. Only after you explicitly confirm **Commit** (the button reads **Commit Phrases…**) does it modify `ANLZ0000.EXT`. It makes an automatic `.bak` backup on the first write and keeps all other tags byte-for-byte.

*Close Rekordbox 7 before committing, then reopen it to see the updated Phrase Bar.*

If the library isn't found, click **Browse Folder…** and pick your Rekordbox database folder, for example `PIONEER\Master`, `rekordbox` or `USBANLZ`. If the track is in `master.db` but has no `ANLZ0000.EXT` yet, run Track Analysis in Rekordbox 7 first.

## Rekordbox 7 Library Browser

Open it with `Ctrl+L`, **Rekordbox 7 Library…**, or **File → Browse Rekordbox 7 Library…**. It opens your local Rekordbox 6/7 `master.db` **strictly read-only** (`OpenMode.ReadOnly`), so nothing in `master.db` is ever modified. You can:

- browse playlists and folders
- search by title, artist, album, genre, key or BPM
- inspect existing Rekordbox `PSSI` phrases and Hot and Memory Cues
- double-click any local track to open and analyse it in Song Sections
