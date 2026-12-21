# Testing

Both the desktop app and the shared core are tested with [Vitest](https://vitest.dev/).

## Desktop app

```powershell
cd desktop
npm run typecheck
npm test
```

`desktop/vitest.config.ts` runs `src/**/*.test.ts`. The tests cover the exporters (Ableton `.als`, audio, markers, naming, Rekordbox XML and ANLZ, and the `rbox` bridge) and the cache-folder config. For example, one `rbox` bridge test checks that `master.db` is opened strictly with `OpenMode.ReadOnly` and that previewing phrases doesn't modify the disk.

The Windows CI workflow runs the same type-check and unit tests before packaging. See [Building from Source](Building-from-Source).

## Shared core and extension

From the repository root:

| Command | What it does |
|---|---|
| `npm test` | Runs `src/**/*.test.ts`: analysis, audio, core, dialog, grouping, key, live, patterns and structure tests. |
| `npm run check` | `svelte-check` over `src/dialog`, using bundler resolution. Any error or warning fails the check. |
| `npm run test:perf` | Runs the wall-clock performance checks, which are skipped by default because they can flake under parallel load. |
| `npm run fixtures` | Regenerates the golden fixtures in `fixtures/` with `tools/golden/make_all.sh`. That script expects a Python environment from `tools/onnx-spike`. |
| `npm run patterns:score` | Scores the pattern detector. |

The committed fixtures include structure references (Demucs, allin1 features, DBN, resampling), pattern answer keys, and model-store fixtures.
