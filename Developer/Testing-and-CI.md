# Testing and CI

## Run the checks locally

These are the same checks CI runs. Run them before every push.

```sh
pre-commit run --all-files                       # ruff, Pyrefly strict, whitespace, YAML/TOML
QT_QPA_PLATFORM=offscreen python -m pytest -q    # the full suite, Qt offscreen
```

## The test suite

| Directory | Covers | Needs |
| --- | --- | --- |
| `tests/model` | selection clamping, slicing, TOF reductions, caches, statistics, geometry | numpy |
| `tests/sources` | array and demo sources, file loading, loader dispatch | numpy |
| `tests/stir_interface` | the SWIG gateway against a fake `stir`, the adapter, one contract run on every implementation | numpy |
| `tests/viewmodel` | every command, notifications, levels, hover and profiles, failure paths, random-command invariants | numpy |
| `tests/view` | the window with stubbed Qt (always) and with real PySide6 offscreen | Qt optional |
| `tests/tooling` | release checks, tag rules, changelog format, licence headers, CI scripts | numpy |
| `tests/test_architecture.py` | the layer import rules | |
| `test_real_stir_integration.py` | real bindings on a non-TOF and a TOF file, axis order, TOF bins | `stir` and data files |

Add tests with every behaviour change, in the folder that mirrors the layer you changed.

## Type checking

`src/`, `scripts/` and `packaging/` are checked by [Pyrefly](https://pyrefly.org) in **strict** mode, as a pre-commit hook:

- every parameter and return type annotated; no `Any` (except the `StirObject` alias for the untyped SWIG module);
- `typings/pyqtgraph/` holds stubs for the part of pyqtgraph the view uses; extend them as needed;
- a suppression is narrow and gives its reason: `# pyrefly: ignore[<kind>]  # <reason>`.

`pre-commit run pyrefly-check --all-files` runs exactly what CI runs.

## CI workflows

All in `.github/workflows/`. They run on every push to `main` and every pull request from this repository.

| Workflow | Check names | What it does |
| --- | --- | --- |
| `test.yml` | `<os>-py<version>` | pytest with offscreen Qt and a smoke run of the real window, on Ubuntu, macOS and Windows × Python 3.11, 3.12, 3.13, 3.14, 3.15 (plus one job pinned to PySide6 6.12.0) |
| `stir.yml` | `stir-<os>-py<version>` | conda-forge `stir` with STIR's own test data, Python 3.11 to 3.14 × three OSes; fails if the real-STIR tests skip |
| `pre-commit.yml` | `pre-commit` | all pre-commit hooks |
| `build.yml` | `dist`, `install-*` | wheel and sdist, each installed into a clean environment; on a version tag it publishes (see [Versioning and releases](Versioning-and-Releases)) |
| `app.yml` | `app-<os>` | the double-clickable desktop apps (PyInstaller, STIR included) |
| `stir-master.yml` | `stir-master-…` | **weekly** (Mondays 04:17 UTC) and on demand: builds UCL/STIR `master` from source with ccache and runs the tests; a failure opens or updates one issue labelled `stir-master` |
| `agent-*.yml`, `claude.yml` | `agent: …` | the Claude agents, not CI: see [Agent pipeline](Agent-Pipeline) |

### Adding a new Python version

Try it first as **allowed to fail**: in `test.yml`, add an `include` entry with `experimental: true`. The job is named `… (allowed to fail)`, runs with `continue-on-error` and pre-releases allowed, and the review agent never counts it as a failure. Once it passes reliably, move the version into `python-version` and add its classifier to `pyproject.toml`.

### When CI fails

- Failures are posted as **annotations** on the run, and the logs (pytest XML, logs, a smoke screenshot) are uploaded as artifacts for 7 days.
- `gh pr checks <PR>` lists the checks; `gh run view <run-id> --log-failed` shows the failing log.
- A pull request **with merge conflicts gets no CI at all**: GitHub doesn't run `pull_request` workflows until the conflicts are resolved.
- Only maintainers can change workflows; see [Troubleshooting](Developer-Troubleshooting#changing-workflow-files).
