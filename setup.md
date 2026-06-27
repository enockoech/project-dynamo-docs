# Setup & Getting Started

Three things before you build: install the prerequisites, install Harbor, and fork your assigned task repo.

## Prerequisites

A one-time setup. Install all three before installing Harbor.

* **Docker** - Harbor uses Docker to build and run your task locally. See the install steps below.
* **uv** - Astral's Python package manager. Run:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
  then `uv --version`. See [astral.sh/uv](https://astral.sh/uv).
* **Python 3.11+** - Run `python3 --version`. `uv` will manage Python toolchains if you need a newer interpreter.
* **GitHub CLI (gh)** — See [cli.github.com](https://cli.github.com/), then run `gh auth login`

---

## Install Docker

Pick the install path for your OS, start Docker, and confirm it's running.

* **macOS** - Download Docker Desktop from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) (choose the Apple Silicon or Intel build to match your machine), open the `.dmg`, and drag Docker to Applications. Launch Docker Desktop once so it finishes setup.
* **Windows** - Download Docker Desktop from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) and run the installer. It will enable WSL 2 if it isn't already; reboot when prompted, then launch Docker Desktop.
* **Linux** - Install Docker Engine using the official convenience script, then add your user to the `docker` group so you can run it without `sudo`:
  ```bash
  curl -fsSL https://get.docker.com | sh
  sudo usermod -aG docker $USER
  newgrp docker
  ```
  Full per-distro instructions: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/).

### Verify Docker Installation

```bash
docker --version
docker ps
```
`docker ps` should print an empty table (no error). If you see "Cannot connect to the Docker daemon," start Docker Desktop (macOS/Windows) or `sudo systemctl start docker` (Linux) and try again.

---

## Install Harbor

Harbor builds and runs your task locally in Docker. Install it once as a global tool:

```bash
uv tool install harbor
harbor --version
```

You point Harbor at your task by running it from the `task/` directory (`harbor run -p . --agent oracle`) and it builds the single task image, runs it, and writes the reward to `/logs/verifier/`. (You do not need to clone terminal-bench-2 — your task lives in your own forked repo.)

## Fork Your Task Repo

You were assigned a task repo under `handshake-project-dynamo`. Fork it, clone your fork, and make a working branch. You don't have write access to the base — you propose changes via a pull request.

```bash
gh repo fork handshake-project-dynamo/<your-task-repo> --clone
cd <your-task-repo>/task
```

## Harbor commands

Run these from the root of your task repo.

| Command | What it does |
| :--- | :--- |
| `harbor run -p . --agent oracle` | Build the images and run the oracle agent (your `solution/solve.sh`) against the verifier. Expect reward 1.0. |
| `harbor run -p . --agent nop` | Run the nop agent (does nothing). It must fail — expect reward < 1.0. If it passes, your verifier is too weak. |

The loop you repeat: edit task files, then `harbor run -p . --agent oracle`. Oracle must score 1.0 and nop must score < 1.0 before you open a PR.

> [!NOTE]  
> **You don't need to run these yet**  
> These commands come up later, during the workflow steps — after you've authored `solve.sh`, written tests, and built the Dockerfile. They're listed here so you know what Harbor will ask of you, not as something to run right now.

### No API key needed for local work

You do not need a model API key to scaffold a task, run the oracle agent, or calibrate locally. API keys come in only when you run a real evaluation against a hosted model.

---

## Calibration loop

The harness is correct if and only if it fails a wrong solution and passes the golden one. You'll run this loop after writing the tests in Step 5, and again after building the Dockerfile in Step 6.

### Wrong solution must fail (Reward < 1.0)

Replace `solve.sh` with something trivially wrong - an empty script, a stub that writes nothing. Run Harbor from the `task/` directory.

```bash
echo '#!/bin/bash' > solution/solve.sh
harbor run -p . --agent oracle
cat /logs/verifier/reward.txt
# expect: reward < 1.0
```

### Golden solve.sh must pass (Reward 1.0)

Restore the real solution and re-run.

```bash
git checkout solution/solve.sh
harbor run -p . --agent oracle
cat /logs/verifier/reward.txt
# expect: 1.0
```

Treat reward 1.0 for golden, reward < 1.0 for stub as the bar for moving to the next step. If `harbor run -p . --agent nop` passes, the verifier is too weak and is scoring a pass without the work being done - tighten the assertions until doing nothing fails.
