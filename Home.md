# PETProjectionDataVisualization

An interactive viewer for **[STIR](https://github.com/UCL/STIR) PET projection data**. Step through sinograms, viewgrams and tangential slices across every segment, and through the **time-of-flight (TOF)** dimension: one bin at a time, played back as an animation, or collapsed with Sum, Mean or Max. Built with PySide6 and pyqtgraph, for Windows, macOS and Linux.

It opens STIR projection data (Interfile `.hs` and anything else STIR can read), numpy arrays (`.npy`, `.npz`), and a built-in synthetic TOF demo. It started as a rewrite of STIR's `examples/python/projdata_visualisation`.

## Quick start

| You have | Do this |
| --- | --- |
| Nothing, and just want to look at data | Download the desktop app (STIR included) from [Releases](https://github.com/robbietuk/PETProjectionDataVisualization/releases) |
| conda (Miniforge) | `conda create -n petpdv -c conda-forge petprojectiondatavisualization` |
| Python 3.11 or newer | `pip install PETProjectionDataVisualization` (no STIR: numpy files and the demo only) |

Then:

```sh
pet-projection-data-visualization --demo          # check it works
pet-projection-data-visualization my_data.hs      # open your data
```

The PyPI and conda-forge packages aren't published yet; [Installation](Installation) shows how to install from GitHub in the meantime.

## User guide

| Page | What's in it |
| --- | --- |
| [Installation](Installation) | The three ways to install, step by step, and how to check it works |
| [Opening data](Opening-Data) | From the command line, the window or Python; pointing the viewer at STIR |
| [Using the viewer](Using-the-Viewer) | Slices, segments, TOF and playback, colour levels, profiles, keyboard shortcuts |
| [Concepts](Concepts) | Projection data in plain words: segments, views, sinograms, viewgrams, TOF bins |
| [numpy file format](Numpy-File-Format) | How to save arrays the viewer can open |
| [FAQ and troubleshooting](FAQ-and-Troubleshooting) | Common problems, known limitations, and what changed from the old STIR tool |

## Developers

Working on the viewer itself, or on an issue with the Claude agents? Start at the **[Developer guide](Developer-Guide)**: set-up, architecture, tests and CI, pull requests, the agent pipeline, releases and the roadmap.

## Get help

- Found a bug or want a feature? [Open an issue](https://github.com/robbietuk/PETProjectionDataVisualization/issues/new): an agent posts a summary and a plan, which the maintainer approves.
- Licence: Apache-2.0.
