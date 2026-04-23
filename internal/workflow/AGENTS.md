# internal/workflow/

## OVERVIEW

Workflow engine. Implements `WorkflowHandler`. Executes multi-step tool orchestrations with templating. **Tool name mapping: internal `action_<name>` ⇄ user-facing `workflow_<name>` (aggregator bridges).**

## WHERE TO LOOK

| Task | File |
|------|------|
| API handler (large, intentional) | `api_adapter.go` |
| Step runner, templating, output routing | `executor.go` |
| In-flight execution state | `execution_tracker.go` |
| Execution persistence | `execution_storage.go` |

## CONVENTIONS

- **Tool name**: internally all workflows are registered as `action_<workflow-name>`. Aggregator rewrites to `workflow_<workflow-name>` on exposure. Never expose `action_*` to users.
- **Templating** in step args uses `{{ .input.X }}`, `{{ .steps.<id>.result }}`, `{{ .steps.<id>.result.<json-path> }}`.
- **Outputs**: each step's `outputs` map projects result fields into subsequent steps' scope via JSON paths.
- **Conditional logic**: `condition` per step — evaluated before execution; falsy → skip.
- **Input schema** is declared on the workflow and validated by `api.ParseRequest` before any step runs.

## ANTI-PATTERNS

- Exposing `action_<name>` tools directly. Always route through aggregator rewrite.
- Mutating the workflow definition mid-execution. Definitions are immutable; runtime state lives in `execution_tracker.go`.
- Blocking on a step without a context deadline — workflow `timeout` must propagate to step context.
- Using `WorkflowNotFoundError{}` (legacy struct) — use `NewWorkflowNotFoundError(name)`.
