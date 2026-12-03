# AGENTS.md

This file is the entry point for agent instructions in `abnf`.

## Rules

Edit the canonical rule files in `.agents/rules/`. Devin loads the same files
through relative symlinks in `.devin/rules/`; do not maintain separate copies.
Read the rules relevant to your task before making changes.

- [Go style](.agents/rules/go_base_guide.md): naming, formatting, and package organization.
- [Go testing](.agents/rules/go_test_guide.md): test structure, fixtures, and assertions.
- [Go error handling](.agents/rules/go_error_guide.md): validation, wrapping, and error inspection.
- [Lint compliance](.agents/rules/golangci_lint_compliance.md): required checks for Go changes.
- [Commit messages](.agents/rules/commit_message.md): follow when preparing a commit.

## Verification

Use the Go version specified in [go.mod](go.mod). For Go changes:

- Run `make test` for race-enabled tests with vet and coverage.
- Run `golangci-lint run ./...` (or `make lint`) using [.golangci.yml](.golangci.yml).
- Run `make check` to include the vulnerability check alongside tests and lint.

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup and the contribution workflow.
