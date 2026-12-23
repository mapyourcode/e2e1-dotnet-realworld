---
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources: []
---

# e2e1-dotnet-realworld: index for AI coding tools

The `context/` folder describes e2e1-dotnet-realworld as read from its code on 2026-12-23 by parsers (engine 0.1.0). Every statement cites a file and line in the repository; what could not be read is listed as not determined, never guessed. Use this folder as the map, then confirm in the cited lines: it is not the code, and the code may have moved on since `generated_at`.

## In numbers

2 code units (2 C#); 1 of them exposes 19 endpoints (19 HTTP). 1 data store with 7 tables; 3 columns look like personal data and 2 columns hold credentials. Built and deployed with 3 CI pipelines, 1 compose service, 1 container image. 0 call paths between units; no outside system found. 16 business rules found in the code (to confirm) and 7 glossary terms. 0 screens.

## Which file answers which question

Open the matching file, or search inside `context/`, before searching the whole codebase. Each lists every item it covers with its source.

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

A machine-readable twin (`.json`) sits beside each file; `context/_meta/system.json` carries the evidence for every statement on the overview page, [`context/SYSTEM.md`](SYSTEM.md) (one page, with a map and the main areas).

## Working notes per service

Before changing code in one of these folders, open its notes: conventions, how to test, commands, the data it owns, who it calls and the rules it enforces.

| Service | Code in | Notes |
|---|---|---|
| Conduit | `src/Conduit` | [`context/services/conduit/CLAUDE.md`](services/conduit/CLAUDE.md) |

## Before you rely on it

- 2 places in the code were seen but not read; nothing was guessed. They are listed under "Not determined" in `SYSTEM.md` and in full in `_meta/coverage.json`.

## Rules

- Cite the pack's own sources (`file:line`) when you use a fact from it, and check the line.
- "to confirm", "likely", "only if ...", "on error only" and "not traced" mean exactly that: the code was read, not judged. Do not turn them into certainties.
- Column names tagged as personal data or credentials (`context/data/pii.md`) are listed by name; never copy a value from the database into code, tests, fixtures or logs.
- Do not edit files under `context/`: they are generated and replaced on the next run. Report a wrong fact instead of patching the page.

For people: [`context/README.md`](README.md). Tool setup: [`context/GUIDE.md`](GUIDE.md).
