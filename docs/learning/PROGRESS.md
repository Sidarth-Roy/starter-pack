# Progress

Status of each step in the build guide. Changes to the plan are logged in the guide's "Changes from the plan" table.

| Step | Status | Board |
| --- | --- | --- |
| 0. Tools and board ready | Done 2026-12-20 | #2 |
| 1. Repo, Git and docs skeleton | In progress | #3 |
| 2–11 | Not started | #4–#14 |

## Step 0

- **Done:** Git, Python 3.12 (through uv), uv, Docker, VS Code and the GitHub CLI installed; Azure CLI deferred to Step 7. Public repo, GitHub Project with the epic and step issues.
- **Struggled with:**
  - What carries over from GitHub Actions to Azure Pipelines: named the differences, not the shared concepts (triggers, jobs and steps, runners/agents, secrets, artifacts, environments).
  - The cost of *keeping* a tracker (time, drift) vs the cost of *not having* one.
- **Strong:** "We need tracking, not necessarily a board."
- **Open questions:** none.

## Step 1

- **Struggled with:**
  - Trunk-based vs GitFlow: didn't know them; trunk-based fits daily shipping.
  - Feature flags: a runtime on/off switch that separates deploying code from releasing a feature, not a marker for a branch.
  - Updating a branch: `git fetch` + `git rebase origin/main` + `git push --force-with-lease`, not `git stash`.
  - Semantic versioning: a breaking change (renaming a shared env var) is MAJOR, however small the code change.
- **Open questions:** none.
