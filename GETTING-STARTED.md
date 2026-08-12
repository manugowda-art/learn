# Getting Started — Set Up Your Mac

A one-time setup. Budget ~1 hour (this can be your "Day 0"). You already have
OrbStack with Kubernetes — we'll verify that too.

---

## 1. Homebrew (package manager)

If you don't have it:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify:

```bash
brew --version
```

---

## 2. A good editor: VS Code

```bash
brew install --cask visual-studio-code
```

Then install these extensions (open VS Code → Extensions, search and install):

- **Python** (Microsoft) — IntelliSense, debugging, test running
- **Pylance** (Microsoft) — fast type checking
- **Ruff** (Astral) — linting/formatting for Python
- **Go** (Google) — full Go toolchain integration (run "Go: Install/Update Tools" after)
- **YAML** (Red Hat) — you'll live in YAML as a platform engineer
- **Even Better TOML** — for `pyproject.toml`

> Prefer another editor (JetBrains, Neovim)? Totally fine. Just make sure you have
> language servers for Python and Go configured.

---

## 3. Python

macOS ships an old Python. Install a current one and learn version management early.

```bash
brew install python@3.12
python3 --version   # should show 3.12.x
```

We'll create a fresh virtual environment **per project** — never install packages
globally. You'll practice this properly in Week 3, but here's the pattern:

```bash
# inside a project folder
python3 -m venv .venv           # create an isolated environment
source .venv/bin/activate       # activate it (your prompt shows (.venv))
pip install --upgrade pip
# ... pip install things here ...
deactivate                      # when you're done
```

Verify a quick script works:

```bash
echo 'print("Python is ready 🐍")' > /tmp/hello.py
python3 /tmp/hello.py
```

---

## 4. Go

```bash
brew install go
go version   # should show go1.22+ (any recent version is fine)
```

Go uses **modules**. There's no "virtualenv" — each project has a `go.mod` file.
Quick smoke test:

```bash
mkdir -p /tmp/hello-go && cd /tmp/hello-go
go mod init example.com/hello
cat > main.go <<'EOF'
package main

import "fmt"

func main() {
    fmt.Println("Go is ready 🐹")
}
EOF
go run .
```

You should see `Go is ready 🐹`. Clean up with `cd ~ && rm -rf /tmp/hello-go`.

> **Where does Go put things?** Binaries you install go to `~/go/bin`. Add it to
> your `PATH` so installed tools are runnable:
>
> ```bash
> echo 'export PATH="$HOME/go/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
> ```

---

## 5. Kubernetes on OrbStack (verify)

OrbStack gives you a real single-node Kubernetes cluster. Make sure `kubectl`
points at it.

```bash
brew install kubectl          # if you don't already have it
kubectl config get-contexts   # look for an 'orbstack' context
kubectl config use-context orbstack
kubectl get nodes             # should list one Ready node
kubectl get pods -A           # system pods across all namespaces
```

If `kubectl get nodes` shows a `Ready` node, you're set for the Kubernetes
phases. If not, open the OrbStack app → Kubernetes → ensure it's enabled.

A couple of extras that make cluster life pleasant (optional now, useful later):

```bash
brew install k9s      # a terminal UI for your cluster — great for exploring
brew install kubectx  # fast context/namespace switching
```

---

## 6. Git & GitHub (you'll want your work versioned)

```bash
git --version   # macOS ships git; brew install git for a newer one
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
```

This repository is where your lessons live. Keep a **separate** repo (or folder)
for the code *you* write as you work through exercises — commit often. Watching
your own commit history grow is a great motivator.

---

## 7. A home for your practice code

Create a workspace for the code you'll write:

```bash
mkdir -p ~/dev/learn-python ~/dev/learn-go
```

Each day's "Hands-on" section will have you create files here.

---

## Setup checklist

- [ ] `brew --version` works
- [ ] VS Code installed with Python + Go extensions
- [ ] `python3 --version` shows 3.12+
- [ ] Created and activated a `.venv` at least once
- [ ] `go version` shows a recent Go
- [ ] `~/go/bin` is on your `PATH`
- [ ] `kubectl get nodes` shows a Ready node on the `orbstack` context
- [ ] `git` configured with your name/email
- [ ] `~/dev/learn-python` and `~/dev/learn-go` folders exist

Once every box is checked, head to **`lessons/week-01/`** and start Day 1. 🚀
