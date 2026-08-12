# Weekend Project · Week 2 — Parse a Pod Dump 🏗️

**Goal:** take realistic `kubectl get pods` text output and turn it into
structured data (a list of dicts) you can query. This is the bridge between
"messy text from a command" and "data I can compute on" — a skill you'll use for
the rest of your career.

**Time:** 1.5–2 hours.

---

## The brief

You're given the raw text of a `kubectl get pods -A` command. Parse it into a
list of dictionaries, then answer questions about it using the list/dict/set/
comprehension skills from this week.

### The input

Save this as a multi-line string in your script (in Week 3 you'll read it from a
real file, and in Week 10 from the live cluster):

```python
raw = """\
NAMESPACE     NAME                        READY   STATUS             RESTARTS   AGE
team-btp      web-1                       1/1     Running            0          5d
team-btp      web-2                       1/1     Running            3          5d
team-btp      db-1                        0/1     CrashLoopBackOff   27         5d
default       cache-1                     1/1     Running            1          12d
default       api-gateway-7d9f            1/1     Running            0          2d
kube-system   coredns-abc123              1/1     Running            0          20d
kube-system   metrics-server-xyz789       0/1     Pending            0          1h
team-ci       runner-1                    1/1     Running            8          3d
"""
```

### Requirements

1. **Parse.** Turn `raw` into a list of dicts, one per pod, with keys
   `namespace`, `name`, `ready`, `status`, `restarts` (as an int), `age`. Skip
   the header line.
2. **Query** — print answers to each:
   - How many pods are there in total?
   - How many are **not** `Running`?
   - Which pods have **more than 5** restarts? (name + restart count)
   - What is the set of **distinct namespaces**?
   - How many pods are in each namespace? (a `namespace -> count` dict)
   - Which namespaces contain at least one non-`Running` pod?
3. **Report.** Print a clean, aligned summary table of all pods.

### Hints

- `raw.strip().splitlines()` gives you a list of lines. Skip the first (header).
- Bare `line.split()` collapses the multiple spaces between columns into clean
  fields.
- The columns are, in order: namespace, name, ready, status, restarts, age —
  so `fields[0]` through `fields[5]`.
- Convert restarts with `int(fields[4])`.

---

## Reference solution

Build it yourself first — this one ties together everything from Week 2.

<details>
<summary>Reference solution</summary>

```python
# parse_pods.py

raw = """\
NAMESPACE     NAME                        READY   STATUS             RESTARTS   AGE
team-btp      web-1                       1/1     Running            0          5d
team-btp      web-2                       1/1     Running            3          5d
team-btp      db-1                        0/1     CrashLoopBackOff   27         5d
default       cache-1                     1/1     Running            1          12d
default       api-gateway-7d9f            1/1     Running            0          2d
kube-system   coredns-abc123              1/1     Running            0          20d
kube-system   metrics-server-xyz789       0/1     Pending            0          1h
team-ci       runner-1                    1/1     Running            8          3d
"""


def parse(raw_text):
    """Parse `kubectl get pods -A` output into a list of pod dicts."""
    lines = raw_text.strip().splitlines()
    pods = []
    for line in lines[1:]:               # skip the header row
        fields = line.split()            # collapse runs of spaces
        pods.append({
            "namespace": fields[0],
            "name": fields[1],
            "ready": fields[2],
            "status": fields[3],
            "restarts": int(fields[4]),
            "age": fields[5],
        })
    return pods


def summarize(pods):
    total = len(pods)
    not_running = [p for p in pods if p["status"] != "Running"]
    high_restarts = [p for p in pods if p["restarts"] > 5]
    namespaces = {p["namespace"] for p in pods}

    per_ns = {}
    for p in pods:
        per_ns[p["namespace"]] = per_ns.get(p["namespace"], 0) + 1

    troubled_ns = {p["namespace"] for p in pods if p["status"] != "Running"}

    print(f"Total pods:        {total}")
    print(f"Not Running:       {len(not_running)} "
          f"({[p['name'] for p in not_running]})")
    print(f"High restarts (>5):{[(p['name'], p['restarts']) for p in high_restarts]}")
    print(f"Namespaces:        {sorted(namespaces)}")
    print(f"Pods per namespace:{per_ns}")
    print(f"Troubled namespaces:{sorted(troubled_ns)}")


def report(pods):
    print()
    print(f"{'NAMESPACE':<14}{'NAME':<26}{'STATUS':<18}{'RESTARTS':>8}")
    print("-" * 66)
    for p in pods:
        print(f"{p['namespace']:<14}{p['name']:<26}"
              f"{p['status']:<18}{p['restarts']:>8}")


def main():
    pods = parse(raw)
    summarize(pods)
    report(pods)


main()
```

Expected summary output:

```
Total pods:        8
Not Running:       2 (['db-1', 'metrics-server-xyz789'])
High restarts (>5):[('db-1', 27), ('runner-1', 8)]
Namespaces:        ['default', 'kube-system', 'team-btp', 'team-ci']
Pods per namespace:{'team-btp': 3, 'default': 2, 'kube-system': 2, 'team-ci': 1}
Troubled namespaces:['kube-system', 'team-btp']
```

</details>

---

## Stretch goals

- Add a function `pods_in(pods, namespace)` that returns only pods in a given
  namespace — a reusable query helper.
- Sort the report so non-`Running` pods appear first.
- Compute the "most restart-prone namespace" (highest total restarts).

---

## What you just proved

You can take the raw output of a real command and turn it into queryable
structured data — the fundamental move behind every reporting and monitoring
tool. In Week 3 you'll read this from a file and handle errors; in Week 10 the
`raw` string gets replaced by a live call to your Orb cluster's API, and this
exact parsing/summarizing code keeps working. You're building the real thing, one
layer at a time. 🎉
