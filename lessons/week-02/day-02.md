# Week 2 · Day 2 — Dictionaries

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Create dictionaries and look up values by key.
- Add, update, and delete entries.
- Iterate over keys, values, and items.
- Safely handle missing keys.
- Work with **nested** dictionaries — the shape of every JSON/API response.

> This is the most important data structure in the course for a platform
> engineer. Every Kubernetes object, every API response, every config file is a
> dictionary (or a list of them) once it's in Python. Spend real time here.

---

## Concepts

### What a dictionary is

A dictionary (`dict`) maps **keys** to **values**. Unlike a list (indexed by
position `0, 1, 2`), a dict is indexed by *meaningful keys*:

```python
pod = {
    "name": "web-1",
    "namespace": "team-btp",
    "restarts": 3,
    "ready": True,
}
```

Think of it as a labeled record. This exact shape is what you get back when you
ask Kubernetes about a pod.

### Looking up values

```python
print(pod["name"])         # web-1
print(pod["restarts"])     # 3
```

Looking up a key that doesn't exist raises `KeyError`. For safety, use `.get()`:

```python
print(pod.get("name"))          # web-1
print(pod.get("cpu"))           # None — no error, key just isn't there
print(pod.get("cpu", 0))        # 0 — supply a default for missing keys
```

**Rule of thumb:** use `pod["name"]` when the key must exist (a bug if it
doesn't); use `pod.get("name", default)` when it's genuinely optional. API data
is full of optional fields, so you'll reach for `.get()` a lot.

### Adding, updating, deleting

```python
pod["cpu_millicores"] = 250    # add a new key
pod["restarts"] = 4            # update an existing key (same syntax)

del pod["ready"]               # delete a key
removed = pod.pop("cpu", None) # remove & return, with a default if absent
```

### Checking for a key

```python
if "namespace" in pod:          # checks KEYS, not values
    print(pod["namespace"])
```

### Iterating

```python
pod = {"name": "web-1", "namespace": "team-btp", "restarts": 3}

for key in pod:                 # iterating a dict gives you its KEYS
    print(key)

for key, value in pod.items():  # .items() gives key/value pairs — use this most
    print(f"{key}: {value}")

for value in pod.values():      # just the values
    print(value)
```

`.items()` is the workhorse — it's how you walk a whole record.

### A list of dicts — the most common real shape

APIs almost always return a **list of dictionaries** (many records). This is the
single most important pattern to get comfortable with:

```python
pods = [
    {"name": "web-1", "namespace": "team-btp", "restarts": 0},
    {"name": "db-1",  "namespace": "team-btp", "restarts": 27},
    {"name": "web-2", "namespace": "default",  "restarts": 3},
]

# Loop over records and access fields by key:
for pod in pods:
    print(f"{pod['name']} in {pod['namespace']}: {pod['restarts']} restarts")

# Filter: pods with restarts over 10
unhealthy = []
for pod in pods:
    if pod["restarts"] > 10:
        unhealthy.append(pod["name"])
print("Unhealthy:", unhealthy)   # ['db-1']
```

### Nested dictionaries

Real API data nests dicts inside dicts. Kubernetes objects look like this:

```python
pod = {
    "metadata": {
        "name": "web-1",
        "namespace": "team-btp",
        "labels": {"app": "web", "tier": "frontend"},
    },
    "status": {
        "phase": "Running",
        "restartCount": 3,
    },
}

# Drill down key by key:
print(pod["metadata"]["name"])                 # web-1
print(pod["metadata"]["labels"]["app"])        # web
print(pod["status"]["phase"])                  # Running

# Safe drilling when a level might be missing:
labels = pod.get("metadata", {}).get("labels", {})
print(labels.get("tier", "unknown"))           # frontend
```

That chained `.get("x", {})` pattern — defaulting to an empty dict so the next
`.get()` still works — is how you survive messy, inconsistent API data without
crashing. Memorize it.

### Counting with a dict

A dict is the natural way to tally things:

```python
pods = [
    {"name": "web-1", "namespace": "team-btp"},
    {"name": "db-1",  "namespace": "team-btp"},
    {"name": "web-2", "namespace": "default"},
]

counts = {}
for pod in pods:
    ns = pod["namespace"]
    counts[ns] = counts.get(ns, 0) + 1   # default 0, then increment

print(counts)   # {'team-btp': 2, 'default': 1}
```

`counts.get(ns, 0) + 1` is the canonical "count occurrences" idiom. (There's a
purpose-built `collections.Counter` for this — you'll meet it in Week 5 — but do
it by hand first.)

---

## Hands-on

Use this data for the exercises:

```python
pods = [
    {"name": "web-1",   "namespace": "team-btp", "restarts": 0,  "ready": True},
    {"name": "db-1",    "namespace": "team-btp", "restarts": 27, "ready": False},
    {"name": "web-2",   "namespace": "default",  "restarts": 3,  "ready": True},
    {"name": "cache-1", "namespace": "default",  "restarts": 1,  "ready": True},
    {"name": "worker-1","namespace": "team-btp", "restarts": 14, "ready": False},
]
```

1. **Single record.** Print `db-1`'s restart count by finding it in the list
   (loop until `pod["name"] == "db-1"`).

2. **Not-ready pods.** Print the names of all pods where `ready` is `False`.

3. **Count by namespace.** Build a dict mapping each namespace to how many pods
   it has. (Expected: `{'team-btp': 3, 'default': 2}`.)

4. **Safe access.** Try to read `pods[0]["cpu"]` with `.get()`, defaulting to
   the string `"n/a"`, and print it. Confirm it doesn't crash.

5. **Enrich records.** Loop over the pods and add a new key `"healthy"` to each
   one, `True` only if `ready` is `True` and `restarts < 10`. Then print each
   pod's name and its new `healthy` value.

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
for pod in pods:
    if pod["name"] == "db-1":
        print(pod["restarts"])   # 27
        break

# 2
for pod in pods:
    if not pod["ready"]:
        print(pod["name"])       # db-1, worker-1

# 3
counts = {}
for pod in pods:
    ns = pod["namespace"]
    counts[ns] = counts.get(ns, 0) + 1
print(counts)                    # {'team-btp': 3, 'default': 2}

# 4
print(pods[0].get("cpu", "n/a"))  # n/a

# 5
for pod in pods:
    pod["healthy"] = pod["ready"] and pod["restarts"] < 10
    print(pod["name"], pod["healthy"])
# web-1 True, db-1 False, web-2 True, cache-1 True, worker-1 False
```

</details>

---

## Platform Engineer Connection

When you run `kubectl get pod web-1 -o json`, you get back exactly the nested
structure from today's "nested dictionaries" section — `metadata`, `spec`,
`status`, `labels`, and all. In Week 3 you'll parse that JSON into a Python dict,
and in Week 10 the Kubernetes client hands you these dicts directly. Today's
skills — drilling into nested keys, defaulting safely with `.get(..., {})`,
filtering a list of records, tallying by a field — are *the* core skills for
every automation and reporting tool you'll ever write against an API. This is the
day the course starts feeling like your actual job.

---

## If you have extra time

- Explore `dict.keys()`, `dict.values()`, `dict.update({...})`, and merging with
  `{**a, **b}` or (Python 3.9+) `a | b`.
- Learn `collections.defaultdict(int)` — it makes the "count occurrences" pattern
  even cleaner. Preview: `from collections import defaultdict`. We cover it
  properly in Week 5.
- Dictionaries preserve insertion order (since Python 3.7) — the order you add
  keys is the order you iterate them. Verify it yourself.

**Tomorrow:** tuples and sets — the other two containers, and knowing when each
one is the right tool.
