# Kubernetes Operators — Beginner → Advanced

A self-paced course that teaches you Kubernetes Operators by **building one real
operator and growing it**, not by studying Go or Kubernetes theory in the
abstract. You learn each concept at the moment you need it to make the next thing
work.

- **Your setup:** Mac + OrbStack (local Kubernetes), Go, Kubebuilder v4.
- **Your project:** a `PlatformService` custom resource that a controller
  reconciles into a `ConfigMap`. We start there and keep extending it.
- **Session length:** ~1–2 hours each. Do them in order.

## The learning loop (every session uses it)

> **Explain briefly → you build → run it → observe → break it → debug → explain what happened**

Rules this course sticks to:

- **Minimal.** No feature appears before you need it. No Deployment, Service,
  webhook, finalizer, or CI until the session that's about it.
- **Understand every line.** Code is shown in small pieces, each explained.
- **Go on demand.** Go concepts are taught inline, only when the current task
  needs them.
- **Break it on purpose.** You'll delete and corrupt things to see how
  Kubernetes reacts — that's where the real understanding lives.

## How to read the code blocks

- 🖥️ **command** blocks = run on your Mac.
- 📄 **file** blocks = code to type into a file (path is given above the block).
- 🧠 **Go note** = a just-in-time explanation of a Go concept.
- 🔬 **Observe** = what to look at and what you should see.

---

## The roadmap

### Part I — The smallest real Operator  *(foundations)*
1. [Concepts & scaffold](./session-01-concepts-and-scaffold.md) — CRD, CR, controller, reconcile, desired vs actual state; `kubebuilder init` + `create api`
2. [The API type & the CRD](./session-02-api-type-and-crd.md) — add `spec.message`; generate & install the CRD; inspect it; apply your first Custom Resource
3. [The reconcile loop](./session-03-reconcile-into-configmap.md) — write `Reconcile` to create a ConfigMap; owner references; `make run`; watch it work
4. [The four experiments](./session-04-experiments.md) — delete the ConfigMap, edit it, change the message, restart the operator: predict → observe → explain
5. [What really happened](./session-05-what-really-happened.md) — level-triggered reconciliation, watches, owner references, idempotency — the mental model that makes operators click

> ✅ **Gate:** don't move to Part II until you can explain, in your own words,
> the 7 checkpoints listed at the end of Session 5.

### Part II — Making it correct  *(intermediate)*
6. [Idempotency & updates](./session-06-idempotency-and-updates.md) — `CreateOrUpdate`; make the operator fix drift (revert manual edits, apply message changes)
7. [Status & conditions](./session-07-status-and-conditions.md) — report observed state back into `.status`; the status subresource
8. [Events & proper logging](./session-08-events-and-logging.md) — emit Kubernetes events; structured logging with `logr`
9. [Requeue, retries & errors](./session-09-requeue-and-errors.md) — what `Reconcile`'s return values mean; error-handling patterns; backoff
10. [Finalizers](./session-10-finalizers.md) — run cleanup logic before a resource is deleted

### Part III — Running for real  *(advanced)*
11. [RBAC & deploying in-cluster](./session-11-rbac-and-deploy.md) — RBAC markers, ServiceAccount; build an image with OrbStack; `make deploy`
12. [Admission webhooks](./session-12-webhooks.md) — validating & defaulting your Custom Resource
13. [Testing operators](./session-13-testing.md) — `envtest`; unit-testing `Reconcile`
14. [Observability & operations](./session-14-observability.md) — metrics, health/readiness probes, leader election

### Part IV — Advanced API & capstone
15. [API evolution](./session-15-api-evolution.md) — multiple versions, conversion webhooks, printer columns, validation markers
16. [Managing real workloads](./session-16-real-workloads.md) — extend `PlatformService` to own a `Deployment` + `Service`
17. [Packaging & distribution](./session-17-packaging.md) — Kustomize overlays, bundling, multi-arch images, intro to OLM
18. [Capstone](./session-18-capstone.md) — design & ship your own small operator end-to-end

> All 18 sessions are written and build on one another. Do them in order — the
> code in each session assumes the code from the one before. If anything doesn't
> compile or behave as described, that's a great thing to bring back and debug
> together.

---

## Getting these files onto your Mac

They live in this repo under `docs/operator-course/`. On your Mac:

```bash
cd ~/dev/platform-operator-lab
git add -A && git commit -m "scaffold operator"   # save your kubebuilder scaffold first
git pull --rebase                                  # pull in the course docs
```

You can also just read them on GitHub. Start with
[Session 1](./session-01-concepts-and-scaffold.md).
