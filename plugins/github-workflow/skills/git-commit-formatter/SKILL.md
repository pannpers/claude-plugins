---
name: git-commit-formatter
description: >-
  Write or rewrite git commits: split changes into logical commits and write Conventional Commits messages. Load it before every `git commit` or `--amend` ("commit", "コミットして"), including commits made inside a larger task. Not for read-only history questions, branches, tags or commit-lint tooling.
---

# Commits

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, recent commits, a commit hook) win over this skill. Where they say nothing:

- **One logical change per commit, and every commit builds and passes the tests.** A feature that crosses layers (model, storage, API) is one commit; splitting it by layer leaves commits that do not work on their own. An unrelated fix, refactor or typo found along the way is a commit of its own.
- **Conventional Commits**: `type(scope): description`, about 50 characters. The body says why the change was needed; skip it when the description says it all.
- **Link an issue with `Refs: #123`.** A closing keyword (`Closes #123`) goes only in the PR description: in a commit it closes the issue as soon as that commit reaches the default branch, even when it holds only part of the work.
- **Mark a breaking change** with `!` and a `BREAKING CHANGE:` footer that says how to migrate.
- **When a commit hook runs the repository's checks**, do not also run them yourself just before committing.
- **Pass the message with `git commit -F <file>`** or several `-m` flags, not an inline heredoc, so that backticks and `$` survive.
