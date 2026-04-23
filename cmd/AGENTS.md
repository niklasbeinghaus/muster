# cmd/

## OVERVIEW

Cobra CLI subcommand implementations. Each `*.go` file is a self-registering subcommand that calls into `internal/app` or `internal/api`. No business logic lives here.

## WHERE TO LOOK

| Task | File |
|------|------|
| Wire new subcommand | `root.go` (registers via `init()`); add new `<name>.go` next to it |
| Start the control plane | `serve.go` → `app.NewApplication()` |
| MCP client / REPL / stdio MCP-server | `agent.go` + `standalone.go` |
| BDD runner | `test.go` (flags: `--scenario`, `--parallel`, `--base-port`, `--debug`, `--generate-schema`) |
| Resource CRUD | `create.go`, `get.go`, `list.go`, `start.go`, `stop.go` |
| Tool invocation | `call.go` |
| OAuth | `auth.go`, `auth_login.go`, `auth_status.go`, `auth_helpers.go` |
| Muster context switch (kubectl-style) | `context.go` |
| Self-update | `selfupdate.go` |
| Exit-code helpers | `root.go` (0=ok, 1=err, 2=auth-required, 3=auth-failed) |

## CONVENTIONS

- **Each subcommand file must self-register** in its own `init()` via `rootCmd.AddCommand(...)`. No central registration list.
- **No direct internal-package imports** (except `internal/app`, `internal/api`, `internal/cli`). Respect the service locator boundary.
- **Flag parsing**: use Cobra flags + Viper where env overrides apply (see `serve.go` for `--config-path`, `--debug`, `--yolo`).
- **Exit codes are meaningful** — return `cmd.AuthRequiredError` / `cmd.AuthFailedError` sentinel errors to get codes 2/3.
- `standalone.go` = `agent --mcp-server stdio` preset for IDE configs (Cursor/VSCode).

## ANTI-PATTERNS

- Do NOT put reconciler/workflow/aggregator logic in `cmd/`. Route through `api.Get*`.
- Do NOT call `os.Exit` directly — return errors; `root.Execute()` translates to exit codes.
- Do NOT add `time.Sleep` for "waiting for server" — poll health endpoints.
