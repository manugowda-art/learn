# The Complete 26-Week Roadmap

Every day is a 1–2 hour session. Weeks run **Day 1–Day 5** (weekdays), with an
optional **Weekend Project** to consolidate. Topics are ordered so each day
depends only on what came before.

Legend: 🐍 Python · 🐹 Go · ☸️ Kubernetes focus · 🏗️ Project/capstone

---

## PHASE 1 — Python Foundations (Weeks 1–4) 🐍

### Week 1 — First steps: syntax, values, and control flow
- **Day 1** — Environment, the REPL, `print`, variables, running scripts
- **Day 2** — Numbers, strings, booleans, `None`; operators and expressions
- **Day 3** — Conditionals: `if`/`elif`/`else`, truthiness, comparison & boolean logic
- **Day 4** — Loops: `for`, `while`, `range`, `break`/`continue`
- **Day 5** — Functions: definition, parameters, return values, scope
- **Weekend** — 🏗️ Build a "server health" text-report script

### Week 2 — Data structures & working with collections
- **Day 1** — Lists: creating, indexing, slicing, mutating, common methods
- **Day 2** — Dictionaries: keys/values, lookups, iteration, nested data
- **Day 3** — Tuples, sets, and when to use each collection
- **Day 4** — Strings in depth: formatting (f-strings), methods, splitting/joining
- **Day 5** — Comprehensions: list/dict/set comprehensions, filtering, mapping
- **Weekend** — 🏗️ Parse a fake `kubectl get pods` text dump into structured data

### Week 3 — Files, errors, modules, and environments
- **Day 1** — Reading & writing files; `with` context managers; `pathlib`
- **Day 2** — Exceptions: `try`/`except`/`else`/`finally`, raising, custom errors
- **Day 3** — Modules & imports; organizing code into files
- **Day 4** — Packages, `pip`, and virtual environments (`venv`)
- **Day 5** — Working with JSON and YAML (config files, API payloads)
- **Weekend** — 🏗️ A config-file validator for a service manifest

### Week 4 — Object-oriented Python & modern typing
- **Day 1** — Classes and instances; `__init__`, attributes, methods
- **Day 2** — `self`, class vs instance attributes, `__repr__`/`__str__`
- **Day 3** — Inheritance, composition, and when to use each
- **Day 4** — `dataclasses` and `enum` — clean data modeling
- **Day 5** — Type hints, `typing`, and `mypy` basics
- **Weekend** — 🏗️ Model a small domain (Clusters → Nodes → Pods) with classes

---

## PHASE 2 — Python for Platform Automation (Weeks 5–8) 🐍

### Week 5 — The standard library toolbox
- **Day 1** — `os`, `sys`, environment variables, exit codes
- **Day 2** — `pathlib` deep dive; globbing; file system automation
- **Day 3** — `subprocess`: shelling out to `kubectl`, `git`, etc. safely
- **Day 4** — `logging` done right (levels, formatters, handlers)
- **Day 5** — `datetime`, `collections` (`Counter`, `defaultdict`, `namedtuple`)
- **Weekend** — 🏗️ A log-file analyzer that summarizes error rates

### Week 6 — Talking to the network: HTTP & REST APIs
- **Day 1** — HTTP fundamentals; `requests`/`httpx` GET requests
- **Day 2** — POST/PUT/DELETE, headers, query params, status codes
- **Day 3** — Authentication: tokens, bearer auth, API keys (and keeping secrets out of code)
- **Day 4** — Pagination, retries, timeouts, error handling for flaky APIs
- **Day 5** — Consuming a real API end-to-end (e.g., GitHub or a BTP-style REST API)
- **Weekend** — 🏗️ A CLI that reports open issues/PRs from a REST API

### Week 7 — Building command-line tools
- **Day 1** — `argparse`: arguments, options, subcommands
- **Day 2** — `click`/`typer`: modern, ergonomic CLIs
- **Day 3** — Configuration: env vars, config files, precedence, `.env`
- **Day 4** — Output that humans and machines both like (tables, JSON, `rich`)
- **Day 5** — Packaging a CLI so `pip install` gives you a command
- **Weekend** — 🏗️ Turn Week 6's API reporter into an installable CLI

### Week 8 — Testing, quality, and project structure
- **Day 1** — `pytest` fundamentals: test functions, assertions, running tests
- **Day 2** — Fixtures, parametrization, and organizing test suites
- **Day 3** — Mocking external calls (APIs, subprocess, filesystem)
- **Day 4** — Linting & formatting: `ruff`, `black`; pre-commit hooks
- **Day 5** — A production-ready project layout (`src/`, `pyproject.toml`)
- **Weekend** — 🏗️ Add a tested, linted package layout to your CLI

