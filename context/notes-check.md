---
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources:
- AGENTS.md
- readme.md
- docs/database-migrations.md
---

# Your notes vs your code

3 notes files read (1 AI instruction file, 1 README-type file, 1 file under docs/): 60 claims about endpoints, paths, tables, outside systems, commands, folders and files, each a token the notes wrote as code. How: each claim is compared with the pack's own inventory by name and path, a parameter on either side matching anything, a relative endpoint path by its tail; nothing is inferred and no model is called. The full lists are in `notes-check.json`.

## In short

| What the code has | In the code | Mentioned in the notes |
|---|---|---|
| Endpoints | 19 | 0 |
| Tables | 7 | 2 (docs/ 2) |
| Places personal data is stored | 1 | 1 (docs/ 1) |
| Outside systems | 0 | 0 |
| Commands | 15 | 11 (AI files 5, README 11) |

**AGENTS.md mentions 0 of 19 endpoints and 0 of 1 places personal data is stored.** In the notes, no longer in the code: 0 claims. Named in the notes, not matched to an item of this map, to confirm: 15 claims.

## Which notes file mentions what

AI instruction files and READMEs first; a docs/ file only when it mentions something.

| File | Kind | Endpoints | Tables | Personal data | Outside systems | Commands |
|---|---|---|---|---|---|---|
| AGENTS.md | AI instruction file | 0 | 0 | 0 | 0 | 5 |
| readme.md | README-type | 0 | 0 | 0 | 0 | 11 |
| docs/database-migrations.md | docs/ | 0 | 2 | 1 | 0 | 0 |

## In the notes, no longer in the code

Nothing in the AI instruction files and READMEs: every endpoint they write with its method matches a route, and every folder or file path they name is in the repository or placed elsewhere by the notes themselves. docs/ pages are not checked this way (they often describe plans or other products); what they name and the map does not list is under "to confirm".

## What the notes do not mention

Not listed on this page: the page shows what the notes name and where, each checked against the code, and what they name that no longer matches. A list of what they never mention would hold only as far as this reading goes (prose is not read), so it is kept in `notes-check.json` (`not_in_notes`) as a starting point for a person, not as a finding.

## Named in the notes, not matched to an item of this map

Not a finding that the code lacks them: each names something the map does not list as one of its items (endpoints, tables, outside systems, run steps), so a person should confirm it. Typically a bare or partial path, a driver used only in tests, an install or tooling command, an endpoint or path named under docs/ (often another product's API, a plan, an archived report), a file name or placeholder the repository does not have. By category: commands 9, endpoints 6.

| Kind | As written | Where |
|---|---|---|
| path | `/swagger` | AGENTS.md:40 |
| command | `make run-local LOCAL_DB=/path/to/conduit.db` | readme.md:45 |
| endpoint | `/api` | readme.md:48 |
| endpoint | `/swagger` | readme.md:48 |
| command | `docker compose build` | readme.md:114 |
| path | `/swagger` | readme.md:117 |
| path | `/data` | readme.md:119 |
| command | `make test-hurl-with-managed-server API_URL=http://localhost:5098` | readme.md:153 |
| path | `/data/realworld.db` | readme.md:167 |
| command | `dotnet tool restore` | docs/database-migrations.md:27 |
| command | `dotnet ef migrations script --context SqliteConduitContext --project src/Conduit --output /path/to/sqlite.sql` | docs/database-migrations.md:28 |
| command | `dotnet ef migrations script --idempotent --context SqlServerConduitContext --project src/Conduit --output /path/to/sqlserver.sql` | docs/database-migrations.md:29 |
| command | `dotnet ef database update` | docs/database-migrations.md:35 |
| command | `dotnet ef migrations add ChangeName --context SqliteConduitContext --project src/Conduit --output-dir Infrastructure/Migrations/Sqlite` | docs/database-migrations.md:103 |
| command | `dotnet ef migrations add ChangeName --context SqlServerConduitContext --project src/Conduit --output-dir Infrastructure/Migrations/SqlServer` | docs/database-migrations.md:104 |
