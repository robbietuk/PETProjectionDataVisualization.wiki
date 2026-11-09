# Architecture

The viewer uses **strict MVVM layers**. Logic lives in Qt-free layers where it can be tested quickly; the view only draws and binds widgets. `tests/test_architecture.py` enforces the import rules, and checks in a clean interpreter that the Qt-free layers never load PySide6, pyqtgraph, matplotlib or `stir`.

```mermaid
flowchart LR
    S[(stir module)] --> SI[stir_interface<br/>gateway + adapter]
    SI --> M[model<br/>pure domain logic]
    SO[sources<br/>numpy files, demo] --> M
    VM[viewmodel<br/>observable state, commands<br/>no Qt] --> M
    V[view<br/>PySide6 + pyqtgraph] --> VM
    APP[app.py, cli.py<br/>wiring] --> V & VM & SO & SI
```

## Layers

| Layer | May import from the package | Role |
| --- | --- | --- |
| `model/` | `model` | `ProjDataInfo`, the immutable `Selection`, `ProjDataset` (slices, TOF reduction, caches, statistics). No Qt, no `stir`. |
| `sources/` | `model`, `stir_interface` | numpy `.npy/.npz` sources, the synthetic TOF demo, `make_source`. Reaches `stir_interface` lazily. |
| `stir_interface/` | `model` | **The only code that imports `stir`.** `SwigStirGateway` converts everything to plain Python and numpy. |
| `viewmodel/` | `model` | `ViewerViewModel`: observable properties and command methods, formatting, `ChoiceOptions`, `BindingRegistry`. No Qt. |
| `view/` | `model`, `viewmodel` | The window and reusable components. No `sources`: data reaches it through the view model. |
| `app.py`, `cli.py` | anything | The composition root and the command line. |

**Rule of thumb:** put new logic in `model/` or `viewmodel/` and test it there without Qt; keep `view/` thin.

## Concepts

- **Projection data** has segments, views, axial positions, tangential positions and, for TOF data, TOF bins. STIR's TOF bin numbers are used as they are (they may be negative).
- **Image types:** a *sinogram* fixes the axial position (view × tangential), a *viewgram* fixes the view (axial × tangential), a *tangential slice* fixes the tangential position (view × axial).
- **TOF modes:** a single TOF bin, or the Sum, Mean or Max over all bins.
- **Colour levels:** *Adaptive* follows each slice; *Locked* keeps them constant (key `L`).
- **Orientation** conventions are written down in [docs/ORIENTATION.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/docs/ORIENTATION.md) and pinned by tests.

## Look and feel

One colour scheme (`view/theme.py`) with a dark and a light palette. Every colour comes from the palette, text and background pairs are tested for WCAG AA contrast, and a test fails if a widget file hard-codes a colour.

## Coming next

The **UI rework** (issue #36, PR #37) reorganises the view into a self-contained *projection data pane* (image, colour bar, readout, profiles, its own view model), an icon rail, and a slice toolbar under the image. The pane is designed so that several data sets can later be shown side by side (#20). See [Roadmap](Roadmap).

The design and history are in [docs/PLAN.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/docs/PLAN.md).
