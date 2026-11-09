# Installation

Pick the route that fits you. All three run on Windows, macOS and Linux.

| Route | Needs | Opens STIR `.hs` files? | Use it if |
| --- | --- | --- | --- |
| **Desktop app** | nothing | yes, STIR is included | you just want to look at data |
| **conda** (recommended) | [Miniforge](https://github.com/conda-forge/miniforge) | yes, from conda-forge | you want the viewer and STIR's Python bindings together |
| **pip** | Python 3.11 or newer | no, unless you have STIR built yourself | you open numpy files or the demo |

STIR's Python module is a compiled extension and isn't on PyPI, which is why pip can't install it.

The full, click-by-click guide for each operating system is in **[docs/INSTALL.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/docs/INSTALL.md)**. The short version follows.

## Desktop app

Download the archive for your system from [GitHub Releases](https://github.com/robbietuk/PETProjectionDataVisualization/releases), unpack it and double-click the app. The builds aren't signed, so the first launch needs one extra click: on macOS right-click › **Open**; on Windows *More info › Run anyway*. The macOS app is for Apple silicon; on an Intel Mac use the conda route.

## conda

```sh
conda create -n petpdv -c conda-forge petprojectiondatavisualization
conda activate petpdv
```

**Until the conda-forge package is published:** create the environment from the repository's [environment.yml](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/environment.yml), then install the viewer from GitHub:

```sh
conda env create -f environment.yml && conda activate stir-viewer
pip install --no-deps https://github.com/robbietuk/PETProjectionDataVisualization/archive/refs/heads/main.zip
```

## pip

```sh
python3 -m venv .venv
. .venv/bin/activate                 # Windows: .venv\Scripts\Activate.ps1
pip install PETProjectionDataVisualization
```

**Until the PyPI package is published:** `pip install https://github.com/robbietuk/PETProjectionDataVisualization/archive/refs/heads/main.zip`

Have STIR built from source? See [Opening data › STIR](Opening-Data#pointing-the-viewer-at-stir).

## Check it works

```sh
pet-projection-data-visualization --version
pet-projection-data-visualization --demo
```

The demo needs no STIR, so it checks Python, Qt and the viewer. To check STIR:

```sh
python -c "import stir; print('STIR found:', stir.__file__)"
```

On the pip route this normally fails with *No module named 'stir'*: that's expected. After installing from a GitHub zip, `--version` prints `0.0.0+unknown`; that's expected too.

Problems? See [FAQ and troubleshooting](FAQ-and-Troubleshooting).
