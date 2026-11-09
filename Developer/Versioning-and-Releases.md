# Versioning and releases

## Versions

The project follows [Semantic Versioning](https://semver.org/). **The git tag is the only source of truth** for the version: `pyproject.toml` declares `dynamic = ["version"]` and hatch-vcs reads the latest `vMAJOR.MINOR.PATCH` tag when the package is built or installed. No file holds a version number.

| Change | Bump | Example |
| --- | --- | --- |
| Incompatible change to the command line, the Python API (`launch`, the sources) or supported file layouts | MAJOR | 1.4.2 → 2.0.0 |
| New feature, backwards compatible | MINOR | 1.4.2 → 1.5.0 |
| Bug fix only | PATCH | 1.4.2 → 1.4.3 |

- Between tags a build gets a development version, e.g. `1.4.3.dev5+g1a2b3c4`. An install from a GitHub zip (no git history) reports `0.0.0+unknown`.
- Pre-releases use tags like `v2.0.0rc1`, `v2.0.0b1`, `v2.0.0a1` (no dash or dot before the suffix).
- `pet-projection-data-visualization --version` and `pet_projection_data_visualization.__version__` report the version.

## Cutting a release (today)

1. Open a pull request that renames `## [Unreleased]` in CHANGELOG.md to `## [X.Y.Z] - YYYY-MM-DD`, adds a new empty `## [Unreleased]` above it, and updates the compare links at the bottom. Merge it.
2. Tag the merge commit on `main` and push the tag:
   ```sh
   git switch main && git pull
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   ```
3. `build.yml` checks the tag is a valid version, the built packages report the same version, and CHANGELOG.md has a `## [X.Y.Z]` section. It runs the tests and real STIR again, then publishes to **TestPyPI**, then **PyPI** (trusted publishing; the `pypi` environment waits for your approval), and creates a **GitHub Release** with that changelog section as its notes. `app.yml` attaches the desktop apps.

Only the maintainer creates `v*` tags; agents never do.

## One-time publishing setup (before the first release)

- Add a trusted publisher on test.pypi.org and pypi.org: owner `robbietuk`, repository `PETProjectionDataVisualization`, workflow `build.yml`, environments `testpypi` and `pypi`.
- In the repository settings, under Environments, create `testpypi` and `pypi`, and give `pypi` a required reviewer.

## conda-forge and the installer

- After the first PyPI release, the recipe in [recipe/recipe.yaml](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/recipe/recipe.yaml) (noarch, depends on `stir`, `pyside6`, `pyqtgraph`, `numpy`) is submitted to conda-forge staged-recipes. conda-forge package names are lowercase: `petprojectiondatavisualization`. After that, a bot opens update PRs for each new PyPI release.
- An all-in-one installer built with conda's `constructor` is planned (#24).
- Tracking: #25 (first release; open question: is the first tag `v0.1.0` or `v1.0.0`? CONTRIBUTING.md says `v1.0.0`).

## Planned: continuous delivery (#19)

Decided, not yet built:
- The version bump comes from the Unreleased headings: a `**Breaking:**` entry or a Removed section gives major, Added gives minor, Fixed, Changed or Security gives patch.
- A bot keeps one **"Release vX.Y.Z"** pull request up to date; merging it tags and ships through the steps above.
- Merges that touch only docs, CI or tests never release.
