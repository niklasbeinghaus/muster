# MUSTER KNOWLEDGE BASE

**Generated:** 2026-04-23
**Commit:** bc759cc
**Branch:** main

## OVERVIEW

Universal control plane and meta-MCP server aggregator. Go 1.25.5 (toolchain 1.26.2), Cobra CLI, Kubernetes client-go, mark3labs/mcp-go v0.49.0. Module: `github.com/giantswarm/muster`.

## STRUCTURE

```
muster/
├── cmd/                    # 31 CLI subcommands (serve, agent, test, create, get, list, auth, ...)
├── internal/               # 21 packages; api/ is the mandatory service locator hub
│   ├── api/                # Handler interfaces; imports NO other internal package
│   ├── app/                # Bootstrap; registers adapters before API consumers run
│   ├── aggregator/         # Meta-MCP server (SSE/stdio/streamable-http transports)
│   ├── agent/              # MCP client, REPL, stdio MCP-server mode for IDEs
│   ├── oauth/              # OAuth 2.1 proxy for remote MCP servers
│   ├── reconciler/         # Unified reconcile loop (filesystem + Kubernetes)
│   ├── testing/            # BDD framework + 167 scenario YAMLs
│   ├── mcpserver/ workflow/ serviceclass/ orchestrator/
│   ├── metatools/ teleport/ events/ services/ reconciler/
│   └── cli/ config/ client/ context/ server/ template/
├── pkg/                    # PUBLIC API (apis/, logging/, oauth/, strings/)
│   └── apis/muster/v1alpha1/  # CRDs: MCPServer, ServiceClass, Workflow
├── helm/muster/            # Helm chart + unittest
├── internal/testing/scenarios/  # 167 YAML BDD scenarios (truth source)
├── schema.json             # GENERATED - do not edit manually
├── main.go                 # 11 lines; cmd.SetVersion + cmd.Execute
└── Makefile + Makefile.*.mk
```

## WHERE TO LOOK

| Task | Location |
|------|----------|
| Add a new CLI subcommand | `cmd/<name>.go` + register in `cmd/root.go` init() |
| Add a service | `internal/<service>/api_adapter.go` implementing handler from `internal/api/handlers.go` |
| Add handler interface | `internal/api/handlers.go` + matching `Register*`/`Get*` functions |
| Add BDD scenario | `internal/testing/scenarios/<concept>-<action>.yaml` |
| Add MCP server type | `pkg/apis/muster/v1alpha1/mcpserver_types.go` + regenerate CRDs |
| Debug tool routing | `internal/aggregator/server.go` + `internal/aggregator/registry.go` |
| Debug OAuth flow | `internal/oauth/server.go` + ADR-004, ADR-008, ADR-009 |
| Service locator decision | `docs/explanation/decisions/001-api-service-locator.md` |

## CODE MAP

| Symbol | Type | Location | Role |
|--------|------|----------|------|
| `main` | func | `main.go:8` | Entry - calls `cmd.Execute()` |
| `Execute` | func | `cmd/root.go` | Cobra root; exit codes 0/1/2/3 |
| `NewApplication` | func | `internal/app/bootstrap.go` | Load config, init logging, call InitializeServices |
| `InitializeServices` | func | `internal/app/services.go` | Register ALL api adapters BEFORE consumers; order-critical |
| `runOrchestrator` | func | `internal/app/modes.go` | Start StateChangeBridge → Reconciler → Orchestrator, SIGINT/SIGTERM |
| `RegisterXxx` / `GetXxx` | 14 pairs | `internal/api/handlers.go` | Thread-safe service locator (RWMutex) |
| `AggregatorServer` | struct | `internal/aggregator/server.go` (2899 lines) | Multi-transport MCP server + tool routing |
| `ServerRegistry` | struct | `internal/aggregator/registry.go` | Name prefixing: `{musterPrefix}_{serverPrefix}_{originalName}` |
| `TestRunner` | struct | `internal/testing/test_runner.go` | Parallel worker pool; per-scenario muster instance |

## CONVENTIONS (deviations from stdlib/community)

