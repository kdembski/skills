---
name: code-conventions
description: Use when writing, adding, moving, renaming or refactoring code, before creating or naming a file, class, function, interface, DTO or type, or styling UI - especially in TypeScript backends and frontends.
---

# Code conventions

Conventions shared by all projects. Priority: 1. this file, 2. the project (CLAUDE.md, surrounding code). Project conventions apply only where this file says nothing.

`General` applies to every language. Then apply the section of the language you write in; a language without a section has only `General`.

## General

### Code style

- Named constants or enums instead of magic numbers and strings.
- Guard clauses and early returns instead of deep nesting. No `else if`, no `else` after a return.
- A blank line between consecutive logical steps of a function body; a guard `if` stays with the value it checks.
- Comments: max 2 lines, only concrete facts about the code that are not directly visible in it. Never the reason for the code or the change; that goes to the commit message or the issue.
- Comments and error messages in English.

### Structure

- Shared code imports nothing from feature code, and features do not import from each other. Only the entry point that assembles the app imports many features.
- A file lives in the only feature that uses it. Once a second feature imports it, move it to `shared/` of their nearest common parent folder; when one user is left, move it back.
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

| Element                                                  | Folder          | File name                                  | Example                  |
| -------------------------------------------------------- | --------------- | ------------------------------------------ | ------------------------ |
| Router: maps paths to controller methods                 | `routes/`       | PascalCase with suffix `Router`            | `UserRouter.ts`          |
| Controller: reads the request, calls services, responds  | `controllers/`  | PascalCase with suffix `Controller`        | `UserController.ts`      |
| Middleware: handles requests before or around the routes | `shared/http/`  | PascalCase with suffix `Middleware`        | `ApiTokenMiddleware.ts`  |
| Service: business logic, joins repositories and services | `services/`     | PascalCase, usually with suffix `Service`  | `UserService.ts`         |
| Cron service: runs a job on a schedule                   | `cron/`         | PascalCase with suffix `CronService`       | `CleanupCronService.ts`  |
| Repository: the only place with database queries         | `repositories/` | PascalCase with suffix `Repository`        | `UserRepository.ts`      |
| Mapper: converts one data shape to another, no I/O       | `mappers/`      | PascalCase with suffix `Mapper`            | `UserCreateMapper.ts`    |
| Validator: checks input, no I/O                          | `validators/`   | PascalCase with suffix `Validator`         | `UserValidator.ts`       |
| Builder: composes a message, report or prompt, no I/O    | `builders/`     | PascalCase with suffix `Builder`           | `AlertMessageBuilder.ts` |
| Utility class: generic, no business logic                | `utils/`        | PascalCase, class name                     | `ConcurrencyQueue.ts`    |
| Helper: simple stateless function                        | `helpers/`      | kebab-case                                 | `format-date.ts`         |
| Interface that classes implement                         | `interfaces/`   | PascalCase, interface name with suffix `I` | `RepositoryI.ts`         |
| DTO: request/response body, create/update/select input   | `dtos/`         | PascalCase with suffix `Dtos`              | `UserDtos.ts`            |
| Other plain type                                         | `types/`        | kebab-case with suffix `.types.ts`         | `date-range.types.ts`    |

A DTO name ends with `Dto`; shapes nested in a DTO stay in its file, without the suffix.

A type used in one class only stays in that class file, not exported. Once another file imports it, move it to the folder from the table.

- Method names do not repeat the class name.
- Methods that read and return data start with `get`.

#### Structure

- Logic in classes, one class per file. Plain functions only as small stateless helpers.
- Inject dependencies through constructor params with default values, without `readonly`.
- Services shared across the app are singletons, read through `getInstance()`.
- App-wide shared code lives in `src/shared/`, code shared by parts of one feature in that feature's `shared/`, feature code in `src/modules/`, `src/sites/`, ...
- A folder contains either features plus `shared/`, or kinds (`dtos/`, `helpers/`, `types/`, ...) plus classes. Never both: split by feature first, by kind only inside a feature or `shared/`.
- A `shared/` folder that contains modules (`http/`, `metrics/`, ...) follows the same rule: code used by many of its modules goes to `common/` next to them (`src/shared/common/helpers/`), never to `shared/shared/`. Modules inside `shared/` may import each other, without cycles.
- A file with DTOs or types serves one feature. Split a file whose types belong to different features.

#### Tests

- Unit tests in `tests/unit/`: `src/a/X.ts` has `tests/unit/a/X.test.ts`.
- Fakes and factories in `tests/support/`.

### Frontend

#### Structure

- A folder contains either features plus `shared/`, or kinds (`components/`, `composables/` or `hooks/`, `types/`, ...). Never both: split by feature first, by kind only inside a feature or `shared/`.
- A file with types (props, API responses, form values) serves one feature. Split a file whose types belong to different features.
- Logic with a clear boundary (own state, one concern) lives in its own file, not inside the component. Use the framework's unit for it: a composable in Vue, a custom hook in React.
- Logic needed by more than one component is extracted once and reused, never copied.
- Split large components: a part with its own responsibility becomes a separate component, local to the feature when only that feature uses it, in `shared/` once a second one does.
- Basic UI components with no business logic, usable in any feature (button, input), go straight to the top-level `src/shared/components/`, even while only one feature uses them.

#### Styling

- Space elements inside a container with `gap` on the container, preferred over margins on the elements.
