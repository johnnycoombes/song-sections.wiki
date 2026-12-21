# Export to Ableton Live

Use **Export Ableton (.als)…** (`Ctrl+Shift+A`), or the Ableton card in **Export…** (`Ctrl+E`).

The export creates a self-contained `<Track Name> Project/` folder containing `<Track Name>.als`, `Ableton Project Info/` and `Samples/Imported/*.wav`. You can open it directly in Ableton Live.

| Option | Choices |
|---|---|
| Layout | Arrangement + Session Scenes, Arrangement & Locators Only, Session View Scenes Only |
| Live Version | Ableton Live 12, or Ableton Live 11+ (11 & 12) |
| Tracks | Full Mix track (Complex warp) and/or 4 Stem tracks (Drums, Bass, Vocals, Other). The stem tracks need Structure mode. |

- The master tempo is set to the detected BPM.
- The clips are beat-warped audio clips. The warp modes are Full Mix, and the 4 stems with `Drums` [Beats], `Bass` [Complex], `Vocals` [Complex Pro] and `Other` [Complex].
- Section colours are mapped to Live's 70-colour palette.
- Arrangement locators are placed at every section boundary.
- Session clips are loop-ready and reference the same full WAVs, so no slice files are duplicated.

The Ableton dialog also has the option *Include detected musical key in locator, scene & clip names (e.g. `chorus · Dm`)*.
