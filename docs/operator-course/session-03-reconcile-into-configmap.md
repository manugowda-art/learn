# Session 3 — The Reconcile Loop

**Goal:** write the controller logic that turns a `PlatformService` into a
`ConfigMap`, run the operator locally, and watch it work.

This is the heart of the whole course. We add ~20 lines, and every one is
explained.

---

## 1. What Reconcile receives and returns

📄 `internal/controller/platformservice_controller.go` has a stub:

```go
func (r *PlatformServiceReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	_ = log.FromContext(ctx)
	// TODO(user): your logic here
	return ctrl.Result{}, nil
}
```

### 🧠 Go note — reading a method signature

- `func (r *PlatformServiceReconciler) Reconcile(...)` — the `(r *PlatformServiceReconciler)`
  part is a **receiver**: it makes `Reconcile` a *method on* the reconciler, so
  inside it you can use `r` to reach the Kubernetes client (`r.Get`, `r.Create`).
- `ctx context.Context` — a **context**, Kubernetes' standard way to carry
  cancellation/deadlines. You pass it along to every API call.
- `req ctrl.Request` — **which object** triggered this call. It carries the
  object's name + namespace (`req.NamespacedName`). Note it does *not* carry the
  object itself — just its address. You fetch the object yourself.
- returns `(ctrl.Result, error)` — Go functions can return **multiple values**.
  `ctrl.Result{}` says "nothing special, don't requeue"; `error` reports failure
  (a non-nil error makes controller-runtime retry with backoff).

**Mental model:** *"Something about object X changed. Here's its name. Go make the
world correct for it."* Reconcile is called with a name, not a change-list — it
always works from current reality. (That's "level-triggered," Session 5.)

## 2. Write the logic

📄 Replace the stub body with this:

```go
func (r *PlatformServiceReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	log := log.FromContext(ctx)

	// 1. Fetch the PlatformService that triggered this reconcile.
	var svc platformv1alpha1.PlatformService
	if err := r.Get(ctx, req.NamespacedName, &svc); err != nil {
		// If it's gone, there's nothing to do — stop cleanly.
		return ctrl.Result{}, client.IgnoreNotFound(err)
	}

	// 2. Describe the ConfigMap we WANT (desired state).
	cm := &corev1.ConfigMap{
		ObjectMeta: metav1.ObjectMeta{
			Name:      svc.Name,
			Namespace: svc.Namespace,
		},
		Data: map[string]string{
			"message": svc.Spec.Message,
		},
	}

	// 3. Tie the ConfigMap's life to the PlatformService (owner reference).
	if err := ctrl.SetControllerReference(&svc, cm, r.Scheme); err != nil {
		return ctrl.Result{}, err
	}

	// 4. Create it only if it doesn't already exist.
	var existing corev1.ConfigMap
	err := r.Get(ctx, client.ObjectKeyFromObject(cm), &existing)
	if apierrors.IsNotFound(err) {
		if err := r.Create(ctx, cm); err != nil {
			return ctrl.Result{}, err
		}
		log.Info("created ConfigMap", "name", cm.Name)
	} else if err != nil {
		return ctrl.Result{}, err
	}

	return ctrl.Result{}, nil
}
```

### 🧠 Reading it, block by block

- **`var svc platformv1alpha1.PlatformService`** — declare an empty variable of
  our type. `r.Get(ctx, req.NamespacedName, &svc)` fills it in. The `&` passes
  its *address* so `Get` can write into it (Go passes copies by default; `&`
  lets a function modify your variable).
- **`client.IgnoreNotFound(err)`** — if the object was deleted, `Get` returns a
  NotFound error. We don't treat that as a failure — nothing to reconcile — so we
  swallow it and return cleanly.
- **The ConfigMap literal** — `&corev1.ConfigMap{...}` builds a ConfigMap object
  in memory. We give it the *same name and namespace* as the PlatformService, and
  put the message into `Data`. This is the **desired state**, described as data.
- **`ctrl.SetControllerReference(&svc, cm, r.Scheme)`** — stamps the ConfigMap as
  *owned by* the PlatformService. Two payoffs: (a) delete the PlatformService and
  Kubernetes auto-deletes the ConfigMap (garbage collection), and (b) it's what
  lets us *watch* the ConfigMap in step 3 below.
- **Create-if-absent** — we `Get` the ConfigMap; if it's NotFound we `Create` it.
  Notice what we *don't* do yet: update it if it drifts. That's deliberate —
  you'll discover the limitation in Session 4 and fix it in Session 6.

## 3. Fix the imports

📄 At the top of the file, the import block needs these. Add any that are missing:

```go
import (
	"context"

	apierrors "k8s.io/apimachinery/pkg/api/errors"
	corev1 "k8s.io/api/core/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"

	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/log"

	platformv1alpha1 "github.com/manugowda-art/learn/api/v1alpha1"
)
```

> 💡 Don't hand-manage imports if you don't want to — save the file and run
> `goimports -w internal/controller/platformservice_controller.go`, or let the Go
> extension in VS Code fix them on save. But read the list above so you know
> *what* each import gives you.

## 4. Watch the owned ConfigMaps

📄 Lower in the same file, find `SetupWithManager` and add one line — `.Owns(...)`:

```go
func (r *PlatformServiceReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&platformv1alpha1.PlatformService{}).
		Owns(&corev1.ConfigMap{}).
		Complete(r)
}
```

- **`.For(&PlatformService{})`** — reconcile when a *PlatformService* changes.
- **`.Owns(&corev1.ConfigMap{})`** — *also* reconcile when a ConfigMap we own
  changes. This is what will make deleting or editing the ConfigMap wake the
  controller (Session 4's experiments depend on it).

## 5. Add the RBAC marker for ConfigMaps

📄 Just above the `Reconcile` function you'll see `+kubebuilder:rbac` comment
markers. Add one for ConfigMaps (needed later when the operator runs in-cluster;
harmless now):

```go
// +kubebuilder:rbac:groups=core,resources=configmaps,verbs=get;list;watch;create;update;patch;delete
```

## 6. Run it

The CRD is already installed (Session 2). Now run the controller **locally** —
it connects to your OrbStack cluster using your kubeconfig:

🖥️
```bash
make run
```

Leave it running; it streams logs in this terminal. In a **second terminal**:

🖥️
```bash
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml
```

🔬 **Observe** — the ConfigMap now exists, created by *your* code:

```bash
kubectl get configmap demo
kubectl get configmap demo -o jsonpath='{.data.message}{"\n"}'   # -> hello
```

And in the first terminal you'll see your log line: `created ConfigMap ...`.

**You just wrote an operator.** A declared `PlatformService` became a real
ConfigMap, with no imperative "create configmap" step — the controller did it by
reconciling desired state.

---

## Checkpoint

1. What does `Reconcile` get told when it runs? *(the name/namespace of the
   object — not the change itself)*
2. Why do we fetch the object with `r.Get` instead of it being handed to us?
   *(reconcile is level-triggered: it always reads current reality)*
3. What does `SetControllerReference` buy us? *(GC on owner deletion + the ability
   to watch the owned ConfigMap)*

**Next:** [Session 4 — The four experiments](./session-04-experiments.md). Keep
`make run` going — you're about to break things on purpose.
