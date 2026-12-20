# Project starter pack

Dec 19, 2026 · @Roy

> This plan is kept as written. Where we chose differently, see [Changes from the plan](#changes-from-the-plan) at the end.

A reusable starter repo that every new project begins from. This guide is written to be handed to a mentor, who teaches me through building it one step at a time. Built once, slowly and with full understanding, the starter teaches the concepts a real project needs before any feature code is written.

## Instructions for the mentor

This section is addressed to my mentor. My goal is to understand every part of this setup, not just to have it. Understanding matters more than speed.

**Your role**

- Act as a senior engineer mentoring an associate: teach, check understanding, review. Build only where the Build order allows.
- Work through the Build order one step at a time, in order. Never start the next step until I say “next”.

**The loop for every step**

1. State the step’s goal in two sentences and list the concepts from its layer table.
2. Teach each concept from four angles, in plain words, with no code yet:
   - **What** it is, with one real-world example.
   - **Why** it exists: the problem it solves and what goes wrong without it.
   - **Trade-offs**: what it costs in complexity, speed, money or flexibility.
   - **Alternatives**: what other teams use instead, and when they would pick it.
3. Ask me the layer’s self-check questions, two or three at a time, including at least one trade-off question. Wait for my answers. Correct gaps precisely, and ask a follow-up when an answer is vague.
4. Build the step. For files marked “I write”, I draft first and you review it like a PR: point out issues and ask why before fixing anything. For files marked “Provided”, write them, walk me through them section by section, and have me explain each part back before committing.
5. Break it on purpose once. Suggest a realistic failure and let me find and fix it from the error output.
6. Have me add notes per concept to `NOTES.md` in four lines: what, why, trade-off, alternative. Check they are correct.
7. Commit on a branch, open a PR using the template, and merge only when checks pass. Move the step’s card on the board.
8. Update `PROGRESS.md`: step done, what I struggled with, open questions. Then stop.

**Rules**

- Never commit a secret. Real values go in `.env`, which is git-ignored; `.env.example` lists the keys only.
- Ask before any command that creates cloud resources or costs money. Say what it creates, and show me how to tear it down.
- Prefer official docs. When you use a flag or setting I haven’t seen, say what it does.
- Keep diffs small: one concern per commit.
- If I say “just do it”, do it, then explain afterwards what you did and why.
- Stick to the fixed stack below. If you think something is missing, suggest it and wait.
- Stay in scope. Topics in the “Leave for the job” column of the scope map are out of scope. If I ask about one, give a three-line overview (what, why, when I will need it), add it to `LATER.md`, and return to the step.

**Options rules: check them and raise concerns**

Whenever I ask to add, change or remove an option, or a change would quietly add one, check it against these rules before writing any code. If a rule would be broken, stop: name the rule, explain the risk in one or two sentences, and suggest the path that keeps the rule. Go ahead only if I confirm, and record the exception in that option’s ADR.

1. **Proven first.** Add an option only after I have used it in a real project. Ask me which project. If the answer is “I might need it later”, suggest adding it to `LATER.md` instead.
2. **One default.** Every area in `docs/options.md` has exactly one default. Flag any change that leaves two defaults, or none.
3. **Tested or experimental.** Every option has a CI job that creates and tests a project using it, or it is marked experimental in `docs/options.md`. Flag any untested option that isn’t marked.
4. **Few over many.** Before adding an option, count the combinations it creates and tell me the number. If an area would get a third option, ask whether an older one can be retired.
5. **Right starter.** If the change serves a different kind of project, such as an ML pipeline, a frontend or a data job, say so and suggest a second starter instead of stretching this one.
6. **Paper trail.** Every new option gets an ADR, a `CHANGELOG.md` line and a minor version bump; changing a default is a major bump. Don’t merge without them.

After Step 9, start each session by checking `docs/options.md` against these rules, and report any drift as a short list before anything else.

**Fixed stack**

| Area | Choice |
| --- | --- |
| Language | Python 3.12 |
| API | FastAPI |
| Packaging | uv, with `pyproject.toml` |
| Database | PostgreSQL, SQLAlchemy, Alembic migrations |
| Quality | ruff for format and lint, mypy, pytest, pre-commit |
| Security scans | pip-audit, Trivy, gitleaks |
| Containers | Docker, docker compose |
| CI/CD | GitHub Actions; an optional port to Azure Pipelines |
| Cloud | Azure Container Registry, Azure Container Apps, Key Vault, managed identity |
| Work tracking | A free Jira or Azure Boards project |
| Decisions | Architecture decision records in `docs/adr/` |
| Example feature | One `notes` resource: create, read, list, delete |

**Files you keep up to date**

- `docs/learning/PROGRESS.md`: status of each step. Read it at the start of every session.
- `docs/learning/NOTES.md`: my concept notes, grouped by layer.
- `docs/learning/LATER.md`: parked topics, each with the trigger that makes it worth learning.
- `docs/setup.md`, `docs/options.md` and `CHANGELOG.md`: kept current from the step that creates them.
- `CONTRIBUTING.md`: the starter's conventions, written in Step 9.

## At a glance

*Diagram: Only a change that passes CI and review reaches production (one change, laptop to production · 8 steps, 1 check, 2 loops back)*

A red check sends the change back to my laptop, and an unhealthy release rolls back to the last good image. Each box is built in one of the layers below.

## What goes in the starter

The starter is one small FastAPI service with a database, plus everything around it that a real team expects. No AI features, no business logic: just a clean base that new ideas plug into.

```text
my-starter/
├── app/
│   ├── api/            routes: HTTP in, HTTP out
│   ├── services/       business logic
│   ├── repositories/   database access, one adapter per option
│   ├── models/         data shapes and schemas
│   ├── core/           config, logging, errors
│   └── main.py         app entry point
├── tests/
│   ├── unit/
│   └── integration/
├── migrations/         Alembic schema changes
├── deploy/
│   └── container-apps/ the default deploy option
├── ci/
│   └── azure-pipelines/ an optional CI option
├── docs/
│   ├── setup.md        everything outside GitHub
│   ├── options.md      defaults and their alternatives
│   ├── adr/            architecture decision records
│   ├── guide/          this guide
│   └── learning/       PROGRESS.md, NOTES.md, LATER.md
├── .github/
│   ├── workflows/      the default CI and CD pipelines
│   └── pull_request_template.md
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml      dependencies and tool settings
├── Makefile            one-word commands
├── .env.example        config keys, no real secrets
├── .pre-commit-config.yaml
├── CHANGELOG.md        what changed in each version
├── CONTRIBUTING.md     my conventions
└── README.md           new-project checklist at the top
```

| Part | Why it exists |
| --- | --- |
| `app/` split into layers | Each folder has one job, and alternatives plug in as new adapters |
| `tests/` | Proves the code works, and keeps working after changes |
| `migrations/` | Database changes are versioned and reviewed like code |
| `deploy/` and `ci/` | Deploy and CI options side by side, so new ones are added, not swapped in |
| `.github/workflows/` | The default pipelines: every push checked and shipped the same way |
| `Dockerfile` and compose | The app runs the same on my laptop, in CI and in the cloud |
| `pyproject.toml` | One place for dependencies and tool settings |
| `Makefile` | `make test`, `make run`: nobody memorises long commands |
| `.env.example` | Shows which settings exist without leaking real values |
| `docs/` | Setup outside GitHub, options, decisions, this guide and my learning record |
| `CHANGELOG.md` | What changed in each version of the starter |
| `CONTRIBUTING.md` and README | The written standard: how this repo works and how to start a project from it |

Outside the repo, the starter also uses a Jira or Azure Boards project, an Azure subscription and a container registry. `docs/setup.md` records how to create each one, so the repo stays the one place to look.

## Layer 1: project foundations

Foundations make the project reproducible: anyone can clone it and run it in minutes. Every layer below has the same shape: a table covering what, why, trade-offs and alternatives for each concept, then self-check questions to answer aloud, in my own words, before moving on.

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Virtual environment | An isolated Python install for one project | Projects can need different package versions without clashing | One more thing to activate; easy to install into the wrong one | Conda; dev containers; developing only inside Docker |
| Dependency manager and lock file | uv resolves packages and pins exact versions in `uv.lock` | Every laptop and CI run gets identical packages | Lock files need regular updates or they go stale | Poetry; pip-tools; plain pip with `requirements.txt` |
| Runtime vs dev dependencies | What the app needs vs tools only developers need, like pytest and ruff | Smaller, safer production images | Two groups to keep in sync | Separate requirements files per purpose |
| Config from the environment | Settings read from env vars, the twelve-factor approach | One build runs in dev, staging and prod | Env vars are untyped strings and easy to typo | Config files per environment; a central config service |
| Typed settings | pydantic-settings validates config at startup | Missing or wrong config fails fast, not mid-request | A small dependency and a model to maintain | Manual `os.getenv` with checks; Dynaconf |
| Config vs secrets | Config is safe to see; secrets like passwords and keys are not | A leaked secret is a security incident | Secrets need a vault and access rules | Key Vault; HashiCorp Vault; CI secret stores |
| Task runner | `make test` and `make run` wrap long commands | One obvious way to do common tasks | Make syntax is quirky and weaker on Windows | just; Task; nox |

Self-checks:

1. Why not install packages globally?
2. What breaks if two people install on different days without a lock file?
3. Why keep test tools out of the production image?
4. How does one image run in dev, staging and prod?
5. Is it better to crash at startup or at the first request? Why?
6. Where does a secret live locally, in CI and in the cloud?
7. Trade-off: when would a team pick Poetry or plain pip over uv?

Adds: `pyproject.toml`, the lock file, `.env.example`, `app/core/config.py`, `Makefile`.

## Layer 2: code architecture

Architecture decides how easy the code is to change later. This is where my LLD study becomes real code, and where code review at a big company will push hardest.

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Layered architecture | Routes handle HTTP, services hold logic, repositories handle the database | Each layer changes for one reason and can be tested alone | More files and indirection, overkill for tiny apps | Hexagonal (ports and adapters); vertical slices by feature; a single module for scripts |
| Separation of concerns | Each module does one job | Changes and bugs stay local | Splitting too early adds ceremony | Split only when a module starts to hurt |
| Interfaces (Protocol or ABC) | Code depends on a contract, not a concrete class | Swap Postgres for a fake, or one LLM provider for another | Extra abstraction can hide what code really runs | Duck typing; stay concrete until a second implementation appears |
| Dependency injection | Dependencies are passed in, not created inside (FastAPI `Depends`) | Easy unit tests and easy swaps | Wiring can get hard to follow | A DI container library; manual wiring in one factory module |
| Schemas vs domain models | Request and response shapes kept apart from internal and database models | The API stays stable while internals change | Mapping code between models | One shared model like SQLModel: faster, but couples API to database |
| Error handling | Custom exceptions in services, mapped to HTTP codes in one handler | Consistent errors; services stay unaware of HTTP | One more mapping layer | Raising HTTP errors in services (couples logic to HTTP); result types instead of exceptions |
| Logging setup | One logger config with request IDs | Follow one request through the logs | Setup cost; noisy logs if levels are wrong | structlog; loguru |
| SOLID, lightly | Five design principles; single responsibility and dependency inversion matter most day to day | Code that is easy to change and test | Applied rigidly, it creates abstraction for its own sake | KISS and YAGNI as the counterweight |
| Patterns that fit | Strategy, Factory, Repository, Adapter, used only when code asks for them | Shared vocabulary in reviews and interviews | A pattern without a need adds complexity | Plain functions and modules |

Self-checks:

1. If I swap Postgres for another database, which layer changes?
2. Why should a route never contain a SQL query?
3. What do I gain by depending on an `LLMClient` interface instead of one provider’s client?
4. How does dependency injection make a service easy to unit test?
5. Why not return the database model straight from the API?
6. Where should a “not found” error become a 404?
7. Trade-off: name a project where layered architecture is too much.

Adds: the `app/` folder layers, `app/core/errors.py`, `app/core/logging.py`.

## Layer 3: quality gates

Quality gates are automatic checks that catch problems before a human reviewer has to. The same checks run on my laptop and in CI.

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Formatter | Rewrites code into one consistent style (ruff format) | No style debates in review | A big one-time diff on old code | black; autopep8 |
| Linter | Flags likely bugs and bad habits (ruff check) | Catches mistakes before the code runs | Too many rules cause noise and blanket ignores | flake8 with plugins; pylint |
| Type checking | Checks types without running the code (mypy) | Catches wrong-type bugs and documents intent | Slower start; some libraries lack type hints | pyright, which VS Code uses; no checking at all |
| Test pyramid | Many fast unit tests, fewer integration tests, very few end-to-end | Fast feedback with real confidence | Unit-heavy suites can miss wiring bugs | The testing trophy: weight on integration tests |
| Fakes vs mocks | Fakes are working stand-ins; mocks record and assert calls | Test logic without a real database or LLM | Mocks tie tests to implementation details | Real dependencies in throwaway containers (Testcontainers) |
| Fixtures | Reusable test setup (pytest fixtures) | No copy-pasted setup; clean state per test | Deep fixture chains get hard to follow | Plain setup helpers; factory libraries like factory\_boy |
| Coverage | Shows which lines tests never ran | Finds untested code | High coverage can hide weak tests | Mutation testing, which measures whether tests catch changes |
| Pre-commit hooks | Run format and lint before each commit | Problems caught in seconds, not in CI | Slower commits; can be skipped with `--no-verify` | CI-only checks; format-on-save in the editor |

Self-checks:

1. Why do teams stop arguing about style once a formatter is on?
2. What is the difference between a lint error and a failing test?
3. What bug can a type checker catch that tests might miss?
4. Why not test everything end to end?
5. When is a fake better than a mock?
6. Why is 100% coverage not the goal?
7. Why run checks locally if CI runs them anyway?
8. Trade-off: pyramid or trophy for an API whose bugs mostly come from database queries?

Adds: `tests/`, tool settings in `pyproject.toml`, `.pre-commit-config.yaml`.

## Layer 4: Git and collaboration

This layer is how work moves between people. It is the part startups skip and big companies care about most.

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Branching | Work happens on short-lived branches off main | Main stays releasable at all times | Long-lived branches cause painful merges | Trunk-based development with tiny branches and feature flags; GitFlow with develop and release branches |
| Protected main | No direct pushes; a PR and green checks are required | Nothing unreviewed reaches production | Slower for urgent fixes | An audited admin bypass for emergencies |
| Commits | Small, one logical change each, with a clear message (Conventional Commits: `feat:`, `fix:`) | Readable history and automatic changelogs | Takes discipline | Squash-merging, so only the PR title lands on main |
| Rebase vs merge | Rebase replays commits for a linear history; merge keeps the true history | Linear history is easier to read and search | Rebasing a shared branch breaks teammates’ copies | Squash merges; merge commits |
| Merge conflicts | Two changes touched the same lines, and a human decides | Nothing is lost silently | Time cost, and risky when rushed | Small PRs and frequent syncs avoid most conflicts |
| Pull requests | A change plus its story: what, why, how tested, risks | Reviewers get context before the diff | Waiting time for reviews | Pair programming; stacked PRs |
| Code review | Reviewers check correctness, clarity and fit with the codebase | Catches bugs and spreads knowledge | Can block flow; nitpicks waste time | Pairing; review after merge in small, trusted teams |
| Semantic versioning | MAJOR.MINOR.PATCH signals how big a change is | Users know when an upgrade will break things | Teams argue over what counts as breaking | Calendar versions like 2026.12; commit SHAs for services |
| Written standards | README for humans; `CONTRIBUTING.md` for conventions | New people follow the same rules | Docs go stale if nobody owns them | A wiki or Confluence; ADRs for decisions |

Self-checks:

1. Why keep branches short-lived?
2. What could go wrong if anyone could push to main?
3. Could someone understand my change from the commit message alone?
4. When would a team prefer rebase over merge, and when is rebasing dangerous?
5. How do I resolve a conflict without losing someone’s work?
6. What does a reviewer need before reading the diff?
7. Which version number moves when I break the API?
8. Trade-off: trunk-based or GitFlow for a team that ships every day?

Adds: `.github/pull_request_template.md`, branch protection on main, `README.md`.

## Layer 5: containers

Containers package the app with everything it needs, so it runs the same everywhere. This is the first piece I write by hand, with the mentor only explaining.

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Image vs container | An image is the blueprint; a container is a running copy of it | The same artifact runs on any machine | Containers share the host kernel, so isolation is weaker than a VM | Virtual machines; Podman, a Docker-compatible engine |
| Base image | The starting OS and Python version, such as a slim image | Smaller images pull faster and expose less | Slim images lack debug tools; Alpine can break Python packages | Full Debian images; distroless images; Alpine |
| Layers and caching | Each Dockerfile step becomes a cached layer | Rebuilds take seconds when only code changes | The wrong step order rebuilds everything each time | BuildKit cache mounts for faster dependency installs |
| Multi-stage build | Build tools stay in one stage; only the app goes in the final image | Smaller and safer images | A longer Dockerfile | A single stage: simpler, but bigger |
| `.dockerignore` | Keeps junk and secrets out of the build | Faster builds and no leaked `.env` | A forgotten entry leaks files silently | Copying named folders instead of `COPY . .` |
| Non-root user | The app runs without admin rights in the container | Limits damage if someone breaks in | File permissions to sort out | Rootless Docker; Podman |
| Ports and env vars | How traffic reaches the app and how it is configured | One image, many environments | Port clashes on a laptop | Config files mounted into the container |
| Volumes | Storage that outlives a container | Database data survives restarts | State you must back up and clean up | A managed cloud database with nothing to mount |
| Docker compose | Runs the app, database and other services together | One command starts the whole local stack | Not built for production orchestration | A local Kubernetes cluster (kind, minikube); Tilt |
| Registry and tags | Images stored in a registry and labelled by tag | Every deploy points to an exact, traceable build | Storage costs and old images to clean up | Docker Hub; GitHub Container Registry; Artifactory |

Self-checks:

1. Can one image run as five containers at once?
2. Why choose slim over the full image, and why be careful with Alpine for Python?
3. Why copy the dependency file and install before copying the code?
4. How does a multi-stage build make the image smaller and safer?
5. What happens if `.env` gets copied into an image?
6. Why does my database need a volume but my API doesn’t?
7. Why tag with the commit SHA instead of `latest`?
8. Trade-off: when is a VM a better choice than a container?

Adds: `Dockerfile`, `.dockerignore`, `docker-compose.yml`.

## Layer 6: CI/CD

CI checks every change automatically; CD ships approved changes automatically. Once this works, pipelines at any company stop feeling like magic. Theirs are just bigger.

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| CI vs CD | CI builds and tests every change; CD releases it automatically | Fast, repeatable, low-risk releases | Without good tests, it ships bugs faster | Manual releases with checklists |
| Pipeline platform | GitHub Actions: YAML workflows stored next to the code | Zero setup for a GitHub repo | Tied to GitHub; cost grows with minutes used | Azure Pipelines; GitLab CI; Jenkins (Layer 8) |
| Triggers | What starts a pipeline: a PR, a push to main, a tag, a schedule | The right checks run at the right moment | Too many triggers waste runner time | Manual triggers for risky jobs |
| Workflows, jobs, steps | A workflow holds jobs; jobs hold steps; jobs can run in parallel | Parallel jobs give faster feedback | Parallel jobs repeat setup work | One long sequential job: simpler, slower |
| Runners | The fresh machine that runs a job | Catches “works on my machine” bugs | A cold start on every run | Self-hosted runners: faster, but you maintain them |
| Caching | Reuses downloaded packages between runs | Minutes saved on every run | Stale caches cause confusing failures | Prebuilt CI images with dependencies inside |
| Secrets in CI | Stored in the platform and injected at run time | No credentials in the repo | Leaks if a step prints them | OIDC federation: short-lived cloud tokens, no stored password |
| Security scanning | Scans packages (pip-audit), images (Trivy) and commits for secrets (gitleaks) | Known vulnerabilities are caught before release | False positives need triage | Dependabot; Snyk; Microsoft Defender for Cloud |
| Artifacts | Outputs handed between jobs, like an image or a test report | Build once, use many times | Storage limits and retention rules | Pushing straight to a registry |
| Environments | Dev, staging and prod, each with its own config and approvals | Problems are found before users see them | Staging drifts from prod unless kept equal | A preview environment per PR |
| Promotion | The same image moves from staging to prod, never rebuilt | What was tested is what ships | Images must not bake in environment settings | Rebuilding per environment, which is risky |
| Release strategies | How a new version replaces the old: rolling, blue-green or canary | Limits the damage of a bad release | Needs more infrastructure and monitoring | Recreate: simple, but with downtime |
| Rollback | Redeploy the previous good tag | Fast recovery from a bad release | Database migrations may not reverse cleanly | Roll forward with a fix; switch the feature off with a flag |

Reading a red build: find the first failing step, read its log, reproduce it locally, then fix.

Self-checks:

1. Where does CI end and CD begin in my pipeline?
2. Why run tests on PRs but deploy only from main?
3. Which of my jobs can run at the same time?
4. How can CI log in to Azure without a stored password?
5. Why not rebuild the image for production?
6. Why does staging exist if tests already passed?
7. Why can a database migration make rollback hard?
8. Trade-off: canary or blue-green, and what does each protect against?

Adds: `.github/workflows/ci.yml` (lint, type check, test, scan, build) and `.github/workflows/cd.yml` (push to ACR, deploy).

## Layer 7: cloud and running in production

This layer gets the app live and lets me see what it is doing. Kubernetes is only a preview here: as an associate I would mostly use it, not run it.

**Azure pieces**

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Resource group | A folder for related cloud resources, deleted together | Easy cleanup and cost tracking | Poor grouping makes access control messy | Tags; separate subscriptions per environment |
| Container registry (ACR) | Private image storage close to Azure services | Fast, private pulls using Azure sign-in | A monthly cost even when idle | Docker Hub; GitHub Container Registry; Artifactory |
| Container host | Runs my image without managing servers (Azure Container Apps) | Scaling, HTTPS and versions handled for me | Less control and some platform limits | App Service for simple web apps; AKS for full Kubernetes; Azure Functions for serverless |
| Key Vault | Central, audited storage for secrets | Rotation and access logs in one place | Extra setup and a startup lookup | HashiCorp Vault; AWS Secrets Manager; platform-level secrets |
| Managed identity | The app proves who it is to Azure without a password | No credentials to leak or rotate | Azure-specific and harder to test locally | A service principal with a secret: works anywhere, but is a secret to protect |
| Infrastructure as Code (concept only) | Cloud resources described in files and applied by a tool | Repeatable, reviewable infrastructure | Another language, and state files to manage | Terraform; Bicep; Pulumi; CLI scripts, which the starter uses first |

**Running in production**

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Health checks | Liveness = is it alive; readiness = can it take traffic | The platform restarts the app or holds traffic automatically | A badly written check restarts healthy apps | Startup probes for slow-starting apps |
| Database migrations | Versioned schema changes applied in order (Alembic) | Schema changes are reviewed and repeatable | Destructive changes are hard to reverse | Hand-written SQL scripts; auto-creating tables, fine only for prototypes |
| Structured logs | Logs as JSON with fields like request ID | Searchable and filterable at scale | Harder to read raw in a terminal | Plain text logs |
| Metrics and alerts | Numbers over time, like latency and errors, with alerts on what users feel | Problems are spotted before users report them | Too many alerts cause alert fatigue | SLOs and error budgets to decide what deserves an alert |
| Traces | Follow one request across services | Shows where time goes in a slow request | Setup effort and storage cost | Logs with correlation IDs only |
| Graceful shutdown | Finish in-flight requests before stopping | No dropped requests during deploys | Slower restarts | Client-side retries to absorb dropped requests |

**Kubernetes preview**

| Concept | What | Why | Trade-offs |
| --- | --- | --- | --- |
| Pod | One or more containers running together | The smallest unit Kubernetes schedules | Disposable: local state is lost on restart |
| Deployment | Keeps N copies of a pod running and rolls out updates | Self-healing and zero-downtime updates | Rollout settings need tuning |
| Service | A stable address in front of changing pods | Pods come and go; callers need one address | Another networking layer to debug |
| ConfigMap and Secret | Config and secrets handed to pods | Same image, different config per environment | Secrets are only encoded by default, not encrypted |
| Ingress | Routes outside traffic into services | One entry point with HTTPS and routing rules | Needs an ingress controller installed |

Alternatives to running Kubernetes yourself: Azure Container Apps (Kubernetes underneath, hidden from you), App Service, AWS ECS, and serverless functions. Teams choose Kubernetes when they run many services and need fine control.

Self-checks:

1. How do I tear everything down to stop paying?
2. How does my app read Key Vault with no stored credentials?
3. Why can a live app still be not ready?
4. How do I change a table without losing data or causing downtime?
5. Which three metrics would I watch for an API, and which one deserves an alert?
6. When are logs not enough, so I need traces?
7. Why is a pod treated as disposable?
8. Trade-off: Container Apps, App Service or AKS for one small API, and why?

Adds: a deploy target in Azure, health endpoints, migration setup, logging config.

## Layer 8: the toolchain beyond GitHub

At a company, the repo sits inside a wider set of tools for planning, quality, security, packages, monitoring and incidents. Every company picks different brands, so the concept matters more than the tool name. Large healthcare and banking companies often standardise on enterprise platforms like Azure DevOps or Jenkins rather than GitHub alone.

| Concept | What | Why | Trade-offs | Alternatives |
| --- | --- | --- | --- | --- |
| Work tracking | Epics, stories and tasks on a board, planned in sprints (Jira) | Everyone sees what is in progress and what is next | Process overhead; tickets drift from reality | Azure Boards; Linear; GitHub Issues and Projects |
| Repo and pipeline platforms | Where code lives and pipelines run | Companies standardise on one platform for control and audit | Each has its own YAML syntax and quirks | GitHub with Actions; Azure DevOps Repos and Pipelines; GitLab; Bitbucket; Jenkins |
| Code quality gates | A server that scores every PR for bugs, smells, coverage and duplication, and can block merges (SonarQube) | One quality bar across all teams | Rules can feel noisy or arbitrary | Linters and coverage in CI only; Code Climate |
| Dependency and image security | Continuous scanning of packages and images for known vulnerabilities | Regulated companies must prove what they ship is safe | Alert fatigue from low-risk findings | Snyk; Dependabot; Trivy; Microsoft Defender for Cloud |
| Artifact repositories | Internal mirrors for packages and images (JFrog Artifactory, Azure Artifacts) | Control over what enters the company; reliable installs | One more system that can block a build | Pulling straight from PyPI and Docker Hub, common in startups |
| Observability platforms | Where logs, metrics and traces are stored, searched and graphed | One place to debug production | Licence cost; data volume grows fast | Azure Monitor and Application Insights; Grafana with Prometheus; Datadog; Splunk; the ELK stack |
| OpenTelemetry | A vendor-neutral standard for emitting logs, metrics and traces | Switch monitoring tools without changing app code | More setup than one vendor’s agent | Vendor SDKs, like Datadog’s or Application Insights’ |
| Feature flags | Turn code paths on or off at runtime, without a deploy | Ship code dark and release it later; an instant kill switch | Old flags pile up as tech debt | LaunchDarkly; Azure App Configuration; flags in config files |
| Decision records (ADRs) | Short records of a decision: context, options, choice, consequences | Future readers learn why, not just what | Writing time; they go stale if kept far from the code | Confluence pages; design review meetings |
| Access control | Who can touch what: role-based access, least privilege, separate production access | Limits damage from mistakes and breaches | Slower access requests | Shared admin accounts: fast, and unsafe |
| Incident process | On-call rotations, runbooks and blameless postmortems | Outages get fixed fast and don’t repeat | On-call load on engineers | Paging tools like PagerDuty or Opsgenie |

Self-checks:

1. My new team uses Azure DevOps, not GitHub. What from my pipeline knowledge transfers, and what changes?
2. Why would a healthcare company insist on an artifact repository?
3. Why does OpenTelemetry matter if a company later switches monitoring tools?
4. How do feature flags separate deploying from releasing?
5. What goes in an ADR, and who reads it later?
6. What happens in a blameless postmortem, and why blameless?
7. Trade-off: SonarQube on every PR, or linters in CI only, for a five-person team?

Adds: a free Jira or Azure Boards project tracking this build, `docs/adr/` with the first decision records, security scans in CI, and an optional port of CI to Azure Pipelines.

## Scope map: now, concept only, or on the job

I build only what the starter uses, learn the neighbouring ideas as concepts, and leave the rest for the job. Anything learned too early fades before it is needed; on the job it gets learned once, with a real reason, and it sticks.

| Layer | Build hands-on now | Know as a concept now | Leave for the job |
| --- | --- | --- | --- |
| 1. Foundations | uv, lock file, typed config, Makefile | Poetry, pip-tools, dev containers | The company’s package mirrors and internal project templates |
| 2. Architecture | Layers, interfaces, dependency injection, error handling, logging | Hexagonal architecture, vertical slices, CQRS | Microservice patterns: sagas, event sourcing, service discovery |
| 3. Quality | ruff, mypy, pytest, fakes, pre-commit | Testing trophy, Testcontainers, mutation testing | Load and performance testing at scale |
| 4. Git | Branches, PRs, commits, reviews, branch protection | Trunk-based vs GitFlow, monorepos | The company’s own branching and release process |
| 5. Containers | Dockerfile, multi-stage builds, compose | Distroless images, Podman, BuildKit | Image signing and supply-chain policies |
| 6. CI/CD | GitHub Actions CI and CD, security scans, rollback | Azure Pipelines, GitLab CI, Jenkins, canary and blue-green | Self-hosted runners, shared pipeline templates, release trains |
| 7. Cloud and production | ACR, Container Apps, Key Vault, managed identity, health checks, logs | Kubernetes objects, Infrastructure as Code, traces | Cluster administration, Helm chart authoring, service mesh, private networking, multi-region and disaster recovery |
| 8. Toolchain | A Jira board, ADRs, dependency scanning | SonarQube, Artifactory, feature flags, OpenTelemetry, incident process | Company sign-on and access requests, compliance controls such as HIPAA, on-call rotations |

When a “leave for the job” topic comes up, it goes into `LATER.md` with its trigger: the moment I will actually need it. Typical triggers:

- My team owns its Kubernetes manifests or Helm charts.
- I am asked to change infrastructure, not just deploy to it.
- A service I own gets real traffic and needs performance work.
- I join an on-call rotation or a design review for a new service.

Until a trigger happens, the topic stays parked. That is planning, not falling behind.

## Where this lives and how it grows

The starter repo is the one go-to place for everything: the working template, how it was built, setup outside GitHub, and every approach I have tried. Code and docs live together, change together, and keep their full history in Git. Once the repo exists, its copy of this guide is the master.

**What lives where**

| File or folder | Holds |
| --- | --- |
| `README.md` | What the starter is, with the new-project checklist at the top |
| `docs/setup.md` | Everything outside GitHub: the board, Azure resources, accounts. Names and steps only, never secret values |
| `docs/options.md` | Every approach the starter supports: the default, the alternatives, when to pick each, and whether each is tested |
| `docs/adr/` | Why each default was chosen, and what was tried instead |
| `CHANGELOG.md` | What changed in each version |
| `docs/guide/`, `docs/learning/` | This guide and my learning record. They stay in the starter and are deleted from new projects |

Secrets never go in the repo. They live in Key Vault or a password manager.

**Starting a new project**

1. On GitHub, click “Use this template”.
2. Follow the README checklist: rename the app, create the project’s board and Azure resources from `docs/setup.md`, and fill `.env` from `.env.example`.
3. Pick options from `docs/options.md`, and delete the folders of options the project won’t use.
4. Delete `docs/guide/` and `docs/learning/`.

**Growing by adding, not replacing**

The starter begins with one default for everything. New approaches are added beside it as options, so nothing I learned is thrown away. Alternatives live at three levels:

| Level | How an alternative is added | Example |
| --- | --- | --- |
| Code | A new adapter behind an existing interface, chosen by config | `repositories/mongo.py` beside `repositories/postgres.py`; a second LLM provider client |
| Deploy and CI | A new folder beside the default, with a short README on when to choose it | `deploy/app-service/` beside `deploy/container-apps/`; `ci/azure-pipelines/` beside GitHub Actions |
| Project setup | A question asked when a new project is created, using Copier | “Host: container-apps or app-service?” “Database: postgres or none?” |

The first two levels work from v1. The third is a later upgrade, once the starter has two or more real options worth choosing between at project start. Copier then creates each new project with only the options I pick. Its `copier update` command also pulls later starter improvements into projects already created, which a plain GitHub template cannot do.

Rules for adding an option. The mentor checks every change against them and stops to flag any break, as set out in Instructions for the mentor:

- Add an option only after using it in a real project, never just in case.
- Keep one default. Options are extras, not equals.
- Test every option in CI, or mark it experimental in `docs/options.md`.
- Give each new option an ADR and a `CHANGELOG.md` line. A new option is a minor version, like `v1.1.0`; changing a default is a major version, like `v2.0.0`.
- For a different kind of project, such as an ML training pipeline or a frontend, start a second starter (`starter-ml`) instead of stretching this one.

The trade-off: every option is more code to maintain and more combinations to test. Three choices with two options each already make eight combinations. A few tested options beat many untested ones.

## Build order

The mentor runs these steps in order, one per session, using the loop in Instructions for the mentor. “I write” marks files I draft myself first. The mentor may write everything else, then walks me through it.

Each step’s concepts and self-check questions are in the layer it names.

The steps, in order:

- [ ] **Step 0: Tools and board ready** (Layer 8). Install Git, Python 3.12, uv, Docker Desktop, VS Code, the GitHub CLI and the Azure CLI. Create an empty GitHub repo. I write: a free Jira or Azure Boards project with this build order as one epic and a story per step.

  Done when each tool prints its version, I can say in one line what each is for, and the board shows Step 0 in progress.
- [ ] **Step 1: Repo, Git and docs skeleton** (Layer 4). I write: the PR template and the README outline. Provided: `.gitignore`, `CHANGELOG.md`, the `docs/` folders. Move this guide into `docs/guide/` and start `docs/learning/`. Turn on branch protection for main.

  Done when a test change lands through a PR, and a direct push to main is blocked.
- [ ] **Step 2: Foundations** (Layer 1). I write: `.env.example`. Provided: `pyproject.toml`, typed settings in `app/core/config.py`, and the `Makefile`.

  Done when a fresh clone runs with `make install` and `make run`, and nothing else.
- [ ] **Step 3: Architecture skeleton** (Layer 2). I write: the repository interface, the `notes` service, and ADR 0001 on why the code is layered. Provided: routes, an in-memory repository, error handling and logging setup, with the repository chosen by config so more adapters can be added later. Postgres arrives in Step 5.

  Done when the API works end to end and I can trace one request through route, service and repository.
- [ ] **Step 4: Quality gates** (Layer 3). I write: unit tests for the `notes` service, using a fake repository. Provided: tool settings, pre-commit config and the integration test setup.

  Done when `make check` runs format, lint, types and tests, and a badly formatted commit is blocked.
- [ ] **Step 5: Containers and the database** (Layers 5 and 7). I write: the `Dockerfile`, from scratch. Provided: `docker-compose.yml`, the Postgres repository adapter and the first Alembic migration.

  Done when `docker compose up` runs the API and Postgres on a clean machine, data survives a restart, and I can explain every Dockerfile line.
- [ ] **Step 6: CI with security scans** (Layers 6 and 8). I write: `.github/workflows/ci.yml`, from the docs. Provided: the scan jobs for pip-audit, Trivy and gitleaks, and reviews my workflow.

  Done when every PR shows checks, a known-vulnerable package fails the scan, and I have broken the pipeline three times on purpose and fixed it from the logs.
- [ ] **Step 6b, optional: the same CI on Azure Pipelines** (Layer 8). I write: `ci/azure-pipelines/azure-pipelines.yml` doing the same checks, using a free Azure DevOps organisation. It becomes the starter’s first option.

  Done when both pipelines pass, and I can map each GitHub Actions term to its Azure Pipelines equivalent.
- [ ] **Step 7: CD and Azure** (Layers 6 and 7). Provided: `cd.yml` and the Azure setup scripts in `deploy/container-apps/`, explained one by one and run only after I approve each. CI signs in to Azure through OIDC, with no stored password. I write: the Azure part of `docs/setup.md`, and how deploys and rollbacks work.

  Done when a merge to main deploys by itself, secrets come from Key Vault, and I can roll back to the previous image tag.
- [ ] **Step 8: Production basics** (Layer 7). Provided: health endpoints, structured JSON logs and graceful shutdown. I write: a short runbook in the README for checking health, finding a failed request and rolling back.

  Done when I can find why a request failed using only the logs.
- [ ] **Step 9: Write it down and freeze v1** (Layers 4 and 8). I write: the README with the new-project checklist, the rest of `docs/setup.md`, `docs/options.md` with each default and the alternatives from the layer tables, the conventions in `CONTRIBUTING.md`, and ADR 0002 on the deployment choice. The options rules are copied into `CONTRIBUTING.md` too. The mentor reviews them for gaps, then quizzes me on every “concept only” item in the scope map. Tag `v1.0.0`, mark the repo as a GitHub template, and tear down Azure resources I no longer need.

  Done when I create a throwaway project from the template using only the README checklist, and it works within minutes.
- [ ] **Step 10: The real test.** On the next project, I write the Dockerfile and CI from memory and docs first, then compare with the template. If the project needs a different approach, I add it to the starter as an option, following the rules in Where this lives and how it grows.

  Done when the gap is small. Whatever is missing becomes my next study list, and every lesson goes back into the starter.
- [ ] **Step 11, later: convert to Copier.** Start only when the starter has two or more real options worth choosing at project start. Provided: `copier.yml` with one question per option, and CI that creates and tests a project for each choice.

  Done when `copier copy` creates a working project for every choice, and `copier update` brings a starter change into an existing project.

Kubernetes, Infrastructure as Code and the other concept-only items stay unbuilt for now: Step 9 checks them by quiz. Deploying to a local Kubernetes cluster is a later project, started when a trigger in `LATER.md` calls for it.

## Changes from the plan

Every choice that departs from the plan above, newest last. The plan text stays as written, so this table shows how far we have moved and why. A row is added whenever a decision changes the plan.

| # | Date | Step | Plan said | We chose | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | 2026-12-20 | 0 | A folder called `my-starter` | `StarterPack` | It already existed; the name doesn't affect the build |
| 2 | 2026-12-20 | 0 | Fixed stack, including paid Azure services | Free tools first; paid and enterprise tools added later as options | Learn at no cost; the options rules already allow adding alternatives later |
| 3 | 2026-12-20 | 0 | Repo visibility not stated | Public | Unlimited free Actions minutes, free `ghcr.io`, free CodeQL and secret scanning; the repo never holds secrets anyway |
| 4 | 2026-12-20 | 0 | Jira or Azure Boards | GitHub Issues + Projects; Jira is a possible later option | Free, next to the code, and issues link to PRs natively (`Closes #N`). Cost: less practice with Jira itself |
| 5 | 2026-12-20 | 0 | Azure Container Registry | GitHub Container Registry (`ghcr.io`) | Free for public repos; ACR costs about $5 a month even when idle |
| 6 | 2026-12-20 | 0 | Install the Azure CLI in Step 0 | Install it in Step 7 | Nothing needs it before deployment |
| 7 | 2026-12-20 | 0 | Deploy to Container Apps with Key Vault | Choose the target in Step 7 by comparing free options | An Azure account needs a card; the choice is easier with the app built |
| 8 | 2026-12-20 | 0 | Teach every concept in the step's layer table | Teach only the concepts the step builds; the rest in the step that uses them | Concepts stick better next to their hands-on work (most of Layer 8 belongs to Steps 3, 6 and 9) |
| 9 | 2026-12-20 | 0 | No issue template | An issue form in `.github/ISSUE_TEMPLATE/`, written by me in Step 1 next to the PR template | Standard on public repos; projects made from the template inherit it |
| 10 | 2026-12-20 | 0 | Personal working files committed | Personal working files stay local through `.git/info/exclude` | The repo holds only what every project needs |
| 11 | 2026-12-20 | 0 | The guide is committed exactly as written | The original stays local; this edited copy is committed | Personal notes stay out of the repo. Cost: the copy is re-synced after every change |
| 12 | 2026-12-20 | 1 | Branch protection set by hand in the GitHub UI | The ruleset and merge settings are kept as JSON in `.github/` and applied with `gh api` | "Use this template" doesn't copy rulesets or settings; with files, every new project gets the same protection with two commands |
| 13 | 2026-12-20 | 1 | Conventions in a tool-specific file | Public conventions in `CONTRIBUTING.md` | GitHub's standard place for repo conventions |
| 14 | 2026-12-21 | 1 | I write my notes in `NOTES.md`; they get checked | The mentor writes them as one-row shorthand tables per layer; I review them | Least wording while staying readable. Cost: less recall practice from writing them myself |
