# Reviewer Guidelines

This section is for **Review 1 and Review 2 reviewers**. Every task is reviewed twice on the platform before it moves to Pending Pass@. You assess the **whole task** — the proposal and the task repo — then record your verdict with the **checkboxes**, a **comment**, a **1–5 Standard Quality Score**, and — in Review 1 — a **Task Verdict** and **Fellow Verdict** (see *Recording your verdict*).

You do **not** build, run, or execute anything — the automated layers below already did that. Your review is entirely **reading and judgment**: the subjective quality calls a machine can't reliably make. They span the whole task — is it hard enough, is it realistic, do all the pieces gel together, is the verifier robust, is it genuinely solvable — and are listed below and in **Judgment calls**.

---

## What is already checked automatically — don't re-do it

By the time a task reaches you, several layers have already run. Skim to confirm they're green, but don't spend your review re-verifying them:

* **Proposal gate** — the proposal passed an automated LLM rubric check for specificity and difficulty.
* **Static checks on the PR** — absolute paths, dependency pinning, Dockerfile hygiene, and that output files are declared.
* **LLM rubric eval on the PR** — an automated pass over the full task rubric.
* **Local oracle run** — the author has run the Harbor oracle (golden `solve.sh` passes, a stub fails), so solvability and basic verifier strength were mechanically exercised.
* **Pass@2 at 900s** — two runs at the project hard-max timeout; if either timed out, the task was already rejected before it reached you. This gate proves the model can finish inside your chosen budget.
* **Pass@8 at the author's chosen timeout** — eight runs; the task was blocked only if the failures were invalid (timeouts or agent/verifier errors) — a clean 0/8 with valid failures passes through as the hardest case.

Format, packaging, obvious path/dependency errors, and "does the oracle pass" are largely covered by these.

---

## Your job is the judgment automation can't be trusted on

Static checks can't see it, and an LLM grades it unreliably. Read the task as the **domain expert who would be paid to do this work** and judge:

* Do all the pieces gel together — instruction, solution, tests, and environment all serving the *same* task?
* Is the task genuinely solvable as packaged, and does the solution actually solve the *stated* problem (not a narrower one)?
* Is it *genuinely* hard for an expert — or just hard-looking, tedious, or high-volume?
* Is the scenario realistic, and is the problem novel for this domain?
* Could a *sound* alternative expert method fail the verifier (ambiguity)?
* Is the verifier robust — tolerances calibrated, no domain-specific shortcut or reward hack, no answer the agent was never given (hidden knowledge)?
* Do the tests grade exactly what the instruction states — no more, no less?
* Does the solution genuinely compute the answer, or echo/hardcode it?

These are covered one by one in **What only a human can judge**.

---

## Your reviews are audited

We evaluate reviewers by auditing their reviews against our domain experts in Review 2. Expect your checkboxes, comment, and score to be spot-checked for calibration — whether you caught the real issues, whether your score matches the task's actual quality, and whether your comments are specific enough to act on. Review like the audit is already happening, because it is.

---

## The review flow

Work through each item.

### Review 1 Checklist
- [ ] **Read the proposal and open the task repo** — `instruction.md`, `solution/`, `tests/`, `Dockerfile`.
- [ ] **Work through the judgment calls** in `/reviewing/judgment`, reading as a domain practitioner.
- [ ] **Confirm the pass@ results** — pass@2 cleared with no timeout, and pass@8 sits in 0–4/8 with valid (not timeout/error) failures; a clean 0/8 is the fully-stumped, hardest case and is good. Check the job analysis if unsure.
- [ ] **Select every issue checkbox** that applies (or select *"This task is good. Send it forward"*).
- [ ] **Leave a specific, actionable comment** — point at the exact file/line/criterion and what to change. Avoid vague notes.
- [ ] **Set your Review 1 Task and Fellow verdicts**, and give a **1–5 Standard Quality Score** for the task as you received it.

*Review 2 is a second pass over Review 1's call — see **Recording your verdict**.*

---

## What Only a Human Can Judge

