# Troubleshooting

## "Windows protected your PC" on first launch

The Windows `.exe` is unsigned, so SmartScreen may show this warning. Click **More info → Run anyway**. See [Installation](Installation).

## Structure mode isn't available

- Structure needs the AI models. Click **Structure** or **Download AI Models** and agree to the download. See [Analysis Pipeline and Models](Analysis-Pipeline-and-Models).
- Structure works on songs up to 30 minutes. For longer recordings, use Cue points.

## Rekordbox 7 Phrase Bar

| Message or status | What to do |
|---|---|
| *Rekordbox 7 is currently running* | Close Rekordbox 7, click **Refresh**, then commit again. |
| *Rekordbox 7 library not available* / **DB Not Found** | Click **Browse Folder…** and pick your Rekordbox database folder, for example `PIONEER\Master`, `rekordbox` or `USBANLZ`. |
| Found in `master.db`, but `ANLZ0000.EXT` doesn't exist | Run Track Analysis in Rekordbox 7 first. |
| The audio file wasn't found among the tracks in Rekordbox | Import and analyse it in Rekordbox 7 first, or browse to a different library or USB drive. |
| The Phrase Bar didn't change in Rekordbox | Close Rekordbox 7 before committing, then reopen it to see the updated Phrase Bar. |

If a commit goes wrong, the first write leaves a `.bak` copy next to `ANLZ0000.EXT`.

## Cache folder

- If moving the cache fails with *Cannot move cache into a subfolder of the existing "…" directory.*, choose a folder outside the current `cache`, `stems` and `models` folders.
- **Clear Cache** removes cached analyses and audition stems. The downloaded AI models are kept.

## Stem exports are greyed out

The full-stem, per-stem pattern slice, and Ableton stem-track options need Structure mode. The dialog shows *switch to Structure mode*.