---

## PHASE 3 — Python Meets Kubernetes (Weeks 9–11) 🐍☸️

### Week 9 — Concurrency & async
- **Day 1** — Why concurrency; threads vs processes vs async (the mental model)
- **Day 2** — `concurrent.futures` (ThreadPoolExecutor) for I/O-bound work
- **Day 3** — `asyncio` basics: `async`/`await`, the event loop, tasks
- **Day 4** — Async HTTP with `httpx`/`aiohttp`; running many calls concurrently
- **Day 5** — Rate limiting, semaphores, and gathering results safely
- **Weekend** — 🏗️ Concurrently probe many service endpoints for health

### Week 10 — The Kubernetes Python client
- **Day 1** — How the K8s API works; kubeconfig; connecting from Python
- **Day 2** — Listing resources (pods, deployments, nodes) on your Orb cluster
- **Day 3** — Reading resource details, labels, annotations, status
- **Day 4** — Creating/patching/deleting resources programmatically
- **Day 5** — Watching resources and reacting to events
- **Weekend** — 🏗️ A namespace resource-usage reporter for your Orb cluster

### Week 11 — Python capstone
- **Day 1** — Design: a cluster "linter" that flags risky configs
- **Day 2** — Implement resource collection + rule engine
- **Day 3** — Add reporting (human + JSON output) and tests
- **Day 4** — Package it, add logging, handle errors gracefully
- **Day 5** — Polish, document, and demo; retro on Python phase
- **Weekend** — 🏗️ Ship the capstone to the `projects/` folder with a README

---

## PHASE 4 — Go Foundations (Weeks 12–15) 🐹

