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
