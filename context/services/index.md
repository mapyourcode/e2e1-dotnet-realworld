---
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: high
sources:
- build/build.csproj
- src/Conduit/Conduit.csproj
- src/Conduit/Features/Articles/ArticlesController.cs
- src/Conduit/Features/Comments/CommentsController.cs
- src/Conduit/Features/Favorites/FavoritesController.cs
- src/Conduit/Features/Followers/FollowersController.cs
- src/Conduit/Features/Profiles/ProfilesController.cs
- src/Conduit/Features/Tags/TagsController.cs
- src/Conduit/Features/Users/UserController.cs
- src/Conduit/Features/Users/UsersController.cs
---

# Services

2 units found from their manifests; 1 exposes HTTP endpoints (19 in total), grouped below by area (the first part of the address). Every row cites the file and line it was read from; the full evidence is in `index.json` beside this file.

## Inventory

| Unit | Kind | Path | Language | Frameworks | Endpoints | Source |
|---|---|---|---|---|---|---|
| build | package | `build` | C# | - | 0 | build/build.csproj:1 |
| Conduit | service | `src/Conduit` | C# | aspnetcore | 19 | src/Conduit/Conduit.csproj:1 |

## Endpoints

### Conduit (19)

| Area | Endpoints |
|---|---|
| [articles](#area-conduit-articles) | 11 |
| [profiles](#area-conduit-profiles) | 3 |
| [user](#area-conduit-user) | 2 |
| [users](#area-conduit-users) | 2 |
| [tags](#area-conduit-tags) | 1 |

<a id="area-conduit-articles"></a>

#### Conduit · articles (11)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| GET | `/articles` | aspnetcore-mvc | high | src/Conduit/Features/Articles/ArticlesController.cs:15 (+1) |
| POST | `/articles` | aspnetcore-mvc | high | src/Conduit/Features/Articles/ArticlesController.cs:45 (+1) |
| GET | `/articles/feed` | aspnetcore-mvc | high | src/Conduit/Features/Articles/ArticlesController.cs:26 (+1) |
| DELETE | `/articles/{slug}` | aspnetcore-mvc | high | src/Conduit/Features/Articles/ArticlesController.cs:60 (+1) |
| GET | `/articles/{slug}` | aspnetcore-mvc | high | src/Conduit/Features/Articles/ArticlesController.cs:40 (+1) |
| PUT | `/articles/{slug}` | aspnetcore-mvc | high | src/Conduit/Features/Articles/ArticlesController.cs:52 (+1) |
| GET | `/articles/{slug}/comments` | aspnetcore-mvc | high | src/Conduit/Features/Comments/CommentsController.cs:27 (+1) |
| POST | `/articles/{slug}/comments` | aspnetcore-mvc | high | src/Conduit/Features/Comments/CommentsController.cs:16 (+1) |
| DELETE | `/articles/{slug}/comments/{id}` | aspnetcore-mvc | high | src/Conduit/Features/Comments/CommentsController.cs:32 (+1) |
| DELETE | `/articles/{slug}/favorite` | aspnetcore-mvc | high | src/Conduit/Features/Favorites/FavoritesController.cs:23 (+1) |
| POST | `/articles/{slug}/favorite` | aspnetcore-mvc | high | src/Conduit/Features/Favorites/FavoritesController.cs:16 (+1) |

<a id="area-conduit-profiles"></a>

#### Conduit · profiles (3)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| GET | `/profiles/{username}` | aspnetcore-mvc | high | src/Conduit/Features/Profiles/ProfilesController.cs:12 (+1) |
| DELETE | `/profiles/{username}/follow` | aspnetcore-mvc | high | src/Conduit/Features/Followers/FollowersController.cs:23 (+1) |
| POST | `/profiles/{username}/follow` | aspnetcore-mvc | high | src/Conduit/Features/Followers/FollowersController.cs:16 (+1) |

<a id="area-conduit-user"></a>

#### Conduit · user (2)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| GET | `/user` | aspnetcore-mvc | high | src/Conduit/Features/Users/UserController.cs:16 (+1) |
| PUT | `/user` | aspnetcore-mvc | high | src/Conduit/Features/Users/UserController.cs:23 (+1) |

<a id="area-conduit-users"></a>

#### Conduit · users (2)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| POST | `/users` | aspnetcore-mvc | high | src/Conduit/Features/Users/UsersController.cs:13 (+1) |
| POST | `/users/login` | aspnetcore-mvc | high | src/Conduit/Features/Users/UsersController.cs:23 (+1) |

<a id="area-conduit-tags"></a>

#### Conduit · tags (1)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| GET | `/tags` | aspnetcore-mvc | high | src/Conduit/Features/Tags/TagsController.cs:12 (+1) |

## Not determined

Nothing was left undetermined.

## Coverage

- Files in the repository: 147
- Source files parsed: 82 csharp
- Source files skipped: 24 tests
- Files with syntax the parser could not fully read: 0
