# Pull requests

Everything reaches `main` through a pull request; nothing is pushed to `main` directly. The same rules apply to people and agents.

## Branches

| Prefix | For |
| --- | --- |
| `feature/…` | new behaviour |
| `fix/…` | bug fixes |
| `docs/…` | documentation only |
| `ci/…` | workflows and tooling |
| `agent/issue-N` | the implement agent's work on issue N |
| `claude/…` | `@claude` working from an issue |

## The description

Every pull request description has these sections:

- **Summary**: what changed and why.
- **Changes**: the main changes, file by file or area by area.
- **Changelog**: the CHANGELOG lines added, or "none" and why.
- **Testing**: the commands you ran and their results.
- **Not tested**: anything you couldn't check (rendering on another OS, real STIR data…).
- `Closes #N` when it finishes an issue.

## CHANGELOG

Add a line under `## [Unreleased]` in [CHANGELOG.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/CHANGELOG.md) for every **user-visible** change, under Added, Changed, Deprecated, Removed, Fixed or Security. Prefix a breaking change with `**Breaking:**`. Changes that only touch docs, CI or tooling, or tests need no entry. Never write a version number; the version comes from tags.

## Before you ask for review

```sh
pre-commit run --all-files
QT_QPA_PLATFORM=offscreen python -m pytest -q
```

- Tests for every behaviour change; new Python files start with `# SPDX-License-Identifier: Apache-2.0`.
- Keep the branch up to date with `main`: `git fetch origin && git merge origin/main`. A pull request with conflicts gets **no CI**.
- Don't change `.github/workflows/` in a feature PR; workflow changes go in their own `ci/…` pull request by a maintainer.

## What happens next

1. CI runs ([Testing and CI](Testing-and-CI)).
2. The review agent posts an **Agent review** comment and sets `agent/review` ([Agent pipeline](Agent-Pipeline)).
3. On `agent/` branches the fix agent addresses the findings by itself; elsewhere, push fixes yourself or comment `/fix`.
4. When it shows `agent:ready-to-merge` and every check is green, the maintainer merges with a merge commit.

## Reviewing agent pull requests

The agents are good at following a plan; you're the check on whether the plan was right.

- **Run it.** `gh pr checkout N` (or a separate worktree, see [Developer setup](Developer-Setup#trying-a-pull-request-locally)) and try the change with `--demo` or real data.
- **Check the scope** against the issue's acceptance criteria and the approved phase.
- **Look at conflicts with other open PRs** before merging; merge the smaller, independent ones first and let the larger ones catch up with `/fix Merge origin/main…`.
- **Ask for changes** with `/fix` and specific notes, or edit the branch yourself.
- PRs that change agent workflows always need your own review.
