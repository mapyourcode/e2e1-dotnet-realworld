---
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources:
- src/Conduit/Domain/Person.cs
- src/Conduit/Features/Articles/ArticleExtensions.cs
- src/Conduit/Features/Users/Create.cs
- src/Conduit/Infrastructure/ConduitContext.cs
- src/Conduit/Infrastructure/MigrationContextFactories.cs
- src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.Designer.cs
- src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.cs
- src/Conduit/ServicesExtensions.cs
---

# Also found

A second pass over the code found 21 items that the other pages don't list. Each names the line it was read from.

| Kind | Read as | How | Code line |
|---|---|---|---|
| table | `Article` | checked twice | `src/Conduit/Features/Articles/ArticleExtensions.cs:9` |
| personal data | `Username` | checked twice | `src/Conduit/Features/Users/Create.cs:84` |
| personal data | `Email` | checked twice | `src/Conduit/Features/Users/Create.cs:85` |
| table | `Comment` | checked twice | `src/Conduit/Infrastructure/ConduitContext.cs:22` |
| table | `Person` | checked twice | `src/Conduit/Infrastructure/ConduitContext.cs:23` |
| table | `Tag` | checked twice | `src/Conduit/Infrastructure/ConduitContext.cs:24` |
| table | `ArticleTag` | checked twice | `src/Conduit/Infrastructure/ConduitContext.cs:25` |
| table | `ArticleFavorite` | checked twice | `src/Conduit/Infrastructure/ConduitContext.cs:26` |
| table | `FollowedPeople` | checked twice | `src/Conduit/Infrastructure/ConduitContext.cs:27` |
| personal data | `Image` | checked twice | `src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.cs:24` |
| personal data | `Bio` | checked twice | `src/Conduit/Domain/Person.cs:17` |
| personal data | `Hash` | checked twice | `src/Conduit/Domain/Person.cs:36` |
| personal data | `Salt` | checked twice | `src/Conduit/Domain/Person.cs:39` |
| table | `Articles` | checked twice | `src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.Designer.cs:61` |
| table | `ArticleFavorites` | checked twice | `src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.Designer.cs:76` |
| table | `ArticleTags` | checked twice | `src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.Designer.cs:91` |
| table | `Comments` | checked twice | `src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.Designer.cs:124` |
| table | `Persons` | checked twice | `src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.Designer.cs:172` |
| table | `Tags` | checked twice | `src/Conduit/Infrastructure/Migrations/SqlServer/20261006170711_InitialSchema.Designer.cs:182` |
| outside service | `UseSqlServer` | checked twice | `src/Conduit/Infrastructure/MigrationContextFactories.cs:21` |
| table | `db.Persons` | checked twice | `src/Conduit/ServicesExtensions.cs:186` |

The same list, machine-readable: `also-found.json`.
