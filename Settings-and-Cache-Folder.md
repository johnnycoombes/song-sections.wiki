# Settings and Cache Folder

Open **Settings…** from the top bar, from **File → Settings…**, or with `Ctrl+,`. The **Tools** menu also has **Settings (Cache Folder)…** and **Open Cache Folder**.

## Cache & Models Folder

The folder stores cached song analyses, separated audition stems (up to 1.5 GB) and downloaded Structure AI models (about 190 MB). The dialog shows the current path with a **Default** or **Custom** badge.

| Control | What it does |
|---|---|
| *Move existing cached analyses, stems, and AI models when changing folder* | Optionally moves the existing `cache/`, `stems/` and `models/` folders when you switch. |
| **Choose Folder…** | Picks a custom folder, for example on a secondary drive. |
| **Reset to Default** | Goes back to the default `%APPDATA%\Song Sections\` location. It's only enabled while a custom folder is set. |
| **Open Folder** | Opens the active folder in Windows Explorer. |

The custom folder choice is saved in `desktop-config.json`. The app refuses to move the cache into a subfolder of the existing `cache`, `stems` or `models` folder (*Cannot move cache into a subfolder of the existing "…" directory.*).

## Storage Usage

This section shows disk usage for **Analysis Cache**, **Kept Stems**, **AI Models** and **Total**.

**Clear Cache** removes cached analyses and audition stems but keeps the downloaded AI models.
