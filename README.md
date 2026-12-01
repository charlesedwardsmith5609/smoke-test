# smoke-test

A minimal Go scaffold used to smoke-test the agent-pairing-kit setup: working agreements,
validation gate and cross-model review scripts.

`main.go` is intentionally empty (`func main() {}`); there is no application code yet.

## Layout

| Path | Purpose |
|---|---|
| `main.go`, `go.mod` | Empty Go module (`smoke-test`, Go 1.27.0) |
| `CLAUDE.md`, `AGENTS.md` | Pairing-mode working agreements (identical copies) |
| `.cursor/rules/pairing-mode.mdc` | The same agreements as a Cursor rule |
| `.claude/commands/` | `check` and `cross-review` slash commands |
| `.github/` | `workflows/ci.yml` (CI) and `dependabot.yml` |
| `scripts/` | `check` (validation gate) and `cross-review` scripts, in `.sh` and `.ps1` |
| `skills/` | `go-network-service.md` and `review-checklist.md` guidance |

## Usage

```bash
bash scripts/check.sh          # validation gate (macOS / Linux / WSL)
bash scripts/cross-review.sh   # cross-model review of the current diff
```

On Windows use `pwsh -NoProfile -File scripts/check.ps1` and `scripts/cross-review.ps1`.

`cross-review` sends the current diff to a different AI provider and needs `OPENAI_API_KEY` or
`ANTHROPIC_API_KEY`. Review output is written to `.reviews/`, which is gitignored.

## Build and test

`go.mod` declares `go 1.27.0`, so building needs Go 1.27.0 or newer (an older `go` command
fetches that toolchain automatically unless `GOTOOLCHAIN=local` is set).

```bash
go build ./... && go vet ./... && go test -race ./...
```

There are no tests yet. `go test` reports `[no test files]`.

## CI and Dependabot

`.github/workflows/ci.yml` runs on pushes to `main` and on pull requests, with `permissions: contents: read`.
It installs Go from `go.mod`, then checks `gofmt`, runs `go vet ./...` and `go test -race ./...`.
Action versions are pinned to commit SHAs.

`.github/dependabot.yml` checks the `gomod` and `github-actions` ecosystems weekly, with a 7-day
cooldown before a new release is proposed. The module has no dependencies yet, so for now only
the Actions updates have anything to act on.
