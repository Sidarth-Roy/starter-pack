# Notes

One row per concept: what, why, trade-off, alternative.

## Layer 8: toolchain

| Concept | What | Why | Trade-off | Alternative |
| --- | --- | --- | --- | --- |
| Work tracking | Epic → story → task on a board | Who's doing what; no duplicate or forgotten work; links the why to the code | Time to keep it updated; a stale board lies | Jira, Azure Boards, Linear |
| Repo + pipeline platform | Hosts the repo, PRs, protection and CI | One shared source of truth with audit and access control | Lock-in: each has its own YAML and quirks | Azure DevOps, GitLab (self-hostable), Jenkins (CI only) |

Carries over between platforms: triggers, jobs/steps, runners (agents), secrets, artifacts, environments. Only the syntax changes.

## Layer 4: Git and collaboration

| Concept | What | Why | Trade-off | Alternative |
| --- | --- | --- | --- | --- |
| Branching | Short-lived branch off `main`, merged within a day or two | `main` always releasable | Long branches drift → painful merges | Trunk-based (tiny branches + feature flags); GitFlow (`develop` + `release/*`) |
| Protected main | Ruleset: PR required, no force push, no deletion | Nothing unreviewed or untested ships | Slower urgent fixes | Audited admin bypass |
| Commits | One logical change; `type: imperative subject` (`docs: add PR template`) | Readable history, precise reverts, auto changelogs | Takes discipline | Squash merge: PR title becomes the commit |
| Rebase vs merge | Rebase replays commits on the latest `main`; merge keeps true history | Linear, searchable history | Rebase rewrites IDs → never on shared branches | Squash merge; merge commits |
| Merge conflicts | Same lines changed twice → human decides | Git never drops work silently | Time; rushed fixes lose work | Small PRs, sync often |
| Pull requests | Change + what, why, how tested, risks, linked issue | Reviewer gets context before the diff | Waiting for review | Pairing; stacked PRs |
| Code review | Check correctness, clarity, fit | Catches bugs, spreads knowledge | Can block flow; nitpicks | Pairing; review after merge |
| Semantic versioning | MAJOR.MINOR.PATCH | Signals upgrade risk | Arguing over "breaking" | CalVer (`2026.12`); commit SHAs |
| Written standards | README for humans, `CONTRIBUTING.md` for conventions | Same rules for everyone, no asking | Goes stale without an owner | Wiki; ADRs |

Rules of thumb:
- Update my branch: `git fetch` → `git rebase origin/main` → `git push --force-with-lease`. `stash` is only for uncommitted work.
- Feature flag = runtime switch: deploy the code dark, release by flipping it on.
- Anyone must change code or config to upgrade → MAJOR.
- `.gitignore` is committed; `.git/info/exclude` is local only. A leading `/` anchors a pattern to the repo root.
