# Python Quick Reference (Weeks 1–2)

A one-page memory jog. Not a tutorial — see the daily lessons for that.

## Running Python
```bash
python3                 # REPL (interactive)
python3 script.py       # run a script
```

## Variables & types
```python
name = "orbstack"       # str
count = 3               # int
ratio = 2.5             # float
ok = True               # bool
nothing = None          # NoneType
type(count)             # <class 'int'>
int("3"); str(3); float("2.5")   # conversions
```

## f-strings
```python
f"{name} has {count} pods"
f"{ratio:.1f}"          # 2.5   (1 decimal)
f"{name:<10}"           # left-align width 10
f"{count:>4}"           # right-align width 4
f"{0.87:.1%}"           # 87.0%
f"{1234567:,}"          # 1,234,567
```

## Operators
```python
+ - * /                 # / always gives float
//  %  **               # floor-div, remainder, power
== != < > <= >=         # comparison
and  or  not            # boolean logic
is / is not             # identity (use for None)
in / not in             # membership
```

## Control flow
```python
if x > 90:
    ...
elif x > 70:
    ...
else:
    ...

status = "high" if x > 80 else "ok"    # ternary
```

## Loops
```python
for item in collection:
    ...
for i in range(5):          # 0..4
    ...
for i, x in enumerate(items, start=1):
    ...
while condition:
    ...                     # break / continue
total += x                  # accumulator
```

## Functions
```python
def classify(cpu, threshold=80):
    """One-line docstring."""
    return "high" if cpu > threshold else "ok"

classify(95)                # positional
classify(cpu=95, threshold=90)   # keyword
```

## Lists  (ordered, mutable)
```python
xs = [1, 2, 3]
xs[0]; xs[-1]; xs[1:3]      # index / slice
xs.append(4); xs.insert(0, 0)
xs.remove(2); xs.pop()
xs.sort(); sorted(xs, reverse=True)
len(xs); sum(xs); max(xs); min(xs)
3 in xs
```

## Dicts  (key → value)
```python
d = {"name": "web-1", "restarts": 3}
d["name"]                   # KeyError if missing
d.get("cpu", 0)             # safe default
d["cpu"] = 250              # add/update
del d["restarts"]
"name" in d                 # checks keys
for k, v in d.items(): ...
d.get("metadata", {}).get("labels", {})   # safe nested access
```

## Tuples  (ordered, immutable)
```python
t = ("web-1", "team-btp", 3)
name, ns, restarts = t      # unpack
a, b = b, a                 # swap
def stats(xs): return min(xs), max(xs)   # multi-return
```

## Sets  (unique, unordered)
```python
s = {"a", "b", "a"}         # {'a', 'b'}
set([1, 1, 2])              # dedupe
a | b   a & b   a - b       # union / intersection / difference
x in s                      # fast membership
```

## Strings
```python
"a,b,c".split(",")          # ['a','b','c']
"x y  z".split()            # ['x','y','z'] (any whitespace)
",".join(["a", "b"])        # "a,b"
"  hi\n".strip()
"512Mi".replace("Mi", "")
s.startswith("web"); s.endswith("-1")
s.upper(); s.lower()
"512".isdigit()
```

## Comprehensions
```python
[x*2 for x in xs]                       # map
[x for x in xs if x > 10]               # filter
["hi" if x else "lo" for x in xs]       # map with if/else
{p["name"]: p["restarts"] for p in ps}  # dict comp
{p["namespace"] for p in ps}            # set comp
sum(p["restarts"] for p in ps)          # generator expr
```

## Common errors you'll see
| Error | Usually means |
|-------|---------------|
| `NameError` | used a variable/typo that doesn't exist |
| `TypeError` | mixed incompatible types (e.g. `"3" + 1`) |
| `KeyError` | dict key doesn't exist (use `.get()`) |
| `IndexError` | list index out of range |
| `ValueError` | right type, bad value (e.g. `int("abc")`) |
| `IndentationError` | inconsistent spaces/indentation |
