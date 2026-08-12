# Week 2 · Day 3 — Tuples & sets

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Use tuples for fixed, ordered records — and unpack them.
- Use sets for uniqueness and fast membership tests.
- Perform set operations (union, intersection, difference).
- Choose the right container for a given job.

---

## Concepts

### Tuples — like lists, but frozen

A tuple is an **ordered, immutable** sequence. You write it with parentheses (or
just commas):

```python
point = (3, 5)
pod = ("web-1", "team-btp", 3)     # name, namespace, restarts
single = ("only",)                 # a one-element tuple NEEDS the trailing comma
also_a_tuple = "web-1", "team-btp" # parentheses are often optional
```

You index and slice tuples exactly like lists:

```python
print(pod[0])     # web-1
print(pod[-1])    # 3
```

But you **cannot change** them — `pod[0] = "x"` raises `TypeError`. That's the
point: tuples are for data that shouldn't change after creation — a fixed record,
a coordinate, a return value bundling several things.

### Tuple unpacking — you've already been using it

Remember `for name, restarts in pods:` from Week 1? That's tuple unpacking:
Python splits a tuple into separate variables in one step.

```python
pod = ("web-1", "team-btp", 3)
name, namespace, restarts = pod       # unpack all three at once
print(name)       # web-1
print(restarts)   # 3

# Swap two variables with no temp — a party trick that's actually idiomatic:
a, b = 1, 2
a, b = b, a
print(a, b)       # 2 1
```

Functions often return multiple values as a tuple, which you unpack at the call
site:

```python
def min_max(numbers):
    return min(numbers), max(numbers)     # returns a tuple

low, high = min_max([5, 1, 9, 3])
print(low, high)   # 1 9
```

This is a very common and readable Go-and-Python-friendly pattern (Go returns
multiple values too — you'll see the parallel).

### When to use a tuple vs a list

- **List:** a collection you'll grow, shrink, or reorder ("all the pods").
- **Tuple:** a fixed-size record where position has meaning ("a (name, ns,
  restarts) row"), or when you want to guarantee it won't be mutated.

There's also a practical bonus: tuples can be **dictionary keys** and **set
members**; lists cannot (because they're mutable). More on that in a second.

### Sets — unordered collections of unique items

A set holds **unique** items with **no order**. Create with `{}` or `set()`:

```python
namespaces = {"default", "team-btp", "default", "kube-system"}
print(namespaces)   # {'default', 'team-btp', 'kube-system'} — dup removed!

empty = set()       # NOTE: {} makes an empty DICT, not a set
```

Two things sets are brilliant at:

**1. Deduplication** — instantly remove duplicates:

```python
node_names = ["node-a", "node-b", "node-a", "node-c", "node-b"]
unique = set(node_names)
print(unique)          # {'node-a', 'node-b', 'node-c'}
print(len(unique))     # 3 — how many distinct nodes
```

**2. Fast membership tests** — `x in some_set` is much faster than `x in
some_list` for large collections (constant time vs scanning). If you repeatedly
ask "is this in the collection?", a set is the right tool.

```python
allowed_namespaces = {"default", "team-btp", "team-ci"}
if "team-btp" in allowed_namespaces:
    print("allowed")
```

### Set operations — comparing two groups

This is where sets shine for platform work:

```python
running = {"web-1", "web-2", "db-1", "cache-1"}
desired = {"web-1", "web-2", "db-1", "worker-1"}

print(running | desired)   # union: everything in either
print(running & desired)   # intersection: in BOTH  -> {'web-1','web-2','db-1'}
print(running - desired)   # difference: running but NOT desired -> {'cache-1'}
print(desired - running)   # desired but NOT running -> {'worker-1'}
```

Read that last pair as: **`running - desired`** = "pods that shouldn't be there"
and **`desired - running`** = "pods that are missing." That's literally
reconciliation — the core idea behind Kubernetes controllers you'll build in
Week 21. Sets make "what changed between two states?" a one-liner.

### A worked example

`~/dev/learn-python/day03_sets.py`:

```python
# day03_sets.py — reconcile desired vs actual pods

desired = {"web-1", "web-2", "web-3", "db-1"}
actual  = {"web-1", "web-2", "db-1", "orphan-1"}

missing = desired - actual      # should exist but don't
extra   = actual - desired      # exist but shouldn't
correct = desired & actual      # correctly running

print(f"Correct:  {sorted(correct)}")
print(f"Missing:  {sorted(missing)}  <- need to create")
print(f"Extra:    {sorted(extra)}  <- need to remove")
```

---

## Hands-on

1. **Unpack.** Given `record = ("db-1", "team-btp", 27)`, unpack it into `name`,
   `namespace`, `restarts` and print a sentence using all three.

2. **Multiple return values.** Write a function `stats(numbers)` that returns the
   min, max, and average as a tuple. Call it with `[45, 90, 30, 75]` and unpack
   the three results into named variables.

3. **Deduplicate.** Given
   `namespaces = ["default", "team-btp", "default", "team-ci", "team-btp"]`,
   print how many *distinct* namespaces there are and the sorted list of them.

4. **Reconcile.** Given `desired = {"a", "b", "c", "d"}` and
   `actual = {"b", "c", "e"}`, print what's missing (in desired, not actual) and
   what's extra (in actual, not desired).

5. **Overlap.** Given two teams' namespace sets
   `team_a = {"ns1", "ns2", "ns3"}` and `team_b = {"ns2", "ns3", "ns4"}`, print
   the namespaces they share and the ones unique to `team_a`.

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
record = ("db-1", "team-btp", 27)
name, namespace, restarts = record
print(f"{name} in {namespace} has {restarts} restarts")

# 2
def stats(numbers):
    return min(numbers), max(numbers), sum(numbers) / len(numbers)

low, high, avg = stats([45, 90, 30, 75])
print(low, high, f"{avg:.1f}")   # 30 90 60.0

# 3
namespaces = ["default", "team-btp", "default", "team-ci", "team-btp"]
distinct = set(namespaces)
print(len(distinct))          # 3
print(sorted(distinct))       # ['default', 'team-btp', 'team-ci']

# 4
desired = {"a", "b", "c", "d"}
actual  = {"b", "c", "e"}
print("Missing:", sorted(desired - actual))   # ['a', 'd']
print("Extra:  ", sorted(actual - desired))   # ['e']

# 5
team_a = {"ns1", "ns2", "ns3"}
team_b = {"ns2", "ns3", "ns4"}
print("Shared:", sorted(team_a & team_b))     # ['ns2', 'ns3']
print("A only:", sorted(team_a - team_b))     # ['ns1']
```

</details>

---

## Platform Engineer Connection

Tuple unpacking is how you'll cleanly handle Go-style "multiple return values"
and iterate over records. But sets are the quiet hero here: **"desired state
minus actual state"** is the mathematical heart of every reconciliation loop in
Kubernetes. When you write a controller in Week 21, its core job is exactly the
`desired - actual` / `actual - desired` computation you did today — figure out
what to create and what to delete to make reality match intent. You just learned
the fundamental operation of cloud-native infrastructure in a few lines.

---

## If you have extra time

- Explore `set.add()`, `set.discard()`, `set.issubset()`, `set.issuperset()`.
- Learn about `frozenset` — an immutable set that *can* be a dict key.
- Use a tuple as a dict key: `usage = {("team-btp", "web-1"): 250}`. Compound
  keys like this are handy for "per namespace, per pod" lookups.

**Tomorrow:** strings in depth — because half of platform automation is wrangling
text into shape.
