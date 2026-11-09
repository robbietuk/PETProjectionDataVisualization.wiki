# Opening data

| Input | Needs STIR? | Notes |
| --- | --- | --- |
| STIR projection data: an Interfile header (`.hs`) or anything `stir.ProjData.read_from_file` opens | yes | Read lazily, one segment (and TOF bin) at a time |
| A numpy file (`.npy`, `.npz`) | no | See [numpy file format](Numpy-File-Format) |
| The built-in demo | no | A synthetic TOF phantom, handy to check the install |

## From the command line

```sh
pet-projection-data-visualization my_sinogram.hs                 # STIR projection data
pet-projection-data-visualization -f my_sinogram.hs              # the same, old-tool spelling
pet-projection-data-visualization data.npz                       # numpy arrays
pet-projection-data-visualization --demo                         # synthetic TOF demo
pet-projection-data-visualization                                # empty window: open from the menu
pet-projection-data-visualization my_sinogram.hs --theme light   # light colour scheme
python -m pet_projection_data_visualization my_sinogram.hs       # without the console script
```

The `.hs` header must sit next to its data file (`.s`), as STIR expects.

## From the window

- Type or paste a path in the **Data** box and press **Load** (or Enter);
- or **File › Open** (Browse…) and choose a `.hs`, `.npy` or `.npz` file;
- or **File › Demo data**.

If loading fails, the reason appears in a banner at the top of the window and the previous data stays on screen.

## From Python

`launch` blocks until the window is closed. It takes a filename, a `stir.ProjData` you already have (for example one you just forward-projected into), or nothing:

```python
from pet_projection_data_visualization.app import launch

launch("my_sinogram.hs")                       # a filename (.hs, .npy, .npz)

import stir
proj_data = stir.ProjData.read_from_file("my_sinogram.hs")
launch(proj_data)                              # an in-memory stir.ProjData

launch(demo=True)                              # the demo
launch("my_sinogram.hs", stir_path="/opt/stir/python", theme="light")
```

`launch_GUI` is kept as an alias of the old tool's name.

## Pointing the viewer at STIR

With the conda route, STIR is found automatically. For a STIR **source build**, tell the viewer where its Python module is installed:

```sh
pet-projection-data-visualization my_sinogram.hs --stir-path <STIR install prefix>/python
# or once per shell:
export STIR_PYTHON_PATH=<STIR install prefix>/python
export DYLD_LIBRARY_PATH=<STIR install prefix>/lib:$DYLD_LIBRARY_PATH   # macOS; LD_LIBRARY_PATH on Linux
```

On Windows, `--stir-path` also registers STIR's `bin` and `lib` folders. The Python you run the viewer with must be the **same minor version** STIR was built against, with a compatible numpy, or `import stir` fails.

**Coming soon (#16):** a setup window that asks for the STIR path the first time you open a `.hs` file without STIR, and remembers it.