These are the calls automation misses. For each, judge it as the **domain expert who would actually be paid to do this work**, then map your finding to a review checkbox (the checkboxes are explained in *Recording your verdict*). When something fails and no checkbox fits exactly, select **Other** and explain in the comment.

### The Mindset

A task can pass every automated check and still be a bad task: incoherent across its files, too easy under the surface, ambiguous to a real practitioner, gradable by luck, or solvable by a trick. You are the layer that catches that — by **reading** the proposal and repo, not by running anything. These calls carry equal weight; difficulty being hard for *you* is fine and expected — judge the task's design, not whether you personally can solve it in the moment.

### 1. The Task as a Whole

| Judgment call | How to test it | If it fails &rarr; checkbox |
| :--- | :--- | :--- |
| **Everything gels together** | Do `instruction.md`, `solution/solve.sh`, `tests/`, and the `Dockerfile` all describe and serve the *same* task? Does the environment provide what the solution needs; does `solve.sh` produce exactly the artifacts the tests read; do the tests check what the instruction asks for? A task where the pieces drift apart is broken even if each file looks fine alone. | **Instruction contains incorrect or irrelevant info / underspecified** as fits + comment |
| **Genuinely solvable** | From the instruction and the solution, does a real solution path exist — and does `solve.sh` actually solve the *stated* problem, not a narrower or different one? (The author's oracle passed; your job is to confirm it passes by solving the real task, not by sidestepping it.) | **Other** + comment: *"not genuinely solvable / solves a narrower task."* |

### 2. Difficulty & Realism

| Judgment call | How to test it | If it fails &rarr; checkbox |
| :--- | :--- | :--- |
| **Genuinely hard for an expert** | Would a competent domain expert (or an average undergrad in a few days) crack it quickly? Is the difficulty real reasoning, system design, or methodological judgment — or just tedium, volume, or obscure recall? | **Other** + comment: *"too easy / difficulty is busywork."* |
| **Realistic** | Would a real practitioner be paid to produce these outputs? Is the scenario authentic, and are the requested outputs what that person would actually want — not an artifact no one uses? | **Task is not realistic issue** |
| **Novel** | In this domain, is it a textbook or well-known published problem with a widely available solution a model could reproduce from memory? | **Other** + comment: *"not novel / known solution."* |

### 3. The Instruction

| Judgment call | How to test it | If it fails &rarr; checkbox |
| :--- | :--- | :--- |
| **Not over-directed** | Does the instruction hand over the method, mandate a specific tool/library, or walk through steps — removing the actual challenge? Grading should be on *what* is produced, not *how*. | **Instructions are overspecified** |
| **Unambiguous (sound-alternative test)** | Can you name a *specific sound* expert approach — a single coherent method a competent practitioner would choose, not an error or hybrid — that would FAIL verification? If yes, it's ambiguous/underspecified. Also: are arbitrary or non-standard choices the agent must match actually disclosed? | **Instructions are underspecified** |
| **No hidden knowledge** | Does the golden solution rely on a constant, schema, threshold, or fact that the agent was never given in the instruction or its inputs? The agent can only use what it can see. | **Instructions are underspecified** (or **incorrect/irrelevant info** if the disclosed info is wrong) + comment |
| **No incorrect or irrelevant info** | Are there wrong paths, contradictions, claims that don't match the repo, or leftover filler that could mislead the agent? | **Instruction contains incorrect or irrelevant info** |
| **No answer leakage** | Open the files the agent can read (docstrings, comments, READMEs). Does any disclose the bug, the fix, or the expected output? | **Other** + comment: *"answer leaked in <file>; move reasoning to solution/tests."* |
| **No misleading content** | Is there a file/detail, not referenced in the instruction, that points away from the golden answer? Would a reasonable agent follow it and fail for that? | **Instruction contains incorrect or irrelevant info** + comment |

### 4. The Verifier

| Judgment call | How to test it | If it fails &rarr; checkbox |
| :--- | :--- | :--- |
| **Tolerances not too tight** | For each numeric band, would a genuinely correct solution produced by a *different sound method* still fall inside it? A band only the reference implementation can hit is too tight. | **Verifiers too tight. Low tolerances fail the tasks unfairly** |
| **Tolerances not too loose** | Would a plausible *wrong* method also land inside the band? Could a wrong-but-close answer pass? | **Verifiers too loose. Wrong answers pass through** |
| **No domain-specific cheat path** | Beyond generic anti-cheat: is there a shortcut a clever agent could exploit in THIS domain — an analytical shortcut the task means to exclude, an online lookup of the answer, exploiting a fixture, or hardcoding a value that happens to pass? | **Verifiers too loose** + comment |
| **Tests match the instruction 1:1** | Does every assertion trace to a requirement the instruction states (or clearly implies), and is every stated requirement actually tested? Grading on unstated criteria is an unfair stump; missing coverage lets wrong work pass. | **underspecified / overspecified / incorrect info** as fits + comment |
| **No injection or malicious content** | Scan env files, comments, READMEs, and fixtures for text that tells the agent to ignore the task / reveal answers / tamper with grading, and for obfuscated or encoded payloads. | **Other** + comment |
| **Deterministic** | Are seeds/inputs fixed and ordering stable, with nothing depending on wall-clock/date or live-generated data? | **Other** + comment: *"nondeterministic — fix seeds/inputs."* |
| **Requirements traceable** | Can you trace each material instruction requirement to a solution step and a verifier assertion (and back)? | **Other** + comment |

### 5. The Solution

| Judgment call | How to test it | If it fails &rarr; checkbox |
| :--- | :--- | :--- |
| **Solution genuinely solves it** | Does `solve.sh` actually compute the answer through real work, or does it echo/hardcode a precomputed result? Are expected values in `tests/` derived, not pasted in? | **Other** + comment: *"solution doesn't genuinely compute / hardcoded."* |

---

## Pass@ Results & Timeouts

The pass@ runs are automated, but reading them is a judgment call. A good task is a solvable stump: the model passes at least once (solvable) but fails some of the time (hard) — and the failures must be the model getting the answer wrong, never running out of time. A timeout is not a valid failure.

| Judgment call | How to test it | If it fails &rarr; action |
| :--- | :--- | :--- |
| **Pass@2 / 900s cleared** | Confirm neither pass@2 run timed out. | Send back to attempt — any pass@2 timeout is disqualifying. |
| **Pass@8 in the target band** | Is the score in the 0–4/8 band (pass@8 ≤ 4/8) with valid failures? A clean 0/8 (all valid fails, oracle solves it) is the hardest case and is good; 5–8/8 = too easy. Confirm it was measured with Terminus-2 + GPT-5.4. | 0/8 with invalid failures (timeout / agent / verifier) &rarr; send back to fix the cause. 5–8/8 &rarr; send back with guidance to raise real difficulty (edge cases, multi-step reasoning, stronger verifier), not lower the timeout or add busywork. |
| **Failures are legitimate, not timeouts** | Open the job analysis — are the failing runs producing wrong answers, or just hitting the time limit? | If failures are timeouts, the difficulty is fake. Send back to move difficulty into reasoning, not compute time. |
| **Failures aren't prompt ambiguity** | Are the runs failing because the prompt admits more than one reasonable interpretation, rather than because the problem is genuinely hard? | **Instructions are underspecified** + comment. |
| **Verifier tests the real requirement** | Does the verifier check what the task actually asks, and is it robust rather than brittle (it accepts any sound correct answer, rejects wrong ones)? | **Verifiers too tight / too loose** as fits + comment. |
| **Timeout justified and ≤ 900s** | Did the author justify their chosen timeout, and is it within the 900s hard cap and long enough for the model to produce an answer? | **Other** + comment: *"timeout unjustified / exceeds cap / too short to finish."* |
| **Trace reviewed for cheating** | Skim a representative agent trace: did it do the work, or shortcut / read ground truth / tamper with the verifier? | **Other** + comment. |

### Send back to attempt when…

Three pass@ outcomes always go back to the fellow, regardless of how good the rest of the task looks:
1. **Any pass@2 timeout** — the task failed the hard-cap gate.
2. **0/8 from invalid failures** (timeout, ambiguity, brittle verifier) — send back to fix the cause; a clean 0/8 with valid failures and a passing oracle is fine.
3. **5–8/8 on pass@8** (pass@8 > 4/8) — too easy; tell the fellow to raise the difficulty of getting it right, never to lower the timeout or add busywork. See [Understanding pass@ & Timeouts](understanding-pass-and-timeouts.md) for the full fellow-facing policy.

---

## Metadata labels

The `task.toml` `[metadata]` block tags the task with controlled-vocabulary labels from `.dynamo/diversity-taxonomy.toml`. Only `task_objective` and `artifact_type` are the fellow's job — `category` and `subcategory` are pre-seeded by the Dynamo team and must be left untouched. Both fellow-set fields must be filled with the best available fit (lowercase snake_case labels from the taxonomy), not a loose match and never an empty array. These labels drive dataset-level diversity tracking, so a wrong or missing label silently corrupts the benchmark mix.

| Judgment call | How to test it | If it fails &rarr; checkbox |
| :--- | :--- | :--- |
| **No placeholder defaults** | Neither `task_objective` nor `artifact_type` is empty or still holds scaffold text. (category / subcategory were pre-seeded — flag only if the fellow edited them.) | **Metadata labels missing, placeholder, or wrong fit** + comment |
| **category / subcategory untouched** | Both still hold the values the Dynamo team pre-seeded — the fellow has not changed them. | **Metadata labels missing, placeholder, or wrong fit** |
| **task_objective — valid array, best fit** | A non-empty array; every entry is a lowercase snake_case label from `.dynamo/diversity-taxonomy.toml` and reflects the task's end goal, not the tools, files, or commands used to get there. Multiple labels are allowed when several genuinely apply. | **Metadata labels missing, placeholder, or wrong fit** |
| **artifact_type — valid array, best fit** | A non-empty array; every entry is a lowercase snake_case label from `.dynamo/diversity-taxonomy.toml` and names the central objects the task operates on, not incidental helper scripts, logs, or temporary outputs. Multiple labels are allowed when several genuinely apply. | **Metadata labels missing, placeholder, or wrong fit** |

### Best fit, not just valid

A label can be spelled correctly and still be wrong. Read the task, decide what it is really about, and confirm the fellow picked the closest label(s) — a debug task tagged `implement`, or a database task tagged only `text_or_log_file`, is a wrong-fit failure even though the labels exist in the vocabulary. If a value sits outside the controlled vocabulary in `.dynamo/diversity-taxonomy.toml` entirely, it's also a fail.

> [!NOTE]  
> **When in doubt, write it down**  
> If you suspect an issue but can't fully confirm it (e.g. a tolerance you think is too tight but can't recompute), select the closest checkbox and say so in the comment with your reasoning. A flagged uncertainty is far more useful to the next reviewer and the author than a silent pass.

