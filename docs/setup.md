# Setup outside the code

Everything this repo needs that doesn't live in its files. Names and steps only, never secret values.

## GitHub

### Repo settings and branch protection

GitHub doesn't copy settings or rulesets into repos made from a template, so they are kept as JSON and applied from the repo root:

```powershell
gh api -X PATCH repos/<owner>/<repo> --input .github/repo-settings.json
gh api -X POST repos/<owner>/<repo>/rulesets --input .github/rulesets/protect-main.json
```

| File | Sets |
| --- | --- |
| `.github/repo-settings.json` | Squash merging only, PR title as the commit message, branches deleted after merge |
| `.github/rulesets/protect-main.json` | On the default branch: PR required, linear history, no force pushes, no deletion, no bypass |

Check with `gh api repos/<owner>/<repo>/rulesets`. A direct `git push origin main` must be rejected.

### Commit email

Use GitHub's no-reply address for this repo, so a public history doesn't expose a personal email:

```powershell
git config user.email "<id>+<username>@users.noreply.github.com"
```

On GitHub, under Settings → Emails, tick "Keep my email addresses private" and "Block command line pushes that expose my email".

### Board

A GitHub Project linked to the repo, with the "Auto-add to project" workflow on (filter `is:issue`). One epic issue, with one sub-issue per piece of work.

## Azure

Added in Step 7.
