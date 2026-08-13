# Session 9 — Requeue, Retries & Errors

**Goal:** understand exactly what `Reconcile`'s two return values do, and handle
errors the way Kubernetes expects.

**Go you'll meet:** error wrapping with `fmt.Errorf` and `%w`.

---

## 1. The return values, precisely

`Reconcile` returns `(ctrl.Result, error)`. Here's what each combination means:

| Return | Meaning |
|--------|---------|
| `ctrl.Result{}, nil` | Success. Done. Don't requeue (until the next watch event). |
| `ctrl.Result{}, err` | Failure. Controller-runtime **requeues with exponential backoff** and retries. |
| `ctrl.Result{Requeue: true}, nil` | Success, but reconcile me again soon (immediate-ish requeue). |
| `ctrl.Result{RequeueAfter: d}, nil` | Success, and reconcile me again after duration `d`. |

Key insight: **returning an error is how you ask for a retry.** You almost never
write a retry loop yourself — you return the error and let the controller's
backoff handle it. This is why idempotency matters: retries re-run your whole
reconcile.

## 2. Don't requeue on things that won't get better

Some failures are **permanent** — retrying is pointless and just spams logs.
Example: the spec is invalid. For those, log, record a Warning event, and return
`nil` (no requeue) — wait for the user to fix the spec, which will trigger a fresh
reconcile anyway.

```go
	if svc.Spec.Message == "" {
		log.Info("spec.message is empty; nothing to do until it's set")
		r.Recorder.Event(&svc, corev1.EventTypeWarning, "InvalidSpec", "spec.message is empty")
		return ctrl.Result{}, nil   // no error -> no retry storm
	}
```

Contrast with a **transient** failure (API server hiccup, conflict): return the
error and let backoff retry.

```go
	if err := r.Status().Update(ctx, &svc); err != nil {
		return ctrl.Result{}, fmt.Errorf("updating status: %w", err)
	}
```

### 🧠 Go note — wrapping errors with `%w`

`fmt.Errorf("updating status: %w", err)` creates a new error that *wraps* the
original. The `%w` verb preserves the underlying error so callers can still
inspect it with `errors.Is` / `errors.As`. Always add context ("what were you
doing?") as errors travel up — `"updating status: connection refused"` beats a
bare `"connection refused"`.

## 3. Periodic reconciliation with `RequeueAfter`

Watches cover most cases, but sometimes you want to re-check on a timer (e.g.,
poll an external system). `RequeueAfter` is how:

```go
	// Re-reconcile every 5 minutes even if nothing changed.
	return ctrl.Result{RequeueAfter: 5 * time.Minute}, nil
```

Use sparingly — watches are cheaper and more responsive than polling. For our
ConfigMap operator, we don't need it; this is a tool for later.

## 4. The conflict you *will* eventually hit

When you `Update` an object, you might get a **conflict error** (`the object has
been modified`) — someone/something changed it since you read it. This is normal
and expected under concurrency. The right response is simply to **return the
error and let the controller retry** with a fresh read. Because your reconcile
re-fetches at the top, the retry works from current state. (This is another
payoff of level-triggered design.)

```go
	if err := r.Update(ctx, &svc); err != nil {
		// includes apierrors.IsConflict(err) — just retry via backoff
		return ctrl.Result{}, err
	}
```

## 5. 🔬 See backoff in action (optional break-it)

Temporarily force an error at the end of `Reconcile`:

```go
	return ctrl.Result{}, fmt.Errorf("forced failure for learning")
```

```bash
make run
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml
```

🔬 Watch the logs: you'll see the same reconcile retried with **increasing
delays** (a few ms, then more, then more) — that's exponential backoff. Remove the
forced error afterward and confirm it goes quiet.

## 6. Imports

```go
"fmt"
"time"   // only if you use RequeueAfter
```

---

## Checkpoint

1. How do you ask Kubernetes to retry a failed reconcile? *(return a non-nil
   error)*
2. When should you return `nil` on a failure instead? *(permanent/invalid-input
   errors that retrying won't fix — wait for a spec change)*
3. What does `%w` do in `fmt.Errorf`? *(wraps the underlying error so it stays
   inspectable while adding context)*

**Next:** [Session 10 — Finalizers](./session-10-finalizers.md) — running cleanup
*before* an object is deleted.
