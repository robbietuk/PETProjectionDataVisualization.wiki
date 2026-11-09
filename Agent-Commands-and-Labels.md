# Agent commands and labels

Only the owner, members and collaborators can use these. A command must be at the **start** of a normal comment.

## Comment commands

| Where | Comment | What it does |
| --- | --- | --- |
| Issue | `/triage` | Runs triage again, e.g. after you edit the issue |
| Issue | `/approve` *notes* | Starts the implement agent on the triage plan; notes override the plan |
| Issue | `/approve Phase 2` | For a phased master issue: builds only that phase |
| Issue | label `agent:approved` | Same as `/approve`, without notes |
| Pull request | `/review` *notes* | Reviews the latest commit again |
| Pull request | `/fix` *notes* | Fixes the latest review's findings plus your notes; ignores the round limit |
| Pull request | `/fix Merge origin/main and resolve the conflicts` | Brings a conflicting branch up to date (needed before CI can run) |
| Pull request | label `agent:autofix` | Lets the fix agent run by itself on a branch not named `agent/…` |
| Anywhere | `@claude` *request* | A question or a change; also works in inline review comments |

## From a terminal

Add `--repo robbietuk/PETProjectionDataVisualization` when you're not inside a clone of the repository.

```sh
gh workflow run agent-triage.yml    -f issue=12
gh workflow run agent-implement.yml -f issue=12 -f notes="Keep the old shortcut working"
gh workflow run agent-pr.yml        -f pr=34 -f mode=review
gh workflow run agent-pr.yml        -f pr=34 -f mode=fix
gh workflow run stir-master.yml     -f stir_ref=master
```

## Useful `gh` commands

```sh
gh issue list --label agent:triaged          # plans waiting for your approval
gh pr list --label agent:ready-to-merge      # pull requests waiting for you
gh pr checks 37                              # CI on a pull request
gh run view <run-id> --log-failed            # why a check failed
gh pr checkout 37                            # try a pull request locally
```

## Labels

The workflows set these; anyone can read them to see where work stands.

| Label | Meaning | Next |
| --- | --- | --- |
| `agent:triaged` | The plan is posted | You read it and `/approve` |
| `agent:needs-info` | The agent asked questions | The author or you answer on the issue |
| `agent:approved` | You approved | The implement agent starts |
| `agent:in-progress` | The implement agent is working | Wait |
| `agent:pr-open` | The issue has an open pull request | CI and the review run on it |
| `agent:changes-requested` | The review found blocking problems | The fix agent runs (agent branches), or `/fix` |
| `agent:ready-to-merge` | Approved and CI green | You merge |
| `agent:needs-human` | The agents stopped | You fix it, or `/fix` with clearer notes |
| `agent:autofix` | Opt-in for the fix agent on other branches | |
| `stir-master` | The weekly STIR-master run is failing | Look at the linked run |

## Tips

- **Be specific in notes.** `/fix` and `/approve` notes go straight to the agent and take precedence over the plan.
- **An inline review comment doesn't start anything by itself.** The fix agent reads your inline comments when it runs, so leave them, then start it with a normal `/fix` comment (or put `@claude` in the inline comment).
- **Agents can't change workflows or `.vscode/`.** For those, the agent proposes the change in the PR description and a maintainer commits it.
