# internal/orchestrator/

## OVERVIEW

Service lifecycle state machine. Implements `ServiceManagerHandler`. Coordinates static services (from config) and dynamic ServiceClass-based instances. Emits state-change events consumed by aggregator + reconciler.

## WHERE TO LOOK

| Task | File |
|------|------|
| API handler | `api_adapter.go` |
| Orchestration loop + dependency ordering | `orchestrator.go` |
| Retry/backoff policy | `retry.go` |

## CONVENTIONS

- State enum lives in `internal/api/types.go` (`StateStopped/Starting/Running/Stopping/Error/Failed/Waiting/Retrying/Unreachable/AuthRequired/Connected/Disconnected/Unknown`). Orchestrator is the ONLY writer.
- Start order: respect `dependsOn`. If a dep is `Waiting`, enqueue a retry — do NOT block.
- Health state drives state transitions: `Unhealthy` → `Retrying` → `Failed` after threshold.
- State-change events flow through `internal/app`'s `StateChangeBridge` — started BEFORE the orchestrator in bootstrap ordering.

## ANTI-PATTERNS

- Writing state from outside the orchestrator. Other code reads via `api.Get*`.
- Firing events before `StateChangeBridge` is up — see `internal/app/AGENTS.md` ordering rules.
- `time.Sleep` in retry logic — use `retry.go`'s backoff.
- Cascade-starting dependents synchronously. Transitions are asynchronous via enqueue.
