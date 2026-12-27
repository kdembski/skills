---
name: code-conventions
description: Use when writing, adding, moving, renaming or refactoring code, before creating or naming a file, class, function, interface, DTO or type - especially in TypeScript backends.
---

# Code conventions

Conventions shared by all projects. Priority: 1. this file, 2. the project (CLAUDE.md, surrounding code). Project conventions apply only where this file says nothing.

`General` applies to every language. Then apply the section of the language you write in; a language without a section has only `General`.

## General

### Code style

- Named constants or enums instead of magic numbers and strings.
- Guard clauses and early returns instead of deep nesting. No `else if`, no `else` after a return.
- A blank line between consecutive logical steps of a function body; a guard `if` stays with the value it checks.
- Comments: max 2 lines, only what the code hides, no why.
- Comments and error messages in English.

### Naming

- Method names do not repeat the class name.
- Methods that read and return data start with `get`.

### Structure

- Shared code imports nothing from feature code.
- When renaming or moving a file, update its imports and move its test file to the matching path.

### Tests

- One test file per source file, at the same relative path.
- Pass fakes through injected dependencies; mock modules only where injection is impossible.

## TypeScript

### Code style

- 2 spaces, double quotes, semicolons.
- Explicit types on public APIs, never `any`.
- An arrow function whose body does not fit on one line gets a block body.
- Import through the project's path aliases (`@/` for `src/`), no relative imports.
- Import `lodash`, where the project has it, as `_`.

### Backend (class-based)

The same in every TypeScript backend project. Skip this section for other code. Apply it to the files you create or change, not to the whole repo unasked.

#### Naming and file layout

| Element                                                | Folder                       | File name                                  | Example                  |
| ------------------------------------------------------ | ---------------------------- | ------------------------------------------ | ------------------------ |
| Class                                                  | its layer (`services/`, ...) | PascalCase, class name                     | `UserService.ts`         |
| Utility class                                          | `utils/`                     | PascalCase, class name                     | `ConcurrencyQueue.ts`    |
| Helper: simple stateless function                      | `helpers/`                   | kebab-case                                 | `format-date.ts`         |
| Interface that classes implement                       | `interfaces/`                | PascalCase, interface name with suffix `I` | `RepositoryI.ts`         |
| DTO: request/response body, create/update/select input | `dtos/`                      | PascalCase with suffix `Dtos`              | `UserDtos.ts`            |
| Other plain type                                       | `types/`                     | kebab-case with suffix `.types.ts`         | `date-range.types.ts`    |

A DTO name ends with `Dto`; shapes nested in a DTO stay in its file, without the suffix.

A type used in one class only stays in that class file, not exported. Once another file imports it, move it to the folder from the table.

#### Structure

- Logic in classes, one class per file. Plain functions only as small stateless helpers.
- Inject dependencies through constructor params with default values, without `readonly`.
- Services shared across the app are singletons, read through `getInstance()`.
- Shared code lives in `src/shared/`, feature code in `src/modules/`, `src/sites/`, ...

#### Tests

- Unit tests in `tests/unit/`: `src/a/X.ts` has `tests/unit/a/X.test.ts`.
- Fakes and factories in `tests/support/`.
