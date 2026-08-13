# Session 10 — Finalizers

**Goal:** run cleanup logic *before* Kubernetes deletes your resource — for work
that owner-reference garbage collection can't do (external systems, ordered
teardown, logging).

**Go you'll meet:** early returns and control flow around a two-phase lifecycle.

---

## 1. Why finalizers exist

Owner references handle cleanup of *Kubernetes objects you own* (Session 4 bonus:
delete the PlatformService → the ConfigMap vanishes). But what about things
Kubernetes can't garbage-collect for you?

- a bucket in object storage,
- a DNS record,
- a row in an external database,
- "log that this service was decommissioned."

A **finalizer** tells Kubernetes: *don't actually delete this object until I've
had a chance to clean up.* It turns deletion into a two-phase process.

## 2. How deletion really works with a finalizer

1. You add a finalizer string to `metadata.finalizers`.
2. User runs `kubectl delete platformservice demo`.
3. Kubernetes does **not** remove the object. It sets
   `metadata.deletionTimestamp` and leaves the object present (in "Terminating").
4. Your controller sees the deletion timestamp, runs cleanup, then **removes its
   finalizer**.
5. When the finalizers list is empty, Kubernetes finally deletes the object.

So the object lingers until *you* say it's safe. That's the whole mechanism.

## 3. Implement it

📄 Near the top of `platformservice_controller.go`, define the finalizer name:

```go
const platformServiceFinalizer = "platform.example.io/finalizer"
```

📄 In `Reconcile`, right after you fetch `svc`, branch on whether it's being
deleted:

```go
	// Is the object being deleted?
	if svc.DeletionTimestamp.IsZero() {
		// NOT being deleted -> make sure our finalizer is present.
		if !controllerutil.ContainsFinalizer(&svc, platformServiceFinalizer) {
			controllerutil.AddFinalizer(&svc, platformServiceFinalizer)
			if err := r.Update(ctx, &svc); err != nil {
				return ctrl.Result{}, err
			}
		}
	} else {
		// BEING deleted -> run cleanup, then remove the finalizer.
		if controllerutil.ContainsFinalizer(&svc, platformServiceFinalizer) {
			log.Info("finalizing PlatformService", "name", svc.Name)

			// --- your external cleanup goes here ---
			// (for this lab, we just log it; there's no external resource yet)
			r.Recorder.Event(&svc, corev1.EventTypeNormal, "Finalizing",
				fmt.Sprintf("cleaning up before deletion of %s", svc.Name))

			// Cleanup done -> drop the finalizer so deletion can proceed.
			controllerutil.RemoveFinalizer(&svc, platformServiceFinalizer)
			if err := r.Update(ctx, &svc); err != nil {
				return ctrl.Result{}, err
			}
		}
		// Stop here — nothing else to reconcile for an object that's leaving.
		return ctrl.Result{}, nil
	}

	// ... your existing CreateOrUpdate / status code continues here ...
```

### 🧠 Go note — reading the two-phase flow

- `svc.DeletionTimestamp.IsZero()` — `deletionTimestamp` is a pointer/time that's
  zero until deletion starts. Zero = "alive"; non-zero = "being deleted."
- The `else` branch ends with `return ctrl.Result{}, nil` — an **early return**.
  Once an object is terminating, you don't want to run the normal
  create-the-ConfigMap logic, so you handle cleanup and return.
- `controllerutil.AddFinalizer` / `ContainsFinalizer` / `RemoveFinalizer` are
  helpers that edit the `metadata.finalizers` slice safely.

## 4. 🔬 Observe the two phases

```bash
make run
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml

# See the finalizer got added:
kubectl get platformservice demo -o jsonpath='{.metadata.finalizers}{"\n"}'
# -> ["platform.example.io/finalizer"]

# Now delete it and watch it linger in Terminating:
kubectl delete platformservice demo
```

🔬 In the logs you'll see `finalizing PlatformService`. In another terminal, if
you're quick:

```bash
kubectl get platformservice demo    # briefly shows a deletionTimestamp / Terminating
```

The object is removed only *after* your controller strips the finalizer. Check the
event:

```bash
kubectl get events | grep Finalizing
```

## 5. The classic finalizer footgun

If your cleanup **always errors** (or you remove the code that strips the
finalizer), the object gets **stuck in Terminating forever** — Kubernetes is
waiting for a finalizer that never gets removed. You've probably seen a namespace
stuck this way. The escape hatch (emergency only) is to manually clear the
finalizers:

```bash
kubectl patch platformservice demo --type merge -p '{"metadata":{"finalizers":[]}}'
```

Design finalizer cleanup to be **idempotent and eventually-succeeding**, for the
same reason all reconcile logic must be: it can run many times.

---

## Checkpoint

1. What can a finalizer clean up that owner references can't? *(external / non-K8s
   resources; ordered or logged teardown)*
2. What does `deletionTimestamp` being set mean? *(deletion requested; object
   waits for finalizers to clear)*
3. Why can an object get stuck in `Terminating`? *(a finalizer never gets removed —
   cleanup keeps failing or the code is gone)*

---

## ✅ You've finished Part II

Your operator now: enforces contents (idempotent updates), reports status +
conditions, emits events and logs well, handles errors/requeues correctly, and
cleans up via finalizers. That's a genuinely *correct* operator.

**Next:** [Part III — Running for real](./session-11-rbac-and-deploy.md): RBAC,
building an image on OrbStack, and deploying the operator *into* the cluster
instead of `make run`.
