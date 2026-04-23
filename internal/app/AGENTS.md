# internal/app/

## OVERVIEW

Bootstrap + lifecycle. The ONLY place that knows about every service adapter. Ordering is hostile to mistakes — see below.

## WHERE TO LOOK

| Task | File |
|------|------|
| Change startup ordering | `services.go` (`InitializeServices`) |
| Application entry | `bootstrap.go` (`NewApplication`) |
| Run-mode dispatch | `modes.go` (`runOrchestrator`, SIGINT/SIGTERM handling) |
| Config structure | `config.go`; MCP-exposed config tools: `config_adapter.go` |

## CRITICAL ORDERING (do NOT reorder)

1. Load config (`config.LoadConfig`)
2. Init logging (`logging.InitForCLI`)
3. **Register ALL api adapters** via `*.Adapter.Register()` — before creating any API consumer
4. Create `OrchestratorAPI`, `ConfigAPI`
5. Start `StateChangeBridge` (captures events before producers fire)
6. Start `ReconcileManager` (must be ready before reconciliation requests)
7. Start `Orchestrator` (services start firing state-change events here)
8. Wait on SIGINT/SIGTERM; graceful shutdown in reverse

Break this ordering and consumers will call `api.Get*` → get `nil` → panic or silent no-op.

## CONVENTIONS

- Adapters register themselves; this package only invokes their `Register()`. Do not instantiate service structs here — let the service package own construction and expose a factory + adapter pair.
- `runOrchestrator` is the ONLY long-lived blocking call. Everything else is setup or teardown.
- Standalone modes (`agent`, `test`) bypass `runOrchestrator` and initialize a minimal subset.

## ANTI-PATTERNS

- Reading config from disk in `services.go`. Config must already be loaded in `bootstrap.go`.
- Starting Orchestrator before StateChangeBridge — events are dropped.
- `time.Sleep` for "waiting for service ready" — use the orchestrator's state events.
