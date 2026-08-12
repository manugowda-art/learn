# Week 2 · Day 4 — Strings in depth

**Time:** 60–90 min · **Language:** 🐍 Python

---

## Objectives

By the end of today you can:

- Split text into pieces and join pieces into text.
- Clean and normalize messy strings.
- Search, test, and slice strings confidently.
- Format output professionally with f-string specs.

> Platform engineering is *drowning* in text: log lines, `kubectl` output, config
> values like `512Mi` and `250m`, resource names like `team-btp-prod`. Today is
> about turning that text into data you can compute with.

---

## Concepts

### Strings are sequences

A string is a sequence of characters, so indexing and slicing work just like
lists:

```python
name = "team-btp-prod"
print(name[0])      # t
print(name[-4:])    # prod
print(len(name))    # 13
print("btp" in name)# True
```

Strings are **immutable** — you can't change a character in place. String methods
return *new* strings; they never modify the original.

### Splitting — text into a list

`.split()` is the single most useful string method for platform work:

```python
csv = "web-1,team-btp,Running"
parts = csv.split(",")
print(parts)          # ['web-1', 'team-btp', 'Running']
name, ns, phase = csv.split(",")   # split + unpack in one go

path = "/api/v1/namespaces/team-btp/pods"
segments = path.split("/")
print(segments)       # ['', 'api', 'v1', 'namespaces', 'team-btp', 'pods']

# .split() with no argument splits on ANY whitespace and drops empties —
# perfect for parsing command output:
line = "web-1     1/1     Running   3    5m"
fields = line.split()
print(fields)         # ['web-1', '1/1', 'Running', '3', '5m']
```

That last form — bare `.split()` collapsing runs of spaces — is how you parse
`kubectl get pods` output, which you'll do in this week's weekend project.

### Joining — a list back into text

`.join()` is `split`'s inverse. The string you call it on is the *separator*:

```python
parts = ["web-1", "team-btp", "Running"]
print(",".join(parts))    # web-1,team-btp,Running
print(" | ".join(parts))  # web-1 | team-btp | Running
print("/".join(["api", "v1", "pods"]))   # api/v1/pods
```

> Gotcha: `.join()` only works on a list of **strings**. Convert numbers first:
> `",".join(str(n) for n in [1, 2, 3])`.

### Cleaning: strip, replace, case

```python
raw = "  Team-BTP\n"
print(raw.strip())            # "Team-BTP" — removes leading/trailing whitespace
print(raw.strip().lower())    # "team-btp"
print("512Mi".replace("Mi", ""))          # "512"
print("team_btp_prod".replace("_", "-"))  # "team-btp-prod"
```

`.strip()` is essential when reading lines from files or command output — they
almost always carry a trailing newline (`\n`).

### Testing strings

```python
name = "web-1"
print(name.startswith("web"))   # True
print(name.endswith("-1"))      # True
print("512".isdigit())          # True — all characters are digits
print("web-1".isdigit())        # False
```

`.isdigit()` before an `int()` conversion is a cheap way to avoid crashes on
non-numeric input.

### A worked example — parsing a resource quantity

Kubernetes expresses resources as strings like `250m` (millicores) or `512Mi`
(mebibytes). Let's normalize CPU to millicores:

```python
def to_millicores(cpu):
    """Convert a K8s CPU string ('250m' or '2') to an integer millicore count."""
    cpu = cpu.strip()
    if cpu.endswith("m"):
        return int(cpu.rstrip("m"))    # '250m' -> 250
    return int(float(cpu) * 1000)      # '2' -> 2000, '0.5' -> 500

print(to_millicores("250m"))   # 250
print(to_millicores("2"))      # 2000
print(to_millicores("0.5"))    # 500
```

This tiny function is *exactly* the kind of thing you'll write constantly:
messy string in, clean number out.

### Formatting output like a pro

You met f-strings in Week 1; here are the specs that make reports look sharp:

```python
name = "web-1"
cpu = 0.847
count = 1234567

print(f"{name:<12}|")     # left-align in 12 cols:  "web-1       |"
print(f"{name:>12}|")     # right-align:            "       web-1|"
print(f"{name:^12}|")     # center:                 "   web-1    |"
print(f"{cpu:.1%}")       # percentage, 1 decimal:  "84.7%"
print(f"{count:,}")       # thousands separators:   "1,234,567"
print(f"{cpu:>8.2f}")     # width 8, 2 decimals:    "    0.85"
```

Alignment specs (`<`, `>`, `^` with a width) are how you make columns line up in
a report without counting spaces by hand.

---

## Hands-on

1. **Split & unpack.** Given `line = "db-1,team-btp,Running,27"`, split on commas
   and unpack into `name`, `namespace`, `phase`, `restarts`. Convert `restarts`
   to an int and print `db-1 has 27 restarts`.

2. **Parse command output.** Given
   `line = "web-1      1/1     Running   3          5m"`, use bare `.split()` to
   extract the fields, and print the pod name (field 0) and status (field 2).

3. **Clean a value.** Given `mem = "  512Mi\n"`, strip whitespace, remove the
   `Mi` suffix, convert to int, and print `512`.

4. **Build a path.** Given `namespace = "team-btp"` and `pod = "web-1"`, build
   the API path `/api/v1/namespaces/team-btp/pods/web-1` using an f-string, then
   split it back into segments and print how many segments there are.

5. **Aligned report.** Given a list of `(name, cpu_percent)` tuples
   `[("web-1", 45), ("database-primary", 92), ("cache", 30)]`, print each on its
   own line with the name left-aligned in 20 columns and the CPU right-aligned in
   4 columns followed by `%`.

---

## Solutions

<details>
<summary>Click after you've tried</summary>

```python
# 1
line = "db-1,team-btp,Running,27"
name, namespace, phase, restarts = line.split(",")
restarts = int(restarts)
print(f"{name} has {restarts} restarts")

# 2
line = "web-1      1/1     Running   3          5m"
fields = line.split()
print(fields[0], fields[2])   # web-1 Running

# 3
mem = "  512Mi\n"
value = int(mem.strip().replace("Mi", ""))
print(value)                  # 512

# 4
namespace = "team-btp"
pod = "web-1"
path = f"/api/v1/namespaces/{namespace}/pods/{pod}"
print(path)
print(len(path.split("/")))   # 7 (including the leading empty segment)

# 5
rows = [("web-1", 45), ("database-primary", 92), ("cache", 30)]
for name, cpu in rows:
    print(f"{name:<20}{cpu:>4}%")
# web-1                 45%
# database-primary      92%
# cache                 30%
```

</details>

---

## Platform Engineer Connection

Before structured APIs, there's text — and there's *always* some text. Log files,
`kubectl` output, CSV exports, resource quantities like `250m`/`512Mi`,
dot-separated hostnames, slash-separated API paths. The split/strip/replace/join
toolkit you built today is what turns that raw text into numbers and records you
can filter, sum, and report on. Tomorrow's comprehensions will let you apply
these transforms to whole lists in one line, and this weekend you'll parse a full
`kubectl get pods` dump using exactly these methods.

---

## If you have extra time

- Explore `.splitlines()` (split multi-line text into a list of lines),
  `.partition(sep)`, `.find()` vs `.index()`, and `.zfill(n)` (zero-pad numbers).
- Learn about raw strings (`r"..."`) — handy when you get to regular expressions.
- Preview `str.format()` and understand why f-strings replaced it (you'll still
  see `.format()` in older codebases).

**Tomorrow:** comprehensions — the Pythonic one-liner for transforming and
filtering collections.
