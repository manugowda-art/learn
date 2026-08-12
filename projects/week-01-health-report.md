# Weekend Project · Week 1 — Server Health Report 🏗️

**Goal:** combine everything from Week 1 (variables, types, conditionals, loops,
functions) into one script that produces a clean health report. No new concepts —
this is about *assembling* what you learned into something that feels real.

**Time:** 1–2 hours. Done when your script runs and the output reads like
something you'd actually paste into a channel.

---

## The brief

You're given a hardcoded list of "servers" (we'll fetch real data from
Kubernetes in Week 10 — for now, fake it). Each server has a name, CPU %,
memory %, and restart count. Write a script that:

1. Classifies each server's health from its metrics.
2. Prints a per-server report with a clear status.
3. Prints a summary: how many are healthy vs. need attention.

### Starter data

```python
servers = [
    ("web-1",    45, 60,  0),
    ("web-2",    72, 55,  3),
    ("db-1",     30, 88, 27),
    ("cache-1",  95, 40,  1),
    ("worker-1", 60, 70, 14),
]
# each tuple is (name, cpu_percent, mem_percent, restart_count)
```

### Requirements

- Write a function `classify(cpu, mem, restarts)` that **returns** a status
  string: `"healthy"`, `"warning"`, or `"critical"`. Decide your own thresholds
  (e.g. critical if CPU > 90 or mem > 85 or restarts > 20).
- Write a function `report(servers)` that loops over the servers, classifies
  each, and prints one aligned line per server.
- At the end, print a summary line, e.g. `3 healthy, 1 warning, 1 critical`.
- Use an f-string with alignment (`{name:<10}`) so columns line up.

### Stretch goals (optional)

- Add a "worst offender" line: the single server with the highest CPU.
- Sort the output so critical servers appear first. (You'll learn sorting
  properly in Week 2 — or peek at `sorted(..., key=...)` now.)
- Add a `header()` function that prints a titled, underlined header.

---

## A reference solution

Try the whole thing yourself first. Really. Then compare.

<details>
<summary>Reference solution</summary>

```python
# health_report.py

servers = [
    ("web-1",    45, 60,  0),
    ("web-2",    72, 55,  3),
    ("db-1",     30, 88, 27),
    ("cache-1",  95, 40,  1),
    ("worker-1", 60, 70, 14),
]


def classify(cpu, mem, restarts):
    """Return 'critical', 'warning', or 'healthy' for one server's metrics."""
    if cpu > 90 or mem > 85 or restarts > 20:
        return "critical"
    if cpu > 70 or mem > 70 or restarts > 5:
        return "warning"
    return "healthy"


def header():
    title = "SERVER HEALTH REPORT"
    print(title)
    print("=" * len(title))


def report(servers):
    """Print a per-server report and return counts by status."""
    counts = {"healthy": 0, "warning": 0, "critical": 0}
    for name, cpu, mem, restarts in servers:
        status = classify(cpu, mem, restarts)
        counts[status] += 1
        print(
            f"{name:<10} cpu={cpu:>3}%  mem={mem:>3}%  "
            f"restarts={restarts:>3}  [{status}]"
        )
    return counts


def main():
    header()
    counts = report(servers)
    print("-" * 20)
    print(
        f"{counts['healthy']} healthy, "
        f"{counts['warning']} warning, "
        f"{counts['critical']} critical"
    )


main()
```

Sample output:

```
SERVER HEALTH REPORT
====================
web-1      cpu= 45%  mem= 60%  restarts=  0  [healthy]
web-2      cpu= 72%  mem= 55%  restarts=  3  [warning]
db-1       cpu= 30%  mem= 88%  restarts= 27  [critical]
cache-1    cpu= 95%  mem= 40%  restarts=  1  [critical]
worker-1   cpu= 60%  mem= 70%  restarts= 14  [warning]
--------------------
1 healthy, 2 warning, 2 critical
```

This solution sneaks in a **dictionary** (`counts`) and the `main()` pattern —
both of which you'll formalize in Week 2 and Week 3. If they're unfamiliar,
that's fine: notice them, and they'll click soon.

</details>

---

## What you just proved

You can take a real-world shape ("classify a fleet and summarize it") and build
it from primitives: a function for the policy, a loop to apply it, conditionals
for the decisions, f-strings for the output. That's the entire skeleton of the
tools you'll build for the next 25 weeks — everything else is detail. Nice work. 🎉
