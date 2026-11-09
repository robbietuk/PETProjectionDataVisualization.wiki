# Using the viewer

> **A redesigned layout is on the way** (issue #36): an icon rail on the left, a bigger image, a slice toolbar under the image with a play button for every axis, and line profiles. This page describes the current release; it will be updated when the new layout ships.

## The window

| Area | What it does |
| --- | --- |
| **Data** | Type a path and **Load**, **Browse…**, or open the demo |
| **Slice** | Choose **Sinogram**, **Viewgram** or **Tangential slice**, and the segment and position to show |
| **Time of flight** | Choose a **single TOF bin** (with **Play** and a speed), or **Sum**, **Mean** or **Max** over all bins |
| **Display** | Colour map, **Adaptive / Locked** levels, Min and Max, *Lock to global range*, log(1 + x) display |
| **Data set** | Scanner, dimensions, TOF details |
| **Image** | The slice, with axis ticks, a colour bar and a histogram you can drag |
| **TOF profile** | Counts versus TOF bin for the line of response under the cursor |

Hovering over the image shows the value and the bin indices. **File › Save image** saves the current slice; **View › Light theme** switches theme (or start with `--theme light`).

## Choosing what to see

- **Sinogram:** one axial position; views down, tangential positions across.
- **Viewgram:** one view; axial positions down, tangential positions across.
- **Tangential slice:** one tangential position; views against axial positions.
- **Segment:** which ring difference (oblique angle) to show. Page Up / Page Down.

Which way each axis runs is written down in [docs/ORIENTATION.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/docs/ORIENTATION.md). New to these terms? See [Concepts](Concepts).

## Time of flight

For TOF data, choose a single bin and step through bins with the arrow keys, or press **Play** (Space) to animate through them at the chosen speed. **Sum**, **Mean** and **Max** collapse all TOF bins into one image; Sum gives the same image as non-TOF data. The **TOF profile** plot follows the cursor: its x-axis always shows every TOF bin, and the mouse wheel and dragging zoom and move only the counts (y) axis. Double-click to reset it.

## Colour levels

| | **Adaptive** (default) | **Locked** (key L) |
| --- | --- | --- |
| Min, Max and the colour bar | recomputed for every slice | stay exactly the same |
| Stepping, playing, changing slice type or TOF mode | follow the new slice | unchanged |
| Typing Min/Max or dragging the histogram | locks at the new values | stays locked at the new values |
| *Lock to global range* | locks at the whole data set's range | same, replaces the lock |
| Loading another data set | adaptive | back to adaptive |

Min and Max accept any number, including scientific notation such as `2.5e-8`. While locked, the header shows a chip such as *Levels locked 0 – 3.86*.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play or pause the TOF animation |
| ← / → | Step the active index |
| Page Up / Page Down | Next or previous segment |
| L | Lock or unlock the colour levels |
| Ctrl/⌘ O | Open a file |
| Ctrl/⌘ Q | Quit |

When a slider, number box or text field has the keyboard focus, keys go to it instead (L typed into the path box is just a letter).
