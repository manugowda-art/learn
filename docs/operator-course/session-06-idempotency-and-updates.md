# Session 6 — Idempotency & Updates

**Goal:** fix the limitation you found in Session 4 — make the operator enforce
the ConfigMap's *contents*, not just its existence. After this, manual edits get
reverted and `spec.message` changes propagate.

**Go you'll meet:** closures (anonymous functions).

---

## 1. The problem, restated

Your create-only reconcile guarantees the ConfigMap *exists*. It does not
guarantee it holds the *right data*. Level-triggering gives you the chance to
correct any drift on every reconcile — you just have to *assert the full desired
state* each time, instead of bailing out when the object already exists.

The tool for this is `controllerutil.CreateOrUpdate`.

## 2. Rewrite Reconcile

📄 Replace your `Reconcile` body with this:

```go
func (r *PlatformServiceReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	log := log.FromContext(ctx)

	// Fetch the PlatformService.
	var svc platformv1alpha1.PlatformService
	if err := r.Get(ctx, req.NamespacedName, &svc); err != nil {
		return ctrl.Result{}, client.IgnoreNotFound(err)
	}

	// Identify the ConfigMap by name/namespace only. CreateOrUpdate fills the rest.
	cm := &corev1.ConfigMap{
		ObjectMeta: metav1.ObjectMeta{
			Name:      svc.Name,
			Namespace: svc.Namespace,
		},
	}

	// Create it if absent, update it if it drifted — in one call.
	op, err := controllerutil.CreateOrUpdate(ctx, r.Client, cm, func() error {
		// This closure sets DESIRED state. It runs on both create and update.
		if cm.Data == nil {
			cm.Data = map[string]string{}
		}
		cm.Data["message"] = svc.Spec.Message
		return ctrl.SetControllerReference(&svc, cm, r.Scheme)
	})
	if err != nil {
		return ctrl.Result{}, err
	}

	log.Info("reconciled ConfigMap", "name", cm.Name, "operation", op)
	return ctrl.Result{}, nil
}
```

### 🧠 Go note — the closure

`func() error { … }` is an **anonymous function** (a closure). It "closes over"
`cm` and `svc` from the surrounding scope, so it can read and modify them. You're
passing *behavior* as an argument. `CreateOrUpdate` calls it at the right moment.

### How `CreateOrUpdate` works

1. It `Get`s the object by name.
2. **Not found?** It runs your closure (to populate desired fields), then
   `Create`s it.
3. **Found?** It remembers the current state, runs your closure (to set desired
   fields), and if anything changed, `Update`s it. If nothing changed, it does
   nothing.
4. Returns `op`: `"created"`, `"updated"`, or `"unchanged"`.

**This is idempotent by construction** — run it 1,000 times, the ConfigMap ends up
exactly matching the spec every time.

## 3. Imports

`apierrors` and the manual existence-check are gone; add `controllerutil`:

```go
"sigs.k8s.io/controller-runtime/pkg/controller/controllerutil"
```

Remove the now-unused `apierrors "k8s.io/apimachinery/pkg/api/errors"` import (Go
won't compile with unused imports — a feature, not a bug). Let `goimports` or your
editor tidy it.

## 4. 🔬 Re-run the experiments that failed before

```bash
make run          # terminal 1
```

**Drift correction (was broken in Session 4, Exp 2):**
```bash
kubectl patch configmap demo --type merge -p '{"data":{"message":"HACKED"}}'
kubectl get configmap demo -o jsonpath='{.data.message}{"\n"}'
```
This time it snaps back to the spec's value almost immediately — the ConfigMap
edit woke the controller (`.Owns`), and `CreateOrUpdate` re-asserted the desired
data. **Self-healing contents.**

**Spec change (was broken in Session 4, Exp 3):**
```bash
kubectl patch platformservice demo --type merge -p '{"spec":{"message":"goodbye"}}'
kubectl get configmap demo -o jsonpath='{.data.message}{"\n"}'   # goodbye
```
Now the ConfigMap follows the spec.

## 5. The lesson

You didn't add special cases for "user edited the ConfigMap" vs "user changed the
spec." You just **re-declared the whole desired state on every reconcile**. That's
the operator mindset: *don't diff the past — assert the present.*

---

## Checkpoint

1. Why is `CreateOrUpdate` idempotent? *(it always drives the object to the desired
   state, whether creating or updating; repeats are safe)*
2. What runs inside the closure, and when? *(the desired-state assignment; on both
   create and update)*
3. Why did the same fix solve both drift and spec changes? *(both are just "actual
   ≠ desired"; re-asserting desired state handles any cause)*

**Next:** [Session 7 — Status & conditions](./session-07-status-and-conditions.md)
— report observed state back to the user.