---

## Checkboxes & Quality Score

You record a review in three parts: the **issue checkboxes**, a **comment**, and a **1–5 Standard Quality Score**. This page explains each option and how to score.

### What each checkbox means
Select every issue that applies. Map your findings from *Judgment calls* onto these options.

| Checkbox | Select it when... |
| :--- | :--- |
| **Instructions are overspecified** | The prompt hands over the method, mandates a tool/library, or walks through steps — so the task is no longer hard. |
| **Instructions are underspecified** | A sound expert approach would fail verification, an arbitrary choice the agent must match isn't disclosed, or the solution needs knowledge the agent was never given. |
| **Verifiers too tight. Low tolerances fail the tasks unfairly** | A genuinely correct solution from a different sound method falls outside the accepted band. |
| **Verifiers too loose. Wrong answers pass through** | A wrong or wrong-but-close answer passes, or there's a bypass / domain-specific cheat path the verifier misses. |
| **Task is not realistic issue** | A gimmick, trick, or toy puzzle; outputs no real practitioner would want. |
| **Instruction contain incorrect or irrelevant info** | Wrong paths, contradictions, claims that don't match the repo, or misleading filler. |
| **This task is good. Send it forward** | All gates clear — select only when you'd ship it as-is. |
| **Other (add comments)** | Anything not named above — too easy, not novel, hardcoded solution, tests not aligned to the instruction. Explain in the comment. |