### Week 12 — Hello, Go: syntax and the toolchain
- **Day 1** — Why Go; install, `go` toolchain, modules (`go mod`), first program
- **Day 2** — Variables, constants, basic types, zero values, `:=`
- **Day 3** — Functions, multiple return values, named returns
- **Day 4** — Control flow: `if`, `for` (Go's only loop), `switch`
- **Day 5** — Packages, imports, exported vs unexported, project layout
- **Weekend** — 🏗️ Port Week 1's health-report script to Go

### Week 13 — Types, structs, and methods
- **Day 1** — Arrays vs slices; slice internals (length, capacity)
- **Day 2** — Maps; iteration; the comma-ok idiom
- **Day 3** — Structs: definition, fields, embedding
- **Day 4** — Methods and receivers (value vs pointer receivers)
- **Day 5** — Pointers: what they are, when to use them, `nil`
- **Weekend** — 🏗️ Model the Clusters→Nodes→Pods domain in Go structs

### Week 14 — Interfaces & errors (the Go way)
- **Day 1** — Interfaces: implicit satisfaction, small interfaces
- **Day 2** — The empty interface, type assertions, type switches
- **Day 3** — Errors as values; `error`, `errors.Is`/`As`, wrapping with `%w`
- **Day 4** — Custom error types; sentinel errors; error-handling patterns
- **Day 5** — `defer`, `panic`, `recover` — and why panics are rare
- **Weekend** — 🏗️ A small parser with idiomatic error handling

### Week 15 — Concurrency: Go's superpower
- **Day 1** — Goroutines: launching concurrent work
- **Day 2** — Channels: sending/receiving, buffered vs unbuffered
- **Day 3** — `select`, timeouts, and channel patterns
- **Day 4** — `sync` package: `WaitGroup`, `Mutex`; `context` for cancellation
- **Day 5** — Concurrency patterns: worker pools, fan-in/fan-out
- **Weekend** — 🏗️ Concurrent endpoint health-checker in Go

---

## PHASE 5 — Go for Tooling (Weeks 16–19) 🐹

### Week 16 — The standard library & HTTP
- **Day 1** — `fmt`, `strings`, `strconv`, `time` essentials
- **Day 2** — `encoding/json`: marshal/unmarshal, struct tags
- **Day 3** — `net/http` clients: calling REST APIs
- **Day 4** — `net/http` servers: handlers, routing, middleware
- **Day 5** — `io`, `bufio`, working with streams and files
- **Weekend** — 🏗️ A small HTTP service that proxies/aggregates an API

### Week 17 — Building real CLIs with Cobra
- **Day 1** — `flag` package basics; then why Cobra exists
- **Day 2** — Cobra: commands, subcommands, args
- **Day 3** — Flags, persistent flags, and Viper for config
- **Day 4** — Structured output, exit codes, good CLI UX
- **Day 5** — Building & distributing binaries (`go build`, cross-compile)
- **Weekend** — 🏗️ A Cobra CLI that wraps a workflow you do by hand today

### Week 18 — Testing, benchmarking, and tooling
- **Day 1** — `testing` package; table-driven tests
- **Day 2** — Test fixtures, `httptest`, testing HTTP code
- **Day 3** — Benchmarks, `go test -race`, coverage
- **Day 4** — `go vet`, `golangci-lint`, formatting, modules hygiene
- **Day 5** — Project layout conventions for Go tooling
- **Weekend** — 🏗️ Add a full test suite to your Week 17 CLI

### Week 19 — Go tooling project
- **Day 1** — Design a platform CLI (e.g., multi-cluster context switcher/reporter)
- **Day 2–4** — Implement, test, and refine
- **Day 5** — Document, build a release binary, demo
- **Weekend** — 🏗️ Ship the tool to `projects/`

---

## PHASE 6 — Go Meets Kubernetes (Weeks 20–24) 🐹☸️

### Week 20 — client-go fundamentals
- **Day 1** — The K8s API model revisited; GVK/GVR, kubeconfig from Go
- **Day 2** — `client-go`: clientset, listing core resources on Orb
- **Day 3** — Typed vs dynamic client; working with unstructured objects
- **Day 4** — Creating/updating/deleting resources from Go
- **Day 5** — Informers & listers: efficient, cached watching
- **Weekend** — 🏗️ Reimplement your Python cluster reporter in Go

### Week 21 — The controller pattern
- **Day 1** — Reconciliation: the core idea behind every operator
- **Day 2** — Work queues, event handlers, the control loop
- **Day 3** — `controller-runtime`: managers, controllers, clients
- **Day 4** — Reconcile requests, requeueing, status updates
- **Day 5** — Owner references, finalizers, and garbage collection
- **Weekend** — 🏗️ A controller that reacts to a built-in resource

### Week 22 — Build an operator with Kubebuilder
- **Day 1** — Kubebuilder scaffolding; project anatomy
- **Day 2** — Defining a Custom Resource Definition (CRD) & API types
- **Day 3** — Implementing the reconcile loop for your CRD
- **Day 4** — Running the operator against your Orb cluster
- **Day 5** — Status, conditions, and events done properly
- **Weekend** — 🏗️ Iterate on your operator; add a real behavior

### Week 23 — Advanced operator patterns
- **Day 1** — Validating & defaulting webhooks
- **Day 2** — RBAC, ServiceAccounts, and least privilege for controllers
- **Day 3** — Testing controllers with `envtest`
- **Day 4** — Metrics, health/readiness probes, leader election
- **Day 5** — Packaging & deploying the operator (manifests, image, Kustomize)
- **Weekend** — 🏗️ Deploy your operator to Orb and watch it work

### Week 24 — Kubernetes capstone
- **Day 1** — Scope a genuinely useful operator/tool for a BTP-style scenario
- **Day 2–4** — Build it: CRD (if needed), reconcile logic, tests
- **Day 5** — Deploy, document, and demo on Orb
- **Weekend** — 🏗️ Ship the capstone to `projects/` with a full README

---

## PHASE 7 — Advanced & Portfolio (Weeks 25–26) 🐹🐍🏗️

### Week 25 — Performance, observability, and interop
- **Day 1** — Profiling Go (`pprof`) and Python (`cProfile`); finding hot paths
- **Day 2** — Structured logging & metrics (Prometheus client) in both languages
- **Day 3** — gRPC & protobuf basics; when to choose it over REST
- **Day 4** — Distributing tools: containerizing your Go/Python tools for Orb
- **Day 5** — Security basics: secrets, supply chain, dependency hygiene
- **Weekend** — 🏗️ Add metrics + a container image to a prior project

### Week 26 — Consolidate & plan what's next
- **Day 1** — Review: your Python & Go mental models, side by side
- **Day 2** — Choose a final portfolio piece and polish it
- **Day 3** — Write great documentation and a demo for it
- **Day 4** — Contribute (or plan a contribution) to an open-source cloud-native project
- **Day 5** — Retro + a personal roadmap for months 7–12
- **Weekend** — 🏗️ Publish your portfolio and celebrate — you did it 🎉

---

## After 6 months, you will be able to…

- Read and write idiomatic Python and Go with confidence.
- Automate real platform tasks: API calls, CLIs, config validation, reporting.
- Talk to the Kubernetes API from both languages.
- Build, test, and deploy a Kubernetes controller/operator.
- Read the source of the cloud-native tools you use every day — and fix them.

Next: [`GETTING-STARTED.md`](./GETTING-STARTED.md) to set up your machine, then
dive into `lessons/week-01/`.
