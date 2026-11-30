# Development guide

The project is currently documentation-only. Implementations must not claim working commands or hardware support before verification.

## Required first implementation checks

- Go: gofmt, golangci-lint, go test, govulncheck and an architecture dependency check.
- Python research tooling: Ruff, mypy, pytest, pip-audit and import boundary checks where applicable.
- Pin toolchain and dependencies, track manifests and lockfiles, and enable dependency update automation.
- Expose setup, build, lint, test, audit and run tasks via Makefile once implemented.
- Document the exact commands and test results. Set a minimum coverage target before the first implementation merge; the proposed application baseline is 80%.
- Run changes in a simulator or isolated bench first. Never use CI to operate a physical vehicle.

## Delivery criteria

Changes require a topic branch, English documentation and Conventional Commit titles, a reviewed pull request, current tests and documentation, and a squash merge. Record unverified behavior explicitly. Proposed runtime versions, frameworks, licenses and architecture exceptions require review before adoption.

Protect main and require independent review and CI checks once the workflow has been established. Branch protection and dependency automation have not been configured as part of this documentation proposal.

## Local documentation checks

Run `git diff --check` and inspect relative Markdown links. Review English conventions, provenance, scope, safety requirements and unresolved assumptions. GitHub Actions and stack checks will be added in the implementation foundation PR.
