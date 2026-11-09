# Concepts

A short guide to the terms the viewer uses, for people new to PET projection data or to STIR.

## Projection data

A PET scanner records **lines of response** (LORs): pairs of detectors that saw two photons at the same time. Projection data counts events per LOR, organised along these dimensions:

| Dimension | Meaning |
| --- | --- |
| **Segment** | Groups LORs by ring difference, i.e. how oblique they are. Segment 0 is (nearly) perpendicular to the scanner axis; segments ±1, ±2, … are increasingly oblique |
| **Axial position** | Where along the scanner axis the LOR sits, within its segment. The number of axial positions can differ per segment |
| **View** | The angle of the LOR around the scanner axis |
| **Tangential position** | The LOR's distance from the centre, within one view |
| **TOF bin** | For time-of-flight data: where along the LOR the event most likely happened, from the photons' arrival-time difference. STIR numbers TOF bins symmetrically and they can be negative |

Non-TOF data has a single TOF bin, numbered 0.

## The three image types

Projection data has four (or five, with TOF) dimensions, but a screen shows two. Each image type fixes one dimension and shows the other two:

| Image type | Fixes | Shows |
| --- | --- | --- |
| **Sinogram** | axial position | views × tangential positions |
| **Viewgram** | view | axial positions × tangential positions |
| **Tangential slice** | tangential position | views × axial positions |

The segment (and, for TOF data, the TOF bin or a TOF mode) is always fixed as well.

## TOF modes

| Mode | Image |
| --- | --- |
| **Single bin** | one TOF bin |
| **Sum** | the sum over all TOF bins; equal to the non-TOF data |
| **Mean** | the average over the TOF bins |
| **Max** | the largest value over the TOF bins |

## Colour levels

The colour map maps values between **Min** and **Max** to colours. **Adaptive** levels recompute Min and Max for every slice, so each slice uses the full colour range. **Locked** levels keep them fixed, so slices can be compared by eye.

## STIR

[STIR](https://github.com/UCL/STIR) (Software for Tomographic Image Reconstruction) is an open-source library for PET and SPECT. The viewer uses STIR's Python bindings only to read projection data; numpy files and the demo don't need it.
