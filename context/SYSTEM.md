---
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources:
- build/build.csproj
- src/Conduit/Conduit.csproj
- src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs
---

# e2e1-dotnet-realworld: system on a page

## What this software is

> ASP.NET Core codebase containing real world examples (CRUD, auth, advanced patterns, etc.) that adheres to the RealWorld spec and API.
>
> *From readme.md:3, the project's own README.*

## In numbers

2 code units (2 C#); 1 of them exposes 19 endpoints (19 HTTP). 1 data store with 7 tables; 3 columns look like personal data and 2 columns hold credentials. Built and deployed with 3 CI pipelines, 1 compose service, 1 container image. 0 call paths between units; no outside system found. 16 business rules found in the code (to confirm) and 7 glossary terms. 0 screens.

Every statement here cites the file and line it comes from (`_meta/system.json` has the full evidence). Details are in the layer files linked below.

## Where to look in this pack

Each file below lists every item it covers, with the file and line in the code it was read from. Open the matching file, or search inside `context/`, before searching the whole codebase; then confirm in the cited lines.

| Question | File | Lists |
|---|---|---|
| The table's definition and the code named after it (model, serializers, presenters) | [`context/data/schema.md`](data/schema.md) | 7 tables |
| Endpoints and routes: what exists, which file handles a request | [`context/services/index.md`](services/index.md) | 19 endpoints |
| Code units, services and workers; what each depends on | [`context/services/index.md`](services/index.md) | 2 code units |
| Personal data and credentials: which columns hold them | [`context/data/pii.md`](data/pii.md) | 3 personal-data columns |
| Outside systems, calls between services, events and who publishes or listens | [`context/integration/interfaces.md`](integration/interfaces.md) | 0 outside systems |
| AI providers and models the code calls, where prompts are built, guardrails found | [`context/ai-usage.md`](ai-usage.md) | every one found |
| Install, build, test, run and deploy commands | [`context/infra/runbook.md`](infra/runbook.md) | every one found |
| Environments, container images, pipelines and setting names | [`context/infra/environments.md`](infra/environments.md) | every one found |
| Screens people use, and the file that declares each | [`context/experience/screens.md`](experience/screens.md) | 0 screens |
| Rules the code enforces, and domain terms | [`context/business/rules.md`](business/rules.md) | 16 rules |
| What the team's own notes (CLAUDE.md, AGENTS.md, README, docs) say that the code does not, and the reverse | [`context/notes-check.md`](notes-check.md) | every one found |

## Main areas

Endpoints grouped by the first part of their address; every endpoint is listed under its area in [services/index.md](services/index.md).

| Service | Area | Endpoints |
|---|---|---|
| Conduit | articles | 11 |
| Conduit | profiles | 3 |
| Conduit | user | 2 |
| Conduit | users | 2 |
| Conduit | tags | 1 |

## Map

```mermaid
flowchart LR
  subgraph n_lang_C_["C#"]
    n_unit_Conduit_src_Conduit["Conduit<br/>19 endpoints"]
  end
  n_store_SqlServerConduitContext__src_Conduit_Infrastructure_Migrations_[("SqlServerConduitContext (src/Conduit/Infrastructure/Migrations)<br/>sqlserver / sqlite · 7 tables")]
  n_unit_Conduit_src_Conduit -. schema .-> n_store_SqlServerConduitContext__src_Conduit_Infrastructure_Migrations_
```

Boxes are services (with their endpoint count) and packages that define a data store or take part in a call; cylinders are data stores. A solid arrow is a call from one unit to another (label: protocol, when known); a dotted arrow means the store's schema file sits inside that unit's folder. Outside systems are listed in [integration/interfaces.md](integration/interfaces.md).

## Layers

| Layer | Status | Confidence | Not determined | Files |
|---|---|---|---|---|
| business | read | medium | 0 | [business/glossary.md](business/glossary.md), [business/rules.md](business/rules.md) |
| experience | read | low | 0 | [experience/components.md](experience/components.md), [experience/screens.md](experience/screens.md) |
| services | read | high | 0 | [services/index.md](services/index.md) |
| data | read | medium | 2 | [data/pii.md](data/pii.md), [data/schema.md](data/schema.md) |
| integration | read | low | 0 | [integration/dependency-map.md](integration/dependency-map.md), [integration/interfaces.md](integration/interfaces.md) |
| infra | read | high | 0 | [infra/environments.md](infra/environments.md), [infra/runbook.md](infra/runbook.md) |

## Services

| Service | Path | Language | Frameworks | Endpoints | Source |
|---|---|---|---|---|---|
| Conduit | `src/Conduit` | C# | aspnetcore | 19 | src/Conduit/Conduit.csproj:1 |

1 other unit expose no endpoints (libraries, workers, tools); see [services/index.md](services/index.md).

## Data

| Store | Database | Tables | Personal-data fields | Defined in | Source |
|---|---|---|---|---|---|
| SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | sqlserver / sqlite | 7 | 3 | Conduit | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:13 |

Personal data by kind: contact 1, identifier 2. Tagged from column names only; see [data/pii.md](data/pii.md).

Data is also kept outside these tables, in files on the volume `conduit-data` a container of the app mounts: what is stored there has no schema in the code and is not listed here; see [integration/interfaces.md](integration/interfaces.md).

## How the parts connect

Libraries each unit builds on, the data it uses and how it runs, joined across layers. "(likely)" marks a link inferred from a shared name rather than proven by a reference; every link and its source is in [_meta/links.json](_meta/links.json).

| Unit | Depends on | Data it uses | Runs as |
|---|---|---|---|
| Conduit | - | SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | - |

## Calls and outside systems

No call from one unit to another was found.

Which unit uses which outside system, and events and topics: [integration/interfaces.md](integration/interfaces.md); as a diagram: [integration/dependency-map.md](integration/dependency-map.md).

## Screens

No screen was found.

## Build and deploy

| What | How many |
|---|---|
| CI pipeline | 3 |
| compose service | 1 |
| container image | 1 |

No environment is named in the build and deploy files.

Details: [infra/environments.md](infra/environments.md). How to build, test, run and deploy (39 commands): [infra/runbook.md](infra/runbook.md).

## Not determined

Seen in the code but not read by this version; nothing was guessed. data: 2. The first few:

- data: src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs: a second snapshot of the SqliteConduitContext model for sqlite (the same tables and entity types); read as the same database, not as a second one (src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:12)
- data: EF Core contexts found in 1 file; this version does not read them yet (src/Conduit/Infrastructure/ConduitContext.cs:16)
