---
layer: data
generated_at: '2026-12-23T15:50:56Z'
engine_version: 0.1.0
confidence: medium
sources:
- src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs
---

# Personal data

3 columns look like they hold personal data and 2 hold credentials. Tags come from column names only: no data was read, and no values appear here. Each tag names the rule that fired so it can be checked; a tag is a prompt to confirm, not a finding (confidence: medium).

## Personal data

| Store | Table | Column | Category | Why | Rule | Source |
|---|---|---|---|---|---|---|
| SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | `Persons` | `Email` | contact | email address | contact.email | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:155 |
| SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | `Persons` | `Image` | identifier | the person's profile picture | person.photo | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:163 |
| SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | `Persons` | `Username` | identifier | login or user name | person.username | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:170 |

By category: contact 1, identifier 2.

## Other columns in tables that hold personal data

Not tagged, because the name does not say what they hold. A text, string or JSON column in a table about people may hold contact details, names or addresses: confirm each. Every column of each table is in `schema.md`.

| Table | Column | Type | Source |
|---|---|---|---|
| `Persons` | `Bio` | nvarchar(max) | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:152 |

## Credentials

Not personal data, but must never be logged, exported or shown.

| Store | Table | Column | Why | Source |
|---|---|---|---|---|
| SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | `Persons` | `Hash` | hashed secret (key, code or password), kept with its salt | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:159 |
| SqlServerConduitContext (src/Conduit/Infrastructure/Migrations) | `Persons` | `Salt` | the salt of a password hash | src/Conduit/Infrastructure/Migrations/SqlServer/SqlServerConduitContextModelSnapshot.cs:166 |

## Possible secrets written in the code

No line in the code looked like a key or token written into it: a known key format, or a long generated-looking value given to a secret's name. Short words given as passwords (a script's default such as `secret`) are not listed, nor test files, CI files, fixtures, seeds and examples.

## How the rules work

- Names, contact details, login names, postal addresses, city-level location, payment card details, government IDs, dates of birth, IP addresses and IDs that follow one visitor are tagged.
- A bare `name` column is tagged only in a table about people (users, customers, buyers, ...).
- State, country and region are tagged only as part of a postal address.
- Flags about a field are not the field: `EmailConfirmed` is not an email address.
- Not tagged: surrogate and foreign keys, device attributes, and free-text and JSON columns whose name and table say nothing about what they hold (they may hold personal data at run time, but the schema cannot tell). Free-text and JSON columns are tagged when their name or table says they hold a message, a form's answers, a file's contents or a person's details.
