---
layer: business
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources:
- src/Conduit/Features/Articles/Create.cs
- src/Conduit/Features/Articles/Delete.cs
- src/Conduit/Features/Articles/Details.cs
- src/Conduit/Features/Comments/Delete.cs
- src/Conduit/Features/Favorites/Add.cs
- src/Conduit/Features/Favorites/Delete.cs
- src/Conduit/Features/Followers/Add.cs
- src/Conduit/Features/Followers/Delete.cs
- src/Conduit/Features/Profiles/Details.cs
- src/Conduit/Features/Users/Create.cs
- src/Conduit/Features/Users/Details.cs
- src/Conduit/Features/Users/Edit.cs
- src/Conduit/Features/Users/Login.cs
---

# Business rules

16 rules found in the code. Each is written from what the code says and cites the line that enforces it. They are listed **to confirm**: the code shows what is enforced, not whether it is what the business intends, so a person should confirm or correct each one.

## Required fields and limits (16)

Checks applied to data coming in (forms, API requests, commands).

| Applies to | Field | Rule | Message | Source |
|---|---|---|---|---|
| ArticleData | `Title` | required | Constants.BLANK | src/Conduit/Features/Articles/Create.cs:32 |
| ArticleData | `Description` | required | Constants.BLANK | src/Conduit/Features/Articles/Create.cs:33 |
| ArticleData | `Body` | required | Constants.BLANK | src/Conduit/Features/Articles/Create.cs:34 |
| Command | `Article` | required | - | src/Conduit/Features/Articles/Create.cs:43 |
| Command | `Slug` | required; required | - | src/Conduit/Features/Articles/Delete.cs:18 |
| Command | `Slug` | required; required | - | src/Conduit/Features/Comments/Delete.cs:19 |
| Command | `Slug` | required; required | - | src/Conduit/Features/Favorites/Add.cs:20 |
| Command | `Slug` | required; required | - | src/Conduit/Features/Favorites/Delete.cs:19 |
| Command | `Username` | required; required | - | src/Conduit/Features/Followers/Add.cs:20 |
| Command | `Username` | required; required | - | src/Conduit/Features/Followers/Delete.cs:19 |
| Command | `User` | required | - | src/Conduit/Features/Users/Create.cs:26 |
| Command | `User` | required | - | src/Conduit/Features/Users/Edit.cs:101 |
| Command | `User` | required | - | src/Conduit/Features/Users/Login.cs:31 |
| Query | `Slug` | required; required | - | src/Conduit/Features/Articles/Details.cs:18 |
| Query | `Username` | required | - | src/Conduit/Features/Profiles/Details.cs:16 |
| Query | `PersonId` | above 0 | - | src/Conduit/Features/Users/Details.cs:20 |

## Documents that describe the business

| Document | Kind | Status | Source |
|---|---|---|---|
| Database migrations (`docs/database-migrations.md`) | document | - | docs/database-migrations.md:1 |
| ![RealWorld Example App]\(logo.png) (`readme.md`) | document | - | readme.md:1 |

Not read yet: rules expressed only in conditional code (if/else without a domain error), database constraints (see data/schema.md), and rules in documents' prose.
