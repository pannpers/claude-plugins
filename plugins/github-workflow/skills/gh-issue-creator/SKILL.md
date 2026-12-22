---
name: gh-issue-creator
description: >-
  Create a GitHub issue with gh from the repository's template, after checking for duplicates, and a linked branch when work starts now. Use it when the user asks to open an issue or ticket ("issue 作って", "file a bug for this") or a finished plan becomes a tracked task. Not for work on a branch that already exists.
---

# Create a GitHub issue

The repository's conventions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) for labels, boards, milestones, assignees and branch names win over the defaults below.

1. **Check for a duplicate**, open or closed: `gh issue list --state all --search "<key words>" --limit 10`. If one covers it, link it instead of creating another. Reference related issues and PRs in the new one.
2. **Write the issue** from the matching template in `.github/ISSUE_TEMPLATE/`: fill every section, and add none of your own. The title states the outcome ("CSV export for the orders table", not "Work on CSV"). Without a template, write the problem and why it matters, the proposed change, and acceptance criteria someone else could check.
3. **Create it** with the body in a `mktemp` file: `gh issue create --title "<title>" --body-file "$body" --assignee @me`. Use only labels that exist (`gh label list`). Show the result as `**Issue created:** [owner/repo#123 — title](url)`.
4. **Create the branch only when work starts now**: `gh issue develop <number> --name <number>-<short-description> --base <base-branch> --checkout`. It links the branch to the issue. If it fails, run `git fetch origin && git switch -c <name> origin/<base-branch>`.
