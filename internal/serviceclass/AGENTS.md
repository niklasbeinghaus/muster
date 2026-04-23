# internal/serviceclass/

## OVERVIEW

ServiceClass = prerequisite template. Implements `ServiceClassManagerHandler`. Describes how to bring a service online (start/stop/healthcheck tools + arg schema) without being a service itself.

## WHERE TO LOOK

| Task | File |
|------|------|
| API handler | `api_adapter.go` |
| Manager: availability, lifecycle tool check | `manager.go` |
| ServiceClass-backed instance state (largest file) | `instance.go` |
| Common base | `base.go` |
| CRD ↔ runtime conversion | `converters.go` |
| Shared types | `types.go` |

## CONVENTIONS

- **Availability** = all `lifecycleTools` (`start`, `stop`, `healthCheck`) currently exist in the aggregator. Compute from `api.GetAggregator()` snapshots; never from a stale cache.
- **Core-tools are always-available** per ADR-008: `core_serviceclass_*` tools bypass filtering (see `api_adapter.go:89, 91, 1125`).
- Instance creation goes through orchestrator — do NOT instantiate `Instance` from outside `manager.go`.
- Arg validation uses JSON schema declared on the ServiceClass; reuse `api.ParseRequest`.

## ANTI-PATTERNS

- Caching availability with a TTL. Tool landscape changes on server register/deregister — subscribe to `ToolUpdateEvent` instead.
- Skipping health checks to "speed things up" — orchestrator depends on honest health state.
- Creating instances without going through `OrchestratorHandler.CreateServiceClassInstance`.
