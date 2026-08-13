# Session 8 — Events & Proper Logging

**Goal:** make your operator observable to *humans*. Emit Kubernetes **events**
(visible in `kubectl describe`) and use structured **logging** well.

**Go you'll meet:** adding a field to a struct and wiring a dependency in.

---

## 1. Two audiences, two channels

- **Logs** — for *you*, the operator author/operator. Detailed, high-volume,
  read in the terminal or a log system.
- **Events** — for the *cluster user*. Short, attached to the object, surfaced by
  `kubectl describe` and `kubectl get events`. This is how a user of your
  `PlatformService` learns what happened without reading your logs.

## 2. Add an EventRecorder to the reconciler

📄 In `internal/controller/platformservice_controller.go`, add a `Recorder` field
to the struct:

```go
type PlatformServiceReconciler struct {
	client.Client
	Scheme   *runtime.Scheme
	Recorder record.EventRecorder
}
```

### 🧠 Go note — struct fields as dependencies

A struct field is how Go objects hold their collaborators (there's no DI
framework). We add `Recorder` here, then *inject* it when we build the reconciler
in `main.go`. This is the standard Go "wire it up at construction" pattern.

## 3. Wire it in main.go

📄 In `cmd/main.go`, find where `PlatformServiceReconciler` is constructed
(`if err := (&controller.PlatformServiceReconciler{ … }).SetupWithManager(...)`)
and add the recorder:

```go
	if err := (&controller.PlatformServiceReconciler{
		Client:   mgr.GetClient(),
		Scheme:   mgr.GetScheme(),
		Recorder: mgr.GetEventRecorderFor("platformservice-controller"),
	}).SetupWithManager(mgr); err != nil {
		...
	}
```

`mgr.GetEventRecorderFor("...")` gives you a recorder tagged with a source name so
events are attributable to your controller.

## 4. Emit an event in Reconcile

📄 After a successful `CreateOrUpdate`, record what happened:

```go
	r.Recorder.Event(&svc, corev1.EventTypeNormal, "Reconciled",
		fmt.Sprintf("ConfigMap %s %s", cm.Name, op))
```

- 1st arg: the object the event is *about* (shows up under it in `describe`).
- 2nd arg: `Normal` or `Warning`.
- 3rd: a short machine-ish `Reason` (CamelCase, no spaces).
- 4th: a human message.

Use `Warning` for problems you want users to see, e.g. on an error path:

```go
	if err != nil {
		r.Recorder.Event(&svc, corev1.EventTypeWarning, "ReconcileFailed", err.Error())
		return ctrl.Result{}, err
	}
```

## 5. Logging that's actually useful

Controller-runtime gives you a **structured logger** (`logr`) via
`log.FromContext(ctx)`. Rules:

```go
log := log.FromContext(ctx)

log.Info("reconciling", "name", req.Name, "namespace", req.Namespace) // key/value pairs, not string concat
log.V(1).Info("configmap details", "data", cm.Data)  // V(1) = debug-level, off by default
log.Error(err, "failed to update ConfigMap", "name", cm.Name)         // errors: use log.Error(err, ...)
```

- **Structured** (`"key", value`) beats string formatting — it's searchable and
  machine-parseable.
- **`log.Error(err, msg)`** — the error is the *first* arg, not part of the
  message. This is a common gotcha coming from other languages.
- **`log.V(1)`** — verbosity levels. Keep hot-path detail at `V(1)`/`V(2)` so
  normal logs stay readable; crank verbosity with a flag when debugging.

## 6. Imports

```go
"fmt"
corev1 "k8s.io/api/core/v1"                 // already present
"k8s.io/client-go/tools/record"
"k8s.io/apimachinery/pkg/runtime"           // already present (for Scheme)
```

## 7. 🔬 Observe

```bash
make run
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml
kubectl describe platformservice demo     # scroll to Events: at the bottom
kubectl get events --sort-by=.lastTimestamp | grep -i platformservice
```

You'll see your `Reconciled` event attached to the object — the same place users
look when they run `kubectl describe` on a failing Deployment.

---

## Checkpoint

1. When do you use an **event** vs a **log line**? *(events for cluster users on
   the object; logs for you, detailed)*
2. Why is `log.Info("msg", "key", val)` better than `log.Info("msg " + val)`?
   *(structured, searchable, machine-parseable)*
3. Where does `Recorder` come from? *(injected in main.go via
   `mgr.GetEventRecorderFor`)*

**Next:** [Session 9 — Requeue, retries & errors](./session-09-requeue-and-errors.md).
