---
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources: []
---

# Start here: the MapYourCode map of e2e1-dotnet-realworld

This folder describes e2e1-dotnet-realworld as its code was on 2026-12-23, read by parsers (engine 0.1.0). Every statement cites a file and line in the repository; anything that could not be read is listed as not determined rather than guessed. No data values, secrets or personal data are copied, only the names of columns and settings.

## What the software is

> ASP.NET Core codebase containing real world examples (CRUD, auth, advanced patterns, etc.) that adheres to the RealWorld spec and API.
>
> *From readme.md:3, the project's own README.*

## In four numbers

**19 endpoints** · **7 tables** · **3 personal-data columns** · **0 outside systems**

The full count, layer by layer, is in [SYSTEM.md](SYSTEM.md) under "In numbers".

## Points to review first

- **Personal data is stored** (3). 3 fields in 1 table have names that say they hold personal data. Check who can read them, how long they are kept, and that they are covered by your privacy notice. Details: [data/pii.md](data/pii.md).
- **Fields named like passwords, tokens or keys** (2). 2 fields have names that suggest a password, token or key. Check that real secrets are hashed or encrypted. Details: [data/pii.md](data/pii.md).
- **Your notes cover part of the code** (19). AGENTS.md mentions 0 of 19 endpoints and 0 of 1 places personal data is stored, each mention checked against the code; no line of the AI instruction files or READMEs was found stale. Details: [notes-check.md](notes-check.md).
- **Some things could not be determined** (2). 2 places in the code were seen but not understood well enough to state a fact; they are listed under "Not determined" in SYSTEM.md, never guessed. Details: [_meta/coverage.json](_meta/coverage.json).
- **Judgement calls to confirm** (1). 1 judgement call the review could not settle from the code alone (data stores 1); each names the map file it is about and the code line it rests on. None of them changes a fact the map states. Details: [to-confirm.md](to-confirm.md).

## Where to read

| To ... | Open |
|---|---|
| see the whole system on one page, with a map and the main areas | [SYSTEM.md](SYSTEM.md) |
| know which columns hold personal data or credentials (the start of a privacy record) | [data/pii.md](data/pii.md) |
| get the code running: install, build, test, run and deploy, as the repository does it | [infra/runbook.md](infra/runbook.md) |
| see which outside systems it depends on and how its parts call each other | [integration/interfaces.md](integration/interfaces.md) |
| check the rules the code enforces against what the business intends | [business/rules.md](business/rules.md) |
| see the screens people use, by app and area | [experience/screens.md](experience/screens.md) |
| see which AI providers and models the code calls, where prompts are built, what guardrails exist | [ai-usage.md](ai-usage.md) |
| check your own notes against the code: what they mention, what is stale | [notes-check.md](notes-check.md) |
| point Claude Code, GitHub Copilot or Cursor at this pack | [GUIDE.md](GUIDE.md) |
| read the working notes of one service (conventions, tests, data, calls) | `services/<service>/CLAUDE.md` (1 service) |
| see what an AI coding tool is told to read first | [AGENTS.md](AGENTS.md) |

## How to read it

- A `file:line` after a statement is where it was read from; open that line to check it.
- "To confirm" marks a rule the code enforces: only you can say whether it is what the business intends. "Likely" marks a link inferred from a shared name rather than a reference.
- Personal data is tagged from column names only (a column called `email` is tagged; what is in it is never read); a free-text or JSON column is tagged only when its name or table says it holds a message, a form's answers, a file's contents or a person's details, and the pack says so.
- The pack describes the code as it was at `generated_at`; generate it again when the code changes.

## Every file in the pack

| File | What it is |
|---|---|
| [AGENTS.md](AGENTS.md) | start here, for AI coding tools: which file answers which question, in under a page |
| [GUIDE.md](GUIDE.md) | how to point Claude Code, GitHub Copilot and Cursor at this pack |
| [README.md](README.md) | start here, for people: what the software is, points to review, where to read for what |
| [SYSTEM.md](SYSTEM.md) | the system on one page, with a map |
| [_meta/coverage.json](_meta/coverage.json) | what each layer read, how sure it is, and what it could not determine |
| [_meta/links.json](_meta/links.json) | links across layers (depends on, data used, runs as), each with its source |
| [_meta/system.json](_meta/system.json) | machine-readable twin of SYSTEM.md, with evidence for every statement |
| [ai-usage.json](ai-usage.json) | machine-readable twin of ai-usage.md |
| [ai-usage.md](ai-usage.md) | AI usage: providers and models called, each call site, where prompts are built (never their text), guardrails found, endpoints that reach each call, what is left to confirm |
| [also-found.json](also-found.json) | - |
| [also-found.md](also-found.md) | - |
| [business/glossary.md](business/glossary.md) | domain terms, where each is defined, and its meaning when the code gives one |
| [business/index.json](business/index.json) | machine-readable twin of business/rules.md and business/glossary.md |
| [business/rules.md](business/rules.md) | rules the code enforces (to confirm), and documents that describe the business |
| [data/index.json](data/index.json) | machine-readable twin of data/schema.md and data/pii.md |
| [data/pii.md](data/pii.md) | columns that look like personal data or credentials, and the rule that tagged each |
| [data/schema.md](data/schema.md) | tables, columns and relationships |
| [experience/components.md](experience/components.md) | shared UI components, a table per folder, by app |
| [experience/index.json](experience/index.json) | machine-readable twin of experience/screens.md and experience/components.md |
| [experience/screens.md](experience/screens.md) | the screens people use, by app and area, with the file that declares each |
| [infra/environments.md](infra/environments.md) | named environments, container images, pipelines, deploy files and setting names |
| [infra/index.json](infra/index.json) | machine-readable twin of infra/environments.md and infra/runbook.md |
| [infra/runbook.md](infra/runbook.md) | how the repository builds, tests, runs and deploys, from its own scripts and pipelines |
| [integration/dependency-map.md](integration/dependency-map.md) | the same as a diagram |
| [integration/index.json](integration/index.json) | machine-readable twin of integration/interfaces.md |
| [integration/interfaces.md](integration/interfaces.md) | calls between units, outside systems used, events and topics |
| [libraries.json](libraries.json) | machine-readable twin of libraries.md |
| [libraries.md](libraries.md) | the libraries the lockfiles pin, each with its licence and any advisory for that version |
| [notes-check.json](notes-check.json) | machine-readable twin of notes-check.md |
| [notes-check.md](notes-check.md) | your notes vs your code: what CLAUDE.md, AGENTS.md, README and docs mention of the inventory, what is no longer in the code |
| [services/conduit/CLAUDE.md](services/conduit/CLAUDE.md) | working notes for AI tools about one service: conventions, tests, calls, data, rules |
| [services/conduit/notes.json](services/conduit/notes.json) | machine-readable twin of that service's CLAUDE.md |
| [services/index.json](services/index.json) | machine-readable twin of services/index.md |
| [services/index.md](services/index.md) | every code unit and every endpoint, with the file and line it was read from |
| [to-confirm.json](to-confirm.json) | - |
| [to-confirm.md](to-confirm.md) | - |

---

Made by MapYourCode · mapyourcode.com

## Also found

[21 items the other pages don't list](also-found.md), each with its line of code.
