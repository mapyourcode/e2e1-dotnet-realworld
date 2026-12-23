---
layer: infra
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: high
sources:
- .github/workflows/dotnetcore.yml
- .github/workflows/realworld-api-tests.yml
- .github/workflows/spec-freshness.yml
- Dockerfile
- docker-compose.yml
---

# Runbook

How this repository is built, tested, run and deployed, taken from its own scripts, Makefiles, container files and CI pipelines. Commands are quoted as written. Commands marked *derived* were put together from a file's location (for example `docker build -f <Dockerfile>`), not copied.

## Get started (6 commands)

From a fresh clone, in order. Each is a command this repository declares itself; a step it does not declare is left out.

| Step | Command | Source |
|---|---|---|
| Build (Makefile) | `make build` | Makefile:18 |
| Run (Makefile) | `make run` | Makefile:20 |
| Install | `dotnet restore Conduit.slnx --locked-mode` | readme.md:73 |
| Build | `dotnet run --project build/build.csproj` | readme.md:67 |
| Run | `make run-local` | readme.md:38 |
| Test | `dotnet run --project build/build.csproj -- test` | readme.md:55 |

## Every command

Grouped by what each one does.

### Install dependencies (7)

| Command | Where | Source |
|---|---|---|
| `dotnet restore Conduit.slnx --locked-mode` | CI job `bruno` in .github/workflows/realworld-api-tests.yml | .github/workflows/realworld-api-tests.yml:44 |
| `dotnet restore Conduit.slnx --locked-mode` | CI job `build` in .github/workflows/dotnetcore.yml | .github/workflows/dotnetcore.yml:18 |
| `dotnet restore Conduit.slnx --locked-mode` | CI job `hurl-upstream-canary` in .github/workflows/realworld-api-tests.yml | .github/workflows/realworld-api-tests.yml:65 |
| `bash scripts/install-hurl.sh` | CI job `hurl-upstream-canary` in .github/workflows/realworld-api-tests.yml, step "Install Hurl" | .github/workflows/realworld-api-tests.yml:67 |
| `dotnet restore Conduit.slnx --locked-mode` | CI job `hurl` in .github/workflows/realworld-api-tests.yml | .github/workflows/realworld-api-tests.yml:27 |
| `bash scripts/install-hurl.sh` | CI job `hurl` in .github/workflows/realworld-api-tests.yml, step "Install Hurl" | .github/workflows/realworld-api-tests.yml:29 |
| `dotnet restore Conduit.slnx --locked-mode` | readme.md code block | readme.md:73 |

### Build (5)

| Command | Where | Source |
|---|---|---|
| `dotnet run --project build/build.csproj` | AGENTS.md code block | AGENTS.md:37 |
| `make build` | Makefile target `build` in Makefile | Makefile:18 |
| `docker build -f Dockerfile .` *(derived)* | container image Dockerfile | Dockerfile:10 |
| `dotnet run --project build/build.csproj` | readme.md code block | readme.md:67 |
| `make build` | readme.md code block | readme.md:87 |

### Test (10)

| Command | Where | Source |
|---|---|---|
| `dotnet run --project build/build.csproj -- test` | AGENTS.md code block | AGENTS.md:25 |
| `make test-hurl-with-managed-server` | AGENTS.md code block | AGENTS.md:46 |
| `make test-bruno-with-managed-server` | AGENTS.md code block | AGENTS.md:47 |
| `git submodule update --remote realworld` | CI job `hurl-upstream-canary` in .github/workflows/realworld-api-tests.yml, step "Update spec to upstream HEAD" | .github/workflows/realworld-api-tests.yml:61 |
| `make test-bruno-with-managed-server` | Makefile target `test-bruno-with-managed-server` in Makefile | Makefile:41 |
| `make test-bruno` | Makefile target `test-bruno` in Makefile | Makefile:34 |
| `make test-hurl-with-managed-server` | Makefile target `test-hurl-with-managed-server` in Makefile | Makefile:38 |
| `make test-hurl` | Makefile target `test-hurl` in Makefile | Makefile:31 |
| `dotnet run --project build/build.csproj -- test` | readme.md code block | readme.md:55 |
| `dotnet run --project build/build.csproj -- test` | readme.md code block | readme.md:130 |

### Lint and check (4)

| Command | Where | Source |
|---|---|---|
| `dotnet run --project build/build.csproj -- format` | AGENTS.md code block | AGENTS.md:31 |
| `dotnet run --project build/build.csproj --no-restore -- --check-format` | CI job `build` in .github/workflows/dotnetcore.yml | .github/workflows/dotnetcore.yml:19 |
| `dotnet run --project build/build.csproj -- format` | readme.md code block | readme.md:61 |
| `dotnet run --project build/build.csproj --no-restore -- --check-format` | readme.md code block | readme.md:74 |

### Run (11)

| Command | Where | Source |
|---|---|---|
| `make test-bruno-with-managed-server` | CI job `bruno` in .github/workflows/realworld-api-tests.yml, step "Run Bruno tests" | .github/workflows/realworld-api-tests.yml:47 |
| `make test-hurl-with-managed-server` | CI job `hurl-upstream-canary` in .github/workflows/realworld-api-tests.yml, step "Run Hurl tests" | .github/workflows/realworld-api-tests.yml:69 |
| `make test-hurl-with-managed-server` | CI job `hurl` in .github/workflows/realworld-api-tests.yml, step "Run Hurl tests" | .github/workflows/realworld-api-tests.yml:31 |
| `make run-local` | Makefile target `run-local` in Makefile | Makefile:27 |
| `make run` | Makefile target `run` in Makefile | Makefile:20 |
| `docker compose up` *(derived)* | compose file docker-compose.yml | docker-compose.yml:2 |
| `["dotnet", "Conduit.dll"]` | container start command in Dockerfile | Dockerfile:20 |
| `make run-local` | readme.md code block | readme.md:38 |
| `make run` | readme.md code block | readme.md:88 |
| `make run-local` | readme.md code block | readme.md:175 |
| `make run-local` | readme.md code block | readme.md:183 |

### Other commands (2)

| Command | Where | Source |
|---|---|---|
| `make submodule` | AGENTS.md code block | AGENTS.md:45 |
| `make submodule` | Makefile target `submodule` in Makefile | Makefile:24 |

Grouping into install / build / test / lint / run / deploy is by the words in each script or step name, so a command can sit in a neighbouring group.
