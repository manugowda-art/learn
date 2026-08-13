# Session 14 — Observability & Operations

**Goal:** understand the operational machinery Kubebuilder already gave you —
metrics, health probes, leader election — and add one custom metric.

**New concepts:** Prometheus metrics, probes, leader election, graceful shutdown.

---

## 1. You already have more than you think

Open `cmd/main.go` and skim it. Kubebuilder wired up production-grade operations
for you:

- **Metrics server** — exposes `/metrics` in Prometheus format.
- **Health/readiness probes** — `/healthz` and `/readyz` endpoints.
- **Leader election** — flag `--leader-elect`; ensures only one replica reconciles
  at a time.
- **Graceful shutdown** — the manager stops cleanly on SIGTERM.

Let's understand each, then add a custom metric.

## 2. Metrics — free ones and custom ones

controller-runtime already publishes per-controller metrics: reconcile counts,
errors, queue depth, reconcile latency. That's often *enough* to run an operator.

🔬 See them (with the operator running via `make run`, in another terminal):

```bash
# The metrics endpoint is protected by default; the simplest peek is the
# controller-runtime metrics via the manager's bind address. For a quick local
# look, temporarily set metrics bind to :8080 in main.go, then:
curl -s http://localhost:8080/metrics | grep controller_runtime_reconcile_total
```

**Add a custom metric** — count how many ConfigMaps you've reconciled:

📄 Create `internal/controller/metrics.go`:

```go
package controller

import (
	"github.com/prometheus/client_golang/prometheus"
	"sigs.k8s.io/controller-runtime/pkg/metrics"
)

var configMapsReconciled = prometheus.NewCounter(prometheus.CounterOpts{
	Name: "platformservice_configmaps_reconciled_total",
	Help: "Total number of ConfigMap reconciliations performed.",
})

func init() {
	// Register with controller-runtime's Prometheus registry.
	metrics.Registry.MustRegister(configMapsReconciled)
}
```

📄 In `Reconcile`, after a successful `CreateOrUpdate`, increment it:

```go
	configMapsReconciled.Inc()
```

### 🧠 Go note — `init()` and package-level vars

`var configMapsReconciled = …` is a **package-level variable** — created once when
the package loads. `func init()` runs automatically at load time (you saw one in
`platformservice_types.go` registering the scheme). Together they register the
metric exactly once, before any reconcile runs.

🔬 After some reconciles, your counter appears at `/metrics`:

```bash
curl -s http://localhost:8080/metrics | grep platformservice_configmaps_reconciled_total
```

## 3. Health & readiness probes

The manager serves `/healthz` (is the process alive?) and `/readyz` (is it ready
to work?). When you `make deploy`, the Deployment is configured with liveness and
readiness probes pointing at these, so Kubernetes restarts a wedged operator and
holds traffic until it's ready. You get self-healing *for the operator itself*.

## 4. Leader election — safe multi-replica

If you run 2+ replicas of the operator for availability, you do **not** want both
reconciling the same object (double work, races). **Leader election** solves it:
replicas race to hold a Lease; only the leader reconciles; if it dies, another
takes over in seconds.

It's already implemented — just enable the flag. In `config/manager/manager.yaml`
the args include `--leader-elect`. 🔬 With it on and 2 replicas, check:

```bash
kubectl get lease -n learn-system
```

You'll see the Lease object recording the current leader.

## 5. Graceful shutdown

On SIGTERM (e.g., during `kubectl delete`/rollout), the manager stops accepting
new work, lets in-flight reconciles finish, and exits. You don't code this — but
know it's why a well-behaved operator doesn't leave objects half-reconciled during
upgrades. Keep individual reconciles *short and idempotent* so shutdown is always
clean.

## 6. The operational mindset

An operator is a long-running production service. The four pillars above —
metrics, probes, leader election, graceful shutdown — are what make it *operable*.
Kubebuilder gives them to you; your job is mostly to **not break them** and to add
domain-specific metrics/events where they help humans understand what your
operator is doing.

---

## Checkpoint

1. Name two metrics you get for free from controller-runtime. *(reconcile
   total/errors, reconcile latency, queue depth — any of these)*
2. What problem does leader election solve? *(prevents multiple replicas from
   reconciling the same object concurrently)*
3. Why do liveness/readiness probes matter for the operator itself? *(Kubernetes
   restarts a hung operator and withholds it until ready — self-healing)*

---

## ✅ You've finished Part III

Your operator is now deployable in-cluster with least-privilege RBAC, validated by
webhooks, covered by envtest, and observable/operable in production. It's a
*shippable* operator.

**Next:** [Part IV — Advanced API & capstone](./session-15-api-evolution.md):
evolving your API across versions, then managing real workloads, packaging, and a
capstone.