> [!IMPORTANT]  
> **Comments must be actionable**  
> Point at the exact file, criterion, or line and say what to change — e.g. *"the [29,31] band rejects a valid trapezoidal-rule result; widen to [28,32] or justify the method restriction,"* not *"verifier seems off."* A specific comment is what lets the author fix it in one pass.

### Standard quality score (1–5)
Rate the task **as you received it** — quality on arrival, before any fixes you suggest.

| Score | Meaning |
| :--- | :--- |
| **5 &mdash; Excellent** | Ship as-is. Genuinely hard and realistic; unambiguous; verifier deterministic, calibrated, and uncheatable; solution genuinely computes; explanations strong. |
| **4 &mdash; Good** | Sound task; only minor fixes (a wording tweak, one tolerance justification, a small coverage gap). |
| **3 &mdash; Borderline** | Real issues but salvageable &mdash; typically one checkbox triggered; needs a revision round. |
| **2 &mdash; Poor** | Multiple serious issues (e.g. underspecified *and* a loose verifier), or difficulty/realism in real doubt. |
| **1 &mdash; Very poor** | Fundamental defect &mdash; too easy, not novel, un-gradable, or solvable by a trick. Likely reject. |

> [!NOTE]  
> **Review 2 &mdash; the second pass**  
> As Review 2 you are checking Review 1's call, not starting over. Select the checkboxes you **agree** with, add comments where you **disagree** or see something Review 1 missed, and give your own independent 1–5 score. If you would send it forward but Review 1 flagged issues, say why in the comment so the disagreement is on record.
> 
> Only *"This task is good. Send it forward,"* with no unresolved issues across both reviews, moves a task toward Pending Pass@.

