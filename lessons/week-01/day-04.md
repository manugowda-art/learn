# Week 1 · Day 4 — Loops

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Repeat work with `for` and `while` loops.
- Generate number sequences with `range()`.
- Iterate over a collection of items.
- Control loops with `break` and `continue`, and accumulate results.

---

## Concepts

### `for` — do something for each item

The `for` loop walks through a sequence, giving you one item at a time:

```python
namespaces = ["default", "kube-system", "team-btp"]

for ns in namespaces:
    print(f"Checking namespace: {ns}")
```

Read it as: "for each `ns` in `namespaces`, run the indented body." The variable
`ns` takes each value in turn. This is the loop you'll use 90% of the time in
platform work — you almost always have a *list of things* (pods, nodes, files)
and want to do something to each.

### `range()` — generate numbers

When you want to repeat N times, or count, use `range`:

```python
for i in range(5):
    print(i)        # 0 1 2 3 4  — starts at 0, stops BEFORE 5

for i in range(1, 6):
    print(i)        # 1 2 3 4 5  — start at 1, stop before 6

for i in range(0, 10, 2):
    print(i)        # 0 2 4 6 8  — step by 2
```

`range(n)` gives `0` to `n-1`. The "stop before the end" behavior trips up
beginners — remember `range(5)` is *five numbers starting at zero*.

### `while` — repeat until a condition changes

`for` is for "each item"; `while` is for "keep going until…":

```python
retries = 0
max_retries = 3

while retries < max_retries:
    print(f"Attempt {retries + 1}...")
    retries = retries + 1     # MUST make progress toward the exit condition

print("Gave up after retries")
```

> **Danger:** if the condition never becomes false, you get an *infinite loop*.
> Always make sure something inside changes toward the exit. If you get stuck in
> one, `Ctrl-C` stops it.

Use `while` for retry logic, polling ("wait until the pod is Ready"), and
"process until the queue is empty" — all common in automation.

### `break` and `continue`

- `break` — leave the loop entirely, right now.
- `continue` — skip the rest of this iteration, go to the next item.

```python
pods = ["web-1", "web-2", "db-1", "web-3"]

# break: stop at the first database pod
for pod in pods:
    if pod.startswith("db"):
        print(f"Found a db pod: {pod} — stopping")
        break
    print(f"Skipping {pod}")

# continue: process only web pods
for pod in pods:
    if not pod.startswith("web"):
        continue          # skip non-web pods
    print(f"Restarting {pod}")
```

### Accumulating results

A core pattern: start with an empty "accumulator", update it each iteration.

```python
restart_counts = [0, 3, 12, 1, 25]

# Sum them up
total = 0
for count in restart_counts:
    total = total + count
print(f"Total restarts: {total}")   # 41

# Count how many are concerning (> 10)
concerning = 0
for count in restart_counts:
    if count > 10:
        concerning = concerning + 1
print(f"Pods needing attention: {concerning}")   # 2
```

> `total += count` is shorthand for `total = total + count`. Same for `-=`,
> `*=`, etc. You'll see it everywhere.

### Looping with the index too: `enumerate`

Sometimes you want both the position and the item:

```python
nodes = ["node-a", "node-b", "node-c"]

for index, node in enumerate(nodes):
    print(f"{index}: {node}")
# 0: node-a
# 1: node-b
# 2: node-c

# Start counting at 1 for human-friendly output:
for number, node in enumerate(nodes, start=1):
    print(f"Node {number}: {node}")
```

Prefer `enumerate` over manually managing a counter variable — it's cleaner and
less error-prone.

### A worked example

`~/dev/learn-python/day04.py`:

```python
# day04.py — summarize pod restarts

pod_restarts = [
    ("web-1", 0),
    ("web-2", 3),
    ("db-1", 27),
    ("cache-1", 1),
    ("worker-1", 14),
]

unhealthy = 0
print("Pod restart report")
print("==================")
for name, restarts in pod_restarts:
    if restarts > 10:
        marker = "  <-- investigate"
        unhealthy += 1
    else:
        marker = ""
    print(f"{name:<10} restarts={restarts}{marker}")

print("==================")
print(f"{unhealthy} pod(s) need attention")
```

Note `{name:<10}` — the `<10` left-aligns the name in a 10-character column, so
the output lines up neatly. (Don't worry about the tuple unpacking
`for name, restarts in ...` yet — you'll formalize tuples in Week 2. For now:
each item is a name/number pair, and the loop splits it into two variables.)

---

## Hands-on

1. **Loop-powered FizzBuzz.** Print FizzBuzz for numbers **1 through 20** (reuse
   yesterday's logic inside a `for` loop with `range`).

2. **Sum and average.** Given `cpu_samples = [45, 60, 75, 30, 90]`, compute and
   print the total and the average (total divided by count). Format the average
   to one decimal place.

3. **Filter with continue.** Given a list of pod names
   `["web-1", "db-1", "web-2", "cache-1", "web-3"]`, print only the ones that do
   **not** start with `"web"`, using `continue`.

4. **Retry loop.** Simulate retrying an operation. Start `attempt = 1`. Loop
   while `attempt <= 3`, printing `Attempt N of 3`. After the loop, print
   `Done`. (This is the skeleton of real retry logic you'll write in Week 6.)

5. **Find the worst.** Given `restarts = [2, 40, 7, 13, 5]`, find and print the
   single highest value using a loop and an accumulator (don't use the built-in
   `max()` — do it by hand to understand the pattern).

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
for n in range(1, 21):
    if n % 3 == 0 and n % 5 == 0:
        print("FizzBuzz")
    elif n % 3 == 0:
        print("Fizz")
    elif n % 5 == 0:
        print("Buzz")
    else:
        print(n)

# 2
cpu_samples = [45, 60, 75, 30, 90]
total = 0
for sample in cpu_samples:
    total += sample
average = total / len(cpu_samples)
print(f"Total: {total}, Average: {average:.1f}")

# 3
pods = ["web-1", "db-1", "web-2", "cache-1", "web-3"]
for pod in pods:
    if pod.startswith("web"):
        continue
    print(pod)          # db-1, cache-1

# 4
attempt = 1
while attempt <= 3:
    print(f"Attempt {attempt} of 3")
    attempt += 1
print("Done")

# 5
restarts = [2, 40, 7, 13, 5]
worst = restarts[0]          # assume the first is the worst to start
for value in restarts:
    if value > worst:
        worst = value
print(f"Worst: {worst}")     # 40
```

</details>

---

## Platform Engineer Connection

Loops are where automation earns its keep. You rarely operate on *one* pod — you
loop over *all* pods in a namespace, *all* nodes in a cluster, *all* lines in a
log file. Today's accumulate-and-classify pattern (sum totals, count the
concerning ones, track the worst) is the literal core of every reporting and
monitoring tool you'll build. The retry-`while` loop is the backbone of talking
to flaky networks and APIs, which you'll do for real in Week 6.

---

## If you have extra time

- Peek ahead at **list comprehensions** (Week 2, Day 5). Today's "filter web
  pods" loop can become a single line: `[p for p in pods if not p.startswith("web")]`.
  Don't worry about mastering it yet — just notice loops have a shorthand.
- Learn the built-ins `sum()`, `max()`, `min()`, `len()`. They do exercises
  2 and 5 in one call — but doing them by hand first is why you now understand
  *how* they work.

**Tomorrow:** functions — packaging your logic so you can reuse it and name it.
