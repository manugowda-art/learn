# Session 7 — Status & Conditions

**Goal:** report *observed* state back into `.status`, show it in
`kubectl get`, and learn the idiomatic `Conditions` pattern.

**Go you'll meet:** slices of structs, a helper from `apimachinery`.

---

## 1. Spec is intent; status is truth

- `spec` = what the user wants (you don't write it).
- `status` = what the controller observed/did (the user doesn't write it; you do).

Right now our status is empty. Let's report whether the ConfigMap is in sync.

## 2. Add status fields

📄 In `api/v1alpha1/platformservice_types.go`, fill in the status struct:

```go
// PlatformServiceStatus defines the observed state of PlatformService
type PlatformServiceStatus struct {
	// Ready is true once the managed ConfigMap is in sync.
	Ready bool `json:"ready,omitempty"`

	// ConfigMapName is the name of the ConfigMap this resource manages.
	ConfigMapName string `json:"configMapName,omitempty"`

	// Conditions is the standard, richer way to express state over time.
	// +optional
	Conditions []metav1.Condition `json:"conditions,omitempty"`
}
```

📄 Just above the `PlatformService` struct, add **printer columns** so the status
shows up in `kubectl get` (the `subresource:status` marker is already there from
scaffolding):

```go
// +kubebuilder:printcolumn:name="Ready",type=boolean,JSONPath=`.status.ready`
// +kubebuilder:printcolumn:name="Message",type=string,JSONPath=`.spec.message`
// +kubebuilder:object:root=true
// +kubebuilder:subresource:status
type PlatformService struct {
	...
}
```

### 🧠 Go note — `[]metav1.Condition`

`[]T` is a **slice** — a growable list of `T`. `metav1.Condition` is a standard
Kubernetes struct (type, status, reason, message, timestamps). Using the standard
type means tools like `kubectl` and other controllers understand your conditions.

## 3. Write status in Reconcile

📄 After the `CreateOrUpdate` block (before the final `return`), set and persist
status. **Status has its own update call — `r.Status().Update`:**

```go
	// Update observed state.
	svc.Status.Ready = true
	svc.Status.ConfigMapName = cm.Name
	meta.SetStatusCondition(&svc.Status.Conditions, metav1.Condition{
		Type:    "Ready",
		Status:  metav1.ConditionTrue,
		Reason:  "ConfigMapReconciled",
		Message: fmt.Sprintf("ConfigMap %s is in sync", cm.Name),
	})
	if err := r.Status().Update(ctx, &svc); err != nil {
		return ctrl.Result{}, err
	}
```

### Why `r.Status().Update` and not `r.Update`?

Because you enabled the **status subresource** (`+kubebuilder:subresource:status`).
That splits the object into two write endpoints: `/platformservices` (spec/meta)
and `/platformservices/status`. Writing status separately means:

- updating status doesn't bump `metadata.generation` (which tracks *spec*
  changes), so you don't trigger an infinite reconcile loop, and
- users can't accidentally overwrite status by editing the object, and vice
  versa.

`meta.SetStatusCondition` is a helper that inserts-or-updates a condition by
`Type`, managing timestamps for you.

## 4. Imports

Add:

```go
"fmt"
"k8s.io/apimachinery/pkg/api/meta"
metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"   // already present
```

## 5. Regenerate, reinstall, run

```bash
make manifests generate
make install        # CRD changed (new status fields + printer columns)
make run
```

🔬 **Observe:**

```bash
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml
kubectl get platformservice          # now shows READY and MESSAGE columns
kubectl get platformservice demo -o jsonpath='{.status}{"\n"}'
kubectl describe platformservice demo   # see the Ready condition
```

You'll see `READY: true`, the `configMapName`, and a `Ready` condition with your
reason/message.

## 6. A caution you'll thank yourself for

Never write `spec` from the controller, and never write `status` with `r.Update`.
Mixing them is the classic cause of **reconcile loops** (status write → object
change → reconcile → status write → …). Keep the two lanes separate.

---

## Checkpoint

1. Who writes `spec`? Who writes `status`? *(user writes spec; controller writes
   status)*
2. Why use `r.Status().Update` instead of `r.Update`? *(status subresource;
   avoids generation bumps / reconcile loops)*
3. What's the advantage of `[]metav1.Condition` over a bare bool? *(standard,
   richer — type/reason/message/time — and tool-friendly)*

**Next:** [Session 8 — Events & proper logging](./session-08-events-and-logging.md).
