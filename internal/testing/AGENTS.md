# internal/testing/

## OVERVIEW

BDD framework. 167 scenario YAMLs in `scenarios/` are the **specification** — if one fails, fix the code, not the scenario.

## WHERE TO LOOK

| Task | File |
|------|------|
| Scenario runner + worker pool | `test_runner.go` |
| YAML load + schema validation | `scenario_loader.go` |
| Per-scenario muster-instance lifecycle + port alloc | `muster_manager.go` |
| MCP test client | `mcp_client.go` |
| Test-only helper tools (`test_*` prefix) | `test_tools.go` |
| Reporter (human + structured JSON) | `structured_reporter.go` |
| Scenario + step type definitions | `types.go` |
| Mock clock, mock OAuth, etc. | `mock/` |
| Scenario YAMLs (167) | `scenarios/*.yaml` |
| OAuth/credential fixtures | `fixtures/oauth/` |

## SCENARIO CONVENTIONS

- **Filename**: `<concept>-<action>[-detail].yaml` (concept ∈ {mcpserver, workflow, serviceclass, service, auth, behavior, …}).
- **Structure**: `name`, `category`, `concept`, `tags`, `timeout`, `description`, optional `pre_configuration` (mcp_servers/workflows/service_classes/services/mock_oauth_servers), `steps[]`, optional `cleanup[]`.
- **Template refs**: `{{ .steps.<id>.result }}` / `{{ .steps.<id>.result.<json-path> }}`.
- **Retries**: per-step `retry: {count, delay, backoff_multiplier}`.
- **Per-user steps**: `as_user: <name>` to test multi-user flows.
- **State waits**: `expected.wait_for_state: <state>` polls until match or timeout.

## EXECUTION MODEL

- Every scenario gets its OWN `muster serve` on unique port: `base_port + offset` (default base 18000; override `--base-port 30000`).
- Parallel workers: `--parallel N` (cap 50). Worker-per-scenario channel model.
- `--fail-fast` stops scheduling but lets in-flight workers finish cleanly.
- `test_*`-prefixed tools are handled in-process by the runner — they are NOT forwarded to the MCP server.
- `--generate-schema` round-trips the aggregator's tool schema to `schema.json`.

## ANTI-PATTERNS

- Using `time.Sleep` in scenarios or helpers. Use retries + state waits + mock clock (`mock/clock.go`).
- Hand-editing `schema.json` to match a scenario. Regenerate instead.
- Modifying a scenario to make it pass. The scenario is the spec; fix the code.
- Sharing state across scenarios. Each scenario is isolated (own instance, own port, own temp config).
