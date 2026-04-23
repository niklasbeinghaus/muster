# internal/agent/

## OVERVIEW

MCP client + interactive REPL + stdio MCP-server mode (for IDE integration: Cursor/VSCode/Claude Desktop).

## WHERE TO LOOK

| Task | File |
|------|------|
| MCP client (SSE + streamable-http transports) | `client.go` |
| REPL loop + command dispatch | `repl.go` + `repl_completers.go` |
| Modular REPL commands | `commands/*.go` (one file per command: `call`, `list`, `describe`, `filter`, `workflow`, `context`, `notifications`, `prompt`, `get`, `help`, `exit`) |
| Stdio MCP-server mode (`muster standalone` / `agent --mcp-server stdio`) | `server_mcp.go` + `server_mcp_auth.go` + `server_upgrade.go` |
| Proactive auth status polling (ADR-008) | `auth_poller.go` + `auth_wrapper.go` |
| OAuth flow (browser + callback + token store) | `oauth/` subdirectory |
| Logger modes (simple / JSON-RPC / verbose) | `logger.go` |
| Output formatters (human/JSON) | `formatters.go` |
| Built-in test MCP server | `test_mcp_server.go` + `test_mcp_handlers.go` |

## CONVENTIONS

- **Command interface** in `commands/interface.go` — every REPL command implements it; register in `repl.go`'s command map.
- `commands/` subdirectory is **missing a `doc.go`** — add one if you extend it.
- Transport capability gating: SSE enables notifications (`notifications` command), streamable-http does not. Check transport before advertising features.
- Tool cache in `client.go` is thread-safe; diff detection powers REPL's "tools updated" display.
- Workflow commands use `workflow_<name>` form (user-facing). Do NOT expose `action_<name>`.

## ANTI-PATTERNS

- Adding REPL features without a matching `commands/<name>_command.go` file — keeps registry single-source.
- Blocking REPL on network calls — use context with timeout + notifications channel.
- Persisting OAuth tokens outside `oauth/agent_token_store.go` — single token-store abstraction only.
- Logging raw tokens — route through `logging.TruncateIdentifier` per ADR-009.
