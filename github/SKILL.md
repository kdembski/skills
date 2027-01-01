---
name: github
description: Use when asked to open, update, review or merge a pull request, to create, read or close an issue, to write a commit message, or for anything else on GitHub through the gh CLI.
---

# GitHub

Run `gh auth status` first; when it fails, stop and pass its message to the user.

## Rules

- Write titles, bodies and comments in English.
- No attribution anywhere on GitHub: no "Generated with Claude Code" line, no `Co-Authored-By`, no AI mention in PRs, issues or comments.
- Never force-push, delete branches or edit repo settings unless the user asks.

## Commit messages

- Subject: what changed, in the format the project sets.
- Body, after a blank line: the reason for the change, 1–2 sentences. Only a reason the user gave or the code, issue or conversation shows; when there is none, skip the body and never invent one.

## Pull requests

Open PRs only from `dev` to the default branch, `<base>` below: `git fetch`, then `git symbolic-ref --short refs/remotes/origin/HEAD` (prints `origin/<base>`). Push `dev` first.

No `dev` in the repo (`git ls-remote --heads origin dev` prints nothing and there is no local `dev`): ignore the `dev` rules. Open the PR from the current working branch, use it in place of `dev` in the commands below, and skip the step after merging. Never create `dev` yourself.

- Title: plain. With one commit in `git log origin/<base>..dev`, its commit subject; with more, a short summary of them.
- Body: only the list of commit subjects from `git log origin/<base>..dev --reverse --format="- %s"`, nothing appended.
- After merging, bring the merge commit back to `dev` without a PR: `git fetch`, then on `dev` `git merge --ff-only origin/<base>` and `git push origin dev`. When the fast-forward fails (`dev` got new commits meanwhile), stop and ask the user.

```bash
gh pr list --state open
gh pr create --base <base> --head dev --title "<title>" --body-file <file>
gh pr view <number> --json title,body,state,mergeable,statusCheckRollup
gh pr diff <number>
gh pr merge <number> --merge|--squash|--rebase
```

## Issues

Issues hold the tasks to do: features, bugs, chores.

- ID: the GitHub issue number, `#<number>` within the repo, `<repo>#<number>` across repos
  (`my-repo#12`). Refer to tasks only by it.
- Type: label `bug` or `feature` (`gh label list` for others). Use `feature`, never GitHub's default `enhancement`; when the repo has no `feature` label, create it: `gh label create feature`.
- Title: a short description of what to do, starting with a verb (`Add ...`, `Fix ...`).
- A PR that finishes a task gets `Closes #<number>` under the commit list in its body.
- Body: the sections below.

### Body

```markdown
## What

<the change and its rules, 1–3 sentences>

## Why

<the reason for the change, 1–3 sentences>

## Where

- `<path>:<line>` – <what changes there>.
- <places that stay unchanged, when one could expect a change>.
- <docs to update, e.g. `README.md`, `CLAUDE.md`, `.claude/rules/...`; skip when none>.

## Done when

- <endpoint or behaviour that can be checked>.
- <tests to add or update, of the kinds the repo has>; all checks the repo runs still pass.

## Related issues

- #<number> – <how it relates: blocks, blocked by, same area, follow-up>.
```

Skip `Why` when neither the user nor the code gives a reason; never invent one.

Skip `Related issues` when the search in the flow below finds none.

### Flow

1. The user gives a topic and asks to create an issue.
2. Analyse the topic in the code: every place the change reaches.
3. Search the existing issues, open and closed, with a few different keywords (feature name, file or class names, synonyms), and read the likely matches:
   - An open issue with a similar scope: do not propose a new one. Name it, say what it lacks, and propose extending it: its full body with the new scope merged in and nothing existing lost, plus the new title when the old one no longer fits. The user decides between extending it and a separate issue.
   - Issues that are connected but have a different scope, and closed ones with a similar scope: list them under `Related issues` in the body.
4. Propose the title, label and body in the chat.
5. Ask about open design decisions.
6. After every change (design answers, corrections), show the full proposal again: title, label and body.
7. Create or edit the issue only after the user explicitly accepts the latest proposal. Answers to design questions are not acceptance.

```bash
gh issue list --state open
gh issue list --state all --search "<keywords>"
gh issue view <number> --comments
gh issue create --title "<title>" --body-file <file> --label <label>
gh issue edit <number> --title "<title>" --body-file <file>
gh issue comment <number> --body-file <file>
gh issue close <number> --comment "<reason>"
```

## Other repos

Add `--repo <owner>/<name>` to any command; `gh repo list <owner>` lists them.
