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

# Environments and deployment

Read from build, deploy and CI files: 3 CI/CD pipelines, 1 compose service, 1 container image. Every row cites its file and line; values of settings and secrets are never copied, only their names.

## Named environments

No environment is named in the files read (no deployment environments, per-environment settings or variable files).

## Container images (1)

| Name | Details | Source |
|---|---|---|
| `Dockerfile` | final stage from `mcr.microsoft.com/dotnet/aspnet:10.0.14`, 2 stages; exposes 8080 | Dockerfile:10 |

## Compose services (1)

| Name | Details | Source |
|---|---|---|
| `docker-compose.yml#conduit` | built from `.`; ports 8080:8080 | docker-compose.yml:2 |

## CI/CD pipelines (3)

| Name | Details | Source |
|---|---|---|
| `.github/workflows/dotnetcore.yml` | github-actions: "Build and Test"; on push, pull_request; jobs build | .github/workflows/dotnetcore.yml:1 |
| `.github/workflows/realworld-api-tests.yml` | github-actions: "RealWorld API Tests"; on push, pull_request, schedule, workflow_dispatch; jobs hurl, bruno, hurl-upstream-canary | .github/workflows/realworld-api-tests.yml:1 |
| `.github/workflows/spec-freshness.yml` | github-actions: "Spec freshness"; on schedule, workflow_dispatch; jobs check | .github/workflows/spec-freshness.yml:1 |

## Settings read from the environment (3)

Names only. Where they are set is listed so you know where to change them.

| Name | Set or read in | Source |
|---|---|---|
| `ConnectionStrings__Conduit` | Dockerfile (ENV); docker-compose.yml service conduit | Dockerfile:16 (+1) |
| `Database__Provider` | Dockerfile (ENV); docker-compose.yml service conduit | Dockerfile:15 (+1) |
| `Jwt__SigningKey` | docker-compose.yml service conduit | docker-compose.yml:5 |

## Not determined

Nothing was left undetermined.
