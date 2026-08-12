# Week 1 · Day 5 — Functions

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Define and call functions with `def`.
- Pass arguments and return values.
- Use default and keyword arguments.
- Understand variable scope (local vs global) at a working level.
- Write small, single-purpose functions — the habit that makes code maintainable.

---

## Concepts

### Why functions

So far your scripts run top to bottom. Functions let you **name a block of
logic** and reuse it. Instead of copy-pasting the "classify CPU" logic three
times, you write it once and call it. Functions are the single most important
tool for keeping code readable as it grows.

### Defining and calling

```python
def greet():
    print("Hello from your automation script")

greet()      # call it — prints the greeting
greet()      # call it again — reuse!
```

- `def` starts a function definition.
- The name follows `snake_case`, like variables.
- The body is indented (same rule as `if`/`for`).
- Defining a function doesn't run it — **calling** it (with `()`) does.

### Parameters and arguments

Functions become useful when they take **inputs** (parameters):

```python
def greet(name):
    print(f"Hello, {name}")

greet("Manu")        # Hello, Manu
greet("BTP team")    # Hello, BTP team
```

`name` is a *parameter* (the placeholder in the definition). `"Manu"` is an
*argument* (the actual value you pass in). Multiple parameters are
comma-separated:

```python
def describe_pod(name, restarts):
    print(f"{name}: {restarts} restarts")

describe_pod("web-1", 3)
```

### Returning values

`print` shows something to a human. `return` hands a value *back to the caller*
so your program can use it. This is the difference between a function that
*reports* and one that *computes*:

```python
def cores_from_millicores(millicores):
    return millicores / 1000

result = cores_from_millicores(2500)
print(result)                    # 2.5
print(f"{result:.1f} cores")     # use the returned value

# You can use the result directly in expressions:
if cores_from_millicores(500) < 1:
    print("Less than one core")
```

Key points:

- `return` immediately ends the function and sends the value back.
- A function with no `return` (or a bare `return`) gives back `None`.
- **`print` is not `return`.** A function that only prints can't have its result
  reused. Prefer to `return` values and print at the "edge" of your program.

### A classifier function (reusing Day 3's logic)

```python
def classify_cpu(percent):
    if percent > 90:
        return "critical"
    elif percent > 70:
        return "warning"
    elif percent > 50:
        return "elevated"
    else:
        return "ok"

# Now reuse it as many times as you like:
for sample in [45, 72, 95]:
    print(f"{sample}% -> {classify_cpu(sample)}")
# 45% -> ok
# 72% -> warning
# 95% -> critical
```

Notice how the loop + function combo is clean: the function holds the *policy*,
the loop applies it to *many* items. This separation is a hallmark of good code.

### Default arguments

Give a parameter a default so callers can omit it:

```python
def scale(replicas, max_replicas=10):
    if replicas > max_replicas:
        return max_replicas
    return replicas

print(scale(5))          # 5   — used default max of 10
print(scale(15))         # 10  — capped at default
print(scale(15, 20))     # 15  — overrode the default
```

### Keyword arguments — clarity at the call site

You can pass arguments by name, which makes calls self-documenting:

```python
def create_report(cluster, namespace, verbose=False):
    print(f"Report for {cluster}/{namespace} (verbose={verbose})")

create_report("orbstack", "team-btp")
create_report(cluster="orbstack", namespace="team-btp", verbose=True)
```

When a function has several parameters — especially booleans — passing them by
keyword (`verbose=True`) is far clearer than a bare `True` at the call site.

### Scope — where variables live

A variable created **inside** a function is *local* — it exists only during that
call and can't be seen outside:

```python
def compute():
    internal = 42        # local to compute()
    return internal

compute()
print(internal)          # NameError! 'internal' doesn't exist out here
```

Variables from the enclosing (module) scope can be *read* inside a function, but
the clean habit is: **pass in what you need as parameters, return what you
produce.** Avoid reaching out to global variables — it makes functions hard to
reason about and test.

### Docstrings — documenting your function

A string right under the `def` line documents what the function does. Tools and
your editor show it as help:

```python
def classify_cpu(percent):
    """Return a severity label for a CPU utilization percentage."""
    if percent > 90:
        return "critical"
    # ...
```

