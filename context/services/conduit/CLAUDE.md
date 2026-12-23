---
service: Conduit
path: src/Conduit
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: high
sources:
- .editorconfig
- Directory.Build.props
- src/Conduit/Features/Articles/ArticlesController.cs
- src/Conduit/Features/Articles/Create.cs
- src/Conduit/Features/Comments/CommentsController.cs
- src/Conduit/Features/Favorites/FavoritesController.cs
- src/Conduit/Features/Followers/FollowersController.cs
- src/Conduit/Features/Users/UserController.cs
- src/Conduit/Features/Users/UsersController.cs
- src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs
sources_total: 33
---

# Conduit: working notes

Code in `src/Conduit` (C#; aspnetcore). Declared in src/Conduit/Conduit.csproj:1. Every line below cites the file it comes from; the whole system is in [SYSTEM.md](../../SYSTEM.md).

## Conventions to follow

- editor settings (indentation, line endings): `.editorconfig`
- .NET build settings for every project below: `Directory.Build.props`
- Follow these files rather than general habits; nearer folders override farther ones.

## How to test

- Tests use xUnit (tests/Conduit.IntegrationTests/Conduit.IntegrationTests.csproj:6).
- Tests live in `tests/Conduit.IntegrationTests`.

## Data it owns

- SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) (sqlserver / sqlite, 7 tables; 3 personal-data fields, see [data/pii.md](../../data/pii.md)) (src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:13)
- Never log or copy personal-data values; schema changes go through migrations.

## Talks to

- Uses SQL Server (database (the app's own); src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:13)
- Uses SQLite (database (the app's own); src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:13)
- Changing a call, event or contract here can break the units listed above; check them.

## Endpoints (19)

By area: articles 11, profiles 3, user 2, users 2, tags 1.
Every endpoint, with its source, is in [services/index.md](../../services/index.md).

## Business rules enforced here (to confirm)

- Title: required (src/Conduit/Features/Articles/Create.cs:32)
- Description: required (src/Conduit/Features/Articles/Create.cs:33)
- Body: required (src/Conduit/Features/Articles/Create.cs:34)
- Article: required (src/Conduit/Features/Articles/Create.cs:43)
- Slug: required; required (src/Conduit/Features/Articles/Delete.cs:18)
- Slug: required; required (src/Conduit/Features/Comments/Delete.cs:19)
- Slug: required; required (src/Conduit/Features/Favorites/Add.cs:20)
- Slug: required; required (src/Conduit/Features/Favorites/Delete.cs:19)
- More in [business/rules.md](../../business/rules.md)

## Domain terms defined here

- **Article** (src/Conduit/Domain/Article.cs:9)
- **ArticleFavorite** (src/Conduit/Domain/ArticleFavorite.cs:3)
- **ArticleTag** (src/Conduit/Domain/ArticleTag.cs:3)
- **Comment** (src/Conduit/Domain/Comment.cs:6)
- **FollowedPeople** (src/Conduit/Domain/FollowedPeople.cs:3)
- **Person** (src/Conduit/Domain/Person.cs:7)
- **Tag** (src/Conduit/Domain/Tag.cs:5)

## Gaps (not read by the engine)

- data: src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs: a second snapshot of the SqliteConduitContext model for sqlite (the same tables and entity types); read as the same database, not as a second one (src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:12)
- data: EF Core contexts found in 1 file; this version does not read them yet (src/Conduit/Infrastructure/ConduitContext.cs:16)
