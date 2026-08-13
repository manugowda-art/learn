# Session 15 — API Evolution

**Goal:** learn how to change your API safely after people depend on it — multiple
versions, a storage version, and conversion — plus the validation/printer markers
that make an API pleasant to use.

**New concepts:** API versioning, hub-and-spoke conversion, CRD markers.

---

## 1. Why versioning exists

`v1alpha1` signals "unstable, may change." Once real users create
`PlatformService` objects, you can't just rename or remove fields — their stored
objects and manifests would break. Kubernetes' answer: **serve multiple versions
of the same kind simultaneously**, and convert between them. A user can `apply`
`v1beta1` while old objects stored as `v1alpha1` still work.

## 2. The markers you should add first (no new version needed)

Before versioning, tighten `v1alpha1` with declarative rules — cheaper than any
webhook:

📄 In `platformservice_types.go`:

```go
type PlatformServiceSpec struct {
	// +kubebuilder:validation:MinLength=1
	// +kubebuilder:validation:MaxLength=100
	// +kubebuilder:validation:Required
	Message string `json:"message"`
}
```

And you already added printer columns in Session 7. After `make manifests`, the
API server enforces the length/required rules itself. **Reach for markers before
webhooks whenever the rule fits.**

## 3. Add a new version

```bash
kubebuilder create api --group platform --version v1beta1 --kind PlatformService \
  --resource --controller=false
```

`--controller=false` because the *same* controller logic still applies — you don't
want a second controller. This creates `api/v1beta1/…`. Suppose v1beta1 renames
`message` to something clearer, or adds a field. Define its spec as you want the
*new* shape to look.

## 4. Hub-and-spoke conversion

With two versions, the API server needs to convert between them. Kubebuilder uses
a **hub-and-spoke** model:

- Pick **one** version as the **hub** (the canonical internal shape, usually the
  newest stable — say `v1beta1`). Mark it:

  ```go
  // api/v1beta1/platformservice_conversion.go
  func (*PlatformService) Hub() {}
  ```

- Every other version is a **spoke** that converts *to and from* the hub:

  ```go
  // api/v1alpha1/platformservice_conversion.go
  func (src *PlatformService) ConvertTo(dstRaw conversion.Hub) error {
      dst := dstRaw.(*v1beta1.PlatformService)
      dst.ObjectMeta = src.ObjectMeta
      dst.Spec.Message = src.Spec.Message   // map fields old -> new
      return nil
  }
  func (dst *PlatformService) ConvertFrom(srcRaw conversion.Hub) error {
      src := srcRaw.(*v1beta1.PlatformService)
      dst.ObjectMeta = src.ObjectMeta
      dst.Spec.Message = src.Spec.Message   // map fields new -> old
      return nil
  }
  ```

### 🧠 The mental model — one hub, N spokes

Instead of writing conversions between *every pair* of versions (N² work), each
version only converts to/from the hub (2N work). The API server chains
spoke→hub→spoke as needed. Add a v1 later? You only teach it to talk to the hub.

## 5. Storage version & conversion webhook

- Exactly **one** version is marked as the **storage version**
  (`// +kubebuilder:storageversion` on the hub type). That's the shape actually
  written to etcd; other versions are converted on the fly.
- Conversion between versions runs through a **conversion webhook** — which, like
  Session 12's webhooks, needs certs (cert-manager or envtest). Enable the
  conversion webhook in `config/` and `make manifests`.

🔬 **Observe** once deployed:

```bash
kubectl get platformservices.v1alpha1.platform.example.io demo -o yaml
kubectl get platformservices.v1beta1.platform.example.io demo -o yaml
```

The same object served in two shapes — conversion doing its job.

## 6. The discipline

- **Never** break a served version. Add fields (optional), don't remove/repurpose.
- **Deprecate** before removing: mark a version deprecated, give users time, then
  drop it in a later release.
- Bump the maturity ladder deliberately: `v1alpha1` → `v1beta1` → `v1` as the API
  stabilizes.

This is the hardest part of operator design precisely because it's about
*people*, not code — your API is a contract.

---

## Checkpoint

1. Why can't you just edit a field's meaning in a published version? *(users'
   stored objects and manifests depend on the contract; you'd break them)*
2. What does the **hub** version do in conversion? *(the single canonical shape all
   other versions convert to/from — N spokes, not N² pairs)*
3. When do you prefer a **validation marker** over a webhook? *(simple declarative
   rules: required/length/enum/regex)*

**Next:** [Session 16 — Managing real workloads](./session-16-real-workloads.md),
where the operator finally manages a Deployment + Service, not just a ConfigMap.
