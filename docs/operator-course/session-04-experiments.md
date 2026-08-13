# Session 4 — The Four Experiments

**Goal:** build intuition by breaking things. For each experiment: **predict
first**, then run it, then inspect with real tools, then read the explanation.

Keep `make run` going in one terminal. Work in a second terminal. Don't skip the
"predict" step — being wrong is how the lesson sticks.

Your debugging toolkit for this session:

```bash
kubectl get <kind> <name>            # does it exist? basic state
kubectl get <kind> <name> -o yaml    # full detail
kubectl describe <kind> <name>       # human summary + events at the bottom
kubectl get events --sort-by=.lastTimestamp   # what the cluster did, in order
# and: the make run terminal = your controller's logs
```

---

## Experiment 1 — Delete the ConfigMap

🔮 **Predict:** you delete the ConfigMap the operator created. What happens?

🖥️
```bash
kubectl delete configmap demo
kubectl get configmap demo         # run this immediately, then again a second later
```

🔬 **Observe:** it comes back almost instantly. Check the `make run` logs — you'll
see a fresh `created ConfigMap demo` line.

**Why:** you added `.Owns(&corev1.ConfigMap{})` in `SetupWithManager`. The
controller *watches* ConfigMaps it owns. Deleting one is a change event → the
controller enqueues a reconcile of the **owner** (the `demo` PlatformService) →
your reconcile runs, sees the ConfigMap is missing, recreates it. This is
**self-healing**, and it's the single most important operator behavior. *(This
answers checkpoint #7: "why deleting the ConfigMap causes the controller to
react.")*

---

## Experiment 2 — Modify the ConfigMap by hand

🔮 **Predict:** you manually change the ConfigMap's data. Does the operator revert
it?

🖥️
```bash
kubectl patch configmap demo --type merge -p '{"data":{"message":"HACKED"}}'
kubectl get configmap demo -o jsonpath='{.data.message}{"\n"}'
```

🔬 **Observe:** it still says `HACKED`. The operator did **not** fix it.

**Why:** the edit *did* wake the controller (it's an owned object, so reconcile
ran — you may see activity in the logs). But look at your reconcile logic: it
only **creates when absent**. The ConfigMap exists, so it does nothing. The
controller currently guarantees *existence*, not *contents*.

**This is a real limitation, and it's intentional.** You just discovered *why*
operators need update logic. Fixing this — making the operator continuously
enforce the desired contents — is **Session 6**.

---

## Experiment 3 — Change `spec.message`

🔮 **Predict:** you change the desired message on the PlatformService. Does the
ConfigMap update?

🖥️
```bash
kubectl patch platformservice demo --type merge -p '{"spec":{"message":"goodbye"}}'
kubectl get platformservice demo -o jsonpath='{.spec.message}{"\n"}'   # goodbye
kubectl get configmap demo      -o jsonpath='{.data.message}{"\n"}'   # still HACKED/hello
```

🔬 **Observe:** the PlatformService says `goodbye`, but the ConfigMap didn't
change.

**Why:** same root cause as Experiment 2. Changing the spec *did* trigger a
reconcile (the controller watches PlatformServices via `.For`). But create-only
logic sees the ConfigMap already exists and skips. **Desired state moved; actual
state didn't follow.** Session 6 closes this gap with `CreateOrUpdate`.

> Notice how Experiments 2 and 3 have the *same* fix. That's not a coincidence —
> "make contents match" handles both drift and spec changes. Good operators don't
> special-case *how* reality got wrong; they just re-assert desired state.

---

## Experiment 4 — Restart the operator

🔮 **Predict:** you stop and restart the controller. Does anything break? Does it
re-create or duplicate anything?

🖥️ In the `make run` terminal press `Ctrl-C`, then:
```bash
make run
```

🔬 **Observe:** on startup the logs show it reconciling `demo` again — but nothing
is duplicated and no errors appear. The ConfigMap already exists, so reconcile is
a clean no-op.

**Why:** the controller doesn't replay a history of past events. On startup it
**lists all PlatformServices and reconciles each from current reality** — desired
vs actual, right now. Because your reconcile is *idempotent for existence*
(create-only-if-absent), running it again changes nothing. This is why operators
survive restarts, crashes, and missed events: they always re-derive the world
from scratch. (The formal name is **level-triggered** — Session 5.)

---

## Bonus — Delete the PlatformService

🔮 **Predict:** you delete the `demo` PlatformService itself. What happens to the
ConfigMap?

🖥️
```bash
kubectl delete platformservice demo
kubectl get configmap demo
```

🔬 **Observe:** the ConfigMap is gone too — you didn't delete it.

**Why:** the **owner reference** from `SetControllerReference`. Kubernetes'
garbage collector deletes objects whose owner is deleted. You got cascading
cleanup for free, with no delete code in your controller. *(Explicit cleanup that
must run before deletion — like external resources — needs **finalizers**,
Session 10.)*

---

## Reset for later

```bash
kubectl apply -f config/samples/platform_v1alpha1_platformservice.yaml
```

## Checkpoint

You've now *seen*:
- self-healing on owned-object deletion (Exp 1),
- the create-only limitation on drift and spec changes (Exp 2, 3),
- idempotent, restart-safe reconciliation (Exp 4),
- owner-reference garbage collection (Bonus).

**Next:** [Session 5 — What really happened](./session-05-what-really-happened.md)
turns these observations into the mental model, and gives you the 7 questions you
must be able to answer before Part II.
