---
name: pull-request
description: >-
  Land code changes through a GitHub pull request, from commit to merge: push, open the PR, watch CI, resolve conflicts, clear review findings, merge ("PR 出して", "レビューに出して", "マージまで持っていって"). Use it whenever finished work ships as a PR or an existing PR must reach merge. Not for a single step alone: only committing, only replying to review comments (react-review), or git questions.
---

# Pull request

Commit, rebase, push, review the branch once, open the PR, then loop over CI, conflicts and review findings until the merge gate holds.

The repository's conventions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, the PR template) win over the defaults below: assignees, reviewers, labels, merge method, whether agents merge.

Two steps use other skills of this plugin. Read the named file at that step; a skill mentioned only by name tends to be skipped:

- `${CLAUDE_PLUGIN_ROOT}/skills/git-commit-formatter/SKILL.md` before you commit.
- `${CLAUDE_PLUGIN_ROOT}/skills/react-review/SKILL.md` when a review finding is unanswered.

## 1. Commit and push

- Never commit on the default branch; create a feature branch first.
- The repository's checks (lint, types, tests) pass before each commit. When a hook runs them on `git commit`, let the hook do it and fix what it names. Otherwise run them yourself: cloud sessions (`CLAUDE_CODE_REMOTE` is `true`) never read `~/.claude/settings.json`, and some never run repository hooks.
- Rebase on the base branch before pushing, and push a rebased branch with `--force-with-lease`. Skip the rebase when the base is another unmerged feature branch. If a conflict needs a decision the code does not answer, abort the rebase and ask the user.

## 2. Make sure the branch has been reviewed once

The code needs one review before the PR opens, and only one.

- **When a hook already reviews every commit** (its message after `git commit` says that a commit review started), that is the review: answer its findings, and do not run another one here.
- **Otherwise** review the whole branch diff once with the `code-review` skill, or, without it, by reading the full `git diff <base>...HEAD` against the repository's conventions.

Fix what the review finds, and mention any finding you chose not to fix in the PR body.

## 3. Open the pull request

Write the body for a reviewer who reads it once, before the diff:

- Describe the final state relative to the base branch: what changes for users or callers, and why. Leave out the order in which you worked.
- Fill every section of the PR template if there is one.
- In the testing section, list only the commands you actually ran and their results, and say what could not run.
- Link the issue with a closing keyword (`Closes #123`). It works only for a PR that targets the default branch; for any other base write `Refs #123`.

Write the body to a fresh `mktemp` file and pass it with `--body-file`: a heredoc mangles backticks and `$`, and a fixed path collides with other sessions. Assign the PR to `@me`, and do not request a review from yourself, which GitHub rejects.

Show the PR as a Markdown link: `**PR created:** [owner/repo#123 — title](url)`.

## 4. Readiness loop

Keep looping until the merge gate holds, unless the user asked you to stop after creating the PR.

- **CI**: run `gh pr checks <number> --watch --fail-fast` in the background. It covers every check; watching one workflow run misses the others. Fix a failure at its cause, and ask the user first when the fix changes behaviour beyond the PR, for example skipping a test or loosening a lint rule.
- **Conflicts**: `gh pr view <number> --json mergeable,mergeStateStatus`. `UNKNOWN` means GitHub is still computing: ask again.
- **Review findings** arrive in three places: inline comments, the body of a review, and conversation comments. This script collects all three and leaves out your own:

  ```bash
  bash "${CLAUDE_PLUGIN_ROOT}/skills/react-review/scripts/fetch-comments.sh" --pr <number>
  ```

  If anything is unanswered, follow `react-review`, then go back to watching CI.

## 5. Merge gate

The PR is merge-ready when all of these hold:

1. Every check passes.
2. `mergeable` is not `CONFLICTING`.
3. Every review finding, from people and from bots, has been fixed or answered in its thread through `react-review`, and its reconcile script exits 0.

Then merge it without asking, with a method the repository allows. Do not merge, and report the PR as merge-ready with its link, when the user asked not to merge in this conversation, or when the user's or the repository's instructions say agents do not merge. Never merge before every condition holds.

Report the merge only after `gh pr view <number> --json state,mergedAt` reads `MERGED`. If review findings were addressed along the way, summarize each one: who raised it, what it said, what you decided and what changed.
