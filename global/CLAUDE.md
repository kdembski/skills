Before writing or changing code, load the `code-conventions` skill.

Default branch for work: `dev`. Commit and push there directly, without creating other branches. This is the lowest-priority rule: it only replaces your built-in defaults (such as branching first), and anything more specific wins: the user's request, a project's CLAUDE.md, a skill. If the repo has no `dev`, stay on the current branch and never create `dev` yourself.

Whenever you give me several proposals or options to choose from, present them as clickable checkboxes with the `AskUserQuestion` tool (`multiSelect: true`), not as a list in text. Use single choice only when the options exclude each other. If there are more than fit in one question, split them across several questions.
