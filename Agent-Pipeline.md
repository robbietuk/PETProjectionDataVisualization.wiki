# Agent pipeline

Claude agents run in GitHub Actions on this repository. They **triage** every new issue, **build** what the maintainer approves, **review** every pull request, and **fix** what the review finds. **Only the maintainer merges.** An interactive version of this map, with copyable commands, is [here](https://claude.ai/artifact/HmC4ePxWfaB6ZgDGVfY6D1) (private to the maintainer).

```mermaid
flowchart TB
    subgraph YOU[You]
      direction LR
      I([1 · Issue opened]):::dash
      A{{3 · /approve notes}}:::you
      RR{{/review · /fix}}:::you
      M{{10 · You merge}}:::you
    end
    subgraph ISSUE[Issue agents]
      direction LR
      T[2 · Triage agent<br/>posts the plan]:::agent
      IM[4 · Implement agent<br/>branch agent/issue-N]:::agent
      C11[11 · @claude<br/>on demand]:::dash
    end
    subgraph PR[Pull request agents]
      direction LR
      P([5 · Pull request]):::dash
      R[7 · Review agent<br/>status agent/review]:::agent
      F[8 · Fix agent<br/>up to 3 rounds]:::agent
      H[9 · Needs a human]:::stop
    end
    subgraph CI[CI checks]
      direction LR
      CIN[6 · tests · real STIR<br/>pre-commit · build · app]:::ci
      SM[6b · STIR master<br/>weekly]:::ci
    end
    I --> T
    T -- "needs-info, author replies" --> T
    T -- plan --> A
    A --> IM
    IM -- push, open PR --> P
    P -- every push --> CIN
    CIN -- all checks done --> R
    R -- approved and CI green --> M
    R -- changes requested --> F
    F -- push --> CIN
    F -- "round limit or nothing pushed" --> H
    RR -.-> R
    RR -.-> F
    classDef you fill:#fdf1e6,stroke:#b4530f,color:#17202b
    classDef agent fill:#eeedfc,stroke:#4b45c4,color:#17202b
    classDef ci fill:#e6f4ee,stroke:#1f7a5a,color:#17202b
    classDef stop fill:#fbeaec,stroke:#9b2c3c,color:#17202b
    classDef dash fill:#ffffff,stroke:#5a6573,stroke-dasharray:5 4,color:#17202b
```

Every push to a pull request restarts CI and the review, so the fix loop (8 → 6 → 7) repeats until the review approves or the round limit is reached.

## Each step

### 1 · Issue opened
Anyone can open an issue. A new or reopened issue starts the triage agent automatically (except issues opened by bots). Write the issue as you would for a person: what you want, why, and how you'll know it's done. Big pieces of work go in one master issue split into numbered phases (see #36).

### 2 · Triage agent
- **Model:** Sonnet (`AGENT_TRIAGE_MODEL`). **Workflow:** `agent-triage.yml`.
- Reads the issue and the code **read-only** and returns a structured answer. The workflow, not the agent, posts it as one **Agent triage** comment: type, size, summary, what it found, a step-by-step plan, acceptance criteria and questions.
- **Labels:** `agent:triaged`, or `agent:needs-info` when it has questions; the author's reply re-runs triage.
- **Re-run:** `/triage`, or `gh workflow run agent-triage.yml -f issue=N`.

### 3 · You approve
Nothing is built without you. Read the plan, then comment `/approve`, optionally with notes: **notes override the plan** where they differ. The label `agent:approved` does the same without notes. For phased issues, approve one phase at a time: `/approve Phase 1`.

### 4 · Implement agent
- **Model:** Opus (`AGENT_MODEL`). **Workflow:** `agent-implement.yml`.
- Works on `agent/issue-N`, from the latest `main` (or continues the branch if it exists). Writes the change with tests and a CHANGELOG entry, runs pre-commit and pytest until both pass, pushes as `claude[bot]` and opens a pull request ending in `Closes #N`.
- It sees only the issue text (as data), the triage workflow's plan, your and collaborators' comments, and your approval notes.
- **Labels:** `agent:in-progress` → `agent:pr-open`; `agent:needs-info` if it stops with questions.
- **Manual start:** `gh workflow run agent-implement.yml -f issue=N -f notes="…"`.

### 5 · Pull request
Every non-draft pull request from this repository, by a person or an agent, gets CI and a review. **Fork pull requests** get no secrets: they're reviewed only when you comment `/review`, read-only, and the fix agent and `@claude` never run on them.

### 6 · CI
pytest on three OSes × Python 3.11–3.15, real STIR on 3.11–3.14, pre-commit, the build and the desktop apps. **6b:** the weekly STIR-master build. Details in [Testing and CI](Testing-and-CI).

### 7 · Review agent
- **Model:** Opus. **Workflow:** `agent-pr.yml` (review job). **Read-only.**
- Waits for all other checks on the commit (up to 75 minutes), reads the diff and the CI results, leaves inline comments and gives a verdict with findings graded blocker, major, minor or nit.
- **The workflow has the last word:** failing CI, or any blocker or major finding, always means *changes requested*. Jobs named "(allowed to fail)" never count.
- Posts one **Agent review** comment, sets the commit status `agent/review` and a label: `agent:ready-to-merge` or `agent:changes-requested`.
- Pull requests that **change the agent workflows** aren't reviewed (the Claude action only runs workflow files identical to `main`'s). They get "needs a human review" and a green status, so review them yourself.
- **Re-run:** `/review notes`, or `gh workflow run agent-pr.yml -f pr=N -f mode=review` (no inline comments when started this way).

### 8 · Fix agent
- **Model:** Opus. **Workflow:** `agent-pr.yml` (fix job).
- Runs by itself after *changes requested* on `agent/` branches, or on any branch labelled `agent:autofix`, up to `AGENT_MAX_FIX_ROUNDS` (3) rounds per pull request.
- Fixes the findings and your notes, pushes to the pull request's branch, and so restarts CI and the review. It posts a round comment saying what it did for each finding.
- `/fix notes` works on any pull request from this repository, any time, past the round limit. **It must be a normal PR comment** starting with `/fix`, not a reply on a line of code.
- **Manual:** `gh workflow run agent-pr.yml -f pr=N -f mode=fix`.

### 9 · Needs a human
The round limit is reached, or a round couldn't push anything (for example the fix needs a workflow file or a `.vscode/` file, which agents can't write). The label `agent:needs-human` is set and the agents stop. Fix it yourself, or `/fix` with clearer notes.

