# Session 1 — Concepts & Scaffold

**Goal:** understand what an operator is, and turn an empty folder into a valid
operator project with an API and a controller stub.

By the end you'll have run two scaffold commands and be able to say, roughly,
what a CRD, a Custom Resource, a controller, and reconcile are.

---

## 1. The one idea behind every operator

Kubernetes is a **control loop** machine. You declare *desired state* ("I want 3
replicas"), and controllers work continuously to make *actual state* match it. If
a pod dies, the Deployment controller notices actual ≠ desired and makes a new
one. You never told it to "create a pod" — you declared intent, and a controller
reconciled reality to match.

**An operator is you writing one of those controllers — for your own kind of
object.**

Our object: `PlatformService`. Our controller's job: whenever a `PlatformService`
exists, make sure a matching `ConfigMap` exists.

```
   PlatformService   (desired state: "I want a config with this message")
         │
     Controller      (your code: the reconcile loop)
         │
     ConfigMap       (actual state it creates/maintains)
```

## 2. The four words you need

- **CRD (CustomResourceDefinition):** teaches Kubernetes a *new kind of object*.
  Out of the box it knows `Pod`, `ConfigMap`, `Service`. A CRD registers
  `PlatformService` as a first-class kind, so `kubectl get platformservice`
  works. **A CRD is a schema — a new noun.**
- **Custom Resource (CR):** an *instance* of that kind — one actual
  `PlatformService` named `demo` with `spec.message: hello`.
  **CRD is the class; the CR is the object.**
- **Controller:** a long-running program that *watches* CRs and acts on them.
- **Reconcile:** the single function inside the controller that runs whenever a
  watched object changes. Its job: **make actual state match the spec.**

Keep this pairing in your head — everything else is detail:

| Term | Analogy | In our project |
|------|---------|----------------|
| CRD | a class definition | "what a PlatformService looks like" |
| CR | an object / instance | the `demo` PlatformService |
| Controller | a running worker | the process you'll `make run` |
| Reconcile | the worker's one method | "ensure the ConfigMap exists" |

## 3. Scaffold the project

You've already done these — this is the record of what they were and why.

🖥️ **Initialize the project** (creates `go.mod`, `cmd/main.go`, `Makefile`,
`config/`):

```bash
kubebuilder init --domain example.io --repo github.com/manugowda-art/learn
```

- `--domain example.io` → the suffix of our API group; it's why our CR's
  `apiVersion` will be `platform.example.io/v1alpha1`.
- `--repo github.com/manugowda-art/learn` → the Go module path (Go imports are
  path-based, so it must match the repo).

🖥️ **Create the API** (generates the CR *type* and the *controller* stub):

```bash
kubebuilder create api --group platform --version v1alpha1 --kind PlatformService
# Create Resource [y/n]  -> y   (the CRD schema / Go types)
# Create Controller [y/n] -> y  (the reconcile logic)
```

Those two prompts *are* the CRD-vs-controller split. `y` to both.

## 4. 🔬 Observe what you now have

The two files that matter for the rest of the course:

```
api/v1alpha1/platformservice_types.go          # the CRD schema, as Go structs
internal/controller/platformservice_controller.go   # the controller + Reconcile()
```

Everything else (`cmd/main.go`, `config/`, `Makefile`) is plumbing we'll touch
only when needed.

🖥️ Confirm the project compiles cleanly:

```bash
make build
```

If that succeeds, your scaffold is healthy.

---

## Checkpoint

You should now be able to answer:

1. What does a **CRD** add to a cluster? *(a new kind of object)*
2. What's the difference between a **CRD** and a **Custom Resource**? *(class vs
   instance)*
3. What is the **controller's** job? *(watch CRs and reconcile actual→desired)*

If those feel shaky, re-read section 2 — they're the foundation.

**Next:** [Session 2 — The API type & the CRD](./session-02-api-type-and-crd.md),
where you add your `message` field and watch it become a real
CustomResourceDefinition in the cluster.
