# Project Dynamo

Project Dynamo is how fellows build tasks for **Terminal-Bench 2 (TB2)** - the second-generation benchmark for evaluating coding agents in real terminal environments. This site is the end-to-end reference for writing a task: the file structure every task repo needs, how to set up the tooling, and every step from scaffolding through a passing pull request.

Keep it open alongside your task repo as you work.

---

## The Task Pipeline

1. **Task attempt** (36-72 HR)  
   * **Rate:** $10/hr - $20/hr
   * You author the task end-to-end on a `submission` branch of your forked task repo.

2. **R1 - First human review** (36-72 HR)  
   * A reviewer reads the task and either accepts or sends it back for edits.

3. **R2 - Second human review** (36-72 HR)  
   * A second reviewer confirms the task, or sends it back.

4. **Ready to deliver**  
   * **Rate:** $80 - $120 bonus
   * The task is accepted and the bonus stacks on your base rate.

> [!NOTE]  
> Tasks may be sent from R1 or R2 back to the author for edits before they can be accepted. The $80 - $120 task bonus stacks on the $10/hr - $20/hr base, so the faster you land valid tasks, the higher your hourly rate climbs.

----

## Introduction

### What a task is
A task is a self-contained challenge that runs inside a Docker container. You author a few things, and together they let the benchmark score any agent deterministically:

* `instruction.md` - the only thing the agent sees at runtime. It states the problem, pins absolute paths, and lists success criteria the agent can verify on its own.
* `solution/solve.sh` - the golden reference solution. Keep the real logic in a helper (e.g. `solution/solve.py`) that `solve.sh` calls; write outputs to absolute `/app` paths.
* `tests/` - `test.sh` plus `test_outputs.py` (pytest), which run after the agent finishes and score its output. pytest and its plugins are baked (pinned) into the single `environment/Dockerfile`; `test.sh` installs nothing. `tests/` is added only at verify time and is not present during the agent run.
* `environment/Dockerfile` - the task's single image, built once and reused for both the agent run and the verifier run. It never contains the solution or the tests.
* `task.toml` - the machine-readable manifest: identity, environment limits, verifier mode, metadata.

### Harbor
Harbor is the CLI you'll use throughout. It builds the single task image, runs it, and writes the reward. Point it at a task path: `harbor run -p . --agent oracle` (run from the `task/` directory).

### How a task is scored
The agent works in `/app` with only `instruction.md` and the seed files. When it stops, the verifier runs `tests/test.sh`, which runs pytest and writes `reward.txt` (`1` or `0`) and `ctrf.json` to `/logs/verifier/`. Two rules make that score trustworthy:

* **The agent never sees the golden solution or the tests.** They live in the repo for development and review, but baking them into the agent image invalidates the task.
* **Success is measured from observable artifacts** - files on disk, exit codes. Anything that lives only in stdout or vanishes when the run ends cannot be scored.

### From fork to pr
The work is a loop, not a hand-off:

