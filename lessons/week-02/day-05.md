# Week 2 · Day 5 — Comprehensions

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Transform a list with a **list comprehension**.
- Filter with an `if` clause.
- Build **dict** and **set** comprehensions.
- Know when a comprehension improves readability — and when a plain loop wins.

---

## Concepts

### The idea

You've written this pattern many times this week:

```python
result = []
for item in collection:
    result.append(transform(item))
```

A **list comprehension** expresses the same thing in one line:

```python
result = [transform(item) for item in collection]
```

Read it right-to-left-ish: "for each `item` in `collection`, compute
`transform(item)`, and collect the results into a list." It's not just shorter —
once you're used to it, it's *clearer*, because the intent ("transform every
element") is stated up front.

### Basic transformation

```python
cpu_percents = [45, 92, 30, 78]

# Old way:
doubled = []
for c in cpu_percents:
    doubled.append(c * 2)

# Comprehension:
doubled = [c * 2 for c in cpu_percents]
print(doubled)   # [90, 184, 60, 156]

# Extract one field from a list of dicts (VERY common):
pods = [{"name": "web-1"}, {"name": "db-1"}, {"name": "web-2"}]
names = [pod["name"] for pod in pods]
print(names)     # ['web-1', 'db-1', 'web-2']
```

That last one — pulling a single field out of a list of records — is something
you'll write dozens of times against API data.

### Filtering with `if`

Add an `if` at the end to keep only some items:

```python
cpu_percents = [45, 92, 30, 78, 88]

high = [c for c in cpu_percents if c > 80]
print(high)      # [92, 88]

# Combine transform + filter: names of pods with too many restarts
pods = [
    {"name": "web-1", "restarts": 0},
    {"name": "db-1", "restarts": 27},
    {"name": "worker-1", "restarts": 14},
]
unhealthy = [p["name"] for p in pods if p["restarts"] > 10]
print(unhealthy) # ['db-1', 'worker-1']
```

The shape is: `[EXPRESSION for VAR in ITERABLE if CONDITION]`. The `if` filters
*which* items are included; the expression decides *what* you collect for each.

### A conditional expression *inside* the comprehension

Don't confuse the filtering `if` (at the end) with a value-choosing `if/else`
(at the front). Use the latter to transform each item differently:

```python
cpu_percents = [45, 92, 30]

labels = ["high" if c > 80 else "ok" for c in cpu_percents]
print(labels)    # ['ok', 'high', 'ok']
```

- **Front `if/else`** = choose the value (must have `else`).
- **End `if`** = filter items (no `else`).

### Dict comprehensions

Same idea, producing a dictionary with `{key: value for ...}`:

```python
pods = [
    {"name": "web-1", "restarts": 0},
    {"name": "db-1", "restarts": 27},
]

# Map name -> restarts
restart_map = {p["name"]: p["restarts"] for p in pods}
print(restart_map)   # {'web-1': 0, 'db-1': 27}

# Uppercase all keys of a dict
labels = {"app": "web", "tier": "frontend"}
upper = {k.upper(): v for k, v in labels.items()}
print(upper)         # {'APP': 'web', 'TIER': 'frontend'}
```

Building a lookup table (`name -> record`) with a dict comprehension is a
frequent move: it turns a list you have to scan into a dict you can index
instantly.

### Set comprehensions

`{expr for ...}` (no colon) produces a set — transform *and* deduplicate at once:

```python
pods = [
    {"name": "web-1", "namespace": "team-btp"},
    {"name": "db-1", "namespace": "team-btp"},
    {"name": "web-2", "namespace": "default"},
]
namespaces = {p["namespace"] for p in pods}
print(namespaces)    # {'team-btp', 'default'}
```

### When NOT to use a comprehension

Comprehensions are for *building a collection* from another. Don't force them:

- If the loop body does several statements or has side effects (printing,
  writing files, calling APIs), use a normal `for` loop.
- If the comprehension gets long or nested two-plus levels deep, a plain loop is
  more readable. Clever one-liners you can't read next week are a net loss.

```python
# DON'T do this just to be clever:
[print(p["name"]) for p in pods]   # abusing a comprehension for its side effect

# DO use a normal loop when you're acting, not building:
for p in pods:
    print(p["name"])
```

### A worked example

`~/dev/learn-python/day05_comp.py`:

```python
# day05_comp.py — comprehensions on realistic data

pods = [
    {"name": "web-1",   "namespace": "team-btp", "restarts": 0,  "cpu": 45},
    {"name": "db-1",    "namespace": "team-btp", "restarts": 27, "cpu": 30},
    {"name": "web-2",   "namespace": "default",  "restarts": 3,  "cpu": 88},
    {"name": "worker-1","namespace": "team-btp", "restarts": 14, "cpu": 92},
]

# 1. All pod names
names = [p["name"] for p in pods]

# 2. Names of pods needing attention (restarts > 10 OR cpu > 85)
attention = [p["name"] for p in pods if p["restarts"] > 10 or p["cpu"] > 85]

# 3. Lookup: name -> namespace
ns_of = {p["name"]: p["namespace"] for p in pods}

# 4. Distinct namespaces in use
namespaces = {p["namespace"] for p in pods}

print("All:        ", names)
print("Attention:  ", attention)
print("Namespace of db-1:", ns_of["db-1"])
print("Namespaces: ", namespaces)
```

---

## Hands-on

Use this data:

```python
pods = [
    {"name": "web-1",   "namespace": "team-btp", "restarts": 0,  "ready": True},
    {"name": "db-1",    "namespace": "team-btp", "restarts": 27, "ready": False},
    {"name": "web-2",   "namespace": "default",  "restarts": 3,  "ready": True},
    {"name": "cache-1", "namespace": "default",  "restarts": 1,  "ready": True},
    {"name": "worker-1","namespace": "team-btp", "restarts": 14, "ready": False},
]
```

1. **Transform.** Build a list of all pod names in UPPERCASE using a
   comprehension.

2. **Filter.** Build a list of the names of pods that are **not** ready.

3. **Transform + filter.** Build a list of `restarts` values, but only for pods
   in the `team-btp` namespace.

4. **Label each item.** Build a list of strings like `"web-1: ok"` or
   `"db-1: needs-attention"`, where a pod needs attention if `restarts > 10`.
   (Use a front `if/else` inside an f-string.)

5. **Dict comprehension.** Build a lookup mapping each pod name to its restart
   count. Then use it to print `db-1`'s restarts by key lookup.

6. **Set comprehension.** Build the set of distinct namespaces that contain at
   least one not-ready pod.

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
upper_names = [p["name"].upper() for p in pods]

# 2
not_ready = [p["name"] for p in pods if not p["ready"]]
# ['db-1', 'worker-1']

# 3
btp_restarts = [p["restarts"] for p in pods if p["namespace"] == "team-btp"]
# [0, 27, 14]

# 4
labels = [
    f"{p['name']}: {'needs-attention' if p['restarts'] > 10 else 'ok'}"
    for p in pods
]
# ['web-1: ok', 'db-1: needs-attention', 'web-2: ok', 'cache-1: ok', 'worker-1: needs-attention']

# 5
restart_map = {p["name"]: p["restarts"] for p in pods}
print(restart_map["db-1"])   # 27

# 6
troubled_ns = {p["namespace"] for p in pods if not p["ready"]}
# {'team-btp'}
```

</details>

---

## Platform Engineer Connection

Comprehensions are the language you'll *think* in when slicing API data. "Give me
the names of all pods that aren't ready" becomes one line that reads almost like
the sentence. "Build a name→object lookup so I can cross-reference two API calls"
is a dict comprehension. When your Week 10 script fetches 300 pods from the
cluster, comprehensions are how you'll extract, filter, and reshape that data
into a report — concisely and readably. This completes your core Python data
toolkit: **containers** (lists/dicts/sets/tuples) plus **transforms**
(comprehensions).

---

## If you have extra time

- Learn about **generator expressions** — `(x for x in ...)` with parentheses.
  They're like comprehensions but produce items lazily, one at a time, which
  matters for large data. `sum(p["restarts"] for p in pods)` uses one without
  even building a list.
- Try a nested comprehension to flatten a list of lists:
  `[x for row in matrix for x in row]`. Powerful, but stop if it hurts to read.

**This weekend:** parse a realistic `kubectl get pods` text dump into structured
data and query it — combining strings, lists, dicts, and comprehensions. See
[`../../projects/week-02-parse-pods.md`](../../projects/week-02-parse-pods.md).