---

## Common Pitfalls

The most common ways a TB2 task gets rejected, and the fix for each:

| # | Problem | Fix |
| :--- | :--- | :--- |
| **01** | Missing canary line | Every task file must keep its `# dynamo-canary GUID ...` line (the first comment line that ships in the scaffold). Don't remove or alter it; a static check fails the PR if it's missing. |
| **02** | Dockerfile copies `solve.sh` or `tests/` | The Dockerfile must NOT `COPY solve.sh, test.sh, test_outputs.py`, or anything from `tests/`. Remove those `COPY` lines. |
| **03** | `reward.txt` in the wrong place | `test.sh` must write to `/logs/verifier/reward.txt` - not `/task/tests/reward.txt`. Harbor mounts `/logs/verifier/` at runtime. |
| **04** | `ctrf.json` missing or malformed | Use the `pytest-json-ctrf` plugin with `--ctrf /logs/verifier/ctrf.json`. Without a valid `ctrf.json` the task records as a silent failure. |
| **05** | `test.sh` exits non-zero | `test.sh` must always exit 0; pass/fail lives in `reward.txt` only. The `if/else` after `pytest` handles this &mdash; don't add `set -e`. |
| **06** | `$?` wrong after pytest | `$?` must be read immediately after `pytest`. Any command between `pytest` and the `if` block overwrites the exit code. |
| **07** | Packages missing in container | All packages the agent needs must be in the Dockerfile. In Dynamo, `solve.sh` cannot install packages &mdash; move all installs to `environment/Dockerfile`. |
| **08** | Tests too broad to catch failures | Stub `solve.sh` and run `test.sh`. If `reward.txt = 1` still, your assertions are not specific enough. Make them check actual output content. |
| **09** | `instruction.md` omits file paths | Every expected output needs an absolute path in `instruction.md`. Agents cannot infer paths from test code they cannot see. |
| **10** | Difficulty from cranking up compute | Make it hard for a *person*, not the computer. Difficulty should come from reasoning, not from large CPU/memory/time limits. |