* Set up your environment: Docker, `uv`, Harbor, and fork your assigned task repo from `handshake-project-dynamo`. See [Setup](setup.md).
* Build the task on the `submission` branch through the workflow — author `solve.sh`, write the tests, build the Dockerfile, write `instruction.md` and `task.toml`.
* Calibrate locally with Harbor from the `task/` directory. Both checks must pass: `harbor run -p . --agent oracle` scores reward 1.0, and `harbor run -p . --agent nop` scores reward < 1.0. Clear this bar before opening a PR.
* Open a pull request from your fork back to `handshake-project-dynamo/<your-task-repo>` and iterate on the automated feedback. See [Submitting the PR](workflow.md#submitting-the-pr).

### Who this guide is for
Fellows working to create Terminal-Bench-style tasks. Read it end-to-end before writing any code, and use it as a reference between steps.

---

## Task file structure

The task scaffold lives in the `task/` folder in the repo. Your task is a single Harbor task under that `task/` directory — not at the repo root, and not in a `tasks/<id>/` subfolder. The scaffold already contains every file. You fill in the task files; you leave the provided infrastructure alone.

```
task/
├── task.toml               # manifest — you fill metadata + timeouts
├── instruction.md          # the prompt the agent receives ("You have N seconds…" line at the end)
├── solution/
│   └── solve.sh            # reference solution (+ helpers like solve.py); never copied into the agent image
├── environment/
│   ├── Dockerfile          # the task's single image (agent + verifier)
│   └── data/               # optional input files, COPYed into the image
├── tests/
│   ├── test.sh             # runs pytest; writes the reward (1/0) to /logs/verifier/reward.txt
│   └── test_outputs.py     # pytest assertions — 1:1 with instruction.md
├── .dynamo/                # PROVIDED — automated checks, rubric, eval prompt (do not edit)
├── .github/                # PROVIDED — CI workflows (do not edit)
├── .harbor/                # PROVIDED — Harbor run defaults (do not edit)
└── README.md               # replace with a short description of your task before final submit
```

---

## File Descriptions

What every file you fill in is for. The provided infrastructure folders (`.dynamo/`, `.github/`, `.harbor/`) ship with the scaffold — leave them alone.

| File | What it is |
| :--- | :--- |
| `task.toml` | The manifest — metadata, resource/timeout config, the `artifacts` the verifier reads from the agent. See the task.toml reference. |
| `instruction.md` | The prompt handed verbatim to the agent — the only thing it sees. Absolute paths (`/app/...`), every output file named, the "what" not the "how". Capped at 1,500 tokens. Ends with the "You have N seconds…" line (in sync with `[agent].timeout_sec`). |
| `solution/solve.sh` | Your reference (Oracle) solution; proves the task is solvable. Keep real logic in helpers (e.g. `solution/solve.py`) it calls. Never copied into the agent image. |
| `environment/Dockerfile` | The agent's container — install every dependency here. Put input data in `environment/data/` and COPY it in. Never COPY `solution/` or `tests/`. |
| `environment/data/` | Optional input files for the agent. COPYed into the image at build time. |
| `tests/test.sh` | Runs pytest inside the verifier container and writes `reward.txt` (1/0) and `ctrf.json` to `/logs/verifier/`. Must always exit 0 — pass/fail lives in `reward.txt`. |
| `tests/test_outputs.py` | Pytest assertions, 1:1 with `instruction.md`. One test per success criterion, with a docstring. Asserts on observable artifacts (files on disk, exit codes) — never references `solve.sh`. |

> [!IMPORTANT]
> **Don't touch the provided infrastructure**  
> `.dynamo/`, `.github/`, and `.harbor/` ship in the scaffold and run the automated review — leave them as-is. The exact criteria your task is graded on live in `.dynamo/dynamo-rubric.toml`; read it to see what "good" looks like.

> [!WARNING]
> **Keep the canary line**  
> Every task file ships with a `dynamo-canary GUID ...` comment at the top. Keep it — a static check fails your PR if it's missing or altered.

---

## What never goes in the image

> [!WARNING]
> **Never bake solve.sh or tests/ into the Docker image**  
> `environment/Dockerfile` defines the starting state the agent sees - nothing more. The golden solution and the test harness live in the repo for development and review, but must NOT be copied into the image. CI enforces this; a task with `solve.sh` or `tests/` inside the agent image is rejected.

### Verify this after every build:

```bash
docker run --rm <repo-name>:dev /bin/bash -lc \
  'find / \( -name solve.sh -o -name test.sh \) 2>/dev/null'
# expect: no output
```

What does belong in the image: a pinned base, the runtimes and libraries the agent needs, and the seed files from `environment/`. Test dependencies (`pytest`, `pytest-json-ctrf`, etc.) are pinned and baked into `environment/Dockerfile`. The single image is reused for the verifier run, and `tests/test.sh` installs nothing at runtime.

---

## Getting Started

Complete these three steps before you claim a task.

### 1. Join the Slack channels
You'll receive an email invite to the Handshake AI Fellowship Slack workspace. Join and bookmark both channels:
* `dynamo-tasking` — a collaborative space to ask questions and engage with the community of fellows.
* `dynamo-announcements` — for announcements from the project team.

### 2. Join Project Dynamo on the annotations platform
You'll receive an email to join Project Dynamo. Click **View Project**, create a Handshake account if needed, then follow the steps to set up a Stripe account for payouts.
> [!NOTE]  
> **Off-platform work**  
> The project runs mostly off-platform, but you need to join to link everything in the system.

### 3. Time tracking
All time is tracked through the Handshake platform. Open your claimed task **before** you start working - this begins tracking. Don't leave it running while idle. The 8-hour cap per task covers all time on a task, including revisions. If your first pass is approaching 7 hours, flag it to the team.

---

## Overview of the task

At a high level, authoring a task is a fork → branch → implement → push → PR loop against the upstream template repo. The commands below are the full shape of that loop - each step in this guide fills in the `... implement the task ...` middle.

```bash
gh repo fork handshake-project-dynamo/dynamo-<repo_id>-<domain> --clone
cd dynamo-<repo_id>-<domain>/task
git checkout -b submission
#  ... implement the task (see below) ...
git add -A && git commit -m "Task submission"
git push -u origin submission
gh pr create --repo handshake-project-dynamo/dynamo-<repo_id>-<domain> --fill
```

### What each command does

* `gh repo fork ... --clone` - forks the template repo to your GitHub account and clones your fork locally. You always work from a fork, never directly on the upstream repo.
* `cd dynamo-<repo_id>-<domain>/task` - moves into the `task/` directory inside the freshly cloned repo so the rest of the commands run in the right place.
* `git checkout -b submission` - creates a new branch named `submission` off the default branch. All your task work lives here; `main` stays clean.
* **Implement the task** - this is the bulk of the work covered by the rest of this guide: scaffold the repo, write `solve.sh`, the tests, the Dockerfile, `instruction.md`, and `task.toml`, then calibrate locally.
* `git add -A && git commit ...` - stages every file you touched and records the work as a commit on the `submission` branch.
* `git push -u origin submission` - pushes the branch to your fork on GitHub and sets it as the upstream so future `git push` calls just work.
* `gh pr create --repo ... --fill` - opens a pull request from your fork's `submission` branch into the upstream template repo, using your commit messages to fill the title and body.

---

## From Fork to PR

The work is a loop, not a hand-off:

* **Set up** your environment: Docker, `uv`, Harbor, and fork your assigned task repo from `handshake-project-dynamo`. See [Setup](setup.md).
* **Build** the task on the `submission` branch through the workflow — author `solve.sh`, write the tests, build the Dockerfile, write `instruction.md` and `task.toml`.
* **Calibrate locally** with Harbor from the `task/` directory. Both checks must pass: `harbor run -p . --agent oracle` scores reward 1.0, and `harbor run -p . --agent nop` scores reward < 1.0. Clear this bar before opening a PR.
* **Open a pull request** from your fork back to `handshake-project-dynamo/<your-task-repo>` and iterate on the automated feedback. See [Submitting the PR](workflow.md#submitting-the-pr).
