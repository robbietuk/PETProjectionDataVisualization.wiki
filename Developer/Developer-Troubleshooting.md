# Developer troubleshooting

## Python 3.9 on macOS

`python3 --version` says 3.9.6: that's Apple's copy in `/usr/bin`, first on the PATH. Install a newer Python (Homebrew `brew install python@3.13`, python.org, or `uv python install 3.12`) and put Homebrew first:

```sh
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
```

Open a new terminal. Homebrew has no plain `python` command; for that, also add `/opt/homebrew/opt/python@3.14/libexec/bin` to the PATH. A project `.venv` avoids all of this.

## `claude: command not found`

The desktop app's copy of Claude Code isn't on the PATH. Install the CLI with `curl -fsSL https://claude.ai/install.sh | bash`, or run the app's copy by its full path.

## `gh workflow run`: "not a git repository"

You're outside a clone. Add `--repo robbietuk/PETProjectionDataVisualization`.

## A pull request has no CI at all

- **Merge conflicts:** GitHub runs no `pull_request` workflows while a PR conflicts with its base. Merge `main` into the branch (or `/fix Merge origin/main and resolve the conflicts`).
- **Pushed by another bot** (e.g. GitHub Copilot): the runs wait for **Approve and run** on the PR page.
- **From a fork:** CI runs, but the agents only review on `/review`.

## The fix agent did nothing / `agent:needs-human`

Read its round comment on the PR. The usual reasons:
- the change needs `.github/workflows/` or `.vscode/`, which agents can't write: a maintainer commits it from the agent's proposal;
- the round limit (3) was reached: `/fix` with clearer notes ignores the limit.

## Changing workflow files

Agents can't, by design. A maintainer makes workflow changes in a `ci/…` pull request. The agents won't review it (their action only runs workflow files identical to `main`'s), so it's marked "needs a human review". Lint locally first:

```sh
uvx --from actionlint-py actionlint .github/workflows/*.yml
```

Pushing workflow files over HTTPS needs a token with the `workflow` scope (`gh auth refresh -s workflow`); SSH pushes don't.

## The real-STIR tests skip

They need `import stir` to work and a data file: `STIR_TEST_PROJDATA=/path/to/file.hs`. Use the conda environment from `environment.yml`. In CI, the real-STIR job fails on purpose if they skip.

## A CI job was "cancelled" with no error

It ran into its time limit (the real-STIR job has 30 minutes; it usually takes about 6). Re-run it with `gh run rerun <run-id> --failed`; if it keeps happening on the same job, something is hanging.

## The Claude token expired

`CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` lasts a year. Make a new one and replace the repository secret (Settings › Secrets and variables › Actions).
