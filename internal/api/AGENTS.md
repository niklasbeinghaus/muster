# internal/api/

## OVERVIEW

Service locator hub. Defines 14 handler interfaces. **Depends on NO other internal package** — this is the acyclic anchor.

## WHERE TO LOOK

| Task | File |
|------|------|
| Add handler interface | `handlers.go` (declare interface + `Register<Name>` + `Get<Name>` pair) |
| Auth/OAuth handlers | `auth_handler.go`, `oauth.go`, `secret_credentials.go` |
| Per-domain interface + types | `aggregator.go`, `workflow.go`, `serviceclass.go`, `mcpserver.go`, `orchestrator.go`, `teleport.go`, `events.go`, `metatools.go`, `config.go`, `service.go`, `serviceinstance.go` |
| Request parsing | `requests.go` (`ParseRequest` — used by all adapters to validate tool args) |
| Shared types | `types.go` (`ToolMetadata`, `ArgMetadata`, `CallToolResult`, `ToolUpdateEvent`, state/health constants) |
| Error types | `errors.go` (use `NewWorkflowNotFoundError`, NOT legacy `WorkflowNotFoundError`) |
| Central constants | `constants.go` |

## THE 14 HANDLERS

`ServiceRegistryHandler`, `ServiceManagerHandler`, `AggregatorHandler`, `ConfigHandler`, `WorkflowHandler`, `ServiceClassManagerHandler`, `MCPServerManagerHandler`, `EventManagerHandler`, `ReconcileManagerHandler`, `TeleportClientHandler`, `MetaToolsHandler`, `AuthHandler`, `OAuthHandler`, `SecretCredentialsHandler`.

Each has matching `Register*` (called by adapter) and `Get*` (called by consumer). All accesses gated by `handlerMutex` (RWMutex).

## CONVENTIONS

- **Imports**: ONLY stdlib, `pkg/*`, and Kubernetes API types. Importing any `internal/*` package is a regression.
- **Adding a handler** requires: (1) interface in a topical file here, (2) `Register<Name>` + `Get<Name>` in `handlers.go`, (3) matching `api_adapter.go` in the service package that calls `api.Register<Name>(a)` from its `Register()` method, (4) `app/services.go` calls that `Register()` BEFORE any consumer invocation.
- **Tool update events**: publish via `PublishToolUpdateEvent(ToolUpdateEvent)`; subscribe via `SubscribeToToolUpdates(ToolUpdateSubscriber)`. Subscriber callbacks run in goroutines — make them safe.
- **Deprecated symbols kept for compat**: `RegisterConfigHandler` → use `RegisterConfig`; `GetConfigHandler` → use `GetConfig`; `WorkflowNotFoundError` legacy struct → use constructor.

## ANTI-PATTERNS

- Importing `internal/workflow`, `internal/mcpserver`, etc. here. **This package is the boundary.** Any import that creates a cycle is a bug.
- Putting business logic in handler methods. Handlers are interface declarations only; logic lives in the service package.
- Holding `handlerMutex` across subscriber callbacks — dispatch in goroutines.
