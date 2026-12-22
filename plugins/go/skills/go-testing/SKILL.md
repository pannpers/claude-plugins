---
name: go-testing
description: >-
  Go tests and benchmarks: the features each Go version adds (testing/synctest, T.Context, B.Loop), deterministic time and concurrency, benchstat. Use it when you write or fix a _test.go file, debug a flaky or racy test, or measure a benchmark.
---

# Go tests and benchmarks

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, the linter configuration) and the code next to yours win over this skill. Follow the assertion library, package naming, table shape and mocking tool of the tests nearby.

Read the `go` line in `go.mod`, and run `go doc` from inside the module: there the toolchain that `go.mod` names answers, while outside it the machine's Go may not know newer symbols. Release notes: `https://raw.githubusercontent.com/golang/website/master/_content/doc/go1.NN.md`.

| Since | Feature | Use it for |
|---|---|---|
| 1.24 | `t.Context()` | A context canceled when the test ends, instead of `context.Background()` |
| 1.24 | `for b.Loop() { ... }` | Benchmark loops; the compiler cannot optimize the work away |
| 1.25 | `testing/synctest` (`synctest.Test`, `synctest.Wait`) | Code that uses timers, tickers, timeouts or goroutines |
| 1.26 | `t.ArtifactDir()` | Files a test writes for later inspection (`go test -artifacts`) |
| 1.27 | `synctest.Sleep`, `httptest.NewTestServer` | Advancing the fake clock and waiting in one call; an HTTP server on the fake network inside a bubble |

- **Time and concurrency**: run the test inside `synctest.Test`, where the clock is fake and timeouts are deterministic. A real `time.Sleep` is right only when the test needs wall-clock time, for example to widen a race window against a real database.
- **Errors**: compare with `errors.Is` or `errors.As`, never with the error string.
- **A dependency reached through a global** is a design problem to fix in the code, not to patch around in the test.
- **Run** the repository's test target, otherwise `go test -race -shuffle=on ./...`.
- **Benchmarks**: run before and after with `-count=10` and compare with `go run golang.org/x/perf/cmd/benchstat@latest old.txt new.txt`. Report the table with the p-value; an interval that crosses zero is no improvement.