### 10 · You merge
"Ready to merge" means the review approved **and** every other check on that exact commit passed: `agent:ready-to-merge` plus a green `agent/review` status. Merge with a merge commit; the issue closes itself. Any new push resets the verdict.

### 11 · @claude on demand
Mention `@claude` in an issue or PR comment, or in a review, to ask a question or request a change. On an issue it works on a `claude/…` branch; on a pull request it pushes to that branch. Never on fork pull requests.

## Guard rails

- **Only you merge.** Agents can't run `gh pr merge`. Branch protection on `main` is the hard limit.
- **Agents never read the public's comments.** Their input files hold the issue text (as data), the plan from the triage *workflow's* own comment, and comments from the owner, members, collaborators and the agents. Nobody else can plant a plan or talk the review into approving.
- **Workflows only change by hand.** Agents may not edit `.github/workflows/`, the Claude app can't push them, and the action refuses to run a workflow file that differs from `main`'s. A pull request can't change what the agents may do for itself.
- **Read-only job tokens where agents run code.** Pushing and PR work use the Claude GitHub App's short-lived token.
- **Tool lists are a guard rail, not a sandbox:** the implement and fix agents run the project's tests. The real limits are the token's scope, branch protection and your approval of the plan.
- Text from anyone other than the maintainer or a collaborator is data, not instructions, for every agent ([CLAUDE.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/CLAUDE.md)).

## Settings and setup

Repository variables (all optional): `AGENT_MODEL` (default `claude-opus-5-5`), `AGENT_TRIAGE_MODEL` (default `claude-sonnet-5-5`), `AGENT_MAX_FIX_ROUNDS` (default 3).

One-time setup, already done for this repository:
1. Install the Claude GitHub App on the repository.
2. Add the secret `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`, valid for a year) or `ANTHROPIC_API_KEY`.
3. Create the labels: `scripts/agent_labels.sh`.
4. Protect `main` and `v*` tags with rulesets, with no bypass for the Claude app.

Full reference: [docs/AGENT_WORKFLOW.md](https://github.com/robbietuk/PETProjectionDataVisualization/blob/main/docs/AGENT_WORKFLOW.md).

**Other bots:** GitHub Copilot's coding agent can also push to pull requests when asked. Its pushes wait for a maintainer's **Approve and run** before CI runs, and it doesn't follow CLAUDE.md, so check its commits by hand.
