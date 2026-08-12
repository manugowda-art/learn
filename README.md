# Python & Go for Platform Engineers — A 6-Month Journey

A day-by-day, hands-on curriculum that takes you from **beginner to advanced** in
both **Python** and **Go**, tuned specifically for a **SAP BTP platform engineer**
who works with **Kubernetes** (running locally on OrbStack).

> **Time commitment:** 1–2 focused hours per day, 5 lesson-days per week, with an
> optional weekend project. **Total:** ~26 weeks (6 months).

---

## Why this plan looks the way it does

You are not learning Python and Go to become a generic app developer — you're
learning them to become a **stronger platform engineer**. Every phase builds
toward the tools of your trade: automation, APIs, CLIs, and ultimately writing
Kubernetes-native tooling and controllers.

- **Python first (Weeks 1–11).** It's the fastest path to "I automated something
  real at work." You'll be scripting platform tasks within days.
- **Go second (Weeks 12–24).** Go *is* the language of the cloud-native world —
  Kubernetes, Docker, Terraform, Prometheus, and most SAP-adjacent infra tooling
  are written in it. You'll finish by writing a real Kubernetes controller.
- **Advanced + capstone (Weeks 25–26).** Tie it together and build a portfolio piece.

You already have the hardest prerequisite for platform work: a running Kubernetes
cluster (OrbStack) and real operational context. We lean on that constantly.

---

## How to use this repository

```
.
├── README.md            ← you are here
├── ROADMAP.md           ← the full 26-week, day-by-day plan (read this next)
├── GETTING-STARTED.md   ← set up Python, Go, and your editor on your Mac + Orb
├── PROGRESS.md          ← check off each day as you go
├── lessons/
│   ├── week-01/         ← each week: a README overview + day-01..day-05 lessons
│   ├── week-02/
│   └── ...
├── projects/            ← larger project briefs (end of each phase)
└── resources/           ← cheat sheets and reference material
```

### The daily rhythm (every lesson follows this shape)

1. **Objectives** — what you'll be able to do by the end (5 min read).
2. **Concepts** — the teaching, with worked examples you type out yourself.
3. **Hands-on** — exercises you do. *Type the code, don't copy-paste.*
4. **Solutions** — check yourself after you've tried.
5. **Platform Engineer Connection** — how today maps to your real job.
6. **If you have extra time** — stretch goals.

### Ground rules that make this work

- **Type every example by hand.** Muscle memory is the point. Copy-pasting teaches
  you nothing.
- **Do the exercises before reading the solutions.** Struggling for 10 minutes
  teaches more than reading for an hour.
- **Ship something small every week.** A script that does one real thing beats a
  perfect understanding of syntax you never used.
- **It's fine to fall behind.** This is a map, not a deadline. Missed a day? Pick
  up where you left off. Consistency over intensity.

---

## The 6-month arc at a glance

| Weeks | Phase | You'll be able to… |
|------:|-------|--------------------|
| 1–4   | Python foundations | Write real Python: types, control flow, data structures, functions, OOP |
| 5–8   | Python for automation | Build CLI tools, call REST APIs, parse YAML/JSON, test with pytest |
| 9–11  | Python meets Kubernetes | Talk to your Orb cluster from Python; async; capstone automation tool |
| 12–15 | Go foundations | Write idiomatic Go: structs, interfaces, errors, goroutines, channels |
| 16–19 | Go for tooling | Build HTTP services and production-grade CLIs; test and benchmark Go |
| 20–24 | Go meets Kubernetes | Use client-go; build a real Kubernetes controller/operator |
| 25–26 | Advanced + capstone | Profiling, observability, gRPC; ship a portfolio-worthy project |

**Start here:** open [`GETTING-STARTED.md`](./GETTING-STARTED.md), then
[`ROADMAP.md`](./ROADMAP.md), then `lessons/week-01/`.

---

## A note on the detailed lessons

The **complete day-by-day roadmap** for all 26 weeks lives in
[`ROADMAP.md`](./ROADMAP.md). Fully written, ready-to-run daily lessons are
provided for the early weeks to get you moving immediately; the remaining weeks
are laid out as detailed daily topics and are fleshed out progressively so each
builds on what you actually learned. If you ever want the next block of weeks
expanded into full lessons ahead of schedule, just ask.

Happy hacking. 🛠️
