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

# Glossary

7 domain terms: entities and aggregates in domain or model folders, database models, and fixed value lists, with where each is defined. Descriptions are the code's own doc comments; a term without one is left blank rather than guessed.

| Term | Kind | Meaning (from the code) | Values | Defined in |
|---|---|---|---|---|
| **Article** | entity, table | - | - | src/Conduit/Domain/Article.cs:9 (+1) |
| **ArticleFavorite** | entity, table | - | - | src/Conduit/Domain/ArticleFavorite.cs:3 (+1) |
| **ArticleTag** | entity, table | - | - | src/Conduit/Domain/ArticleTag.cs:3 (+1) |
| **Comment** | entity, table | - | - | src/Conduit/Domain/Comment.cs:6 (+1) |
| **FollowedPeople** | entity, table | - | - | src/Conduit/Domain/FollowedPeople.cs:3 (+1) |
| **Person** | entity, table | - | - | src/Conduit/Domain/Person.cs:7 (+1) |
| **Tag** | entity, table | - | - | src/Conduit/Domain/Tag.cs:5 (+1) |
