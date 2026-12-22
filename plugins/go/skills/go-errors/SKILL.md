---
name: go-errors
description: >-
  Go error handling: when to export a sentinel or type, where to cut the wrap chain, and the newer APIs (errors.AsType, vet checks). Use it when Go code creates, wraps, returns or checks errors. Not for tests, pgx or Connect handlers, which have their own skills.
---

# Go errors

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, the linter configuration) and the code next to yours win over this skill.

Read the `go` line in `go.mod`, and run `go doc` from inside the module: there the toolchain that `go.mod` names answers, while outside it the machine's Go may not know newer symbols. Release notes: `https://raw.githubusercontent.com/golang/website/master/_content/doc/go1.NN.md`.

- **Export a sentinel or an error type only when a caller has a reason to branch on it.** Once exported, callers match on it, so it is part of the API.
- **`%w` also makes the inner error part of your API.** At a boundary where callers should not depend on an implementation detail (a driver or HTTP client error), translate it into your own error, or use `%v` to keep the message and cut the chain.
- **Handle an error once**: return it or log it, not both.
- **`errors.AsType[*T](err)`** (Go 1.26+) replaces `errors.As`; it is type-safe and faster.
- **Wrap the error value, not a pointer to it.** Since Go 1.27, `go vet` reports `%w` with a `*E` when `E` itself implements `error`, because `errors.Is` and type assertions then fail.
