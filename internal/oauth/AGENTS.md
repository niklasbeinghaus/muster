# internal/oauth/

## OVERVIEW

OAuth 2.1 proxy for **remote** MCP servers. Handles 401 challenges, PKCE, token exchange, session-scoped token storage. Separate from `internal/agent/oauth/` (which is client-side).

## WHERE TO LOOK

| Task | File |
|------|------|
| OAuth proxy server (large, cohesive) | `server.go` |
| API handler | `api_adapter.go` |
| Token storage (in-memory + Valkey) | `token_store.go`, `token_store_valkey.go` |
| Session auth store | `session_auth_store.go`, `session_auth_store_valkey.go` |
| RFC 8693 token exchange | `token_exchange.go` |
| OAuth client (upstream calls) | `client.go` |
| Flow manager / handler | `manager.go`, `handler.go` |
| UI templates | `templates/` |

## CRITICAL RULES

- **ADR-009**: tokens NEVER logged in plaintext. Use `logging.TruncateIdentifier` or `pkg/logging.TransportSessionID` attrs.
- **PKCE is mandatory** (RFC 7636 — `pkg/oauth/pkce.go`). Code verifier stays server-side.
- **Three-legged OAuth** only. No implicit flow.
- Session/token stores come in pairs: in-memory is canonical API; `*_valkey.go` is the persistence wrapper used in production.

## CONVENTIONS

- When adding an OAuth endpoint, also wire templates in `templates/` if it renders HTML.
- Error responses follow RFC 6749 section 5.2 shapes — do not invent custom error codes.
- Use `pkg/oauth.Client` for any upstream OAuth metadata/token calls — do not reimplement discovery.

## ANTI-PATTERNS

- Storing the raw client secret in session — always hashed/referenced.
- Bypassing PKCE "for simplicity" — reject.
- Logging the `code`, `code_verifier`, `access_token`, `refresh_token`, or `id_token` anywhere.
- Adding a new store without the Valkey variant when persistence matters.
