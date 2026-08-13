# Session 11 — RBAC & Deploying In-Cluster

**Goal:** stop using `make run` (which runs on your laptop with *your*
credentials) and deploy the operator *inside* the cluster as a real Deployment —
with its own identity and permissions.

**New tools:** Docker image build on OrbStack, RBAC, Kustomize (`make deploy`).

---

## 1. Why `make run` isn't the real thing

`make run` is fantastic for development, but it cheats in two ways:

- It runs on your Mac, not in the cluster.
- It uses *your* kubeconfig — effectively cluster-admin. So RBAC is never tested.

A deployed operator runs as a Pod, authenticates as a **ServiceAccount**, and can
only do what its **RBAC** rules allow. Let's make that real.

## 2. RBAC comes from the markers you already wrote

Remember the `+kubebuilder:rbac` comments above `Reconcile`? Those *generate* the
RBAC manifests. You have (at least):

```go
// +kubebuilder:rbac:groups=platform.example.io,resources=platformservices,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=platform.example.io,resources=platformservices/status,verbs=get;update;patch
// +kubebuilder:rbac:groups=platform.example.io,resources=platformservices/finalizers,verbs=update
// +kubebuilder:rbac:groups=core,resources=configmaps,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=core,resources=events,verbs=create;patch
```

Add the `events` line if it's missing — you emit events now, so the operator needs
permission to create them. Then regenerate:

```bash
make manifests
```

🔬 Look at what appeared:

```bash
cat config/rbac/role.yaml
```

That ClusterRole is your markers, compiled. **Least privilege in action:** the
operator can touch PlatformServices, ConfigMaps, and Events — nothing else.

### 🧠 The mental model — least privilege

The marker → generated Role → bound to the operator's ServiceAccount. If your code
tries to do something the markers don't allow, the API server returns
`Forbidden`. Add the verb to the marker, regenerate, redeploy. This is why
`make run` can hide bugs: as admin, you never hit the wall.

## 3. Build the operator image on OrbStack

OrbStack shares its Docker engine with its Kubernetes, so an image you build
locally is directly usable by the cluster — no registry push needed.

```bash
make docker-build IMG=platform-operator:v1
```

🔬 Confirm it exists:

```bash
docker images | grep platform-operator
```

> **Why the `IMG=` tag matters:** the Deployment we're about to create references
> this exact image name. A non-`latest` tag like `:v1` defaults to
> `imagePullPolicy: IfNotPresent`, so the cluster uses your local image instead of
> trying to pull from a remote registry.

## 4. Deploy it

```bash
make deploy IMG=platform-operator:v1
```

This uses **Kustomize** to render and apply everything the operator needs:
namespace, ServiceAccount, ClusterRole + binding, and the controller Deployment.

🔬 **Observe the operator running as a Pod:**

```bash
kubectl get pods -n learn-system            # namespace is <project>-system
kubectl logs -n learn-system deploy/learn-controller-manager -f
```

*(If your generated names differ, `kubectl get deploy -A | grep controller` finds
them.)* You're now reading logs from the operator *inside* the cluster.

## 5. 🔬 Prove it works end-to-end

```bash
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml
kubectl get configmap demo -o jsonpath='{.data.message}{"\n"}'   # hello
```

The ConfigMap was created by the in-cluster operator, using its ServiceAccount and
RBAC — the real deal.

## 6. Break it: remove a permission

Delete the `configmaps` RBAC marker, `make manifests`, then
`make deploy IMG=platform-operator:v1` again, and delete/recreate the sample.

🔬 The operator logs will show `configmaps is forbidden: ... cannot create`. That's
RBAC doing its job. Restore the marker, regenerate, redeploy — green again. Now
you've *felt* least privilege, not just read about it.

## 7. Cleanup / back to dev

To tear down the in-cluster deployment and go back to `make run`:

```bash
make undeploy
```

---

## Checkpoint

1. What identity does the operator use in-cluster, and what bounds its powers?
   *(a ServiceAccount; RBAC Role/ClusterRole)*
2. Where do the RBAC manifests come from? *(the `+kubebuilder:rbac` markers →
   `make manifests`)*
3. Why didn't you need to push the image anywhere? *(OrbStack shares its Docker
   engine with its Kubernetes; local image + IfNotPresent)*

**Next:** [Session 12 — Admission webhooks](./session-12-webhooks.md).
