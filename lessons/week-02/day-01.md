# Week 2 · Day 1 — Lists

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Create, index, and slice lists.
- Mutate lists: append, insert, remove, sort.
- Understand that lists are *ordered* and *mutable*.
- Iterate over lists and combine them with the loops you already know.

---

## Concepts

### What a list is

A list is an **ordered, changeable collection**. You've already looped over them;
now you'll manipulate them. Create one with square brackets:

```python
namespaces = ["default", "kube-system", "team-btp"]
empty = []
mixed = ["web-1", 3, True]   # lists CAN hold mixed types, but usually shouldn't
```

In platform work, a list is "all the pods", "all the nodes", "all the lines in a
file" — anything you have several of and care about the order.

### Indexing — grab one item by position

Positions start at **0**:

```python
namespaces = ["default", "kube-system", "team-btp"]

print(namespaces[0])    # default        — first
print(namespaces[1])    # kube-system    — second
print(namespaces[-1])   # team-btp       — last (negative counts from the end)
print(namespaces[-2])   # kube-system    — second to last
```

Negative indexing (`-1` = last) is a Python superpower — no need to compute
`len(list) - 1`. Indexing past the end raises `IndexError`.

### Slicing — grab a sub-list

`list[start:stop]` gives items from `start` up to *but not including* `stop`:

```python
nums = [10, 20, 30, 40, 50]

print(nums[1:3])    # [20, 30]     — indices 1, 2
print(nums[:2])     # [10, 20]     — from the start
print(nums[2:])     # [30, 40, 50] — to the end
print(nums[-2:])    # [40, 50]     — last two
```

Slicing returns a **new** list; the original is untouched. The "stop is
exclusive" rule is the same one you met with `range()` — it's consistent across
Python.

### Length and membership

```python
print(len(namespaces))            # 3
print("team-btp" in namespaces)   # True
print("prod" in namespaces)       # False
```

### Mutating a list

Lists are **mutable** — you can change them in place:

```python
pods = ["web-1", "web-2"]

pods.append("web-3")        # add to the end       -> ["web-1", "web-2", "web-3"]
pods.insert(0, "web-0")     # insert at position 0 -> ["web-0", "web-1", "web-2", "web-3"]
pods.remove("web-1")        # remove by value      -> ["web-0", "web-2", "web-3"]
last = pods.pop()           # remove & return last -> last="web-3"
print(pods)                 # ["web-0", "web-2"]

pods[0] = "web-renamed"     # replace by index
```

> **Careful:** `.remove()` deletes only the *first* match and raises `ValueError`
> if the value isn't present. Check with `in` first if unsure.

### Sorting

```python
restarts = [12, 3, 27, 1, 8]

restarts.sort()                     # sorts IN PLACE -> [1, 3, 8, 12, 27]
restarts.sort(reverse=True)         # descending     -> [27, 12, 8, 3, 1]

names = ["web-2", "db-1", "web-1"]
print(sorted(names))                # returns a NEW sorted list; original unchanged
```

Two flavors: `list.sort()` changes the list itself; `sorted(list)` leaves it
alone and hands back a new one. Use `sorted()` when you want to keep the
original order too.

### Building a list in a loop (a core pattern)

You'll do this constantly: start empty, append as you go.

```python
pod_names = ["web-1", "db-1", "web-2", "cache-1", "web-3"]

web_pods = []
for name in pod_names:
    if name.startswith("web"):
        web_pods.append(name)

print(web_pods)   # ['web-1', 'web-2', 'web-3']
```

(On Day 5 you'll compress this into a one-line comprehension — but this explicit
form is the foundation, and sometimes still the clearest choice.)

### A worked example

`~/dev/learn-python/day01_lists.py`:

```python
# day01_lists.py — basic fleet analysis with lists

cpu_samples = [45, 92, 30, 78, 88, 12, 95]

print(f"Samples: {cpu_samples}")
print(f"Count:   {len(cpu_samples)}")
print(f"Max:     {max(cpu_samples)}")
print(f"Min:     {min(cpu_samples)}")
print(f"Average: {sum(cpu_samples) / len(cpu_samples):.1f}")

# How many samples are over 80?
high = []
for sample in cpu_samples:
    if sample > 80:
        high.append(sample)
print(f"Over 80%: {high} ({len(high)} samples)")

# Top 3 highest, sorted descending
top3 = sorted(cpu_samples, reverse=True)[:3]
print(f"Top 3:   {top3}")
```

Note the elegant last line: `sorted(..., reverse=True)` gives a descending list,
then `[:3]` slices the first three. Composing operations like this is very
Pythonic.

---

## Hands-on

1. **Build and inspect.** Create a list of five node names. Print the first, the
   last (using negative indexing), and the middle three (using a slice).

2. **Grow and shrink.** Start with `pods = ["a", "b", "c"]`. Append `"d"`, insert
   `"z"` at the front, remove `"b"`, then print the final list and its length.

3. **Filter into a new list.** Given
   `restarts = [0, 15, 3, 40, 2, 22, 1]`, build a new list `problem` containing
   only values greater than 10. Print it and its count.

4. **Sort two ways.** Given `names = ["web-3", "db-1", "web-1", "cache-2"]`,
   print them sorted alphabetically without changing the original, then sort the
   original in place in reverse and print it.

5. **Top-N.** Given `latencies = [120, 45, 300, 80, 250, 30]`, print the two
   highest latencies. (Hint: `sorted(..., reverse=True)[:2]`.)

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
nodes = ["node-a", "node-b", "node-c", "node-d", "node-e"]
print(nodes[0])       # node-a
print(nodes[-1])      # node-e
print(nodes[1:4])     # ['node-b', 'node-c', 'node-d']

# 2
pods = ["a", "b", "c"]
pods.append("d")
pods.insert(0, "z")
pods.remove("b")
print(pods, len(pods))   # ['z', 'a', 'c', 'd'] 4

# 3
restarts = [0, 15, 3, 40, 2, 22, 1]
problem = []
for r in restarts:
    if r > 10:
        problem.append(r)
print(problem, len(problem))   # [15, 40, 22] 3

# 4
names = ["web-3", "db-1", "web-1", "cache-2"]
print(sorted(names))     # alphabetical, original unchanged
names.sort(reverse=True)
print(names)             # ['web-3', 'web-1', 'db-1', 'cache-2']

# 5
latencies = [120, 45, 300, 80, 250, 30]
print(sorted(latencies, reverse=True)[:2])   # [300, 250]
```

</details>

---

## Platform Engineer Connection

Lists are the backbone of every "for each resource" operation. When you fetch
pods from the Kubernetes API in Week 10, you get back a *list* of pod objects.
Everything you did today — filter it, sort it, take the top N, count matches — is
exactly how you'll turn "500 pods" into "the 5 pods you actually need to look
at." The `sorted(...)[:N]` idiom in particular shows up in every "top offenders"
report.

---

## If you have extra time

- Explore `list.count(x)`, `list.index(x)`, `list.extend([...])`, and
  `list.reverse()`.
- Learn what "mutable" really means: set `a = [1, 2, 3]`, then `b = a`, then
  `b.append(4)`. Print `a`. Surprised? `a` and `b` point at the **same** list.
  To copy, use `b = a.copy()` or `b = a[:]`. This is a classic gotcha — good to
  meet it early.

**Tomorrow:** dictionaries — the single most important data structure for anyone
working with APIs and JSON.
