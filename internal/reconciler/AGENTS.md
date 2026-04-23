# internal/reconciler/

## OVERVIEW

Unified reconciliation loop for CRD state ↔ desired state. Two change sources: filesystem (`filesystem_detector.go`) and Kubernetes (`kubernetes_detector.go`). Single queue + three CRD-specific reconcilers.

## WHERE TO LOOK

| Task | File |
|------|------|
| Reconcile manager (API handler) | `api_adapter.go` + `manager.go` |
| Work queue + retry/backoff | `queue.go` |
| MCPServer reconciliation | `mcpserver_reconciler.go` |
| ServiceClass reconciliation | `serviceclass_reconciler.go` |
| Workflow reconciliation | `workflow_reconciler.go` |
| Detect filesystem YAML changes | `filesystem_detector.go` (fsnotify) |
| Detect K8s CRD changes | `kubernetes_detector.go` (informer) |
| Event bridge (state changes → reconcile) | `state_change_bridge.go` |

## CONVENTIONS

- Each reconciler implements the same interface pattern: `Reconcile(ctx, key) error` + `Enqueue(key)`.
- Both detectors enqueue into a **single shared queue** — same work dispatch regardless of source.
- Retries use exponential backoff from `queue.go`. Do not add per-reconciler retry logic.
- Reconciliation must be **idempotent** — identical input = identical result, no accumulated state.

## ANTI-PATTERNS

- Adding a fourth reconciler without a matching CRD type in `pkg/apis/muster/v1alpha1/`.
- Reconciling inline in the detector — always enqueue, never direct-call.
- Blocking the queue worker on network I/O without a context deadline.
- Conditional "skip if recently reconciled" hacks — enqueue is cheap; let the queue dedupe.
