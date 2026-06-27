# Understanding pass@ & Timeouts

Before a task can be submitted, it runs through an automated evaluation pipeline. This page explains what that pipeline does, how to read your pass@ results, and how to set a timeout — because the most common mistake is misreading a timeout as difficulty.

## A good task is a solvable stump

The oracle proves the task is solvable; the model must fail at least 4 of 8 attempts to prove it's hard. The bar is pass@8 ≤ 4/8, so 0–4/8 is acceptable — and a 0/8 is the strongest result, a fully stumped model. What matters is that the failures are valid: the model finishing and getting the answer wrong on a fair problem — not a timeout or an agent/verifier error (those never count). A 0/8 of valid failures is great; a 0/8 of timeouts or an ambiguous prompt is broken, not hard.

## The evaluation pipeline

Your task moves through these layers in order. It must clear each one to advance:

1. **Proposal** — you write and submit the proposal idea.
2. **Pull request** — you open the PR with the full built task.
3. **Validity check** — an automated LLM check runs on the PR.
4. **Pass@2 at your timeout** — two runs at the timeout you set in `task.toml`. If either run times out, the task is rejected. This gate proves the model can finish inside your chosen budget.
5. **Pass@8 at your timeout** — if all 8 trials time out, that's almost always because your timeout was set too low, not because the task is too hard. Raise it (up to the 3600s ceiling) and re-run. A task that can't finish inside 3600s is broken — but a task the model finishes and gets wrong every time (a clean 0/8) is exactly the stump we want.

> [!IMPORTANT]
> **Pass@8 only runs if Pass@2 is valid**  
> Pass@8 is kicked off automatically — but only if Pass@2 produced a valid run (both trials finished inside your timeout without timing out). If Pass@2 fails the gate, Pass@8 never runs. Fix the Pass@2 failure first.

> [!NOTE]
> **3600s is the ceiling for everyone**  
> 3600 seconds is the hard maximum timeout across the entire project. Both Pass@2 and Pass@8 run at the timeout you set in `task.toml`, which must be at or below 3600s.

## Setting your timeout

You set your own timeout and justify it — there are no fixed easy/medium/hard tiers. The only rules:

* **Hard cap:** 3600 seconds. Your timeout may not exceed it.
* The timeout must be long enough for the model to produce an answer. The challenge is correctness, not finishing in time. If the model can't even finish, you've built a speed test, not a difficulty test.

## Reading your pass@8 Score

The acceptance bar is pass@8 ≤ 4/8 — the agent must fail at least 4 of 8 attempts.

| Pass@8 result | What it means | Outcome |
| :--- | :--- | :--- |
| **0/8 — valid failures** | Fully stumped, the hardest case: the oracle still solves it and every model failure is a genuine wrong answer (no timeouts/infra/verifier errors). | Accepted |
| **0/8 — invalid failures** | Failing for the wrong reason — timeout, agent/verifier error, or an unfair/ambiguous prompt. Broken, not hard. | Rejected — fix the cause |
| **1–4 / 8** | Solvable and genuinely hard, with valid failures. | Accepted |
| **5–8 / 8** | Too easy — the agent solves it more than half the time. | Rejected |

### How difficulty is measured

The recorded pass@8 score must come from the Terminus-2 agent (via Harbor), run 8 times, using GPT-5.4. Cheaper models (Sonnet, Haiku) are fine for pre-filtering while you iterate, but the number you submit must be measured with the reference model.

| Model | Settings |
| :--- | :--- |
| **GPT-5.4** | max completion tokens = 128,000; reasoning enabled; effort = xhigh |

Record the model in `task.toml` (`model_tested`, `agent_tested`) — see the task.toml reference.

---

## What to do at a 0/8

A 0/8 is great if the failures are valid — the model finished and got the answer wrong, and your oracle still solves the task. It's only a problem when the failures are invalid: a timeout, an agent/verifier error, or an unfair/ambiguous prompt that makes the model fail for the wrong reason. Open the job analysis and read the breakdown — valid wrong answers &rarr; you're done; invalid &rarr; fix the cause:

| Cause | How to fix it |
| :--- | :--- |
| **Timeout** (the model ran out of time) | Move difficulty into reasoning, not computation. Trim expensive steps. Raise the timeout only if justified (&le; 3600s). If it still times out, redesign. |
| **Ambiguous prompt** | Tighten the instruction so there's exactly one reasonable interpretation — the model should fail because the problem is hard, not because the ask was unclear. |
| **Broken or brittle verifier** | Fix it so it tests the real requirement and accepts any sound correct answer. |
| **Not solvable** | Run your oracle (`solve.sh`) in a clean container — it must reach reward 1.0. The oracle, not the model, is what proves the task is solvable. |

> [!WARNING]
> **Not every 0/8 is a good 0/8**  
> A 0/8 is the strongest result only if the failures are valid — the model finishing and getting it wrong, with the oracle still solving the task. A 0/8 made of timeouts, agent/verifier errors, or an ambiguous prompt is broken, not hard: the model is failing because the setup is unfair, not because the problem is difficult. Check the job-analysis breakdown before you submit.

## What to do at 5–8/8

The task is too easy (pass@8 > 4/8) — raise the difficulty of getting the answer right:

* Add edge cases the model must handle.
* Require multi-step reasoning or interacting layers of complexity.
* Strengthen the verifier so a sloppy-but-close answer fails.

> [!CAUTION]
> **Never game the score**  
> Do NOT lower the timeout or add busywork to push a 5–8/8 down. That makes the task harder to finish, not harder to get right — it's gaming, and reviewers will send it back. Difficulty must come from the problem, not the clock.
