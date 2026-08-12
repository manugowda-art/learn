# Week 1 · Day 2 — Numbers, strings, booleans, and operators

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Work with the core value types: `int`, `float`, `str`, `bool`, and `None`.
- Use arithmetic, comparison, and boolean operators.
- Convert between types deliberately (and know why that matters).
- Build strings with **f-strings**.

---

## Concepts

### The core types

| Type | What it is | Examples |
|------|-----------|----------|
| `int` | whole numbers | `1`, `-5`, `1000000` |
| `float` | decimal numbers | `3.14`, `-0.5`, `2.0` |
| `str` | text ("string") | `"orbstack"`, `'pod-123'` |
| `bool` | true/false | `True`, `False` |
| `NoneType` | "no value" | `None` |

Check any value's type with `type(value)` in the REPL:

```python
>>> type(1)
<class 'int'>
>>> type(3.14)
<class 'float'>
>>> type("hi")
<class 'str'>
```

### Numbers and arithmetic

```python
cpu_millicores = 250
memory_mi = 512

print(cpu_millicores + 250)   # 500   addition
print(memory_mi - 128)        # 384   subtraction
print(cpu_millicores * 4)     # 1000  multiplication
print(memory_mi / 2)          # 256.0 division — ALWAYS gives a float
print(memory_mi // 2)         # 256   floor division — whole number
print(memory_mi % 100)        # 12    modulo — the remainder
print(2 ** 10)                # 1024  exponent — 2 to the 10th
```

Two gotchas worth burning in now:

- `/` **always** produces a `float` (`4 / 2` is `2.0`, not `2`). Use `//` when
  you want an integer result.
- `%` (modulo) gives the **remainder**. `total % 2 == 0` is the classic
  "is this even?" test — you'll use it for things like "every Nth item".

### Strings

Strings are text. Single or double quotes both work — pick one and be consistent
(double quotes are the common default):

```python
name = "orbstack"
path = '/api/v1/namespaces'
```

Useful string operations:

```python
name = "orbstack"
print(len(name))        # 8   — number of characters
print(name.upper())     # ORBSTACK
print(name.capitalize())# Orbstack
print("orb" in name)    # True — substring test
print(name + "-local")  # orbstack-local — concatenation
print("=" * 20)         # ==================== — repetition
```

`len()`, `in`, and `*` for repetition are everyday tools. We'll go deep on
strings on Day 4.

### f-strings — the right way to build text

You'll often want to embed values inside text. **f-strings** (formatted string
literals) are the modern, readable way. Put an `f` before the quote and wrap
expressions in `{}`:

```python
cluster = "orbstack"
nodes = 1
pods = 8

print(f"Cluster {cluster} has {nodes} node and {pods} pods")
# Cluster orbstack has 1 node and 8 pods

# You can compute inside the braces:
print(f"That's {pods / nodes} pods per node")
# That's 8.0 pods per node

# And format numbers — :.1f means "1 digit after the decimal":
ratio = pods / nodes
print(f"Density: {ratio:.1f} pods/node")   # Density: 8.0 pods/node
```

**Use f-strings for everything.** They replace older, clunkier approaches
(`%`-formatting and `.format()`) you may see in old code.

### Booleans and comparison

Comparisons produce `bool` values:

```python
node_count = 1
print(node_count == 1)    # True   — equality (note: TWO equals signs)
print(node_count != 3)    # True   — not equal
print(node_count > 0)     # True
print(node_count >= 2)    # False
```

> **The #1 beginner bug:** `=` assigns, `==` compares. `x = 1` sets x to 1;
> `x == 1` asks "is x equal to 1?". Mixing them up is a rite of passage.

Combine conditions with `and`, `or`, `not`:

```python
healthy = True
ready = False

print(healthy and ready)   # False — both must be True
print(healthy or ready)    # True  — at least one is True
print(not ready)           # True  — flips the boolean
```

### `None` — the absence of a value

`None` means "nothing here yet" or "no result". It's not `0`, not `""`, not
`False` — it's its own thing:

```python
last_error = None       # no error has happened yet
print(last_error)       # None
print(last_error is None)  # True — use 'is' to test for None
```

You'll meet `None` constantly: functions that don't return anything give you
`None`, and API fields that are missing often come back as `None`.

### Converting between types

Data often arrives as the "wrong" type — especially text from files and APIs.
Convert deliberately:

```python
replicas_text = "3"          # a string, e.g. read from a config file
replicas = int(replicas_text) # now an int: 3
print(replicas + 1)          # 4

count = 8
print("Pods: " + str(count)) # str() turns 8 into "8" so it can join a string
```

Trying to `"3" + 1` raises a `TypeError` — Python won't guess whether you meant
`4` or `"31"`. Convert explicitly.

---

## Hands-on

1. **Resource math.** A pod requests 250 millicores of CPU. You have 8 pods.
   Print how many total cores that is (1000 millicores = 1 core), formatted to
   one decimal place, using an f-string. (Expected: `2.0 cores`.)

2. **Even/odd.** Ask the REPL whether `17` is even using `%`. Then whether `100`
   is even.

3. **Build a summary line.** Given `namespace = "team-btp"`, `pods = 12`,
   `cpu = 3.5`, produce this exact line with a single f-string:
   `[team-btp] 12 pods using 3.5 cores`

4. **Type conversion.** A config value arrives as `max_replicas = "10"` (a
   string). Convert it to an int, add 2 (headroom), and print
   `Scaling ceiling: 12`.

5. **Boolean logic.** Given `cpu_ok = True` and `mem_ok = False`, print whether
   the pod is fully healthy (both must be OK) and whether it has *any* problem
   (use `not (... and ...)` or `or`).

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
millicores = 250 * 8
cores = millicores / 1000
print(f"{cores:.1f} cores")        # 2.0 cores

# 2
print(17 % 2)   # 1  -> odd (nonzero remainder)
print(100 % 2)  # 0  -> even

# 3
namespace = "team-btp"
pods = 12
cpu = 3.5
print(f"[{namespace}] {pods} pods using {cpu} cores")

# 4
max_replicas = "10"
ceiling = int(max_replicas) + 2
print(f"Scaling ceiling: {ceiling}")   # Scaling ceiling: 12

# 5
cpu_ok = True
mem_ok = False
print("Fully healthy:", cpu_ok and mem_ok)          # False
print("Has a problem:", not (cpu_ok and mem_ok))    # True
```

</details>

---

## Platform Engineer Connection

APIs and config files hand you **strings** for everything — a replica count of
`"3"`, a memory limit of `"512Mi"`, a boolean flag of `"true"`. A huge part of
automation is converting those strings into the right types, doing math or
comparisons, and formatting clean output. Today's type conversions and f-strings
are the exact tools you'll use to turn a raw `kubectl -o json` field into a
human-readable report.

---

## If you have extra time

- Explore string methods in the REPL: `"512Mi".rstrip("Mi")`,
  `"team-btp-prod".split("-")`, `"  padded  ".strip()`. We formalize these Day 4.
- Read about f-string format specs: try `f"{1234567:,}"` (thousands separators)
  and `f"{0.847:.1%}"` (percentage). Small touches that make reports look pro.

**Tomorrow:** conditionals — teaching your programs to make decisions.
