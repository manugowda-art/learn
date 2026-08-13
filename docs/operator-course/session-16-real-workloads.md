# Session 16 — Managing Real Workloads

**Goal:** graduate from "operator that makes a ConfigMap" to "operator that runs
an app" — reconcile a `PlatformService` into a **Deployment + Service**, the shape
of most real-world operators.

Everything here reuses patterns you already know: `CreateOrUpdate`, owner
references, status. That's the payoff of building the foundation carefully.

---

## 1. Expand the spec

A service needs an image and a replica count. 📄 In `platformservice_types.go`:

```go
type PlatformServiceSpec struct {
	// +kubebuilder:validation:MinLength=1
	Message string `json:"message"`

	// Image is the container image to run.
	// +kubebuilder:validation:MinLength=1
	Image string `json:"image"`

	// Replicas is how many pods to run.
	// +kubebuilder:validation:Minimum=0
	// +kubebuilder:default=1
	Replicas int32 `json:"replicas,omitempty"`
}
```

### 🧠 Go note — `int32` and pointers for optional numbers

Kubernetes APIs use sized ints like `int32`. Note the Deployment's own
`Replicas` field is a `*int32` (pointer) — Kubernetes uses pointers to tell "set
to 0" apart from "not set." You'll use a helper to make a pointer to your value.

## 2. Reconcile a Deployment

You'll now manage *three* owned objects (ConfigMap, Deployment, Service). Keep
each in its own helper for readability. 📄 Sketch of the Deployment part:

```go
func (r *PlatformServiceReconciler) reconcileDeployment(ctx context.Context, svc *platformv1alpha1.PlatformService) error {
	dep := &appsv1.Deployment{
		ObjectMeta: metav1.ObjectMeta{Name: svc.Name, Namespace: svc.Namespace},
	}
	_, err := controllerutil.CreateOrUpdate(ctx, r.Client, dep, func() error {
		replicas := svc.Spec.Replicas
		labels := map[string]string{"app": svc.Name}

		dep.Spec.Replicas = &replicas
		dep.Spec.Selector = &metav1.LabelSelector{MatchLabels: labels}
		dep.Spec.Template.ObjectMeta.Labels = labels
		dep.Spec.Template.Spec.Containers = []corev1.Container{{
			Name:  "app",
			Image: svc.Spec.Image,
		}}
		return ctrl.SetControllerReference(svc, dep, r.Scheme)
	})
	return err
}
```

Read it: same `CreateOrUpdate` + closure + `SetControllerReference` shape as the
ConfigMap — you're just filling in a Deployment's `Spec` instead. `&replicas`
makes the pointer the Deployment field wants.

## 3. Reconcile a Service

📄 A matching helper:

```go
func (r *PlatformServiceReconciler) reconcileService(ctx context.Context, svc *platformv1alpha1.PlatformService) error {
	service := &corev1.Service{
		ObjectMeta: metav1.ObjectMeta{Name: svc.Name, Namespace: svc.Namespace},
	}
	_, err := controllerutil.CreateOrUpdate(ctx, r.Client, service, func() error {
		service.Spec.Selector = map[string]string{"app": svc.Name}
		service.Spec.Ports = []corev1.ServicePort{{Port: 80, TargetPort: intstr.FromInt(80)}}
		return ctrl.SetControllerReference(svc, service, r.Scheme)
	})
	return err
}
```

*(The local is named `service` so it doesn't shadow the incoming `svc`.
`intstr.FromInt` builds the `IntOrString` type Kubernetes ports use.)*

## 4. Wire the helpers into Reconcile

📄 In `Reconcile`, after fetching `svc` (and after finalizer handling), call each:

```go
	if err := r.reconcileConfigMap(ctx, &svc); err != nil {
		return ctrl.Result{}, err
	}
	if err := r.reconcileDeployment(ctx, &svc); err != nil {
		return ctrl.Result{}, err
	}
	if err := r.reconcileService(ctx, &svc); err != nil {
		return ctrl.Result{}, err
	}
```

*(Refactor your Session 6 ConfigMap logic into a `reconcileConfigMap` helper so
all three read the same way.)* Each helper is independently idempotent — the
composition is too.

## 5. RBAC & imports

📄 Add RBAC markers — the operator now manages Deployments and Services:

```go
// +kubebuilder:rbac:groups=apps,resources=deployments,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=core,resources=services,verbs=get;list;watch;create;update;patch;delete
```

📄 And watch them so drift on the child objects heals:

```go
	return ctrl.NewControllerManagedBy(mgr).
		For(&platformv1alpha1.PlatformService{}).
		Owns(&corev1.ConfigMap{}).
		Owns(&appsv1.Deployment{}).
		Owns(&corev1.Service{}).
		Complete(r)
```

New imports: `appsv1 "k8s.io/api/apps/v1"`, `"k8s.io/apimachinery/pkg/util/intstr"`.

## 6. 🔬 Observe the whole thing come alive

📄 Update your sample:

```yaml
spec:
  message: hello
  image: nginx:alpine
  replicas: 2
```

```bash
make manifests generate && make install && make run
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml

kubectl get deployment demo     # 2/2 ready
kubectl get pods -l app=demo
kubectl get service demo
kubectl get configmap demo
```

One `PlatformService` → a running app, its Service, and its config, all owned by
it. Scale it: `kubectl patch platformservice demo --type merge -p
'{"spec":{"replicas":3}}'` and watch the Deployment follow. Delete the
PlatformService and all three children are garbage-collected.

**This is a real operator.** Everything else (status rollup across children,
health gating) is refinement on this shape.

---

## Checkpoint

1. Why does each child get its own `reconcile*` helper? *(readability +
   independent idempotency; composition stays clean)*
2. Why `&replicas` for the Deployment's `Replicas` field? *(it's `*int32`;
   pointers distinguish "0" from "unset")*
3. What did adding `.Owns(&appsv1.Deployment{})` buy you? *(drift on the Deployment
   heals; owner-ref GC on delete)*

**Next:** [Session 17 — Packaging & distribution](./session-17-packaging.md).
