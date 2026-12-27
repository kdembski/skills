---
name: code-conventions
description: Use when writing, adding, moving, renaming or refactoring code, before creating or naming a file, class, function, interface, DTO or type - especially in TypeScript backends.
---

# Code conventions

Conventions shared by all projects. Priority: 1. this file, 2. the project (CLAUDE.md, surrounding code). Project conventions apply only where this file says nothing.

## Code style

- Named constants or enums instead of magic numbers and strings.
- Guard clauses and early returns instead of deep nesting.
- Comments: max 2 lines, only what the code hides, no why.
- Explicit types on public APIs, never `any`.

## Naming and file layout

### TypeScript backend (class-based)

The same in every TypeScript backend project. Skip this section for other code. Apply it to the files you create or change, not to the whole repo unasked.

| Element                                                | Folder                       | File name                                  | Example                  |
| ------------------------------------------------------ | ---------------------------- | ------------------------------------------ | ------------------------ |
| Class                                                  | its layer (`services/`, ...) | PascalCase, class name                     | `UserService.ts`         |
| Utility class                                          | `utils/`                     | PascalCase, class name                     | `ConcurrencyQueue.ts`    |
| Helper: simple stateless function                      | `helpers/`                   | kebab-case                                 | `format-date.ts`         |
| Interface that classes implement                       | `interfaces/`                | PascalCase, interface name with suffix `I` | `RepositoryI.ts`         |
| DTO: request/response body, create/update/select input | `dtos/`                      | PascalCase with suffix `Dtos`              | `UserDtos.ts`            |
| Other plain type                                       | `types/`                     | kebab-case with suffix `.types.ts`         | `date-range.types.ts`    |

A DTO name ends with `Dto`; shapes nested in a DTO stay in its file, without the suffix.

When renaming or moving a file, update its imports and move its test file to the matching path.
