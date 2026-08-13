# Session 13 — Testing Operators

**Goal:** test your reconcile logic against a *real* API server (not mocks) using
**envtest**, so you can refactor with confidence.

**Go you'll meet:** Go's test files, and the Ginkgo/Gomega style Kubebuilder uses.

---

## 1. What envtest is (and isn't)

`envtest` starts a **real `kube-apiserver` and `etcd`** locally — but *no*
scheduler and *no* kubelet. So:

- ✅ You can create CRDs, apply Custom Resources, and run your controller against a
  genuine API server. CRD validation, status subresources, and webhooks all work.
- ❌ Pods never actually *run* (no kubelet). That's fine — operators are about API
  objects, not workloads executing.

This is the sweet spot for operator tests: real API behavior, fast, no cluster
needed.

## 2. Where tests live

Kubebuilder already scaffolded:

- `internal/controller/suite_test.go` — boots envtest, installs your CRDs, starts
  a manager. Shared setup for the package's tests.
- `internal/controller/platformservice_controller_test.go` — a stub test for your
  controller.

### 🧠 Go note — test files

Any file ending in `_test.go` is a test file; `go test` (and `make test`) compiles
and runs it. Kubebuilder uses **Ginkgo** (`Describe`/`Context`/`It`) and **Gomega**
(`Expect(...).To(...)`) for expressive, async-friendly tests — ideal because
controllers are eventually-consistent.

## 3. Write a real test

📄 In `platformservice_controller_test.go`, replace the stub `It(...)` with a test
that asserts the core behavior: *applying a PlatformService produces a ConfigMap.*

```go
var _ = Describe("PlatformService controller", func() {
	const (
		name      = "demo"
		namespace = "default"
	)

	It("creates a ConfigMap with the spec message", func() {
		ctx := context.Background()

		// Given: a PlatformService.
		svc := &platformv1alpha1.PlatformService{
			ObjectMeta: metav1.ObjectMeta{Name: name, Namespace: namespace},
			Spec:       platformv1alpha1.PlatformServiceSpec{Message: "hi-from-test"},
		}
		Expect(k8sClient.Create(ctx, svc)).To(Succeed())

		// Then: eventually a matching ConfigMap exists with the right data.
		Eventually(func(g Gomega) {
			var cm corev1.ConfigMap
			key := types.NamespacedName{Name: name, Namespace: namespace}
			g.Expect(k8sClient.Get(ctx, key, &cm)).To(Succeed())
			g.Expect(cm.Data["message"]).To(Equal("hi-from-test"))
		}).Should(Succeed())
	})
})
```

### Reading it

- `k8sClient` — the test client, set up by `suite_test.go`, pointed at envtest's
  API server.
- **`Eventually(...).Should(Succeed())`** — the crucial pattern. Reconcile is
  asynchronous: the ConfigMap doesn't exist the instant you create the
  PlatformService. `Eventually` retries the assertion until it passes or times
  out. Never assert operator effects synchronously.
- `types.NamespacedName` — the name+namespace key for `Get`.

## 4. Make sure the controller is started in the suite

📄 In `suite_test.go`, envtest starts a manager; ensure your reconciler is
registered there (Kubebuilder usually adds this, but confirm it exists):

```go
	err = (&PlatformServiceReconciler{
		Client: k8sManager.GetClient(),
		Scheme: k8sManager.GetScheme(),
		// Recorder: k8sManager.GetEventRecorderFor("platformservice-controller"),
	}).SetupWithManager(k8sManager)
	Expect(err).ToNot(HaveOccurred())
```

If you added a `Recorder` field (Session 8) and it's required, either set it here
or make your event calls nil-safe. Simplest: set it as shown (uncomment).

## 5. Run the tests

```bash
make test
```

The first run downloads the envtest binaries (apiserver/etcd) — give it a minute.

🔬 **Observe:** a green run means your reconcile logic works against a real API
server. Now break your reconcile (e.g., write the wrong data key) and re-run —
watch the test fail with a clear diff. That red-green cycle is your safety net for
every change in Parts III–IV.

## 6. Why this beats mocking

Mocking the Kubernetes client would test your *assumptions* about the API. envtest
tests against the *actual* API server — catching schema mismatches, status
subresource behavior, validation, and defaulting for real. For operators, prefer
envtest over hand-rolled mocks.

---

## Checkpoint

1. What does envtest give you that a unit-test mock doesn't? *(a real API server —
   real validation/status/webhook behavior)*
2. Why must you use `Eventually` for operator assertions? *(reconciliation is
   asynchronous; effects arrive shortly after, not instantly)*
3. What runs when you type `make test`? *(compiles `_test.go` files, boots
   envtest, runs the Ginkgo suite)*

**Next:** [Session 14 — Observability & operations](./session-14-observability.md).