- **Module**: `github.com/giantswarm/muster` (goimports `-local` flag uses this)
- **Go version**: 1.25.5, toolchain 1.26.2
- **File size**: Keep under 400 lines. Refactor larger files EXCEPT intentionally-cohesive giants (`aggregator/server.go` 2899 lines, `oauth/server.go`, `testing/muster_manager.go`)
- **Package docs**: Every package MUST have `doc.go` (4 known gaps: `internal/template`, `internal/agent/commands`, `internal/services/aggregator`, `internal/services/mcpserver`)
- **Error wrap**: `fmt.Errorf("context: %w", err)` — always preserve chain
- **Schema.json**: GENERATED via `muster test --generate-schema`. DO NOT hand-edit.
- **CRDs**: Regenerate via `make generate-crds` (see `Makefile.crd.mk`). `zz_generated.deepcopy.go` is auto-generated.
- **goimports**: `goimports -local github.com/giantswarm/muster -w .` (grouped imports)

## ANTI-PATTERNS (THIS PROJECT — BLOCKING)

- **NEVER import `workflow`, `mcpserver`, `serviceclass`, `service`, `orchestrator`, `oauth`, `teleport`, `reconciler`, `events`, `metatools` packages directly.** Use `api.GetXxx()` from `internal/api`.
- **NEVER use `time.Sleep` in tests.** Never use timers to paper over race conditions. Use dependency injection for clocks (`internal/testing/mock/clock.go`).
- **NEVER edit `schema.json` manually.** Regenerate.
- **NEVER log tokens/secrets in plaintext** (see `pkg/oauth/`, ADR-009). Use `logging.TruncateIdentifier`.
- **NEVER modify a failing BDD scenario to make it pass.** Fix the code — scenarios are the spec.
- **NEVER use `action_<workflow-name>` in user-facing code.** Public name is `workflow_<workflow-name>`; aggregator maps between them.
- **NEVER skip `api_adapter.go.Register()` at app startup.** Adapters MUST register before any consumer calls `api.Get*`.

## UNIQUE STYLES

- **Service Locator Pattern (mandatory)**: `internal/api` depends on NO other internal package. 14 handler interfaces; 10 packages ship `api_adapter.go`. Details: ADR-001.
- **Workflow tool name mapping**: internal `action_<name>` ⇄ user-facing `workflow_<name>` (aggregator bridges).
- **Core tools always visible** per ADR-008: `core_auth_*`, `core_mcpserver_*`, `core_serviceclass_*` bypass filtering.
- **Auth-required servers contribute NO tools** per ADR-008 (registry.go:281, 300).
- **BDD-as-spec**: 167 YAMLs in `internal/testing/scenarios/` define expected behavior. Per-scenario isolated `muster serve` on unique port (`--base-port` default 18000).
- **Deny-by-default destructive tools**: kubectl apply/delete, helm install/uninstall, flux ops blocked unless `--yolo`.
- **Transport-selectable aggregator**: SSE, stdio, streamable-http simultaneously.

## COMMANDS

```bash
# Build/install (run after EVERY Go change)
make build && go install

# Format (before every commit)
goimports -local github.com/giantswarm/muster -w . && go fmt ./...

# Quality gates
make test        # go test -race -cover ./...
make lint        # golangci-lint (gosec + goconst, 15m)
make vet
make govulncheck

# BDD
muster test --scenario <name> --verbose --debug
muster test --parallel 50 --base-port 30000

# Helm
make helm-lint
make helm-test

# Release validation
make release-dry-run-fast  # linux/amd64 only, ~6min faster
```

## NOTES

- `CLAUDE.md` is a symlink to this file — Claude Code reads either name. `.cursor/rules/architecture.mdc` mirrors the same rules with Cursor-specific framing.
- Config discovery order: `--config-path` > `./.muster/config.yaml` > `~/.config/muster/config.yaml`.
- Entity YAMLs live in `{configPath}/{workflows,mcpservers,serviceclasses,services}/`.
- Exit codes: `0=ok`, `1=error`, `2=auth required`, `3=auth failed`.
- App bootstrap is **order-critical**: register adapters → create APIs → start StateChangeBridge → start ReconcileManager → start Orchestrator.
- All `zz_generated.*.yaml` files in `.github/workflows/` are managed by `devctl`; don't edit by hand.
