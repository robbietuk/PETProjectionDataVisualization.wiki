# FAQ and troubleshooting

## Problems

### "Could not import the 'stir' module"
The viewer can't see STIR's Python bindings. Use the conda route ([Installation](Installation)), or for a STIR source build pass `--stir-path <STIR install>/python` or set `STIR_PYTHON_PATH` ([Opening data](Opening-Data#pointing-the-viewer-at-stir)). The Python running the viewer must be the same minor version STIR was built with.

### `command not found: python`, or Python is too old
On macOS and Linux the command is `python3`; on Windows use `py`. On macOS, `/usr/bin/python3` is Apple's 3.9, which is too old: install a newer Python (Homebrew, python.org or uv) and put it first on the PATH, e.g. add `eval "$(/opt/homebrew/bin/brew shellenv)"` to `~/.zshrc`. `which -a python3` (macOS/Linux) or `where.exe python` (Windows) shows which Python wins.

### PowerShell won't run `Activate.ps1`
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, then activate again. No administrator rights needed.

### Linux: the window doesn't open (Qt platform plugin errors)
Qt's system libraries are missing. Ubuntu/Debian: `sudo apt install libegl1 libgl1 libxkbcommon-x11-0 libxcb-cursor0`. Fedora: `sudo dnf install mesa-libEGL mesa-libGL libxkbcommon-x11 xcb-util-cursor`.

### `conda: command not found`
Open a new terminal after installing Miniforge (Windows: **Miniforge Prompt**), or run `conda init` once.

### The desktop app won't open
The builds aren't signed: on macOS right-click › **Open**; on Windows *More info › Run anyway*. The macOS app needs Apple silicon.

### `--version` prints `0.0.0+unknown`
Expected after installing from a GitHub zip: the version comes from git tags, which a zip doesn't have.

More, step by step: [docs/INSTALL.md › Common problems](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/docs/INSTALL.md#common-problems). Still stuck? [Open an issue](https://github.com/robbietuk/PETProjectionDataVisualization/issues/new).

## Known limitations

- **Large TOF data can be slow.** Everything runs on the UI thread. Collapsing TOF bins reads every bin of a segment, and *Lock to global range* reads the whole data set once; a wait cursor is shown. Work to measure and bound this is in progress (#22).
- **Memory:** segments are cached up to about 1 GiB (plus up to 1 GiB of Sum/Mean/Max results); the least recently used are dropped and read again when needed.
- **No zoom or pan on the image:** the slice is always shown whole.
- **One data set at a time.** Side by side is planned (#20).
- **A TOF file with a single TOF bin** is labelled non-TOF (#21).
- Tested with PySide6 6.6 or newer and pyqtgraph 0.13.7 or newer, on Python 3.11 to 3.15. PySide6 6.12.0 on Linux with Python 3.11 has a reference-counting bug; pip avoids that combination and the viewer guards against it.

## Coming from the old STIR tool?

STIR's `examples/python/projdata_visualisation` (PyQt5 + matplotlib) is still part of STIR, unchanged. This viewer is a separate package.

- **Kept:** sinogram and viewgram modes, segment/axial/view/TOF controls, browse + typed path + Load, `launch(...)` with a path, a `stir.ProjData` or nothing (`launch_GUI` alias), `-f FILE`, a max-level control (now Min and Max boxes plus a draggable histogram).
- **Changed:** no matplotlib toolbar; the slice is a fixed image with axis ticks, and **File › Save image** saves it. Min is no longer fixed at 0 (adaptive per slice, or locked). It opens on the central slice. The data summary is in the window instead of the console.
- **New:** tangential slices, TOF playback and Sum/Mean/Max, the TOF profile under the cursor, locked levels, numpy files, a demo, dark and light themes.
- **Dropped:** the Qt style selector, zoom and pan.
