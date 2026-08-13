# Session 18 — Capstone

**Goal:** design and ship a small operator of *your own*, start to finish, using
every pattern from the course. No hand-holding code this time — a brief, a
checklist, and the mindset to work independently.

This is where "I followed a tutorial" becomes "I can build operators."

---

## 1. Pick a problem worth automating

Choose something real from your SAP BTP / platform world. Good capstone operators
share a shape: *"when a user declares X, keep a set of Kubernetes objects
correct."* Ideas, from smaller to larger:

- **`ConfigPolicy`** — ensures every namespace with a given label has a standard
  ConfigMap/NetworkPolicy present and correct.
- **`ScheduledScaler`** — scales a target Deployment between min/max on a
  time-of-day schedule (uses `RequeueAfter`).
- **`ManagedApp`** — your Session 16 operator, extended: Deployment + Service +
  ConfigMap + Ingress, with health rolled up into status.
- **`TenantNamespace`** — creates a namespace with preset ResourceQuota,
  LimitRange, and RBAC when a `Tenant` CR is created.

Pick the smallest one that still teaches you something new. Scope tight.

## 2. Design before you code

Write a one-page design (a `DESIGN.md` in your repo). Answer:

- **API:** what does the `spec` look like? What's the *desired state* a user
  declares? What goes in `status`?
- **Owned objects:** which Kubernetes resources will the controller create/manage?
  (These get owner references + `.Owns`.)
- **Reconcile:** in plain English, what does "make actual match desired" mean for
  this resource, step by step?
- **Edge cases:** what happens on delete (finalizer needed?), on invalid spec
  (marker or webhook?), on external failure (requeue?).

If you can't describe reconcile in a paragraph, the scope is still too big.

## 3. Build it — the checklist

Work the same path the course took you through:

- [ ] `kubebuilder create api` for your kind
- [ ] Define `spec` (with validation markers) and `status` (with conditions)
- [ ] `make manifests generate && make install`
- [ ] Write `Reconcile` with `CreateOrUpdate` + `SetControllerReference` per owned
      object, each in its own helper
- [ ] `.Owns(...)` every managed type in `SetupWithManager`
- [ ] Set status + conditions; emit events; log with structure
- [ ] Handle errors/requeue correctly; add a finalizer if you have external cleanup
- [ ] Add the RBAC markers your code needs; `make manifests`
- [ ] Write an envtest that proves the core behavior (`make test`)
- [ ] `make docker-build` + `make deploy` and verify it works in-cluster
- [ ] `make build-installer` so it's installable in one command
- [ ] Write a README: what it does, the API, how to install, an example

## 4. Verify like you learned to

For each managed object, run the four experiments from Session 4:

1. Delete a child → does it heal?
2. Edit a child by hand → does it revert?
3. Change the spec → does actual follow?
4. Restart / redeploy the operator → any damage? (should be none)

If all four behave, you have a correct, idempotent, self-healing operator.

## 5. What "done" looks like

- One `kubectl apply` of your CR produces the right objects.
- `kubectl get <yourkind>` shows meaningful status columns.
- `kubectl describe` shows events that explain what happened.
- `kubectl delete` cleans everything up.
- `make test` is green.
- A newcomer can install it from your README in under five minutes.

---

## Where to go next

You now understand operators from the API down to the reconcile loop. To go
deeper:

- **Read real controllers.** The [Kubernetes controllers](https://github.com/kubernetes/kubernetes/tree/master/pkg/controller)
  and projects like cert-manager and Prometheus Operator are the same patterns at
  scale. You can read them now.
- **controller-runtime docs & the [Kubebuilder book](https://book.kubebuilder.io/).**
  Revisit with your new context — it'll read completely differently.
- **Sharpen Go as you go.** You've learned Go *through* operators; fill gaps
  (generics, testing, concurrency) driven by real needs, the same way.
- **Contribute.** Find a small issue in a cloud-native project written in Go and
  fix it. Reading + fixing real operator code is the fastest way to advance.

---

## ✅ Course complete

You started not knowing what a CRD was. You now can design an API, write a
reconcile loop, make it correct and idempotent, report status, handle deletion,
deploy with least-privilege RBAC, test it, make it observable, evolve its API, and
package it for others — the full craft of a Kubernetes operator engineer.

Build the capstone. Then build the thing your team actually needs. That's the
whole point. 🚀
