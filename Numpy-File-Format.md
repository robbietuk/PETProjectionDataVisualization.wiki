# numpy file format

The viewer opens `.npz` files in two layouts, and plain `.npy` arrays.

## 1. STIR's own export (recommended)

`ProjData.as_array()` returns one array `(tof, sinograms, views, tangential)` with the sinograms of all segments one after another, in STIR's order 0, 1, −1, 2, −2, … That array alone doesn't say where one segment ends, so save the number of axial positions per segment with it:

```python
import numpy as np, stir
pd = stir.ProjData.read_from_file("my_sinogram.hs")
n = pd.get_num_segments()
order = [0] + [s for k in range(1, n) for s in (k, -k)][: n - 1]     # 0, 1, -1, 2, -2, ...
np.savez("my_sinogram.npz", as_array=pd.as_array(),
         axial_counts=[pd.get_num_axial_poss(s) for s in order])
```

For a segment range that isn't symmetric (e.g. −1 … 2), also save `segment_numbers=` in STIR's order (for −1 … 2: `[0, 1, -1, 2]`).

A bare `np.save(..., pd.as_array())` `.npy` **can't** be split into segments and would be shown wrongly: use the `.npz` form above.

## 2. One array per segment

Name each array `segment_<n>` (`n` may be negative, e.g. `segment_-1`). Each array is `(views, axial, tangential)` for non-TOF data, or `(tof, views, axial, tangential)` for TOF data.

```python
import numpy as np
np.savez("data.npz", segment_0=seg0, **{"segment_-1": seg_m1, "segment_1": seg_p1})
```

- Segment numbers must be contiguous (e.g. −1, 0, 1).
- All segments need the same number of views, tangential positions and TOF bins; the number of axial positions may differ.

## 3. A single `.npy` array

One array with the shape rules of layout 2, shown as segment 0.
