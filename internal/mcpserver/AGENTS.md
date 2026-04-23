# internal/mcpserver/

## OVERVIEW

MCP server process/client management. Implements `MCPServerManagerHandler`. Three client transports: stdio, SSE, streamable-http. Handles dynamic auth (token exchange, OAuth) per-server.

## WHERE TO LOOK

| Task | File |
|------|------|
| API handler | `api_adapter.go` |
| Transport-specific clients | `client_stdio.go`, `client_sse.go`, `client_streamable_http.go` |
| Dynamic-auth wrapper (OAuth / token exchange) | `client_dynamic_auth.go` |
| Client factory (selects transport) | `client_factory.go` |
| Credential storage adapter | `credentials_adapter.go` |
| OAuth token store adapter | `oauth_token_store_adapter.go` |
| CRD ↔ runtime conversion | `converters.go` |

## CONVENTIONS

- Selecting transport: driven by `MCPServerSpec.Type` in `pkg/apis/muster/v1alpha1/mcpserver_types.go`. Adding a transport requires: (1) `client_<kind>.go`, (2) factory branch, (3) CRD type enum update, (4) BDD scenario.
- Credentials resolve lazily at connect time (`client_dynamic_auth.go`) — never store plaintext in the in-memory server struct.
- Health state drives aggregator's auto-register/deregister (`internal/aggregator/event_handler.go`).

## ANTI-PATTERNS

- Direct `exec.Command` for stdio outside `client_stdio.go`. Centralize lifecycle here.
- Reusing HTTP client across servers with different auth. Each dynamic-auth client is per-server.
- Persisting secrets without going through `credentials_adapter.go` / `oauth_token_store_adapter.go`.
- Logging `MCPServerSpec.Env` — may contain secrets. Use `TruncateIdentifier` or redact.
