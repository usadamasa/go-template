# CLAUDE.md

This is a Go project template with a comprehensive development setup.

## Project Structure

```
.
├── cmd/           # CLI command definitions (Cobra)
├── internal/      # Private application code
│   ├── log/       # Logging package (forbidigo-compliant)
│   └── version/   # Version resolution (ldflags / runtime/debug)
├── flake.nix      # Nix devShell (Go and development tools), versions locked by flake.lock
├── main.go        # Application entry point
└── Taskfile.yaml  # Task runner configuration
```

## Development Commands

```bash
task build          # Build the binary
task test           # Run tests with race detection
task lint           # Run yamllint and golangci-lint
task lint:sec       # Run govulncheck and gosec
task vulncheck      # Run govulncheck only (symbol mode, the pass/fail gate)
task arch-lint      # go-arch-lint + analyze-arch-lint + analyze-modularity
task format         # Format code (go mod tidy, goimports, go fmt)
task dev            # format + lint + test
task ci             # format + lint + lint:sec + arch-lint + test + build
task clean          # Remove build artifacts
```

Go and the development tools come from the Nix devShell in `flake.nix` (loaded by nix-direnv via `.envrc`).
`analyze-*` are not in nixpkgs, so `flake.nix` takes them from the go-arch-metrics flake input.
Bump tool versions with `nix flake update`. It (and Dependabot) moves go-arch-metrics to its default branch head; to
match a plugin release, run `nix flake lock --override-input go-arch-metrics github:usadamasa/go-arch-metrics/<tag>`.

## Code Guidelines

### Logging

Do not use `fmt.Print*` for console output. Use `internal/log` package instead:

```go
import "github.com/usadamasa/go-template/internal/log"

log.Errorln("Something went wrong")

// In tests, swap the writers for a buffer
log.Err = &buf
```

The package exports only what something calls. When you need another helper (for example `Println`
writing to `Out`), add it in the same change as its first caller: an exported function that nothing
outside `internal/log` calls fails the `unreferenced_exported` gate in `task arch-lint` (analyze-modularity).

This is enforced by the `forbidigo` linter. Exceptions are made for:
- Test files (`*_test.go`)
- Entry point (`main.go`)
- CLI commands (`cmd/`)
- The log package itself (`internal/log/`)

### Architecture Metrics

The lint setup follows the `go-arch-metrics` plugin
(`go-arch-metrics:setup` / `measure` / `evaluate` / `remediate` skills):

- `.golangci.yml` enables gocognit / gocyclo / cyclop / funlen / nestif / maintidx with the
  recommended thresholds. Raise a threshold only to just above the measured maximum, then tighten.
- `.go-arch-lint.yml` declares dependency direction by role (`cli`, `shared_internal`), not per
  package. Adding a package under `internal/` should not require a config change.
  `analyze-arch-lint --strict .` guards the config itself from degrading into a package-tree copy.
- Take a baseline with `go-arch-metrics:measure` before and after structural changes.

### Testing

- Write tests for all new functionality
- Use table-driven tests where appropriate
- Run `task test` before committing

## CI/CD

- **CI Workflow**: Runs on PRs - test, lint (+ security), architecture lint, actions-lock verify
- **Vulncheck Workflow**: Runs weekly - `task vulncheck` decides pass/fail; `task vulncheck:module` and `task vulncheck:binary` (the goreleaser build scanned in binary mode) are only shown in the job summary
- **TagPR Workflow**: Runs on main push - creates release PRs and GitHub releases
- **PR Labels Workflow**: Runs on PRs - copies the kind label (`bug`, `enhancement`, ...) from the issues a PR closes
- Uses the Nix devShell (`flake.nix` / `flake.lock`) for tool version management, loaded in CI by the shared `usadamasa/gh-manage/actions/setup-nix@main` action
- GitHub Actions are written as tags in `uses:` and locked to commit SHAs in `.github/workflows/actions.lock`
  by `gh actions-lock` (run it after changing a version, and commit the lockfile with the workflow)
- GoReleaser for cross-platform builds
- Dependabot opens weekly PRs for `go.mod`, GitHub Actions, and `flake.lock` (see `.github/dependabot.yml`)

### PR Labels

PR labels decide the next version (`minorLabels` in `.tagpr`) and the release note categories (`.github/release.yml`).

- Write `Closes #N` in the PR body, one line per issue
- For a PR that closes no issue, add the kind label with `gh pr create --label` (see the `github-ops:labeling-github-issues` skill)
- `enhancement` bumps the minor version. Add `breaking-change` to a PR that breaks compatibility (also minor before 1.0)
- Label a PR that only changes CI or the dev environment `refactor`, not `enhancement`, so it does not bump the minor version

## Template Placeholders

| Placeholder | Replace With |
|-------------|--------------|
| `OWNER` | GitHub owner name |
| `REPO` | Repository name |
| `BINARY_NAME` | Executable name |
| `PROJECT_NAME` | Display name |
| `[YEAR]` | Copyright year |
