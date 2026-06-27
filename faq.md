# Frequently Asked Questions (FAQ)

Common questions from task authors. If your question isn't here, ask in `#project-dynamo` before you start guessing.

---

### Do I write `solve.sh` as pure shell or use Python?
Whichever fits. Keep the real logic in a helper (e.g. `solution/solve.py`) that `solve.sh` calls. Use shell for CLI-style work and Python when you need libraries or data manipulation.

### Where do `reward.txt` and `ctrf.json` go?
`/logs/verifier/reward.txt` and `/logs/verifier/ctrf.json`, written from inside the verifier. Harbor mounts `/logs/verifier/` at runtime - anywhere else and the task records as a silent failure.

### Do I install `pytest` in the Dockerfile?
Yes — into the single `environment/Dockerfile`. `pytest` and `pytest-json-ctrf` are baked (pinned) there, and the verifier reuses the same image after the agent run. `tests/test.sh` installs/downloads nothing at verify time (the static checks reject it). `tests/` is not present during the agent run, so the agent still can't see the tests.

### Is there a separate verifier image (tests/Dockerfile)?
No. Dynamo runs in single verifier mode: there is one image (built from `environment/Dockerfile`), used for both the agent run and the verifier run. Bake your test dependencies (pinned) into that single Dockerfile. There is no `tests/Dockerfile`, and no separate/shared mode distinction — leave `environment_mode` unset in `task.toml` (canonical TB2 shared model; Harbor overlays `tests/` at verify time). `tests/` itself is added only at verify time, so the agent never reads ground truth.

### My task needs network access. What do I do?
The agent has open internet by default (`allow_internet = true` in `task.toml`). You don't need to do anything to enable it. The catch: because the network is open, the answer to your task must not be retrievable online — design the task so it can't simply be looked up, fetched, or copy-pasted from a public source.

### How long should `instruction.md` be?
As short as possible, and never more than 1,500 tokens (hard cap). The shortest examples are three sentences. Lead with the problem, pin the paths, list the success criteria, name the constraints. If you specify a structured output, document the schema in the prompt or a referenced spec file. Never use subjective goals like "make this better" — every requirement needs an objective acceptance criterion the verifier can assert on.

### Do I put my name in `task.toml`?
There is no author or identity field in `task.toml` — you don't enter your name, email, or anything personal anywhere in it. Identity is tracked outside the manifest.

### Which CLI do I use to build and run a task?
Harbor. Install it once with `uv tool install harbor`, then point it at a task path: `harbor run -p . --agent oracle` (run from the `task/` directory). It builds the single task image, runs it, and writes the reward.
