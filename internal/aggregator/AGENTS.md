# internal/aggregator/

## OVERVIEW

Meta-MCP server. Multi-transport (SSE, stdio, streamable-http simultaneously). 37 files — intentionally large because tool routing + session + auth + capability caching are tightly coupled.

## WHERE TO LOOK

| Task | File |
|------|------|
| HTTP/MCP server + tool routing | `server.go` (2899 lines — intentional, do not split) |
| Server lifecycle + OAuth proxy | `manager.go` |
| Registration + **name prefixing** (`{musterPrefix}_{serverPrefix}_{original}`) | `registry.go` |
| Meta-tool generation (`list_tools`, `call_tool`, `describe_tool`) | `tool_factory.go` |
| Destructive-tool blocking | `denylist.go` (override via `--yolo` flag) |
| Auth tools (`core_auth_*`) | `auth_tools.go`, `auth_resource.go`, `auth_rate_limiter.go`, `auth_metrics.go` |
| Per-session state | `session_auth_store{,_valkey}.go`, `session_connection_pool.go` |
| Per-user OAuth capability cache | `capability_store{,_valkey}.go` |
| Auto-register/deregister on health change | `event_handler.go` |
| Real-time upstream capability updates | `notification_subscriber.go` |

## CRITICAL RULES (ADR-008)

- **Auth-required servers contribute ZERO tools** until user authenticates (`registry.go:281, 300`).
- **Core tools ALWAYS visible**: `core_auth_*`, `core_mcpserver_*`, `core_serviceclass_*`, meta-tools bypass all filtering.
- **Workflow tool name bridge**: aggregator rewrites `workflow_<name>` ⇄ `action_<name>` when routing to workflow handler.
- **Valkey stores are OPTIONAL**: in-memory variants are canonical; `*_valkey.go` wraps for persistence when configured.

## CONVENTIONS

- Two mutexes in `registry.go` (`mu` for servers, `nameMu` for mappings) — ALWAYS acquire in that order to avoid deadlock.
- Session capability cache is **on-demand populated** per user — never pre-populate for auth-required servers.
- Rate limiter is per-user; cap is per `auth_rate_limiter.go` — test any changes with `auth_rate_limiter_test.go`.

## ANTI-PATTERNS

- Splitting `server.go` for "file size" — its cohesion is the point. The 400-line rule does not apply.
- Adding a new destructive tool without denylist entry. Default-deny is the rule.
- Caching tools for auth-required servers before user auth completes.
- Exposing `action_<name>` tools directly to MCP clients — MUST be rewritten to `workflow_<name>`.
