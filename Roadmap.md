# Roadmap

Status as of **9 November 2026**. The live list is the [issues](https://github.com/robbietuk/PETProjectionDataVisualization/issues); the full plan with history is the maintainer's release plan.

## In progress

| Issue | Work | State |
| --- | --- | --- |
| #36 | **UI rework**: icon rail, larger image, slice toolbar with per-axis play, profile plots, a self-contained pane | PR #37 has all six phases; conflicts with `main` and with #32 |
| #16 | First-run STIR setup window and saved STIR path | PR #32, approved earlier; now conflicts with `main` |
| #12 | VS Code run and debug configurations | PR #27; the `.vscode/` files must be committed by a maintainer |
| #22 | Measure and bound memory on large TOF data | Implement agent working |

**Merge order for the open PRs:** #32 first (bring it up to date with `/fix Merge origin/main…`), then #37 rebuilt on top of it, using #32's STIR lookup. #27 is independent.

## Ready to approve

| Issue | Work | Depends on |
| --- | --- | --- |
| #17 | `--check-stir` diagnosis | #16 (reuses its STIR lookup) |
| #19 | Continuous delivery: release PR and tag on merge | the workflow part is a maintainer change |
| #21 | One-bin TOF shown as non-TOF; the log switch | #36 (the log switch moves) |
| #20 | Several data sets side by side | #36's pane; best after #22 |
| #24 | All-in-one installer (constructor) | the conda-forge package (#25) |
| #25 | First release: PyPI, then conda-forge | your answer: first tag `v0.1.0` or `v1.0.0` |

## Done recently

README badges (#10), Python 3.14 and 3.15 in CI and the weekly STIR-master job (#13, #18, PR #38), PLAN.md moved to `docs/` (#15), UI refresh (#14), TOF plot zooms only its y-axis (#34), set-up guide for each OS (#31), real-data TOF test and pinned image orientation (#23), the agent pipeline itself (PR #9), strict typing with Pyrefly (PR #8), lockable colour levels (PR #7).
