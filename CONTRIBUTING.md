# Contributing to SignaKit Flags — Go SDK

## Requirements

- Go 1.22+

## Getting Started

```bash
git clone https://github.com/SignaKit/flags-golang.git
cd flags-golang
go build ./...
```

## Running Tests

```bash
go test ./...
```

With verbose output:

```bash
go test -v ./...
```

## Project Structure

```
signakit/                   # Public API package (import path: github.com/signakit/flags-golang/signakit)
  client.go                 # Main client — flag resolution public API
  client_test.go            # Integration tests
  decision.go               # Decision result type
  types.go                  # Public-facing types
  user_context.go           # User context builder
  constants.go              # SDK-wide constants

internal/                   # Private implementation packages
  audience/
    audience.go             # Audience rule matching
    audience_test.go
  botua/
    botua.go                # Bot detection (100+ user-agent patterns)
    botua_test.go
  configmgr/
    configmgr.go            # Config fetching, ETag caching, polling
    configmgr_test.go
  evaluator/
    evaluator.go            # Flag evaluation algorithm
    evaluator_test.go
  hasher/
    hasher.go               # MurmurHash3 for deterministic user bucketing
    hasher_test.go
  types/
    types.go                # Shared internal types
```

## Making Changes

1. Fork the repo and create a branch from `main`.
2. Make your changes. Add or update tests to cover them.
3. Run `go test ./...` — all tests must pass.
4. Open a pull request against `main`.

## Releasing

Releases are triggered automatically when the `VERSION` file is updated on `main`. To cut a release:

1. Update `VERSION` (e.g. `1.0.1`).
2. Open a PR with the version bump.
3. Merge — the publish workflow will create and push the `vX.Y.Z` git tag.

Go modules resolve the package directly from the git tag via the module proxy, so no separate registry publish step is needed.

## Coding Conventions

- Follow standard Go idioms and the [Effective Go](https://go.dev/doc/effective_go) guidelines.
- All public symbols must have godoc comments.
- Use `context.Context` as the first argument for any function that may block or make network calls.
- Keep the `signakit/` package dependency-free from the `internal/` packages' implementation details — the public API should not leak internal types.
- No external dependencies — the module must remain dependency-free.

## Reporting Issues

Open an issue on GitHub with a description of the bug or feature request. For security vulnerabilities, email security@signakit.com instead of opening a public issue.
