# PETProjectionDataVisualization developer wiki

PETProjectionDataVisualization is a PySide6 + pyqtgraph viewer for [STIR](https://github.com/UCL/STIR) projection data: sinograms, viewgrams and time-of-flight (TOF) bins. This wiki is the **source of truth for how developers work on the project**: setting up, the code's structure, testing, CI, the Claude agents that triage and build issues, pull requests and releases.

**Users** installing the viewer should start with the [README](https://github.com/robbietuk/PETProjectionDataVisualization#readme) and the [installation guide](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/docs/INSTALL.md).

## Start here

| I want to… | Read |
| --- | --- |
| Get the code running and the tests passing | [Developer setup](Developer-Setup) |
| Understand how the code is organised | [Architecture](Architecture) |
| Know what CI checks and how to run it locally | [Testing and CI](Testing-and-CI) |
| Report a bug or ask for a feature and have an agent build it | [Agent pipeline](Agent-Pipeline) |
| Use the agent commands (`/approve`, `/fix`, `@claude`) | [Agent commands and labels](Agent-Commands-and-Labels) |
| Open or review a pull request | [Pull requests](Pull-Requests) |
| Cut a release | [Versioning and releases](Versioning-and-Releases) |
| See what's planned | [Roadmap](Roadmap) |
| Fix a set-up or workflow problem | [Troubleshooting](Troubleshooting) |

## How work flows, in one picture

```mermaid
flowchart LR
    I[Issue] --> T[Triage agent<br/>posts a plan]
    T --> A{You: /approve}
    A --> P[Implement agent<br/>opens a PR]
    P --> C[CI]
    C --> R[Review agent]
    R -->|changes requested| F[Fix agent] --> C
    R -->|approved, CI green| M[You merge]
```

The details, commands and guard rails are in [Agent pipeline](Agent-Pipeline).

## Ground rules

- Everything reaches `main` through a pull request. Only the maintainer (robbietuk) merges.
- CI must be green before merging: pre-commit, the tests on three operating systems, real STIR, and the build.
- User-visible changes get a CHANGELOG entry. The version comes only from git tags.
- Agents follow [CLAUDE.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/CLAUDE.md); people follow [CONTRIBUTING.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/CONTRIBUTING.md). This wiki explains both.
