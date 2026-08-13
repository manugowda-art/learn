# Session 17 — Packaging & Distribution

**Goal:** turn your operator from "runs on my machine" into something others can
install — a single manifest, a portable image, and an awareness of OLM.

**New concepts:** the installer manifest, multi-arch images, Kustomize overlays,
OLM bundles.

---

## 1. The single-file installer

Others shouldn't need your source tree to install the operator. Kubebuilder can
render everything (CRD + RBAC + Deployment + namespace) into one YAML:

```bash
make build-installer IMG=platform-operator:v1
```

🔬 This writes `dist/install.yaml`. Anyone can then:

```bash
kubectl apply -f https://raw.githubusercontent.com/manugowda-art/learn/main/dist/install.yaml
```

That one command is your operator's "install button." Commit `dist/install.yaml`
so the URL works.

## 2. Kustomize overlays — same operator, different environments

`config/` is a **Kustomize** tree. The `make deploy` you ran renders
`config/default`, which composes:

- `config/crd` — the CRDs
- `config/rbac` — ServiceAccount + Role/binding
- `config/manager` — the controller Deployment

### 🧠 The mental model — bases + overlays

Kustomize lets you define a **base** and then **overlay** environment-specific
patches (dev vs prod: different replica counts, resource limits, image tags)
*without copying* the YAML. You'd add `config/overlays/prod` that patches the
base. This is why operators ship as Kustomize trees rather than a pile of static
YAML — one source, many environments.

Peek at how it's assembled:

```bash
kubectl kustomize config/default | head -40
```

That's the exact YAML `make deploy` applies — nothing hidden.

## 3. Multi-architecture images

Your Mac is `arm64`; many clusters are `amd64`. A single-arch image won't run
everywhere. Build a **multi-arch** image with Docker buildx:

```bash
make docker-buildx IMG=<your-registry>/platform-operator:v1
```

This builds for `linux/amd64` *and* `linux/arm64` and pushes a manifest list, so
the right variant runs on any node. (For local OrbStack-only use, the single-arch
`make docker-build` is fine — multi-arch matters when you distribute.)

> To distribute for real you need a registry (Docker Hub, GHCR, etc.). Push there;
> reference that image in your installer/overlay. OrbStack's local-image trick only
> works on your own machine.

## 4. OLM — the app-store model (awareness)

The **Operator Lifecycle Manager (OLM)** is how operators are distributed and
managed on many clusters (it powers OperatorHub). It adds:

- a **bundle** (your CRDs + a `ClusterServiceVersion` describing the operator),
- versioned **channels** and automatic **upgrades**,
- dependency resolution between operators.

Kubebuilder can scaffold a bundle:

```bash
make bundle IMG=<registry>/platform-operator:v1
make bundle-build bundle-push BUNDLE_IMG=<registry>/platform-operator-bundle:v1
```

You don't need OLM for a personal or single-cluster operator — `dist/install.yaml`
is simpler. Reach for OLM when you're publishing to many clusters/teams and want
managed upgrades. Know it exists; adopt it when the need is real.

## 5. Choose the right distribution for the audience

| Audience | Use |
|----------|-----|
| Just you / one cluster | `make deploy` or `dist/install.yaml` |
| A team, a few clusters | `dist/install.yaml` + a real registry image + Kustomize overlays |
| Many clusters, managed upgrades | OLM bundle on OperatorHub / a catalog |

Don't over-package. Ship the simplest thing that reaches your users.

---

## Checkpoint

1. What does `make build-installer` produce and why is it useful? *(a single
   `dist/install.yaml` — one-command install without your source tree)*
2. What problem do Kustomize overlays solve? *(environment-specific config from one
   base, no YAML duplication)*
3. When is OLM worth it? *(distributing to many clusters/teams with managed,
   versioned upgrades — not for a single cluster)*

**Next:** [Session 18 — Capstone](./session-18-capstone.md) — design and ship your
own operator, start to finish.
