---
layer: data
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources:
- src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs
---

# Data model

1 data store, 7 tables, 28 columns and 9 relationships, read from schema files and migrations. Every row cites the file and line it was read from; full evidence is in `index.json` beside this file. Personal-data fields are listed in `pii.md`.

## Stores

| Store | Read from | Kind | Database | Tables | Source |
|---|---|---|---|---|---|
| SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | `src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs` | ef-core | sqlserver / sqlite | 7 | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:13 |

## SqlServerConduitContext (src/Conduit/Infrastructure/Migrations)

- also described for sqlite by src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs (the same tables and entity types): 7 tables defined in both

```mermaid
erDiagram
    Articles ||--o{ ArticleFavorites : "ArticleId"
    Persons ||--o{ ArticleFavorites : "PersonId"
    Persons ||--o{ Articles : "AuthorPersonId"
    Articles ||--o{ ArticleTags : "ArticleId"
    Tags ||--o{ ArticleTags : "TagId"
    Articles ||--o{ Comments : "ArticleId"
    Persons ||--o{ Comments : "AuthorId"
    Persons ||--o{ FollowedPeople : "ObserverId"
    Persons ||--o{ FollowedPeople : "TargetId"
```

### ArticleFavorites (model `Conduit.Domain.ArticleFavorite`)

Source: src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:78 (also defined in src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:70)

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `ArticleId` | int | PK FK → Articles | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:68 |
| `PersonId` | int | PK FK → Persons | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:71 |

Code named after it: declares src/Conduit/Domain/ArticleFavorite.cs:3

### Articles (model `Conduit.Domain.Article`)

Source: src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:63 (also defined in src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:55)

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `ArticleId` | int | PK | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:27 |
| `AuthorPersonId` | int | FK → Persons | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:33 |
| `Body` | nvarchar(max) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:36 |
| `CreatedAt` | datetime2 | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:39 |
| `Description` | nvarchar(max) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:42 |
| `Slug` | nvarchar(450) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:45 |
| `Title` | nvarchar(max) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:49 |
| `UpdatedAt` | datetime2 | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:52 |

Code named after it: declares src/Conduit/Domain/Article.cs:9

### ArticleTags (model `Conduit.Domain.ArticleTag`)

Source: src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:93 (also defined in src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:85)

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `ArticleId` | int | PK FK → Articles | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:83 |
| `TagId` | nvarchar(450) | PK FK → Tags | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:86 |

Code named after it: declares src/Conduit/Domain/ArticleTag.cs:3

### Comments (model `Conduit.Domain.Comment`)

Source: src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:126 (also defined in src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:116)

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `CommentId` | int | PK | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:98 |
| `ArticleId` | int | FK → Articles | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:105 |
| `AuthorId` | int | FK → Persons | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:108 |
| `Body` | nvarchar(max) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:111 |
| `CreatedAt` | datetime2 | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:114 |
| `UpdatedAt` | datetime2 | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:117 |

Code named after it: declares src/Conduit/Domain/Comment.cs:6

### FollowedPeople (model `Conduit.Domain.FollowedPeople`)

Source: src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:141 (also defined in src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:131)

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `ObserverId` | int | PK FK → Persons | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:131 |
| `TargetId` | int | PK FK → Persons | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:134 |

Code named after it: declares src/Conduit/Domain/FollowedPeople.cs:3

### Persons (model `Conduit.Domain.Person`)

Source: src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:184 (also defined in src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:170)

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `PersonId` | int | PK | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:146 |
| `Bio` | nvarchar(max) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:152 |
| `Email` | nvarchar(320) | - | yes | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:155 |
| `Hash` | varbinary(max) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:159 |
| `Image` | nvarchar(max) | - | yes | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:163 |
| `Salt` | varbinary(max) | - | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:166 |
| `Username` | nvarchar(256) | - | yes | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:170 |

Code named after it: declares src/Conduit/Domain/Person.cs:7

### Tags (model `Conduit.Domain.Tag`)

Source: src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:194 (also defined in src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:180)

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `TagId` | nvarchar(450) | PK | - | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:189 |


## Not determined

Seen in the code but not read by this version. Nothing here was guessed.

- src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs: a second snapshot of the SqliteConduitContext model for sqlite (the same tables and entity types); read as the same database, not as a second one (src/Conduit/Infrastructure/Migrations/Sqlite/SqliteConduitContextModelSnapshot.cs:12)
- EF Core contexts found in 1 file; this version does not read them yet (src/Conduit/Infrastructure/ConduitContext.cs:16)

## Coverage

- Files in the repository: 147
- Files read: 2 ef-core snapshot
