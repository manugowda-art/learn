# Session 5 — What Really Happened

**Goal:** turn what you observed into a mental model you can reason with — then
prove you've got it by answering 7 questions.

No new code. Read this slowly.

---

## The pipeline behind `.For` and `.Owns`

When you called `make run`, controller-runtime set up this machinery for you:

```
  Kubernetes API  ──watch──▶  Informer (cache)  ──▶  Work Queue  ──▶  Reconcile(name)
       ▲                                                                     │
       └──────────────── create/update/delete ◀──────────────────  your logic
```

1. **Watch.** For every type you registered (`.For(PlatformService)`,
   `.Owns(ConfigMap)`), an **informer** opens a watch on the API server and keeps
   a local **cache** of those objects. This is why reading is fast and why the
   controller notices changes.
2. **Enqueue.** When a watched object changes, its owner's name is put on a
   **work queue**. `.Owns` is the clever bit: a change to a ConfigMap enqueues the
   *PlatformService that owns it*, not the ConfigMap.
3. **Reconcile.** A worker pulls a name off the queue and calls your
   `Reconcile(name)`. The queue **de-duplicates** — ten rapid changes collapse
   into (roughly) one reconcile. That's why your logic must always work from
   *current* state, not a change list.

## Level-triggered, not edge-triggered

This is the idea that ties every experiment together.

- **Edge-triggered** = "react to *the event*." (A doorbell: miss the ring, miss
  the event.)
- **Level-triggered** = "react to *the current state*." (A thermostat: it doesn't
  care how many times the temperature changed — it reads the room now and acts.)

Kubernetes controllers are **level-triggered**. `Reconcile` is handed a *name*,
not a diff. It fetches the object and makes reality correct *right now*. That
single design choice explains everything you saw:

| You saw (Session 4) | Because level-triggered means… |
|---|---|
| Deleted ConfigMap reappears | reconcile reads "ConfigMap missing" → creates it |
| Restart causes no damage | on startup it re-reads state and re-asserts it |
| Missed/duplicate events don't matter | it never relies on events, only current state |
| Manual edit *wasn't* reverted | your logic didn't *assert contents* — only existence |

The last row is the point of Session 6: level-triggering gives you the *chance* to
correct drift, but only if your `Reconcile` actually enforces the full desired
state.

## Idempotency — the one property Reconcile must have

Because reconcile can run **any number of times** (restarts, resyncs, duplicate
events), running it twice must be safe. Your create-if-absent check is a baby step
toward this. A fully idempotent reconcile can run 1,000 times and leave the world
in the same correct state. Keep this rule in mind for everything you write next.

## Owner references — lifecycle glue

`SetControllerReference` wrote a small block into the ConfigMap's metadata saying
"my owner is PlatformService/demo." That one fact gave you two behaviors with zero
extra code:

- **Garbage collection:** delete the owner → Kubernetes deletes the owned object.
- **Reverse watch:** `.Owns` uses ownership to map a ConfigMap event back to its
  owner, so owned-object changes trigger the owner's reconcile.

---

## The gate: answer these 7 before Part II

Say each answer out loud (or write it). If any is fuzzy, revisit the linked
session. Model answers are hidden — try first.

**1. What is a CRD?**
<details><summary>answer</summary>A CustomResourceDefinition registers a new *kind*
of object with the Kubernetes API — a schema/noun. After installing ours,
`PlatformService` behaves like a built-in kind. *(Session 2)*</details>

**2. What is a Custom Resource?**
<details><summary>answer</summary>An *instance* of a CRD's kind — one concrete
object, e.g. the `demo` PlatformService with `spec.message: hello`. CRD = class,
CR = object. *(Session 1–2)*</details>

**3. Why does the controller exist?**
<details><summary>answer</summary>A CRD only *stores* data; it has no behavior. The
controller supplies the behavior — it watches CRs and reconciles actual state to
match desired state. *(Session 2–3)*</details>

**4. When does `Reconcile` run?**
<details><summary>answer</summary>Whenever a watched object changes: the
PlatformService itself (`.For`) or a ConfigMap it owns (`.Owns`) — plus on startup
and periodic resyncs. It's called with the object's name, level-triggered.
*(Session 3–5)*</details>

**5. What does "desired state" mean?**
<details><summary>answer</summary>What the user declared in `spec` — the intent
("a config holding this message"). The controller's job is to make the world match
it. `status` (later) is the *observed* state. *(Session 2–3)*</details>

**6. What happens after `kubectl apply`?**
<details><summary>answer</summary>The API server validates the object against the
CRD schema and stores it in etcd. That storage change is a watch event → the
controller's queue gets the object's name → `Reconcile` runs and creates/updates
the ConfigMap. `apply` itself does *not* create the ConfigMap; the controller
does. *(Session 2–4)*</details>

**7. Why does deleting the ConfigMap make the controller react?**
<details><summary>answer</summary>The ConfigMap carries an owner reference to the
PlatformService, and the controller `.Owns(&ConfigMap{})`. Deleting the ConfigMap
is a watch event that maps back to its owner and enqueues a reconcile of the
PlatformService, which recreates it. *(Session 3–4)*</details>

---

## ✅ You've finished Part I

You built a real operator, watched it self-heal, and understand *why* it behaves
the way it does. You also found — by breaking it — the one thing it can't yet do:
enforce contents. That's the doorway to Part II.

**Next:** [Session 6 — Idempotency & updates](./session-06-idempotency-and-updates.md),
the start of Part II (idempotent updates, status, events, error/requeue handling,
finalizers). Clear the 7 questions above first — Part II assumes them.
