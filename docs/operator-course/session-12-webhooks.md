# Session 12 — Admission Webhooks

**Goal:** validate and default your Custom Resource *at admission time* — before
it's ever stored — so bad specs are rejected and sensible defaults are filled in.

**New concept:** admission webhooks (defaulting + validating) and the cert
requirement that makes them work.

---

## 1. What a webhook adds over controller validation

Your controller already reacts to invalid specs (Session 9), but only *after* the
object is stored, and only by logging/eventing. An **admission webhook** runs
during `kubectl apply`, *before* storage, and can:

- **Default** — fill in missing fields (mutating webhook). e.g. empty
  `spec.message` → `"hello"`.
- **Validate** — reject the object outright with an error the user sees
  immediately (validating webhook). e.g. message longer than 100 chars →
  `denied`.

The difference the user feels: `kubectl apply` fails *fast* with a clear message,
instead of the object being accepted and then sitting broken.

## 2. Scaffold the webhook

```bash
kubebuilder create webhook --group platform --version v1alpha1 --kind PlatformService \
  --defaulting --programmatic-validation
```

This generates `api/v1alpha1/platformservice_webhook.go` (name may include a
version suffix) with stubs for defaulting and validation, and wires webhook config
into `config/`.

## 3. Implement defaulting

📄 In the generated webhook file, find the `Default` method and set a default:

```go
func (d *PlatformServiceCustomDefaulter) Default(ctx context.Context, obj runtime.Object) error {
	svc, ok := obj.(*platformv1alpha1.PlatformService)
	if !ok {
		return fmt.Errorf("expected a PlatformService, got %T", obj)
	}
	if svc.Spec.Message == "" {
		svc.Spec.Message = "hello"   // sensible default
	}
	return nil
}
```

### 🧠 Go note — type assertion `obj.(*T)`

Webhook callbacks receive a generic `runtime.Object`. `obj.(*platformv1alpha1.PlatformService)`
is a **type assertion**: "treat this as a `*PlatformService`." The `, ok` form is
the safe version — `ok` is false instead of panicking if the type is wrong. You
saw the same comma-ok idiom with maps.

## 4. Implement validation

📄 Find `ValidateCreate` (and `ValidateUpdate`) and add a rule:

```go
func (v *PlatformServiceCustomValidator) ValidateCreate(ctx context.Context, obj runtime.Object) (admission.Warnings, error) {
	svc, ok := obj.(*platformv1alpha1.PlatformService)
	if !ok {
		return nil, fmt.Errorf("expected a PlatformService, got %T", obj)
	}
	if len(svc.Spec.Message) > 100 {
		return nil, fmt.Errorf("spec.message must be 100 characters or fewer, got %d", len(svc.Spec.Message))
	}
	return nil, nil
}
```

Returning a non-nil error **rejects** the request; the user sees your message.
`admission.Warnings` lets you return non-fatal warnings (return `nil` for none).

> **Simpler alternative — CRD validation markers.** For length/enum/regex rules you
> often don't need a webhook at all. A marker on the field does it declaratively:
> ```go
> // +kubebuilder:validation:MaxLength=100
> // +kubebuilder:validation:MinLength=1
> Message string `json:"message,omitempty"`
> ```
> After `make manifests`, the API server enforces this itself — no webhook, no
> certs. **Prefer markers for simple rules; use webhooks for logic markers can't
> express** (cross-field checks, defaults that depend on other fields, external
> lookups).

## 5. The catch: webhooks need TLS certificates

The API server calls your webhook over **HTTPS**, so it needs a trusted cert.
That's why webhooks are more involved than a controller. Two paths:

- **Development (envtest):** `make test` runs webhooks with auto-generated certs —
  the easiest way to exercise this logic (Session 13).
- **In-cluster:** install **cert-manager**, then enable the `[WEBHOOK]` and
  `[CERTMANAGER]` sections in `config/default/kustomization.yaml` before
  `make deploy`. cert-manager issues and rotates the serving cert.

```bash
# one-time, if you want to run webhooks in your Orb cluster:
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
kubectl -n cert-manager rollout status deploy/cert-manager-webhook
```

Then uncomment the webhook/certmanager patches (Kubebuilder marks them with
`# [WEBHOOK]` / `# [CERTMANAGER]`) and redeploy.

## 6. 🔬 Observe (via tests is easiest)

If you set up cert-manager and deployed:

```bash
kubectl apply -f - <<'EOF'
apiVersion: platform.example.io/v1alpha1
kind: PlatformService
metadata:
  name: toolong
spec:
  message: "<paste 120 characters here>"
EOF
# -> admission webhook denied the request: spec.message must be 100 characters or fewer
```

And an object with no message gets `hello` filled in by the defaulter.

---

## Checkpoint

1. What's the difference between a **defaulting** and a **validating** webhook?
   *(mutate/fill-in vs accept/reject)*
2. When should you use a CRD **validation marker** instead of a webhook? *(simple,
   single-field rules — length/enum/regex)*
3. Why do webhooks need cert-manager (or envtest certs)? *(the API server calls
   them over HTTPS and must trust the cert)*

**Next:** [Session 13 — Testing operators](./session-13-testing.md), where envtest
lets you exercise all of this without a full cluster.
