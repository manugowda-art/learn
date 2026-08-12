# Week 1 · Day 3 — Conditionals & boolean logic

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Branch your program's behavior with `if` / `elif` / `else`.
- Understand **indentation** as Python's way of grouping code.
- Use truthiness to write clean conditions.
- Combine and nest conditions to model real decisions.

---

## Concepts

### `if` — do something only when a condition is true

```python
cpu_percent = 92

if cpu_percent > 80:
    print("WARNING: CPU is high")
```

Two things to notice:

1. The line ends with a **colon** `:`.
2. The body is **indented** (4 spaces is the standard). Indentation is *how
   Python knows what's inside the `if`* — there are no `{ }` braces like in Go.

Get the indentation wrong and Python raises an `IndentationError`. Configure your
editor to insert 4 spaces when you press Tab (VS Code does this by default for
Python).

### `else` — the fallback

```python
cpu_percent = 45

if cpu_percent > 80:
    print("WARNING: CPU is high")
else:
    print("CPU is fine")
```

### `elif` — multiple branches

Check conditions in order; the **first** true branch wins, and the rest are
skipped:

```python
cpu_percent = 72

if cpu_percent > 90:
    status = "critical"
elif cpu_percent > 70:
    status = "warning"
elif cpu_percent > 50:
    status = "elevated"
else:
    status = "ok"

print(f"CPU {cpu_percent}% -> {status}")   # CPU 72% -> warning
```

Order matters. Because `72 > 70` is checked before `72 > 50`, you get
`warning`, not `elevated`. Arrange from most-specific/most-severe to least.

### Indentation groups multiple lines

Everything indented under the `if` runs together:

```python
if cpu_percent > 90:
    status = "critical"
    print("Paging on-call...")
    notify = True
print("This always runs — it's not indented")
```

### Truthiness — values that act like True/False

Python treats certain values as "falsy" — they behave like `False` in a
condition. Everything else is "truthy":

**Falsy:** `False`, `None`, `0`, `0.0`, `""` (empty string), `[]` (empty list),
`{}` (empty dict). **Truthy:** everything else.

This lets you write natural checks:

```python
error_message = ""

if error_message:
    print("There was an error:", error_message)
else:
    print("No errors")     # runs, because "" is falsy
```

```python
pods = []          # imagine we fetched pods and got none

if not pods:
    print("No pods found in this namespace")
```

`if not pods:` reads like English and handles the empty case cleanly. You'll use
this pattern constantly with API results that may be empty.

### Testing for `None`

Use `is` / `is not` for `None`, not `==`:

```python
result = None

if result is None:
    print("No result yet")

if result is not None:
    print("Got:", result)
```

### Nesting and combining

You can put an `if` inside an `if`, but prefer combining conditions when it's
clearer:

```python
cpu_ok = True
mem_ok = True
disk_ok = False

# Combined — usually cleaner:
if cpu_ok and mem_ok and disk_ok:
    print("All systems healthy")
else:
    print("Something needs attention")

# Nested — use when the inner check only makes sense if the outer passed:
node_ready = True
if node_ready:
    if not disk_ok:
        print("Node is up but disk is filling")
```

### A worked example

Put this in `~/dev/learn-python/day03.py`:

```python
# day03.py — classify a pod's restart count

restart_count = 7

if restart_count == 0:
    verdict = "stable"
elif restart_count < 5:
    verdict = "occasionally restarting"
elif restart_count < 20:
    verdict = "unstable — investigate"
else:
    verdict = "crash-looping — urgent"

print(f"Pod restarts: {restart_count} -> {verdict}")
```

Change `restart_count` and re-run to see each branch fire.

---

## Hands-on

1. **Memory thresholds.** Given `mem_percent`, print `critical` if over 90,
   `warning` if over 75, else `ok`. Test with 95, 80, and 40.

2. **Empty check.** Given `namespaces = []`, print
   `No namespaces to report` when the list is empty, otherwise print how many
   there are. Then set `namespaces = ["default", "kube-system"]` and confirm the
   other branch runs. (Use `len()` and truthiness.)

3. **Deploy gate.** Given `tests_passed = True` and `approvals = 2`, print
   `Deploying` only if tests passed **and** there are at least 2 approvals;
   otherwise print `Blocked`.

4. **FizzBuzz (a classic).** For the single number `n = 15`, print `FizzBuzz` if
   it's divisible by both 3 and 5, `Fizz` if only by 3, `Buzz` if only by 5, else
   the number. (Hint: check the "both" case first. `n % 3 == 0` tests
   divisibility.) Test with 9, 10, 15, and 7. *(Tomorrow you'll do this in a
   loop for 1–100.)*

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
mem_percent = 80
if mem_percent > 90:
    print("critical")
elif mem_percent > 75:
    print("warning")
else:
    print("ok")
# 95 -> critical, 80 -> warning, 40 -> ok

# 2
namespaces = []
if not namespaces:
    print("No namespaces to report")
else:
    print(f"{len(namespaces)} namespaces")

# 3
tests_passed = True
approvals = 2
if tests_passed and approvals >= 2:
    print("Deploying")
else:
    print("Blocked")

# 4
n = 15
if n % 3 == 0 and n % 5 == 0:
    print("FizzBuzz")
elif n % 3 == 0:
    print("Fizz")
elif n % 5 == 0:
    print("Buzz")
else:
    print(n)
# 9 -> Fizz, 10 -> Buzz, 15 -> FizzBuzz, 7 -> 7
```

Note the *order* in #4: you must test "divisible by both" first, because 15 is
also divisible by 3 alone — if you checked that first you'd never reach FizzBuzz.

</details>

---

## Platform Engineer Connection

Conditionals are the "policy" layer of every tool you'll build: *if* CPU is over
threshold, warn; *if* the deployment has zero ready replicas, flag it; *if* the
API returned an error, retry. The threshold-classification pattern from today's
worked example is exactly how monitoring and cluster-linting tools decide what to
surface to a human. You'll reuse it directly in the Week 11 "cluster linter"
capstone.

---

## If you have extra time

- Learn the **ternary** (conditional expression) for simple either/or
  assignments: `status = "high" if cpu_percent > 80 else "normal"`. It's a
  one-line `if`/`else` for picking a value.
- Read about the `match` statement (Python 3.10+) — a cleaner way to branch on
  many exact values. We'll touch it later; peek now if curious.

**Tomorrow:** loops — doing something to every item, not just one.
