# Session 2 — The API Type & the CRD

**Goal:** add your `message` field to the API, generate the real CRD from it,
install it into the cluster, and apply your first Custom Resource.

At the end, `kubectl get platformservice demo` returns *your* object — but
nothing happens yet (no controller logic). That gap is the whole point of
Session 3.

---

## 1. Edit the API type

📄 Open `api/v1alpha1/platformservice_types.go`. Kubebuilder generated an example
`Foo` field. Find the **Spec** struct and replace it:

```go
// PlatformServiceSpec defines the desired state of PlatformService
type PlatformServiceSpec struct {
	// Message is the text we want stored in the generated ConfigMap.
	Message string `json:"message,omitempty"`
}
```

Leave `PlatformServiceStatus`, `PlatformService`, `PlatformServiceList`, and
`init()` exactly as they are.

### 🧠 Go note — reading this struct

- `type PlatformServiceSpec struct { … }` — a **struct** is a named bundle of
  fields (a record). This one describes what a user may put under `spec:`.
- `Message string` — a field named `Message`, of type `string`. In Go, a
  **capitalized** field is *exported* (visible to other packages). Kubernetes'
  serializer can only see exported fields, so **every CR field must start with a
  capital letter.**
- `` `json:"message,omitempty"` `` — a **struct tag**. It tells the serializer to
  call this field `message` (lowercase) in YAML/JSON. That's the bridge:
  Go `Message` ↔ YAML `message`. `omitempty` = omit it when empty.

**This is your desired-state definition.** `Spec` = what the user asks for;
`Status` = what the controller reports back (we leave it empty for now).

## 2. Regenerate the generated code

Your struct is the source of truth. Two generators turn it into the artifacts
Kubernetes and Go need:

🖥️
```bash
make generate    # regenerates deepcopy helpers (Go boilerplate for your types)
make manifests   # regenerates the CRD YAML from your struct + markers
```

- `make generate` writes `zz_generated.deepcopy.go` — required Go plumbing that
  lets Kubernetes copy your objects. You never edit it; you regenerate it.
- `make manifests` writes the CRD YAML at
  `config/crd/bases/platform.example.io_platformservices.yaml`.

🔬 **Observe** — open that CRD file (or `grep` it) and find your field:

```bash
grep -A3 "message:" config/crd/bases/platform.example.io_platformservices.yaml
```

You should see `message` typed as `string`. **Your Go struct just became a
Kubernetes schema.**

## 3. Install the CRD into the cluster

🖥️
```bash
make install
```

This applies the CRD YAML to your OrbStack cluster — it *teaches the cluster the
new noun*. No controller is running yet; we're only registering the type.

🔬 **Observe:**

```bash
kubectl get crds | grep platformservice
kubectl explain platformservice.spec
```

`kubectl explain` reading back *your* `message` field is proof the cluster now
understands `PlatformService` as a native-feeling kind.

## 4. Apply your first Custom Resource

Kubebuilder generated a sample at
`config/samples/platform_v1alpha1_platformservice.yaml`.

📄 Edit it to match our target object:

```yaml
apiVersion: platform.example.io/v1alpha1
kind: PlatformService
metadata:
  name: demo
spec:
  message: hello
```

🖥️
```bash
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml
```

🔬 **Observe:**

```bash
kubectl get platformservice
kubectl get platformservice demo -o yaml
```

You'll see your `demo` object stored in the cluster, with `spec.message: hello`.

## 5. The key observation

```bash
kubectl get configmap demo
# Error from server (NotFound): configmaps "demo" not found
```

**No ConfigMap exists.** You declared desired state, and Kubernetes faithfully
*stored* it — but nothing is *acting* on it. The CRD is just a data schema; it
has no behavior. **Behavior is the controller's job**, and the controller's
`Reconcile` is still an empty stub.

That's exactly what Session 3 fixes.

---

## Checkpoint

1. What did `make install` do to the cluster? *(registered the CRD — taught it a
   new kind)*
2. After `kubectl apply`, why is there still no ConfigMap? *(a CRD stores data
   but has no behavior; nothing reconciles it yet)*
3. What is `spec` vs `status`? *(desired vs observed state)*

**Next:** [Session 3 — The reconcile loop](./session-03-reconcile-into-configmap.md)
— you write the code that turns `demo` into a real ConfigMap.
