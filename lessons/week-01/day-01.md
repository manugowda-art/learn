# Week 1 · Day 1 — Environment, the REPL, and variables

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Run Python interactively (the REPL) and as a script file.
- Use `print()` to display output.
- Create variables and understand that Python figures out the type for you.
- Use comments to leave notes for your future self.

---

## Concepts

### Two ways to run Python

**1. The REPL** (Read-Eval-Print Loop) — an interactive playground. Type this in
your terminal:

```bash
python3
```

You'll get a `>>>` prompt. Type an expression and press Enter — Python evaluates
it immediately:

```python
>>> 2 + 2
4
>>> "hello".upper()
'HELLO'
>>> print("Hi there")
Hi there
```

The REPL is where you *experiment*. Exit with `exit()` or `Ctrl-D`.

**2. A script file** — for anything you want to keep. Create
`~/dev/learn-python/day01.py` and run it with `python3 day01.py`. Scripts are
what you'll actually ship.

> **Mental model:** the REPL is your workbench for testing an idea; a script is
> the finished part you bolt onto the machine.

### `print()` — your first function

```python
print("Hello, platform engineer")
print("You can print", "several", "things")   # separated by spaces
print("Numbers too:", 42)
```

`print` sends text to *standard output* — the same place your terminal shows
`kubectl` output. That's not a coincidence; you'll use `print` (and later,
proper logging) to communicate what your automation is doing.

### Variables — names for values

A variable is a **name that refers to a value**. You create one with `=`:

```python
cluster_name = "orbstack"
node_count = 1
is_healthy = True

print(cluster_name)
print("Nodes:", node_count)
```

Key points:

- **No type declarations.** You write `node_count = 1`, not `int node_count = 1`.
  Python infers the type. (This is *dynamic typing* — we'll add optional type
  hints in Week 4.)
- **Names should describe the value.** `node_count`, not `n`. Future-you and
  your teammates will thank you.
- **Convention:** variable names use `snake_case` (lowercase words joined by
  underscores). This is the Python standard.
- You can reassign freely: `node_count = 3` replaces the old value.

### Comments

Anything after `#` on a line is ignored by Python — it's for humans:

```python
# This script reports cluster status
cluster_name = "orbstack"   # the OrbStack local cluster
```

Write comments that explain **why**, not **what**. `x = x + 1  # add one` is
useless; `retries = retries + 1  # back off and try again` earns its place.

### A first real script

Put this in `~/dev/learn-python/day01.py`:

```python
# day01.py — my first Python script

cluster_name = "orbstack"
node_count = 1
namespace_count = 6

print("Cluster report")
print("==============")
print("Cluster:", cluster_name)
print("Nodes:", node_count)
print("Namespaces:", namespace_count)
```

Run it:

```bash
cd ~/dev/learn-python
python3 day01.py
```

---

## Hands-on

Try these yourself before checking the solutions. Use a script file.

1. **About you.** Create variables for your name, your team (`"SAP BTP"`), and
   the number of clusters you manage. Print a sentence that uses all three, e.g.
   `Manu on the SAP BTP team manages 3 clusters.`

2. **Reassignment.** Create a variable `pods = 5`. Print it. Then reassign it to
   `8` and print it again. Confirm the output changed.

3. **Print styles.** Print the line `Nodes: 1 | Pods: 8` using a **single**
   `print()` call, passing multiple arguments (don't build the string manually
   yet — just pass several things to `print`).

4. **Break it on purpose.** In the REPL, type `print(cluster_name)` for a
   variable you never created. Read the error. Errors are information, not
   failure — get used to reading them now.

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
name = "Manu"
team = "SAP BTP"
clusters = 3
print(name, "on the", team, "team manages", clusters, "clusters.")

# 2
pods = 5
print("Pods:", pods)   # 5
pods = 8
print("Pods:", pods)   # 8

# 3
nodes = 1
pods = 8
print("Nodes:", nodes, "| Pods:", pods)
```

**4.** You'll see something like:

```
NameError: name 'cluster_name' is not defined
```

`NameError` means you used a name Python doesn't know — usually a typo or a
variable you forgot to create. This is one of the errors you'll see most often.

</details>

---

## Platform Engineer Connection

Every automation script you'll ever write starts exactly like this: capture some
values (a cluster name, a namespace, a threshold), then print or act on them.
Today's `print`-based "report" is the seed of the health-checkers and reporters
you'll build in Weeks 5–11. The REPL, meanwhile, becomes your quick calculator
for "what does this API response look like?" moments.

---

## If you have extra time

- In the REPL, explore: `type("hello")`, `type(42)`, `type(True)`. The `type()`
  function tells you what kind of value something is — you'll use it constantly
  while learning.
- Try `help(print)` in the REPL to see `print`'s full documentation. Press `q`
  to quit the help view.

**Tomorrow:** the core data types and the operators that work on them.