Get in the habit now. One clear sentence is plenty.

### A worked example

`~/dev/learn-python/day05.py`:

```python
# day05.py — reusable pod health helpers

def classify_restarts(count):
    """Return a health label based on a pod's restart count."""
    if count == 0:
        return "stable"
    elif count < 5:
        return "flaky"
    elif count < 20:
        return "unstable"
    else:
        return "crash-looping"

def report(pod_restarts):
    """Print a health report for a list of (name, restarts) pairs."""
    for name, count in pod_restarts:
        label = classify_restarts(count)
        print(f"{name:<10} {count:>3}  {label}")

pods = [
    ("web-1", 0),
    ("web-2", 3),
    ("db-1", 27),
    ("worker-1", 14),
]

report(pods)
```

`{count:>3}` right-aligns the number in a 3-wide column. Notice how `report`
delegates the decision to `classify_restarts` — each function does *one* thing.

---

## Hands-on

1. **Temperature-style converter.** Write `mi_to_gi(mebibytes)` that converts
   mebibytes to gibibytes (1024 MiB = 1 GiB) and returns the result. Call it with
   `2048` (expect `2.0`) and `512` (expect `0.5`).

2. **Refactor Day 4.** Take the "sum and average" exercise and write a function
   `average(numbers)` that returns the average of a list. Call it with
   `[45, 60, 75, 30, 90]`.

3. **Default argument.** Write `greet(name, team="SAP BTP")` that returns
   (not prints) `"Hello name from the team team"`. Test with and without the
   `team` argument.

4. **Compose functions.** Write `is_healthy(restarts, cpu_percent)` that returns
   `True` only if restarts are under 5 **and** CPU is under 80. Reuse it in a
   loop over a few `(name, restarts, cpu)` samples and print each pod's health.

5. **Docstring + return.** Add a one-line docstring to each function you wrote
   today, and make sure every one uses `return` (not `print`) for its result.

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
def mi_to_gi(mebibytes):
    """Convert mebibytes to gibibytes."""
    return mebibytes / 1024

print(mi_to_gi(2048))   # 2.0
print(mi_to_gi(512))    # 0.5

# 2
def average(numbers):
    """Return the arithmetic mean of a list of numbers."""
    return sum(numbers) / len(numbers)

print(average([45, 60, 75, 30, 90]))   # 60.0

# 3
def greet(name, team="SAP BTP"):
    """Return a greeting for a person on a team."""
    return f"Hello {name} from the {team} team"

print(greet("Manu"))                 # Hello Manu from the SAP BTP team
print(greet("Manu", "Platform"))     # Hello Manu from the Platform team

# 4
def is_healthy(restarts, cpu_percent):
    """Return True if the pod is within restart and CPU thresholds."""
    return restarts < 5 and cpu_percent < 80

samples = [
    ("web-1", 2, 45),
    ("db-1", 27, 60),
    ("worker-1", 1, 92),
]
for name, restarts, cpu in samples:
    print(f"{name}: healthy={is_healthy(restarts, cpu)}")
# web-1: healthy=True
# db-1: healthy=False   (too many restarts)
# worker-1: healthy=False (CPU too high)
```

</details>

---

## Platform Engineer Connection

Functions are how your one-off scripts turn into a **toolbox**. A
`classify_cpu()` or `is_healthy()` function written once gets reused across
reports, alerts, and CLIs. When you build the Week 7 CLI and the Week 11 cluster
linter, they'll be built almost entirely from small functions like today's —
each doing one job, each testable in isolation (you'll write tests for exactly
these kinds of functions in Week 8). The discipline of "return values, print at
the edges" is what makes code testable, and testable code is what lets you
change infrastructure tooling without fear.

---

## If you have extra time

- Learn `*args` and `**kwargs` at a glance — ways to accept a variable number of
  arguments. You don't need them yet, but you'll see them in library code.
- Refactor your Day 1–4 scripts to use functions. Notice how naming the blocks
  makes the top-level script read like a summary of what it does.

**This weekend:** your first real project — a server health-report script that
combines variables, conditions, loops, and functions. See the week
[`README`](./README.md) → Weekend Project, and the brief in
[`../../projects/week-01-health-report.md`](../../projects/week-01-health-report.md).
